# Schema Quick Reference

## Available Import Types

| Type | Schema File | CSV Template | Target Entities |
|------|-------------|--------------|-----------------|
| Rate Schedules (Composite) | `rate-schedule-import.schema.json` | `rate-schedule-import.json` (JSON) | `RateSchedule.cs`, `RateScheduleUser.cs`, `RateScheduleExpense.cs`, `RateScheduleFlatFee.cs` |
| Rate Schedule | `rate-schedule-import.schema.json` | `rate-schedule-import.csv` | `RateSchedule.cs` |
| Rate Schedule Timekeepers | `rate-schedule-timekeeper-import.schema.json` | `rate-schedule-timekeeper-import.csv` | `RateScheduleUser.cs` |
| Rate Schedule Expenses | `rate-schedule-expense-import.schema.json` | `rate-schedule-expense-import.csv` | `RateScheduleExpense.cs` |
| Rate Schedule Flat Fees | `rate-schedule-flatfee-import.schema.json` | `rate-schedule-flatfee-import.csv` | `RateScheduleFlatFee.cs` |
| Billing Codes | `billing-code-import.schema.json` | `billing-code-import.csv` | `BillingCode.cs` |
| Billing Items | `billing-item-import.schema.json` | `billing-item-import.csv` | `BillingItem.cs` |
| Invoices | `invoice-import.schema.json` | `invoice-import.csv` | `Invoice.cs` |
| Transactions | `transaction-import.schema.json` | `transaction-import.csv` | `Transaction.cs` |
| Transaction Applications | `transaction-application-import.schema.json` | `transaction-application-import.csv` | `TransactionApplication.cs` |
| Project Funds | `project-fund-import.schema.json` | `project-fund-import.csv` | `ProjectFund.cs` |

## Required Fields Summary

### Rate Schedule (Composite - JSON Only)
- `name` (string, max 200 chars)
- `orgId` (int)
- `userRates` (array, optional) - Nested timekeeper rates
- `expenseRates` (array, optional) - Nested expense templates
- `flatFeeRates` (array, optional) - Nested flat fee templates

### Rate Schedule (CSV)
- `name` (string, max 200 chars)
- `orgId` (int)

### Rate Schedule Timekeeper
- `rateScheduleId` (int or @external-id)
- `userId` (int or @external-id)
- `rate` (decimal)

### Rate Schedule Expense
- `rateScheduleId` (int or @external-id)
- `description` (string)
- `price` (decimal)

### Rate Schedule Flat Fee
- `rateScheduleId` (int or @external-id)
- `description` (string)
- `price` (decimal)

### Billing Code
- `codeSetId` (int or @external-id)
- `code` (string, max 50 chars)
- `description` (string, max 500 chars)

### Billing Item
- `projectId` (int or @external-id)
- `date` (date)
- `quantity` (decimal)
- `rate` (decimal)
- `billingType` ("Time" | "Expense" | "FlatFee")
- `userId` (required if billingType = "Time")

### Invoice
- `projectId` (int or @external-id)
- `invoiceNumber` (string, unique per project)
- `invoiceDate` (date)
- `total` (decimal, optional - validated against calculated value from billing items)
- `outstandingBalance` (decimal, optional - validated against calculated value from payments)

### Transaction
- `projectId` (int or @external-id)
- `date` (date)
- `total` (decimal)
- `transactionType` (0=Unknown | 1=Payment | 2=WriteOff | 3=Refund | 4=Credit)
- `method` (string, maps to Source)
- `description` (string, maps to ReferenceNumber)

### Transaction Application
- `transactionId` (int or @external-id)
- `amount` (decimal)
- `invoiceId` OR `appliedToTransactionId` (one required, not both)

### Project Fund
- `projectId` (int or @external-id)
- `fundType` (0=Deposit | 1=Retainer | 2=Debit | 3=Refund)
- `date` (date)
- `amount` (decimal)
- `method` (string, maps to Source)
- `description` (string, maps to ReferenceNumber)

## Enum Values Reference

### billingType
- `Time` - Time entry (requires userId)
- `Expense` - Expense item
- `FlatFee` - Flat fee charge

### Invoice Status
- `Draft` - Not yet sent
- `Sent` - Sent to client
- `Paid` - Fully paid
- `PartiallyPaid` - Partially paid
- `Void` - Cancelled
- `Overdue` - Past due date

### Transaction Type
- `Payment` - Payment received (positive amount)
- `Credit` - Credit memo (positive amount)
- `Debit` - Debit/charge (negative amount)
- `Refund` - Refund issued (negative amount)

### Payment Method
- `Check`
- `CreditCard`
- `Cash`
- `Wire`
- `ACH`
- `Other`

### Fund Type
- `Trust` - Client trust account (IOLTA)
- `Retainer` - Retainer/advance payment
- `Operating` - Operating account

## Data Type Formats

| Type | Format | Example |
|------|--------|---------|
| Date | YYYY-MM-DD | `2025-01-15` |
| Decimal | #.## | `1234.50` |
| Integer | # | `12345` |
| Boolean | true/false | `true` |
| External ID | @string | `@legacy-proj-123` |
| String | text | `Legal research services` |

## Import Workflow

```
1. Prepare CSV files
   ├─ Validate format (UTF-8, proper headers)
   ├─ Check required fields
   └─ Verify external ID format (@prefix)

2. Upload to job
   └─ POST /v1/jobs with CSV file

3. Request validation
   ├─ POST /v1/jobs/{jobId}/validate
   ├─ Worker validates against JSON schema
   ├─ Worker checks business rules
   └─ Download validation report

4. Review validation results
   ├─ If errors: Fix CSV and create new job
   └─ If passed: Proceed to execution

5. Request execution
   ├─ POST /v1/jobs/{jobId}/execute
   ├─ Worker resolves external IDs
   ├─ Worker performs SqlBulkCopy
   ├─ Worker creates import maps
   ├─ Worker runs post-processing (calculates computed fields)
   └─ Download execution report

6. Post-processing
   ├─ Invoices: Calculate Total from billing items, Outstanding Balance from payments
   ├─ Validate imported totals/balances against calculated values
   ├─ Report mismatches in execution report
   ├─ Project Funds: Calculate ResultingBalance
   └─ Other computed columns as needed

7. Verify results
   ├─ Check database for imported records
   └─ Review execution report for any validation warnings
```

## Common Patterns

### Pattern: Import Time Entries with External References
```csv
externalId,projectId,userId,date,quantity,rate,billingType
@time-001,@proj-123,@user-456,2025-01-15,3.5,250.00,Time
@time-002,@proj-123,@user-789,2025-01-16,2.0,350.00,Time
```

### Pattern: Apply Payment to Invoice
```csv
# Step 1: Import transaction
externalId,projectId,transactionType,date,total,method,description
@pay-001,@proj-123,Payment,2025-02-01,1500.00,Check,CHK-001

# Step 2: Import transaction application
externalId,transactionId,invoiceId,amount
@app-001,@pay-001,@inv-001,1500.00
```

### Pattern: Trust Account with Deposits and Debits
```csv
externalId,orgId,projectId,fundType,date,amount,method,description
@fund-001,1,@proj-123,Deposit,2025-01-05,5000.00,Check,CHK-001
@fund-002,1,@proj-123,Debit,2025-01-20,450.00,Cash,Filing fees
@fund-003,1,@proj-123,Deposit,2025-02-01,2000.00,Wire,WIRE-001
```

## File Locations

```
BillingImportWorker/
├── schemas/
│   ├── README.md (detailed documentation)
│   ├── SCHEMA_INDEX.md (this file - quick reference)
│   ├── rate-schedule-import.schema.json (composite - JSON only)
│   ├── rate-schedule-parent-import.schema.json
│   ├── rate-schedule-timekeeper-import.schema.json
│   ├── rate-schedule-expense-import.schema.json
│   ├── rate-schedule-flatfee-import.schema.json
│   ├── billing-code-import.schema.json
│   ├── billing-item-import.schema.json
│   ├── invoice-import.schema.json
│   ├── transaction-import.schema.json
│   ├── transaction-application-import.schema.json
│   └── project-fund-import.schema.json
└── templates/
    ├── rate-schedule-import.json (JSON example)
    ├── rate-schedule-parent-import.csv
    ├── rate-schedule-timekeeper-import.csv
    ├── rate-schedule-expense-import.csv
    ├── rate-schedule-flatfee-import.csv
    ├── billing-code-import.csv
    ├── billing-item-import.csv
    ├── invoice-import.csv
    ├── transaction-import.csv
    ├── transaction-application-import.csv
    └── project-fund-import.csv
```

## Validation Tools

**Online JSON Schema Validator:**
- https://www.jsonschemavalidator.net/

**CSV Lint Tools:**
- https://csvlint.io/

**Recommended: Build custom validator in worker**
```csharp
using Json.Schema;

var schema = JsonSchema.FromFile("billing-item-import.schema.json");
var instance = JsonDocument.Parse(csvRowAsJson);
var results = schema.Evaluate(instance);

if (!results.IsValid)
{
    // Handle validation errors
}
```
