# 🦈 FinFacts

A shark information chatbot ("Finn") for students, divers and curious people. Built for DS314 on the provided FastAPI + LangGraph + Gemini starter.

## SDG and use case

**SDG 14: Life Below Water.** Fear and myths about sharks contribute to support for overfishing and finning, while many species are threatened. FinFacts gives accurate, friendly information so people understand and protect sharks.

**It can:** profile a species, filter species (endangered, filter feeders, Philippine species), compare two sharks, express a shark's size in "people end to end", and answer biology, myth, conservation, Philippine context and water-safety questions from a knowledge base.
**It cannot:** give medical or emergency advice, guarantee water safety, identify sharks from vague descriptions, or discuss non-shark topics.

## Features

| Requirement | Where |
|---|---|
| RAG | `knowledge/*.md` + `tools/retrieval.py` (BM25 with no-match threshold) |
| Tools | `tools/shark_tools.py`: `get_shark_species`, `find_sharks`, `compare_sharks`, `size_in_humans`, plus `search_knowledge` |
| Memory | `agent/memory.py`: last 10 messages + profile (favorite shark, height, water activity, city) |
| Workflow | `agent/workflow.py`: guard → decide → tool → decide … → answer (max 5 decisions) |
| Prompt and guardrails | `agent/prompt.py`, `agent/guard.py`, strict tool inputs, rate limit |
| UI | `web/` |

## Data

- `knowledge/`: self-written summaries of general shark science and conservation information. Not an official source.
- `data/sharks.csv`: 14 species with approximate figures written from general knowledge, **not an official dataset**. Verify status at iucnredlist.org. Add and cite real sources (IUCN Red List, FishBase) before submitting.

## Setup and run

Python 3.11 or 3.12.

```bash
python -m venv .venv
.venv/bin/python -m pip install -r requirements.txt     # Windows: .\.venv\Scripts\python.exe
```

Create `.env` (never commit):

```
GEMINI_API_KEY=your_key_here
GEMINI_MODEL=gemini-3.1-flash-lite
```

```bash
.venv/bin/python main.py      # open http://127.0.0.1:8000/
python tests_offline.py       # optional checks, no API key needed
```

## Deploy on Render

Put `main.py` and `requirements.txt` at the repo root, create a Render Web Service, build command `pip install -r requirements.txt`, start command `python -m uvicorn main:app --host 0.0.0.0 --port $PORT`, and set `GEMINI_API_KEY` (and optionally `GEMINI_MODEL`).

Links: GitHub: _add_ · Render: _add_

## Known limitations

- Only 14 species and 7 short knowledge documents.
- Keyword retrieval; paraphrases and Tagalog-only queries may miss.
- Figures are approximate; conservation status changes over time.
- Profile extraction uses simple patterns (e.g. "I'm 1.6 m tall", "my favorite shark is the tiger shark").
- Sessions are in memory and reset on restart; Render free tier sleeps when idle.
- Free-tier Gemini quota limits may cause temporary errors.
