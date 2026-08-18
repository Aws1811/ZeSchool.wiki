# Security and AI

## Security Requirements

The platform may contain sensitive information about children. It should use:

- Secure authentication and password hashing.
- Role-based access control.
- Server-side authorization on every protected request.
- Parent child and teacher child relationship checks.
- Input validation and sanitization.
- Secure sessions or tokens.
- Protected API endpoints.
- Secure transport in deployed environments.
- Careful logging that avoids sensitive data.

Financial, health, location, and academic information require additional safeguards.

## Data Access Rule

Every child-related request must verify authorization before data is read, changed, summarized, or sent to an external service.

## AI Request Flow

1. A parent or teacher submits a question.
2. The backend authenticates the user and checks access to the child.
3. The backend retrieves only the data needed for the request.
4. Limited context is sent to the configured AI service.
5. The result is validated and returned to the authorized user.

## AI Boundaries

AI may summarize reports, explain academic information, analyze trends, summarize messages, and provide recommendations.

AI must not:

- Bypass authorization.
- Invent missing facts.
- Override official records.
- Expose unrelated child information.
- Make final decisions for parents or teachers.

AI results are advisory. Human users remain responsible for decisions and actions.

## Secrets

Keep API keys and credentials out of the frontend, source code, screenshots, logs, and public wiki pages.