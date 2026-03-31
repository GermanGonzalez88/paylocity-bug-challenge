# API Bug Report – Benefits Dashboard API

Base URL:
https://wmxrwq14uc.execute-api.us-east-1.amazonaws.com/Prod

Headers:
Authorization: Basic <authToken>
Content-Type: application/json

---

## BUG-API-001
Title: API allows creation of dependents with empty name  
Severity: High  

Endpoint:
POST /api/employees

Postman Steps:
1. Open Postman
2. Create a POST request
3. Enter URL: /api/employees
4. Add headers Authorization and Content-Type
5. In Body → raw → JSON paste:

{
"dependents": []
}

6. Click Send

Expected Result:
API returns 400 validation error.

Actual Result:
API returns 200 OK and creates employee.

---

## BUG-API-002
Title: API allows employee dependents with only spaces  
Severity: High  

Postman Steps:
POST /api/employees

Body:

{
"dependents": [        ]
}

Expected:
Validation error.

Actual:
Employee created.

---

## BUG-API-003
Title: API accepts special characters in employee dependents  

Body:

{
"name": "@#$%^&*"
}

Expected:
Validation error.

Actual:
Accepted.

---

## BUG-API-004
Title: API accepts extremely long employee dependents  

Postman Steps:
POST /api/employees

Body with 500 characters.

Expected:
Input rejected.

Actual:
Employee created.

---

## BUG-API-005
Title: SQL injection accepted in employee dependents  

Body:

{
"name": "' OR 1=1"
}

Expected:
Rejected.

Actual:
Accepted.

---

## BUG-API-006
Title: HTML injection accepted  

Body:

{
"name": "<script>alert(1)</script>"
}

Expected:
Sanitized input.

Actual:
Stored as raw HTML.

---

## BUG-API-007
Title: Duplicate employees allowed  

Steps:
1. Send POST request creating employee
2. Repeat same request

Expected:
Duplicate rejected.

Actual:
Multiple identical employees created.

---

## BUG-API-008
Title: API allows null employee name  

Body:

{
"name": null
}

Expected:
Validation error.

Actual:
Accepted.

---

## BUG-API-009
Title: API accepts employee creation without dependents field  

Body:

{
"name": "Test Employee"
}

Expected:
Validation error.

Actual:
Accepted.

---

## BUG-API-010
Title: API crashes on malformed JSON  

Body:

{
"name": "John Doe",

Expected:
400 Bad Request.

Actual:
500 Internal Server Error.

---

## BUG-API-011
Title: GET employees works without Authorization header  

Steps:
1. Send GET /api/employees
2. Remove Authorization header

Expected:
401 Unauthorized.

Actual:
200 OK.

---

## BUG-API-012
Title: Invalid token still grants access  

Steps:
Authorization: Basic fakeToken

Expected:
401 Unauthorized.

Actual:
200 OK.

---

## BUG-API-013
Title: Missing Content-Type header accepted  

Steps:
Remove Content-Type header.

Expected:
400 error.

Actual:
Request accepted.

---

## BUG-API-014
Title: Negative number of dependents allowed  

Body:

{
"name":"Employee",
"dependents":-1
}

Expected:
Validation error.

Actual:
Accepted.

---

## BUG-API-015
Title: Extremely large dependents number allowed  

Body:

{
"name":"Employee",
"dependents":999
}

Expected:
Limit validation.

Actual:
Accepted.

---

## BUG-API-016
Title: Dependent name allows empty value  

Body:

{
"name":"Employee",
"dependents":[{"name":""}]
}

Expected:
Validation error.

Actual:
Accepted.

---

## BUG-API-017
Title: Dependent name allows spaces  

Body:

{
"name":"Employee",
"dependents":[{"name":"     "}]
}

Expected:
Rejected.

Actual:
Accepted.

---

## BUG-API-018
Title: Dependent name accepts HTML  

Body:

{
"name":"Employee",
"dependents":[{"name":"<script>"}]
}

Expected:
Sanitized.

Actual:
Accepted.

---

## BUG-API-019
Title: Dependent name accepts special characters  

Expected:
Validation error.

Actual:
Accepted.

---

## BUG-API-020
Title: Duplicate dependents allowed  

Expected:
Duplicate rejected.

Actual:
Accepted.

---

## BUG-API-021
Title: Benefit cost incorrect for employee only  

Steps:
Create employee without dependents.

Expected:
1000 yearly.

Actual:
Incorrect calculation.

---

## BUG-API-022
Title: Benefit cost incorrect with one dependent  

Expected:
1500 yearly.

Actual:
Incorrect value returned.

---

## BUG-API-023
Title: Benefit cost incorrect with two dependents  

Expected:
2000 yearly.

Actual:
Wrong value returned.

---

## BUG-API-024
Title: Paycheck deduction calculation incorrect  

Expected:
Total cost divided by 26.

Actual:
Incorrect deduction.

---

## BUG-API-025
Title: Benefit cost not updated after editing employee  

Steps:
1. Create employee
2. Add dependent
3. Update employee

Expected:
Cost recalculated.

Actual:
Cost unchanged.

---