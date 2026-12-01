
# SauceDemo - Manual Testing Test Cases

## Project Details
- Application: SauceDemo - Demo E-commerce Website
- Website: https://www.saucedemo.com/
- Testing Type: Manual Functional Testing, UI, Sorting, Checkout Validation and Responsive Testing
- Environment: Windows 11, Brave Browser, Desktop and Mobile Emulation
- Tester: Student QA Practice Portfolio

## Test Cases

| Test ID | Module | Test Scenario | Expected Result | Actual Result | Status |
|---|---|---|---|---|---|
| TC-01 | Login | Submit empty username and password | Validation error should appear | Error message appeared | PASS |
| TC-02 | Login | Submit incorrect password | Login should be rejected | Error appeared; login rejected | PASS |
| TC-03 | Login | Login with valid credentials | Products page should open | Products page opened | PASS |
| TC-04 | Cart | Add product to cart | Selected product should appear | Backpack appeared in cart | PASS |
| TC-05 | Cart | Remove product from cart | Product should disappear | Product removed; cart empty | PASS |
| TC-06 | Checkout | Open checkout information form | Checkout form should open | User completed checkout flow and reached overview | PASS |
| TC-07 | Checkout | Complete checkout | Order confirmation should appear | Checkout Complete message appeared | PASS |
| TC-08 | Sorting | Sort products by price low to high | Prices should be ascending | Correct order confirmed | PASS |
| TC-09 | Sorting | Sort products by price high to low | Prices should be descending | Correct order confirmed | PASS |
| TC-10 | Product Details | Open Sauce Labs Backpack details | Product details should be visible | All listed elements visible | PASS |
| TC-11 | Cart | Verify cart badge after adding product | Badge should show item count | Badge showed 1 | PASS |
| TC-12 | Responsive UI | Check Products page in mobile emulation | Content should remain usable | Checked items looked correct | PASS |
| TC-13 | Checkout Validation | Submit all checkout fields empty | Required field error should appear | First Name required error appeared | PASS |
| TC-14 | Checkout Validation | Leave Last Name empty | Last Name error should appear | Validation appeared | PASS |
| TC-15 | Checkout Validation | Leave Postal Code empty | Postal Code error should appear | Validation appeared | PASS |
| TC-16 | Checkout Validation | Enter alphabetic postal code | Depends on documented format requirement | ABCDE accepted | NEEDS REQUIREMENT |
| TC-17 | Checkout Validation | Try short and long numeric postal codes | Depends on documented length requirement | Both values accepted | NEEDS REQUIREMENT |
| TC-18 | Checkout | Verify order overview and total | Correct item, quantity, tax and total should appear | Item $29.99, tax $2.40, total $32.39 | PASS |

## Additional Test Information

### TC-16: Postal Code Validation
Test Data: ABCDE

Observation: Alphabetic postal code was accepted and user proceeded to Order Overview.

Status: Needs requirement verification.

### TC-17: Boundary Testing
Test Data:
- 1
- 123456789

Observation: Both values were accepted.

Status: Needs requirement verification.

## Checkout Calculation Verification

- Product: Sauce Labs Backpack
- Quantity: 1
- Item Price: $29.99
- Tax: $2.40
- Total: $32.39

Calculation: $29.99 + $2.40 = $32.39

Result: PASS

## Important Notes
- Results are based on reported practice observations and screenshots.
- TC-16 and TC-17 are not confirmed bugs.
- Expected behaviour must be verified against documented requirements.
- This is a student learning portfolio.

