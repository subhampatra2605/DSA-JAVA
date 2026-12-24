# **LeetCode 125 — Valid Palindrome**



Easy

Two Pointers + Strings



This is an important Two Pointers problem. Unlike the sliding-window problems we've recently solved, here we use **two pointers moving towards each other**.

Let's understand it from scratch using our usual 8-step approach.

## **Step 1: Understand the problem**

You are given a string `s`.

Determine whether it is a palindrome after:

1. Converting all uppercase English letters into lowercase.
2. Removing all characters that are not letters or numbers (alphanumeric characters).

A palindrome reads the same forward and backward.

Return:

- `true` if the cleaned string is a palindrome.
- `false` otherwise.

### **Example 1**

```plaintext
s = "A man, a plan, a canal: Panama"
```

Remove spaces and punctuation, and convert to lowercase:

```plaintext
amanaplanacanalpanama
```

Read it forward:

```plaintext
amanaplanacanalpanama
```

Read it backward:

```plaintext
amanaplanacanalpanama
```

Output: true

### **Example 2**

```plaintext
s = "race a car"
```

Cleaned string:

```plaintext
raceacar
```

Forward:

```plaintext
raceacar
```

Backward:

```plaintext
raceacar
```

Wait—let's check carefully. The reverse of `raceacar` is `racaecar`, which is different.

Output: false

### **Example 3**

```plaintext
s = " "
```

After removing non-alphanumeric characters:

```plaintext
""
```

An empty string is considered a palindrome.

Output: true

**Important details:**

- Letters are case-insensitive.
- Numbers are valid characters.
- Spaces and punctuation must be ignored.
- An empty string is a valid palindrome.

## **Step 2: Solve a small example manually**

Consider:

```plaintext
s = "A1b1a"
```

After converting to lowercase:

```plaintext
a1b1a
```

Compare characters from both ends:

| Left character | Right character | Match? |
| -------------- | --------------- | ------ |
| a              | a               | Yes    |
| 1              | 1               | Yes    |
| b              | b               | Yes    |

All corresponding characters match.

Therefore, it is a palindrome.

Now consider:

```plaintext
s = "hello"
```

| Left character | Right character | Match? |
| -------------- | --------------- | ------ |
| h              | o               | No     |

We immediately know it is not a palindrome.

**Observation:** We don't need to compare every character if we find even one mismatch.

## **Step 3: Derive the brute-force approach**

The most straightforward approach is:

1. Create a new string.
2. Convert all characters to lowercase.
3. Keep only letters and digits.
4. Reverse the cleaned string.
5. Compare the cleaned string with its reverse.

### **Java concepts we need**

**1.&#x20;**`Character.toLowerCase()`

Converts an uppercase character into lowercase.

```java
char ch = Character.toLowerCase('A');
// ch = 'a'
```

**2.&#x20;**`Character.isLetterOrDigit()`

Checks whether a character is a letter or a digit.

```java
Character.isLetterOrDigit('a'); // true
Character.isLetterOrDigit('7'); // true
Character.isLetterOrDigit(' '); // false
Character.isLetterOrDigit('@'); // false
```

**3.&#x20;**`StringBuilder`

A mutable sequence of characters. It is useful when constructing and reversing strings.

```java
StringBuilder sb = new StringBuilder("hello");

sb.reverse();

System.out.println(sb); // olleh
```

### **Brute-force Java code**

```java
class Solution {
    public boolean isPalindrome(String s) {

        // Create a StringBuilder to construct the cleaned string.
        StringBuilder cleaned = new StringBuilder();

        // Traverse every character in the original string.
        for (int i = 0; i < s.length(); i++) {

            // Get the current character.
            char ch = s.charAt(i);

            // Check whether the character is a letter or digit.
            if (Character.isLetterOrDigit(ch)) {

                // Convert the character to lowercase.
                ch = Character.toLowerCase(ch);

                // Append the cleaned character.
                cleaned.append(ch);
            }
        }

        // Reverse the cleaned string.
        String reversed = cleaned.reverse().toString();

        // Compare the original cleaned string with its reverse.
        return cleaned.toString().equals(reversed);
    }
}
```

There is a small issue in this implementation: `cleaned.reverse()` modifies `cleaned` itself. We convert it to a string after reversing, so the final comparison is comparing the reversed string with itself!

We need to preserve the original cleaned string before reversing.

### **Correct brute-force Java code**

```java
class Solution {
    public boolean isPalindrome(String s) {

        // Create a StringBuilder to construct the cleaned string.
        StringBuilder cleaned = new StringBuilder();

        // Traverse every character in the original string.
        for (int i = 0; i < s.length(); i++) {

            // Get the current character.
            char ch = s.charAt(i);

            // Keep only letters and digits.
            if (Character.isLetterOrDigit(ch)) {

                // Convert the character to lowercase.
                ch = Character.toLowerCase(ch);

                // Append it to the cleaned string.
                cleaned.append(ch);
            }
        }

        // Store the cleaned string before reversing it.
        String original = cleaned.toString();

        // Reverse the StringBuilder and convert it into a String.
        String reversed = cleaned.reverse().toString();

        // Compare the cleaned string with its reverse.
        return original.equals(reversed);
    }
}
```

## **Step 4: Dry-run the brute-force approach**

Input:

```plaintext
s = "A man, a plan, a canal: Panama"
```

We process each character:

| Original character | Alphanumeric? | Lowercase result | Append? |
| ------------------ | ------------- | ---------------- | ------- |
| A                  | Yes           | a                | Yes     |
| Space              | No            | —                | No      |
| m                  | Yes           | m                | Yes     |
| a                  | Yes           | a                | Yes     |
| n                  | Yes           | n                | Yes     |
| ,                  | No            | —                | No      |
| Space              | No            | —                | No      |
| a                  | Yes           | a                | Yes     |
| ...                | ...           | ...              | ...     |

After processing all characters:

```plaintext
original = "amanaplanacanalpanama"
reversed = "amanaplanacanalpanama"
```

Comparison:

```java
original.equals(reversed)
```

Result:

```plaintext
true
```

## **Step 5: Analyze complexity and identify the bottleneck**

Let `n` be the length of the original string.

| Operation                 | Complexity |
| ------------------------- | ---------- |
| Traverse and clean string | O(n)       |
| Reverse cleaned string    | O(n)       |
| Compare both strings      | O(n)       |

Total time complexity:

\\[ O(n)+O(n)+O(n)=O(n) \\]

Space complexity:

\\[ O(n) \\]

Why O(n) space?

We create a cleaned string and another reversed string, both potentially containing up to `n` characters.

### **Can we optimize it?**

Think about what we are actually doing.

To determine whether a string is a palindrome, we only need to compare:

- First character with last character.
- Second character with second-last character.
- Third character with third-last character.

Do we really need to create a cleaned string and reverse it?

No.

We can compare characters directly inside the original string.

That leads us to the optimal Two Pointers approach.

## **Step 6: Derive the optimized approach — Two Pointers**

We will use two pointers:

```plaintext
left  = 0
right = s.length() - 1
```

- `left` starts from the beginning.
- `right` starts from the end.

Both pointers move towards the middle.

**Visualizing the two pointers**

# **r**

L

# **a**

1

# **c**

2

# **e**

3

# **c**

4

# **a**

5

# **r**

R

Left and right pointers compare characters from opposite ends.

### **The algorithm**

**Step 1:** Initialize both pointers.

```java
int left = 0;
int right = s.length() - 1;
```

**Step 2:** Continue while the left pointer hasn't crossed the right pointer.

```java
while (left < right)
```

Why `left < right`?

Because once the pointers meet or cross, all required comparisons have been completed.

**Step 3:** Skip non-alphanumeric characters from the left.

```java
if (!Character.isLetterOrDigit(s.charAt(left))) {
    left++;
    continue;
}
```

Let's understand:

- `s.charAt(left)` gets the character at the left pointer.
- `Character.isLetterOrDigit()` checks whether it's a letter or digit.
- `!` means NOT.
- If it is not alphanumeric, move left forward.
- `continue` immediately starts the next loop iteration.

**Step 4:** Skip non-alphanumeric characters from the right.

```java
if (!Character.isLetterOrDigit(s.charAt(right))) {
    right--;
    continue;
}
```

Same logic, but moving backward.

**Step 5:** Compare the characters without worrying about uppercase/lowercase.

```java
if (Character.toLowerCase(s.charAt(left)) !=
    Character.toLowerCase(s.charAt(right))) {
    return false;
}
```

If they don't match, immediately return `false`.

**Step 6:** If they match, move both pointers.

```java
left++;
right--;
```

If the loop finishes without finding a mismatch, return `true`.

### **Pseudocode**

```plaintext
left = 0
right = length - 1

while left < right:

    If left character is not alphanumeric:
        left++
        continue

    If right character is not alphanumeric:
        right--
        continue

    If lowercase(left character) != lowercase(right character):
        return false

    left++
    right--

return true
```

## **Step 7: Dry-run the optimized approach**

Input:

```plaintext
s = "A man, a plan, a canal: Panama"
```

Let's trace the pointers.

| Iteration | Left character | Right character | Action           |
| --------- | -------------- | --------------- | ---------------- |
| 1         | A              | a               | Match; move both |
| 2         | Space          | m               | Skip left space  |
| 3         | m              | m               | Match; move both |
| 4         | a              | a               | Match; move both |
| 5         | n              | n               | Match; move both |
| 6         | ,              | a               | Skip left comma  |
| 7         | Space          | a               | Skip left space  |
| 8         | a              | a               | Match; move both |
| 9         | Space          | l               | Skip left space  |
| 10        | p              | p               | Match; move both |
| 11        | l              | l               | Match; move both |
| 12        | a              | a               | Match; move both |
| 13        | n              | n               | Match; move both |

All corresponding alphanumeric characters match.

Result:

```plaintext
true
```

### **Let's also test a failure case**

```plaintext
s = "0P"
```

Pointers:

| Pointer | Character |
| ------- | --------- |
| left    | 0         |
| right   | P         |

Both are alphanumeric.

Convert to lowercase:

```plaintext
0 != p
```

Immediately return:

```plaintext
false
```

### **Edge cases**

| Input                              | Expected output | Reason                                  |
| ---------------------------------- | --------------- | --------------------------------------- |
| `""`                               | true            | Empty string                            |
| `" "`                              | true            | No alphanumeric characters              |
| `"a"`                              | true            | Single character                        |
| `"aa"`                             | true            | Both characters match                   |
| `"ab"`                             | false           | Characters differ                       |
| `"A man, a plan, a canal: Panama"` | true            | Ignores spaces and punctuation          |
| `"0P"`                             | false           | Case conversion doesn't make them equal |

## **Step 8: Optimized Java code**

### **Complete solution**

```java
class Solution {
    public boolean isPalindrome(String s) {

        // Pointer starting at the first character.
        int left = 0;

        // Pointer starting at the last character.
        int right = s.length() - 1;

        // Continue until both pointers meet or cross.
        while (left < right) {

            // Check whether the left character is not a letter or digit.
            if (!Character.isLetterOrDigit(s.charAt(left))) {

                // Ignore this character and move left forward.
                left++;

                // Restart the loop with the new left position.
                continue;
            }

            // Check whether the right character is not a letter or digit.
            if (!Character.isLetterOrDigit(s.charAt(right))) {

                // Ignore this character and move right backward.
                right--;

                // Restart the loop with the new right position.
                continue;
            }

            // Convert both characters to lowercase and compare them.
            if (Character.toLowerCase(s.charAt(left)) !=
                Character.toLowerCase(s.charAt(right))) {

                // A mismatch means the string is not a palindrome.
                return false;
            }

            // Both characters matched, so move towards the middle.
            left++;
            right--;
        }

        // All relevant character pairs matched.
        return true;
    }
}
```

### **Complexity comparison**

| Approach        | Time | Auxiliary space |
| --------------- | ---- | --------------- |
| Clean + reverse | O(n) | O(n)            |
| Two pointers    | O(n) | O(1)            |

Optimal solution

The two-pointer approach is optimal because:

- Every character is visited at most once.
- We don't create another string.
- We don't use extra data structures.
- We stop immediately if a mismatch is found.

## **Important Java concepts from this problem**

| Java concept                    | Purpose                                   |
| ------------------------------- | ----------------------------------------- |
| `charAt(i)`                     | Access a character at an index            |
| `Character.isLetterOrDigit(ch)` | Check whether a character is alphanumeric |
| `Character.toLowerCase(ch)`     | Convert a character to lowercase          |
| `!`                             | Logical NOT                               |
| `continue`                      | Skip the rest of the current iteration    |
| `StringBuilder`                 | Build and reverse strings                 |
| `left++`                        | Move pointer forward                      |
| `right--`                       | Move pointer backward                     |

## **Revision card — Test your understanding**

**8-question knowledge check**

0/8 answered

**1. Why do we use left < right instead of left <= right?**

To avoid comparing the middle character with itself

To skip the first character

To make the algorithm O(log n)

**2. What does Character.isLetterOrDigit() check?**

Only alphabets

Only numbers

Both letters and digits

**3. Why do we use continue after skipping a special character?**

To exit the method

To restart the loop with the updated pointer

To move both pointers

**4. What does Character.toLowerCase() achieve?**

Removes punctuation

Makes comparisons case-insensitive

Reverses the string

**5. What is the time complexity of the two-pointer approach?**

O(n²)

O(n log n)

O(n)

**6. What is the auxiliary space complexity?**

O(n)

O(1)

O(log n)

**7. What should happen if a pair of valid characters doesn't match?**

Return false immediately

Skip both characters

Reverse the string

**8. What is the output for '.,'?**

false

true

-1

Check answersReset

**Your DSA pattern takeaway:** There are two common Two Pointers patterns:

1. **Opposite-direction pointers:** Start at both ends and move towards the middle. Examples: LC 125, LC 344 (Reverse String), LC 167 (Two Sum II).
2. **Same-direction pointers:** Both move forward at different speeds or positions. Examples: LC 283 (Move Zeroes), LC 26 (Remove Duplicates from Sorted Array).

Understanding when to use each pattern is more important than memorizing the code.
