# Hierarchical Inheritance in Python

This Python project demonstrates **Hierarchical Inheritance** using a base class `Details` and two derived classes `Employee` and `Patient`. The program collects and displays details for both employees and patients.

## 🎯 Aim

To write a Python program that uses **Hierarchical Inheritance** to input and display **Employee** and **Patient** details.

## 📘 Description

- **Base Class:** `Details`
  - Stores common attributes: `name`, `age`
  - Provides methods: `getName()`, `getAge()`

- **Derived Class 1:** `Employee`
  - Inherits from `Details`
  - Adds: `employee_id`, `department`
  - Method: `getEmployeeDetails()`

- **Derived Class 2:** `Patient`
  - Inherits from `Details`
  - Adds: `patient_id`, `disease`
  - Method: `getPatientDetails()`

## 🧠 Algorithm

1. Create base class `Details` with common attributes.
2. Create `Employee` class extending `Details`, adding employee-specific data.
3. Create `Patient` class extending `Details`, adding patient-specific data.
4. Get user input for employee and patient data.
5. Display collected information using class methods.

## Program
```
class Details:
    def __init__(self, name, age):
        self.name = name
        self.age = age

class Employee(Details):
    def getEmployeeDetails(self):
        print("Employee:", self.name, self.age)
        print("ID:", self.employee_id)
        print("Department:", self.department)

class Patient(Details):
    def getPatientDetails(self):
        print("Patient:", self.name, self.age)
        print("ID:", self.patient_id)
        print("Disease:", self.disease)

emp = Employee("Nivetha", 20)
emp.employee_id = "E101"
emp.department = "CSE"

pat = Patient("Divya", 45)
pat.patient_id = "P201"
pat.disease = "Fever"

emp.getEmployeeDetails()
pat.getPatientDetails()
```
## Sample Output
<img width="666" height="337" alt="image" src="https://github.com/user-attachments/assets/46acb58c-c5a7-4090-9cb2-9971c098bebb" />

##RESULT

the output was verified sucessfully
