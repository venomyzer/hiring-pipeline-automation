# Hiring Pipeline Automation
> An end-to-end candidate tracking system built with Microsoft Power Platform.

---

## Overview

A low-code automation system that streamlines the candidate intake and tracking process for hiring workflows. Built using **Power Apps**, **SharePoint**, and **Power Automate** to eliminate manual data entry and enable real-time pipeline visibility.

---

## Architecture

```
Power Apps (Intake Form)
        ↓
SharePoint List (Candidate Tracker Backend)
        ↓
Power Automate (Automated Email Notification)
        ↓
Recruiter Inbox (Instant Alert)
```

---

## Features

- **Structured Intake Form** — Canvas app built in Power Apps for capturing candidate details including name, email, role applied, interview stage, and status
- **SharePoint Backend** — All submissions stored in a structured SharePoint list with choice-based columns for interview stage and status tracking
- **Automated Notifications** — Power Automate flow triggers instantly on every new submission, sending a formatted email with full candidate details
- **Zero Manual Intervention** — End-to-end flow from form submission to database entry to recruiter notification requires no human action

---

## Tech Stack

| Tool | Purpose |
|------|---------|
| Microsoft Power Apps | Candidate intake interface |
| Microsoft SharePoint | Structured data backend |
| Microsoft Power Automate | Workflow automation & notifications |

---

## Screenshots

### Candidate Intake Form (Power Apps)
![Power Apps Form](screenshots/powerapps-form.png)

### Power Apps Form Builder — Component Tree
![Power Apps Builder](screenshots/powerapps-builder.png)

### SharePoint Candidate Tracker
![SharePoint List](screenshots/sharepoint-list.png)

### Power Automate Flow
![Power Automate](screenshots/power-automate-flow.png)

### Automated Email Notification
![Email Notification](screenshots/email-notification.png)

---

## How It Works

1. A recruiter opens the **Candidate Intake Portal** built in Power Apps
2. They fill in candidate details — name, email, role applied, interview stage, and status
3. On submit, the entry is saved directly to the **SharePoint Candidate Tracker** list
4. **Power Automate** detects the new list item and instantly sends a formatted email notification to the recruiter's inbox
5. The recruiter can track all candidates in the SharePoint list, filtering by status or interview stage

---

## Use Case

Built to simulate a real hiring pipeline tracker used in startup recruiting environments. Directly applicable to:

- Sourcing and screening pipeline management
- Candidate status tracking across interview rounds
- Automated recruiter notifications for high-volume hiring

---

## Author

**Bibek Das**  
[LinkedIn](https://linkedin.com/in/venomyzer) · [GitHub](https://github.com/venomyzer) · bibekdastm@gmail.com
