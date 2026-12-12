# Destructor in Python

This project demonstrates how to implement a **destructor** in Python using a simple class.

## 🚀 Overview

The program defines a class `Demo` with:

- A **constructor** `__init__` that initializes an instance variable and prints a message.
- A **destructor** `__del__` that prints a message when the object is destroyed.

## 🧠 Algorithm

1. Define a class named `Demo`.
2. Inside the class, define the `__init__` method:
   - Initialize an instance variable `status` with the value `"Alive"`.
   - Print the value of `status`.
3. Define the `__del__` method:
   - Print a message indicating the object is being destroyed.
4. Outside the class:
   - Create an instance of the `Demo` class.
   - Delete the object using the `del` keyword.
## Program
<img width="460" height="285" alt="image" src="https://github.com/user-attachments/assets/5ead9b3d-94dd-4b83-9308-7c3276cd31a2" />


## 🧪 Output
<img width="278" height="72" alt="image" src="https://github.com/user-attachments/assets/ef5f4352-a481-4e2f-af54-4ee68861201c" />

## Result
Thus, The program prints “Alive” when the object is created, then prints “Object is being destroyed.” when it is deleted.
