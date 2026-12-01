
# Bug Report - SauceDemo

## Bug ID
BUG-002

## Bug Title
Postal Code Field Accepts Values of Unverified Length

## Project
SauceDemo Website

## Module
Checkout - Your Information

## Test Case ID
TC-17

## Test Environment
Windows 11, Brave Browser

## Preconditions
User is logged in and has added a product to the cart.

## Steps to Reproduce
1. Open SauceDemo website.
2. Login using valid credentials.
3. Add a product to the cart.
4. Proceed to checkout.
5. Enter First Name: Spandan.
6. Enter Last Name: User.
7. Enter Postal Code: 1.
8. Click Continue.
9. Repeat the test using Postal Code: 123456789.

## Expected Result
The system should validate the postal code according to the specified format and length requirements.

## Actual Result
The website accepted both 1 and 123456789 and proceeded to the Order Overview page.

## Severity
To be determined.

## Status
Needs Requirement Verification

## Notes
The accepted postal code formats and length requirements need to be confirmed before classifying this observation as a defect.

## Evidence

### Short Postal Code Test (1)
- [Screenshot 1](BUG-002-01-short-postal-code.png)
- [Screenshot 2](BUG-002-02-short-code-accepted.png)

### Long Postal Code Test (123456789)
- [Screenshot 3](BUG-002-03-long-postal-code.png)
- [Screenshot 4](BUG-002-04-long-code-accepted.png)
