# **LeetCode 1456 — Maximum Number of Vowels in a Substring of Given Length**



Sliding Window

Medium



The key idea is to find a substring of exactly length `k` that contains the maximum number of vowels.

We'll derive the solution from brute force and then optimize it using the **Fixed-Size Sliding Window** pattern.

## **Step 1: Understand the problem**

You are given:

- A string `s`.
- An integer `k`.

Return the maximum number of vowels in any substring of `s` having exactly `k` characters.

The vowels are: `a, e, i, o, u`.

**Example 1**

```plaintext
Input: s = "abciiidef", k = 3
Output: 3
```

The substrings of length 3 include:

```plaintext
abc → 1 vowel
bci → 1 vowel
cii → 2 vowels
iii → 3 vowels
...
```

The substring `"iii"` contains 3 vowels, so the answer is `3`.

**Example 2**

```plaintext
Input: s = "aeiou", k = 2
Output: 2
```

Every substring of length 2 contains 2 vowels.

**Example 3**

```plaintext
Input: s = "leetcode", k = 3
Output: 2
```

The substring `"lee"` contains 2 vowels, which is the maximum.

**What are we discovering?**

We need to examine every possible substring of length `k`, count its vowels, and return the largest count.

## **Step 2: Solve a small example manually**

Consider:

```plaintext
s = "abciiidef"
k = 3
```

All possible windows of size 3:

| Substring | Vowels  | Count |
| --------- | ------- | ----- |
| `abc`     | a       | 1     |
| `bci`     | i       | 1     |
| `cii`     | i, i    | 2     |
| `iii`     | i, i, i | 3     |
| `iid`     | i, i    | 2     |
| `ide`     | i, e    | 2     |
| `def`     | e       | 1     |

Maximum vowel count = `3`.

Notice something important: every substring has the same length, `k = 3`.

## **Step 3: Derive the brute-force approach**

The simplest approach is to generate every possible substring of length `k` and count its vowels independently.

For each starting index:

1. Start a vowel counter at zero.
2. Examine the next `k` characters.
3. Increment the counter whenever a vowel is found.
4. Update the maximum count.

### **Java code — brute force**

```java
class Solution {

    // Checks whether a character is a vowel.
    private boolean isVowel(char ch) {
        return ch == 'a' || ch == 'e' || ch == 'i'
            || ch == 'o' || ch == 'u';
    }

    public int maxVowels(String s, int k) {

        // Stores the maximum vowel count found so far.
        int maxVowels = 0;

        // Try every possible starting position of a window.
        for (int i = 0; i <= s.length() - k; i++) {

            // Count vowels in the current substring.
            int count = 0;

            // Examine exactly k characters.
            for (int j = i; j < i + k; j++) {

                // If the current character is a vowel, increment count.
                if (isVowel(s.charAt(j))) {
                    count++;
                }
            }

            // Update the maximum vowel count.
            maxVowels = Math.max(maxVowels, count);
        }

        // Return the maximum found.
        return maxVowels;
    }
}
```

## **Step 4: Dry-run the brute-force approach**

Input:

```plaintext
s = "abciiidef"
k = 3
```

| Starting index `i` | Characters checked | Vowel count | Maximum |
| ------------------ | ------------------ | ----------- | ------- |
| 0                  | `abc`              | 1           | 1       |
| 1                  | `bci`              | 1           | 1       |
| 2                  | `cii`              | 2           | 2       |
| 3                  | `iii`              | 3           | 3       |
| 4                  | `iid`              | 2           | 3       |
| 5                  | `ide`              | 2           | 3       |
| 6                  | `def`              | 1           | 3       |

Final answer: `3`.

## **Step 5: Analyze complexity and find the bottleneck**

Let:

- `n` = length of the string.
- `k` = window size.

There are `n - k + 1` possible substrings.

For every substring, we examine `k` characters.

Therefore:

\\[ T(n) = (n-k+1)\times k \\]

**Time complexity:** \\(O(n \times k)\\)

**Space complexity:** \\(O(1)\\)

### **What's inefficient?**

Look at these two consecutive windows:

```plaintext
Window 1: a b c
Window 2:   b c i
```

We counted `b` and `c` again, even though they were already present in the previous window.

We are repeatedly doing unnecessary work.

Can we reuse the previous window's vowel count?

Yes! That's where Sliding Window comes in.

## **Step 6: Derive the optimized approach — Fixed-Size Sliding Window**

The window always contains exactly `k` characters.

Instead of recounting all `k` characters every time, we maintain a running vowel count.

When the window moves one position to the right:

- One character enters the window from the right.
- One character leaves the window from the left.

Therefore:

- If the incoming character is a vowel, increase the count.
- If the outgoing character is a vowel, decrease the count.

That's it!

### **Understand it visually**

Consider:

```plaintext
s = "abciiidef"
k = 3
```

**Initial window**

### **a**

Vowel

### **b**

Consonant

### **c**

Consonant

Vowel count = 1

**Slide one position**

a leaves

i enters

### **b**

Consonant

### **c**

Consonant

### **i**

Vowel

New count = 1 - 1 + 1 = 1

We don't need to recount `b`, `c`, and `i`. We only need to process the character leaving and the character entering.

### **Algorithm**

**Part A — Build the first window**

1. Initialize `count = 0`.
2. Traverse the first `k` characters.
3. Count the vowels.
4. Set `maxVowels = count`.

**Part B — Slide the window**

For each new position `i`, starting from `k`:

1. Check `s.charAt(i)` — the incoming character.
2. If it is a vowel, increment `count`.
3. Check `s.charAt(i-k)` — the outgoing character.
4. If it is a vowel, decrement `count`.
5. Update `maxVowels`.

**Why&#x20;**`i-k`**?**

Suppose `k = 3` and `i = 3`.

The new character entering is at index `3`.

The character leaving is:

\\[ i-k = 3-3 = 0 \\]

So index `0` leaves and index `3` enters.

## **Step 7: Dry-run the optimized approach**

Input:

```plaintext
s = "abciiidef"
k = 3
```

### **Build the first window**

First three characters: `"abc"`

- `a` → vowel → count = 1
- `b` → consonant → count = 1
- `c` → consonant → count = 1

So:

```plaintext
count = 1
maxVowels = 1
```

### **Slide the window**

| `i` | Character entering | Character leaving (`i-k`) | Count calculation | Maximum |
| --- | ------------------ | ------------------------- | ----------------- | ------- |
| 3   | `i` (vowel)        | `a` (vowel)               | 1 + 1 - 1 = 1     | 1       |
| 4   | `i` (vowel)        | `b` (consonant)           | 1 + 1 = 2         | 2       |
| 5   | `i` (vowel)        | `c` (consonant)           | 2 + 1 = 3         | 3       |
| 6   | `d` (consonant)    | `i` (vowel)               | 3 - 1 = 2         | 3       |
| 7   | `e` (vowel)        | `i` (vowel)               | 2 + 1 - 1 = 2     | 3       |
| 8   | `f` (consonant)    | `i` (vowel)               | 2 - 1 = 1         | 3       |

Final answer:

```plaintext
3
```

Optimized result

### **Edge cases to understand**

**Case 1: All vowels**

```plaintext
s = "aeiou"
k = 3
```

First window `"aei"` already has 3 vowels. Answer = `3`.

**Case 2: No vowels**

```plaintext
s = "bcdfg"
k = 2
```

Every window has zero vowels. Answer = `0`.

**Case 3: Window size equals string length**

```plaintext
s = "leetcode"
k = 8
```

Only one window exists. Answer = `4`.

**Case 4: Maximum possible answer**

Since the window has exactly `k` characters, the maximum possible vowel count is `k`.

We can return early if `maxVowels == k`, because no better answer is possible.

## **Step 8: Final optimized Java solution**

This is the solution I'd recommend submitting.

```java
class Solution {

    // Helper method to check whether a character is a vowel.
    private boolean isVowel(char ch) {
        return ch == 'a' || ch == 'e' || ch == 'i'
            || ch == 'o' || ch == 'u';
    }

    public int maxVowels(String s, int k) {

        // Stores the number of vowels in the current window.
        int count = 0;

        // Stores the maximum vowel count found in any window.
        int maxVowels = 0;

        // Step 1: Build the first window of size k.
        for (int i = 0; i < k; i++) {

            // Count the character if it is a vowel.
            if (isVowel(s.charAt(i))) {
                count++;
            }
        }

        // The first window is our initial maximum.
        maxVowels = count;

        // If every character is a vowel, we cannot improve the answer.
        if (maxVowels == k) {
            return k;
        }

        // Step 2: Slide the window through the remaining string.
        for (int i = k; i < s.length(); i++) {

            // Add the incoming character if it is a vowel.
            if (isVowel(s.charAt(i))) {
                count++;
            }

            // Remove the outgoing character if it is a vowel.
            if (isVowel(s.charAt(i - k))) {
                count--;
            }

            // Update the maximum vowel count.
            maxVowels = Math.max(maxVowels, count);

            // No window can contain more than k vowels.
            if (maxVowels == k) {
                return k;
            }
        }

        // Return the maximum vowel count.
        return maxVowels;
    }
}
```

### **Complexity comparison**

| Approach       | Time                | Auxiliary space |
| -------------- | ------------------- | --------------- |
| Brute force    | \\(O(n \times k)\\) | \\(O(1)\\)      |
| Sliding window | \\(O(n)\\)          | \\(O(1)\\)      |

**Why is the optimized solution O(n)?**

- First window: `k` operations.
- Remaining characters: `n-k` operations.
- Total: `k + (n-k) = n`.

Each character is processed a constant number of times.

## **Revision card — Test your understanding**

Try answering these without looking back.

**Quick knowledge check**

0/8 answered

**1. What is the sliding window size in LC 1456?**

Always 1

Exactly k

The entire string

It changes every iteration

**2. When the window moves right, which character leaves?**

s.charAt(i)

s.charAt(i + k)

s.charAt(i - k)

s.charAt(k)

**3. What happens when an incoming character is a vowel?**

Decrement count

Increment count

Reset count

Do nothing

**4. Why do we subtract the outgoing character?**

To reduce window size

To remove its contribution from the running count

To sort the string

To avoid a second loop

**5. What is the time complexity of brute force?**

O(n)

O(log n)

O(n × k)

O(1)

**6. What is the time complexity of sliding window?**

O(n)

O(n × k)

O(k²)

O(n log n)

**7. What is the maximum possible vowel count?**

n

k

n-k

2k

**8. Which pattern does this problem demonstrate?**

Variable-size sliding window

Two pointers only

Fixed-size sliding window

Binary search

Check answers

**The key lesson from LC 1456:** Whenever you need to find something inside every substring of a fixed length, ask yourself whether you can maintain a running result by adding the incoming element and removing the outgoing element. That's the fixed-size sliding window pattern.
