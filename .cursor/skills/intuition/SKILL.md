---
name: intuition
description: Explains the natural intuition behind the key lines of a LeetCode problem's solution in simple terms. Use when the user invokes intuition on a LeetCode problem, solution, or note file and wants to understand why the code works.
disable-model-invocation: true
---

# Intuition

Explain *why* the key lines of a solution exist, as if the idea occurred naturally to someone seeing the problem for the first time. Not a line-by-line walkthrough.

## Input

One of: an open/attached note or code file, a pasted solution, or a problem name. If a problem name is given, find its note with `rg -il` under `src/my-website/` and read it. If nothing identifies a solution, ask for one. Do not modify any files.

## Process

1. Read the problem and the solution fully. If the note has several approaches, cover the main (best) one, then briefly say how the others differ.
2. Find the "aha": the observation about the problem that makes the approach feel obvious.
3. Pick the **key lines** only (usually 3-8): the data structure choice, the loop/recursion shape, the base case, the update/transition, the pruning or skip condition, the return value. Skip boilerplate, I/O, and variable setup unless it is non-obvious.

## Output

Respond in chat with:

### The idea in one breath
One or two plain sentences: what we're really doing, and the observation that unlocks it.

### Key lines
For each key line or small block, quote it (a short snippet, with a code reference if it is from the repo) and give:

- **Why this line**: the natural reason, in everyday language or a concrete mini-example (use a tiny input like `[2,1,3]`)
- **What breaks without it**: one short sentence, when helpful

### Dry run
A 3-5 step trace on a tiny input showing the key lines in action.

### Complexity, in intuition
One line each for time and space, explaining where the cost comes from (for example "each node is visited once, so `O(n)`").

## Style

- Simple words. Analogies and tiny examples over jargon; define any term you must use.
- Explain the *why* a person would think of it, not the *what* the syntax does.
- Be short. No more than about 2 sentences per key line.
- Use backticks for code, names, and complexities.
