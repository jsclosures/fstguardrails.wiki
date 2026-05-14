# Entity Detection with `fstguardrails` & Coveo Search Context

[![fstguardrails](https://img.shields.io/badge/lib-fstguardrails-2ea44f)](https://github.com/jsclosures/fstguardrails)
[![Coveo](https://img.shields.io/badge/platform-Coveo%20Search%20API-1372ec)](https://docs.coveo.com/)
[![Audience](https://img.shields.io/badge/audience-Coveo%20developers-blueviolet)]()

> **TL;DR** — Run [`jsclosures/fstguardrails`](https://github.com/jsclosures/fstguardrails) in front of the search box to extract entities from the user's query, then forward them as Coveo Search API **`context`** values. The query pipeline reads `$context.*` to filter, boost, route, and personalize results — turning free text into structured intent.

---

## 📚 Table of Contents

- [Overview](#-overview)
- [Why entity detection in the search bar?](#-why-entity-detection-in-the-search-bar)
- [How `fstguardrails` fits in](#-how-fstguardrails-fits-in)
- [The Coveo `context` object](#-the-coveo-context-object)
- [End-to-end flow](#-end-to-end-flow)
- [Implementation](#-implementation)
  - [1. Install & configure](#1-install--configure-fstguardrails)
  - [2. Run detection on the query](#2-run-detection-on-the-query)
  - [3. Inject entities into Coveo `context`](#3-inject-entities-into-coveo-context)
- [Driving the query pipeline with context](#-driving-the-query-pipeline-with-context)
- [Worked example: a B2B parts catalog](#-worked-example-a-b2b-parts-catalog)
- [Operational notes](#-operational-notes)
- [References](#-references)

---

## 🔎 Overview

Coveo's relevance is strong out of the box, but the Search API has no idea **what kind of thing** the user typed. The string `M8 stainless bolt 25mm` is, to Coveo, just five tokens. To your business it is a **product type**, a **material**, and two **dimensions** — three high-signal facets that should drive both filtering and ranking.

`fstguardrails` is a lightweight, browser-friendly entity-detection library built on **finite-state transducers (FSTs)**. It runs in front of the Search API, recognizes the entities you care about, and hands them back as structured data. We then drop that data into the Coveo `context` object so the query pipeline can act on it.

```mermaid
flowchart LR
    A[🔍 Search UI] -- raw query --> B[fstguardrails<br/>entity detector]
    B -- entities --> C[Coveo client<br/>q + context]
    C -- /rest/search/v2 --> D[Query pipeline<br/>rules · ML · ranking]
    D -- relevant results --> A
```

---

## 💡 Why entity detection in the search bar?

Free-text queries hide structure that your index already has as fields. Without entity detection you get three bad options:

| Approach | Problem |
| --- | --- |
| Force users into faceted UI | High friction, kills the natural-language experience |
| Rely on tokenization + ranking | Works for common terms, breaks on SKUs, dimensions, and ambiguous words |
| Train a server-side NLU model | Heavy, slow to iterate, overkill when your vocabulary is bounded |

> [!TIP]
> FST-based detection sits in the sweet spot: **deterministic, fast, runs client-side, and updated by editing a vocabulary file**.

---

## 🧩 How `fstguardrails` fits in

`fstguardrails` is configured with one or more **gazetteers** (vocabularies) per entity type. At query time it scans the user's input and returns matched spans, the entity type, and the canonical value.

A typical detector configuration:

```js
import { createGuardrails } from "fstguardrails";

export const detector = createGuardrails({
  entities: {
    productType: ["bolt", "screw", "washer", "nut", "anchor"],
    material:    ["stainless", "brass", "zinc", "titanium", "nylon"],
    standard:    ["din 933", "iso 4017", "ansi b18.2.1"],
    dimension:   { pattern: /\bM\d+\b|\b\d+(?:\.\d+)?mm\b/i },
  },
  normalize: true,    // lowercase, strip punctuation
  longestMatch: true, // prefer "stainless steel" over "steel"
});
```

<details>
<summary><strong>📥 Sample input & output</strong></summary>

**Input**

```text
M8 stainless bolt 25mm DIN 933
```

**Output**

```json
{
  "query": "M8 stainless bolt 25mm DIN 933",
  "entities": [
    { "type": "dimension",   "value": "M8",        "span": [0, 2] },
    { "type": "material",    "value": "stainless", "span": [3, 12] },
    { "type": "productType", "value": "bolt",      "span": [13, 17] },
    { "type": "dimension",   "value": "25mm",      "span": [18, 22] },
    { "type": "standard",    "value": "din 933",   "span": [23, 30] }
  ]
}
```

</details>

That structured payload is what we forward to Coveo.

---

## 🧠 The Coveo `context` object

The Coveo Search API accepts an arbitrary `context` dictionary on every request:

```http
POST /rest/search/v2
Content-Type: application/json
Authorization: Bearer <token>

{
  "q": "M8 stainless bolt 25mm DIN 933",
  "context": {
    "entity_productType": "bolt",
    "entity_material":    "stainless",
    "entity_standard":    "din 933",
    "entity_dimensions":  ["M8", "25mm"]
  }
}
```

### Properties of `context`

| Property | Behavior |
| --- | --- |
| **Schema** | Free-form key/value pairs — Coveo does not validate. Pick a convention (e.g. `entity_*`) and stick to it. |
| **Reference syntax** | Available throughout the pipeline as `$context.<key>` in rule conditions, ranking expressions, and ML model selection. |
| **Analytics** | Logged with the analytics event — context values appear in Usage Analytics. |
| **Lifecycle** | Per-request. Send it on every search and every facet refresh. |
| **Value types** | Strings, numbers, booleans, or arrays of strings. **Keep keys flat — nested objects are not supported.** |

> [!IMPORTANT]
> Settle on a naming convention **before** you write your first pipeline rule. Renaming context keys later means coordinating client deploys with pipeline rule edits.

---

## 🔁 End-to-end flow

1. **User types** in the search box.
2. **`fstguardrails` runs** locally and produces an entity list.
3. An **adapter function** maps that list to a flat `context` dictionary.
4. **Coveo Headless / search-ui** sends the request with `q` *and* `context`.
5. The **query pipeline** evaluates rules using `$context.*` and rewrites/filters/boosts the query.
6. **Coveo returns results** that already reflect the detected intent.
7. The **analytics event** carries the same context for downstream learning.

---

## 🛠️ Implementation

> The example uses `@coveo/headless`, but the same `context` object works with `coveo-search-ui`, the Atomic components, or a raw `fetch` against `/rest/search/v2`.

### 1. Install & configure `fstguardrails`

```bash
npm install fstguardrails @coveo/headless
```

```js
// src/search/detector.js
import { createGuardrails } from "fstguardrails";

export const detector = createGuardrails({
  entities: {
    productType: ["bolt", "screw", "washer", "nut", "anchor", "rivet"],
    material:    ["stainless", "brass", "zinc", "titanium", "nylon", "carbon steel"],
    standard:    ["din 933", "din 912", "iso 4017", "ansi b18.2.1"],
    dimension:   { pattern: /\bM\d+(?:x\d+)?\b|\b\d+(?:\.\d+)?mm\b/i },
  },
  longestMatch: true,
  normalize: true,
});
```

### 2. Run detection on the query

```js
// src/search/extractContext.js
import { detector } from "./detector.js";

export function extractContext(query) {
  if (!query || !query.trim()) return {};

  const { entities } = detector.detect(query);
  const ctx = {};

  for (const { type, value } of entities) {
    const key = `entity_${type}`;
    if (ctx[key] === undefined) {
      ctx[key] = value;
    } else if (Array.isArray(ctx[key])) {
      ctx[key].push(value);
    } else {
      ctx[key] = [ctx[key], value];
    }
  }

  ctx.entity_count = entities.length;
  return ctx;
}
```

### 3. Inject entities into Coveo `context`

With Coveo Headless, `context` lives in its own controller and is read on every search request:

```js
// src/search/engine.js
import {
  buildSearchEngine,
  buildContext,
  buildSearchBox,
} from "@coveo/headless";
import { extractContext } from "./extractContext.js";

export const engine = buildSearchEngine({
  configuration: {
    organizationId: "myOrg",
    accessToken:    "xx-public-token",
    search: { pipeline: "default", searchHub: "main-site" },
  },
});

export const contextController = buildContext(engine);
export const searchBox          = buildSearchBox(engine);

export function submitSearch(rawQuery) {
  // 1. Run entity detection
  const ctx = extractContext(rawQuery);

  // 2. Replace the context on the engine
  contextController.set(ctx);

  // 3. Update the query and execute
  searchBox.updateText(rawQuery);
  searchBox.submit();
}
```

<details>
<summary><strong>🌐 Raw REST equivalent</strong></summary>

```js
await fetch("https://platform.cloud.coveo.com/rest/search/v2", {
  method: "POST",
  headers: {
    Authorization: `Bearer ${token}`,
    "Content-Type": "application/json",
  },
  body: JSON.stringify({
    q: rawQuery,
    context: extractContext(rawQuery),
  }),
});
```

</details>

---

## 🎛️ Driving the query pipeline with context

Once context is on the request, anything in the Coveo Admin Console that supports rule conditions can read it via `$context.<key>`. The most useful patterns:

### 🔒 Filter rules

Use **hard filters** when an entity is a strong, unambiguous signal — e.g. a recognized product type should restrict the result set to that family.

| Field | Value |
| --- | --- |
| **Condition** | `$context.entity_productType is defined` |
| **Action** | Filter results |
| **Filter** | `@productcategory==$context.entity_productType` |

Multi-valued filter for dimensions (Coveo expands arrays to OR):

| Field | Value |
| --- | --- |
| **Condition** | `$context.entity_dimensions is defined` |
| **Action** | Filter results |
| **Filter** | `@dimension==$context.entity_dimensions` |

### ⚖️ Ranking expressions

For softer signals, **boost rather than filter**. Materials and standards usually fit here — you want matching items at the top, but not at the cost of a great near-match.

| Field | Value |
| --- | --- |
| **Condition** | `$context.entity_material is defined` |
| **Action** | Add ranking expression |
| **Expression** | `@material==$context.entity_material` |
| **Modifier** | `+200` |

> [!TIP]
> Stack multiple ranking expressions for cumulative effect — e.g. material `+200`, standard `+150`, brand `+50`.

### 📌 Featured results, thesaurus & triggers

- **Featured results** — When `$context.entity_standard == "din 933"`, pin the canonical landing page for that standard.
- **Thesaurus** — When `$context.entity_material == "stainless"`, expand the query with `316 304 A2 A4`.
- **Triggers** — Use `notify`, `redirect`, or `execute` triggers to send the user to a category page when a single high-confidence entity (e.g. a SKU pattern) is detected.

### 🤖 ML model selection

Coveo's ML models (ART, Query Suggest, Recommendations) can be conditionally activated:

| Field | Value |
| --- | --- |
| **Condition** | `$context.entity_count >= 2` |
| **Action** | Associate model `multi-entity-art` |

This lets you train and route to specialist models that learn from richer queries, without disturbing the baseline model that handles bare-keyword searches.

---

## 🧪 Worked example: a B2B parts catalog

**User types:** `M8 stainless bolt 25mm DIN 933`

#### 1️⃣ `fstguardrails` returns

```json
[
  { "type": "dimension",   "value": "M8" },
  { "type": "material",    "value": "stainless" },
  { "type": "productType", "value": "bolt" },
  { "type": "dimension",   "value": "25mm" },
  { "type": "standard",    "value": "din 933" }
]
```

#### 2️⃣ Context sent to Coveo

```json
{
  "entity_productType": "bolt",
  "entity_material":    "stainless",
  "entity_standard":    "din 933",
  "entity_dimensions":  ["M8", "25mm"],
  "entity_count":       5
}
```

#### 3️⃣ Pipeline reacts

- 🔒 Filter rule restricts to `@productcategory==bolt`.
- ⚖️ Ranking expression `+200` for `@material==stainless`.
- ⚖️ Ranking expression `+150` for `@standard==din 933`.
- 📌 Featured result pins the **DIN 933** spec page.
- 📊 Trigger sends an analytics custom event `entity_match_full_spec`.

#### 4️⃣ Result

The first three results are **M8 × 25mm DIN 933 stainless bolts** from the user's preferred supplier — instead of a long list of any item containing the words "stainless" or "M8".

---

## ⚙️ Operational notes

> [!NOTE]
> **Keep gazetteers under source control.** Treat the entity vocabulary as code; review changes the same way you review pipeline rules.

> [!WARNING]
> **Version your context keys.** If you rename `entity_productType` → `entity_product_type`, every dependent pipeline rule must update in the same release. Prefix-namespace (`entity_v2_*`) for breaking changes.

- **Don't hide the original query.** Always send the user's raw `q`. Context **augments** relevance; it does not replace lexical matching.
- **Confidence thresholds.** For regex-based entities (dimensions, SKUs), attach a confidence score and skip injection below a threshold.
- **Analytics hygiene.** Because context flows into UA, you can build dashboards on `entity_productType` to see which entity types convert best — and feed that back into the gazetteer.
- **Locales.** Maintain one gazetteer per supported language and pick the detector based on UI locale before extraction.
- **Performance.** `fstguardrails` is `O(n)` over query length. Safe to run on every keystroke for query-as-you-type, but only attach context on submit/auto-search to keep analytics clean.

---

## 🔗 References

- 📦 **fstguardrails** — <https://github.com/jsclosures/fstguardrails>
- 📘 **Coveo Search API – Query Parameters** — <https://docs.coveo.com/en/13/>
- 📘 **Coveo Query Pipeline rules** — <https://docs.coveo.com/en/1450/>
- 📘 **Coveo Headless `Context` controller** — <https://docs.coveo.com/en/headless/latest/reference/search/controllers/context/>
- 📘 **Using `$context` in rule conditions** — <https://docs.coveo.com/en/1961/>

---

<sub>Last updated: May 14, 2026 · Maintained by the Search Platform team</sub>
