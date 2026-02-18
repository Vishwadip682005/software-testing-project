#  Bug Report

---

## BUG01 - Incorrect error message on invalid password

Steps to Reproduce:
1. Open login page
2. Enter valid username
3. Enter wrong password
4. Click login

Expected Result:
System should show clear error message "Invalid password"

Actual Result:
Message is confusing

Severity: Medium
Status: Open

---

## BUG02 - No validation for empty fields

Steps:
1. Leave username & password blank
2. Click login

Expected:
Validation message should appear

Actual:
System allows submission

Severity: High
Status: Open

---

## BUG03 - Login accepts special characters

Steps:
1. Enter @#$% in username and password
2. Click login

Expected:
System should reject invalid characters

Actual:
System behaves unexpectedly

Severity: Low
Status: Open
