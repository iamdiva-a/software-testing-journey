# Day 01 – Software Testing Fundamentals

## Learning Objectives

- Understand what software is.
- Understand software testing and its purpose.
- Learn the difference between QA and QC.
- Understand verification and validation.
- Perform basic manual testing using Windows Calculator.
- Understand how to write a basic bug report.

## 1. What is Software?

Software is a collection of programs and instructions that tells a computer what to do.

Examples:
- System software: Windows, Linux and macOS.
- Application software: WhatsApp, Google Chrome and Microsoft Excel.

## 2. What is Software Testing?

Software testing is the process of checking an application to identify defects and verify whether it meets the expected requirements.

Main objectives:
- Find defects.
- Verify functionality.
- Improve software quality.
- Check reliability and usability.

## 3. QA vs QC

| Quality Assurance (QA) | Quality Control (QC) |
|---|---|
| Process-oriented | Product-oriented |
| Prevents defects | Identifies defects |
| Focuses on improving processes | Focuses on checking the product |

## 4. Verification vs Validation

**Verification:** Are we building the product correctly?

**Validation:** Are we building the correct product?

## 5. Practical Exercise – Calculator Testing

Application tested: Windows Calculator

Testing type: Manual Functional Testing

### Test Execution Results

| Test Case | Test Scenario | Expected Result | Actual Result | Status |
|---|---|---|---|---|
| TC-001 | Addition: 10 + 20 | 30 | 30 | PASS |
| TC-002 | Subtraction: 50 - 20 | 30 | 30 | PASS |
| TC-003 | Multiplication: 10 × 5 | 50 | 50 | PASS |
| TC-004 | Division: 100 ÷ 10 | 10 | 10 | PASS |
| TC-005 | Division by zero | Appropriate error or non-finite result | Cannot divided by zero | PASS |
| TC-006 | Clear button | Display resets to 0 | 0 | PASS |
| TC-007 | Decimal: 2.5 + 3.5 | 6 | 6 | PASS |
| TC-008 | Negative: -10 + 5 | -5 | -5 | PASS |
| TC-009 | Large numbers | 3,000,000 | Not yet executed | PENDING |
| TC-010 | Repeated calculation: 10 + 5 + 5 | 20 | Not yet executed | PENDING |

## 6. Basic Bug Report Practice

**Title:** Add to Cart button is not working

- Module: Shopping Cart
- Severity: High
- Priority: Medium (to be confirmed based on business impact)
- Expected Result: Product should be added to the shopping cart.
- Actual Result: Nothing happens when clicking Add to Cart.
- Status: New

### Why are these details important?

- Severity explains how seriously the defect affects the application.
- Priority explains how urgently the team should fix it.
- Reproduction steps help developers understand and investigate the issue.

## 7. Key Learnings

- Software testing helps identify defects.
- QA focuses on processes; QC focuses on the product.
- Verification checks whether requirements are being followed.
- Validation checks whether the product meets user needs.
- Test cases should contain expected and actual results.
- Bug reports should be clear and reproducible.

## 8. Day 1 Completion

Topics studied: Software fundamentals, testing basics, QA vs QC, verification vs validation.

Practical work: Windows Calculator manual testing and a sample e-commerce bug report.

Created by: Divakar

Date: 26/11/2026
