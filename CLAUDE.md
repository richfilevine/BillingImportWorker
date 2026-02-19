# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

BulkData (formerly Pyvine Decommission) is a cloud-native bulk data migration system for Filevine. It replaces the legacy "Pyvine" desktop tool with a scalable, event-driven architecture that processes large CSV files (up to 5GB) for data migrations across domains like Time & Billing and Teams.  This project is focused specifically on the Billing aspect and will handle imports of rate schedules, billing codes, billing items to include time entries, invoices, payments, project funds, transfer of project funds to payments, and application of payments to invoices.  

**Key Architecture:**
- BulkData API Service: Public REST API for job management -- this will be handled by a different team and may need to be simulated
- BulkData UI: Svelte 5 SPA for job creation and monitoring -- this will be handled by a different team and may need to be simulated
- DataFlow Service: Orchestrates job state machine and workload partitioning -- this will be handled by a different team and may need to be simulated
- KEDA Scaled Workers: Job Validation Worker and Job Execution Worker -- these are the main focus of this project
- Event-driven via AWS EventBridge and SQS -- this will be handled by a different team and may need to be simulated 
- Storage: S3 (files), PostgreSQL (DataFlow DB), BulkData DB (metadata) -- this will be handled by a different team and may need to be simulated

## Technology Stack

- **Backend**: C# (.NET)
- **Frontend**: Svelte 5 with Terroir
- **Infrastructure**: AWS EKS, KEDA, EventBridge, SQS, S3, PostgreSQL
- **Data Validation**: JSON Schema (v2020-12)
- **Authentication**: OAuth2/OIDC with Filevine Identity Server (FV ID)

## Development Commands

### Building
```bash
# Build the solution
dotnet build

# Build specific project (adjust path based on actual project structure)
dotnet build src/BillingImportWorker/BillingImportWorker.csproj
dotnet build src/ValidationWorker/ValidationWorker.csproj
dotnet build src/ExecutionWorker/ExecutionWorker.csproj
```

### Testing
```bash
# Run all tests
dotnet test

# Run specific test project
dotnet test tests/BillingImportWorker.Tests/BillingImportWorker.Tests.csproj

# Run with coverage
dotnet test /p:CollectCoverage=true /p:CoverletOutputFormat=cobertura

# Run specific test class or method
dotnet test --filter "FullyQualifiedName~BillingItemImportTests"
```

### Running Workers Locally
```bash
# Run Validation Worker (adjust project path as needed)
dotnet run --project src/ValidationWorker --environment Development

# Run Execution Worker (adjust project path as needed)
dotnet run --project src/ExecutionWorker --environment Development

# Run with specific configuration
dotnet run --project src/ExecutionWorker --configuration Release

# Pass runtime arguments (e.g., job ID for testing)
dotnet run --project src/ExecutionWorker -- --jobId=<guid>
```

### Database Setup & Testing
```bash
# Set up local test database (SQL Server)
docker run -e "ACCEPT_EULA=Y" -e "SA_PASSWORD=YourStrong@Passw0rd" \
    -p 1433:1433 --name sql-test -d mcr.microsoft.com/mssql/server:2019-latest

# Run database migrations (if using EF Core migrations)
dotnet ef database update --project src/BillingImportWorker.Dal

# Seed test data
dotnet run --project tools/DatabaseSeeder

# Connect to database for inspection
sqlcmd -S localhost -U sa -P "YourStrong@Passw0rd"
```

### Simulating External Components
```bash
# Run mock EventBridge/SQS (using LocalStack)
docker run -p 4566:4566 localstack/localstack

# Run mock S3 for CSV file storage
aws --endpoint-url=http://localhost:4566 s3 mb s3://bulkdata-test

# Upload test CSV to mock S3
aws --endpoint-url=http://localhost:4566 s3 cp test-data.csv s3://bulkdata-test/jobs/
```

### Docker/Kubernetes (Future)
```bash
# Build Docker image for validation worker
docker build -t billing-validation-worker -f src/ValidationWorker/Dockerfile .

# Build Docker image for execution worker
docker build -t billing-execution-worker -f src/ExecutionWorker/Dockerfile .

# Deploy to EKS (via CI/CD pipeline)
# Manual deployment not recommended
```

### Deletion Commands (CLI Tool)

The deletion CLI tool helps developers and QA test deletion functionality locally.

```bash
# Preview what would be deleted for a job
dotnet run --project tools/DeletionCli -- preview --jobId=<guid> --orgId=<guid>

# Delete all records for a specific job
dotnet run --project tools/DeletionCli -- delete --jobId=<guid> --orgId=<guid>

# Delete specific records by external IDs
dotnet run --project tools/DeletionCli -- delete-by-ids \
    --entityType=BillingItem \
    --externalIds=@item-001,@item-002,@item-003 \
    --orgId=<guid>

# Check deletion request status
dotnet run --project tools/DeletionCli -- status --requestId=<guid>

# List all pending deletion requests
dotnet run --project tools/DeletionCli -- list-pending --orgId=<guid>

# Dry-run mode (always preview, never execute)
dotnet run --project tools/DeletionCli -- delete --jobId=<guid> --orgId=<guid> --dry-run

# Validate deletion safety (check for sent invoices, modified records, etc.)
dotnet run --project tools/DeletionCli -- validate --jobId=<guid> --orgId=<guid>

# Delete with confirmation prompt
dotnet run --project tools/DeletionCli -- delete --jobId=<guid> --orgId=<guid> --interactive

# Force deletion (bypass safety checks - USE WITH CAUTION)
dotnet run --project tools/DeletionCli -- delete --jobId=<guid> --orgId=<guid> --force
```

**Example Output:**
```
$ dotnet run --project tools/DeletionCli -- preview --jobId=abc123 --orgId=org456

Deletion Preview for Job: abc123
Organization: org456
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Entities to Delete:
┌─────────────────────────┬───────┬────────────────────────────┐
│ Entity Type             │ Count │ Sample External IDs        │
├─────────────────────────┼───────┼────────────────────────────┤
│ TransactionApplication  │     8 │ @app-001, @app-002, ...    │
│ BillingItem             │ 1,500 │ @item-001, @item-002, ...  │
│ Invoice                 │    25 │ @inv-001, @inv-002, ...    │
│ Transaction             │    10 │ @txn-001, @txn-002, ...    │
└─────────────────────────┴───────┴────────────────────────────┘

Deletion Order:
  1. TransactionApplication (8 records)
  2. BillingItem (1,500 records)
  3. Invoice (25 records)
  4. Transaction (10 records)

Warnings:
  ⚠ 2 invoices have been sent to clients
  ⚠ 5 billing items have been modified since import

Total Records: 1,543

Run with --delete flag to proceed with deletion.
```

## Core Architecture Concepts

### Job Lifecycle & State Machine

Jobs progress through these states:
```
DataUploadPending → ValidationRequested → ValidationQueued → ValidationInProgress
→ ValidationFailed OR ExecutionPending → ExecutionRequested → ExecutionQueued
→ ExecutionInProgress → ExecutionCompletedWithErrors OR ExecutionCompleted
```

Cancellation is possible at any stage via `CancellationRequested → Cancelled`.

### Event-Driven Workflow

**BulkData API publishes events:**
- `BulkDataJobValidationRequested`
- `BulkDataJobExecutionRequested`
- `BulkDataJobCancellationRequested`

**Workers publish progress events:**
- `BulkDataJobValidationQueued/Progress/Completed`
- `BulkDataJobExecutionQueued/Progress/Completed`
- `BulkDataJobCancellationCompleted`

All events include a `correlationId` (matching ASP.NET request ID) for saga tracking.

### Type Operations System

**Billing Domain Types** (e.g., `rate-schedule`, `billing-code`, `billing-item`, `invoice`, `payment`) have **Operations** (Import, Update, Delete).

Each type operation has:
- JSON Schema (for validation)
- CSV Template (generated from schema)
- **SQL table mapping** (direct database inserts via SqlBulkCopy)
- Business logic handlers (for complex operations like payment application)

Example: `billing-item` + `import` operation → validates against schema → SqlBulkCopy inserts into BillingItems table → post-processing for relationships.

### KEDA Worker Scaling

**Job Validation Worker:**
- Single-threaded JSON parsing/validation
- Streams CSV from S3 (or simulated source)
- Validates against JSON Schema
- Checks business rules (unique external IDs, required references)
- Produces validation report CSV
- Target: 58 rows/sec, 210,000 rows/hour

**Job Execution Worker (Billing Focus):**
- Uses **SqlBulkCopy** for high-performance direct database inserts
- Batches of 10,000-50,000 rows per operation (configurable)
- Single or multi-threaded depending on table dependencies
- Handles billing operations in order:
  1. Rate schedules → RateSchedule, RateScheduleUser, RateScheduleExpense, RateScheduleFlatFee tables
  2. Billing codes → BillingCodeSet and BillingCode tables
  3. Billing items/time entries → BillingItem table
  4. Invoices → Invoice table 
  5. Transactions → Transaction table
  6. Transaction applications → TransactionApplication table + invoice balance updates
  7. Project funds → ProjectFunds table 
- Target: **500-1000+ rows/sec** (SqlBulkCopy is significantly faster than API calls)
- Estimated: 1-3 million rows/hour for simple inserts
- Complex operations (payment applications, invoice generation) may be slower
- Billing items are tracked and post-processed to update incremental hours; invoices are tracked and post-processed to update invoice balances; project funds are tracked and post-processed to update the project fund running balances
- Invoice PDFs will not be created as part of the process


**Constraints:**
- Max 8 concurrent KEDA workers per cell
- One execution job at a time per tenant (FIFO SQS queue)
- Database connection pooling limits (max ~100 connections per worker)
- 12-hour SQS visibility timeout with 30-second heartbeat extensions

### Idempotency & Fault Tolerance

**Process Retries:**
- `JobProcess` table uses unique index on `(jobId, processKind)` to prevent duplicates
- `Attempt` number tracks current valid process
- Workers check PostgreSQL `xmin` column for optimistic concurrency
- `UpdatedAt` timestamps monitor stale attempts (>30 seconds)
- Rows have statuses: `Pending` (retry), `Processing` (conditional), `Done` (no retry), `Failed` (no retry)

**Graceful Shutdowns:**
- Handle SIGTERM with 5-second cleanup window
- Mark in-progress rows as failed
- Acknowledge or re-queue SQS messages

### Database Connection & Transaction Strategy

**Connection Pooling:**
- Configure max pool size based on worker concurrency (recommended: 50-100 per worker)
- Use separate connection strings for read vs write operations if needed
- Monitor connection pool exhaustion via performance counters

**SqlBulkCopy Configuration:**
- Batch size: 10,000-50,000 rows per batch (tunable per entity type)
- Use `SqlBulkCopyOptions.TableLock` for maximum performance
- Use `SqlBulkCopyOptions.CheckConstraints` to validate foreign keys
- Use `SqlBulkCopyOptions.FireTriggers` only if necessary (impacts performance)
- Timeout: 300 seconds (5 minutes) per batch

**Transaction Management:**
- Single transaction per batch for atomicity
- Commit after successful batch insert
- Rollback on failure, mark affected rows as failed in JobProcessRow table
- Use transaction isolation level: READ COMMITTED (default)

**Operation Ordering (to avoid deadlocks):**
1. Reference data first (rates, codes, projects)
2. Parent entities (invoices, payments)
3. Child entities (billing items, payment applications)
4. Updates to aggregates (invoice balances, project fund balances)

**Error Handling:**
- Retry transient SQL errors (timeout, deadlock) with exponential backoff
- Fail immediately on constraint violations or schema errors
- Log detailed SQL exceptions for troubleshooting

### Data Storage & Cleanup

**S3 Buckets:**
- Job data files (CSV uploads)
- Validation/execution report CSVs
- Glacier Instant Retrieval with 180-day TTL

**PostgreSQL (DataFlow DB):**
- `JobProcess` table: job state, counts, timestamps
- `JobProcessRow` table: per-row progress, external/Filevine ID mappings, errors
- 7-day TTL lifecycle policy

**Cleanup Worker:**
- Hourly background KEDA job
- Alerts on stale jobs (queued/running >11 hours)
- Deletes data after 30 days

### Authentication & Authorization

**BulkData UI (Simulated/External):**
- OAuth2 Authorization Code + PKCE flow
- User login via Filevine Identity Server
- Micro BFF proxies requests to BulkData API

**BulkData API (Simulated/External):**
- OIDC/OAuth2 token validation
- Tenant scoping from JWT claims
- Partner scope vs internal/admin scopes

**Billing Import Workers:**
- **Direct database access** - no API authentication needed
- Database connection string per environment (dev, staging, prod)
- Database credentials stored in secure configuration (Octopus Variables)
- Tenant isolation enforced via TenantId column in all billing tables
- Workers receive TenantId from JobProcess message and filter all operations accordingly

## API Endpoints (External - For Reference Only)

**Note:** These endpoints are implemented by other teams. For local development and testing, you may need to create mock implementations or use test harnesses.

### Public Endpoints (`~/v1/types`) - Handled by BulkData API Team
```
GET  ~/v1/types                                           # List available types
GET  ~/v1/types/{type}                                    # Get type metadata
GET  ~/v1/types/{type}/operations/{operation}/schema      # JSON Schema
GET  ~/v1/types/{type}/operations/{operation}/template    # CSV template
```

### Partner Endpoints (`~/v1/jobs`) - Handled by BulkData API Team
```
POST  ~/v1/jobs                                           # Create job
GET   ~/v1/jobs                                           # List jobs
GET   ~/v1/jobs/{jobId}                                   # Get job details
PATCH ~/v1/jobs/{jobId}                                   # Update description
PUT   ~/v1/jobs/{jobId}/data                              # Mint PUT presigned URL
POST  ~/v1/jobs/{jobId}/validate                          # Request validation
POST  ~/v1/jobs/{jobId}/execute                           # Request execution
GET   ~/v1/jobs/{jobId}/validation/report                 # Download validation report
GET   ~/v1/jobs/{jobId}/execution/report                  # Download execution report
POST  ~/v1/jobs/{jobId}/cancel                            # Cancel job
```

### Domain Endpoints (`~/v1/domain/tenants/{tenantId}`) - Handled by BulkData API Team
Used by workers to access presigned URLs for data/report files. May need to be simulated locally.

## Database Schema

### Billing Database Tables (Target Schema)

The target database is the existing **FV.Billing SQL Server database**. For detailed information about the import schemas, entity mappings, required fields, and data formats, see:

**[schemas/SCHEMA_INDEX.md](schemas/SCHEMA_INDEX.md)** - Quick reference guide for all import types

Key points about the target schema:
- **Entity/Table Mismatches**: Some entity class names differ from database table names (e.g., `Transaction.cs` → `Payment` table, `BillingCode.cs` → `BillingItemSelectListItem` table)
- **Mixed ID Types**: Entities use Guid IDs (BillingItem, ProjectFund, BillingCode) or int IDs (Invoice, Transaction, RateSchedule)
- **Computed Columns**: Do not import computed fields like BillableTotal, OriginalTotal, ResultingBalance
- **External ID Mapping**: The ImportMaps table tracks external IDs (@prefix) to internal IDs for cross-job references

### BulkData DB (Metadata)
```csharp
public class BulkDataType {
    int Id
    string Code              // e.g., "billing-item"
    string DisplayName       // e.g., "Billing Item"
}

public class TypeOperation {
    int Id
    int TypeId
    Operation Operation      // Import, Update, Delete
    JsonDocument JsonSchema
}

public class BulkDataJob {
    Guid Id
    Guid TenantId
    int OrgId
    int TypeOperationId
    JobStatus Status
    string? Description
    int? TotalRecords
    int ProcessedCount
    int ValidationErrorCount
    int ExecutionErrorCount
    string CreatedBy
    DateTimeOffset CreatedAt
    DateTimeOffset UpdatedAt
}
```

### DataFlow DB
```csharp
public class JobProcess {
    Guid Id
    Guid JobId                 // matches BulkDataJob.Id
    Guid TenantId
    int OrgId
    Guid CorrelationId
    string Type
    string Operation
    ProcessKind Process        // Validation or Execution
    int Attempt
    ProcessStatus Status       // Queued, Running, Succeeded, Cancelling, Canceled
    int TotalRecords
    int ProcessedCount
    int ErrorCount
    DateTimeOffset UpdatedAt
    DateTimeOffset? StartedAt
    DateTimeOffset? CompletedAt
    uint Xmin                  // PostgreSQL row version
}

public class JobProcessRow {
    Guid JobProcessId
    int RecordNumber
    string? ExternalId
    string? FilevineId
    int Attempt
    RowStatus Status           // Pending, Processing, Done, Failed, Skipped
    string? ErrorMessage
    DateTimeOffset UpdatedAt
}
```

## Type Operations (Billing Domain Focus)

### Billing Import Operations

For complete schema details, field requirements, and CSV templates, see [schemas/SCHEMA_INDEX.md](schemas/SCHEMA_INDEX.md).

**Rate Schedules:**
- `rate-schedule-import`: Import composite rate schedules with nested timekeepers, expenses, and flat fees (JSON only)
- `rate-schedule-import`: Import rate schedule records (CSV)
- `rate-schedule-timekeeper-import`: Import timekeeper hourly rates (CSV)
- `rate-schedule-expense-import`: Import expense rate templates (CSV)
- `rate-schedule-flatfee-import`: Import flat fee rate templates (CSV)
- Target table: `RateSchedule` (parent), `RateScheduleUser` (timekeepers), `RateScheduleExpense` (expense templates), `RateScheduleFlatFee` (flat fee templates)
- Key fields: name, orgId, rate (with banker's rounding: 2 decimals for time/flat fee, 3 decimals for expenses)

**Billing Codes:**
- `billing-code-import`: Import billing codes into code sets
- Target table: `BillingItemSelectListItem` (entity class: `BillingCode.cs`)
- Key fields: billingCodeSetId, key, description
- Note: Deleted codes allowed during import but cleaned up later if not tied to billing items
- Note: Billing CodeSets are automatically created when an Org is created and converted to billing-enabled. There are two for each Billing Category (Time, Expense, FlatFee) and are not user-editable.  The ID of the CodeSet is determined by the BillingCategory and the Position (0 or 1).  For example, the first Time CodeSet has a Position of 0, and the second Time CodeSet has a Position of 1.  The same is true for Expense and FlatFee CodeSets.  When importing Billing Codes, the CodeSetId is required and must match the existing CodeSet for the Org.

**Invoices:**
- `invoice-import`: Import invoices
- Target table: `Invoice`
- Key fields: projectId, invoiceNumber (unique per project), invoiceDate, mode (Editing/Final/Void/PendingApproval/Approved)
- **Import order**: Import invoices BEFORE billing items if importing already-invoiced historical data
- **Optional fields**: total, outstandingBalance (can be imported but will be validated against calculated values)
- Computed fields: Do NOT import BillableTotal, computed status values
- **Post-processing**: After import, post-processing calculates invoice Total from associated billing items and Outstanding Balance from payment applications. If imported values differ from calculated values, mismatches are reported in the execution report.

**Billing Items:**
- `billing-item-import`: Import time entries, expenses, and flat fees
- Target table: `BillingItem`
- Key fields: projectId, date, quantity, rate, billingCategory (Time/Expense/FlatFee)
- Field usage: userId (Time only), unit (Expense only)
- Banker's rounding: rate (2 decimals for Time/FlatFee, 3 decimals for Expense), quantity (2 decimals all types)
- Business rules: Item must be billable to be chargeable
- **Invoice reference**: invoiceId can reference an existing invoice (if already invoiced) or be null (for unbilled items)
- Computed fields: Do NOT import OriginalTotal, FinalTotal, ProjectFinanceTotal, BillableTotal

**Transactions (Payments):**
- `transaction-import`: Import payments, credits, debits, refunds
- Target table: `Payment` (entity class: `Transaction.cs`)
- Key fields: projectId, transactionType (Payment/Credit/Debit/Refund), date, total, method (maps to Source), description (maps to ReferenceNumber)

**Transaction Applications:**
- `transaction-application-import`: Import payment applications to invoices
- Target table: `PaymentApplication` (entity class: `TransactionApplication.cs`)
- Key fields: transactionId, amount, invoiceId OR appliedToTransactionId (one required, not both)

**Project Funds:**
- `project-fund-import`: Import trust/retainer fund transactions
- Target table: `ProjectFund`
- Key fields: projectId, fundType (Deposit/Retainer/Debit/Refund), date, amount, method (maps to Source), description (maps to ReferenceNumber)
- Note: ResultingBalance is NOT imported; calculated after all imports complete

## External ID Convention & Mapping Strategy

### External ID Usage

**Purpose:** External IDs allow imports from legacy systems without requiring upfront ID mapping. The import worker resolves external IDs to internal Filevine IDs during execution.

**CSV Convention:**
- Use `@` prefix to indicate an external ID: `@legacy-project-123`
- Without prefix, value is treated as internal Filevine ID: `12345`

**Example CSV:**
```csv
externalId,projectId,amount,invoiceId
@legacy-item-001,@legacy-project-123,100.00,@legacy-invoice-456
@legacy-item-002,67890,50.00,
```

### Import Map Strategy

**Import Map Table:**
```sql
CREATE TABLE ImportMaps (
    Id BIGINT IDENTITY PRIMARY KEY,
    TenantId UNIQUEIDENTIFIER NOT NULL,
    JobId UNIQUEIDENTIFIER NULL,  -- NULL = persistent across jobs
    ExternalId NVARCHAR(256) NOT NULL,
    EntityType NVARCHAR(50) NOT NULL, -- Project, User, Invoice, Payment, etc.
    FilevineId BIGINT NOT NULL,
    CreatedAt DATETIME2 DEFAULT GETUTCDATE(),
    UNIQUE (TenantId, EntityType, ExternalId)
);
```

**Resolution Logic:**
```csharp
public async Task<int> ResolveProjectIdAsync(
    string projectIdValue,
    Guid tenantId,
    Guid jobId)
{
    // If not prefixed with @, treat as internal ID
    if (!projectIdValue.StartsWith("@"))
        return int.Parse(projectIdValue);

    var externalId = projectIdValue.Substring(1); // Remove @

    // Look up in import map
    var map = await _db.ImportMaps
        .Where(m => m.TenantId == tenantId
                 && m.EntityType == "Project"
                 && m.ExternalId == externalId)
        .FirstOrDefaultAsync();

    if (map == null)
        throw new InvalidOperationException(
            $"External ID '{externalId}' not found in import map for Project");

    return (int)map.FilevineId;
}
```

**Building Import Maps:**

During import, create map entries for newly inserted records:
```csharp
public async Task ImportBillingItemsAsync(List<BillingItemImportRow> rows, Guid tenantId, Guid jobId)
{
    // Resolve external references FIRST
    foreach (var row in rows)
    {
        row.ProjectId = await ResolveProjectIdAsync(row.ProjectIdValue, tenantId, jobId);
        if (row.InvoiceIdValue != null)
            row.InvoiceId = await ResolveInvoiceIdAsync(row.InvoiceIdValue, tenantId, jobId);
    }

    // Bulk insert billing items
    var insertedIds = await BulkInsertBillingItemsAsync(rows, tenantId);

    // Create import map entries for items with external IDs
    var mapEntries = rows
        .Where(r => r.ExternalId != null)
        .Zip(insertedIds, (row, id) => new ImportMap
        {
            TenantId = tenantId,
            JobId = jobId,
            ExternalId = row.ExternalId,
            EntityType = "BillingItem",
            FilevineId = id
        });

    await _db.ImportMaps.AddRangeAsync(mapEntries);
    await _db.SaveChangesAsync();
}
```

**Cross-Job References:**

For entities that need to be referenced across multiple import jobs (e.g., projects, users), set `JobId = NULL` to make mappings persistent:
```csharp
// Create persistent mapping for project
var projectMap = new ImportMap
{
    TenantId = tenantId,
    JobId = null,  // Persistent across jobs
    ExternalId = "@legacy-project-123",
    EntityType = "Project",
    FilevineId = newProjectId
};
```

## Record Deletion Patterns

### Overview

Hard deletion of imported records requires careful orchestration to maintain data integrity and avoid orphaned records. The system supports multiple deletion strategies depending on the use case.

### Deletion Strategies

#### 1. Job-Scoped Deletion

Delete all records created by a specific import job. This is the safest approach for rolling back failed or test imports.

**Requirements:**
- Track `JobId` in `ImportMaps` table (already exists)
- Delete in reverse dependency order to avoid foreign key violations

**Process:**
```csharp
public async Task DeleteJobRecordsAsync(Guid jobId, Guid orgId)
{
    using var transaction = await _db.Database.BeginTransactionAsync();

    try
    {
        // Step 1: Get all entity types imported in this job
        var importedEntities = await _db.ImportMaps
            .Where(m => m.JobId == jobId && m.OrgID == orgId)
            .GroupBy(m => m.EntityType)
            .Select(g => new { EntityType = g.Key, Ids = g.Select(x => x.FilevineId).ToList() })
            .ToListAsync();

        // Step 2: Delete in reverse dependency order
        foreach (var entityType in GetDeletionOrder())
        {
            var entityGroup = importedEntities.FirstOrDefault(e => e.EntityType == entityType);
            if (entityGroup == null) continue;

            await DeleteEntitiesByTypeAsync(entityType, entityGroup.Ids, orgId);
        }

        // Step 3: Clean up import maps for this job
        await _db.ImportMaps
            .Where(m => m.JobId == jobId && m.OrgID == orgId)
            .ExecuteDeleteAsync();

        await transaction.CommitAsync();
    }
    catch
    {
        await transaction.RollbackAsync();
        throw;
    }
}

private string[] GetDeletionOrder()
{
    // Delete in reverse dependency order (children first, parents last)
    return new[]
    {
        "TransactionApplication",  // References Transaction, Invoice
        "ProjectFund",              // References Transaction (optional)
        "Transaction",              // References Project
        "BillingItem",              // References Invoice, Project, User, BillingCode
        "Invoice",                  // References Project
        "RateScheduleUser",         // References RateSchedule, User
        "RateScheduleExpense",      // References RateSchedule
        "RateScheduleFlatFee",      // References RateSchedule
        "BillingCode",              // References BillingCodeSet
        "RateSchedule",             // References nothing
        "BillingCodeSet"            // References nothing
    };
}
```

#### 2. External ID-Based Deletion

Delete specific records by their external IDs. Useful for selective cleanup or removing specific legacy records.

**Process:**
```csharp
public async Task DeleteByExternalIdsAsync(
    string entityType,
    List<string> externalIds,
    Guid orgId)
{
    using var transaction = await _db.Database.BeginTransactionAsync();

    try
    {
        // Step 1: Resolve external IDs to internal IDs
        var maps = await _db.ImportMaps
            .Where(m => m.OrgID == orgId
                     && m.EntityType == entityType
                     && externalIds.Contains(m.ExternalId))
            .ToListAsync();

        if (maps.Count != externalIds.Count)
        {
            var missing = externalIds.Except(maps.Select(m => m.ExternalId)).ToList();
            throw new InvalidOperationException(
                $"External IDs not found: {string.Join(", ", missing)}");
        }

        var internalIds = maps.Select(m => m.FilevineId).ToList();

        // Step 2: Check for dependent records
        await ValidateNoDependentRecordsAsync(entityType, internalIds, orgId);

        // Step 3: Delete the records
        await DeleteEntitiesByTypeAsync(entityType, internalIds, orgId);

        // Step 4: Clean up import maps
        await _db.ImportMaps
            .Where(m => maps.Select(x => x.Id).Contains(m.Id))
            .ExecuteDeleteAsync();

        await transaction.CommitAsync();
    }
    catch
    {
        await transaction.RollbackAsync();
        throw;
    }
}
```

#### 3. Dependency Validation

Before deleting, validate that no other records reference the records to be deleted.

```csharp
private async Task ValidateNoDependentRecordsAsync(
    string entityType,
    List<long> ids,
    Guid orgId)
{
    var violations = new List<string>();

    switch (entityType)
    {
        case "Invoice":
            // Check if any BillingItems reference these invoices
            var billingItemCount = await _billingDb.BillingItems
                .Where(bi => bi.OrgID == orgId && ids.Contains(bi.InvoiceID ?? 0))
                .CountAsync();
            if (billingItemCount > 0)
                violations.Add($"{billingItemCount} BillingItems reference these Invoices");

            // Check if any TransactionApplications reference these invoices
            var appCount = await _billingDb.TransactionApplications
                .Where(ta => ids.Contains(ta.InvoiceID ?? 0))
                .CountAsync();
            if (appCount > 0)
                violations.Add($"{appCount} TransactionApplications reference these Invoices");
            break;

        case "Transaction":
            // Check if any TransactionApplications reference these transactions
            var txnAppCount = await _billingDb.TransactionApplications
                .Where(ta => ids.Contains(ta.TransactionID))
                .CountAsync();
            if (txnAppCount > 0)
                violations.Add($"{txnAppCount} TransactionApplications reference these Transactions");

            // Check if any ProjectFunds reference these transactions
            var fundCount = await _billingDb.ProjectFunds
                .Where(pf => pf.TransactionID != null && ids.Contains(pf.TransactionID.Value))
                .CountAsync();
            if (fundCount > 0)
                violations.Add($"{fundCount} ProjectFunds reference these Transactions");
            break;

        case "BillingItem":
            // BillingItems are typically leaf nodes, but check invoicing
            var invoicedCount = await _billingDb.BillingItems
                .Where(bi => bi.OrgID == orgId && ids.Contains(bi.ID) && bi.InvoiceID != null)
                .CountAsync();
            if (invoicedCount > 0)
                violations.Add($"{invoicedCount} BillingItems are already invoiced");
            break;

        case "RateSchedule":
            // Check if any child records exist
            var userRateCount = await _billingDb.RateScheduleUsers
                .Where(rsu => ids.Contains(rsu.RateScheduleID))
                .CountAsync();
            if (userRateCount > 0)
                violations.Add($"{userRateCount} RateScheduleUsers reference these RateSchedules");

            var expenseCount = await _billingDb.RateScheduleExpenses
                .Where(rse => ids.Contains(rse.RateScheduleID))
                .CountAsync();
            if (expenseCount > 0)
                violations.Add($"{expenseCount} RateScheduleExpenses reference these RateSchedules");

            var flatFeeCount = await _billingDb.RateScheduleFlatFees
                .Where(rsf => ids.Contains(rsf.RateScheduleID))
                .CountAsync();
            if (flatFeeCount > 0)
                violations.Add($"{flatFeeCount} RateScheduleFlatFees reference these RateSchedules");
            break;
    }

    if (violations.Any())
    {
        throw new InvalidOperationException(
            $"Cannot delete {entityType} records due to dependencies: {string.Join("; ", violations)}");
    }
}
```

#### 4. Entity-Specific Deletion

Implement hard delete for each entity type:

```csharp
private async Task DeleteEntitiesByTypeAsync(
    string entityType,
    List<long> ids,
    Guid orgId)
{
    switch (entityType)
    {
        case "BillingItem":
            // BillingItem uses Guid ID, need to convert
            var billingItemGuids = await _billingDb.BillingItems
                .Where(bi => bi.OrgID == orgId && ids.Contains(bi.ID))
                .Select(bi => bi.ID)
                .ToListAsync();

            await _billingDb.BillingItems
                .Where(bi => billingItemGuids.Contains(bi.ID))
                .ExecuteDeleteAsync();
            break;

        case "Invoice":
            await _billingDb.Invoices
                .Where(i => i.OrgID == orgId && ids.Contains(i.ID))
                .ExecuteDeleteAsync();
            break;

        case "Transaction":
            await _billingDb.Transactions
                .Where(t => ids.Contains(t.ID))
                .ExecuteDeleteAsync();
            break;

        case "TransactionApplication":
            await _billingDb.TransactionApplications
                .Where(ta => ids.Contains(ta.ID))
                .ExecuteDeleteAsync();
            break;

        case "ProjectFund":
            // ProjectFund uses Guid ID
            var fundGuids = await _billingDb.ProjectFunds
                .Where(pf => pf.OrgID == orgId && ids.Contains(pf.ID))
                .Select(pf => pf.ID)
                .ToListAsync();

            await _billingDb.ProjectFunds
                .Where(pf => fundGuids.Contains(pf.ID))
                .ExecuteDeleteAsync();
            break;

        case "RateScheduleUser":
            await _billingDb.RateScheduleUsers
                .Where(rsu => ids.Contains(rsu.ID))
                .ExecuteDeleteAsync();
            break;

        case "RateScheduleExpense":
            // Uses Guid ID
            var expenseGuids = await _billingDb.RateScheduleExpenses
                .Where(rse => ids.Contains(rse.ID))
                .Select(rse => rse.Guid)
                .ToListAsync();

            await _billingDb.RateScheduleExpenses
                .Where(rse => expenseGuids.Contains(rse.Guid))
                .ExecuteDeleteAsync();
            break;

        case "RateScheduleFlatFee":
            await _billingDb.RateScheduleFlatFees
                .Where(rsf => ids.Contains(rsf.ID))
                .ExecuteDeleteAsync();
            break;

        case "RateSchedule":
            await _billingDb.RateSchedules
                .Where(rs => rs.OrgID == orgId && ids.Contains(rs.ID))
                .ExecuteDeleteAsync();
            break;

        case "BillingCode":
            // BillingCode uses Guid ID
            var codeGuids = await _billingDb.BillingCodes
                .Where(bc => ids.Contains(bc.ID))
                .Select(bc => bc.ID)
                .ToListAsync();

            await _billingDb.BillingCodes
                .Where(bc => codeGuids.Contains(bc.ID))
                .ExecuteDeleteAsync();
            break;

        case "BillingCodeSet":
            // BillingCodeSet uses Guid ID
            var setGuids = await _billingDb.BillingCodeSets
                .Where(bcs => bcs.OrgID == orgId && ids.Contains(bcs.ID))
                .Select(bcs => bcs.ID)
                .ToListAsync();

            await _billingDb.BillingCodeSets
                .Where(bcs => setGuids.Contains(bcs.ID))
                .ExecuteDeleteAsync();
            break;

        default:
            throw new NotSupportedException($"Deletion not implemented for entity type: {entityType}");
    }
}
```

### Deletion Manifest Tracking

Track what was imported so you can later delete it systematically.

**Enhanced ImportMaps Table:**
```sql
CREATE TABLE ImportMaps (
    Id BIGINT IDENTITY PRIMARY KEY,
    OrgID INT NOT NULL,
    JobId UNIQUEIDENTIFIER NULL,  -- NULL = persistent across jobs
    ExternalId NVARCHAR(256) NOT NULL,
    EntityType NVARCHAR(50) NOT NULL,
    FilevineId BIGINT NOT NULL,
    CreatedAt DATETIME2 DEFAULT GETUTCDATE(),
    CreatedByUserId INT NULL,
    UNIQUE (OrgID, EntityType, ExternalId),
    INDEX IX_ImportMaps_JobId (JobId) INCLUDE (EntityType, FilevineId),
    INDEX IX_ImportMaps_EntityType_FilevineId (EntityType, FilevineId)
);
```

**Job Summary Table (for audit trail):**
```sql
CREATE TABLE JobDeletionHistory (
    Id BIGINT IDENTITY PRIMARY KEY,
    JobId UNIQUEIDENTIFIER NOT NULL,
    OrgID INT NOT NULL,
    DeletedAt DATETIME2 DEFAULT GETUTCDATE(),
    DeletedByUserId INT NOT NULL,
    EntityTypesDeleted NVARCHAR(MAX), -- JSON array of entity types
    RecordCounts NVARCHAR(MAX),       -- JSON object with counts per entity type
    Notes NVARCHAR(MAX),
    INDEX IX_JobDeletionHistory_JobId (JobId)
);
```

### Dry-Run Mode

Preview what would be deleted before committing:

```csharp
public async Task<DeletionPreview> PreviewJobDeletionAsync(Guid jobId, Guid orgId)
{
    var preview = new DeletionPreview { JobId = jobId, OrgId = orgId };

    // Get all entities that would be deleted
    var importedEntities = await _db.ImportMaps
        .Where(m => m.JobId == jobId && m.OrgID == orgId)
        .GroupBy(m => m.EntityType)
        .Select(g => new EntityDeletionInfo
        {
            EntityType = g.Key,
            Count = g.Count(),
            ExternalIds = g.Select(x => x.ExternalId).ToList(),
            InternalIds = g.Select(x => x.FilevineId).ToList()
        })
        .ToListAsync();

    preview.EntitiesToDelete = importedEntities;
    preview.DeletionOrder = GetDeletionOrder()
        .Where(et => importedEntities.Any(e => e.EntityType == et))
        .ToList();

    // Check for dependency issues
    foreach (var entity in importedEntities)
    {
        try
        {
            await ValidateNoDependentRecordsAsync(
                entity.EntityType,
                entity.InternalIds,
                orgId);
        }
        catch (InvalidOperationException ex)
        {
            preview.Warnings.Add($"{entity.EntityType}: {ex.Message}");
        }
    }

    return preview;
}

public class DeletionPreview
{
    public Guid JobId { get; set; }
    public Guid OrgId { get; set; }
    public List<EntityDeletionInfo> EntitiesToDelete { get; set; } = new();
    public List<string> DeletionOrder { get; set; } = new();
    public List<string> Warnings { get; set; } = new();
    public int TotalRecordCount => EntitiesToDelete.Sum(e => e.Count);
}

public class EntityDeletionInfo
{
    public string EntityType { get; set; }
    public int Count { get; set; }
    public List<string> ExternalIds { get; set; }
    public List<long> InternalIds { get; set; }
}
```

### API Endpoints for Deletion

**Delete by Job:**
```
DELETE /v1/jobs/{jobId}/records
Authorization: Bearer {token}

Response 200 OK:
{
  "jobId": "guid",
  "deletedAt": "2025-01-15T10:30:00Z",
  "recordsDeleted": {
    "BillingItem": 1500,
    "Invoice": 25,
    "Transaction": 10,
    "TransactionApplication": 8
  },
  "totalRecordsDeleted": 1543
}
```

**Preview Deletion:**
```
GET /v1/jobs/{jobId}/records/preview-delete
Authorization: Bearer {token}

Response 200 OK:
{
  "jobId": "guid",
  "orgId": 12345,
  "entitiesToDelete": [
    {
      "entityType": "BillingItem",
      "count": 1500,
      "externalIds": ["@item-001", "@item-002", ...]
    }
  ],
  "deletionOrder": ["TransactionApplication", "BillingItem", "Invoice"],
  "warnings": [
    "Invoice: 2 invoices have been sent to clients"
  ],
  "totalRecordCount": 1543
}
```

**Delete by External IDs:**
```
DELETE /v1/records/{entityType}
Authorization: Bearer {token}
Content-Type: application/json

{
  "externalIds": ["@legacy-001", "@legacy-002", "@legacy-003"]
}

Response 200 OK:
{
  "entityType": "BillingItem",
  "recordsDeleted": 3,
  "deletedAt": "2025-01-15T10:30:00Z"
}
```

### Best Practices

1. **Always Use Transactions**: Ensure all-or-nothing deletion to avoid partial deletions
2. **Log Everything**: Track who deleted what and when in audit tables
3. **Dry-Run First**: Always preview deletions before executing
4. **Validate Dependencies**: Check for foreign key references before deleting
5. **Delete in Order**: Follow reverse dependency order to avoid FK violations
6. **Limit Scope**: Use OrgID scoping to prevent cross-organization deletions
7. **Soft Delete Option**: Consider soft-deleting first, then hard-deleting after grace period
8. **Backup First**: For production deletions, take database backup first
9. **Rate Limit**: For large deletions, batch in smaller chunks to avoid locking
10. **Monitor Performance**: Track deletion performance and database lock contention

### Safety Checks

**Pre-Deletion Validation:**
```csharp
private async Task<List<string>> ValidateJobDeletionSafetyAsync(Guid jobId, Guid orgId)
{
    var issues = new List<string>();

    // Check 1: Job exists and is completed
    var job = await _db.Jobs.FirstOrDefaultAsync(j => j.Id == jobId && j.OrgID == orgId);
    if (job == null)
        issues.Add("Job not found");
    else if (job.Status == JobStatus.InProgress)
        issues.Add("Cannot delete records while job is in progress");

    // Check 2: Records haven't been modified since import
    var importedBillingItems = await _db.ImportMaps
        .Where(m => m.JobId == jobId && m.EntityType == "BillingItem")
        .Select(m => m.FilevineId)
        .ToListAsync();

    var modifiedCount = await _billingDb.BillingItems
        .Where(bi => importedBillingItems.Contains(bi.ID)
                  && bi.LastUpdatedDate > job.CompletedAt)
        .CountAsync();

    if (modifiedCount > 0)
        issues.Add($"{modifiedCount} BillingItems have been modified since import");

    // Check 3: No invoices have been sent
    var importedInvoices = await _db.ImportMaps
        .Where(m => m.JobId == jobId && m.EntityType == "Invoice")
        .Select(m => m.FilevineId)
        .ToListAsync();

    var sentInvoiceCount = await _billingDb.Invoices
        .Where(i => importedInvoices.Contains(i.ID) && i.SentDate != null)
        .CountAsync();

    if (sentInvoiceCount > 0)
        issues.Add($"{sentInvoiceCount} Invoices have been sent to clients");

    return issues;
}
```

### Rollback Strategy

If deletion fails partway through:

```csharp
public async Task RollbackPartialDeletionAsync(Guid jobId, Guid orgId)
{
    // Check what's still in ImportMaps vs what should be there
    var expectedMaps = await GetExpectedImportMapsAsync(jobId);
    var actualMaps = await _db.ImportMaps
        .Where(m => m.JobId == jobId && m.OrgID == orgId)
        .ToListAsync();

    var deleted = expectedMaps.Except(actualMaps).ToList();

    if (deleted.Any())
    {
        // Log the partial deletion for investigation
        await LogPartialDeletionAsync(jobId, deleted);

        // Option 1: Attempt to recreate from backup
        // Option 2: Mark job as "PartiallyDeleted" for manual cleanup
        // Option 3: Continue deletion of remaining records
    }
}
```

## Error Handling & Validation

**Validation Report CSV:**
- Includes all rows with success/error status
- Error messages reference JSON Schema violations or business rule failures
- Users can fix errors and create a new job with only failed rows

**Execution Report CSV:**
- Per-row outcomes: success with Filevine IDs or errors
- Partial success supported: valid rows execute, invalid rows skipped
- Domain importers responsible for data integrity

## Performance Targets

| Metric                          | Target                                |
|---------------------------------|---------------------------------------|
| Validation throughput           | 58-100 rows/sec, 210k-360k/hour      |
| Execution throughput (simple)   | 500-1000 rows/sec, 1.8M-3.6M/hour    |
| Execution throughput (complex)  | 100-500 rows/sec, 360k-1.8M/hour     |
| SqlBulkCopy batch size          | 10,000-50,000 rows                    |
| Max file size                   | 5 GB                                  |
| Max workers                     | 8 concurrent (per cell)               |
| Database connection pool        | 50-100 connections per worker         |
| Transaction timeout             | 300 seconds (5 min) per batch         |
| Uptime                          | 99.95% (under definition)             |

**Notes:**
- Simple operations: Rate schedules, billing codes, simple billing items
- Complex operations: Invoice generation with line items, payment applications with balance updates
- SqlBulkCopy is 50-100x faster than row-by-row API calls
- Performance depends on database server capacity, indexes, and constraint checking

## Monitoring & Alerting

### New Relic Dashboards (or Application Insights)

**BulkData Jobs Dashboard:**
- Average/total rows processed
- Time to completion per job
- Cancellation counts
- Success rate (completed vs failed)

**Validation/Execution Dashboard:**
- Row outcomes (success vs failed counts)
- SIGTERM counts
- Rows processed per second
- Attempt counts (retries)
- Error codes and error message frequency

**Database Performance Dashboard:**
- SqlBulkCopy batch duration (P50, P95, P99)
- Database connection pool utilization
- Connection pool wait time
- Transaction duration
- Deadlock count
- Lock wait time
- Database CPU/Memory/IO utilization
- Rows inserted per second

### Slack Alerts

**Job Health:**
- Jobs running >23 hours (visibility timeout risk)
- Job failure rate >10% in last hour
- No workers running while messages queued (checked hourly)

**Database Health:**
- Connection pool exhaustion (>90% utilization)
- Deadlocks detected
- Query timeout errors >5 in 5 minutes
- Database CPU >80% for >15 minutes
- Transaction log full (>90%)

**Worker Health:**
- Worker crash (exit code != 0)
- On-call alerts for CPU/RAM utilization >90%
- Memory leak detection (steady increase over 1 hour)

### Alerting Criteria
```
# Workers down alert triggers when:
# of Jobs Queued > 0
# of Jobs Running == 0
Latest UpdatedAt timestamp >= 5 minutes old

# Database performance alert triggers when:
SqlBulkCopy batch duration P95 > 60 seconds
Deadlock count > 3 in 10 minutes
Connection pool wait time P95 > 5 seconds
```

## Database Schema Changes & Maintenance

**Database teams must communicate schema changes to billing import team.**

When billing database schema changes:
1. **Review database migrations:**
   - New columns: Add to CSV template and JSON Schema
   - Renamed columns: Update column mappings in SqlBulkCopy
   - Removed columns: Mark as optional in schema or remove from CSV template
   - New constraints: Update validation logic to check before insert
   - New indexes: May improve or degrade bulk insert performance

2. **Update import worker code:**
   - Modify `SqlBulkCopyColumnMappings` to match new schema
   - Update entity models and DTOs
   - Adjust validation rules for new constraints
   - Test with sample data

3. **Coordinate with partners:**
   - Provide new CSV templates
   - Document breaking changes
   - Offer migration guides for old → new format

4. **Load testing:**
   - Validate bulk insert performance after schema changes
   - Check for new deadlocks or locking issues
   - Verify constraint checking doesn't significantly slow inserts

**Monitoring Schema Changes:**
- Subscribe to database schema change notifications
- Review Entity Framework migration files in billing API repo
- Set up automated alerts for breaking schema changes
- Add billing import team as code owners on database migration files

## Common Development Patterns

### Adding a New Billing Type Operation

1. **Create JSON Schema:**
   ```json
   {
     "$schema": "https://json-schema.org/draft/2020-12/schema",
     "type": "object",
     "properties": {
       "externalId": { "type": "string", "maxLength": 256 },
       "projectId": { "type": "integer", "minimum": 1 },
       "amount": { "type": "number", "minimum": 0 }
     },
     "required": ["projectId", "amount"]
   }
   ```

2. **Create Entity Model:**
   ```csharp
   public class BillingItemImportRow
   {
       public string? ExternalId { get; set; }
       public int ProjectId { get; set; }
       public decimal Amount { get; set; }
       // Map to database columns
   }
   ```

3. **Implement SqlBulkCopy Handler:**
   ```csharp
   public async Task ImportBillingItemsAsync(
       List<BillingItemImportRow> rows,
       Guid tenantId,
       CancellationToken cancellationToken)
   {
       var dataTable = CreateDataTable(rows, tenantId);

       using var connection = new SqlConnection(_connectionString);
       await connection.OpenAsync(cancellationToken);

       using var transaction = connection.BeginTransaction();
       using var bulkCopy = new SqlBulkCopy(connection, transaction)
       {
           DestinationTableName = "BillingItems",
           BatchSize = 10000,
           BulkCopyTimeout = 300
       };

       // Map CSV columns to database columns
       bulkCopy.ColumnMappings.Add("ExternalId", "ExternalId");
       bulkCopy.ColumnMappings.Add("ProjectId", "ProjectId");
       bulkCopy.ColumnMappings.Add("Amount", "Amount");
       bulkCopy.ColumnMappings.Add("TenantId", "TenantId");

       await bulkCopy.WriteToServerAsync(dataTable, cancellationToken);
       await transaction.CommitAsync(cancellationToken);
   }
   ```

4. **Load test:** Validate throughput with large datasets (100k+ rows).

5. **Register in worker:** Add handler to execution worker's type operation dispatcher.

### Handling Database Errors

Workers should retry transient errors and fail fast on permanent errors:
```csharp
public async Task<bool> TryExecuteWithRetryAsync(
    Func<Task> operation,
    int maxAttempts = 3)
{
    for (int attempt = 1; attempt <= maxAttempts; attempt++)
    {
        try
        {
            await operation();
            return true;
        }
        catch (SqlException ex) when (IsTransient(ex))
        {
            if (attempt == maxAttempts) throw;

            var delay = TimeSpan.FromSeconds(Math.Pow(2, attempt));
            await Task.Delay(delay);
        }
        catch (SqlException ex) when (IsConstraintViolation(ex))
        {
            // Don't retry constraint violations - fail immediately
            _logger.LogError(ex, "Constraint violation on attempt {Attempt}", attempt);
            throw;
        }
    }
    return false;
}

private bool IsTransient(SqlException ex) =>
    ex.Number is -2 or 1205 or 20; // Timeout, Deadlock, Connection broken

private bool IsConstraintViolation(SqlException ex) =>
    ex.Number is 547 or 2627 or 2601; // FK, PK, Unique violations
```

### Extending Validation Logic

Validation workers validate against JSON Schema. For additional business rules:
- Add custom validation in `JobValidationWorker` after schema validation
- Check for cross-row constraints (e.g., duplicate external IDs)
- Write detailed error messages to `JobProcessRow.ErrorMessage`

### Cancellation Handling

Workers periodically check `JobProcess.Status` for `Cancelling`:
```csharp
if (jobProcess.Status == ProcessStatus.Cancelling) {
    // Mark current batch as failed, stop processing
    await MarkJobCancelledAsync(jobProcessId);
    break;
}
```

### SqlBulkCopy Best Practices

**Creating DataTable for Bulk Insert:**
```csharp
private DataTable CreateDataTable(List<BillingItemImportRow> rows, Guid tenantId)
{
    var table = new DataTable();
    table.Columns.Add("Id", typeof(Guid));
    table.Columns.Add("TenantId", typeof(Guid));
    table.Columns.Add("ProjectId", typeof(int));
    table.Columns.Add("Amount", typeof(decimal));
    table.Columns.Add("CreatedAt", typeof(DateTimeOffset));

    foreach (var row in rows)
    {
        table.Rows.Add(
            Guid.NewGuid(),
            tenantId,
            row.ProjectId,
            row.Amount,
            DateTimeOffset.UtcNow
        );
    }

    return table;
}
```

**Optimal SqlBulkCopy Configuration:**
```csharp
var options = SqlBulkCopyOptions.TableLock        // Exclusive table lock for speed
            | SqlBulkCopyOptions.CheckConstraints  // Validate FK constraints
            | SqlBulkCopyOptions.KeepIdentity;     // If inserting identity values

using var bulkCopy = new SqlBulkCopy(connection, options, transaction)
{
    DestinationTableName = "BillingItems",
    BatchSize = 10000,                   // Commit every 10k rows
    BulkCopyTimeout = 300,               // 5 minute timeout
    EnableStreaming = true,              // Stream large datasets
    NotifyAfter = 1000                   // Progress notification every 1k rows
};

bulkCopy.SqlRowsCopied += (sender, e) =>
{
    _logger.LogInformation("Copied {RowsCopied} rows", e.RowsCopied);
    // Update JobProcessRow progress
};
```

**Handling Identity Columns:**
```csharp
// Option 1: Let database generate IDs (recommended)
// Don't map the Id column, let SQL Server generate it

// Option 2: Generate IDs in code (if you need to capture them)
var options = SqlBulkCopyOptions.KeepIdentity;
// Must include Id in column mappings
bulkCopy.ColumnMappings.Add("Id", "Id");
```

**Memory-Efficient Pattern for Large Files:**
```csharp
public async Task ImportLargeFileAsync(string csvPath, Guid tenantId)
{
    const int batchSize = 10000;
    var batch = new List<BillingItemImportRow>(batchSize);

    await foreach (var row in ReadCsvStreamAsync(csvPath))
    {
        batch.Add(row);

        if (batch.Count >= batchSize)
        {
            await BulkInsertBatchAsync(batch, tenantId);
            batch.Clear(); // Release memory
        }
    }

    // Insert remaining rows
    if (batch.Any())
    {
        await BulkInsertBatchAsync(batch, tenantId);
    }
}
```

### Implementing a Deletion Worker

For handling job-scoped deletions, create a dedicated deletion worker that processes deletion requests.

**1. Create Deletion Request Model:**
```csharp
public class DeletionRequest
{
    public Guid Id { get; set; }
    public Guid JobId { get; set; }
    public Guid OrgId { get; set; }
    public int RequestedByUserId { get; set; }
    public DeletionRequestStatus Status { get; set; }
    public DateTime RequestedAt { get; set; }
    public DateTime? CompletedAt { get; set; }
    public string? ErrorMessage { get; set; }
    public string? DeletionManifest { get; set; } // JSON: entity types and counts
}

public enum DeletionRequestStatus
{
    Pending,
    InProgress,
    Completed,
    Failed,
    PartiallyCompleted
}
```

**2. Create Deletion Worker Service:**
```csharp
public class JobDeletionWorker : BackgroundService
{
    private readonly ILogger<JobDeletionWorker> _logger;
    private readonly IServiceProvider _serviceProvider;
    private readonly IConfiguration _configuration;

    public JobDeletionWorker(
        ILogger<JobDeletionWorker> logger,
        IServiceProvider serviceProvider,
        IConfiguration configuration)
    {
        _logger = logger;
        _serviceProvider = serviceProvider;
        _configuration = configuration;
    }

    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        _logger.LogInformation("Job Deletion Worker starting");

        while (!stoppingToken.IsCancellationRequested)
        {
            try
            {
                await ProcessDeletionRequestsAsync(stoppingToken);
                await Task.Delay(TimeSpan.FromSeconds(5), stoppingToken);
            }
            catch (Exception ex)
            {
                _logger.LogError(ex, "Error in Job Deletion Worker");
                await Task.Delay(TimeSpan.FromSeconds(30), stoppingToken);
            }
        }
    }

    private async Task ProcessDeletionRequestsAsync(CancellationToken cancellationToken)
    {
        using var scope = _serviceProvider.CreateScope();
        var dbContext = scope.ServiceProvider.GetRequiredService<BulkDataDbContext>();
        var deletionService = scope.ServiceProvider.GetRequiredService<IJobDeletionService>();

        // Get pending deletion request
        var request = await dbContext.DeletionRequests
            .Where(r => r.Status == DeletionRequestStatus.Pending)
            .OrderBy(r => r.RequestedAt)
            .FirstOrDefaultAsync(cancellationToken);

        if (request == null) return;

        // Mark as in progress
        request.Status = DeletionRequestStatus.InProgress;
        await dbContext.SaveChangesAsync(cancellationToken);

        try
        {
            _logger.LogInformation(
                "Processing deletion request {RequestId} for JobId {JobId}",
                request.Id, request.JobId);

            // Execute deletion
            var result = await deletionService.DeleteJobRecordsAsync(
                request.JobId,
                request.OrgId,
                cancellationToken);

            // Update request status
            request.Status = DeletionRequestStatus.Completed;
            request.CompletedAt = DateTime.UtcNow;
            request.DeletionManifest = JsonSerializer.Serialize(result);

            _logger.LogInformation(
                "Completed deletion request {RequestId}. Deleted {TotalRecords} records",
                request.Id, result.TotalRecordsDeleted);
        }
        catch (Exception ex)
        {
            _logger.LogError(ex,
                "Failed to process deletion request {RequestId} for JobId {JobId}",
                request.Id, request.JobId);

            request.Status = DeletionRequestStatus.Failed;
            request.ErrorMessage = ex.Message;
            request.CompletedAt = DateTime.UtcNow;
        }

        await dbContext.SaveChangesAsync(cancellationToken);
    }
}
```

**3. Create Deletion Service Interface:**
```csharp
public interface IJobDeletionService
{
    Task<DeletionResult> DeleteJobRecordsAsync(
        Guid jobId,
        Guid orgId,
        CancellationToken cancellationToken = default);

    Task<DeletionPreview> PreviewJobDeletionAsync(
        Guid jobId,
        Guid orgId);

    Task<DeletionResult> DeleteByExternalIdsAsync(
        string entityType,
        List<string> externalIds,
        Guid orgId,
        CancellationToken cancellationToken = default);
}

public class DeletionResult
{
    public Guid JobId { get; set; }
    public Guid OrgId { get; set; }
    public DateTime DeletedAt { get; set; }
    public Dictionary<string, int> RecordCounts { get; set; } = new();
    public int TotalRecordsDeleted => RecordCounts.Values.Sum();
    public List<string> Warnings { get; set; } = new();
}
```

**4. Implement Deletion Service:**
```csharp
public class JobDeletionService : IJobDeletionService
{
    private readonly BulkDataDbContext _db;
    private readonly FVBillingDbContext _billingDb;
    private readonly ILogger<JobDeletionService> _logger;

    public JobDeletionService(
        BulkDataDbContext db,
        FVBillingDbContext billingDb,
        ILogger<JobDeletionService> logger)
    {
        _db = db;
        _billingDb = billingDb;
        _logger = logger;
    }

    public async Task<DeletionResult> DeleteJobRecordsAsync(
        Guid jobId,
        Guid orgId,
        CancellationToken cancellationToken = default)
    {
        var result = new DeletionResult
        {
            JobId = jobId,
            OrgId = orgId,
            DeletedAt = DateTime.UtcNow
        };

        using var transaction = await _billingDb.Database.BeginTransactionAsync(cancellationToken);

        try
        {
            // Step 1: Pre-deletion validation
            var safetyIssues = await ValidateJobDeletionSafetyAsync(jobId, orgId);
            if (safetyIssues.Any())
            {
                result.Warnings.AddRange(safetyIssues);
                _logger.LogWarning(
                    "Safety warnings for JobId {JobId}: {Warnings}",
                    jobId, string.Join("; ", safetyIssues));
            }

            // Step 2: Get all entity types imported in this job
            var importedEntities = await _db.ImportMaps
                .Where(m => m.JobId == jobId && m.OrgID == orgId)
                .GroupBy(m => m.EntityType)
                .Select(g => new
                {
                    EntityType = g.Key,
                    Ids = g.Select(x => x.FilevineId).ToList()
                })
                .ToListAsync(cancellationToken);

            _logger.LogInformation(
                "JobId {JobId}: Found {EntityTypeCount} entity types to delete",
                jobId, importedEntities.Count);

            // Step 3: Delete in reverse dependency order
            foreach (var entityType in GetDeletionOrder())
            {
                var entityGroup = importedEntities.FirstOrDefault(e => e.EntityType == entityType);
                if (entityGroup == null) continue;

                _logger.LogInformation(
                    "Deleting {Count} {EntityType} records for JobId {JobId}",
                    entityGroup.Ids.Count, entityType, jobId);

                await DeleteEntitiesByTypeAsync(
                    entityType,
                    entityGroup.Ids,
                    orgId,
                    cancellationToken);

                result.RecordCounts[entityType] = entityGroup.Ids.Count;
            }

            // Step 4: Clean up import maps for this job
            var mapsDeleted = await _db.ImportMaps
                .Where(m => m.JobId == jobId && m.OrgID == orgId)
                .ExecuteDeleteAsync(cancellationToken);

            _logger.LogInformation(
                "JobId {JobId}: Deleted {MapsDeleted} import map entries",
                jobId, mapsDeleted);

            // Step 5: Create audit record
            await CreateDeletionHistoryAsync(jobId, orgId, result, cancellationToken);

            await transaction.CommitAsync(cancellationToken);

            _logger.LogInformation(
                "JobId {JobId}: Successfully deleted {TotalRecords} records",
                jobId, result.TotalRecordsDeleted);

            return result;
        }
        catch (Exception ex)
        {
            await transaction.RollbackAsync(cancellationToken);
            _logger.LogError(ex, "Failed to delete records for JobId {JobId}", jobId);
            throw;
        }
    }

    private async Task DeleteEntitiesByTypeAsync(
        string entityType,
        List<long> ids,
        Guid orgId,
        CancellationToken cancellationToken)
    {
        switch (entityType)
        {
            case "BillingItem":
                // BillingItem uses Guid ID
                await _billingDb.Database.ExecuteSqlRawAsync(
                    "DELETE FROM BillingItem WHERE OrgID = {0} AND ID IN (SELECT ID FROM BillingItem WHERE OrgID = {0} LIMIT {1})",
                    orgId, ids.Count);
                break;

            case "Invoice":
                await _billingDb.Invoices
                    .Where(i => i.OrgID == (int)orgId && ids.Contains(i.ID))
                    .ExecuteDeleteAsync(cancellationToken);
                break;

            case "Transaction":
                await _billingDb.Transactions
                    .Where(t => ids.Contains(t.ID))
                    .ExecuteDeleteAsync(cancellationToken);
                break;

            case "TransactionApplication":
                await _billingDb.TransactionApplications
                    .Where(ta => ids.Contains(ta.ID))
                    .ExecuteDeleteAsync(cancellationToken);
                break;

            case "ProjectFund":
                // ProjectFund uses Guid ID
                await _billingDb.Database.ExecuteSqlRawAsync(
                    "DELETE FROM ProjectFund WHERE OrgID = {0}",
                    orgId);
                break;

            // Add other entity types...
        }
    }

    private string[] GetDeletionOrder()
    {
        return new[]
        {
            "TransactionApplication",
            "ProjectFund",
            "Transaction",
            "BillingItem",
            "Invoice",
            "RateScheduleUser",
            "RateScheduleExpense",
            "RateScheduleFlatFee",
            "BillingCode",
            "RateSchedule",
            "BillingCodeSet"
        };
    }

    private async Task<List<string>> ValidateJobDeletionSafetyAsync(Guid jobId, Guid orgId)
    {
        var issues = new List<string>();

        // Check if job exists and is completed
        var job = await _db.Jobs.FirstOrDefaultAsync(j => j.Id == jobId && j.OrgID == (int)orgId);
        if (job == null)
            issues.Add("Job not found");
        else if (job.Status == JobStatus.InProgress)
            issues.Add("Cannot delete records while job is in progress");

        // Check if any invoices have been sent
        var importedInvoices = await _db.ImportMaps
            .Where(m => m.JobId == jobId && m.EntityType == "Invoice")
            .Select(m => m.FilevineId)
            .ToListAsync();

        if (importedInvoices.Any())
        {
            var sentCount = await _billingDb.Invoices
                .Where(i => importedInvoices.Contains(i.ID) && i.SentDate != null)
                .CountAsync();

            if (sentCount > 0)
                issues.Add($"{sentCount} invoices have been sent to clients");
        }

        return issues;
    }

    private async Task CreateDeletionHistoryAsync(
        Guid jobId,
        Guid orgId,
        DeletionResult result,
        CancellationToken cancellationToken)
    {
        var history = new JobDeletionHistory
        {
            JobId = jobId,
            OrgID = (int)orgId,
            DeletedAt = result.DeletedAt,
            RecordCounts = JsonSerializer.Serialize(result.RecordCounts),
            EntityTypesDeleted = JsonSerializer.Serialize(result.RecordCounts.Keys)
        };

        _db.JobDeletionHistory.Add(history);
        await _db.SaveChangesAsync(cancellationToken);
    }

    public async Task<DeletionPreview> PreviewJobDeletionAsync(Guid jobId, Guid orgId)
    {
        // Implementation from earlier deletion patterns section
        // ... (preview logic)
    }
}
```

**5. Register Services in DI Container:**
```csharp
// In Program.cs or Startup.cs
services.AddScoped<IJobDeletionService, JobDeletionService>();
services.AddHostedService<JobDeletionWorker>();
```

**6. Create API Endpoint:**
```csharp
[ApiController]
[Route("v1/jobs/{jobId}/records")]
public class JobRecordDeletionController : ControllerBase
{
    private readonly IJobDeletionService _deletionService;
    private readonly BulkDataDbContext _db;

    [HttpDelete]
    [Authorize]
    public async Task<IActionResult> DeleteJobRecords(
        Guid jobId,
        [FromQuery] Guid orgId,
        CancellationToken cancellationToken)
    {
        // Create deletion request
        var request = new DeletionRequest
        {
            Id = Guid.NewGuid(),
            JobId = jobId,
            OrgId = orgId,
            RequestedByUserId = GetCurrentUserId(),
            Status = DeletionRequestStatus.Pending,
            RequestedAt = DateTime.UtcNow
        };

        _db.DeletionRequests.Add(request);
        await _db.SaveChangesAsync(cancellationToken);

        return Accepted(new
        {
            deletionRequestId = request.Id,
            message = "Deletion request queued for processing"
        });
    }

    [HttpGet("preview-delete")]
    [Authorize]
    public async Task<IActionResult> PreviewDeletion(
        Guid jobId,
        [FromQuery] Guid orgId)
    {
        var preview = await _deletionService.PreviewJobDeletionAsync(jobId, orgId);
        return Ok(preview);
    }

    [HttpGet("deletion-status/{requestId}")]
    [Authorize]
    public async Task<IActionResult> GetDeletionStatus(Guid requestId)
    {
        var request = await _db.DeletionRequests
            .FirstOrDefaultAsync(r => r.Id == requestId);

        if (request == null)
            return NotFound();

        return Ok(request);
    }
}
```

## Testing Strategy

**Unit Tests:**
- JSON Schema validation logic
- CSV parsing and data transformation
- Business rule validation (duplicate checks, amount calculations)
- Error handling and retry logic
- Column mapping configuration

**Integration Tests:**
- SqlBulkCopy operations against test database
- Transaction rollback scenarios
- Constraint violation handling
- Foreign key reference validation
- Database connection pooling
- EventBridge event publishing/consuming (if not simulated)
- SQS message handling (if not simulated)

**Database Tests:**
- Create test database with billing schema
- Seed with reference data (projects, users, billing codes)
- Test each type operation end-to-end:
  ```csharp
  [Fact]
  public async Task ImportBillingItems_Success()
  {
      // Arrange
      var rows = CreateTestBillingItems(count: 1000);

      // Act
      await _importer.ImportBillingItemsAsync(rows, _testTenantId);

      // Assert
      var inserted = await _db.BillingItems
          .Where(x => x.TenantId == _testTenantId)
          .CountAsync();
      Assert.Equal(1000, inserted);
  }
  ```

**Deletion Operation Tests:**

Test deletion functionality to ensure data integrity and proper dependency handling.

```csharp
[Fact]
public async Task DeleteJobRecords_WithDependencies_DeletesInCorrectOrder()
{
    // Arrange: Import a complete dataset
    var jobId = Guid.NewGuid();
    var orgId = Guid.NewGuid();

    // Import invoices, billing items, transactions, and applications
    await ImportTestDataAsync(jobId, orgId);

    // Act: Delete all records for this job
    var result = await _deletionService.DeleteJobRecordsAsync(jobId, orgId);

    // Assert: Verify all records deleted
    Assert.Equal(4, result.RecordCounts.Count); // 4 entity types
    Assert.True(result.RecordCounts["BillingItem"] > 0);
    Assert.True(result.RecordCounts["Invoice"] > 0);

    // Verify no orphaned records remain
    var remainingBillingItems = await _billingDb.BillingItems
        .Where(bi => bi.OrgID == (int)orgId)
        .CountAsync();
    Assert.Equal(0, remainingBillingItems);

    // Verify import maps cleaned up
    var remainingMaps = await _db.ImportMaps
        .Where(m => m.JobId == jobId)
        .CountAsync();
    Assert.Equal(0, remainingMaps);
}

[Fact]
public async Task DeleteJobRecords_WithSentInvoices_ReturnsWarnings()
{
    // Arrange: Create job with sent invoices
    var jobId = Guid.NewGuid();
    var orgId = Guid.NewGuid();

    await ImportInvoicesAsync(jobId, orgId);
    await MarkInvoicesAsSentAsync(jobId);

    // Act: Preview deletion
    var preview = await _deletionService.PreviewJobDeletionAsync(jobId, orgId);

    // Assert: Should have warnings about sent invoices
    Assert.Contains(preview.Warnings, w => w.Contains("have been sent"));
}

[Fact]
public async Task DeleteByExternalIds_ValidatesNoDependents()
{
    // Arrange: Create invoice with billing items
    var invoiceExternalId = "@test-invoice-001";
    await CreateInvoiceWithItemsAsync(invoiceExternalId);

    // Act & Assert: Should throw because billing items reference the invoice
    await Assert.ThrowsAsync<InvalidOperationException>(async () =>
        await _deletionService.DeleteByExternalIdsAsync(
            "Invoice",
            new List<string> { invoiceExternalId },
            _testOrgId));
}

[Fact]
public async Task DeleteJobRecords_WithPartialFailure_RollsBack()
{
    // Arrange: Create job with data
    var jobId = Guid.NewGuid();
    await ImportTestDataAsync(jobId, _testOrgId);

    // Simulate constraint violation by adding external dependency
    var invoice = await GetFirstImportedInvoiceAsync(jobId);
    await CreateExternalDependencyAsync(invoice.ID);

    // Act & Assert: Deletion should fail and rollback
    await Assert.ThrowsAsync<DbUpdateException>(async () =>
        await _deletionService.DeleteJobRecordsAsync(jobId, _testOrgId));

    // Verify rollback: all records should still exist
    var billingItemCount = await _billingDb.BillingItems
        .Where(bi => bi.OrgID == (int)_testOrgId)
        .CountAsync();
    Assert.True(billingItemCount > 0);
}

[Fact]
public async Task DeletionWorker_ProcessesPendingRequests()
{
    // Arrange: Create deletion request
    var request = new DeletionRequest
    {
        Id = Guid.NewGuid(),
        JobId = _testJobId,
        OrgId = _testOrgId,
        Status = DeletionRequestStatus.Pending,
        RequestedAt = DateTime.UtcNow
    };
    _db.DeletionRequests.Add(request);
    await _db.SaveChangesAsync();

    // Act: Run worker iteration
    await _deletionWorker.ProcessDeletionRequestsAsync(CancellationToken.None);

    // Assert: Request should be completed
    var updatedRequest = await _db.DeletionRequests
        .FirstAsync(r => r.Id == request.Id);
    Assert.Equal(DeletionRequestStatus.Completed, updatedRequest.Status);
    Assert.NotNull(updatedRequest.CompletedAt);
    Assert.NotNull(updatedRequest.DeletionManifest);
}

[Fact]
public async Task DeleteJobRecords_CreatesAuditTrail()
{
    // Arrange
    var jobId = Guid.NewGuid();
    await ImportTestDataAsync(jobId, _testOrgId);

    // Act
    await _deletionService.DeleteJobRecordsAsync(jobId, _testOrgId);

    // Assert: Audit record created
    var history = await _db.JobDeletionHistory
        .FirstOrDefaultAsync(h => h.JobId == jobId);
    Assert.NotNull(history);
    Assert.Equal((int)_testOrgId, history.OrgID);
    Assert.NotNull(history.RecordCounts);
    Assert.NotNull(history.EntityTypesDeleted);
}

[Fact]
public async Task DeletionPreview_ShowsCorrectCounts()
{
    // Arrange: Import known quantities
    var jobId = Guid.NewGuid();
    await ImportBillingItemsAsync(jobId, count: 50);
    await ImportInvoicesAsync(jobId, count: 5);

    // Act
    var preview = await _deletionService.PreviewJobDeletionAsync(jobId, _testOrgId);

    // Assert
    var billingItems = preview.EntitiesToDelete.First(e => e.EntityType == "BillingItem");
    Assert.Equal(50, billingItems.Count);

    var invoices = preview.EntitiesToDelete.First(e => e.EntityType == "Invoice");
    Assert.Equal(5, invoices.Count);

    Assert.Equal(55, preview.TotalRecordCount);
}

[Fact]
public async Task DeleteJobRecords_WithMixedIdTypes_HandlesGuidsAndInts()
{
    // Arrange: Import entities with different ID types
    var jobId = Guid.NewGuid();
    await ImportBillingItemsAsync(jobId); // Guid IDs
    await ImportInvoicesAsync(jobId);     // Int IDs
    await ImportProjectFundsAsync(jobId); // Guid IDs

    // Act: Should handle both ID types correctly
    var result = await _deletionService.DeleteJobRecordsAsync(jobId, _testOrgId);

    // Assert: All deleted
    Assert.True(result.RecordCounts.ContainsKey("BillingItem"));
    Assert.True(result.RecordCounts.ContainsKey("Invoice"));
    Assert.True(result.RecordCounts.ContainsKey("ProjectFund"));
}
```

**Performance Tests for Deletion:**

```csharp
[Fact]
public async Task DeleteJobRecords_LargeDataset_CompletesInReasonableTime()
{
    // Arrange: Import large dataset
    var jobId = Guid.NewGuid();
    await ImportBillingItemsAsync(jobId, count: 50_000);
    await ImportInvoicesAsync(jobId, count: 1_000);

    var stopwatch = Stopwatch.StartNew();

    // Act
    await _deletionService.DeleteJobRecordsAsync(jobId, _testOrgId);

    stopwatch.Stop();

    // Assert: Should complete within reasonable time (e.g., 30 seconds)
    Assert.True(stopwatch.Elapsed.TotalSeconds < 30,
        $"Deletion took {stopwatch.Elapsed.TotalSeconds:F2} seconds");
}

[Fact]
public async Task DeleteJobRecords_DoesNotCauseDeadlocks()
{
    // Arrange: Create multiple concurrent deletion requests
    var jobIds = Enumerable.Range(0, 5).Select(_ => Guid.NewGuid()).ToList();
    foreach (var jobId in jobIds)
    {
        await ImportTestDataAsync(jobId, _testOrgId);
    }

    // Act: Delete concurrently
    var tasks = jobIds.Select(jobId =>
        _deletionService.DeleteJobRecordsAsync(jobId, _testOrgId));

    // Assert: All should complete without deadlocks
    await Task.WhenAll(tasks);

    // Verify all deleted
    foreach (var jobId in jobIds)
    {
        var remaining = await _db.ImportMaps
            .Where(m => m.JobId == jobId)
            .CountAsync();
        Assert.Equal(0, remaining);
    }
}
```

**Load Tests:**
- Simulate large datasets (100k-1M rows)
- Measure throughput (rows/sec)
- Monitor database server metrics (CPU, IO, locks)
- Test concurrent job execution (multiple tenants)
- Validate memory usage doesn't grow unbounded

**Performance Benchmarks:**
- Establish baseline: X rows/sec for each type operation
- Compare batch sizes: 10k vs 25k vs 50k rows
- Test with/without indexes enabled
- Measure impact of constraint checking

**Simulation Testing (for external components):**
- Mock EventBridge: In-memory event queue
- Mock SQS: Local queue implementation (e.g., LocalStack)
- Mock S3: File system storage
- Mock BulkData API: Simple REST endpoints returning test data

**Beta Testing:**
- Test with real production data (anonymized)
- Closed beta with select partners
- Monitor for edge cases not covered in unit tests

## Deployment & CI/CD

- **CI/CD Pipeline:** Required for BulkData API, DataFlow Service, and Workers.
- **Deployment Space:** AWS Common Services (EKS with KEDA).
- **Infrastructure as Code:** Terraform/CloudFormation for SQS, EventBridge rules, S3 buckets, RDS.
- **CJIS/High-Security:** Supported.

## Troubleshooting

### Job Stuck in "ValidationQueued"
- Check KEDA scaler status: `kubectl get scaledobject -n common-services` (if deployed)
- Verify SQS messages: Check queue depth in AWS Console (or simulated queue)
- Review worker logs for errors
- Check if validation worker is running: `ps aux | grep ValidationWorker`

### High Error Rates During Execution
- **Check database connectivity:**
  ```bash
  sqlcmd -S <server> -d <database> -U <user> -P <password> -Q "SELECT 1"
  ```
- **Review `JobProcessRow` error messages for patterns:**
  - Constraint violations: Check foreign key references exist
  - Duplicate key errors: Check for duplicate ExternalIds
  - Timeout errors: Reduce batch size or increase timeout
- **Check database locks:**
  ```sql
  SELECT * FROM sys.dm_tran_locks WHERE resource_database_id = DB_ID()
  ```

### SqlBulkCopy Performance Issues
- **Slow inserts:**
  - Check if indexes are being rebuilt during insert (disable non-clustered indexes temporarily)
  - Verify `TABLOCK` hint is being used
  - Check if triggers are firing (`FireTriggers` option disabled)
  - Monitor database server CPU/IO utilization
- **Large batch causing timeouts:**
  - Reduce `BatchSize` from 50,000 to 10,000
  - Increase `BulkCopyTimeout` from 300 to 600 seconds
- **Deadlocks:**
  ```sql
  -- Query deadlock graphs
  SELECT * FROM sys.dm_exec_query_stats
  WHERE last_execution_time > DATEADD(hour, -1, GETDATE())
  ORDER BY last_execution_time DESC
  ```

### Connection Pool Exhaustion
- **Symptoms:** "Timeout expired. The timeout period elapsed prior to obtaining a connection from the pool"
- **Check pool stats:**
  ```csharp
  SqlConnection.ClearAllPools(); // Emergency reset
  ```
- **Solutions:**
  - Increase max pool size in connection string
  - Ensure connections are properly disposed (use `using` statements)
  - Check for connection leaks in worker code

### Stale Jobs (>11 hours)
- Investigate visibility timeout issues (max 12 hours SQS limit)
- Check if heartbeat mechanism is working (30-second extensions)
- Review worker logs for SIGTERM or unexpected shutdowns
- Check database query performance (long-running transactions block progress)

### Workers Not Scaling
- Verify KEDA configuration and SQS queue depth (if deployed)
- Check EKS node capacity (max 8 concurrent workers)
- Review resource limits (CPU/RAM)
- For local testing: Manually start additional worker instances

### Data Integrity Issues
- **Missing foreign key references:**
  ```sql
  -- Find orphaned records
  SELECT bi.* FROM BillingItems bi
  LEFT JOIN Projects p ON bi.ProjectId = p.Id
  WHERE p.Id IS NULL
  ```
- **Incorrect calculations:**
  - Verify Amount = Quantity × Rate
  - Check invoice totals match sum of line items
  - Validate payment applications don't exceed payment amount

## Related Documentation

- DD 192 - Batch Import API (original design)
- DD272 - Pyvine Decommission Design Document (this project)
- JSON Schema Specification (2020-12)
- v2 API Documentation (Stoplight.io)
- BulkData UI Figma Designs
- Architecture Diagrams (LucidChart)

## Future Enhancements

**Performance & Scalability:**
- Parallel bulk inserts across multiple tables (dependency graph execution)
- Table partitioning for very large billing datasets
- Horizontal scaling: Distribute batches across multiple execution workers
- Memory-optimized tables for staging data
- Columnstore indexes for analytics queries on imported data

**Features:**
- JSON Schema versioning for backward compatibility
- Incremental imports: Update existing records instead of full reimport
- Delta imports: Only import changed records since last import
- Data validation against live database (check if project/user IDs exist)
- Import maps: Cache external ID → Filevine ID mappings for cross-job references
- Dry-run mode: Validate and preview changes without committing

**Developer Experience:**
- Admin endpoints for self-registration of type operations
- CSV template generator from database schema
- Import job simulator for local testing (no external dependencies)
- Performance profiling dashboard per type operation

**Operations:**
- Scheduling or dynamic throughput based on peak hours (run imports at night)
- Automatic retry of failed batches with exponential backoff
- Job prioritization: Allow urgent imports to jump queue
- Multipart upload for files >5GB
- Incremental progress reporting (update after each batch, not at job end)
