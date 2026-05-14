# Why `fstguardrails` Belongs in Your AI Stack

> A director-of-technology perspective on putting [`jsclosures/fstguardrails`](https://github.com/jsclosures/fstguardrails) in front of (and behind) your LLM calls.

## TL;DR

Every LLM call is an expensive, non-deterministic black box. `fstguardrails` is a **cheap, deterministic, sub-millisecond pre/post filter** that catches the things you should never let an LLM decide on its own. It's a free win on cost, latency, safety, and auditability.

---

## What it is

A Java library built on **Apache Lucene's Finite State Transducer (FST)**.

- Feed it CSVs of phrases — intents, banned terms, product names, SKUs, machine families, PII patterns, competitor names, anything you can list.
- At startup it compiles them into a compact FST (a 168-entry dictionary fits in **~33 KB**).
- At runtime it walks input text in a single linear pass and returns **what matched, where, what type, and the canonical normalized form**.
- No regex. No embeddings. No GPU. No model.
- Ships as a single **~12 MB fat JAR**. Runs as HTTP, REPL, Docker, or — critically — an **MCP server** that Claude Code / agents can call as a tool.

---

## Why it belongs in the AI equation

### 1. Guard rails the LLM can't provide for itself
LLMs are statistical. Eventually they will output something offensive, leak a competitor name, hallucinate a SKU, or miscategorize an intent. An FST gives you a **deterministic, exact-match** layer — pre-prompt and post-generation — that catches policy violations *before* they reach a user. No prompt engineering. No jailbreak surface.

### 2. It's effectively free, latency-wise
Sub-millisecond per document on commodity hardware. You can put it inline in front of every LLM call and the user will not notice. Compare that to "use a smaller LLM as a classifier" — 200–800 ms and unpredictable cost per call.

### 3. It collapses entire LLM use cases into a lookup
Intent routing, entity extraction, brand/product canonicalization, profanity filtering, NER over a known vocabulary — these *look* like AI problems but they're dictionary problems. Every one you move from a model to an FST is:

- ~3 orders of magnitude cheaper
- Auditable (the CSV *is* the policy)
- Versionable in git
- Fixable by a PM, not an ML engineer

### 4. Canonicalization for retrieval and tools
The FST returns a normalized output token (`"Apache Lucene"` → `APACHELUCENE`, `"track my order"` → `STATUS`). That's the missing glue between fuzzy human input and your tool/function-calling layer or your search index.

### 5. It speaks MCP natively
The repo exposes the tagger as a Model Context Protocol tool over stdio. Claude Desktop, Claude Code, or any MCP-aware agent can call `tag` directly — no glue code. Your agents get a deterministic vocabulary check as a first-class tool.

### 6. The data plane stays on your side
No model. No GPU. No third-party API. The dictionaries are your IP and your policy. For regulated industries (health, finance, defense, industrial) this matters more than the speed numbers — air-gapped deployable, every match auditable, rules readable in Excel by your compliance team.

---

## Reference architecture

```text
user input ──► [FST: PII scrub, intent route, profanity] ──► LLM ──► [FST: brand/policy/PII scan] ──► user
                       │                                                    │
                       └──► fast path: known intent → tool call directly ───┘
```

| Stage      | What the FST does                                                                 |
|------------|------------------------------------------------------------------------------------|
| Pre-LLM    | Strip/flag PII, route obvious intents to deterministic handlers, block disallowed terms before they burn a token |
| Post-LLM   | Scan generated text for offensive language, leaked competitors, off-policy product names, hallucinated SKUs |
| In RAG     | Canonicalize entities in both the query and the chunks for higher-precision retrieval |
| In agents  | Expose `tag` over MCP so the agent grounds ambiguous phrases against a controlled vocabulary before acting |

---

## Honest trade-offs

- **Exact match only.** No fuzzy semantics — `"refund please"` won't match `"track my order"`. Pair it with embeddings/LLMs for the long tail; use the FST for the head.
- **Java runtime.** If your stack is fully Node/Python, run it as a sidecar (HTTP or MCP). Both shapes are first-class in the repo.
- **You own the dictionary.** That's a feature for compliance and a cost for maintenance. Plan for someone to own the CSVs the way someone owns feature flags.

---

## Bottom line

Treat LLMs as the **expensive, creative layer** and `fstguardrails` as the **cheap, strict layer** that wraps it. Most "AI" pipelines today route everything through the model because there's no obvious alternative — this gives you the alternative for the 30–60% of traffic that's actually deterministic.

**Lower cost. Lower latency. Higher safety. Full auditability. Native MCP integration.**

A straightforward yes from the tech-leadership chair.

---

## Links

- Repo: https://github.com/jsclosures/fstguardrails
- Built on: [Apache Lucene 9.10 FST](https://lucene.apache.org/)
- Protocol: [Model Context Protocol](https://modelcontextprotocol.io/)