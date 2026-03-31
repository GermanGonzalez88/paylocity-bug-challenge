\# UI Bug Report – Benefits Dashboard



\## BUG-UI-001

Title: Employee name field allows empty input  

Severity: High  



Steps:

1\. Click "Add Employee"

2\. Leave name field empty

3\. Click Save



Expected:

Validation error should appear.



Actual:

Employee is created with empty name.



---



\## BUG-UI-002

Title: Employee name field allows only spaces  

Severity: High  



Steps:

1\. Click Add Employee

2\. Enter "     " as name

3\. Save



Expected:

Validation error.



Actual:

Employee created.



---



\## BUG-UI-003

Title: Employee name field allows extremely long values  

Severity: Medium  



Steps:

1\. Enter 500+ characters

2\. Save



Expected:

Limit validation.



Actual:

Form accepts long string.



---



\## BUG-UI-004

Title: Employee name accepts special characters  

Severity: Medium  



Steps:

Enter:



@#$%^\&\*



Expected:

Validation error.



Actual:

Saved successfully.



---



\## BUG-UI-005

Title: Employee name accepts HTML injection  

Severity: High  



Steps:

Enter:



<script>alert(1)</script>



Expected:

Sanitized input.



Actual:

HTML rendered.



---



\## BUG-UI-006

Title: Add Employee modal does not close after saving  

Severity: Medium  



Steps:

1\. Add employee

2\. Click Save



Expected:

Modal closes.



Actual:

Modal remains open.



---



\## BUG-UI-007

Title: Cancel button still saves employee data  

Severity: High  



Steps:

1\. Click Add Employee

2\. Enter name

3\. Click Cancel



Expected:

Data discarded.



Actual:

Employee still added.



---



\## BUG-UI-008

Title: Add Employee button clickable multiple times  

Severity: Medium  



Steps:

Click Save repeatedly.



Expected:

Single employee created.



Actual:

Multiple duplicates created.



---



\## BUG-UI-009

Title: Duplicate employee names allowed  

Severity: Medium  



Steps:

Create employee with same name twice.



Expected:

Duplicate prevention.



Actual:

Duplicates allowed.



---



\## BUG-UI-010

Title: Table not refreshing after adding employee  

Severity: Medium  



Expected:

New employee visible immediately.



Actual:

Requires page refresh.



---



\## BUG-UI-011

Title: Edit employee modal loads incorrect data  

Severity: High  



Expected:

Selected employee data appears.



Actual:

Different employee data appears.



---



\## BUG-UI-012

Title: Editing employee removes dependents  

Severity: High  



Expected:

Dependents remain unchanged.



Actual:

Dependents disappear.



---



\## BUG-UI-013

Title: Edited employee name not updated in table  

Severity: Medium  



Expected:

Updated name visible.



Actual:

Old name remains.



---



\## BUG-UI-014

Title: Save button inactive after editing  

Severity: Medium  



Expected:

Save button enabled.



Actual:

Save button disabled.



---



\## BUG-UI-015

Title: Delete icon too small to click easily  

Severity: Low  



Expected:

Accessible icon.



Actual:

Hard to click.



---



\## BUG-UI-016

Title: Delete confirmation missing  

Severity: High  



Expected:

Confirmation dialog.



Actual:

Employee deleted immediately.



---



\## BUG-UI-017

Title: Wrong employee deleted  

Severity: Critical  



Expected:

Selected employee deleted.



Actual:

Different employee removed.



---



\## BUG-UI-018

Title: Employee row still visible after deletion  

Severity: Medium  



Expected:

Row removed.



Actual:

Remains until refresh.



---



\## BUG-UI-019

Title: Dependent name field allows empty values  

Severity: High  



Expected:

Validation error.



Actual:

Dependent created.



---



\## BUG-UI-020

Title: Multiple dependents with same name allowed  

Severity: Low  



Expected:

Duplicate warning.



Actual:

Duplicates allowed.



---



\## BUG-UI-021

Title: Dependent cost calculation incorrect  

Severity: High  



Expected:

500 per dependent.



Actual:

Incorrect total.



---



\## BUG-UI-022

Title: Employee benefit cost incorrect  

Severity: High  



Expected:

1000 per employee.



Actual:

Wrong calculation.



---



\## BUG-UI-023

Title: Per-paycheck deduction incorrect  

Severity: High  



Expected:

Total cost / 26.



Actual:

Wrong value.



---



\## BUG-UI-024

Title: Benefit calculation not updated after editing dependents  

Severity: High  



Expected:

Calculation updates.



Actual:

Old value persists.



---



\## BUG-UI-025

Title: Benefit calculation not updated after deleting dependent  

Severity: High  



Expected:

Total recalculated.



Actual:

No update.



---



\## BUG-UI-026

Title: Table columns misaligned  

Severity: Low  



Expected:

Aligned layout.



Actual:

Misalignment.



---



\## BUG-UI-027

Title: Long employee names break table layout  

Severity: Low  



Expected:

Text wrapping.



Actual:

Layout broken.



---



\## BUG-UI-028

Title: Horizontal scroll missing for table  

Severity: Low  



Expected:

Scrollable table.



Actual:

Content cut off.



---



\## BUG-UI-029

Title: UI not responsive on small screens  

Severity: Medium  



Expected:

Responsive layout.



Actual:

Elements overlap.



---



\## BUG-UI-030

Title: Add Employee modal not centered  

Severity: Low  



Expected:

Centered modal.



Actual:

Misaligned modal.



---



\## BUG-UI-031

Title: Modal background clickable  

Severity: Low  



Expected:

Disabled background.



Actual:

Background clickable.



---



\## BUG-UI-032

Title: Page reload required to see updates  

Severity: Medium  



Expected:

Live update.



Actual:

Manual refresh required.



---



\## BUG-UI-033

Title: Employee table sorting incorrect  

Severity: Low  



Expected:

Correct sorting.



Actual:

Random order.



---



\## BUG-UI-034

Title: Loading spinner missing during API call  

Severity: Low  



Expected:

Loading indicator.



Actual:

No feedback.



---



\## BUG-UI-035

Title: Save button active with invalid data  

Severity: High  



Expected:

Disabled button.



Actual:

Enabled.



---



\## BUG-UI-036

Title: Error messages unclear  

Severity: Low  



Expected:

Clear message.



Actual:

Generic error.



---



\## BUG-UI-037

Title: Success message missing after saving employee  

Severity: Low  



Expected:

Confirmation message.



Actual:

No notification.



---



\## BUG-UI-038

Title: Employee ID not visible in UI  

Severity: Low  



Expected:

Visible ID.



Actual:

Hidden.



---



\## BUG-UI-039

Title: Dependents not shown in table  

Severity: Medium  



Expected:

Dependents displayed.



Actual:

Missing.



---



\## BUG-UI-040

Title: Table header overlaps data rows  

Severity: Low  



Expected:

Clear header separation.



Actual:

Overlapping text.



---



\## BUG-UI-041

Title: Clicking edit twice opens multiple modals  

Severity: Medium  



Expected:

Single modal.



Actual:

Multiple modals.



---



\## BUG-UI-042

Title: Keyboard navigation not supported  

Severity: Low  



Expected:

Tab navigation works.



Actual:

Focus skipped.



---



\## BUG-UI-043

Title: Enter key submits incomplete form  

Severity: Medium  



Expected:

Validation triggered.



Actual:

Form submitted.



---



\## BUG-UI-044

Title: ESC key does not close modal  

Severity: Low  



Expected:

Modal closes.



Actual:

No action.



---



\## BUG-UI-045

Title: Button hover state missing  

Severity: Low  



Expected:

Visual feedback.



Actual:

No hover state.



---



\## BUG-UI-046

Title: Tooltip missing for action icons  

Severity: Low  



Expected:

Tooltip displayed.



Actual:

None.



---



\## BUG-UI-047

Title: Delete icon unclear  

Severity: Low  



Expected:

Clear icon.



Actual:

Confusing icon.



---



\## BUG-UI-048

Title: Error message overlaps form fields  

Severity: Low  



Expected:

Clean layout.



Actual:

Overlapping text.



---



\## BUG-UI-049

Title: Scroll position resets after editing employee  

Severity: Low  



Expected:

Maintain scroll.



Actual:

Returns to top.



---



\## BUG-UI-050

Title: UI freezes when adding many dependents  

Severity: Medium  



Expected:

Smooth performance.



Actual:

UI freezes.