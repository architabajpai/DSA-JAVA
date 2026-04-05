# 📚 DSA Encyclopedia — Java Data Structures & Algorithms

A comprehensive, hands-on reference guide covering every essential DSA topic — with concept explanations, Java implementations, complexity analysis, and real-world production use cases.

---

## Stats

| | |
|---|---|
| Core Topics | 10 |
| Algorithms | 40+ |
| Code Examples | 30+ |
| Real-World Use Cases | 35+ |

---

## Topics Covered

| # | Topic | Key Concepts | Complexity Highlights |
|---|-------|-------------|----------------------|
| 01 | **Arrays** | Two Pointers, Sliding Window, Binary Search, Kadane's, Prefix Sums | O(1) access, O(log n) search |
| 02 | **Strings** | Sliding Window, KMP, Rabin-Karp, Manacher's, Anagram Detection | KMP O(n+m) |
| 03 | **Recursion** | Base Case, Call Stack, Memoization, Backtracking, N-Queens, D&C | Varies |
| 04 | **Sorting & Searching** | QuickSort, MergeSort, HeapSort, CountingSort, Binary Search on Answer | O(n log n) |
| 05 | **Linked List** | Singly/Doubly, Floyd's Cycle Detection, Reverse, Merge Sorted Lists | O(n) traversal |
| 06 | **Stack & Queue** | Monotonic Stack, Deque, BFS Queue, Expression Evaluation | O(1) push/pop |
| 07 | **Hashing** | HashMap, HashSet, Collision Handling, Rolling Hash | O(1) average |
| 08 | **Trees** | BST, AVL, Heap, Segment Tree, BFS/DFS Traversals | O(log n) BST ops |
| 09 | **Graphs** | BFS, DFS, Dijkstra, Topological Sort, Union-Find, Prim's, Kruskal's | O((V+E) log V) |
| 10 | **Dynamic Programming** | Memoization, Tabulation, Knapsack, LCS, Edit Distance, Coin Change, LIS | O(n²) typical |

---

## Features

- **Interactive Binary Search Visualizer** — step-by-step animation of the search algorithm
- **Tabbed Layout** — each topic has Concept / Implementation / Use Cases tabs
- **Complexity Tables** — color-coded Big-O for every operation
- **Real-World Use Cases** — production examples (Google, Netflix, NCBI BLAST, GPS, etc.)
- **Syntax-Highlighted Java Code** — with one-click copy buttons
- **Progress Indicator** — tracks which topic you're on
- **Keyboard Navigation** — Arrow keys to move between topics
- **Sidebar Search** — filter topics instantly
- **Responsive / Mobile Friendly** — hamburger menu on small screens

---

## Key Algorithms at a Glance

### Arrays
```java
// Two Sum (sorted) — O(n) time, O(1) space
public int[] twoSumSorted(int[] arr, int target) {
    int left = 0, right = arr.length - 1;
    while (left < right) {
        int sum = arr[left] + arr[right];
        if (sum == target)  return new int[]{left, right};
        else if (sum < target) left++;
        else                   right--;
    }
    return new int[]{};
}

// Kadane's Algorithm (Max Subarray) — O(n)
public int maxSubarray(int[] nums) {
    int maxSum = nums[0], cur = nums[0];
    for (int i = 1; i < nums.length; i++) {
        cur = Math.max(nums[i], cur + nums[i]);
        maxSum = Math.max(maxSum, cur);
    }
    return maxSum;
}
```

### Graphs
```java
// BFS — O(V + E)
public void bfs(Map<Integer, List<Integer>> graph, int start) {
    Set<Integer> visited = new HashSet<>();
    Queue<Integer> queue = new LinkedList<>();
    queue.add(start); visited.add(start);
    while (!queue.isEmpty()) {
        int node = queue.poll();
        for (int neighbor : graph.getOrDefault(node, List.of()))
            if (visited.add(neighbor)) queue.add(neighbor);
    }
}

// Dijkstra — O((V + E) log V)
public int[] dijkstra(int[][] graph, int src) {
    int n = graph.length;
    int[] dist = new int[n];
    Arrays.fill(dist, Integer.MAX_VALUE);
    dist[src] = 0;
    PriorityQueue<int[]> pq = new PriorityQueue<>(Comparator.comparingInt(a -> a[0]));
    pq.offer(new int[]{0, src});
    while (!pq.isEmpty()) {
        int[] cur = pq.poll();
        int d = cur[0], u = cur[1];
        if (d > dist[u]) continue;
        for (int v = 0; v < n; v++)
            if (graph[u][v] > 0 && dist[u] + graph[u][v] < dist[v]) {
                dist[v] = dist[u] + graph[u][v];
                pq.offer(new int[]{dist[v], v});
            }
    }
    return dist;
}
```

### Dynamic Programming
```java
// Coin Change — O(n·amount)
public int coinChange(int[] coins, int amount) {
    int[] dp = new int[amount + 1]; Arrays.fill(dp, amount + 1);
    dp[0] = 0;
    for (int a = 1; a <= amount; a++)
        for (int c : coins)
            if (c <= a) dp[a] = Math.min(dp[a], dp[a - c] + 1);
    return dp[amount] > amount ? -1 : dp[amount];
}

// LIS — O(n log n)
public int lis(int[] nums) {
    List<Integer> tails = new ArrayList<>();
    for (int n : nums) {
        int pos = Collections.binarySearch(tails, n);
        if (pos < 0) pos = -(pos + 1);
        if (pos == tails.size()) tails.add(n);
        else tails.set(pos, n);
    }
    return tails.size();
}
```

---

## Real-World Use Cases (Highlights)

| Topic | Example |
|-------|---------|
| Arrays / Binary Search | Google Search autocomplete ranking |
| Strings / KMP | `grep`, DNA sequence search (NCBI BLAST) |
| Sorting | Java's Timsort in `Arrays.sort()`, database ORDER BY |
| Linked List | Browser history (back/forward), LRU cache |
| Stack | Undo/Redo in editors, JavaScript call stack |
| Queue | OS process scheduling, BFS in social networks |
| Hashing | Redis key-value store, Git object storage |
| Trees | File systems, HTML DOM, database B-trees |
| Graphs | Google Maps (Dijkstra), Netflix recommendations |
| DP | Autocorrect (Edit Distance), video compression (Viterbi) |

---

## How to Use

1. Open `JAVA-DSA-HELP.html` in any modern browser — no installation needed.
2. Use the **left sidebar** to navigate between topics.
3. Use the **search bar** in the sidebar to filter topics.
4. Use **Arrow keys** (↑↓) for keyboard navigation.
5. Click **tabs** within each topic to switch between Concept / Code / Use Cases.
6. Hit **Copy** on any code block to copy the Java snippet.
7. Try the **interactive Binary Search visualizer** on the Arrays page.

---

## Requirements

- Any modern browser (Chrome, Firefox, Safari, Edge)
- Internet connection (for Google Fonts — JetBrains Mono & Sora)
- No build tools, no dependencies, no installation

---

## File Structure

```
JAVA-DSA-HELP.html   ← Single self-contained file (HTML + CSS + JS)
README.md            
```

---

*DSA Encyclopedia — Java Implementations & Real-World Use Cases*