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

A difficulty I faced was handling negative assertions. Initially, I tried checking elements using existence checks, later, I learned that assertions like `should('not.exist')` and `should('not.be.visible')` behave differently depending on whether an element is removed from the DOM or just hidden. I also used `cy.contains()` for text-based checks instead of relying only on CSS selectors so it can reliably detect changes.