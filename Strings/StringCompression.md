# **LeetCode 443 — String Compression**



Medium

Strings · Two Pointers · In-place Modification



**Problem:** Given an array of characters `chars`, compress it in place using the following rules:

1. If a character appears only once consecutively, write just that character.
2. If a character appears multiple times consecutively, write the character followed by its count.
3. If the count is `1`, do not write the number `1`.
4. Return the length of the compressed array.

You must modify the original array and use only \\(O(1)\\) extra space.

### **Examples**

```plaintext
Input:  chars = ["a","a","b","b","c","c","c"]

Output: 6

Modified array (first 6 positions):
["a","2","b","2","c","3"]
```

```plaintext
Input:  chars = ["a"]

Output: 1

Modified array:
["a"]
```

```plaintext
Input:  chars = ["a","b","b","b","b","b","b","b","b","b","b","b"]

Output: 4

Modified array (first 4 positions):
["a","b","1","1"]
```

Notice that the number `12` is stored as two separate characters: `'1'` and `'2'`.

## **1. Understand the problem**

We are not creating a new compressed array.

We must modify the original `chars` array itself.

For example:

```plaintext
Original:
Index:  0  1  2  3  4  5  6
        a  a  b  b  c  c  c

Compressed:
Index:  0  1  2  3  4  5
        a  2  b  2  c  3
```

The answer is `6`, because the compressed result occupies six positions.

Important distinction:

- `chars.length` remains the original array length.
- The returned integer tells us how many positions contain the compressed result.
- Anything after the returned length can be ignored.

## **2. Solve a small example manually**

Consider:

```plaintext
chars = ["a","a","a","b","b","c"]
```

Let's group consecutive identical characters:

| Character | Frequency | Compressed representation |
| --------- | --------- | ------------------------- |
| a         | 3         | a, 3                      |
| b         | 2         | b, 2                      |
| c         | 1         | c                         |

Therefore:

```plaintext
["a","3","b","2","c"]
```

Compressed length:

\\[ 2+2+1=5 \\]

The answer is `5`.

One important detail: we count consecutive occurrences, not total occurrences throughout the array.

For example:

```plaintext
["a","a","b","a","a"]
```

The groups are:

```plaintext
aa | b | aa
```

The compressed output is:

```plaintext
["a","2","b","a","2"]
```

We cannot combine the two groups of `a` because they are separated by `b`.

## **3. Derive the brute-force approach**

Let's first think about how we would solve this without worrying about in-place modification.

We could:

1. Create a new `StringBuilder`.
2. Start traversing the array.
3. Count consecutive occurrences of the current character.
4. Append the character to the builder.
5. If its count is greater than one, append the count.
6. Move to the next group.
7. Copy the compressed result back into the original array.

For example:

```plaintext
chars = ["a","a","a","b","b","c"]
```

We process:

- `a`: count = 3 → append `"a3"`.
- `b`: count = 2 → append `"b2"`.
- `c`: count = 1 → append `"c"`.

Result:

```plaintext
StringBuilder = "a3b2c"
```

Then copy it into `chars`.

This approach is easy to understand, but it creates an additional data structure.

The problem explicitly asks us to modify the array in place using constant extra space.

Can we write directly into the original array?

Yes.

## **4. Dry-run the brute-force approach**

For:

```plaintext
chars = ["a","a","b","b","c"]
```

| Current character | Count | Builder after processing |
| ----------------- | ----- | ------------------------ |
| a                 | 2     | `"a2"`                   |
| b                 | 2     | `"a2b2"`                 |
| c                 | 1     | `"a2b2c"`                |

Final result:

```plaintext
"a2b2c"
```

**Brute-force Java code:**

```java
class Solution {
    public int compress(char[] chars) {

        // Create an additional builder for the compressed result.
        StringBuilder result = new StringBuilder();

        // Pointer used to traverse the original array.
        int i = 0;

        // Process each group of consecutive characters.
        while (i < chars.length) {

            // Store the current character.
            char current = chars[i];

            // Count how many times it appears consecutively.
            int count = 0;

            // Continue while the characters are identical.
            while (i < chars.length && chars[i] == current) {
                count++;
                i++;
            }

            // Append the character once.
            result.append(current);

            // Append the count only when it is greater than one.
            if (count > 1) {
                result.append(count);
            }
        }

        // Copy the compressed result back into the original array.
        for (int j = 0; j < result.length(); j++) {
            chars[j] = result.charAt(j);
        }

        // Return the compressed length.
        return result.length();
    }
}
```

## **5. Analyze brute-force complexity**

Let `n` be the original array length.

| Operation                   | Complexity |
| --------------------------- | ---------- |
| Traverse the original array | O(n)       |
| Build compressed result     | O(n)       |
| Copy result back            | O(n)       |

Total:

\\[ O(n) \\]

Space:

\\[ O(n) \\]

The main problem is the additional `StringBuilder`.

We need to eliminate it.

## **6. Derive the optimized approach — Two Pointers**

This is where the two-pointer technique becomes useful.

We will use two pointers:

**Read pointer**

i

Reads the original characters and identifies groups of consecutive identical characters.

**Write pointer**

write

Writes the compressed result directly into the original array.

The idea is simple:

- `i` reads the array.
- `write` writes the compressed result.
- Both move forward, but they serve different purposes.

### **Step A: Identify a group**

Consider:

```plaintext
chars = ["a","a","a","b","b","c"]
```

Initially:

```plaintext
i = 0
write = 0
```

The character at `i` is `'a'`.

We count how many consecutive `'a'` characters exist.

```plaintext
a a a b b c
^
i
```

We find three occurrences.

Now:

```plaintext
count = 3
i = 3
```

The first group has been completely read.

### **Step B: Write the character**

Write `'a'` at the `write` position.

```java
chars[write] = current;
write++;
```

Now:

```plaintext
a a a b b c
^
write = 1
```

### **Step C: Write the count**

Since the count is greater than one, we need to write `3`.

```java
chars[write] = (char) (count + '0');
write++;
```

For a single-digit count, this works because character arithmetic converts the integer into its corresponding digit character.

But what happens when the count is `12`?

We cannot write it as a single character.

We need to convert the integer into a string and write each digit separately.

```java
for (char digit : String.valueOf(count).toCharArray()) {
    chars[write] = digit;
    write++;
}
```

This handles counts such as `2`, `12`, `100`, and so on.

### **Step D: Move to the next group**

We repeat the same process for `'b'` and `'c'`.

Eventually:

```plaintext
Original array:
["a","a","a","b","b","c"]

Compressed portion:
["a","3","b","2","c"]
```

The returned length is `5`.

### **Why is it safe to overwrite the original array?**

This is the most important question.

We always read an entire group before writing its compressed representation.

Also, the compressed representation of a group never requires more positions than the original group:

- A group of one character writes one character.
- A group of two characters writes two characters.
- A group of three characters writes two characters.
- A group of twelve characters writes three characters.

Therefore, `write` never moves ahead of the unread portion of the array.

We don't destroy characters that we still need to read.

## **7. Dry-run the optimized approach**

Let's take:

```plaintext
chars = ["a","a","a","b","b","c"]
```

Initial state:

```plaintext
i = 0
write = 0
```

### **First group:&#x20;**`aaa`

Read all three `a` characters.

```plaintext
count = 3
i = 3
```

Write `'a'`, then `'3'`.

```plaintext
Array:  ["a","3","a","b","b","c"]
write = 2
```

### **Second group:&#x20;**`bb`

Read both `b` characters.

```plaintext
count = 2
i = 5
```

Write `'b'`, then `'2'`.

```plaintext
Array:  ["a","3","b","2","b","c"]
write = 4
```

### **Third group:&#x20;**`c`

Read one `c`.

```plaintext
count = 1
i = 6
```

Write only `'c'`.

```plaintext
Array:  ["a","3","b","2","c","c"]
write = 5
```

**Final result**

# **5**

Returned compressed length

**a**

**3**

**b**

**2**

**c**

Only the first five positions matter.

### **What if the count is 12?**

Consider:

```plaintext
chars = ["a","a","a","a","a","a","a","a","a","a","a","a"]
```

We count twelve consecutive `a` characters.

The compressed representation is:

```plaintext
["a","1","2"]
```

The write process is:

| Step | Value written | write after writing |
| ---- | ------------- | ------------------- |
| 1    | `'a'`         | 1                   |
| 2    | `'1'`         | 2                   |
| 3    | `'2'`         | 3                   |

Returned length = `3`.

This is why we use `String.valueOf(count)` instead of assuming the count is a single digit.

## **8. Optimized Java code**

This is the recommended LeetCode solution:

```java
class Solution {
    public int compress(char[] chars) {

        // Read pointer: identifies groups in the original array.
        int i = 0;

        // Write pointer: stores the compressed characters.
        int write = 0;

        // Continue until every original group has been processed.
        while (i < chars.length) {

            // Remember the character of the current group.
            char current = chars[i];

            // Count consecutive occurrences of this character.
            int count = 0;

            // Read all consecutive occurrences of current.
            while (i < chars.length && chars[i] == current) {

                // Increase the frequency.
                count++;

                // Move to the next character.
                i++;
            }

            // Write the character once into the array.
            chars[write] = current;

            // Move the write pointer forward.
            write++;

            // Only write the count if it is greater than one.
            if (count > 1) {

                // Convert the integer count into individual digit characters.
                String countString = String.valueOf(count);

                // Write each digit into the original array.
                for (int j = 0; j < countString.length(); j++) {

                    // Write the current digit.
                    chars[write] = countString.charAt(j);

                    // Move the write pointer forward.
                    write++;
                }
            }
        }

        // The write pointer represents the compressed array length.
        return write;
    }
}
```

### **Understand the Java concepts**

**1. Why&#x20;**`String.valueOf(count)`**?**

It converts an integer into a string.

```java
int count = 12;

String countString = String.valueOf(count);
```

Now:

```plaintext
countString = "12"
```

We can access its digits individually using `charAt()`.

**2. Why return&#x20;**`write`**?**

Every time we write a character into the compressed array, we increment `write`.

Therefore, when the entire array has been processed, `write` equals the number of characters in the compressed result.

**3. Why do we increment&#x20;**`i`**&#x20;inside the inner loop?**

Because we need to consume the entire current group before processing the next group.

**4. Why do we increment&#x20;**`write`**&#x20;separately?**

Because reading and writing are different operations. The read pointer may move several positions while the write pointer moves fewer positions.

### **Complexity comparison**

| Approach                       | Time | Auxiliary space |
| ------------------------------ | ---- | --------------- |
| Brute force with StringBuilder | O(n) | O(n)            |
| Two pointers, in place         | O(n) | O(1)            |

- Time: \\(O(n)\\). Every original character is read once, and the total number of written characters is at most `n`.
- Auxiliary space: \\(O(1)\\). We use fixed variables. The temporary count string has at most \\(O(\log n)\\) characters; since the input is a character array, this is technically not strict constant space if counted. To make the implementation strictly \\(O(1)\\), we can write the digits using an integer divisor or a fixed-size digit buffer. LeetCode's standard two-pointer solution commonly uses `String.valueOf(count)`.

## **Revision card — 8 questions**

**Test yourself**

0/8 revealed

**1. What does LeetCode 443 ask us to return?**

Reveal answer

**2. What is the job of the read pointer i?**

Reveal answer

**3. What is the job of write?**

Reveal answer

**4. Why do we count a complete group before writing?**

Reveal answer

**5. When do we omit the count?**

Reveal answer

**6. Why can't we use (char)(count + '0') for every count?**

Reveal answer

**7. Why does the algorithm return write?**

Reveal answer

**8. What is the optimized time and auxiliary-space complexity?**

Reveal answer

Reset questions

## **What to remember for interviews**

- **Pattern:** Two Pointers — Read and Write.
- **Read pointer:** Finds groups.
- **Write pointer:** Builds compressed output in place.
- **Important condition:** Write count only when `count > 1`.
- **Important Java method:** `String.valueOf(count)`.
- **Return:** `write`.

**Next logical practice:** LC 26 — Remove Duplicates from Sorted Array. It uses the same read/write pointer idea, but instead of compressing groups, you keep only unique elements.
