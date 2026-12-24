# **LeetCode 2461 — Maximum Sum of Distinct Subarrays With Length K**



Medium

Sliding Window + HashMap



This problem is a natural progression from **LC 1456 (Maximum Number of Vowels in a Substring of Given Length)**. Both use a fixed-size sliding window, but LC 2461 adds an important condition: **all elements inside the window must be distinct**.

Let's derive the solution from scratch.

## **Step 1: Understand the problem**

You are given:

- An integer array `nums`.
- An integer `k`.

You need to find a contiguous subarray of exactly `k` elements such that:

1. Every element in that subarray is distinct.
2. Its sum is as large as possible.

Return the maximum sum. If no valid subarray exists, return `0`.

**Important:** A subarray must be contiguous, and its length must be exactly `k`.

### **Example**

```plaintext
nums = [1, 5, 4, 2, 9, 9, 9]
k = 3
```

Possible windows of size 3:

| Subarray  | Sum | All distinct? | Valid? |
| --------- | --- | ------------- | ------ |
| [1, 5, 4] | 10  | Yes           | Yes    |
| [5, 4, 2] | 11  | Yes           | Yes    |
| [4, 2, 9] | 15  | Yes           | Yes    |
| [2, 9, 9] | 20  | No            | No     |
| [9, 9, 9] | 27  | No            | No     |

The maximum valid sum is **15**.

Return `15`.

## **Step 2: Solve a small example manually**

Consider:

```plaintext
nums = [4, 4, 4, 5, 6]
k = 3
```

Let's examine each window:

**Window 1:** `[4, 4, 4]`

- Sum = 12
- Duplicate 4 exists.
- Invalid.

**Window 2:** `[4, 4, 5]`

- Sum = 13
- Duplicate 4 exists.
- Invalid.

**Window 3:** `[4, 5, 6]`

- Sum = 15
- All elements are distinct.
- Valid.

Answer = `15`.

Notice something important: we aren't simply looking for the maximum sum. We need the maximum sum among windows that satisfy the distinctness condition.

## **Step 3: Derive the brute-force approach**

The simplest way is to generate every possible subarray of length `k`.

For every starting index:

1. Create a new window of length `k`.
2. Calculate its sum.
3. Check whether all elements are distinct.
4. If valid, update the maximum sum.

We can use a `HashSet` to check distinctness.

### **Brute-force algorithm**

```plaintext
maxSum = 0

For every starting index i:
    Create an empty HashSet
    sum = 0
    valid = true

    For j from i to i+k-1:
        If nums[j] already exists in set:
            valid = false

        Add nums[j] to set
        Add nums[j] to sum

    If valid:
        maxSum = maximum(maxSum, sum)

Return maxSum
```

### **Java code — Brute Force**

```java
import java.util.HashSet;
import java.util.Set;

class Solution {
    public long maximumSubarraySum(int[] nums, int k) {

        // Stores the maximum sum among valid windows.
        long maxSum = 0;

        // Try every possible starting position.
        for (int i = 0; i <= nums.length - k; i++) {

            // A new set for checking distinct elements in this window.
            Set<Integer> set = new HashSet<>();

            // Stores the sum of the current window.
            long sum = 0;

            // Tracks whether the current window has distinct elements.
            boolean valid = true;

            // Traverse exactly k elements.
            for (int j = i; j < i + k; j++) {

                // If the element already exists, this window has a duplicate.
                if (set.contains(nums[j])) {
                    valid = false;
                    break;
                }

                // Add the current element to the set.
                set.add(nums[j]);

                // Add the current element to the window sum.
                sum += nums[j];
            }

            // Update the answer only if the window is valid.
            if (valid) {
                maxSum = Math.max(maxSum, sum);
            }
        }

        return maxSum;
    }
}
```

## **Step 4: Dry-run the brute-force approach**

Input:

```plaintext
nums = [1, 5, 4, 2, 9, 9, 9]
k = 3
```

| Starting index | Window    | Set result  | Sum | Valid? |
| -------------- | --------- | ----------- | --- | ------ |
| 0              | [1, 5, 4] | 154         | 10  | Yes    |
| 1              | [5, 4, 2] | 542         | 11  | Yes    |
| 2              | [4, 2, 9] | 429         | 15  | Yes    |
| 3              | [2, 9, 9] | Duplicate 9 | 11  | No     |
| 4              | [9, 9, 9] | Duplicate 9 | 9   | No     |

Maximum valid sum = `15`.

The answer is correct.

But can we make it faster?

## **Step 5: Analyze the complexity and identify the bottleneck**

Let:

- `n` = number of elements.
- `k` = window size.

There are `n-k+1` possible windows.

For every window, we examine up to `k` elements.

Therefore:

\\[ O((n-k+1)\times k)=O(nk) \\]

The HashSet operations take O(1) average time each.

**Space complexity:** O(k), because the set can store up to `k` elements.

### **The bottleneck**

Consider these two consecutive windows:

```plaintext
[1, 5, 4]
[5, 4, 2]
```

In the first window, we calculate:

```plaintext
1 + 5 + 4 = 10
```

In the second window, we calculate:

```plaintext
5 + 4 + 2 = 11
```

But look carefully!

The elements `5` and `4` are common to both windows.

We are unnecessarily calculating their sum again.

Instead, we can reuse the previous window's information.

This leads us to **Sliding Window**.

## **Step 6: Derive the optimized approach**

We will use two things:

1. Fixed-size Sliding Window to maintain the sum.
2. HashMap to maintain the frequency of each element.

### **Part A: Understand the sliding window**

Instead of rebuilding every window, we maintain one window and slide it forward.

For example:

```plaintext
nums = [1, 5, 4, 2, 9]
k = 3
```

**First window**

# **1**

# **5**

# **4**

Sum = 10

Slide one position right

**Second window**

# **1**

Outgoing

# **5**

Retained

# **4**

Retained

# **2**

Incoming

New sum = old sum − 1 + 2 = 11

The formula is:

\\[ \text{newSum}=\text{oldSum}-\text{outgoing}+\text{incoming} \\]

This allows us to update the sum in O(1).

### **Part B: Why do we need a HashMap?**

Sliding Window handles the sum efficiently.

But how do we know whether all elements in the current window are distinct?

We need to track the frequency of every element.

For that, we use:

```java
HashMap<Integer, Integer>
```

The map stores:

```plaintext
Element → Frequency
```

For example:

```plaintext
Window = [1, 5, 4]

HashMap:
1 → 1
5 → 1
4 → 1
```

All frequencies are `1`, so every element is distinct.

Now consider:

```plaintext
Window = [2, 9, 9]

HashMap:
2 → 1
9 → 2
```

Since `9` has frequency `2`, the window contains a duplicate.

### **Part C: How do we maintain the HashMap?**

Every time we slide the window, two things happen.

**1. Incoming element**

An element enters the window.

Increase its frequency:

```java
map.put(nums[i], map.getOrDefault(nums[i], 0) + 1);
```

Let's understand this:

- `map.getOrDefault(nums[i], 0)` retrieves its existing frequency.
- If the element doesn't exist, it returns `0`.
- We add `1`.
- We store the updated frequency.

**2. Outgoing element**

An element leaves the window.

Decrease its frequency:

```java
map.put(outgoing, map.get(outgoing) - 1);
```

If its frequency becomes zero, remove it:

```java
if (map.get(outgoing) == 0) {
    map.remove(outgoing);
}
```

Why remove it?

Because the element is no longer present in the current window.

### **Part D: How do we know all elements are distinct?**

This is the most important observation.

A window contains exactly `k` elements.

If all `k` elements are distinct, the HashMap must contain exactly `k` different keys.

Therefore:

```java
if (map.size() == k)
```

means the current window contains `k` distinct elements.

Why does this work?

- Every element in the window contributes to the map.
- Duplicate values share the same key.
- Therefore, duplicates reduce the number of unique keys.
- If the map has exactly `k` keys and the window has exactly `k` elements, all elements must be distinct.

This saves us from separately checking every frequency.

### **Part E: Complete optimized algorithm**

```plaintext
Create an empty HashMap
Initialize windowSum = 0
Initialize maxSum = 0

Build the first window of size k:
    Add every element to windowSum
    Increase its frequency in HashMap

If map.size() == k:
    Update maxSum

For every incoming element from index k to n-1:

    Remove outgoing element from windowSum
    Decrease its frequency in HashMap
    Remove its key if frequency becomes zero

    Add incoming element to windowSum
    Increase its frequency in HashMap

    If map.size() == k:
        Update maxSum

Return maxSum
```

## **Step 7: Dry-run the optimized approach**

Input:

```plaintext
nums = [1, 5, 4, 2, 9, 9, 9]
k = 3
```

First, construct the initial window.

```plaintext
Window = [1, 5, 4]

HashMap:
1 → 1
5 → 1
4 → 1

windowSum = 10
map.size() = 3
```

Since `map.size() == k`, the window is valid.

```plaintext
maxSum = 10
```

Now start sliding.

| Step    | Outgoing | Incoming | Current window | Sum | Map size | Valid? | Max sum |
| ------- | -------- | -------- | -------------- | --- | -------- | ------ | ------- |
| Initial | —        | —        | [1,5,4]        | 10  | 3        | Yes    | 10      |
| 1       | 1        | 2        | [5,4,2]        | 11  | 3        | Yes    | 11      |
| 2       | 5        | 9        | [4,2,9]        | 15  | 3        | Yes    | 15      |
| 3       | 4        | 9        | [2,9,9]        | 20  | 2        | No     | 15      |
| 4       | 2        | 9        | [9,9,9]        | 27  | 1        | No     | 15      |

Notice the last two windows.

For `[2,9,9]`:

```plaintext
HashMap:
2 → 1
9 → 2
```

There are only 2 distinct keys, but the window size is 3.

Therefore:

```java
map.size() != k
```

The window is invalid.

For `[9,9,9]`:

```plaintext
HashMap:
9 → 3
```

Only one distinct key exists.

Again, invalid.

Final answer:

```plaintext
15
```

## **Step 8: Write the optimized Java code**

Let's map our algorithm to Java.

| Requirement             | Java implementation         |
| ----------------------- | --------------------------- |
| Frequency tracking      | `HashMap<Integer, Integer>` |
| Add frequency           | `getOrDefault()`            |
| Decrease frequency      | `get()` and `put()`         |
| Remove unused key       | `remove()`                  |
| Check distinct elements | `map.size() == k`           |
| Update maximum          | `Math.max()`                |

### **Complete optimized Java solution**

```java
import java.util.HashMap;
import java.util.Map;

class Solution {

    public long maximumSubarraySum(int[] nums, int k) {

        // Stores each number and its frequency in the current window.
        Map<Integer, Integer> map = new HashMap<>();

        // Stores the sum of the current window.
        long windowSum = 0;

        // Stores the maximum sum among valid windows.
        long maxSum = 0;

        // Step 1: Build the first window of size k.
        for (int i = 0; i < k; i++) {

            // Add the current element to the window sum.
            windowSum += nums[i];

            // Increase the frequency of the current element.
            map.put(nums[i], map.getOrDefault(nums[i], 0) + 1);
        }

        // Step 2: Check whether the first window has k distinct elements.
        if (map.size() == k) {

            // Update the maximum sum if this window is valid.
            maxSum = Math.max(maxSum, windowSum);
        }

        // Step 3: Slide the window one position at a time.
        for (int i = k; i < nums.length; i++) {

            // Identify the element that is leaving the window.
            int outgoing = nums[i - k];

            // Subtract the outgoing element from the current sum.
            windowSum -= outgoing;

            // Decrease the frequency of the outgoing element.
            map.put(outgoing, map.get(outgoing) - 1);

            // If its frequency becomes zero, remove its key.
            if (map.get(outgoing) == 0) {
                map.remove(outgoing);
            }

            // Identify the element entering the window.
            int incoming = nums[i];

            // Add the incoming element to the current sum.
            windowSum += incoming;

            // Increase the frequency of the incoming element.
            map.put(incoming, map.getOrDefault(incoming, 0) + 1);

            // Check whether all k elements are distinct.
            if (map.size() == k) {

                // Update the maximum sum using this valid window.
                maxSum = Math.max(maxSum, windowSum);
            }
        }

        // Return the maximum sum among all valid windows.
        return maxSum;
    }
}
```

### **Complexity analysis**

| Approach                 | Time complexity | Auxiliary space |
| ------------------------ | --------------- | --------------- |
| Brute force + HashSet    | O(n × k)        | O(k)            |
| Sliding Window + HashMap | O(n) average    | O(k)            |

**Why is the optimized solution O(n)?**

- Building the first window takes O(k).
- Sliding through the remaining elements takes O(n-k).
- Each element enters once and leaves once.
- HashMap operations take O(1) average time.

Therefore:

\\[ O(k)+O(n-k)=O(n) \\]

**Why O(k) space?**

The HashMap can contain at most `k` distinct elements because the current window contains only `k` elements.

## **Important concepts to remember**

1. Fixed-size Sliding Window: useful when the problem specifies a subarray or substring of exactly `k` elements.
2. HashMap frequency: useful when tracking duplicates and occurrences.
3. `map.size() == k`: a shortcut for checking whether all elements in a size-`k` window are distinct.
4. Outgoing index: `i - k`.
5. Window sum update: subtract outgoing, add incoming.
6. Use `long` for the sum because the maximum possible sum may exceed Java's `int` range.

## **Revision card — Test your understanding**

**8-question knowledge check**

0/8 answered

**1. Why do we use a HashMap instead of a HashSet?**

To calculate the window sum

To track frequencies and remove outgoing elements correctly

To sort the window

**2. What does map.size() == k tell us?**

The sum is k

The window contains k distinct elements

The window has k duplicate elements

**3. When the window slides right, which element leaves?**

nums[i]

nums[i-k]

nums[i-k+1]

**4. Why do we remove a key when its frequency becomes zero?**

To reduce the sum

Because it is no longer present in the current window

To prevent integer overflow

**5. What is the time complexity of the optimized approach?**

O(n²)

O(n log n)

O(n) average

**6. What should happen when a window contains duplicates?**

Still update maxSum

Ignore that window

Reset the entire array

**7. Why do we use long for windowSum?**

HashMap requires long

The sum may exceed Integer.MAX_VALUE

Java arrays only support long

**8. What happens if no valid window exists?**

Return -1

Return 0

Return Integer.MAX_VALUE

Check answersReset

**The key takeaway:** LC 2461 combines two patterns you have already been learning: fixed-size Sliding Window (LC 1456) and HashMap frequency counting. The important new insight is that `map.size() == k` tells us whether the current window contains only distinct elements.
