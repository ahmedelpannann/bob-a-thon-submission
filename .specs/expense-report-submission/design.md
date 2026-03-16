# Technical Design: expense-report-submission

## Architecture Overview

The feature is implemented as a set of REST API endpoints in the existing
FastAPI backend, backed by a PostgreSQL database. File storage uses IBM Cloud
Object Storage (COS). Notifications are sent via the existing SendGrid email
service. Payroll integration uses an internal RabbitMQ message queue.

**Components involved:**
- `POST /api/expenses` — Submit a new expense report
- `POST /api/expenses/{id}/receipts` — Upload a receipt file
- `PATCH /api/expenses/{id}/approve` — Manager approves a report
- `PATCH /api/expenses/{id}/reject` — Manager rejects a report
- `GET /api/expenses/{id}/duplicate-check` — Check for duplicates before submission

## Data Models

**ExpenseReport**
```
id            UUID          PRIMARY KEY
employee_id   UUID          FK → users.id
title         VARCHAR(255)  NOT NULL
total_amount  DECIMAL(10,2) NOT NULL
currency      CHAR(3)       DEFAULT 'USD'
status        ENUM          ('pending', 'approved', 'rejected')
submitted_at  TIMESTAMP     NOT NULL
reviewed_at   TIMESTAMP     NULLABLE
reviewer_id   UUID          FK → users.id, NULLABLE
rejection_reason TEXT       NULLABLE
```

**ExpenseReceipt**
```
id            UUID          PRIMARY KEY
expense_id    UUID          FK → expense_reports.id
file_name     VARCHAR(255)  NOT NULL
file_url      TEXT          NOT NULL  (COS URL)
file_size_kb  INTEGER       NOT NULL
uploaded_at   TIMESTAMP     NOT NULL
```

## Sequence Diagram — Submit Expense

```
Employee → API: POST /api/expenses (title, amount, receipts[])
API → DuplicateService: check(employee_id, amount, date, merchant)
DuplicateService → DB: SELECT matching reports
DB → DuplicateService: results
DuplicateService → API: {isDuplicate: false}
API → DB: INSERT expense_report (status='pending')
API → COS: upload receipt files
API → EmailService: notify manager
EmailService → Manager: "New expense report pending review"
API → Employee: 201 Created {id, reference_number}
```

## Sequence Diagram — Manager Approval

```
Manager → API: PATCH /api/expenses/{id}/approve
API → DB: UPDATE status='approved', reviewed_at=NOW()
API → EmailService: notify employee
EmailService → Employee: "Your expense report was approved"
API → MessageQueue: publish PayrollEvent {expense_id, amount, employee_id}
API → Manager: 200 OK
```

## Error Handling

| Scenario | HTTP Status | Error Code | Message |
|---|---|---|---|
| File exceeds 10MB | 413 | `FILE_TOO_LARGE` | "File must be under 10MB" |
| Unsupported file format | 415 | `UNSUPPORTED_FORMAT` | "Only PDF, PNG, JPG allowed" |
| Duplicate detected | 409 | `DUPLICATE_DETECTED` | "A similar report already exists" |
| Manager not found | 404 | `MANAGER_NOT_FOUND` | "No manager assigned to this employee" |
| Unauthorized approval | 403 | `NOT_AUTHORIZED` | "Only the assigned manager may approve" |
| Report already reviewed | 422 | `ALREADY_REVIEWED` | "This report has already been processed" |

## Security Considerations

- All endpoints require a valid JWT token in the `Authorization: Bearer` header.
- Employees may only read and submit their own expense reports.
- Managers may only approve/reject reports where they are the assigned reviewer.
- Receipt file URLs are pre-signed COS URLs with a 1-hour expiry; they are never exposed directly.
- All PII fields (employee name, amount) are encrypted at rest using AES-256.

