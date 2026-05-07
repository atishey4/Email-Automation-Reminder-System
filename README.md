# Email Automation Reminder System

![Python](https://img.shields.io/badge/Python-3.10%2B-blue)
![FastAPI](https://img.shields.io/badge/FastAPI-0.104.1-009688)
![Streamlit](https://img.shields.io/badge/Streamlit-1.28.1-FF4B4B)
![SQLite](https://img.shields.io/badge/SQLite-embedded-003B57)

A Python-based email automation platform for scheduling reminders, sending campaign emails, tracking opens and clicks, and exporting operational reports.

## Project Overview

This system combines a FastAPI backend, an async SMTP mailer, a scheduler, a Streamlit dashboard, and SQLite persistence to automate reminder emails end to end.

The project is organized to support:

- contact management
- reusable markdown email templates
- campaign and reminder scheduling
- message dispatch and tracking
- reporting and analytics

## Problem Statement

Teams that send recurring reminders often rely on manual follow-ups, spreadsheets, and ad hoc email sends. That approach is slow, error-prone, and difficult to audit.

This project addresses that gap by providing a structured reminder system that can:

- store contacts and recurring schedules
- render personalized email content
- queue and dispatch messages on a schedule
- record delivery status and errors
- expose operational data through an API and dashboard

## Industry Relevance

This type of workflow is commonly used in:

- education for class and assignment reminders
- finance for payment and renewal reminders
- operations for recurring internal notifications
- customer success for scheduled outreach
- HR and administration for policy and event reminders

The same architecture can be adapted for transactional notifications, lifecycle campaigns, and compliance-driven messaging.

## Tech Stack

- Python
- FastAPI
- Uvicorn
- SQLAlchemy
- SQLite
- aiosmtplib
- Jinja2
- Markdown
- python-dateutil
- APScheduler
- Pydantic
- Pandas
- python-dotenv
- Streamlit

## Folder Structure

```text
Email-Automation-Reminder-System/
├── api/
│   └── app.py
├── data/
│   ├── contacts.csv
│   ├── reminders.csv
│   └── seed.py
├── db/
│   ├── init_db.py
│   └── schema.sql
├── docs/
├── images/
├── logs/
├── outputs/
├── screenshots/
├── src/
│   ├── dashboard.py
│   ├── logger.py
│   ├── mailer.py
│   ├── renderer.py
│   ├── report.py
│   ├── scheduler.py
│   └── webhooks.py
├── templates/
│   └── reminder_template.md
├── tool/
├── .env
├── .env.example
├── .gitignore
├── main.py
├── requirements.txt
├── run_worker.py
└── README.md
```

## Environment Setup

1. Copy the example file to `.env`.
2. Fill in your SMTP credentials.
3. Keep `.env` out of Git history.

### `.env.example`

```env
SMTP_HOST=smtp.gmail.com
SMTP_PORT=465
SMTP_USER=
SMTP_PASS=
```

### Recommended `.env`

```env
SMTP_HOST=smtp.gmail.com
SMTP_PORT=465
SMTP_USER=your-email@gmail.com
SMTP_PASS=your-app-password
```

## Installation

```bash
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

## Initialize the Database

Create the SQLite schema before running the app:

```bash
python db\init_db.py
```

Seed sample data if needed:

```bash
python data\seed.py
```

## How to Run

### 1. API

Start the FastAPI app:

```bash
uvicorn api.app:app --reload --host 0.0.0.0 --port 8000
```

Open:

- API docs: http://127.0.0.1:8000/docs
- Health check: http://127.0.0.1:8000/health

### 2. Worker

Run the background scheduler and dispatcher:

```bash
python run_worker.py
```

The worker ticks every 15 seconds, plans upcoming reminder fires, and dispatches due messages.

### 3. Dashboard

Launch the Streamlit dashboard:

```bash
streamlit run src\dashboard.py
```

The dashboard provides:

- contact upload and manual contact entry
- reminder scheduling
- message monitoring and status filtering

## Dry-Run Mode

Dry-run mode is useful for development and testing when you want to see what would be sent without delivering real emails.

Set the following in `.env`:

```env
DRY_RUN=true
```

Then run the worker as usual:

```bash
python run_worker.py
```

In dry-run mode:

- emails are logged to the console instead of being sent
- message flow and scheduling can still be exercised
- SMTP credentials are not used for delivery

## Sample CSV Output

The reporting script exports a CSV file to `outputs/email_report.csv`.

Example columns:

```csv
message_id,contact_name,email,subject,status,scheduled_at,sent_at,error
1,Alice Johnson,alice.johnson@example.com,Reminder: Team Meeting,sent,2026-05-10T14:00:00Z,2026-05-10T14:00:03Z,
2,Bob Smith,bob.smith@example.com,Reminder: Payment Due,failed,2026-05-15T09:00:00Z,,SMTP authentication failed
```

Run the report generator:

```bash
python -m src.report
```

## Security Notes

- Never commit real SMTP passwords or app passwords.
- Keep `.env` private and ensure only `.env.example` is committed.
- Rotate credentials if they are ever exposed.
- Use a dedicated app password for SMTP providers when possible.
- Avoid uploading real recipient data unless you have permission to store it.

## Useful Endpoints

- `POST /contacts` - create a contact
- `POST /templates` - create a template
- `POST /campaigns` - create a campaign
- `POST /reminders` - create a reminder
- `GET /messages` - list message status records
- `POST /test-send` - trigger dispatch for testing
- `GET /t/o/{message_id}.png` - open tracking pixel
- `GET /t/c/{message_id}?url=...` - click tracking redirect

## Notes

- The project uses SQLite for simplicity and portability.
- Markdown templates are rendered with Jinja2 and converted to HTML before sending.
- Message tracking and reporting are stored in the same database for easy inspection.

## License

No license has been specified yet.
