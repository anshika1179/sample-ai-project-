# MarketPulse — Implementation Plan

## 1. Overview

MarketPulse is a multi-role B2B sales and marketing intelligence platform built with the MERN stack. It helps teams manage target companies, contacts, sales leads, website visitor activities, buying-intent scores, marketing campaigns, follow-up tasks, notifications, and analytics.

The system has three parts:
1. **MarketPulse Web App (`frontend/`):** An authenticated React workspace for Admins, Sales Managers, Sales Representatives, and Marketing Managers.
2. **MarketPulse API (`backend/`):** A Node.js + Express + MongoDB backend that handles authentication, role-based access control, business logic, intent scoring, analytics, and real-time notifications.
3. **Demonstration ERP Website (`demo-website/`):** A public fictional jewellery-ERP website that sends visitor activity events (page views, brochure downloads, contact form submissions) to the MarketPulse API.

---

## 2. Tech Stack

- **Frontend (`frontend/` & `demo-website/`):** React.js, JavaScript, React Router, Axios, Tailwind CSS or Bootstrap, Recharts or Chart.js, Socket.IO Client (for `frontend/`).
- **Backend (`backend/`):** Node.js, Express.js, Mongoose, JWT (`jsonwebtoken`), `bcrypt`, Socket.IO, Multer (where file uploads are needed).
- **Database:** MongoDB (e.g., MongoDB Atlas or local MongoDB).
- **Testing & Tools:** Git/GitHub, Postman (for REST API testing), unit and integration tests for backend and frontend.

---

## 3. Folder Structure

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

---

## 4. Phase-wise Steps

### Phase 1: Setup
Set up the repository, folders, environment files, and basic starter apps.

- [ ] Initialize the repository with `.gitignore` and `README.md`.
- [ ] Create the three project folders: `frontend/`, `backend/`, and `demo-website/`.
- [ ] Initialize `package.json` in each folder and install core dependencies.
- [ ] Create `.env.example` files in `backend/`, `frontend/`, and `demo-website/` (never commit real `.env` files).
- [ ] Set up `backend/src/app.js` and `backend/src/server.js` with Express, CORS, JSON parsing, and a health-check route.
- [ ] Verify that `frontend/`, `backend/`, and `demo-website/` start locally without errors.

### Phase 2: Database
Design and create the 9 Mongoose models, relationships, and indexes in `backend/src/models/`.

- [ ] Configure MongoDB connection in `backend/src/config/database.js`.
- [ ] Create `User.js` (name, normalized unique email, `passwordHash`, `role`, `isActive`, timestamps).
- [ ] Create `Company.js` (name, website, industry, location, size/revenue, `status`, `intentScore`, `intentClassification`, `assignedTo`, `createdBy`).
- [ ] Create `Contact.js` (firstName, lastName, email, phone, designation, `company` reference).
- [ ] Create `Lead.js` (`company` reference, optional `contact` reference, `assignedTo`, `status`, `estimatedValue`, `notes`, `convertedAt`).
- [ ] Create `Activity.js` (optional `company` reference, `visitorId`, `sessionId`, `eventType`, `page`, unique `eventKey`, `metadata`, `occurredAt`).
- [ ] Create `Campaign.js` (name, description, `targetCriteria`, `startDate`, `endDate`, `status`, `createdBy`).
- [ ] Create `CampaignAccount.js` (`campaign` reference, `company` reference, `selectionReason`, `addedAt`, with a unique compound index on `campaign` + `company`).
- [ ] Create `Task.js` (title, description, `assignedTo`, optional `company` and `lead` references, `dueDate`, `status`, `createdBy`).
- [ ] Create `Notification.js` (`recipient` reference, `type`, `title`, `message`, `relatedEntityType`, `relatedEntityId`, `readAt`, `createdAt`).
- [ ] Add recommended indexes on all models for filtering, sorting, and uniqueness.

### Phase 3: Backend
Build the middleware, services, controllers, and REST APIs under `/api`.

- [ ] **Middleware & Error Handling:**
  - [ ] Implement `authenticate.js` (JWT verification) and `authorize.js` (role checks for `admin`, `sales_manager`, `sales_rep`, `marketing_manager`).
  - [ ] Implement `validateRequest.js`, `notFound.js`, and centralized `errorHandler.js`.
  - [ ] Enforce ObjectId validation and service-level ownership/scope checks (e.g., `sales_rep` can only access assigned leads/companies).
- [ ] **Authentication & Users (`/api/auth/*`, `/api/users/*`):**
  - [ ] Hash passwords with `bcrypt` on registration/user creation.
  - [ ] Implement login (JWT issuance), logout, `/api/auth/me`, profile update, password change, and admin user management.
- [ ] **Companies & Contacts (`/api/companies/*`, `/api/contacts/*`):**
  - [ ] Implement CRUD with server-side search, filtering, sorting, and pagination.
  - [ ] Add endpoints for company activities, intent breakdown, and contacts.
- [ ] **Leads (`/api/leads/*`):**
  - [ ] Implement lead CRUD, status transitions, representative assignment, and lead notes.
- [ ] **Activity Ingestion & Intent Scoring (`/api/activities`):**
  - [ ] Build the public `POST /api/activities` endpoint with strict payload validation, rate limiting, and `eventKey` idempotency.
  - [ ] Implement `intentScoring.service.js` with the exact point rules (Homepage: 5, Product: 10, Pricing: 20, Brochure: 15, Contact form: 30, Repeated visit: 10), capped at 100, and classified as Low (0–39), Medium (40–69), or High (70–100).
  - [ ] Trigger a high-intent notification only when a company *newly enters* the high-intent range.
- [ ] **Campaigns (`/api/campaigns/*`):**
  - [ ] Implement campaign CRUD, audience preview, saving selected `CampaignAccounts`, and campaign analytics.
- [ ] **Tasks & Notifications (`/api/tasks/*`, `/api/notifications/*`):**
  - [ ] Implement task CRUD and status updates (derive `overdue` from `dueDate` and completion state).
  - [ ] Persist notifications in MongoDB first, then emit via Socket.IO to the user's private room (`user:<userId>`).
- [ ] **Analytics (`/api/analytics/*`):**
  - [ ] Build MongoDB aggregation pipelines for dashboard metrics, leads by status, companies by industry, monthly lead generation, campaign performance, and sales rep performance.

### Phase 4: Frontend
Build the MarketPulse React workspace (`frontend/`) and the Demonstration ERP Website (`demo-website/`).

- [ ] **MarketPulse Web App (`frontend/`):**
  - [ ] Set up `apiClient.js` (Axios with JWT attachment and error handling) and `socketClient.js` (authenticated Socket.IO connection).
  - [ ] Set up `router.jsx` with protected routes and role-aware navigation.
  - [ ] Build reusable components in `components/` (tables with sorting/pagination, forms, charts with Recharts/Chart.js, modals, alerts).
  - [ ] Build feature pages: Auth (login/register), Dashboard, Companies, Contacts, Leads, Activities, Campaigns, Tasks, Notifications, and Users (admin).
- [ ] **Demonstration ERP Website (`demo-website/`):**
  - [ ] Build pages: `Home.jsx`, `Product.jsx`, `Pricing.jsx`, `About.jsx`, and `Contact.jsx`, plus a brochure download action.
  - [ ] Implement `tracking.js` to generate/retain a pseudonymous `visitorId` and `sessionId` and send events (`eventType`, `page`, `eventKey`, timestamp) to `POST /api/activities`.
  - [ ] Add the demonstration form to associate a visitor with a simulated company.

### Phase 5: Integration
Connect all three applications and verify end-to-end data flow.

- [ ] Connect `frontend/` to `backend/` REST APIs and verify role-based UI behavior.
- [ ] Connect `frontend/` to `backend/` Socket.IO and verify real-time `notification:new` updates.
- [ ] Connect `demo-website/` to `backend/` `POST /api/activities` and verify that events update the company's activity timeline, `intentScore`, and trigger high-intent notifications.
- [ ] Verify that analytics charts on the dashboard reflect real persisted data from MongoDB.

### Phase 6: Testing
Test backend, frontend, and end-to-end workflows.

- [ ] **Backend Unit & Integration Tests:**
  - [ ] Test intent scoring weights, 100-point cap, classification bands, and `eventKey` idempotency.
  - [ ] Test authentication, role restrictions, resource-scope checks (e.g., `sales_rep` isolation), and campaign audience matching.
  - [ ] Test analytics aggregations against known fixture data and error handling for invalid IDs/payloads.
- [ ] **Frontend Tests:**
  - [ ] Test protected routes, role-aware views, forms, loading/empty/error states, and table pagination/filtering.
- [ ] **API & End-to-End Verification:**
  - [ ] Verify all REST endpoints using Postman.
  - [ ] Walk through the full end-to-end flow: admin setup → lead assignment → demo-site activity → intent score update → high-intent notification → campaign targeting → task completion → dashboard update.

### Phase 7: Deployment
Prepare and deploy the three services and database.

- [ ] Configure production environment variables (`MONGODB_URI`, `JWT_SECRET`, `CLIENT_ORIGIN`, `DEMO_SITE_ORIGIN`, `VITE_API_BASE_URL`, `VITE_SOCKET_URL`).
- [ ] Deploy MongoDB (e.g., MongoDB Atlas) with proper network access.
- [ ] Deploy `backend/` as a Node.js service with HTTPS, CORS, rate limiting, and health checks.
- [ ] Deploy `frontend/` and `demo-website/` as static frontends.
- [ ] Run smoke tests on the deployed URLs to confirm login, activity tracking, and real-time notifications work in production.

---

## 5. Risks and Notes

- **Security & Access Control:** Never rely on frontend route guards alone. Always enforce `authenticate`, `authorize`, and service-level ownership checks on the backend.
- **Idempotency & Concurrency:** Public activity ingestion must use unique `eventKey` values so retries do not inflate `intentScore`. Concurrent events for the same company should not overwrite each other with stale scores.
- **Stateless JWT Limitation:** Deleting a JWT from browser storage on logout does not invalidate a copied token on the server; plan for short token expiry or a revocation strategy if needed.
- **Public Demo Site Boundaries:** Never put workspace JWTs, admin credentials, or private secrets in `demo-website/`. Visitor-to-company association is simulated for educational purposes.
- **Scope Boundaries:** Optional AI features (like AI Account Summary or Natural Language Search) are not required for the core platform and must stay isolated on the backend if added later.
