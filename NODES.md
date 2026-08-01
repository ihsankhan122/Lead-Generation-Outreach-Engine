# n8n Workflow — Node Reference

**Lead Generation & Outreach Engine (Free Tier)**
22 functional nodes + 4 sticky notes. Verified on a live run: 5 leads processed,
4 emails queued, total API cost £0.00.

---

## Pipeline overview

```
Form ─▶ Config ─▶ Geocode ─▶ Build Query ─▶ Search OSM ─▶ Normalise ─▶ Qualify
                                                                          │
                                                    ┌─────────────────────┴────┐
                                                QUALIFIED                 SKIPPED
                                                    │                          │
                                          Route: needs scraping?               │
                                                    │                          │
                                        ┌───────────┴──────────┐               │
                                   needs scrape          has OSM email         │
                                        │                      │               │
                                Fetch Website HTML             │               │
                                        │                      │               │
                              Extract Email from Site          │               │
                                        │                      │               │
                              ┌─────────┴────────┐             │               │
                          found              no email          │               │
                              │                  │             │               │
                              └────────┬─────────┼─────────────┘               │
                                       ▼         │                             │
                            Merge Contactable    │                             │
                                       ▼         │                             │
                             Build AI Prompt     │                             │
                                       ▼         │                             │
                          Gemini: Generate Email │                             │
                                       ▼         │                             │
                            Parse AI Response    │                             │
                                       ▼         │                             │
                          Simulate Outreach Send │                             │
                                       │         │                             │
                                       └─────────┴──────────┬──────────────────┘
                                                            ▼
                                                  Merge All Outcomes
                                                            ▼
                                                   Build Sheet Row
                                                            ▼
                                              Google Sheets: Append
                                                            ▼
                                                     Run Summary
```

---

## 1. Lead Search Form
**Type:** Form Trigger (v2.2) · **Credential:** none

Entry point. Collects four inputs:

| Field | Type | Default |
|---|---|---|
| Business Category | text | — (required) |
| City | text | — (required) |
| Max Results | number | 20 |
| Minimum Listing Signal | number | 2 |

City must include the country (`Manchester, UK`) — Nominatim resolves bare city
names to whichever match ranks highest globally.

---

## 2. Run Config
**Type:** Set (v3.4) · **Credential:** none

Single source of truth. Every downstream node reads from here rather than
re-deriving values, so changing the sender identity or the model is one edit in
one place.

Produces: `runId`, `category`, `city`, `maxResults`, `minSignal`, `llmModel`,
`senderName`, `senderCompany`, `senderOffer`.

**Edit these before use:** `senderName`, `senderCompany`, `senderOffer` — they
are injected directly into the LLM prompt.

---

## 3. Nominatim: Geocode City
**Type:** HTTP Request (v4.2) · **Credential:** none · **Cost:** free

`GET https://nominatim.openstreetmap.org/search`

Converts the city name into a bounding box. Sends a descriptive `User-Agent`,
which Nominatim requires — requests without one are rejected.

Retries 3× with a 2s gap. One call per run.

---

## 4. Build Overpass Query
**Type:** Code (v2)

Two jobs:

**Category mapping.** OSM uses a controlled vocabulary, so "dentists" must become
`amenity=dentist`. ~55 common categories are mapped. Unknown categories fall back
to a case-insensitive regex across `amenity`, `shop`, `craft`, `office` and
`leisure` — broader and noisier, but it returns something. `matchedKnownTag`
records which path was taken.

**Bounding box conversion.** Nominatim returns `[south, north, west, east]`;
Overpass expects `(south, west, north, east)`. Silently getting this wrong
returns results from the wrong part of the world.

User input is stripped of quotes and backslashes before interpolation — Overpass
QL is injectable otherwise. There is a test for this.

---

## 5. Overpass: Search OpenStreetMap
**Type:** HTTP Request (v4.2) · **Credential:** none · **Cost:** free

`POST https://overpass-api.de/api/interpreter`, form-encoded, 90s timeout.

Uses `nwr` so nodes, ways and relations are all searched in one pass — a business
mapped as a building outline rather than a point still gets found.

Overpass is volunteer-funded shared infrastructure. This workflow makes exactly
one call per run. Don't put it on a schedule.

---

## 6. Normalise OSM Response
**Type:** Code (v2)

Flattens `elements[]` into one clean item per business. Handles:

- Unnamed elements → dropped (useless as leads)
- Bare domains (`example.com`) → prefixed with `https://`
- Addresses composed from `addr:housenumber`, `addr:street`, `addr:city`, `addr:postcode`
- **`contact:email` harvested straight from tags** — Google Places never returns
  an email; OSM often does
- Missing fields → `null`, never `0`

**Signal score (0–5):** one point each for website, phone, email, opening hours,
street address. This is a listing-completeness proxy, **not** a review rating.
See the tradeoff note below.

Results are sorted best-signal-first, then capped at `maxResults`. Overpass has
no relevance ordering of its own.

---

## 7. Qualify Leads (Stage 1)
**Type:** Code (v2)

Rules engine. Runs on **free metadata only**, before any website fetch or LLM
call — a weak lead never costs an HTTP request or a token. Rules run in priority
order and the first failure wins, so the stored reason is the most significant
one, not whichever was checked last.

| Rule | Status if failed |
|---|---|
| Already seen this run | `SKIPPED_DUPLICATE` |
| `signal_score < minSignal` | `SKIPPED_LOW_SIGNAL` |
| No website AND no email | `SKIPPED_NO_WEBSITE` |
| — | `QUALIFIED` |

---

## 8. IF: Passed Stage 1?
**Type:** IF (v2.2)

- **true** → Route: Needs Scraping?
- **false** → Merge All Outcomes (still stored, with its reason)

---

## 9. Route: Needs Scraping?
**Type:** Code (v2)

Sets `needs_scrape = !email && !!website`.

Leads that already carry an OSM email skip the scrape entirely — no HTTP request,
no rate-limit wait. On the live test run, 1 of 3 qualified leads needed no
network call at all.

---

## 10. IF: Needs Scraping?
**Type:** IF (v2.2)

- **true** → Fetch Website HTML
- **false** → Merge Contactable Leads (input 1) — straight to the AI

---

## 11. Fetch Website HTML
**Type:** HTTP Request (v4.2) · **Credential:** none

Rate limited to **1 request/second**, 15s timeout, follows redirects.

Critical settings: **`neverError: true`** and **`alwaysOutputData: true`**. A dead
site produces one item containing an error field instead of killing the run — and
it guarantees one output item per input item, in order, which the next node
depends on.

---

## 12. Extract Email from Site
**Type:** Code (v2)

Email discovery with four layers of filtering:

1. `mailto:` links read first — highest confidence
2. Blocklist strips Sentry DSNs, `logo@2x.png`, `noreply@example.com`, CSS/JS filenames
3. Same-domain addresses preferred over a stray Gmail in the footer
4. Role prefixes ranked: `owner` and `founder` beat `info`

Point 4 matters commercially — `owner@` reaches a decision maker, `info@` reaches
a shared inbox.

Also extracts page title, meta description and body copy for the LLM. Sets
`email_source = website_scrape`.

⚠️ **Pairs responses to businesses by array index.** Safe only because node 11
runs with `alwaysOutputData` + `neverError`. This is the most fragile assumption
in the workflow — change those settings and it silently misaligns.

---

## 13. IF: Email Found?
**Type:** IF (v2.2)

- **true** → Merge Contactable Leads (input 0)
- **false** → Merge All Outcomes as `NO_EMAIL_FOUND`

---

## 14. Merge Contactable Leads
**Type:** Merge (v3, append, 2 inputs)

Rejoins the two contactable paths: scraped-and-found (input 0) and
already-had-an-email (input 1).

---

## 15. Build AI Prompt
**Type:** Code (v2)

Assembles the system and user prompts so the HTTP node stays a dumb transport
rather than a wall of expression syntax.

The system prompt explicitly forbids mentioning ratings or reviews — there is no
review data here, and a model left to its own devices will invent some. Thin
context is told to anchor on category and location instead of guessing.

Demands strict JSON: `{subject, body, angle, pain_points}`.

---

## 16. Gemini: Generate Email
**Type:** HTTP Request (v4.2) · **Credential:** Header Auth · **Cost:** free tier

`POST https://generativelanguage.googleapis.com/v1beta/models/{model}:generateContent`

**Credential setup:** Header Auth, Name = `x-goog-api-key`, Value = key from
aistudio.google.com/apikey. No credit card required.

Uses `responseMimeType: application/json` — this forces structured output at the
API level, which is more reliable than prompt-only JSON instructions.

Batched 2 at a time with a 4s gap to stay inside free-tier rate limits. Raise
`batchInterval` if you see 429s.

---

## 17. Parse AI Response
**Type:** Code (v2)

Defensive parsing in three layers: strip markdown fences → `JSON.parse` → regex
for the first `{...}` block.

Catches `finishReason: MAX_TOKENS` and `promptFeedback.blockReason` **before**
attempting to parse, so a truncated or safety-blocked response fails cleanly.

On any failure, produces a deterministic template email built from real data.
`generated_by` records exactly which path was taken and why — an outage degrades
quality rather than losing leads.

Stores `angle` and `pain_points` separately, which makes the personalisation
auditable: when an email reads badly you can see which detail the model grabbed.

---

## 18. Simulate Outreach Send
**Type:** Code (v2)

**Nothing is sent.** Assembles a real RFC-822 message with proper headers,
including `X-Lead-Engine-Simulated: true`.

Sets `status = EMAIL_QUEUED` and records the email's provenance in the reason
(`osm_tag` vs `website_scrape`).

Going live means swapping this for a Gmail or Send Email node — the message is
already correctly built.

---

## 19. Merge All Outcomes
**Type:** Merge (v3, append, 3 inputs)

Converges all three terminal paths:

| Input | Source |
|---|---|
| 0 | Stage 1 skips |
| 1 | No email found |
| 2 | Queued emails |

---

## 20. Build Sheet Row
**Type:** Code (v2)

Single flattening point. Produces 21 columns, coerces everything to string,
converts `null` to empty string.

**Skipped leads are stored too.** A pipeline that only saves its wins can't tell
you why it stopped finding any.

---

## 21. Google Sheets: Append Leads
**Type:** Google Sheets (v4.5) · **Credential:** Google Sheets OAuth2

One batched append. `onError: continueRegularOutput` so a storage failure doesn't
lose the run summary.

**Setup:** Document by ID, Sheet named `Leads`, Mapping = Map Automatically. The
sheet must have this header row or automatic mapping has nothing to match:

```
run_id  processed_at  place_id  business_name  category  address  website  email
email_source  phone  signal_score  rating  rating_source  status  reason
email_subject  email_body  personalisation_angle  pain_points  generated_by  osm_url
```

---

## 22. Run Summary
**Type:** Code (v2)

Final report: status counts, email-source breakdown (queued leads only), resolved
place name, and confirmation of zero API cost.

Live run output:

```json
{
  "total_processed": 5,
  "emails_queued": 4,
  "email_sources": { "website_scrape": 3, "osm_tag": 1 },
  "counts": { "EMAIL_QUEUED": 4, "NO_EMAIL_FOUND": 1 },
  "api_cost": "GBP 0.00 - Nominatim, Overpass and Gemini free tier"
}
```

---

## Lead statuses

| Status | Meaning |
|---|---|
| `EMAIL_QUEUED` | Qualified, email found, draft written, queued |
| `NO_EMAIL_FOUND` | Qualified but no contact address anywhere |
| `SKIPPED_LOW_SIGNAL` | Listing completeness below threshold |
| `SKIPPED_NO_WEBSITE` | No website and no email on the OSM record |
| `SKIPPED_DUPLICATE` | Same OSM ID already seen this run |

---

## The one honest tradeoff

**OpenStreetMap has no ratings.** There is no free source of Google review data —
that is precisely what Google charges for.

The rating gate is therefore a **listing signal score**, and every stored row
records `rating` as empty with `rating_source` = `"none (OpenStreetMap has no
ratings)"`. The gap is labelled in the data rather than filled with invented
numbers.

The paid variant using Google Places is a drop-in swap: replace nodes 3–6 with a
single Places Text Search call and everything downstream is unchanged.

---

## Testing without spending anything

```bash
cd test && node harness.js
```

61 assertions across every Code node, using a small n8n runtime mock. No n8n
instance, no keys, no network. Covers the category mapping, bbox ordering,
Overpass QL injection, email filtering, mailbox ranking, dead sites, fenced JSON,
safety blocks, truncated responses and column integrity.
