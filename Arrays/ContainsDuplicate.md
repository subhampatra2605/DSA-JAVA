# **LeetCode 217 – Contains Duplicate**

Easy

Arrays

HashSet

**Problem:** Given an integer array `nums`, return `true` if any value appears at least twice in the array, and return `false` if every element is distinct.

Example:

```java
Input: nums = [1, 2, 3, 1]
Output: true

Input: nums = [1, 2, 3, 4]
Output: false

Input: nums = [1, 1, 1, 3, 3, 4, 3, 2, 4, 2]
Output: true
```

# **STEP 1 — Understand the problem**

First, understand exactly what we're being asked.

| Item           | Answer                                      |
| -------------- | ------------------------------------------- |
| Input          | Integer array `nums`                        |
| Output         | Boolean (`true` / `false`)                  |
| Condition      | At least one element appears more than once |
| Return `true`  | If a duplicate exists                       |
| Return `false` | If all elements are unique                  |

### **What should you think?**

Ask yourself:

1. Am I looking for the duplicate element or just checking whether one exists? Just checking existence.
2. Do I need to return its index? No.
3. Does the order of elements matter? No.
4. Do I need to count how many times each element appears? No.
5. What information do I need to remember? Which elements I've already encountered.

**Important observation:** We only need to know whether an element has appeared before.

Move to Step 2 when you can explain what makes an array contain duplicates.

# **STEP 2 — Solve a small example manually**

Consider:

```java
nums = [1, 2, 3, 1]
```

Let's examine the elements one by one.

| Index | Element | Have we seen it before? | Decision    |
| ----- | ------- | ----------------------- | ----------- |
| 0     | 1       | No                      | Continue    |
| 1     | 2       | No                      | Continue    |
| 2     | 3       | No                      | Continue    |
| 3     | 1       | Yes                     | Return true |

We encountered `1` at index 0.

When we encounter `1` again at index 3, we know a duplicate exists.

Therefore:

```java
Output = true
```

Now consider:

```java
nums = [1, 2, 3, 4]
```

Every element is different.

Therefore:

```java
Output = false
```

### **What should you write?**

**Key observation:**

If the current element has already appeared in the previously processed portion of the array, a duplicate exists.

This observation will lead us to the optimized solution.

# **STEP 3 — Derive the brute-force approach**

Ask yourself:

**How can I guarantee that I detect every possible duplicate without missing anything?**

The simplest approach is to compare every element with every other element.

### **Think in terms of indices**

Suppose:

```java
nums = [1, 2, 3, 1]
```

We select one element using index `i`.

Then compare it against all elements after it using index `j`.

If:

```java
nums[i] == nums[j]
```

We found a duplicate.

### **Algorithm in plain English**

1. Choose the first element using index `i`.
2. Compare it with every element after it using index `j`.
3. If both elements are equal, return `true`.
4. Otherwise, continue checking.
5. If no duplicate is found after examining all pairs, return `false`.

### **Loop structure**

```java
for (int i = 0; i < nums.length; i++) {

    for (int j = i + 1; j < nums.length; j++) {

        // Compare nums[i] and nums[j]

    }
}
```

### **Why does&#x20;**`j`**&#x20;start at&#x20;**`i + 1`**?**

Three reasons:

- We don't want to compare an element with itself.
- We don't need to compare an already checked pair again.
- We only need to examine each unique pair once.

For example, comparing `(0, 1)` is sufficient. We don't need to compare `(1, 0)` again.

Move to Step 4 when you understand why we need two loops.

# **STEP 4 — Dry-run the brute force**

Input:

```java
nums = [1, 2, 3, 1]
```

| i | j | nums[i] | nums[j] | Equal? |
| - | - | ------- | ------- | ------ |
| 0 | 1 | 1       | 2       | No     |
| 0 | 2 | 1       | 3       | No     |
| 0 | 3 | 1       | 1       | Yes    |

As soon as we find equality:

```java
return true;
```

The program stops immediately.

### **What if no duplicates exist?**

Input:

```java
nums = [1, 2, 3, 4]
```

The algorithm checks every possible pair:

```plaintext
1 vs 2 → No
1 vs 3 → No
1 vs 4 → No
2 vs 3 → No
2 vs 4 → No
3 vs 4 → No
```

No duplicate found.

```java
return false;
```

### **Brute-force Java implementation**

```java
class Solution {

    public boolean containsDuplicate(int[] nums) {

        // Outer loop selects the first element.
        for (int i = 0; i < nums.length; i++) {

            // Inner loop compares it with all subsequent elements.
            for (int j = i + 1; j < nums.length; j++) {

                // If two elements are equal, a duplicate exists.
                if (nums[i] == nums[j]) {
                    return true;
                }
            }
        }

        // No duplicate was found after checking all pairs.
        return false;
    }
}
```

Move to Step 5 when you can manually trace both loops.

# **STEP 5 — Analyze complexity and find the bottleneck**

Now we have a correct solution.

But look at the constraints:

```plaintext
1 <= nums.length <= 10^5
```

The array can contain 100,000 elements.

### **Complexity analysis**

For an array of length `n`, the number of comparisons in the worst case is:

\\[ \frac{n(n-1)}{2} \\]

Therefore:

| Complexity  | Value        |
| ----------- | ------------ |
| Time        | \\(O(n^2)\\) |
| Extra space | \\(O(1)\\)   |

### **Identify the bottleneck**

Ask yourself:

**What work am I repeating?**

For every element, we're repeatedly searching through the remaining elements to determine whether the same value exists.

Can we remember the elements we've already encountered?

For example:

```plaintext
nums = [1, 2, 3, 1]
```

Instead of repeatedly comparing elements, what if we maintained a collection of previously visited elements?

When we encounter `1` for the second time, we could immediately identify it.

### **What data structure can help?**

A `HashSet`.

Why?

Because a HashSet:

- Stores unique elements.
- Does not allow duplicate elements.
- Provides average \\(O(1)\\) insertion and lookup.

This is exactly what our problem requires.

Move to Step 6 when you understand why remembering previously visited elements eliminates repeated searching.

# **STEP 6 — Derive the optimized approach**

Now let's derive the HashSet solution.

### **First understand HashSet**

A HashSet stores unique values.

Example:

```java
HashSet<Integer> set = new HashSet<>();
```

Initially:

```plaintext
set = {}
```

Add elements:

```java
set.add(1);
set.add(2);
set.add(3);
```

Now:

```plaintext
set = {1, 2, 3}
```

What happens if we add `1` again?

```java
set.add(1);
```

The set remains:

```plaintext
set = {1, 2, 3}
```

It doesn't store duplicate values.

But here's an important feature:

```java
set.contains(1);
```

Returns:

```plaintext
true
```

And:

```java
set.contains(5);
```

Returns:

```plaintext
false
```

This is precisely the functionality we need.

## **Deriving the algorithm**

Input:

```java
nums = [1, 2, 3, 1]
```

Create an empty HashSet:

```java
HashSet<Integer> set = new HashSet<>();
```

Initially:

```plaintext
set = {}
```

We traverse the array from left to right.

**Iteration 1: i = 0**

Current element:

```java
nums[i] = 1;
```

Check:

```java
set.contains(1);
```

Result: `false`.

Why? Because we haven't encountered 1 before.

Now insert it:

```java
set.add(1);
```

Set becomes:

```plaintext
{1}
```

**Iteration 2: i = 1**

Current element:

```java
nums[i] = 2;
```

Check:

```java
set.contains(2);
```

Result: `false`.

Insert 2.

```plaintext
{1, 2}
```

**Iteration 3: i = 2**

Current element:

```java
nums[i] = 3;
```

Check:

```java
set.contains(3);
```

Result: `false`.

Insert 3.

```plaintext
{1, 2, 3}
```

**Iteration 4: i = 3**

Current element:

```java
nums[i] = 1;
```

Check:

```java
set.contains(1);
```

Result: `true`.

We already have 1 in our HashSet.

Therefore:

```java
return true;
```

We don't need to process anything further.

## **Optimized algorithm in plain English**

1. Create an empty HashSet.
2. Traverse the array.
3. Take the current element.
4. Check whether it already exists in the HashSet.
5. If it exists, return `true`.
6. Otherwise, insert it into the HashSet.
7. If the entire array is processed without finding a duplicate, return `false`.

### **Important question: Why check before inserting?**

Consider:

```java
nums = [1]
```

If we insert the element first and then check:

```java
set.add(1);

if (set.contains(1)) {
    return true;
}
```

It will always return `true`, even though there is only one element!

That's incorrect.

Therefore, our order must be:

```plaintext
CHECK → INSERT
```

Not:

```plaintext
INSERT → CHECK
```

Move to Step 7 when you can explain why this order matters.

# **STEP 7 — Dry-run the optimized approach**

Let's trace the complete algorithm.

Input:

```java
nums = [1, 2, 3, 1]
```

Initially:

```plaintext
set = {}
```

| i | Current element | `set.contains()` | Action      | Set after action |
| - | --------------- | ---------------- | ----------- | ---------------- |
| 0 | 1               | false            | Insert 1    | 1                |
| 1 | 2               | false            | Insert 2    | 12               |
| 2 | 3               | false            | Insert 3    | 123              |
| 3 | 1               | true             | Return true | 123              |

Output: true

### **Verify edge cases**

**Case 1: All unique elements**

```java
nums = [1, 2, 3, 4, 5]
```

Every element is inserted successfully.

Output:

```java
false
```

**Case 2: Duplicate adjacent elements**

```java
nums = [1, 1]
```

First 1 gets inserted.

Second 1 is already present.

Output:

```java
true
```

**Case 3: Negative numbers**

```java
nums = [-1, -2, -3, -1]
```

HashSet supports negative integers without any special handling.

Output:

```java
true
```

**Case 4: Single element**

```java
nums = [1]
```

Only one element exists, so no duplicate is possible.

Output:

```java
false
```

### **Complexity analysis**

Let `n` be the array length.

| Operation              | Complexity   |
| ---------------------- | ------------ |
| HashSet initialization | O(1)         |
| `set.contains()`       | O(1) average |
| `set.add()`            | O(1) average |
| Array traversal        | O(n)         |

Therefore:

- **Time:** \\(O(n)\\) average.
- **Extra space:** \\(O(n)\\).

Worst-case HashSet operations can degrade, but the expected complexity for this problem is linear time.

# **STEP 8 — Write Java code in the correct order**

Now let's translate our algorithm into Java.

### **Map algorithm steps to Java components**

| Algorithm step      | Java code               | Why?                              |
| ------------------- | ----------------------- | --------------------------------- |
| Create storage      | `new HashSet<>()`       | Remember visited elements         |
| Traverse array      | `for` loop              | Process every element             |
| Check existence     | `set.contains(nums[i])` | Detect previously seen elements   |
| Return if duplicate | `return true`           | Stop immediately                  |
| Store element       | `set.add(nums[i])`      | Remember it for future iterations |
| No duplicate found  | `return false`          | All elements were unique          |

### **Complete Java implementation**

LeetCode ready

```java
import java.util.HashSet;
import java.util.Set;

class Solution {

    public boolean containsDuplicate(int[] nums) {

        // Step 1: Create an empty HashSet.
        // HashSet stores unique elements.
        // We use it to remember numbers we have already visited.
        Set<Integer> set = new HashSet<>();

        // Step 2: Traverse every element of the array.
        for (int i = 0; i < nums.length; i++) {

            // Step 3: Check whether the current element
            // already exists in the HashSet.
            if (set.contains(nums[i])) {

                // If it exists, we have encountered
                // the same number before.
                // Therefore, a duplicate is present.
                return true;
            }

            // Step 4: If the element is not present,
            // insert it into the HashSet.
            // This allows us to identify it if it appears again.
            set.add(nums[i]);
        }

        // Step 5: If the loop finishes,
        // no duplicate was found.
        return false;
    }
}
```

### **Final complexity**

| Approach    | Time         | Extra Space |
| ----------- | ------------ | ----------- |
| Brute Force | O(n²)        | O(1)        |
| HashSet     | O(n) average | O(n)        |

# **Your final Two Sum-style revision card**

Before moving to another problem, close these notes and answer the following questions from memory.

| Step           | Question to ask yourself                                         |
| -------------- | ---------------------------------------------------------------- |
| 1. Understand  | What exactly makes an array contain duplicates?                  |
| 2. Example     | How can I manually identify a repeated element?                  |
| 3. Brute force | How can I compare every possible pair?                           |
| 4. Dry-run     | Why does the inner loop start at `i + 1`?                        |
| 5. Bottleneck  | What repeated work makes brute force inefficient?                |
| 6. Optimize    | How can HashSet help me remember visited elements?               |
| 7. Validate    | Why must I check before inserting?                               |
| 8. Code        | Where should I initialize the HashSet, check, insert and return? |

## **Important Java concepts learned**

| Concept            | Purpose                               |
| ------------------ | ------------------------------------- |
| `HashSet<Integer>` | Stores unique integers                |
| `set.add(x)`       | Inserts an element                    |
| `set.contains(x)`  | Checks whether an element exists      |
| `set.size()`       | Returns the number of unique elements |
| `set.remove(x)`    | Removes an element                    |

## **Test your understanding**

Try these three questions without looking at the explanation.

**1. What happens when you add an already existing element to a HashSet?**

It stores another copy

It ignores the duplicate

It throws an exception



**2. Why do we use set.contains(nums[i]) before set.add(nums[i])?**

To sort the array

To prevent counting the current element as its own duplicate

To reduce the array size



**3. What is the average time complexity of the optimized solution?**

O(n²)

O(log n)

O(n)



Check answers

**Your practice task:** Reimplement both solutions from scratch. Don't copy the code. First write the nested-loop solution, then the HashSet solution.

The most important takeaway from LC 217 is:

> When a problem asks whether an element has appeared before, immediately consider HashSet for efficient existence checking.
