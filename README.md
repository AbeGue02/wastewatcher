# WasteWatchers

WasteWatchers helps farm logistics managers detect cold-chain failures before a
truck reaches the dock, estimate remaining crop shelf life, and approve salvage
rerouting decisions.

## Current Feature

The active Spec Kit feature is the salvage rerouting dashboard:

- Plan: `specs/001-salvage-rerouting-dashboard/plan.md`
- Quickstart: `specs/001-salvage-rerouting-dashboard/quickstart.md`
- Tasks: `specs/001-salvage-rerouting-dashboard/tasks.md`

## Local Validation

```powershell
python -m pip install -e .[dev]
python -m pytest backend/tests frontend/tests
```

Run the API:

```powershell
uvicorn backend.src.main:app --reload
```

Run the dashboard:

```powershell
streamlit run frontend/app.py
```

