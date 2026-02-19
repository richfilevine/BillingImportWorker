# BillingImportWorker

A high-performance, cloud-native bulk data import system for Filevine billing operations. Part of the BulkData platform that replaces the legacy "Pyvine" desktop tool with scalable, event-driven workers capable of processing millions of billing records per hour.

## Overview

BillingImportWorker is a specialized worker service that handles large-scale imports of billing data into Filevine, including:

- **Rate Schedules** - Hourly rates for timekeepers, expense rates, and flat fee templates
- **Billing Codes** - Standardized billing codes organized into code sets
- **Billing Items** - Time entries, expenses, and flat fees
- **Invoices** - Client invoices with line items and payment tracking
- **Transactions** - Payments, credits, debits, and refunds
- **Transaction Applications** - Payment applications to invoices
- **Project Funds** - Trust and retainer fund transactions

The system uses **SqlBulkCopy** for direct database inserts, achieving throughput of **500-1000+ rows/second** (1.8M-3.6M records/hour for simple operations).

## Architecture

### High-Level Components

```
┌─────────────────┐      ┌──────────────────┐      ┌─────────────────────┐
│  BulkData API   │─────▶│  DataFlow        │─────▶│  Billing Workers    │
│  (External)     │      │  Service         │      │  (This Project)     │
└─────────────────┘      │  (External)      │      └─────────────────────┘
                         └──────────────────┘               │
                                  │                          │
                                  ▼                          ▼
                         ┌──────────────────┐      ┌─────────────────────┐
                         │  EventBridge     │      │  SQL Server         │
                         │  + SQS           │      │  (FV.Billing DB)    │
                         └──────────────────┘      └─────────────────────┘
```

### Worker Types

1. **Job Validation Worker** - Validates CSV data against JSON schemas and business rules (50-100 rows/sec)
2. **Job Execution Worker** - Performs bulk inserts using SqlBulkCopy (500-1000+ rows/sec)

### Key Technologies

- **Backend**: C# (.NET)
- **Database**: SQL Server with SqlBulkCopy for high-performance inserts
- **Infrastructure**: AWS EKS, KEDA auto-scaling, EventBridge, SQS, S3
- **Validation**: JSON Schema (v2020-12)
- **Deployment**: Docker containers with KEDA-based horizontal scaling

## Project Status

**Current Phase**: Design and Schema Development

- JSON schemas defined for all import types
- CSV templates available
- Comprehensive design documentation complete
- Implementation in progress

## Quick Start

### Prerequisites

- .NET 8.0 SDK or later
- SQL Server 2019+ (or Docker container)
- AWS CLI (for S3/SQS simulation via LocalStack)
- Docker (optional, for dependencies)

### Local Development Setup

```bash
# Clone the repository
git clone https://github.com/your-org/BillingImportWorker.git
cd BillingImportWorker

# Set up local SQL Server (Docker)
docker run -e "ACCEPT_EULA=Y" -e "SA_PASSWORD=YourStrong@Passw0rd" \
    -p 1433:1433 --name sql-test -d mcr.microsoft.com/mssql/server:2019-latest

# Build the solution (when available)
dotnet build

# Run tests (when available)
dotnet test

# Run validation worker locally (when available)
dotnet run --project src/ValidationWorker --environment Development

# Run execution worker locally (when available)
dotnet run --project src/ExecutionWorker --environment Development
```

### Simulating External Dependencies

```bash
# Run LocalStack for mock AWS services
docker run -p 4566:4566 localstack/localstack

# Create mock S3 bucket
aws --endpoint-url=http://localhost:4566 s3 mb s3://bulkdata-test

# Upload test CSV
aws --endpoint-url=http://localhost:4566 s3 cp test-data.csv s3://bulkdata-test/jobs/
```

## Import Schemas

The project supports the following import types. See [schemas/SCHEMA_INDEX.md](schemas/SCHEMA_INDEX.md) for complete documentation.

| Import Type | Description | CSV Template |
|------------|-------------|--------------|
| `rate-schedule-import` | Rate schedule header | [templates/rate-schedule-import.csv](templates/rate-schedule-import.csv) |
| `rate-schedule-timekeeper-import` | Timekeeper hourly rates | [templates/rate-schedule-timekeeper-import.csv](templates/rate-schedule-timekeeper-import.csv) |
| `rate-schedule-expense-import` | Expense rate templates | [templates/rate-schedule-expense-import.csv](templates/rate-schedule-expense-import.csv) |
| `rate-schedule-flatfee-import` | Flat fee rate templates | [templates/rate-schedule-flatfee-import.csv](templates/rate-schedule-flatfee-import.csv) |
| `billing-code-import` | Billing codes | [templates/billing-code-import.csv](templates/billing-code-import.csv) |
| `billing-item-import` | Time entries, expenses, flat fees | [templates/billing-item-import.csv](templates/billing-item-import.csv) |
| `invoice-import` | Client invoices | [templates/invoice-import.csv](templates/invoice-import.csv) |
| `transaction-import` | Payments, credits, debits, refunds | [templates/transaction-import.csv](templates/transaction-import.csv) |
| `transaction-application-import` | Payment applications to invoices | [templates/transaction-application-import.csv](templates/transaction-application-import.csv) |
| `project-fund-import` | Trust/retainer fund transactions | [templates/project-fund-import.csv](templates/project-fund-import.csv) |

### External ID Convention

Use `@` prefix to reference external IDs from legacy systems:

```csv
externalId,projectId,amount,invoiceId
@legacy-item-001,@legacy-project-123,100.00,@legacy-invoice-456
@legacy-item-002,67890,50.00,
```

The system maintains an `ImportMaps` table to resolve external IDs to internal Filevine IDs during execution.

## Performance Targets

| Metric | Target |
|--------|--------|
| Validation throughput | 58-100 rows/sec (210k-360k/hour) |
| Execution throughput (simple) | 500-1000 rows/sec (1.8M-3.6M/hour) |
| Execution throughput (complex) | 100-500 rows/sec (360k-1.8M/hour) |
| Max file size | 5 GB |
| SqlBulkCopy batch size | 10,000-50,000 rows |
| Max concurrent workers | 8 per cell |

**Notes:**
- Simple operations: Rate schedules, billing codes, basic billing items
- Complex operations: Invoice generation, payment applications with balance updates

## Testing

```bash
# Run all tests
dotnet test

# Run with coverage
dotnet test /p:CollectCoverage=true /p:CoverletOutputFormat=cobertura

# Run specific test class
dotnet test --filter "FullyQualifiedName~BillingItemImportTests"
```

### Test Database Setup

```bash
# Create test database
docker run -e "ACCEPT_EULA=Y" -e "SA_PASSWORD=YourStrong@Passw0rd" \
    -p 1433:1433 --name sql-test -d mcr.microsoft.com/mssql/server:2019-latest

# Run migrations (when available)
dotnet ef database update --project src/BillingImportWorker.Dal

# Seed test data (when available)
dotnet run --project tools/DatabaseSeeder
```

## Deletion Operations

The system supports hard deletion of imported records with dependency validation.

```bash
# Preview deletion
dotnet run --project tools/DeletionCli -- preview --jobId=<guid> --orgId=<guid>

# Delete job records
dotnet run --project tools/DeletionCli -- delete --jobId=<guid> --orgId=<guid>

# Delete by external IDs
dotnet run --project tools/DeletionCli -- delete-by-ids \
    --entityType=BillingItem \
    --externalIds=@item-001,@item-002 \
    --orgId=<guid>
```

See [CLAUDE.md](CLAUDE.md#record-deletion-patterns) for detailed deletion patterns and safety mechanisms.

## Documentation

- **[CLAUDE.md](CLAUDE.md)** - Comprehensive developer guide with architecture, patterns, and development workflows
- **[schemas/SCHEMA_INDEX.md](schemas/SCHEMA_INDEX.md)** - Quick reference for all import schemas
- **[schemas/README.md](schemas/README.md)** - Detailed schema documentation with field mappings
- **[DD272 - Pyvine Decommission Design Document.pdf](DD272%20-%20Pyvine%20Decommission%20Design%20Document.pdf)** - Original design specification

## Key Features

### High-Performance Bulk Inserts

Uses SqlBulkCopy for direct database inserts, bypassing API overhead:

```csharp
using var bulkCopy = new SqlBulkCopy(connection, transaction)
{
    DestinationTableName = "BillingItems",
    BatchSize = 10000,
    BulkCopyTimeout = 300
};

bulkCopy.ColumnMappings.Add("ExternalId", "ExternalId");
bulkCopy.ColumnMappings.Add("ProjectId", "ProjectId");
bulkCopy.ColumnMappings.Add("Amount", "Amount");

await bulkCopy.WriteToServerAsync(dataTable, cancellationToken);
```

### Event-Driven Architecture

Workers respond to EventBridge events via SQS queues:

- `BulkDataJobValidationRequested` → Validation Worker
- `BulkDataJobExecutionRequested` → Execution Worker
- `BulkDataJobCancellationRequested` → Cancellation Handler

### Fault Tolerance & Retries

- Transient SQL errors automatically retried with exponential backoff
- Per-row error tracking in `JobProcessRow` table
- Graceful shutdown handling (SIGTERM)
- Resumable processing with optimistic concurrency (PostgreSQL `xmin`)

### Horizontal Scaling

KEDA auto-scales workers based on SQS queue depth:

```yaml
triggers:
  - type: aws-sqs-queue
    metadata:
      queueURL: https://sqs.us-east-1.amazonaws.com/123456789/validation-queue
      queueLength: "10"
      awsRegion: "us-east-1"
```

## Monitoring & Observability

### Metrics (New Relic / Application Insights)

- Rows processed per second
- Job completion time
- Error rates by type
- SqlBulkCopy batch duration (P50, P95, P99)
- Database connection pool utilization
- Worker CPU/memory usage

### Alerting

- Jobs stuck >11 hours (visibility timeout risk)
- Database connection pool exhaustion
- Deadlocks detected
- High error rates (>10% in 1 hour)

## Contributing

### Development Workflow

1. Read [CLAUDE.md](CLAUDE.md) for comprehensive development guide
2. Review schema documentation in [schemas/](schemas/)
3. Create feature branch from `main`
4. Write tests first (TDD approach)
5. Implement feature with SqlBulkCopy patterns
6. Run tests and ensure coverage >80%
7. Submit PR with detailed description

### Code Standards

- Use C# 12 features and nullable reference types
- Follow async/await patterns throughout
- Dispose resources properly (`using` statements)
- Log with structured logging (Serilog/Microsoft.Extensions.Logging)
- Handle transient errors with retries, fail fast on permanent errors

### Adding New Import Types

1. Define JSON schema in `schemas/{type}-import.schema.json`
2. Create CSV template in `templates/{type}-import.csv`
3. Implement entity model and SqlBulkCopy handler
4. Add validation logic for business rules
5. Write integration tests with test database
6. Document in schema README

## Deployment

### Docker Build

```bash
# Build validation worker image
docker build -t billing-validation-worker -f src/ValidationWorker/Dockerfile .

# Build execution worker image
docker build -t billing-execution-worker -f src/ExecutionWorker/Dockerfile .
```

### Kubernetes Deployment

Deployed to AWS EKS via CI/CD pipeline with KEDA scaled deployments.

```yaml
apiVersion: keda.sh/v1alpha1
kind: ScaledObject
metadata:
  name: billing-execution-worker
spec:
  scaleTargetRef:
    name: billing-execution-worker
  minReplicaCount: 0
  maxReplicaCount: 8
  triggers:
    - type: aws-sqs-queue
      metadata:
        queueURL: https://sqs.us-east-1.amazonaws.com/.../execution-queue
        queueLength: "10"
```

## License

Copyright (c) 2025 Filevine. All rights reserved.

## Support

For questions, issues, or contributions:

- Create an issue in GitHub Issues
- Contact the BulkData team
- Review design documents and CLAUDE.md for detailed guidance

## Related Projects

- **BulkData API** - Public REST API for job management
- **BulkData UI** - Svelte 5 SPA for job creation and monitoring
- **DataFlow Service** - Orchestrates job state machine and workload partitioning
