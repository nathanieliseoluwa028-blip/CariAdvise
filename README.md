# CariAdvise

CariAdvise is a career advice web app for students. It helps users explore careers, get personalised guidance from an AI Agent, and track their progress.

Built with Flask + Python + SQLite.

## Features

- User Accounts: Signup / Login / Logout with secure sessions
- Career Explorer: Browse careers, skills needed, and salary ranges
- AI Agent - Cari Agent: Ask career questions and get guidance
- Dashboard: See your saved careers and recent advice
- Responsive UI: Works on phone and laptop
- Secure by Design: Secrets loaded from .env, never hardcoded

## Prerequisites

- Python 3.10+
- Git
- VS Code
- A GitHub account
## How To Create The App (From Scratch)

1. Create project folder:
mkdir CariAdvise
cd CariAdvise

2. Create virtual environment:
python -m venv venv
venv\Scripts\activate

3. Install Flask:
pip install Flask python-dotenv
pip freeze > requirements.txt

4. Create these files:
- app.py
- requirements.txt
- Procfile
- .env
- .gitignore
- templates / index.html, login.html, signup.html, dashboard.html

5. Create .env (never commit this):
SECRET_KEY=your-secret-key-here

6. Create .gitignore:
.env
__pycache__/
cariadvise.db
venv/

7. In app.py, load secret from environment:
app.secret_key = os.environ.get("SECRET_KEY", "dev-only-change-me")
## How To Run It (Locally)

1. Clone the repo:
git clone https://github.com/Nathfreq/CariAdvise.git
cd CariAdvise

2. Create + activate venv:
python -m venv venv
venv\Scripts\activate

3. Install dependencies:
pip install -r requirements.txt

4. Create .env:
SECRET_KEY=your-secret-key-here

5. Run:
python app.py

Open http://127.0.0.1:5000

## How The Agent Works

The Cari Agent is the AI helper inside the app.

1. User types a question, e.g. "I like maths and art, what career fits me?"
2. App sends the question + user interests to the Agent logic in app.py
3. Agent matches interests / subjects to careers
4. Agent returns:
- Top 3 career matches
- Why each fits you
- Subjects to focus on
- Skills to learn
- 3 next steps / roadmap
5. Advice is saved to the database so you can view it later

No API key is stored in code. If you use an external AI API, put the key in .env and load it with os.environ.get().
## Project Structure

- app.py - Main Flask app + Agent logic + routes
- templates/ - HTML pages
- requirements.txt - Python packages
- Procfile - Deployment config for Render
- .env - Local secrets (ignored, not committed)
- .gitignore - Files Git should ignore

## Deployment

1. Push to GitHub
2. Create new Web Service on Render from this repo
3. Set Environment Variable in Render dashboard:
SECRET_KEY = your-production-secret
4. Deploy

Do NOT put secrets in app.py or commit .env.

## License

For school / learning use.
