# Project Context — Customer Validation Platform

## Overview

A multi-tenant SaaS platform that allows client organizations (our customers) to upload their customer data files (CSV/Excel), run an AI-assisted ETL process to map and standardize that data into our schema, and then validate the data with end customers — either via a self-service web page or through a call center agent (Five9).

---

## Solution Architecture

### Layers

| Layer | Technology | Purpose |
|---|---|---|
| Frontend UI | React JS (no TypeScript) | File upload, agent validation view, customer self-validation page |
| API | C# .NET 10 Web API | All business logic, REST endpoints, orchestration |
| ETL Service | Python | AI-assisted field mapping, standardization, data loading |
| Database | SQL Server | Operational data store |
| Data Warehouse | Azure Synapse or SQL Server separate DB | Analytics, behavioral, engagement data |
| File Storage | Azure Blob Storage | Raw and processed file archival |
| Auth | Azure AD / Entra ID (internal users), signed email token (customers) | |
| Hosting | Azure (App Service / Container Apps / AKS — TBD) | |

### Communication Flow

```
React UI
  ↕ REST/JSON
C# .NET 10 API
  ↕ REST          ↕ ADO.NET / EF Core
Python ETL    SQL Server (operational)
  ↓
Azure Blob Storage (archived files)
  ↓
Data Warehouse (analytics events)
```

---

## Deployment & Infrastructure (Azure)

- **App Hosting**: Azure App Service or Container Apps for API and UI; Azure Container Apps or ACI for Python ETL worker
- **Database**: Azure SQL (SQL Server managed)
- **File Storage**: Azure Blob Storage — containers per organization, lifecycle policy to cold tier after 90 days
- **Auth**: Azure AD / Entra ID for internal/call center users; JWT signed tokens (short-lived, single-use) embedded in customer email links
- **Secret Management**: Azure Key Vault for API keys, connection strings, signing secrets
- **Messaging / Queue**: Azure Service Bus or Storage Queue for async ETL job dispatch
- **Monitoring**: Azure Application Insights

---

## Authentication & Security

### Internal Users (Call Center / Admins)
- Azure AD / Entra ID SSO
- Role-based: `Admin`, `Supervisor`, `Agent`
- JWT bearer tokens issued via Microsoft Identity

### Customer Email Links
- No login required — customers receive a unique, signed, time-limited URL via email
- URL contains a signed JWT (HMAC-SHA256 or RSA) with: `CustomerId`, `OrganizationId`, `ExpiresAt`, `Nonce` (one-time use)
- Token stored in DB on generation; invalidated on first use or expiry
- HTTPS only; tokens never reused
- Rate-limited by IP; honeypot / abuse detection on the validation endpoint
- Optionally: last 4 of phone or DOB as a secondary confirmation step (configurable per org)

---

## Multi-Tenancy

- Shared database, shared schema — Organization is the tenant root
- All customer data rows carry `OrganizationId` as a FK and are filtered in every query
- **Isolation flag** on the Organization record: `RequiresDataIsolation (bit)` — when set, row-level security (RLS) policies are enforced at the SQL Server level for that org's data
- API middleware reads the calling user's org context and applies it to all queries (never trust client-supplied org ID for data access decisions)
- Azure AD group per org for internal users with elevated isolation requirements

---

## Data Model

### Organizations

```
Organization
  OrganizationId         UNIQUEIDENTIFIER  PK, default NEWSEQUENTIALID()
  OrganizationCode       NVARCHAR(50)      unique, friendly ID (e.g. "ACME-001")
  OrganizationName       NVARCHAR(200)
  RequiresDataIsolation  BIT               default 0
  IsActive               BIT               default 1
  CreatedAt              DATETIME2
  UpdatedAt              DATETIME2
```

### Customers

```
Customer
  CustomerId             UNIQUEIDENTIFIER  PK, default NEWSEQUENTIALID()
  CustomerCode           NVARCHAR(50)      unique across platform, friendly ID
  OrganizationId         UNIQUEIDENTIFIER  FK → Organization
  OrgCustomerId          NVARCHAR(100)     client's original ID; unique per org
  FirstName              NVARCHAR(100)     standardized
  MiddleName             NVARCHAR(100)
  LastName               NVARCHAR(100)     standardized
  FullNameStandardized   NVARCHAR(300)     computed/stored: "LAST, FIRST MIDDLE"
  DateOfBirth            DATE
  Age                    AS (computed from DOB, or stored if DOB unknown)
  SexId                  INT               FK → StandardSex lookup
  MaritalStatusId        INT               FK → StandardMaritalStatus lookup
  IsActive               BIT               default 1
  IsDeleted              BIT               default 0
  CreatedAt              DATETIME2
  UpdatedAt              DATETIME2
  ValidationTokenNonce   NVARCHAR(100)     current active email token nonce (nullable)
  ValidationTokenExpiry  DATETIME2
```

### Customer Addresses

```
CustomerAddress
  AddressId              UNIQUEIDENTIFIER  PK
  CustomerId             UNIQUEIDENTIFIER  FK → Customer
  OrganizationId         UNIQUEIDENTIFIER  FK → Organization (for RLS)
  AddressTypeId          INT               FK → AddressType (Home, Mailing, Work, Other)
  AddressLine1           NVARCHAR(200)     standardized (USPS/SmartyStreets)
  AddressLine2           NVARCHAR(200)
  City                   NVARCHAR(100)     standardized
  StateCode              CHAR(2)           standardized 2-letter
  PostalCode             NVARCHAR(10)      standardized 5 or ZIP+4
  CountryCode            CHAR(2)           ISO 3166-1 alpha-2, default 'US'
  IsPrimary              BIT
  IsStandardized         BIT               set after address validation pass
  StandardizedAt         DATETIME2
  IsActive               BIT               default 1
  CreatedAt              DATETIME2
  UpdatedAt              DATETIME2
```

### Customer Contact Information

```
CustomerPhone
  PhoneId                UNIQUEIDENTIFIER  PK
  CustomerId             UNIQUEIDENTIFIER  FK → Customer
  OrganizationId         UNIQUEIDENTIFIER  FK → Organization
  PhoneTypeId            INT               FK → PhoneType (Mobile, Home, Work, Fax, Other)
  PhoneRaw               NVARCHAR(30)      original value from source file (preserved for audit only)
  CountryCode            NVARCHAR(5)       numeric calling code, digits only — no '+' (e.g. '1', '44', '52'). Default '1' (US) if not detectable.
  PhoneDigits            NVARCHAR(15)      subscriber number digits only, no country code, no formatting (e.g. '2125551234')
  PhoneFull              NVARCHAR(20)      CountryCode + PhoneDigits concatenated, digits only (e.g. '12125551234') — primary field for storage and querying
  IsStandardized         BIT               1 = successfully parsed by phonenumbers lib; 0 = could not parse, PhoneFull may be best-effort
  IsPrimary              BIT
  DoNotCall              BIT               default 0
  IsActive               BIT               default 1
  CreatedAt              DATETIME2         UTC
  UpdatedAt              DATETIME2         UTC
  -- NOTE: No formatted phone is ever stored. Formatting (e.g. (212) 555-1234 or +1 212-555-1234) is
  -- applied at the UI/API response layer from CountryCode + PhoneDigits at display time.

CustomerEmail
  EmailId                UNIQUEIDENTIFIER  PK
  CustomerId             UNIQUEIDENTIFIER  FK → Customer
  OrganizationId         UNIQUEIDENTIFIER  FK → Organization
  EmailTypeId            INT               FK → EmailType (Personal, Work, Other)
  EmailAddress           NVARCHAR(320)     lowercased and trimmed
  IsPrimary              BIT
  IsVerified             BIT               default 0
  DoNotEmail             BIT               default 0
  IsActive               BIT               default 1
  CreatedAt              DATETIME2
  UpdatedAt              DATETIME2
```

### Key/Value Pairs (Organization File Data)

```
CustomerKeyValueSection
  SectionId              INT               PK identity
  OrganizationId         UNIQUEIDENTIFIER  FK → Organization
  SectionName            NVARCHAR(100)     e.g. "Account Info", "Policy Details"
  DisplayOrder           INT
  IsActive               BIT

CustomerKeyValue
  KeyValueId             UNIQUEIDENTIFIER  PK
  CustomerId             UNIQUEIDENTIFIER  FK → Customer
  OrganizationId         UNIQUEIDENTIFIER  FK → Organization
  SectionId              INT               FK → CustomerKeyValueSection
  FieldKey               NVARCHAR(200)     the column header from the org's file
  FieldValue             NVARCHAR(MAX)     the raw value from the org's file
  FieldValueStandardized NVARCHAR(MAX)     standardized value (if applicable)
  DisplayOrder           INT               ordering within section
  IsVerifiedByCustomer   BIT               set when customer confirms this field
  IsVerifiedByAgent      BIT               set when call agent confirms this field
  VerifiedAt             DATETIME2
  VerifiedByUserId       NVARCHAR(200)     Azure AD user ID or 'CUSTOMER_SELF'
  CreatedAt              DATETIME2
  UpdatedAt              DATETIME2
```

### Marketing / Data Modeling Table

```
CustomerMarketingProfile
  ProfileId              UNIQUEIDENTIFIER  PK
  CustomerId             UNIQUEIDENTIFIER  FK → Customer
  OrganizationId         UNIQUEIDENTIFIER  FK → Organization
  IncomeRangeId          INT               FK → StandardIncomeRange (see lookups)
  IncomeExact            DECIMAL(18,2)     if exact value provided
  EducationLevelId       INT               FK → StandardEducationLevel
  OccupationCategory     NVARCHAR(100)
  HomeOwnerStatusId      INT               FK → StandardHomeOwnerStatus
  HouseholdSize          TINYINT
  NumberOfChildren       TINYINT
  CreditScoreRangeId     INT               FK → StandardCreditScoreRange
  LanguagePreferenceCode CHAR(5)           BCP 47 (e.g. 'en-US', 'es-MX')
  RawDataJson            NVARCHAR(MAX)     original source values before standardization (JSON)
  CreatedAt              DATETIME2
  UpdatedAt              DATETIME2
```

### Lookup / Standardization Tables

```
StandardSex             (Id, Code, DisplayName)         -- M, F, NB, U (Unknown)
StandardMaritalStatus   (Id, Code, DisplayName)         -- SINGLE, MARRIED, DIVORCED, WIDOWED, SEPARATED, UNKNOWN
StandardIncomeRange     (Id, Code, RangeLabel, MinValue, MaxValue)  -- e.g. 50K-75K
StandardEducationLevel  (Id, Code, DisplayName)
StandardHomeOwnerStatus (Id, Code, DisplayName)         -- OWNER, RENTER, UNKNOWN
StandardCreditScoreRange(Id, Code, RangeLabel, MinScore, MaxScore)
AddressType             (Id, Code, DisplayName)
PhoneType               (Id, Code, DisplayName)
EmailType               (Id, Code, DisplayName)

-- Conversion/Mapping Tables (used by AI agent and ETL)
OrgFieldMapping
  MappingId              UNIQUEIDENTIFIER  PK
  OrganizationId         UNIQUEIDENTIFIER  FK → Organization (null = global default)
  SourceFieldName        NVARCHAR(200)     e.g. "Fname", "First Name", "fname"
  TargetTable            NVARCHAR(100)     e.g. "Customer"
  TargetField            NVARCHAR(100)     e.g. "FirstName"
  MappingConfidence      DECIMAL(5,4)      0.0–1.0, set by AI agent
  IsConfirmed            BIT               human-confirmed mapping
  CreatedAt              DATETIME2

OrgValueMapping
  ValueMappingId         UNIQUEIDENTIFIER  PK
  OrganizationId         UNIQUEIDENTIFIER  FK → Organization (null = global)
  TargetTable            NVARCHAR(100)
  TargetField            NVARCHAR(100)
  SourceValue            NVARCHAR(200)     e.g. "S", "Single", "sngl"
  StandardCode           NVARCHAR(50)      e.g. "SINGLE"
  MappingConfidence      DECIMAL(5,4)
  IsConfirmed            BIT
  CreatedAt              DATETIME2
```

### File Tracking

```
UploadedFile
  FileId                 UNIQUEIDENTIFIER  PK
  OrganizationId         UNIQUEIDENTIFIER  FK → Organization
  OriginalFileName       NVARCHAR(500)
  BlobStoragePath        NVARCHAR(1000)    Azure Blob URI
  FileType               NVARCHAR(10)      'CSV' | 'XLSX' | 'XLS'
  FileSizeBytes          BIGINT
  UploadedByUserId       NVARCHAR(200)     Azure AD user ID
  UploadedAt             DATETIME2
  Status                 NVARCHAR(50)      PENDING | PROCESSING | PROCESSED | FAILED | ARCHIVED
  ProcessedAt            DATETIME2
  ArchivedAt             DATETIME2
  ErrorMessage           NVARCHAR(MAX)
  RowCount               INT
  MappingJobId           UNIQUEIDENTIFIER  FK → ETLJob
  CreatedAt              DATETIME2

ETLJob
  JobId                  UNIQUEIDENTIFIER  PK
  FileId                 UNIQUEIDENTIFIER  FK → UploadedFile
  OrganizationId         UNIQUEIDENTIFIER
  Status                 NVARCHAR(50)      QUEUED | RUNNING | NEEDS_REVIEW | COMPLETE | FAILED
  AIModelUsed            NVARCHAR(100)     e.g. "claude-3-5-sonnet" or "llama3.1-local"
  MappingConfidenceAvg   DECIMAL(5,4)
  RowsProcessed          INT
  RowsFailed             INT
  StartedAt              DATETIME2
  CompletedAt            DATETIME2
  ReviewNotes            NVARCHAR(MAX)
  CreatedAt              DATETIME2
```

### Data Warehouse (Analytics)

Separate database/schema. ETL pushes events here; never joined back into operational queries.

```
DW_CustomerEngagement
  EventId                UNIQUEIDENTIFIER  PK
  CustomerId             UNIQUEIDENTIFIER  (copy, not FK — DW is denormalized)
  OrganizationId         UNIQUEIDENTIFIER
  CustomerCode           NVARCHAR(50)      denormalized for easy querying
  EventType              NVARCHAR(100)     EMAIL_SENT | EMAIL_OPENED | LINK_CLICKED |
                                           WEB_VALIDATED | AGENT_CALLED | AGENT_VALIDATED |
                                           PURCHASE | NO_RESPONSE | OPT_OUT
  EventTimestamp         DATETIME2
  ChannelType            NVARCHAR(50)      WEB | PHONE | EMAIL
  AgentId                NVARCHAR(200)     Azure AD user ID if agent-driven
  Five9SessionId         NVARCHAR(200)     if via Five9
  AdditionalDataJson     NVARCHAR(MAX)     flexible payload per event type
  CreatedAt              DATETIME2
```

---

## ETL Service — Python

### Responsibilities

1. Receive a job message from the queue (JobId + FileId)
2. Download the file from Azure Blob Storage
3. Parse CSV or Excel (pandas / openpyxl)
4. Invoke AI agent to map file columns → target schema fields
5. Invoke AI agent to standardize values (sex, income, marital status, etc.)
6. Standardize addresses (E.164 phones, USPS address format)
7. Write mapped, standardized data to SQL Server
8. Populate `CustomerKeyValue` for ALL source fields (for customer validation)
9. Emit engagement events to data warehouse
10. Update `ETLJob` and `UploadedFile` status
11. Archive the file in Blob Storage

### AI Agent Design

**Model Strategy — Cost-Aware Switching**

```python
class ModelRouter:
    """
    Routes AI calls to Claude (primary) or local OSS model (fallback).
    Tracks token usage per billing period; switches to local when threshold hit.
    """
    PRIMARY = "claude-3-5-sonnet-20241022"   # Anthropic API
    FALLBACK = "llama3.1:8b"                  # Ollama local OR Hugging Face Inference API

    def get_model(self, task: str) -> LLMClient:
        # Check current period token spend from DB/cache
        # If spend > configured threshold → return local client
        # For HIGH-STAKES tasks (final mapping confirmation) → always use Claude
        # For BULK tasks (value standardization at scale) → prefer local
        ...
```

Both providers expose the same internal `LLMClient` interface so the agent code never changes — only the client swapped in. Configuration in Azure Key Vault / environment:
- `ANTHROPIC_API_KEY`
- `OLLAMA_BASE_URL` or `HF_INFERENCE_API_KEY`
- `AI_MONTHLY_TOKEN_BUDGET` (switches to fallback when this is hit)
- `AI_ALWAYS_USE_PRIMARY_FOR` = comma-separated list of task types that always use Claude

**Agent Tasks**

```
Task 1: ColumnMapper
  Input:  List of source column headers from the uploaded file
  Output: List of { sourceColumn, targetTable, targetField, confidence, notes }
  Prompt: Asks Claude to map each header to our known schema fields.
          Includes schema field list, examples of known aliases,
          and instructions to flag low-confidence mappings for human review.

Task 2: ValueStandardizer
  Input:  { targetField, distinctValues[] } for fields like sex, marital status, income
  Output: List of { sourceValue, standardCode, confidence }
  Prompt: Asks Claude to map source values to our standard lookup codes.
          Includes lookup table definitions, examples of known variants,
          and instructions to create new OrgValueMapping records for confirmed matches.

Task 3: MappingReviewer (human-in-the-loop gate)
  When any mapping or value standardization has confidence < 0.85,
  the ETLJob status is set to NEEDS_REVIEW and the API surfaces these
  for a human to confirm or correct in the UI before the load proceeds.

Task 4: DataLoader
  After mappings confirmed → bulk insert into Customer, CustomerAddress,
  CustomerPhone, CustomerEmail, CustomerKeyValue, CustomerMarketingProfile.
  Idempotent: uses OrgCustomerId + OrganizationId as the upsert key.
```

**Standardization Rules (hardcoded + AI-assisted)**

- **Sex**: AI maps to `M`, `F`, `NB`, `U`. Known aliases pre-seeded in `OrgValueMapping` (Male/male/M/m → M, etc.)
- **Marital status**: AI maps to `SINGLE`, `MARRIED`, `DIVORCED`, `WIDOWED`, `SEPARATED`, `UNKNOWN`
- **Income**: If range → map to nearest `StandardIncomeRange`; if exact → store in `IncomeExact` and derive range. AI handles ambiguous strings like "$50k-$75k", "50,000-75,000", "mid income"
- **Phone**: phonenumbers library → E.164. AI not needed; pure deterministic.
- **Address**: USPS standardization library or Azure Maps. AI not needed; deterministic.
- **Name**: Trim, title-case, handle "LAST FIRST" vs "FIRST LAST" detection via AI when header is ambiguous.

---

## React UI

### Pages / Views

| Route | Description | Who accesses |
|---|---|---|
| `/upload` | File upload page. Drag-and-drop CSV/Excel. Org selector. Upload triggers ETL job. | Internal users (Admin, Supervisor) |
| `/jobs` | ETL job list. Status, confidence scores, review flags. | Internal |
| `/jobs/:jobId/review` | Human-in-the-loop mapping review. Shows AI-proposed mappings, lets user confirm/correct. | Internal |
| `/customers` | Customer list for an org. Search, filter, status. | Internal |
| `/customers/:id` | Customer detail. All KV pairs by section, addresses, contact info, validation status. | Internal / Agent |
| `/five9` | Five9 agent view. Loaded inside Five9 iframe. Receives `customerId` query param. Renders customer detail in compact layout. | Call center agents |
| `/validate/:token` | Customer self-validation page. Token in URL. Shows KV pairs grouped by section. Customer confirms or flags items. No login. | End customers (email link) |
| `/admin/orgs` | Organization management. Isolation flag. Field mapping review. Value mapping review. | Admin only |

### Key UI Behaviors

- File upload: chunked upload to API → API writes to Blob → queues ETL job → UI polls job status
- Five9 integration: `/five9?customerId=<OurGUID>` — Five9 passes the unique ID; page renders the customer card in compact form suited for an iframe
- Customer validation page: renders KV sections in accordions; each field has Confirm / Flag buttons; submit locks the token and records `IsVerifiedByCustomer`
- Mapping review UI: side-by-side table of source columns ↔ proposed target fields with confidence badges; editable dropdowns for corrections

---

## C# .NET 10 API

### Project Structure

```
Solution
├── Api/                          # ASP.NET Core Web API project
│   ├── Controllers/
│   │   ├── OrganizationsController
│   │   ├── CustomersController
│   │   ├── FilesController        # upload endpoint, job status
│   │   ├── ValidationController   # customer token validation
│   │   ├── ETLJobsController      # review, confirm mappings
│   │   └── AnalyticsController    # engagement events (write-side)
│   ├── Middleware/
│   │   ├── TenantResolutionMiddleware   # reads org from JWT claim
│   │   └── CustomerTokenMiddleware      # validates signed email token
│   └── Program.cs
├── Application/                  # CQRS handlers, services, interfaces
├── Domain/                       # Entities, value objects, domain events
├── Infrastructure/               # EF Core / Dapper, Blob Storage, Service Bus, Key Vault
└── Tests/
```

### Key API Endpoints (summary)

```
POST   /api/files/upload                  # multipart upload → blob → queue ETL job
GET    /api/jobs/{jobId}                  # ETL job status + confidence summary
GET    /api/jobs/{jobId}/mappings         # AI-proposed mappings for review
PUT    /api/jobs/{jobId}/mappings         # confirm / correct mappings → resume ETL
GET    /api/customers?orgId=&search=      # paginated customer list
GET    /api/customers/{id}                # full customer detail + KV sections
GET    /api/validate/{token}              # customer self-validation — loads data
POST   /api/validate/{token}/submit       # customer submits confirmations
GET    /api/five9/customer/{customerId}   # compact customer card for Five9 iframe
POST   /api/analytics/event              # record engagement event
GET    /api/admin/orgs                   # org management (Admin role)
POST   /api/email/send-validation/{customerId}   # trigger SparkPost validation link email
POST   /api/webhooks/sparkpost           # SparkPost inbound webhook (open/click/bounce → DW event)
```

### Security Notes (API)

- All internal endpoints require `Authorization: Bearer <AzureAD JWT>`
- `/api/validate/{token}` and `/api/validate/{token}/submit` are public but token-gated
- Token validated by `CustomerTokenMiddleware`: signature check → expiry check → nonce check → mark nonce used
- Optional secondary confirmation (last 4 phone / DOB) configurable per org via `Organization.ValidationSecondaryFactor`
- Rate limiting on `/api/validate/*` via ASP.NET Core rate limiter (IP-based)

---

## Five9 Integration

- Five9 hosts our UI in an iframe on the agent desktop
- Five9 passes `customerId` (our GUID) as a query parameter when opening a customer record
- Our UI at `/five9?customerId=<guid>` fetches the customer and renders a compact validation card
- Agents can mark KV fields as `IsVerifiedByAgent`, capturing their Azure AD `userId` and the `Five9SessionId` (passed as a second query param)
- No outbound calls initiated from our system — Five9 owns the telephony; we own the data display and confirmation capture

---

## Data Warehouse Strategy

- Separate Azure SQL database (or Azure Synapse for scale)
- ETL service writes engagement events to `DW_CustomerEngagement` after each meaningful action
- Key event types tracked:
  - `EMAIL_SENT` — when validation email is dispatched
  - `EMAIL_OPENED` — via email pixel (if email provider supports it)
  - `LINK_CLICKED` — when customer opens the validation URL
  - `WEB_VALIDATED` — customer completed self-validation
  - `AGENT_CALLED` — Five9 session opened for this customer
  - `AGENT_VALIDATED` — agent completed validation
  - `NO_RESPONSE` — scheduled job marks after N days
  - `OPT_OUT` — customer or agent flags do-not-contact
  - `PURCHASE` — if downstream purchase data is fed back in
- DW is append-only; no deletes; operational records soft-deleted via `IsDeleted` flag
- Power BI or Azure Data Studio for analytics dashboards (out of scope for this build, but schema designed for it)

---

## Open Questions / Decisions for Later

1. **Ollama vs Hugging Face** for local fallback — recommend Ollama for simplicity if Azure GPU VMs are available; HF Inference API if you want fully managed. Decision deferred.
2. **Address standardization provider** — Azure Maps (already in Azure) vs SmartyStreets vs USPS API. Lean Azure Maps for cost simplicity.
3. **Email sending** — Two providers, both confirmed:
   - **SparkPost** — transactional emails (validation link emails, one-time customer notifications). All token-in-link emails go through SparkPost. API key stored in Azure Key Vault (`SPARKPOST_API_KEY`).
   - **Iterable** — campaign-driven emails (bulk outreach, follow-up sequences, re-engagement campaigns per org). Iterable manages lists, templates, and scheduling. The API pushes customer and engagement event data to Iterable via its API so campaigns can be triggered by behavior (e.g. `NO_RESPONSE` after N days triggers a follow-up campaign).
   - **Integration points**:
     - ETL service → Iterable: sync new/updated customer records to Iterable user profiles (keyed on `CustomerCode` as the `userId`)
     - API → SparkPost: send validation link email immediately after upload processing completes
     - DW engagement events → Iterable: push `EMAIL_SENT`, `LINK_CLICKED`, `WEB_VALIDATED`, `NO_RESPONSE` events to Iterable so campaign logic can branch on them
   - **Email open tracking**: Iterable handles open tracking for campaign emails. SparkPost webhook can feed `EMAIL_OPENED` events back to the API → DW for transactional emails.
   - SparkPost and Iterable API keys never leave the API/ETL layer — the React UI never calls either directly.
4. **ETL queue** — Azure Service Bus (recommended, supports dead-letter, sessions) vs Storage Queue (simpler, cheaper).
5. **Row-level security** — implement from day one even for non-isolated orgs (default policy = org filter), so isolated orgs just get an additional binding. Avoids a painful retrofit.
6. **Validation secondary factor** — configurable per org (DOB last 4 phone, or none). Default: none, but schema supports it.
7. **Five9 session ID** — confirm how Five9 passes this (query param, postMessage, or their JS SDK). API ready to receive it either way.

---

## File Naming Conventions (for Claude Code)

- React components: `PascalCase.jsx`
- API controllers: `PascalCaseController.cs`
- Python modules: `snake_case.py`
- DB migrations: `YYYYMMDD_description.sql`
- All strings: UTF-8
- Dates: ISO 8601 / UTC throughout; convert to local only at display layer

---

*This file is the single source of truth for Claude Code context. Update it as decisions are made.*

---

## Data Standards

### Phone Numbers
- **Never store** formatting characters (parentheses, dashes, dots, spaces, `+` sign) in the database.
- Three stored fields per phone record:
  - `CountryCode` — numeric calling code digits only (e.g. `1`, `44`, `52`). Default `1` (US) when not detectable from source.
  - `PhoneDigits` — subscriber number digits only, no country code (e.g. `2125551234`).
  - `PhoneFull` — `CountryCode + PhoneDigits` concatenated, digits only (e.g. `12125551234`). This is the primary query/match field.
- `PhoneRaw` preserves the original string from the source file for audit purposes only — never used for logic.
- Parsing via Python `phonenumbers` library in ETL; C# `libphonenumber-csharp` in API.
- Formatting for display is applied at the API response layer or UI layer, never stored. The API can accept a `?phoneFormat=` query param (e.g. `NATIONAL`, `INTERNATIONAL`, `E164`) and format on the fly from `CountryCode` + `PhoneDigits`.
- Example display outputs from `PhoneFull = '12125551234'`:
  - National: `(212) 555-1234`
  - International: `+1 212-555-1234`
  - Dotted: `212.555.1234`
  - Raw digits: `12125551234`

### DateTime / Timezone
- **All `DATETIME2` columns in SQL Server store UTC exclusively.** No exceptions. Column names do not include a `Utc` suffix — UTC is assumed for every datetime in the DB.
- **ETL service** converts all source datetimes to UTC before insert. If the source has no timezone indicator, assume Eastern US (America/New_York) and convert to UTC.
- **API layer** stores and returns UTC in all JSON responses (ISO 8601 with `Z` suffix, e.g. `"2025-06-02T14:30:00Z"`).
- **React UI** converts UTC to local display time using the browser's `Intl.DateTimeFormat` API:
  ```js
  // Preferred — uses browser-detected timezone automatically
  new Intl.DateTimeFormat('en-US', { dateStyle: 'medium', timeStyle: 'short' }).format(new Date(utcString))
  ```
- **Timezone detection fallback**: If `Intl.DateTimeFormat().resolvedOptions().timeZone` returns empty or throws, the UI defaults to `America/New_York` (Eastern US) for all display formatting.
- **User timezone preference** (optional, future): the API can accept a `X-Client-Timezone` request header (IANA tz name, e.g. `America/Chicago`) so server-rendered content (email templates, reports, exports) can respect the user's zone. Store in user profile if needed.
- **DOB / pure dates**: `DATE` type in SQL Server (no time component). Never store DOB as DATETIME. Display as-is; no timezone conversion applied.
- **ETL source date parsing**: ETL agent handles ambiguous date formats (M/D/Y vs D/M/Y vs Y-M-D) via AI-assisted detection per file, then normalizes to `DATE` or UTC `DATETIME2` before insert.
