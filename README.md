# StudySpring

### Turn the material you have into the practice you need.

StudySpring is a student-built study platform that connects course organization, document importing, AI-generated practice, flashcards, and topic progress. It helps students move from a pile of notes to a focused question: **what should I practise next?**

**[Open StudySpring →](https://studyspring.onrender.com)** · [Student workflow](#a-student-workflow) · [Our story](#why-we-built-it) · [Future vision](#where-were-going) · [Run locally](#run-locally)

```mermaid
flowchart LR
    A["Bring your material<br/>Notes · PDFs · Scans"] --> B["Organize topics<br/>Detect headings · Review sections"]
    B --> C["Practise with AI<br/>Questions · Answers · Explanations"]
    C --> D["Know what to review<br/>Topic progress · Adaptive practice"]
    D --> C
    style A fill:#edf7f0,stroke:#398060,color:#173d32
    style B fill:#edf7f0,stroke:#398060,color:#173d32
    style C fill:#d0edda,stroke:#398060,color:#173d32
    style D fill:#d0edda,stroke:#398060,color:#173d32
```

*Product workflow diagram. The hosted prototype may take a moment to wake up.*

## See StudySpring in action

Actual screenshots captured from [the hosted app](https://studyspring.onrender.com), using an explicitly labelled Biology demo course and original sample notes. These show version `2026.07.23.5`; no private student material is shown.

### Your course workspace

Choose a course, see your saved-material counts, and find your next study action.

![StudySpring course dashboard showing a Biology showcase course, note and flashcard counts, and the daily study plan.](docs/assets/dashboard.png)

### Review a flashcard

Test recall first, then reveal the answer and move through your saved cards.

![StudySpring flashcard review with an example question about mitosis and its revealed answer.](docs/assets/flashcards.png)

### Start focused AI practice

Select a saved topic, see the source size and recommended question count, and request practice questions from that material. This screenshot shows the generation controls, not a generated quiz result.

![StudySpring topic practice panel with a Cell Division source, recommended question count, and Generate AI questions button.](docs/assets/topic-practice.png)

## Why we built it

A single school course can mean teacher slides, handwritten notes, worksheets, copied text, and long PDF chapters. Students spend time collecting material, but turning it into useful practice is another challenge entirely.

StudySpring grew out of that everyday frustration. We wanted a tool that works with the material students actually study and helps them identify gaps in their understanding. A chapter about muscles contains several distinct topics; practising muscle naming should have a clear starting point of its own.

Built by **Mars Sun, Kenneth Wu, and Bernard Kim**, the project developed through testing, debugging, and student-driven feedback. Codex assisted with implementation and iteration. Product decisions grew from trying real study workflows and questioning what was confusing or unreliable.

## What you can do today

| Student need | StudySpring feature |
| --- | --- |
| Keep subjects organized | Create courses with optional exam dates; label notes by unit, chapter, lesson, and topic. |
| Bring existing material | Paste text, import readable PDFs, or extract text from photos and scanned PDF pages. |
| Focus a long chapter | Detect clear headings, review and rename proposed sections, and save them as topic notes while optionally keeping the original. |
| Practise what you are learning | Choose a saved topic and generate multiple-choice questions with Gemini, or create questions manually. |
| Understand mistakes | Review quiz answers and explanations. |
| Practise written responses | Answer saved short-answer questions and request AI feedback against a marking guide. |
| Remember key ideas | Create and review flashcards. |
| Decide what to revisit | See topic accuracy, recent quiz results, suggested review, and adaptive practice that prioritizes weaker topics. |
| Keep a record | Download a CSV progress report. |

AI features require a configured Gemini key. Manual notes, flashcards, and quizzes work without one. AI feedback is practice guidance, can contain mistakes, and is not an official teacher assessment.

## A student workflow

**Example: preparing for a Grade 12 kinesiology test on muscles.** This illustrates implemented features; it is not a claim of measured learning outcomes.

1. **Create a course.** Add Kinesiology and an optional exam date.
2. **Bring your chapter.** Import a PDF or paste lesson text. Readable PDFs use local text extraction; scanned pages can use Gemini to read the text.
3. **Organize the chapter.** Open **Organize a note into topics**, choose the document, and select **Find topic sections**. Clear headings can produce sections such as “4.1 Muscle Naming,” “4.2 Muscle Structure,” and “4.3 Muscle Contractions.” Review the names and save.
4. **Choose a topic.** Select “Muscle Structure” in **Practice a topic with AI**. Notes carrying that topic are used to prepare the quiz source.
5. **Answer and understand.** Complete the questions and review explanations for missed answers.
6. **Return with a purpose.** Use topic progress and adaptive review to revisit weaker areas. Make flashcards for key facts and repeat.

The organizer detects headings with code and does not consume Gemini quota. It needs recognizable headings; it does not infer reliable boundaries from arbitrary prose. Large topic sources are bounded and may be sampled, so generation does not guarantee coverage of every sentence.

**[Try the workflow on StudySpring →](https://studyspring.onrender.com)**

## How we built it

| Tool | Role |
| --- | --- |
| **Python** | Application logic, document processing, database operations, and AI requests. |
| **Streamlit** | Browser interface: courses, forms, uploads, quizzes, flashcards, and progress displays. |
| **SQLite** | Stores courses, notes, questions, attempts, flashcards, and quiz records. |
| **pypdf / PyMuPDF** | Extract PDF text, inspect pages, and render scanned pages for recognition. |
| **Google Gemini API** | Generates questions, reads scanned text, and provides short-answer feedback through a lightweight REST client. |
| **Git / GitHub** | Version history, isolated branches, pull requests, and collaboration. |
| **Render** | Hosts the public Python application. |
| **VS Code / Codex** | Development, AI-assisted implementation, testing, and debugging. |

The project started with course management, manual questions, and flashcards. We added persistent records, PDF importing, AI practice, progress tracking, and topic-focused generation. Each stage exposed constraints that shaped the next iteration.

### What the difficult parts taught us

**Large uploads are a systems problem.** Scanned documents and AI generation repeatedly hit the hosting instance's memory ceiling. We moved toward temporary files, page-by-page processing, smaller request batches, incremental saves, and bounded note previews. The Gemini integration uses Python's HTTP tools instead of loading a larger SDK.

**AI limits shape the experience.** Provider quotas and long documents made a single “generate everything” action unreliable. Focused topics and smaller requests make the work easier to control. Completed question batches are saved so a later failure does not discard them.

**Organization matters as much as generation.** Repeated source selectors and separate question-bank steps made the workflow confusing. Topic selection gives students a concrete starting point and gives progress tracking a meaningful unit of measurement.

**A merge and a deployment are different events.** A visible application version/build identifier helps identify which code is running. Branches and pull requests make changes reviewable before production.

StudySpring remains an evolving prototype. These changes address specific failure modes; they do not guarantee every document or AI request will succeed.

## Where we're going

Our vision is a high-school study workspace that connects **course material → understanding → practice → feedback**.

Future development aims to deliver:

- A simpler interface with a clear path from importing material to starting practice.
- More reliable document processing, durable storage, and recovery after interruptions.
- Better topic discovery for loosely structured notes, with student review of suggested boundaries.
- Original or openly licensed Ontario course packs with lessons, worked examples, and meaningful practice.
- A course-authoring workflow that makes educational content easier to maintain.
- Richer review planning based on demonstrated weaknesses.
- Better mobile usability, accessibility, and support for individual student accounts.

These are roadmap items, not completed features. A separate `rebuild/studyspring-v2` branch was created to support a future rebuild; this page showcases the application in `main`.

## Run locally

Requires Python and Git. From a terminal:

```powershell
git clone https://github.com/mars0127/studyspring.git
cd studyspring
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python -m streamlit run app.py
```

For optional AI features, set `GEMINI_API_KEY` privately as an environment variable or in `.streamlit/secrets.toml`:

```toml
GEMINI_API_KEY = "your-own-key"
```

Never commit a real key. `.env` and `.streamlit/secrets.toml` are ignored by Git. The hosted app reads its key from server configuration.

Run the automated checks with:

```powershell
python -m unittest discover -s tests -v
```

## Hosting, data, and document limits

The current hosted defaults accept PDFs up to **40 MB** and automatic scans up to **120 pages**. Limits, AI availability, and provider quotas can affect a session. Keep original material and avoid using the prototype as your only store of important work.

SQLite data is durable only when its file is on persistent storage. For Render, configure `STUDYSPRING_DATABASE_PATH` to a mounted disk location such as `/var/data/studyspring.db`. Without persistent storage, records can disappear on a restart or deployment. A public URL alone does not provide private student accounts or data isolation.

Readable PDF extraction runs on the server. Scanned pages used for recognition and study excerpts used for AI practice are sent to Google Gemini. Avoid uploading sensitive personal material.

## Explore and contribute

Start with a small, non-sensitive note and try the workflow. Useful feedback includes where the interface becomes confusing, which headings are missed, and what would make practice more useful. Bug reports should include the visible app version and steps to reproduce, without API keys or private notes.

Propose changes on a branch through a pull request, with verification appropriate to the change.

**[Visit StudySpring](https://studyspring.onrender.com)** · [Report an issue](https://github.com/mars0127/studyspring/issues) · [Browse the code](https://github.com/mars0127/studyspring)
