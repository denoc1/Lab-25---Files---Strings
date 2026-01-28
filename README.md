# Lab-25---Files---Strings
# Fruit Name Word Length Table

## Summary
Read fruit names from a file and create a table showing how many fruits have each word length (2 letters, 3 letters, 4 letters, etc.).
---

## Instructions

1. **Read fruit names** from a file (`fruits.txt`), one per line.
   - Ignore blank lines.
   - Remove any leading or trailing spaces.
   - Convert all words to lowercase.

2. **Store the words** in a String array.
   - Use **two-pass reading**:
     - First pass: count the number of valid lines (non-blank).
     - Second pass: populate the array with the words.

3. **Create a frequency table** showing how many words have each length.
   - Determine the **minimum and maximum word lengths** to define the range of the table.

4. **Display the results** in a clear table format.  
   Example:  (Your output should look something like this - these are the values you should get!)
```
Word Length | Count

          3 | 1
          4 | 4
          5 | 2
          6 | 2
          7 | 2
          9 | 1
         10 | 2

```

