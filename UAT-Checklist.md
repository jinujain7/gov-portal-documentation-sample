# UAT Sign-Off Checklist — Educator Registration Module

**Module:** Educator Services — Educator Registration  
**Portal:** Unified Digital Services Portal  
**Document Type:** User Acceptance Testing (UAT) Checklist  
**Author:** Jinu Jain Samuel, Technical Writer / Business Analyst  
**Version:** 1.0  
**UAT Round:** Round 1  
**Testing Period:** [Start Date] – [End Date]

---

## 1. Purpose

This checklist is used during UAT sessions to verify that the Educator Registration module functions as documented in the Functional Specification (v1.2) and meets business requirements. Business stakeholders and back-office testers use this document to record pass/fail results and sign off on module readiness.

---

## 2. Tester Information

| Field | Details |
|-------|---------|
| Tester Name | |
| Role | |
| Test Environment | UAT Environment — [URL] |
| Browser / Device | |
| Test Date | |
| Round | Round 1 |

---

## 3. Test Results Legend

| Symbol | Meaning |
|--------|---------|
| ✅ Pass | Feature works as expected |
| ❌ Fail | Feature does not work as expected |
| ⚠️ Partial | Feature partially works; minor issue noted |
| 🔁 Retest | Previously failed; retested after fix |
| N/A | Not applicable in this round |

---

## 4. UAT Test Cases

### Section A — Registration Form (Applicant Side)

| # | Test Case | Expected Result | Result | Notes |
|---|-----------|-----------------|--------|-------|
| A-01 | Navigate to Educator Registration landing page | Page loads with "Start Registration" button | | |
| A-02 | Click "Start Registration" | Multi-step form opens at Step 1: Personal Information | | |
| A-03 | Leave a mandatory field empty and click "Next" | Field highlighted in red; error message "This field is required" | | |
| A-04 | Enter Emirates ID in incorrect format | Inline error: "Please enter a valid Emirates ID" | | |
| A-05 | Enter Emirates ID in correct format (784-YYYY-XXXXXXX-X) | Field accepted; no error displayed | | |
| A-06 | Complete Step 1 and proceed to Step 2 | Step 2: Contact Details loads correctly | | |
| A-07 | Complete Steps 1–3 and proceed to Step 4 | Document Upload step displays all required upload fields | | |
| A-08 | Upload a PDF document under 5 MB | Upload succeeds; filename and green checkmark displayed | | |
| A-09 | Upload a file in unsupported format (e.g. .docx) | Error: "Only PDF, JPG, or PNG files are accepted" | | |
| A-10 | Upload a file exceeding 5 MB | Error: "File size exceeds the 5 MB limit" | | |
| A-11 | Attempt to exceed 20 MB total upload | Error: "Total upload limit of 20 MB reached" | | |
| A-12 | Remove an uploaded document and re-upload | Old file removed; new file uploaded successfully | | |
| A-13 | Complete all steps and reach Review & Submit | All entered data summarized correctly; Edit option available | | |
| A-14 | Edit data from the Review step | Returns to correct step; data editable | | |
| A-15 | Submit completed application | ARN generated and displayed on confirmation screen | | |
| A-16 | Check email after submission | Confirmation email received with ARN within 5 minutes | | |

---

### Section B — Application Status Tracking (Applicant Side)

| # | Test Case | Expected Result | Result | Notes |
|---|-----------|-----------------|--------|-------|
| B-01 | Log in and navigate to "My Applications" | Submitted application visible with status "Submitted" | | |
| B-02 | Track application using ARN (without login) | Current status displayed correctly | | |
| B-03 | Verify status changes reflect correctly | Status updates to "Under Review" when officer opens application | | |
| B-04 | Check email when status changes | Email notification received within 10 minutes of status change | | |

---

### Section C — Back-Office Application Review

| # | Test Case | Expected Result | Result | Notes |
|---|-----------|-----------------|--------|-------|
| C-01 | Log in as Back-Office Officer | Back-office dashboard loads; work queue visible | | |
| C-02 | Verify new application appears in work queue | Application visible within 5 minutes of applicant submission | | |
| C-03 | Open application from work queue | Applicant details, professional info, and documents displayed | | |
| C-04 | View uploaded documents inline | Documents viewable without downloading | | |
| C-05 | Click "Request Additional Information" without entering reason | Error: reason field is mandatory | | |
| C-06 | Submit request for additional information with reason | Status changes to "Additional Info Required"; applicant notified | | |
| C-07 | Click "Reject" and select rejection reason | Status changes to "Rejected"; rejection email sent to applicant | | |
| C-08 | Click "Approve" on a complete application | Status changes to "Approved"; certificate generated and emailed | | |
| C-09 | Verify applicant profile after approval | Applicant's profile status shows "Registered Educator" | | |

---

### Section D — Auto-Escalation

| # | Test Case | Expected Result | Result | Notes |
|---|-----------|-----------------|--------|-------|
| D-01 | Verify application escalates after 10 business days inaction | Status changes to "Escalated"; moved to supervisor queue | | |
| D-02 | Check supervisor email on escalation | Supervisor receives email with ARN and days elapsed | | |
| D-03 | Open escalated application as supervisor | Escalation banner displayed with date and days since submission | | |

---

### Section E — Notifications

| # | Test Case | Expected Result | Result | Notes |
|---|-----------|-----------------|--------|-------|
| E-01 | Application submitted | Email + SMS received by applicant | | |
| E-02 | Status changes to "Under Review" | Email received by applicant | | |
| E-03 | Additional information requested | Email + SMS received by applicant | | |
| E-04 | Application approved | Email with certificate received by applicant | | |
| E-05 | Application rejected | Email with reason received by applicant | | |

---

## 5. Defects Logged

| Defect ID | Section | Description | Severity | Status |
|-----------|---------|-------------|----------|--------|
| | | | | |
| | | | | |

*Log any failed test cases here with reference to the test case number.*

---

## 6. UAT Summary

| Category | Count |
|----------|-------|
| Total Test Cases | 32 |
| Passed | |
| Failed | |
| Partial / Retest | |
| Not Applicable | |

**Overall UAT Status:** ☐ Pass — Ready for Go-Live &nbsp;&nbsp; ☐ Conditional Pass — Minor Issues &nbsp;&nbsp; ☐ Fail — Rework Required

---

## 7. Sign-Off

| Role | Name | Signature | Date |
|------|------|-----------|------|
| Business Stakeholder | | | |
| Back-Office Lead | | | |
| QA Lead | | | |
| Technical Writer | Jinu Jain Samuel | | |

---

## 8. Notes & Observations

*(Record any general observations, environment issues, or out-of-scope items noted during testing)*

---

*This document is a sanitized portfolio sample. All entity names, reference numbers, and identifiers are fictional.*
