# **LeetCode 283 — Move Zeroes**



Two Pointers

Easy



This problem is an important introduction to the **Two Pointers pattern**, particularly the *Slow and Fast Pointers* technique.

The goal is to move all zeroes to the end of the array while maintaining the relative order of all non-zero elements.

Let's derive the solution from brute force to optimal, following our usual 8-step approach.

## **Step 1: Understand the problem**

You are given an integer array `nums`.

You need to:

1. Move all zeroes to the end.
2. Maintain the relative order of non-zero elements.
3. Perform the operation in-place, meaning you should modify the original array instead of creating another array.

**Example 1**

```plaintext
Input:  nums = [0, 1, 0, 3, 12]
Output:       [1, 3, 12, 0, 0]
```

**Example 2**

```plaintext
Input:  nums = [0]
Output:       [0]
```

**Important:** You are not supposed to sort the array.

For example:

```plaintext
[0, 3, 0, 1, 2]
```

The correct output is:

```plaintext
[3, 1, 2, 0, 0]
```

The order `3, 1, 2` must remain unchanged.

## **Step 2: Solve a small example manually**

Consider:

```plaintext
nums = [0, 1, 0, 3, 12]
```

We want to separate non-zero elements from zeroes.

First, identify the non-zero elements:

```plaintext
[1, 3, 12]
```

Then place all zeroes at the end:

```plaintext
[1, 3, 12, 0, 0]
```

Notice that the non-zero elements appear in exactly the same order as before.

The real challenge is doing this inside the original array without creating another array.

## **Step 3: Derive the brute-force approach**

One straightforward approach is to use an additional array.

### **Our thinking**

1. Create a new array of the same size.
2. Traverse the original array.
3. Copy all non-zero elements into the new array.
4. The remaining positions will automatically contain zeroes because Java initializes integer arrays with zero.
5. Copy the new array back into the original array.

### **Java code — brute force**

```java
class Solution {
    public void moveZeroes(int[] nums) {

        // Create a temporary array of the same size.
        int[] temp = new int[nums.length];

        // Tracks the position where the next non-zero goes.
        int index = 0;

        // Traverse the original array.
        for (int i = 0; i < nums.length; i++) {

            // If the current element is non-zero...
            if (nums[i] != 0) {

                // Copy it into the temporary array.
                temp[index] = nums[i];

                // Move to the next available position.
                index++;
            }
        }

        // Copy the temporary array back into the original array.
        for (int i = 0; i < nums.length; i++) {
            nums[i] = temp[i];
        }
    }
}
```

### **Why does this work?**

Suppose:

```plaintext
nums = [0, 1, 0, 3, 12]
```

Initially:

```plaintext
temp = [0, 0, 0, 0, 0]
index = 0
```

We copy non-zero elements:

| Current element | Action            | Temporary array    |
| --------------- | ----------------- | ------------------ |
| 0               | Skip              | `[0, 0, 0, 0, 0]`  |
| 1               | Insert at index 0 | `[1, 0, 0, 0, 0]`  |
| 0               | Skip              | `[1, 0, 0, 0, 0]`  |
| 3               | Insert at index 1 | `[1, 3, 0, 0, 0]`  |
| 12              | Insert at index 2 | `[1, 3, 12, 0, 0]` |

Finally, copy `temp` into `nums`.

Answer:

```plaintext
[1, 3, 12, 0, 0]
```

## **Step 4: Dry-run the brute-force approach**

Let's understand the variables:

- `i`: traverses the original array.
- `index`: tells us where the next non-zero element should be inserted.
- `temp`: stores the rearranged array.

| Iteration | `i` | `nums[i]` | `index` before insertion | Action         |
| --------- | --- | --------- | ------------------------ | -------------- |
| 1         | 0   | 0         | 0                        | Skip           |
| 2         | 1   | 1         | 0                        | `temp[0] = 1`  |
| 3         | 2   | 0         | 1                        | Skip           |
| 4         | 3   | 3         | 1                        | `temp[1] = 3`  |
| 5         | 4   | 12        | 2                        | `temp[2] = 12` |

Final temporary array:

```plaintext
[1, 3, 12, 0, 0]
```

## **Step 5: Analyze complexity and find the bottleneck**

Let `n` be the length of the array.

| Operation                 | Time |
| ------------------------- | ---- |
| Traverse original array   | O(n) |
| Copy temporary array back | O(n) |

Total time:

\\[ O(n)+O(n)=O(n) \\]

Space complexity:

\\[ O(n) \\]

The brute-force approach is already linear in time.

But there is one problem: **we are using an additional array.**

The question specifically asks us to modify the original array in-place.

Can we achieve O(n) time with O(1) extra space?

Yes. We can use two pointers.

## **Step 6: Derive the optimized approach — Two Pointers**

This is where the important concept comes in.

We will use a variable called `index`.

Its responsibility is to indicate the next position where a non-zero element should be placed.

We will use another variable `i` to traverse the array.

### **Understand the two pointers**

- `i` — explores every element.
- `index` — tracks the position where the next non-zero element belongs.

Think of `index` as the boundary between the positions already filled with non-zero elements and the remaining positions.

### **Example**

```plaintext
nums = [0, 1, 0, 3, 12]
```

Initially:

```plaintext
index = 0
```

Now traverse using `i`.

**Iteration 1: i = 0**

```plaintext
nums[i] = 0
```

It's zero, so skip it.

```plaintext
[0, 1, 0, 3, 12]
    ^
  index = 0
```

**Iteration 2: i = 1**

```plaintext
nums[i] = 1
```

It's non-zero.

Place it at `nums[index]`.

```java
nums[index] = nums[i];
index++;
```

Array:

```plaintext
[1, 1, 0, 3, 12]
    ^
  index = 1
```

Notice that we haven't finished yet. The original `1` is still present at index 1, but that's okay because we will eventually fill the remaining positions with zeroes.

**Iteration 3: i = 2**

```plaintext
nums[i] = 0
```

Skip it.

**Iteration 4: i = 3**

```plaintext
nums[i] = 3
```

Place it at `nums[index]`, which is index 1.

```plaintext
[1, 3, 0, 3, 12]
       ^
     index = 2
```

**Iteration 5: i = 4**

```plaintext
nums[i] = 12
```

Place it at index 2.

```plaintext
[1, 3, 12, 3, 12]
           ^
         index = 3
```

Now all non-zero elements have been placed at the beginning.

What remains?

We need to fill all positions from `index` to the end with zeroes.

```plaintext
[1, 3, 12, 0, 0]
```

And we're done!

### **Optimized algorithm**

1. Initialize `index = 0`.
2. Traverse the array using `i`.
3. Whenever `nums[i] != 0`:
   - Place `nums[i]` at `nums[index]`.
   - Increment `index`.
4. After traversal, fill every position from `index` to the end with zero.

This approach uses the original array itself.

## **Step 7: Dry-run the optimized approach**

Input:

```plaintext
nums = [0, 1, 0, 3, 12]
```

### **Phase 1: Move non-zero elements forward**

| `i` | `nums[i]` | `index` | Action           | Array after action  |
| --- | --------- | ------- | ---------------- | ------------------- |
| 0   | 0         | 0       | Skip             | `[0, 1, 0, 3, 12]`  |
| 1   | 1         | 0       | Place at index 0 | `[1, 1, 0, 3, 12]`  |
| 2   | 0         | 1       | Skip             | `[1, 1, 0, 3, 12]`  |
| 3   | 3         | 1       | Place at index 1 | `[1, 3, 0, 3, 12]`  |
| 4   | 12        | 2       | Place at index 2 | `[1, 3, 12, 3, 12]` |

At the end:

```plaintext
index = 3
```

### **Phase 2: Fill remaining positions with zeroes**

Start from `index = 3`.

| Position | Value inserted | Array               |
| -------- | -------------- | ------------------- |
| 3        | 0              | `[1, 3, 12, 0, 12]` |
| 4        | 0              | `[1, 3, 12, 0, 0]`  |

Final answer:

```plaintext
[1, 3, 12, 0, 0]
```

### **One important observation**

Why doesn't overwriting elements cause a problem?

Because `index` never moves ahead of `i`.

In other words:

\\[ index \leq i \\]

Whenever we find a non-zero element, we write it either:

- At its current position, or
- At an earlier position.

We never overwrite an element that we haven't examined yet.

That's why this approach is safe.

## **Step 8: Final optimized Java solution**

```java
class Solution {
    public void moveZeroes(int[] nums) {

        // Tracks the position where the next non-zero element belongs.
        int index = 0;

        // First pass: move all non-zero elements to the beginning.
        for (int i = 0; i < nums.length; i++) {

            // Check whether the current element is non-zero.
            if (nums[i] != 0) {

                // Place the non-zero element at the next available position.
                nums[index] = nums[i];

                // Move the insertion position forward.
                index++;
            }
        }

        // Second pass: fill all remaining positions with zeroes.
        while (index < nums.length) {

            // Place zero at the current position.
            nums[index] = 0;

            // Move to the next position.
            index++;
        }
    }
}
```

### **Complexity comparison**

| Approach        | Time complexity | Auxiliary space |
| --------------- | --------------- | --------------- |
| Temporary array | O(n)            | O(n)            |
| Two pointers    | O(n)            | O(1)            |



Optimal

&#x20;The two-pointer solution achieves linear time and constant extra space.



### **Bonus: A one-pass swapping solution**

There is another popular solution that uses two pointers and swaps elements.

```java
class Solution {
    public void moveZeroes(int[] nums) {

        // Points to the next position for a non-zero element.
        int index = 0;

        // Traverse the array.
        for (int i = 0; i < nums.length; i++) {

            // If the current element is non-zero...
            if (nums[i] != 0) {

                // Swap the current element with nums[index].
                int temp = nums[index];
                nums[index] = nums[i];
                nums[i] = temp;

                // Move the insertion position forward.
                index++;
            }
        }
    }
}
```

This also achieves O(n) time and O(1) space.

**Which one should you learn first?** I recommend understanding the two-pass solution first. It makes the purpose of `index` very clear. Then learn the swapping version as an alternative.

## **Revision card — Test your understanding**

**Quick knowledge check**

0/8 answered

**1. What does index represent?**

Current loop position

Next position for a non-zero element

Number of zeroes

Array length

**2. Why do we preserve the order of non-zero elements?**

Because we sort them

Because we traverse from right to left

Because we traverse left to right and place them sequentially

Because Java arrays are sorted

**3. What is the relationship between index and i?**

index is always greater than i

index is always less than or equal to i

They are always equal

There is no relationship

**4. Why do we fill the remaining positions with zeroes?**

Because the array is automatically sorted

Because the non-zero elements have been compacted at the beginning

Because index stores the zero count

Because Java requires it

**5. What is the optimal auxiliary space complexity?**

O(n)

O(log n)

O(1)

O(n²)

**6. What pattern does this problem demonstrate?**

Sliding window

Two pointers

Binary search

Prefix sum

**7. What does the swapping solution eliminate?**

The traversal

The index pointer

The separate zero-filling pass

The array

**8. What is the time complexity?**

O(n²)

O(log n)

O(n)

O(1)

Check answers

**Key takeaway:** LC 283 teaches you how to use two pointers to modify an array in-place. The `i` pointer explores; the `index` pointer decides where the next valid element belongs.

This same idea of maintaining a boundary between processed and unprocessed elements will appear in several array and partitioning problems.
