 Smart Hospital Operations Hub

 A ServiceNow application that digitizes hospital equipment and staff request management across all wards.

 Key Features

- **Emergency Bypass** — Urgent requests skip approval and reach technicians instantly
- **Auto-Escalation** — Unresolved critical requests escalate after 15 minutes automatically
- **Live Dashboard** — Real-time ward activity monitoring with Code Red alerts
- **Role-Based Security** — 5 custom roles with field and record level ACLs
- **Self-Service Portal** — Hospital staff submit and track requests without backend access

 Application Components

| Component | Details |
|---|---|
| Custom Tables | Equipment, Equipment Request, Staff Request |
| Business Rules | 6 rules with GlideRecord scripting |
| Client Scripts | 3 scripts with g_form API |
| Flow Designer | Approval workflow + Emergency bypass + Auto-escalation |
| SLA Definitions | 8 SLAs (Urgent 15min, Normal 2hr response) |
| Scheduled Jobs | Daily maintenance flag + Weekly summary report |
| ACLs | 8 access controls (field + record level) |
| Service Portal | 4 pages with live dashboard |
| Notifications | 4 email notifications |

Roles

| Role | Responsibility |
|---|---|
| Doctor | Submit equipment and staff requests |
| Nurse | Submit equipment and staff requests |
| Ward Manager | Approve or reject non-urgent requests |
| Technician | Dispatch equipment, update status |
| Admin | Full system access |

 Tech Stack

- ServiceNow Platform
- JavaScript (GlideRecord, GlideAggregate)
- Flow Designer
- Service Portal
- Chart.js
- HTML/CSS

Service Portal

The portal provides a self-service interface for hospital staff with:
- Equipment request form
- Staff request form
- My Requests tracker
- Live analytics dashboard


