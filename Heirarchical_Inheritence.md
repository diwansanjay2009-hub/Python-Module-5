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
~~~
# Base Class
class Details:
    def __init__(self):
        self.name = ""
        self.age = 0

    def setDetails(self):
        self.name = input("Enter Name: ")
        self.age = int(input("Enter Age: "))

    def getName(self):
        return self.name

    def getAge(self):
        return self.age


# Derived Class 1
class Employee(Details):
    def __init__(self):
        super().__init__()
        self.employee_id = ""
        self.department = ""

    def setEmployeeDetails(self):
        self.setDetails()
        self.employee_id = input("Enter Employee ID: ")
        self.department = input("Enter Department: ")

    def getEmployeeDetails(self):
        print("\n--- Employee Details ---")
        print("Name        :", self.getName())
        print("Age         :", self.getAge())
        print("Employee ID :", self.employee_id)
        print("Department  :", self.department)


# Derived Class 2
class Patient(Details):
    def __init__(self):
        super().__init__()
        self.patient_id = ""
        self.disease = ""

    def setPatientDetails(self):
        self.setDetails()
        self.patient_id = input("Enter Patient ID: ")
        self.disease = input("Enter Disease: ")

    def getPatientDetails(self):
        print("\n--- Patient Details ---")
        print("Name       :", self.getName())
        print("Age        :", self.getAge())
        print("Patient ID :", self.patient_id)
        print("Disease    :", self.disease)


# Main Execution
if __name__ == "__main__":
    print("Enter Employee Information:")
    emp = Employee()
    emp.setEmployeeDetails()

    print("\nEnter Patient Information:")
    pat = Patient()
    pat.setPatientDetails()

    # Displaying collected information
    emp.getEmployeeDetails()
    pat.getPatientDetails()


~~~
## Sample Output
~~~
Enter Employee Information:
Enter Name: Arjun Kumar
Enter Age: 32
Enter Employee ID: EMP104
Enter Department: Software Engineering

Enter Patient Information:
Enter Name: Meena Devi
Enter Age: 45
Enter Patient ID: PAT209
Enter Disease: Viral Fever

--- Employee Details ---
Name        : Arjun Kumar
Age         : 32
Employee ID : EMP104
Department  : Software Engineering

--- Patient Details ---
Name       : Meena Devi
Age        : 45
Patient ID : PAT209
Disease    : Viral Fever
~~~



