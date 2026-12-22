# The Prompt Is the Plan  Treating Your Living Prompt as the Primary Code Backup

> Code is an output. The promptwhen written as a structured, chain-of-thought plan and refined alongside every changeis the portable blueprint that lets any agentic tool build, rebuild, or migrate the application.

Most teams back up their source code and discard the prompts that produced it. That gets the priority backward for agentic development. If you keep only the generated code, you have one snapshot in one stack. If you keep the **living prompt**capturing the goals, constraints, reasoning, decisions, and acceptance criteriayou have a durable specification that any capable agentic tool can execute again.

---

## 1. Why the prompt is the most important part of your backup

Traditional backups preserve *what* was built. A refined plan-prompt preserves *why* it was built that way and *how* every piece fits together.

| What you back up | What it recovers | What it misses |
|---|---|---|
| Source code alone | The exact current implementation | Design intent, rejected approaches, business constraints, and why edge cases exist |
| Chat history | A messy log of trial and error | A clean, repeatable starting point without dead ends and contradictions |
| **Living plan-prompt + code** | Both the current build and the ability to regenerate or port the app with any agentic tool | Nothing criticalprovided data, secrets management, and tests are backed up separately |

Treating the prompt as a first-class artifact changes how you develop:

- **Tool independence:** You are not locked into one vendor, model, or coding agent.
- **Clean rebuilds:** When technical debt piles up or a framework ages out, you can regenerate a clean implementation from the refined prompt instead of patching legacy scaffolding.
- **Faster onboarding:** A new developeror a fresh agent sessioncan understand the entire system from one coherent document.
- **Durable memory:** Agent sessions end; a versioned prompt file in the repository does not.

---

## 2. Start with a plan, not a one-line request

A one-line prompt produces guesswork. A plan-prompt forces the requirements into the open before a single file is written.

Structure your initial prompt around **what must be true**, organized in the order an engineer thinks through a system:

1. **Purpose and audience**  Who uses the application and what problem it solves.
2. **Core capabilities and non-goals**  What the app must do, and what it must explicitly avoid.
3. **Domain model and data rules**  Entities, relationships, validation rules, and persistence expectations.
4. **Architecture and boundaries**  Components, API contracts, integrations, security/privacy boundaries, and error handling.
5. **User experience and key flows**  The end-to-end journeys that must work cleanly.
6. **Constraints and invariants**  Performance, deterministic guardrails, licensing, compliance, or operational limits.
7. **Verification criteria**  Concrete checks that prove the build satisfies every requirement.

This is not bureaucracy; it is the minimum set of decisions an agent would otherwise invent on its own.

---

## 3. Why a chain-of-thought prompt works across any agentic tool

A **chain-of-thought prompt** does more than list features. It lays out the *sequence of reasoning and dependencies* the agent should followfrom problem framing to data model, from contracts to implementation, and from edge cases to verification.

Because every capable agentic tool (whether an IDE agent, a CLI coding agent, or a cloud build platform) executes step-by-step planning and tool calls, a prompt organized as an explicit reasoning chain translates cleanly across tools:

```text
  [1. Understand goals & constraints]
                 │
                 ▼
  [2. Reason through domain model & contracts]
                 │
                 ▼
  [3. Walk through edge cases & failure modes]
                 │
                 ▼
  [4. Build in ordered milestones]
                 │
                 ▼
  [5. Verify against acceptance criteria]
```

Key benefits of writing the prompt as a chain of thought:

- **Dependencies stay explicit:** The agent defines schemas and contracts before wiring UI or integrations, reducing rework.
- **Tradeoffs are captured:** Explaining *why* a choice was made (for example, deterministic tagging before an LLM call, or keeping PII outside model context) stops a new agent from "optimizing away" a requirement.
- **Portability across models:** You do not rely on one tool's proprietary slash commands or hidden memory. Plain Markdown with clear reasoning steps works everywhere.

---

## 4. A reusable chain-of-thought prompt blueprint

Store a file such as `PROMPT_PLAN.md` at the root of your repository and maintain it alongside your code:

```markdown
# Application Plan Prompt  <Project Name>

## 1. Objective & Context
- Problem being solved:
- Primary users:
- Out of scope (do not build):

## 2. Step-by-Step Reasoning Order
Before writing code, reason through these steps in order and ensure every decision is consistent:
1. Validate the domain entities, invariants, and state transitions.
2. Define the API / interface contracts and error semantics.
3. Identify security, privacy, and guardrail boundaries (input validation, output validation, access control).
4. Plan the user flows and edge cases (empty states, invalid input, partial failures).
5. Implement incrementally, verifying each milestone before moving to the next.

## 3. Functional Requirements
- [Requirement 1  inputs, behavior, expected output]
- [Requirement 2  ...]

## 4. Architecture & Constraints
- Data persistence and schema rules:
- External integrations / dependencies:
- Deterministic guardrails / audit logging:
- Non-functional constraints (latency, cost, portability):

## 5. Decisions & Lessons Learned (Refined During Development)
- [Decision]: [Why this choice is required and what broke when we tried the alternative]

## 6. Acceptance Criteria
The build is complete only when all of the following pass:
- [Testable criterion 1]
- [Testable criterion 2]
```

Notice **Section 5 (Decisions & Lessons Learned)**. That section is where a static spec turns into a living, battle-tested backup.

---

## 5. The refinement loop: keep the prompt ahead of the code

A prompt only works as a backup if it stays current. Every time the application changes in a meaningful way, fold the change back into the prompt:

```text
  refine prompt ──► run agentic tool ──► inspect & test result
        ▲                                         │
        └──────── capture fixes, edge cases, ◄────┘
                  and new requirements
```

### What to fold back into the prompt

- **New features and scope changes**  Add them to Functional Requirements and Acceptance Criteria.
- **Bugs you had to fix twice**  Turn the root cause into an explicit invariant or edge case in the prompt so a future rebuild never repeats the bug.
- **Clarifications you gave in chat**  If you had to correct the agent ("never expose raw PII to the model", "keep the API contract backward-compatible"), that instruction belongs in the prompt file, not buried in an old chat thread.
- **Removed features**  Delete obsolete requirements so the prompt stays crisp and contradiction-free.

### What to leave out

- **Raw chat transcripts**  Distill the final decision, not the back-and-forth that led to it.
- **Secrets and credentials**  Reference environment variable names only, never actual values.
- **Temporary debugging notes**  Keep durable rules, drop one-off workarounds.

---

## 6. Managing the prompt as part of your backup strategy

Treat the prompt file with the same rigor as your source code:

1. **Version it in Git** (`PROMPT_PLAN.md` or `docs/prompt-plan.md`) so every commit links code changes to prompt changes.
2. **Tag releases** alongside the code so you know which version of the prompt corresponds to which deployed build.
3. **Pair it with automated tests.** A regenerated application does not need to be byte-for-byte identical to the previous buildit needs to satisfy the same contracts and pass the same acceptance tests.
4. **Back up data and configuration separately.** The prompt rebuilds the *application*; database backups, object storage, and secrets management protect your *state*.
5. **Periodically test portability.** Every major milestone, try feeding the prompt into a clean workspace (or a second agentic tool) to confirm nothing critical lives only in your head.

---

## 7. Summary

- In agentic development, **the prompt is the plan, and the plan is your most portable backup**.
- Write the prompt as a **chain of thought** that captures goals, reasoning order, constraints, edge cases, and acceptance criteria.
- **Refine the prompt continuously** as the application evolvesfolding every clarification, architectural decision, and hard-won lesson back into the file.
- Store it in version control alongside your code and tests so **any agentic tool** can rebuild, extend, or migrate the application cleanly.

> **Back up your code to preserve today's build. Back up and refine your prompt to preserve the ability to build it again anywhere.**

---

## References

- Repository: https://github.com/jsclosures/fstguardrails
- Wiki home: https://github.com/jsclosures/fstguardrails/wiki
- Companion page: *Observe First, Act Deliberately  Context Tracking and Audit with FSTGuardrails*
