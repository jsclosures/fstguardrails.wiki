Audience: Coveo developers integrating client-side entity detection into the Coveo Search API. Goal: Use [jsclosures/fstguardrails](https://github.com/jsclosures/fstguardrails) to detect entities in the user's query and forward them to the Coveo query pipeline through the context payload, so that Coveo rules, ranking, and filtering can react to what the user actually meant.

Table of Contents
[Overview](https://replit.com/@harcortech/AI-For-All#overview)
[Why entity detection in the search bar?](https://replit.com/@harcortech/AI-For-All#why-entity-detection-in-the-search-bar)
[How fstguardrails fits in](https://replit.com/@harcortech/AI-For-All#how-fstguardrails-fits-in)
[The Coveo context object](https://replit.com/@harcortech/AI-For-All#the-coveo-context-object)
[End-to-end flow](https://replit.com/@harcortech/AI-For-All#end-to-end-flow)
[Implementation](https://replit.com/@harcortech/AI-For-All#implementation)
[Install and configure fstguardrails](https://replit.com/@harcortech/AI-For-All#install-and-configure-fstguardrails)
[Run detection on the query](https://replit.com/@harcortech/AI-For-All#run-detection-on-the-query)
[Inject entities into Coveo context](https://replit.com/@harcortech/AI-For-All#inject-entities-into-coveo-context)
[Driving the query pipeline with context](https://replit.com/@harcortech/AI-For-All#driving-the-query-pipeline-with-context)
[Filter rules](https://replit.com/@harcortech/AI-For-All#filter-rules)
[Ranking expressions](https://replit.com/@harcortech/AI-For-All#ranking-expressions)
[Featured results / thesaurus / triggers](https://replit.com/@harcortech/AI-For-All#featured-results--thesaurus--triggers)
[ML model selection](https://replit.com/@harcortech/AI-For-All#ml-model-selection)
[Worked example: a B2B parts catalog](https://replit.com/@harcortech/AI-For-All#worked-example-a-b2b-parts-catalog)
[Operational notes](https://replit.com/@harcortech/AI-For-All#operational-notes)
[References](https://replit.com/@harcortech/AI-For-All#references)
Overview
Coveo's relevance is great out of the box, but the Search API has no idea what kind of thing the user typed. The string "M8 stainless bolt 25mm" is, to Coveo, just five tokens. To your business it is a product type, a material, and a dimension — three high-signal facets that should drive both filtering and ranking.

fstguardrails is a lightweight, browser-friendly entity-detection library built on finite-state transducers (FSTs). It runs in front of the Search API, recognizes the entities you care about, and hands them back as structured data. We then drop that data into the Coveo context object so the query pipeline can act on it.

┌────────────┐   query    ┌──────────────────┐   entities    ┌──────────────────┐
│  Search UI │──────────▶│  fstguardrails   │──────────────▶│  Coveo client    │
└────────────┘            └──────────────────┘               │  context: { … }  │
                                                             └────────┬─────────┘
                                                                      │ /rest/search
                                                                      ▼
                                                              ┌──────────────────┐
                                                              │  Query pipeline  │
                                                              │  (rules, ML, …)  │
                                                              └──────────────────┘

Why entity detection in the search bar?
Free-text queries hide structure that your index already has as fields. Without entity detection you get three bad options:

Force users into faceted UI — high friction, kills the natural-language experience.
Rely on tokenization + ranking — works for common terms, breaks on SKUs, dimensions, model numbers, and ambiguous words.
Train a server-side NLU model — heavy, slow to iterate, and overkill when your entity vocabulary is bounded.
FST-based detection sits in the sweet spot: deterministic, fast, runs client-side, and is easy to update by editing a vocabulary file.

How fstguardrails fits in
fstguardrails is configured with one or more gazetteers (vocabularies) per entity type. At query time it scans the user's input, returns the matched spans, the entity type, and the canonical value.

A typical detector configuration looks like:

import { createGuardrails } from "fstguardrails";
export const detector = createGuardrails({
  entities: {
    productType: ["bolt", "screw", "washer", "nut", "anchor"],
    material:    ["stainless", "brass", "zinc", "titanium", "nylon"],
    standard:    ["din 933", "iso 4017", "ansi b18.2.1"],
    dimension:   { pattern: /\bM\d+\b|\b\d+(?:\.\d+)?mm\b/i }
  },
  normalize: true,        // lowercase, strip punctuation
  longestMatch: true      // prefer "stainless steel" over "steel"
});

For an input like "M8 stainless bolt 25mm DIN 933" the detector returns:

{
  "query": "M8 stainless bolt 25mm DIN 933",
  "entities": [
    { "type": "dimension",   "value": "M8",      "span": [0, 2] },
    { "type": "material",    "value": "stainless", "span": [3, 12] },
    { "type": "productType", "value": "bolt",    "span": [13, 17] },
    { "type": "dimension",   "value": "25mm",    "span": [18, 22] },
    { "type": "standard",    "value": "din 933", "span": [23, 30] }
  ]
}

That structured payload is what we'll forward to Coveo.

The Coveo context object
The Coveo Search API accepts an arbitrary context dictionary on every request:

POST /rest/search/v2
{
  "q": "M8 stainless bolt 25mm DIN 933",
  "context": {
    "entity_productType": "bolt",
    "entity_material":    "stainless",
    "entity_standard":    "din 933",
    "entity_dimensions":  ["M8", "25mm"]
  }
}

Properties of context:

Free-form key/value pairs — Coveo does not validate the schema. Pick a naming convention (entity_* is recommended) and stick to it.
Available throughout the query pipeline — referenced as $context.<key> in rule conditions, ranking expressions, and ML model selection.
Logged with the analytics event — context values appear in Usage Analytics, so you can later see which entities drove which clicks.
Per-request — context is not session state. Send it on every search and every facet refresh.
Values can be strings, numbers, booleans, or arrays of strings. Keep them flat — nested objects are not supported.

End-to-end flow
User types in the search box.
fstguardrails runs locally and produces an entity list.
Adapter function maps that list to a flat context dictionary.
Coveo headless / search-ui sends the request with q and context.
Query pipeline evaluates rules using $context.* and rewrites/filters/boosts the query.
Coveo returns results that already reflect the detected intent.
Analytics event carries the same context for downstream learning.
Implementation
The example uses @coveo/headless, but the same context object works with coveo-search-ui, the Atomic components, or a raw fetch against /rest/search/v2.

Install and configure fstguardrails
npm install fstguardrails @coveo/headless

// src/search/detector.js
import { createGuardrails } from "fstguardrails";
export const detector = createGuardrails({
  entities: {
    productType: ["bolt", "screw", "washer", "nut", "anchor", "rivet"],
    material:    ["stainless", "brass", "zinc", "titanium", "nylon", "carbon steel"],
    standard:    ["din 933", "din 912", "iso 4017", "ansi b18.2.1"],
    dimension:   { pattern: /\bM\d+(?:x\d+)?\b|\b\d+(?:\.\d+)?mm\b/i }
  },
  longestMatch: true,
  normalize: true
});

Run detection on the query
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

Inject entities into Coveo context
With Coveo Headless, context lives in its own controller and is read on every search request:

// src/search/engine.js
import {
  buildSearchEngine,
  buildContext,
  buildSearchBox,
  loadSearchActions
} from "@coveo/headless";
import { extractContext } from "./extractContext.js";
export const engine = buildSearchEngine({
  configuration: {
    organizationId: "myOrg",
    accessToken:    "xx-public-token",
    search: { pipeline: "default", searchHub: "main-site" }
  }
});
export const contextController = buildContext(engine);
export const searchBox          = buildSearchBox(engine);
const { executeSearch } = loadSearchActions(engine);
export function submitSearch(rawQuery) {
  // 1. Run entity detection
  const ctx = extractContext(rawQuery);
  // 2. Replace the context on the engine
  contextController.set(ctx);
  // 3. Update the query and execute
  searchBox.updateText(rawQuery);
  searchBox.submit();
  // (or: engine.dispatch(executeSearch({ legacy: …, next: … })))
}

For raw REST callers, just include context in the body:

await fetch("https://platform.cloud.coveo.com/rest/search/v2", {
  method: "POST",
  headers: { Authorization: `Bearer ${token}`, "Content-Type": "application/json" },
  body: JSON.stringify({
    q: rawQuery,
    context: extractContext(rawQuery)
  })
});

Driving the query pipeline with context
Once context is on the request, anything in the Coveo Admin Console that supports rule conditions can read it via $context.<key>. Below are the most useful patterns.

Filter rules
Hard filters are appropriate when an entity is a strong, unambiguous signal — for example, a recognized product type should restrict the result set to that product family.

Condition: $context.entity_productType is defined Action: Filter results Filter: @productcategory==$context.entity_productType

Multi-valued filter for dimensions:

Condition: $context.entity_dimensions is defined Action: Filter results Filter: @dimension==$context.entity_dimensions (Coveo expands arrays to OR)

Ranking expressions
For softer signals, boost rather than filter. Materials and standards usually fall into this bucket — you want matching items at the top, but you don't want to drop a great near-match.

Condition: $context.entity_material is defined Action: Add ranking expression Expression: @material==$context.entity_material Modifier: +200

You can stack multiple ranking expressions for cumulative effect.

Featured results / thesaurus / triggers
Featured results: When $context.entity_standard == "din 933", pin the canonical landing page for that standard.
Thesaurus: When $context.entity_material == "stainless", expand the query with 316 304 A2 A4.
Triggers: Use notify, redirect, or execute triggers to send the user to a dedicated category page when a single high-confidence entity is detected (e.g., a SKU pattern).
ML model selection
Coveo's ML models (ART, Query Suggest, Recommendations) can be conditionally activated:

Condition: $context.entity_count >= 2 Action: Associate model multi-entity-art

This lets you train and route to specialist models that learn from richer queries, without disturbing the baseline model that handles bare keyword searches.

Worked example: a B2B parts catalog
User types: M8 stainless bolt 25mm DIN 933

fstguardrails returns:

[
  {"type":"dimension","value":"M8"},
  {"type":"material","value":"stainless"},
  {"type":"productType","value":"bolt"},
  {"type":"dimension","value":"25mm"},
  {"type":"standard","value":"din 933"}
]

Context sent to Coveo:

{
  "entity_productType": "bolt",
  "entity_material":    "stainless",
  "entity_standard":    "din 933",
  "entity_dimensions":  ["M8", "25mm"],
  "entity_count":       5
}

Pipeline reacts:

Filter rule restricts to @productcategory==bolt.
Ranking expression +200 for @material==stainless.
Ranking expression +150 for @standard==din 933.
Featured result pins the DIN 933 spec page.
Trigger sends an analytics custom event entity_match_full_spec.
Result: The first three results are M8 × 25mm DIN 933 stainless bolts from the user's preferred supplier, instead of a long list of any bolt that contains the words "stainless" or "M8".

Operational notes
Keep gazetteers under source control. Treat the entity vocabulary as code; review changes the same way you review pipeline rules.
Version your context keys. If you rename entity_productType to entity_product_type, every dependent pipeline rule must be updated in the same release. Prefix-namespace (entity_v2_*) when doing breaking changes.
Don't hide the original query. Always send the user's raw q. Context augments relevance; it does not replace lexical matching.
Confidence thresholds. For regex-based entities (dimensions, SKUs) consider attaching a confidence score and skipping injection below a threshold.
Analytics hygiene. Because context flows into UA, you can build dashboards on entity_productType to see which entity types convert best — and feed that back into the gazetteer.
Locales. Maintain one gazetteer per supported language, and pick the detector based on the UI locale before extraction.
Performance. fstguardrails is O(n) over the query length. It is safe to run on every keystroke for query-as-you-type, but only attach context on submit/auto-search to keep analytics clean.
References
fstguardrails: https://github.com/jsclosures/fstguardrails
Coveo Search API — Query Parameters: https://docs.coveo.com/en/13/
Coveo Query Pipeline rules: https://docs.coveo.com/en/1450/
Coveo Headless Context controller: https://docs.coveo.com/en/headless/latest/reference/search/controllers/context/
Using $context in rule conditions: https://docs.coveo.com/en/1961/Entity Detection with fstguardrails and Coveo Search API Context
Audience: Coveo developers integrating client-side entity detection into the Coveo Search API. Goal: Use [jsclosures/fstguardrails](https://github.com/jsclosures/fstguardrails) to detect entities in the user's query and forward them to the Coveo query pipeline through the context payload, so that Coveo rules, ranking, and filtering can react to what the user actually meant.

Table of Contents
[Overview](https://replit.com/@harcortech/AI-For-All#overview)
[Why entity detection in the search bar?](https://replit.com/@harcortech/AI-For-All#why-entity-detection-in-the-search-bar)
[How fstguardrails fits in](https://replit.com/@harcortech/AI-For-All#how-fstguardrails-fits-in)
[The Coveo context object](https://replit.com/@harcortech/AI-For-All#the-coveo-context-object)
[End-to-end flow](https://replit.com/@harcortech/AI-For-All#end-to-end-flow)
[Implementation](https://replit.com/@harcortech/AI-For-All#implementation)
[Install and configure fstguardrails](https://replit.com/@harcortech/AI-For-All#install-and-configure-fstguardrails)
[Run detection on the query](https://replit.com/@harcortech/AI-For-All#run-detection-on-the-query)
[Inject entities into Coveo context](https://replit.com/@harcortech/AI-For-All#inject-entities-into-coveo-context)
[Driving the query pipeline with context](https://replit.com/@harcortech/AI-For-All#driving-the-query-pipeline-with-context)
[Filter rules](https://replit.com/@harcortech/AI-For-All#filter-rules)
[Ranking expressions](https://replit.com/@harcortech/AI-For-All#ranking-expressions)
[Featured results / thesaurus / triggers](https://replit.com/@harcortech/AI-For-All#featured-results--thesaurus--triggers)
[ML model selection](https://replit.com/@harcortech/AI-For-All#ml-model-selection)
[Worked example: a B2B parts catalog](https://replit.com/@harcortech/AI-For-All#worked-example-a-b2b-parts-catalog)
[Operational notes](https://replit.com/@harcortech/AI-For-All#operational-notes)
[References](https://replit.com/@harcortech/AI-For-All#references)
Overview
Coveo's relevance is great out of the box, but the Search API has no idea what kind of thing the user typed. The string "M8 stainless bolt 25mm" is, to Coveo, just five tokens. To your business it is a product type, a material, and a dimension — three high-signal facets that should drive both filtering and ranking.

fstguardrails is a lightweight, browser-friendly entity-detection library built on finite-state transducers (FSTs). It runs in front of the Search API, recognizes the entities you care about, and hands them back as structured data. We then drop that data into the Coveo context object so the query pipeline can act on it.

┌────────────┐   query    ┌──────────────────┐   entities    ┌──────────────────┐
│  Search UI │──────────▶│  fstguardrails   │──────────────▶│  Coveo client    │
└────────────┘            └──────────────────┘               │  context: { … }  │
                                                             └────────┬─────────┘
                                                                      │ /rest/search
                                                                      ▼
                                                              ┌──────────────────┐
                                                              │  Query pipeline  │
                                                              │  (rules, ML, …)  │
                                                              └──────────────────┘

Why entity detection in the search bar?
Free-text queries hide structure that your index already has as fields. Without entity detection you get three bad options:

Force users into faceted UI — high friction, kills the natural-language experience.
Rely on tokenization + ranking — works for common terms, breaks on SKUs, dimensions, model numbers, and ambiguous words.
Train a server-side NLU model — heavy, slow to iterate, and overkill when your entity vocabulary is bounded.
FST-based detection sits in the sweet spot: deterministic, fast, runs client-side, and is easy to update by editing a vocabulary file.

How fstguardrails fits in
fstguardrails is configured with one or more gazetteers (vocabularies) per entity type. At query time it scans the user's input, returns the matched spans, the entity type, and the canonical value.

A typical detector configuration looks like:

import { createGuardrails } from "fstguardrails";
export const detector = createGuardrails({
  entities: {
    productType: ["bolt", "screw", "washer", "nut", "anchor"],
    material:    ["stainless", "brass", "zinc", "titanium", "nylon"],
    standard:    ["din 933", "iso 4017", "ansi b18.2.1"],
    dimension:   { pattern: /\bM\d+\b|\b\d+(?:\.\d+)?mm\b/i }
  },
  normalize: true,        // lowercase, strip punctuation
  longestMatch: true      // prefer "stainless steel" over "steel"
});

For an input like "M8 stainless bolt 25mm DIN 933" the detector returns:

{
  "query": "M8 stainless bolt 25mm DIN 933",
  "entities": [
    { "type": "dimension",   "value": "M8",      "span": [0, 2] },
    { "type": "material",    "value": "stainless", "span": [3, 12] },
    { "type": "productType", "value": "bolt",    "span": [13, 17] },
    { "type": "dimension",   "value": "25mm",    "span": [18, 22] },
    { "type": "standard",    "value": "din 933", "span": [23, 30] }
  ]
}

That structured payload is what we'll forward to Coveo.

The Coveo context object
The Coveo Search API accepts an arbitrary context dictionary on every request:

POST /rest/search/v2
{
  "q": "M8 stainless bolt 25mm DIN 933",
  "context": {
    "entity_productType": "bolt",
    "entity_material":    "stainless",
    "entity_standard":    "din 933",
    "entity_dimensions":  ["M8", "25mm"]
  }
}

Properties of context:

Free-form key/value pairs — Coveo does not validate the schema. Pick a naming convention (entity_* is recommended) and stick to it.
Available throughout the query pipeline — referenced as $context.<key> in rule conditions, ranking expressions, and ML model selection.
Logged with the analytics event — context values appear in Usage Analytics, so you can later see which entities drove which clicks.
Per-request — context is not session state. Send it on every search and every facet refresh.
Values can be strings, numbers, booleans, or arrays of strings. Keep them flat — nested objects are not supported.

End-to-end flow
User types in the search box.
fstguardrails runs locally and produces an entity list.
Adapter function maps that list to a flat context dictionary.
Coveo headless / search-ui sends the request with q and context.
Query pipeline evaluates rules using $context.* and rewrites/filters/boosts the query.
Coveo returns results that already reflect the detected intent.
Analytics event carries the same context for downstream learning.
Implementation
The example uses @coveo/headless, but the same context object works with coveo-search-ui, the Atomic components, or a raw fetch against /rest/search/v2.

Install and configure fstguardrails
npm install fstguardrails @coveo/headless

// src/search/detector.js
import { createGuardrails } from "fstguardrails";
export const detector = createGuardrails({
  entities: {
    productType: ["bolt", "screw", "washer", "nut", "anchor", "rivet"],
    material:    ["stainless", "brass", "zinc", "titanium", "nylon", "carbon steel"],
    standard:    ["din 933", "din 912", "iso 4017", "ansi b18.2.1"],
    dimension:   { pattern: /\bM\d+(?:x\d+)?\b|\b\d+(?:\.\d+)?mm\b/i }
  },
  longestMatch: true,
  normalize: true
});

Run detection on the query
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

Inject entities into Coveo context
With Coveo Headless, context lives in its own controller and is read on every search request:

// src/search/engine.js
import {
  buildSearchEngine,
  buildContext,
  buildSearchBox,
  loadSearchActions
} from "@coveo/headless";
import { extractContext } from "./extractContext.js";
export const engine = buildSearchEngine({
  configuration: {
    organizationId: "myOrg",
    accessToken:    "xx-public-token",
    search: { pipeline: "default", searchHub: "main-site" }
  }
});
export const contextController = buildContext(engine);
export const searchBox          = buildSearchBox(engine);
const { executeSearch } = loadSearchActions(engine);
export function submitSearch(rawQuery) {
  // 1. Run entity detection
  const ctx = extractContext(rawQuery);
  // 2. Replace the context on the engine
  contextController.set(ctx);
  // 3. Update the query and execute
  searchBox.updateText(rawQuery);
  searchBox.submit();
  // (or: engine.dispatch(executeSearch({ legacy: …, next: … })))
}

For raw REST callers, just include context in the body:

await fetch("https://platform.cloud.coveo.com/rest/search/v2", {
  method: "POST",
  headers: { Authorization: `Bearer ${token}`, "Content-Type": "application/json" },
  body: JSON.stringify({
    q: rawQuery,
    context: extractContext(rawQuery)
  })
});

Driving the query pipeline with context
Once context is on the request, anything in the Coveo Admin Console that supports rule conditions can read it via $context.<key>. Below are the most useful patterns.

Filter rules
Hard filters are appropriate when an entity is a strong, unambiguous signal — for example, a recognized product type should restrict the result set to that product family.

Condition: $context.entity_productType is defined Action: Filter results Filter: @productcategory==$context.entity_productType

Multi-valued filter for dimensions:

Condition: $context.entity_dimensions is defined Action: Filter results Filter: @dimension==$context.entity_dimensions (Coveo expands arrays to OR)

Ranking expressions
For softer signals, boost rather than filter. Materials and standards usually fall into this bucket — you want matching items at the top, but you don't want to drop a great near-match.

Condition: $context.entity_material is defined Action: Add ranking expression Expression: @material==$context.entity_material Modifier: +200

You can stack multiple ranking expressions for cumulative effect.

Featured results / thesaurus / triggers
Featured results: When $context.entity_standard == "din 933", pin the canonical landing page for that standard.
Thesaurus: When $context.entity_material == "stainless", expand the query with 316 304 A2 A4.
Triggers: Use notify, redirect, or execute triggers to send the user to a dedicated category page when a single high-confidence entity is detected (e.g., a SKU pattern).
ML model selection
Coveo's ML models (ART, Query Suggest, Recommendations) can be conditionally activated:

Condition: $context.entity_count >= 2 Action: Associate model multi-entity-art

This lets you train and route to specialist models that learn from richer queries, without disturbing the baseline model that handles bare keyword searches.

Worked example: a B2B parts catalog
User types: M8 stainless bolt 25mm DIN 933

fstguardrails returns:

[
  {"type":"dimension","value":"M8"},
  {"type":"material","value":"stainless"},
  {"type":"productType","value":"bolt"},
  {"type":"dimension","value":"25mm"},
  {"type":"standard","value":"din 933"}
]

Context sent to Coveo:

{
  "entity_productType": "bolt",
  "entity_material":    "stainless",
  "entity_standard":    "din 933",
  "entity_dimensions":  ["M8", "25mm"],
  "entity_count":       5
}

Pipeline reacts:

Filter rule restricts to @productcategory==bolt.
Ranking expression +200 for @material==stainless.
Ranking expression +150 for @standard==din 933.
Featured result pins the DIN 933 spec page.
Trigger sends an analytics custom event entity_match_full_spec.
Result: The first three results are M8 × 25mm DIN 933 stainless bolts from the user's preferred supplier, instead of a long list of any bolt that contains the words "stainless" or "M8".

Operational notes
Keep gazetteers under source control. Treat the entity vocabulary as code; review changes the same way you review pipeline rules.
Version your context keys. If you rename entity_productType to entity_product_type, every dependent pipeline rule must be updated in the same release. Prefix-namespace (entity_v2_*) when doing breaking changes.
Don't hide the original query. Always send the user's raw q. Context augments relevance; it does not replace lexical matching.
Confidence thresholds. For regex-based entities (dimensions, SKUs) consider attaching a confidence score and skipping injection below a threshold.
Analytics hygiene. Because context flows into UA, you can build dashboards on entity_productType to see which entity types convert best — and feed that back into the gazetteer.
Locales. Maintain one gazetteer per supported language, and pick the detector based on the UI locale before extraction.
Performance. fstguardrails is O(n) over the query length. It is safe to run on every keystroke for query-as-you-type, but only attach context on submit/auto-search to keep analytics clean.
References
fstguardrails: https://github.com/jsclosures/fstguardrails
Coveo Search API — Query Parameters: https://docs.coveo.com/en/13/
Coveo Query Pipeline rules: https://docs.coveo.com/en/1450/
Coveo Headless Context controller: https://docs.coveo.com/en/headless/latest/reference/search/controllers/context/
Using $context in rule conditions: https://docs.coveo.com/en/1961/