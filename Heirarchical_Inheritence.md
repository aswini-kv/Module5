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

    def show_common_details(self):
        print("Name:", self.name)
        print("Age:", self.age)


class Employee(Details):
    def __init__(self, name, age, employee_id, department):
        super().__init__(name, age)
        self.employee_id = employee_id
        self.department = department

    def show_details(self):
        print("\nEmployee Details")
        self.show_common_details()
        print("Employee ID:", self.employee_id)
        print("Department:", self.department)


class Patient(Details):
    def __init__(self, name, age, patient_id, illness):
        super().__init__(name, age)
        self.patient_id = patient_id
        self.illness = illness

    def show_details(self):
        print("\nPatient Details")
        self.show_common_details()
        print("Patient ID:", self.patient_id)
        print("Illness:", self.illness)


print("Enter employee information:")
employee = Employee(
    input("Name: "),
    int(input("Age: ")),
    input("Employee ID: "),
    input("Department: ")
)

print("\nEnter patient information:")
patient = Patient(
    input("Name: "),
    int(input("Age: ")),
    input("Patient ID: "),
    input("Illness: ")
)

employee.show_details()
patient.show_details()
```
## Sample Output
```
Enter employee information:
Name: Ravi
Age: 30
Employee ID: E101
Department: Nursing

Enter patient information:
Name: Meena
Age: 45
Patient ID: P201
Illness: Fever

Employee Details
Name: Ravi
Age: 30
Employee ID: E101
Department: Nursing

Patient Details
Name: Meena
Age: 45
Patient ID: P201
Illness: Fever
```
## Result
Successfully wrote a Python program that uses **Hierarchical Inheritance** to input and display **Employee** and **Patient** details.
