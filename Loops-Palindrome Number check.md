## Loops in Python: Palindrome Number Checker

## 🎯 Aim
To write a Python program that checks whether a given number is a **palindrome** using loops.

## 🧠 Algorithm
1. Get input from the user and assign it to a variable `num`.
2. Assign the value of `num` to a temporary variable `temp`.
3. Initialize a variable `rev` to 0 (used to store the reversed number).
4. Use a `while` loop to reverse the digits:
   - While `temp > 0`:
     - `rev = (10 * rev) + temp % 10`
     - `temp = temp // 10`
5. After the loop, compare `rev` with `num`:
   - If equal, print that the number is a palindrome.
   - Else, print that it is not a palindrome.

## 🧾 Program
# Palindrome Number Checker

num = int(input("Enter a number: "))

temp = num

rev = 0

while temp > 0:

    rev = (10 * rev) + (temp % 10)
    temp = temp // 10

if rev == num:

    print(num, "is a Palindrome")
    
else:

    print(num, "is not a Palindrome")
## Output
Example 1:

Enter a number: 121

121 is a Palindrome

Example 2: 

Enter a number: 123

123 is not a Palindrome
## Result
Thus, the Python program to check whether a given number is a palindrome using a while loop was successfully executed.
