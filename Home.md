# HealthPal Backend Wiki

HealthPal is a Node.js + MySQL backend that coordinates remote consultations, sponsorships, medicine and equipment logistics, health education, mental-health support, and NGO partnerships to serve Palestinian patients.

---

## Technologies & Tools
- **Backend:** Node.js (Express 5) chosen for async I/O, team expertise, and easy Socket.io integration.
- **Database:** MySQL (mandatory) via `mysql2` pool; foreign keys and transactions protect clinical/donation data.
- **Realtime:** Socket.io for consultation chats and support-group rooms.
- **External APIs:** Stripe (donations), Postmark (email notifications), JigsawStack (message translation).
- **Docs/Testing:** Postman collections (exportable to OpenAPI) for endpoint exploration.
- **Workflow:** GitHub with feature branches + PR review; Wiki hosted in-repo.
- **Containers:** Docker Compose for reproducible local/dev (backend 3000, MySQL 3307 exposed).

---

## System Architecture
- **Layering:** Request → Express router → auth/role middleware → SQL via `mysql2` → JSON response. Socket.io shares the HTTP server.
- **Request/response flow:** Base URL `BASE_URL` defaults to `/healthpal`. Validation guards return 4xx with clear errors; multi-step writes (booking, donations, inventory fulfillment, mission registration) use transactions and rollbacks.
- **Authentication & authorization:** JWT (24h) with blacklist table; `authenticateToken` checks blacklist + signature; `requireRole` enforces patient/doctor/donor/ngo/hospital/admin scopes.
- **Background jobs:** Hourly token blacklist cleanup; hourly expired slot cleanup; daily expired medicine flagging; hourly auto-deactivate expired public health alerts.
- **Error handling:** Consistent JSON errors; 4xx for validation/authorization; 5xx for unhandled issues; Stripe webhook verifies signatures before processing.
- **Scalability & maintainability:** Stateless REST, pooled DB connections, route-per-resource structure, containerized runtime. REST kept over GraphQL for simplicity and wide client compatibility given the current resource shapes.
- **Why MySQL:** Strong relational integrity for patients, clinicians, donations, missions, and inventory; FK constraints; easy ops in Docker; matches transactional needs.

---

## How HealthPal Solves the Problem
- **Remote access to clinicians:** Patients book consultation slots, confirm sessions, and message assigned doctors with translation support.
- **Medical sponsorships:** Doctors/NGOs open treatment requests; donors fund via Stripe; webhook updates funding and verification ensures funds reached care.
- **Medicine & equipment coordination:** Patients/doctors place requests; sources accept/reject/fulfill; inventory decrements on fulfillment and tracks expiry/condition.
- **Education & alerts:** Admin-reviewed guides, public alerts, and workshops broadcast critical knowledge quickly.
- **Mental health & trauma support:** Mental-health consultations, anonymous therapy chats, moderated support groups with realtime rooms.
- **NGO & mission partnerships:** Missions and surgical missions coordinate outreach; patients register and attendance is tracked.

Each feature below links endpoints to the database tables that power it.

---

## Database & Schema (high level)
Full table-by-table detail lives in `Database-Planning.md`. Key groups:
- **Identity & auth:** `users`, `token_blacklist`
- **Consultations & comms:** `consultations`, `consultation_slots`, `connections`, `messages`
- **Mental health:** `mental_health_consultations`, `anonymous_sessions`, `anonymous_messages`, `support_groups`, `support_group_members`, `support_group_messages`
- **Care plans & sponsorship:** `treatment_requests`, `donations`, `sponsorship_verification`, `recovery_updates`
- **Supplies & logistics:** `medicine_requests`, `inventory_registry`
- **Education & safety:** `health_guides`, `public_health_alerts`, `workshops`, `workshop_registrations`
- **Missions:** `missions`, `mission_registrations`, `surgical_missions`

---

## URI Structure (base = `/healthpal`)

### 1) Remote Medical Consultations
- Slots: `POST/GET /consultation-slots`, `GET /consultation-slots/:id`, `PUT/DELETE /consultation-slots/:id` (doctor-only for mutate).
- Consultations: `POST /consultations` (patient), `PUT /consultations/:id`, `GET /consultations`, `GET /consultations/all` (admin), `DELETE /consultations/:id` (admin).
- Connections: `GET /connections` (patient/doctor), `PUT /connections/:id` (doctor), `DELETE /connections/:id` (admin), `GET /connections/all` (admin with filters).
- Messages: `POST /messages` (requires active connection; auto-translate to receiver language), `GET /messages` (by connection/user/consultation), `GET /messages/:id`.
- Socket.io rooms: `connection_{id}` for realtime chat.

### 2) Medical Sponsorship System
- Treatment requests: `POST /treatment-requests` (doctor/ngo/hospital/admin), `GET /treatment-requests` (role-filtered), `GET /treatment-requests/:id`, `PUT /treatment-requests/:id`, `GET /treatment-requests/donations/browse`, `DELETE /treatment-requests/:id` (admin).
- Donations: `POST /donations` (creates Stripe PaymentIntent), `GET /donations`, `GET /donations/:id`, `GET /donations/by-treatment-request/:treatment_request_id`.
- Verification: `POST /sponsorship-verifications`, `GET /sponsorship-verifications/by-treatment-request/:id`, `GET /sponsorship-verifications/:id`, `PUT /sponsorship-verifications/:id/approve` (admin).
- Recovery updates: `POST /recovery-updates`, `GET /recovery-updates`, `GET /recovery-updates/patient/:patient_id` (doctor), `GET/PUT/DELETE /recovery-updates/:id`.
- Stripe webhook: `POST /stripe-webhook` (raw body) handles `payment_intent.succeeded` → inserts donation and updates `raised_amount`/`status`.

### 3) Medication & Equipment Coordination
- Requests: `POST /medicine-requests` (patient/doctor), `GET /medicine-requests` (role-filtered, pagination), `GET /medicine-requests/:id`.
- Source actions: `PUT /medicine-requests/:id/accept`, `/reject`, `/fulfill`, `/cancel` (patient), `PUT /medicine-requests/:id` (notes by admin/assigned source).
- Inventory: `POST /inventory-registry` (sources/admin/doctor), `GET /inventory-registry` (filters, auto-expiry update), `GET/PUT/DELETE /inventory-registry/:id`.

### 4) Health Education & Alerts
- Guides: `POST /health-guides`, `GET /health-guides`, `GET /health-guides/:id`, `PUT /health-guides/:id`, `PUT /health-guides/:id/approve` (admin), `DELETE /health-guides/:id`.
- Alerts: `POST /public-health-alerts`, `GET /public-health-alerts` (non-admin only active & unexpired), `GET /public-health-alerts/:id`, `PUT /public-health-alerts/:id`, `DELETE /public-health-alerts/:id`.
- Workshops: `POST /workshops`, `GET /workshops`, `GET /workshops/:id`, `PUT /workshops/:id`, `PUT /workshops/:id/approve` (admin), `DELETE /workshops/:id`.
- Workshop registrations: `POST /workshop-registrations`, `GET /workshop-registrations` (role-filtered), `GET /workshop-registrations/:id`, `PUT /workshop-registrations/:id/attendance` (admin/creator), `DELETE /workshop-registrations/:id`.

### 5) Mental Health & Trauma Support
- Mental-health consultations: `POST /mental-health-consultations` (patient), `GET /mental-health-consultations`, `GET /mental-health-consultations/all` (admin), `GET/PUT/DELETE /mental-health-consultations/:id` (role/ownership enforced).
- Anonymous therapy: `POST /anonymous-sessions` (patient), `GET /anonymous-sessions` (patient by token / doctor active), `GET /anonymous-sessions/pending` (doctor), `PUT /anonymous-sessions/:id/accept|end`, `GET /anonymous-sessions/:id`.
- Anonymous messages: `POST /anonymous-messages`, `GET /anonymous-messages` (session_token check for patients), `GET /anonymous-messages/:id`.
- Support groups: `POST /support-groups`, `GET /support-groups`, `GET /support-groups/:id`, `PUT /support-groups/:id`, `DELETE /support-groups/:id`.
- Membership: `POST /support-group-members`, `GET /support-group-members`, `GET /support-group-members/:id`, `PUT /support-group-members/:id/leave`, `DELETE /support-group-members/:id`.
- Group messages: `POST /support-group-messages`, `GET /support-group-messages`, `GET /support-group-messages/:id`, `DELETE /support-group-messages/:id`. Socket.io room `support_group_{id}` for realtime.

### 6) NGO & Medical Mission Partnerships
- Missions: `POST /missions`, `GET /missions`, `GET /missions/:id`, `PUT /missions/:id`, `DELETE /missions/:id`.
- Mission registrations: `POST /mission-registrations` (patient), `GET /mission-registrations` (role-filtered), `GET /mission-registrations/:id`, `PUT /mission-registrations/:id/attendance` (admin/creator), `DELETE /mission-registrations/:id`.
- Surgical missions: `POST /surgical-missions`, `GET /surgical-missions`, `GET /surgical-missions/:id`, `PUT /surgical-missions/:id`, `DELETE /surgical-missions/:id`.

### Auth & Users (cross-cutting)
- Auth: `POST /auth/register`, `POST /auth/login`, `GET /auth/me`, `POST /auth/logout` (blacklists token).
- Users: `POST /users` (admin/hospital create doctor/patient), `PUT /users` (self profile limited fields), `PUT /users/password`, `DELETE /users`, `GET /users`, `GET /users/:id`.

---

## External APIs
- **Stripe:** Creates PaymentIntents for donations; webhook updates `donations` and `treatment_requests` (status moves to `funded` when goal met).
- **Postmark:** Sends transactional emails (e.g., consultation status notifications) with per-recipient daily rate limiting and log-only fallback if not configured.
- **JigsawStack:** Translates chat messages to the receiver’s preferred language; falls back to original text if API key missing.

Example donation flow: `POST /donations` → client confirms PaymentIntent → Stripe webhook inserts donation and updates remaining goal.

---

## Repository & Workflow
- **Root:** Docker Compose, env example, SQL schema/seed/migrations.
- **backend/** Express app (`server.js`), routes, middleware, utils (mailer, translator), Dockerfile, package manifests.
- **database/** `schema.sql`, `seed.sql`, migrations, admin creation helpers.
- **HealthPal.wiki/** Project documentation.
- **Branching:** `main` stable; feature branches + PR review before merge.

---

## Running & Testing the API
### Run with Docker
```bash
cp docker-compose.env.example .env
docker-compose up -d   # starts MySQL (3307 host) + backend (3000)
```
Base URL: `http://localhost:3000/healthpal`

### Run locally
```bash
cd backend
npm install
cp ../docker-compose.env.example .env   # fill secrets (Stripe, Postmark, JWT, DB)
node server.js
```
Ensure MySQL credentials match `.env`.

### Smoke-test matrix (seed credentials, password `123456`)
- **Login (patient):** `POST /auth/login` `{identifier:"alice@example.com",password:"123456"}` → token (verify 200).
- **Book consultation:** `POST /consultations` with patient token `{doctor_id:2, slot_id:2, mode:"video"}` → 201 created; slot becomes booked.
- **Browse sponsored requests:** `GET /treatment-requests/donations/browse` → 200 with remaining_amount field.
- **Create donation intent:** donor token (`dan@example.com`) `POST /donations` `{treatment_request_id:1, amount:20}` → 200 with `client_secret`.
- **Inventory view:** hospital token (`hospital@example.com`) `GET /inventory-registry` → 200 list; expired medicines auto-flagged.
- **Support group flow:** patient joins `POST /support-group-members` `{group_id:1}` then posts `POST /support-group-messages` with same token `{group_id:1, message_text:"hello"}` → 201; Socket.io room `support_group_1` receives `new_message`.
- **Role enforcement checks:** attempt slot creation as patient should return 403; attempting donations on non-sponsored request returns 400.
- **Error handling:** invalid email on registration returns 400; accessing others’ consultation returns 403; missing token returns 401.

Record HTTP codes, payload keys, and any validation errors to confirm behavior; ensure webhook tests use Stripe test mode with correct signing secret.

---

## Privacy, Security, Logging
- Bcrypt password hashes; JWT secret from env; tokens expire in 24h and can be blacklisted.
- Ownership and role checks guard every sensitive resource; admin-only destructive endpoints.
- Automated cleanups: token blacklist pruning, slot cleanup, expired medicine flagging, alert expiry deactivation.
- Stripe webhook signature verification; Postmark send limits; console logging around background tasks and payment events.

---

## Navigation
- Authentication details: `Authentication-Documentation.md`
- Schema detail: `Database-Planning.md`
- Architecture decisions: `Project-Architecture-Decisions.md`