# Database Planning & Schema (code-accurate)
This document mirrors `database/schema.sql`, `seed.sql`, and migrations. All columns, enums, and relations below are taken from the implemented code—no speculative fields.

---

## Conventions
- Integer auto-increment primary keys unless noted.
- Timestamps default to `CURRENT_TIMESTAMP` where present.
- Foreign keys are listed in the Relations section; cascading behavior is implicit from MySQL defaults (no ON DELETE CASCADE unless noted).

---

## Tables by Domain

### Identity & Security
- **users**: `username`, `email`, `contact_phone`, `password_hash`, `role` enum(`patient`,`doctor`,`donor`,`ngo`,`admin`,`hospital`), optional `specialty`, `language_pref`, `official_document_url`, `registration_number`, `website_url`, `verification_status` enum(`none`,`requested`,`verified`,`rejected`), `verification_requested_at`, `verified_at`, timestamps.
- **token_blacklist**: `token` (unique), `expires_at`, `blacklisted_at`, index on `expires_at`.

### Consultations & Communication
- **consultation_slots**: `doctor_id`, `start_datetime`, `end_datetime`, `is_booked`, `consultation_id`, `created_at`, `updated_at`.
- **consultations**: `patient_id`, `doctor_id`, `specialty` (nullable), `status` enum(`pending`,`confirmed`,`completed`,`cancelled`), `mode` enum(`video`,`audio`,`chat`), `notes`, `slot_id`, timestamps.
- **connections**: `patient_id`, `doctor_id`, `connected_at`, `status` enum(`active`,`inactive`).
- **messages**: `consultation_id`, `sender_id`, `receiver_id`, `message_text`, `language`, `translated_text`, `created_at`.
- **support_group_messages**: `group_id`, `sender_id`, `message_text`, `created_at`.

### Mental Health & Community Support
- **mental_health_consultations**: `consultation_id` (unique FK), `trauma_type` enum(`war_trauma`,`loss`,`childhood`,`stress`,`other`), `severity_level` enum(`mild`,`moderate`,`severe`,`critical`), `anonymity` bool, `age_group` enum(`child`,`teen`,`adult`,`senior`), `session_focus`, `follow_up_required` bool, `follow_up_notes`, timestamps.
- **support_groups**: `title`, `topic` enum(`chronic_illness`,`disability`,`loss`,`trauma`,`mental_health`,`other`), `description`, `mode` enum(`online`,`in_person`), `meeting_link`, `location`, `created_by`, `moderator_id`, `max_members` (default 50), timestamps.
- **support_group_members**: `group_id`, `user_id`, `joined_at`, `is_active`.
- **anonymous_sessions**: `therapist_id`, `pseudo_patient_name`, `session_token`, `started_at`, `ended_at`, `active`.
- **anonymous_messages**: `session_id`, `sender_role` enum(`therapist`,`patient`), `message_text`, `created_at`.

### Care Plans, Sponsorship, Recovery
- **treatment_requests**: `consultation_id`, `doctor_id`, `patient_id`, `treatment_type` enum(`note`,`prescription`,`attachment`,`surgery`,`cancer_treatment`,`dialysis`,`rehabilitation`), `content`, `medicine_name`, `dosage`, `frequency`, `duration`, `attachment_type` enum(`image`,`lab_result`,`other`), `file_url`, `description`, `sponsered` bool, `goal_amount`, `raised_amount` (default 0), `status` enum(`open`,`funded`,`closed`,`cancelled`), `language`, timestamps.
- **donations**: `treatment_request_id`, `donor_id`, `amount`, `donated_at`, `verified` bool.
- **sponsorship_verification**: `treatment_request_id`, `approved` bool, `receipt_url`, `patient_feedback`, `approved_at`, `approved_by`, `created_at`.
- **recovery_updates**: `patient_id`, `treatment_request_id`, `consultation_id`, `content`, `file_url`, `status` enum(`improving`,`stable`,`critical`,`recovered`), `created_at`.

### Logistics: Medicine & Equipment
- **medicine_requests**: `request_id` PK, `patient_id`, `item_name_requested`, `quantity_needed`, `delivery_location`, `assigned_source_id`, `status` enum(`pending`,`available`,`in_progress`,`fulfilled`,`rejected`,`cancelled`), `requested_date`, `fulfilled_by`, `fulfilled_date`, `notes`.
- **inventory_registry**: `item_id` PK, `name`, `type` enum(`medicine`,`equipment`), `quantity_available`, `total_quantity`, `storage_location`, `condition` enum(`good`,`needs_repair`,`out_of_service`,`expired`,`damaged`), `expiry_date`, `source_id`, timestamps.

### Education & Public Safety
- **health_guides**: `title`, `category` enum(`first_aid`,`chronic_illness`,`nutrition`,`maternal_care`,`mental_health`,`other`), `description`, `media_url`, `language` (default `ar`), `created_by`, `approved` bool, `approved_by`, timestamps.
- **public_health_alerts**: `title`, `message`, `alert_type` enum(`disease_outbreak`,`air_quality`,`urgent_need`,`general`), `severity` enum(`low`,`moderate`,`high`,`critical`), `country`, `city`, `published_by`, `is_active` bool, `created_at`, `expires_at`.
- **workshops**: `title`, `topic`, `description`, `mode` enum(`online`,`in_person`), `location`, `date`, `duration`, `created_by`, `approved` bool, `approved_by`, timestamps.
- **workshop_registrations**: `workshop_id`, `user_id`, `registered_at`, `attended`.

### Missions & Partnerships
- **missions**: `title`, `description`, `doctor_id`, `ngo_id`, `location`, `start_datetime`, `end_datetime`, `registration_expiration`, `slots_available`, `slots_filled` (default 0), `status` enum(`upcoming`,`ongoing`,`completed`,`cancelled`), timestamps.
- **mission_registrations**: `mission_id`, `patient_id`, `registered_at`, `attended`.
- **surgical_missions**: `title`, `description`, `doctor_id`, `ngo_id`, `location`, `start_datetime`, `end_datetime`, `status` enum(`upcoming`,`ongoing`,`completed`,`cancelled`), timestamps.

---

## Relations (foreign keys)
- Users referenced by almost every domain: consultations (patient_id/doctor_id), consultation_slots.doctor_id, connections.patient_id/doctor_id, messages.sender_id/receiver_id, support_group_messages.sender_id, treatment_requests.patient_id/doctor_id, donations.donor_id, sponsorship_verification.approved_by, medicine_requests.patient_id/assigned_source_id/fulfilled_by, inventory_registry.source_id, health_guides.created_by/approved_by, public_health_alerts.published_by, workshops.created_by/approved_by, workshop_registrations.user_id, support_groups.created_by/moderator_id, support_group_members.user_id, anonymous_sessions.therapist_id, missions.doctor_id/ngo_id, mission_registrations.patient_id, surgical_missions.doctor_id/ngo_id.
- Cross-table links: consultation_slots.consultation_id ↔ consultations.id; consultations.slot_id ↔ consultation_slots.id; mental_health_consultations.consultation_id ↔ consultations.id; messages.consultation_id ↔ consultations.id; treatment_requests.consultation_id ↔ consultations.id; recovery_updates.treatment_request_id/consultation_id ↔ treatment_requests/consultations; donations.treatment_request_id ↔ treatment_requests.id; sponsorship_verification.treatment_request_id ↔ treatment_requests.id; support_group_messages.group_id and support_group_members.group_id ↔ support_groups.id; missions and surgical_missions reference users; mission_registrations.mission_id ↔ missions.id.

---

## Notable Constraints & Business Rules
- **Consultation booking:** Slot must belong to the doctor and be unbooked; booking links slot and consultation and marks `is_booked=true`.
- **Connections & messaging:** Messaging requires an active connection for the patient/doctor pair; Socket.io rooms gate realtime delivery.
- **Donations:** Allowed only when `treatment_requests.sponsered=true`; Stripe webhook checks remaining goal before updating `raised_amount` and `status` → `funded` when goal reached.
- **Medicine requests:** Fuzzy inventory match can auto-set status/assigned_source; accept/reject/fulfill guarded by source roles; fulfillment runs in a transaction and decrements inventory.
- **Inventory:** Medicines require `expiry_date`; expired medicines are auto-flagged to `condition='expired'` on schedule and at query time.
- **Approvals:** Health guides, workshops, and sponsorship verifications store `approved` + `approved_by`; non-admin consumers see only approved resources where enforced in routes.
- **Missions:** Registration enforces capacity (`slots_available` vs `slots_filled`) and `registration_expiration`; cancellations blocked when registrations exist (delete path).
- **Support groups:** Membership or moderator/admin required to view/send; `max_members` enforced on join; moderator auto-added as member.

---

## Data Flow Snapshots
- **Consultations:** Patient books slot → consultation `pending` → doctor confirms/completes → optional connection creation for chat care → messaging allowed while connection active.
- **Sponsorship:** Doctor/NGO creates `treatment_requests` (optionally sponsored) → donors pay via Stripe → webhook inserts donation and updates `raised_amount`/`status` → verification evidence uploaded → admin approval can close the request.
- **Recovery updates:** Patients/doctors append `recovery_updates` linked to treatment/consultation for longitudinal visibility to clinicians and donors.
- **Logistics:** Patient/doctor creates `medicine_requests` → system checks inventory and sets status/assigned_source → source accepts/fulfills → inventory decremented; rejections can re-open availability.
- **Mental health:** Dedicated `mental_health_consultations` table holds trauma/severity/anonymity; anonymous sessions use `session_token` instead of identity; support groups enforce membership and moderator controls; Socket.io rooms broadcast group messages.

---

## Rationale (tied to schema)
- **Specialty stored per consultation:** preserves historical context even if a doctor later edits their profile specialty.
- **Enums for states:** constrain workflows (consultation status, request status, alert severity/type, mission status) to predictable values used in validation and filtering.
- **Raw SQL with pooled connections:** required for transactional flows (Stripe webhook, booking, inventory fulfillment, mission registration) and to keep performance predictable on MySQL.