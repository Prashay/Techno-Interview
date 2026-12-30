# Techno Interview

A static, self-contained interview preparation web app covering Java, Spring Boot, Microservices, System Design, AI, Databases, Cloud, and Behavioural interviews.

## Features

- **4,559 interview questions** (5,670 pages in `q/`, with repeats preserved as versions) grouped into 425 topic clusters and tagged **Beginner**, **Intermediate**, or **Advanced**.
- **Multiple prep modes**:
  - `topics.html` — Browse and track progress by topic
  - `jd-prep.html` — Paste a job description to extract skills and plan prep
  - `resume-prep.html` — Turn resume bullets into likely interview questions
  - `experiences.html` — Round-by-round real interview reports
  - `behavioural.html` — Behavioural & STAR story practice
  - `plans.html` — Day-before, 2-week sprint, and 8-week study plans
  - `ai-prep.html` — Voice-enabled AI mock interview (Jarvis, powered by `coi-sw.js` for COOP/COEP headers on static hosting)
- **Built-in search** (`Ctrl+K`) powered by `data/questions.js`.
- **Light / Dark theme & skins** persisted in `localStorage`.

## Project Structure

```text
Techno-interview/
├── index.html                  # Landing page
├── topics.html                 # Topic clusters & progress tracker
├── jd-prep.html                # Job description analyzer
├── resume-prep.html            # Resume-based question prep
├── experiences.html            # Real interview experiences
├── behavioural.html            # Behavioural & STAR prep
├── ai-prep.html                # Jarvis voice mock interview
├── jarvis.html                 # Redirect to ai-prep.html
├── plans.html                  # Study plans
├── about.html                  # About & downloadable resume
├── coi-sw.js                   # Cross-origin isolation service worker for ai-prep.html
├── q/                          # 5,670 individual question pages
├── css/                        # Stylesheets (techno, learning, skins, home-cards, topics-layouts, jarvis-voice)
├── js/                         # Client-side scripts (techno, pages, sprite, jarvis-voice)
├── data/                       # questions.js & questions.json
├── content/                    # Diagrams & images used by question pages
├── local-media/                # Local diagrams & media assets
├── downloads/                  # Downloadable resume PDF
├── images/                     # Brand favicon.svg (#6366f1 Indigo), icons, site.webmanifest
└── .github/workflows/deploy.yml
```

## Run Locally

Serve the folder with any static HTTP server (opening `file://` directly may block service workers and local scripts):

```bash
# Python 3
python -m http.server 8000

# or Node.js
npx serve .
```

Then open `http://localhost:8000`.

## Deployment (GitHub Pages)

This repository includes `.github/workflows/deploy.yml` configured to deploy on every push to `main` or `master`:

1. Push this folder as its own GitHub repository.
2. Go to **Settings → Pages → Build and deployment**.
3. Set **Source** to **GitHub Actions**.
4. Push to `main` or `master` to trigger the deployment and get the live URL.
