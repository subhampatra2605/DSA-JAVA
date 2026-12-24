# **LeetCode 724 — Find Pivot Index**



Prefix Sum

Easy



This problem is an excellent introduction to **Prefix Sum from both directions**. It also builds directly on the prefix-sum concepts we learned in LC 930.

The goal is to find an index where the sum of all elements to its left equals the sum of all elements to its right.

Let's derive it step by step.

## **Step 1: Understand the problem**

You are given an integer array `nums`.

Find the **pivot index**, where:

- The sum of all elements strictly to the left equals the sum of all elements strictly to the right.
- If the pivot is at index `0`, the left sum is `0`.
- If the pivot is at the last index, the right sum is `0`.
- If multiple pivot indices exist, return the leftmost one.
- If no pivot exists, return `-1`.

**Example 1**

```plaintext
Input:  nums = [1, 7, 3, 6, 5, 6]
Output: 3
```

At index `3`, the element is `6`.

```plaintext
Left side:  [1, 7, 3]
Right side: [5, 6]

Left sum  = 1 + 7 + 3 = 11
Right sum = 5 + 6    = 11
```

Both sums are equal. Therefore, the answer is `3`.

**Example 2**

```plaintext
Input:  nums = [1, 2, 3]
Output: -1
```

No index has equal left and right sums.

**Example 3**

```plaintext
Input:  nums = [2, 1, -1]
Output: 0
```

At index `0`:

```plaintext
Left sum  = 0
Right sum = 1 + (-1) = 0
```

Answer = `0`.

**Important:** The pivot element itself is excluded from both sums.

## **Step 2: Solve a small example manually**

Consider:

```plaintext
nums = [1, 7, 3, 6, 5, 6]
```

Let's manually check each index.

| Index | Element | Left sum | Right sum | Pivot? |
| ----- | ------- | -------- | --------- | ------ |
| 0     | 1       | 0        | 27        | No     |
| 1     | 7       | 1        | 20        | No     |
| 2     | 3       | 8        | 11        | No     |
| 3     | 6       | 11       | 11        | Yes    |
| 4     | 5       | 17       | 6         | No     |
| 5     | 6       | 22       | 0         | No     |

At index `3`, both sides equal `11`.

Answer = `3`.

But checking the left and right sums independently for every index would involve repeated calculations.

Let's derive a better approach.

## **Step 3: Derive the brute-force approach**

For every index `i`, calculate:

1. The sum of all elements before `i`.
2. The sum of all elements after `i`.
3. Compare both sums.

If they are equal, return `i`.

We must traverse indices from left to right because the question asks for the leftmost pivot index.

### **Java code — brute force**

```java
class Solution {
    public int pivotIndex(int[] nums) {

        // Traverse every possible pivot index.
        for (int i = 0; i < nums.length; i++) {

            // Stores the sum of elements to the left.
            int leftSum = 0;

            // Stores the sum of elements to the right.
            int rightSum = 0;

            // Calculate the left sum.
            for (int j = 0; j < i; j++) {

                // Add elements strictly before index i.
                leftSum += nums[j];
            }

            // Calculate the right sum.
            for (int j = i + 1; j < nums.length; j++) {

                // Add elements strictly after index i.
                rightSum += nums[j];
            }

            // Check whether both sides have equal sums.
            if (leftSum == rightSum) {

                // Return the first matching pivot index.
                return i;
            }
        }

        // No pivot index was found.
        return -1;
    }
}
```

## **Step 4: Dry-run the brute-force approach**

Input:

```plaintext
nums = [1, 7, 3, 6, 5, 6]
```

**Iteration 1: i = 0**

```plaintext
Left sum  = 0
Right sum = 7 + 3 + 6 + 5 + 6 = 27
```

Not equal.

**Iteration 2: i = 1**

```plaintext
Left sum  = 1
Right sum = 3 + 6 + 5 + 6 = 20
```

Not equal.

**Iteration 3: i = 2**

```plaintext
Left sum  = 1 + 7 = 8
Right sum = 6 + 5 + 6 = 17
```

Not equal.

**Iteration 4: i = 3**

```plaintext
Left sum  = 1 + 7 + 3 = 11
Right sum = 5 + 6 = 11
```

Equal!

Return `3`.

Notice that we don't need to check indices `4` and `5` because we've already found the leftmost pivot.

## **Step 5: Analyze complexity and find the bottleneck**

Let `n` be the length of the array.

For every possible pivot index, we calculate the left and right sums again.

In the worst case:

- Outer loop: O(n).
- Left and right calculations together: O(n).

Therefore:

**Time complexity:** \\(O(n^2)\\)

**Space complexity:** \\(O(1)\\)

### **What's inefficient?**

Consider these two consecutive pivot checks:

```plaintext
Pivot at index 2:
Left sum = nums[0] + nums[1]

Pivot at index 3:
Left sum = nums[0] + nums[1] + nums[2]
```

We are calculating the left sum again even though we already know the previous sum.

Can we reuse the information?

Yes!

We can use the total sum of the array and maintain a running left sum.

## **Step 6: Derive the optimized approach — Prefix Sum**

This is the important mathematical insight.

Suppose:

```plaintext
nums = [1, 7, 3, 6, 5, 6]
```

First, calculate the sum of the entire array.

\\[ totalSum = 1+7+3+6+5+6=28 \\]

Now imagine we are standing at index `i`.

We already know:

- `leftSum` = sum of elements before index `i`.
- `nums[i]` = current pivot element.
- `totalSum` = sum of the entire array.

What is the right sum?

The total sum consists of three parts:

\\[ totalSum = leftSum + nums[i] + rightSum \\]

Rearrange:

\\[ \boxed{rightSum = totalSum-leftSum-nums[i]} \\]

Therefore, instead of calculating the right sum separately, we can derive it in constant time.

### **Let's understand the algorithm**

Initially:

```plaintext
totalSum = 28
leftSum = 0
```

Now traverse the array.

**Index 0**

```plaintext
nums[0] = 1

leftSum  = 0
rightSum = 28 - 0 - 1 = 27
```

Not equal.

After checking index `0`, update:

```plaintext
leftSum = leftSum + nums[0]
leftSum = 1
```

**Index 1**

```plaintext
nums[1] = 7

leftSum  = 1
rightSum = 28 - 1 - 7 = 20
```

Not equal.

Update:

```plaintext
leftSum = 1 + 7 = 8
```

**Index 2**

```plaintext
nums[2] = 3

leftSum  = 8
rightSum = 28 - 8 - 3 = 17
```

Not equal.

Update:

```plaintext
leftSum = 8 + 3 = 11
```

**Index 3**

```plaintext
nums[3] = 6

leftSum  = 11
rightSum = 28 - 11 - 6 = 11
```

Both sums are equal!

Return `3`.

### **Why must we update&#x20;**`leftSum`**&#x20;after checking?**

This is extremely important.

At the current index, the pivot element must not be included in either the left sum or the right sum.

Therefore, the correct order is:

1. Calculate the right sum.
2. Compare left and right sums.
3. Add the current element to `leftSum` before moving to the next index.

If you update `leftSum` before checking, you'll accidentally include the pivot element in the left side.

### **Optimized algorithm**

1. Calculate the total sum of the array.
2. Initialize `leftSum = 0`.
3. Traverse the array from left to right.
4. Calculate `rightSum = totalSum - leftSum - nums[i]`.
5. If `leftSum == rightSum`, return `i`.
6. Otherwise, add `nums[i]` to `leftSum`.
7. If no pivot is found, return `-1`.

## **Step 7: Dry-run the optimized approach**

Input:

```plaintext
nums = [1, 7, 3, 6, 5, 6]
```

Initial values:

```plaintext
totalSum = 28
leftSum = 0
```

| Index | `nums[i]` | `leftSum` | `rightSum = totalSum - leftSum - nums[i]` | Equal? |
| ----- | --------- | --------- | ----------------------------------------- | ------ |
| 0     | 1         | 0         | 27                                        | No     |
| 1     | 7         | 1         | 20                                        | No     |
| 2     | 3         | 8         | 17                                        | No     |
| 3     | 6         | 11        | 11                                        | Yes    |

At index `3`:

```plaintext
leftSum = 11
rightSum = 11
```

Return `3`.

### **Edge cases**

**Case 1: Pivot at the first index**

```plaintext
nums = [2, 1, -1]
```

```plaintext
totalSum = 2

Index 0:
leftSum = 0
rightSum = 2 - 0 - 2 = 0
```

Answer = `0`.

**Case 2: Pivot at the last index**

```plaintext
nums = [1, -1, 2]
```

```plaintext
totalSum = 2

Index 0: left = 0, right = 1
Index 1: left = 1, right = 2
Index 2: left = 0, right = 0
```

Answer = `2`.

**Case 3: Negative numbers**

```plaintext
nums = [0, -1, 1]
```

At index `0`:

```plaintext
leftSum = 0
rightSum = -1 + 1 = 0
```

Answer = `0`.

The prefix-sum approach works with negative numbers too. Unlike the sliding-window approach, it doesn't require non-negative elements.

## **Step 8: Final optimized Java solution**

Recommended solution

```java
class Solution {
    public int pivotIndex(int[] nums) {

        // Calculate the sum of all elements in the array.
        int totalSum = 0;

        for (int i = 0; i < nums.length; i++) {

            // Add the current element to the total sum.
            totalSum += nums[i];
        }

        // Stores the sum of all elements strictly to the left.
        int leftSum = 0;

        // Traverse the array from left to right.
        for (int i = 0; i < nums.length; i++) {

            // Calculate the right sum using the total sum.
            int rightSum = totalSum - leftSum - nums[i];

            // Check whether left and right sums are equal.
            if (leftSum == rightSum) {

                // Return the first matching index.
                return i;
            }

            // Include the current element in the left sum
            // for the next iteration.
            leftSum += nums[i];
        }

        // No pivot index exists.
        return -1;
    }
}
```

### **Complexity comparison**

| Approach    | Time complexity | Auxiliary space |
| ----------- | --------------- | --------------- |
| Brute force | O(n²)           | O(1)            |
| Prefix Sum  | O(n)            | O(1)            |

Why is the optimized solution O(n)?

- First traversal calculates `totalSum`: O(n).
- Second traversal checks pivot indices: O(n).
- Total: O(2n) = O(n).

No additional array or HashMap is required.

## **Revision card — Test your understanding**

**Quick knowledge check**

0/8 answered

**1. What is a pivot index?**

An index containing zero

An index where left and right sums are equal

The middle index

The index with the largest value

**2. What is the formula for rightSum?**

totalSum - leftSum

totalSum - nums[i]

totalSum - leftSum - nums[i]

leftSum + nums[i]

**3. Why do we calculate totalSum first?**

To sort the array

To derive rightSum without another traversal

To find the maximum element

To avoid negative numbers

**4. When should leftSum be updated?**

Before calculating rightSum

After checking whether the current index is a pivot

Only at the last index

Never

**5. What should we return if no pivot exists?**

0

nums.length

-1

totalSum

**6. Why do we traverse from left to right?**

To find the largest pivot

To return the leftmost pivot index

Because arrays cannot be traversed backwards

To sort the array

**7. Does the approach work with negative numbers?**

No

Only if the total is positive

Yes

Only if there is one negative number

**8. What is the optimal complexity?**

O(n²) time, O(1) space

O(n) time, O(1) space

O(n) time, O(n) space

O(log n) time, O(1) space

Check answers

## **How LC 724 connects to your previous problems**

| Problem | Main pattern         | Key idea                        |
| ------- | -------------------- | ------------------------------- |
| LC 217  | HashSet              | Track previously seen elements  |
| LC 283  | Two Pointers         | Move elements in-place          |
| LC 930  | Prefix Sum + HashMap | Count previous prefix sums      |
| LC 724  | Prefix Sum           | Derive right sum from total sum |

**One important distinction:** LC 930 uses a HashMap because we need to count how many previous prefix sums match a required value. LC 724 doesn't need a HashMap because the total sum gives us the right sum directly.

Your next useful practice problem is **LC 1991 — Find the Middle Index**, which reinforces almost exactly the same prefix-sum reasoning.
