# 🖥️ IT Ticketing System Simulation – SpiceWorks Help Desk Portfolio

![Status](https://img.shields.io/badge/Status-Completed-brightgreen) ![Tickets](https://img.shields.io/badge/Tickets-8%20Resolved-blue) ![Tools](https://img.shields.io/badge/Tools-SpiceWorks-lightgrey)

## 📌 Project Overview

This project simulates a real-world IT help desk environment using **SpiceWorks** as the ticketing system. I acted as the sole IT support analyst responsible for triaging, troubleshooting, documenting, and resolving 8 common IT tickets.

**Purpose:** Demonstrate hands-on ticketing system experience, critical thinking, prioritization, and documentation skills for entry-level and junior IT support roles.

**Tools Used:**
- SpiceWorks (Ticketing System)
- Windows 11 / Office 365 Environment
- GitHub (Portfolio Hosting)

---

## 🧠 Skills Demonstrated

| Skill Area | Description |
|------------|-------------|
| ✅ Ticket Prioritization | Low / Medium / High / Urgent based on business impact |
| ✅ Troubleshooting Methodology | Isolate, test, resolve, document |
| ✅ User Communication | Clear, professional, non-technical language |
| ✅ Escalation Management | Know when to involve other teams |
| ✅ Incident Response | Compromised account containment |
| ✅ Hardware Lifecycle | Spare laptop deployment, parts ordering |
| ✅ Documentation | Every ticket includes root cause + resolution |

---

## 📋 Ticket Log – Full Simulation

### Ticket #1 – Printer Not Working

| | |
|---|---|
| **Issue** | User unable to print to HP LaserJet 400 |
| **Priority** | Medium |
| **Root Cause** | Stalled print job blocking print queue |
| **Resolution** | Cleared print queue, restarted Print Spooler service |
| **Key Takeaway** | Always check print queue before deeper troubleshooting |

```
Medium Priority because only one user affected, workaround exists (use another PC or printer), deadline is 4 hours away
```

### User's reply
```
“Yes, the job is stuck in queue with status ‘Error - Printing’. I haven’t tried another printer yet. Test page also fails.”
```

<p align="center">
  <img src="https://github.com/annjessicatan/IT-Support-Ticketing-Systyem/blob/main/screenshots/ticket-1-printer.gif" alt="printer not working" width="1000"/>
</p>

---

### Ticket #2 – Finance Locked Out of QuickBooks Online

| | |
|---|---|
| **Issue** | 5 finance users locked out of accounting software |
| **Priority** | High |
| **Root Cause** | Multiple failed logins triggered cloud lockout |
| **Resolution** | Escalated to QuickBooks Admin (Finance team) – IT coordinated |
| **Key Takeaway** | Know when you *can't* resolve and who to escalate to |


```
Priority: High (not Urgent because workaround exists? Actually, no workaround — payroll deadline → I’d pick Urgent)
```

### After user confirms “QuickBooks Online” 

```
First step: Log into QuickBooks Online Admin Console → check Failed Login Attempts log → unlock all 5 users from there.
```  


<p align="center">
  <img src="https://github.com/annjessicatan/IT-Support-Ticketing-Systyem/blob/main/screenshots/ticket-3-quickbooks.gif" alt="printer not working" width="1000"/>
</p>


---

### Ticket #3 – Outlook Running Slowly

| | |
|---|---|
| **Issue** | Outlook desktop app slow, other apps fine |
| **Priority** | Low |
| **Root Cause** | Mailbox at 95% capacity (15,000+ emails) |
| **Resolution** | AutoArchive old emails, rebuilt Outlook profile |
| **Key Takeaway** | Test OWA vs. desktop app to isolate issue |

<p align="center">
  <img src="https://github.com/annjessicatan/IT-Support-Ticketing-Systyem/blob/main/screenshots/ticket-5-email.gif" alt="printer not working" width="1000"/>
</p>

---

### Ticket #4 – Laptop Won’t Turn On (Client Presentation in 2 Hours)

| | |
|---|---|
| **Issue** | Dell Latitude 5420 completely dead |
| **Priority** | High |
| **Root Cause** | Dead charger brick (no LED, no power delivery) |
| **Resolution** | Issued spare laptop, ordered replacement charger |
| **Key Takeaway** | Business continuity first, troubleshooting second |

<p align="center">
  <img src="https://github.com/annjessicatan/IT-Support-Ticketing-Systyem/blob/main/screenshots/ticket-4-laptop.gif" alt="printer not working" width="1000"/>
</p>

---

### Ticket #5 – Phishing Email from VP of Finance’s Account

| | |
|---|---|
| **Issue** | Compromised executive account sent phishing link to accounting team |
| **Priority** | Urgent |
| **Root Cause** | Weak password + MFA not enabled |
| **Resolution** | Reset password, killed sessions, enabled MFA, notified all staff |
| **Key Takeaway** | Contain → Communicate → Investigate → Remediate |

<p align="center">
  <img src="https://github.com/annjessicatan/IT-Support-Ticketing-Systyem/blob/main/screenshots/ticket-2-phishing.gif" alt="printer not working" width="1000"/>
</p>

---

### Ticket #6 – Software Request (Adobe Acrobat Pro)

| | |
|---|---|
| **Issue** | User needs PDF editing software by EOD tomorrow |
| **Priority** | Medium |
| **Root Cause** | User lacked admin rights to install |
| **Resolution** | Verified approval, deployed via remote software center |
| **Key Takeaway** | Follow approval workflows, don't bypass policy |

<p align="center">
  <img src="https://github.com/annjessicatan/IT-Support-Ticketing-Systyem/blob/main/screenshots/ticket-6-adobe.png" alt="printer not working" width="1000"/>
</p>

---

### Ticket #7 – Recurring Wi-Fi Drops (Problem Management)

| | |
|---|---|
| **Issue** | User reports Wi-Fi disconnects 3–4x daily, others unaffected |
| **Priority** | Medium |
| **Root Cause** | Outdated wireless driver on user's laptop |
| **Resolution** | Updated driver, changed power management settings |
| **Key Takeaway** | Recurring issues need root cause, not just workarounds |

<p align="center">
  <img src="https://github.com/annjessicatan/IT-Support-Ticketing-Systyem/blob/main/screenshots/ticket-7-wifi.png" alt="printer not working" width="1000"/>
</p>

---

### Ticket #8 – After-Hours Password Reset Request

| | |
|---|---|
| **Issue** | User locked out at 9 PM, needs access for deadline at 7 AM |
| **Priority** | High (after-hours) |
| **Root Cause** | User forgot password, multiple failed attempts |
| **Resolution** | Reset password via remote admin, verified access |
| **Key Takeaway** | Document after-hours response for SLA tracking |

<p align="center">
  <img src="https://github.com/annjessicatan/IT-Support-Ticketing-Systyem/blob/main/screenshots/ticket-8-pwreset.gif" alt="printer not working" width="1000"/>
</p>


---

## 📁 Repository Structure

```text
it-ticketing-simulation/
├── README.md
├── screenshots/
│   ├── ticket-1-printer.gif
│   ├── ticket-2-phising.gif
│   ├── ticket-3-quickbooks.gif
│   ├── ticket-4-laptop.gif
│   ├── ticket-5-emaiil.gif
│   ├── ticket-6-adobe.png
│   ├── ticket-7-wifi.png
│   ├── ticket-8-pwreset.gif
```

---

## 🚀 How to View This Project

1. Clone the repository or browse screenshots in `/screenshots`
2. Each screenshot shows:
   - Ticket subject & description
   - Priority level
   - Resolution notes
   - Status (Resolved)
3. README serves as executive summary

---

## 📈 Metrics Summary

| Metric | Value |
|--------|-------|
| Total Tickets | 8 |
| Resolved by IT | 7 |
| Escalated to Other Team | 1 |
| Urgent Priority Tickets | 1 |
| High Priority Tickets | 2 |
| Medium Priority Tickets | 3 |
| Low Priority Tickets | 2 |

---

## 🔧 Future Improvements

- Add time-to-resolution tracking
- Simulate SLA breach scenarios
- Add customer satisfaction (CSAT) simulation
- Include post-incident review for Ticket #5

---

## 👤 Author

**Ann Jessica Tan**  
Aspiring IT Support Professional | Help Desk Analyst  
- GitHub: [annjessicatan](https://github.com/annjessicatan)  
- LinkedIn: [annjessicatan](https://linkedin.com/in/yourprofile)  
- Portfolio Project Completed: April 2026

---

## 📜 License

This project is for portfolio purposes only. Screenshots and content are simulated for educational use.
