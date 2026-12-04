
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
