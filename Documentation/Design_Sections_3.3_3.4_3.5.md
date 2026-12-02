# Design Sections 3.3, 3.4, and 3.5

## 3.3 Components and Layers

The system follows a layered design inside the API service.

| Layer / Component | Repository Folder | Responsibility | May Depend On |
|---|---|---|---|
| Routers (API) | Not implemented | Handles HTTP requests, validation, and authentication checks | Services |
| Services | Not implemented | Handles business rules and application logic | Repositories |
| Repositories | Not implemented | Handles database access | Database Models |

Dependency Rule:
Routers depend only on Services, Services depend only on Repositories, and Routers never call Repositories directly.

## 3.4 Requirements-to-Design Traceability

| Use Case / FR | Component(s) | Endpoint(s) | Tables / Entities | Test ID(s) |
|---|---|---|---|---|
| UC-01 / FR-01, FR-02, FR-03 | RequestService | POST /api/v1/session-requests | session_requests | Planned |
| UC-02 / FR-02, FR-03 | RequestService | Not implemented | session_requests | Planned |
| UC-03 / FR-04, FR-05 | SessionService, RatingService | Not implemented | sessions, ratings | Planned |

## 3.5 Business-Rule Enforcement

| Rule | Value | Enforced In | Error Code |
|---|---|---|---|
| BR-01 No overlapping confirmed sessions for a tutor | N/A | SessionService.confirm | SESSION_CONFLICT |
| BR-02 Tutor verified for the subject before accepting | N/A | RequestService.accept | TUTOR_NOT_VERIFIED |
| BR-03 Seeker weekly hour limit (rolling 7 days) | 5 hours | RequestService.create | WEEKLY_LIMIT_EXCEEDED |
| BR-04 Minimum notice before start | 2 hours | RequestService.create | TOO_LATE |
| BR-05 Session length | 30 to 120 minutes | RequestService.create | INVALID_DURATION |
| BR-06 Timely vs late cancellation | 4 hours | SessionService.cancel | None - cancellation is flagged late |
| BR-07 Audit entry for every state-changing or policy action | N/A | AuditService, same transaction as the action | None |
