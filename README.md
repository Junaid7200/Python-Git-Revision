# Python-Git-Revision

My personal revision workspace: Python and data analysis lab notebooks, fundamentals revision notebooks, a Django + React full-stack practice app, notes from a Git and GitHub course, and PDFs I use for interview prep. It is a study archive with several tracks, not one packaged app.

## What is inside

| Folder | What it is |
| --- | --- |
| `Fast Labs/` | Python lab notebooks that move from basics into data work: variables, conditions and loops (lab 2), strings and functions (lab 3), lists, dictionaries, tuples and sets (lab 4), inventory and order history with file I/O (lab 5), regular expressions on text files (lab 6), classes such as a password generator, text analyzer and hangman game (labs 7 and 8), and Pandas analysis and plotting on stock prices, the Titanic dataset and QS 2025 rankings (labs 9 to 11), plus `Solutions.ipynb`. |
| `Django-Practice/` | Full-stack practice app (details below) and `notes.ipynb`, my notes on Django structure, models and migrations, serializers, DRF views, CORS and connecting React. |
| `Basics - Revision/` | Revision notebooks on NumPy, Pandas, Matplotlib, Markdown in Jupyter, Python strings, lists, sets, dictionaries and tuples, and databases, data structures and OOP; two linear algebra lab notebooks; and interview Q&A PDFs on OOP, databases, data structures, web basics and full-stack React and Django. |
| `GItHub Course/` | `Notes.txt`, my notes on the Git workflow (staging, commits, `.gitignore`, log). |
| Root PDFs | Reference notes on React and React Router, and a machine learning Q&A. |

## Django + React practice app

**Backend** (`Django-Practice/Backend/client_portal/`): Django with Django REST Framework, `django-cors-headers` and PostgreSQL settings loaded through `python-decouple`.

- `clients` app: a `Client` model (contact, company, address, account manager, revenue, priority) with `GET` and `POST /api/clients/`.
- `schoolManagement` app: `School`, `Student`, `Teacher` and `Subject` models exposed through a DRF router at `/api/management/schools/`, `/students/`, `/teachers/` and `/subjects/`, plus two custom list actions (`schools/ids_only/` and `subjects/subject_names/`).

**Frontend** (`Django-Practice/Frontend/react/`): React 19, TypeScript, Vite, Tailwind CSS, React Router, `react-hook-form`, `zod` and shadcn-style UI components.

- `ClientPage.tsx` lists clients and creates new ones through the API.
- `management.tsx` is a route-driven page that builds forms for schools, teachers, students and subjects.
- `ChatBot.tsx` is a chat layout with a sidebar and navbar (UI only).

## Tech

Python, Jupyter, NumPy, Pandas, Matplotlib, Django, Django REST Framework, PostgreSQL, React, TypeScript, Vite, Tailwind CSS, uv, npm.

## How to run the practice app

Backend, from `Django-Practice/Backend/client_portal/`:

```bash
uv sync
# create a .env with SECRET_KEY, POSTGRESQL_NAME, POSTGRESQL_USER, POSTGRESQL_PASSWORD
# (optional: POSTGRESQL_HOST, POSTGRESQL_PORT)
uv run python manage.py migrate
uv run python manage.py runserver   # port 8000
```

Frontend, from `Django-Practice/Frontend/react/`:

```bash
npm install
npm run dev   # port 5173, talks to the backend on port 8000
```

The notebooks open in Jupyter or VS Code.
