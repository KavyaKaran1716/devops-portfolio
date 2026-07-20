# Learning Roadmap — Build Skills While Building the Portfolio

Work through this in order. Each stage maps to a file already scaffolded for you,
so you're learning by editing something real, not starting from a blank page.

## Stage 1 — Scripting (1 week)
- Goal: comfortable with Bash + basic Python for automation.
- Do: rewrite parts of `app/main.py`; write a `scripts/backup.sh` that tars a
  folder and prints a timestamp; write a `scripts/healthcheck.sh` that curls
  `/health` and exits non-zero on failure.
- Free resources: freeCodeCamp Bash scripting, "Automate the Boring Stuff with Python" (free online book).

## Stage 2 — Git & GitHub (2-3 days)
- Goal: branches, PRs, resolving conflicts — this is assumed baseline knowledge in interviews.
- Do: push this project to a real GitHub repo, open a PR for every change from here on,
  even solo — it's what an interviewer will look for in your commit history.

## Stage 3 — Containers / Docker (1 week)
- Goal: explain what's in the `Dockerfile` line by line, unprompted.
- Do:
  1. `docker build`, `docker run`, `docker ps`, `docker logs` on this project.
  2. Break it on purpose: remove the non-root user line, rebuild, explain why that matters.
  3. Learn `docker-compose` by adding a second service (e.g. Redis) to `docker-compose.yml`.
- Free: Docker's own "Get Started" docs; Docker Desktop is free for personal use.

## Stage 4 — CI/CD (1-2 weeks)
- Goal: understand every stage in `.github/workflows/ci-cd.yml`.
- Do:
  1. Push a change, watch the Actions tab run live.
  2. Intentionally break a test, watch CI fail, fix it.
  3. Add a step yourself (e.g. a code coverage report) — this is what "hands-on
     CI/CD experience" actually means in an interview: you've debugged a real pipeline.
- Free: GitHub Actions is free for public repos, no cost at all.

## Stage 5 — Kubernetes, locally first (2 weeks)
- Goal: comfortable with `kubectl`, pods, deployments, services — before touching AKS.
- Do: install Minikube or Kind (both free, run on your laptop), apply `k8s/deployment.yaml`,
  then deliberately: scale replicas, kill a pod and watch it self-heal, check logs,
  exec into a container. This is the single highest-leverage stage for interviews.
- Free: Kubernetes.io tutorials, killer.sh free K8s practice sessions.

## Stage 6 — AKS specifically (2-3 days, short bursts)
- Goal: say "I've provisioned and deployed to a real AKS cluster" truthfully.
- Do: follow README.md section 3 — `terraform apply`, deploy, screenshot
  `kubectl get nodes` / `kubectl get pods` / the LoadBalancer external IP,
  then `terraform destroy` immediately after. Repeat 2-3 times until it's fast and familiar.
- Cost control: use the $200 Azure free credit, smallest VM size (`Standard_B2s`),
  AKS Free tier for the control plane, and always destroy right after — each session
  should cost well under $1 if you tear down promptly.

## Stage 7 — IaC / Terraform (1 week)
- Goal: explain `terraform/main.tf` and modify it confidently.
- Do: add a variable for VM size instead of hardcoding it, add an `outputs.tf`,
  run `terraform plan` and read the diff before every apply.

## Presenting it on your portfolio/resume
- Push the repo to GitHub with a clean README (already drafted for you).
- Record a 3-5 min screen capture: `docker build` → CI running → `kubectl get pods`
  on AKS → app responding via curl/browser → `terraform destroy`. Free tools: OBS Studio.
- On your resume/LinkedIn, describe it as: "Designed and deployed a containerized
  app with an automated CI/CD pipeline (GitHub Actions) to Azure Kubernetes Service,
  provisioned via Terraform, with autoscaling and health checks."
- Link the GitHub repo directly — that IS the portfolio; you don't need a separate website.
