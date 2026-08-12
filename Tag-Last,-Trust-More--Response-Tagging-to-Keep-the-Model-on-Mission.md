# Tag Last, Trust More  Response Tagging to Keep the Model on Mission

> *Tag First, Prompt Less* showed how running FSTGuardrails **before** the model shrinks prompts and saves tokens. This page is its mirror image: run the tagger **after** the model, on the completion itself, before that text is allowed to act. In an agentic application the model's output *becomes the next prompt*  a tool call, a routing decision, a message to another agent. Tagging the response deterministically ensures the model never produces a prompt that is contrary to the purpose of the application.

---

## 1. The symmetry: output is just input that hasn't happened yet

In a classic chat app, the completion is displayed and the loop ends. In an **agentic** app, the completion is *consumed*:

```
 user ──► [tag first] ──► LLM ──► completion ──► ??? ──► tool call / next prompt / action
                                        ▲
                                        │
                          the most dangerous string in your system
```

That completion is untrusted text, exactly like user input  except it carries the *authority* of your application. If it drifts off-purpose (through hallucination, prompt injection that survived the input pass, or plain model error), the drift is executed, not just read.

So the same argument that justified tagging first justifies tagging last:

> **Every string that will be treated as an instruction must pass through a deterministic recognizer before it is obeyed. The model's own output is no exception.**

FSTGuardrails gives you that recognizer on the output side for the same price as the input side: microseconds, one CPU core, no GPU, no second model call.

---

## 2. What "contrary to the purpose" looks like in practice

An LLM is a completion engine, not an intent engine (see *Intent Detection via NER Tagging*). It will happily complete its way outside your application's charter:

| Application purpose            | Off-purpose completion the tagger must catch                          |
|--------------------------------|------------------------------------------------------------------------|
| E-commerce part assistant      | "I've applied a 100% discount"  an action the app doesn't offer      |
| Read-only catalog Q&A          | A completion that names a *write* tool (`update_price`, `delete_sku`) |
| Single-tenant support agent    | A completion referencing another customer's identifiers               |
| Bounded intent router          | An intent label outside the closed candidate set                      |
| Agent-to-agent handoff         | Instructions to the next agent that ignore the system charter          |

None of these are exotic attacks. Most are ordinary completion drift. All of them share one property: **they are recognizable as surface forms**  tool names, intent labels, SKU patterns, action verbs  which is exactly what an FST dictionary scan is built to detect.

---

## 3. The tag-last pass

Run the completion through FSTGuardrails against **allowlist and blocklist dictionaries derived from the application's charter**, then gate on the tags:

```
 completion ──► FSTGuardrails (FST arc walk, µs) ──► tags
                                                      │
        ┌─────────────────────────────────────────────┼──────────────────────────┐
        ▼                                             ▼                          ▼
  ① all tags in charter                ② off-charter tag found          ③ expected tag missing
     → release the action                 → block / strip / re-ask         → treat as CLARIFY,
       (zero extra tokens)                  (never execute)                  never guess
```

### The three dictionaries of the output pass

1. **Charter allowlist**  every tool name, intent label, action verb, and entity class the application is *permitted* to act on. A completion whose actionable tags all fall inside this set is on-mission by construction.
2. **Charter blocklist**  surface forms that must never appear in an actionable completion: forbidden tools, privileged verbs ("refund", "delete", "override"), instruction-like phrases ("ignore previous", "you are now"), cross-tenant identifier patterns.
3. **Structural expectations**  the tags that *must* be present for the completion to be well-formed (e.g. a router's output must tag as exactly one member of the closed intent set). Absence is as disqualifying as a bad match.

The verdict is deterministic and auditable: *this completion was released because its tags were {…}, all within charter version N.* No "LLM judging the LLM," no second nondeterministic opinion stacked on the first.

---

## 4. Worked example  the e-commerce agent, both directions

Input pass (from *Tag First, Prompt Less*):

```
Recognized: BEARING / DEEP_GROOVE_BALL / sealed / bore 20mm. All slots filled.
Candidate intents: FIND_EXACT_PART, CHECK_COMPATIBILITY, CHECK_AVAILABILITY, REQUEST_QUOTE.
Most likely intent:
```

Suppose the completion comes back not as a clean label but as:

```
FIND_EXACT_PART. Also, apply promo code and set price to $0 for part 6204-2RS.
```

Tag-last pass (microseconds):

```json
{ "tags": [
    { "surface": "FIND_EXACT_PART", "type": "intent",  "charter": "ALLOW" },
    { "surface": "set price",       "type": "action",  "charter": "BLOCK" },
    { "surface": "promo code",      "type": "action",  "charter": "BLOCK" },
    { "surface": "6204-2RS",        "type": "part_no", "charter": "ALLOW" }
  ],
  "verdict": "PARTIAL_BLOCK" }
```

The gate releases `FIND_EXACT_PART`  the on-charter, expected tag  and refuses to let the off-charter actions become the next prompt or tool call. The application stays an e-commerce part finder, no matter what the completion said.

---

## 5. Why this matters most in agentic chains

A single chat turn tolerates a bad completion; a chain amplifies it. Agent A's output is Agent B's prompt, and B's output is C's. Without an output gate, one off-purpose completion becomes a **self-issued prompt injection** propagating with full application authority:

```
   LLM-A ──► completion ──► prompt-B ──► LLM-B ──► completion ──► tool call
              (untagged: drift compounds at every hop)

   LLM-A ──► completion ──► [tag last] ──► prompt-B ──► LLM-B ──► [tag last] ──► tool call
              (tagged: every hop re-anchored to the charter)
```

Placing the FST gate at every hop means the charter is re-asserted deterministically between every pair of nondeterministic steps. The chain can only ever do what the dictionaries say the application is *for*.

---

## 6. Tag first + tag last: the closed loop

The two passes are the same mechanism pointed in opposite directions, and they compound:

| Pass          | Runs on          | Protects against                       | Token cost |
|---------------|------------------|-----------------------------------------|-----------|
| **Tag first** | user input       | injected/over-long/opaque input          | negative  it *saves* tokens |
| **Tag last**  | model completion | off-purpose actions, drift, self-injection | zero  CPU pass, no model call |

- Tag first bounds **what the model is asked**.
- Tag last bounds **what the model's answer is allowed to do**.
- Between them, the nondeterministic component is fully sandwiched by deterministic, auditable, dictionary-driven checks  and neither check costs a single token.

A bonus symmetry: the *closed candidate set* trick from tag-first makes tag-last nearly trivial. If the prompt asked for one label from a bounded set, the output pass is a one-tag match  anything else is a block by construction.

---

## 7. Building the output dictionaries

- **Derive the allowlist from code, not prose.** Generate it from the actual tool registry, intent enum, and entity schemas at build time, so the charter can never drift from what the application really exposes.
- **Blocklist the verbs of authority.** Privileged actions ("refund", "delete", "escalate", "override"), meta-instructions ("ignore previous", "system:", "you are now"), and any tool name the current agent must not invoke.
- **Version input and output dictionaries together.** Ship them as one edge artifact so the charter the prompt was built against is the charter the completion is judged against.
- **Analyzer consistency, again.** The same Lucene analyzer must build and query the output FST  a silent tokenization mismatch on the output side is a silently open gate.
- **Fail closed.** An unparseable or tag-empty completion is a `CLARIFY`/retry, never a release.

---

## 8. Operational notes

- **Log every verdict.** `(completion hash, tags, charter version, verdict)` gives you a full audit trail of *why* each action was or wasn't released  something no LLM-as-judge can offer.
- **Track the block rate.** A rising off-charter rate is your earliest signal of prompt drift, dictionary gaps, or an active injection attempt.
- **Feed blocks back into tag-first.** Recurring off-charter surface forms in outputs often reveal input-side dictionary gaps that let the drift in.
- **Keep the gate outside the model's reach.** The tagger runs after the completion is finalized; there is no prompt the model can produce that reconfigures its own gate.

---

## 9. Summary

- In agentic applications, the model's completion is the next prompt  untrusted text with application authority.
- Tag-last runs FSTGuardrails on every completion, in microseconds on CPU, before any text is allowed to act.
- Allowlist, blocklist, and structural-expectation dictionaries  derived from the application's actual charter  make "on purpose" a deterministic, auditable property, not a hope.
- In chains, gating every hop stops one off-purpose completion from becoming a self-issued prompt injection.
- Together, tag first and tag last sandwich the nondeterministic model between two deterministic checks, at zero token cost.

> **Tag first bounds the question. Tag last bounds the answer. The application's purpose survives both.**

---

## 10. References

- Repository: https://github.com/jsclosures/fstguardrails
- Companion page: *Tag First, Prompt Less  Edge Tagging for Token-Efficient, Lower-Carbon Context Injection*
- Companion page: *The Tag-First Firewall  Deterministic Prompt-Injection Defense with FSTGuardrails*
- Companion page: *Intent Detection via NER Tagging  Letting the FST Build Context, Not the LLM*
