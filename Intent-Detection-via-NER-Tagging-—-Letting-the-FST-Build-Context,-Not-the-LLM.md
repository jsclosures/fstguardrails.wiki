# Intent Detection via NER Tagging — Letting the FST Build Context, Not the LLM

> Using FSTGuardrails as a Named-Entity Recognition (NER) layer to assemble a structured context, then deriving intent from that context — rather than asking a language model to "detect" an intent it is not actually built to detect.

---

## 1. The premise (and the misconception it corrects)

There is a widespread assumption in applied AI that you "ask the LLM what the user's intent is." You write a prompt like *"Classify the following message into one of these intents…"* and the model returns a label.

It works often enough that people stop questioning it. But it is worth being precise about what is actually happening, because the imprecision leads to brittle systems.

**A large language model does not detect intent. It performs next-token completion.**

When you prompt an LLM to "classify intent," you are not invoking a classifier. You are constructing a context in which the statistically most probable continuation *happens to be* a token that looks like an intent label. The model is completing your text. The fact that the completion frequently coincides with the correct label is a byproduct of training data, not evidence of a classification mechanism.

This distinction is not pedantic. It has direct engineering consequences:

- The "classification" is **non-deterministic** — the same input can complete to different labels across runs, temperatures, and model versions.
- The label space is **soft** — the model can invent a label that isn't in your enum, or return a near-synonym.
- The decision is **unauditable** — you cannot point to the rule that produced the label, only to a probability distribution you cannot inspect.
- The cost is **per-token** — you pay for a model call to do what is fundamentally a lookup-and-rule problem.

The approach described here inverts the responsibility. **The FST does the recognition. A deterministic rule layer (optionally assisted by an LLM completion) derives the intent from the recognized context.** The LLM, if used at all, is used for what it is genuinely good at — fluent completion over a context that has already been structured for it — not for a classification job it only simulates.

---

## 2. The architecture in one sentence

> Recognize entities and signal phrases deterministically with the FST → assemble them into a structured context → derive intent from that context with explicit rules, using the LLM only to complete the gaps.

```
                ┌──────────────────────────┐
 user message   │   FSTGuardrails (NER)    │   tags: entities, signals, actions
 ─────────────► │   single-pass arc walk   │ ─────────────────────────────────────┐
                └──────────────────────────┘                                       │
                                                                                   ▼
                                                                ┌──────────────────────────────┐
                                                                │   Context assembler          │
                                                                │   {entities, types,          │
                                                                │    actions, offsets}         │
                                                                └───────────────┬──────────────┘
                                                                                │
                                          ┌─────────────────────────────────────┼───────────────────────────────┐
                                          ▼                                     ▼                                 ▼
                              deterministic rule match            LLM completion over structured        fallback / clarify
                              (context → intent)                  context (only when ambiguous)
```

---

## 3. NER as the foundation of intent

Intent does not exist in a vacuum. An intent is almost always a **verb (or action) applied to one or more entities**:

| Utterance                              | Action signal | Entity / type            | Derived intent       |
|----------------------------------------|---------------|--------------------------|----------------------|
| "track my order #1234"                 | track         | order (`ORDER_ID`)       | `ORDER_STATUS`       |
| "is the 320 excavator in stock"        | in stock      | 320 excavator (`MACHINE`)| `CHECK_AVAILABILITY` |
| "cancel the Lucene subscription"       | cancel        | Lucene (`PRODUCT`)       | `CANCEL_SUBSCRIPTION`|
| "where's my refund"                    | refund        | — (`MONEY`)              | `REFUND_STATUS`      |

The insight is that **if you recognize the action signals and the entities, the intent is usually a deterministic function of the two.** You don't need a model to "understand" the sentence; you need to identify its components and apply a mapping.

This is exactly what FSTGuardrails gives you. Each match returns:

| Field      | Role in intent derivation                                         |
|------------|------------------------------------------------------------------|
| `surface`  | The exact text that matched                                      |
| `type`     | The dictionary it came from — your entity/signal *category*       |
| `output`   | The canonical token — what the rule layer keys on                |
| `id`       | Stable id for joining to catalog data                           |
| `start`/`end` | Offsets — so you know proximity and ordering of signals        |

By maintaining separate CSV dictionaries — `actions.csv`, `products.csv`, `machine_families.csv`, `order_signals.csv`, and so on — every match is pre-categorized by `type`. The tagger is, in effect, a fast deterministic NER engine.

---

## 4. From tags to context

After a single pass, you have a list of typed, canonicalized tags. The next step is to assemble them into a **context object** — a structured representation of what the message is *about*, independent of how it was phrased.

Example. Input:

```
"hey can you check if the backhoe loader is available and track my order"
```

FST output (abbreviated):

```json
[
  {"surface":"check",            "type":"action",           "output":"CHECK"},
  {"surface":"backhoe loader",   "type":"machine_families", "output":"BACKHOELOADER"},
  {"surface":"available",        "type":"action",           "output":"AVAILABILITY"},
  {"surface":"track my order",   "type":"intent_phrase",    "output":"STATUS"}
]
```

Assembled context:

```json
{
  "actions":  ["CHECK", "AVAILABILITY", "STATUS"],
  "entities": [{"type":"machine_families", "value":"BACKHOELOADER"}],
  "signals":  ["intent_phrase:STATUS"],
  "span_count": 4
}
```

This context is **deterministic, compact, and auditable.** It is also a far better thing to hand to an LLM than the raw sentence, *if* you need the LLM at all.

---

## 5. Deriving intent from the context

There are three tiers, and you should always try them in this order.

### Tier 1 — Direct deterministic mapping (no LLM)

Many utterances resolve outright. If the context contains `intent_phrase:STATUS`, the intent is `ORDER_STATUS`. Done. No model call. This is where the majority of well-defined production traffic should land, and it costs effectively nothing.

```text
if context.signals contains "intent_phrase:STATUS"  → ORDER_STATUS
if context.actions contains "AVAILABILITY"
   and context.entities has type in {product, machine_families} → CHECK_AVAILABILITY
```

### Tier 2 — Rule composition over the context

When a single signal isn't enough, compose. An action plus an entity type plus a constraint yields an intent. These are explicit rules you write, version, and test — not a prompt you hope behaves.

```text
CANCEL + entity(subscription)        → CANCEL_SUBSCRIPTION
REFUND + (no entity)                 → REFUND_STATUS
CHECK  + entity(product) + "price"   → PRICE_QUOTE
```

Because the inputs are canonical tokens, these rules are stable across paraphrases. "cancel my sub", "I'd like to cancel the subscription", and "kill my plan" all normalize to the same `CANCEL + subscription` context (provided your dictionaries cover the surface forms).

### Tier 3 — LLM completion over the structured context (only when ambiguous)

Only the genuinely ambiguous remainder reaches the model. And here is the important framing: **you are still not asking the LLM to detect intent.** You are giving it a structured context and asking it to *complete* the most probable intent token *given that context* — a task you have deliberately set up to make the correct completion the most probable one.

A prompt in this tier looks like:

```
Recognized entities: [machine_families: BACKHOELOADER]
Recognized actions:  [CHECK, AVAILABILITY]
Candidate intents:   [CHECK_AVAILABILITY, PRICE_QUOTE, ORDER_STATUS]
Most likely intent:
```

The model completes with one of the candidate tokens. Notice what has changed:

- The label space is **constrained** to candidates you supplied from the deterministic layer.
- The context is **pre-structured** by the FST, so the completion is heavily conditioned toward the right answer.
- The model is doing **completion over a curated context** — its actual competency — not open-ended classification.

This is the same operation it was always performing. We have simply stopped pretending it is classification and engineered the context so that completion is reliable.

---

## 6. Why this is better than "ask the LLM to classify"

| Property              | LLM-as-classifier             | FST-NER → context → derive            |
|-----------------------|-------------------------------|---------------------------------------|
| Determinism           | No                            | Yes for Tiers 1–2; bounded for Tier 3 |
| Auditability          | Probability distribution only | Explicit rule + matched span          |
| Label-space integrity | Model can invent labels       | Closed set, enforced by rules         |
| Latency (typical)     | Hundreds of ms                | Microseconds for the common path      |
| Cost                  | Per-token, every request      | Near-zero except the ambiguous tail   |
| Paraphrase robustness | Implicit, opaque              | Explicit, via dictionary coverage     |
| Debuggability         | Re-prompt and hope            | Inspect tags, inspect rule fired      |

The headline is in the last column. When an "ask the LLM" intent system gets it wrong, your remediation is prompt-tweaking — adjusting an opaque system you cannot inspect. When this system gets it wrong, you look at the tags it produced and the rule that fired, and you fix exactly one of: a missing dictionary entry, or a rule. The failure is *locatable*.

---

## 7. Building the NER dictionaries for intent work

The quality of derived intent is bounded by the quality of your NER dictionaries. Practical guidance:

- **Separate signals from entities.** Keep `actions.csv` (verbs, intent triggers) distinct from entity dictionaries (`products.csv`, `machine_families.csv`, `order_signals.csv`). The `type` field is what your rule layer keys on, so granular types pay off.
- **Use the `action`/`output` column to canonicalize synonyms.** Map "cancel", "kill", "stop", "end" all to `CANCEL`. Now one rule covers all four surface forms.
- **Cover the long tail of phrasing in the dictionary, not the rules.** Paraphrase robustness should live in the FST (more surface forms → same `output`), keeping the rule layer small and readable.
- **Keep an `intent_phrase.csv` for whole-utterance shortcuts.** Some phrases ("track my order") *are* the intent. Tagging them directly lets Tier 1 resolve them with zero composition.
- **Curate, don't scrape.** Precision is the entire value proposition. A scraped dictionary tags noise and corrupts the context.

---

## 8. Operational notes

- **The FST pass is the hot path and it is cheap.** Run it on every message unconditionally; it is microseconds.
- **Tiers 1 and 2 should absorb the majority of well-specified traffic.** Track the ratio of requests that never reach the LLM — it is your primary cost and latency lever.
- **Log the tags and the fired rule for every request.** This is your audit trail and your debugging surface. It is the thing the LLM-classifier approach cannot give you.
- **Treat the candidate set passed to Tier 3 as part of the contract.** Narrow candidates make the completion reliable; an open-ended "what is the intent?" reintroduces every problem you were trying to avoid.
- **Analyzer consistency.** As always with Lucene, the analyzer that built the FST must match the analyzer applied at query time, or matches silently vanish.

---

## 9. When you still need the LLM

This approach does not eliminate the model — it relocates it to where it adds value:

- **Genuinely novel phrasing** not covered by any dictionary and not composable from known signals.
- **Disambiguation** between two plausible intents given a recognized context (Tier 3).
- **Slot-filling and response generation** *after* the intent is known — drafting the natural-language reply, which is a true completion task.

The principle throughout: **let the deterministic layer decide *what* the user wants; let the LLM help *phrase the response* and *resolve the residual ambiguity* — never let it be the system of record for the intent itself.**

---

## 10. Summary

- An LLM performs completion, not classification; "intent detection" by prompt is completion that happens to land on a label.
- FSTGuardrails provides fast, deterministic NER — typed, canonicalized tags with offsets.
- Those tags assemble into a structured context that is auditable and paraphrase-robust.
- Intent is derived from that context: deterministically where possible, by rule composition next, and by constrained LLM completion only for the ambiguous tail.
- The result is faster, cheaper, auditable, and debuggable — and it uses the LLM honestly, for what it actually does.

---

## 11. References

- Repository: https://github.com/jsclosures/fstguardrails
- Apache Lucene FST package: `org.apache.lucene.util.fst`
- Companion page: *FSTGuardrails for RAG — A Lucene Developer's Guide*
