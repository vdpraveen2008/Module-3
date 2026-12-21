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
~~~
# Program to check whether the string "google" is a palindrome

s = "google"

rev = s[::-1]

if s == rev:
    print(s, "is a palindrome")
else:
    print(s, "is not a palindrome")
~~~
## Output
<img width="451" height="43" alt="750332785-622ca2e4-594d-4fbe-9a58-8add9da2e005" src="https://github.com/user-attachments/assets/731ff4f2-cab9-4e3d-8a93-0e99b4b2d04c" />

## Result
Successfully wrote a Python program to check whether the string "google" is a palindrome or not, without using built-in palindrome checking functions.


