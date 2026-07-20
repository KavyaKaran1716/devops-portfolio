# Learning Log

## Day 1 — Ran the app locally
- Installed VS Code, Git, GitHub account, Docker Desktop, Python (Windows installers had several extra prompts — Python especially, due to its new install manager).
- Learned Desktop was OneDrive-redirected (C:\Users\Karan\OneDrive\Desktop), not the plain path — had to adjust folder navigation.
- Hit `ModuleNotFoundError: No module named 'flask'` even after `pip install` — caused by having two Python versions (3.13 and 3.14) where pip and python pointed to different ones.
- Fixed by running `python -m pip install -r requirements.txt` to force pip and python to use the same environment.
- Ran the app with `python main.py`, confirmed it working at http://localhost:5000 — saw a JSON response with a greeting, hostname, and timestamp.