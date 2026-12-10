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
```
# Assign the string to a variable
s = "google"

# Reverse the string using slicing
rev = s[::-1]

# Compare the original string with the reversed string
if s == rev:
    print(s, "is a palindrome")
else:
    print(s, "is not a palindrome")
```
## Output
```
google is not a palindrome
```
## Result
The Python program to check whether a string is a palindrome was written and executed successfully. The string "google" reversed is "elgoog", which is not equal to the original string, so "google" is not a palindrome.

