#  Login Page Test Cases

Website: https://the-internet.herokuapp.com/login

Valid Credentials:
Username: tomsmith
Password: SuperSecretPassword!

---

## TC01 - Valid Login
Steps:
1. Open login page
2. Enter valid username
3. Enter valid password
4. Click Login

Expected Result:
User should login successfully

---

## TC02 - Invalid Password
Steps:
1. Enter correct username
2. Enter wrong password

Expected Result:
Error message should be displayed

---

## TC03 - Invalid Username
Steps:
1. Enter wrong username
2. Enter correct password

Expected Result:
Login should fail

---

## TC04 - Empty Fields
Steps:
1. Leave username blank
2. Leave password blank
3. Click login

Expected Result:
Validation message should be displayed

---

## TC05 - Password Case Sensitivity
Steps:
1. Enter correct username
2. Enter password in lower case

Expected Result:
Login should fail

---

## TC06 - Special Characters
Steps:
1. Enter @#$% in username and password

Expected Result:
Login should fail

---

## TC07 - SQL Injection Attempt
Steps:
1. Enter ' OR 1=1 --

Expected Result:
Login should NOT be successful
