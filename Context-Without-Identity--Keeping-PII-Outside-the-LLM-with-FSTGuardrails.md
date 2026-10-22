# Context Without Identity  Keeping PII Outside the LLM with FSTGuardrails

> The model often needs to understand the situation, not identify the person. Recognize the relevant facts inside a trusted boundary, convert them into task-specific context, and keep the personal records outside the model's reach.

This page extends **Tag First, Prompt Less** with a privacy-oriented design: use FSTGuardrails as part of a local recognition pipeline, then construct prompts from an explicit allowlist of approved fields.

The objective is more than hiding a name in a prompt. **The LLM should receive only the information needed for its task and should have no tool, retrieval, or network path to the excluded PII.**

The examples below are illustrative prompt designs, not captured FSTGuardrails runs, clinical recommendations, compliance certifications, or demonstrations of guaranteed anonymization.

---

## 1. Context is not the same as identity

Many tasks can be completed using state, categories, and verified predicates rather than personal identifiers.

| Model task | Useful context | Information that can remain private |
|---|---|---|
| Explain shipment progress | Shipping stage, broad delivery estimate | Name, street address, phone, email, order number |
| Explain a return decision | Authorized return status, reason code, permitted next steps | Customer identity, account ID, payment details, purchase-history records |
| Provide general health information | Relevant reported symptoms and a broad age group, where appropriate | Name, exact birth date, contact details, patient ID, complete chart |
| Draft a customer message | Approved purpose and non-identifying business facts | Recipient address and private greeting details |

This is **task-specific data minimization**. It is not a rule that all identity information is unnecessary for every task.

A fulfillment system may need a shipping address. That does not mean a model writing a shipment explanation needs it.

---

## 2. Put the privacy boundary before the model

```text
Private user input + records
            │
            ▼
Trusted application boundary
  • Authenticate and authorize the request
  • Recognize configured terms with FSTGuardrails
  • Parse and validate values
  • Resolve task-specific facts and business predicates
  • Build an allowlisted, minimized context object
            │
            ▼
Outbound validation: approved fields and values only
            │
            ▼
LLM receives context + a bounded task
  • No raw customer or patient records
  • No private-record lookup capability
  • No model-visible identifier-to-person mapping
            │
            ▼
Validate output → trusted application handles private details
```

Keep authentication, authorization, identity resolution, private lookups, and final action approval in the applicationnot in the model's prompt.

Apply this boundary before **any external model processing**, including embeddings, reranking, summarization, and observability services. Removing PII only before the final completion is too late if it was already sent to another model service.

---

## 3. What FSTGuardrails contributes

Configured dictionaries can map surface forms to canonical tags:

| Example phrase | Example tag type | Canonical output |
|---|---|---|
| `where is my order` | `intent` | `shipment_status` |
| `return this item` | `intent` | `return_request` |
| `sore throat` | `symptom` | `sore_throat` |
| `aches and pains` | `symptom` | `body_aches` |

These mappings are illustrative application dictionaries, not claims about built-in vocabulary or a specific import schema.

FSTGuardrails recognizes configured phrases. It does **not**, by itself:

- Find every previously unseen name, address, or identifier.
- Understand every form of negation or clinical relationship.
- Guarantee that a free-text field contains no personal information.
- Make retained health, financial, or behavioral information anonymous.
- Enforce network restrictions, authorization, or private-tool access.

Combine dictionary recognition with suitable parsing, schema validation, additional PII detection where needed, and architectural controls.

**Prefer constructing a fresh context object from approved values over deleting a few sensitive-looking substrings from the original text.** A newly built object has a clearer disclosure boundary than arbitrary residual prose.

---

## 4. Example 1  Shipment explanation without customer identity

### What stays inside the trusted application

The application holds the authenticated customer's record, order number, delivery address, contact information, and detailed carrier events. None of these are required in the model prompt.

FSTGuardrails can recognize the shipment-status intent. The backendnot the FSTauthorizes access to the order and obtains the permitted shipment state.

### Context sent to the model

```json
{
  "intent": "shipment_status",
  "shipment_stage": "in_transit",
  "delivery_window": "within_3_business_days",
  "customer_action_required": false
}
```

### Example prompt

```text
Task: Write a brief explanation of a shipment update.
Use only the supplied facts. Do not invent a delivery date,
destination, carrier, customer name, or tracking number.
Return plain text. Do not request private-record access.

Context:
{
  "intent": "shipment_status",
  "shipment_stage": "in_transit",
  "delivery_window": "within_3_business_days",
  "customer_action_required": false
}
```

### Illustrative response

```text
Your shipment is in transit and is expected within three business
days. No action is needed from you at this time.
```

The application can display this message to the authenticated user. The model never needs an order identifier, customer name, or delivery address.

The instruction not to request access is only supporting guidance. **The absence of a private lookup tool or route is the actual access boundary.**

---

## 5. Example 2  Return explanation using a backend decision

This example separates **deciding eligibility** from **explaining an authorized result**.

### What stays private

Customer identity, payment details, exact purchase date, and order records stay in the backend. A deterministic policy service evaluates the authenticated transaction.

FSTGuardrails recognizes the request type. The policy service supplies the decision; the LLM does not infer eligibility from a customer narrative.

### Example prompt

```text
Task: Explain the return outcome in two short sentences.
Do not change the decision, authorize a refund, request payment
details, or invent policy exceptions.

Context:
{
  "intent": "return_request",
  "return_eligible": true,
  "reason_code": "within_policy",
  "next_step": "open_authenticated_returns_page"
}
```

### Illustrative response

```text
This item is eligible for return under the applicable policy.
Open the returns page in your account to continue.
```

The application adds its own trusted navigation control. Do not ask the model to manufacture account-specific URLs or bearer links.

This approach keeps sensitive evidence private while letting the model explain the approved result.

---

## 6. Example 3  General health information without patient identity

For a general educational response, the application can recognize reported symptom phrases and construct a minimized context block. Any age grouping and numeric parsing are application logic, not automatic FST inference.

### Example prompt

```text
Task: Provide general educational information about reported
flu-like symptoms, not a diagnosis or personalized prescription.
Explain uncertainty, identify missing information that could
change advice, and include urgent warning signs.

Context:
{
  "purpose": "general_health_education",
  "age_group": "adult",
  "reported_symptoms": ["sore_throat", "body_aches"],
  "duration": "about_2_days",
  "medications": "unknown",
  "allergies": "unknown",
  "relevant_conditions": "unknown"
}

Do not infer negative findings from unknown fields.
Ask only clinically relevant follow-up questions.
Do not request names, contact details, or patient identifiers.
```

No identity lookup is needed to fulfill this bounded task.

**Important limitations:**

- Symptoms and health-related categories can remain sensitive even when names are absent.
- Some tasks require exact age, risk factors, or other information. Clinical experts should determine what must be retained.
- “Unknown” must not become “none.”
- A broad context example is not a validated clinical triage tool.
- If the task cannot be completed safely with minimized context, narrow the task or escalate to an appropriate clinician rather than inventing missing facts.

Removing direct identifiers does not establish legal de-identification or eliminate re-identification risk.

---

## 7. Example 4  Draft a notification without exposing its recipient

The model can draft approved body text while the trusted application handles addressing and delivery.

### Example prompt

```text
Task: Draft a courteous service notification, at most 60 words.
Return only the message body. Do not include a greeting, signature,
recipient, address, link, or personal identifier.

Context:
{
  "message_type": "service_update",
  "service_state": "restored",
  "customer_action_required": false
}
```

### Illustrative response

```text
Service has been restored. No action is required from you.
Thank you for your patience while the issue was resolved.
```

The backend chooses the authorized recipient and adds any approved personalization **after** model processing. It must not send the completed personalized message back through a model-based reviewer or logger that would reintroduce the PII exposure.

If the application sends a message, keep delivery authorization, approvals, and recipient selection outside model control.

---

## 8. Make “inaccessible” an enforced property

Replacing a name with `CUSTOMER_123` is not sufficient if the model can call a tool to resolve that identifier.

For a workflow intended to keep PII inaccessible:

1. **Do not send raw records.** Construct outbound context from a field allowlist.
2. **Constrain field values too.** A field named `status` can still leak PII if it accepts arbitrary text.
3. **Do not expose private lookup tools.** Keep broad customer search, SQL, CRM, and patient-record access out of the model's tool environment.
4. **Pin scope in the backend.** Resolve the authorized account or record from trusted session state, not a model-selected identifier.
5. **Use narrow tool outputs.** If tools are needed, return approved states or predicates, not raw records, URLs, exception messages, or debug traces.
6. **Restrict egress and retrieval.** A model instruction is not a network boundary.
7. **Keep private mappings outside context.** Do not include a reversible token-to-person table.
8. **Validate every stage.** Later agents, retrieval steps, tool results, and tracing systems must preserve the same boundary.

Do not mistake a model-generated `authorized=true` value for authorization. The backend must evaluate authority independently.

---

## 9. Context assembly: a conceptual implementation

This is application pseudocode, not a FSTGuardrails API example:

```text
session = authenticate(request)
scope = authorize(session, requested_operation)

matches = tag_with_configured_dictionaries(request.text)
intent = validate_supported_intent(matches)

private_facts = load_authorized_records(scope)       # stays private
task_state = evaluate_business_rules(private_facts)  # stays private

context = build_allowlisted_context(intent, task_state)
validate_allowed_keys_types_values_and_size(context)
check_for_unexpected_sensitive_content(context)

prompt = render_fixed_template(context)
result = call_model_without_private_lookup_tools(prompt)

validate_output(result)
record_minimized_audit_event(context, result)
deliver_with_backend_authorization(result, scope)
```

The model does not choose which private record to load. The application performs that lookup before building the minimized context.

If validation finds unexpected personal content, do not forward it. Route the request to a safe fallback or an authorized review process.

---

## 10. Audit the context without recreating the PII exposure

The **Observe First, Act Deliberately** pattern still applies, but privacy boundaries need separate treatment.

You can observe suspicious-intent signals without automatically blocking every request. However, an observe-only policy should not silently allow a confirmed PII disclosure when the workflow promises not to send PII to the model.

A minimized audit event can record:

- A restricted trace identifier kept out of the model context where unnecessary.
- Dictionary, analyzer, context-schema, and prompt-template versions.
- Canonical intent and included field names.
- Whether outbound schema and disclosure checks passed.
- Model-output validation status.
- Backend action outcome.

Keep private identity mappings in a separately controlled store. If event details or correlatable identifiers are personal data, apply the relevant access and retention controls to them too.

Avoid logging raw input, full records, private tool responses, and personalized messages by default. Hashing a value does not automatically anonymize it or make an audit store safe.

---

## 11. Test the boundarynot just the prompt

Before using this pattern in a real application:

- Use synthetic names, addresses, account IDs, and contact values as test markers.
- Inspect the complete outbound model payload, including history, tool schemas, tool results, and attached files.
- Confirm that prohibited fields and marker values are absent.
- Test requests that ask the agent to retrieve or reveal private records.
- Confirm that no permitted tool or retrieval route can resolve excluded identity information.
- Test tool errors, retries, review models, and logging paths for accidental disclosure.
- Check utility: the model should still be able to complete the bounded task.
- Review residual sensitivity and re-identification risk with appropriate privacy/security expertise.

Marker tests are useful evidence, not proof that every possible disclosure has been eliminated.

---

## 12. Takeaway

**Give the model the facts it needs for the tasknot automatic access to the person behind them.**

FSTGuardrails can help recognize domain vocabulary and map it to canonical context tags. The application then validates and minimizes that context, while private records and identity resolution stay behind enforced access boundaries.

This can support useful explanations, drafts, and handoffs without putting direct personal identifiers into the model's context.

The result is a clearer division of responsibility:

- **FSTGuardrails:** recognize configured terms.
- **Application:** resolve meaning, authorize access, and minimize disclosure.
- **LLM:** complete a bounded task from the approved context.
- **Trusted backend:** handle private details and final actions.

> **Tag the meaning. Keep identity private. Enforce the boundary outside the model.**

## References

- [FSTGuardrails repository](https://github.com/jsclosures/fstguardrails)
- [FSTGuardrails wiki](https://github.com/jsclosures/fstguardrails/wiki)
- [Observe First, Act Deliberately  Context Tracking and Audit with FSTGuardrails](https://github.com/jsclosures/fstguardrails/wiki/Observe-First,-Act-Deliberately--Context-Tracking-and-Audit-with-FSTGuardrails)
- Companion local page: `Context-Placement-and-Token-Usage-with-FSTGuardrails.md`
