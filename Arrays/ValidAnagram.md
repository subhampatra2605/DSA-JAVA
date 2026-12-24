# **LeetCode 242 — Valid Anagram**

**Pattern:** Hashing / Frequency Counting\
**Difficulty:** Easy\
**Goal:** Determine whether two strings contain exactly the same characters with the same frequencies.

Let's solve it using our 8-step framework.

## **1. Understand the problem**

**Problem statement:**

Given two strings `s` and `t`, return `true` if `t` is an anagram of `s`, and `false` otherwise.

An **anagram** is a word or string formed by rearranging all the characters of another string.

Examples:

```plaintext
s = "anagram"
t = "nagaram"

Output: true
```

Both strings contain:

- `a` → 3 times
- `n` → 1 time
- `g` → 1 time
- `r` → 1 time
- `m` → 1 time

Another example:

```plaintext
s = "rat"
t = "car"

Output: false
```

Why? Their character frequencies are different.

**Important observations:**

1. Both strings must have the same length.
2. Every character must appear the same number of times in both strings.
3. Character order does not matter.
4. We cannot ignore repeated characters.

**Question to ask ourselves:**

How can we check that two strings contain exactly the same characters and frequencies without worrying about their order?

## **2. Solve a small example manually**

Consider:

```plaintext
s = "listen"
t = "silent"
```

Let's count the characters.

| Character | Frequency in `s` | Frequency in `t` |
| --------- | ---------------- | ---------------- |
| l         | 1                | 1                |
| i         | 1                | 1                |
| s         | 1                | 1                |
| t         | 1                | 1                |
| e         | 1                | 1                |
| n         | 1                | 1                |

Every character has the same frequency.

Therefore:

```plaintext
Output: true
```

Now consider:

```plaintext
s = "aabb"
t = "abbb"
```

| Character | Frequency in `s` | Frequency in `t` |
| --------- | ---------------- | ---------------- |
| a         | 2                | 1                |
| b         | 2                | 3                |

The frequencies don't match.

Therefore:

```plaintext
Output: false
```

This tells us something important: **checking whether both strings contain the same distinct characters is not enough. We must also compare their frequencies.**

## **3. Derive the brute-force approach**

Before optimizing, let's think about the simplest possible solution.

**Idea: Sort both strings.**

If two strings are anagrams, sorting their characters will produce exactly the same result.

Example:

```plaintext
s = "anagram"
t = "nagaram"
```

After sorting:

```plaintext
s = "aaagmnr"
t = "aaagmnr"
```

Both sorted strings are equal.

### **Algorithm**

1. Check whether both strings have equal lengths.
2. Convert both strings into character arrays.
3. Sort both arrays.
4. Compare the sorted arrays.
5. If equal, return `true`; otherwise, return `false`.

### **Java code — brute force**

```java
import java.util.Arrays;

class Solution {
    public boolean isAnagram(String s, String t) {

        // Step 1: Anagrams must have equal lengths.
        // If lengths differ, they cannot contain the same characters.
        if (s.length() != t.length()) {
            return false;
        }

        // Step 2: Convert both strings into character arrays.
        char[] arr1 = s.toCharArray();
        char[] arr2 = t.toCharArray();

        // Step 3: Sort both character arrays.
        // Sorting puts the same characters in the same order.
        Arrays.sort(arr1);
        Arrays.sort(arr2);

        // Step 4: Compare both sorted arrays.
        // If they are equal, the original strings are anagrams.
        return Arrays.equals(arr1, arr2);
    }
}
```

## **4. Dry-run the brute-force approach**

Input:

```plaintext
s = "anagram"
t = "nagaram"
```

| Step | Operation         | Result                                                              |
| ---- | ----------------- | ------------------------------------------------------------------- |
| 1    | Compare lengths   | 7 = 7                                                               |
| 2    | Convert to arrays | `['a','n','a','g','r','a','m']` and `['n','a','g','a','r','a','m']` |
| 3    | Sort first array  | `['a','a','a','g','m','n','r']`                                     |
| 4    | Sort second array | `['a','a','a','g','m','n','r']`                                     |
| 5    | Compare arrays    | Equal                                                               |
| 6    | Return            | `true`                                                              |

**Unsuccessful case:**

```plaintext
s = "rat"
t = "car"
```

Sorted results:

```plaintext
s = "art"
t = "acr"
```

They are different, so we return `false`.

## **5. Analyze complexity and identify the bottleneck**

Let `n` represent the length of each string.

| Operation                 | Time complexity |
| ------------------------- | --------------- |
| Length comparison         | O(1)            |
| Convert strings to arrays | O(n)            |
| Sort first array          | O(n log n)      |
| Sort second array         | O(n log n)      |
| Compare arrays            | O(n)            |

Overall:

\\[ O(n\log n) \\]

**Space complexity:** O(n) for the two character arrays.

### **Can we do better?**

Think about what sorting actually accomplishes.

We sort both strings just to compare character frequencies.

But do we really need to arrange characters in order?

No.

We only need to know how many times each character appears.

That leads us to the optimized approach: **HashMap or frequency counting.**

## **6. Derive the optimized approach**

### **Understanding the frequency-counting idea**

Suppose:

```plaintext
s = "anagram"
```

We can count how many times each character appears:

```plaintext
a → 3
n → 1
g → 1
r → 1
m → 1
```

We can store this information in a HashMap:

```java
Map<Character, Integer> map = new HashMap<>();
```

Here:

- `Character` is the key.
- `Integer` is the frequency.
- `map.get('a')` retrieves the frequency of `'a'`.
- `map.put('a', 3)` stores the frequency of `'a'` as 3.

### **Approach: Two HashMaps**

We can create one frequency map for each string and compare them.

But there is an even better approach: **use a single frequency map.**

### **Single HashMap approach**

We will:

1. Count every character in `s`.
2. Decrease the count whenever we encounter that character in `t`.
3. If a character in `t` does not exist in the map, return `false`.
4. If a character's frequency becomes negative, return `false`.
5. If all characters match, return `true`.

Let's understand why this works.

Consider:

```plaintext
s = "anagram"
t = "nagaram"
```

**First, process&#x20;**`s`**:**

For every character, increase its frequency by 1.

| Character | Operation | Map                               |
| --------- | --------- | --------------------------------- |
| a         | +1        | a → 1                             |
| n         | +1        | a → 1, n → 1                      |
| a         | +1        | a → 2, n → 1                      |
| g         | +1        | a → 2, n → 1, g → 1               |
| r         | +1        | a → 2, n → 1, g → 1, r → 1        |
| a         | +1        | a → 3, n → 1, g → 1, r → 1        |
| m         | +1        | a → 3, n → 1, g → 1, r → 1, m → 1 |

Now process `t`.

For every character, decrease its frequency by 1.

| Character from `t` | Operation | Frequency after operation |
| ------------------ | --------- | ------------------------- |
| n                  | n - 1     | 0                         |
| a                  | a - 1     | 2                         |
| g                  | g - 1     | 0                         |
| a                  | a - 1     | 1                         |
| r                  | r - 1     | 0                         |
| a                  | a - 1     | 0                         |
| m                  | m - 1     | 0                         |

All frequencies reach zero.

That means every character in `s` has been matched exactly by a character in `t`.

**Why check for negative frequency?**

Consider:

```plaintext
s = "aab"
t = "abb"
```

After processing `s`:

```plaintext
a → 2
b → 1
```

Now process `t`:

| Character | Frequency after decrement |
| --------- | ------------------------- |
| a         | 1                         |
| b         | 0                         |
| b         | -1                        |

The second `b` makes the frequency negative.

That means `t` contains more occurrences of `b` than `s`.

Therefore, return `false`.

### **Why check whether the key exists?**

Consider:

```plaintext
s = "abc"
t = "abd"
```

When we reach `d`, it doesn't exist in our frequency map.

That means `t` contains a character that `s` doesn't have.

So we immediately return `false`.

## **7. Dry-run the optimized approach**

Input:

```plaintext
s = "aabb"
t = "abab"
```

**Phase 1 — Build frequency map from&#x20;**`s`**:**

| Index | Character | Operation | Map      |
| ----- | --------- | --------- | -------- |
| 0     | a         | a → 1     | a:1      |
| 1     | a         | a → 2     | a:2      |
| 2     | b         | b → 1     | a:2, b:1 |
| 3     | b         | b → 2     | a:2, b:2 |

**Phase 2 — Decrease frequencies using&#x20;**`t`**:**

| Index | Character | Operation | Map      |
| ----- | --------- | --------- | -------- |
| 0     | a         | 2 - 1     | a:1, b:2 |
| 1     | b         | 2 - 1     | a:1, b:1 |
| 2     | a         | 1 - 1     | a:0, b:1 |
| 3     | b         | 1 - 1     | a:0, b:0 |

All frequencies are zero.

Output:

```plaintext
true
```

### **Edge cases**

| Input `s` | Input `t` | Expected |
| --------- | --------- | -------- |
| `"a"`     | `"a"`     | true     |
| `"a"`     | `"b"`     | false    |
| `"ab"`    | `"ba"`    | true     |
| `"aab"`   | `"abb"`   | false    |
| `""`      | `""`      | true     |
| `"abc"`   | `"ab"`    | false    |

## **8. Write the optimized Java code**

### **Java concepts we need**

- `HashMap`: Stores character-frequency pairs.
- `getOrDefault(key, defaultValue)`: Returns the existing value or a default if the key doesn't exist.
- `put()`: Inserts or updates a key-value pair.
- `containsKey()`: Checks whether a key exists.
- `get()`: Retrieves the value associated with a key.

### **Complete Java code**

```java
import java.util.HashMap;
import java.util.Map;

class Solution {

    public boolean isAnagram(String s, String t) {

        // Step 1: If the lengths are different,
        // the strings cannot be anagrams.
        if (s.length() != t.length()) {
            return false;
        }

        // Step 2: Create a HashMap.
        // Character is the key.
        // Integer is the frequency of that character.
        Map<Character, Integer> map = new HashMap<>();

        // Step 3: Traverse the first string.
        // Count the frequency of every character.
        for (int i = 0; i < s.length(); i++) {

            // Get the current character.
            char ch = s.charAt(i);

            // If the character exists, get its current frequency.
            // Otherwise, use 0 as its default frequency.
            int frequency = map.getOrDefault(ch, 0);

            // Increase the character's frequency by 1.
            map.put(ch, frequency + 1);
        }

        // Step 4: Traverse the second string.
        // Match its characters against the stored frequencies.
        for (int i = 0; i < t.length(); i++) {

            // Get the current character from the second string.
            char ch = t.charAt(i);

            // Check whether this character exists in the map.
            // If it doesn't, the strings cannot be anagrams.
            if (!map.containsKey(ch)) {
                return false;
            }

            // Get the current frequency of this character.
            int frequency = map.get(ch);

            // If its frequency is already 0,
            // the second string contains this character too many times.
            if (frequency == 0) {
                return false;
            }

            // Decrease the frequency because we matched this occurrence.
            map.put(ch, frequency - 1);
        }

        // Step 5: All characters have been matched successfully.
        return true;
    }
}
```

### **Complexity analysis**

| Approach       | Time complexity | Space complexity |
| -------------- | --------------- | ---------------- |
| Sorting        | O(n log n)      | O(n)             |
| Two HashMaps   | O(n) average    | O(n)             |
| Single HashMap | O(n) average    | O(n)             |

The single HashMap approach takes O(n) average time because we traverse each string once, and HashMap operations take O(1) average time.

## **Bonus: Can we optimize further using an array?**

Yes! If the problem guarantees that both strings contain only lowercase English letters (`a` to `z`), we don't need a HashMap.

We can use an integer array of size 26.

Why 26?

Because there are exactly 26 lowercase English letters.

The character-to-index conversion is:

```java
'a' - 'a' = 0
'b' - 'a' = 1
'c' - 'a' = 2
...
'z' - 'a' = 25
```

### **Optimized Java solution — frequency array**

```java
class Solution {

    public boolean isAnagram(String s, String t) {

        // If lengths differ, they cannot be anagrams.
        if (s.length() != t.length()) {
            return false;
        }

        // Create an array to store frequencies of 26 letters.
        int[] frequency = new int[26];

        // Increase frequency for characters in s.
        for (int i = 0; i < s.length(); i++) {
            frequency[s.charAt(i) - 'a']++;
        }

        // Decrease frequency for characters in t.
        for (int i = 0; i < t.length(); i++) {

            // Convert the current character into an array index.
            int index = t.charAt(i) - 'a';

            // Decrease its frequency.
            frequency[index]--;

            // A negative frequency means t has too many occurrences.
            if (frequency[index] < 0) {
                return false;
            }
        }

        // Every character matched successfully.
        return true;
    }
}
```

Recommended for lowercase English letters

- Time: O(n)
- Auxiliary space: O(1), because the array always has 26 elements.

If the input can contain arbitrary characters, the HashMap approach is more flexible.

## **Revision card**

Before moving on, make sure you can answer these eight questions without looking above.

1. What exactly makes two strings anagrams?
2. Why must their lengths be equal?
3. How does sorting help solve this problem?
4. Why is sorting O(n log n)?
5. What information does our HashMap store?
6. Why do we increment frequencies for `s` and decrement them for `t`?
7. Why do we return `false` if a character is missing or its frequency is zero before decrementing?
8. Why can an array of size 26 replace the HashMap for lowercase English letters?

**Your key takeaway:** Anagrams are fundamentally a frequency-counting problem. Sorting is one way to compare them, but hashing or frequency arrays let us compare them in linear time.
