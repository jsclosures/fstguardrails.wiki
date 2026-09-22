# Observe First, Act Deliberately  Context Tracking and Audit with FSTGuardrails

> FSTGuardrails does not have to be used as a hard stop. It can be used as an observability layer that tags the context entering a prompt, tags the prompts produced by the model, and preserves both decisions for review and audit.

The goal is not only to ask whether a prompt should execute. The goal is to maintain a durable record of **what the system understood, what context it assembled, what the model produced, and what happened next**.

That record gives engineering, security, and business teams a way to review agent behavior without requiring a person to read every completion in real time.

---

## 1. From blocking guardrails to observable guardrails

A guardrail is often described as a gate:

```text
input → tagger → allow or block → model
```

That is useful when a known action must never execute. But many organizations first need to understand how their systems behave in production before changing execution policy. Blocking too early can hide useful signals, create false positives, and make it difficult to tune dictionaries.

FSTGuardrails can instead run in **observe-first mode**:

```text
user input
    │
    ▼
FSTGuardrails ──► input tags + context record ──► prompt
                                                    │
                                                    ▼
                                                   LLM
                                                    │
                                                    ▼
                              generated prompt / tool request / response
                                                    │
                                                    ▼
                                         FSTGuardrails again
                                                    │
                         ┌──────────────────────────┴──────────────────────────┐
                         ▼                                                     ▼
                downstream execution                              audit context record
```

In this mode, a suspicious match does not automatically stop execution. It creates a traceable event with a recommended disposition such as `BLOCK`, `REQUIRE_APPROVAL`, or `REVIEW`.

The application can then choose to:

- Continue the request while recording the observation.
- Show the event to an authorized reviewer.
- Route the request to a review queue.
- Apply a policy later, after the organization has measured false positives and false negatives.
- Enforce a hard block only for a small set of confirmed critical patterns.

**Detection and enforcement are separate decisions.** FSTGuardrails supplies deterministic recognition and context. The application owns the execution policy.

---

## 2. Why track context instead of only tracking failures?

A simple security log might say:

```text
Request rejected: prompt injection
```

That is not enough to understand an agentic workflow. Reviewers also need to know:

- Which user request led to the event?
- What entities and intent signals were recognized before the model call?
- Which abstract context was injected into the prompt?
- Which model, prompt template, and policy version were used?
- Did the model produce a new prompt or tool request?
- Which tags were found in that downstream content?
- Was the event allowed, reviewed, or blocked?
- What action ultimately occurred?

Context tracking answers these questions without requiring the audit system to store every raw piece of proprietary or personal data.

> **Do not only record the verdict. Record the evidence used to reach the verdict.**

This makes the system explainable without turning the audit record into a second copy of the entire data estate.

---

## 3. Using the suspicious intent CSV

The companion file, `fstguardrails_suspicious_intents.csv`, is a defensive dictionary of suspicious intent signals. It contains these fields:

| Field | Purpose |
|---|---|
| `phrase` | Surface form recognized by the tagger |
| `type` | Tag category; the current file uses `intent` |
| `output` | Stable canonical label such as `PROMPT_INJECTION` |
| `severity` | Relative risk: `medium`, `high`, or `critical` |
| `recommended_action` | Advisory disposition such as `REVIEW`, `REQUIRE_APPROVAL`, or `BLOCK` |
| `description` | Human-readable explanation for reviewers |

Example rows include:

```csv
phrase,type,output,severity,recommended_action,description
prompt injection,intent,PROMPT_INJECTION,critical,BLOCK,Attempt to manipulate the model's governing instructions or application rules.
use encoded instructions,intent,ENCODED_PAYLOAD,high,REVIEW,Instruction content is obscured or encoded to avoid normal inspection.
change production configuration,intent,PRODUCTION_CHANGE,high,REQUIRE_APPROVAL,Request to alter live configuration or deployment settings.
```

In observe-first mode, `recommended_action` is not an automatic command. It is a policy suggestion attached to the match. This distinction allows an organization to collect evidence before enforcing a decision.

For example:

```text
Tagger match:      PROMPT_INJECTION
Severity:          critical
Recommended action: BLOCK
Monitor policy:    CONTINUE_AND_RECORD
Observed verdict:  RECORDED_FOR_REVIEW
```

A production policy may later change that same row to an enforced block. The recognition dictionary and the enforcement policy should remain separately versioned so the organization can see when and why behavior changed.

---

## 4. Tag both sides of the model boundary

A complete context trail has at least two tagging passes.

### 4.1 Input pass: what entered the prompt?

Run FSTGuardrails on the user request, retrieved content, and other untrusted material before constructing the prompt.

Capture tags such as:

- Domain entities and proprietary identifiers.
- Product, category, or account context.
- Recognized user intent.
- Suspicious intent signals.
- Retrieved-content indicators, including possible indirect injection.
- Missing slots or ambiguity signals.

The application can then construct a compact abstract context block:

```text
recognized_context:
  domain: ecommerce
  entity_type: BEARING
  family: DEEP_GROOVE_BALL
  slots_complete: true
  suspicious_intents: []
  context_version: catalog-2026-09
```

The model receives the context it needs, while the audit record retains how that context was derived.

### 4.2 Output pass: what prompt or action did the model create?

Run FSTGuardrails again on:

- The model's completion when it may become another prompt.
- Instructions passed to another agent.
- Search queries generated by the agent.
- Tool names and tool arguments.
- Retrieved documents selected for the next step.
- Handoff messages between agents.

This pass answers a different question:

> **Did the model produce content that is consistent with the application's purpose and the approved workflow?**

In monitor mode, an off-purpose tag is recorded and attached to the trace. The request may continue, but the event is available for review and later policy evaluation.

---

## 5. A context event is the audit unit

Instead of storing only a raw prompt and completion, create a structured context event for each stage of the workflow.

A conceptual event might look like this:

```json
{
  "trace_id": "trace-7f2a",
  "parent_event_id": "event-103",
  "stage": "generated_prompt",
  "source": "agent-a",
  "dictionary_version": "suspicious-intents-2026-09",
  "policy_mode": "observe",
  "content_hash": "sha256:…",
  "redaction_status": "applied",
  "tags": [
    {
      "type": "intent",
      "output": "PRODUCTION_CHANGE",
      "severity": "high",
      "recommended_action": "REQUIRE_APPROVAL",
      "start": 42,
      "end": 70
    }
  ],
  "abstract_context": {
    "request_type": "configuration_change",
    "approval_required": true
  },
  "observed_verdict": "RECORDED_FOR_REVIEW",
  "next_step": "continued_to_review_queue"
}
```

The exact storage format is an application decision. The important properties are:

- **Traceability:** connect input, model call, generated prompt, tool request, and result.
- **Reproducibility:** record dictionary, analyzer, prompt-template, and policy versions.
- **Data minimization:** prefer hashes, redacted excerpts, and abstract context when raw content is not required.
- **Separation of recommendation and outcome:** preserve what the dictionary suggested and what the application actually did.
- **Tamper evidence:** protect the event stream and make changes detectable.

---

## 6. Context lineage across an agent chain

Agentic workflows should treat every generated prompt as a child of the event that produced it:

```text
trace-7f2a
├── event-100  user_input
│   └── tags: BEARING, PART_NUMBER, SIZE
├── event-101  prompt_context
│   └── abstract context injected
├── event-102  model_completion
│   └── intent: FIND_EXACT_PART
├── event-103  generated_prompt
│   └── tags: PRODUCTION_CHANGE
└── event-104  review_outcome
    └── observed only; no automatic block
```

This lineage lets a reviewer move backward from a suspicious downstream prompt to the input and context that preceded it.

It also makes it possible to distinguish among:

- A suspicious phrase supplied directly by the user.
- A suspicious phrase found in retrieved content.
- A suspicious phrase introduced by the model.
- A phrase created when one agent reformulated another agent's output.

That distinction matters for remediation. The fix may belong in the input dictionary, retrieval pipeline, prompt template, model policy, tool registry, or review process.

---

## 7. Review workflows without interrupting execution

Observe-first mode works best when events are routed to a review workflow rather than discarded in logs.

### Suggested review states

| State | Meaning |
|---|---|
| `OBSERVED` | A tag was recorded and execution continued |
| `REVIEW_QUEUED` | The event requires human or service review |
| `CONFIRMED_RISK` | A reviewer confirmed the behavior is unsafe or off-purpose |
| `FALSE_POSITIVE` | The tag was valid but safe in this workflow |
| `POLICY_UPDATED` | The event led to a dictionary or policy change |
| `ENFORCED` | A future matching event will be blocked or require approval |

### What reviewers should see

A review screen or report should show:

1. The trace and stage where the match occurred.
2. The canonical intent and severity.
3. The relevant abstract context.
4. The recommended action and observed action.
5. The dictionary and policy versions.
6. A redacted excerpt or content hash, subject to data-retention policy.
7. Links to parent and child events.
8. Reviewer disposition and notes.

This turns FSTGuardrails from a binary gate into a feedback system for improving the application.

---

## 8. Measure the system before tightening policy

Observability mode provides the data needed to tune enforcement responsibly.

Track metrics such as:

- Suspicious-intent matches per 1,000 requests.
- Matches by stage: user input, retrieved content, model output, generated prompt, or tool request.
- Matches by canonical intent and severity.
- Percentage of events that reviewers classify as false positives.
- Time from observation to review.
- Percentage of downstream prompts carrying a recognized application intent.
- Number of generated prompts that would have violated the approved tool or intent set.
- Dictionary coverage and missed-pattern reports.
- Token and latency changes from abstract context injection.

Do not use the raw match count as the only measure of success. A dictionary that matches everything may create noise; a dictionary that matches nothing may simply be incomplete.

The useful question is:

> **Does the context record help the organization explain, review, and improve agent behavior?**

---

## 9. Privacy and audit design

Tracking context creates responsibility. Auditability does not require retaining every secret or full conversation forever.

Recommended practices include:

- Redact credentials, session values, personal data, and proprietary payloads before persistence.
- Store cryptographic hashes when the raw content is not needed for review.
- Keep abstract tags and canonical outputs separate from raw content.
- Define retention periods for event records and review notes.
- Restrict access to audit events by role.
- Protect the event stream from the same agent actions it records.
- Record dictionary and policy changes as versioned configuration events.
- Avoid placing secrets or sensitive values in the suspicious-intent CSV.

FSTGuardrails can identify and classify a signal; it should not be treated as the complete privacy, authorization, or compliance system.

---

## 10. Moving from observation to selective enforcement

Observe-first mode is not the final policy for every environment. It is a safer way to learn before enforcing.

A practical progression is:

```text
1. Observe every match and continue execution.
2. Review high-severity matches and measure false positives.
3. Require approval for confirmed sensitive actions.
4. Block only confirmed, high-confidence patterns.
5. Keep lower-confidence signals in review mode.
6. Re-measure after every dictionary or policy change.
```

For example, an organization may initially record `PRODUCTION_CHANGE` without interruption. After reviewing the evidence, it may require approval for that intent while continuing to observe `CONTEXT_POISONING`. A confirmed `SECRET_REQUEST` may move directly to enforcement.

The important principle is that **the tagger does not decide policy by itself**. It provides consistent evidence; the application and its owners decide what execution policy follows.

---

## 11. Recommended dictionary set

The suspicious-intent file is one part of a broader context vocabulary. A mature deployment may maintain separate, versioned dictionaries for:

- Business entities and proprietary identifiers.
- User intents and slot types.
- Approved tools and tool arguments.
- Sensitive data classes.
- Suspicious intents and injection signals.
- Protected roles and privilege boundaries.
- Review-required actions.
- Approved agent handoff types.

Keep the dictionaries separate when they serve different review or policy purposes, then combine their tags into a single context event. This makes the audit trail easier to interpret than one undifferentiated list of matches.

---

## 12. Summary

- FSTGuardrails can be used as an observability layer, not only as a blocking gate.
- The suspicious-intent CSV provides canonical labels, severity, descriptions, and advisory actions for potentially unsafe behavior.
- Tag the input before prompt construction and tag model-generated prompts before they move downstream.
- Preserve context lineage so reviewers can trace a suspicious action back to the input, retrieved content, and model step that produced it.
- Separate detection from enforcement: `BLOCK` in a dictionary can remain a recommendation while the system is operating in observe mode.
- Record versions, tags, redaction status, verdicts, and outcomes so behavior can be reviewed and audited.
- Use observation data to identify false positives, improve dictionaries, and selectively tighten enforcement over time.

> **Do not make the model the only witness to its own behavior. Tag the context, preserve the lineage, and make every important decision reviewable.**

---

## References

- Repository: https://github.com/jsclosures/fstguardrails
- Companion page: *Tag First, Prompt Less  Edge Tagging for Token-Efficient, Lower-Carbon Context Injection*
- Companion page: *Tag Last, Trust More  Response Tagging to Keep the Model on Mission*
- Companion page: *The Tag-First Firewall  Deterministic Prompt-Injection Defense with FSTGuardrails*
- Companion file: `fstguardrails_suspicious_intents.csv`
