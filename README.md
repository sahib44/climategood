# Firsthand

**Who should pay for the grid upgrades a new data center needs?** Firsthand helps voters find what a candidate has said about questions like this and jump straight to the moment they said it.

We built and live-tested Firsthand during **MT-haCks**, an eight-hour hackathon at Rutgers. We competed in the Climate Good track sponsored by the Rutgers Office of Climate Action and won **Best Use of Browserbase** and **Design/UI/UX**.

## What voters see

Choose a candidate and an issue, such as electricity costs, clean power requirements, water use, or local approval for data centers. Firsthand shows matching statements in chronological order. Each result includes the exact words from the transcript, surrounding context, the date, the publisher, and a timestamped video link.

Firsthand also shows how many videos and hours it searched. **“No statement found”** means the searchable material yielded no verified match. A candidate may have addressed the issue in a video without published captions or in a source we couldn't access. Firsthand leaves that question open and never scores or ranks candidates.

## How a statement reaches the screen

1. **Find sources.** Browserbase and Playwright collect public video listings from permitted sources, including archived campaign sites. The ingestion process deduplicates videos and records completed and blocked listings so interrupted searches can resume.
2. **Check the source.** A reviewer confirms the speaker, publisher, date, and venue. The pipeline uses published transcripts or captions. Videos without transcripts count toward coverage gaps.
3. **Find relevant moments.** Gemini proposes passages, topics, and timestamps. A keyword search provides an offline fallback.
4. **Verify the words.** Python checks each proposed passage against the transcript, corrects the timestamp, and retrieves nearby context. The displayed quote comes directly from the transcript. Proposals that fail verification are discarded.
5. **Present the evidence.** A FastAPI backend serves verified statements and coverage data to a React and Vite frontend.

The verifier checks whether the words appear in the transcript. Voters can use the linked clip to judge what the speaker meant.

## What we learned about coverage

In one ingestion snapshot covering six candidates, 26 videos were searchable and 51 more lacked transcripts. Three candidates had no searchable videos at all. Showing those gaps alongside results helps voters distinguish a sparse search record from a candidate's silence.

## Run locally

The hackathon team tested Firsthand live. For a reproducible local demo, the repository also includes fictional examples in `data/seed/`. Keyword mode requires no API key.

Requires Python 3.11+ and Node 20+.

```bash
cp .env.example .env
python3 -m venv .venv && .venv/bin/pip install -r backend/requirements.txt
.venv/bin/python -m pytest
.venv/bin/uvicorn main:app --reload --app-dir backend --port 8000
```

In a second terminal, from the repository root, start the frontend.

```bash
cd frontend && npm install && npm run dev
```

Open http://localhost:5173. The API docs are at http://127.0.0.1:8000/docs.

### Modes
- `ONRECORD_MODE=keyword` (default): phrase matching. Works offline with no API key. This is the demo fallback.
- `ONRECORD_MODE=llm`: Gemini **proposes** moments and code verifies them. Needs `GEMINI_API_KEY`. Falls back to keyword mode on any error.

## Project documentation

- [Contributor rules](AGENTS.md), [product overview](docs/PRODUCT.md), and [tasks](docs/TASKS.md)
- [Data format](docs/DATA_FORMAT.md) and [source guidelines](docs/SOURCES.md)
- [Quote verifier](backend/verify.py) and [transcript retrieval](scripts/fetch_transcript.py)

## Report a problem

Every card links to `POST /reports`, which writes to a local log, and to a mailto address (`ONRECORD_REPORT_EMAIL`). See [docs/TRUST_AND_SAFETY.md](docs/TRUST_AND_SAFETY.md) for what happens next.
