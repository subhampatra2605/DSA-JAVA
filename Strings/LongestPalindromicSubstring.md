# **LeetCode 5 — Longest Palindromic Substring**



Medium

Two Pointers · String · Expand Around Center



**Problem:** Given a string `s`, return the longest substring of `s` that is a palindrome.

A palindrome reads the same forward and backward.

Examples:

```plaintext
Input:  s = "babad"
Output: "bab"
```

`"aba"` is also a valid answer.

```plaintext
Input:  s = "cbbd"
Output: "bb"
```

Remember: a **substring** must be contiguous. We cannot skip characters.

## **1. Understand the problem**

We need to find the longest continuous section of the string that reads identically from both directions.

For example:

```plaintext
s = "c a b a d"
     0 1 2 3 4
```

- `"aba"` is a palindrome.
- `"cab"` is not.
- `"a"` is a palindrome.
- `"c"` is a palindrome.

The answer is `"aba"`.

Important details:

- A single character is always a palindrome.
- There may be multiple longest palindromes; returning any one is acceptable.
- The answer must be a substring, not a subsequence.

## **2. Solve a small example manually**

Consider:

```plaintext
s = "babad"
```

Let's examine some substrings:

| Substring | Reverse  | Palindrome? |
| --------- | -------- | ----------- |
| `"b"`     | `"b"`    | Yes         |
| `"ba"`    | `"ab"`   | No          |
| `"bab"`   | `"bab"`  | Yes         |
| `"baba"`  | `"abab"` | No          |
| `"aba"`   | `"aba"`  | Yes         |
| `"bad"`   | `"dab"`  | No          |

The longest palindromic substring has length `3`.

So we can return `"bab"` or `"aba"`.

## **3. Derive the brute-force approach**

The most straightforward idea:

1. Generate every possible substring.
2. Check whether each substring is a palindrome.
3. Keep track of the longest palindrome found.

How do we generate every substring?

We need two loops:

- `i` represents the starting index.
- `j` represents the ending index.

For every pair `(i, j)`, the substring is:

```java
s.substring(i, j + 1)
```

Why `j + 1`? Because Java's `substring(start, end)` excludes the ending index.

Then we check whether that substring is a palindrome.

A palindrome check uses two pointers:

- `left` starts at the beginning.
- `right` starts at the end.
- Compare both characters and move inward.
- If any pair differs, it is not a palindrome.

## **4. Dry-run the brute-force approach**

Consider:

```plaintext
s = "aba"
```

Generated substrings include:

| i | j | Substring | Palindrome? |
| - | - | --------- | ----------- |
| 0 | 0 | `"a"`     | Yes         |
| 0 | 1 | `"ab"`    | No          |
| 0 | 2 | `"aba"`   | Yes         |
| 1 | 1 | `"b"`     | Yes         |
| 1 | 2 | `"ba"`    | No          |
| 2 | 2 | `"a"`     | Yes         |

The longest palindrome is `"aba"`.

**Brute-force Java code:**

```java
class Solution {

    // Checks whether the given substring is a palindrome.
    private boolean isPalindrome(String s, int left, int right) {

        // Compare characters from both ends.
        while (left < right) {

            // If characters differ, it is not a palindrome.
            if (s.charAt(left) != s.charAt(right)) {
                return false;
            }

            // Move both pointers towards the center.
            left++;
            right--;
        }

        // All corresponding characters matched.
        return true;
    }

    public String longestPalindrome(String s) {

        // Store the starting index of the longest palindrome.
        int start = 0;

        // Store the length of the longest palindrome.
        int maxLength = 1;

        // Try every possible starting index.
        for (int i = 0; i < s.length(); i++) {

            // Try every possible ending index.
            for (int j = i; j < s.length(); j++) {

                // Calculate the current substring length.
                int length = j - i + 1;

                // Check only substrings that can improve our answer.
                if (length > maxLength && isPalindrome(s, i, j)) {

                    // Update the longest palindrome boundaries.
                    start = i;
                    maxLength = length;
                }
            }
        }

        // Extract and return the longest palindrome.
        return s.substring(start, start + maxLength);
    }
}
```

## **5. Analyze brute-force complexity**

Let `n` be the length of the string.

- Number of possible substrings: \\(O(n^2)\\).
- Checking whether one substring is a palindrome can take \\(O(n)\\).

Therefore:

\\[ O(n^2)\times O(n)=O(n^3) \\]

| Complexity      | Cost         |
| --------------- | ------------ |
| Time            | \\(O(n^3)\\) |
| Auxiliary space | \\(O(1)\\)   |

The bottleneck is that we repeatedly check substrings character by character.

Can we avoid generating and checking every substring?

Yes. We can use an important observation.

## **6. Derive the optimized approach — Expand Around Center**

Here's the key observation:

**Every palindrome has a center.**

For example:

**Odd-length palindrome**

# **a b a**

The center is the character `b`.

**Even-length palindrome**

# **a b b a**

The center is the gap between the two `b` characters.

This gives us a much better strategy:

Instead of generating every substring and checking it, we start from each possible center and expand outward as long as the characters match.

### **A. Odd-length palindromes**

Consider:

```plaintext
s = "babad"
```

Start at index `1`, which contains `a`:

```plaintext
b a b a d
  L
  R
```

Initially, both pointers are at the center.

- `s[1] == s[1]` → `"a"` is a palindrome.
- Move outward: `left = 0`, `right = 2`.
- `s[0] == s[2]` → `"bab"` is a palindrome.
- Move outward again: `left = -1`, `right = 3`.
- We have reached the boundary, so stop.

We found `"bab"`.

### **B. Even-length palindromes**

Consider:

```plaintext
s = "cbbd"
```

There is no single middle character in `"bb"`.

Instead, the center is the gap between indices `1` and `2`.

```plaintext
c b b d
  L R
```

- `s[1] == s[2]` → `"bb"` is a palindrome.
- Move outward: `left = 0`, `right = 3`.
- `s[0] != s[3]` → stop.

We found `"bb"`.

### **C. How many centers do we need?**

For a string of length `n`:

- There are `n` possible character centers for odd palindromes.
- There are `n - 1` possible gaps between characters for even palindromes.

Total:

\\[ n+(n-1)=2n-1 \\]

We only need to expand around these `2n-1` centers.

### **D. The algorithm**

For every index `i`:

1. Expand around `(i, i)` to find an odd-length palindrome.
2. Expand around `(i, i + 1)` to find an even-length palindrome.
3. Calculate the length of each palindrome found.
4. Update the longest palindrome's starting index and length.
5. After checking every center, return the answer.

The expansion stops when:

- Either pointer goes outside the string.
- The two characters no longer match.

## **7. Dry-run the optimized approach**

Let's use:

```plaintext
s = "babad"
```

Initially:

```plaintext
start = 0
maxLength = 1
```

We will expand around each center.

| Center  | Type | Expansion result | Longest so far |
| ------- | ---- | ---------------- | -------------- |
| `(0,0)` | Odd  | `"b"`            | `"b"`          |
| `(0,1)` | Even | No match         | `"b"`          |
| `(1,1)` | Odd  | `"a"` → `"bab"`  | `"bab"`        |
| `(1,2)` | Even | No match         | `"bab"`        |
| `(2,2)` | Odd  | `"b"` → `"aba"`  | `"aba"`        |
| `(2,3)` | Even | No match         | `"aba"`        |
| `(3,3)` | Odd  | `"a"`            | `"aba"`        |
| `(3,4)` | Even | No match         | `"aba"`        |
| `(4,4)` | Odd  | `"d"`            | `"aba"`        |

Final answer:

```plaintext
"aba"
```

`"bab"` was also a valid longest answer. Our code updates only when it finds a strictly longer palindrome, so it keeps whichever maximum it encounters first.

### **Let's understand the expansion helper**

Suppose we call:

```java
expandAroundCenter(s, 1, 1);
```

For `"babad"`:

| left | right | Characters    | Action |
| ---- | ----- | ------------- | ------ |
| 1    | 1     | `a`, `a`      | Match  |
| 0    | 2     | `b`, `b`      | Match  |
| -1   | 3     | Out of bounds | Stop   |

After the loop, the pointers have crossed the valid palindrome boundaries.

Therefore:

```java
length = right - left - 1;
```

Substitute the final pointer values:

```plaintext
length = 3 - (-1) - 1
       = 3
```

Why subtract one?

Because the pointers have already moved one position beyond the palindrome on both sides.

For `"bab"`, the valid indices are `0, 1, 2`, but after expansion they are `left = -1` and `right = 3`.

The starting index of the palindrome is:

```java
left + 1
```

That is `0`.

## **8. Write the optimized Java code**

```java
class Solution {

    // Expands outward from a given center and returns
    // the length of the palindrome found.
    private int expandAroundCenter(String s, int left, int right) {

        // Continue while both pointers are within bounds
        // and the characters at both ends are equal.
        while (left >= 0 &&
               right < s.length() &&
               s.charAt(left) == s.charAt(right)) {

            // Expand one position to the left.
            left--;

            // Expand one position to the right.
            right++;
        }

        // The pointers are now one position outside
        // the actual palindrome on both sides.
        return right - left - 1;
    }

    public String longestPalindrome(String s) {

        // Starting index of the longest palindrome.
        int start = 0;

        // Length of the longest palindrome found so far.
        int maxLength = 1;

        // Consider every character and every gap as a center.
        for (int i = 0; i < s.length(); i++) {

            // Case 1: Find an odd-length palindrome.
            // Both pointers start at the same character.
            int oddLength = expandAroundCenter(s, i, i);

            // Case 2: Find an even-length palindrome.
            // Pointers start at two adjacent characters.
            int evenLength = expandAroundCenter(s, i, i + 1);

            // Choose whichever expansion produced a longer palindrome.
            int currentLength = Math.max(oddLength, evenLength);

            // Update our answer only if we found a longer palindrome.
            if (currentLength > maxLength) {

                // Calculate the starting index of this palindrome.
                // Integer division handles both odd and even lengths.
                start = i - (currentLength - 1) / 2;

                // Store the new maximum length.
                maxLength = currentLength;
            }
        }

        // Return the longest palindromic substring.
        return s.substring(start, start + maxLength);
    }
}
```

### **Understand this important formula**

```java
start = i - (currentLength - 1) / 2;
```

Why does this work?

For an odd palindrome of length `3` centered at index `1`:

```plaintext
b a b
  ^
  i = 1
```

\\[ start=1-\frac{3-1}{2}=0 \\]

For an even palindrome of length `4` centered between indices `1` and `2`:

```plaintext
a b b a
   ^
   i = 1
```

\\[ start=1-\frac{4-1}{2}=0 \\]

Java uses integer division for integers, so `3 / 2` becomes `1`, not `1.5`.

### **Complexity comparison**

| Approach             | Time         | Auxiliary space |
| -------------------- | ------------ | --------------- |
| Brute force          | \\(O(n^3)\\) | \\(O(1)\\)      |
| Expand Around Center | \\(O(n^2)\\) | \\(O(1)\\)      |

The optimized approach checks only `2n-1` centers, but each center can expand up to `O(n)` characters.

\\[ O(n)\times O(n)=O(n^2) \\]

**Interview recommendation:** Use Expand Around Center. It is straightforward, efficient, and uses constant auxiliary space.

## **Edge cases you should test**

| Input     | Expected output      | What it tests                     |
| --------- | -------------------- | --------------------------------- |
| `"a"`     | `"a"`                | Single character                  |
| `"aaaa"`  | `"aaaa"`             | Entire string is palindrome       |
| `"abc"`   | Any single character | No repeated palindrome            |
| `"cbbd"`  | `"bb"`               | Even-length palindrome            |
| `"babad"` | `"bab"` or `"aba"`   | Multiple longest answers          |
| `"ac"`    | `"a"` or `"c"`       | Multiple single-character answers |

## **Revision card — 8 questions**

Try answering these without looking at the explanation.

**Test your understanding**

0/8 revealed

**1. What is the difference between a substring and a subsequence?**

Reveal answer

**2. Why does every palindrome have a center?**

Reveal answer

**3. Why do we call expandAroundCenter(s, i, i)?**

Reveal answer

**4. Why do we call expandAroundCenter(s, i, i + 1)?**

Reveal answer

**5. Why does expansion stop?**

Reveal answer

**6. Why is the palindrome length right - left - 1?**

Reveal answer

**7. Why is the optimized time complexity O(n²)?**

Reveal answer

**8. Why is auxiliary space O(1)?**

Reveal answer

Reset revision questions

## **What you should remember**

- **Pattern:** Expand Around Center.
- **Odd center:** `(i, i)`.
- **Even center:** `(i, i + 1)`.
- **Length formula:** `right - left - 1`.
- **Starting index:** `i - (length - 1) / 2`.
- **Complexity:** \\(O(n^2)\\) time and \\(O(1)\\) auxiliary space.

**Next logical problem:** LeetCode 647 — Palindromic Substrings. It uses the exact same Expand Around Center technique, but instead of finding the longest palindrome, you count all palindromic substrings.
