# Skill Gap Analyzer

You pick the skills you have, and it shows which IT (Information Technology) jobs you're closest to and what you're still missing. It was a group project for IT Elective 1 (Artificial Intelligence).

**Stack:** Python, scikit-learn, pandas, Streamlit

**Code:** [skill-gap-analyzer](https://github.com/marcjustinleeggranada/skill-gap-analyzer)

**Try it:** [live demo](https://skill-gap-analyzer-h6ipu3mkyj43gmp4lznoy3.streamlit.app/) (it sleeps when nobody's using it, so give it a moment)

## How it matches

There are 112 skills and 8 job roles. No model is trained. It uses TF-IDF (Term Frequency-Inverse Document Frequency), which gives rare skills more weight than common ones. Penetration testing says a lot about the job you want. Teamwork doesn't.

Then it compares your skills with each role and shows the top 3. You can also type skills in, and it understands things like `py`, `postgres` and small typos.

## Results

| | Correct | Accuracy |
|---|---|---|
| Right role in the top 3 | 32 of 32 | 100% |
| Right role ranked first | 31 of 32 | 96.9% |
| Random guess, top 3 | | 37.5% |

Don't read too much into the 100%. The 32 profiles were made up by us, 4 per role, and they're cleaner than real students would be. It shows the method works, not how it would do on real people.

The one miss was a software developer ranked as a quality assurance tester, 0.4846 against 0.4831. Those two roles share 20 skills.

## What went wrong

**Sources kept disappearing.** The skills for each role came from job postings and reference pages, and by the time we rechecked, 30 of the 54 pages had closed. Of the 240 role skills, 128 have two or more sources, 62 have one, and 50 have none. The app says so on screen.

**It recommended roles with a score of 0.** If you shared no skills with a role, it could still show up in your top 3. Those are hidden now, so you might see fewer than 3.

## Running it

```
pip install -r requirements.txt
streamlit run app.py
```

It needs Python 3.11 or newer.
