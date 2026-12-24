# **LeetCode 387 — First Unique Character in a String**

Easy

Strings

Hashing

**Core pattern:** Frequency Counting + String Traversal

This problem is a natural continuation of Valid Anagram (LC 242) and Group Anagrams (LC 49). We will count character frequencies, but this time we need to find the **first character that appears exactly once**.

## **1. Understand the problem**

**Problem statement:**

Given a string `s`, find the first non-repeating character in it and return its index.

If it does not exist, return `-1`.

**Example 1:**

```plaintext
Input: s = "leetcode"

Output: 0
```

Explanation:

- `l` appears once.
- `e` appears multiple times.
- `t` appears once.
- The first non-repeating character is `l`, at index 0.

**Example 2:**

```plaintext
Input: s = "loveleetcode"

Output: 2
```

Explanation:

- `l` appears more than once.
- `o` appears more than once.
- `v` appears once.
- The first unique character is `v`, at index 2.

**Example 3:**

```plaintext
Input: s = "aabb"

Output: -1
```

Every character appears more than once.

**Important observations:**

1. We need the index, not the character itself.
2. A unique character appears exactly once.
3. We need the first unique character from left to right.
4. A character appearing once doesn't automatically make it the answer; we must check the order.

**Question to ask ourselves:**

How can we identify which characters occur exactly once and then find the first one from left to right?

## **2. Solve a small example manually**

Consider:

```plaintext
s = "swiss"
```

Let's count every character.

| Index | Character | Frequency |
| ----- | --------- | --------- |
| 0     | s         | 3         |
| 1     | w         | 1         |
| 2     | i         | 1         |
| 3     | s         | 3         |
| 4     | s         | 3         |

Characters with frequency 1:

- `w` at index 1
- `i` at index 2

Both are unique, but we need the first one.

Therefore:

```plaintext
Output: 1
```

**Important insight:** Frequency tells us whether a character is unique. The original string's order tells us which unique character comes first.

## **3. Derive the brute-force approach**

### **Idea: Count the frequency of each character by repeatedly traversing the string**

We can select each character and count how many times it appears in the entire string.

If its frequency is exactly 1, return its index.

### **Plain-English algorithm**

For every character at index `i`:

1. Store the current character.
2. Initialize a counter to zero.
3. Traverse the entire string.
4. Whenever the current character matches the character at another position, increment the counter.
5. If the counter is exactly 1, return index `i`.
6. If no unique character is found, return `-1`.

### **Java code — brute force**

```java
class Solution {

    public int firstUniqChar(String s) {

        // Step 1: Traverse every character in the string.
        for (int i = 0; i < s.length(); i++) {

            // Store the current character.
            char current = s.charAt(i);

            // Initially, assume the character has not appeared.
            int count = 0;

            // Step 2: Traverse the entire string again.
            for (int j = 0; j < s.length(); j++) {

                // Check whether the current character
                // matches the character at index j.
                if (current == s.charAt(j)) {

                    // Increase the frequency when a match is found.
                    count++;
                }
            }

            // Step 3: If the character appears exactly once,
            // it is the first unique character encountered.
            if (count == 1) {

                // Return its original index.
                return i;
            }
        }

        // Step 4: If no unique character exists, return -1.
        return -1;
    }
}
```

## **4. Dry-run the brute-force approach**

Input:

```plaintext
s = "loveleetcode"
```

Let's examine the first few iterations.

### **First iteration:&#x20;**`i = 0`

```plaintext
current = 'l'
```

Traverse the complete string and count occurrences.

`l` appears twice.

```plaintext
count = 2
```

Since count is not 1, continue.

### **Second iteration:&#x20;**`i = 1`

```plaintext
current = 'o'
```

`o` appears twice.

```plaintext
count = 2
```

Continue.

### **Third iteration:&#x20;**`i = 2`

```plaintext
current = 'v'
```

`v` appears once.

```plaintext
count = 1
```

We found the first unique character.

Return:

```plaintext
2
```

### **Dry-run summary**

| Index | Character | Frequency | Unique? | Action   |
| ----- | --------- | --------- | ------- | -------- |
| 0     | l         | 2         | No      | Continue |
| 1     | o         | 2         | No      | Continue |
| 2     | v         | 1         | Yes     | Return 2 |

Notice that we stop immediately after finding the first unique character.

## **5. Analyze complexity and find the bottleneck**

Let `n` represent the length of the string.

- Outer loop: O(n)
- Inner loop: O(n)

Therefore:

\\[ O(n^2) \\]

**Space complexity:**

\\[ O(1) \\]

We only use a few variables.

### **Identify the bottleneck**

For every character, we traverse the entire string again to calculate its frequency.

For example, if the string has 10,000 characters, we could perform approximately 100 million character comparisons.

But we already know a better way to count frequencies.

Remember LC 242?

We used a frequency data structure to count characters in one traversal.

We can use the same idea here.

## **6. Derive the optimized approach — HashMap**

### **Idea: Count frequencies first, then find the first unique character**

We can solve this problem using two traversals.

**First traversal:** Build a frequency map.

**Second traversal:** Go through the original string from left to right and find the first character whose frequency is exactly 1.

### **Understand the HashMap**

We can create:

```java
Map<Character, Integer> map = new HashMap<>();
```

Here:

- Key = character.
- Value = frequency of that character.

Consider:

```plaintext
s = "loveleetcode"
```

After counting all characters:

```plaintext
l → 2
o → 2
v → 1
e → 4
t → 1
c → 1
d → 1
```

Now we have the information needed to identify unique characters.

### **Why do we need two traversals?**

This is an important concept.

Suppose we try to return a character as soon as we see it for the first time.

Consider:

```plaintext
s = "aabb"
```

When we first encounter `a`, it appears only once *so far*.

But later, another `a` appears.

So we cannot determine whether a character is unique until we have counted the entire string.

That's why:

1. First pass: Count all frequencies.
2. Second pass: Find the first character with frequency 1.

### **Step-by-step example**

Input:

```plaintext
s = "leetcode"
```

**Phase 1 — Build the frequency map**

| Index | Character | Operation | Map                              |
| ----- | --------- | --------- | -------------------------------- |
| 0     | l         | l → 1     | `{l=1}`                          |
| 1     | e         | e → 1     | `{l=1, e=1}`                     |
| 2     | e         | e → 2     | `{l=1, e=2}`                     |
| 3     | t         | t → 1     | `{l=1, e=2, t=1}`                |
| 4     | c         | c → 1     | `{l=1, e=2, t=1, c=1}`           |
| 5     | o         | o → 1     | `{l=1, e=2, t=1, c=1, o=1}`      |
| 6     | d         | d → 1     | `{l=1, e=2, t=1, c=1, o=1, d=1}` |
| 7     | e         | e → 3     | `{l=1, e=3, t=1, c=1, o=1, d=1}` |

**Phase 2 — Find the first unique character**

Now traverse the original string again.

| Index | Character | Frequency from map | Action   |
| ----- | --------- | ------------------ | -------- |
| 0     | l         | 1                  | Return 0 |

We immediately find our answer.

### **Java code — HashMap approach**

```java
import java.util.HashMap;
import java.util.Map;

class Solution {

    public int firstUniqChar(String s) {

        // Step 1: Create a HashMap.
        // Character is the key.
        // Integer is the frequency.
        Map<Character, Integer> map = new HashMap<>();

        // Step 2: Traverse the string and count character frequencies.
        for (int i = 0; i < s.length(); i++) {

            // Get the current character.
            char ch = s.charAt(i);

            // Get its existing frequency, or 0 if it is new.
            // Increase the frequency by 1.
            map.put(ch, map.getOrDefault(ch, 0) + 1);
        }

        // Step 3: Traverse the original string again.
        // This preserves the original left-to-right order.
        for (int i = 0; i < s.length(); i++) {

            // Get the current character.
            char ch = s.charAt(i);

            // Check whether its total frequency is exactly 1.
            if (map.get(ch) == 1) {

                // Return the index of the first unique character.
                return i;
            }
        }

        // Step 4: No unique character was found.
        return -1;
    }
}
```

## **7. Dry-run the optimized approach**

Input:

```plaintext
s = "aabb"
```

### **Phase 1 — Count frequencies**

| Index | Character | Frequency after processing |
| ----- | --------- | -------------------------- |
| 0     | a         | 1                          |
| 1     | a         | 2                          |
| 2     | b         | 1                          |
| 3     | b         | 2                          |

Final HashMap:

```plaintext
a → 2
b → 2
```

### **Phase 2 — Find the first unique character**

| Index | Character | Frequency | Action   |
| ----- | --------- | --------- | -------- |
| 0     | a         | 2         | Continue |
| 1     | a         | 2         | Continue |
| 2     | b         | 2         | Continue |
| 3     | b         | 2         | Continue |

No character has frequency 1.

Return:

```plaintext
-1
```

### **Edge cases**

| Input            | Expected output | Reason                            |
| ---------------- | --------------- | --------------------------------- |
| `"leetcode"`     | 0               | `l` is unique                     |
| `"loveleetcode"` | 2               | `v` is the first unique character |
| `"aabb"`         | -1              | No unique characters              |
| `"z"`            | 0               | Only one character                |
| `"aabbc"`        | 4               | `c` is unique                     |
| `"dddccdbba"`    | 8               | `a` is unique                     |

## **8. Write the optimal Java code — Frequency Array**

We can optimize the HashMap approach further.

The problem guarantees that the string contains only lowercase English letters.

There are exactly 26 lowercase English letters.

Therefore, instead of a HashMap, we can use an integer array of size 26.

### **Understanding character-to-index conversion**

Consider:

```java
int index = ch - 'a';
```

Why does this work?

Characters have numeric values in Java.

For lowercase letters:

| Character | Index |
| --------- | ----- |
| a         | 0     |
| b         | 1     |
| c         | 2     |
| d         | 3     |
| ...       | ...   |
| z         | 25    |

For example:

```java
'b' - 'a' = 1
```

So we can use:

```java
frequency[1]++;
```

to increase the frequency of `b`.

### **Complete Java solution**

```java
class Solution {

    public int firstUniqChar(String s) {

        // Step 1: Create an integer array of size 26.
        // Each index represents one lowercase English letter.
        int[] frequency = new int[26];

        // Step 2: Traverse the string and count character frequencies.
        for (int i = 0; i < s.length(); i++) {

            // Get the current character.
            char ch = s.charAt(i);

            // Convert the character into an index from 0 to 25.
            int index = ch - 'a';

            // Increase the frequency of that character.
            frequency[index]++;
        }

        // Step 3: Traverse the original string from left to right.
        for (int i = 0; i < s.length(); i++) {

            // Convert the current character into its array index.
            int index = s.charAt(i) - 'a';

            // Check whether this character appears exactly once.
            if (frequency[index] == 1) {

                // Return the index of the first unique character.
                return i;
            }
        }

        // Step 4: Return -1 if no unique character exists.
        return -1;
    }
}
```

### **Complexity comparison**

| Approach        | Time complexity | Auxiliary space                     |
| --------------- | --------------- | ----------------------------------- |
| Brute force     | O(n²)           | O(1)                                |
| HashMap         | O(n) average    | O(1) for bounded lowercase alphabet |
| Frequency array | O(n)            | O(1)                                |

The frequency array always has 26 elements, regardless of string length.

Recommended solution

For this problem, use the frequency array approach. It is simple, fast, and uses constant extra space.

## **Final revision card**

Remember these concepts:

1. Why can't we return a character immediately when we first encounter it?
2. Why do we need two traversals?
3. What does the HashMap store?
4. Why do we traverse the original string in the second pass instead of traversing the HashMap?
5. Why do we check `frequency == 1` instead of `frequency <= 1`?
6. How does `ch - 'a'` convert a character into an array index?
7. Why is the frequency array O(1) space?
8. What should we return if every character repeats?

**Connection between your recent problems:**

| Problem                          | Frequency-counting application             |
| -------------------------------- | ------------------------------------------ |
| LC 242 — Valid Anagram           | Compare character frequencies              |
| LC 49 — Group Anagrams           | Use frequency patterns as grouping keys    |
| LC 387 — First Unique Character  | Find the first character with frequency 1  |
| LC 347 — Top K Frequent Elements | Find elements with the highest frequencies |

The common foundation is **frequency counting**. The problem changes, but the underlying technique is reusable.
