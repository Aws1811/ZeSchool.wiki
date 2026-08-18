# System Architecture

## Main Components

| Component | Responsibility |
|---|---|
| **Frontend** | Provides authentication, dashboard, messaging, calendar, bus/map, grades, reports, AI, and smartwatch interfaces. |
| **Backend API** | Handles authentication, authorization, validation, business logic, database access, and external integrations. |
| **Database** | Stores users, profiles, children, relationships, messages, grades, reports, events, transportation, AI records, and optional device data. |
| **AI Service** | Receives limited authorized context and returns advisory results. |
| **External Services** | May provide maps, transportation data, or smartwatch information. |

## Suggested Data Entities

`Users`, `Parents`, `Teachers`, `Children`, `ParentChild`, `TeacherChild`, `Conversations`, `Messages`, `Grades`, `Reports`, `CalendarEvents`, `BusRoutes`, `Locations`, `AIAnalysisRecords`, `SmartwatchDevices`, `Purchases`, `Balances`, and `HealthData`.

The `Children` entity must not contain login credentials.

## Backend Trust Boundary

The backend is responsible for verifying:

- User identity.
- User role.
- Parent child relationships.
- Teacher assignments or academic relationships.
- Conversation membership.
- Resource ownership and sensitivity.

Frontend controls may hide unavailable actions, but the backend must enforce all permissions.

## API Areas

The backend may provide APIs for authentication, authorized children, conversations, calendar events, grades, reports, transportation, AI analysis, and optional smartwatch data.