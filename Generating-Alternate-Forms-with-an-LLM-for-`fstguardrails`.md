# Generating Alternate Forms with an LLM for `fstguardrails`

**Library:** [`jsclosures/fstguardrails`](https://github.com/jsclosures/fstguardrails) · **Engine:** [Apache Solr](https://solr.apache.org/) · **Audience:** Search engineers

> **TL;DR** — A Solr engineer's playbook for using an LLM to expand a small "seed" vocabulary into a rich gazetteer of **alternate forms** (synonyms, abbreviations, plurals, misspellings, locale variants) that [`jsclosures/fstguardrails`](https://github.com/jsclosures/fstguardrails) can compile into an FST. The same generated list doubles as a Solr `synonyms.txt`, so query-time recall in Solr and entity recognition in your client stay in lockstep.

---

## 📚 Table of Contents

- [Why alternate forms matter](#-why-alternate-forms-matter)
- [What counts as an "alternate form"?](#-what-counts-as-an-alternate-form)
- [Workflow overview](#-workflow-overview)
- [Step 1 — Curate seed terms](#1️⃣-step-1--curate-seed-terms)
- [Step 2 — Prompt the LLM](#2️⃣-step-2--prompt-the-llm)
- [Step 3 — Validate & dedupe](#3️⃣-step-3--validate--dedupe)
- [Step 4 — Load into `fstguardrails`](#4️⃣-step-4--load-into-fstguardrails)
- [Step 5 — Mirror into Solr `synonyms.txt`](#5️⃣-step-5--mirror-into-solr-synonymstxt)
- [End-to-end script](#-end-to-end-script)
- [Quality & governance](#-quality--governance)
- [References](#-references)

---

## 🎯 Why alternate forms matter

Both Solr and `fstguardrails` are **string-matching engines** at heart. Solr matches tokens against an inverted index; `fstguardrails` matches spans against a finite-state transducer. Neither knows that **"refrigerator," "fridge," "refridgerator," and "ref"** are the same thing.

Traditionally a search engineer hand-curates a `synonyms.txt`. That's:

- ⏳ Slow — hundreds of terms × dozens of variants each.
- 🕳️ Incomplete — you don't know what users actually type until they don't find anything.
- 🌍 Locale-blind — UK/US/AU spellings, transliterations, and industry slang get missed.

An LLM is excellent at the **"give me 30 ways someone might write X"** task. Treat it as a junior linguist that produces a draft you then review, dedupe, and ship.

> [!TIP]
> Generated alternates feed **two** consumers from one source of truth: the FST gazetteer (recognition) **and** Solr `synonyms.txt` (retrieval). Keep them in sync via codegen, not copy-paste.

---

## 🧬 What counts as an "alternate form"?

| Category | Example (canonical → alternates) |
| --- | --- |
| **Synonyms** | `refrigerator` → `fridge`, `icebox`, `cooler` |
| **Abbreviations / acronyms** | `stainless steel` → `SS`, `s/s`, `ss316` |
| **Plurals & inflections** | `bolt` → `bolts`, `bolting` |
| **Common misspellings** | `refrigerator` → `refridgerator`, `refrigirator` |
| **Locale variants** | `aluminum` → `aluminium`; `tire` → `tyre` |
| **Industry slang / jargon** | `hex cap screw` → `tap bolt`, `cap bolt` |
| **Punctuation / spacing** | `M8x25` → `M8 x 25`, `M8-25`, `M 8 x 25mm` |
| **Translation / transliteration** | `tornillo` (es), `vis` (fr) for `screw` |

> [!WARNING]
> Not every alternate is safe. A **misspelling of one canonical term may be a valid spelling of another** (`led` lamp vs. `lead` metal). Always review.

---

## 🔄 Workflow overview

```mermaid
flowchart LR
    A[📋 Seed terms<br/>YAML / CSV] --> B[🤖 LLM prompt<br/>per canonical term]
    B --> C[🧪 Validate & dedupe<br/>schema + filters]
    C --> D[💾 alternates.json]
    D --> E1[fstguardrails<br/>gazetteer]
    D --> E2[Solr<br/>synonyms.txt]
    E1 --> F[🔍 Client-side<br/>entity detection]
    E2 --> G[🗂️ Server-side<br/>recall expansion]
```

Single source of truth → two compiled artifacts → consistent behavior on the client and the server.

---

### 1️⃣ Step 1 — Curate seed terms

Start with a small, **high-confidence** YAML file. One entry per canonical concept.

```yaml
# seeds/products.yaml
- canonical: bolt
  type: productType
  hint: "fastener with external threads, used with a nut"
- canonical: stainless steel
  type: material
  hint: "corrosion-resistant steel alloy; common grades 304/316"
- canonical: refrigerator
  type: applianceType
  hint: "household appliance for cooling food"
```

The `hint` field is critical: it disambiguates the term for the LLM (`bolt` could be a fastener, a fabric roll, or lightning).

---

### 2️⃣ Step 2 — Prompt the LLM

Use a **structured-output** prompt and request strict JSON. Keep instructions tight and label each alternate by category — this lets you weight them differently downstream.

```text
SYSTEM
You are a search-domain linguist generating alternate surface forms
for a search gazetteer. Return JSON only. No prose.

USER
Canonical term: "{{canonical}}"
Domain hint:    "{{hint}}"
Locales:        ["en-US", "en-GB"]

Produce up to 30 alternate forms a user might type when searching for
this concept. For each alternate, return:
- "form": the surface string (lowercase, normalized whitespace)
- "kind": one of [synonym, abbreviation, plural, misspelling,
                  locale, slang, punctuation, translation]
- "confidence": 0.0–1.0

Rules:
- Do NOT include the canonical itself.
- Do NOT include forms that are valid surface forms of a different
  common concept (e.g. "lead" for "led").
- Prefer forms you have actually seen in product catalogs, support
  tickets, or web search logs.

Return: { "alternates": [ {form, kind, confidence}, ... ] }
```

Sample response for `bolt` / `productType`:

```json
{
  "alternates": [
    { "form": "bolts",        "kind": "plural",       "confidence": 0.99 },
    { "form": "hex bolt",     "kind": "synonym",      "confidence": 0.92 },
    { "form": "cap screw",    "kind": "synonym",      "confidence": 0.85 },
    { "form": "machine bolt", "kind": "synonym",      "confidence": 0.80 },
    { "form": "blot",         "kind": "misspelling",  "confidence": 0.55 }
  ]
}
```

> [!IMPORTANT]
> **Always pin the model and temperature** (e.g. `temperature: 0.2`) in your generation script. Reproducibility is what makes this safe to put in CI.

---

### 3️⃣ Step 3 — Validate & dedupe

Treat the LLM output as untrusted input. Run a deterministic post-process before anything reaches an FST.

```js
// scripts/validateAlternates.js
import { z } from "zod";

const Alternate = z.object({
  form: z.string().min(1).max(64).regex(/^[\p{L}\p{N}\s\-./]+$/u),
  kind: z.enum([
    "synonym", "abbreviation", "plural", "misspelling",
    "locale", "slang", "punctuation", "translation",
  ]),
  confidence: z.number().min(0).max(1),
});

export function clean(canonical, raw, { minConfidence = 0.6 } = {}) {
  const seen = new Set([canonical.toLowerCase()]);
  return raw
    .map(a => Alternate.safeParse(a))
    .filter(r => r.success)
    .map(r => ({ ...r.data, form: r.data.form.toLowerCase().trim() }))
    .filter(a => a.confidence >= minConfidence)
    .filter(a => {
      if (seen.has(a.form)) return false;
      seen.add(a.form);
      return true;
    });
}
```

Recommended filters:

- **Schema-validate** every record (Zod, JSON Schema, Pydantic).
- **Drop low-confidence** items below a threshold (start at `0.6`).
- **Dedupe** against the canonical and previously generated alternates.
- **Ban-list collisions** — maintain a small `bans.txt` of strings that must never become an alternate (e.g. competitor names, profanity, ambiguous homographs).
- **Length sanity** — reject single characters and >64-char strings.

---

### 4️⃣ Step 4 — Load into `fstguardrails`

`fstguardrails` accepts either a flat array of strings or a `{ canonical, aliases }` shape. The latter preserves the canonical, which is what you want when the detector returns hits to your application.

```js
// src/search/buildDetector.js
import { createGuardrails } from "fstguardrails";
import alternates from "../../data/alternates.json" assert { type: "json" };

// alternates.json shape:
// {
//   "productType": [
//     { "canonical": "bolt", "aliases": ["bolts", "hex bolt", "cap screw"] },
//     ...
//   ],
//   "material":    [ ... ]
// }

const entities = Object.fromEntries(
  Object.entries(alternates).map(([type, entries]) => [
    type,
    entries.flatMap(e => [
      { surface: e.canonical, value: e.canonical },
      ...e.aliases.map(a => ({ surface: a, value: e.canonical })),
    ]),
  ]),
);

export const detector = createGuardrails({
  entities,
  longestMatch: true,
  normalize: true,
});
```

Now `detector.detect("i need a hex bolt")` returns the **canonical** `"bolt"`, regardless of which surface form the user typed.

---

### 5️⃣ Step 5 — Mirror into Solr `synonyms.txt`

The same `alternates.json` compiles cleanly into a Solr synonyms file. Use **explicit (one-way) mapping** so query-time expansion always reduces to the canonical:

```text
# managed-schema → SynonymGraphFilterFactory(synonyms="synonyms.txt", expand=false)
bolts, hex bolt, cap screw, machine bolt => bolt
fridge, icebox, refridgerator            => refrigerator
ss, s/s, ss316                           => stainless steel
```

A tiny generator:

```js
// scripts/buildSynonymsTxt.js
import fs from "node:fs";
import alternates from "../data/alternates.json" assert { type: "json" };

const lines = [];
for (const entries of Object.values(alternates)) {
  for (const { canonical, aliases } of entries) {
    if (!aliases.length) continue;
    lines.push(`${aliases.join(", ")} => ${canonical}`);
  }
}
fs.writeFileSync("solr/conf/synonyms.txt", lines.join("\n") + "\n");
```

> [!NOTE]
> Use `SynonymGraphFilterFactory` (not the deprecated `SynonymFilterFactory`) at **query time** with `expand=false` for one-way reductions. Index-time synonyms are harder to evolve because every change requires a reindex.

---

## 🧰 End-to-end script

A single command regenerates everything from the seeds:

```bash
node scripts/generateAlternates.js \
  --seeds seeds/products.yaml \
  --out   data/alternates.json \
  --model gpt-4o-mini \
  --min-confidence 0.6
node scripts/buildSynonymsTxt.js
```

```js
// scripts/generateAlternates.js
import fs from "node:fs/promises";
import yaml from "js-yaml";
import OpenAI from "openai";
import { clean } from "./validateAlternates.js";

const client = new OpenAI();
const seeds = yaml.load(await fs.readFile("seeds/products.yaml", "utf8"));

const out = {};
for (const { canonical, type, hint } of seeds) {
  const resp = await client.chat.completions.create({
    model: "gpt-4o-mini",
    temperature: 0.2,
    response_format: { type: "json_object" },
    messages: [
      { role: "system", content: SYSTEM_PROMPT },
      { role: "user",   content: userPrompt({ canonical, hint }) },
    ],
  });
  const { alternates } = JSON.parse(resp.choices[0].message.content);
  const aliases = clean(canonical, alternates).map(a => a.form);
  (out[type] ??= []).push({ canonical, aliases });
}

await fs.writeFile("data/alternates.json", JSON.stringify(out, null, 2));
```

Wire both scripts into CI so every PR that edits `seeds/` regenerates `alternates.json` and `synonyms.txt`, then runs your relevance regression suite.

---

## ✅ Quality & governance

> [!IMPORTANT]
> The LLM is a draft author, **not** the publisher. Every alternate that ships to production should pass through automated checks **and** human review for new canonicals.

A practical checklist:

- [ ] **Pin model + temperature** — record both in the generated file's header.
- [ ] **Diff review** — surface adds/removes per canonical in PRs.
- [ ] **Relevance regression** — run a fixed query set against Solr (or your search stack) and fail the build if MRR/recall@10 drops.
- [ ] **Homograph guard** — maintain a global ban-list and a per-canonical "blocked aliases" list.
- [ ] **Locale review** — translations should be reviewed by a native speaker before promotion.
- [ ] **Periodic refresh** — re-run generation quarterly or when the product catalog changes materially.
- [ ] **Telemetry loop** — feed zero-result and low-CTR queries from production back into the seeds file as new canonicals or hints.

---

## 🔗 References

- 📦 **fstguardrails** — <https://github.com/jsclosures/fstguardrails>
- 📘 **Solr `SynonymGraphFilterFactory`** — <https://solr.apache.org/guide/solr/latest/indexing-guide/filters.html#synonym-graph-filter>
- 📘 **Solr Analysis Screen (debug your synonyms)** — <https://solr.apache.org/guide/solr/latest/getting-started/solr-admin-ui.html#analysis-screen>
- 📘 **OpenAI Structured Outputs** — <https://platform.openai.com/docs/guides/structured-outputs>
- 📘 **Anthropic Tool Use / JSON mode** — <https://docs.anthropic.com/en/docs/build-with-claude/tool-use>

---

<sub>Last updated: May 14, 2026 · Maintained by the Search Platform team</sub>
