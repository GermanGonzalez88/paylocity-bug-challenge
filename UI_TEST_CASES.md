\# UI Test Cases – Benefits Dashboard



Application URL:

https://wmxrwq14uc.execute-api.us-east-1.amazonaws.com/Prod/Account/Login



---



\## Employee Creation Tests



\### TC-UI-001

Test Case: Open Add Employee modal



Steps:

1\. Navigate to dashboard

2\. Click "Add Employee"



Expected Result:

Add Employee modal appears.



---



\### TC-UI-002

Test Case: Add employee with valid name



Steps:

1\. Click Add Employee

2\. Enter name "John Doe"

3\. Click Save



Expected Result:

Employee appears in table.



---



\### TC-UI-003

Test Case: Add employee with empty name



Steps:

1\. Leave name blank

2\. Click Save



Expected Result:

Validation error displayed.



---



\### TC-UI-004

Test Case: Add employee with spaces only



Steps:

1\. Enter "     "

2\. Click Save



Expected Result:

Validation error displayed.



---



\### TC-UI-005

Test Case: Add employee with long name



Steps:

1\. Enter 200+ characters

2\. Click Save



Expected Result:

Name length validation triggered.



---



\### TC-UI-006

Test Case: Add employee with special characters



Steps:

Enter @#$%^\&\*



Expected Result:

Validation error.



---



\### TC-UI-007

Test Case: Add employee with HTML script input



Steps:

Enter <script>alert(1)</script>



Expected Result:

Input sanitized.



---



\### TC-UI-008

Test Case: Save employee using Enter key



Expected Result:

Employee saved successfully.



---



\### TC-UI-009

Test Case: Cancel employee creation



Steps:

1\. Enter name

2\. Click Cancel



Expected Result:

Modal closes without saving.



---



\### TC-UI-010

Test Case: Add multiple employees



Expected Result:

All employees appear in table.



---



\## Employee Table Tests



\### TC-UI-011

Test Case: Verify employee appears after creation



Expected Result:

Employee visible in table.



---



\### TC-UI-012

Test Case: Verify table updates without refresh



Expected Result:

Table auto-updates.



---



\### TC-UI-013

Test Case: Verify employee list displays correctly



Expected Result:

All employees listed.



---



\### TC-UI-014

Test Case: Verify table column headers



Expected Result:

Headers visible and correct.



---



\### TC-UI-015

Test Case: Verify table sorting functionality



Expected Result:

Employees sorted alphabetically.



---



\## Employee Edit Tests



\### TC-UI-016

Test Case: Open Edit Employee modal



Steps:

Click Edit icon.



Expected Result:

Edit modal appears.



---



\### TC-UI-017

Test Case: Edit employee name



Steps:

1\. Change name

2\. Save



Expected Result:

Updated name displayed.



---



\### TC-UI-018

Test Case: Edit employee with empty name



Expected Result:

Validation error.



---



\### TC-UI-019

Test Case: Edit employee with long name



Expected Result:

Validation error.



---



\### TC-UI-020

Test Case: Cancel edit action



Expected Result:

Changes not saved.



---



\## Employee Delete Tests



\### TC-UI-021

Test Case: Delete employee



Steps:

Click Delete icon.



Expected Result:

Employee removed.



---



\### TC-UI-022

Test Case: Verify employee removed from table



Expected Result:

Row disappears.



---



\### TC-UI-023

Test Case: Delete multiple employees



Expected Result:

All selected employees deleted.



---



\### TC-UI-024

Test Case: Delete employee confirmation dialog



Expected Result:

Confirmation prompt appears.



---



\### TC-UI-025

Test Case: Cancel delete action



Expected Result:

Employee remains.



---



\## Dependent Tests



\### TC-UI-026

Test Case: Add dependent to employee



Expected Result:

Dependent saved.



---



\### TC-UI-027

Test Case: Add multiple dependents



Expected Result:

All dependents saved.



---



\### TC-UI-028

Test Case: Add dependent with empty name



Expected Result:

Validation error.



---



\### TC-UI-029

Test Case: Remove dependent



Expected Result:

Dependent removed.



---



\### TC-UI-030

Test Case: Edit dependent name



Expected Result:

Updated name saved.



---



\## Benefit Calculation Tests



\### TC-UI-031

Test Case: Verify employee yearly benefit cost



Expected Result:

Cost = 1000/year.



---



\### TC-UI-032

Test Case: Verify dependent benefit cost



Expected Result:

Cost = 500 per dependent.



---



\### TC-UI-033

Test Case: Verify total cost with one dependent



Expected Result:

1500/year.



---



\### TC-UI-034

Test Case: Verify total cost with two dependents



Expected Result:

2000/year.



---



\### TC-UI-035

Test Case: Verify per paycheck deduction



Expected Result:

Total cost divided by 26.



---



\### TC-UI-036

Test Case: Verify cost recalculation after adding dependent



Expected Result:

Cost updated.



---
