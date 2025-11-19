# Power BI Data Cube Semantic Model Guidance

---

## Table of Contents

1. [Introduction](#introduction)
2. [ERD Catalog](#erd-catalog)
3. [Complete Table Inventory](#complete-table-inventory)
4. [Data Model Architecture](#data-model-architecture)
5. [Key Patterns & Concepts](#key-patterns--concepts)
6. [Getting Started Guide](#getting-started-guide)
7. [Cross-Reference Matrix](#cross-reference-matrix)
8. [Best Practices](#best-practices)
9. [Glossary](#glossary)

---

## Introduction

This document provides a comprehensive overview of the Obzervr Power BI Datacube semantic model documentation. The semantic model is organized into eight logical Entity Relationship Diagrams (ERDs) that document the structure, relationships, and usage patterns for 100+ tables spanning assignment management, time intelligence, field measurements, user security, templates, audit trails, and helper tables.

### Purpose

The ERD documentation serves multiple purposes:

- **Data Engineering**: Understand table structures, relationships, and data lineage for ETL development
- **Report Development**: Identify available tables, measures, and relationships for building Power BI reports
- **Data Architecture**: Document the semantic model design patterns, star schema implementation, and dimension/fact table organization
- **Onboarding**: Provide comprehensive reference for new team members learning the Obzervr data model
- **Governance**: Maintain an up-to-date inventory of semantic model objects with descriptions and relationships

### Documentation Structure

```
Docs/Power BI Datacube/
├── README.md                          # Documentation maintenance guide
├── ERD_Overview.md                    # This document - comprehensive navigation
├── ERDs/                              # ERD markdown files
│   ├── ERD_01_Assignment_Core.md
│   ├── ERD_02_Date_Dimensions_Time_Intelligence.md
│   ├── ERD_03_Field_Measurements_Time_Series.md
│   ├── ERD_04_Assignment_Details_Snapshots.md
│   ├── ERD_05_User_Team_Security.md
│   ├── ERD_06_Templates_Fragments_Configuration.md
│   ├── ERD_07_Fact_Tables_Audit.md
│   └── ERD_08_Parameters_Lookups_Helpers.md
└── tables/                            # Individual table documentation
    ├── Assignments.md
    ├── Dim_AssignmentPoints.md
    └── ... (100+ table markdown files)
```

### Source of Truth

All documentation is generated from TMDL (Tabular Model Definition Language) metadata files located in:
```
Standard/Obzervr - Data Cube.SemanticModel/definition/
```

The TMDL files contain authoritative definitions of:
- Table structures (columns, data types, calculated columns)
- Relationships (cardinality, cross-filtering, active/inactive)
- DAX measures and calculated tables
- Table/column descriptions and annotations

---

## ERD Catalog

### ERD #1: Assignment Core Model
**File:** `ERDs/ERD_01_Assignment_Core.md`  
**Tables:** 14  
**Focus:** Central assignment lifecycle and master data

**Key Tables:**
- **Assignments** - Core fact table with 25 source columns + 15 calculated columns
- **Dim_AssignmentPoints** - Hierarchical location/asset dimension (Area → Location → Point)
- **Dim_Sites / Dim_Subsites** - Legacy fixed hierarchy (deprecated in favor of AssignmentPoints)
- **Dim_Assignment_Status** - Status dimension (Draft, Active, Completed, Finalised, Archived, Cancelled)
- **Dim_Assignment_Categories** - Category dimension (Work Order, Prestart, Defect, etc.)

**Key Patterns:**
- Star schema with central Assignments fact table
- Snowflake hierarchy in Dim_AssignmentPoints (3 levels)
- Role-playing dimensions (multiple date relationships)
- Calculated columns for denormalization
- Soft delete pattern (IsDeleted flag)

**Use Cases:**
- Assignment lifecycle reporting
- Work order tracking
- Location-based analysis
- Status funnel analysis
- Category-based KPIs

**Relationship Count:** 30+ relationships connecting assignments to dimensions and date tables

---

### ERD #2: Date Dimensions & Time Intelligence
**File:** `ERDs/ERD_02_Date_Dimensions_Time_Intelligence.md`  
**Tables:** 15  
**Focus:** Date dimensions and temporal analysis framework

**Key Tables:**
- **Dim_Date_Reference** - Master date dimension (2000-2050, 18,262 days)
- **Dim_Date_FromDate** - Role-playing dimension for assignment from dates
- **Dim_Date_CompletedOn** - Role-playing dimension for completion dates
- **Dim_Date_FinalisedOn** - Role-playing dimension for finalization dates
- **Dim_Date_ShiftDate** - Role-playing dimension for shift dates
- **Dim_Date_Exception** - Role-playing dimension for exception dates
- **Relative_Dates** - Bridge table for relative date filtering (Today, Last 7 Days, etc.)
- **Dim_Shifts** - Shift dimension with date keys and shift information

**Key Patterns:**
- Role-playing date dimensions (6 date contexts)
- Many-to-many bridge table for relative date filtering
- Inactive relationships activated via USERELATIONSHIP
- Date key as integer (YYYYMMDD format)
- Comprehensive date attributes (Year, Quarter, Month, Week, Day, FiscalYear, IsWeekend, etc.)

**Use Cases:**
- Time series analysis
- YTD/MTD/QTD calculations
- Prior period comparisons
- Relative date filtering (Last 30 Days, This Month, etc.)
- Shift-based reporting
- Fiscal year reporting

**Relationship Count:** 25+ relationships including 15+ inactive relationships for role-playing patterns

---

### ERD #3: Field Measurements & Time Series
**File:** `ERDs/ERD_03_Field_Measurements_Time_Series.md`  
**Tables:** 10  
**Focus:** Data capture and measurement tracking framework

**Key Tables:**
- **TimeSeries** - Groups/series hierarchy with parent-child relationships (e.g., Equipment Groups → Dump Trucks → Individual Trucks)
- **TimeSeries_FieldMeasurements** - Field measurement definitions for time series (Name, Type, Unit, Aggregation)
- **TimeSeries_FieldMeasurement_Documents** - Document attachments for field measurements
- **TimeSeries_Section_Documents** - Document attachments for time series sections
- **Dim_Shift_Time** - Shift time dimension for TSFM analysis
- **Dim_Shift_Time_TSFM** - TSFM-specific shift time dimension
- **AssignmentPoint_Reference_TSFM** - Assignment point reference for TSFM
- **AssignmentPoint_Attributes** - Dynamic attributes for assignment points (EAV pattern)

**Key Patterns:**
- Parent-child hierarchy in TimeSeries (recursive relationships)
- EAV (Entity-Attribute-Value) pattern in AssignmentPoint_Attributes
- Document management via bridge tables
- Multi-tenant with soft deletes
- Time series aggregation support

**Use Cases:**
- Equipment hierarchy reporting (e.g., Fleet → Truck Type → Individual Trucks)
- Field measurement data collection and analysis
- Time series data visualization
- Document attachment tracking
- Dynamic attribute reporting

**Real-World Example:** Mining fleet with Groups (Haul Trucks, Excavators) → Series (CAT 797F, Komatsu 930E) → Measurements (Odometer, Engine Hours, Fuel Level)

**Relationship Count:** 15+ relationships connecting time series, field measurements, and documents

---

### ERD #4: Assignment Details & Snapshots
**File:** `ERDs/ERD_04_Assignment_Details_Snapshots.md`  
**Tables:** 7  
**Focus:** Historical tracking and additional assignment attributes

**Key Tables:**
- **Assignment_Details_Snapshot** - Daily snapshot of assignment details (SCD Type 2 pattern)
- **Assignment_FromDate_First_Snapshot** - First fromdate occurrence per assignment
- **Assignment_Completion_Percentage_Snapshot** - Daily completion percentage tracking
- **Assignment_Tags** - Many-to-many assignment tagging
- **Assignment_FieldOperators** - Field operators assigned to assignments
- **Assignment_FieldMeasurement_Exceptions** - Exception tracking for field measurements
- **Assignment_Declined_Reasons** - Declined/rejected assignment reasons

**Key Patterns:**
- Slowly Changing Dimension (SCD) Type 2 for historical tracking
- Daily snapshot tables with Date_Key
- Many-to-many bridge tables for tags and operators
- Exception management workflow
- First occurrence tracking

**Use Cases:**
- Historical trend analysis (assignment evolution over time)
- Completion tracking and forecasting
- Tag-based filtering and analysis
- Field operator workload reporting
- Exception management and resolution tracking
- Declined assignment analysis

**Relationship Count:** 12+ relationships connecting snapshots to assignments and dimensions

---

### ERD #5: User, Team & Security
**File:** `ERDs/ERD_05_User_Team_Security.md`  
**Tables:** 6  
**Focus:** User, team membership, and row-level security infrastructure

**Key Tables:**
- **Dim_User_Reference** - Master user dimension with organizational hierarchy
- **Dim_Users_AssignedTo** - Role-playing user dimension for assignment ownership
- **Dim_Users_Completed_By** - Role-playing user dimension for completion
- **Dim_Users_Finalised_By** - Role-playing user dimension for finalization
- **Dim_Teams** - Team dimension with hierarchy
- **Team_Users** - Many-to-many user-team membership bridge table

**Key Patterns:**
- Role-playing user dimensions (3 user contexts)
- Many-to-many team membership via bridge table
- Organizational hierarchy (Organisation → Department → Sub-Department)
- Multi-tenant user management
- RLS (Row-Level Security) support

**Use Cases:**
- User-based reporting (assignments per user, completion rates)
- Team workload analysis
- Organizational hierarchy reporting
- Role-based filtering (AssignedTo vs CompletedBy vs FinalisedBy)
- Team membership management
- Row-level security implementation

**Relationship Count:** 15+ relationships including inactive relationships for role-playing patterns

---

### ERD #6: Templates, Fragments & Configuration
**File:** `ERDs/ERD_06_Templates_Fragments_Configuration.md`  
**Tables:** 10  
**Focus:** Work template, fragment hierarchy, and worklist view configuration

**Key Tables:**
- **Dim_WorkTemplates** - Work template definitions
- **Dim_Published_Worktemplates** - Published template versions (calculated table)
- **Dim_Template_Groups** - Template grouping dimension
- **Template_Group_WorkTemplates** - Many-to-many template-to-group bridge
- **Dim_Fragments** - Fragment definitions (3-level hierarchy: Groups → Sections → Fields)
- **Dim_Published_Group_Fragments** - Published group fragments
- **Dim_Published_Section_Fragments** - Published section fragments
- **Dim_Published_Field_Fragments** - Published field fragments
- **Fact_Fragment_Details** - Fragment specification details (incremental refresh, 5-year rolling window)
- **Dim_Worklist_Views** - Worklist view configurations

**Key Patterns:**
- Calculated table (Dim_Published_Worktemplates from SUMMARIZE)
- Three-level fragment hierarchy (snowflake schema)
- Many-to-many bridge table (templates to groups)
- Incremental refresh on Fact_Fragment_Details
- Role-playing dimension with inactive relationships
- Worklist view configuration management

**Use Cases:**
- Template library management
- Fragment specification reporting
- Template-to-group assignment
- Published template tracking
- Worklist view customization
- Fragment hierarchy navigation

**Relationship Count:** 18+ relationships including inactive relationships and bridge tables

---

### ERD #7: Fact Tables & Audit
**File:** `ERDs/ERD_07_Fact_Tables_Audit.md`  
**Tables:** 8  
**Focus:** Audit trail, usage analytics, roster management, and operational fact tables

**Key Tables:**
- **Fact_User_LogOn_Activities** - User logon activity records (Date_Key calculated)
- **Fact_User_Audit_Command_Count_By_Day** - Daily aggregated command counts per user/tenant
- **Fact_User_Assignment_Audit** - Assignment command audit trail (incremental refresh enabled)
- **Fact_Rosters** - Shift roster records with attendance and planning data (24 columns, 2 calculated)
- **Fact_Lookup_Tables** - TSFM lookup table data
- **Fact_Entity_Table_Contents** - Dynamic entity table content records
- **Fact_WorklistView_Teams** - Worklist view team access mapping
- **Fact_WorklistView_Columns** - Worklist view column configuration

**Key Patterns:**
- Date_Key pattern (YYYYMMDD integer format)
- Incremental refresh (Fact_User_Assignment_Audit)
- Aggregated fact from granular source (hourly → daily)
- Calculated shift duration (DATEDIFF in DAX)
- LOOKUPVALUE pattern (Fact_WorklistView_Teams)
- Many-to-many roster relationships (Point_Code, Personnel_No)
- Flexible entity content schema (Table_Name discriminator)

**Use Cases:**
- User activity tracking and analytics
- Command usage metrics
- Assignment audit trail
- Shift roster planning and capacity reporting
- Lookup table data management
- Worklist view access control
- Entity content reporting

**Relationship Count:** 18+ relationships connecting audit facts to dimensions

---

### ERD #8: Parameters, Lookups & Helpers
**File:** `ERDs/ERD_08_Parameters_Lookups_Helpers.md`  
**Tables:** 35+  
**Focus:** Supporting infrastructure for dynamic filtering, parameterization, and metadata

**Key Tables:**

**DAX Measures:**
- **_Measures** - Central table with 200+ DAX measures organized by display folders

**Parameter Tables (7):**
- **Parameter_Asset_Hours_Type** - Asset hours measure selection
- **Parameter_Number_Measures** - Integer measure selection
- **Parameter_Previous_Period** - Time period comparison selection
- **Parameter_Reading_Slicer** - Reading filter control
- **Parameter_Referenc_Date_Type** - Date dimension role-playing control
- **Parameter_Show_Cumulative** - Cumulative vs period toggle
- **Parameter_Show_Range** - Range indicator toggle

**Lookup Tables (5):**
- **Lkp_Shift_Duration** - Shift duration values (0-24 hours)
- **Lkp_Shift_Start_Time** - Shift start time options
- **Lkp_Aggregation_Type** - Aggregation method options (Sum, Average, etc.)
- **Lkp_Assignment_FieldOperators** - Denormalized field operators lookup
- **Lkp_Label_Alias** - Label localization and aliasing

**Boolean Helper Dimensions (5):**
- **Dim_Is_Completed** - Completion status (Completed / Not Completed)
- **Dim_Is_Assigned** - Assignment status (Assigned / Not Assigned)
- **Dim_Is_Outstanding** - Outstanding status (Outstanding / Not Outstanding)
- **Dim_Is_Resolved** - Resolution status (Resolved / Not Resolved)
- **Dim_Is_AssignmentPoint_Active** - Active status (Active / Inactive)

**Filtered Dimensions (6):**
- **WorkTemplate_Filtered_1 / _2** - Tenant-specific template lists
- **Subsite_Filtered_1 / _2** - Tenant-specific subsite lists
- **TimeSeries_Filtered_1 / _2** - Tenant-specific time series lists

**Semantic Model Metadata (4):**
- **Semantic_Model_Tables** - Table metadata (INFO.VIEW.TABLES)
- **Semantic_Model_Columns** - Column metadata (INFO.VIEW.COLUMNS)
- **Semantic_Model_Relationships** - Relationship metadata (INFO.VIEW.RELATIONSHIPS)
- **Semantic_Model_Measures** - Measure metadata (INFO.VIEW.MEASURES)

**RLS Support (3):**
- **RLS_Roles** - Role definitions (Super User, Team User, etc.)
- **RLS_Users** - User-to-role mapping
- **RLS_Tenant_User_Analytic** - User-tenant permission matrix

**Configuration (5+):**
- **Last_Refreshed_UTC** - Dataset refresh timestamp
- **Organisation_Info** - Organisation branding data
- **Version_Change_History** - Semantic model version tracking
- **EnableTSFMAssignmentPoint** - TSFM feature flag
- **UsePointNameOnlyAsPoint** - Point naming configuration

**Key Patterns:**
- Field parameter tables for dynamic measure selection
- Boolean helper dimensions for consistent filtering UI
- Filtered dimensions via comma-delimited split
- Semantic model introspection via INFO.VIEW.* functions
- Centralized measures in single table
- RLS support with USERPRINCIPALNAME() lookup
- Single-row configuration tables

**Use Cases:**
- Dynamic report parameter selection
- Boolean filtering with friendly labels
- Tenant-specific filtering
- Semantic model documentation and governance
- Row-level security implementation
- Data freshness monitoring
- Label localization

**Relationship Count:** Limited (primarily standalone helper tables with calculated column patterns)

---

## Complete Table Inventory

### By ERD Grouping

| ERD | Table Count | Focus Area |
|-----|-------------|------------|
| ERD #1: Assignment Core | 14 | Assignment lifecycle, locations, status, categories |
| ERD #2: Date Dimensions | 15 | Date dimensions, role-playing, relative dates, shifts |
| ERD #3: Field Measurements | 10 | Time series, field measurements, documents, attributes |
| ERD #4: Assignment Details | 7 | Snapshots, tags, operators, exceptions, declined reasons |
| ERD #5: User & Security | 6 | Users, teams, role-playing user dimensions |
| ERD #6: Templates & Fragments | 10 | Work templates, fragment hierarchy, worklist views |
| ERD #7: Fact Tables & Audit | 8 | User activity, audit trails, rosters, lookup facts |
| ERD #8: Parameters & Helpers | 35+ | Parameters, lookups, boolean helpers, metadata, RLS |
| **Total** | **105+** | **Complete semantic model** |

### By Table Type

| Table Type | Count | Examples |
|------------|-------|----------|
| **Fact Tables** | 12 | Assignments, Fact_User_LogOn_Activities, Fact_Rosters, Fact_Fragment_Details |
| **Dimension Tables** | 40+ | Dim_AssignmentPoints, Dim_Date_Reference, Dim_User_Reference, Dim_WorkTemplates |
| **Bridge Tables** | 8 | Relative_Dates, Assignment_Tags, Team_Users, Template_Group_WorkTemplates |
| **Snapshot Tables** | 3 | Assignment_Details_Snapshot, Assignment_Completion_Percentage_Snapshot |
| **Parameter Tables** | 7 | Parameter_Asset_Hours_Type, Parameter_Referenc_Date_Type |
| **Lookup Tables** | 10+ | Lkp_Shift_Duration, Lkp_Aggregation_Type, Dim_Is_Completed |
| **Metadata Tables** | 4 | Semantic_Model_Tables, Semantic_Model_Columns, Semantic_Model_Relationships |
| **Configuration Tables** | 5+ | Last_Refreshed_UTC, Organisation_Info, Version_Change_History |
| **RLS Tables** | 3 | RLS_Roles, RLS_Users, RLS_Tenant_User_Analytic |
| **Filtered Dimensions** | 6 | WorkTemplate_Filtered_1, Subsite_Filtered_1, TimeSeries_Filtered_1 |
| **Measures Table** | 1 | _Measures (200+ DAX measures) |
| **Calculated Tables** | 5+ | Dim_Published_Worktemplates, Lkp_Assignment_FieldOperators, Organisation_Info |

### Alphabetical Table List

See individual ERD documents for complete table lists organized by functional area.

---

## Data Model Architecture

### Overall Design Philosophy

The Obzervr Power BI Datacube follows a **hybrid star/snowflake schema** design optimized for:

1. **Query Performance**: Star schema with denormalized dimensions for fast aggregation
2. **Flexibility**: Snowflake hierarchies where complexity requires normalization
3. **Multi-Tenancy**: All tables support tenant isolation via TenantId filtering
4. **Auditability**: Comprehensive audit trails, soft deletes, and change tracking
5. **Usability**: Role-playing dimensions, calculated columns, and helper tables for report developer productivity

### Schema Patterns

#### 1. Star Schema (Primary Pattern)

**Central Fact Tables:**
- **Assignments** - Core work order/assignment fact table
- **Fact_User_LogOn_Activities** - User activity fact table
- **Fact_Rosters** - Roster planning fact table

**Surrounding Dimensions:**
- Date dimensions (6 role-playing contexts)
- User dimensions (3 role-playing contexts)
- Location dimension (Dim_AssignmentPoints)
- Status/Category dimensions

**Benefits:**
- Fast aggregation via dimensional filtering
- Intuitive for report developers
- Optimal for Power BI query performance

#### 2. Snowflake Schema (Selective Use)

**Examples:**
- **Dim_AssignmentPoints**: Area → Location → Point (3-level hierarchy)
- **Dim_Fragments**: Groups → Sections → Fields (3-level hierarchy)
- **Dim_User_Reference**: Organisation → Department → Sub-Department

**Benefits:**
- Reduces redundancy in hierarchical dimensions
- Supports drill-down analysis
- Maintains referential integrity

**Trade-offs:**
- Additional joins required
- Mitigated by calculated columns for denormalization at query time

#### 3. Role-Playing Dimensions

**Date Role-Playing (6 contexts):**
- Dim_Date_FromDate (assignment from date)
- Dim_Date_CompletedOn (completion date)
- Dim_Date_FinalisedOn (finalization date)
- Dim_Date_ShiftDate (shift date)
- Dim_Date_Exception (exception date)
- Dim_Date_Reference (master date dimension)

**User Role-Playing (3 contexts):**
- Dim_Users_AssignedTo (assignment owner)
- Dim_Users_Completed_By (completer)
- Dim_Users_Finalised_By (finaliser)

**Implementation:**
- Multiple relationships (many inactive) from fact to same dimension
- USERELATIONSHIP in DAX to activate specific context
- Parameters control which relationship is active in reports

**Benefits:**
- Single dimension table for multiple contexts
- Reduces table count and maintenance
- Enables flexible time intelligence

#### 4. Bridge Tables (Many-to-Many)

**Examples:**
- **Relative_Dates**: Many-to-many date filtering (Dim_Date_Reference ↔ Relative_Dates ↔ Dim_Relative_Dates_Type)
- **Assignment_Tags**: Many-to-many tagging (Assignments ↔ Assignment_Tags ↔ Tag dimension)
- **Team_Users**: Many-to-many team membership (Dim_Teams ↔ Team_Users ↔ Dim_User_Reference)
- **Template_Group_WorkTemplates**: Many-to-many template grouping

**Benefits:**
- Supports complex many-to-many relationships
- Flexible filtering (e.g., "Last 7 Days", "This Month")
- No duplication of fact records

#### 5. Calculated Tables

**Examples:**
- **Dim_Published_Worktemplates**: SUMMARIZE of published templates
- **Lkp_Assignment_FieldOperators**: SUMMARIZECOLUMNS with measure evaluation
- **Organisation_Info**: SUMMARIZE of tenant branding data
- **Semantic_Model_***: INFO.VIEW.* metadata tables

**Purpose:**
- Denormalization for performance
- Dynamic metadata inspection
- Simplified report consumption

**Benefits:**
- No Power Query source required
- Updates automatically on refresh
- DAX-based transformations

### Relationship Architecture

**Total Relationships:** 150+ across all tables

**Relationship Types:**
- **Active Many-to-One** (most common): Fact → Dimension filtering
- **Inactive Many-to-One**: Role-playing dimensions activated via USERELATIONSHIP
- **Many-to-Many**: Bridge table patterns for complex filtering
- **Bidirectional Cross-Filtering**: Selective use for special scenarios (e.g., Relative_Dates)

**Cardinality Patterns:**
- **One-to-Many**: Standard dimension filtering (e.g., Assignments → Dim_Assignment_Status)
- **Many-to-Many**: Bridge tables (e.g., Assignments → Assignment_Tags → Tags)
- **Many-to-One**: Less common, typically for aggregated facts

**Cross-Filtering:**
- **Single Direction** (default): Filters flow from dimension to fact
- **Both Directions** (selective): Used for bridge tables and special scenarios (caution: can create ambiguity)

### Data Refresh Strategy

#### Incremental Refresh Tables

**Fact_User_Assignment_Audit:**
- Filtered by Fired_Timestamp (RangeStart to RangeEnd)
- Rolling window (configurable, typically 2-5 years)
- Historical partitions compressed and persisted

**Fact_Fragment_Details:**
- Filtered by Last_Updated
- 5-year rolling window
- Archival partitions retained for trend analysis

**Benefits:**
- Faster refresh times (only recent data)
- Reduced memory footprint
- Historical data retained in compressed partitions

#### Full Refresh Tables

Most tables use full refresh with:
- Tenant filtering (AllTenants or TenantId1-5 parameters)
- Soft delete filtering (IsDeleted = false)
- Reasonable data volumes (< 10M rows)

### Multi-Tenancy Architecture

**Tenant Isolation:**
- Dim_Tenant table defines tenant configurations
- TenantId column in nearly all tables
- Power Query parameters for tenant filtering (AllTenants, TenantId1-5)
- RLS for user-level tenant access control

**Tenant Configuration:**
- Primary/Secondary colors for branding
- Time zone offsets for local time calculations
- Template lists (comma-delimited) for filtered dimensions
- Logo (base64) for report headers

**Benefits:**
- Single semantic model serves multiple organizations
- Tenant-specific filtering and branding
- RLS ensures data isolation at user level

---

## Key Patterns & Concepts

### 1. Date Key Pattern (YYYYMMDD Integer)

**Implementation:**
```dax
Date_Key = 10000 * YEAR([Date]) + 100 * MONTH([Date]) + DAY([Date])
```

**Example:** November 18, 2025 → 20251118

**Benefits:**
- Efficient integer comparison (faster than datetime)
- Consistent format across all date tables
- Supports relationships without datetime complexity
- Natural sort order

**Usage:** Fact_User_LogOn_Activities, Fact_User_Audit_Command_Count_By_Day, snapshot tables

### 2. Soft Delete Pattern

**Implementation:**
- IsDeleted bit column in source tables
- Power Query filter: `Table.SelectRows(Source, each [IsDeleted] = false)`

**Benefits:**
- Data retention for audit
- Prevents cascading deletes
- Historical reporting possible

**Usage:** Most dimension and fact tables

### 3. Calculated Columns for Denormalization

**Examples:**
```dax
// Assignments - denormalize WorkTemplate_Name
WorkTemplate_Name = RELATED(Dim_WorkTemplates[Name])

// Assignments - calculate Is_Outstanding
Is_Outstanding = 
VAR IsCompleted = NOT ISBLANK(Assignments[Completed_On])
VAR IsCancelled = Assignments[Is_Cancelled]
RETURN IF(IsCompleted || IsCancelled, FALSE(), TRUE())
```

**Benefits:**
- Avoids complex relationships in visuals
- Improves query performance (pre-calculated)
- Simplifies DAX measures
- Better user experience in report filters

**Trade-offs:**
- Increases model size
- Calculated during refresh (not real-time)

### 4. USERELATIONSHIP for Role-Playing Dimensions

**Example:**
```dax
Assignments by Completion Date = 
CALCULATE(
    COUNTROWS(Assignments),
    USERELATIONSHIP(Assignments[Completed_On_Date_Key], Dim_Date_CompletedOn[Date_Key])
)
```

**Pattern:**
- Multiple relationships from Assignments to date dimensions
- Most relationships inactive to avoid ambiguity
- USERELATIONSHIP activates specific context in measures

**Benefits:**
- Single date dimension for multiple time contexts
- Flexible time intelligence (by FromDate, CompletedOn, FinalisedOn, etc.)
- Reduces table count

### 5. Parameter Tables for Dynamic Selection

**Structure:**
- Column 1: Display name (user-friendly label)
- Column 2: Fields column with NAMEOF() measure references (marked as Parameter)
- Column 3: Hidden sort order column

**Usage in Measures:**
```dax
Dynamic Measure = 
VAR SelectedField = SELECTEDVALUE(Parameter_Table[Fields])
RETURN
SWITCH(
    SelectedField,
    NAMEOF([Measure1]), [Measure1],
    NAMEOF([Measure2]), [Measure2],
    [Measure1]  // Default
)
```

**Benefits:**
- Single visual shows different measures based on slicer
- Reduces report page count
- User-driven analysis

### 6. Bridge Tables for Many-to-Many

**Relative_Dates Example:**
```
Dim_Date_Reference ← Relative_Dates → Dim_Relative_Dates_Type
     (Date_Key)          (Date_Key)            (Type: "Today", 
                        (Relative_Date_Type)    "Last 7 Days", etc.)
```

**Benefits:**
- Single date can map to multiple relative types ("Today" is also "This Month")
- Flexible filtering without complex DAX
- Bidirectional cross-filtering flows filters correctly

### 7. EAV (Entity-Attribute-Value) Pattern

**AssignmentPoint_Attributes Example:**
- Entity: AssignmentPoint_Id
- Attribute: Attribute_Name
- Value: Attribute_Value

**Benefits:**
- Dynamic attributes without schema changes
- Flexible metadata storage
- Supports varying attribute sets per entity

**Trade-offs:**
- More complex queries (unpivot required)
- Less performant than native columns
- Use selectively for truly dynamic attributes

### 8. Semantic Model Metadata via INFO.VIEW.*

**Implementation:**
```dax
Semantic_Model_Tables = INFO.VIEW.TABLES()
Semantic_Model_Columns = INFO.VIEW.COLUMNS()
Semantic_Model_Relationships = INFO.VIEW.RELATIONSHIPS()
Semantic_Model_Measures = INFO.VIEW.MEASURES()
```

**Benefits:**
- Self-documenting semantic model
- Dynamic inventory for governance
- Lineage tracking
- Impact analysis

**Use Cases:**
- Generate data dictionary reports
- Find unused tables/columns
- Relationship documentation
- Measure inventory

### 9. Centralized Measures (_Measures Table)

**Pattern:**
- All measures in single _Measures table
- Organized by displayFolder property
- No data rows (pure measures container)

**DisplayFolder Organization:**
- _Misc, Assignments, Field Measurements, Time Intelligence, Users, Templates, Rosters, KPIs

**Benefits:**
- Easy measure discovery
- Consistent naming conventions
- Simplified deployment
- Better Field List organization

### 10. Tenant-Specific Filtered Dimensions

**Pattern:**
```m
// WorkTemplate_Filtered_1
let
    Source = Dim_Tenant,
    Split = Table.ExpandListColumn(Table.TransformColumns(Source, 
        {{"Template_List_1", Splitter.SplitTextByDelimiter(",", QuoteStyle.Csv)}}), 
        "Template_List_1")
in
    Split
```

**Result:**
- Input: "TemplateA,TemplateB,TemplateC" in Dim_Tenant
- Output: Three rows in WorkTemplate_Filtered_1

**Benefits:**
- Dynamic tenant configuration
- No hard-coded filter lists
- Single semantic model supports multiple tenants

---

## Getting Started Guide

### For Data Engineers

**1. Understanding the Source Data:**
- Review TMDL files in `Standard/Obzervr - Data Cube.SemanticModel/definition/`
- Start with `relationships.tmdl` to understand data flow
- Review `tables/*.tmdl` for column definitions and Power Query/DAX logic

**2. Adding New Tables:**
- Determine ERD grouping (Assignment Core, Date, Field Measurements, etc.)
- Create TMDL file with table definition, columns, relationships
- Update appropriate ERD markdown with table inventory and relationships
- Generate individual table documentation in `tables/` folder
- Update this ERD_Overview.md with new table count

**3. Modifying Existing Tables:**
- Update TMDL file with changes
- Regenerate affected ERD documentation (see README.md for AI prompts)
- Update individual table documentation
- Document changes in Change History section of affected files

**4. Understanding Relationships:**
- Review relationship section of relevant ERD
- Check `relationships.tmdl` for relationship IDs and cardinality
- Understand active vs inactive relationships
- Test relationship behavior in Power BI Desktop

**5. Best Practices:**
- Follow existing naming conventions (TitleCase for dimensions, snake_case for columns)
- Document all calculated columns and measures
- Use soft delete pattern (IsDeleted) instead of hard deletes
- Apply tenant filtering (AllTenants parameter) to all queries
- Test RLS before deployment

### For Report Developers

**1. Finding Tables:**
- Start with ERD_Overview.md (this document) to understand functional areas
- Navigate to specific ERD for detailed table information
- Review Mermaid diagram for visual relationship understanding
- Check "Common DAX Query Patterns" section for code examples

**2. Understanding Relationships:**
- Review ERD relationship sections for cardinality and cross-filtering
- Inactive relationships require USERELATIONSHIP in DAX measures
- Bridge tables enable many-to-many filtering
- Role-playing dimensions need parameter tables for dynamic selection

**3. Writing DAX Measures:**
- Start with examples in ERD "Common DAX Query Patterns" sections
- Use CALCULATE for context transition
- Use USERELATIONSHIP for inactive relationships
- Use SELECTEDVALUE for parameter tables
- Reference _Measures table for existing measures to avoid duplication

**4. Time Intelligence:**
- Use Dim_Date_Reference[Date] for DATESYTD, DATESINPERIOD, etc.
- Use role-playing date dimensions for different time contexts
- Use Relative_Dates for flexible date filtering (Last 7 Days, This Month)
- Use Parameter_Referenc_Date_Type to let users switch date contexts

**5. Common Patterns:**
```dax
// Count assignments by status
Assignment Count by Status = 
CALCULATE(
    COUNTROWS(Assignments),
    Dim_Assignment_Status[Status_Name] = "Active"
)

// Use role-playing dimension
Assignments Completed This Month = 
CALCULATE(
    COUNTROWS(Assignments),
    USERELATIONSHIP(Assignments[Completed_On_Date_Key], Dim_Date_CompletedOn[Date_Key]),
    Dim_Date_CompletedOn[Year_Month] = SELECTEDVALUE(Dim_Date_Reference[Year_Month])
)

// Use bridge table for relative dates
Assignments Last 7 Days = 
CALCULATE(
    COUNTROWS(Assignments),
    USERELATIONSHIP(Assignments[From_Date_Key], Relative_Dates[Date_Key]),
    Dim_Relative_Dates_Type[Type] = "Last 7 Days"
)

// Use parameter table
Dynamic Assignment Count = 
VAR SelectedStatus = SELECTEDVALUE(Parameter_Status[Status_Value])
RETURN
CALCULATE(
    COUNTROWS(Assignments),
    Dim_Assignment_Status[Status_Name] = SelectedStatus
)
```

### For Data Architects

**1. Model Assessment:**
- Review ERD_Overview.md for architecture patterns
- Check Cross-Reference Matrix for table relationships across ERDs
- Analyze Semantic_Model_Relationships table for relationship inventory
- Review relationship count per table for potential ambiguity

**2. Performance Optimization:**
- Review calculated columns vs measures trade-offs
- Consider aggregation tables for large fact tables
- Evaluate incremental refresh candidates (large tables with datetime filter)
- Review bidirectional cross-filtering usage (minimize for performance)

**3. Governance:**
- Use Semantic_Model_* tables for data dictionary generation
- Review table/column descriptions for completeness
- Check lineageTags for impact analysis
- Monitor table row counts via Semantic_Model_Tables

**4. Design Patterns:**
- Star schema for fact tables (Assignments, Fact_Rosters)
- Snowflake for complex hierarchies (Dim_AssignmentPoints, Dim_Fragments)
- Role-playing dimensions for date/user contexts
- Bridge tables for many-to-many (Relative_Dates, Assignment_Tags)
- Parameter tables for dynamic selection
- Calculated tables for denormalization

**5. Multi-Tenancy:**
- Review Dim_Tenant configuration
- Check RLS implementation in RLS_* tables
- Verify tenant filtering in all Power Query queries
- Test RLS with USERPRINCIPALNAME()

### For Business Analysts

**1. Understanding the Data:**
- Start with ERD #1 (Assignment Core) to understand work order lifecycle
- Review ERD #2 (Date Dimensions) for time-based analysis options
- Check ERD #5 (User & Security) for user/team reporting
- Review ERD #8 (Parameters) for available report controls

**2. Common Analysis Patterns:**

**Assignment Status Funnel:**
- Use Assignments table with Dim_Assignment_Status
- Filter by FromDate using Dim_Date_FromDate
- Drill down by AssignmentPoint hierarchy (Area → Location → Point)

**User Productivity:**
- Use Assignments with Dim_Users_Completed_By (role-playing dimension)
- Count assignments by CompletedOn date
- Compare across teams using Team_Users bridge table

**Time Series Analysis:**
- Use Relative_Dates for flexible date ranges (Last 30 Days, This Quarter)
- Use USERELATIONSHIP for different date contexts (FromDate vs CompletedOn)
- Use Parameter_Referenc_Date_Type to let users switch contexts

**Template Usage:**
- Use Assignments with Dim_WorkTemplates
- Filter by Dim_Template_Groups for category analysis
- Review fragment usage via Fact_Fragment_Details

**3. Report Parameters:**
- Parameter_Referenc_Date_Type: Switch between FromDate, CompletedOn, FinalisedOn
- Parameter_Asset_Hours_Type: Select Actual vs Estimated hours/duration/downtime
- Parameter_Show_Cumulative: Toggle cumulative vs period values
- Dim_Is_* tables: User-friendly boolean filters (Completed, Outstanding, etc.)

---

## Cross-Reference Matrix

This matrix shows which tables appear in multiple ERD documents, indicating cross-functional relationships.

| Table | Primary ERD | Secondary ERDs | Usage |
|-------|-------------|----------------|-------|
| **Assignments** | ERD #1 | ERD #4, #7 | Core fact table referenced by snapshots and audit |
| **Dim_Date_Reference** | ERD #2 | ERD #1, #3, #4, #7 | Master date dimension used across all time-based analysis |
| **Dim_User_Reference** | ERD #5 | ERD #1, #7 | Master user dimension for assignment ownership and audit |
| **Dim_AssignmentPoints** | ERD #1 | ERD #3, #7 | Location hierarchy for assignments, time series, and rosters |
| **Dim_Tenant** | ERD #5 | All ERDs | Multi-tenancy support across all tables |
| **Dim_WorkTemplates** | ERD #6 | ERD #1 | Template definitions linked to assignments |
| **Dim_Teams** | ERD #5 | ERD #7 | Team dimension for user membership and worklist views |
| **TimeSeries** | ERD #3 | ERD #8 | Time series dimension filtered by tenant lists |
| **Dim_Shifts** | ERD #2 | ERD #7 | Shift dimension for date tables and roster facts |
| **Assignment_FieldMeasurement_Exceptions** | ERD #4 | ERD #7, #8 | Exceptions linked to entity contents and resolution status |
| **Dim_Worklist_Views** | ERD #6 | ERD #7 | Worklist configuration for view-team mapping and columns |

### Key Observations:

1. **Assignments** is the central fact table with relationships to 6 of 8 ERDs
2. **Dim_Date_Reference** is the most widely used dimension (5 of 8 ERDs)
3. **Dim_Tenant** provides multi-tenancy foundation across all ERDs
4. **Role-playing dimensions** (Date, User) appear in multiple ERDs under different contexts
5. **Bridge tables** connect ERDs (e.g., Relative_Dates bridges ERD #2 to ERD #1 via Assignments)

---

## Best Practices

### For DAX Development

**1. Use CALCULATE for Context Transition:**
```dax
// Good
Total Assignments = CALCULATE(COUNTROWS(Assignments))

// Avoid
Total Assignments = COUNTROWS(Assignments)  // May give incorrect results in certain contexts
```

**2. Activate Inactive Relationships with USERELATIONSHIP:**
```dax
// Correct way to use role-playing dimension
Completed This Month = 
CALCULATE(
    COUNTROWS(Assignments),
    USERELATIONSHIP(Assignments[Completed_On_Date_Key], Dim_Date_CompletedOn[Date_Key]),
    Dim_Date_CompletedOn[Year_Month] = SELECTEDVALUE(Dim_Date_Reference[Year_Month])
)
```

**3. Store Measures in _Measures Table:**
- All measures in single _Measures table
- Use displayFolder for organization
- Avoid distributing measures across dimension/fact tables

**4. Prefer Measures Over Calculated Columns (When Possible):**
- Calculated columns computed at refresh time (increases model size)
- Measures computed at query time (better for dynamic calculations)
- Use calculated columns for denormalization and attribute flags

**5. Handle BLANK Values:**
```dax
// Good - handles blank
Safe Division = DIVIDE([Numerator], [Denominator], 0)

// Avoid - may error on blank
Unsafe Division = [Numerator] / [Denominator]
```

### For Relationship Management

**1. Minimize Bidirectional Cross-Filtering:**
- Use only when necessary (e.g., bridge tables)
- Can cause performance issues and ambiguity
- Most relationships should be single direction (dimension → fact)

**2. Manage Inactive Relationships:**
- Use for role-playing dimensions
- Document in ERD which relationships are inactive and why
- Always use USERELATIONSHIP to activate in DAX

**3. Avoid Circular Dependencies:**
- Review relationship paths before adding new relationships
- Use Semantic_Model_Relationships table to analyze relationship graph
- Consider using calculated columns instead of additional relationships

**4. Document Relationship Purpose:**
- Add descriptions to relationships in TMDL
- Document in ERD Relationship Details section
- Explain cardinality choices (many-to-many requires justification)

### For Model Maintenance

**1. Keep Documentation in Sync:**
- Update ERD documentation when TMDL files change
- Use AI prompts in README.md for regeneration
- Update Change History in affected ERD files

**2. Use Consistent Naming Conventions:**
- **Tables**: TitleCase (e.g., Dim_AssignmentPoints)
- **Columns**: snake_case (e.g., Assignment_Id)
- **Measures**: Space-separated with prefix (e.g., ASGT - Total Count)
- **Parameters**: Parameter_ prefix
- **Lookups**: Lkp_ prefix
- **Boolean Helpers**: Dim_Is_ prefix

**3. Version Control:**
- Use Version_Change_History table to track changes
- Document major changes in ERD Change History sections
- Tag releases in source control

**4. Test Before Deployment:**
- Validate all relationships in Power BI Desktop
- Test RLS with different user contexts
- Verify calculated columns and measures
- Check data refresh times

### For Performance

**1. Use Integer Date Keys:**
- YYYYMMDD format (e.g., 20251118)
- Faster than datetime joins
- Consistent across all date tables

**2. Consider Aggregation Tables:**
- For large fact tables (> 10M rows)
- Pre-aggregate by common dimensions
- Use aggregation management in Power BI

**3. Implement Incremental Refresh:**
- For large fact tables with datetime filter
- 2-5 year rolling window typical
- Historical partitions compressed

**4. Minimize Calculated Columns:**
- Use when denormalization necessary
- Prefer measures for dynamic calculations
- Monitor model size impact

**5. Review Query Performance:**
- Use Performance Analyzer in Power BI Desktop
- Optimize slow DAX measures
- Consider star schema denormalization for complex snowflakes

---

## Glossary

### Table Prefixes

| Prefix | Meaning | Example | Description |
|--------|---------|---------|-------------|
| Dim_ | Dimension | Dim_AssignmentPoints | Dimension table with attributes for filtering/grouping |
| Fact_ | Fact | Fact_User_LogOn_Activities | Fact table with measures and foreign keys |
| Lkp_ | Lookup | Lkp_Shift_Duration | Static lookup/reference table |
| Parameter_ | Parameter | Parameter_Asset_Hours_Type | Dynamic parameter/slicer table |
| Semantic_Model_ | Metadata | Semantic_Model_Tables | Semantic model metadata table |
| RLS_ | Row-Level Security | RLS_Roles | RLS support table |
| *_Filtered_* | Filtered | WorkTemplate_Filtered_1 | Tenant-filtered dimension |

### Common Terms

**Assignment**: Core entity representing work orders, defects, prestarts, inspections, or other trackable work items

**AssignmentPoint**: Hierarchical location/asset dimension (Area → Location → Point) representing where work is performed

**Bridge Table**: Many-to-many relationship table connecting two dimensions (e.g., Relative_Dates, Assignment_Tags)

**Calculated Column**: DAX column computed at refresh time and stored in the model

**Calculated Table**: DAX table computed from other tables at refresh time

**Date Key**: Integer date representation in YYYYMMDD format (e.g., 20251118 for November 18, 2025)

**DisplayFolder**: Property organizing measures/columns into folders in the Power BI Field List

**EAV Pattern**: Entity-Attribute-Value pattern for dynamic attributes (e.g., AssignmentPoint_Attributes)

**Fragment**: Template component in 3-level hierarchy (Groups → Sections → Fields)

**Incremental Refresh**: Refresh strategy loading only recent data, retaining historical partitions

**Inactive Relationship**: Relationship not used by default, activated via USERELATIONSHIP in DAX

**LineageTag**: GUID tracking column/table lineage across model versions

**Multi-Tenancy**: Architecture supporting multiple organizations (tenants) in single semantic model

**Parameter Table**: Table enabling dynamic measure/dimension selection in reports (field parameter pattern)

**RLS**: Row-Level Security - user-based data access control via DAX filters

**Role-Playing Dimension**: Dimension used in multiple contexts (e.g., Dim_Date_Reference for FromDate, CompletedOn, FinalisedOn)

**Semantic Model**: Power BI term for data model/tabular model (formerly "dataset")

**Soft Delete**: Pattern using IsDeleted flag instead of physical deletion

**Snapshot Table**: Table capturing point-in-time state for historical analysis (e.g., Assignment_Details_Snapshot)

**Star Schema**: Fact table surrounded by denormalized dimension tables

**Snowflake Schema**: Fact table with normalized dimension hierarchies (multiple related dimension tables)

**TMDL**: Tabular Model Definition Language - source format for semantic model metadata

**Time Series (TSFM)**: Time Series Field Measurements - equipment/asset data collection framework with Groups, Series, and Measurements

**USERELATIONSHIP**: DAX function activating inactive relationships in measure context

---

## Document Maintenance

**Last Updated:** November 18, 2025

**Update Frequency:** As needed when ERD documents change

**Maintenance Process:**
1. Review individual ERD documents for changes
2. Update ERD Catalog section with new table counts
3. Update Complete Table Inventory with new tables
4. Update Cross-Reference Matrix if new cross-ERD relationships added
5. Update glossary with new terms
6. Regenerate using AI prompt (see README.md)

**AI Regeneration Prompt:**
```
Review all 8 ERD documents in Docs/Power BI Datacube/ERDs/ and regenerate the ERD_Overview.md document 
with updated table counts, catalog summaries, and cross-reference matrix. Maintain the existing structure 
including Introduction, ERD Catalog, Table Inventory, Architecture, Patterns, Getting Started, Cross-Reference, 
Best Practices, and Glossary sections.
```

---

**End of ERD Overview**

For detailed information on specific ERDs, navigate to the individual ERD markdown files in the `ERDs/` folder.
