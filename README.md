## Name:Keerthanaa Sree T
## Ref no.:212226040265
# List Operations in Python: Sum of List Items

## 🎯 Aim
To write a Python program that calculates the **sum of all elements** in a list.

## 🧠 Algorithm
1. Define a list of numbers.
2. Use Python’s built-in `sum()` function to calculate the total.
3. Print the result.

## 🧾 Program
```python
numbers = [2,4,6,8]
total = sum(numbers)
print("List:", numbers)
print("Sum of list items:", total)
```

## Output
<img width="633" height="207" alt="image" src="https://github.com/user-attachments/assets/5681969f-a9e5-48f3-a168-867c87ae0ed3" />

## Result
The program calculates and displays the sum of all elements in the list using `sum()`.


# Regex in Python: Filter Words Without the Letter 'e'

## 🎯 Aim
To write a Python program that filters out and returns all elements from a list **that do not contain the letter `'e'`**, using **regular expressions (regex)**.

## 🧠 Algorithm
1. Import the `re` module.
2. Initialize an empty list `l1` to store results.
3. Define a list of words:  
   `items = ['goal', 'new', 'user', 'sit', 'eat', 'dinner']`
4. Iterate through each word in the list:
   - Use `re.search(r"e", i)` to check if the word contains `'e'`.
   - If **not**, append the word to `l1`.
5. Print the final filtered list.

## 🧾 Program
```python
import re

l1 = []
items = ['goal', 'new', 'user', 'sit', 'eat', 'dinner']

for i in items:
    if not re.search(r"e", i):
        l1.append(i)

print("Words without 'e':", l1)
```

## Output
<img width="390" height="89" alt="image" src="https://github.com/user-attachments/assets/0cbc0878-974c-4b41-8817-900592574c50" />

## Result
The program filters out words containing `'e'` using `re.search()` and prints the remaining words.


# Module-3
# 🧹 Strings-Remove Nth Index Character from a String

## 🎯 Aim
To write a Python program that accepts a string and removes the character at a specified index.

## 🧠 Algorithm
1. Define a function named `remove` that takes the input string as an argument.
2. Read the index `n` from the user input.
3. Initialize an empty string `a` to store the new string.
4. Iterate over each index of the string using a `for` loop.
5. Check if the current index `i` is not equal to `n`.
6. If `i != n`, append the character at index `i` to string `a`.
7. After the loop, return the modified string `a`.
8. Print the final result.

## 💻 Program
```python
def remove(s):
    n = int(input("Enter the index to remove: "))
    a = ""
    for i in range(len(s)):
        if i != n:
            a += s[i]
    return a


text = input("Enter a string: ")
result = remove(text)
print("Modified string:", result)
```

## Output
<img width="624" height="198" alt="WhatsApp Image 2026-12-12 at 4 00 45 PM" src="https://github.com/user-attachments/assets/ccae3bdd-f64b-45d6-80b8-d3050a5c93f7" />

## Result
The program accepts a string and removes the character at the specified index `n`.


# Strings-Palindrome Check in Python (Without Built-in Functions)

## 🎯 Aim
To write a Python program to check whether the string `"google"` is a **palindrome** or not, without using built-in palindrome checking functions.

## 🧠 Algorithm
1. Assign the string `"google"` to a variable.
2. Reverse the string manually using slicing (`[::-1]`).
3. Compare the original string with the reversed string.
   - If they are equal, print that the string is a palindrome.
   - Otherwise, print that it is not a palindrome.
4. Execute the program.

## 🧾 Program
```python
text = "google"
reversed_text = text[::-1]

if text == reversed_text:
    print(text, "is a palindrome.")
else:
    print(text, "is not a palindrome.")
```
## Output
<img width="351" height="128" alt="image" src="https://github.com/user-attachments/assets/d08b2174-6009-4d4a-8607-1d9035bdb8fc" />

## Result
The program reverses `"google"` using string slicing `[::-1]` and verifies that it is not a palindrome.

# Tuple in Python: Check Element Existence

## 🎯 Aim
To write a Python program that checks if the element `'n'` and the element `8` exist within a given tuple.

## 🧠 Algorithm
1. Define a tuple `x` with some letters and numbers.
2. Use the `in` operator to check if the string `'n'` exists within the tuple.
3. Use the `in` operator to check if the integer `8` exists within the tuple.
4. Print the results.

## 🧾 Program

```python
x = ('p', 'y', 't', 'h', 'o', 'n', 3, 8, 12)
print("Tuple:", x)
print("'n' in tuple:", 'n' in x)
print("8 in tuple:", 8 in x)
```
## Output
<img width="588" height="241" alt="image" src="https://github.com/user-attachments/assets/801ea9cb-b516-4a03-a8d9-920eeb979b9a" />

## Result
The program checks whether `'n'` and `8` exist in the tuple using the `in` operator.
