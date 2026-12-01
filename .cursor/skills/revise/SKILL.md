---
name: revise
description: Builds an interview-prep study revision plan for one or more DSA topics (for example "trees", "graphs, heap") by reading the solved problems in this repository and mapping the concepts, patterns, and complexities they cover. Use when the user invokes revise or asks what to revise for a topic.
disable-model-invocation: true
---

# Revise

Turn the user's solved problems for given topics into a prioritized revision plan for coding interviews. The repo notes are the source of truth for what the user has actually practiced.

## Input

One or more topics, such as `trees`, `graphs, heap`, `dp`, or a narrow concept like `union find`. If none is given, ask for topics (offer the folder list below).

## Step 1: Locate the problems

Notes are markdown files under `src/my-website/`:

| Folder | Content |
|--------|---------|
| `neetcode150/<Topic>/` | NeetCode 150 problems |
| `others/<Topic>/` | Extra problems |
| `grind169/<Topic>/` | Grind 169 problems |
| `random/` | Concept notes (Union Find, Segment Tree, Sorting, Python/Java notes) |

1. List the topic folders and match each requested topic case-insensitively, including aliases (`dp` = Dynamic Programming, `bst`/`binary tree` = Trees/Tree, `bfs`/`dfs` = Graphs/Trees, `two pointer` = Two Pointers, `backtracking` = Backtrack).
2. A topic may live in several folders (for example `Trees` in `neetcode150` and `Tree` in `others`). Include all of them.
3. For cross-cutting concepts that are not a folder (`union find`, `dijkstra`, `monotonic stack`, `topological sort`, `binary search on answer`), search file contents with `rg -il` to find every relevant note.
4. Skip `_category_.json` and `intro.md`. Do not modify any files.
5. If a topic matches nothing, say so and suggest the closest folders.

## Step 2: Read every matched note

Read each note fully (batch the reads in parallel). Extract per problem:

- Problem name and difficulty if stated
- Core pattern/technique used (and alternative approaches present in the note)
- Stated time/space complexity (if missing, deduce it from the code and mark it `deduced`)
- Gotchas or edge cases the user wrote down
- Quality gaps: no complexity, no explanation, only one approach, unfinished code

Do not guess about a note you did not read.

## Step 3: Output the plan

Respond in chat using this structure. Be concrete to the user's problems; no generic filler.

### 1. Scope
Topics resolved, number of problems found per topic, and any topics with no notes.

### 2. Concept map
Group problems by **pattern**, not by file. For each pattern:

- **Pattern name** and the one-line trigger ("when you see X, think Y")
- Problems in the repo that use it (names only)
- Core invariant or idea in one or two sentences
- Complexity of the typical solution (`O(...)` time / space)

### 3. What to revise (prioritized)
Order by interview value, then by weakness. Mark each item:

- 🔴 **Must revise**: high-frequency interview pattern, or the notes show a gap (missing complexity, one approach only, tricky edge cases)
- 🟡 **Should revise**: common pattern, notes look solid but worth a refresher
- 🟢 **Skim**: niche or already well covered

For each 🔴/🟡 item give: what specifically to re-learn (for example "why bounds, not parent comparison, validates a BST"), the best problem in the repo to redo, and a variation to try cold.

### 4. Complexity and trade-off cheat sheet
A compact table: pattern | time | space | when to prefer it | main trade-off (for example recursion vs iterative stack, heap vs sort, BFS vs DFS, memoization vs tabulation).

### 5. Gaps in coverage
Interview-relevant concepts or classic problems for these topics that the repo does **not** cover yet. Keep to the few that matter most.

### 6. Revision schedule
A short, realistic order of attack. Default to three passes unless the user gives a time budget; adapt if they do:

1. **Recall**: re-solve 🔴 problems from a blank page, timed (about 20 min each)
2. **Variations**: attempt the "try cold" variants and the coverage gaps
3. **Verbalize**: explain each pattern out loud, including complexity and trade-offs (offer to run `quiz-me` on the same topics)

## Guidelines

- Keep it interview-aligned: patterns, recognition cues, complexity, edge cases, follow-up variations.
- Keep the plan scannable. Prefer tables and short bullets over paragraphs.
- If many topics are requested, keep each pattern entry brief rather than dropping topics.
- Use backticks for problem names, files, and complexities.
- End by offering `quiz-me` on the same topics.
