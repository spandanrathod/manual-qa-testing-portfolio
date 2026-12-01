
# Bug Report - SauceDemo

## Bug ID
BUG-001

## Bug Title
Postal Code Field Accepts Alphabetic Characters

## Project
SauceDemo Website

## Module
Checkout - Your Information

## Test Environment
- Browser: Brave
- Testing Type: Manual Testing

## Preconditions
User should be logged in and have a product added to the cart.

## Steps to Reproduce
1. Open SauceDemo website.
2. Login using valid credentials.
3. Add a product to the cart.
4. Proceed to checkout.
5. Enter first name and last name.
6. Enter ABCDE in the Postal Code field.
7. Click Continue.

## Expected Result
The system should validate the postal code according to the specified requirements.

## Actual Result
The website accepted alphabetic characters and proceeded to the Order Overview page.

## Severity
To be determined

## Priority
To be determined

## Status
Needs Requirement Verification

## Notes
The postal code validation requirement must be confirmed before classifying this observation as a confirmed bug.
