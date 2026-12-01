
# SauceDemo - Manual Testing Test Cases

## Project Details
- Application: SauceDemo
- Website: https://www.saucedemo.com/
- Testing Type: Manual Testing
- Environment: Windows 11, Brave Browser
- Tester: Student QA Practice Portfolio

## Test Cases

| ID | Module | Scenario | Steps to Reproduce | Expected Result | Actual Result | Status |
|---|---|---|---|---|---|---|
| TC-01 | Login | Empty credentials | Leave username and password blank; click Login | Validation error should appear | Error message appeared | PASS |
| TC-02 | Login | Incorrect password | Enter standard_user and wrong12345; click Login | Login should be rejected | Error appeared; login rejected | PASS |
| TC-03 | Login | Valid credentials | Enter standard_user and secret_sauce; click Login | Products page should open | Products page opened | PASS |
| TC-04 | Cart | Add product | On Products page, click Add to Cart for Sauce Labs Backpack; open cart | Selected product should appear | Backpack appeared in cart | PASS |
| TC-05 | Cart | Remove product | On cart page, click Remove | Product should disappear; cart should be empty | User confirmed product was removed and cart became empty | PASS |
| TC-06 | Checkout | Open checkout form | From cart, click Checkout | Checkout information page should open | User completed checkout flow and reached overview | PASS |
| TC-07 | Checkout | Complete checkout | Enter checkout details, continue, then click Finish | Order confirmation page should appear | Checkout Complete / Thank you for your order appeared | PASS |
| TC-08 | Sorting | Price low to high | Select Price (low to high) in sort dropdown | Prices should be in ascending order | User confirmed order was correct | PASS |
| TC-09 | Sorting | Price high to low | Select Price (high to low) in sort dropdown | Prices should be in descending order | User confirmed correct order | PASS |
| TC-10 | Product Details | Open Backpack details | Click Sauce Labs Backpack product name | Product detail page should show image, name, description, price and Add to Cart | All listed elements were visible | PASS |
| TC-11 | Cart | Verify cart badge | Add product; observe cart icon badge | Badge should update to show item count | Badge showed 1 | PASS |
| TC-12 | Responsive UI | Mobile emulation | Open DevTools device emulation; inspect image, text, button and horizontal overflow | Content should remain usable without clipping or unwanted horizontal scrolling | User reported all checked items looked correct | PASS |
| TC-13 | Checkout Validation | All fields empty | Leave First Name, Last Name and Postal Code blank; click Continue | Required-field validation should appear | First Name is required error appeared | PASS |
| TC-14 | Checkout Validation | Missing Last Name | Enter First Name and Postal Code; leave Last Name blank; click Continue | Last Name required validation should appear | Validation appeared | PASS |
| TC-15 | Checkout Validation | Missing Postal Code | Enter First Name and Last Name; leave Postal Code blank; click Continue | Postal Code required validation should appear | Validation appeared | PASS |
| TC-16 | Checkout Validation | Alphabetic postal code | Enter ABCDE in Postal Code; click Continue | Depends on documented postal-code format | ABCDE was accepted; user proceeded to overview | NEEDS REQUIREMENT |
| TC-17 | Checkout Validation | Short and long postal codes | Try 1 and 123456789 in Postal Code; click Continue | Depends on documented postal-code length | Both values were accepted | NEEDS REQUIREMENT |
| TC-18 | Checkout | Verify order overview | Use Postal Code 440001; continue; inspect product and totals | Correct item, quantity, subtotal, tax and total should appear | Backpack qty 1; item $29.99; tax $2.40; total $32.39 | PASS |

## Important Notes
- Results are based on practice observations and screenshots.
- TC-16 and TC-17 need requirement verification.
- These observations are not confirmed bugs.
- Evidence references are maintained in the original workbook.
