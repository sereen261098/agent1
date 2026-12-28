# Exercise 02 — First Card in Code

## Template vs. Static Prompt
Unlike the fixed `USER_PROMPT` in `article.py` from the previous project, `USER_PROMPT_TEMPLATE` uses a `{candidate_profile}` placeholder that Python swaps with each candidate's data at runtime. That makes it possible to reuse the exact same prompt structure across dozens of profiles without rewriting the request every time.

## Output
Running `python3 profile.py` generates `index.html` with a structured summary card for the first candidate in `candidates.txt` (name/role, up to 3 skill bullets, and a one-sentence verdict)[cite: 9, 24].