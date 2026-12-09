# MarketPulse — System Architecture

## 1. System Overview

MarketPulse is a multi-role B2B sales and marketing intelligence platform. It centralizes target-company records, contacts, sales leads, website engagement events, buying-intent scores, marketing campaigns, follow-up tasks, notifications, and business analytics.

The primary architecture follows the MERN stack required by the project specification:

- **Frontend:** React.js, JavaScript, React Router, Axios, Tailwind CSS or Bootstrap, Recharts or Chart.js.
- **Backend:** Node.js, Express.js, REST APIs, Mongoose, JWT, bcrypt, Socket.IO.
- **Database:** MongoDB.
- **Supporting tools:** Git/GitHub, Postman, and Multer where file uploads are needed.

The system has three logical applications:

1. **MarketPulse Web App:** authenticated workspace for administrators, sales managers, sales representatives, and marketing managers.
2. **MarketPulse API:** authentication, authorization, business operations, scoring, analytics, and notification services.
3. **Demonstration ERP Website:** a public fictional jewellery-ERP website that emits visitor activity events to the MarketPulse API.

The demonstration website is a separate frontend surface because visitor tracking must work independently of the authenticated workspace.

## 2. Architecture Principles

- Separate presentation, routing, business logic, persistence, and infrastructure concerns.
- Enforce authentication and authorization on the backend; frontend route guards are only a usability layer.
- Keep business rules such as intent scoring and lead conversion on the server.
- Use MongoDB references for relationships between major business entities.
- Use server-side filtering, sorting, and pagination for list endpoints.
- Make activity ingestion idempotent so retries do not inflate intent scores.
- Derive dashboard metrics from persisted records rather than hardcoded frontend values.
- Scope records and analytics according to the authenticated user's role and assignments.
- Keep optional AI functionality isolated so core workflows remain usable without an LLM provider.
- Store credentials and environment-specific configuration outside source control.

## 3. High-Level System Context

```mermaid
flowchart LR
    A[Admin] --> W[MarketPulse React App]
    SM[Sales Manager] --> W
    SR[Sales Representative] --> W
    MM[Marketing Manager] --> W
    V[ERP Website Visitor] --> D[Demonstration ERP Website]
    D -->|Activity events| API[Express REST API]
    W -->|HTTPS REST requests| API
    W <-->|Socket.IO| API
    API --> S[Application Services]
    S --> M[(MongoDB)]
    S --> N[Notification Service]
    S --> I[Intent Scoring Service]
    S --> AN[Analytics Service]
    N -->|Persist| M
    N -->|Real-time events| W
```

The React workspace and demonstration website communicate with the same backend API but have different access patterns. Workspace APIs require authenticated users. The activity-ingestion endpoint accepts events from the demonstration website and validates its payload and visitor/session identity.

## 4. Recommended Repository Structure

The following is the proposed structure for the project. It is an architecture target, not a claim that these source files already exist.

```text
marketpulse/
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── app/
│   │   │   ├── App.jsx
│   │   │   ├── router.jsx
│   │   │   └── providers/
│   │   ├── assets/
│   │   ├── components/
│   │   │   ├── common/
│   │   │   ├── forms/
│   │   │   ├── tables/
│   │   │   ├── charts/
│   │   │   └── layout/
│   │   ├── features/
│   │   │   ├── auth/
│   │   │   ├── dashboard/
│   │   │   ├── companies/
│   │   │   ├── contacts/
│   │   │   ├── leads/
│   │   │   ├── activities/
│   │   │   ├── campaigns/
│   │   │   ├── tasks/
│   │   │   ├── notifications/
│   │   │   └── users/
│   │   ├── hooks/
│   │   ├── services/
│   │   │   ├── apiClient.js
│   │   │   └── socketClient.js
│   │   ├── utils/
│   │   ├── styles/
│   │   └── main.jsx
│   ├── .env.example
│   └── package.json
│
├── backend/
│   ├── src/
│   │   ├── config/
│   │   │   ├── database.js
│   │   │   ├── env.js
│   │   │   └── socket.js
│   │   ├── models/
│   │   │   ├── User.js
│   │   │   ├── Company.js
│   │   │   ├── Contact.js
│   │   │   ├── Lead.js
│   │   │   ├── Activity.js
│   │   │   ├── Campaign.js
│   │   │   ├── CampaignAccount.js
│   │   │   ├── Task.js
│   │   │   └── Notification.js
│   │   ├── routes/
│   │   ├── controllers/
│   │   ├── services/
│   │   │   ├── auth.service.js
│   │   │   ├── intentScoring.service.js
│   │   │   ├── activity.service.js
│   │   │   ├── campaign.service.js
│   │   │   ├── analytics.service.js
│   │   │   ├── task.service.js
│   │   │   └── notification.service.js
│   │   ├── middleware/
│   │   │   ├── authenticate.js
│   │   │   ├── authorize.js
│   │   │   ├── validateRequest.js
│   │   │   ├── errorHandler.js
│   │   │   └── notFound.js
│   │   ├── validators/
│   │   ├── sockets/
│   │   ├── utils/
│   │   ├── constants/
│   │   ├── app.js
│   │   └── server.js
│   ├── tests/
│   │   ├── unit/
│   │   └── integration/
│   ├── .env.example
│   └── package.json
│
├── demo-website/
│   ├── public/
│   │   └── brochure/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   │   ├── Home.jsx
│   │   │   ├── Product.jsx
│   │   │   ├── Pricing.jsx
│   │   │   ├── About.jsx
│   │   │   └── Contact.jsx
│   │   ├── services/
│   │   │   └── tracking.js
│   │   ├── hooks/
│   │   └── App.jsx
│   ├── .env.example
│   └── package.json
│
├── docs/
│   ├── database-design.md
│   └── api-reference.md
├── .gitignore
└── README.md
```

### 4.1 Frontend Responsibilities

- `app/`: application bootstrap, route definitions, and shared providers.
- `components/common/`: reusable buttons, modals, badges, loaders, alerts, and empty states.
- `components/tables/`: reusable data tables with sorting, pagination, and loading/error states.
- `components/charts/`: reusable chart wrappers and metric cards.
- `features/`: domain-specific pages, components, and feature logic. Each feature owns its UI and feature-level hooks.
- `services/apiClient.js`: centralized Axios instance, API base URL, request configuration, and response error handling.
- `services/socketClient.js`: authenticated Socket.IO client lifecycle and event subscriptions.
- `hooks/`: reusable hooks that are not specific to one feature.
- `utils/`: formatting, date, and other pure frontend helpers.

Frontend components must not implement authoritative intent-score calculations, permission checks, or campaign-targeting rules. Those rules belong to the backend.

### 4.2 Backend Responsibilities

- `config/`: database connection, environment validation, and Socket.IO initialization.
- `models/`: Mongoose schemas, indexes, references, and persistence-level validation.
- `routes/`: HTTP method and URL mapping; routes should remain thin.
- `controllers/`: translate HTTP requests into service calls and format HTTP responses.
- `services/`: business workflows, database operations, scoring, analytics, and notifications.
- `middleware/`: authentication, role authorization, request validation, not-found handling, and centralized errors.
- `validators/`: request schemas and field-level validation rules.
- `sockets/`: authenticated socket connection handling and room/event registration.
- `utils/`: shared backend helpers that do not own domain workflows.
- `tests/`: unit and integration tests.

Business logic must not be duplicated between route handlers and controllers. Controllers should delegate domain operations to services.

### 4.3 Demonstration Website Responsibilities

- Provide homepage, product, pricing, about, and contact pages.
- Provide a brochure download action.
- Generate or retain a visitor identifier and session identifier for the educational tracking flow.
- Send page-view, download, repeated-visit, and enquiry events to the backend.
- Support the demonstration form that associates a visitor with a simulated company.
- Never send private workspace JWTs or administrator credentials from this public website.

## 5. Backend Request Lifecycle

For authenticated workspace requests:

1. Express receives the HTTP request.
2. Request parsing, CORS, and security middleware run.
3. Authentication middleware validates the JWT and loads the user's identity and role.
4. Authorization middleware checks the required permission and resource scope.
5. Request validation checks parameters, query values, and body fields.
6. The route invokes its controller.
7. The controller calls the relevant service.
8. The service performs business logic and Mongoose operations.
9. The controller returns a consistent HTTP response.
10. Errors are passed to centralized error middleware.

For public demonstration activity ingestion, the API uses a dedicated validation path. It validates the event type, allowed metadata, visitor/session identifiers, and configured origin or demo-site token where applicable. It does not treat a visitor identifier as proof of a real-world person's identity.

## 6. Role-Based Access Control

The application defines four roles. Every protected backend endpoint must enforce role permissions. Resource ownership and assignment constraints must also be checked where applicable.

| Capability | Admin | Sales Manager | Sales Representative | Marketing Manager |
|---|---|---|---|---|
| Manage users and roles | Full | No | No | No |
| View all companies | Yes | Yes | Assigned scope | Yes |
| Create/update companies | Yes | Yes | Assigned scope, subject to policy | View/selection |
| Assign representatives | Yes | Yes | No | No |
| View team leads | Yes | Yes | Assigned leads | Read-only campaign context |
| Update lead status and notes | Yes | Yes | Assigned leads | No |
| Manage campaigns | Yes | View | No | Yes |
| View campaign analytics | Yes | Relevant sales view | No | Yes |
| Manage own follow-up tasks | Yes | Yes | Yes | Yes |
| View application-wide analytics | Yes | Sales scope | Personal scope | Marketing scope |
| Manage system settings | Yes | No | No | No |

The table is the proposed permission baseline. Resource-level rules must be enforced in service methods as well as route middleware. For example, a sales representative must not update a lead merely by guessing another lead's MongoDB ID.

Recommended authorization implementation:

- `authenticate`: verify JWT signature and expiry; attach a minimal user identity to the request.
- `authorize(...roles)`: reject users whose role is not permitted for the operation.
- Service-level scope checks: enforce assigned-company, assigned-lead, team, and campaign ownership rules.
- Default deny: endpoints are private unless explicitly designed as public.
- Never trust a role, user ID, or assignment value supplied by the browser when it conflicts with the authenticated identity.

## 7. Database Architecture

MongoDB stores the platform's operational data. The nine collections below correspond to the collections required by the problem statement.

### 7.1 Collection Relationships

```mermaid
erDiagram
    USERS ||--o{ LEADS : assigned_to
    USERS ||--o{ TASKS : assigned_to
    USERS ||--o{ NOTIFICATIONS : receives
    USERS ||--o{ CAMPAIGNS : creates
    COMPANIES ||--o{ CONTACTS : has
    COMPANIES ||--o{ LEADS : has
    COMPANIES ||--o{ ACTIVITIES : generates
    COMPANIES ||--o{ CAMPAIGN_ACCOUNTS : targeted_by
    CAMPAIGNS ||--o{ CAMPAIGN_ACCOUNTS : includes
    CONTACTS ||--o{ LEADS : associated_with
    LEADS ||--o{ TASKS : followed_up_by
    COMPANIES ||--o{ TASKS : related_to
```

### 7.2 Users

Purpose: store application identities and access roles.

Recommended fields:

- `_id`: MongoDB ObjectId.
- `name`: required display name.
- `email`: required, unique, normalized.
- `passwordHash`: bcrypt hash; never store plaintext passwords.
- `role`: `admin`, `sales_manager`, `sales_rep`, or `marketing_manager`.
- `isActive`: account activation status.
- `createdAt`, `updatedAt`: timestamps.

Recommended indexes: unique index on normalized email; index on role and active status.

### 7.3 Companies

Purpose: store target business accounts and their current buying-intent summary.

Recommended fields:

- `name`, `website`, `industry`, `location.city`, `location.country`.
- `employeeCount`, `annualRevenue`, `companySize`.
- `status`: `prospect`, `customer`, or `inactive`.
- `intentScore`: integer from 0 to 100, maintained by the backend.
- `intentClassification`: `low`, `medium`, or `high`.
- `assignedTo`: optional User reference for account ownership.
- `createdBy`: User reference.
- timestamps.

Recommended indexes: normalized-name search strategy; compound indexes for industry, location, company size, and status; index on intent score and revenue.

### 7.4 Contacts

Purpose: store people associated with a company.

Recommended fields: `firstName`, `lastName`, `email`, `phone`, `designation`, `company` (Company reference), and timestamps.

Recommended indexes: company reference; normalized email where uniqueness rules are appropriate.

### 7.5 Leads

Purpose: represent a sales opportunity associated with a company and, where available, a contact.

Recommended fields:

- `company`: required Company reference.
- `contact`: optional Contact reference.
- `title` or `source`: short lead descriptor and origin.
- `assignedTo`: User reference for the sales representative.
- `status`: `new`, `contacted`, `qualified`, `proposal`, `negotiation`, `converted`, or `lost`.
- `estimatedValue`: optional numeric opportunity value used in pipeline reporting.
- `notes`: structured notes or a separately managed note history.
- `createdBy`, `convertedAt`, timestamps.

Recommended indexes: company, assigned user, status, and compound assigned-user/status filters.

### 7.6 Activities

Purpose: persist visitor engagement events and provide an auditable activity timeline.

Recommended fields:

- `company`: optional Company reference until a demonstration identity is associated.
- `visitorId`: pseudonymous demonstration visitor identifier.
- `sessionId`: session identifier.
- `eventType`: `homepage_visit`, `product_page_visit`, `pricing_page_visit`, `brochure_download`, `contact_form_submission`, or `repeated_visit`.
- `page`: page path or page key.
- `eventKey`: unique event idempotency key.
- `metadata`: allowlisted event-specific values.
- `occurredAt`: event timestamp.
- timestamps.

Recommended indexes: unique `eventKey`; compound company/occurredAt; visitorId/sessionId; eventType/occurredAt.

Do not store unnecessary personal or sensitive visitor information. The educational implementation must use simulated company identities or explicit demonstration-form association, as allowed by the problem statement.

### 7.7 Campaigns

Purpose: store marketing campaign configuration.

Recommended fields:

- `name`, `description`.
- `targetCriteria.industry`, `targetCriteria.location`, `targetCriteria.minimumIntentScore`, `targetCriteria.companySizes`.
- `startDate`, `endDate`.
- `status`: `draft`, `active`, or `completed`.
- `createdBy`: User reference.
- timestamps.

Recommended indexes: status/date; creator; target criteria fields where query patterns justify them.

### 7.8 CampaignAccounts

Purpose: model the many-to-many relationship between campaigns and targeted companies.

Recommended fields: `campaign` (Campaign reference), `company` (Company reference), `selectionReason` or matched-criteria snapshot, `addedAt`, and optional engagement summary.

Recommended index: unique compound index on campaign and company to prevent duplicate targeting.

### 7.9 Tasks

Purpose: manage follow-up work for users.

Recommended fields:

- `title`, `description`.
- `assignedTo`: User reference.
- `company`: optional Company reference.
- `lead`: optional Lead reference.
- `dueDate`.
- `status`: `pending`, `in_progress`, or `completed`.
- `createdBy`, timestamps.

The `overdue` state should be derived when a task is not completed and its due date has passed, or persisted only if a scheduled process maintains it consistently. Avoid allowing clients to set an overdue state arbitrarily.

Recommended indexes: assignedTo/status/dueDate; company; lead.

### 7.10 Notifications

Purpose: persist notification history and support real-time delivery.

Recommended fields: `recipient` (User reference), `type`, `title`, `message`, `relatedEntityType`, `relatedEntityId`, `readAt`, and `createdAt`.

Recommended indexes: recipient/createdAt; recipient/readAt.

## 8. Core Business Workflows

### 8.1 Authentication

1. User submits registration or login credentials.
2. Backend validates the request and normalizes the email.
3. Registration hashes the password with bcrypt before persistence.
4. Login compares the submitted password against the stored hash.
5. Backend issues a signed, expiring JWT containing only the minimum identity claims required.
6. Protected requests send the token using the configured authorization mechanism.
7. Authentication middleware verifies signature and expiry and loads the current user state.
8. Authorization checks role and resource scope before any protected operation.

Logout must invalidate the client session/token according to the selected token strategy. If access tokens are stateless, use short expiry and a refresh-token or token-revocation strategy where required. Deleting a token from browser storage alone does not invalidate a copied token on the server.

### 8.2 Company and Contact Management

- Create, read, update, and archive/delete company records according to the chosen retention policy.
- List endpoints accept validated query parameters for search, industry, location, size, status, sorting, page, and page size.
- Apply filtering, sorting, and pagination in MongoDB rather than downloading all records to React.
- Company detail responses can include related contacts, recent activities, intent breakdown, leads, and tasks through controlled service queries.
- Validate ObjectIds and verify the user's access to the target company before mutation.

### 8.3 Lead Management

- A lead references a company and may reference a contact.
- Managers can assign leads to sales representatives.
- Representatives can access and update only assigned leads.
- Status changes must use the defined pipeline stages.
- Record status transitions with timestamps or a history field if an auditable progression is required.
- Conversion should update the lead status and conversion timestamp; any customer/account status update should be an explicit business rule.

### 8.4 Website Activity Tracking

1. Visitor opens a page on the demonstration ERP website.
2. Tracking code obtains or creates a pseudonymous visitor ID and session ID.
3. The website sends an event with type, page, event key, and timestamp to the activity endpoint.
4. Backend validates the event against the allowlist.
5. Backend resolves the simulated company association when one exists.
6. Backend inserts the event using the unique idempotency key.
7. If the event is newly inserted and associated with a company, the scoring service recalculates that company's intent score.
8. Backend creates notifications when a configured threshold or event condition is met.
9. Company activity timeline and dashboard queries read the persisted event records.

For an enquiry, the backend records the contact-form event and may create a lead. Lead creation should be controlled by validation and duplicate-handling rules so repeated form submissions do not create uncontrolled duplicate leads.

### 8.5 Buying-Intent Scoring

The initial scoring rules are defined by the problem statement:

| Activity | Points |
|---|---:|
| Homepage visit | 5 |
| Product page visit | 10 |
| Pricing page visit | 20 |
| Brochure download | 15 |
| Contact form submission | 30 |
| Repeated website visits | 10 |

Calculation:

1. Accept and validate a new activity.
2. Reject or ignore an event whose idempotency key has already been processed.
3. Retrieve eligible activity events for the associated company.
4. Sum the configured points for each eligible event.
5. Normalize the result to a maximum of 100.
6. Classify the normalized score.
7. Update the company's score and classification.
8. Trigger a high-intent notification when the company newly enters the high-intent range.

Formula:

`intentScore = min(sum(activityPoints), 100)`

Classification:

- 0–39: Low Intent.
- 40–69: Medium Intent.
- 70–100: High Intent.

The backend is the single source of truth for score calculation. Store the score on the company for efficient listing and sorting, while retaining activity records as the source data for the breakdown.

The specification does not define a decay window, recency weighting, or frequency cap. Do not introduce those behaviours into the initial scoring implementation without an explicit product decision. Repeated-visit semantics should be defined consistently—for example, one qualifying repeated-visit event per visitor/session rule—so a client cannot inflate scores by repeatedly sending the same event.

### 8.6 Campaign Management

1. Marketing manager creates a campaign and defines audience criteria.
2. Backend validates dates, status, and targeting criteria.
3. Audience selection queries companies matching industry, location, minimum intent score, and company size.
4. Selected companies are stored in CampaignAccounts with a unique campaign/company constraint.
5. Campaign detail APIs return the selected companies and performance metrics.
6. Enquiries and converted leads associated with the campaign contribute to campaign reporting.

Campaign email delivery and advertising integrations are not mandatory. Engagement can be simulated or recorded through the demonstration website. Campaign conversion-rate calculation must define its denominator consistently and handle zero targeted companies safely.

### 8.7 Tasks and Notifications

Task workflow:

- Create a task and associate it with a user and optionally a company or lead.
- Validate that the creator may assign work to the selected user.
- Update task status and due date.
- Query pending, in-progress, completed, and overdue tasks.
- Determine overdue status from due date and completion state.

Notification triggers required by the specification:

- A company is newly identified as high intent.
- A lead is assigned.
- A follow-up task is approaching its due date.
- A lead changes status.
- A campaign reaches its target.

Persist each notification in MongoDB first, then emit a Socket.IO event to the intended recipient. This ensures the notification remains available if the recipient is offline.

## 9. Intent Scoring Service Design

The intent scoring service owns all scoring rules and score persistence.

Suggested service interface:

- `recordActivity(eventInput)`: validate and persist a unique activity event.
- `recalculateCompanyScore(companyId)`: aggregate eligible event points and update the company score.
- `classifyIntent(score)`: return low, medium, or high.
- `getScoreBreakdown(companyId)`: return points grouped by activity type.

Implementation considerations:

- Keep scoring weights in a central configuration/constants module.
- Use a unique event key to prevent duplicate processing.
- Use an atomic or transaction-aware update strategy where supported by the MongoDB deployment.
- Ensure concurrent activity events cannot silently overwrite a newer score with a stale calculation; serialize per-company recalculation or use a safe aggregation/update strategy.
- Keep the activity ledger as the source of truth so a score can be rebuilt.
- Emit high-intent notifications only on a transition into the high-intent state, not on every recalculation while the score remains high.

## 10. REST API Design

Base path: `/api`

All workspace endpoints require a valid JWT unless explicitly identified as public. Apply role and resource-scope authorization to each route.

### 10.1 Authentication and Users

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/auth/register` | Register a user where self-registration is enabled |
| POST | `/api/auth/login` | Authenticate user |
| POST | `/api/auth/logout` | End client session/revoke token where supported |
| GET | `/api/auth/me` | Get current user profile |
| PUT | `/api/users/me` | Update current profile |
| PUT | `/api/users/me/password` | Change password |
| GET | `/api/users` | List users; admin-only or scoped |
| POST | `/api/users` | Create user; admin |
| GET | `/api/users/:id` | Get user details; authorized |
| PUT | `/api/users/:id` | Update user; admin |
| DELETE | `/api/users/:id` | Deactivate/delete user according to policy; admin |

### 10.2 Companies and Contacts

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/companies` | Search, filter, sort, paginate companies |
| POST | `/api/companies` | Create company |
| GET | `/api/companies/:id` | Get company details |
| PUT | `/api/companies/:id` | Update company |
| DELETE | `/api/companies/:id` | Delete or archive company |
| GET | `/api/companies/:id/activities` | Get company activity timeline |
| GET | `/api/companies/:id/intent` | Get intent score and breakdown |
| GET | `/api/companies/:id/contacts` | List company contacts |
| GET | `/api/contacts` | Search contacts |
| POST | `/api/contacts` | Create contact |
| GET | `/api/contacts/:id` | Get contact |
| PUT | `/api/contacts/:id` | Update contact |
| DELETE | `/api/contacts/:id` | Delete contact |

### 10.3 Leads

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/leads` | List leads within user's scope |
| POST | `/api/leads` | Create lead |
| GET | `/api/leads/:id` | Get lead details |
| PUT | `/api/leads/:id` | Update lead |
| PATCH | `/api/leads/:id/status` | Change lead status |
| PATCH | `/api/leads/:id/assign` | Assign lead to representative |
| POST | `/api/leads/:id/notes` | Add lead note |

### 10.4 Activities

| Method | Endpoint | Access | Purpose |
|---|---|---|---|
| POST | `/api/activities` | Demo website/public with strict validation | Record visitor event |
| GET | `/api/activities` | Authenticated, scoped | Search activity records |
| GET | `/api/companies/:id/activities` | Authenticated, scoped | Company timeline |

The public ingestion route must use strict payload validation, rate limiting, event allowlisting, and abuse controls. Do not expose general company-management operations through public access.

### 10.5 Campaigns

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/campaigns` | List campaigns |
| POST | `/api/campaigns` | Create campaign |
| GET | `/api/campaigns/:id` | Get campaign details |
| PUT | `/api/campaigns/:id` | Update campaign |
| DELETE | `/api/campaigns/:id` | Delete or archive campaign |
| POST | `/api/campaigns/:id/audience/preview` | Preview matching companies |
| POST | `/api/campaigns/:id/audience` | Save selected target companies |
| GET | `/api/campaigns/:id/accounts` | List targeted companies |
| GET | `/api/campaigns/:id/analytics` | Campaign performance |

### 10.6 Tasks and Notifications

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/tasks` | List tasks within user's scope |
| POST | `/api/tasks` | Create task |
| GET | `/api/tasks/:id` | Get task |
| PUT | `/api/tasks/:id` | Update task |
| PATCH | `/api/tasks/:id/status` | Update task status |
| GET | `/api/notifications` | List current user's notifications |
| PATCH | `/api/notifications/:id/read` | Mark notification as read |
| PATCH | `/api/notifications/read-all` | Mark current user's notifications as read |

### 10.7 Analytics

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/analytics/dashboard` | Dashboard summary metrics |
| GET | `/api/analytics/leads` | Leads by status and monthly generation |
| GET | `/api/analytics/companies` | Companies by industry and intent |
| GET | `/api/analytics/campaigns` | Campaign performance |
| GET | `/api/analytics/sales-representatives` | Representative performance |

Analytics endpoints must apply the same authorization scope as the underlying records. Use MongoDB aggregation pipelines for counts, groupings, conversion rates, and pipeline totals.

### 10.8 API Response Conventions

Use consistent JSON response shapes. Example success response:

```json
{
  "success": true,
  "data": {},
  "message": "Request completed successfully"
}
```

Example paginated response:

```json
{
  "success": true,
  "data": [],
  "pagination": {
    "page": 1,
    "limit": 20,
    "total": 0,
    "totalPages": 0
  }
}
```

Example error response:

```json
{
  "success": false,
  "message": "Validation failed",
  "errors": []
}
```

Use appropriate HTTP status codes: 200 for successful reads/updates, 201 for creation, 204 where a successful response has no body, 400 for invalid input, 401 for unauthenticated requests, 403 for forbidden actions, 404 for missing resources, 409 for conflicts, 422 for semantically invalid input where used consistently, and 500 for unexpected server errors. Never expose stack traces or secrets in production responses.

## 11. Real-Time Notification Architecture

Socket.IO provides real-time delivery; MongoDB remains the durable notification store.

Connection flow:

1. Client connects to the Socket.IO server using the configured authentication mechanism.
2. Server verifies the user's token and active account status.
3. Server joins the socket to a private room such as `user:<userId>`.
4. A business workflow creates a notification record for the recipient.
5. After persistence, the notification service emits a `notification:new` event to that user's room.
6. Client updates the notification badge/list.
7. On reconnect, client fetches unread and recent notifications through REST.

Suggested events:

- Server to client: `notification:new`, `notification:updated`.
- Client to server: no privileged business action should be accepted solely because a client emits a socket event; use authenticated REST endpoints for state changes.

Do not broadcast private notifications to a global room. Verify authorization before joining rooms or returning notification history.

## 12. Analytics Design

Dashboard metrics required by the specification:

- Total companies.
- Total contacts.
- Total leads.
- High-intent accounts.
- Active campaigns.
- Converted leads.
- Conversion rate.
- Revenue pipeline.

Required charts:

1. Leads by status.
2. Companies by industry.
3. Monthly lead generation.
4. Campaign performance.
5. High-intent companies.
6. Sales representative performance.

Implementation approach:

- Use MongoDB aggregation pipelines for filtering, grouping, counting, and summation.
- Apply role-based data scope before aggregation.
- Use date boundaries and timezone conventions consistently for monthly reporting.
- Define conversion rate as converted leads divided by the agreed lead denominator; document the chosen denominator and handle division by zero.
- Define revenue pipeline as the sum of estimated values for open opportunities, excluding lost and converted leads unless the business later defines otherwise.
- Fetch chart datasets from analytics APIs and render them with Recharts or Chart.js.
- Refresh affected dashboard data after successful mutations or use a controlled refetch strategy. Do not hardcode chart values.

## 13. Security Architecture

- Hash passwords with bcrypt; never store or log plaintext passwords.
- Sign JWTs with a strong secret held in environment configuration; set expiry and validate issuer/audience where configured.
- Enforce backend authentication and role/resource authorization on every protected operation.
- Validate and sanitize request bodies, query parameters, route parameters, and uploaded files.
- Validate MongoDB ObjectIds before database access.
- Use HTTPS in deployed environments.
- Configure CORS for known frontend and demonstration-site origins.
- Apply rate limits to authentication and public activity ingestion endpoints.
- Use secure HTTP headers and a restrictive Content Security Policy appropriate to the deployed frontend.
- Avoid mass assignment: explicitly map allowed request fields to model updates.
- Return only necessary user/company/contact fields; never return password hashes.
- Keep secrets in environment variables or a managed secret store.
- Commit `.env.example`, never actual `.env` files or credentials.
- Restrict Multer uploads by file type, size, and storage destination if uploads are introduced.
- Avoid collecting IP-based company identification or unnecessary personal data; the project specification permits simulated company association.
- Log security-relevant events without logging tokens, passwords, or sensitive payloads.

## 14. Error Handling and Reliability

- Use one centralized Express error handler.
- Use a consistent application error format and status-code mapping.
- Handle invalid ObjectIds, duplicate keys, validation errors, missing records, and database connectivity failures.
- Ensure asynchronous controller errors reach the error middleware.
- Use request IDs or correlation IDs for tracing failures across logs.
- Add bounded retries only for safe transient operations; avoid blindly retrying non-idempotent writes.
- Use activity event idempotency to make visitor-event retries safe.
- Persist notifications before real-time emission so disconnected clients can retrieve them later.
- Use transactions only where multi-document consistency requires them and the MongoDB deployment supports them.

## 15. Performance and Data Access

- Use server-side pagination for companies, contacts, leads, activities, tasks, and notifications.
- Enforce a maximum page size.
- Add indexes based on actual filter, sort, and join patterns.
- Select only required fields in list queries.
- Use debounced frontend search to reduce repeated requests.
- Avoid N+1 query patterns; use controlled population or aggregation where appropriate.
- Avoid returning unbounded activity histories; paginate timelines.
- Keep analytics aggregation pipelines scoped and selective.
- Use lean Mongoose queries for read-only endpoints where document methods are unnecessary.
- Prevent unnecessary React renders through component boundaries and appropriate memoization.
- Measure slow queries before adding indexes or caching.

## 16. Environment Configuration

Each deployable application should have its own environment configuration and `.env.example`.

Backend variables:

| Variable | Purpose |
|---|---|
| `NODE_ENV` | Runtime environment |
| `PORT` | API server port |
| `MONGODB_URI` | MongoDB connection string |
| `JWT_SECRET` | JWT signing secret |
| `JWT_EXPIRES_IN` | Access-token lifetime |
| `CLIENT_ORIGIN` | Allowed workspace frontend origin |
| `DEMO_SITE_ORIGIN` | Allowed demonstration website origin |
| `DEMO_INGESTION_TOKEN` | Optional server-side/demo ingestion control where appropriate |

Frontend variables:

- `VITE_API_BASE_URL`: MarketPulse API base URL.
- `VITE_SOCKET_URL`: Socket.IO server URL.

Demonstration website variables:

- `VITE_API_BASE_URL`: MarketPulse API base URL.

Only public configuration may use frontend-prefixed variables. Never put JWT signing secrets, database credentials, or private API keys in frontend environment variables.

## 17. Testing Strategy

### Backend

- Unit-test intent scoring weights, normalization, classification, and duplicate-event handling.
- Unit-test service-level authorization and campaign audience matching.
- Integration-test authentication, role restrictions, CRUD operations, activity ingestion, lead transitions, tasks, and notifications.
- Test analytics aggregation against known fixture datasets.
- Test invalid IDs, missing records, duplicate keys, and malformed request payloads.

### Frontend

- Test protected-route behavior for authenticated and unauthenticated users.
- Test role-aware navigation and forbidden states.
- Test forms, validation messages, loading states, empty states, and API failures.
- Test table filtering, sorting, pagination, and search debouncing.
- Test dashboard rendering from API-provided data.

### End-to-End Workflows

1. Admin creates users and companies.
2. Contacts are added to companies.
3. A sales manager assigns leads to representatives.
4. Demonstration website records a visitor's page views and enquiry.
5. Backend updates the associated company's intent score.
6. High-intent notification is persisted and delivered.
7. Marketing manager targets matching companies with a campaign.
8. Sales representative creates and completes a follow-up task.
9. Dashboard reflects the persisted company, lead, campaign, and activity data.

Use Postman for REST API verification as required by the specification.

## 18. Deployment Topology

The application can be deployed as three frontend/API services backed by a managed MongoDB deployment:

- React workspace served through a static hosting service or web server.
- Express API deployed as a Node.js service.
- Demonstration ERP website served as a separate static frontend.
- MongoDB Atlas or another supported MongoDB deployment as the database.
- Socket.IO served by the backend or a compatible real-time deployment configuration.

Production deployment must configure environment variables, HTTPS, allowed origins, database network access, logging, and health checks. If the API is scaled horizontally, configure a Socket.IO-compatible shared adapter and deployment strategy so events reach users connected to different instances.

## 19. Optional AI Extension Boundary

AI features are optional and must not block the required application workflows.

Possible isolated extensions:

- **AI Account Summary:** summarize a company's persisted activity timeline.
- **AI Sales Assistant:** answer questions using authorized company, lead, and activity data.
- **Natural Language Search:** convert a user's natural-language request into validated company filters.
- **Advanced Intent Scoring:** experiment with recency, frequency, company size, and conversion history after the initial deterministic scoring engine is complete.
- **AI Campaign Generator:** draft campaign descriptions and content.

If an LLM is integrated:

- Call it only from the backend.
- Keep provider credentials server-side.
- Pass only data the requesting user is authorized to access.
- Validate model output before using it in queries or actions.
- Treat generated summaries and recommendations as advisory, not as authoritative database state.
- Keep deterministic scoring and permission checks independent of model output.
- Provide a non-AI fallback for core workflows.

No specific AI provider, Python microservice, vector database, or machine-learning model is mandated by the supplied problem statement.

## 20. Development Sequence and Dependencies

The recommended implementation sequence follows the project milestones and reduces integration risk.

| Phase | Scope | Main dependency/output |
|---|---|---|
| 1. Planning | Requirements, workflows, wireframes, database and ER design | Approved domain model and UI plan |
| 2. Project foundation | React apps, Express app, MongoDB connection, configuration | Running frontend, API, and demo site |
| 3. Data layer | Mongoose schemas, validation, indexes | Stable collection model |
| 4. Authentication | Registration/login, JWT, bcrypt, protected routes, RBAC | Secure role-aware access |
| 5. Company and contact management | CRUD, search, filtering, sorting, pagination | Account database |
| 6. Lead management | Lead lifecycle, assignment, notes | Sales workflow |
| 7. Activity tracking | Demo website, visitor/session IDs, ingestion, timeline | Persisted engagement events |
| 8. Intent scoring | Rules, normalization, idempotency, classifications | Backend-calculated intent |
| 9. Campaigns | Audience criteria, target associations, campaign metrics | Targeted marketing workflow |
| 10. Analytics | Aggregation APIs and charts | Data-backed dashboards |
| 11. Tasks and notifications | Task lifecycle, notification persistence, Socket.IO | Follow-up and real-time workflow |
| 12. Quality and release | Testing, security review, deployment, documentation | Demonstrable application |

## 21. Problem-Statement Traceability

| Problem-statement requirement | Architectural component |
|---|---|
| Secure login and role-based access | Auth service, JWT middleware, authorization middleware |
| Centralized company records | Companies collection and company feature |
| Contact management | Contacts collection and contact feature |
| Lead assignment and progression | Leads collection and lead service |
| Demonstration ERP website | Separate `demo-website/` application |
| Visitor activity tracking | Activity ingestion API and Activities collection |
| Buying-intent calculation | Intent scoring service and company score fields |
| Campaign audience targeting | Campaign service and CampaignAccounts collection |
| Dashboard metrics and charts | Analytics service and aggregation APIs |
| Tasks and follow-ups | Tasks collection and task service |
| Real-time and persisted notifications | Socket.IO, notification service, Notifications collection |
| Responsive React interface | Feature-based React frontend and reusable components |
| API and application testing | Backend tests, frontend tests, Postman |
| Deployment and documentation | Deployment configuration, README, API and database documentation |

## 22. Scope Boundaries and Assumptions

- MERN is the required primary stack. This architecture therefore uses Node.js and Express.js for the application backend.
- The initial intent score is deterministic and follows the exact point values and score bands in the problem statement.
- The 100-point cap applies to the final score.
- Visitor-to-company association is simulated or supplied through a demonstration form; commercial anonymous visitor identification and IP-based company enrichment are out of scope.
- Email delivery and advertising integrations are not mandatory; campaign engagement may be simulated.
- AI functionality is optional and is not a prerequisite for completing the core platform.
- The problem statement does not specify a deployment vendor, UI design system, refresh-token policy, data-retention period, or detailed revenue model. These must be finalized during implementation rather than treated as fixed requirements.
- The repository was empty when this architecture was prepared. The directory structure and components documented here are proposed implementation guidance, not a description of already-existing code.
