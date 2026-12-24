# **LeetCode 14 — Longest Common Prefix**



Easy

Strings + Prefix



This problem introduces an important string concept: **finding the common starting portion of multiple strings**.

Unlike LC 125 and LC 151, we don't need two pointers moving from opposite ends. We'll compare characters across multiple strings.

Let's solve it using our usual 8-step approach.

## **Step 1: Understand the problem**

You are given an array of strings `strs`.

Your task is to find the longest string that appears at the beginning of every string in the array.

Return an empty string `""` if there is no common prefix.

### **Example 1**

```plaintext
strs = ["flower", "flow", "flight"]
```

Let's compare their characters:

| Position | flower | flow | flight | Common? |
| -------- | ------ | ---- | ------ | ------- |
| 0        | f      | f    | f      | Yes     |
| 1        | l      | l    | l      | Yes     |
| 2        | o      | o    | i      | No      |

The common characters are:

```plaintext
fl
```

Output: "fl"

### **Example 2**

```plaintext
strs = ["dog", "racecar", "car"]
```

First characters:

```plaintext
d
r
c
```

They are different.

Therefore:

```plaintext
Output = ""
```

### **Example 3**

```plaintext
strs = ["interspecies", "interstellar", "interstate"]
```

Common prefix:

```plaintext
inters
```

Output:

```plaintext
"inters"
```

### **Important observations**

- A prefix must start from index `0`.
- We cannot skip characters.
- We need the longest prefix common to every string.
- If even one string doesn't share the prefix, it cannot be part of the answer.
- If the array is empty, return `""`.

## **Step 2: Solve a small example manually**

Consider:

```plaintext
strs = ["coding", "code", "coder"]
```

Let's compare character by character.

**Position 0:**

```plaintext
c c c
```

All match.

**Position 1:**

```plaintext
o o o
```

All match.

**Position 2:**

```plaintext
d d d
```

All match.

**Position 3:**

```plaintext
i e e
```

Mismatch!

So we stop.

The longest common prefix is:

```plaintext
cod
```

Answer:

```plaintext
"cod"
```

Notice that we stop at the first mismatch. We cannot continue searching for common characters after it because a prefix must be continuous from the beginning.

## **Step 3: Derive the brute-force approach**

The simplest approach is to compare every character of every string against the corresponding character of the first string.

Why choose the first string?

Because any common prefix must also be a prefix of the first string.

For example:

```plaintext
strs = ["flower", "flow", "flight"]
```

The common prefix cannot be longer than `"flower"`.

So we can use the first string as our reference.

### **Brute-force algorithm**

1. Take the first string as the reference.
2. Traverse its characters from left to right.
3. For each character position, compare that character with the same position in every other string.
4. If any string:
   - Has no character at that position, or
   - Has a different character,

   stop immediately.
5. Otherwise, add the matching character to the answer.
6. Return the answer.

### **Java concepts we need**

**1.&#x20;**`strs.length`

Returns the number of strings in the array.

```java
String[] strs = {"flower", "flow", "flight"};

System.out.println(strs.length); // 3
```

**2.&#x20;**`strs[i].length()`

Returns the length of an individual string.

```java
System.out.println(strs[0].length()); // 6
```

**3.&#x20;**`charAt(j)`

Returns the character at index `j`.

```java
String word = "flower";

System.out.println(word.charAt(0)); // f
System.out.println(word.charAt(1)); // l
```

### **Brute-force Java code**

```java
class Solution {
    public String longestCommonPrefix(String[] strs) {

        // If the array is empty, no common prefix exists.
        if (strs == null || strs.length == 0) {
            return "";
        }

        // StringBuilder stores the common prefix.
        StringBuilder prefix = new StringBuilder();

        // Use the first string as our reference string.
        String first = strs[0];

        // Traverse each character of the first string.
        for (int i = 0; i < first.length(); i++) {

            // Get the current character from the first string.
            char current = first.charAt(i);

            // Compare this character with every other string.
            for (int j = 1; j < strs.length; j++) {

                // If another string is too short, stop.
                if (i >= strs[j].length()) {
                    return prefix.toString();
                }

                // If the corresponding character doesn't match, stop.
                if (strs[j].charAt(i) != current) {
                    return prefix.toString();
                }
            }

            // Every string matched at this position.
            // Add the character to our common prefix.
            prefix.append(current);
        }

        // Return the longest common prefix.
        return prefix.toString();
    }
}
```

## **Step 4: Dry-run the brute-force approach**

Input:

```plaintext
strs = ["flower", "flow", "flight"]
```

First:

```plaintext
first = "flower"
prefix = ""
```

We begin comparing characters.

| i | Reference character | flow | flight | Result    | Prefix |
| - | ------------------- | ---- | ------ | --------- | ------ |
| 0 | f                   | f    | f      | All match | f      |
| 1 | l                   | l    | l      | All match | fl     |
| 2 | o                   | o    | i      | Mismatch  | fl     |

At `i = 2`, we find:

```java
strs[2].charAt(2) != first.charAt(2)
```

Because:

```plaintext
i != o
```

We immediately return:

```plaintext
"fl"
```

### **Let's dry-run a different case**

```plaintext
strs = ["interview", "internet", "internal"]
```

| Position | String 1 | String 2 | String 3 | Prefix   |
| -------- | -------- | -------- | -------- | -------- |
| 0        | i        | i        | i        | i        |
| 1        | n        | n        | n        | in       |
| 2        | t        | t        | t        | int      |
| 3        | e        | e        | e        | inte     |
| 4        | r        | r        | r        | inter    |
| 5        | v        | n        | n        | Mismatch |

Final answer:

```plaintext
"inter"
```

## **Step 5: Analyze complexity and identify the bottleneck**

Let:

- `n` = number of strings.
- `m` = length of the shortest string.

In the worst case, every character of the shortest string matches across all strings.

For every position, we compare up to `n` strings.

Therefore:

\\[ O(n \times m) \\]

**Space complexity:** O(m) for the output prefix in the worst case. The comparison algorithm itself uses O(1) auxiliary space, excluding the returned string.

### **Is there a bottleneck?**

The approach is already efficient.

However, there is another way to think about this problem.

Instead of comparing characters vertically across all strings, we can:

1. Sort all strings alphabetically.
2. Compare only the first and last strings.
3. Find their common prefix.

Why does this work?

Because after sorting, the two lexicographically extreme strings determine the common prefix shared by the entire collection.

Let's understand this alternative.

## **Step 6: Derive the optimized approach — Sorting + Two Strings**

Consider:

```plaintext
strs = ["flower", "flow", "flight"]
```

Sort the strings alphabetically:

```plaintext
["flight", "flow", "flower"]
```

Now look at:

```plaintext
First string = "flight"
Last string  = "flower"
```

Compare them:

| Position | flight | flower | Match? |
| -------- | ------ | ------ | ------ |
| 0        | f      | f      | Yes    |
| 1        | l      | l      | Yes    |
| 2        | i      | o      | No     |

Common prefix:

```plaintext
fl
```

That's our answer!

### **Why do we only need the first and last strings?**

Imagine sorting all strings alphabetically.

If a prefix is shared by every string, it must also be shared by the first and last strings.

Conversely, if the first and last strings share a prefix, all strings between them in sorted order must share that prefix too.

Therefore, we only need to compare those two strings.

### **Understanding Java sorting**

We can use:

```java
Arrays.sort(strs);
```

This sorts the strings in lexicographical (dictionary-like) order.

Example:

```java
String[] strs = {"flower", "flow", "flight"};

Arrays.sort(strs);
```

Result:

```plaintext
["flight", "flow", "flower"]
```

### **Optimized algorithm**

1. If the array is empty, return `""`.
2. Sort the array.
3. Take the first string.
4. Take the last string.
5. Compare characters from index `0` onwards.
6. Stop when characters differ or the shorter string ends.
7. Return the matching prefix.

### **Pseudocode**

```plaintext
If array is empty:
    return ""

Sort the array

first = strs[0]
last = strs[n-1]

i = 0

While i < length of first AND i < length of last:

    If first[i] != last[i]:
        break

    i++

Return first.substring(0, i)
```

## **Step 7: Dry-run the optimized approach**

Input:

```plaintext
strs = ["flower", "flow", "flight"]
```

**Step 1 — Sort**

```plaintext
["flight", "flow", "flower"]
```

**Step 2 — Select the extreme strings**

```plaintext
first = "flight"
last  = "flower"
```

**Step 3 — Compare characters**

| i | first.charAt(i) | last.charAt(i) | Action   |
| - | --------------- | -------------- | -------- |
| 0 | f               | f              | Continue |
| 1 | l               | l              | Continue |
| 2 | i               | o              | Stop     |

Now:

```plaintext
i = 2
```

**Step 4 — Extract the prefix**

```java
first.substring(0, 2);
```

Output:

```plaintext
"fl"
```

### **Edge cases**

| Input                        | Output    | Reason                        |
| ---------------------------- | --------- | ----------------------------- |
| `["flower","flow","flight"]` | `"fl"`    | Common prefix                 |
| `["dog","racecar","car"]`    | `""`      | First characters differ       |
| `["apple","apple","apple"]`  | `"apple"` | All strings identical         |
| `["a","ab","abc"]`           | `"a"`     | Shortest string is the prefix |
| `["abc"]`                    | `"abc"`   | Only one string               |
| `["","abc"]`                 | `""`      | One string is empty           |

## **Step 8: Write the optimized Java code**

### **Complete solution — Sorting approach**

```java
import java.util.Arrays;

class Solution {
    public String longestCommonPrefix(String[] strs) {

        // If the array is empty, return an empty string.
        if (strs == null || strs.length == 0) {
            return "";
        }

        // Sort all strings in lexicographical order.
        Arrays.sort(strs);

        // Get the first string after sorting.
        String first = strs[0];

        // Get the last string after sorting.
        String last = strs[strs.length - 1];

        // Store the length of the shorter of these two strings.
        int minLength = Math.min(first.length(), last.length());

        // Traverse both strings from the beginning.
        int i = 0;

        // Continue while we haven't reached the shorter string's end.
        while (i < minLength) {

            // Stop if the characters at the current position differ.
            if (first.charAt(i) != last.charAt(i)) {
                break;
            }

            // Move to the next character.
            i++;
        }

        // Return the common prefix from index 0 up to i (exclusive).
        return first.substring(0, i);
    }
}
```

### **Complexity comparison**

Let `n` be the number of strings and `m` be their maximum length.

| Approach                          | Time complexity | Auxiliary space                   |
| --------------------------------- | --------------- | --------------------------------- |
| Character-by-character comparison | O(n × m)        | O(1), excluding output            |
| Sorting + comparing extremes      | O(n log n × m)  | Depends on sorting implementation |

**Which approach should you use in an interview?**

I recommend the first approach: character-by-character comparison.

Why?

- It directly solves the problem.
- It avoids sorting the entire array.
- Its worst-case time complexity is O(n × m).
- It is easy to explain and implement.

The sorting approach is a useful alternative, but it isn't asymptotically faster.

## **Important Java concepts from this problem**

| Java concept       | Purpose                                |
| ------------------ | -------------------------------------- |
| `strs.length`      | Number of strings in an array          |
| `strs[i].length()` | Length of an individual string         |
| `charAt(i)`        | Access a character at an index         |
| `StringBuilder`    | Build the common prefix                |
| `Arrays.sort()`    | Sort strings lexicographically         |
| `Math.min()`       | Find the smaller of two lengths        |
| `substring(0, i)`  | Extract characters from index 0 to i-1 |

## **Revision card — Test your understanding**

**8-question knowledge check**

0/8 answered

**1. What is a prefix?**

Any sequence of characters anywhere in a string

A sequence of characters starting at index 0

A sequence ending at the last index

**2. Why can we use the first string as our reference?**

It is always the shortest

The common prefix cannot be longer than any individual string

It is always alphabetically first

**3. When should the character comparison stop?**

When the first mismatch occurs or a string ends

Only after comparing every character

When the first string ends, regardless of other strings

**4. What does charAt(i) return?**

A substring

A character at index i

The length of the string

**5. What does Arrays.sort(strs) do?**

Sorts strings lexicographically

Sorts strings by length

Reverses the array

**6. Why does comparing the first and last sorted strings work?**

They are always the shortest and longest

They determine the common prefix shared by all strings between them

Sorting removes duplicate strings

**7. What is the time complexity of the direct comparison approach?**

O(n × m)

O(n²)

O(m log m)

**8. What should the answer be for ["", "abc"]?**

abc

a

An empty string

Check answersReset

## **Where this problem fits in your DSA preparation**

You've now covered several useful string patterns:

| Problem                       | Pattern                           |
| ----------------------------- | --------------------------------- |
| LC 125 — Valid Palindrome     | Two pointers, character filtering |
| LC 151 — Reverse Words        | Reverse traversal, StringBuilder  |
| LC 14 — Longest Common Prefix | Character-by-character comparison |

**Next recommended problem: LC 28 — Find the Index of the First Occurrence in a String.**

It will help you understand string matching, character comparisons, and substring searching.
