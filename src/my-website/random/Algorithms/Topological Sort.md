# Topological Sort

A topological order of a **directed graph** lists every node so that for each edge `u -> v`, `u` comes before `v`.

- It exists **if and only if the graph is a DAG** (no directed cycles). So toposort doubles as cycle detection.
- It is usually **not unique**. Any order that respects all edges is valid.
- Trigger words: "prerequisites", "dependencies", "build order", "ordering constraints", "schedule", "alien/custom ordering".

Related problems in this repo: `Course Schedule`, `Course Schedule II`, `Alien Dictionary` (all under `neetcode150/Graphs`).

## Edge direction (the common bug)

Pick one convention and say it out loud: **edge `u -> v` means `u` must come before `v`.**

For `prerequisites = [[a, b]]` ("take `b` before `a`"), the edge is `b -> a`.

## 1. Kahn's algorithm (BFS with in-degrees)

1. Build the adjacency list and count `indegree[v]` (number of unmet dependencies).
2. Put every node with `indegree == 0` into a queue. These have no dependencies.
3. Pop a node, append it to `order`, and decrement `indegree` of each neighbour. A neighbour that reaches `0` is now ready, so push it.
4. If `len(order) < n`, some nodes never reached `indegree == 0`. They sit on or behind a cycle, so there is no valid order.

```python
from collections import defaultdict, deque

def topo_sort(n, edges):
    # edge (u, v) means u must come before v
    graph = defaultdict(list)
    indegree = [0] * n
    for u, v in edges:
        graph[u].append(v)
        indegree[v] += 1

    queue = deque(i for i in range(n) if indegree[i] == 0)
    order = []
    while queue:
        node = queue.popleft()
        order.append(node)
        for neighbour in graph[node]:
            indegree[neighbour] -= 1
            if indegree[neighbour] == 0:
                queue.append(neighbour)

    return order if len(order) == n else []  # [] means cycle

# Time Complexity: O(V + E), each node is enqueued once, each edge is relaxed once
# Space Complexity: O(V + E), adjacency list + indegree + queue
```

Applied to `Course Schedule II`:

```python
class Solution:
    def findOrder(self, numCourses: int, prerequisites: List[List[int]]) -> List[int]:
        graph = defaultdict(list)
        indegree = [0] * numCourses
        for a, b in prerequisites:
            graph[b].append(a)  # take b before a
            indegree[a] += 1

        queue = deque(i for i in range(numCourses) if indegree[i] == 0)
        order = []
        while queue:
            course = queue.popleft()
            order.append(course)
            for nxt in graph[course]:
                indegree[nxt] -= 1
                if indegree[nxt] == 0:
                    queue.append(nxt)
        return order if len(order) == numCourses else []
# Time Complexity: O(V + E)
# Space Complexity: O(V + E)
```

`Course Schedule` (can finish?) is the same code returning `len(order) == numCourses`.

## 2. DFS with 3 states (post-order)

Each node is in one of three states:

- `0` unvisited
- `1` on the **current recursion path**
- `2` fully processed

Reaching a node in state `1` means we looped back onto the current path, so there is a cycle. A node is appended to `order` **after** all its neighbours are done (post-order).

```python
def topo_sort_dfs(n, edges):
    # edge (u, v) means u must come before v
    graph = defaultdict(list)
    for u, v in edges:
        graph[u].append(v)

    state = [0] * n
    order = []

    def has_cycle(node):
        if state[node] == 1:
            return True
        if state[node] == 2:
            return False
        state[node] = 1
        for neighbour in graph[node]:
            if has_cycle(neighbour):
                return True
        state[node] = 2
        order.append(node)  # post-order: node is added after everything it points to
        return False

    for node in range(n):
        if state[node] == 0 and has_cycle(node):
            return []
    return order[::-1]  # reverse post-order

# Time Complexity: O(V + E)
# Space Complexity: O(V + E), recursion stack can be O(V) on a long chain
```

Why reverse? A node is appended only after everything it points to has been appended, so `order` has dependents first. Reversing puts dependencies first.

The notes for `Course Schedule II` and `Alien Dictionary` skip the reverse by storing edges the other way round (`graph[course]` holds its prerequisites). Then post-order already lists prerequisites first. Both are fine as long as the edge direction and reversal agree.

## Kahn's vs DFS

| | Kahn's (BFS) | DFS 3-state |
|---|---|---|
| Time / space | `O(V + E)` / `O(V + E)` | `O(V + E)` / `O(V + E)` |
| Cycle detection | `len(order) < n` | hitting a state-`1` node |
| Recursion | none, so no stack overflow on long chains | yes (Python's limit is about 1000) |
| Gives layers / levels | yes, process the queue level by level | no |
| Lexicographically smallest order | yes, use a min-heap instead of a queue (`O(E + V log V)`) | awkward |
| Order built | front to back | back to front (reverse needed) |

Default to Kahn's in interviews. It is iterative, the cycle check is one line, and it handles the common follow-ups.

## Common variations

- **Is the order unique?** Yes only if the queue holds exactly one node at every step.
- **Minimum number of rounds (for example `Parallel Courses`):** process Kahn's by level. The number of levels is the answer.

```python
rounds = 0
while queue:
    rounds += 1
    for _ in range(len(queue)):
        node = queue.popleft()
        # same relax logic
```

- **Alien Dictionary:** compare adjacent words, and the first differing letters give an edge. Handle the prefix trap (`"abc"` before `"ab"` is invalid). Make sure letters that never appear in an edge still show up in the output (use the full set of letters, not only the keys of `graph`).
- **Longest path in a DAG / project duration:** run DP in topological order, `dist[v] = max(dist[v], dist[u] + w)`.

## Pitfalls

- Reversing the edge direction (`[a, b]` is `b -> a`).
- Forgetting isolated nodes. They have `indegree == 0` and must be in the output.
- Forgetting the cycle check (`len(order) == n`).
- In the DFS version, using a plain `visited` set. It can't tell "on the current path" from "done", so it gives false cycles on a directed graph. That only works for undirected graphs, with a parent check.
- Duplicate edges. With Kahn's, a duplicate `u -> v` increments `indegree[v]` twice, and it is also decremented twice, so it is fine. Just don't dedupe on one side only.
