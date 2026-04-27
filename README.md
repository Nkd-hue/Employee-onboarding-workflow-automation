# Employee-onboarding-workflow-automation
# 🔐 Day 1 — Automated New Hire Onboarding with Lifecycle Workflows
### 30-Day Entra ID Challenge | NovaTech Solutions IAM Lab

---

## 📌 Business Problem

Every day, organizations onboard new employees through a manual, ticket-driven process. IT waits for HR to send an email. HR waits for a manager to submit a form. The form goes to the wrong team. By the time everything is sorted, the new hire has been sitting at their desk for two days with no access to anything.

This isn't just a productivity problem — it's a security problem. Manual provisioning is inconsistent, unauditable, and error-prone. Some tasks get missed. Some users get too much access. Nobody can prove what was done or when.

**The question this project answers:**
> *How do you ensure that every new employee is fully provisioned — correctly, consistently, and on time — without a single IT ticket?*

---

## 🎯 Objective

Build an automated onboarding workflow in Microsoft Entra ID using **Lifecycle Workflows** that provisions a new hire the moment their hire date arrives — with zero manual intervention.

---

## 🏗️ Environment

| Component | Details |
|---|---|
| Platform | Microsoft Entra ID (Entra ID Governance) |
| Lab Tenant | NovaTech Solutions IAM Lab |
| Test User | Gina Cross — Jnr IAM Analyst, Engineering, New York |
| License | Microsoft Entra ID P2 |
| Trigger Attribute | `employeeHireDate` |

---

## ⚙️ What the Workflow Automates

When a user's `employeeHireDate` is reached, the following 6 tasks execute automatically in sequence:

| # | Task | What It Does |
|---|---|---|
| 1 | Generate TAP and Send Email | Creates a Temporary Access Pass for passwordless first login and emails it to the user |
| 2 | Add User to Groups | Adds the user to their department security group (Engineering) |
| 3 | Send Welcome Email | Sends a welcome email to the new hire via their manager |
| 4 | Assign Licenses to User | Assigns a Microsoft 365 license to the user |
| 5 | Enable User Account | Changes account status from disabled to enabled |
| 6 | Add User to Selected Teams | Adds the user to their department Microsoft Teams channel |

---

## 🔧 Configuration

### Workflow Basics

```
Name:         NovaTechs - New Hire Onboarding
Category:     Joiner
Trigger type: Time based attribute
Trigger:      employeeHireDate
Offset:       0 days (triggers on exact hire date)
Schedule:     Enabled
```

### Execution Scope
```
Scope type: All users
Rule:       None (applies to all users with employeeHireDate set)
```

### Required User Attributes
Before the workflow can run successfully, the following attributes must be set on the user:

```
employeeHireDate    → Date the workflow should trigger
employeeType        → Employee
Department          → Engineering (or relevant department)
Manager             → Must be a valid Entra ID user
Usage Location      → US (required for license assignment)
Account enabled     → No (workflow enables it on hire date)
```

---

## 🧪 Testing

### Method
Used **Run on demand** to trigger the workflow manually rather than waiting for the scheduler (which runs every 3 hours).

**Navigation:**
```
Entra ID > Identity Governance > Lifecycle Workflows > 
[Workflow] > Run on demand > Select user > Run
```

### Test Run Results

| Task | Status | Notes |
|---|---|---|
| Generate TAP and Send Email | ✅ Completed | TAP generated and emailed successfully |
| Add User to Groups | ✅ Completed | Added to Engineering security group |
| Send Welcome Email | ✅ Completed | Email delivered to manager |
| Assign Licenses to User | ✅ Completed | Microsoft 365 license assigned |
| Enable User Account | ✅ Completed | Account status changed to enabled |
| Add User to Selected Teams | ✅ Completed | Added to NovaTech Engineering Teams channel |

---

## 🚧 Challenges & Troubleshooting

### ❌ First Run — All Tasks Failed

**What happened:**
The workflow ran, but Task 1 (Generate TAP and Send Email) immediately failed with:
```
Error: manager attribute is missing or invalid
```
Tasks 2–6 were automatically canceled as a result.

**Root cause:**
The test user (Gina Cross) had no manager assigned. Lifecycle Workflows require a valid manager attribute for any task that sends email notifications or generates a TAP.

**Fix applied:**
Assigned Nadia Kroduah as manager on Gina Cross's Job Information profile in Entra ID.

**Key insight:**
In Lifecycle Workflows, **if Task 1 fails, all subsequent tasks are automatically canceled**. The chain stops completely. One missing attribute can block the entire onboarding sequence.

---

## 💡 Lessons Learned

**1. Attribute quality determines workflow success.**
Lifecycle Workflows are only as reliable as the HR data behind them. Missing a manager, missing a Usage Location, or an incorrect employee type will silently break the automation. Always validate user attributes before running.

**2. Task failure cascades.**
This mirrors real production behavior. In enterprise environments, IAM teams enforce HR data quality standards before go-live specifically because incomplete attributes cause automation failures at scale.

**3. `employeeHireDate` may not be editable in the portal.**
Some tenants require setting this attribute via Microsoft Graph API or PowerShell rather than the Entra portal UI. This is a common gap that affects real-world implementations.

**4. Leave the account disabled intentionally.**
The workflow's job is to enable the account on hire date. Enabling it manually beforehand defeats the purpose of the automation and removes the audit evidence of when access was granted.

---

## 📡 Graph API Reference

If `employeeHireDate` is not editable in the portal, set it via Graph:

```http
PATCH https://graph.microsoft.com/v1.0/users/{userId}
Content-Type: application/json

{
  "employeeHireDate": "2026-04-27T00:00:00Z",
  "employeeType": "Employee"
}
```

---

## 🏭 Production Considerations

| Consideration | Detail |
|---|---|
| HR Integration | In production, connect an authoritative HR source (Workday, SAP, BambooHR) via SCIM inbound provisioning to set attributes automatically |
| Scope by department | Create separate workflows per department with different group and Teams assignments |
| Legal holds | Add a pre-check for legal or compliance flags before enabling accounts |
| TAP policy | Enable Temporary Access Pass policy under Security > Authentication methods before deploying |
| Monitoring | Set up alerts in Microsoft Sentinel for workflow failures to catch provisioning gaps in real time |

## Screenshots
<img width="1710" height="1107" alt="Screenshot 2026-04-27 at 7 22 39 AM" src="https://github.com/user-attachments/assets/bca80b04-05ef-4a55-a335-8b78cf88e903" />
<img width="1710" height="1107" alt="Screenshot 2026-04-27 at 7 36 56 AM" src="https://github.com/user-attachments/assets/3089a74d-a4a6-4f00-b2ce-bc0d9eeb958a" />
<img width="1710" height="1107" alt="Screenshot 2026-04-27 at 7 54 59 AM" src="https://github.com/user-attachments/assets/229af2d9-6a34-4490-8b59-3cf1d6d4e78b" />
<img width="1710" height="1107" alt="Screenshot 2026-04-27 at 8 39 25 AM" src="https://github.com/user-attachments/assets/6b60d785-339f-4b29-92a7-3e4c952107d7" />
<img width="1710" height="1107" alt="Screenshot 2026-04-27 at 8 39 55 AM" src="https://github.com/user-attachments/assets/41342563-dfe8-466b-a345-2c8adeb6dfa4" />
<img width="1710" height="1107" alt="Screenshot 2026-04-27 at 8 41 01 AM" src="https://github.com/user-attachments/assets/58b20f51-5991-4ac1-8451-5ed0c5a4af6e" />
<img width="645" height="1398" alt="IMG_7905" src="https://github.com/user-attachments/assets/9d6b1524-c52f-451d-81b5-059ab2b8f114" />


---

## 🔗 Related Projects

| Day | Project | Link |
|---|---|---|
| Day 2 | Automated Offboarding — Zero Orphaned Accounts | *Coming soon* |
| Day 3 | Access Reviews for Privileged Roles | *Coming soon* |
| Day 4 | JML Automation via HR-Driven Provisioning | *Coming soon* |

---

## 👩🏾‍💻 Author

**Nadia Kroduah** — IAM Professional | SC-300 Certified | U.S. Air Force Reservist  
📧 nadiakrodua20@gmail.com  
🐙 [GitHub: Nkd-hue](https://github.com/Nkd-hue)  

*Part of the NovaTech Solutions IAM Lab — a self-directed identity and access management portfolio simulating enterprise IAM operations across a 30-user global organization.*

---

*30-Day Entra ID LinkedIn Challenge | Week 1: Identity Lifecycle*
