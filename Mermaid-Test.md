```mermaid
erDiagram
    DimUsers ||--o{ FactAuditCommandCountSnapshotHourly : "executes_commands"
    DimUsers ||--o{ FactAuditsUserAssignment : "performs_actions"
    DimAssignments ||--o{ FactAuditsUserAssignment : "affected_by_action"
    
    DimUsers {
        uniqueidentifier TenantId PK "Multi-tenant partition"
        uniqueidentifier Id PK "Primary key"
        uniqueidentifier UserId "User identifier"
        nvarchar Email "Email address"
        nvarchar FullName "Display name"
        nvarchar Role "User role"
        bit IsActive "Active flag"
        nvarchar Department "Department"
        nvarchar Organisation "Organisation"
    }
    
    DimAssignments {
        uniqueidentifier TenantId PK "Multi-tenant partition"
        uniqueidentifier Id PK "Primary key"
        nvarchar AssignmentCode "Human-readable code"
        nvarchar AssignmentTitle "Display title"
        int Status FK "Status code"
        datetimeoffset CreatedDate "Record created"
    }
    
    FactAuditCommandCountSnapshotHourly {
        uniqueidentifier TenantId PK "Multi-tenant partition"
        uniqueidentifier UserId FK "User executing commands"
        nvarchar CommandName "Command/action name"
        int Count "Execution count"
        datetimeoffset SnapshotTimestamp PK "Hourly snapshot time"
        rowversion PagingId "Paging token"
        datetime2 LastLoaded "ETL load timestamp"
    }
    
    FactAuditsUserAssignment {
        uniqueidentifier Id PK "Primary key"
        uniqueidentifier TenantId PK "Multi-tenant partition"
        uniqueidentifier UserId FK "User who acted"
        nvarchar CommandName "Command executed"
        uniqueidentifier AssignmentId FK "Assignment affected"
        datetime FiredTimestamp "Action timestamp"
        datetime2 LastUpdated "Record updated"
        rowversion PagingId "Paging token"
    }
```