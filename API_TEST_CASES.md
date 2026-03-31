\# API Test Cases – Benefits Dashboard API



Base URL:

https://wmxrwq14uc.execute-api.us-east-1.amazonaws.com/Prod



Authorization Header:

Authorization: Basic <authToken>



---



\## Employee API Tests



\### TC-API-001

Test Case: Retrieve all employees  

Method: GET /api/employees  



Steps:

1\. Send GET request.



Expected Result:

200 OK with employee list.



---



\### TC-API-002

Test Case: Retrieve employees without authorization  



Steps:

1\. Send request without Authorization header.



Expected Result:

401 Unauthorized.



---



\### TC-API-003

Test Case: Retrieve employees with invalid token  



Expected Result:

401 Unauthorized.



---



\### TC-API-004

Test Case: Retrieve employees when none exist  



Expected Result:

Empty array returned.



---



\### TC-API-005

Test Case: Create employee with valid data  



Payload:

{

"name": "John Doe",

"dependents": \[]

}



Expected Result:

Employee created successfully.



---



\### TC-API-006

Test Case: Create employee with empty name  



Payload:

{

"name": "",

"dependents": \[]

}



Expected Result:

400 validation error.



---



\### TC-API-007

Test Case: Create employee with only spaces in name  



Payload:

{

"name": "     "

}



Expected Result:

Validation error.



---



\### TC-API-008

Test Case: Create employee with special characters  



Payload:

{

"name": "@#$%^"

}



Expected Result:

Validation error.



---



\### TC-API-009

Test Case: Create employee with long name (500 characters)  



Expected Result:

Name length validation.



---



\### TC-API-010

Test Case: Create employee with SQL injection string  



Payload:

{

"name": "' OR 1=1"

}



Expected Result:

Input rejected.



---



\### TC-API-011

Test Case: Create employee with HTML script injection  



Payload:

{

"name": "<script>alert(1)</script>"

}



Expected Result:

Input sanitized.



---



\### TC-API-012

Test Case: Create employee without dependents field  



Payload:

{

"name": "Employee Test"

}



Expected Result:

Employee created successfully.



---



\### TC-API-013

Test Case: Create employee with null name  



Payload:

{

"name": null

}



Expected Result:

Validation error.



---



\### TC-API-014

Test Case: Create duplicate employee  



Steps:

1\. Create employee.

2\. Send same request again.



Expected Result:

Duplicate validation.



---



\### TC-API-015

Test Case: Create employee with large payload  



Expected Result:

API handles request without crash.



---



\## Dependent Tests



\### TC-API-016

Test Case: Create employee with one dependent  



Payload:

{

"name": "Employee",

"dependents":\[{"name":"Child"}]

}



Expected Result:

Employee created with dependent.



---



\### TC-API-017

Test Case: Create employee with multiple dependents  



Expected Result:

All dependents stored.



---



\### TC-API-018

Test Case: Create dependent with empty name  



Expected Result:

Validation error.



---



\### TC-API-019

Test Case: Create dependent with special characters  



Expected Result:

Validation error.



---



\### TC-API-020

Test Case: Create employee with many dependents (20+)  



Expected Result:

System handles large list.



---



\## Benefit Calculation Tests



\### TC-API-021

Test Case: Verify employee yearly benefit cost  



Expected Result:

1000/year.



---



\### TC-API-022

Test Case: Verify dependent yearly benefit cost  



Expected Result:

500/year per dependent.



---



\### TC-API-023

Test Case: Verify cost with 1 dependent  



Expected Result:

1500 yearly.



---



\### TC-API-024

Test Case: Verify cost with 2 dependents  



Expected Result:

2000 yearly.



---



\### TC-API-025

Test Case: Verify paycheck deduction calculation  



Expected Result:

Total / 26.



---

