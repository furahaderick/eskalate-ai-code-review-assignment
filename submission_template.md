# AI Code Review Assignment (Python)

## Candidate
- Name: Dukundane Furaha Yves Derick
- Approximate time spent: 35-40 minutes

---

# Task 1 — Average Order Value

## 1) Code Review Findings
### Critical bugs
- Division by 0
- Sum excludes cancelled orders but count assumes all orders
- Orders might not have status or amount keys
- Orders argument might be None or non-iterable

### Edge cases & risks
- Empty orders list leads to divison by zero
- All orders cancelled assumes wrong denominator
- orders missing status and amount keys
- None-iterable input or None

### Code quality / design issues
- Single responsibility violation: A well designed function must only do 1 specific task. Ours does 2 (filter and summing)
- Poor error handling

## 2) Proposed Fixes / Improvements
### Summary of changes
- Added input type validation
- Fixed division by 0
- Corrected denominator logic
- Check that keys are present on orders

### Corrected code
See `correct_task1.py`

> Note: The original AI-generated code is preserved in `task1.py`.

 ### Testing Considerations
If you were to test this function, what areas or scenarios would you focus on, and why?
- Empty input
- All orders cancelled
- Missing data (missing keys)
- Non-iterable input
- Large number of orders
- Negative amounts
- Number precision

Why -> Because the function must be able to handle missing, malformed, and edge-case data without crashing as real-world order data is messy


## 3) Explanation Review & Rewrite
### AI-generated explanation (original)
> This function calculates average order value by summing the amounts of all non-cancelled orders and dividing by the number of orders. It correctly excludes cancelled orders from the calculation.

### Issues in original explanation
- Claims to exclude cancelled orders but includes them in denominator
- Doesn't talk about critical limitation such as empty input
- No mention of edge cases and risks
- Assumes perfectly-formulated input

### Rewritten explanation
- The `calculate_average_order_value` function calculates the average amount of non-cancelled orders by filtering cancelled orders before finding the mean of the remaining order amounts

#### Key behaviours
- returns 0.0 for empty lists, None input and when all orders are cancelled
- Skips orders missing status or amount keys
- Handles mixed numeric types

## 4) Final Judgment
- Decision: Request Changes
- Justification: The original implementation has logical and safety flaws and several questions remain unanswered. Questions such as should refunds be included?, What about pending or partially fulfilled orders?, Precision for currencies?
- Confidence & unknowns: High confidence in the technical correctness of the fixed implementation, but medium confidece in the business logic as I'm without answers for all the above questions. My implementation might not match all business reporting requirements

---

# Task 2 — Count Valid Emails

## 1) Code Review Findings
### Critical bugs
- Checks for '@' presence, not valid email format
- Will validate invalid strings as emails. eg: '@', 'user@@', etc
- Crashes if input is not iterable. eg None or Integer

### Edge cases & risks
- Many '@' symbols will be validated as valid emails
- White space in emails are not handled
- case sensitivity is not addressed
- Malformed inputs will lead to crashing

### Code quality / design issues
- Email validation requires more than '@' check
- Doesn't handle case or whitespace variations

## 2) Proposed Fixes / Improvements
### Summary of changes
- Proper validation using regex validation
- Handles None, non-string items gracefully

### Corrected code
See `correct_task2.py`

> Note: The original AI-generated code is preserved in `task2.py`. 


### Testing Considerations
If you were to test this function, what areas or scenarios would you focus on, and why?

- Format validation
- Multiple '@' symbols
- White space handling
- Empty/null strings
- Case sensitivity
- Special characters
- Security (SQLi attacks, etc)

Why -> Email verification is a common attack door, and business logic failure point. Incorrect validation  might lead to data corruption, security vulnerabilities, user frustration and bad UX, system failures, etc.

## 3) Explanation Review & Rewrite
### AI-generated explanation (original)
> This function counts the number of valid email addresses in the input list. It safely ignores invalid entries and handles empty input correctly.

### Issues in original explanation
- Misleading claim as validation is poorly implemented
- False safety claim as function will crash on non-iterable inputs

### Rewritten explanation
- The `count_valid_emails` function counts strings that match standard email address pattern. It uses regex-compliant validation to distinguish properly formatted emails from invalid strings

## 4) Final Judgment
- Decision: Reject
- Justification: The original implementation fails at its core purpose as it checks for '@' presence and not necessarily email validation
- Confidence & unknowns: High confidence that original implementation is unusable for any production use and medium confidence that the corrected regex-based solution will meet business needs. 

---

# Task 3 — Aggregate Valid Measurements

## 1) Code Review Findings
### Critical bugs
- Division by zero error: System will crash when values list is empty
- Type converstion error: System will raise value-related error for non numeric strings
- Non-convertible values will cause crashes rather than being skipped
- No input validation as system will crash on None input or non-iterable types

### Edge cases & risks
- Empty list 
- All None values: same crash as empty list
- Mixed valid/invalid types
- Non-iterable input
- Very large or small numbers will overflow in float conversion
- Implicit conversions as True will become 1.0 and False will become 0.0

### Code quality / design issues
- Misleading: `count` represents total items and not valid items
- Single failure point as one bad value crashes whole system
- No error handling
- Poor separation if concerns: mixed validation, conversion and calculation

## 2) Proposed Fixes / Improvements
### Summary of changes
- Add zero-division protection
- Handle float conversion in try-catch to skip invalid values
- Separate tracking of valid vs. total items
- Handle None inputs

### Corrected code
See `correct_task3.py`

> Note: The original AI-generated code is preserved in `task3.py`.

### Testing Considerations
If you were to test this function, what areas or scenarios would you focus on, and why?

- Empyt and None inputs
- All invalid values
- Mixed valid/invalid values
- Edge numeric values eg 1e308
- Boolean implicit conversions
- Precision testing
- Performance on large lists

Why -> Real-world measurements are messy and have different business needs. 

## 3) Explanation Review & Rewrite
### AI-generated explanation (original)
> This function calculates the average of valid measurements by ignoring missing values (None) and averaging the remaining values. It safely handles mixed input types and ensures an accurate average

### Issues in original explanation
- False claims as system will crash on non-numeric strings (not safe)
- Incomplete description
- Ommitted limitations
- Vague terminology

### Rewritten explanation
- The `average_valid_measurements` function computes the arithmetic mean of numeric values in a list, gracefully handling invalid or missing data points.

## 4) Final Judgment
- Decision: Request Changes
- Justification: While the corrected implementation addresses critical safety issues, several important design decisions remain ambiguous
- Confidence & unknowns: Hidh confidence in safety fixes, medium in fitting business requirements, and low in current design as some business requirements are not stated
