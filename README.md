# AURA — AI Dynamic Mental Health Monitoring & Crisis Escalation

AURA is a multilingual, trauma-informed mental health monitoring and crisis-escalation platform built for **victims and complainants of atrocities under India's SC/ST (Prevention of Atrocities) Act** and the **National Helpline Against Atrocities (NHAA 14566)**.

Built for **Smart India Hackathon (SIH) 2026 — Problem Statement SIH26094**.

---

## Overview

Victims of caste-based atrocities face intimidation, social boycott, court stress, and economic hardship — often while navigating a slow legal process. AURA combines clinical distress indicators, NLP, voice acoustics, and behavioural analytics into a single explainable **Dynamic Distress Score** and routes urgent cases to counsellors and state welfare officers in real time.

The system supports three roles with dedicated dashboards:

- **Victim** — self check-ins, journaling, AI companion chat, grounding exercises, and a live view of their case and assigned counsellor.
- **Counsellor** — assigned caseload, clinical triage, behavioural/early-warning views, and longitudinal distress trajectories.
- **State Officer** — statewide dashboard, victim/counsellor management, assignment of counsellors, and victim wellbeing oversight.

---

## Features

### Multi-factor Dynamic Distress Score (0–100)
An explainable, weighted score combining:
- Threat & intimidation intensity
- Court / legal strain and case stage vulnerability
- Social boycott & ostracism
- Economic & livelihood disruption
- Sleep disruption & nightmares
- Somatic symptoms & panic
- Depressive burden / hopelessness
- NLP emotion, sentiment (VADER) and multilingual crisis keywords
- Acoustic voice stress biomarkers
- Engagement / missed check-in penalty

Scores map to risk tiers: **STABLE (0–24)**, **WATCH (25–49)**, **ELEVATED (50–74)**, and **HIGH CONCERN / CRITICAL (75–100)**. An early-warning engine flags rapid escalation, and a **XAI breakdown** shows which factors drove the score.

### Multilingual AI Companion
Trauma-informed chatbot in **English, Tamil, and Hindi** with automatic script detection. Uses the **Gemini API** when `GEMINI_API_KEY` is set, and falls back to a high-empathy rule-based engine with statutory guidance (Section 15A witness protection, DLSA free legal aid) and helplines (Tele-MANAS 14416, NHAA 14566, Emergency 112).

### Acoustic Voice Biomarkers
Estimates vocal stress from pitch variance, speech rate, pause ratio, and energy variation.

### Behavioural & Early-Crisis Analytics
Longitudinal analysis of check-in cadence, distress velocity, expressive withdrawal, and an escalation probability with tiered summaries.

### Statutory & DLSA Interventions
Prescriptive recommendations tied to SC/ST (PoA) Act protections, DLSA legal aid, interim relief, and DMHP / Tele-MANAS clinical support.

### Grounding & Safety Tools
- 4-7-8 box-breathing pacer
- 5-4-3-2-1 sensory grounding
- **Quick Exit (stealth mode)** — victim-only, instantly leaves the portal
- Always-available government helpline directory

### Account & Assignment Workflows
- Victim self-registration with real-time username availability
- State Officer counsellor creation
- Victim → counsellor assignment and reassignment
- Auto-dispatched triage alerts on high distress

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Backend | Python 3.11, Flask, Flask-CORS |
| AI / NLP | VADER Sentiment, custom lexicon & weighting engine, optional Gemini 1.5 Flash |
| Database | SQLite (`mental_health.db`) |
| Frontend | HTML, Tailwind CSS (CDN), Chart.js, Material Symbols |
| HTTP client | `requests` |

---

## Project Structure

```
SIH(2026)/
├── app.py                 # Optional frontend-only server (port 8501)
├── server.py              # Main Flask REST API + serves the portal (port 5000)
├── models.py              # Distress engine, NLP, voice & behavioural analytics, chatbot
├── database.py            # SQLite schema, seed data, and all data-access functions
├── templates/
│   └── index.html         # Single-page portal (all role dashboards)
├── mental_health.db       # SQLite database (auto-created/seeded on first run)
├── COUNSELLOR_DETAILS_AND_QUICK_EXIT_FIX_REPORT.md
└── VICTIM_SIGNUP_COUNSELLOR_CREATION_REPORT.md
```

---

## Getting Started

### 1. Prerequisites
- Python 3.9+ (tested on 3.11)
- pip

### 2. Install dependencies
```bash
pip install flask flask-cors vaderSentiment requests
```

### 3. Run the application
The main server serves both the API and the portal:

```bash
python server.py
```

Open **http://127.0.0.1:5000**

> Optional: `python app.py` serves a lightweight frontend-only copy on port **8501**.
> When using it, keep `server.py` running on port 5000 — the portal calls the API at `http://127.0.0.1:5000`.

The database is created and seeded automatically on first launch.

### 4. (Optional) Enable the Gemini companion
```bash
# Windows PowerShell
$env:GEMINI_API_KEY="your-api-key"
# macOS / Linux
export GEMINI_API_KEY="your-api-key"
```
Without a key, the chatbot uses the built-in multilingual fallback.

---

## Demo Credentials

| Role | Username | Password | Details |
|------|----------|----------|---------|
| Victim | `victim_01` | `pass123` | Rajasthan / Jaipur — escalating case |
| Victim | `victim_tamil_02` | `pass123` | Tamil Nadu / Madurai — Tamil |
| Victim | `victim_hindi_03` | `pass123` | Madhya Pradesh / Bhopal — Hindi |
| Counsellor | `counsellor_01` | `counsel123` | Clinical psychologist & DLSA coordinator |
| Counsellor | `counsellor_dlsa_tn` | `counsel123` | Madurai DLSA legal counsel |
| State Officer | `state_officer_01` | `state123` | State SC/ST welfare officer |

> Victims can also log in with their NHAA case ID in place of the username.

---

## API Reference

### Authentication & Accounts
| Method | Endpoint | Purpose |
|--------|----------|---------|
| POST | `/api/login` | Authenticate a victim / counsellor / state officer |
| POST | `/api/signup/victim` | Victim self-registration |
| GET | `/api/check_username` | Check username availability |
| POST | `/api/state_officer/create_counsellor` | Create a counsellor account |

### Distress, NLP & Analytics
| Method | Endpoint | Purpose |
|--------|----------|---------|
| POST | `/api/calculate_distress` | Real-time distress calculation (no DB write) |
| POST | `/submit_entry` | Compute + persist a check-in and dispatch alerts |
| POST | `/chat_companion` | Multilingual AI companion reply |
| POST | `/analyze_voice` | Acoustic voice-stress analysis |
| GET | `/api/get_behavioural_analytics/<user_id>` | Behavioural / early-warning analysis |
| GET | `/get_user_analytics/<user_id>` | History, contact, and behavioural summary |

### Cases & Alerts
| Method | Endpoint | Purpose |
|--------|----------|---------|
| GET | `/api/get_states_and_nhaa_cases` | States + NHAA complaints |
| POST | `/api/register_nhaa_complaint` | Register a complaint |
| GET | `/api/my_counsellor/<victim_id>` | Assigned counsellor details |
| GET | `/get_district_dashboard` | District-level dashboard data |
| GET | `/get_all_alerts` | All triage alerts |
| POST | `/api/resolve_alert/<alert_id>` | Resolve an alert |
| POST | `/save_emergency_contact` | Save emergency contact / authority |

### State Officer
| Method | Endpoint | Purpose |
|--------|----------|---------|
| GET | `/api/state_officer/dashboard` | Summary metrics |
| GET | `/api/state_officer/assignments` | All assignments |
| POST | `/api/state_officer/assign` | Assign a victim to a counsellor |
| GET | `/api/state_officer/counsellors` | Counsellor workload |
| GET | `/api/state_officer/victims` | All / unassigned victims |
| GET | `/api/state_officer/victim_wellbeing` | Wellbeing overview |
| GET | `/api/state_officer/victim/<victim_id>/wellbeing` | Per-victim wellbeing detail |

---

## Notes & Disclaimer

- This project is a **hackathon prototype**. It is not a certified clinical or diagnostic tool and must not replace professional medical or legal advice.
- Distress scoring and voice analysis are heuristic/AI estimates for triage support only.
- Demo data and credentials are for evaluation; replace them before any production use.
- In a real emergency, contact **Tele-MANAS 14416**, **NHAA 14566**, or **Emergency 112**.

---

*Built for Smart India Hackathon 2026 — Problem Statement SIH26094.*
