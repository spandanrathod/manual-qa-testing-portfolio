
# SauceDemo - Manual Testing Test Cases

## Project Details
- Application: SauceDemo
- Website: https://www.saucedemo.com/
- Testing Type: Manual Testing
- Environment: Web Browser

## Test Execution Results

| Test Case ID | Test Scenario | Status |
|---|---|---|
| TC-01 | Login with empty credentials | PASS |
| TC-02 | Login with incorrect password | PASS |
| TC-03 | Login with valid credentials | PASS |
| TC-04 | Add product to cart | PASS |
| TC-05 | Remove product from cart | PASS |
| TC-06 | Product sorting | PASS |
| TC-07 | Responsive testing | PASS |
| TC-08 | Checkout with empty fields | PASS |
| TC-09 | Checkout with missing last name | PASS |
| TC-10 | Checkout with missing postal code | PASS |
| TC-11 | Enter alphabets in postal code | INVESTIGATION REQUIRED |

## Additional Boundary Testing

| Test Data | Actual Observation |
|---|---|
| 1 | Accepted |
| 123456789 | Accepted |
| ABCDE | Accepted |

## Bug Observation

### BUG-002: Postal Code Accepts Alphabetic Characters

- Test Data: ABCDE
- Expected: Invalid postal code should be rejected.
- Actual: Website accepted the value and proceeded to Order Overview.
- Status: Requirement verification pending.

## Test Summary

Functional testing, negative testing, checkout testing, and boundary testing were performed on SauceDemo.

Note: Test results are based on actual practice observations.
