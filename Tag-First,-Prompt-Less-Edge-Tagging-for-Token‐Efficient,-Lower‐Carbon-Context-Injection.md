# Tag First, Prompt Less Edge Tagging for Token-Efficient, Lower-Carbon Context Injection

> Every token you send to and receive from an LLM costs money and burns energy. Running FSTGuardrails at the edge recognizing proprietary identifiers and injecting compact, **abstract** representations of them instead of raw data lets the model do less work, on shorter prompts, for fewer requests. The result is a smaller bill and a smaller carbon footprint.

---

## 1. The hidden cost of "just ask the LLM"

Every LLM call has a price that is paid twice: once in dollars, and once in watts.

A token is not free. Each input token is processed through billions of parameters on power-hungry accelerators; each output token is an autoregressive forward pass. Industry estimates put a single moderate LLM request at **anywhere from tens to hundreds of times the energy of a conventional web search.** Multiply that across millions of requests and the footprint is no longer a rounding error it is a line item in both your cloud invoice and your sustainability report.

So the cheapest, greenest token is the one you never send. The second cheapest is the one you replace with something shorter. That is the entire thesis of this page:

> **Tag first. Prompt less. Send fewer, shorter, smarter requests to the model.**

FSTGuardrails runs a deterministic recognition pass at the edge in **microseconds, on a single CPU core, with no GPU and no model call at all.** Whatever work it absorbs is work the LLM never has to do and the difference in energy per unit of work is orders of magnitude.

---

## 2. Three ways tagging first saves tokens (and energy)

```
                 EDGE (CPU, µs, no GPU)
 ┌────────────────────────────────────────────────────────┐
 │  user input ──► FSTGuardrails (FST arc walk) ──►        │
 │     ① resolve outright  → no LLM call            (100%) │
 │     ② abstract + shrink → shorter prompt          (−X%) │
 │     ③ constrain output  → fewer output tokens     (−Y%) │
 └───────────────────────────────┬────────────────────────┘
                                 ▼
                           ┌───────────┐
                           │    LLM    │  smaller, rarer, bounded
                           └───────────┘
```

### ① Eliminate the call entirely

The largest saving is the request that never reaches the model. When the edge can resolve intent deterministically (see *Intent Detection via NER Tagging*), the token count for that request is **zero**. No input tokens, no output tokens, no GPU time, no carbon. For well-specified e-commerce traffic exact part lookups, status checks, availability this is often the majority of requests.

### ② Shrink the prompt with abstraction

When you do call the model, don't ship it raw proprietary data it has to wade through. Replace opaque identifiers with compact abstract tokens that carry more meaning in fewer characters.

### ③ Bound the output

Supplying a closed candidate set means the model completes a single short label instead of generating a paragraph of reasoning. Output tokens are the most expensive tokens (autoregressive), so capping them is the highest-leverage per-token saving on the generation side.

---

## 3. Abstraction: more meaning, fewer tokens

An LLM has never seen your catalog. To the model, `BRG-6204-2RS` is an opaque, token-expensive string with no semantic anchor and it may even tokenize into several pieces. Worse, to make the model reason about it, the naive approach is to **stuff catalog rows into the context** so it has something to go on. That is the token-budget disaster this pattern avoids.

Instead, the edge translates the proprietary token into a compact, model-legible **abstract representation** derived deterministically from your dictionaries:

| Raw input (token-heavy, opaque)        | Abstract representation (token-light, meaningful) |
|----------------------------------------|---------------------------------------------------|
| part type: `bearing`                   | category: BEARING                                 |
| part number: `6204-2RS`                | family: DEEP_GROOVE_BALL, sealed                  |
| size: `20mm`                           | bore: 20mm (compact)                              |
| *…plus 40 catalog rows for "context"…* | *(none needed abstraction carries the meaning)* |

The model already has rich latent knowledge of "a sealed deep-groove ball bearing." You spend a handful of tokens to *activate* that knowledge instead of hundreds of tokens trying to *teach* it from catalog dumps. Fewer tokens in, fewer tokens out, less energy per request.

---

## 4. Worked example the e-commerce part lookup

### 4.1 The naive, token-hungry path

```
SYSTEM: Here is our catalog context to help you understand the part:
  [ 6204-2RS | deep groove ball bearing | 20mm bore | sealed | $4.20 | ... ]
  [ 6205-2RS | deep groove ball bearing | 25mm bore | sealed | $4.80 | ... ]
  ... 38 more rows ...
USER: part type: bearing, part number: 6204-2RS, size: 20mm.
      What is my intent?
```

Hundreds of input tokens, an open-ended question, and a multi-sentence "reasoning" completion. Repeated per request. Every row is energy spent.

### 4.2 The tag-first path

Edge recognition (microseconds, no model):

```json
{ "category":"BEARING", "family":"DEEP_GROOVE_BALL",
  "attributes":{ "sealed":true, "bore_mm":20 },
  "all_slots_filled":true }
```

Prompt:

```
Recognized: BEARING / DEEP_GROOVE_BALL / sealed / bore 20mm. All slots filled.
Candidate intents: FIND_EXACT_PART, CHECK_COMPATIBILITY, CHECK_AVAILABILITY, REQUEST_QUOTE.
Most likely intent:
```

Completion:

```
FIND_EXACT_PART
```

A short, grounded prompt and a **single-token** answer. And in many cases when slot-completeness alone is decisive the edge resolves `FIND_EXACT_PART` deterministically and the model is **never called at all** (path ①). Same correct outcome; a fraction of the tokens; a fraction of the energy.

---

## 5. The savings, side by side

| Dimension                    | "Just ask the LLM"            | Tag first with FSTGuardrails        |
|------------------------------|-------------------------------|-------------------------------------|
| Requests that hit the model  | ~100%                         | Only the ambiguous tail             |
| Input tokens per call        | High (raw data + catalog dump)| Low (compact abstractions)          |
| Output tokens per call       | High (free-form reasoning)    | Low (single bounded label)          |
| Compute per unit of work     | GPU, autoregressive           | CPU, single linear pass             |
| Energy per resolved intent   | High                          | Near-zero for the common path       |
| Dollar cost                  | Per-token, every request      | Per-token only on the tail          |
| Determinism / auditability   | None                          | Full for edge-resolved requests     |

The compounding effect matters: cutting the *number* of calls (①), the *length* of each call (②), and the *output* of each call (③) multiply together. A workflow that resolves 70% of traffic at the edge and halves the token count on the rest isn't saving 50% it's saving the vast majority of its total token spend, and the energy that goes with it.

---

## 6. Slot completeness the free, zero-token signal

Which slots the edge could fill is itself a strong intent predictor, and computing it costs nothing but a CPU pass:

| Slots recognized                 | Resolved at edge? | Token cost |
|----------------------------------|-------------------|------------|
| type + number + size (all three) | `FIND_EXACT_PART` | **0**      |
| number only                      | `LOOKUP_BY_NUMBER`| **0**      |
| type only                        | `BROWSE_CATEGORY` | **0**      |
| number + "compatible" signal     | ambiguous → LLM   | minimal    |
| nothing recognized               | `CLARIFY`         | **0**      |

The more your dictionaries cover, the more requests resolve at zero token cost. Dictionary coverage is, quite literally, a sustainability lever.

---

## 7. A greener architecture by construction

Because the proprietary catalog is compiled into the edge artifact at deploy time, it never travels to the model provider which also means you are not paying tokens (or energy) to transmit and process it on every request.

```
 catalog (private) ──build──► FST + abstract lookup ──ship──► EDGE  (CPU, µs)
                                                                │
 user input ──► recognize ──► abstract context (tiny) ──► LLM only if needed
                                                                │
            intent ──► edge resolves abstraction ──► real SKU lookup (private, no tokens)
```

The expensive, energy-intensive resource (the model) is invoked rarely, briefly, and with the smallest possible payload. The cheap, efficient resource (a CPU running an FST) does the bulk of the work. That is what "tag first" buys you: the same product behavior, achieved with dramatically less compute.

---

## 8. Building the dictionaries for maximum savings

- **One dictionary per slot** (`part_types.csv`, `part_numbers.csv`, `sizes.csv`, `compatibility_signals.csv`); the `type` field tells the assembler which slot a match fills.
- **Map surface forms to compact abstract `output` tokens, not SKUs** keep the abstraction short *and* model-legible (`DEEP_GROOVE_BALL`, not an internal code). Short tokens that activate latent knowledge are the goal.
- **Maximize coverage of the common path.** Every surface form you add that lets the edge resolve a request outright removes an entire LLM call from your token budget.
- **Curate, don't scrape.** Noise tags produce misleading abstractions and force needless model calls the opposite of the goal.

---

## 9. Operational notes

- **Measure the deflection rate.** Track the share of requests resolved at the edge with zero model tokens it is your single best cost *and* carbon metric. Make it a dashboard.
- **Measure tokens-per-resolved-intent on the tail.** Shorter prompts and bounded outputs should drive this down over time as dictionaries improve.
- **Always pass a closed candidate set.** Open-ended questions invite long completions; bounded ones cost a token or two.
- **Rebuild the FST and abstract lookup together** as one versioned edge artifact so recognition and abstraction never drift.
- **Analyzer consistency.** The Lucene analyzer that built the FST must match the one applied at the edge, or matches silently vanish and a silent miss is a needless, energy-burning model call.

---

## 10. Summary

- Every token sent to or generated by an LLM costs money and energy; the greenest token is the one you never send.
- FSTGuardrails at the edge runs in microseconds on CPU and absorbs work the model would otherwise do on a GPU.
- Tagging first saves three ways: it eliminates calls entirely, shrinks prompts via compact abstractions, and bounds outputs with closed candidate sets.
- Abstract representations activate the model's latent knowledge in a handful of tokens instead of teaching it from token-heavy catalog dumps.
- The compounding effect fewer calls × shorter calls × shorter outputs turns a modest per-request saving into a large reduction in total token spend and carbon footprint, with no loss of product quality.

> **Tag first, prompt less: it's lighter on your budget and lighter on the planet.**

---

## 11. References

- Repository: https://github.com/jsclosures/fstguardrails
- Companion page: *Intent Detection via NER Tagging Letting the FST Build Context, Not the LLM*
- Companion page: *FSTGuardrails for RAG A Lucene Developer's Guide*
