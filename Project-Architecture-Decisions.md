### Backend Framework Selection
- **Choice:** Node.js + Express.  
- **Why:** Asynchronous I/O for high-concurrency chat and booking flows, Socket.io compatibility, small code surface for route-level validation, and strong team familiarity for fast iteration and maintainability. The current app uses route-first handlers with direct MySQL access; Express keeps this lightweight.

### Database Selection
- **Choice:** MySQL (mysql2 pool).  
- **Why:** Strong relational integrity for healthcare and financial data, transactional support for Stripe webhook, bookings, inventory fulfillment, and mission registrations, plus easy Dockerized ops. Foreign keys encode domain rules (patients, doctors, donors, missions, inventory sources).

### API Style
- **Choice:** REST.  
- **Why:** Simple, broadly supported by clients, aligns with resource-per-route structure already implemented, and keeps onboarding/test friction low. REST fits the current data shapes; GraphQL was unnecessary for the present pagination/filters.

### Architecture Shape
- **Pattern:** Express routers → auth/role middleware → SQL queries → JSON responses; Socket.io shares the HTTP server for realtime messaging.  
- **Layering Rationale:** Minimal layers keep latency low for chat and booking, while transactions in route handlers protect multi-table writes. Background jobs handle cleanup (token blacklist, expired slots/medicines, alert expiry).

### Repository & Workflow
- **Repo:** GitHub.  
- **Branches:** `main` stable; feature branches per change; merges via PR review.  
- **Docs:** Wiki (this), Postman collections (exportable to OpenAPI).  
- **Containers:** Docker Compose for backend + MySQL; `.env` sourced from `docker-compose.env.example`.

### Testing & Documentation Tools
- **Postman:** Primary tool for exploring and testing endpoints; suits REST shape and role-based headers.  
- **Socket.io testing:** Use compatible clients to join `connection_{id}` and `support_group_{id}` rooms for realtime verification.  
- **Stripe/Postmark:** Use test keys; webhook route registered before `express.json()` to ensure signature validation with raw body.

