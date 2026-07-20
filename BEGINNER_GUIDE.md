# Beginner's Guide — Start Here

You already manage real Azure infrastructure at work, so you're not starting from
zero. This guide explains every new word before using it, and gives you exact
commands to type. Go in order. Don't skip ahead.

---

## Before anything: what are we actually building, in plain words?

Imagine you built a tiny website. To show it to someone, you normally need to:
1. Package it so it runs the same way on any computer (this is called a **container**).
2. Automatically test and check it every time you change the code (this is **CI** — Continuous Integration).
3. Automatically send the tested version somewhere live (this is **CD** — Continuous Delivery/Deployment).
4. Run it on a system that keeps it alive, restarts it if it crashes, and can run many copies (this is **Kubernetes** — think of it like an auto-pilot for your app, similar to how you already manage VM scaling, but automated and app-aware instead of VM-aware).
5. Use code to build the cloud infrastructure instead of clicking buttons in the Azure Portal (this is **Infrastructure as Code / Terraform** — you already do something similar with ARM Templates).

That's it. Five ideas. We'll do them one at a time.

---

## Step 0: Install your tools (one-time setup, ~30 min)

Install these, in this order. All free.

1. **VS Code** — the text editor you'll write everything in.
   https://code.visualstudio.com/
2. **Git** — lets you save versions of your code and upload to GitHub.
   https://git-scm.com/downloads
3. **A GitHub account** (free) — https://github.com/signup — this is where your
   portfolio "lives" so anyone (recruiters) can see it.
4. **Docker Desktop** — lets you build and run containers on your laptop.
   https://www.docker.com/products/docker-desktop/
5. **Python** — the app I built for you is written in Python.
   https://www.python.org/downloads/ (tick "Add to PATH" during install on Windows)

After installing, open a terminal (on Windows: search "PowerShell" — you already
know this one) and check each tool installed correctly:
```
git --version
docker --version
python --version
```
Each should print a version number. If one doesn't, reinstall it before continuing.

---

## Step 1: Run the app on your own laptop (no Docker, no cloud — just see it work)

This is the simplest possible version — just Python running your app directly.

1. Unzip the `devops-portfolio.zip` I gave you earlier onto your Desktop.
2. Open a terminal, navigate into the folder:
   ```
   cd Desktop/devops-portfolio/app
   ```
3. Install the one dependency (Flask — a small Python web framework):
   ```
   pip install -r requirements.txt
   ```
4. Run the app:
   ```
   python main.py
   ```
5. Open your browser and go to `http://localhost:5000` — you should see a small
   JSON message. **This is your app working.** Nothing fancy yet — that's fine.

Stop it with `Ctrl+C` in the terminal when you're done looking.

---

## Step 2: What is a "container" and why bother?

Right now, the app only works because *your* laptop has Python installed
correctly. A container solves this: it's a small, self-contained package with
the app AND everything it needs to run, so it works identically on your laptop,
a colleague's laptop, or a cloud server — no "well it worked on my machine."

**Docker** is the tool that builds and runs containers. The `Dockerfile` in your
project is just a recipe — step-by-step instructions for building that package.

Try it:
1. Make sure Docker Desktop is open and running (you'll see a whale icon in your taskbar).
2. In your terminal, go back to the main project folder:
   ```
   cd Desktop/devops-portfolio
   ```
3. Build the container (this reads the Dockerfile and builds your package):
   ```
   docker build -t my-portfolio-app .
   ```
4. Run it:
   ```
   docker run -p 5000:5000 my-portfolio-app
   ```
5. Go to `http://localhost:5000` again — same result, but now it's running
   *inside a container*, completely isolated from your laptop's Python setup.

That's the whole idea of containers. You just did real, hands-on container work.

---

## Step 3: Put your code on GitHub (this is your actual portfolio)

Your GitHub profile IS your portfolio — recruiters look at your repos directly.

1. On github.com, click "New repository", name it `devops-portfolio`, keep it Public, don't add a README (you already have one).
2. Back in your terminal, in the project folder:
   ```
   git init
   git add .
   git commit -m "Initial commit: containerized app with CI/CD and AKS setup"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/devops-portfolio.git
   git push -u origin main
   ```
3. Refresh your GitHub repo page — your code is now live and public.

---

## Step 4: Watch CI/CD happen automatically

CI/CD just means: every time you push code, a robot automatically checks it and
prepares it for deployment — no manual steps.

1. Go to your repo on GitHub → click the **"Actions"** tab.
2. You'll see a pipeline run automatically (triggered by your push in Step 3) —
   it lints (checks code style), tests, builds the container, and scans it for
   security issues.
3. Click into the run and watch each step. This is a real CI/CD pipeline
   running — the same concept used at every company, just simplified.

Try changing something small in `app/main.py`, then:
```
git add .
git commit -m "small change"
git push
```
Watch the Actions tab run again automatically. That's the "automatic" part of CI/CD.

---

## Step 5: Kubernetes — but practice for free first (no AKS yet)

Kubernetes runs and manages many containers at once — restarting crashed ones,
scaling up under load, etc. Practicing this on Azure (AKS) costs money per hour,
so first practice completely free on your own laptop using **Minikube**
(a mini Kubernetes that runs locally).

1. Install Minikube: https://minikube.sigs.k8s.io/docs/start/
2. Install `kubectl` (the command-line tool to control Kubernetes) — Minikube's
   install page includes this.
3. Start it:
   ```
   minikube start
   ```
4. Deploy your app to it:
   ```
   kubectl apply -f k8s/deployment.yaml
   ```
5. See it running:
   ```
   kubectl get pods
   ```
   You'll see 2 copies ("pods") of your app running — that's Kubernetes managing
   multiple copies for you, automatically.
6. View it in the browser:
   ```
   minikube service devops-portfolio-service
   ```

This step alone — comfortably using `kubectl get pods`, `kubectl logs`,
`kubectl describe pod` — is what most "Kubernetes experience" job requirements
actually mean. You can do all of it for $0.

---

## Step 6: AKS — the real Azure Kubernetes cluster (short, paid-credit burst)

Only do this once Step 5 feels comfortable. This uses your Azure free $200
credit — keep the session short and delete the cluster right after.

Full commands are in `README.md` under "Deploy to real AKS." In plain terms:
`terraform apply` builds a real cluster in Azure (takes ~5-10 min), you deploy
your app to it the same way as Step 5, take screenshots as proof, then
`terraform destroy` deletes it so you don't get charged ongoing.

---

## Step 7: Record a short video (optional but strong)

Once you've done Steps 1-6 at least once, record yourself doing it again with
free screen-recording software (OBS Studio). 3-5 minutes: build → push → CI/CD
running → AKS pods running → app responding → destroy. Link it in your README.

---

## If you get stuck

Copy the exact error message and ask — "I ran `docker build` and got this
error: [paste it]" gets you unstuck fastest. Don't worry about understanding
everything before you start; you'll understand it by doing it, one command
at a time.
