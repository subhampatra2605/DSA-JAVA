# **LeetCode 151 — Reverse Words in a String**



Medium

Strings + Two Pointers



This problem builds on what we just learned in **LC 125 — Valid Palindrome**. We'll work with string traversal, character manipulation, `StringBuilder`, and two pointers.

The key challenge is not reversing the entire string. It is reversing the **order of words** while handling extra spaces correctly.

## **Step 1: Understand the problem**

You are given a string `s` containing words separated by spaces.

Your task is to reverse the order of the words.

A word is a sequence of non-space characters.

The final string must satisfy these rules:

1. Words must appear in reverse order.
2. There should be exactly one space between consecutive words.
3. There should be no leading or trailing spaces.
4. Multiple spaces between words must be reduced to one.

### **Example 1**

```plaintext
s = "the sky is blue"
```

Original words:

```plaintext
the → sky → is → blue
```

Reversed order:

```plaintext
blue → is → sky → the
```

Output:

```plaintext
"blue is sky the"
```

### **Example 2**

```plaintext
s = "  hello world  "
```

Remove unnecessary spaces:

```plaintext
hello world
```

Reverse the word order:

```plaintext
world hello
```

Output:

```plaintext
"world hello"
```

### **Example 3**

```plaintext
s = "a good   example"
```

Output:

```plaintext
"example good a"
```

**Important distinction:**

We are reversing the order of words, not the characters inside each word.

For example:

```plaintext
"hello world"
```

Correct output:

```plaintext
"world hello"
```

Not:

```plaintext
"dlrow olleh"
```

## **Step 2: Solve a small example manually**

Consider:

```plaintext
s = "Java is very powerful"
```

First, identify the individual words:

| Word position | Word     |
| ------------- | -------- |
| 1             | Java     |
| 2             | is       |
| 3             | very     |
| 4             | powerful |

Now reverse their positions:

| New position | Word     |
| ------------ | -------- |
| 1            | powerful |
| 2            | very     |
| 3            | is       |
| 4            | Java     |

Combine them using exactly one space:

```plaintext
"powerful very is Java"
```

That's the desired output.

Now consider:

```plaintext
s = "  Java   is   powerful  "
```

We must first ignore unnecessary spaces.

The meaningful words are still:

```plaintext
Java, is, powerful
```

The output becomes:

```plaintext
"powerful is Java"
```

## **Step 3: Derive the brute-force approach**

The simplest approach is to use Java's built-in `split()` method.

### **What does&#x20;**`split()`**&#x20;do?**

`split()` divides a string into an array based on a delimiter or regular expression.

For example:

```java
String s = "Java is powerful";

String[] words = s.split(" ");
```

Result:

```plaintext
words = ["Java", "is", "powerful"]
```

But there's an important problem.

What happens with multiple spaces?

```java
String s = "  Java   is   powerful  ";
String[] words = s.split(" ");
```

This can produce empty strings because consecutive spaces are treated as separate delimiters.

We can solve this using a regular expression.

### **Understanding&#x20;**`trim()`**&#x20;and&#x20;**`split("\\s+")`

**1.&#x20;**`trim()`

Removes leading and trailing whitespace.

```java
String s = "  hello world  ";

s = s.trim();

// "hello world"
```

**2.&#x20;**`split("\\s+")`

Splits the string wherever one or more whitespace characters occur.

Let's understand the expression:

- `\\s` represents whitespace in Java's regex string.
- `+` means one or more occurrences.

Example:

```java
String s = "Java   is    powerful";

String[] words = s.split("\\s+");
```

Result:

```plaintext
["Java", "is", "powerful"]
```

### **Brute-force algorithm**

1. Remove leading and trailing spaces using `trim()`.
2. Split the string using `\\s+`.
3. Traverse the resulting array from right to left.
4. Append each word to a `StringBuilder`.
5. Add exactly one space between words.

### **Brute-force Java code**

```java
class Solution {
    public String reverseWords(String s) {

        // Remove leading and trailing spaces.
        s = s.trim();

        // Split the string wherever one or more spaces occur.
        String[] words = s.split("\\s+");

        // StringBuilder helps us construct the answer efficiently.
        StringBuilder result = new StringBuilder();

        // Traverse the words array from right to left.
        for (int i = words.length - 1; i >= 0; i--) {

            // Append the current word.
            result.append(words[i]);

            // Add a space if this is not the final word.
            if (i != 0) {
                result.append(" ");
            }
        }

        // Convert the StringBuilder into a String.
        return result.toString();
    }
}
```

**One important edge case:** If the input contains only spaces, `trim()` produces an empty string. Calling `split("\\s+")` on that empty string produces an array containing an empty string. The code above still returns an empty string, but we can handle this explicitly for clarity.

```java
if (s.trim().isEmpty()) {
    return "";
}
```

## **Step 4: Dry-run the brute-force approach**

Input:

```plaintext
s = "  the   sky is   blue  "
```

**Step 1 — Trim the string**

```plaintext
"the   sky is   blue"
```

**Step 2 — Split using&#x20;**`\\s+`

```plaintext
words[0] = "the"
words[1] = "sky"
words[2] = "is"
words[3] = "blue"
```

**Step 3 — Traverse from right to left**

| i | words[i] | StringBuilder   |
| - | -------- | --------------- |
| 3 | blue     | blue            |
| 2 | is       | blue is         |
| 1 | sky      | blue is sky     |
| 0 | the      | blue is sky the |

Final output:

```plaintext
"blue is sky the"
```

## **Step 5: Analyze complexity and identify the bottleneck**

Let `n` be the length of the input string.

| Operation      | Time complexity |
| -------------- | --------------- |
| `trim()`       | O(n)            |
| `split()`      | O(n)            |
| Traverse words | O(n)            |
| Build output   | O(n)            |

Total:

\\[ O(n) \\]

Space complexity:

\\[ O(n) \\]

Why O(n) space?

Because we create:

- A trimmed string.
- An array of words.
- A StringBuilder for the answer.

The brute-force approach is already O(n) time, which is asymptotically optimal because we must inspect the input.

However, we can improve space usage by avoiding the intermediate array and using direct traversal.

## **Step 6: Derive the optimized approach — Two Pointers**

Instead of using `split()`, we can traverse the original string directly from right to left.

Think about this:

```plaintext
s = "the sky is blue"
```

The last word is:

```plaintext
blue
```

We can find it by starting from the last index and moving left until we encounter a space.

Then we identify the next word:

```plaintext
is
```

Then:

```plaintext
sky
```

Finally:

```plaintext
the
```

This means we can construct the answer in reverse word order without splitting the string.

### **Part A: Initialize the pointers**

```java
int i = s.length() - 1;
```

We begin at the last character because we want the last word first.

We also use a `StringBuilder`:

```java
StringBuilder result = new StringBuilder();
```

### **Part B: Skip extra spaces**

Suppose the string is:

```plaintext
"the sky   is blue"
```

When traversing backward, we may encounter multiple spaces.

We don't want to treat them as words.

So we skip them:

```java
while (i >= 0 && s.charAt(i) == ' ') {
    i--;
}
```

This moves the pointer left until it reaches a non-space character.

### **Part C: Find the beginning of the current word**

Once we find a non-space character, we know we are inside a word.

We move left until:

- We reach a space, or
- We reach the beginning of the string.

```java
int j = i;

while (j >= 0 && s.charAt(j) != ' ') {
    j--;
}
```

Now:

- `i` represents the ending index of the word.
- `j + 1` represents the starting index of the word.

For example:

```plaintext
s = "the sky is blue"

         blue
          ↑ ↑
         j+1 i
```

### **Part D: Extract the word**

We can use:

```java
s.substring(j + 1, i + 1)
```

Why `i + 1`?

Because Java's `substring(start, end)` includes the starting index but excludes the ending index.

Example:

```java
String s = "Java";

s.substring(0, 4); // "Java"
```

### **Part E: Append the word**

```java
if (result.length() > 0) {
    result.append(" ");
}

result.append(s.substring(j + 1, i + 1));
```

Why check `result.length() > 0`?

Because we want exactly one space between words, but no leading space.

### **Part F: Move to the previous word**

After processing the current word:

```java
i = j - 1;
```

This positions the pointer before the space that separated the current word from the previous one.

The loop will skip any additional spaces and find the next word.

### **Complete optimized algorithm**

```plaintext
i = last index
result = empty StringBuilder

While i >= 0:

    Skip spaces from right to left

    If i < 0:
        Stop

    j = i

    Move j left until a space or beginning is found

    If result is not empty:
        Append one space

    Append substring from j+1 to i+1

    i = j-1

Return result
```

## **Step 7: Dry-run the optimized approach**

Input:

```plaintext
s = "the sky   is blue"
```

Start:

```plaintext
i = 16
result = ""
```

We traverse from right to left.

| Step | Action                                      | Word extracted | Result          |
| ---- | ------------------------------------------- | -------------- | --------------- |
| 1    | Find last word                              | blue           | blue            |
| 2    | Skip spaces and find previous word          | is             | blue is         |
| 3    | Skip multiple spaces and find previous word | sky            | blue is sky     |
| 4    | Find first word                             | the            | blue is sky the |

Final result:

```plaintext
"blue is sky the"
```

### **Visualizing the traversal**

**Original string**

**t**

**h**

**e**

**·**

**s**

**k**

**y**

**·**

**·**

**·**

**i**

**s**

**·**

**b**

**l**

**u**

**e**

First extracted

**blue**

Second extracted

**is**

Dots represent spaces. The algorithm extracts words from right to left and appends them in that order.

### **Edge cases**

| Input                | Output              |
| -------------------- | ------------------- |
| `"hello"`            | `"hello"`           |
| `"  hello  "`        | `"hello"`           |
| `"a good   example"` | `"example good a"`  |
| `"the sky is blue"`  | `"blue is sky the"` |
| `"   "`              | `""`                |
| `"one  two   three"` | `"three two one"`   |

## **Step 8: Write the optimized Java code**

### **Complete solution**

```java
class Solution {
    public String reverseWords(String s) {

        // Start from the last character of the input string.
        int i = s.length() - 1;

        // StringBuilder stores the reversed sequence of words.
        StringBuilder result = new StringBuilder();

        // Continue until we have processed the entire string.
        while (i >= 0) {

            // Skip spaces while moving from right to left.
            while (i >= 0 && s.charAt(i) == ' ') {
                i--;
            }

            // If we have crossed the beginning, stop.
            if (i < 0) {
                break;
            }

            // Store the ending index of the current word.
            int j = i;

            // Move left until we find a space or reach the beginning.
            while (j >= 0 && s.charAt(j) != ' ') {
                j--;
            }

            // Add one space between words, but not before the first word.
            if (result.length() > 0) {
                result.append(" ");
            }

            // Extract and append the current word.
            result.append(s.substring(j + 1, i + 1));

            // Move i to the position before the current word.
            i = j - 1;
        }

        // Return the final reversed word sequence.
        return result.toString();
    }
}
```

### **Complexity analysis**

| Approach                       | Time complexity | Auxiliary space |
| ------------------------------ | --------------- | --------------- |
| `trim()` + `split()` + reverse | O(n)            | O(n)            |
| Right-to-left two pointers     | O(n)            | O(n) for output |

**Important distinction:** The optimized approach avoids creating the intermediate words array. However, the output itself requires O(n) space. Also, Java's `substring()` creates a new string, so the extracted words collectively require O(n) space.

The time complexity remains O(n), which is optimal.

## **Important Java concepts from this problem**

| Concept                 | What it does                                    |
| ----------------------- | ----------------------------------------------- |
| `trim()`                | Removes leading and trailing whitespace         |
| `split("\\s+")`         | Splits on one or more whitespace characters     |
| `substring(start, end)` | Extracts a string; end index is exclusive       |
| `StringBuilder`         | Efficiently constructs strings                  |
| `result.length()`       | Returns the number of characters in the builder |
| `append()`              | Adds characters or strings                      |
| `break`                 | Exits the loop                                  |
| `while`                 | Repeats as long as a condition is true          |

## **Revision card — Test your understanding**

**8-question knowledge check**

0/8 answered

**1. What exactly does LC 151 ask us to reverse?**

Characters inside each word

The order of words

The entire string character by character

**2. What does split("\\\s+") do?**

Splits on one or more whitespace characters

Splits on every alphabet

Removes all punctuation

**3. Why do we start from s.length() - 1 in the optimized approach?**

To reverse every character

To identify the last word first

To remove the first word

**4. What does substring(j + 1, i + 1) extract?**

The current word

The entire string

The previous word

**5. Why do we check result.length() > 0 before appending a space?**

To avoid a leading space

To avoid a trailing space

To skip empty words

**6. Why do we skip spaces before finding a word?**

To ignore repeated spaces

To remove letters

To reverse the characters

**7. What is the time complexity of the optimized solution?**

O(n²)

O(n)

O(log n)

**8. What is the auxiliary space complexity including the returned output?**

O(1)

O(log n)

O(n)

Check answersReset

## **Related problems for your Two Pointers / String pattern**

| LeetCode | Problem                    | Main concept                       |
| -------- | -------------------------- | ---------------------------------- |
| 125      | Valid Palindrome           | Opposite-direction pointers        |
| 151      | Reverse Words in a String  | String traversal + two pointers    |
| 344      | Reverse String             | Two pointers + swapping            |
| 345      | Reverse Vowels of a String | Two pointers + character filtering |
| 443      | String Compression         | Read/write pointers                |

**My recommendation:** Before moving to the next problem, try implementing LC 151 yourself without using `split()`. The important skill here is learning to identify word boundaries while traversing a string backward.
