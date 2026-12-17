<div align="center">

# 📚✨ AI Notes Assistant

### *Upload your notes. Learn them smarter.* 🧠

An AI-powered study and revision platform: summaries, chat, quizzes, flashcards and a resume builder in one place.

![Python](https://img.shields.io/badge/Python-3.12+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?style=for-the-badge&logo=django&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![Gemini](https://img.shields.io/badge/Google_Gemini-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white)

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)

</div>

---

## 🚀 Features

| | Feature | What you can do |
| :---: | --- | --- |
| 🔐 | **Accounts** | Register, sign in, reset password by email, use Google sign-in |
| 📂 | **Materials** | Upload, view and delete PDF, DOCX and TXT files |
| 📝 | **Summaries** | Long, short or key points; save, search, filter, download as PDF |
| 💬 | **Chat** | Ask questions about a file and revisit past answers |
| 🎯 | **Quizzes** | Timed MCQs with chosen difficulty and length, reviews and score history |
| 🃏 | **Flashcards** | Generate, review and track revision per material |
| 📊 | **Dashboard** | Charts and cards for study activity and quiz progress |
| 💼 | **Resume** | Build a PDF resume, add practised topics, get an AI role-fit review (with consent) |

## 🧰 Tech Stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,django,sqlite,html,css,js,git,github" alt="Python, Django, SQLite, HTML, CSS, JavaScript, Git, GitHub" />
</p>

| Layer | Tools |
| --- | --- |
| ⚙️ Backend | Python, Django, Django ORM |
| 🎨 Frontend | Django templates, HTML5, CSS3, JavaScript |
| 🗄️ Database | SQLite |
| 🤖 AI | Gemini API (Google Gen AI SDK) |
| 🔑 Auth | Django auth, django-allauth |
| 📄 Documents | PyMuPDF (PDF), python-docx (DOCX), charset-normalizer (TXT), ReportLab (PDF export) |

## 🔄 How It Works

```mermaid
flowchart LR
    A[📤 Upload] --> B[🔍 Extract text] --> C[🤖 Gemini]
    C --> D[📝 Summaries]
    C --> E[💬 Chat]
    C --> F[🎯 Quizzes]
    C --> G[🃏 Flashcards]
    F --> H[📈 Progress]
    G --> H
    H --> I[📊 Dashboard]
    H --> J[💼 Resume]
```

## ⚡ Quick Start

**You need:** Python 3.12+, Git and a Gemini API key. Gmail SMTP and Google OAuth are optional.

```powershell
# 1. Clone and create a virtual environment
git clone <your-repository-url>
cd <project-folder>
py -3.13 -m venv .venv          # or py -3.12
.\.venv\Scripts\Activate.ps1

# 2. Install dependencies
python -m pip install -r requirements.txt

# 3. Add your .env file (see below), then set up the database
python manage.py migrate
python manage.py createsuperuser

# 4. Run
python manage.py runserver
```

🌐 Open **http://127.0.0.1:8000/**

<details>
<summary>📦 <b>No requirements.txt yet?</b></summary>

```powershell
python -m pip install Django django-allauth google-genai pymupdf python-docx charset-normalizer reportlab python-dotenv
python -m pip freeze > requirements.txt
```

</details>

### 🔧 Environment Variables

Create `.env` beside `manage.py`:

```dotenv
GEMINI_API_KEY=your_gemini_api_key
GEMINI_MODEL=your_configured_gemini_model

# Optional: password-reset emails (use a Google App Password)
EMAIL_HOST_USER=your_gmail_address
EMAIL_HOST_PASSWORD=your_gmail_app_password

# Optional: Google sign-in
GOOGLE_CLIENT_ID=your_google_oauth_client_id
GOOGLE_CLIENT_SECRET=your_google_oauth_client_secret
```

> 💡 Your Django settings must load these variables. For Google sign-in, configure the django-allauth provider and register the app's exact callback URL. Gemini limits depend on your Google account and model.

## 🗂️ Project Structure

```text
project-root/
├── config/            # ⚙️ Settings and root URLs
├── core/              # 🧩 Models, views, forms, services
├── media/             # 📁 Uploaded files (local)
├── templates/         # 🎨 HTML templates
├── manage.py
├── requirements.txt
├── .env               # 🔒 Secrets, never commit
└── README.md
```

<details>
<summary>🧬 <b>Data models</b></summary>

`User` · `StudyMaterial` · `Summary` · `ChatHistory` · `Quiz` · `QuizQuestion` · `QuizAttempt` · `AttemptAnswer` · `Flashcard` · `RevisionProgress` · `ResumeProfile`

Records link to their owner and, where relevant, to a material or quiz. Resume PDFs are generated on demand, not stored.

</details>

## 🛡️ Security and Deployment

- 🔒 Never commit `.env`, API keys, `SECRET_KEY`, OAuth secrets or email passwords.
- 👤 Filter all user data by the signed-in user. Django stores passwords as hashes.
- ✅ Ask for consent before sending resume content to Gemini.
- 📏 Check upload size and file-type limits.
- 🏭 For production: turn off debug, set allowed hosts and HTTPS, use a production database and web server, configure static and media storage, and back up data.

After changing models, run `python manage.py makemigrations` and `python manage.py migrate`

---

<div align="center">

**Made with ❤️ for students** · ⭐ Star this repo if it helps you study!

</div>
