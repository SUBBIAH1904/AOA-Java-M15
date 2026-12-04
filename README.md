
# EX 5A 0/1 Knapsack Problem - Branch&Bound 
## DATE: 02.12.2026
## AIM:
To Write a Java program to solve 0/1 Knapsack problem using Branch and Bound Approach.
You are heading a college entrepreneurship cell that can invest in up to N student‑startups.

For each startup i you know: cost[i]  — the amount (in ₹ lakh) required to join the showcase profit[i] — the estimated profit (in ₹ lakh) you’ll gain if it succeeds You have a total budget of B ₹ lakh. Pick a subset of startups so that the sum of costs ≤ B and the sum of profits is maximised.

Because N can be as large as 50, a plain exhaustive search (2^N) is too slow.

The recommended approach is Branch & Bound with a fractional‑knapsack upper bound (but any algorithm that meets the constraints is accepted). 

Input Format

N

B

cost[1] cost[2] … cost[N]

profit[1] profit[2] … profit[N]

1 ≤ N ≤ 50

1 ≤ B ≤ 1 000 000

1 ≤ cost[i], profit[i] ≤ 10 000 

Output Format

maxProfit

For example:




## Algorithm:

1. Read the number of startups **N**, the available budget **B**, and the arrays **cost[]** and **profit[]**.
2. Sort the startups in descending order of **profit-to-cost ratio** to improve bound tightness.
3. Use a **Depth-First Search Branch & Bound** approach:

   * Maintain current cost, current profit, and current index.
4. Compute an **upper bound** for each node using the **fractional knapsack** idea:

   * Add full projects while possible.
   * Add fractional part of the next project to estimate maximum possible profit.
5. If the upper bound ≤ current best profit → **prune** the branch.
6. Recursively explore:

   * Including the current project (if cost ≤ B)
   * Excluding the current project
7. Keep track of the **best maximum profit** found.
8. Print the maximum achievable profit.

---


## Program:

```
Program to implement Knapsack Problem
Developed by: SUBBIAH S
Register Number: 212223220111
```
```
import java.util.*;

public class StartupShowcaseOptimizer {

    static int N, B;
    static int[] c, p;
    static int best = 0;

    static double bound(int idx, int cw, int cv) {
        if (cw >= B) return cv;

        double boundProfit = cv;
        int totalCost = cw;

        for (int i = idx; i < N; i++) {
            if (totalCost + c[i] <= B) {
                totalCost += c[i];
                boundProfit += p[i];
            } else {
                int remain = B - totalCost;
                boundProfit += p[i] * ((double) remain / c[i]);
                break;
            }
        }
        return boundProfit;
    }

    static void dfs(int idx, int cw, int cv) {
        if (idx == N) {
            best = Math.max(best, cv);
            return;
        }

        double ub = bound(idx, cw, cv);
        if (ub <= best) return;

        if (cw + c[idx] <= B)
            dfs(idx + 1, cw + c[idx], cv + p[idx]);

        dfs(idx + 1, cw, cv);
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        N = sc.nextInt();
        B = sc.nextInt();

        int[] cost = new int[N];
        int[] prof = new int[N];

        for (int i = 0; i < N; i++) cost[i] = sc.nextInt();
        for (int i = 0; i < N; i++) prof[i] = sc.nextInt();
        sc.close();

        Integer[] idx = new Integer[N];
        Arrays.setAll(idx, i -> i);
        Arrays.sort(idx, Comparator.comparingDouble(i -> -(double) prof[i] / cost[i]));

        c = new int[N];
        p = new int[N];
        for (int i = 0; i < N; i++) {
            c[i] = cost[idx[i]];
            p[i] = prof[idx[i]];
        }

        dfs(0, 0, 0);
        System.out.println(best);
    }
}
```

---


## Output:

<img width="744" height="269" alt="image" src="https://github.com/user-attachments/assets/ceb406bd-338a-4961-a311-cb0c5a9ff6e8" />


---


## Result:
The program successfully solved 0/1 Knapsack problem using branch & bound and output is verified. 

# EX 5B Topological Sort - Khan's Algorithm
## DATE: 02.12.2026
## AIM:
To write a Java program to for given constraints.
Problem Description:
A software development team is preparing for a product release. The release consists of multiple tasks, each dependent on other tasks being completed first. You are to determine a valid order in which all tasks can be completed. If it's not possible due to cyclic dependencies, output that the release cannot be scheduled.

Each task is labeled from 0 to n-1. The dependencies are provided in the form of pairs [a, b] which means task a depends on task b.

Implement a program to find a valid task execution order using topological sort.

Input Format:

An integer n — number of tasks.

An integer m — number of dependencies.

m lines follow with two integers a and b — representing a depends on b.

Output Format:

If a valid order exists, print the task numbers in a possible execution order (space-separated).

If not, print "Release cannot be scheduled".

<img width="341" height="363" alt="image" src="https://github.com/user-attachments/assets/f0355541-4f66-49da-bcd3-171a799a7c1f" />

## Algorithm:

1. Read the number of tasks `n` and dependencies `m`.
2. Create an adjacency list for the directed graph.
3. Create an indegree array to count incoming edges for each task.
4. For each dependency pair `[a, b]`, add edge `b → a` and increase indegree of `a`.
5. Add all tasks with indegree **0** into a queue (tasks with no dependencies).
6. While queue is not empty:

   * Remove a task from the queue → add it to the result list
   * Reduce indegree of its adjacent tasks
   * If any task's indegree becomes 0, add it to the queue
7. If the result list contains all tasks → valid schedule
8. Otherwise, a cycle exists → print **"Release cannot be scheduled"**

---


## Program:

```
Program to implement Topological Sort
Developed by: SUBBIAH S
Register Number: 212223220111
```
```
import java.util.*;

public class prog {

    public static List<Integer> findTaskOrder(int n, int[][] dependencies) {
        List<List<Integer>> adj = new ArrayList<>();
        for (int i = 0; i < n; i++) adj.add(new ArrayList<>());

        int[] indegree = new int[n];

        for (int[] dep : dependencies) {
            int a = dep[0];
            int b = dep[1];
            adj.get(b).add(a);
            indegree[a]++;
        }

        Queue<Integer> q = new LinkedList<>();
        for (int i = 0; i < n; i++) {
            if (indegree[i] == 0) q.add(i);
        }

        List<Integer> order = new ArrayList<>();

        while (!q.isEmpty()) {
            int node = q.poll();
            order.add(node);

            for (int next : adj.get(node)) {
                indegree[next]--;
                if (indegree[next] == 0) q.add(next);
            }
        }

        if (order.size() != n) return null;
        return order;
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int n = sc.nextInt();
        int m = sc.nextInt();

        int[][] dependencies = new int[m][2];
        for (int i = 0; i < m; i++) {
            dependencies[i][0] = sc.nextInt();
            dependencies[i][1] = sc.nextInt();
        }

        List<Integer> result = findTaskOrder(n, dependencies);

        if (result == null) {
            System.out.println("Release cannot be scheduled");
        } else {
            for (int task : result) {
                System.out.print(task + " ");
            }
        }
    }
}
```

---


## Output:

<img width="956" height="550" alt="image" src="https://github.com/user-attachments/assets/8ae1a6b2-acb4-401e-86f7-ea9bf0000a3d" />


---


## Result:
The program successfully implemented and the expected output is verified.

# EX 5C Graph coloring
## DATE: 02.12.2026
## AIM:
To write a Java program to for given constraints.
Problem Description:
In a hilly region, several radio towers are installed to provide communication services. However, due to signal interference, two adjacent towers (i.e., in communication range of each other) must not use the same frequency channel.

You are given N radio towers and their communication ranges represented as an undirected graph. Your task is to assign channels (colors) to these towers using at most M channels such that no two adjacent towers use the same channel.

Write a program to determine if such an assignment is possible or not.

Input Format:
First line contains two integers: N (number of towers), and M (number of available frequency channels).

Next line contains an integer E — number of edges representing the communication range.

Next E lines contain two integers u and v — representing that tower u and tower v are within range (0-based index).

Output Format:
Print "YES" if it's possible to assign frequencies to towers such that no two adjacent towers have the same frequency.

Otherwise, print "NO".

<img width="182" height="440" alt="image" src="https://github.com/user-attachments/assets/b32078a2-c79d-4a25-88c4-e51144b5456f" />


## Algorithm:

1. Read inputs: number of towers **N**, number of channels **M**, and number of edges **E**.
2. Build an adjacency list to represent the undirected graph of tower communication range.
3. Maintain a `color[]` array of size `N` initialized to 0 (uncolored).
4. Use a **recursive backtracking function**:

   * For each tower, try assigning a channel `1` to `M`.
   * Before assigning, check using `isSafe()` that no adjacent tower has the same color.
5. If assigning a color leads to a valid configuration for all towers → return **true**.
6. If no color can be assigned for a tower → backtrack and try another color.
7. If no assignment is possible → print **"NO"**, otherwise **"YES"**.

---


## Program:

```
Program to implement Graph Coloring
Developed by: SUBBIAH S
Register Number: 212223220111
```
```
import java.util.*;

public class RadioTowerChannelAssignment {

    private static boolean isSafe(List<List<Integer>> graph, int node, int[] color, int c) {
        for (int neighbor : graph.get(node)) {
            if (color[neighbor] == c)
                return false;
        }
        return true;
    }

    public static boolean isColorable(List<List<Integer>> graph, int[] color, int node, int m, int n) {
        if (node == n)
            return true;

        for (int c = 1; c <= m; c++) {
            if (isSafe(graph, node, color, c)) {
                color[node] = c;

                if (isColorable(graph, color, node + 1, m, n))
                    return true;

                color[node] = 0;
            }
        }
        return false;
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int n = sc.nextInt();
        int m = sc.nextInt();
        int e = sc.nextInt();

        List<List<Integer>> graph = new ArrayList<>();
        for (int i = 0; i < n; i++)
            graph.add(new ArrayList<>());

        for (int i = 0; i < e; i++) {
            int u = sc.nextInt();
            int v = sc.nextInt();
            graph.get(u).add(v);
            graph.get(v).add(u);
        }

        int[] color = new int[n];

        if (isColorable(graph, color, 0, m, n))
            System.out.println("YES");
        else
            System.out.println("NO");

        sc.close();
    }
}
```

---


## Output:

<img width="931" height="549" alt="image" src="https://github.com/user-attachments/assets/fdced9d4-60e9-4db6-a69c-b2cbf53acb7d" />


---


## Result:
The program successfully implemented and the expected output is verified.

# EX 5D Flower Planting.
## DATE: 02.12.2026
## AIM:
To write a Java program to for given constraints.
You are given n gardens, labelled from 1 to n.

You also have a list called paths, where each element paths[i] = [xi, yi] represents a bidirectional road connectingthe  garden xi and garden yi.

You want to plant one flower in each garden, and there are exactly 4 types of flowers labelled as 1, 2, 3, and 4.

Your goal is to plant flowers such that:

No two connected gardens (i.e., connected via a path) have the same flower type.

Return any valid flower assignment as an array where:

answer[i] is the flower type planted in the (i+1) ᵗʰ garden

It is guaranteed that:

No garden is connected to more than 3 other gardens

A valid flower assignment always exists

<img width="177" height="292" alt="image" src="https://github.com/user-attachments/assets/36aa40cb-1cdd-4746-b1a6-fc51ce6e96aa" />

## Algorithm:

1. Read the number of gardens **n** and number of paths **m**.
2. Build an adjacency list to represent the bidirectional paths between gardens.
3. Create an array `res[]` of size `n` to store the assigned flower types.
4. For each garden:

   * Check all its neighbours and mark the flower types used by those neighbours.
   * Assign the **smallest flower type (1 to 4)** that is not used by its neighbours.
5. Print the resulting flower assignment.
6. Since each garden has at most 3 neighbours, at least one of the four flower types will always be available.

---


## Program:

```
Program to implement Flower Planting
Developed by: SUBBIAH S
Register Number: 212223220111
```
```
import java.util.*;

public class GardenFlowerPlanner {

    public static int[] assignFlowers(int n, int[][] paths) {
        @SuppressWarnings("unchecked")
        List<Integer>[] adj = new ArrayList[n];
        for (int i = 0; i < n; i++) adj[i] = new ArrayList<>();

        for (int[] p : paths) {
            int u = p[0] - 1;
            int v = p[1] - 1;
            adj[u].add(v);
            adj[v].add(u);
        }

        int[] res = new int[n];

        for (int i = 0; i < n; i++) {
            boolean[] used = new boolean[5];

            for (int nei : adj[i]) {
                if (res[nei] != 0)
                    used[res[nei]] = true;
            }

            for (int f = 1; f <= 4; f++) {
                if (!used[f]) {
                    res[i] = f;
                    break;
                }
            }
        }

        return res;
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        int n = sc.nextInt();
        int m = sc.nextInt();

        int[][] paths = new int[m][2];
        for (int i = 0; i < m; i++) {
            paths[i][0] = sc.nextInt();
            paths[i][1] = sc.nextInt();
        }

        int[] result = assignFlowers(n, paths);

        for (int flower : result) {
            System.out.print(flower + " ");
        }
        System.out.println();

        sc.close();
    }
}
```

---


## Output:

<img width="509" height="554" alt="image" src="https://github.com/user-attachments/assets/ec94ee3c-fe5f-4efc-9a20-134d5d094958" />

---


## Result:
The program successfully implemented and the expected output is verified.

# EX 5E Minimum Spanning Tree -Boruvka's Algorithm
## DATE: 02.12.2026
## AIM:
To write a Java program to for given constraints.
Boruvka's Algorithm - Minimum Spanning Tree

Find the MST using Boruvka's Algorithm for a weighted undirected graph.
<img width="292" height="235" alt="image" src="https://github.com/user-attachments/assets/06246b27-37a9-40a8-bd7a-37a1d5187cd1" />

## Algorithm:

1. Read the number of vertices **V** and edges **E**.
2. Initialize each vertex as its own component using **Disjoint Set Union (DSU)**.
3. While more than one component exists:

   * Create an array `cheapest[]` to store the cheapest edge for each component.
   * For each edge, determine the components of its endpoints using DSU:

     * If they belong to different components, update the cheapest edge for those components.
   * For every component, add the cheapest edge to the MST if it does not form a cycle.
   * Union the components connected by these edges and reduce the component count.
4. Continue until only one component remains.
5. Print all selected MST edges and the total weight.

---


## Program:

```
Program to implement Minimum Spanning Tree
Developed by: SUBBIAH S
Register Number: 212223220111
```
```
import java.util.*;

public class BoruvkaMST {
    static int[] parent;
    static int[] rank;

    static int find(int i) {
        if (parent[i] != i)
            parent[i] = find(parent[i]);
        return parent[i];
    }

    static void union(int x, int y) {
        int rootX = find(x);
        int rootY = find(y);

        if (rootX == rootY) return;

        if (rank[rootX] < rank[rootY])
            parent[rootX] = rootY;
        else if (rank[rootY] < rank[rootX])
            parent[rootY] = rootX;
        else {
            parent[rootY] = rootX;
            rank[rootX]++;
        }
    }

    static int boruvkaMST(int V, List<Edge> edges) {
        parent = new int[V];
        rank = new int[V];
        int numTrees = V;
        int MSTweight = 0;

        for (int v = 0; v < V; v++) {
            parent[v] = v;
            rank[v] = 0;
        }

        while (numTrees > 1) {
            Edge[] cheapest = new Edge[V];

            for (Edge e : edges) {
                int set1 = find(e.src);
                int set2 = find(e.dest);

                if (set1 == set2) continue;

                if (cheapest[set1] == null || e.weight < cheapest[set1].weight)
                    cheapest[set1] = e;

                if (cheapest[set2] == null || e.weight < cheapest[set2].weight)
                    cheapest[set2] = e;
            }

            for (int i = 0; i < V; i++) {
                Edge e = cheapest[i];
                if (e != null) {
                    int set1 = find(e.src);
                    int set2 = find(e.dest);

                    if (set1 == set2) continue;

                    MSTweight += e.weight;
                    System.out.println("Edge: " + e.src + "-" + e.dest + " Weight: " + e.weight);
                    union(set1, set2);
                    numTrees--;
                }
            }
        }

        return MSTweight;
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        int V = sc.nextInt();
        int E = sc.nextInt();

        List<Edge> edges = new ArrayList<>();
        for (int i = 0; i < E; i++) {
            edges.add(new Edge(sc.nextInt(), sc.nextInt(), sc.nextInt()));
        }

        int totalWeight = boruvkaMST(V, edges);
        System.out.println("Total Weight of MST: " + totalWeight);

        sc.close();
    }
}

class Edge {
    int src, dest, weight;
    Edge(int s, int d, int w) {
        src = s;
        dest = d;
        weight = w;
    }
}
```

---


## Output (Example):

<img width="869" height="540" alt="image" src="https://github.com/user-attachments/assets/7a8fe68f-2ec5-4cf9-89d4-189851fafc23" />


---


## Result:
The program successfully implemented and the expected output is verified.
