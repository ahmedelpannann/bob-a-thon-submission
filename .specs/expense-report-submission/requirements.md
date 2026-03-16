# Requirements: expense-report-submission

Allows employees to submit expense reports with receipts for manager approval. Managers can approve or reject submissions with comments.

## REQ-001: Submit Expense Report

**Requirement:** WHEN an employee submits an expense report with at least one receipt THE SYSTEM SHALL create a new expense report record with status 'pending' and notify the employee's line manager by email

**Acceptance Criteria:**
- Expense report is saved to the database with status 'pending'
- Manager receives an email notification within 60 seconds
- Employee receives a submission confirmation with a reference number

## REQ-002: Upload Receipt

**Requirement:** WHEN an employee uploads a receipt file WHILE the file size is under 10MB and the format is PDF, PNG, or JPG THE SYSTEM SHALL store the file securely and attach it to the expense report

**Acceptance Criteria:**
- File is stored in object storage (not the database)
- Files larger than 10MB are rejected with a clear error message
- Unsupported file formats are rejected with a clear error message

## REQ-003: Manager Approval

**Requirement:** WHEN a manager approves an expense report THE SYSTEM SHALL update the report status to 'approved', notify the employee by email, and trigger the payroll integration

**Acceptance Criteria:**
- Report status is updated to 'approved' in the database
- Employee receives an approval notification email
- A payroll event is published to the message queue

## REQ-004: Manager Rejection

**Requirement:** WHEN a manager rejects an expense report with a reason THE SYSTEM SHALL update the report status to 'rejected' and notify the employee with the rejection reason

**Acceptance Criteria:**
- Report status is updated to 'rejected'
- Rejection reason is stored and visible to the employee
- Employee receives a rejection notification email with the reason

## REQ-005: Duplicate Detection

**Requirement:** WHEN an employee submits an expense report WHILE a report with the same amount, date, and merchant already exists THE SYSTEM SHALL warn the employee of a potential duplicate before allowing submission

**Acceptance Criteria:**
- Duplicate warning is shown before final submission
- Employee can choose to proceed or cancel
- Duplicate check runs within 2 seconds

