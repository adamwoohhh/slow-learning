---
name: knowledge-fast-get
description: Use when the user wants to quickly understand a complex technical concept, compare easily confused mechanisms, prepare a technical note or talk, turn vague understanding into examples and architecture diagrams, or generate self-test questions and common pitfalls.
---

# Knowledge Fast Get

Use this skill to guide a compact, interactive learning session that turns a fuzzy technical topic into a reusable mental model.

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

## Layered Model

## Minimal Example

## Boundary Conditions

## Common Misconceptions

## Diagram

## Self-Test
```

Use tables for concept comparisons:

| Concept | Layer | Role | What It Stores or Handles |
|---|---|---|---|
| Concept A |  |  |  |
| Concept B |  |  |  |
| Concept C |  |  |  |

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

When possible, use a before/after or first/second request example:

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

If the topic is not sequence-based, adapt the same structure to input, transformation, state, and output.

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

One-sentence model:

```text
Prompt Cache is the control layer, Prefix Cache is the matching layer, and KV Cache is the model execution state.
```

Responsibility table:

| Layer | Name | Role | Handles |
|---|---|---|---|
| Control | Prompt Cache | Decides cache policy, lifetime, billing, and isolation | cache_control, breakpoints, TTL, usage |
| Matching | Prefix Cache | Finds whether the current prefix matches reusable prior work | prefix hash, cache index, exact prefix |
| Execution | KV Cache | Reuses Transformer attention state | per-layer key/value tensors |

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

Common corrections:

- KV cache alone usually serves reuse inside one request; cross-request reuse needs matching and policy layers.
- The reusable model state is KV tensors, not prompt text being fed again as plain text.
- Prefix matching is exact matching, not semantic similarity.
- A changed token usually invalidates reuse after the changed position.
