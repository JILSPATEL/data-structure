# Hierholzer’s Algorithm

## Overview

Hierholzer’s Algorithm finds an **Eulerian trail** or **Eulerian circuit** in a graph.

- An **Eulerian trail** uses every edge exactly once and may start and end at different vertices.
- An **Eulerian circuit** uses every edge exactly once and ends at its starting vertex.
- Vertices may be visited more than once. The important rule is that each **edge** is used exactly once.

The algorithm works for directed and undirected graphs. The implementation below handles directed graphs.

## When to use it

Use Hierholzer’s Algorithm when a problem asks for a route that traverses every edge exactly once, such as:

- Reconstructing a route from directed tickets
- Finding a route through every street or connection once
- Constructing an Eulerian circuit in a graph

## Conditions for a solution

All vertices with edges must belong to one connected component (for a directed graph, the implementation verifies this by checking that every edge is consumed from the chosen start).

For a **directed graph**:

- Eulerian circuit: every vertex has equal in-degree and out-degree.
- Eulerian trail: one vertex has `out-degree = in-degree + 1`, one has `in-degree = out-degree + 1`, and all others have equal degrees.

For an **undirected graph**:

- Eulerian circuit: every vertex has even degree.
- Eulerian trail: exactly two vertices have odd degree.

## Key idea

Keep following unused edges until the current vertex has no unused outgoing edge. Add that vertex to a result list and backtrack. A vertex added late during this process belongs later in the final route, so reverse the result list at the end.

This stack-based process naturally inserts additional cycles into a route whenever it reaches a vertex that still has unused edges.

## Algorithm steps

1. Count the in-degree and out-degree of every vertex.
2. Check the directed Euler trail degree conditions and choose a valid start vertex:
   - For an open trail, start at the vertex with one extra outgoing edge.
   - For a circuit, start at any vertex with an outgoing edge.
3. Use a stack, initially containing the start vertex.
4. While the stack is not empty:
   - If its top vertex has an unused outgoing edge, consume that edge and push its destination.
   - Otherwise, pop the vertex and append it to a temporary route.
5. If the temporary route contains fewer than `E + 1` vertices, some edges were unreachable from the start, so no Eulerian trail exists.
6. Reverse the temporary route to get the final trail.

Each edge is consumed once. A per-vertex index remembers the next outgoing edge to process, avoiding repeated scans.

## Example

Consider this directed graph:

```text
0 -> 1
1 -> 0
0 -> 2
2 -> 0
```

The graph has four edges. Every vertex has equal in-degree and out-degree, so an Eulerian circuit is possible.

Use adjacency lists in this order:

```text
0: [1, 2]
1: [0]
2: [0]
```

### Walk-through

The stack starts as `[0]`.

1. Follow `0 -> 1`: stack is `[0, 1]`.
2. Follow `1 -> 0`: stack is `[0, 1, 0]`.
3. The top `0` still has an unused edge, so follow `0 -> 2`: stack is `[0, 1, 0, 2]`.
4. Follow `2 -> 0`: stack is `[0, 1, 0, 2, 0]`.
5. There are no unused edges left. Pop vertices into the temporary route:

```text
Temporary route: 0, 2, 0, 1, 0
```

6. Reverse it:

```text
Eulerian circuit: 0 -> 1 -> 0 -> 2 -> 0
```

Each of the four edges appears exactly once, and the route ends where it started.

## C++ implementation (directed graph)

The function below returns `true` and fills `trail` when a trail exists. It returns `false` for invalid endpoints, invalid degree conditions, or edges that cannot all be reached from the chosen start.

```cpp
#include <algorithm>
#include <utility>
#include <vector>
using namespace std;

bool findEulerianTrail(const vector<vector<int>>& graph, vector<int>& trail) {
    const int vertexCount = static_cast<int>(graph.size());
    vector<int> inDegree(vertexCount, 0);
    vector<int> outDegree(vertexCount, 0);
    int edgeCount = 0;

    // Count degrees and reject endpoints outside [0, vertexCount).
    for (int from = 0; from < vertexCount; ++from) {
        for (int to : graph[from]) {
            if (to < 0 || to >= vertexCount) {
                trail.clear();
                return false;
            }
            ++outDegree[from];
            ++inDegree[to];
            ++edgeCount;
        }
    }

    trail.clear();
    if (edgeCount == 0) {
        return true;
    }

    int start = -1;
    int startCandidates = 0;
    int endCandidates = 0;

    for (int vertex = 0; vertex < vertexCount; ++vertex) {
        const int difference = outDegree[vertex] - inDegree[vertex];
        if (difference == 1) {
            start = vertex;
            ++startCandidates;
        } else if (difference == -1) {
            ++endCandidates;
        } else if (difference != 0) {
            return false;
        }
    }

    // A trail is either an open path (one start and one end) or a circuit.
    if (!((startCandidates == 1 && endCandidates == 1) ||
          (startCandidates == 0 && endCandidates == 0))) {
        return false;
    }

    if (start == -1) {
        for (int vertex = 0; vertex < vertexCount; ++vertex) {
            if (outDegree[vertex] > 0) {
                start = vertex;
                break;
            }
        }
    }

    vector<int> nextEdge(vertexCount, 0);
    vector<int> stack = {start};
    vector<int> reversedTrail;
    reversedTrail.reserve(edgeCount + 1);

    while (!stack.empty()) {
        const int vertex = stack.back();

        if (nextEdge[vertex] < static_cast<int>(graph[vertex].size())) {
            // Consume this outgoing edge once, then continue from its endpoint.
            const int nextVertex = graph[vertex][nextEdge[vertex]];
            ++nextEdge[vertex];
            stack.push_back(nextVertex);
        } else {
            // No unused edge remains here; this vertex is fixed in reverse order.
            reversedTrail.push_back(vertex);
            stack.pop_back();
        }
    }

    // A valid trail contains one more vertex than the number of edges.
    if (static_cast<int>(reversedTrail.size()) != edgeCount + 1) {
        return false;
    }

    reverse(reversedTrail.begin(), reversedTrail.end());
    trail = move(reversedTrail);
    return true;
}
```

### Example call

```cpp
vector<vector<int>> graph = {
    {1, 2}, // 0 -> 1, 0 -> 2
    {0},    // 1 -> 0
    {0}     // 2 -> 0
};

vector<int> trail;
if (findEulerianTrail(graph, trail)) {
    for (int vertex : trail) {
        cout << vertex << ' ';
    }
    // Prints: 0 1 0 2 0
}
```

Add `#include <iostream>` to this example if compiling it as a complete program.

## Complexity

- **Time:** `O(V + E)` — degree counting and stack processing visit each vertex and edge a constant number of times.
- **Extra space:** `O(V + E)` — degree and edge-index arrays, the stack, and the output route.

## Notes

- The code uses a directed adjacency list. For an undirected graph, represent each edge in both endpoints’ adjacency lists and track edge IDs so that the two stored directions count as one original edge.
- With parallel edges, the adjacency-list entries are processed separately, so each edge occurrence is used once.
- If the graph has no edges, the function returns `true` with an empty trail.