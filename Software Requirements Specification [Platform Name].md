# Software Requirements Specification: \[Platform Name\]

Version 0.1 (draft) · Nov 27, 2026 · @Anything

## 1. Introduction

### 1.1 Purpose

This SRS defines the functional and non-functional requirements of \[Platform Name\], a web platform that connects participating hospitals to share critical medical resources and to keep one lifelong electronic health record ("A to Z") per patient. It is written for the development team, testers and project supervisors, and is the baseline for design, implementation and acceptance testing.

### 1.2 Scope

&#91;Platform Name\] lets hospitals publish and search blood units, ICU beds and neonatal incubators / NICU capacity, and request them from one another through a two-stage approval. It keeps a longitudinal health record per patient, accessible across hospitals to authorised doctors and nurses, read-only to the patient, All access to medical data is authenticated, role-checked, logged and notified to the patient.

The platform does not replace hospitals' internal management systems and does not make clinical decisions.

### 1.3 Definitions, acronyms and abbreviations

| Term | Meaning |
| --- | --- |
| A to Z | The lifelong electronic health record feature |
| EHR | Electronic health record |
| ICU | Intensive care unit |
| NICU | Neonatal intensive care unit (incubators) |
| Resource | A shareable item a hospital publishes: blood unit, ICU bed or incubator |
| Requesting hospital | Hospital where the patient needing the resource is |
| Providing hospital | Hospital that holds the resource |
| Hold | Quantity reserved by a pending request, not yet deducted |
| Hospital Account | The hospital's administrative account (hospital admin) |
| Admin | Platform administrator |
| Syndicate no. | Doctor's medical syndicate (licensing body) membership number |
| National ID | Government identifier used as the patient lookup key |
| Emergency access | Read-only record access by a doctor without an account, with a stated reason |
| TBD | To be decided; listed in Appendix A |

### 1.4 References

- Chapter 1: Introduction (Chapter 1(2).docx)
- Use case diagrams: overview, patient, doctor and nurse, medical resource requests
- Activity diagrams: registration v2, medical record v2, search and request v3, manage resources v3
- Sequence diagrams: registration; search and request; patient views own record; employee accesses record; employee adds or amends data; unregistered doctor emergency access; coordinator manages resources

### 1.5 Overview

Section 2 describes the product context, users and constraints. Section 3 lists the specific requirements, each with an ID (FR- functional, DR- data, IR- interface, NFR- non-functional). Appendix A lists open issues; Appendix B maps requirements to the source diagrams.

## 2. Overall description

### 2.1 Product perspective

&#91;Platform Name\] is a new, centrally hosted web application shared by all participating hospitals. It has three tiers, as shown in the sequence diagrams: a web app (client), the hospital system (application server) and a database. It sits beside each hospital's existing internal systems and does not integrate with them in this version; data is entered through the platform.

### 2.2 Product functions

1. Registration and approval of patient, employee and hospital accounts.
2. Authentication, sessions and role-based access control.
3. A to Z health record: view, add, amend (with patient approval) and emergency access.
4. Newborn records linked to a guardian.
5. Resource management by coordinators, with Hospital Account approval.
6. Cross-hospital resource search.
7. Resource requests with two-stage approval and quantity holds.
8. Request tracking, notifications and audit logging.

### 2.3 User classes and characteristics

| User class | Account | Approval to activate | Main use |
| --- | --- | --- | --- |
| Patient | Self-registered or created by staff | None | View own record, request resources, approve amendments |
| Nurse | Employee of one hospital | Hospital Account | Add notes, labs, vitals; view records; request resources |
| Doctor | Employee of one hospital | Hospital Account, then Admin | Add diagnoses, medications, treatments; amend records; transfers |
| Resource Coordinator (ICU, NICU or Blood Bank) | Employee of one hospital | Hospital Account | Manage assigned resources; review outgoing and incoming requests |
| Hospital Account | Hospital | Admin | Approve employees and resource changes; manage hospital info |
| Admin | Platform | Pre-provisioned | Approve hospitals and doctors |
| Unregistered doctor | None | None | Emergency read-only record access |
| Visitor / family | None | None | Search resources (view only) |

### 2.4 Operating environment

A web browser on desktop or mobile, connecting over the internet to a central server and database. Specific browsers, hosting and stack are TBD (A-16).

### 2.5 Design and implementation constraints

- Patients are identified by national ID.
- Medical data must be handled under applicable health-data protection law (jurisdiction TBD, A-15).
- The system must not overwrite medical history; changes create versions.
- Clinical decisions remain with clinicians; the system only displays information.

### 2.6 Assumptions and dependencies

- Each employee belongs to exactly one hospital.
- Hospitals keep their published resource quantities up to date.
- Doctors' syndicate numbers and hospitals' tax numbers are verified manually by the Admin.
- Users have email addresses for login and notifications.

## 3. Specific requirements

Requirements use "shall" for mandatory behaviour. Each traces to a source diagram in Appendix B.

### 3.1 Functional requirements: accounts, access and records

#### 3.1.1 Registration (FR-REG)

| ID | Requirement |
| --- | --- |
| FR-REG-01 | The system shall offer one registration page where the user selects account type: Patient, Employee or Hospital, and shall show the matching form. |
| FR-REG-02 | A Patient registration shall collect personal data, email and password. |
| FR-REG-03 | A Hospital registration shall collect hospital information, email, password, tax number and card (document). |
| FR-REG-04 | An Employee registration shall collect personal information, email, password and the selected hospital. A Doctor shall also provide a syndicate number and a card photo. |
| FR-REG-05 | The system shall validate format and uniqueness of submitted data and show validation errors when invalid. |
| FR-REG-06 | A valid Patient account shall be saved as active immediately. |
| FR-REG-07 | A valid Hospital account shall be saved as pending and the Admin notified. The Admin shall review tax number and documents and approve (activate, notify hospital) or reject (notify hospital). |
| FR-REG-08 | For an Employee, the system shall check the selected hospital is registered and active, otherwise show "Hospital not registered". |
| FR-REG-09 | A valid Employee account shall be saved as pending and the Hospital Account notified. The Hospital Account shall approve or reject; rejection notifies the employee. |
| FR-REG-10 | On approval, the Hospital Account shall set the employee's role and assigned resource type(s). |
| FR-REG-11 | A non-doctor employee approved by the hospital shall be activated, linked to the hospital and notified. |
| FR-REG-12 | A Doctor approved by the hospital shall be sent to the Admin, who reviews the syndicate number and card photo and then activates (link to hospital, notify) or rejects (notify). |

#### 3.1.2 Authentication and authorisation (FR-AUTH)

| ID | Requirement |
| --- | --- |
| FR-AUTH-01 | On opening the platform, the system shall check for a valid session and, if none, show the login page. |
| FR-AUTH-02 | The system shall authenticate users by email and password, create a session on success and show an error on failure. |
| FR-AUTH-03 | Only active accounts shall be able to log in. |
| FR-AUTH-04 | Users shall be able to log out, ending the session. |
| FR-AUTH-05 | Access to other patients' medical records shall be limited to employees with role Doctor or Nurse; other roles shall see "No access to medical records". |
| FR-AUTH-06 | All authorisation checks shall be enforced on the server. |

#### 3.1.3 Patient record access (FR-REC)

| ID | Requirement |
| --- | --- |
| FR-REC-01 | A logged-in patient shall view their own profile and record read-only: diagnoses, medications, treatment history and lab results. |
| FR-REC-02 | A Doctor or Nurse shall look up a patient by national ID. |
| FR-REC-03 | If no patient exists for that national ID, the system shall show "Patient not found" and let the Doctor or Nurse create the patient account and record. |
| FR-REC-04 | The system shall display the patient's profile and record to the Doctor or Nurse. |
| FR-REC-05 | Every record view shall be logged (FR-AUD) and, for staff and emergency views, notified to the patient (FR-NOT). |
| FR-REC-06 | A Doctor or Nurse shall be able to create a newborn record and link it to a guardian's record. Detailed behaviour TBD (A-4). |

#### 3.1.4 Adding and amending medical data (FR-MED)

| ID | Requirement |
| --- | --- |
| FR-MED-01 | A Doctor shall be able to add diagnoses, medications and treatments. |
| FR-MED-02 | A Nurse shall be able to add nursing notes, lab results and vitals (blood pressure, blood glucose, pulse). |
| FR-MED-03 | The system shall validate entered data and show validation errors when invalid. |
| FR-MED-04 | A new entry shall be saved directly with author, hospital and timestamp, logged, and the patient notified. |
| FR-MED-05 | Only a Doctor shall be able to amend an existing entry; any other role shall receive "Access denied". |
| FR-MED-06 | A Doctor's amendment shall be saved as pending and not applied, and the patient notified to review it. |
| FR-MED-07 | The patient shall approve or reject the pending amendment. |
| FR-MED-08 | On approval, the system shall save the amendment as a new version with doctor, hospital and timestamp, keep prior versions, log it and confirm to the doctor. |
| FR-MED-09 | On rejection, the entry shall stay unchanged and the doctor shall see "Update rejected". |

#### 3.1.5 Emergency access (FR-EMG)

| ID | Requirement |
| --- | --- |
| FR-EMG-01 | A doctor without an account shall be able to enter name, licence number and hospital and declare an emergency. |
| FR-EMG-02 | If not an emergency, the system shall redirect to login / register. |
| FR-EMG-03 | In an emergency, the doctor shall enter an emergency reason and the patient's national ID. |
| FR-EMG-04 | If the patient exists, the system shall show an emergency summary (blood type, allergies, chronic diseases, current medications), then the medical record read-only. Otherwise it shall show "Patient not found". |
| FR-EMG-05 | Emergency access shall never allow editing. |
| FR-EMG-06 | Each emergency access shall be logged with doctor name, licence number, hospital, reason and time, and the patient notified. |
| FR-EMG-07 | Verification and abuse controls for emergency access are TBD (A-1). |

### 3.2 Functional requirements: resources and requests

#### 3.2.1 Resource management (FR-RES)

| ID | Requirement |
| --- | --- |
| FR-RES-01 | A Resource Coordinator shall see "My Resources": the resources of their hospital of the type(s) assigned to them. |
| FR-RES-02 | Only the coordinator responsible for a resource type shall add, edit or delete resources of that type. |
| FR-RES-03 | A resource shall have type, subtype where relevant (e.g. blood group), quantity and availability. |
| FR-RES-04 | Adding a resource or editing its quantity shall be validated, saved as a pending change and sent to the Hospital Account. |
| FR-RES-05 | The Hospital Account shall approve (apply change, update public list, notify coordinator) or reject (notify coordinator). |
| FR-RES-06 | Deleting a resource shall take effect immediately and update the public list. |
| FR-RES-07 | Deducting quantity after an approved request shall need no approval. |
| FR-RES-08 | When a resource's quantity drops below 1, the system shall remove it from the available list automatically. |
| FR-RES-09 | Hospital Accounts shall be able to manage hospital information and users. Details TBD (A-10). |

#### 3.2.2 Resource search (FR-SRCH)

| ID | Requirement |
| --- | --- |
| FR-SRCH-01 | Any user, logged in or not, shall search resources across all hospitals by type or hospital. |
| FR-SRCH-02 | Results shall show resource, hospital and available quantity (total minus held). |
| FR-SRCH-03 | The "Request Resource" action shall be shown only to logged-in, eligible users. Others see results view-only. |
| FR-SRCH-04 | Blood search shall support blood group. Compatibility matching is TBD (A-11). |

#### 3.2.3 Resource requests (FR-REQ)

| ID | Requirement |
| --- | --- |
| FR-REQ-01 | A patient (after consulting a doctor or nurse) or eligible staff member shall request a resource by selecting resource, providing hospital and quantity. |
| FR-REQ-02 | A requesting-hospital coordinator shall create a request on behalf of a patient without an account, entering patient data, condition, resource and quantity. |
| FR-REQ-03 | The system shall check available quantity; if insufficient, show "Resource unavailable" and not create the request. |
| FR-REQ-04 | On creation the system shall save the request with status Sent and hold the requested quantity. |
| FR-REQ-05 | A request from a patient account shall go to the requesting hospital's coordinator in "Patients' Needs", who confirms the patient is still in the hospital and approves or rejects. |
| FR-REQ-06 | On requesting-hospital approval, or directly for coordinator-created requests, the system shall send the request with hospital and patient data to the providing hospital's coordinator in "Incoming Requests". |
| FR-REQ-07 | The providing-hospital coordinator shall approve or reject. |
| FR-REQ-08 | On any rejection the system shall release the held quantity and notify the requesting hospital and requester. |
| FR-REQ-09 | On final approval the system shall deduct the quantity, apply FR-RES-08, and notify the requesting hospital and requester. |
| FR-REQ-10 | Concurrent requests for the same resource shall be processed in order received; each re-checks available quantity. |
| FR-REQ-11 | Requesters shall track status of their requests in "My Requests". |
| FR-REQ-12 | Patient and newborn transfers and blood transfer coordination after approval are TBD (A-9). |

#### 3.2.4 Notifications (FR-NOT)

| ID | Requirement |
| --- | --- |
| FR-NOT-01 | The system shall notify a patient when staff or an emergency doctor views their record, when an entry is added, and when an amendment awaits their approval. |
| FR-NOT-02 | The system shall notify Admin, Hospital Account, coordinators and requesters of each approval step that concerns them, as described in FR-REG, FR-RES and FR-REQ. |
| FR-NOT-03 | Notifications shall be visible in the app. Other channels (email, SMS) are TBD (A-13). |

#### 3.2.5 Audit (FR-AUD)

| ID | Requirement |
| --- | --- |
| FR-AUD-01 | The system shall log every view, creation and amendment of medical data, with actor, role, hospital, patient, action and timestamp. |
| FR-AUD-02 | Emergency access logs shall also hold licence number and reason. |
| FR-AUD-03 | Audit logs shall be append-only and not editable by any user. |
| FR-AUD-04 | Who may read audit logs is TBD (A-14). |

### 3.3 Data requirements (DR)

#### 3.3.1 Main entities

| ID | Entity | Key attributes |
| --- | --- | --- |
| DR-01 | User | email (unique), password hash, account type, status |
| DR-02 | Patient | national ID (unique), demographics, blood type, optional login, guardian link (newborns) |
| DR-03 | Hospital | name, contact, tax number, documents, status |
| DR-04 | Employee | user, hospital, role, assigned resource types, syndicate number and card photo (doctors), hospital approval, admin approval |
| DR-05 | Medical entry | patient, category (diagnosis, medication, treatment, allergy, chronic disease, nursing note, lab result, vital), content, author, hospital, timestamp, version, previous version |
| DR-06 | Amendment | target entry, proposed content, doctor, status, decision time |
| DR-07 | Emergency access | doctor name, licence number, hospital, reason, patient, time |
| DR-08 | Resource | hospital, type, subtype, quantity, held quantity, availability |
| DR-09 | Resource change | resource (or new), action, proposed values, coordinator, status |
| DR-10 | Resource request | requester, patient or inline patient data, requesting hospital, providing hospital, resource, quantity, origin, status, timestamps |
| DR-11 | Notification | recipient, type, related item, read flag, time |
| DR-12 | Audit log | actor, role, hospital, patient, action, reason, time |

DR-13: Medical entries and audit logs shall never be physically deleted. Retention period is TBD (A-15).

#### 3.3.2 State models

| Object | States | Transitions |
| --- | --- | --- |
| Patient account | Active | Created active |
| Hospital account | Pending, Active, Rejected | Admin approves or rejects |
| Employee (non-doctor) | Pending, Active, Rejected | Hospital approves or rejects |
| Employee (doctor) | Pending hospital, Pending admin, Active, Rejected | Hospital approves, then Admin approves; either may reject |
| Amendment | Pending, Approved, Rejected | Patient decides |
| Resource change | Pending, Approved, Rejected | Hospital Account decides |
| Resource request (patient origin) | Sent, Approved by requesting hospital, Approved, Rejected | Requesting coordinator, then providing coordinator |
| Resource request (coordinator origin) | Sent, Approved, Rejected | Providing coordinator decides |

Quantity rule: hold on Sent, release on Rejected, deduct on Approved, performed atomically with the status change.

### 3.4 External interface requirements (IR)

| ID | Requirement |
| --- | --- |
| IR-01 | User interface: a responsive web app with pages for Register, Login, My Record, Patient Lookup, Add / Edit Data, Pending Amendments, Emergency Access, Resources (search), My Resources, Patients' Needs, Incoming Requests, My Requests, Approvals and Notifications. |
| IR-02 | Software interface: the web app shall talk to the server through an HTTPS API. |
| IR-03 | Communication: notifications in-app; email / SMS gateway TBD (A-13). |
| IR-04 | Hardware: no special hardware. Card photos and documents are uploaded as image or PDF files. |
| IR-05 | No integration with hospitals' internal systems in this version. |

### 3.5 Non-functional requirements (NFR)

| ID | Category | Requirement |
| --- | --- | --- |
| NFR-SEC-01 | Security | All traffic shall use HTTPS. |
| NFR-SEC-02 | Security | Passwords shall be stored hashed with a modern salted algorithm. |
| NFR-SEC-03 | Security | Medical data and uploaded documents shall be encrypted at rest. |
| NFR-SEC-04 | Security | Sessions shall expire after inactivity (duration TBD, A-16). |
| NFR-SEC-05 | Security | Access shall follow least privilege by role and hospital, enforced server-side. |
| NFR-PRV-01 | Privacy | Medical data shall be shown only to the patient, authorised doctors and nurses, and emergency access. |
| NFR-PRV-02 | Privacy | Unauthenticated users shall see resource availability only, never patient data. |
| NFR-AUD-01 | Auditability | Every access to medical data shall be traceable to a person, hospital and time. |
| NFR-INT-01 | Integrity | Medical history shall be versioned, never overwritten. |
| NFR-INT-02 | Integrity | Resource quantities shall never go below zero or double-allocate under concurrent requests. |
| NFR-AVL-01 | Availability | The system supports emergencies, so it shall target high availability (figure TBD, A-16). |
| NFR-PERF-01 | Performance | Record lookup and resource search shall respond quickly (target TBD, A-16). |
| NFR-SCL-01 | Scalability | New hospitals, departments and resource types shall be addable without redesign. |
| NFR-USE-01 | Usability | Emergency summary shall be reachable in the fewest possible steps. |
| NFR-CMP-01 | Compliance | The system shall comply with the applicable health-data protection law (TBD, A-15). |

## Appendix A: Open issues

| ID | Issue | Affects |
| --- | --- | --- |
| A-1 | Emergency access does not verify the doctor's identity or licence, and shows the full record, not only the summary. Decide on verification, limits and scope. | FR-EMG |
| A-2 | Any doctor or nurse can open any patient's record; no care-relationship or hospital check. | FR-REC-02 |
| A-3 | Patient approval of amendments has no path for unconscious, minor, newborn or deceased patients, and no timeout. | FR-MED-06/07 |
| A-4 | Newborns may lack a national ID; newborn record and guardian link have no detailed flow; guardian access to the child's record is undefined. | FR-REC-06 |
| A-5 | How a patient created by staff receives login credentials. | FR-REC-03 |
| A-6 | Coordinator model: one Resource Coordinator with assigned types, or separate ICU / NICU / Blood Bank coordinators. This SRS assumes the first. | FR-RES |
| A-7 | ICU beds and incubators are reusable; no rule returns them to availability when freed. Auto-removal at zero also loses history; a soft "unavailable" state is recommended. | FR-RES-08, FR-REQ-09 |
| A-8 | Deleting a resource needs no approval while adding one does. Confirm intended. Requests with holds have no expiry or cancel. | FR-RES-06, FR-REQ-04 |
| A-9 | Lifecycle after approval (in transit, delivered, completed, cancelled) and patient, newborn and blood transfer flows are undefined. | FR-REQ-12 |
| A-10 | Manage hospital information and users has no flow. | FR-RES-09 |
| A-11 | Whether blood search matches compatible groups or exact group only. | FR-SRCH-04 |
| A-12 | Who is "eligible" to request; diagrams list family and visitors, who have no accounts. | FR-SRCH-03 |
| A-13 | Notification channels beyond in-app. | FR-NOT-03 |
| A-14 | Who can read audit logs (patient, hospital, Admin). | FR-AUD-04 |
| A-15 | Governing law, data retention period and consent rules. | DR-13, NFR-CMP-01 |
| A-16 | Technology stack, browsers, session timeout, availability and response-time targets; nurses have no way to correct their own entries; the platform name. | 2.4, NFR |

## Appendix B: Traceability

| Requirements | Source |
| --- | --- |
| 1, 2, NFR-SCL, NFR-PRV | Chapter 1 |
| FR-REG | Registration activity diagram v2; registration sequence diagram |
| FR-AUTH, FR-REC-01 | Patient Views Own Medical Record; Medical Record activity diagram v2 (part 1) |
| FR-REC-02 to 05 | Employee Accesses Patient Record; Medical Record activity diagram (part 2) |
| FR-MED | Employee Adds or Amends Medical Data; Medical Record activity diagram (part 2) |
| FR-EMG | Unregistered Doctor Emergency Access; Medical Record activity diagram (part 3) |
| FR-RES | Manage Resources activity diagram v3; Coordinator Manages Resources sequence |
| FR-SRCH, FR-REQ | Search and Request activity diagram v3; search / request sequence diagrams |
| FR-REC-06, FR-REQ-12, FR-RES-09 | Use case overview; doctor and nurse use case; medical resource requests use case |
| Patient functions | Patient use case |
