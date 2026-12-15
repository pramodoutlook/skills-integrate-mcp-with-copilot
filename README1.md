# skills-integrate-mcp-with-copilot

Repository: https://github.com/pramodoutlook/skills-integrate-mcp-with-copilot

## Overview

A web application for Mergington High School that lets users view extracurricular activities and sign students up for them. The repository was used for the GitHub Skills exercise "Integrate MCP with GitHub Copilot".

## Features

- View activities with category, description, schedule and available spots
- Search by name, category, description or schedule
- Filter by category, and sort by name or start time
- Sign up and unregister students

## Tech stack

- **Backend:** Python, FastAPI, Uvicorn
- **Frontend:** HTML, CSS, JavaScript

## Project structure

| Path | Purpose |
| --- | --- |
| `src/app.py` | API and activity data |
| `src/static/` | Web page, script and styles |
| `src/README.md` | Application documentation |
| `requirements.txt` | Python dependencies |
| `.github/` | Exercise steps and workflows |
| `.vscode/mcp.json` | GitHub MCP server configuration |

## Git commands

Clone the repository:

```bash
git clone https://github.com/pramodoutlook/skills-integrate-mcp-with-copilot.git
cd skills-integrate-mcp-with-copilot
```

Create a branch for your change:

```bash
git switch -c my-change
```

Review and commit:

```bash
git status
git diff
git add <file>
git commit -m "Describe the change"
```

Push the branch, then open a pull request on GitHub:

```bash
git push -u origin my-change
```

Get the latest changes from `main`:

```bash
git switch main
git pull
```

View recent history:

```bash
git log --oneline -10
```

## Running locally

```bash
pip install -r requirements.txt
cd src
uvicorn app:app --reload
```

Open http://localhost:8000. API documentation is at http://localhost:8000/docs.

## API

| Method | Endpoint | Description |
| --- | --- | --- |
| GET | `/activities` | List activities and participants |
| POST | `/activities/{activity_name}/signup?email=...` | Sign up a student |
| DELETE | `/activities/{activity_name}/unregister?email=...` | Unregister a student |

## Known limitations

- Data is held in memory and is lost when the server restarts.
- There is no login, so anyone can sign up or unregister any student.
- The participant limit is not enforced on signup.
- Participant emails are not validated or escaped, which allows script injection.
