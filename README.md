<div align="center">

# Citizen 1st Digital Gateway (e-Sevai)

**Understand government schemes before you apply, in Tamil, English or Tanglish.**

![Python](https://img.shields.io/badge/Python-3.9%2B-3776AB?logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-3.x-000000?logo=flask&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-1.5%2B-F7931E?logo=scikitlearn&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?logo=javascript&logoColor=black)
![SQLite](https://img.shields.io/badge/SQLite-event%20log-003B57?logo=sqlite&logoColor=white)
![Status](https://img.shields.io/badge/status-prototype-orange)

</div>

> [!IMPORTANT]
> This is an independent guidance tool, not an official government website. It does not submit applications. Always confirm details on the official source.

## Table of contents

- [Overview](#overview)
- [Features](#features)
- [Tech stack](#tech-stack)
- [Architecture](#architecture)
- [Getting started](#getting-started)
- [Configuration](#configuration)
- [API reference](#api-reference)
- [How it works](#how-it-works)
- [Data](#data)
- [Privacy](#privacy)
- [Limitations](#limitations)
- [Roadmap](#roadmap)

## Overview

Applying for welfare schemes can be difficult: procedures are complicated, guidance is unclear, and eligibility and document requirements are hard to work out, especially across a language barrier.

This project helps citizens of Tamil Nadu find schemes that may suit them, prepare the right documents and follow the steps on the official website. The problem was validated through conversations with 5 citizens.

## Features

- **Citizen Assistant:** chat with follow-up questions about a scheme (eligibility, documents, steps, link)
- **Voice:** speech input and read-aloud in the browser
- **Scheme Explorer:** search and filter 883 schemes by category and coverage
- **Document Assistant:** document checklists, plus checks on a file's type, size and readability
- **Application Guidance:** numbered steps with official links
- **Schemes for me:** possible matches from an optional profile
- **Urgency queue:** flags urgent requests (hospital, widow, pension and so on) for a dashboard
- **Optional AI mode:** natural answers and reading of uploaded photos or PDFs using Claude

## Tech stack

| Area | Used |
|---|---|
| Languages | Python, JavaScript (no framework), HTML, CSS |
| Data formats | JSON, CSV |
| Backend | Flask, Jinja2 templates, MarkupSafe |
| Machine learning | scikit-learn (TF-IDF, logistic regression, cosine similarity), NumPy, pandas |
| File checks | Pillow (images), pypdf (PDFs) |
| AI (optional) | Anthropic Python SDK, default model `claude-sonnet-5-5` |
| Database | SQLite (event log) |
| Browser APIs | Web Speech (recognition and synthesis), localStorage, Fetch |
| Fonts | Google Fonts: Noto Sans Tamil, Source Serif 4, Source Sans 3 |
| Testing | A test script using Flask's test client |

### Architecture

```bash
Browser (HTML, CSS, JavaScript)
        |  JSON and form data
        v
Flask routes (app.py)
        |-- chat.py          search and chatbot
        |     |-- langutil.py    language handling
        |     |-- data/          schemes, FAQs, procedures
        |     '-- Claude API     optional
        |-- filecheck.py     upload validation
        |-- dsa.py           tree, graph, priority queue
        |-- ml/              intent classifier
        '-- gateway.db       SQLite event log
```

### Prerequisites

- Python 3.9 or later
- Chrome or Edge for voice features (HTTPS or localhost)

### Installation

```bash
git clone https://github.com/<your-username>/Citizen_first_Digital_Gateway.git
cd Citizen_first_Digital_Gateway/C1DG-2/citizen-gateway
python -m venv venv
source venv/bin/activate          # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

### Run

```bash
python app.py                     # http://127.0.0.1:5000
```

The intent model is built automatically on first start. No API key is needed for the core features.

### Test

```bash
python tests/test_app.py          # 16 tests
python ml/train_intent.py         # retrain and print accuracy
```

## Configuration

| Variable | Purpose | Default |
|---|---|---|
| `ANTHROPIC_API_KEY` | Turns on AI mode | off |
| `CLAUDE_MODEL` | Model name | `claude-sonnet-5-5` |
| `AI_TIMEOUT_SECONDS` | AI request timeout | 25 |
| `UPLOAD_MAX_MB` | Upload limit | 5 |
| `DASHBOARD_KEY` | Turns on `/dashboard?key=...` | off |
| `HOST`, `PORT` | Server address | 127.0.0.1, 5000 |
| `FLASK_DEBUG` | `1` for development only | off |

## API reference

| Method and route | Purpose | Used by the current UI |
|---|---|---|
| GET `/` | Web page | yes |
| GET `/api/status` | AI status, upload limit, formats | yes |
| POST `/api/chat` | Message and optional file | yes |
| GET `/api/schemes` | Search and filter schemes | yes |
| GET `/api/service/<id>` | Scheme details and related schemes | yes |
| GET `/api/documents` | Documents and steps | yes |
| POST `/api/matches` | Profile-based matches | yes |
| POST `/api/validate-file` | Check a file | yes |
| POST `/api/log` | Record a UI event | yes |
| POST `/api/understand` | Detect intent, first question | no |
| POST `/api/question` | Next question in the tree | no |
| POST `/api/recommend` | Weighted ranking | no |
| GET `/dashboard` | Analytics and urgent queue | opened directly |

## How it works

**Intent classifier.** Character n-gram TF-IDF with logistic regression over six categories: Education, Healthcare, Employment, Agriculture, Pension, Welfare. It is trained on 90 examples (15 each). Predictions below 0.28 confidence are ignored. Repeated cross-validation accuracy is **0.68 ± 0.09**, which is prototype level.

**Search.** Character n-gram TF-IDF over the schemes, procedures and FAQs, with Tamil and Tanglish keywords expanded to English.

**Ranking** (`/api/recommend`). 40% category, 25% eligibility keywords, 20% location, 15% text similarity. The weights are hand-set and not validated.

**Data structures.**

| Structure | Use |
|---|---|
| Tree | Step-by-step questions per category |
| Graph with breadth-first search | Related schemes through shared documents |
| Hash map | Fast lookup of schemes and keywords |
| Priority queue (binary heap) | Urgent requests first, then first come, first served; holds up to 500 |

## Data

| File | Contents |
|---|---|
| `services.json` | 883 schemes (649 Central, 234 Tamil Nadu); 139 marked incomplete, 12 closed |
| `faqs.json` | 10,340 question and answer pairs |
| `procedures.json` | 7 step-by-step procedures |
| `intent_data.csv` | 90 labelled training examples |

Schemes come from a Kaggle snapshot of myScheme dated 2026-03-25. Re-check them on the official portal.

## Privacy

- Uploaded files are checked in memory and not saved by the app.
- Chat message text is not written to the database by `/api/chat`.
- The profile is saved in the browser, and is **also sent to the server** for matching and with chat messages. In AI mode it is forwarded to Anthropic with the message and recent history.
- File consent is required before a file is sent to the AI service.
- Messages that look like they contain Aadhaar numbers, OTPs or passwords are refused. This is pattern matching and can miss some.
- Browser speech recognition may send audio to the browser vendor.

## Limitations

- The question tree and weighted ranking are not connected to the UI.
- The dashboard's query, recommendation, apply-click and intent figures stay empty in normal UI use.
- Scheme content and FAQs are in English.
- The urgent queue is in memory, is lost on restart and has no admin workflow.
- There is no rate limiting. The dashboard key travels in the URL.
- Use a production server such as gunicorn (not in `requirements.txt`) when deploying.

## Roadmap

- [ ] Connect the question flow and ranking to the UI
- [ ] DigiLocker integration
- [ ] Verified file limits for each portal
- [ ] Tamil translations of scheme data
- [ ] OCR without AI
- [ ] Certificates intent category
