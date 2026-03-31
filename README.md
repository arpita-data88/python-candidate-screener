# Candidate Screening Pipeline 🐍
> A pure Python HR analytics tool that loads candidate data, checks eligibility, assigns grades, handles missing values, and outputs a formatted shortlist report.

---

## Overview

This project simulates a real-world HR data pipeline built entirely in pure Python — no libraries, no shortcuts. It demonstrates core Python programming concepts applied to a practical Data Analytics use case: screening job candidates based on score and experience data.

Built as part of a hands-on Python for Data Analytics learning journey, targeting a **Data Analyst** role.

---

## Features

- Loads structured candidate data as a list of dictionaries
- Handles missing/null values (`None`) safely without crashing
- Checks eligibility based on score threshold and experience
- Assigns letter grades (A / B / C / Fail) using conditional logic
- Outputs a clean, formatted shortlist report to the console
- Modular design — three functions that call each other (function composition)

---

## Tech Stack

| Tool | Purpose |
|------|---------|
| Python 3 | Core language |
| Google Colab | Development environment |
| No external libraries | Pure Python only |

---

## Concepts Demonstrated

- `str`, `int`, `float`, `bool`, `NoneType` — data types
- Lists and dictionaries — data structures
- `for` loops and `if / elif / else` — control flow
- Functions with parameters, return values, and defaults
- `None` safety handling — real-world data cleaning
- f-strings — clean formatted output
- Function composition — calling functions inside functions

---

## Project Structure

```
candidate-screener/
│
├── candidate_screener.ipynb    # Google Colab notebook (main file)
└── README.md                   # Project documentation
```

---

## How It Works

### The Data
Candidate records are stored as a list of dictionaries — the same structure you get when loading a CSV or calling a REST API:

```python
candidates = [
    {"name": "Arpita",  "score": 88, "skills": ["Python","SQL","Excel"],    "experience": 2},
    {"name": "Riya",    "score": 95, "skills": ["Power BI","SQL"],           "experience": 4},
    {"name": "Kiran",   "score": 62, "skills": ["Excel"],                    "experience": 0},
    {"name": "Dev",     "score": 74, "skills": ["Python","Tableau","SQL"],   "experience": 1},
    {"name": "Sneha",   "score": None,"skills": ["SQL","Excel"],             "experience": 2},
    {"name": "Arjun",   "score": 55, "skills": ["Python"],                   "experience": 3},
    {"name": "Meera",   "score": 91, "skills": ["Python","SQL","Power BI"],  "experience": 5},
]
```

### Function 1 — `is_eligible(candidate)`
Checks if a candidate meets the minimum bar: score ≥ 70 AND experience ≥ 1 year. Handles `None` scores safely.

```python
def is_eligible(candidate):
    score = candidate["score"]
    experience = candidate["experience"]
    if score is None:
        return False
    if score >= 70 and experience >= 1:
        return True
    return False
```

### Function 2 — `get_grade(score)`
Assigns a letter grade based on score bands.

```python
def get_grade(score):
    if score is None:   return "N/A"
    elif score >= 90:   return "A"
    elif score >= 80:   return "B"
    elif score >= 70:   return "C"
    else:               return "Fail"
```

### Function 3 — `screen_candidates(candidates)`
The main pipeline — loops through all candidates, calls `is_eligible()` and `get_grade()` for each, and builds the final shortlist.

```python
def screen_candidates(candidates):
    shortlist = []
    for candidate in candidates:
        if is_eligible(candidate):
            grade = get_grade(candidate["score"])
            result = {
                "name":       candidate["name"],
                "score":      candidate["score"],
                "grade":      grade,
                "skills":     candidate["skills"],
                "experience": candidate["experience"]
            }
            shortlist.append(result)
    return shortlist
```

---

## Sample Output

```
==================================================
   MICROSOFT HR — CANDIDATE SHORTLIST REPORT
==================================================
Name:       Arpita
Score:      88  |  Grade: B
Skills:     3 skill(s) — ['Python', 'SQL', 'Excel']
Experience: 2 year(s)
--------------------------------------------------
Name:       Riya
Score:      95  |  Grade: A
Skills:     2 skill(s) — ['Power BI', 'SQL']
Experience: 4 year(s)
--------------------------------------------------
Name:       Dev
Score:      74  |  Grade: C
Skills:     3 skill(s) — ['Python', 'Tableau', 'SQL']
Experience: 1 year(s)
--------------------------------------------------
Name:       Meera
Score:      91  |  Grade: A
Skills:     3 skill(s) — ['Python', 'SQL', 'Power BI']
Experience: 5 year(s)
--------------------------------------------------
```

---

## Key Learning — The Indentation Bug

During development, `return shortlist` was accidentally indented inside the `for` loop, causing the function to exit after checking only the first candidate. This is a classic Python gotcha — indentation IS logic, not just style. The fix was moving `return` to align with `for`, outside the loop.

This kind of silent bug — no error, just wrong output — is exactly what to watch for in production data pipelines.

---

## How to Run

1. Open [Google Colab](https://colab.new)
2. Upload `candidate_screener.ipynb` or copy the code cells
3. Run all cells in order (Runtime → Run All)
4. View the shortlist report in the final cell output

---

## What's Next

This project is part of an ongoing Python for Data Analytics series. Upcoming projects will incorporate:

- **NumPy** — numerical operations on arrays
- **Pandas** — DataFrame-based data analysis
- **Matplotlib / Seaborn** — data visualisation
- **APIs & File Handling** — real-world data ingestion

---

## Author

**Arpita**
Executive PG Program — Data Science & AI
Aspiring Data Analyst | Python • SQL • Data Analytics
📍 Bengaluru, India

[LinkedIn][(https://www.linkedin.com/in/arpita-smruti-subhalaxmi-a77b88s55/)]

---

*Built with curiosity, debugged with patience.* 🐍
