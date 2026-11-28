### Day 2 - Python Environment Setup

**Topic:** Environment and Project Setup

**Work Done:**

- Installed Python and set up the development environment (VS Code / terminal).
- Created a virtual environment using `python -m venv` and activated it.
- Organized the project structure with separate folders for source code, data and notebooks.
- Created a `.env` file to store API keys securely and loaded it using `python-dotenv`.
- Added `.env` to `.gitignore` so secrets are not pushed to GitHub.
- Installed required libraries using `pip` (openai, langchain, streamlit, python-dotenv).
- Generated and used a `requirements.txt` file with `pip freeze > requirements.txt`.
- Tested the setup by running a simple Python script that reads an environment variable.

**Concepts Covered:**

- **Virtual environment:** An isolated Python environment so each project has its own dependencies.
- **Environment variables:** A safe way to keep API keys and secrets out of the source code.
- **requirements.txt:** A file listing all dependencies so the project can be reproduced on any machine.
- **Project structure:** A clean folder layout makes the project easy to maintain and share.

**Learning:**

- Learned best practices for managing dependencies and secrets.
- Understood why API keys should never be hard-coded or pushed to GitHub.

---
