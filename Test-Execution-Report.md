# Test Execution Report

## Project: SauceDemo Website Testing

### Testing Summary

Testing was performed on the SauceDemo demo website using different test accounts.

### Test Results

| Test Case | Test Account | Result |
|---|---|---|
| Login | locked_out_user | Pass – Expected error displayed |
| Product Image Verification | problem_user | Fail – Incorrect product images |
| Add to Cart | error_user | Fail – Fleece Jacket not added to cart |
| Checkout Form | problem_user | Fail – First Name and Last Name fields malfunction |

### Total Test Cases
- Passed: 1
- Failed: 3

### Defects Reported
1. Issue #1 – Product Images Incorrect
2. Issue #2 – Fleece Jacket Add to Cart Failure
3. Issue #3 – Checkout Form Input Issue

### Conclusion
Testing identified three defects in the SauceDemo website. These defects were documented and reported through GitHub Issues.
