# Introduction
 **In this page we include all dissisons that we disscused and chose in the database implementation you can also find a full documentation of some features schema here. I can confidently say any question you have about the schema I answered it here!!**

### Inclusion of `specialty` in the `consultations` Table

#### Background
The `users` table contains a `specialty` field representing the doctor's area of expertise (e.g., pediatrics, mental health). This attribute is generally static and tied to the doctor's profile.

#### Reasoning for Including `specialty` in `consultations`
- **Historical Accuracy:**  
  Storing the specialty on a per-consultation basis ensures that each appointment records the exact medical specialty relevant to that session. This is important because:
  - Doctors may have multiple specialties or change their specialty over time.
  - A consultation might cover a different specialty than the doctor's main one.

- **Query Efficiency:**  
  Including `specialty` directly in the `consultations` table allows for faster and simpler queries when filtering consultations by specialty, avoiding joins with the `users` table.

- **Flexibility:**  
  Some consultations may involve multiple specialties or referrals. Capturing specialty per consultation provides greater flexibility and clarity in representing such cases.


### Messaging System Implementation Decision

#### Overview
For the HealthPal platform, we decided to implement a custom messaging system to enable communication between doctors and patients. This decision supports our goal of maintaining full control over data storage, privacy, and feature customization.

#### Storage and Backend
- Messages will be stored in our MySQL database to ensure data consistency and integrity.
- A RESTful API will handle sending and fetching messages between users.

#### Real-Time Communication
- To provide real-time messaging functionality without relying on external services, we will use **WebSockets**, specifically leveraging the **Socket.io** library within our Node.js backend.
- WebSockets allow persistent, bidirectional communication between client and server, enabling instant message delivery and reception.

#### Reasons for Building In-House
- Full control over messaging data and flow.
- Learning opportunity to implement real-time features.
- Avoid reliance on third-party services such as Firebase, which may add complexity or cost.
- Flexibility to customize features according to project needs.


### Consultation Handling Workflow

how consultations are scheduled, managed, and completed between patients and doctors?

#### 1. Consultation Slots

- Doctors create available slots in the system (`consultation_slots` table) with:
  - `start_datetime` and `end_datetime`
  - `is_booked` flag (default `false`)  
- Each slot represents a potential time for a patient to book a consultation.

#### 2. Booking a Consultation


1. Patient views available slots for a doctor.
2. Patient selects a slot and requests a consultation.
3. The system:
   - Links the consultation to the selected slot (`consultation_slot_id` in `consultations` table)
   - Marks the slot as `is_booked = true`
   - Creates a consultation record with status `pending`.

#### 3. Doctor Confirmation...+63

- Doctor reviews pending consultations.

- Doctor can:
  - **Confirm** the consultation → status changes to `confirmed`
  - **Cancel** the consultation → status changes to `cancelled` and slot becomes available again

#### 4. During Consultation

- Mode of consultation is specified (`video`, `audio`, or `chat`) when booking.
- Messages can be exchanged in real-time via the `messages` table, linking:
  - `sender_id` (patient or doctor)  
  - `receiver_id`  
  - `consultation_id`  

#### 5. Completion

- After the consultation:
  - Doctor or system marks the consultation as `completed`.
  - Notes can be added for reference.
  - The slot remains linked to the consultation for historical tracking.

#### 6. Data Integrity

- **Slot Availability**:
  - A consultation cannot be booked on a slot that is already booked.
- **Audit Fields**:
  - `created_at` and `updated_at` track the lifecycle of consultations and slots.

### Low-Bandwidth Mode Implementation

All required fields to support low-bandwidth messaging :

- `messages.message_type` supports text, voice, image, and file messages.
- `messages.delivery_status` tracks message lifecycle (`sent`, `delivered`, `read`).
- `consultations.mode` specifies whether the consultation is audio, video, or chat.

#### Implementation Plan

The store-and-forward asynchronous messaging will be handled in the backend and client:

1. **Client-Side**
   - Detect network connectivity.
   - Queue messages locally if offline.
   - Retry sending queued messages when connection is restored.

2. **Backend**
   - Accept messages at any time and save in `messages` table.
   - Update `delivery_status` appropriately.

#### Benefits
- Supports asynchronous communication in low-bandwidth environments.
- Maintains full message history and delivery tracking.

### Treatment Requests Workflow

This document describes how doctor-generated treatment requests (notes, prescriptions, attachments) are handled for patients and donors.

#### 1. Doctor Generates Treatment Request

- The doctor creates a `treatment_requests` record for a patient.
- The request can be:
  - **Note:** Text instructions or recommendations.
  - **Prescription:** Medicine name, dosage, frequency, duration.
  - **Attachment Request:** Lab result, scan, or medical image required for the patient.
- `consultation_id` is optional; the request can be linked to a consultation or independent.

#### 2. Donation Process

- If the patient cannot afford medicine, lab tests, or scans:
  - Donors can view `treatment_requests` records requiring assistance.
  - Donors provide financial or material support to help the patient fulfill the requirements.
- Once a donor contributes, the `treatment_requests` record is marked as **donated** in the system.

#### 3. Patient Actions

- The patient receives financial or material support from donors.
- The patient then:
  - Obtains the medicine or completes the lab/scan.
  - Uploads any required files (e.g., lab results, scans) to the system treatment_request.
- Uploaded files are linked to the corresponding `treatment_requests` record so the doctor can continue the consultation.

#### 4. Doctor Review and Continuation

- The doctor reviews the uploaded files, prescriptions, or notes provided by the patient.
- The consultation or treatment plan continues as needed, based on the outputs provided.

#### 5. Archiving and Completion

- After the patient fulfills the requirements (medicine taken, files uploaded, tests completed), the `treatment_requests` record is:
  - Marked as **donated** (if supported by donors).  
  - Marked as **taken care of**.  
  - Archived to preserve a historical record.

#### 6. Data Integrity

- Each `treatment_requests` record must be linked to a valid **doctor** and **patient**.
- Optional linkage to a consultation ensures context without restricting general-purpose use.
- The system tracks all stages: creation, donation, patient fulfillment, doctor review, and archiving.

###  treatment_requests

This table stores all treatment-related requests for patients, including **internal doctor instructions** (notes, prescriptions, attachments) and **sponsorship/donation requests** for specific medical treatments. It unifies the Rocheta concept with optional funding features.

| Column | Description |
|--------|-------------|
| `id` | Primary key of the request. |
| `consultation_id` | Optional link to the consultation that generated this request. |
| `doctor_id` | The doctor who created the request. |
| `patient_id` | The patient for whom the request is created. |
| `treatment_type` | Type of request: `note`, `prescription`, `attachment` for internal requests; `surgery`, `cancer_treatment`, `dialysis`, `rehabilitation` for sponsorship requests. |
| `content` | Main text or instructions for the request (notes, prescriptions, or medical justification). |
| `medicine_name` | Name of prescribed medicine (for prescriptions only). |
| `dosage` | Dosage information for prescribed medicine. |
| `frequency` | How often the medicine should be taken. |
| `duration` | How long the medicine should be taken. |
| `attachment_type` | Type of attachment (`image`, `lab_result`, `other`) if the request includes a file. |
| `file_url` | Link to the uploaded attachment. |
| `description` | Optional description or caption for attachments. |
| `sponsered` | Boolean indicating if this request is intended for sponsorship/donation. |
| `goal_amount` | Total amount required for the sponsorship/donation (optional). |
| `raised_amount` | Amount already collected for the sponsorship/donation. |
| `status` | Status of the sponsorship: `open`, `funded`, `closed`, or `cancelled`. |
| `language` | Optional language code of the request (e.g., `en`, `ar`). |
| `created_at` | Timestamp when the request was created. |
| `updated_at` | Timestamp when the request was last updated. |


### recovery_updates

**Purpose:**  
The `recovery_updates` table stores all recovery-related updates for a patient, providing a **chronological timeline of progress** after consultations, treatments, or sponsored procedures. This allows doctors and donors to track recovery, monitor the impact of donation-funded treatments, and maintain a structured historical record of notes, statuses, and attached files or images.

**Key Points:**
- Each row represents **one recovery update** (text, file, image, or status).  
- Updates are primarily **authored by doctors**;
- The table ensures a **historical record**, not just the current recovery status.  
- Enables **donors and doctors** to see the impact of treatments and track outcomes transparently.  

**Conclusion:**  
This table is used for **historical tracking and transparency**, complementing the `patient_profiles` table without duplicating information.


###  Medical Sponsorship Workflow

1. **Donation Fulfillment**  
   - Once the required donation amount for a treatment request is fully collected, the patient is eligible to receive treatment.

2. **Patient Visits Hospital/Pharmacy**  
   - The patient goes to any hospital or pharmacy and presents that they have a donation.  
   - The hospital can verify the donation by checking the patient’s profile on the HealthPal website.

3. **Treatment and Verification**  
   - After the patient receives treatment, the hospital uploads verification evidence to the platform(sponsership_verification), such as:  
     - Receipt of treatment  
     - Optional patient acknowledgement  

4. **Fund Transfer**  
   - Once the verification is approved by the platform, the donated money is transferred to the hospital or pharmacy to cover the patient’s treatment.

## Feature 3: Medication & Equipment Coordination

**Purpose:**  
This feature allows patients to request critical medicines and medical equipment, while enabling NGOs, volunteers, hospitals, and pharmacies to fulfill these requests efficiently. It also maintains a real-time inventory system to track all available items.

---

### Sub-Features

1. **Medicine & Equipment Requests**  
   - Patients can request medicines or medical equipment like wheelchairs, oxygen tanks, or dialysis machines.  
   - Each request specifies the item, quantity needed, and delivery location.  
   - Requests are stored in the `medicine_requests` table.  

2. **Inventory Management**  
   - All medicines and equipment donated by NGOs, volunteers, or hospitals are tracked.  
   - Inventory items include information about:  
     - Quantity available  
     - Condition (for equipment)  
     - Expiry date (for medicines)  
     - Source (NGO, volunteer, hospital, or pharmacy)  

3. **Crowdsourced Inventory**  
   - Pharmacies, hospitals, and private donors can list surplus items for distribution.  
   - Items added by different sources are visible in the inventory system and can be assigned to requests.  

---

### Workflow

1. Patient submits a medicine or equipment request.  
2. System automatically checks inventory availability:  
   - If enough quantity exists → request status set to `available`  
   - If insufficient quantity → request status set to `unavailable`  
3. Available requests are displayed on the **source dashboard**:  
   - Each NGO, volunteer, hospital, or pharmacy sees requests for items they have in their inventory.  
4. Source actions:  
   - **Accept** → request status updated to `in_progress` and source commits to delivery  
   - **Reject** → request status updated to `rejected`; another source may fulfill it  
5. Delivery:  
   - Source delivers the item to the patient  
   - Upon delivery, request status is updated to `fulfilled`  
6. Feedback & tracking:  
   - Patient can optionally provide feedback  
   - Inventory is updated to reflect the fulfilled request  

---

### Database Considerations

- **Inventory Tables**: Track item details, quantity, condition, and source.  
- **Requests Table**: Track patient requests, assigned source, status, and fulfillment history.  

---

### Benefits

- Efficient coordination between patients and multiple sources.  
- Real-time tracking of inventory and requests.  
- Transparent fulfillment workflow ensuring accountability.  
- Supports both medicine and equipment management in one integrated system.



## Feature 4: Health Education & Public Health Alerts

### Overview
This feature enables verified hospitals, NGOs, and doctors to share **educational health content**, **public alerts**, and **community workshops** through the platform.  
It aims to improve public awareness, encourage preventive care, and deliver localized health guidance in Arabic.

The feature consists of three main modules:
1. **Localized Health Guides** – Informational articles and visual guides.
2. **Public Health Alerts** – Urgent updates about health risks or important community health notices.
3. **Workshops & Webinars** – Events hosted online or locally to raise health awareness.

---

### Implementation Overview

#### 1. Health Guides
- **Purpose:** Provide simplified  educational materials (first aid, chronic illness management, nutrition, maternal care, etc.).  
- **Publishing Flow:**
  1. Hospitals, doctors, or NGOs submit a new health guide.
  2. The system stores the guide as **pending**.
  3. **Admin approval** is required before it becomes public.
  4. Once approved, the guide is visible to all users in the *Health Education* section.

- **Database Table:** `health_guides`
Table health_guides {
  id int [pk, increment]
  title varchar
  category enum('first_aid', 'chronic_illness', 'nutrition', 'maternal_care', 'mental_health', 'other')
  description text
  media_url varchar [null]         // image, infographic, or video link
  language varchar [default: 'ar'] // usually Arabic
  created_by int [ref: > users.id] // doctor, NGO, or admin
  approved bool [default: false]
  approved_by int [ref: > users.id, null]
  created_at timestamp
  updated_at timestamp
}


###2. Public Health Alerts

- **Purpose:** Deliver real-time updates about disease outbreaks, environmental alerts, or urgent health needs.

- **Publishing Flow:**

1-Hospitals, NGOs, or doctors create an alert.

2-Alert requires admin approval before broadcast.

3-Once approved, alerts appear in the app’s Health Alerts section and trigger notifications to users in the affected area.

- **Database Table:** `health_alerts`
Table public_health_alerts {
  id int [pk, increment]
  title varchar
  message text
  alert_type enum('disease_outbreak', 'air_quality', 'urgent_need', 'general')
  severity enum('low', 'moderate', 'high', 'critical')
  country varchar [null]
  city varchar [null]            // e.g., Nablus, Ramallah
  published_by int [ref: > users.id] // hospital or admin
  is_active bool [default: true]
  created_at timestamp
  expires_at timestamp [null]
}


###3. Workshops & Webinars

- **Purpose:** Facilitate health awareness sessions hosted online or in local centers.

- **Publishing Flow:**

1-Authorized users (NGOs, hospitals, or doctors) create a workshop request.

2-Admin reviews and approves the event details.

3-Once approved, it becomes publicly visible, and users can join or register.

- **Database Table:** `workshops `
Table workshops {
  id int [pk, increment]
  title varchar
  description text
  date datetime
  duration int [note: 'Duration in minutes']
  location varchar [note: 'Online link or physical address']
  host_id int [ref: > users.id]
  status enum('pending', 'approved', 'rejected') [default: 'pending']
  created_at datetime
  updated_at datetime
}

### Permissions vs Verification

HealthPal allows hospitals, NGOs, and doctors to submit content while maintaining credibility through a verification badge system.

#### 1. Permissions
- All hospitals, NGOs, and doctors can submit health guides, alerts, or workshops.

### Verified Badge System

HealthPal uses a verified badge to indicate trusted hospitals, NGOs, and doctors. The badge ensures credibility while allowing unverified organizations to submit content.

 1. Verification Request
- When an organization (hospital, NGO, or doctor) registers, they can **optionally request verification**.
- The system flags them as `verification_requested = true`.
- fields in the `users` table:
verification_status enum('none','requested','verified','rejected') [default: 'none']
verification_requested_at timestamp [null]
verified_at timestamp [null]

2. Admin Review

Admin reviews the submitted organization’s credentials:

Official documents, licenses, registration numbers, or proof of identity.

Optionally cross-check via website, email, or direct contact.

Admin updates the verification_status to:

verified → organization receives a badge

rejected → organization is notified and can reapply later

3. Badge Display

Verified organizations show a badge next to their name on:

Health guides

Alerts

Workshops/Webinars

Profile page

Users can visually distinguish trusted sources from unverified ones.

## Mental Health & Trauma Support

HealthPal provides dedicated mental health support through **private consultations** and **support groups**. This feature is designed to assist patients dealing with trauma, PTSD, grief, chronic illness, disability, and other mental health challenges.

---

### 1. Mental Health Consultations

**Description:**  
Private one-on-one sessions between a patient and a therapist (doctor with `specialty = 'mental_health'`). These consultations are separate from support groups and focus on individualized care.

**Database Tables Involved:**
- `consultations` – stores general consultation details
- `mental_health_consultations` – stores mental health-specific details linked one-to-one with a consultation
- `consultation_slots` – used to schedule sessions

**Key Fields in `mental_health_consultations`:**
- `consultation_id` – reference to the main consultation
- `trauma_type` – type of trauma (e.g., war_trauma, loss, childhood, stress)
- `severity_level` – severity of the condition (mild, moderate, severe, critical)
- `anonymity` – whether the session should remain anonymous
- `age_group` – patient age group (child, teen, adult, senior)
- `group_support` – indicates if the patient is participating in support groups
- `session_focus` – main focus of the session
- `follow_up_required` – whether follow-up sessions are needed
- `follow_up_notes` – optional notes for follow-up guidance

**Features:**
- Private and secure sessions
- Scheduled via `consultation_slots`
- Optional follow-ups for ongoing care
- Therapist notes stored in `mental_health_consultations.notes` for session summary

---

### 2. Support Groups

**Description:**  
Moderated group sessions where multiple patients can interact and receive guidance from a therapist. Designed for peer support, community healing, and therapy extension.

**Database Tables Involved:**
- `support_groups` – stores group info (title, topic, mode, location, moderator)
- `support_group_messages` – stores messages sent within the group
- `users` – links patients and therapists

**Key Features:**
- Online or in-person meetings
- Max members controlled (`max_members`)
- Moderation by a therapist or admin (`moderator_id`)
- Group messaging for discussion and peer support

**Group Messaging Table (`support_group_messages`) Fields:**
- `group_id` – reference to the support group
- `sender_id` – who sent the message
- `message_text` – the message content
- `created_at` – timestamp

---

### 3. Anonymous Therapy Chat

**Description:**  
A real-time, on-demand one-on-one chat session between a therapist and a patient. The patient is assigned a system-generated pseudonym for privacy.

**Database Tables Involved:**
- `anonymous_sessions` – stores session metadata
- `anonymous_messages` – stores chat messages

**Key Fields:**
- `anonymous_sessions.session_token` – unique identifier for the session
- `pseudo_patient_name` – anonymized patient name
- `active` – session status
- `anonymous_messages.sender_role` – therapist or patient
- `message_text` – content of each message

**Features:**
- Instant access without pre-scheduling
- Full privacy with pseudonyms
- Real-time messaging between patient and therapist

---

### Summary

- **Private mental health consultations:** scheduled, one-on-one, secure  
- **Support groups:** optional, peer-supported, moderated, online or in-person  
- **Anonymous therapy chat:** real-time, on-demand, fully private  

This separation ensures patient privacy while still providing community support and flexible access to mental health services.


##Partnerships with NGOs & Medical Missions

This feature manages collaborations with verified NGOs, international medical teams, and local hospitals.
It enables coordinated missions, mobile clinics, and surgical camps to deliver care in underserved areas.

**Purpose:**

Verified NGO Network: Connect verified NGOs and hospitals conducting fieldwork or medical aid programs.

Mission Scheduling: Allow international and local doctors to organize missions and enable patients to register in advance.

Surgical Mission Tracker: Announce and manage specialist visits and surgery camps — helping local communities get notified and access care.

**Database Schema**
1. missions

Stores information about each NGO medical mission or outreach program.
Table missions {
  id int [pk, increment]
  title varchar
  description text
  doctor_id int [ref: > users.id]
  ngo_id int [ref: > users.id]
  location varchar
  start_datetime datetime
  end_datetime datetime
  registration_expiration datetime
  slots_available int
  slots_filled int [default: 0]
  status enum('upcoming','ongoing','completed','cancelled') [default: 'upcoming']
  created_at timestamp
  updated_at timestamp
}


**Description:**

Each mission is led by a doctor and organized by an NGO (both stored in the users table).

registration_expiration defines when signups close.

slots_available and slots_filled manage participation limits.

Patients can register using the mission_registrations table.

2. mission_registrations

Tracks patient participation in medical missions.
Table mission_registrations {
  id int [pk, increment]
  mission_id int [ref: > missions.id]
  patient_id int [ref: > users.id]
  registered_at timestamp
  attended bool [default: false]
}


**Description:**

Patients can register for upcoming missions.

attended indicates whether the patient actually attended the mission.

Registration closes automatically based on the mission’s registration_expiration.

**3. surgical_missions**

Used to manage surgical or specialist medical missions — no registration required.
Table surgical_missions {
  id int [pk, increment]
  title varchar
  description text
  doctor_id int [ref: > users.id]
  ngo_id int [ref: > users.id]
  location varchar
  start_datetime datetime
  end_datetime datetime
  status enum('upcoming','ongoing','completed','cancelled') [default: 'upcoming']
  created_at timestamp
  updated_at timestamp
}


**Description:**

Designed for surgical camps or specialist visits.

Unlike normal missions, patients do not register — doctors triage and select cases on-site.

These missions can later integrate with the notification system to alert communities.