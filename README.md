# CariAdvise

CariAdvise is a career advice web app for students. It helps users explore careers, get personalised guidance from an AI Agent, and track their progress.

Built with Flask + Python + SQLite.

---

## Features

- **User Accounts:** Signup / Login / Logout with secure sessions
- **Career Explorer:** Browse careers, skills needed, and salary ranges
- **AI Agent - Cari Agent:** Ask career questions and get guidance
    - Suggests careers based on your interests, subjects, and skills
    - Explains what to study, what skills to learn, and next steps
    - Gives roadmap for each career path
- **Dashboard:** See your saved careers and recent advice
- **Responsive UI:** Works on phone and laptop
- **Secure by Design:** Secrets loaded from `.env`, never hardcoded

---

## Prerequisites

Before you start, install these:

- **Python 3.10+** - https://www.python.org/downloads/
- **Git** - https://git-scm.com/downloads
- **VS Code** - https://code.visualstudio.com/
- **A GitHub account**

Check your versions:
```bash
python --version
git --versionHow To Create The App (From Scratch)
If you want to rebuild CariAdvise from zero:
1. Create project folder:bashmkdir CariAdvise
cd CariAdvise2. Create virtual environment:bashpython -m venv venv
venv\Scripts\activate3. Install Flask:bashpip install Flask python-dotenv
pip freeze > requirements.txt4. Create the files:javascriptCariAdvise/
├── app.py
├── requirements.txt
├── Procfile
├── .env
├── .gitignore
├── templates/
│   ├── index.html
│   ├── login.html
│   ├── signup.html
│   └── dashboard.html5. Create .env (never commit this):javascriptSECRET_KEY=your-secret-key-here6. Create .gitignore:javascript.env
__pycache__/
*.pyc
cariadvise.db
venv/7. In app.py, load the secret from environment:pythonimport os
from dotenv import load_dotenv
load_dotenv()

app.secret_key = os.environ.get("SECRET_KEY", "dev-only-change-me")8. Initialise Git + push to GitHub:bashgit init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/Nathfreq/CariAdvise.git
git push -u origin mainHow To Run It (Locally)
1. Clone the repo:bashgit clone https://github.com/Nathfreq/CariAdvise.git
cd CariAdvise2. Create + activate venv:bashpython -m venv venv
venv\Scripts\activate3. Install dependencies:bashpip install -r requirements.txt4. Create .env:javascriptSECRET_KEY=your-secret-key-here5. Run:bashpython app.pyOpen 127.0.0.1:5000
How The Agent Works
The Cari Agent is the AI helper inside the app.
User types a question in the dashboard, e.g. "I like maths and art, what career fits me?"App sends the question + user interests to the Agent logic in app.pyAgent matches interests / subjects to careers in its knowledge baseAgent returns:Top 3 career matchesWhy each fits youSubjects to focus onSkills to learn3 next steps / roadmapAdvice is saved to the database so you can view it laterNo API key is stored in code. If you use an external AI API, put the key in .env as e.g. OPENAI_API_KEY=... and load it with os.environ.get().
Project Structure
app.py - Main Flask app + Agent logic + routestemplates/ - HTML pagesrequirements.txt - Python packagesProcfile - Deployment config for Render.env - Local secrets (ignored, not committed).gitignore - Files Git should ignoreDeployment
This app uses a Procfile for Render.
Push to GitHubCreate new Web Service on Render from this repoSet Environment Variable in Render dashboard:SECRET_KEY = your-production-secretDeployDo NOT put secrets in app.py or commit .env.
License
For school / learning use.