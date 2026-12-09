# powerapps-helpdesk-ticketing-system
## Data Model & Architecture

The database uses a 4-table relational schema in Microsoft Dataverse connected via one-to-many (`1:N`) lookup relationships:

```mermaid
erDiagram
    HD_EMPLOYEES ||--o{ HD_TICKETS : "raises (Requestor)"
    HD_SUPPORT_AGENTS ||--o{ HD_TICKETS : "resolves (Assigned To)"
    HD_TICKET_CATEGORIES ||--o{ HD_TICKETS : "classifies (Category)"

    HD_EMPLOYEES {
        string EmployeeName
        email Email
        string Department
        string JobTitle
        phone PhoneNumber
    }
    HD_SUPPORT_AGENTS {
        string AgentName
        email Email
        string AgentID
        string Team
    }
    HD_TICKET_CATEGORIES {
        string CategoryName
        text Description
    }
    HD_TICKETS {
        string Title
        text Description
        choice Status
        choice Priority
        choice Source
        date ResolvedOn
        lookup HDEmployee
        lookup HDSupportAgent
        lookup HDTicketCategory
    }
