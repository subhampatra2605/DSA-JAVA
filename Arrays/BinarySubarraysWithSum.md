# **LeetCode 930 — Binary Subarrays With Sum**



Prefix Sum + HashMap

Medium



This is an important problem because it teaches you how to count the number of subarrays having a particular sum.

We'll derive it from brute force and understand two optimized approaches:

1. Prefix Sum + HashMap — works for general integer arrays.
2. Sliding Window — works here because the array contains only `0` and `1`.

The HashMap approach is particularly important because it introduces a pattern you'll encounter in many other problems.

## **Step 1: Understand the problem**

You are given:

- A binary array `nums` — it contains only `0` and `1`.
- An integer `goal`.

Return the number of non-empty subarrays whose sum is exactly equal to `goal`.

A subarray is a contiguous part of an array.

**Example 1**

```plaintext
Input:  nums = [1, 0, 1, 0, 1]
        goal = 2

Output: 4
```

Let's identify the valid subarrays:

```plaintext
[1, 0, 1]       → sum = 2
[1, 0, 1, 0]    → sum = 2
[0, 1, 0, 1]    → sum = 2
[1, 0, 1]       → sum = 2
```

There are four valid subarrays.

**Example 2**

```plaintext
Input:  nums = [0, 0, 0, 0, 0]
        goal = 0

Output: 15
```

Why 15?

Every possible non-empty subarray has sum zero.

For an array of length 5, the number of non-empty subarrays is:

\\[ \frac{n(n+1)}{2}=\frac{5\times6}{2}=15 \\]

**Important observations**

- We need to count subarrays, not find just one.
- Elements must be contiguous.
- The sum must be exactly `goal`.
- Zeroes make this problem particularly interesting because multiple different subarrays can have the same sum.

## **Step 2: Solve a small example manually**

Consider:

```plaintext
nums = [1, 0, 1, 0, 1]
goal = 2
```

Let's enumerate the subarrays that have sum 2.

| Starting index | Subarray       | Sum |
| -------------- | -------------- | --- |
| 0              | `[1, 0, 1]`    | 2   |
| 0              | `[1, 0, 1, 0]` | 2   |
| 1              | `[0, 1, 0, 1]` | 2   |
| 2              | `[1, 0, 1]`    | 2   |

Total valid subarrays = **4**.

But manually generating every subarray isn't practical for large arrays.

Let's derive an algorithm.

## **Step 3: Derive the brute-force approach**

The simplest approach is to consider every possible starting index and extend the subarray towards the right.

For every starting index `i`:

1. Initialize `sum = 0`.
2. Start another loop from `j = i`.
3. Add `nums[j]` to the running sum.
4. Whenever `sum == goal`, increment the answer.

Notice that we don't need to calculate the sum of each subarray from scratch. We can maintain a running sum.

### **Java code — brute force**

```java
class Solution {
    public int numSubarraysWithSum(int[] nums, int goal) {

        // Stores the total number of valid subarrays.
        int count = 0;

        // Select every possible starting index.
        for (int i = 0; i < nums.length; i++) {

            // Reset the running sum for this starting index.
            int sum = 0;

            // Extend the subarray towards the right.
            for (int j = i; j < nums.length; j++) {

                // Include the current element in the subarray sum.
                sum += nums[j];

                // Check whether the current subarray has the required sum.
                if (sum == goal) {
                    count++;
                }
            }
        }

        // Return the total number of valid subarrays.
        return count;
    }
}
```

## **Step 4: Dry-run the brute-force approach**

Input:

```plaintext
nums = [1, 0, 1, 0, 1]
goal = 2
```

Let's examine the running sum for each starting index.

**Starting index&#x20;**`i = 0`

| `j` | Element added | Running sum | Valid? |
| --- | ------------- | ----------- | ------ |
| 0   | 1             | 1           | No     |
| 1   | 0             | 1           | No     |
| 2   | 1             | 2           | Yes    |
| 3   | 0             | 2           | Yes    |
| 4   | 1             | 3           | No     |

Valid subarrays: 2.

**Starting index&#x20;**`i = 1`

| `j` | Element added | Running sum | Valid? |
| --- | ------------- | ----------- | ------ |
| 1   | 0             | 0           | No     |
| 2   | 1             | 1           | No     |
| 3   | 0             | 1           | No     |
| 4   | 1             | 2           | Yes    |

Valid subarrays: 1.

**Starting index&#x20;**`i = 2`

| `j` | Element added | Running sum | Valid? |
| --- | ------------- | ----------- | ------ |
| 2   | 1             | 1           | No     |
| 3   | 0             | 1           | No     |
| 4   | 1             | 2           | Yes    |

Valid subarrays: 1.

**Starting index&#x20;**`i = 3`

| `j` | Element added | Running sum | Valid? |
| --- | ------------- | ----------- | ------ |
| 3   | 0             | 0           | No     |
| 4   | 1             | 1           | No     |

Valid subarrays: 0.

**Starting index&#x20;**`i = 4`

| `j` | Element added | Running sum | Valid? |
| --- | ------------- | ----------- | ------ |
| 4   | 1             | 1           | No     |

Valid subarrays: 0.

Total:

\\[ 2+1+1=4 \\]

Correct answer: `4`.

## **Step 5: Analyze complexity and find the bottleneck**

Let `n` be the length of the array.

We have two nested loops:

- Outer loop: selects a starting index.
- Inner loop: extends the subarray.

The total number of subarrays is:

\\[ \frac{n(n+1)}{2} \\]

Therefore:

**Time complexity:** \\(O(n^2)\\)

**Space complexity:** \\(O(1)\\)

### **Can we avoid checking every subarray independently?**

Let's introduce a powerful idea: **Prefix Sum**.

Imagine we know the sum of all elements from the beginning of the array up to a particular position.

Can we use that information to calculate the sum of any subarray?

Yes!

## **Step 6: Derive the optimized approach — Prefix Sum + HashMap**

### **6.1 First understand Prefix Sum**

A prefix sum is the cumulative sum of elements from the beginning of an array.

Consider:

```plaintext
nums = [1, 0, 1, 0, 1]
```

Let's calculate cumulative sums.

| Index | Element | Prefix sum |
| ----- | ------- | ---------- |
| 0     | 1       | 1          |
| 1     | 0       | 1          |
| 2     | 1       | 2          |
| 3     | 0       | 2          |
| 4     | 1       | 3          |

We can represent this as:

```plaintext
nums:       [1, 0, 1, 0, 1]
prefixSum:  [1, 1, 2, 2, 3]
```

The prefix sum at an index represents the sum of all elements from index `0` to that index.

### **6.2 How can prefix sum help us?**

Suppose we want the sum of a subarray from index `i` to index `j`.

The formula is:

\\[ sum(i,j)=prefix[j]-prefix[i-1] \\]

Why?

Because:

```plaintext
prefix[j]     = sum from index 0 to j
prefix[i - 1] = sum from index 0 to i - 1
```

Subtracting removes the elements before `i`.

For convenience, we can define:

\\[ prefix[-1]=0 \\]

This handles subarrays that start at index zero.

### **6.3 Derive the key mathematical relationship**

We need:

\\[ sum(i,j)=goal \\]

Using prefix sums:

\\[ prefix[j]-prefix[i-1]=goal \\]

Rearrange:

\\[ prefix[i-1]=prefix[j]-goal \\]

This is the key insight!

While traversing the array, suppose our current prefix sum is `currentSum`.

We need to know:

**How many previous prefix sums are equal to&#x20;**`currentSum - goal`**?**

Every such previous prefix sum gives us one subarray ending at the current index whose sum equals `goal`.

That's why we use a HashMap.

### **6.4 What does our HashMap store?**

We store:

```plaintext
prefix sum → frequency
```

For example:

```plaintext
HashMap:
{
    0 = 1,
    1 = 2,
    2 = 2
}
```

This means:

- Prefix sum `0` has appeared once.
- Prefix sum `1` has appeared twice.
- Prefix sum `2` has appeared twice.

We store frequencies because the same prefix sum can occur multiple times.

Each occurrence can represent a different valid starting position.

### **6.5 Why initialize the HashMap with&#x20;**`{0: 1}`**?**

This is a very important detail.

Consider:

```plaintext
nums = [1, 1]
goal = 2
```

At index 0:

```plaintext
currentSum = 1
```

At index 1:

```plaintext
currentSum = 2
```

We need:

\\[ currentSum-goal=2-2=0 \\]

But where did this prefix sum of zero come from?

It represents the empty prefix before the array starts.

By initializing:

```java
map.put(0, 1);
```

we account for subarrays that begin at index `0`.

Without this initialization, we would miss them.

### **6.6 Complete algorithm**

1. Create a HashMap to store prefix sums and their frequencies.
2. Insert `0 → 1` into the HashMap.
3. Initialize `currentSum = 0` and `count = 0`.
4. Traverse the array.
5. Add the current element to `currentSum`.
6. Calculate `required = currentSum - goal`.
7. If `required` exists in the HashMap, add its frequency to `count`.
8. Insert or increment the frequency of `currentSum`.
9. Return `count`.

**Why check the HashMap before inserting the current prefix sum?**

We want to match the current prefix sum with *previous* prefix sums only.

Checking first and inserting afterwards ensures that we count non-empty subarrays and don't accidentally use the current prefix sum as its own starting point.

## **Step 7: Dry-run the optimized approach**

Input:

```plaintext
nums = [1, 0, 1, 0, 1]
goal = 2
```

Initial state:

```plaintext
currentSum = 0
count = 0

map = {
    0: 1
}
```

Now traverse.

| Index | Element | Current sum | Required (`sum - goal`) | Previous frequency | Answer |
| ----- | ------- | ----------- | ----------------------- | ------------------ | ------ |
| 0     | 1       | 1           | -1                      | 0                  | 0      |
| 1     | 0       | 1           | -1                      | 0                  | 0      |
| 2     | 1       | 2           | 0                       | 1                  | 1      |
| 3     | 0       | 2           | 0                       | 1                  | 2      |
| 4     | 1       | 3           | 1                       | 2                  | 4      |

Let's understand the important iterations.

**Iteration 1 — index 0**

```plaintext
currentSum = 1
required = 1 - 2 = -1
```

Map does not contain `-1`.

No valid subarray.

Insert prefix sum `1`.

```plaintext
map = {
    0: 1,
    1: 1
}
```

**Iteration 2 — index 1**

```plaintext
currentSum = 1
required = 1 - 2 = -1
```

Again, no match.

But prefix sum `1` has appeared again, so increment its frequency.

```plaintext
map = {
    0: 1,
    1: 2
}
```

**Iteration 3 — index 2**

```plaintext
currentSum = 2
required = 2 - 2 = 0
```

Map contains:

```plaintext
0 → 1
```

So:

```plaintext
count = count + 1
count = 1
```

What does this represent?

The subarray:

```plaintext
[1, 0, 1]
```

Insert prefix sum `2`.

**Iteration 4 — index 3**

```plaintext
currentSum = 2
required = 2 - 2 = 0
```

Again, map contains `0 → 1`.

So:

```plaintext
count = 2
```

This represents:

```plaintext
[1, 0, 1, 0]
```

Insert another occurrence of prefix sum `2`.

**Iteration 5 — index 4**

```plaintext
currentSum = 3
required = 3 - 2 = 1
```

Map contains:

```plaintext
1 → 2
```

This is the most important iteration.

There are TWO previous occurrences of prefix sum `1`.

Therefore, there are two valid subarrays ending at index 4.

They are:

```plaintext
[0, 1, 0, 1]
[1, 0, 1]
```

So:

```plaintext
count = 2 + 2 = 4
```

Final answer:

```plaintext
4
```

### **Final HashMap progression**

| Iteration | HashMap after processing   |
| --------- | -------------------------- |
| Initial   | `{0: 1}`                   |
| Index 0   | `{0: 1, 1: 1}`             |
| Index 1   | `{0: 1, 1: 2}`             |
| Index 2   | `{0: 1, 1: 2, 2: 1}`       |
| Index 3   | `{0: 1, 1: 2, 2: 2}`       |
| Index 4   | `{0: 1, 1: 2, 2: 2, 3: 1}` |

## **Step 8: Final optimized Java solution**

```java
import java.util.HashMap;
import java.util.Map;

class Solution {
    public int numSubarraysWithSum(int[] nums, int goal) {

        // Stores prefix sum -> frequency of that prefix sum.
        Map<Integer, Integer> map = new HashMap<>();

        // An empty prefix has sum 0 and occurs once.
        map.put(0, 1);

        // Stores the cumulative sum while traversing the array.
        int currentSum = 0;

        // Stores the total number of valid subarrays.
        int count = 0;

        // Traverse every element in the array.
        for (int i = 0; i < nums.length; i++) {

            // Add the current element to the running prefix sum.
            currentSum += nums[i];

            // Find the prefix sum needed to form a subarray of sum goal.
            int required = currentSum - goal;

            // Check whether the required prefix sum has appeared before.
            if (map.containsKey(required)) {

                // Every occurrence represents one valid subarray.
                count += map.get(required);
            }

            // Record the current prefix sum for future elements.
            // If it already exists, increase its frequency by one.
            map.put(currentSum, map.getOrDefault(currentSum, 0) + 1);
        }

        // Return the total number of valid subarrays.
        return count;
    }
}
```

### **Complexity comparison**

Let `n` be the length of the array.

| Approach             | Time complexity | Auxiliary space |
| -------------------- | --------------- | --------------- |
| Brute force          | O(n²)           | O(1)            |
| Prefix Sum + HashMap | O(n) average    | O(n)            |

The optimized solution visits each element once and performs average O(1) HashMap operations.

## **Bonus: Can we solve this using Sliding Window?**

Yes! This problem has a special property:

**Every element is either zero or one.**

That means extending a window never decreases its sum.

We can use a sliding window to count subarrays with sum at most a given value.

Then:

\\[ \boxed{exactly(goal)=atMost(goal)-atMost(goal-1)} \\]

### **Why does this formula work?**

Suppose we count all subarrays whose sum is at most `goal`.

This includes subarrays with sums:

```plaintext
0, 1, 2, ..., goal
```

Now subtract the number of subarrays whose sum is at most `goal - 1`.

That removes all subarrays with smaller sums.

What remains are precisely the subarrays whose sum is equal to `goal`.

### **Java implementation**

```java
class Solution {

    // Counts subarrays whose sum is at most the given value.
    private int atMost(int[] nums, int goal) {

        // Negative goal cannot be achieved by a non-negative array.
        if (goal < 0) {
            return 0;
        }

        // Left pointer of the sliding window.
        int left = 0;

        // Stores the sum of the current window.
        int sum = 0;

        // Stores the number of valid subarrays.
        int count = 0;

        // Expand the window using the right pointer.
        for (int right = 0; right < nums.length; right++) {

            // Include the new element in the window.
            sum += nums[right];

            // Shrink the window while its sum exceeds the goal.
            while (sum > goal) {

                // Remove the leftmost element from the window.
                sum -= nums[left];

                // Move the left pointer forward.
                left++;
            }

            // Every subarray ending at right and starting from
            // left through right has a sum at most goal.
            count += right - left + 1;
        }

        // Return the number of subarrays with sum at most goal.
        return count;
    }

    public int numSubarraysWithSum(int[] nums, int goal) {

        // Exactly goal = atMost(goal) - atMost(goal - 1).
        return atMost(nums, goal) - atMost(nums, goal - 1);
    }
}
```

**Why&#x20;**`right - left + 1`**?**

Suppose the current valid window is:

```plaintext
[0, 1, 0, 1]
 left       right
```

Every subarray ending at `right` and starting at or after `left` is valid:

```plaintext
[0, 1, 0, 1]
   [1, 0, 1]
      [0, 1]
         [1]
```

There are four such subarrays.

The formula:

\\[ right-left+1=3-0+1=4 \\]

counts them all at once.

### **Which approach should you prefer?**

| Approach                 | Why learn it?                                       |
| ------------------------ | --------------------------------------------------- |
| Prefix Sum + HashMap     | General technique; works even with negative numbers |
| Sliding Window + At Most | Efficient when array elements are non-negative      |

For your DSA preparation, understand and remember the Prefix Sum + HashMap solution first. The `atMost()` technique is an excellent additional pattern.

## **Revision card — Test your understanding**

**Quick knowledge check**

0/8 answered

**1. What does our HashMap store?**

Index → element

Prefix sum → frequency

Element → index

Subarray → sum

**2. What is the formula for the required previous prefix sum?**

currentSum + goal

goal - currentSum

currentSum - goal

currentSum × goal

**3. Why initialize map with (0, 1)?**

To count zero elements

To handle subarrays starting at index 0

To store the first array element

To avoid using a loop

**4. Why do we add map.get(required) to count?**

It is the number of matching previous prefix sums

It is the current index

It is the number of zeroes

It is the current prefix sum

**5. Why update the map after checking required?**

To sort the map

To avoid using the current prefix as a previous prefix

To remove duplicate elements

To reduce space

**6. What is the average time complexity of Prefix Sum + HashMap?**

O(n²)

O(n log n)

O(n)

O(1)

**7. Why can the sliding window approach work here?**

The array is sorted

All elements are non-negative

The array has no zeroes

The goal is always 1

**8. How do we calculate exactly(goal) using atMost?**

atMost(goal) + atMost(goal-1)

atMost(goal) - atMost(goal-1)

atMost(goal) × goal

atMost(goal-1) - atMost(goal)

Check answers

## **What you should remember from LC 930**

Three important concepts:

1. **Prefix Sum:** The sum from index `i` to `j` can be calculated by subtracting two prefix sums.
2. **HashMap frequency:** Multiple previous prefix sums can have the same value, and each occurrence can represent a different valid subarray.
3. **At Most technique:** For non-negative arrays, `exactly(goal) = atMost(goal) - atMost(goal - 1)`.

This problem is a foundation for problems like LC 560 — Subarray Sum Equals K, which uses the same Prefix Sum + HashMap idea.
