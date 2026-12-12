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
