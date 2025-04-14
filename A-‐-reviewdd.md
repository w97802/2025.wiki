~~~markdown
# Binary Search - 704

## Problem Restatement
You are given an array of **distinct** integers `nums`, sorted in **ascending order**, and an integer `target`. Implement a function to **search** for `target` within `nums`. If it exists, then **return its index**; otherwise, **return -1**.

**Goal**: Must run in **O(log n)** time.  
**Examples**:  
1. **Input**: nums = `[-1, 0, 2, 4, 6, 8]`, target = `4`  
   **Output**: 3

2. **Input**: nums = `[-1, 0, 2, 4, 6, 8]`, target = `3`  
   **Output**: -1  

Constraints:
- 1 <= nums.length <= 10,000
- -10,000 < nums[i], target < 10,000

---

## Stage-by-Stage Solution Outline

### Step 1: Understanding and Visualization
1. **Clarify**  
   - We have a sorted array of distinct integers.  
   - We want to quickly find if `target` exists. If yes, return the index; otherwise return -1. 

2. **Visualize**  
   - Example: nums = `[0, 2, 3, 5, 9]`, target = `3`.  
     - The sorted nature hints that we don’t need to scan from left to right.  
   - **Edge Cases**  
     - If `nums` has 1 element.  
     - If `target` is smaller than all elements or larger than all elements.  

3. **Happy Path Example (different from given)**  
   - Suppose `nums = [2, 5, 8, 11, 14]`, target = `8`.  
     - We expect index = 2.

### Step 2: Brute Force Approach
1. **Method**  
   - Scan each element from left to right. Check if `nums[i] == target`. If so, return `i`; if we reach the end without finding it, return -1.
2. **Complexity**  
   - Time: O(n). This is not good enough when n is large, and we are asked for O(log n).

### Step 3: Optimization (Binary Search)
1. **Why Binary Search?**  
   - The array is sorted. We can repeatedly halve our search space.
2. **Key Idea**  
   - Use two pointers: `left` and `right`. Compute `mid = (left + right)/2`. Compare `nums[mid]` with `target` to decide which half to discard.

### Step 4: Walk-Through (Optimized)
Using the **happy path** `nums = [2, 5, 8, 11, 14]`, `target = 8`:
1. `left = 0`, `right = 4`.  
2. `mid = (0 + 4) / 2 = 2`. `nums[2] = 8`.  
3. We found the target, return `2`.

### Step 5: Implementation

Below is the **iterative** version with comments for every line, written in Java-like pseudocode:

```java
public class Solution {
    public int search(int[] nums, int target) {
        // Initialize pointers at the start and end of the array
        int left = 0;                
        int right = nums.length - 1; 

        // While we still have a valid search range
        while (left <= right) {
            // Pick the middle position (avoid overflow with left + (right-left)/2)
            int mid = left + (right - left) / 2;  

            // If the value at mid is our target, immediately return mid
            if (nums[mid] == target) {
                return mid;
            }
            // If the target is bigger, we move left pointer to mid + 1
            else if (nums[mid] < target) {
                left = mid + 1;    
            }
            // Otherwise, the target must be in the left side, so move right pointer
            else {
                right = mid - 1;
            }
        }
        // If we exit the loop, target was not found, so return -1
        return -1;
    }
}
```

- **Time Complexity**: O(log n) because each iteration cuts the search range in half.  
- **Space Complexity**: O(1) because we only use a few pointers (left, right, mid).

#### Intuitive Time Complexity Explanation
- Imagine you have 100 elements. You look in the middle, and decide if the target is on the left or right. Now you have 50 elements left. Then 25, 12, 6, 3, 1... So about **log base 2 of n** steps.

---

## Active Recall Q&A (Specific to 704)

1. **Q**: What’s the advantage of binary search over a simple linear search for a sorted array?  
   **A**: Binary search works in O(log n), while linear search works in O(n). For large n, O(log n) is much faster.

2. **Q**: Why are we able to “discard half” of the array each time?  
   **A**: Because the array is sorted. If `nums[mid] < target`, we know all elements to the left of `mid` are also less than `target`.

3. **Q**: In which scenario does the function return -1?  
   **A**: If we finish our while-loop without finding `target`.

4. **Q**: Are there any boundary-case pitfalls to watch out for?  
   **A**: Handling loops when `left` surpasses `right`, ensuring `mid` is calculated safely, and dealing with an array of length 1.

---

## Generalized Q&A (Common Pitfalls / Patterns)

1. **Q**: If the array has negative and positive values, does binary search still work?  
   **A**: Yes, as long as the array is sorted, it doesn’t matter the sign of the elements.

2. **Q**: How do we avoid integer overflow for `mid` if `left` and `right` are large (say near `Integer.MAX_VALUE`)?  
   **A**: Use `mid = left + (right - left) / 2`, rather than `mid = (left + right) / 2`.

3. **Q**: What is the typical best-case time complexity for binary search?  
   **A**: **O(1)** in the best case (if the target is found at the first `mid` check).

4. **Q**: Is extra space needed for binary search?  
   **A**: Typically no. We only use a few extra variables, so O(1) space.

---

## Summary of the Problem’s Category and Key Optimization Steps
- **Category**: Binary Search (pattern: searching a sorted array)
- **Brute Force**: Linear Search → O(n) time
- **Optimized**: Binary Search → O(log n) time
- **Key Optimization**: Taking advantage of the sorted array to cut the search space in half each iteration.

### Q&A for the Summary

1. **Q**: Why does binary search have O(log n) complexity?  
   **A**: Because each comparison lets us eliminate half of the possible positions.

2. **Q**: What if the array was unsorted?  
   **A**: Then binary search is not guaranteed to work correctly. We’d typically do O(n) or we’d find other data structures or sorting first.

---

## Variations / Follow-Up Interview Questions
1. **Variation**: Return the insertion position if the target is not found.  
   - **Change**: Instead of returning -1, we’d return `left`, which indicates where the target could be inserted.  
2. **Variation**: If there could be duplicates in the array, still searching for the leftmost or rightmost occurrence.  
   - **Change**: Adjust logic to continue searching in `left` half or `right` half if `nums[mid] == target`, depending on whether we want the first or last occurrence.

### Example Code Change for Insertion Position
```java
public int searchOrInsert(int[] nums, int target) {
    int left = 0;
    int right = nums.length - 1;
    while (left <= right) {
        int mid = left + (right - left) / 2;
        if (nums[mid] == target) {
            return mid;
        } else if (nums[mid] < target) {
            left = mid + 1;
        } else {
            right = mid - 1;
        }
    }
    // If not found, left is the correct insert position
    return left;
}
```
- Explanation: If `target` not found, we return `left`, the position where it would fit.

---

## Analogy Explanation (Like You’re 5 Years Old)
Imagine you have a big picture book that has all the pictures in order. You want to find a specific page. Instead of going page by page, you open the book in the middle. If your picture is after that page, you ignore all the pages before it and only look at the pages after it. This way, you don’t waste time flipping through pages you know won’t have your picture. You keep splitting the book until you find the exact page or you run out of places to look.

---

## Comparison with Other Questions
- **Binary Search** (LeetCode #704) is the most straightforward example of searching in a sorted array.  
- **Search in Rotated Sorted Array** (#33) also uses binary search but with extra conditions because the array is “rotated.”  
- **Find Minimum in Rotated Sorted Array** (#153) is also a binary search pattern.  

The difference lies in:
- #704 has a straightforward sorted array.  
- #33 has a sorted array that’s rotated but still uses a modified binary search logic.  

---

# Search a 2D Matrix - 74

## Problem Restatement
You are given an `m x n` 2-D integer array `matrix` (each row is sorted in non-decreasing order, and the first integer of every row is greater than the last integer of the previous row) plus an integer `target`. Return true if target exists in `matrix`, otherwise false.

**Goal**: Must run in **O(log(m*n))** time.  

**Examples**:  
1. **Input**: matrix = `[[1,2,4,8],[10,11,12,13],[14,20,30,40]]`, target = `10`  
   **Output**: true  
2. **Input**: matrix = `[[1,2,4,8],[10,11,12,13],[14,20,30,40]]`, target = `15`  
   **Output**: false  

---

## Stage-by-Stage Solution Outline

### Step 1: Understanding and Visualization
- The entire 2D matrix can be seen as a “flattened” sorted array if you read row by row.  
- Each row is sorted, and also the last element of a row is smaller than the first element of the next row.  

**Edge case**: 
- Single row, single column, or target smaller than matrix[0][0], or bigger than the last cell.

### Step 2: Brute Force
- **Method**: Check each cell. Time complexity = O(m * n).  

### Step 3: Optimization (Binary Search)
1. **One-pass binary search**:  
   - Flatten concept: The “index” in the flattened array can be mapped to `row = index / cols`, `col = index % cols`.
2. **Binary Search** over `[0..(m*n - 1)]`.

### Step 4: Walk-through (Optimized)
- Suppose matrix has 3 rows and 4 columns, total 12 elements.  
- We do binary search on the range `[0..11]`. For a mid = 5, that corresponds to `row = 5 / 4 = 1`, `col = 5 % 4 = 1`. Compare `matrix[1][1]` with target to decide which half to pick.

### Step 5: Implementation (One-Pass)

```java
public class Solution {
    public boolean searchMatrix(int[][] matrix, int target) {
        // Number of rows
        int m = matrix.length;           
        // Number of columns
        int n = matrix[0].length;        

        // Left and right pointers for the imaginary flattened array
        int left = 0;                    
        int right = m * n - 1;           

        // Perform binary search on the flattened array index
        while (left <= right) {
            // Find mid in the flattened array index
            int mid = left + (right - left) / 2;   

            // Convert mid index to row and column
            int row = mid / n;                 
            int col = mid % n;                 

            // Compare with the target
            if (matrix[row][col] == target) {
                return true; 
            } else if (matrix[row][col] < target) {
                left = mid + 1;   
            } else {
                right = mid - 1;  
            }
        }
        // Not found
        return false;
    }
}
```

- **Time Complexity**: O(log(m*n))  
- **Space Complexity**: O(1)

---

## Active Recall Q&A (Specific to 74)

1. **Q**: How do we map from “flattened index” to 2D row and column?  
   **A**: `row = mid / COLS`, `col = mid % COLS`.

2. **Q**: Could we do a two-step binary search (first find the row, then do a search in that row)?  
   **A**: Yes, that also works in O(log m + log n). It’s still effectively O(log(m*n)).

3. **Q**: What if each row is sorted, but the first element of each row is not necessarily greater than the last element of the previous row?  
   **A**: Then we cannot do the single “flattened” approach directly. We might do a row-by-row search or the “staircase” approach.

---

## Generalized Q&A (Common Pitfalls)

1. **Q**: If the matrix is empty or has zero columns, how do we handle that?  
   **A**: Check for edge cases: if `matrix.length == 0` or `matrix[0].length == 0`, return false immediately.

2. **Q**: Why do we do `(right - left)/2` instead of `(right + left)/2`?  
   **A**: Avoid potential integer overflow.

---

## Summary of This Problem
- **Category**: Binary Search on a 2D matrix.  
- **Brute Force**: O(m*n).  
- **Optimized**: O(log(m*n)) by flattening concept or two-phase binary search.  
- **Key**: Understand that the matrix is effectively sorted as if it’s a 1D array.

### Q&A for Summary
1. **Q**: How do we flatten the 2D array conceptually for binary search?  
   **A**: By mapping `mid` → `(mid / cols, mid % cols)`.

2. **Q**: Why does each step cut down half of the search space even though it’s 2D?  
   **A**: Because we treat it as a single sorted list of m*n elements in ascending order.

---

## Variations / Follow-Up
- **Variation**: What if each row is sorted in ascending order, but not all rows are guaranteed to follow row[i][end] < row[i+1][start]?  
  - Then a single pass binary search is invalid. We might do a row-based or “staircase” approach.

---

## Analogy (Like a 5-Year-Old)
Imagine you have a big chocolate box with rows and columns of chocolates laid out nicely in increasing order by their sweetness. If you made a single list of them row by row, you could do your “middle checking” trick (binary search) on that list to see if a certain sweetness level is present.

---

## Comparison with Other Questions
Similar to #704 but applied to a **2D** structure. #704 is a direct array. #74 is a “matrix” that can be flattened seamlessly due to the problem constraints.

---

# Koko Eating Bananas - 875

## Problem Restatement
You have an array `piles` where `piles[i]` indicates how many bananas are in pile `i`, and an integer `h` = the number of hours you have to eat all bananas.  
**Eating rule**: You choose an eating speed `k` (bananas/hour). Each hour, you pick one pile and eat min(`k`, `pile_size`) bananas from that pile. You want to find the **minimum `k`** such that you can finish all bananas in `h` hours.

**Examples**:  
1. **Input**: `piles = [1,4,3,2]`, `h = 9` → **Output**: `2`.  
2. **Input**: `piles = [25,10,23,4]`, `h = 4` → **Output**: `25`.

---

## Stage-by-Stage Solution Outline
### Step 1: Understanding and Visualization
1. If `k` is very large, Koko can finish piles quickly.  
2. If `k` is too small, it takes too many hours.  
3. We want the smallest `k` that still meets the time constraint `h`.

### Step 2: Brute Force
- Check all possible speeds from 1 to `max(piles)`. For each speed `k`, compute how many hours it would take. This is O(n * max(piles)), which is huge if max(piles) is large.

### Step 3: Optimization
- **Binary search** for `k` in [1..max(piles)].  
- For a given `k`, we sum up `ceil(pile / k)` for each pile to see how many hours it takes.  
- If total hours ≤ `h`, we can try a smaller speed; else we need a bigger speed.

### Step 4: Walk-through
- If `piles = [1,4,3,2]`, `h = 9`.  
  - Start `low = 1`, `high = 4` (the max is 4 here).  
  - Try `k=2`, totalTime = 1/2 + 4/2 + 3/2 + 2/2 = 1 + 2 + 2 + 1 = 6 (with ceiling). 6 ≤ 9, so reduce high to 1..2. We see if we can do smaller. Eventually, we find speed = 2 is the minimum.

### Step 5: Implementation
```java
public class Solution {
    public int minEatingSpeed(int[] piles, int h) {
        // low is min speed (1 banana/hour), 
        // high is max speed (largest pile)
        int low = 1;
        int high = 0;
        for (int pile : piles) {
            high = Math.max(high, pile);
        }

        int res = high;

        // Binary search between [1..maxPile]
        while (low <= high) {
            int k = (low + high) / 2;
            
            // Calculate total hours needed if Koko eats at speed k
            long totalHours = 0;
            for (int pile : piles) {
                // Use ceiling: totalHours += (pile + k - 1) / k to avoid float
                totalHours += Math.ceil((double) pile / k);
            }

            // Check if we can finish within h hours
            if (totalHours <= h) {
                // If we can finish, try to find a smaller k
                res = k;
                high = k - 1;
            } else {
                // We need a bigger k
                low = k + 1;
            }
        }
        return res;
    }
}
```

- **Time Complexity**: O(n * log(maxPile))  
- **Space Complexity**: O(1)

---

## Active Recall Q&A (Specific to 875)

1. **Q**: Why is the upper bound for speed `max(piles)`?  
   **A**: Because if Koko can eat the largest pile in one hour, she can eat any other pile in no more than one hour as well.

2. **Q**: How do we handle the hours calculation in integer form?  
   **A**: Use `ceil(pile/k)`. A neat integer trick is `hours = (pile + k - 1) / k`.

3. **Q**: If `h = sum(piles)`, what is the minimum speed?  
   **A**: That would be 1; you have enough total hours to eat 1 banana per hour.

---

## Generalized Q&A (Common Pitfalls)

1. **Q**: What if `h` is extremely large (e.g., bigger than the sum of piles)?  
   **A**: Then the speed would be 1, because we have plenty of time to go slow.

2. **Q**: What if `h` equals the length of `piles`?  
   **A**: Then Koko must finish one pile per hour, so we need `k = maxPile`.

---

## Summary of the Problem
- **Category**: Binary Search on the possible “speeds.”  
- **Brute Force**: O(n * maxPile).  
- **Optimized**: O(n * log(maxPile)) by searching for the correct eating speed.

### Q&A for Summary
1. **Q**: Why a binary search on “speeds”?  
   **A**: “Speed” is a sorted search space from 1 to `max(piles)`. We can do a check function in O(n).

2. **Q**: Does the array have to be sorted here?  
   **A**: No, the sorting concept is not needed on piles themselves. We are searching for `k` in a range.

---

## Variations / Follow-up
- **Variation**: If Koko can eat from multiple piles in an hour if there’s leftover time (less strict than the problem statement)?  
  - That changes the hour calculation logic drastically (it becomes more complex).

---

## Analogy (Like a 5-Year-Old)
Imagine you have a bunch of candy piles. You have so many hours before bedtime to eat them. If you eat too slowly, you can’t finish. If you eat too fast, you might get a tummy ache (but you’ll definitely finish in time). We test different easy-to-handle speeds until we find the quickest speed that still lets you finish everything before bedtime.

---

## Comparison with Other Questions
- This is not a typical “search in a sorted array” but rather “binary search for an answer” in a numeric range. The key pattern is **checking feasibility** for a guessed speed.

---

# Find Minimum in Rotated Sorted Array - 153

## Problem Restatement
You have an array that was originally sorted in ascending order but then rotated. Return the **minimum** element. Must run in O(log n).

**Examples**:  
1. Input: `[3,4,5,6,1,2]` → Output: `1`  
2. Input: `[4,5,0,1,2,3]` → Output: `0`  
3. Input: `[4,5,6,7]` → Output: `4` (rotated 0 times)

---

## Stage-by-Stage Solution Outline

### Step 1: Understanding and Visualization
- Array is basically two sorted segments, with a pivot point. The minimum is the pivot.  

### Step 2: Brute Force
- Scan through all elements to find the min. O(n).

### Step 3: Optimization (Binary Search)
- If `nums[mid] >= nums[left]`, we are in the left sorted part, so the min is probably to the right.  
- Otherwise, the min is to the left (including mid).

### Step 4: Walk-through
- `[3,4,5,6,1,2]`.  
   - left=0, right=5. mid=2 → `nums[2]=5 >= nums[0]=3`, so min is on the right side. left=3.  
   - mid=4, `nums[4]=1 < nums[3]=6`, so now min is on left side (including mid). right=4.  
   - Eventually we converge on index 4, which is `1`.

### Step 5: Implementation
```java
public class Solution {
    public int findMin(int[] nums) {
        int left = 0;
        int right = nums.length - 1;
        int res = nums[0];

        while (left <= right) {
            // If portion is already sorted, the leftmost is the candidate
            if (nums[left] < nums[right]) {
                res = Math.min(res, nums[left]);
                break;
            }

            int mid = left + (right - left) / 2;
            res = Math.min(res, nums[mid]);

            // If mid is in the left sorted portion
            if (nums[mid] >= nums[left]) {
                left = mid + 1;
            } else {
                right = mid - 1;
            }
        }
        return res;
    }
}
```

- **Time Complexity**: O(log n)  
- **Space Complexity**: O(1)

---

## Active Recall Q&A (Specific to 153)

1. **Q**: Why do we compare `nums[mid]` with `nums[left]` or `nums[right]`?  
   **A**: To detect which side is sorted and decide which part to keep searching in.

2. **Q**: If `nums[mid] >= nums[left]`, which side is sorted?  
   **A**: The segment from `left` to `mid` is sorted.

---

## Generalized Q&A (Common Pitfalls)
1. **Q**: Could the minimum ever be to the left if `nums[mid] >= nums[left]`?  
   **A**: Not if the array is properly rotated. But we still compare further in the next iteration.

2. **Q**: Does it matter if the array has duplicates?  
   **A**: This solution is for all elements **unique**. With duplicates, it gets trickier.

---

## Summary
- **Category**: Rotated Sorted Array + Binary Search.  
- **Brute Force**: O(n).  
- **Optimized**: O(log n).

---

## Variations / Follow-up
- If duplicates exist, we might adjust the logic to handle equal-case scenarios.

---

## Analogy
Imagine you have a line of children in ascending height order, but somehow some kids from the end run to the front. The shortest kid is the “pivot.” You’re trying to find that kid by checking certain positions to see if you’re in the tall group or if you’ve moved into the short group.

---

## Comparison with Other Questions
- #33 “Search in Rotated Sorted Array” is related. This is a simpler version because we only want the minimum, not a general search.

---

# Search In Rotated Sorted Array - 33

## Problem Restatement
You have a rotated sorted array (unique elements). You want to find the index of a given `target`. If not found, return -1. Must run in O(log n).

**Examples**:  
1. `[3,4,5,6,1,2]`, target=`1` → 4  
2. `[3,5,6,0,1,2]`, target=`4` → -1

---

## Stage-by-Stage Solution Outline

### Step 1: Understanding and Visualization
- The array is sorted but rotated.  
- We can find the pivot or directly do a modified binary search.

### Step 2: Brute Force
- Scan entire array: O(n).

### Step 3: Optimization
- Use binary search logic to detect which side is sorted. Then decide which side of mid to search.

### Step 4: Walk-through
- `[3,4,5,6,1,2]`, target=1  
   - mid=2, `nums[mid]=5`, compare with `nums[left]=3`, so left side is sorted.  
   - 1 is not in range [3..5], so search right side.  
   - We keep going until we find 1.

### Step 5: Implementation
```java
public class Solution {
    public int search(int[] nums, int target) {
        int left = 0;
        int right = nums.length - 1;

        while (left <= right) {
            int mid = (left + right) / 2;

            if (nums[mid] == target) {
                return mid;
            }

            // Left portion is sorted
            if (nums[left] <= nums[mid]) {
                if (target >= nums[left] && target < nums[mid]) {
                    right = mid - 1;   
                } else {
                    left = mid + 1;
                }
            }
            // Right portion is sorted
            else {
                if (target > nums[mid] && target <= nums[right]) {
                    left = mid + 1;   
                } else {
                    right = mid - 1;
                }
            }
        }

        return -1;
    }
}
```

- **Time Complexity**: O(log n)  
- **Space**: O(1)

---

## Active Recall Q&A (Specific to 33)

1. **Q**: How do we decide which side is sorted?  
   **A**: Compare `nums[mid]` with `nums[left]`. If `nums[left] <= nums[mid]`, left side is sorted; else right side is sorted.

2. **Q**: Why do we do `left = mid + 1` or `right = mid - 1`?  
   **A**: Because we have concluded the target cannot be on the discarded side.

---

## Generalized Q&A (Common Pitfalls)
1. **Q**: What if all elements are the same? (Though problem states unique)  
   **A**: That would need a different approach.

2. **Q**: Should I find the pivot first or do a single pass?  
   **A**: Both are valid. Single-pass does pivot detection on the fly.

---

## Summary
- **Category**: Rotated Sorted Array + Binary Search.  
- **Brute Force**: O(n),  
- **Optimized**: O(log n).

---

## Variations / Follow-Up
- If duplicates exist, the logic for deciding which side is sorted might need extra checks.

---

## Analogy
Think of a necklace that was originally sorted by bead sizes but the clasp moved. We can find your special bead size by carefully checking half the necklace at a time.

---

## Comparison with Other Questions
- Similar approach to #153, but here we want a specific `target` index, not just the minimum.

---

# Time Based Key Value Store - 981

## Problem Restatement
Implement `TimeMap` class that supports:  
- `set(key, value, timestamp)`: Store `(value, timestamp)` for `key`.  
- `get(key, timestamp)`: Return the **latest** value whose timestamp <= given `timestamp`. If none, `""`.

**All timestamps for a given key are strictly increasing.**  

**Example**:  
- set("alice", "happy", 1)  
- get("alice", 1) → "happy"  
- get("alice", 2) → "happy" (since no new value at time=2)  
- set("alice", "sad", 3)  
- get("alice", 3) → "sad"

---

## Stage-by-Stage Solution Outline

### Step 1: Understanding and Visualization
- For each key, we store values in a timeline. We want to quickly find the value at or before a given time.

### Step 2: Brute Force
- Keep a map of `key -> list of (timestamp, value)`, or even a map of maps. Searching for the correct timestamp linearly is O(n).

### Step 3: Optimization
- The timestamps are in ascending order. So, we can do a binary search on the list of `(timestamp, value)` pairs to find the rightmost timestamp <= given timestamp.

### Step 4: Walk-through
- For key=“alice”, we have `[(1,“happy”), (3,“sad”)]`.  
   - get(“alice”, 2) → binary search to find the largest timestamp ≤ 2, which is 1.

### Step 5: Implementation (Binary Search with list)

```java
public class TimeMap {

    private Map<String, List<Pair<Integer, String>>> store;

    public TimeMap() {
        store = new HashMap<>();
    }

    public void set(String key, String value, int timestamp) {
        // if key not in store, create a new list
        store.computeIfAbsent(key, k -> new ArrayList<>()).add(new Pair<>(timestamp, value));
    }

    public String get(String key, int timestamp) {
        if (!store.containsKey(key)) {
            return "";
        }

        List<Pair<Integer, String>> pairs = store.get(key);
        int left = 0, right = pairs.size() - 1;
        String result = "";
        while (left <= right) {
            int mid = left + (right - left) / 2;
            if (pairs.get(mid).getKey() <= timestamp) {
                // candidate answer
                result = pairs.get(mid).getValue();
                left = mid + 1;
            } else {
                right = mid - 1;
            }
        }
        return result;
    }
    
    private static class Pair<K, V> {
        private K key;
        private V value;
        public Pair(K k, V v) {
            this.key = k;
            this.value = v;
        }
        public K getKey() { return key; }
        public V getValue() { return value; }
    }
}
```

- **Time Complexity**:  
  - `set()`: O(1) amortized (just append to the list).  
  - `get()`: O(log n) due to binary search.  
- **Space**: O(m*n).

---

## Active Recall Q&A (Specific to 981)

1. **Q**: Why can we do binary search on each key’s list?  
   **A**: Timestamps for each key are strictly increasing.

2. **Q**: If we want the earliest timestamp >= given timestamp, how would we adjust?  
   **A**: We do a slightly different binary search logic.

---

## Generalized Q&A (Common Pitfalls)
1. **Q**: What if we do a TreeMap instead of a list?  
   **A**: Then we can use `floorEntry(timestamp)` in O(log n).

2. **Q**: Can the timestamps be negative or zero?  
   **A**: By constraints, usually not an issue, but the same logic applies.

---

## Summary
- **Category**: Binary Search for the largest possible timestamp <= given timestamp.  
- **Brute Force**: O(n) per get.  
- **Optimized**: O(log n) per get with an array or `TreeMap`.

---

## Variations / Follow-Up
- If `timestamp` can be extremely large, we only store the pairs that matter. The approach is the same logically.

---

## Analogy
Think of several diaries (one per key). Each diary entry has a date (timestamp) and your mood (value) that day. You want to find your mood on or before a certain date. Since the diary entries are sorted by date, you can quickly flip to the approximate date.

---

## Comparison with Other Questions
- Similar binary search pattern as #704, but on a list of timestamp-value pairs.  

---

# Median of Two Sorted Arrays - 4

## Problem Restatement
Given two sorted arrays `nums1` (size m) and `nums2` (size n), return the **median** of all combined elements in O(log(m+n)) time.

**Example**:
1. `nums1=[1,2], nums2=[3]` → median=2.0  
2. `nums1=[1,3], nums2=[2,4]` → median=2.5

---

## Stage-by-Stage Solution Outline

### Step 1: Understanding
- We need the middle element(s) if the arrays were merged, but we must do this faster than O(n+m) if possible.

### Step 2: Brute Force
- Merge and sort, then pick the middle. O((m+n) log(m+n)).

### Step 3: Optimization (Binary Search on Partition)
- Partition the arrays so that the left side has `half` elements, the right side has `rest`. We ensure the max of left side ≤ min of right side.

### Step 4: Walk-through
- We do a binary search on the smaller array. Suppose `nums1` is the smaller. We pick `i` elements from `nums1`. Then we pick `half - i` from `nums2`. Check if partition is valid. If not, adjust `i`.

### Step 5: Implementation
```java
public class Solution {
    public double findMedianSortedArrays(int[] nums1, int[] nums2) {
        // Ensure nums1 is the smaller
        if (nums1.length > nums2.length) {
            return findMedianSortedArrays(nums2, nums1);
        }
        
        int m = nums1.length, n = nums2.length;
        int total = m + n;
        int half = (total + 1) / 2;

        int left = 0;
        int right = m;
        while (left <= right) {

            int i = (left + right) / 2;  
            int j = half - i;           

            int Aleft  = (i == 0) ? Integer.MIN_VALUE : nums1[i - 1];
            int Aright = (i == m) ? Integer.MAX_VALUE : nums1[i];
            int Bleft  = (j == 0) ? Integer.MIN_VALUE : nums2[j - 1];
            int Bright = (j == n) ? Integer.MAX_VALUE : nums2[j];

            if (Aleft <= Bright && Bleft <= Aright) {
                // Found valid partition
                if (total % 2 != 0) {
                    return Math.max(Aleft, Bleft);
                } else {
                    return (Math.max(Aleft, Bleft) + Math.min(Aright, Bright)) / 2.0;
                }
            } else if (Aleft > Bright) {
                // Move partition in nums1 to the left
                right = i - 1;
            } else {
                // Move partition in nums1 to the right
                left = i + 1;
            }
        }
        // Should never be reached
        return -1;
    }
}
```

- **Time Complexity**: O(log(min(m, n)))  
- **Space Complexity**: O(1)

---

## Active Recall Q&A (Specific to 4)

1. **Q**: Why do we always ensure `nums1` is smaller?  
   **A**: So that the binary search range is minimized; we only partition the smaller array.

2. **Q**: Why do we do `half = (m + n + 1) / 2`?  
   **A**: Makes it easier to handle odd/even total lengths.

---

## Generalized Q&A (Common Pitfalls)
1. **Q**: Why handle boundaries with `Integer.MIN_VALUE` / `Integer.MAX_VALUE`?  
   **A**: Because if `i=0`, there’s no left element in `nums1`. If `i=m`, there’s no right element.

2. **Q**: Could we do an approach with two pointers?  
   **A**: Yes, but that’s O(m+n). We want O(log(m+n)).

---

## Summary
- **Category**: Binary Search (on partition) in two sorted arrays.  
- **Brute Force**: Merge then find median, O((m+n) log(m+n)).  
- **Optimized**: O(log(min(m, n))) by searching for correct partition.

---

## Variations / Follow-Up
- If arrays can be quite large but still sorted, the same partition approach works.

---

## Analogy
You have two lines of sorted kids by height. You want the exact middle child if they all lined up together. You can choose how many come from line A vs line B to stand on the left side so that the left side has half the kids. Once you balance that out, you see who ends up in the middle.

---

## Comparison with Other Questions
- Another advanced usage of binary search for an “answer” or “partition,” not just searching in a single array.

---

# Final General Takeaways

1. **Binary Search** is extremely versatile:  
   - We can do it directly on a sorted array (#704).  
   - We can do it on a “2D sorted matrix,” flattening or otherwise (#74).  
   - We can do it on a numeric range to find a minimal feasible value (#875).  
   - We can do it in a rotated array (#153, #33).  
   - We can do it to find the right timestamp (#981).  
   - We can do it to partition two sorted arrays (#4).  

2. **Common Pattern**: If we have a sorted structure or a monotonic function that tells us “too big” or “too small,” binary search is likely a good approach.

3. **Brute Force vs Optimized**:  
   - Brute force typically does linear scanning.  
   - Optimization with binary search slashes complexity to O(log n) or O(log range).

4. **Key to optimization**: Identify the sorted property (or monotonic property) that lets us discard half the search space each iteration.

---

## Active Recall Q&A for Overall Summaries

1. **Q**: Why does sorting or monotonic property open the door for binary search?  
   **A**: Because we can quickly decide which half to ignore based on the middle comparison.

2. **Q**: What is a typical space complexity for binary search solutions?  
   **A**: Usually O(1), unless we use recursion or store additional data.

3. **Q**: If we see an interview question with “sorted array” or “searching for an answer with constraints,” what pattern might we guess?  
   **A**: We almost always consider binary search or a variant.

---

## Minor Tweaks and Their Impact (Across Various Problems)

- **704**: Searching for leftmost or rightmost occurrence → tweak the condition to move pointers differently.  
- **74**: If rows or columns had different constraints, might require a 2D approach or some other trick.  
- **875**: If Koko can pick multiple piles in one hour, that’s a bigger hour-calculation change.  
- **153**: If duplicates exist, might do a slightly different approach.  
- **33**: If duplicates exist, can degrade performance.  
- **981**: Instead of “largest timestamp <= T,” we might want “smallest timestamp >= T.” Just invert the binary search condition.  
- **4**: If we want the “k-th” smallest element, same partition approach generalizes.

When these changes occur, your solution logic or the check function might need to be adapted. The skeleton of binary search, however, remains similar.

---

## Analogy for All (5-Year-Old)
Binary search is like picking the middle spot in a range (like in a storybook, or a line of kids, or a big number range) and deciding “Is this the place or do I need to go left or right?” Repeating this halving process is the main idea.

---

That covers all the questions in a consistent, detailed, step-by-step way, illustrating **Problem Restatement**, **Brute Force**, **Optimization**, **Implementation** with line-by-line explanation, Q&A, summary, variants, and an analogy “like you’re 5 years old.” 

**Hope this helps reinforce the fundamentals of Binary Search and how to identify & apply it across numerous problem patterns!**
~~~