mdi-platform/
├─ .venv/
├─ .gitignore
├─ README.md
├─ requirements.txt
├─ .env
├─ app.py                 # entry for Streamlit (or pages/ structure)
├─ database/
│  └─ mdi.db              # SQLite DB (created programmatically)
├─ src/
│  ├─ auth.py             # hashing, registration, login
│  ├─ db_manager.py       # DatabaseManager class (CRUD)
│  ├─ models.py           # OOP domain classes (User, SecurityIncident, Dataset, ITTicket)
│  ├─ ai_helper.py        # wrapper to call OpenAI / chat model
│  ├─ visualizations.py   # functions to build charts
│  └─ utils.py            # helpers
├─ pages/
│  ├─ Login.py
│  ├─ Dashboard.py
│  └─ Admin.py
├─ tests/
│  └─ test_auth.py
└─ report/
   └─ final_report.docx   # use template to fill
