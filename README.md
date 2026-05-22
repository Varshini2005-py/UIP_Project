# XAI-ITD-DLP Framework
### AI-Driven Multi-Channel Data Loss Prevention and Insider Threat Monitoring System

> A web-based security framework that monitors employee activity across multiple channels, detects insider threats using AI, and enforces data protection policies in real time — with explainable decisions for every flagged action.

---

## What This Project Does

Organizations struggle to detect when employees misuse their authorized access to leak sensitive data. Traditional security tools either rely on fixed rules that miss subtle threats, or generate too many false alerts that security teams ignore.

This system takes a different approach — it monitors **how** employees behave across email, file access, cloud uploads, USB transfers, and login patterns, then uses AI to identify when something looks suspicious and automatically enforces a response.

**The manager always knows what's happening. The employee always knows why something was blocked. The AI explains every decision.**

---

## Key Features

**Authentication & Access Control**
- Secure login with OTP verification sent to company email
- Role-based access — Employee and Manager see different interfaces
- Device fingerprinting — detects if a new/unknown device is being used
- IP-based location detection with impossible travel alerts (e.g., login from two cities 1000km apart within an hour)
- Travel mode — employee can request approval to work from a different location

**Employee Activity Monitoring**
- File access logging with live webcam monitoring activation
- Internal email system with AI screening before delivery
- External email blocking — cannot send to non-company domains
- Cloud upload (Google Drive) with DLP policy enforcement
- Secure file transfer to clients with sensitivity scanning
- USB / external drive transfer requests with justification workflow

**AI & DLP Engine**
- Content scanning for sensitive keywords (salary, password, confidential, etc.)
- Blocked file type detection (executables, scripts, database files)
- File size and count limits per role
- Renamed confidential file detection
- Real-time risk scoring with explainability — every blocked/flagged action shows the reason why
- Automatic enforcement: Allow / Warn / Require Approval / Block

**Manager Dashboard**
- Real-time activity feed via WebSocket (no manual refresh needed)
- Logged employees with IP, location, login time, and status
- Email monitor — all outgoing emails with AI decision
- Cloud upload monitor — all upload attempts with timestamps
- File transfer logs with approval status
- USB activity with rejected/approved decisions
- AI Analytics section for security overview
- Manager can approve or reject pending requests in real time

---

## Tech Stack

| Layer | Technology |
|---|---|
| Backend | Python, Flask, Flask-SocketIO |
| Database | MongoDB, GridFS (file storage) |
| Frontend | HTML, CSS, JavaScript |
| Real-time | WebSocket via Flask-SocketIO |
| AI / ML | scikit-learn, Isolation Forest |
| Explainability | XAI module (custom risk scoring with explanations) |
| Email | SMTP (Mailpit for local testing) |
| Maps | Leaflet.js (login location visualization) |
| Auth | OTP + Session tokens backed by MongoDB |

---

## Project Structure

```
XAI-ITD-DLP/
│
├── app.py                  # Main Flask application, all core routes
├── config.py               # SMTP, secret keys, app configuration
│
├── models/
│   ├── user.py             # User auth, activity logging, device fingerprint,
│   │                       # location checks, travel mode, session management
│   └── files.py            # File storage, approval requests, GridFS operations
│
├── routes/
│   ├── threat_api.py       # Insider threat detection API endpoints
│   ├── xai_api.py          # Explainability API — explains AI decisions
│   ├── meetings.py         # Meeting management
│   ├── meeting_attendance.py
│   ├── meeting_notes.py
│   ├── client_meetings.py  # Client-facing meeting module
│   └── ...
│
├── ml/
│   ├── realtime_scorer.py  # Real-time AI risk scoring engine
│   └── scheduler.py        # Scheduled ML tasks (runs in background)
│
├── dlp/
│   └── policy_engine.py    # DLP content scanning and enforcement logic
│
├── sockets_meeting.py      # WebSocket event handlers for meetings
│
└── templates/
    ├── login.html           # Secure login page with OTP
    ├── employee.html        # Employee security dashboard
    └── manager.html         # Manager monitoring dashboard
```

---

## How It Works — Simple Flow

```
Employee logs in
       ↓
System checks: device known? location allowed? impossible travel?
       ↓
Employee does something (open file, send email, upload to cloud, USB request)
       ↓
DLP Engine scans the action for policy violations
       ↓
AI Risk Scorer assigns a risk score with explanation
       ↓
Decision: Allow / Warn / Needs Manager Approval / Block
       ↓
Manager sees everything on the dashboard in real time
Manager approves or rejects flagged actions
```

---

## Setup and Running Locally

### Requirements
- Python 3.9 or higher
- MongoDB running locally or MongoDB Atlas connection string
- Mailpit (for local email testing) — optional

### Install Dependencies

```bash
pip install flask flask-socketio pymongo scikit-learn pandas numpy requests werkzeug
```

### Configure the App

Create a `config.py` file with:

```python
SMTP_SERVER        = "localhost"       # or your SMTP server
SMTP_PORT          = 1025              # Mailpit default, or 587 for real SMTP
SMTP_EMAIL         = "noreply@dlp.com"
SMTP_PASSWORD      = ""
SECRET_KEY         = "your-secret-key-here"
OTP_EXPIRY_SECONDS = 120
```

### Run the App

```bash
python app.py
```

Visit `http://127.0.0.1:5000` in your browser.

### First Login

The app seeds default users on first run. Check `models/user.py` for the `seed_users()` function to see default credentials, or use `seed_admin()` to create an admin account.

---

## Monitoring Channels Covered

| Channel | What Is Monitored | Enforcement |
|---|---|---|
| Login | Time, location, device, travel | Block impossible travel, flag new devices |
| File Access | Which files opened, webcam active | Log all access, alert on suspicious patterns |
| Email | Recipients, subject, attachments | Block external domains, AI screen content |
| Cloud Upload | File type, size, content keywords | Block, warn, or require manager approval |
| File Transfer | Recipient, file sensitivity | AI verify before sending |
| USB / External Drive | Device ID, files selected, justification | Require justification + manager approval |

---

## AI Decision Levels

| Risk Level | Score Range | Action Taken |
|---|---|---|
| LOW | 0 – 39 | Logged silently, no interruption |
| MEDIUM | 40 – 59 | Warning shown to employee |
| HIGH | 60 – 74 | Requires manager approval before proceeding |
| CRITICAL | 75 – 100 | Immediately blocked, manager alerted |

Every flagged action includes an explanation — the specific reasons that contributed to the risk score — so managers and employees understand the decision, not just the outcome.

---

## What Makes This Different from Basic DLP

Most DLP tools block based on fixed rules — keyword found → block. This system adds three things on top:

**1. Context Awareness** — the same file upload might be low risk during business hours from the office, and high risk at 2AM from an unknown location.

**2. Role-Based Limits** — different thresholds and permissions for different roles. A manager has different upload limits than a junior employee.

**3. Explainability** — every decision comes with a human-readable explanation. Not just "BLOCKED" but "Blocked because: file contains sensitive keywords (salary, confidential), upload destination is public folder, manager approval required."

-

## License

This project is for academic and research purposes.
