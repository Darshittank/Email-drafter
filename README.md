# ✉️ Email Drafter

[![Live Demo](https://img.shields.io/badge/Live_Demo-Open_App-111111?style=for-the-badge&logo=render&logoColor=white)](https://email-drafter-50lr.onrender.com)
[![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)

> **Stop staring at a blank email.** Spin the carousel, pick a card, hit copy, and send something brilliant in seconds.

Email Drafter is a full-screen, auto-rotating **3D carousel** of ready-to-send email drafts. Select any template, preview the polished message, and copy the entire draft to your clipboard in one click — no sign-up, no setup, no external packages.

**🔗 Live App:** [https://email-drafter-50lr.onrender.com](https://email-drafter-50lr.onrender.com)

> **Note:** Hosted on Render's free tier. If the app has been idle for 15+ minutes, the first visit may take up to 60 seconds to wake up. Subsequent visits load instantly.

---

## 👨‍💻 Author & Maintainer

**Darshit Tank** — Design, development, and deployment

- **Live App:** [https://email-drafter-50lr.onrender.com](https://email-drafter-50lr.onrender.com)
- **GitHub:** [@Darshittank](https://github.com/Darshittank)

---

## ✨ Features

- **8 ready-to-send templates** — Job Application, Meeting Request, Follow-up, Thank You, Apology, Sales Outreach, Resignation, and Invitation.
- **Full-screen 3D carousel** — cards auto-rotate in a smooth ring every 3.2 seconds; click any card to bring it to the front.
- **One-click copy** — open a draft in the slide-up drawer and copy the complete message (subject + body) to your clipboard.
- **White-card aesthetic** — crisp white cards, bold colored numbers, white starburst icons, and 3-line descriptions per template.
- **Active slide counter** — bottom navigation displays the current number (`01 / 08`), dots, and previous/next arrows.
- **ADA-compliant accessibility** — WCAG AA/AAA contrast, visible focus rings, semantic buttons, ARIA live regions, `aria-pressed` selection states, and `prefers-reduced-motion` support.
- **Zero dependencies** — built entirely with the Python standard library (`http.server`, `json`, `logging`, `os`). No `pip install` packages required.
- **Cloud-ready** — automatically reads Render's `PORT` environment variable and binds to `0.0.0.0`.

---

## 🚀 How It Works

The app is a single pure-Python file (`email_templates_ui.py`). It serves one HTML page with embedded CSS and JavaScript:

1. **Python backend** (`ThreadingHTTPServer`) listens on `0.0.0.0` and injects the template data as JSON into the HTML page.
2. **Frontend JavaScript** builds the 3D carousel ring, rotates it automatically, and handles navigation (arrows, dots, keyboard `←` / `→`).
3. **Clicking the front card** opens a slide-up drawer with the full email draft and a **Copy Draft** button powered by `navigator.clipboard`.
4. **No API calls, no database, no build step** — the entire app is delivered in a single page load.

---

## 📂 Project Structure

```text
Email-drafter/
├── email_templates_ui.py   # Complete app: HTTP server + HTML/CSS/JS UI
├── requirements.txt        # Comment-only file (standard library only)
└── README.md               # This file
