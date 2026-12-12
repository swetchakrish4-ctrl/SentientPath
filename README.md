# SentientPath: AI Talent Matcher

SentientPath compares a candidate's resume with a job description, scores the fit, explains
the skill gaps and suggests courses to close them. Matching is semantic rather than keyword
based, so "Python Programming" counts toward "Python Developer". The language model runs
locally through Ollama.

## Features

* **Resume upload:** PDF, PowerPoint (`.pptx`) or email (`.eml`).
* **Structured extraction:** DeepSeek-R1 (1.5B) pulls the skills out of both the resume and the job description as JSON.
* **Semantic fit score:** `all-MiniLM-L6-v2` sentence embeddings with cosine similarity give an overall match percentage.
* **Skill-gap analysis:** each required skill is compared against the candidate's skills by meaning; anything without a close match is reported as a gap.
* **Learning roadmap:** every gap links to a course (Coursera / Udemy) or a YouTube search.
* **Works across domains:** tech, healthcare, legal and finance roles need no extra setup.

## How it works

1. `backend/parser.py` extracts text from the uploaded file.
2. `backend/ai_engine.py` asks DeepSeek-R1 for the skills in the resume and the job description.
3. `backend/analytics.py` embeds both, computes the fit score and finds the missing skills
   (the gap is the set of JD skills with no semantically similar resume skill).
4. `frontend/visualizer.py` shows the score, the gaps and the learning roadmap.

## Tech stack

Streamlit · Ollama (DeepSeek-R1 1.5B) · sentence-transformers · pypdf · python-pptx · pandas · NumPy

## Run it

```bash
# 1. Install Ollama (https://ollama.com) and pull the model
ollama pull deepseek-r1:1.5b

# 2. Install the Python dependencies
pip install -r requirements.txt

# 3. Start the app
streamlit run app.py
```

Then paste a job description in the sidebar, upload a resume and click **Run Intelligent Analysis**.

## Project layout

```
app.py               Streamlit entry point
backend/             parsing, LLM extraction, scoring
frontend/            sidebar and results / roadmap views
data/courses.csv     course catalogue
.streamlit/          theme configuration
```
