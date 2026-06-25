# Trying-Out-HackerRank-s-Hiring-Agent

A walkthrough of setting up and running [`interviewstreet/hiring-agent`](https://github.com/interviewstreet/hiring-agent), HackerRank's open-source resume scoring tool, on Windows with a local (Ollama) LLM backend.

## What it is

Hiring Agent is a CLI pipeline that:
1. Converts a resume PDF to structured text
2. Extracts sectioned data (basics, work, education, skills, projects, awards) using an LLM
3. Pulls GitHub profile/repo signals if a GitHub username is present on the resume
4. Scores the candidate across four categories with evidence, bonus points, and deductions

No GUI — it's a Python script run from the command line.

## Setup notes

**Environment:**
- Windows, project + virtual environment stored on a secondary drive to save space on the main disk
- Python 3.11 (the repo pins `.python-version` to `3.11.13`)
- Backend: Ollama running `gemma3:4b` locally (no API key needed)

**Gotchas encountered along the way:**

| Issue | Cause | Fix |
|---|---|---|
| `git`/`python` not recognized in terminal | Installers didn't add them to PATH, or terminal opened before install | Verify install location with `where`, add folders to PATH manually, restart terminal |
| `python --version` redirected to Microsoft Store | Windows' built-in "App execution alias" intercepts the `python` command | Settings → Apps → Advanced app settings → App execution aliases → disable the Python ones |
| `pip install` failed building `pydantic-core` wheel (missing `link.exe`) | Project was being installed under Python 3.14, which doesn't yet have a prebuilt wheel for that package, so pip tried compiling it from source via Rust and needed a C++ linker | Installed Python 3.11.13 side-by-side and built the virtual environment with `py -3.11 -m venv .venv` instead |
| `ollama serve` failed with a port-already-bound error | Ollama was already running as a background service | Skip manual start; confirm with `ollama list` instead |
| `python score.py <path>` couldn't find the file | Folder name had a space, and the path wasn't quoted | Wrap the full path in double quotes |

Once the virtual environment was rebuilt on 3.11, `pip install -r requirements.txt` completed cleanly with no further compilation issues.

## Running it

```
python score.py "path/to/resume.pdf"
```

With a local 4B model on CPU, each resume took roughly 15–20 minutes end to end (one LLM call per resume section, plus the final scoring pass). Switching to a hosted provider like Gemini would trade that wait time for needing an API key and sending data off-machine.

## Sample output (illustrative, redacted)

```
================================================================================
📊 RESUME EVALUATION RESULTS
================================================================================
🎯 OVERALL SCORE: 71.0/100

🌐 Open Source:           10.0/35
🚀 Self Projects:         28.0/30
🏢 Production Experience: 20.0/25
💻 Technical Skills:       8.0/10
⭐ BONUS POINTS: 5.0
================================================================================
```

## Takeaways

- The scoring rubric weights **open-source contribution to other people's projects** heavily (35 of 100 points) — separately from self-directed projects (30 points). A candidate with several solid solo repos but no external contributions will score low in that bucket specifically, even with strong technical depth elsewhere.
- The tool is genuinely useful as a structured, evidence-backed first pass, but like any LLM-driven evaluator, it's only as good as what's parseable from the PDF and discoverable on GitHub — it won't catch context that isn't written down (private repos, non-GitHub contributions, etc.).
- Local models work fine for this but are slow; this is a good candidate for a cloud backend if you're running it on more than the occasional resume.

## Setup checklist (TL;DR)

- [ ] Install Git and Python 3.11 (not the latest version — check for dependency compatibility first)
- [ ] `git clone https://github.com/interviewstreet/hiring-agent`
- [ ] `py -3.11 -m venv .venv` → activate → `pip install -r requirements.txt`
- [ ] `cp .env.example .env` → set `LLM_PROVIDER` and `DEFAULT_MODEL` (and `GEMINI_API_KEY` if using Gemini)
- [ ] If using Ollama: install it, `ollama pull <model>`, confirm it's running with `ollama list`
- [ ] `python score.py "path/to/resume.pdf"`
