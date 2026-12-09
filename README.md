# MarketPulse

## Description

MarketPulse is a multi-role B2B sales and marketing intelligence platform built with the MERN stack. It centralizes target-company records, contacts, sales leads, website engagement events, buying-intent scores, marketing campaigns, follow-up tasks, real-time notifications, and business analytics.

The project is organized into three logical applications:
- **MarketPulse Web App (`frontend/`):** Authenticated React workspace for Admins, Sales Managers, Sales Representatives, and Marketing Managers.
- **MarketPulse API (`backend/`):** Node.js, Express, and MongoDB backend handling authentication, role-based access control, intent scoring, analytics, and Socket.IO notifications.
- **Demonstration ERP Website (`demo-website/`):** A public fictional jewellery-ERP website that sends visitor activity events to the MarketPulse API.

---

## Features

- **Role-Based Access Control (RBAC):** Supports four roles (`admin`, `sales_manager`, `sales_rep`, `marketing_manager`) with JWT authentication and backend resource-scope checks.
- **Company & Contact Management:** Create, update, search, filter, sort, and paginate target companies and their associated contacts.
- **Lead Management:** Track sales leads through pipeline stages (`new`, `contacted`, `qualified`, `proposal`, `negotiation`, `converted`, `lost`), assign leads to sales representatives, and record notes.
- **Website Activity Tracking:** Public demonstration ERP website emits pseudonymous visitor/session events (`homepage_visit`, `product_page_visit`, `pricing_page_visit`, `brochure_download`, `contact_form_submission`, `repeated_visit`) with idempotency keys.
- **Buying-Intent Scoring:** Server-side scoring engine that calculates a company's intent score (0–100) from activity points (homepage visit +5, product page view +10, pricing page view +20, brochure download +15, contact form submission +30, repeat visit +10) and classifies it as Low (0–39), Medium (40–69), or High (70–100).
- **Campaign Management:** Create marketing campaigns, define target criteria (industry, location, minimum intent score, company size), preview matching companies, and track campaign performance.
- **Tasks & Real-Time Notifications:** Manage follow-up tasks (statuses: Pending, In Progress, Completed, Overdue) and receive real-time Socket.IO notifications (persisted in MongoDB) for high-intent accounts, lead assignments, status changes, upcoming task due dates, and campaign targets.
- **Analytics Dashboard:** Server-side MongoDB aggregation pipelines powering dashboard metrics and charts (leads by status, companies by industry, monthly lead generation, campaign performance, high-intent companies, and sales rep performance).

---

## Tech Stack

- **Frontend (`frontend/` & `demo-website/`):** React.js, JavaScript, React Router, Axios, Tailwind CSS or Bootstrap, Recharts or Chart.js, Socket.IO Client (`frontend/`)
- **Backend (`backend/`):** Node.js, Express.js, Mongoose, JWT (`jsonwebtoken`), `bcrypt`, Socket.IO, Multer
- **Database:** MongoDB
- **Tools:** Git/GitHub, Postman

---

## Folder Structure

```text
marketpulse/
├── frontend/          # MarketPulse authenticated React workspace
├── backend/           # Express REST API, Mongoose models, services, Socket.IO
├── demo-website/      # Public fictional jewellery-ERP demonstration website
├── docs/              # Database design and API reference documentation
├── architecture.md    # System architecture specification
├── implementation_plan.md
├── .gitignore
└── README.md
```

---

## Getting Started

### Prerequisites

- Node.js and npm
- MongoDB (local instance or MongoDB Atlas)
- Git

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/anshika1179/sample-ai-project-.git
   cd sample-ai-project-
   ```

2. Install dependencies for each application (`backend/`, `frontend/`, and `demo-website/`):
   ```bash
   cd backend && npm install
   cd ../frontend && npm install
   cd ../demo-website && npm install
   ```

3. Set up environment variables by copying `.env.example` to `.env` in each folder (`backend/`, `frontend/`, `demo-website/`) and filling in your values (such as `MONGODB_URI`, `JWT_SECRET`, `CLIENT_ORIGIN`, `DEMO_SITE_ORIGIN`, `VITE_API_BASE_URL`, `VITE_SOCKET_URL`). Never commit `.env` files.

### Running Locally

Start each service in its own terminal:

1. **Backend API:**
   ```bash
   cd backend
   npm run dev
   ```
2. **MarketPulse Web App:**
   ```bash
   cd frontend
   npm run dev
   ```
3. **Demonstration ERP Website:**
   ```bash
   cd demo-website
   npm run dev
   ```

---

## Usage

1. Log in to the **MarketPulse Web App** using an Admin, Sales Manager, Sales Representative, or Marketing Manager account.
2. Create target companies, contacts, and leads, or assign leads to sales representatives.
3. Open the **Demonstration ERP Website**, browse pages (Home, Product, Pricing, About, and Contact), download the brochure, or submit the contact/demonstration form to simulate visitor activity.
4. View the updated activity timeline, buying-intent score, real-time notifications, campaigns, tasks, and analytics charts in the MarketPulse Web App.

---

## Future Improvements

Optional extensions outlined in `architecture.md` (isolated on the backend so core workflows remain usable without an LLM):
- **AI Account Summary:** Summarize a company's persisted activity timeline.
- **AI Sales Assistant:** Answer questions using authorized company, lead, and activity data.
- **Natural Language Search:** Convert natural-language requests into validated company filters.
- **Advanced Intent Scoring:** Experiment with recency, frequency, company size, and conversion history.
- **AI Campaign Generator:** Draft campaign descriptions and content.
