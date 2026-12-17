# 🔺 Looping(Patterns)-Pascal's Triangle Generator in Python

This project demonstrates a simple Python program to generate **Pascal’s Triangle**, where the number of rows is provided by the user.

---

## 🎯 Aim

To write a Python program that generates **Pascal's Triangle** using numbers. The number of rows is accepted from the user.

---

## 🧠 Algorithm

1. Start the program.
2. Input the number of rows from the user.
3. Loop from 0 to the number of rows.
4. For each row:
   - Print appropriate spaces to shape the triangle.
   - Compute values using the formula:  
     \[
     C(n, k) = \frac{n!}{k!(n-k)!}
     \]
5. Print all rows of Pascal’s Triangle.
6. End the program.

---

## 🧪 Program
# Pascal's Triangle Generator

n = int(input("Enter the number of rows: "))

for i in range(n):
    # Print spaces for triangle shape
    print(" " * (n - i), end="")

    # Generate Pascal's Triangle values
    num = 1
    for j in range(i + 1):
        print(num, end=" ")
        num = num * (i - j) // (j + 1)

    print()

## Sample Output
Enter the number of rows: 5

   Enter the number of rows: 5

  <img width="732" height="578" alt="image" src="https://github.com/user-attachments/assets/e803897f-202a-4bf1-b002-da1ae46daae9" />

## Result

Thus, the Python program to generate Pascal's Triangle using looping statements was successfully executed, and the triangle was displayed based on the number of rows entered by the user.
