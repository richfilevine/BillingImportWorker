# Billing Import Schemas

This directory contains JSON schemas and CSV templates for importing billing data into the FV.Billing system.

## Schema Files

### 1. Rate Schedule Import
**File:** `rate-schedule-import.schema.json`
**Template:** N/A (JSON only - nested structure not suitable for CSV)
**Purpose:** Import complete rate schedules with nested timekeeper rates, expense templates, and flat fee templates

**Key Fields:**
- `rateScheduleName`: Name of the rate schedule
- `effectiveDate`: Date when this rate schedule becomes effective
- `userRates`: Array of timekeeper hourly rates (optional)
- `expenseRates`: Array of expense templates with standard rates (optional)
- `flatFeeRates`: Array of flat fee templates (optional)

**Target Entities:**
- `RateSchedule.cs` - Parent rate schedule
- `RateScheduleUser.cs` - Timekeeper rates
- `RateScheduleExpense.cs` - Expense templates
- `RateScheduleFlatFee.cs` - Flat fee templates

**Notes:**
- This is a composite import that creates a rate schedule and all its associated child records in one operation
- Use JSON format for import (not CSV) due to nested array structure
- Alternative: Import rate schedule parent separately, then use individual imports for timekeepers/expenses/flat fees
- Each rate schedule can have multiple users, expenses, and flat fees

---

### 2. Rate Schedule Timekeeper Import
**File:** `rate-schedule-timekeeper-import.schema.json`
**Template:** `../templates/rate-schedule-timekeeper-import.csv`
**Purpose:** Import timekeeper hourly rates for rate schedules

**Key Fields:**
- `rateScheduleId`: Reference to parent rate schedule
- `userId`: Timekeeper/user being assigned a rate
- `hourlyRate`: Billing rate per hour

**Notes:**
- Import rate schedules first, then rate schedule timekeepers
- One rate schedule can have many users
- Users can appear in multiple rate schedules with different rates

---

### 3. Billing Code Import
**File:** `billing-code-import.schema.json`
**Template:** `../templates/billing-code-import.csv`
**Purpose:** Import billing codes into code sets

**Key Fields:**
- `billingCodeSetId`: Reference to parent code set (must exist, external ID format)
- `key`: The code identifier (e.g., "RESEARCH", max 10 chars)
- `description`: Human-readable description (required)

**Code Set Structure (per org):**
- 2 Time code sets
- 2 Expense code sets
- 2 Flat Fee code sets

**Notes:**
- Billing CodeSets are automatically created when an Org is created and converted to billing-enabled
- There are two for each Billing Category (Time, Expense, FlatFee) and are not user-editable
- The ID of the CodeSet is determined by the BillingCategory and the Position (0 or 1)
- Deleted codes allowed during import but cleaned up later if not tied to billing items

---

### 4. Billing Item Import
**File:** `billing-item-import.schema.json`
**Template:** `../templates/billing-item-import.csv`
**Purpose:** Import billing items (time entries, expenses, flat fees)

**Key Fields:**
- `projectId`: Project this item belongs to (required)
- `userId`: Timekeeper (required for Time entries, optional for Expense/FlatFee)
- `date`: Date work was performed (required)
- `quantity`: Hours for time, units for expenses, 1 for flat fees
- `rate`: Hourly rate for time, unit cost for expenses, total for flat fees
- `amount`: Total (auto-calculated if not provided: quantity × rate)
- `billingType`: "Time", "Expense", or "FlatFee"

**Validation Rules:**
- `userId` is required when `billingType` = "Time"
- `amount` defaults to `quantity × rate` if not provided
- `isBillable` and `isChargeable` default to `true`

**Notes:**
- Import projects first
- Resolve user external IDs before import
- Can optionally set `invoiceId` if already invoiced

---

### 5. Invoice Import
**File:** `invoice-import.schema.json`
**Template:** `../templates/invoice-import.csv`
**Purpose:** Import invoices

**Key Fields:**
- `projectId`: Project this invoice belongs to (required)
- `invoiceNumber`: Unique invoice number per project
- `invoiceDate`: Date invoice was created
- `total`: Total invoice amount (optional - can be imported for validation)
- `outstandingBalance`: Outstanding balance (optional - can be imported for validation)

**Post-Processing and Validation:**
After import, post-processing calculates:
- Invoice **Total** from associated billing items (sum of billable items)
- **Outstanding Balance** from payment applications (total minus payments)
- Other computed columns (BillableTotal, status values, etc.)

**Mismatch Reporting:**
If you import `total` and/or `outstandingBalance` values, post-processing will compare them against calculated values. Any mismatches will be included in the execution report, allowing you to identify discrepancies between legacy system values and recalculated values.

**Invoice Line Items:**
- FV.Billing doesn't have a separate invoice line items table
- Instead, BillingItems reference `invoiceId` when included in an invoice
- To associate billing items with an invoice:
  1. Import invoice first
  2. Update BillingItems to set `invoiceId` field
  3. OR provide `billingItemIds` array in invoice import (if supported)

**Status Values:**
- `Draft`: Invoice not yet sent
- `Sent`: Invoice sent to client
- `Paid`: Fully paid
- `PartiallyPaid`: Some payments received
- `Void`: Cancelled invoice
- `Overdue`: Past due date

---

### 6. Transaction Import
**File:** `transaction-import.schema.json`
**Template:** `../templates/transaction-import.csv`
**Purpose:** Import transactions (payments, credits, debits, refunds)

**Key Fields:**
- `projectId`: Project this transaction belongs to
- `date`: Date of transaction
- `total`: Transaction amount (can be positive or negative depending on type)
- `transactionType`: 0=Unknown, 1=Payment, 2=WriteOff, 3=Refund, 4=Credit
- `method`: Payment method description (maps to Source field)
- `description`: Check number, reference, etc. (maps to ReferenceNumber field)

**Transaction Types:**
- **Payment**: Money received from client (positive amount)
- **Credit**: Credit memo/adjustment (positive amount)
- **Debit**: Debit from account (negative amount)
- **Refund**: Money returned to client (negative amount)

**Important:**
- Entity is called `Transaction`, NOT "Payment"
- Transactions alone don't reduce invoice balances
- Use TransactionApplication to apply transactions to invoices

---

### 7. Transaction Application Import
**File:** `transaction-application-import.schema.json`
**Template:** `../templates/transaction-application-import.csv`
**Purpose:** Apply transactions to invoices or other transactions

**Key Fields:**
- `transactionId`: The transaction being applied
- `invoiceId`: Invoice to apply to (for payment/credit applications)
- `appliedToTransactionId`: Another transaction (for refunds)
- `amount`: Amount being applied

**Application Patterns:**

**Payment to Invoice:**
```csv
transactionId,invoiceId,appliedToTransactionId,amount
@txn-001,@inv-001,,1500.00
```

**Credit to Invoice:**
```csv
transactionId,invoiceId,appliedToTransactionId,amount
@txn-credit,@inv-001,,100.00
```

**Refund (Transaction to Transaction):**
```csv
transactionId,invoiceId,appliedToTransactionId,amount
@txn-refund,,@txn-original-payment,50.00
```

**Validation Rules:**
- Must provide EITHER `invoiceId` OR `appliedToTransactionId`, not both
- `amount` cannot exceed source transaction amount
- Applications reduce invoice balance

---

### 8. Project Fund Import
**File:** `project-fund-import.schema.json`
**Template:** `../templates/project-fund-import.csv`
**Purpose:** Import project fund transactions (trust accounts, retainers)

**Key Fields:**
- `projectId`: Project this fund belongs to
- `fundType`: 0=Deposit, 1=Retainer, 2=Debit, 3=Refund
- `date`: Date of fund transaction
- `amount`: Transaction amount
- `method`: Payment method description (maps to Source field)
- `description`: Check number, reference, etc. (maps to ReferenceNumber field)

**Note:** `resultingBalance` should not be imported - it will be calculated after all imports are complete.

**Fund Types:**
- **Deposit**: Funds deposited into account
- **Retainer**: Retainer/advance payment for services
- **Debit**: Debit from account
- **Refund**: Refund from account

**Amount Handling:**
```csv
# Initial deposit
amount,description
+5000.00,Initial trust deposit

# Debit for expenses
amount,description
-450.00,Filing fees paid from trust

# Additional deposit
amount,description
+2000.00,Additional trust deposit
```

**Validation:**
- Trust fund balances typically cannot go negative
- Retainer balances can be negative (overage)

---

## External ID Convention

All schemas support external IDs for references to legacy system entities.

**Format:** Prefix with `@` to indicate external ID
- `@legacy-project-123` = External ID
- `12345` = Internal Filevine ID

**Example:**
```csv
externalId,projectId,userId,amount
@legacy-item-001,@legacy-project-123,@legacy-user-456,100.00
```

**Resolution:**
- Import workers resolve external IDs using the ImportMaps table
- External IDs are scoped to OrgId
- Import maps can be persistent (across jobs) or job-specific

---

## Import Order Dependencies

Follow this order to satisfy foreign key relationships:

1. **Projects** (if not already in system)
2. **Users** (if not already in system)
3. **Rate Schedules** → **Rate Schedule Timekeepers/Expenses/Flat Fees**
4. **Billing Code Sets** (if not already in system) → **Billing Codes**
5. **Billing Items**
6. **Invoices** (then update BillingItems.InvoiceId)
7. **Transactions**
8. **Transaction Applications** (references Transactions and Invoices)
9. **Project Funds** (can be imported anytime after Projects)

---

## Validation Tips

**Before importing:**
1. Validate CSV against JSON schema
2. Check for duplicate external IDs
3. Verify all referenced entities exist (projects, users, code sets, invoices)
4. Verify amounts calculate correctly (quantity × rate = amount)
5. Check date formats (ISO 8601: YYYY-MM-DD)

**Common Issues:**
- Missing required fields (projectId, date for billing items)
- Invalid foreign key references (project doesn't exist)
- Duplicate external IDs within same import
- Incorrect date formats
- Amount calculation mismatches
- Transaction applications exceeding transaction amount
- Negative trust fund balances

---

## CSV Format Requirements

- **Encoding:** UTF-8
- **Line endings:** CRLF (Windows) or LF (Unix)
- **Headers:** First row must contain column names matching schema properties
- **Quotes:** Use double quotes for fields containing commas or newlines
- **Empty values:** Leave blank for optional fields (don't use "null" or "NULL")
- **Booleans:** Use "true" or "false" (lowercase)
- **Dates:** ISO 8601 format (YYYY-MM-DD)
- **Numbers:** No currency symbols, use decimal point (not comma)

**Example:**
```csv
externalId,projectId,amount,description,isBillable
@item-001,@proj-123,100.50,"Research, analysis, and documentation",true
@item-002,@proj-123,75.00,,true
@item-003,@proj-124,200.00,Court appearance,false
```

---

## Schema Versioning

All schemas are currently version 1.0:
- `urn:filevine:bulkdata:billing-item:import:1.0`

Future versions will be backwards-compatible within the same major version. Breaking changes will result in a new major version (e.g., 2.0).
