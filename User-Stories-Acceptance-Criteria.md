# User Stories & Acceptance Criteria — Educator Registration Module

**Module:** Educator Services — Educator Registration  
**Portal:** Unified Digital Services Portal  
**Author:** Jinu Jain Samuel, Technical Writer / Business Analyst  
**Version:** 1.1  
**Last Updated:** June 2025

---

## About This Document

This document contains user stories and acceptance criteria for the Educator Registration module. Each story follows the standard format:

> **As a** [role], **I want to** [action], **so that** [benefit].

Acceptance criteria are written in **Given / When / Then** format to support QA test case creation.

---

## US-001 — New Educator Registration

**As an** educator,  
**I want to** complete a registration form on the portal,  
**so that** I can apply for my educator registration with the education authority.

**Priority:** High  
**Status:** Approved

### Acceptance Criteria

**AC-001.1 — Multi-step form display**
- **Given** I am on the Educator Registration landing page
- **When** I click "Start Registration"
- **Then** the system displays a multi-step form with steps: Personal Information, Contact Details, Professional Information, Document Upload, and Review & Submit

**AC-001.2 — Mandatory field validation**
- **Given** I am on any step of the registration form
- **When** I click "Next" or "Submit" with a mandatory field left empty
- **Then** the system highlights the empty field in red and displays the message "This field is required"
- **And** the form does not proceed to the next step

**AC-001.3 — Emirates ID format validation**
- **Given** I am on the Personal Information step
- **When** I enter an Emirates ID that does not match the format 784-YYYY-XXXXXXX-X
- **Then** the system displays an inline error: "Please enter a valid Emirates ID (e.g. 784-1990-1234567-8)"

**AC-001.4 — Successful submission**
- **Given** I have completed all steps and reviewed my application
- **When** I click "Submit Application"
- **Then** the system generates a unique Application Reference Number (ARN)
- **And** displays the ARN on a confirmation screen
- **And** sends a confirmation email to my registered email address within 5 minutes

---

## US-002 — Document Upload

**As an** educator,  
**I want to** upload my supporting documents during registration,  
**so that** the authority can verify my qualifications and identity.

**Priority:** High  
**Status:** Approved

### Acceptance Criteria

**AC-002.1 — Accepted file formats**
- **Given** I am on the Document Upload step
- **When** I attempt to upload a file
- **Then** the system accepts only PDF, JPG, and PNG formats
- **And** displays an error message "Only PDF, JPG, or PNG files are accepted" if another format is uploaded

**AC-002.2 — File size limit**
- **Given** I am uploading a document
- **When** the file size exceeds 5 MB
- **Then** the system rejects the upload and displays: "File size exceeds the 5 MB limit. Please upload a smaller file."

**AC-002.3 — Upload confirmation**
- **Given** I have successfully uploaded a document
- **When** the upload is complete
- **Then** the system displays the file name and a green checkmark next to the upload field
- **And** allows me to remove and re-upload if needed

**AC-002.4 — Total upload limit**
- **Given** I am uploading multiple documents
- **When** the combined size of all uploaded files exceeds 20 MB
- **Then** the system prevents further uploads and displays: "Total upload limit of 20 MB reached."

---

## US-003 — Application Status Tracking

**As an** educator,  
**I want to** track the status of my submitted application,  
**so that** I know where my application stands and what action is needed from my side.

**Priority:** High  
**Status:** Approved

### Acceptance Criteria

**AC-003.1 — Status visible after login**
- **Given** I have submitted a registration application
- **When** I log in to the portal and navigate to "My Applications"
- **Then** the system displays my application with the current status and submission date

**AC-003.2 — Status tracking by ARN**
- **Given** I have my Application Reference Number (ARN)
- **When** I enter the ARN in the application tracker (without logging in)
- **Then** the system displays the current application status

**AC-003.3 — All statuses displayed correctly**
- **Given** my application status has changed
- **When** I view my application
- **Then** the status displayed matches one of: Submitted, Under Review, Additional Info Required, Approved, or Rejected

**AC-003.4 — Notification on status change**
- **Given** my application status has been updated by the back-office
- **When** the status changes
- **Then** I receive an email notification within 10 minutes informing me of the new status

---

## US-004 — Back-Office Application Review

**As a** back-office officer,  
**I want to** review submitted educator applications from a work queue,  
**so that** I can approve, request more information, or reject applications efficiently.

**Priority:** High  
**Status:** Approved

### Acceptance Criteria

**AC-004.1 — Application appears in work queue**
- **Given** an educator has submitted a registration application
- **When** I log in to the back-office portal
- **Then** the new application appears in my work queue within 5 minutes of submission

**AC-004.2 — Application details visible**
- **Given** I open an application from the work queue
- **When** the application detail screen loads
- **Then** I can see the applicant's personal information, professional details, and all uploaded documents viewable inline

**AC-004.3 — Request additional information**
- **Given** I need more information from the applicant
- **When** I click "Request Additional Information" and enter a reason
- **Then** the system sends an automated notification to the applicant with my reason and a resubmission link
- **And** the application status changes to "Additional Info Required"

**AC-004.4 — Approve application**
- **Given** I have reviewed and verified the application
- **When** I click "Approve"
- **Then** the system updates the status to "Approved"
- **And** automatically generates and emails the Educator Registration Certificate to the applicant
- **And** updates the applicant's profile status to "Registered Educator"

**AC-004.5 — Reject application**
- **Given** the application does not meet the requirements
- **When** I select a rejection reason and click "Reject"
- **Then** the system updates the status to "Rejected"
- **And** sends a rejection notification to the applicant with the stated reason

---

## US-005 — Auto-Escalation of Stale Applications

**As a** back-office supervisor,  
**I want** applications that have not been actioned within 10 business days to be automatically escalated to me,  
**so that** no application is left unreviewed beyond the service level commitment.

**Priority:** Medium  
**Status:** Approved

### Acceptance Criteria

**AC-005.1 — Escalation trigger**
- **Given** an application has been in "Submitted" or "Under Review" status
- **When** 10 business days pass without any officer action
- **Then** the system automatically changes the application status to "Escalated"
- **And** moves the application to the Supervisor's escalation queue

**AC-005.2 — Supervisor notification**
- **Given** an application has been escalated
- **When** the escalation is triggered
- **Then** the back-office supervisor receives an email notification with the application ARN and the number of days elapsed

**AC-005.3 — Escalation visible on application record**
- **Given** I open an escalated application as a supervisor
- **When** the application detail screen loads
- **Then** an escalation banner is displayed showing: "Escalated on [date] — [X] days since submission"

---

*This document is a sanitized portfolio sample. All entity names, reference numbers, and identifiers are fictional.*
