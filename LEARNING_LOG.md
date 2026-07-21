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

## Day 2 — Put the app in a Docker container
- A container is just a way to package the app so it runs the same on any computer, not just mine. Docker is the tool that builds and runs containers.
- Ran `docker build -t my-portfolio-app .` to build the container, then `docker run -p 5000:5000 my-portfolio-app` to run it.
- Got `Permission denied` trying to start the app inside the container — the Dockerfile runs the app as a safer, restricted user (not the all-powerful "root" user, which is good security practice), but that restricted user wasn't allowed to touch the folder holding the installed packages yet.
- First fix attempt didn't work — turns out the folder itself (`/root`) is locked so only root can even enter it, no matter who owns the files inside.
- Real fix: changed the Dockerfile so packages get installed into the restricted user's own folder instead of root's folder, so there's no locked door in the way.
- Separately hit `failed to connect to the docker API` — this just meant Docker Desktop wasn't open/running in the background. Fixed by opening Docker Desktop and waiting for the whale icon to stop loading.
- Rebuilt and ran again — worked. Confirmed same JSON response at localhost:5000, now running inside a container instead of directly on my laptop.

## Day 3 — Deployed to Kubernetes locally with Minikube
- Installed Minikube (local, free Kubernetes) and kubectl (command-line tool to control it).
- Hit "minikube not recognized" — a stale terminal not picking up the PATH update; fixed with a full laptop restart.
- Started a local cluster with `minikube start`, deployed the app with `kubectl apply -f k8s/deployment.yaml` — created a Deployment (2 running app copies), a Service, and a HorizontalPodAutoscaler.
- Viewed the app with `minikube service devops-portfolio-service` — Minikube opened a tunnel from the cluster to my laptop and the JSON response loaded in the browser.
- Tested Kubernetes' self-healing: ran `kubectl delete pod devops-portfolio-app-c76f4ff54-s54km` — the pod was deleted, and Kubernetes automatically created a brand new one (`devops-portfolio-app-c76f4ff54-knlq2`) within seconds, with no manual action, to keep the replica count at 2.