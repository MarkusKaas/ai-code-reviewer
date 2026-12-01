# AI Code Reviewer

Paste a code snippet or drop in a GitHub PR URL and get a structured review back: bugs, security issues, performance problems and style notes, each with a severity rating and a concrete fix.

Built with FastAPI, the Claude API (tool_use for guaranteed structured output) and Monaco Editor.

## What it does

- **Code snippet review**: paste any code, pick a language (or auto-detect), and get a score (0–10), a verdict and a categorised issue list.
- **Inline highlights**: lines with issues are highlighted in the editor by severity. Click a line reference in the results to jump to it.
- **GitHub PR review**: paste a PR URL to get a per-file review of every changed file, reviewed in parallel. Files are ranked worst-first and the PR gets an overall summary (average score, critical count, skipped files).
- **Copy as Markdown**: export any review in a format ready to paste into a PR comment.
- **Structured output**: every issue has a category (`bug` / `security` / `performance` / `style` / `logic`), a severity (`critical` / `warning` / `suggestion`), a line reference and a specific fix.
- **Keyboard shortcut**: `Cmd+Enter` / `Ctrl+Enter` runs a review, including from inside the editor.

## Stack

| Layer | Tech |
|-------|------|
| Backend | Python · FastAPI · Uvicorn |
| AI | Claude API (tool_use) · Haiku by default |
| Schemas | Pydantic v2 |
| GitHub | GitHub REST API (httpx, paginated) |
| Frontend | Vanilla JS · Monaco Editor (single HTML file, no build step) |
| Tests | pytest (Claude and GitHub stubbed, runs offline) |

## Setup

```bash
# 1. Clone and enter the project
git clone https://github.com/MarkusKaas/ai-code-reviewer
cd ai-code-reviewer

# 2. Create a virtual environment
python3 -m venv .venv
source .venv/bin/activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Configure environment
cp .env.example .env
# Edit .env and add your ANTHROPIC_API_KEY
# Optionally add GITHUB_TOKEN for private repos / higher rate limits

# 5. Start the server
cd backend
uvicorn main:app --host 127.0.0.1 --port 8000
```

Open [http://localhost:8000](http://localhost:8000). The dot in the header shows whether the backend is up and which model it is using.

## API

| Method | Endpoint | Body |
|--------|----------|------|
| `POST` | `/review` | `{code, language?, context?}` |
| `POST` | `/review-pr` | `{pr_url, language?, context?}` |
| `GET` | `/health` | — |

Interactive docs are served at `/docs`. Every response carries an `X-Request-ID` header that matches the server log line for that request.

| Status | Meaning |
|--------|---------|
| `400` | Empty or oversized code, or a PR with no reviewable / too many files |
| `401` | `API_KEY` is set and the `X-API-Key` header is missing or wrong |
| `404` / `429` | GitHub: PR not found, or rate limit reached |
| `422` | Request failed validation (e.g. not a GitHub PR URL) |
| `502` | The model returned an unusable review, or GitHub errored |
| `503` | `ANTHROPIC_API_KEY` is not configured |
| `504` | Claude or GitHub timed out |

## Configuration

Everything is optional except `ANTHROPIC_API_KEY`. See [`.env.example`](.env.example) for the full list. The ones you're most likely to change:

| Variable | Default | Purpose |
|----------|---------|---------|
| `REVIEW_MODEL` | `claude-haiku-4-5-20251001` | Set to `claude-sonnet-4-6` for slower, more thorough reviews |
| `REVIEW_CONCURRENCY` | `4` | How many PR files are reviewed in parallel |
| `MAX_PR_FILES` | `20` | Reject PRs with more reviewable files than this |
| `MAX_CODE_CHARS` | `50000` | Max snippet size sent to the model |
| `API_KEY` | — | Require an `X-API-Key` header on review endpoints (set before deploying) |

## Development

```bash
pip install -r requirements-dev.txt
pytest            # 39 tests, offline: Claude and GitHub are stubbed
ruff check backend tests
```

CI runs lint and tests on Python 3.11 and 3.13 for every push and pull request.

## Architecture notes

See [DECISIONS.md](DECISIONS.md) for why each technology was chosen and what alternatives were considered.
