# Reference: how Google runs DSA interviews

## Format (from Google's own prep guides and candidate reports)

- 45 minutes; about 5 for intro, about 5 for candidate questions, about 35-40 for the problem.
- A Google Doc (syntax highlighting at most, no IDE, usually cannot run code) is the virtual whiteboard. Real code is expected, not pseudocode; if you forget a library API, say so and postulate a conforming one.
- Language choice: C, C++, Go, Java, JavaScript, Python.
- One base problem plus follow-ups; a good split is about 20 min base, about 20 min follow-ups.
- Scored on four areas (1 to 4 each): Algorithms, Coding, Communication, Problem Solving.

## What Google tells candidates to do

- **Clarify**: prompts are deliberately underspecified; interviewers watch which constraints you consider important. Common asks: "How big could the input be?", "What happens with bad inputs?", "How often will we run this?"
- **Explain**: think out loud, state and check assumptions. If silence helps you think, take a minute or two, then summarize what you considered.
- **Improve**: reach the simplest solution fast; brute force first is fine as a benchmark, but do not get stuck polishing the worst algorithm. Discuss time and space trade-offs; consider disk, memory, and network too.
- **Test**: dry-run your own code on a normal case plus edge cases (empty, one element, all equal, extreme parameters).
- Take interviewer hints seriously; they are usually steering toward a better solution.

## Writing your own tests and dry runs

Google's guidance: test your own code and make sure it is readable and bug-free; test out loud on the example and on edge cases (empty, one element, all equal, extreme parameters). The interviewer usually gives at most one example, so the candidate is expected to generate the rest and trace them by hand. Typical flow: finish code, say "let me test it", trace the given example, then one or two edge cases, fixing any bug found.

Worked example, Path with Maximum Probability, tricky case: `n=3`, `edges=[[0,1],[1,2],[0,2]]`, `p=[0.5,0.5,0.2]`, `start=0`, `end=2`, expected `0.25`.

| Step | Pop | visited after | Updates to `max_prob` | Heap after |
|---|---|---|---|---|
| init | | `{}` | `[1.0, 0, 0]` | `[(-1.0, 0)]` |
| 1 | `(-1.0, 0)` | `{0}` | node `1` to `0.5`, node `2` to `0.2` | `[(-0.5, 1), (-0.2, 2)]` |
| 2 | `(-0.5, 1)` | `{0, 1}` | node `2` to `0.25` (beats `0.2`) | `[(-0.25, 2), (-0.2, 2)]` |
| 3 | `(-0.25, 2)` | `{0, 1, 2}` | `2 == end`, return `0.25` | |

Result `0.25` equals the expected value. A solution that marks nodes visited on push would skip the step 2 update and return `0.2`, so this one case catches that bug.

## Follow-up behavior

Follow-ups are often where the hire decision is made: the base problem shows fundamentals, the follow-up shows whether you understand why the solution works. Typical shapes:

- Remove or change a constraint (`2` lists becomes `K` lists; non-overlapping becomes overlapping).
- Change the objective but keep the structure (count islands becomes find the water cell whose flip merges the most islands).
- Frequent updates (static tree becomes tree with inserts/deletes; recency cache becomes frequency-aware).
- Scale: does not fit in memory, is a stream, or needs multiple machines.
- Query pattern: preprocess so queries are `O(1)` or `O(log n)`; state the space cost.

Habit that matches this: after solving, spend as long again asking "what if the input is bigger / a stream / does not fit in memory / changes?"

## Scaling playbook: Size it, Stream it, Split it, Merge it

1. **Size it**: state what the solution stores and estimate bytes (for example "`2*10^9` distinct IDs at about `50` bytes is about `100 GB`, so the hash map does not fit"). Say which part breaks and which part is fine.
2. **Stream it**: can one pass with bounded state work? Running sum/max/count is `O(1)`; top-k with a size-`k` min-heap is `O(k)`; median of a stream is two heaps; random sample is reservoir sampling; approximate counts/distinct use Count-Min Sketch / HyperLogLog / Bloom filter.
3. **Split it**: hash-partition into buckets with `hash(key) % P` so all occurrences of a key land together, then run the original in-memory solution per bucket. For ordering problems use external merge sort (sorted runs on disk, then `k`-way merge with a min-heap). Across machines: each owns hash ranges, processes locally, sends back a small result. Describe the pattern before naming any framework.
4. **Merge it**: counts per key concatenate; global top-k is top-k of each partition then heap-merge; sorted output is `k`-way merge; dedupe works per bucket; max/min/sum combine because they are associative and commutative.

Close with cost: passes over the data, disk versus memory bound, exact versus approximate.

Chunked reads: handle records split across buffer boundaries (carry-over buffer), malformed records, and empty files.

## Follow-up cheat sheet by problem pattern

| Pattern | Likely follow-ups |
|---|---|
| Array / hash map counting | stream, huge file (partition by hash), approximate counts, top-k |
| Sorting / intervals | `K` sorted lists (heap, `O(N log K)`), too large for memory (external merge), overlapping input |
| Two pointers / sliding window | stream (keep only window), variable-size window, unsorted input |
| Binary search | unknown length / infinite array (exponential search), rotated, duplicates, floating point |
| Tree / BST | frequent insert/delete (augment with subtree sizes), iterative instead of recursive, very deep tree, serialize |
| Graph traversal | disconnected, directed vs undirected, weighted, huge graph not in memory, dynamic edges (union-find), return path |
| Shortest path | negative weights (Bellman-Ford), many queries (preprocess), unweighted (BFS), A* with heuristic |
| Heap / top-k | stream, `k` very large, ties, distributed top-k |
| DP | reduce space (rolling array), reconstruct the answer, count ways instead of optimize, larger constraint (bitmask, meet in the middle) |
| Backtracking | prune, count only, dedupe with duplicates in input, iterative generation |
| Design (LRU/LFU etc.) | add frequency, TTL, thread safety, persistence |
| Strings | unicode, streaming characters, very long strings, multiple patterns (trie, Aho-Corasick) |

## Sources used

- Google, "Preparing for Google technical internship interviews" (services.google.com): Explain / Clarify / Improve / Practice guidance; coding doc is the virtual whiteboard.
- Google Research, "The Google Technical Interview" (XRDS, 2013): clarify input size, bad inputs, run frequency; brute force first is fine; Big O as common language.
- Prepfully, "Ace the Google Software Engineer interview" guide: four-part rubric, 20/20 pacing, follow-ups as the signal.
- PracHub, Google SWE prep guide: streaming, external sort, hash partitioning, two-heap median, chunk boundaries.
- Luna interview blog and hack2interview: size it / stream it / split it / merge it scaling answer.
- Candidate reports (r/leetcode, PracHub Senior+ experience): Doc-based format, `K`-list and out-of-memory follow-ups.
