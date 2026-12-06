# Productivity Management System

A menu-driven Python capstone project for organizing tasks, reviewing productivity, and generating charts. It uses CSV files for persistent storage, Pandas for analysis, and Matplotlib for charts.

## Requirements

- Python 3.10 or newer
- VS Code with the Python extension
- Pandas and Matplotlib (installed in the steps below)

## Run in VS Code

1. Open the `productivity_management_system` folder in VS Code.
2. Open **Terminal → New Terminal**.
3. (Recommended) Create a virtual environment:

   ```powershell
   python -m venv .venv
   .venv\Scripts\Activate.ps1
   ```

   If PowerShell blocks activation, run `python -m pip install -r requirements.txt` and use the same Python interpreter selected in VS Code.

4. Install libraries:

   ```powershell
   python -m pip install -r requirements.txt
   ```

5. Run the app:

   ```powershell
   python main.py
   ```

Select menu option 7 to regenerate PNG charts in `outputs/`. Task changes are saved to `data/tasks.csv` automatically. The included SVG chart previews can be opened in VS Code or a browser.

## Features

- Add tasks with a title, description, category, priority, due date, and status.
- List, search, edit, and delete tasks.
- Store records in CSV so they remain available after closing the app.
- Calculate status counts, completion rate, category counts, priority counts, and overdue unfinished tasks.
- Generate a status chart, category chart, and cumulative completion trend chart.
- Validate required fields, dates, priority, status, menu choices, and CSV structure.

## Task rules and data design

- Each task has a unique short ID, title, description, category, priority, due date, status, creation timestamp, and completion timestamp.
- Priorities are `High`, `Medium`, or `Low`.
- Statuses are `Pending`, `In Progress`, or `Completed`.
- Categories include Academic, Personal, Project, Work, and Other; the user can also enter a custom category.
- Dates must use `YYYY-MM-DD`.
- Completion rate = completed tasks / all tasks × 100. In-progress tasks are counted separately from pending tasks.
- The trend chart uses completion timestamps; it shows a prompt when there are no completed tasks.

## Project layout

```text
productivity_management_system/
├── main.py
├── productivity_manager/       # validation, storage, analysis, and menu code
├── data/tasks.csv              # editable sample records and live task store
├── outputs/                    # SVG previews; app generates PNG charts
├── scripts/generate_sample_charts.py
├── screenshots/                # generated sample output preview; add live captures here
├── evidence/demo_transcript.txt
├── docs/design_plan.md
├── docs/project_report.md
├── tests/test_productivity_manager.py
└── requirements.txt
```

## Testing

Run the included checks from this directory:

```powershell
python -m unittest discover -s tests -v
```

The tests cover date and field validation, status transitions, CSV persistence, malformed records, and analytics totals. For your demonstration, open `evidence/demo_transcript.txt` and the charts under `outputs/`. The assignment accepts screenshots or output traces; this project includes an output trace. Add a screenshot captured during your own VS Code demo to `screenshots/` if your instructor specifically requests one.

## GitHub submission

The complete project folder is intended to be the GitHub repository root. Keep the README, source package, sample CSV, visual evidence, charts, report, tests, and `requirements.txt` together so the repository is self-contained. Do not upload `.venv/`.
