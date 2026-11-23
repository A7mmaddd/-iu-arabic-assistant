# IU Arabic Courses Assistant

Prepared for: University Software Engineering Projects Exhibition 2026
Full project report and diagrams: [`docs/`](docs/)

## 1. Project Overview
IU Arabic Courses Assistant is an AI-powered website that helps non-native Arabic speakers understand course files
written in formal Arabic through summaries, translation, an AI tutor and quizzes, and helps instructors prepare,
publish and mark exams for mixed classes. The design follows Ian Sommerville's *Software Engineering*, from
requirements to implementation, with a layered architecture. [`MAPPING.md`](MAPPING.md) shows where every class
and use case of the design is in the code.

## 2. Technology Stack
- **Programming language:** Python 3.12+ (Python 3.10 reached end-of-life in October 2026)
- **Web framework:** Flask (served by Gunicorn on Render)
- **Artificial intelligence:** Google Gemini (`google-genai`)
- **Database:** Google Firebase – Cloud Firestore (`firebase-admin`)
- **Authentication:** Google Sign-In (`google-auth`)
- **File reading:** `pypdf` (PDF) and `python-pptx` (PowerPoint)
- **Encryption:** `cryptography` (Fernet)
- **Presentation layer:** HTML5, CSS3 and JavaScript, with the browser's Web Speech API for voice
- **Hosting:** Render (`render.yaml` Blueprint) · **Version control:** Git and GitHub

## 3. Deployment and Live Demo Instructions
The system can run locally on the demonstration laptop (recommended for the exhibition) or online on Render.

### Step 3.1: Environment Setup
Install Python 3.12 or newer, then in the project folder:
```bash
python -m venv venv
venv\Scripts\activate          # On macOS/Linux: source venv/bin/activate
pip install -r requirements.txt
```
The system reads its settings from environment variables:

| Variable | Required | Purpose |
|---|---|---|
| `GEMINI_API_KEY` | Yes | Google AI Studio key for Gemini. Without it, the AI replies in demo mode |
| `FIREBASE_CREDENTIALS` | No | Firebase service-account JSON (or put `firebase-key.json` in the project folder). Without it, data is kept in memory only |
| `GOOGLE_CLIENT_ID` | No | Turns on Google sign-in. Without it, a demo login (name and e-mail) is shown |
| `INSTRUCTOR_EMAILS` | No | Only these Google accounts may register a 6-digit staff number |
| `ALLOWED_EMAIL_DOMAIN` | No | Only Google accounts from these domains can sign in |
| `SECRET_KEY` | Yes (online) | Signs the login session cookie; Render generates it automatically |
| `LLM_MODELS` | No | Gemini models to use, in order (a busy model is skipped). Default: `gemini-3.5-flash-lite,gemini-3.1-flash-lite,gemini-3.8-flash` |

Example (Windows PowerShell): `$env:GEMINI_API_KEY = "your-key-here"`

### Step 3.2: Database Initialization
No database script is needed: Firebase (Cloud Firestore) creates each collection the first time data is written to it.
1. In the Firebase console open Project settings → Service accounts and click "Generate new private key".
2. Rename the file to `firebase-key.json` and put it in the project folder, or paste its whole content into `FIREBASE_CREDENTIALS`.
3. Never upload this file to GitHub (`firebase-key.json` is already in `.gitignore`).

To check the connection, open `http://127.0.0.1:5000/api/status`: it shows whether the AI key and the database were
found (it never shows the keys themselves).

### Step 3.3: Launching the Application
**Option A, local (recommended for the exhibition).** On Windows double-click `run.bat` (installs the libraries, opens
the browser and starts the server), or `run_with_key.bat` (asks for the Gemini key first). Or from the terminal:
```bash
python app.py        # http://127.0.0.1:5000
```
**Option B, online on Render.**
1. Push this folder to a GitHub repository (`render.yaml` must be at the root).
2. On render.com choose New → Blueprint and pick the repository.
3. Enter `GEMINI_API_KEY` and `FIREBASE_CREDENTIALS` when Render asks for them, then press Apply.
4. Open the link: https://iu-arabic-assistant.onrender.com

The free plan sleeps after about 15 minutes without visits; the first visit after that takes about one minute.

### Step 3.4: Executing the Live Demo
Prepare two browser windows (one normal, one private) and a short Arabic course PDF (5–10 pages).

| # | Use case | What to do | What the visitors see |
|---|---|---|---|
| 1 | UC-01 Sign Up / Sign In | Window 1: sign in and complete the profile with a 6-digit staff number | The account gets the Instructor role from the number |
| 2 | UC-02 Upload Course File | Upload the PDF | The file appears with its number of pages; scanned pages show a reading progress bar |
| 3 | UC-03 Summarize Content | Choose a page range and press Summarize | Bullet-point summary with page references and key terms |
| 4 | UC-04 Translate Summary | Press Translate summary | The summary in English |
| 5 | UC-06 Ask AI Tutor | Ask about the file, then ask something unrelated | An answer from the file only, then a polite refusal |
| 6 | UC-10 Generate Exam Questions | Generate 5 questions in English | Multiple-choice questions, each with an Arabic translation for the instructor |
| 7 | UC-11 / UC-12 Review, Add Own Question | Edit one question, then add your own | The system checks the answer against the file and warns if it is not there |
| 8 | UC-13 Publish Exam | Press Publish for students twice | The exam is locked and a 6-character join code appears |
| 9 | UC-16 Take Published Exam | Window 2: sign in as a student (9-digit number), enter the code, answer, switch tab once | Exam mode locks the other features; after submitting, the score and the correct answers |
| 10 | UC-15 View Exam Results | Window 1: open the results | The score, the most-missed questions and how many times the student left the page |

**Exhibition checklist:** open the online link a few minutes early so the server is awake · create and publish the
demo exam during the demo (exams are kept in memory) · check the internet connection (the AI needs Gemini) · keep a
recorded video of the demo as a backup.

## 4. Architectural Notes
The system follows a layered architecture with four layers, as shown in our architecture diagram. The Presentation Layer is the website interface in static/index.html, which has the login, upload, summary, AI tutor, quiz, exam and instructor pages. It sends requests to the Application Layer in app.py, which uses the classes in models.py: Google Sign-In, the AI tutor, the quiz generator, the exam manager and the instructor tools. Inside this layer, file processing follows a Pipes and Filters style. The text is first extracted from the file, and scanned pages are read by the AI in scan.py. Then the text is split into chunks, summarized, and translated if the student asks for it. The AI Service Layer is in services.py, where LLMService is the only class that calls Google Gemini, and it also holds the rules that keep religious terms as they are, answer from the file only, and never give fatwas. The Data Layer is in store.py and keeps the encrypted files, summaries and cached results, user profiles, chat history, and exams and results. Because each layer is separate, we can change the look of the website without touching the AI or the database code, and we can replace the AI model or the database by editing one layer only, without breaking the other features.

## 5. More Details
### Features
Student: summary (15 pages per part; bigger ranges are done in parts that appear one by one,
with a warning when pages could not be read), delete an uploaded file, translation, AI tutor (reply to an answer, ask by voice, listen to answers), quizzes,
take a published exam (exam mode locks the other features and counts leaving the page).
Instructor: generate exam questions in English or Arabic, edit questions and options, add own questions
(checked against the file), print or copy the exam (with or without answer key), publish with a code,
see results with the most-missed questions and how many times each student left the page.
English exams show an Arabic translation under every question (instructor only, never sent to students);
the instructor can write a question or options in Arabic and they are translated to English on save.
A "Guide" button (between dark mode and language) shows a short note next to every visible button for 5 seconds.

### Scanned PDFs (pages that are pictures)
Pages with no real text are read by Gemini in the background (scan.py): upload finishes at once, a bar shows
"reading pages: x of y", and the pages a user asks for are read first. Reading is 5 pages per request, 3 at a time;
the text is saved to the database after every batch, so it is read only once (also for other users of the same file).
If the server restarts in the middle, uploading the file again carries on from where it stopped. Pages the AI could
not read after 3 tries are listed in the summary warning; uploading the file again tries them again.

### First login (profile)
After Google sign-in, a new user fills a short form once: full name (required), university/staff number
(required: 9 digits = student, 6 digits = instructor), university e-mail (optional: students @stu.iu.edu.sa,
staff @iu.edu.sa) and university (optional, default "الجامعة الإسلامية"). It is saved to their Google account,
so the next sign-in goes straight in. One number can only be registered by one Google account.

### Database (Firebase / Cloud Firestore)
- The same file uploaded by different students is recognised by its SHA-256 hash: its text, summaries and
  translations are saved once and reused (no new AI call). Quizzes and exam questions are always made fresh.
- "New summary" / "New translation" asks the AI again for that user only; the saved copy is not replaced,
  so other users still get the first one.
- Each user's file list and AI-tutor chat are saved under that user only; nobody else can read their chat.
- Without FIREBASE_CREDENTIALS everything still works, but only in memory (resets when the server restarts).
- Never put the Firebase key file on GitHub (`firebase-key.json` is in .gitignore).

### Show up in Google search
The site already has a description, `/robots.txt` and `/sitemap.xml`. To get it into Google:
1. Open search.google.com/search-console -> Add property -> "URL prefix" -> paste your https://....onrender.com link.
2. Choose the "HTML tag" method and copy only the code inside `content="..."`.
3. On Render: Environment -> set `GOOGLE_SITE_VERIFICATION` to that code -> Save (it redeploys), then press Verify.
4. In Search Console: Sitemaps -> enter `sitemap.xml` -> Submit. Then URL Inspection -> Request indexing.
It usually appears in results within a few days to a few weeks. Links to the site from other pages
(e.g. the university or course page) help it rank higher.
