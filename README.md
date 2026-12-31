# OpenTask

**An open-source productivity platform in active development.**

OpenTask is an ambitious, local-first productivity project intended to bring tasks, projects, planning, notes, and progress tracking into one focused workspace.

> **Status: Early development.** This project is not finished. Features listed in the roadmap are planned, not necessarily implemented.

## Current state

- [x] Flask application skeleton
- [x] Initial dark landing page
- [ ] Task creation and completion
- [ ] Persistent storage with SQLite
- [ ] Projects and categories
- [ ] Calendar and planning views
- [ ] Notes and progress summaries

## Run locally

Requires Python 3.10 or newer.

1. Clone or download this repository.
2. Create and activate a virtual environment:

   ```bash
   python -m venv .venv
   # Windows PowerShell:
   .\.venv\Scripts\Activate.ps1
   # macOS/Linux:
   source .venv/bin/activate
   ```

3. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

4. Start the development server:

   ```bash
   python app.py
   ```

5. Open http://127.0.0.1:5000 in your browser.

The Flask development server is for local development only. Do not deploy it publicly as-is.

## Project principles

- Build incrementally and document unfinished work honestly.
- Prefer a useful, accessible interface over unnecessary complexity.
- Keep the first version local-first; no customer accounts or payments.
- Add features in small, testable steps.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

This project is currently marked as MIT. See [LICENSE](LICENSE).
