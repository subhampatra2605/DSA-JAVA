# **LeetCode 31 — Next Permutation**



Medium

Arrays · Two Pointers · Greedy



**Problem:** Given an array of integers representing a permutation, rearrange it into the next lexicographically greater permutation.

If no greater permutation exists, rearrange it into the lowest possible order (ascending order).

You must modify the array **in place** and use \\(O(1)\\) extra space.

### **Examples**

**Example 1**

```plaintext
Input:  nums = [1,2,3]
Output:       [1,3,2]
```

**Example 2**

```plaintext
Input:  nums = [3,2,1]
Output:       [1,2,3]
```

**Example 3**

```plaintext
Input:  nums = [1,1,5]
Output:       [1,5,1]
```

## **1. Understand the problem**

First, understand what a permutation means.

A permutation is simply an arrangement of elements.

For these three numbers:

```plaintext
1, 2, 3
```

All possible permutations in ascending lexicographical order are:

| Order | Permutation |
| ----- | ----------- |
| 1     | `[1,2,3]`   |
| 2     | `[1,3,2]`   |
| 3     | `[2,1,3]`   |
| 4     | `[2,3,1]`   |
| 5     | `[3,1,2]`   |
| 6     | `[3,2,1]`   |

If the input is:

```plaintext
[1,2,3]
```

The next permutation is:

```plaintext
[1,3,2]
```

If the input is:

```plaintext
[2,3,1]
```

The next permutation is:

```plaintext
[3,1,2]
```

If the input is already the largest permutation:

```plaintext
[3,2,1]
```

There is no greater permutation, so we return the smallest one:

```plaintext
[1,2,3]
```

**Important:** We are not simply sorting the array. We need the immediate next permutation, not just any greater arrangement.

## **2. Solve a small example manually**

Consider:

```plaintext
nums = [1, 2, 3]
```

We want the next greater arrangement.

The current arrangement is:

```plaintext
1 2 3
```

The next one is:

```plaintext
1 3 2
```

Notice something:

- The first number remains `1`.
- The second and third numbers are rearranged.
- We make the smallest possible change that creates a greater permutation.

Now consider:

```plaintext
nums = [1, 4, 3, 2]
```

The next permutation is:

```plaintext
[2, 1, 3, 4]
```

Why?

The number `1` at index `0` can be replaced by a slightly larger number, `2`, and the remaining elements can be arranged in ascending order.

This gives the smallest possible number that is greater than the original permutation.

That observation leads to the optimal algorithm.

## **3. Derive the brute-force approach**

The simplest way to solve this problem would be:

1. Generate every possible permutation of the array.
2. Sort all permutations lexicographically.
3. Find the given permutation.
4. Return the permutation immediately after it.
5. If it is the last permutation, return the first one.

For example:

```plaintext
Input = [1,2,3]
```

Generate:

```plaintext
[1,2,3]
[1,3,2]
[2,1,3]
[2,3,1]
[3,1,2]
[3,2,1]
```

Find `[1,2,3]`.

The next permutation is `[1,3,2]`.

### **Why is this inefficient?**

An array of length `n` can have:

\\[ n! \\]

different permutations.

For example:

| Array length | Number of permutations |
| ------------ | ---------------------- |
| 3            | 6                      |
| 4            | 24                     |
| 5            | 120                    |
| 6            | 720                    |
| 10           | 3,628,800              |

Generating and sorting all permutations is extremely expensive.

We need a way to find the next permutation without generating all possibilities.

## **4. Dry-run the brute-force idea**

For:

```plaintext
nums = [1,2,3]
```

The generated permutations in sorted order:

| Position | Permutation |
| -------- | ----------- |
| 0        | `[1,2,3]`   |
| 1        | `[1,3,2]`   |
| 2        | `[2,1,3]`   |
| 3        | `[2,3,1]`   |
| 4        | `[3,1,2]`   |
| 5        | `[3,2,1]`   |

Current permutation:

```plaintext
[1,2,3]
```

Next permutation:

```plaintext
[1,3,2]
```

For:

```plaintext
nums = [3,2,1]
```

It is the last permutation, so the next permutation wraps around to:

```plaintext
[1,2,3]
```

We understand the desired result, but we need a much more efficient method.

## **5. Find the key observation**

Consider:

```plaintext
nums = [1, 3, 5, 4, 2]
```

Look at the right side:

```plaintext
5 4 2
```

This is in descending order.

That means this suffix is already the largest possible arrangement of those three elements.

We cannot make the entire permutation greater by rearranging only this suffix.

We must change an element before it.

This gives us the first important observation:

**Find the first position from the right where the sequence stops decreasing.**

For:

```plaintext
1 3 5 4 2
```

Compare from right to left:

| Comparison | Result |
| ---------- | ------ |
| 4 and 2    | 4 > 2  |
| 5 and 4    | 5 > 4  |
| 3 and 5    | 3 < 5  |

We stop at:

```plaintext
1 3 5 4 2
  ^
```

The element `3` is our first number that can be increased.

We call this the **pivot**.

**Step 1 — Find the pivot**

# **1**

Index 0

# **3**

Pivot

# **5**

Index 2

# **4**

Index 3

# **2**

Index 4

Pivot = 3 at index 1. The suffix [5,4,2] is descending.

Now what do we do with the pivot?

We need to replace it with the smallest number that is greater than it.

In the suffix:

```plaintext
5, 4, 2
```

Numbers greater than `3` are:

```plaintext
5, 4
```

The smallest is `4`.

So we swap `3` and `4`.

```plaintext
Before: [1, 3, 5, 4, 2]
After:  [1, 4, 5, 3, 2]
```

But this is not yet the next permutation.

Why?

Because the suffix `[5,3,2]` is still in descending order. It is the largest possible arrangement after the new prefix.

We need the smallest possible suffix.

So we reverse it:

```plaintext
Before: [1, 4, 5, 3, 2]
After:  [1, 4, 2, 3, 5]
```

Next permutation: [1,4,2,3,5]

This gives us the entire optimal algorithm.

## **6. Derive the optimized approach — Greedy + Two Pointers**

There are three main steps.

### **Step 1: Find the pivot**

Traverse from right to left and find the first index `i` such that:

```java
nums[i] < nums[i + 1]
```

Why this condition?

Because everything to the right of this position is in descending order.

That suffix is already the largest possible arrangement of its elements.

The pivot is the position we must increase.

```java
int i = nums.length - 2;

while (i >= 0 && nums[i] >= nums[i + 1]) {
    i--;
}
```

Why start at `n - 2`?

Because we compare `nums[i]` with `nums[i + 1]`, so `i + 1` must be a valid index.

### **Step 2: Find the smallest number greater than the pivot**

If a pivot exists (`i >= 0`), traverse from the right and find the first number greater than the pivot.

```java
int j = nums.length - 1;

while (nums[j] <= nums[i]) {
    j--;
}
```

Why start from the right?

Because the suffix is descending.

The first element from the right that is greater than the pivot is the smallest element in that suffix that can replace it.

Swap the two:

```java
swap(nums, i, j);
```

### **Step 3: Reverse the suffix**

After swapping, the suffix is still in descending order.

We need the smallest possible arrangement, which means ascending order.

Since the suffix is descending, we can simply reverse it.

```java
reverse(nums, i + 1, nums.length - 1);
```

Why start from `i + 1`?

Because the pivot is already in its correct new position. Only the suffix needs rearranging.

### **What if no pivot exists?**

Consider:

```plaintext
[5,4,3,2,1]
```

The entire array is descending.

There is no index where:

```java
nums[i] < nums[i + 1]
```

This means the input is already the largest permutation.

Reverse the entire array:

```plaintext
[1,2,3,4,5]
```

That gives the smallest permutation.

## **7. Dry-run the optimized approach**

Let's take:

```plaintext
nums = [1,3,5,4,2]
```

### **Step 1 — Find pivot**

Start:

```plaintext
i = n - 2 = 3
```

| i | nums[i] | nums[i+1] | Condition | Action      |
| - | ------- | --------- | --------- | ----------- |
| 3 | 4       | 2         | 4 >= 2    | Move left   |
| 2 | 5       | 4         | 5 >= 4    | Move left   |
| 1 | 3       | 5         | 3 < 5     | Pivot found |

Pivot:

```plaintext
nums[1] = 3
```

### **Step 2 — Find the next greater element**

Start:

```plaintext
j = 4
```

| j | nums[j] | Compare with pivot 3 | Action |
| - | ------- | -------------------- | ------ |
| 4 | 2       | 2  3                 | Found  |

Swap indices `1` and `3`.

```plaintext
Before: [1,3,5,4,2]
After:  [1,4,5,3,2]
```

### **Step 3 — Reverse the suffix**

Suffix begins at index `2`:

```plaintext
[5,3,2]
```

Reverse it:

```plaintext
[2,3,5]
```

Final array:

```plaintext
[1,4,2,3,5]
```

### **Another dry-run: Entire array descending**

Input:

```plaintext
[3,2,1]
```

Pivot search:

| i | nums[i] | nums[i+1] | Result |
| - | ------- | --------- | ------ |
| 1 | 2       | 1         | 2 >= 1 |
| 0 | 3       | 2         | 3 >= 2 |

Now `i = -1`.

No pivot exists.

Reverse the entire array:

```plaintext
[1,2,3]
```

### **Another dry-run: Duplicates**

Input:

```plaintext
[1,1,5]
```

Pivot search:

```plaintext
nums[1] = 1
nums[2] = 5

1 < 5
```

Pivot is index `1`.

Find the rightmost element greater than `1`: `5`.

Swap:

```plaintext
[1,5,1]
```

Suffix has one element, so reversing changes nothing.

Final answer:

```plaintext
[1,5,1]
```

## **8. Write the optimized Java code**

This is the recommended LeetCode solution.

```java
class Solution {

    // Swaps the values at two positions in the array.
    private void swap(int[] nums, int i, int j) {

        // Temporarily store the first value.
        int temp = nums[i];

        // Move the second value to the first position.
        nums[i] = nums[j];

        // Move the original first value to the second position.
        nums[j] = temp;
    }

    // Reverses the portion of the array between left and right.
    private void reverse(int[] nums, int left, int right) {

        // Continue until both pointers meet or cross.
        while (left < right) {

            // Swap the elements at both ends.
            swap(nums, left, right);

            // Move the left pointer forward.
            left++;

            // Move the right pointer backward.
            right--;
        }
    }

    public void nextPermutation(int[] nums) {

        // Start from the second-last index.
        int i = nums.length - 2;

        // Step 1: Find the pivot.
        // Move left while the sequence is non-increasing.
        while (i >= 0 && nums[i] >= nums[i + 1]) {
            i--;
        }

        // Step 2: If a pivot exists, find its next greater element.
        if (i >= 0) {

            // Start from the last element.
            int j = nums.length - 1;

            // Find the first element from the right
            // that is greater than the pivot.
            while (nums[j] <= nums[i]) {
                j--;
            }

            // Swap the pivot with that element.
            swap(nums, i, j);
        }

        // Step 3: Reverse everything after the pivot.
        // If no pivot exists, i = -1, so the entire array is reversed.
        reverse(nums, i + 1, nums.length - 1);
    }
}
```

### **Understand the important Java concepts**

**1. Why is&#x20;**`nextPermutation`**&#x20;a&#x20;**`void`**&#x20;method?**

LeetCode expects you to modify the original array directly.

You do not return a new array.

The method signature is:

```java
public void nextPermutation(int[] nums)
```

**2. Why use a helper method for swapping?**

Swapping is required in both the pivot replacement and suffix reversal.

Instead of writing the same three lines repeatedly, we create one reusable method.

**3. Why does&#x20;**`reverse()`**&#x20;use two pointers?**

One pointer starts at the left end and another at the right end.

We swap their elements and move inward until they meet.

**4. Why do we use&#x20;**`>=`**&#x20;when finding the pivot?**

We need to skip descending or equal adjacent values.

For example:

```plaintext
[1,5,4,4,2]
```

The pivot must be found before the descending suffix. Using `>=` handles duplicate values correctly.

### **Complexity analysis**

| Operation                 | Complexity |
| ------------------------- | ---------- |
| Find pivot                | O(n)       |
| Find next greater element | O(n)       |
| Reverse suffix            | O(n)       |
| Total time                | **O(n)**   |
| Auxiliary space           | **O(1)**   |

We only use a few variables and modify the array directly.

## **Visual summary of the algorithm**

**Input**

# **[1, 3, 5, 4, 2]**

**1. Find the pivot**

**1**

**3**

Pivot

**5**

**4**

**2**

Pivot = 3

**2. Find the next greater element and swap**

# **[1, 4, 5, 3, 2]**

Swap 3 with 4.

**3. Reverse the suffix**

# **[1, 4, 2, 3, 5]**

Final answer

## **Revision card — 8 questions**

**Test your understanding**

0/8 revealed

**1. What is a permutation?**

Reveal answer

**2. What is the pivot?**

Reveal answer

**3. Why do we search for the pivot from right to left?**

Reveal answer

**4. How do we find the element to swap with the pivot?**

Reveal answer

**5. Why do we reverse the suffix after swapping?**

Reveal answer

**6. What happens if no pivot exists?**

Reveal answer

**7. Why do we use >= when searching for the pivot?**

Reveal answer

**8. What are the time and auxiliary-space complexities?**

Reveal answer

Reset questions

## **What to remember for interviews**

- **Pattern:** Greedy + Two Pointers.
- **Step 1:** Find the rightmost pivot where `nums[i] < nums[i+1]`.
- **Step 2:** Find the rightmost element greater than the pivot.
- **Step 3:** Swap them.
- **Step 4:** Reverse the suffix.
- **Time:** \\(O(n)\\).
- **Space:** \\(O(1)\\).

**Important insight:** We are making the smallest possible change from the right, then arranging everything after it in the smallest possible order.

**Next logical problem:** LC 556 — Next Greater Element III. It applies the same next-permutation idea to the digits of an integer.
