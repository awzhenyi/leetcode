---
name: prep-like-google
description: Prepares the user for a Google-style DSA interview on a given LeetCode problem or solution (shared Google Doc, no IDE, underspecified prompt, follow-ups). Produces clarifying questions, input bounds, pitfalls, a test plan with hand-traced dry runs, and follow-up extensions (streaming, memory, scale, optimization). Use when the user invokes prep-like-google or asks to prep a problem Google-style.
disable-model-invocation: true
---

# Prep Like Google

Google DSA rounds: 45 min in a shared Google Doc, no autocomplete, usually no running code. The interviewer pastes a problem that is often **deliberately underspecified**, expects clarifying questions, then expects code, dry-run tests, and **follow-ups that change a constraint**. Roughly 20 min for the base problem, 20 min for follow-ups. Scored on Algorithms, Coding, Communication, Problem Solving. Details and sources: [reference.md](reference.md).

## Input

A LeetCode problem name/link, a pasted problem, or a solution file (for example a note under `src/my-website/`). If a solution is given, analyze its actual data structures and state. If only a name is given, recall the problem; if unsure of the exact statement, say so rather than inventing constraints.

## Output

Respond in chat using exactly these five sections. Do not edit files unless asked. Be concrete to this problem, never generic filler. Wrap numbers and symbols in backticks (for example `n <= 10^5`).

### 1. Clarifying questions

Questions the candidate should say out loud to the interviewer, each followed by the **default assumption** to state if the interviewer shrugs. Cover only what applies:

- Input/output format and types (indices or values? 0-based? return `-1`, `None`, or raise?)
- Invalid or degenerate input (empty, null, single element)
- Duplicates, ordering/sortedness, ties (which answer if several are valid?)
- Mutability: may the input be modified? Is in-place expected?
- Graph/tree specifics: directed or undirected, weighted, cycles, self-loops, parallel edges, connected or not
- Numeric specifics: negatives, zero, overflow, floating point tolerance
- Strings: charset, case sensitivity, unicode
- Usage pattern: one-shot or called repeatedly? Read-heavy or write-heavy?
- Is a correct brute force acceptable first, or is there a target complexity?

End with a one-line **restate of the problem** the candidate can read back to the interviewer.

### 2. Bounds of the inputs

- List the LeetCode constraints if known (sizes, value ranges, counts). Mark anything not certain as `assumed`.
- If the interviewer gives no bounds, list what to **ask** and what to **assume** (for example "I'll assume `n` up to `10^5`").
- Translate bounds into a **target complexity** and what it rules out, using this guide:

| Max `n` | Typical target |
|---|---|
| `<= 10` to `12` | `O(n!)` backtracking |
| `<= 20` to `25` | `O(2^n)` bitmask/backtracking |
| `<= 500` | `O(n^3)` |
| `<= 5000` | `O(n^2)` |
| `<= 10^5` to `10^6` | `O(n log n)` or `O(n)` |
| `>= 10^8` | `O(log n)` / math |

- Note overflow risk (Python ints are unbounded; call it out for Java/C++), recursion depth risk (Python default limit about `1000`), and memory per structure (for example an `n x n` table at `n = 10^5` is impossible).

### 3. Be mindful of

A checklist of pitfalls specific to this problem, ordered by how likely they are to bite:

- **Input hazards**: empty, single element, all equal, sorted/reverse sorted, max/min values, duplicates, negative or zero values, disconnected graph, cycles, self-loops, off-by-one at boundaries. Each hazard that matters becomes a test case in section 5.
- **Algorithm traps** for the chosen technique (for example Dijkstra: mark finalized on pop, not on push; sliding window: shrink condition; BFS: visited at enqueue vs dequeue; binary search: `mid` overflow and loop invariant).
- **Code-quality traps** in a plain doc: variable shadowing, mutating while iterating, mutable default args, forgetting to return in a branch.

### 4. Test cases and dry run

Google expects candidates to write their **own** tests and hand-trace them, because the doc cannot run code. The interviewer may give one example; the rest is on the candidate. Do this after writing code and before saying "done".

**Test plan**: 5-6 small cases, each with input, hand-computed expected output (derived from the problem, not from the code), and what it targets. Cover these categories, skipping any that do not apply:

1. **Happy path**: the given example or a small typical case.
2. **Tricky case**: the one that breaks the most likely wrong approach (the algorithm trap from section 3).
3. **Minimal / degenerate**: empty, single element, smallest allowed `n`.
4. **Negative / no-answer**: not found, unreachable, invalid input, impossible case.
5. **Boundary / extreme**: zeros, max values, duplicates, all equal, ties.
6. **Structural variant**: disconnected graph, cycle, skewed tree, sorted/reverse input.

**Dry run**: trace 2 cases against the actual code (happy path, then tricky case). Do not trace what the code is meant to do; trace what it does, line by line.

- Show a small state table with one row per loop iteration and columns for the key variables (for example heap, visited, answer-so-far, pointers).
- Narrate each row in one short phrase, and call out which invariant holds.
- End by comparing the final result with the expected output. If they differ, say where the trace diverged and fix it.

Show the table for the happy path in full; for the tricky case, show only the rows where it differs from the naive behavior. A worked example is in [reference.md](reference.md).

### 5. Extensions and follow-ups

Predict what the interviewer will ask after the base solution. For each, give the **one-to-three sentence answer** and the **complexity change**. Always include, when relevant:

- **Optimize**: better time or space; trade-offs between them; can a brute force be pruned or a precompute added?
- **Stream**: input arrives online; what state is kept; is the answer exact or approximate?
- **Doesn't fit in memory**: apply Size it, Stream it, Split it, Merge it (see [reference.md](reference.md)).
- **Distributed / scale**: partition by key, process locally, reduce small partials.
- **Dynamic updates**: data changes between queries; amortized or incremental structure (heap, BST, Fenwick, union-find).
- **Many queries**: preprocess once, answer fast; space cost.
- **Changed constraint**: negative weights, k lists instead of 2, duplicates allowed, 3D instead of 2D, "return the path not the value", "count all solutions".
- **Related problem**: the one-step variant a Google interviewer likes (name the LeetCode problem if known).

Skip follow-ups that make no sense for the problem; add problem-specific ones instead.

## Style

- Terse bullets over paragraphs. Phrase section 1 as spoken questions.
- Tie every item to the given problem or solution. If a solution was provided, point out which of its assumptions each follow-up breaks (for example "uses a `visited` set of size `O(V)`, which is the part that stops fitting in memory").
- If the provided solution has a correctness bug found during analysis, flag it first, before the five sections.
