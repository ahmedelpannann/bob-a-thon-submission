# Implementation Tasks: expense-report-submission

### TASK-001: Create database migrations for ExpenseReport and ExpenseReceipt
Status: [x] COMPLETED

Write Alembic migration scripts to create the `expense_reports` and `expense_receipts` tables as defined in the data model section of design.md. Include all indexes and foreign key constraints.

### TASK-002: Implement ExpenseReport and ExpenseReceipt SQLAlchemy models
Status: [x] COMPLETED

Create `backend/src/models/expense_report.py` and `backend/src/models/expense_receipt.py` with the fields defined in design.md. Use the existing User model as a reference for conventions.

**Dependencies:** TASK-001

### TASK-003: Implement DuplicateDetectionService
Status: [ ] TODO

Create `backend/src/services/duplicate_detection_service.py`. The service must query for existing reports matching the same employee_id, amount (±5%), date (±3 days), and merchant name. Must return results in under 2 seconds.

**Dependencies:** TASK-002

### TASK-004: Implement receipt file upload to IBM Cloud Object Storage
Status: [ ] TODO

Create `backend/src/services/receipt_storage_service.py`. Validate file size (max 10MB) and format (PDF, PNG, JPG) before upload. Return a pre-signed URL valid for 1 hour. Use the existing COS client configuration.

**Dependencies:** TASK-002

### TASK-005: Implement POST /api/expenses endpoint
Status: [ ] TODO

Create the expense submission endpoint in `backend/src/api/expenses.py`. It must: (1) call DuplicateDetectionService, (2) save the report, (3) upload receipts via ReceiptStorageService, (4) send manager notification email, (5) return 201 with reference number.

**Dependencies:** TASK-003, TASK-004

### TASK-006: Implement PATCH /api/expenses/{id}/approve and /reject endpoints
Status: [ ] TODO

Add approve and reject endpoints. Approve must: update status, notify employee, publish PayrollEvent to RabbitMQ. Reject must: update status, store rejection_reason, notify employee. Both must enforce that only the assigned manager can act.

**Dependencies:** TASK-005

### TASK-007: Write unit and integration tests
Status: [ ] TODO

Write tests in `backend/tests/test_expenses.py` covering: valid submission, duplicate detection, file size rejection, format rejection, manager approval, manager rejection, and unauthorized approval attempt. Target 90% coverage.

**Dependencies:** TASK-006

