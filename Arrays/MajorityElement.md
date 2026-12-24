# **LeetCode 169 — Majority Element**

Easy

Arrays

Hashing

**Core patterns:** HashMap / Frequency Counting / Boyer-Moore Voting Algorithm

This problem is particularly important because it introduces the **Boyer-Moore Voting Algorithm**, which can solve the problem in linear time and constant extra space.

## **1. Understand the problem**

**Problem statement:**

Given an array `nums` of size `n`, return the majority element.

The majority element is the element that appears more than:

\\[ \frac{n}{2} \\]

times.

The problem guarantees that the majority element always exists.

**Example 1:**

```plaintext
Input: nums = [3, 2, 3]

Output: 3
```

Explanation:

- Array size = 3.
- Majority threshold = 3 / 2 = 1.5.
- `3` appears twice.
- Since 2 is greater than 1.5, `3` is the majority element.

**Example 2:**

```plaintext
Input: nums = [2, 2, 1, 1, 1, 2, 2]

Output: 2
```

Explanation:

- Array size = 7.
- Majority threshold = 7 / 2 = 3.5.
- `2` appears four times.
- Since 4 is greater than 3.5, `2` is the majority element.

**Important observations:**

1. The majority element must appear strictly more than `n/2` times.
2. It is guaranteed that a majority element exists.
3. There can be only one majority element.
4. We need to return the element itself, not its frequency.

**Question to ask ourselves:**

How can we identify the element that occurs more than half the time?

## **2. Solve a small example manually**

Consider:

```plaintext
nums = [2, 2, 1, 1, 1, 2, 2]
```

Let's count the occurrences.

| Element | Frequency |
| ------- | --------- |
| 1       | 3         |
| 2       | 4         |

Array length:

\\[ n = 7 \\]

Majority threshold:

\\[ \frac{7}{2} = 3.5 \\]

Since `2` appears 4 times:

\\[ 4 > 3.5 \\]

Therefore:

```plaintext
Output: 2
```

Notice that the majority element does not need to appear consecutively. It can occur anywhere in the array.

## **3. Derive the brute-force approach**

Let's start with the most straightforward solution.

### **Idea: Count the frequency of every element**

For every element in the array:

1. Assume it could be the majority element.
2. Traverse the entire array.
3. Count how many times that element appears.
4. If its frequency is greater than `n/2`, return it.

### **Plain-English algorithm**

For this input:

```plaintext
nums = [2, 2, 1, 1, 1, 2, 2]
```

- Select the first element `2`.
- Count how many times `2` occurs.
- Its frequency is 4.
- Since 4 is greater than 7/2, return `2`.

If it isn't the majority element, move to the next element and repeat.

### **Java code — brute force**

```java
class Solution {

    public int majorityElement(int[] nums) {

        // Step 1: Calculate the majority threshold.
        int majorityThreshold = nums.length / 2;

        // Step 2: Select every element one by one.
        for (int i = 0; i < nums.length; i++) {

            // Initially, assume the current element occurs zero times.
            int count = 0;

            // Step 3: Traverse the entire array to count
            // how many times the current element appears.
            for (int j = 0; j < nums.length; j++) {

                // Compare the current element with every array element.
                if (nums[i] == nums[j]) {

                    // Increase the frequency when a match is found.
                    count++;
                }
            }

            // Step 4: Check whether the current element
            // appears more than half the array size.
            if (count > majorityThreshold) {

                // Return the majority element.
                return nums[i];
            }
        }

        // The problem guarantees that a majority element exists.
        return -1;
    }
}
```

## **4. Dry-run the brute-force approach**

Input:

```plaintext
nums = [2, 2, 1, 1, 1, 2, 2]
```

Array length = 7.

Majority threshold = 3.

Remember, we need a frequency strictly greater than 3.

### **First iteration**

`i = 0`

Current element:

```plaintext
nums[0] = 2
```

Now compare it against every element.

| j | nums[j] | nums[0] == nums[j]? | Count |
| - | ------- | ------------------- | ----- |
| 0 | 2       | Yes                 | 1     |
| 1 | 2       | Yes                 | 2     |
| 2 | 1       | No                  | 2     |
| 3 | 1       | No                  | 2     |
| 4 | 1       | No                  | 2     |
| 5 | 2       | Yes                 | 3     |
| 6 | 2       | Yes                 | 4     |

Final count = 4.

Check:

\\[ 4 > 3 \\]

True!

Therefore, return:

```plaintext
2
```

We don't need to check the remaining elements.

### **What if the first element isn't the majority?**

Consider:

```plaintext
nums = [1, 2, 2, 2, 2]
```

- First element is `1`.
- Its frequency is 1.
- Majority threshold is 2.
- Since 1 is not greater than 2, continue.
- Next element is `2`.
- Its frequency is 4.
- Return `2`.

## **5. Analyze complexity and find the bottleneck**

Let `n` represent the array length.

In the brute-force approach:

- Outer loop runs up to `n` times.
- Inner loop runs up to `n` times for each outer iteration.

Therefore:

\\[ O(n \times n) = O(n^2) \\]

**Space complexity:**

\\[ O(1) \\]

We use only a few variables.

### **Identify the bottleneck**

The biggest problem is that we repeatedly traverse the entire array to count the frequency of individual elements.

For example, if the array contains 10,000 elements, we might perform approximately 100 million comparisons.

Can we count the frequencies in one traversal instead?

Yes. We can use a HashMap.

## **6. Derive the optimized approach — HashMap**

### **Idea: Store each element and its frequency**

Instead of repeatedly counting occurrences, maintain a HashMap.

The structure will be:

```java
Map<Integer, Integer> map = new HashMap<>();
```

Here:

- Key = array element.
- Value = frequency of that element.

For example:

```plaintext
nums = [2, 2, 1, 1, 1, 2, 2]
```

Our HashMap will eventually contain:

```plaintext
2 → 4
1 → 3
```

Now we can identify the majority element by checking its frequency.

### **Step-by-step example**

Initially:

```plaintext
map = {}
```

Traverse the array.

| Index | Element | Operation | HashMap      |
| ----- | ------- | --------- | ------------ |
| 0     | 2       | 2 → 1     | `{2=1}`      |
| 1     | 2       | 2 → 2     | `{2=2}`      |
| 2     | 1       | 1 → 1     | `{2=2, 1=1}` |
| 3     | 1       | 1 → 2     | `{2=2, 1=2}` |
| 4     | 1       | 1 → 3     | `{2=2, 1=3}` |
| 5     | 2       | 2 → 3     | `{2=3, 1=3}` |
| 6     | 2       | 2 → 4     | `{2=4, 1=3}` |

Now check:

```plaintext
2 → 4
1 → 3
```

Since:

\\[ 4 > \frac{7}{2} \\]

Return `2`.

### **How do we update the frequency?**

We can use:

```java
map.put(num, map.getOrDefault(num, 0) + 1);
```

Let's break this down:

- `num` is the current element.
- `getOrDefault(num, 0)` retrieves its existing frequency.
- If the element doesn't exist, it returns 0.
- `+ 1` increments the frequency.
- `put()` inserts or updates the key-value pair.

For example:

```plaintext
First encounter of 2:
getOrDefault(2, 0) → 0
0 + 1 → 1
map.put(2, 1)

Second encounter of 2:
getOrDefault(2, 0) → 1
1 + 1 → 2
map.put(2, 2)
```

### **Java code — HashMap approach**

```java
import java.util.HashMap;
import java.util.Map;

class Solution {

    public int majorityElement(int[] nums) {

        // Step 1: Create a HashMap.
        // Key stores the array element.
        // Value stores its frequency.
        Map<Integer, Integer> map = new HashMap<>();

        // Step 2: Calculate the majority threshold.
        int majorityThreshold = nums.length / 2;

        // Step 3: Traverse every element in the array.
        for (int num : nums) {

            // Get the current frequency of num.
            // If num does not exist, use 0.
            // Increase its frequency by 1 and update the map.
            map.put(num, map.getOrDefault(num, 0) + 1);

            // Step 4: Check whether the current element
            // has become the majority element.
            if (map.get(num) > majorityThreshold) {

                // Return the element if its frequency exceeds n/2.
                return num;
            }
        }

        // The problem guarantees that a majority element exists.
        return -1;
    }
}
```

**Complexity:**

- Time: O(n) average.
- Space: O(n) in the worst case.

We have reduced the time complexity from O(n²) to O(n).

But can we do even better?

Can we solve this problem without a HashMap?

Yes. This is where an important algorithm comes in.

## **7. Derive the optimal approach — Boyer-Moore Voting Algorithm**

Optimal — O(n) time, O(1) space

This is the most important concept in this problem.

### **First, understand the central idea**

Imagine the array contains candidates competing for majority.

Whenever we encounter:

- The same element as our current candidate: increase its vote.
- A different element: decrease its vote.

When the vote count becomes zero, we select a new candidate.

Why does this work?

Because the majority element appears more than half the time.

Even if we pair every occurrence of the majority element with a different element, there will still be at least one occurrence of the majority element left over.

That surviving element must be the majority element.

### **Let's understand through an example**

```plaintext
nums = [2, 2, 1, 1, 1, 2, 2]
```

We need two variables:

```java
int candidate = 0;
int count = 0;
```

- `candidate` stores our current potential majority element.
- `count` stores its current vote balance.

### **Algorithm**

Traverse the array:

1. If `count == 0`, select the current element as the candidate.
2. If the current element equals the candidate, increase `count`.
3. Otherwise, decrease `count`.
4. Continue until the array ends.
5. Return the candidate.

### **Dry-run — step by step**

Initial state:

```plaintext
candidate = 0
count = 0
```

Input:

```plaintext
[2, 2, 1, 1, 1, 2, 2]
```

| Index | Current element | Candidate | Count | Explanation                         |
| ----- | --------------- | --------- | ----- | ----------------------------------- |
| 0     | 2               | 2         | 1     | Count was 0, select 2; add one vote |
| 1     | 2               | 2         | 2     | Same candidate, add one vote        |
| 2     | 1               | 2         | 1     | Different element, cancel one vote  |
| 3     | 1               | 2         | 0     | Different element, cancel one vote  |
| 4     | 1               | 1         | 1     | Count was 0, select 1; add one vote |
| 5     | 2               | 1         | 0     | Different element, cancel one vote  |
| 6     | 2               | 2         | 1     | Count was 0, select 2; add one vote |

Final state:

```plaintext
candidate = 2
count = 1
```

Therefore:

```plaintext
Output = 2
```

### **But why does this algorithm actually work?**

Let's understand the mathematical intuition.

Our array has seven elements:

```plaintext
[2, 2, 1, 1, 1, 2, 2]
```

There are:

- Four occurrences of `2`.
- Three occurrences of `1`.

We can pair each `1` with one `2`.

```plaintext
(2, 1)
(2, 1)
(2, 1)
  2
```

Each pair cancels out.

One `2` remains.

Since `2` occurs more than every other element combined, it cannot be completely eliminated through cancellation.

This is the fundamental reason Boyer-Moore works.

**Important distinction:** The final `count` is not necessarily the actual frequency of the majority element. It represents the remaining vote balance after cancellations.

Also, because this LeetCode problem guarantees that a majority element exists, returning the final candidate is sufficient. If that guarantee were absent, we would need a second traversal to verify the candidate's actual frequency.

### **Java code — Boyer-Moore Voting Algorithm**

```java
class Solution {

    public int majorityElement(int[] nums) {

        // Step 1: Store the current potential majority element.
        int candidate = 0;

        // Step 2: Store the vote balance of the candidate.
        int count = 0;

        // Step 3: Traverse every element in the array.
        for (int num : nums) {

            // Step 4: If the vote count becomes zero,
            // select the current element as the new candidate.
            if (count == 0) {
                candidate = num;
            }

            // Step 5: If the current element matches the candidate,
            // increase its vote count.
            if (num == candidate) {
                count++;
            }

            // Step 6: If the current element differs from the candidate,
            // decrease its vote count.
            else {
                count--;
            }
        }

        // Step 7: The problem guarantees that a majority element exists.
        // Therefore, the final candidate is the majority element.
        return candidate;
    }
}
```

## **8. Complexity comparison and final understanding**

| Approach    | Time complexity | Space complexity |
| ----------- | --------------- | ---------------- |
| Brute force | O(n²)           | O(1)             |
| HashMap     | O(n) average    | O(n)             |
| Boyer-Moore | O(n)            | O(1)             |

**The optimal solution**

# **O(n) + O(1)**

One traversal, two variables, no extra data structure.

**Remember these three rules:**

1. `count == 0` → choose a new candidate.
2. `num == candidate` → increment count.
3. `num != candidate` → decrement count.

## **Revision card**

Make sure you can explain these questions without looking at the solution:

1. What exactly is a majority element?
2. Why must its frequency be strictly greater than `n/2`?
3. Why does brute force take O(n²)?
4. How does a HashMap help us improve the solution?
5. What do `candidate` and `count` represent?
6. Why do we decrease the count when we encounter a different element?
7. Why can the majority element never be completely eliminated?
8. Why is Boyer-Moore O(1) auxiliary space?

**Important connection to your DSA preparation:** Learn Boyer-Moore as a reusable pattern, not just as a solution to LC 169. It is a classic example of how a mathematical property of the input lets us eliminate the need for extra space.
