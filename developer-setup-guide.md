
---
id: developer-setup-guide
title: Developer Setup Guide
sidebar_label: Developer Setup Guide
sidebar_position: 1
# slug: /onboarding/developer-setup
# description: End-to-end developer environment setup covering Jira, CA Account, Fabric Workspace, Azure AD, and VDI (Citrix).
---

> **Audience:** New developers • **Owner:** Application/IT • **Last Updated:** 2026-03-18

## 🏠 Overview

This guide walks you through the end-to-end setup required for a developer: Jira access, CA Account, Fabric Workspace, Azure AD account, and VDI (Citrix). It also includes a checklist, step-by-step instructions, key contacts, URLs, and troubleshooting.

### Setup Overview

| Step | Task                         | Contact / Owner | Approval Needed | Status      | Notes                               |
|:----:|------------------------------|-----------------|-----------------|-------------|-------------------------------------|
| 1    | Raise Jira Access Request    | Amanda          | Yes — Amanda    | Not Started | Raise on Day 1                      |
| 2    | CA Account Creation          | Amanda          | Yes — Amanda    | Not Started | Wait for Jira approval first        |
| 3    | Fabric Workspace Access      | Nikhil          | Yes — Nikhil    | Not Started | Contact Nikhil directly             |
| 4    | AD Account Setup (Azure AD)  | IT Team         | Yes — IT        | Not Started | Fill AD Objects form                |
| 5    | VDI Setup (Citrix)           | Self            | No              | Not Started | AD account must be active first     |

### Key Contacts

| Contact  | Role                    | Responsible For                                         | How to Reach |
|----------|-------------------------|----------------------------------------------------------|--------------|
| Amanda   | Application Owner       | Jira Access Approval; CA Account Approval                | Email / Teams|
| Nikhil   | Fabric Workspace Owner  | Fabric Workspace Access                                  | Email / Teams|
| IT Support | IT / Azure AD Team    | AD Account Processing; VDI Issues                        | IT Help Desk |

---

## ✅ Setup Checklist — Tracker

Tick off each item as you complete it. Contact the listed owner if you are stuck.

**Overall Progress:** `0 of 17 tasks completed`

### Step 1 — Jira Access Request
- [ ] 1a — Open Jira Access Request portal URL (Contact/Approver: Amanda)
- [ ] 1b — Raise an Access Request ticket in Jira (Amanda)
- [ ] 1c — Fill in all required fields in the ticket form (Amanda)
- [ ] 1d — Submit the Jira request ticket (Amanda)
- [ ] 1e — Receive approval confirmation email from Amanda (Amanda)
- [ ] 1f — Log into Jira and confirm access is active

### Step 2 — CA Account Creation
- [ ] 2a — Open CA Account knowledge base URL (Amanda)
- [ ] 2b — Read the CA Account creation documentation (Amanda)
- [ ] 2c — Submit the CA Account creation request (Amanda)
- [ ] 2d — Receive CA Account approval from Amanda (Amanda)
- [ ] 2e — Log into CA tool and confirm access is active

### Step 3 — Fabric Workspace Access
- [ ] 3a — Contact Nikhil via email or Teams to request access (Nikhil)
- [ ] 3b — Receive Fabric Workspace access confirmation (Nikhil)
- [ ] 3c — Log into `app.fabric.microsoft.com` and confirm workspace visibility

### Step 4 — AD Account Setup (Azure Active Directory)
- [ ] 4a — Open the **Manage AD Objects** form URL (via VDI) (IT Team)
- [ ] 4b — Complete and submit the AD Objects form (IT Team)
- [ ] 4c — Receive AD account activation confirmation (IT Team)
- [ ] 4d — Log in using AD credentials and confirm access

### Step 5 — VDI Setup (Citrix)
- [ ] 5a — Download the correct Citrix Workspace installer for your OS
- [ ] 5b — Install Citrix Workspace on your computer
- [ ] 5c — Open Citrix and enter the company Store URL (IT Team)
- [ ] 5d — Log into Citrix using AD account credentials
- [ ] 5e — Launch VDI desktop and confirm it loads correctly

---

## 📋 Step-by-Step Guide

### Step 1 — Jira Access Request (Contact/Approver: **Amanda**)
**Reference URL:** https://lilly-jira.atlassian.net/jira/dashboards/last-visited

1. Open the Jira Access Request URL.
2. Log in with your company credentials.
3. Click **Create / Raise a Request**.
4. Select **Access Request** as the request type.
5. Fill in: *Full name, Employee ID, System needed, Manager name, Business justification*.
6. Submit the request — you will receive a confirmation email with a ticket number.
7. Wait for Amanda to approve — you will be notified by email.
8. Once approved, log into Jira and verify you can see the relevant projects.

> **Note:** Do not follow up within the first business day. If no response after 2 days, contact Amanda directly.

### Step 2 — CA Account Creation (Contact/Approver: **Amanda**)
**Reference URL:** https://lilly.service-now.com/ec?id=sc_cat_item&table=sc_cat_item&sys_id=e13fbee5db02ef002ca37b5f29961996&searchTerm=Manage%20Active%20Directory%20(AD)%20Objects

1. Open the CA Account URL.
2. Read the CA Account creation documentation on the page.
3. Follow the on-page instructions to submit your account creation request.
4. Amanda will approve — you will receive an email confirmation.
5. Once approved, log in to the CA tool using the same URL.
6. Confirm access to the relevant knowledge base documents.

> **Note:** Bookmark the CA tool URL once active — you will use it regularly for internal documentation.

### Step 3 — Fabric Workspace Access (Contact/Approver: **Nikhil**)

1. Contact Nikhil via email or Microsoft Teams.
2. Include: *Full name, Company email, Workspace(s) required, Project name*.
3. Nikhil will provision access and confirm via email.
4. Once confirmed, open https://app.fabric.microsoft.com.
5. Log in with your Office 365 / company credentials.
6. Confirm the workspace is visible in the left-hand workspace list.

> **Note:** Fabric Workspace access depends on your AD account (Step 4) being active. Complete Step 4 if the workspace is not visible.

### Step 4 — AD Account Setup (Azure Active Directory) (Contact/Approver: **IT Team**)
**Reference URL:** https://lilly.service-now.com/ec?id=sc_cat_item&table=sc_cat_item&sys_id=e13fbee5db02ef002ca37b5f29961996&searchTerm=Manage%20Active%20Directory%20(AD)%20Objects

1. Access the **AD Objects** form URL from within the VDI environment (Step 5 first).
2. Log in with your company credentials if prompted.
3. Complete the form: *First Name, Last Name, Employee ID, Department, Manager, Role, Access Level (Developer).* 
4. Add justification: *"New developer onboarding"*.
5. Submit the completed form.
6. IT will process and notify you when your AD account is active.
7. Log in using your AD credentials to confirm access.

> **Note:** Your AD account must be active before VDI and Fabric Workspace work fully. Complete this as early as possible.

### Step 5 — VDI Setup (Citrix) (Contact/Approver: **Self / IT Support**)
**Reference URL:** https://www.citrix.com/downloads/workspace-app/windows/

1. Open the Citrix download URL.
2. Select the installer for your OS (Windows or Mac).
3. Run the installer and follow the on-screen wizard — accept all defaults.
4. Once installed, open **Citrix Workspace**.
5. When prompted, enter your **company Store URL** (provided by IT).
6. Click **Add / Continue**.
7. Enter your **AD account credentials** (username and password from Step 4).
8. Click **Log In** — your virtual desktop will appear.
9. Double-click the virtual desktop to launch it.
10. Wait for the VDI session to load fully (2–3 mins on first launch).
11. Verify internal systems are accessible from within the VDI.

> **Note:** If Citrix login fails, confirm your AD account (Step 4) is fully active. Contact IT support if the issue persists after 24 hours.

---

## 🔗 URLs & References

> Update the URLs below with the actual links before distributing this document to developers.

| Step | System / Tool           | Purpose                                   | URL |
|:----:|-------------------------|-------------------------------------------|-----|
| 1    | Jira                    | Raise Access Request ticket                | https://lilly-jira.atlassian.net/jira/dashboards/last-visited |
| 2    | CA Account Tool         | CA Account creation knowledge base         | *(URL Needed)* |
| 3    | Microsoft Fabric        | Fabric Workspace portal                    | https://app.fabric.microsoft.com/groups/7143f6a8-aa95-4c6b-b46e-89120321a722/list?experience=fabric-developer |
| 4    | AD Objects Form         | Manage Active Directory (AD) Objects form  | https://lilly.service-now.com/ec?id=sc_cat_item&table=sc_cat_item&sys_id=e13fbee5db02ef002ca37b5f29961996&searchTerm=Manage%20Active%20Directory%20(AD)%20Objects |
| 5    | Citrix Workspace        | Download Citrix Workspace installer        | https://accounts.cloud.com/core/company/signin-policy |
| 5    | Microsoft Azure AD      | Azure Active Directory portal (IT use)     | https://portal.azure.com |

**How to update URLs in this document**
1. Find any URL marked with *URL Needed* in the table above.
2. Replace the placeholder with the actual link.
3. Repeat for all placeholder URLs.
4. Once validated, remove this note.

---

## 🔧 Troubleshooting

| Step | Issue / Symptom                                  | Likely Cause                                         | What To Do                                                         | Contact    |
|:----:|---------------------------------------------------|------------------------------------------------------|--------------------------------------------------------------------|------------|
| 1    | Jira ticket not approved after 2 business days    | Amanda may not have received it                      | Follow up with Amanda directly via Teams or email                  | Amanda     |
| 2    | Cannot log into CA tool                           | Account not yet approved or activated                | Check approval email from Amanda; wait 24 hrs after approval       | Amanda     |
| 3    | Fabric Workspace not visible after access confirmed| AD account not yet active                            | Complete Step 4 first; then ask Nikhil to re-confirm access        | Nikhil     |
| 4    | AD Objects form page not loading                  | VDI / Citrix access needed to reach this page        | Complete Step 5 first, then access the form from within VDI        | IT Team    |
| 4    | AD account creation taking longer than expected   | IT processing backlog                                | Contact IT Help Desk and reference your submitted form             | IT Team    |
| 5    | Citrix login fails with authentication error      | AD credentials incorrect or not yet active           | Confirm AD account is active; reset password via IT Help Desk      | IT Support |
| 5    | VDI desktop is blank or freezes on first login    | Session timeout or slow initial load                 | Close Citrix, wait 2 mins, and relaunch. Contact IT if persists    | IT Support |
| 5    | Citrix app not installing correctly               | Wrong installer version for your OS                  | Re-download the correct installer (Windows or Mac) from the URL    | IT Support |
| Any  | Not sure who to contact for an issue              | Unclear ownership                                    | Refer to the Key Contacts above or escalate to your manager        | Manager    |

---

## ℹ️ Notes for Maintainers
- Keep contact names and ownership up to date.
- Validate all URLs quarterly.
- If process changes, update both the **Checklist** and **Step-by-Step** sections together.

