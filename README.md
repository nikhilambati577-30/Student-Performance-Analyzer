# CampusSolve: Student Performance Analyzer (Security & Study Edition)

Includes HMAC-SHA256 record integrity verification, path-traversal containment, CSV formula injection neutralization, sliding-window rate limiting, logged study hours, Study Efficiency Index, and a spaced-repetition mastery planner.

## Quick Start (Windows PowerShell)

```powershell
cd .\student_analyzer
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python -m unittest discover -s tests -v
streamlit run app.py
```
