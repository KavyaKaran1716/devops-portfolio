# Learning Log

## Day 1 — Ran the app locally
- Installed VS Code, Git, GitHub account, Docker Desktop, Python (Windows installers had several extra prompts — Python especially, due to its new install manager).
- Learned Desktop was OneDrive-redirected (C:\Users\Karan\OneDrive\Desktop), not the plain path — had to adjust folder navigation.
- Hit `ModuleNotFoundError: No module named 'flask'` even after `pip install` — caused by having two Python versions (3.13 and 3.14) where pip and python pointed to different ones.
- Fixed by running `python -m pip install -r requirements.txt` to force pip and python to use the same environment.
- Ran the app with `python main.py`, confirmed it working at http://localhost:5000 — saw a JSON response with a greeting, hostname, and timestamp.


## Day 2 — Fixed CI/CD pipeline
- Pushed code, GitHub Actions pipeline ran automatically but failed.
- Fix 1: Docker image tag failed because GitHub username had capital letters (Docker requires lowercase repo names) — added a step to lowercase it.
- Fix 2: Hit a YAML syntax error (missing space/indentation after a `-`) — fixed formatting.
- Fix 3: Pipeline was denied permission to publish the package — fixed by enabling "Read and write permissions" under repo Settings → Actions → General.
- Pipeline now runs green: lints, tests, builds the Docker image, scans it, and publishes it to GitHub Container Registry automatically on every push.