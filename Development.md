# Development Guide

## Recommended Build Order

1. Define the database schema and authorization relationships.
2. Implement parent and teacher authentication.
3. Add child records without student accounts.
4. Add parent child and teacher child relationships.
5. Build protected backend APIs.
6. Build messaging and the dashboard.
7. Add calendar, grades, and reports.
8. Add transportation integration when a reliable data source is available.
9. Add AI after authorization and data access are reliable.
10. Add smartwatch features only after permissions and data sources are defined.
11. Test unauthorized access, especially attempts to view another child’s records.
12. Configure deployment and production security.

## Technology Stack

```text
Frontend: [To be defined]
Backend: [To be defined]
Database: [To be defined]
Authentication: [To be defined]
AI provider or model: [To be defined]
Map or transportation service: [Optional, to be defined]
Smartwatch integration: [Optional, to be defined]
Deployment: [To be defined]
```

## Environment Variables

```env
APP_ENV=
APP_PORT=
DATABASE_URL=
AUTH_SECRET=
AI_API_KEY=
MAP_API_KEY=
SMARTWATCH_API_KEY=
```

Never commit real credentials or secrets.

## Current Limitations

Live bus tracking, arrival estimates, smartwatch data, financial tracking, health data, and AI quality depend on reliable integrations and complete authorized data.

## Future Improvements

Possible improvements include real-time messaging, richer academic charts, better notifications, school-system integrations, accessibility, multilingual support, audit trails, and data export controls.