# Multilevel Inheritance Example in Python

This Python project demonstrates the concept of **Multilevel Inheritance** to collect and display the **name**, **age**, and **location** of a person.

## 🎯 Aim

To write a Python program that uses multilevel inheritance to get and display a person’s name, age, and location.

## 🧠 Algorithm

1. **Parent Class**  
   - `__init__(name)` initializes the `name` attribute.  
   - `getName()` returns the `name`.

2. **Child Class (inherits Parent)**  
   - `__init__(name, age)` initializes `name` using `super()` and adds `age`.  
   - `getAge()` returns the `age`.

3. **Grandchild Class (inherits Child)**  
   - `__init__(name, age, location)` initializes `name` and `age` using `super()` and adds `location`.  
   - `getLocation()` returns the `location`.

4. **Input & Output**  
   - Take user input for name, age, and location.  
   - Create an instance of `Grandchild`.  
   - Print all details using class methods.

## Program
<img width="426" height="618" alt="image" src="https://github.com/user-attachments/assets/2562b6f6-0d7c-47d2-be98-8dc886c1c817" />
<img width="347" height="258" alt="image" src="https://github.com/user-attachments/assets/b5d7627f-ecf4-48b5-b961-58a9471fbb6d" />


## Sample Output
<img width="197" height="105" alt="image" src="https://github.com/user-attachments/assets/ceb4ffad-9dc0-4ff2-bacd-88d9858994f9" />

## Result
Thus, a Python program that uses multilevel inheritance to get and display a person’s name, age, and location was written and executed successfully, the output was verified.
