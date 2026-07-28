# Meta-Prompting  Using a Prompt to Write the Prompt

A technique for agentic development: instead of writing your development prompt by hand, use an AI to **generate and refine the prompt itself**  then hand the finished prompt to the coding agent. Iterating on the prompt is dramatically cheaper than iterating on the code the agent produces from a weak prompt.

---

## The Idea

Most developers using agentic tools (Replit Agent, Cursor, Claude Code, etc.) write a rough request, let the agent build, then spend hours correcting the output:

```
Rough prompt → Agent builds the wrong thing → Fix → Fix → Fix → ...
```

Meta-prompting inverts this. You first ask an AI to act as a **prompt engineer** and produce a precise, complete development prompt. You iterate on *that document*  cheap, fast, text-only  until it captures exactly what you want. Only then does the coding agent run:

```
Meta-prompt → Draft prompt → Refine → Refine → Final prompt → Agent builds the right thing
```

## Why Iterating on the Prompt Is Cheaper

| | Iterating on the prompt | Iterating on generated code |
|---|---|---|
| **Cost per cycle** | Seconds of reading, a few sentences of feedback | Full agent runs: file edits, installs, builds, tests |
| **Compute / tokens** | Tiny  you're revising a one-page document | Large  every fix re-reads the codebase and re-runs tooling |
| **Risk** | Zero  nothing is built yet | Each fix can break something else; regressions compound |
| **Ambiguity** | Surfaced *before* code exists ("what should happen when X?") | Discovered as bugs *after* code exists |
| **Rework** | None  you're refining intent | Structural mistakes (wrong data model, wrong architecture) may force rewrites |

The economics are simple: **a misunderstanding caught in the prompt costs one sentence to fix; the same misunderstanding caught in the code costs an agent session to fix**  and sometimes a rewrite. Prompt cycles are measured in seconds and pennies; code cycles are measured in minutes and dollars. Spending five extra cycles sharpening the prompt routinely saves twenty cycles debugging the build.

There's a second-order benefit too: the act of reviewing a drafted prompt forces *you* to make decisions early  edge cases, data shapes, what's in and out of scope  while they're still cheap to change.

---

## The Meta-Prompt

Paste this into any capable AI assistant:

> You are an expert prompt engineer for agentic coding tools. Your job is to produce a complete, unambiguous development prompt that I will give to a coding agent  you will NOT write any code yourself.
>
> I'll describe what I want to build. Before drafting, ask me clarifying questions about anything ambiguous: target users, data model, edge cases, must-have vs. nice-to-have features, tech constraints, and definition of done. Ask at most 5 questions at a time.
>
> Then draft the development prompt with these sections:
> 1. **Goal**  one paragraph stating what to build and for whom
> 2. **Functional requirements**  numbered, testable statements
> 3. **Data model**  entities, fields, and relationships
> 4. **Out of scope**  what the agent must NOT build
> 5. **Constraints**  stack, conventions, performance, security requirements
> 6. **Acceptance criteria**  how we'll know it's done
>
> After each draft, I'll give feedback and you'll revise. Do not pad the prompt with generic advice  every line must carry information the agent needs. When I say "final," output the complete prompt in a single code block ready to paste into my coding agent.
>
> Here's what I want to build: [YOUR ROUGH IDEA]

## The Workflow

```
┌────────────────────────────────────────────────────────┐
│ 1. DESCRIBE   Give the meta-prompt your rough idea     │
│ 2. ANSWER     The AI asks clarifying questions        │
│               this is where hidden ambiguity dies      │
│ 3. REVIEW     Read the drafted prompt like a spec.     │
│               Wrong data model? Missing edge case?     │
│               Fix it HERE  one sentence, zero cost    │
│ 4. REPEAT     Iterate until the prompt says exactly    │
│               what you mean (usually 2-4 cycles)       │
│ 5. EXECUTE    Paste the final prompt into your agent   │
│               and let it build  once                  │
└────────────────────────────────────────────────────────┘
```

## Example

**Rough idea:** "Build me an invoice tracker."

Handed directly to a coding agent, this yields *an* invoice tracker  probably not *your* invoice tracker. Expect cycles like "no, invoices need line items," "clients should be reusable," "I need overdue status," each one a full agent run.

Run through the meta-prompt instead, the clarifying questions surface all of that up front, and the final prompt looks like:

> **Goal:** A single-user invoice tracker for a freelance consultant to create, send, and track invoices against reusable client records.
>
> **Functional requirements:**
> 1. CRUD for clients (name, email, billing address, default payment terms)
> 2. CRUD for invoices; each invoice has multiple line items (description, quantity, unit price)
> 3. Invoice statuses: draft → sent → paid | overdue; overdue is derived automatically when past due date and unpaid
> 4. Dashboard showing outstanding total, overdue count, and recent activity
>
> **Data model:** Client (1) → (N) Invoice (1) → (N) LineItem …
>
> **Out of scope:** payment processing, multi-user auth, email sending, PDF export
>
> **Acceptance criteria:** Creating an invoice with 3 line items shows the correct total; an unpaid invoice past its due date displays as overdue without manual action.

The agent builds this correctly on the first pass  because every decision was made before any code existed.

---

## Tips

- **Treat the drafted prompt as a spec review.** Read it as if a contractor sent it to you before starting work. If you'd object to something in the finished product, object to it now.
- **The "Out of scope" section is the highest-value section.** Agents over-build; telling them what *not* to do saves more cycles than telling them what to do.
- **Keep the final prompt.** Store it in your repo (e.g., alongside your [Agentic Session History](Agentic-Session-History))  it documents intent and makes rebuilds or extensions trivial.
- **Don't over-iterate either.** 2–4 refinement cycles is the sweet spot. If the prompt stops changing meaningfully, ship it  perfectionism on the prompt has diminishing returns too.
- **Reuse the skeleton.** Once you have a prompt format that works with your agent, the meta-prompt gets faster every time.

## Related

- [Agentic Session History](Agentic-Session-History)  give your agent persistent memory across sessions with an `agentic_history` folder. The two techniques compose: the final prompt from meta-prompting becomes the first entry in your session history.
