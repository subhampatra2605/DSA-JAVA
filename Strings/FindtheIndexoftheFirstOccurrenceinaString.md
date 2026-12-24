# **LeetCode 28 — Find the Index of the First Occurrence in a String**



Easy

Strings · Two Pointers · String Matching



**Problem:** Given two strings `haystack` and `needle`, return the index of the first occurrence of `needle` in `haystack`. If `needle` is not part of `haystack`, return `-1`.

Think of it this way:

- `haystack` = the bigger/main string where we search.
- `needle` = the smaller string we want to find.

### **Examples**

```plaintext
Input: haystack = "sadbutsad"
       needle   = "sad"

Output: 0
```

`"sad"` occurs at indices `0` and `6`. We return the first occurrence, `0`.

```plaintext
Input: haystack = "leetcode"
       needle   = "leeto"

Output: -1
```

`"leeto"` does not occur in `"leetcode"`.

```plaintext
Input: haystack = "abc"
       needle   = ""

Output: 0
```

An empty `needle` is considered to occur at index `0`.

## **1. Understand the problem**

Suppose:

```plaintext
haystack = "hello"
needle   = "ll"
```

Our task is to find where `"ll"` starts inside `"hello"`.

Index positions:

```plaintext
h  e  l  l  o
0  1  2  3  4
```

The first occurrence of `"ll"` starts at index `2`.

Therefore, return `2`.

Important details:

1. We need the first occurrence, not every occurrence.
2. Characters must match consecutively.
3. The order of characters must be exactly the same.
4. Return `-1` if no match exists.
5. If `needle` is empty, return `0`.

## **2. Solve a small example manually**

Consider:

```plaintext
haystack = "sadbutsad"
needle   = "sad"
```

We start checking at index `0`.

```plaintext
haystack: s a d b u t s a d
needle:   s a d
          ✓ ✓ ✓
```

All three characters match.

We return:

```plaintext
0
```

Now consider:

```plaintext
haystack = "hello"
needle   = "ll"
```

Let's check possible starting positions:

| Starting index | Characters being checked | Match? |
| -------------- | ------------------------ | ------ |
| 0              | `"he"`                   | No     |
| 1              | `"el"`                   | No     |
| 2              | `"ll"`                   | Yes    |
| 3              | `"lo"`                   | No     |

The first matching position is `2`.

## **3. Derive the brute-force approach**

The simplest approach is to try every possible starting position in `haystack`.

At each starting position, compare the characters of `needle` with the corresponding characters of `haystack`.

We need two loops:

- Outer loop: chooses where the match might begin.
- Inner loop: compares the characters one by one.

Suppose:

```plaintext
haystack = "hello"
needle   = "ll"
```

At starting index `0`:

```plaintext
haystack: h e l l o
needle:   l l
          ✗
```

No match. Move to index `1`.

At starting index `1`:

```plaintext
haystack: h e l l o
needle:     l l
            ✗
```

No match. Move to index `2`.

At starting index `2`:

```plaintext
haystack: h e l l o
needle:       l l
              ✓ ✓
```

Both characters match. Return `2`.

### **How many starting positions should we check?**

Let:

- `n` = length of `haystack`.
- `m` = length of `needle`.

The last valid starting position is:

\\[ n-m \\]

Why?

Because we need at least `m` characters available from the starting position.

For example:

```plaintext
haystack = "hello"  // length 5
needle   = "ll"     // length 2
```

Valid starting positions:

```plaintext
0, 1, 2, 3
```

Index `4` cannot be a valid starting position because only one character remains.

Therefore:

```java
for (int i = 0; i <= n - m; i++)
```

## **4. Dry-run the brute-force approach**

Input:

```plaintext
haystack = "mississippi"
needle   = "iss"
```

We try each possible starting index.

| Starting index `i` | Comparison         | Result   |
| ------------------ | ------------------ | -------- |
| 0                  | `"mis"` vs `"iss"` | Mismatch |
| 1                  | `"iss"` vs `"iss"` | Match    |

We immediately return:

```plaintext
1
```

Another example:

```plaintext
haystack = "aaaaa"
needle   = "bba"
```

Every possible starting position fails.

We return:

```plaintext
-1
```

### **Brute-force Java code**

```java
class Solution {
    public int strStr(String haystack, String needle) {

        // Get the length of the main string.
        int n = haystack.length();

        // Get the length of the string we want to find.
        int m = needle.length();

        // An empty needle is considered to occur at index 0.
        if (m == 0) {
            return 0;
        }

        // No possible match exists if needle is longer.
        if (m > n) {
            return -1;
        }

        // Try every possible starting position.
        for (int i = 0; i <= n - m; i++) {

            // Assume all characters match initially.
            boolean match = true;

            // Compare needle with haystack starting at index i.
            for (int j = 0; j < m; j++) {

                // Compare corresponding characters.
                if (haystack.charAt(i + j) != needle.charAt(j)) {

                    // A mismatch means this starting position fails.
                    match = false;

                    // No need to check the remaining characters.
                    break;
                }
            }

            // If every character matched, return the starting index.
            if (match) {
                return i;
            }
        }

        // No occurrence was found.
        return -1;
    }
}
```

## **5. Analyze brute-force complexity**

Let:

- `n` = length of `haystack`.
- `m` = length of `needle`.

There are at most:

\\[ n-m+1 \\]

possible starting positions.

For each position, we may compare up to `m` characters.

Therefore:

\\[ O((n-m+1)\times m) \\]

Simplified worst-case time complexity:

\\[ \boxed{O(nm)} \\]

| Complexity      | Cost        |
| --------------- | ----------- |
| Time            | \\(O(nm)\\) |
| Auxiliary space | \\(O(1)\\)  |

### **Where is the bottleneck?**

Consider:

```plaintext
haystack = "aaaaaaaaaaaaaaaaab"
needle   = "aaaab"
```

At many starting positions, the first four characters match, but the final character fails.

We repeatedly compare characters that we have already compared in previous attempts.

Can we avoid this repeated work?

Yes. There is a more advanced string-matching algorithm called **KMP (Knuth-Morris-Pratt)**.

## **6. Derive the optimized approach — KMP Algorithm**

KMP avoids unnecessarily rechecking characters by remembering information about the pattern (`needle`) that we have already matched.

The key concept is the **LPS array**.

LPS means:

**Longest Proper Prefix which is also a Suffix.**

Let's understand that before writing code.

### **A. What is a prefix?**

A prefix is a substring that starts from the beginning.

For:

```plaintext
needle = "abab"
```

Prefixes include:

```plaintext
"a"
"ab"
"aba"
"abab"
```

### **B. What is a suffix?**

A suffix is a substring that ends at the last character.

Suffixes include:

```plaintext
"b"
"ab"
"bab"
"abab"
```

### **C. What is a proper prefix?**

A proper prefix cannot be the entire string itself.

For `"abab"`:

```plaintext
"a"
"ab"
"aba"
```

These are proper prefixes.

### **D. Find the LPS value**

Let's examine:

```plaintext
"abab"
```

Proper prefixes:

```plaintext
a
ab
aba
```

Proper suffixes:

```plaintext
b
ab
bab
```

The longest string common to both lists is:

```plaintext
"ab"
```

Its length is `2`.

Therefore:

```plaintext
LPS for "abab" = 2
```

The LPS array stores this value for every prefix ending at each position.

For:

```plaintext
needle = "abab"
```

Pattern characters

**a**

Index 0

**b**

Index 1

**a**

Index 2

**b**

Index 3

LPS values

# **0**

Index 0

# **0**

Index 1

# **1**

Index 2

# **2**

Index 3

Result: LPS = [0, 0, 1, 2]

Let's derive these values:

| Pattern portion | Longest matching proper prefix and suffix | LPS |
| --------------- | ----------------------------------------- | --- |
| `"a"`           | None                                      | 0   |
| `"ab"`          | None                                      | 0   |
| `"aba"`         | `"a"`                                     | 1   |
| `"abab"`        | `"ab"`                                    | 2   |

### **E. Why is LPS useful?**

Suppose we are matching:

```plaintext
haystack = "abababc"
needle   = "ababc"
```

We have already matched:

```plaintext
haystack: a b a b a b c
needle:   a b a b a
          ✓ ✓ ✓ ✓ ✓
```

Now the next comparison fails:

```plaintext
haystack character = 'b'
needle character   = 'c'
```

A brute-force approach may start again from the next position and repeat comparisons.

KMP uses the LPS value to figure out how much of the already matched pattern can still be useful.

For the pattern:

```plaintext
ababc
```

The prefix `"ababa"` has LPS value `3`.

So instead of resetting the pattern pointer to zero, we move it to index `3`.

```java
j = lps[j - 1];
```

This preserves the matching prefix/suffix information.

**Important:** We do not move the haystack pointer backward. That is the major efficiency advantage of KMP.

### **F. KMP has two phases**

1. Build the LPS array for `needle`.
2. Use the LPS array to search for `needle` inside `haystack`.

Let's understand each phase.

### **Phase 1: Build the LPS array**

We use two variables:

- `i`: the current position whose LPS value we are calculating.
- `len`: length of the current matching prefix/suffix.

Initially:

```java
int[] lps = new int[m];
int len = 0;
int i = 1;
```

Why does `i` start at `1`?

The first character cannot have a non-empty proper prefix and suffix, so:

```plaintext
lps[0] = 0
```

Now consider:

```plaintext
needle = "abab"
```

Start:

```plaintext
len = 0
i = 1
```

**Iteration 1:**

```plaintext
needle = a b a b
           ^
           i
```

Compare:

```java
needle.charAt(i) == needle.charAt(len)
```

That means:

```plaintext
needle[1] == needle[0]
'b' == 'a'
```

Mismatch.

Since `len == 0`, assign:

```java
lps[1] = 0;
i++;
```

**Iteration 2:**

```plaintext
needle = a b a b
             ^
             i
```

Compare:

```plaintext
needle[2] == needle[0]
'a' == 'a'
```

Match!

So:

```java
len++;
lps[i] = len;
i++;
```

Now:

```plaintext
len = 1
lps = [0, 0, 1, 0]
```

**Iteration 3:**

```plaintext
needle = a b a b
               ^
               i
```

Compare:

```plaintext
needle[3] == needle[1]
'b' == 'b'
```

Match.

So:

```plaintext
len = 2
lps = [0, 0, 1, 2]
```

We have finished building the LPS array.

### **What happens when there is a mismatch and len is not zero?**

This is the important part.

Suppose:

```plaintext
needle = "ababc"
```

We have matched a prefix of length `2`, but then encounter a mismatch.

Instead of resetting `len` to zero, we use:

```java
len = lps[len - 1];
```

This finds the next-longest prefix that is also a suffix of the matched portion.

We keep `i` at the same position and try again.

That way, we reuse previously discovered matching information.

### **Phase 2: Search using LPS**

Now we have the LPS array.

We use two pointers:

- `i`: current position in `haystack`.
- `j`: current position in `needle`.

Initially:

```java
int i = 0;
int j = 0;
```

Rules:

**When characters match:**

```java
i++;
j++;
```

We move both pointers forward.

**When characters mismatch and&#x20;**`j > 0`**:**

```java
j = lps[j - 1];
```

We shift the pattern pointer using the LPS information. `i` does not move.

**When characters mismatch and&#x20;**`j == 0`**:**

```java
i++;
```

There is no partial match to reuse, so move to the next haystack character.

**When&#x20;**`j == m`**:**

We have matched the entire needle.

Return:

```java
i - j
```

Why?

Because `i` has moved past the last matched character, and `j` equals the full pattern length. Their difference is the starting index.

## **7. Dry-run the optimized approach**

Let's use:

```plaintext
haystack = "abababc"
needle   = "ababc"
```

First, build the LPS array:

```plaintext
needle = a b a b c
LPS    = 0 0 1 2 0
```

Now search.

| Step | haystack[i] | needle[j] | Action                   |
| ---- | ----------- | --------- | ------------------------ |
| 1    | a           | a         | Match; i=1, j=1          |
| 2    | b           | b         | Match; i=2, j=2          |
| 3    | a           | a         | Match; i=3, j=3          |
| 4    | b           | b         | Match; i=4, j=4          |
| 5    | a           | c         | Mismatch; j = lps[3] = 2 |
| 6    | a           | a         | Match; i=5, j=3          |
| 7    | b           | b         | Match; i=6, j=4          |
| 8    | c           | c         | Match; i=7, j=5          |

Now:

```plaintext
j == needle.length()
```

Therefore:

```java
return i - j;
```

\\[ 7-5=2 \\]

Answer: 2

Check:

```plaintext
haystack = a b a b a b c
needle   =     a b a b c
```

The pattern starts at index `2`.

## **8. Optimized Java code — KMP**

```java
class Solution {

    // Builds the Longest Proper Prefix which is also a Suffix array.
    private int[] buildLPS(String needle) {

        // Get the pattern length.
        int m = needle.length();

        // Create an array to store LPS values.
        int[] lps = new int[m];

        // Length of the current matching prefix and suffix.
        int len = 0;

        // Start from the second character.
        int i = 1;

        // Calculate LPS values for all remaining positions.
        while (i < m) {

            // If current characters match, extend the prefix-suffix.
            if (needle.charAt(i) == needle.charAt(len)) {

                // Increase the matching prefix-suffix length.
                len++;

                // Store the LPS value for the current position.
                lps[i] = len;

                // Move to the next pattern position.
                i++;
            }

            // If characters do not match.
            else {

                // If a previous matching prefix exists,
                // try the next shorter matching prefix.
                if (len != 0) {
                    len = lps[len - 1];
                }

                // If len is zero, no proper prefix-suffix exists.
                else {
                    lps[i] = 0;
                    i++;
                }
            }
        }

        // Return the completed LPS array.
        return lps;
    }

    public int strStr(String haystack, String needle) {

        // Get the lengths of both strings.
        int n = haystack.length();
        int m = needle.length();

        // An empty needle is found at index zero.
        if (m == 0) {
            return 0;
        }

        // A longer needle cannot fit inside haystack.
        if (m > n) {
            return -1;
        }

        // Build the LPS array for the needle.
        int[] lps = buildLPS(needle);

        // Pointer for traversing haystack.
        int i = 0;

        // Pointer for traversing needle.
        int j = 0;

        // Search until we reach the end of haystack.
        while (i < n) {

            // If the current characters match.
            if (haystack.charAt(i) == needle.charAt(j)) {

                // Move both pointers forward.
                i++;
                j++;

                // If the entire needle has been matched.
                if (j == m) {

                    // Return the starting index of the match.
                    return i - j;
                }
            }

            // If characters mismatch.
            else {

                // Reuse previously matched prefix information.
                if (j != 0) {
                    j = lps[j - 1];
                }

                // No previous partial match exists.
                else {
                    i++;
                }
            }
        }

        // No occurrence of needle was found.
        return -1;
    }
}
```

### **Complexity comparison**

Let `n` be the length of `haystack` and `m` be the length of `needle`.

| Approach    | Time     | Auxiliary space |
| ----------- | -------- | --------------- |
| Brute force | O(n × m) | O(1)            |
| KMP         | O(n + m) | O(m)            |

KMP is linear because:

- Building LPS takes \\(O(m)\\).
- Searching takes \\(O(n)\\).
- Each pointer progresses without repeatedly moving backward through the text.

**Which should you use?**

For an interview:

- Understand and implement brute force first.
- Learn KMP because it demonstrates efficient pattern matching.
- If constraints are small, brute force is often perfectly acceptable.
- KMP is the stronger solution when worst-case performance matters.

## **Revision card — 8 questions**

**Test your understanding**

0/8 revealed

**1. What are haystack and needle?**

Reveal answer

**2. Why does brute force use i <= n - m?**

Reveal answer

**3. What is LPS?**

Reveal answer

**4. Why does LPS[0] equal zero?**

Reveal answer

**5. What does len = lps[len - 1] do?**

Reveal answer

**6. During KMP search, why doesn't i move backward on a mismatch?**

Reveal answer

**7. Why do we return i - j after a complete match?**

Reveal answer

**8. What are KMP's time and space complexities?**

Reveal answer

Reset questions

## **What to remember for interviews**

- **Basic pattern:** Brute-force string matching with two loops.
- **Advanced pattern:** KMP string matching.
- **Key concept:** LPS array.
- **Mismatch rule:** `j = lps[j - 1]`.
- **Successful match:** `return i - j`.
- **Brute-force complexity:** \\(O(nm)\\).
- **KMP complexity:** \\(O(n+m)\\).

**Suggested next problem:** LC 459 — Repeated Substring Pattern. It builds on prefix/suffix ideas and helps reinforce the LPS concept from KMP.
