# Cypress Software Testing Lab

## Student Information
Name: ABDULLAH NASEER

Registration No: FA22-BSE-018 (B)

## Course
Software Testing – CSE482

## Website Tested
https://www.saucedemo.com

---

# Task 1

## Login Tests
- Valid Login
- Invalid Password
- Empty Fields Validation

## Navigation Tests
- Open Cart Page
- Navigate Using Menu

## Form Test
- Checkout Form Submission

---

# Task 2

## Assertions
- Visibility Assertion
- Text Assertion
- Attribute Assertion

## Negative Assertion
- Verified error message does not exist

## Alias Practice
- Used alias for username field

## Custom Command
- Created reusable login command

## beforeEach Hook
- Used beforeEach() to avoid repeated cy.visit()

---

# How to Run Project

Install dependencies:

npm install

Open Cypress:

npx cypress open

Run all tests in terminal:

npx cypress run

---

# Folder Structure

cypress/e2e/task1

cypress/e2e/task2

cypress/support

---

# Difficulty Faced

Not many, one specific difficulty was faced in assertions.cy.js where unlike Selenium webdriver, the DOM update of "Epic Sadface" being removed wasn't being detected by the ".exists()" function, instead I used .not_visible() as a work around.