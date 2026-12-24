# **LeetCode 49 — Group Anagrams**

Medium

Hashing

Strings

**Core pattern:** HashMap + Frequency Counting / Sorting

This problem builds directly on Valid Anagram (LC 242). Previously, we checked whether two strings were anagrams. Now, we need to group multiple strings that are anagrams of one another.

## **1. Understand the problem**

**Problem statement:**

Given an array of strings `strs`, group the anagrams together. You can return the answer in any order.

Anagrams are strings containing the same characters with the same frequencies, but possibly in a different order.

**Example 1:**

```plaintext
Input:
strs = ["eat", "tea", "tan", "ate", "nat", "bat"]

Output:
[
    ["eat", "tea", "ate"],
    ["tan", "nat"],
    ["bat"]
]
```

Why?

- `"eat"`, `"tea"`, and `"ate"` contain the same characters.
- `"tan"` and `"nat"` contain the same characters.
- `"bat"` has no matching anagram in the array.

**Important observations:**

1. We need to group strings, not simply return `true` or `false`.
2. The order of characters doesn't matter when identifying anagrams.
3. The order of groups in the final answer doesn't matter.
4. Every original string must appear in exactly one group.

**Question to ask ourselves:**

How can we identify that two strings belong to the same group without comparing every string against every other string?

## **2. Solve a small example manually**

Consider:

```plaintext
strs = ["abc", "bca", "xyz", "cab", "zyx"]
```

Let's manually identify the anagrams.

| String | Sorted characters | Group   |
| ------ | ----------------- | ------- |
| abc    | abc               | Group 1 |
| bca    | abc               | Group 1 |
| xyz    | xyz               | Group 2 |
| cab    | abc               | Group 1 |
| zyx    | xyz               | Group 2 |

We can identify that strings with the same sorted characters belong to the same group.

Final result:

```plaintext
[
    ["abc", "bca", "cab"],
    ["xyz", "zyx"]
]
```

**Important insight:** Every anagram has the same sorted representation.

For example:

```plaintext
eat → aet
tea → aet
ate → aet
```

This sorted representation can act as a common identifier for the group.

## **3. Derive the brute-force approach**

Let's first think about how we could solve this without using a HashMap.

### **Idea: Compare every string with existing groups**

We can maintain a list of groups.

For each string:

1. Take the current string.
2. Compare it with a representative string from every existing group.
3. Check whether they are anagrams.
4. If an anagram group exists, add the string to that group.
5. Otherwise, create a new group.

We can use the logic from LC 242 to check whether two strings are anagrams.

### **Plain-English algorithm**

Suppose:

```plaintext
strs = ["eat", "tea", "tan", "ate"]
```

- Start with an empty group list.
- `"eat"` has no existing group, so create `[eat]`.
- `"tea"` is an anagram of `"eat"`, so add it to that group.
- `"tan"` is not an anagram of `"eat"`, so create `[tan]`.
- `"ate"` is an anagram of `"eat"`, so add it to the first group.

Result:

```plaintext
[
    ["eat", "tea", "ate"],
    ["tan"]
]
```

### **Java code — brute force**

```java
import java.util.ArrayList;
import java.util.List;

class Solution {

    public List<List<String>> groupAnagrams(String[] strs) {

        // Store all the anagram groups.
        List<List<String>> result = new ArrayList<>();

        // Traverse every string in the input array.
        for (String current : strs) {

            // Initially, assume the current string
            // does not belong to any existing group.
            boolean found = false;

            // Compare the current string with the first
            // string of every existing group.
            for (List<String> group : result) {

                // Get the representative string of this group.
                String representative = group.get(0);

                // Check whether both strings are anagrams.
                if (isAnagram(current, representative)) {

                    // Add the current string to the matching group.
                    group.add(current);

                    // Mark that we found an existing group.
                    found = true;

                    // No need to check the remaining groups.
                    break;
                }
            }

            // If no matching group was found,
            // create a new group containing this string.
            if (!found) {

                // Create a new list for the group.
                List<String> newGroup = new ArrayList<>();

                // Add the current string to the new group.
                newGroup.add(current);

                // Add the new group to the result.
                result.add(newGroup);
            }
        }

        // Return all the groups.
        return result;
    }

    // Helper method to check whether two strings are anagrams.
    private boolean isAnagram(String s, String t) {

        // Different lengths mean they cannot be anagrams.
        if (s.length() != t.length()) {
            return false;
        }

        // Create a frequency array for lowercase English letters.
        int[] frequency = new int[26];

        // Count characters from the first string.
        for (int i = 0; i < s.length(); i++) {
            frequency[s.charAt(i) - 'a']++;
        }

        // Decrease frequencies using the second string.
        for (int i = 0; i < t.length(); i++) {

            int index = t.charAt(i) - 'a';

            frequency[index]--;

            // A negative frequency means the strings differ.
            if (frequency[index] < 0) {
                return false;
            }
        }

        // All frequencies matched.
        return true;
    }
}
```

## **4. Dry-run the brute-force approach**

Input:

```plaintext
strs = ["eat", "tea", "tan", "ate"]
```

| Current string | Existing groups checked | Action                    | Result                     |
| -------------- | ----------------------- | ------------------------- | -------------------------- |
| eat            | None                    | Create new group          | `[[eat]]`                  |
| tea            | eat                     | Anagram, add to group     | `[[eat, tea]]`             |
| tan            | eat                     | Not anagram, create group | `[[eat, tea], [tan]]`      |
| ate            | eat                     | Anagram, add to group     | `[[eat, tea, ate], [tan]]` |

Final result:

```plaintext
[
    ["eat", "tea", "ate"],
    ["tan"]
]
```

### **What happens when the string doesn't match any group?**

For `"tan"`:

- Compare with `"eat"`.
- Character frequencies differ.
- No matching group exists.
- Create a new group.

### **Why is this approach inefficient?**

Imagine we have 10,000 strings and many different anagram groups.

For each new string, we might need to compare it against several existing groups. Each comparison also requires checking character frequencies.

We repeatedly perform work to discover whether a group already exists.

Can we avoid this repeated searching?

Yes. This is where HashMap becomes useful.

## **5. Analyze complexity and find the bottleneck**

Let:

- `n` = number of strings.
- `k` = maximum length of a string.

In the brute-force approach:

- We may compare a string against up to O(n) existing groups.
- Each anagram comparison takes O(k) time using frequency counting.

Therefore:

\\[ O(n^2 \cdot k) \\]

Auxiliary space for the group storage is O(nk), excluding temporary frequency arrays.

**Bottleneck:** Repeatedly comparing the current string with strings from existing groups.

Instead of searching for a matching group every time, can we directly identify which group a string belongs to?

## **6. Derive the optimized approach**

### **Idea: HashMap with sorted strings as keys**

Remember our observation from Step 2:

```plaintext
eat → aet
tea → aet
ate → aet
```

All anagrams produce the same sorted string.

So we can use that sorted string as a **key** in a HashMap.

The HashMap will store:

```plaintext
Key        → Value

"aet"      → ["eat", "tea", "ate"]
"ant"      → ["tan", "nat"]
"abt"      → ["bat"]
```

Here:

- Key = sorted representation of the string.
- Value = list of all strings having that representation.

### **Understand the HashMap structure**

```java
Map<String, List<String>> map = new HashMap<>();
```

Let's break it down.

- `Map` represents key-value pairs.
- `String` is the key, such as `"aet"`.
- `List<String>` is the value, such as `["eat", "tea", "ate"]`.
- `HashMap` implements the Map interface.

### **How do we insert strings?**

Suppose our current string is:

```plaintext
"eat"
```

First, convert it into a sorted key:

```plaintext
eat → aet
```

Now check whether `"aet"` already exists.

We can use:

```java
map.computeIfAbsent(key, k -> new ArrayList<>()).add(str);
```

Let's understand this carefully.

**What does&#x20;**`computeIfAbsent()`**&#x20;do?**

It checks whether a key exists in the HashMap.

- If the key already exists, it returns its existing value.
- If the key doesn't exist, it creates a new value using the provided function, stores it, and returns it.

For our problem:

```java
map.computeIfAbsent(key, k -> new ArrayList<>()).add(str);
```

Breakdown:

1. `key` is the sorted string.
2. If that key doesn't exist, `new ArrayList<>()` creates an empty list.
3. The list is stored against that key.
4. `.add(str)` adds the current original string to that list.

**Important:** We store the original string in the list, not its sorted version.

### **Step-by-step example**

Input:

```plaintext
["eat", "tea", "tan", "ate", "nat", "bat"]
```

Initially:

```plaintext
map = {}
```

**Iteration 1:&#x20;**`"eat"`

Sort it:

```plaintext
eat → aet
```

Key `"aet"` doesn't exist, so create a list and insert `"eat"`.

```plaintext
aet → [eat]
```

**Iteration 2:&#x20;**`"tea"`

Sort it:

```plaintext
tea → aet
```

Key `"aet"` already exists.

Add `"tea"` to the existing list.

```plaintext
aet → [eat, tea]
```

**Iteration 3:&#x20;**`"tan"`

Sort it:

```plaintext
tan → ant
```

Key `"ant"` doesn't exist.

Create a new list.

```plaintext
aet → [eat, tea]
ant → [tan]
```

**Iteration 4:&#x20;**`"ate"`

Sort it:

```plaintext
ate → aet
```

Key `"aet"` exists.

```plaintext
aet → [eat, tea, ate]
ant → [tan]
```

Continue similarly.

Final HashMap:

```plaintext
aet → [eat, tea, ate]
ant → [tan, nat]
abt → [bat]
```

Now we have all the groups!

### **How do we get the final answer?**

We need to return a `List<List<String>>`.

We can use:

```java
return new ArrayList<>(map.values());
```

Why?

- `map.values()` gives us all the values stored in the HashMap.
- Each value is a `List<String>`.
- `new ArrayList<>(...)` creates an ArrayList containing all those groups.

## **7. Dry-run the optimized approach**

Input:

```plaintext
strs = ["eat", "tea", "tan", "ate", "nat", "bat"]
```

| Iteration | Current string | Sorted key | Action                |
| --------- | -------------- | ---------- | --------------------- |
| 1         | eat            | aet        | Create `[eat]`        |
| 2         | tea            | aet        | Add to existing group |
| 3         | tan            | ant        | Create `[tan]`        |
| 4         | ate            | aet        | Add to existing group |
| 5         | nat            | ant        | Add to existing group |
| 6         | bat            | abt        | Create `[bat]`        |

Final map:

**HashMap after all iterations**

aet

**["eat", "tea", "ate"]**

ant

**["tan", "nat"]**

abt

**["bat"]**

Final output:

```plaintext
[
    ["eat", "tea", "ate"],
    ["tan", "nat"],
    ["bat"]
]
```

### **Edge cases**

| Input            | Expected groups      |
| ---------------- | -------------------- |
| `[""]`           | `[[""]]`             |
| `["a"]`          | `[["a"]]`            |
| `["abc", "bca"]` | `[["abc", "bca"]]`   |
| `["abc", "def"]` | `[["abc"], ["def"]]` |
| `["aaa", "aaa"]` | `[["aaa", "aaa"]]`   |

Notice that duplicate strings are also grouped together.

## **8. Write the optimized Java code**

### **Java concepts to understand**

Before looking at the code, remember these:

| Java concept            | Purpose                                   |
| ----------------------- | ----------------------------------------- |
| `toCharArray()`         | Converts a String into a character array  |
| `Arrays.sort()`         | Sorts the character array                 |
| `new String(charArray)` | Converts a character array back to String |
| `HashMap`               | Stores sorted key → group                 |
| `computeIfAbsent()`     | Creates a group if its key doesn't exist  |
| `map.values()`          | Retrieves all groups                      |

### **Complete Java solution**

```java
import java.util.ArrayList;
import java.util.Arrays;
import java.util.HashMap;
import java.util.List;
import java.util.Map;

class Solution {

    public List<List<String>> groupAnagrams(String[] strs) {

        // Step 1: Create a HashMap.
        // The key is the sorted representation of a string.
        // The value is the list of original strings belonging to that group.
        Map<String, List<String>> map = new HashMap<>();

        // Step 2: Traverse every string in the input array.
        for (String str : strs) {

            // Step 3: Convert the current string into a character array.
            char[] chars = str.toCharArray();

            // Step 4: Sort the character array.
            // All anagrams will produce the same sorted representation.
            Arrays.sort(chars);

            // Step 5: Convert the sorted character array back into a String.
            // This sorted string will act as our HashMap key.
            String key = new String(chars);

            // Step 6: Check whether the key exists in the HashMap.
            // If it doesn't exist, create a new empty ArrayList.
            // Then add the original string to the corresponding group.
            map.computeIfAbsent(key, k -> new ArrayList<>()).add(str);
        }

        // Step 7: Extract all the grouped lists from the HashMap.
        // Return them as a List of Lists.
        return new ArrayList<>(map.values());
    }
}
```

### **Complexity analysis**

Let:

- `n` = number of strings.
- `k` = maximum length of a string.

| Operation                              | Complexity                            |
| -------------------------------------- | ------------------------------------- |
| Traverse all strings                   | O(n)                                  |
| Convert each string to character array | O(k)                                  |
| Sort each character array              | O(k log k)                            |
| Create sorted key                      | O(k)                                  |
| HashMap insertion/lookup               | O(1) average, ignoring key processing |

Total time complexity:

\\[ \boxed{O(n \cdot k\log k)} \\]

Space complexity:

\\[ \boxed{O(nk)} \\]

This accounts for storing the grouped strings and the keys, with auxiliary temporary space for processing each string.

## **Bonus: Can we avoid sorting?**

Yes. We can use the frequency-counting idea from LC 242.

Instead of sorting each string, count its 26 lowercase English letters.

For example:

```plaintext
eat → [1,0,0,0,1,0,0,0,1,0,...]
tea → [1,0,0,0,1,0,0,0,1,0,...]
```

Both strings have the same frequency array.

We can convert that array into a unique String key and use it in the HashMap.

### **Frequency-based Java solution**

```java
import java.util.ArrayList;
import java.util.HashMap;
import java.util.List;
import java.util.Map;

class Solution {

    public List<List<String>> groupAnagrams(String[] strs) {

        // Store frequency-pattern keys and their anagram groups.
        Map<String, List<String>> map = new HashMap<>();

        // Process every string.
        for (String str : strs) {

            // Create a frequency array for 26 lowercase letters.
            int[] frequency = new int[26];

            // Count how many times each character appears.
            for (int i = 0; i < str.length(); i++) {

                // Convert the character into an index from 0 to 25.
                int index = str.charAt(i) - 'a';

                // Increase its frequency.
                frequency[index]++;
            }

            // Convert the frequency array into a String key.
            // Arrays.toString() produces a consistent representation.
            String key = java.util.Arrays.toString(frequency);

            // Create a new group if this frequency pattern is not present.
            // Add the original string to its corresponding group.
            map.computeIfAbsent(key, k -> new ArrayList<>()).add(str);
        }

        // Return all the groups.
        return new ArrayList<>(map.values());
    }
}
```

**Complexity:**

- Time: O(n × k), assuming fixed-size frequency-array key creation.
- Space: O(n × k) for the stored strings and keys.

This is useful when the problem guarantees lowercase English letters.

## **Final comparison and revision card**

| Approach                  | Time complexity | Best use                  |
| ------------------------- | --------------- | ------------------------- |
| Brute force comparisons   | O(n² × k)       | Understanding the problem |
| Sorting + HashMap         | O(n × k log k)  | Simple and intuitive      |
| Frequency array + HashMap | O(n × k)        | Lowercase English letters |

**My recommendation:** First master the sorting + HashMap approach. It is straightforward and teaches a very important DSA pattern: converting complex objects into a common key so that HashMap can group them efficiently.

### **Test your understanding**

**Quick knowledge check**

0/4 answered

**1. Why do eat, tea and ate have the same HashMap key?**

They have the same length

Their sorted characters are identical

HashMap automatically detects anagrams

**2. What does computeIfAbsent() do?**

Always creates a new list

Deletes an existing key

Creates and stores a value only if the key is missing

**3. Why do we store str instead of key in the group?**

We need to return the original strings

The key is always shorter

HashMap cannot store keys twice

**4. What is the sorting + HashMap time complexity?**

O(n²)

O(n × k log k)

O(n log n)

Check answers

**One key concept to remember:** In Group Anagrams, the sorted string is not the answer. It is the HashMap key that tells us which group the original string belongs to.
