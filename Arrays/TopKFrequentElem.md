# **LeetCode 347 — Top K Frequent Elements**

Medium

HashMap

Heap / PriorityQueue

**Core patterns:** Frequency Counting + Min Heap (PriorityQueue)

This problem combines two important concepts you've been learning:

1. **HashMap:** Count how many times each number appears.
2. **PriorityQueue:** Efficiently identify the `k` elements with the highest frequencies.

The key is to understand why we use a *Min Heap* even though the problem asks for the most frequent elements.

## **1. Understand the problem**

**Problem statement:**

Given an integer array `nums` and an integer `k`, return the `k` most frequent elements.

You may return the answer in any order.

**Example 1:**

```plaintext
Input: nums = [1,1,1,2,2,3], k = 2

Output: [1,2]
```

Explanation:

| Number | Frequency |
| ------ | --------- |
| 1      | 3         |
| 2      | 2         |
| 3      | 1         |

The two most frequent elements are `1` and `2`.

**Example 2:**

```plaintext
Input: nums = [1], k = 1

Output: [1]
```

**Important observations:**

1. We need the `k` most frequent distinct elements.
2. We do not need to sort the entire original array.
3. The output order does not matter.
4. Each distinct number should appear only once in the answer.

**Question to ask ourselves:**

How can we count the frequency of every number and then efficiently select the `k` numbers with the highest frequencies?

## **2. Solve a small example manually**

Consider:

```plaintext
nums = [4, 4, 4, 6, 6, 2, 2, 2, 2]
k = 2
```

First, count the occurrences.

| Number | Frequency |
| ------ | --------- |
| 4      | 3         |
| 6      | 2         |
| 2      | 4         |

Now arrange them by frequency:

| Rank | Number | Frequency |
| ---- | ------ | --------- |
| 1    | 2      | 4         |
| 2    | 4      | 3         |
| 3    | 6      | 2         |

Since `k = 2`, we return:

```plaintext
[2, 4]
```

The problem has two separate parts:

- Find the frequency of each distinct number.
- Select the top `k` numbers based on frequency.

## **3. Derive the brute-force approach**

### **Idea: Count frequencies and sort them**

We can use a HashMap to count the frequency of every number.

Then:

1. Extract all distinct numbers.
2. Sort them based on their frequencies in descending order.
3. Take the first `k` elements.

For example:

```plaintext
nums = [1, 1, 1, 2, 2, 3]
k = 2
```

After frequency counting:

```plaintext
1 → 3
2 → 2
3 → 1
```

After sorting by frequency:

```plaintext
1 → 3
2 → 2
3 → 1
```

Take the first two numbers:

```plaintext
[1, 2]
```

### **Java code — sorting approach**

```java
import java.util.*;

class Solution {

    public int[] topKFrequent(int[] nums, int k) {

        // Step 1: Create a HashMap to store number -> frequency.
        Map<Integer, Integer> count = new HashMap<>();

        // Step 2: Traverse the array and count each number.
        for (int num : nums) {

            // Get the existing frequency, or 0 if the number is new.
            // Increase the frequency by 1 and update the map.
            count.put(num, count.getOrDefault(num, 0) + 1);
        }

        // Step 3: Get all distinct numbers from the HashMap.
        List<Integer> numbers = new ArrayList<>(count.keySet());

        // Step 4: Sort numbers by frequency in descending order.
        numbers.sort((a, b) ->
            Integer.compare(count.get(b), count.get(a))
        );

        // Step 5: Create an array to store the k most frequent numbers.
        int[] result = new int[k];

        // Step 6: Copy the first k numbers into the result array.
        for (int i = 0; i < k; i++) {
            result[i] = numbers.get(i);
        }

        // Step 7: Return the answer.
        return result;
    }
}
```

### **Understand the comparator**

This is an important Java concept:

```java
numbers.sort((a, b) ->
    Integer.compare(count.get(b), count.get(a))
);
```

- `a` and `b` are two numbers being compared.
- `count.get(a)` retrieves the frequency of `a`.
- `count.get(b)` retrieves the frequency of `b`.
- We compare `b`'s frequency with `a`'s frequency to get descending order.

For example:

```plaintext
a = 1, frequency = 3
b = 2, frequency = 2
```

The comparison is:

```java
Integer.compare(2, 3)
```

It returns a negative value, so `a` comes before `b`.

**Why use&#x20;**`Integer.compare()`**&#x20;instead of subtraction?**

You might see:

```java
count.get(b) - count.get(a)
```

That often works for ordinary frequencies, but `Integer.compare()` is safer because it avoids integer-overflow issues.

## **4. Dry-run the sorting approach**

Input:

```plaintext
nums = [1, 1, 1, 2, 2, 3]
k = 2
```

**Phase 1 — Build the HashMap**

| Iteration | num | Operation | HashMap           |
| --------- | --- | --------- | ----------------- |
| 1         | 1   | 1 → 1     | `{1=1}`           |
| 2         | 1   | 1 → 2     | `{1=2}`           |
| 3         | 1   | 1 → 3     | `{1=3}`           |
| 4         | 2   | 2 → 1     | `{1=3, 2=1}`      |
| 5         | 2   | 2 → 2     | `{1=3, 2=2}`      |
| 6         | 3   | 3 → 1     | `{1=3, 2=2, 3=1}` |

**Phase 2 — Extract distinct numbers**

```plaintext
numbers = [1, 2, 3]
```

**Phase 3 — Sort by descending frequency**

```plaintext
1 → 3
2 → 2
3 → 1
```

Sorted list:

```plaintext
[1, 2, 3]
```

**Phase 4 — Select the first k elements**

Since `k = 2`:

```plaintext
result[0] = 1
result[1] = 2
```

Final answer:

```plaintext
[1, 2]
```

## **5. Analyze complexity and identify the bottleneck**

Let:

- `n` = total number of elements in the input array.
- `m` = number of distinct elements, where `m <= n`.

| Operation                 | Complexity   |
| ------------------------- | ------------ |
| Build frequency HashMap   | O(n) average |
| Extract distinct elements | O(m)         |
| Sort distinct elements    | O(m log m)   |
| Copy first k elements     | O(k)         |

Overall time complexity:

\\[ O(n + m\log m) \\]

Worst-case time complexity:

\\[ O(n\log n) \\]

Space complexity:

\\[ O(n) \\]

### **Identify the bottleneck**

The expensive operation is sorting all distinct numbers.

But think about what the question actually asks.

We don't need every number in sorted order.

We only need the **top k most frequent numbers**.

For example, if there are 10,000 distinct numbers and `k = 2`, sorting all 10,000 numbers just to retrieve two of them is unnecessary.

Can we maintain only the best `k` candidates?

Yes. We can use a PriorityQueue.

## **6. Derive the optimized approach — Min Heap**

### **First, understand what a Heap is**

A Heap is a special data structure that allows us to efficiently access the highest-priority element.

Java provides the `PriorityQueue` class to implement a heap.

By default:

```java
PriorityQueue<Integer> pq = new PriorityQueue<>();
```

Java creates a **Min Heap**.

This means the smallest element has the highest priority and is available at the top.

For example:

```java
PriorityQueue<Integer> pq = new PriorityQueue<>();

pq.add(5);
pq.add(2);
pq.add(8);
pq.add(1);
```

The smallest element is available using:

```java
pq.peek(); // 1
```

And:

```java
pq.poll(); // removes and returns 1
```

Remember:

| Method   | Meaning                                  |
| -------- | ---------------------------------------- |
| `add()`  | Insert an element                        |
| `peek()` | View the top element without removing it |
| `poll()` | Remove and return the top element        |
| `size()` | Get the number of elements               |

### **But why a Min Heap for the Top K frequent elements?**

This is the most important part of LC 347.

We want the `k` largest frequencies.

A Min Heap allows us to keep the **smallest frequency among our selected candidates at the top**.

Whenever the heap contains more than `k` elements, we remove the element at the top.

That removes the least frequent candidate.

Eventually, only the `k` most frequent elements remain.

### **Understand using an example**

```plaintext
nums = [1, 1, 1, 2, 2, 3]
k = 2
```

Frequency map:

```plaintext
1 → 3
2 → 2
3 → 1
```

We create a PriorityQueue that compares numbers using their frequencies.

```java
PriorityQueue<Integer> pq =
    new PriorityQueue<>((a, b) ->
        Integer.compare(count.get(a), count.get(b))
    );
```

Let's understand this comparator.

- `a` and `b` are two numbers stored in the heap.
- `count.get(a)` gives the frequency of `a`.
- `count.get(b)` gives the frequency of `b`.
- We compare their frequencies in ascending order.

Therefore, the number with the smallest frequency has the highest priority in this Min Heap.

**Important:** The heap stores the actual numbers, not their frequencies. The comparator uses the HashMap to decide their priority.

### **Heap operations, step by step**

Our frequency map:

```plaintext
1 → 3
2 → 2
3 → 1
```

Our heap starts empty:

```plaintext
pq = []
```

**Iteration 1: Insert 1**

Frequency of 1 = 3.

```plaintext
pq = [1]
```

Heap size = 1.

Since `1 <= k`, don't remove anything.

**Iteration 2: Insert 2**

Frequency of 2 = 2.

```plaintext
pq = [2, 1]
```

The smallest frequency is 2, so `2` is at the top.

Heap size = 2.

Since `2 <= k`, don't remove anything.

**Iteration 3: Insert 3**

Frequency of 3 = 1.

```plaintext
pq = [3, 1, 2]
```

The smallest frequency is 1, so `3` is at the top.

Heap size = 3.

But `k = 2`.

Our heap has more than two elements, so we remove the top element:

```java
pq.poll();
```

This removes `3`, because it has the lowest frequency.

Now:

```plaintext
pq = [2, 1]
```

We have retained the two most frequent elements.

Final heap:

```plaintext
1 → 3
2 → 2
```

Answer:

```plaintext
[1, 2]
```

### **The key logic**

For every distinct number:

1. Insert it into the Min Heap.
2. If heap size exceeds `k`, remove the top element.
3. Continue until every distinct number has been processed.

At the end, the heap contains the `k` most frequent elements.

## **7. Dry-run the optimized approach**

Input:

```plaintext
nums = [1, 1, 1, 2, 2, 3]
k = 2
```

### **Phase 1 — Build the frequency map**

After traversing the array:

```plaintext
1 → 3
2 → 2
3 → 1
```

### **Phase 2 — Process distinct numbers using Min Heap**

| Iteration | Number | Frequency | Heap after insertion | Action   |
| --------- | ------ | --------- | -------------------- | -------- |
| 1         | 1      | 3         | `[1]`                | Keep     |
| 2         | 2      | 2         | `[2, 1]`             | Keep     |
| 3         | 3      | 1         | `[3, 1, 2]`          | Remove 3 |

After removing `3`:

```plaintext
pq = [2, 1]
```

Remember, the internal order of a PriorityQueue is not necessarily fully sorted. What matters is that the smallest-frequency element is at the top.

### **Phase 3 — Extract the answer**

We can remove the remaining elements:

```java
while (!pq.isEmpty()) {
    result[index++] = pq.poll();
}
```

The answer could be:

```plaintext
[2, 1]
```

Or, depending on extraction order and heap structure, the two elements can be returned in another order.

Both are valid because the problem allows any output order.

### **Another example: What if k = 1?**

```plaintext
nums = [5, 5, 5, 2, 2, 3]
k = 1
```

Frequency map:

```plaintext
5 → 3
2 → 2
3 → 1
```

Heap processing:

| Number inserted | Heap     | Action   |
| --------------- | -------- | -------- |
| 5               | `[5]`    | Keep     |
| 2               | `[2, 5]` | Remove 2 |
| 3               | `[3, 5]` | Remove 3 |

Final heap:

```plaintext
[5]
```

Answer:

```plaintext
[5]
```

### **Edge cases**

| Input           | k | Expected         |
| --------------- | - | ---------------- |
| `[1]`           | 1 | `[1]`            |
| `[1,1,2,2,3]`   | 2 | `[1,2]`          |
| `[4,4,4,5,5,6]` | 1 | `[4]`            |
| `[1,2,3,4]`     | 2 | Any two elements |
| `[1,1,1,2,2,3]` | 3 | `[1,2,3]`        |

When frequencies are tied, either ordering of the tied elements is acceptable.

## **8. Write the optimized Java code**

### **Complete Java solution — HashMap + Min Heap**

```java
import java.util.HashMap;
import java.util.Map;
import java.util.PriorityQueue;

class Solution {

    public int[] topKFrequent(int[] nums, int k) {

        // Step 1: Create a HashMap.
        // Key = number from the array.
        // Value = frequency of that number.
        Map<Integer, Integer> count = new HashMap<>();

        // Step 2: Traverse the array and calculate frequencies.
        for (int num : nums) {

            // Get the existing frequency or 0 if the number is new.
            // Increase its frequency by 1 and update the HashMap.
            count.put(num, count.getOrDefault(num, 0) + 1);
        }

        // Step 3: Create a Min Heap using PriorityQueue.
        // The heap stores actual numbers, not their frequencies.
        // The comparator uses the HashMap to compare their frequencies.
        PriorityQueue<Integer> pq = new PriorityQueue<>(
            (a, b) -> Integer.compare(count.get(a), count.get(b))
        );

        // Step 4: Traverse all distinct numbers in the HashMap.
        for (int num : count.keySet()) {

            // Insert the current number into the Min Heap.
            pq.add(num);

            // Step 5: If heap size exceeds k,
            // remove the number with the smallest frequency.
            if (pq.size() > k) {
                pq.poll();
            }
        }

        // Step 6: Create an array to store the final k elements.
        int[] result = new int[k];

        // Step 7: Extract all remaining elements from the heap.
        // These are the k most frequent elements.
        for (int i = 0; i < k; i++) {

            // Remove the top element and store it in the result.
            result[i] = pq.poll();
        }

        // Step 8: Return the answer.
        return result;
    }
}
```

### **Understand the most important Java code**

Let's revisit the comparator:

```java
(a, b) -> Integer.compare(count.get(a), count.get(b))
```

Suppose:

```plaintext
count = {
    1 → 3,
    2 → 2,
    3 → 1
}
```

When Java compares `1` and `2`:

```java
Integer.compare(count.get(1), count.get(2))
```

Becomes:

```java
Integer.compare(3, 2)
```

It returns a positive value.

Therefore, `2` has higher priority in this Min Heap because its frequency is smaller.

**Who calls the comparator?**

You don't manually call it.

Java's `PriorityQueue` automatically invokes the comparator when it needs to maintain the heap during operations such as:

- `add()`
- `offer()`
- `poll()`

The comparator tells Java how to arrange the elements.

### **Complexity analysis**

Let:

- `n` = total number of elements.
- `m` = number of distinct elements.
- `k` = number of elements requested.

| Operation                        | Time complexity |
| -------------------------------- | --------------- |
| Build HashMap                    | O(n) average    |
| Traverse distinct elements       | O(m)            |
| Heap insertion                   | O(log k)        |
| Heap removal when size exceeds k | O(log k)        |
| Extract k elements               | O(k log k)      |

Overall:

\\[ \boxed{O(n + m\log k)} \\]

Since `m <= n`, we can also express the worst-case bound as:

\\[ O(n\log k) \\]

**Space complexity:**

\\[ \boxed{O(m+k)} \\]

The HashMap stores `m` distinct elements, and the heap stores at most `k` elements. The result array also uses O(k) space.

## **Bonus: Another approach — Bucket Sort**

There is another interesting way to solve LC 347.

The maximum possible frequency of an element is `n`.

So we can create buckets indexed by frequency.

For example:

```plaintext
nums = [1,1,1,2,2,3]
```

Frequencies:

```plaintext
1 → 3
2 → 2
3 → 1
```

Buckets:

```plaintext
Index 0 → []
Index 1 → [3]
Index 2 → [2]
Index 3 → [1]
Index 4 → []
Index 5 → []
Index 6 → []
```

Now traverse the buckets from highest frequency to lowest frequency.

```plaintext
Frequency 3 → [1]
Frequency 2 → [2]
```

Collect elements until we have `k` elements.

Result:

```plaintext
[1, 2]
```

Bucket Sort can achieve:

- Time: O(n)
- Space: O(n)

This is useful to know, but master the HashMap + Min Heap approach first.

## **Final comparison**

| Approach           | Time complexity | Space complexity |
| ------------------ | --------------- | ---------------- |
| HashMap + Sorting  | O(n + m log m)  | O(n)             |
| HashMap + Min Heap | O(n + m log k)  | O(m + k)         |
| Bucket Sort        | O(n)            | O(n)             |

**My recommendation:** Keep HashMap + Min Heap as your primary interview solution. It teaches a reusable pattern for Top K problems.

## **Revision card — Test your understanding**

**Quick knowledge check**

0/6 answered

**1. What does the HashMap store in this problem?**

Number → frequency

Frequency → number

Index → number

**2. What does the PriorityQueue actually store?**

Only frequencies

The original distinct numbers

The entire input array

**3. Why do we use a Min Heap for Top K frequent elements?**

To remove the most frequent element

To keep the least frequent selected element at the top

To sort the original array

**4. When do we remove an element from the heap?**

Whenever we insert a number

When pq.size() > k

When pq.size() == k

**5. What does pq.poll() do?**

Returns the top without removing it

Removes and returns the top

Returns the heap size

**6. What is the average time complexity of HashMap + Min Heap?**

O(n²)

O(n + m log k)

O(n log n) in every case

Check answers

**One key takeaway:** HashMap answers *how many times does each number occur?* PriorityQueue answers *which k numbers have the highest frequencies?*

These two data structures work together to solve Top K Frequent Elements efficiently.
