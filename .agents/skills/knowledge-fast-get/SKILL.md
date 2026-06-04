---
name: knowledge-fast-get
description: Use when the user wants to quickly understand a complex technical concept, compare easily confused mechanisms, prepare a technical note or talk, turn vague understanding into examples and architecture diagrams, or generate self-test questions and common pitfalls.
---

# Knowledge Fast Get

Use this skill to guide a compact, interactive learning session that turns a fuzzy technical topic into a reusable mental model.

## Execution Contract

After this skill is loaded, produce the user-facing answer immediately. Do not stop after restating this skill, describing the workflow, or saying what you would do.

Every answer must include the concrete topic named by the user. Unless the user explicitly asks for brainstorming or clarification only, deliver the requested explanation, comparison, note, correction, diagram, or quiz in the same response.

Before answering, choose one mode:

| User asks for | Mode | Required behavior |
|---|---|---|
| "explain", "understand", "quickly master" | Learning note | Use the full output shape below |
| "compare", "difference", "mixing them up" | Multi-concept comparison | Use one row per concept plus architecture placement |
| "talk", "sharing", "article", "note" | Polished note | Produce a concise shareable note, not an interview |
| "is my understanding right" | Misconception repair | Judge correctness first, then repair the model |
| "quiz", "self-test", "do not reveal answers" | Quiz mode | Ask questions only; withhold answers until the user responds |

## Core Workflow

1. Start with a one-sentence definition of the topic.
2. Explain why the topic exists and what problem it solves.
3. Split the topic into core concepts, layers, modules, or mechanisms.
4. Use a minimal concrete example to walk through the full flow.
5. Ask or answer boundary questions that expose hidden assumptions.
6. Correct likely misconceptions with direct counterexamples.
7. Summarize the result as a table, diagram, self-test, and short note.

Prefer an interactive sequence when the user is learning. Prefer a polished note when the user asks for documentation, a shareable explanation, or a presentation outline.

## Output Shape

For most topics, produce these sections:

```markdown
# {Topic}

## One-Sentence Definition

## Why It Exists

## Core Concepts

## Architecture Placement

## Layered Model

## Minimal Example

## Boundary Conditions

## Common Misconceptions

## Diagram

## Self-Test
```

Use tables for concept comparisons:

| Concept | Architecture Placement | Layer | Role | What It Stores or Handles |
|---|---|---|---|---|
| Concept A |  |  |  |  |
| Concept B |  |  |  |  |
| Concept C |  |  |  |  |

Use stable placement names when useful: client, API/control, orchestration, retrieval, storage, matching/index, model execution, output.

## Mode Templates

### Multi-Concept Comparison

When the user compares multiple concepts, include all of these:

1. A one-sentence mental model for each concept.
2. A comparison table with architecture placement, layer, role, and stored/handled object.
3. A minimal flow showing how the concepts interact.
4. Boundary conditions that decide when each concept applies.
5. Common synonym traps: distinguish capability, policy, data structure, storage medium, and execution state.
6. 3-5 self-test questions.

Do not collapse related concepts into synonyms. If one concept uses another, say "uses" or "depends on"; do not say they are the same thing.

### Polished Note

When the user asks for a talk, article, shareable note, or internal explanation:

1. State that this is a concise note for the requested audience.
2. Use the full Output Shape, but keep each section short.
3. Include a Mermaid or ASCII architecture diagram.
4. Include a short recap or self-test at the end.
5. Avoid asking the user questions unless a missing fact blocks correctness.

### Misconception Repair

When the user asks whether their understanding is correct:

1. Start with the verdict: "Correct", "Partly correct", or "Incorrect".
2. Quote or paraphrase the specific mistaken assumption.
3. Give the corrected mental model in one sentence.
4. Show a minimal counterexample.
5. List the exact boundary conditions.
6. End with one self-test question.

### Quiz Mode

When the user asks to be quizzed, especially "do not reveal answers":

1. Say that answers will be withheld until the user responds.
2. Ask 3-5 numbered questions only.
3. Cover definition, tradeoff, boundary condition, misconception, and example reasoning.
4. Do not include answers, hints that reveal the answers, or a summary that gives them away.

## Question Patterns

Use these prompts internally to drive the explanation:

- "What is the shortest accurate definition?"
- "What breaks or becomes expensive without this mechanism?"
- "Which concepts are being confused, and what layer does each belong to?"
- "What is the smallest example that forces the mechanism to reveal itself?"
- "What must stay identical for this to work?"
- "What changes at the boundary: user, request, model, configuration, time, token, permission, or data shape?"
- "What is a tempting but wrong mental model?"

## Minimal Example Pattern

When the topic is sequence-based, use a before/after or first/second request example:

```text
First case:
[A1, B1, C1] -> full work -> store or produce state

Second case:
[A1, B1, C1, D1]
 ^^^^^^^^^^
 reusable prefix or shared structure

Result:
Reuse known state for [A1, B1, C1].
Only compute or explain the changed part D1.
```

When the topic is retrieval-style, use this pattern:

```text
User query -> embed or parse -> search/match -> retrieve context -> compose prompt -> model response

Reusable or persistent state:
- stored documents, vectors, indexes, memory records, policies, or cached execution state

Output:
- selected context, ranked results, generated answer, or updated state
```

When the topic is data-structure or system-design based, use this pattern:

```text
Data layout -> lookup or update path -> maintained state/invariant -> output

Example:
key or query -> root/index/metadata -> leaf/page/shard -> matching record or range
```

## Diagram Guidance

Use Mermaid when the user wants a visual or architecture view:

```mermaid
flowchart TD
  A[Client or Input] --> B[Control Layer]
  B --> C[Matching or Planning Layer]
  C --> D[Execution Layer]
  D --> E[Result]
```

Label each layer with responsibility, data handled, and hit/miss or success/failure paths when relevant.

## Self-Test Pattern

End with 3-5 checks:

1. Ask what must be recomputed if one input changes.
2. Ask which layer owns a specific responsibility.
3. Ask whether similar-but-not-identical inputs can be reused.
4. Ask what happens if one component is removed.
5. Ask the user to explain the concept in one sentence.

Include concise answers immediately unless the user asks to be quizzed without answers.

## Example: Prompt Cache, Prefix Cache, KV Cache

Use this example as the minimum bar for any multi-concept comparison.

One-sentence models:

```text
Prompt Cache is the policy/control layer for reusable prompt segments.
Prefix Cache is the exact-prefix matching/index layer that finds reusable prior computation.
KV Cache is the model execution state: cached attention key/value tensors.
```

Responsibility table:

| Concept | Architecture Placement | Layer | Role | Handles |
|---|---|---|---|---|
| Prompt Cache | API/control plane | Control | Decides cache policy, lifetime, billing, and isolation | cache_control, breakpoints, TTL, usage |
| Prefix Cache | Serving/matching layer | Matching/index | Finds whether the current prefix matches reusable prior work | prefix hash, cache index, exact token prefix |
| KV Cache | Model runtime | Execution | Reuses Transformer attention state | per-layer key/value tensors |

Minimal flow:

```text
First request:
[A1, B1, C1] -> prefill all tokens -> create KV(A1,B1,C1) -> store reusable state

Second request:
[A1, B1, C1, D1]
 ^^^^^^^^^^
 prefix match

Attach cached KV(A1,B1,C1), prefill only D1, then decode normally.
```

Diagram:

```text
Client
  -> API / Prompt Cache policy
  -> Prefix matching index
  -> Model runtime attaches KV Cache
  -> Prefill only new tokens
  -> Decode output
```

Common corrections:

- KV cache alone usually serves reuse inside one request; cross-request reuse needs matching and policy layers.
- The reusable model state is KV tensors, not prompt text being fed again as plain text.
- Prefix matching is exact matching, not semantic similarity.
- A changed token usually invalidates reuse after the changed position.

Boundary counterexample:

```text
Cached:
[A1, B1, C1, D1]

New:
[A1, B1, C2, D1]
        ^^ changed token

Result:
Only [A1, B1] can be reused as the exact prefix. C2 and everything after it must be recomputed.
```

Typical reuse conditions:

- Same tokenizer and token sequence for the reusable prefix.
- Same model/runtime compatibility boundary.
- Same relevant cache policy, isolation scope, and TTL.
- Same prefix boundary; semantic similarity alone is not enough.
