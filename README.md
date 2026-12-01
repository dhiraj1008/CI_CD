# CI/CD Pipeline with GitHub Actions

A beginner-friendly project that builds a **CI pipeline using GitHub Actions**. Every time code is pushed to the `main` branch, GitHub automatically checks out the code, sets up Node.js, installs dependencies, and runs the tests.

---

## Table of Contents

1. [Introduction](#introduction)
2. [Project Overview](#project-overview)
3. [CI/CD Workflow](#cicd-workflow)
4. [Prerequisites](#prerequisites)
5. [Project Folder Structure](#project-folder-structure)
6. [Step 1: Prepare the Application](#step-1-prepare-the-application)
7. [Step 2: Create the GitHub Repository and Clone It](#step-2-create-the-github-repository-and-clone-it)
8. [Step 3: Create the GitHub Actions Workflow](#step-3-create-the-github-actions-workflow)
9. [Step 4: Explain the YAML File Line by Line](#step-4-explain-the-yaml-file-line-by-line)
10. [Step 5: Commit and Push to Trigger the Pipeline](#step-5-commit-and-push-to-trigger-the-pipeline)
11. [Step 6: Monitor GitHub Actions](#step-6-monitor-github-actions)
12. [Step 7: Re-run the Pipeline with Another Push](#step-7-re-run-the-pipeline-with-another-push)
13. [Complete CI/CD Flow](#complete-cicd-flow)
14. [Complete GitHub Actions YAML](#complete-github-actions-yaml)
15. [Important Commands](#important-commands)
16. [Common Errors and Troubleshooting](#common-errors-and-troubleshooting)
17. [Next Steps](#next-steps)
18. [Conclusion](#conclusion)

---

## Introduction

### What is CI/CD?

CI/CD means automating the steps that take your code from the moment you push it all the way to production. A **pipeline** is a set of automated steps. Instead of manually running `npm install`, `npm test`, `docker build`, and `kubectl apply` every single time, the pipeline does it for you.

### Continuous Integration (CI)

Every time code is pushed, it is automatically built and tested. In this project, the pipeline checks out the code, installs dependencies, and runs the tests. This keeps `main` always tested.

### Continuous Delivery

Code that passes the automated checks is kept ready to release (for example, deployed to staging). A person can approve the final release.

### Continuous Deployment

Code that passes the automated checks is released to production automatically, with no manual approval.

### Why GitHub Actions?

Popular pipeline tools include **Jenkins** (highly customizable but self-hosted and heavy), **GitLab CI/CD** (built into GitLab), **CircleCI**, **TravisCI**, and **Azure DevOps** (for the Microsoft ecosystem). **GitHub Actions** is a popular choice because:

- It is built into GitHub, so there is **no extra setup or third-party login**.
- It is **event driven**: it triggers on pushes, pull requests, or cron jobs.
- It has a **massive library of pre-built actions** (testing, Docker deployments, and more).
- Its **YAML configs are version controlled** inside your repo, so they are easy to audit and reuse.

### Wireframes: CI/CD at a Glance

#### Wireframe 1: Without a pipeline vs. with a pipeline

```text
WITHOUT A PIPELINE (manual, every single time)
┌──────────┐   ┌──────────────┐   ┌─────────────┐   ┌──────────────┐   ┌──────────────┐
│ Push code│ → │ npm install  │ → │  npm test   │ → │ docker build │ → │ kubectl apply│
│  (you)   │   │    (you)     │   │    (you)    │   │    (you)     │   │    (you)     │
└──────────┘   └──────────────┘   └─────────────┘   └──────────────┘   └──────────────┘

WITH A PIPELINE (automatic)
┌──────────┐   ┌─────────────────────────────────────────────────────────────┐
│ Push code│ → │ PIPELINE: install → test → build → deploy  (done for you)   │
│  (you)   │   │ (steps run automatically, in order)                         │
└──────────┘   └─────────────────────────────────────────────────────────────┘
```

#### Wireframe 2: What is a CI/CD pipeline?

```text
 YOUR CODE                    CI/CD PIPELINE                         RESULT
┌─────────┐   ┌─────────────────────────────────────────────┐   ┌────────────┐
│  git    │   │  ┌───────┐   ┌───────┐   ┌───────┐   ┌─────┐ │   │ Tested,    │
│  push   │ → │  │ Build │ → │ Test  │ → │Package│ → │Ship │ │ → │ working app│
│         │   │  └───────┘   └───────┘   └───────┘   └─────┘ │   │            │
└─────────┘   │   ◄────── CI ──────►   ◄───── CD ─────►      │   └────────────┘
              └─────────────────────────────────────────────┘
```

#### Wireframe 3: What is CI (Continuous Integration) for?

CI automatically checks every push so problems are found early and `main` always stays tested.

```text
 Developer pushes code to main
            │
            ▼
 ┌────────────────────────────────────────────┐
 │  CI  (implemented in this project)         │
 │                                            │
 │  1. Checkout code        (actions/checkout)│
 │  2. Set up Node.js       (setup-node, v16) │
 │  3. Install dependencies (npm install)     │
 │  4. Run tests            (npm test)        │
 └──────────────────┬─────────────────────────┘
                    │
          ┌─────────┴─────────┐
          ▼                   ▼
   ┌─────────────┐     ┌─────────────┐
   │ Tests PASS  │     │ Tests FAIL  │
   │ code is good│     │ fix the code│
   └─────────────┘     └─────────────┘

 Purpose of CI: catch broken code early, on every push.
```

#### Wireframe 4: What is CD (Continuous Delivery / Deployment) for?

```text
 Code passed CI
       │
       ▼
 ┌───────────────────────────────────────────────────────────────┐
 │  CD  (next step for this project)                             │
 │                                                               │
 │  Package the app (e.g. Docker image)                          │
 │            │                                                  │
 │   ┌────────┴──────────────────────────┐                       │
 │   ▼                                   ▼                       │
 │ Continuous DELIVERY              Continuous DEPLOYMENT        │
 │ Release-ready, a person          Released to production       │
 │ approves the final release       automatically                │
 └───────────────────────────────────────────────────────────────┘

 Purpose of CD: get tested code to staging/production without manual steps.
```

#### Wireframe 5: CI and CD together

```text
 Developer ─► git push ─► GitHub Repo ─► GitHub Actions
                                              │
        ┌─────────────────────────────────────┘
        ▼
 ┌───────────────┐  ┌────────────────┐  ┌──────────────┐  ┌────────────────┐
 │  CHECKOUT     │→ │ SET UP NODE.JS │→ │ npm install  │→ │   npm test     │
 │               │  │                │  │              │  │                │
 └───────────────┘  └────────────────┘  └──────────────┘  └───────┬────────┘
 ◄──────────────── IMPLEMENTED IN THIS PROJECT (CI) ──────────────┘
                                                                   │
                                                                   ▼
                                                    ┌───────────────────────────┐
                                                    │ Docker image → Deploy     │
                                                    │ (next step: CD)           │
                                                    └───────────────────────────┘
```

#### Wireframe 6: Mermaid version

```mermaid
flowchart LR
    subgraph CI["CI: implemented in this project"]
        A[Checkout code] --> B[Set up Node.js]
        B --> C[npm install]
        C --> D[npm test]
    end
    subgraph CD["CD: next step"]
        E[Docker image] --> F[Deploy]
    end
    P[git push to main] --> A
    D --> E
```

---

## Project Overview

The application is a tiny **Node.js** project created to demonstrate a pipeline:

- `index.js` prints a couple of messages.
- `test.js` simulates a test run: it prints a start message, waits 3 seconds, and prints a completion message.
- `package.json` has scripts to run both files.

**What is automated:** every push to the `main` branch triggers a workflow named **CI pipeline** that checks out the code, sets up Node.js, installs dependencies, and runs the tests.

---

## CI/CD Workflow

```mermaid
flowchart TD
    A[Developer] --> B[git push to main]
    B --> C[GitHub Repository]
    C --> D["GitHub Actions: workflow 'CI pipeline'"]
    D --> E["Job: build (ubuntu-latest)"]
    E --> F[Checkout code]
    F --> G[Set up Node.js]
    G --> H[Install dependencies: npm install]
    H --> I[Run tests: npm test]
    I --> J[Results shown in the Actions tab]
```

Pushes to any branch other than `main` do **not** start the pipeline.

---

## Prerequisites

- **Node.js and npm**
- **Git**
- A **GitHub account** and repository
- A code editor or IDE (for example, WebStorm or VS Code)

---

## Project Folder Structure

```text
DevOps-pipelines/
├── .github/
│   └── workflows/
│       └── pipeline.yml
├── index.js
├── test.js
├── package.json
└── README.md
```

---

## Step 1: Prepare the Application

Initialize a Node project in the empty repository:

```bash
npm init -y
```

This creates a new `package.json`.

### `index.js`

The starting point of the application:

```js
console.log("Hello DevOps");
console.log("I'm learning CI/CD using GitHub Actions");
```

### `test.js`

Prints a start message, waits 3 seconds (3000 milliseconds), and prints a completion message:

```js
console.log("Starting tests");

setTimeout(() => {
  console.log("Waiting 3 seconds");
  console.log("Tests complete");
}, 3000);
```

### `package.json` scripts

Replace the default `test` script with a **run** script (runs `index.js`) and a **test** script (runs `test.js`):

```json
"scripts": {
  "run": "node index.js",
  "test": "node test.js"
}
```

---

## Step 2: Create the GitHub Repository and Clone It

1. On GitHub, create a new repository named **DevOps pipelines**.
2. Copy the repository URL.
3. Clone it locally:

```bash
git clone <your-repository-url>
```

You now have an empty repository to work in. Add the files from Step 1 to it.

---

## Step 3: Create the GitHub Actions Workflow

In the **root** of the project, create this folder structure:

```text
.github/workflows/
```

Inside `workflows`, create the pipeline file `pipeline.yml`:

```yaml
name: CI pipeline

on:
  push:
    branches: [main]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      - name: Set up Node.js
        uses: actions/setup-node@v3
        with:
          node-version: 16

      - name: Install dependencies
        run: npm install

      - name: Run tests
        run: npm test
```

> **YAML rules:** YAML is whitespace sensitive. Use **spaces only (no tabs)** and **two spaces** per indentation level.

---

## Step 4: Explain the YAML File Line by Line

Blank lines are ignored by YAML, so only non-blank lines are numbered.

### Line 1

```yaml
name: CI pipeline
```

**Explanation:**
- **What:** `name` gives the workflow a human-readable title. This is a key-value pair (`key: value`).
- **Why:** GitHub shows this name in the **Actions** tab, which helps you tell pipelines apart as you add more.
- **If removed/changed:** The workflow still runs; GitHub shows the file path instead. Changing the text only changes the displayed label.
- **Indentation:** Level 0 (no spaces) because it is a top-level key.

### Line 2

```yaml
on:
```

**Explanation:**
- **What:** Defines the **trigger**: which GitHub event starts the workflow.
- **Why:** Without a trigger, the workflow never runs automatically.
- **If removed:** The workflow is invalid or never starts.
- **Indentation:** Level 0. Its children are indented two spaces.

### Line 3

```yaml
  push:
```

**Explanation:**
- **What:** The workflow starts when someone **pushes** code to the repository.
- **Why:** The goal is that when you push, your pipeline runs.
- **If changed:** Replacing it with another event (such as a pull request or a schedule) changes when the pipeline starts.
- **Indentation:** Two spaces, a child of `on`.

### Line 4

```yaml
    branches: [main]
```

**Explanation:**
- **What:** Restricts the push trigger to the `main` branch. `[main]` is a YAML **list** (array) with one item.
- **Why:** Pushing to a feature branch does nothing; only changes on `main` (the production-ready branch) run the pipeline. This prevents unnecessary builds and keeps `main` tested.
- **If removed:** Pushes to every branch would trigger the workflow.
- **Indentation:** Four spaces, a child of `push`.

### Line 5

```yaml
jobs:
```

**Explanation:**
- **What:** Starts the section that defines **jobs**. A job is a group of steps that run together, each job on its own virtual machine.
- **Why:** A workflow needs at least one job to do any work.
- **If removed:** Nothing would run.
- **Indentation:** Level 0.

### Line 6

```yaml
  build:
```

**Explanation:**
- **What:** The **job name**. Here the job is called `build`. Think of a job as a container in which multiple actions run in sequence.
- **Why:** It identifies the job in the Actions tab. If you had other jobs, they would refer to this name.
- **If changed:** Renaming only changes the displayed job name; the behavior is the same.
- **Indentation:** Two spaces, a child of `jobs`.

### Line 7

```yaml
    runs-on: ubuntu-latest
```

**Explanation:**
- **What:** Chooses the virtual machine type: the latest fresh Ubuntu machine.
- **Why:** A job needs a machine to run on. Ubuntu is fast, lightweight, and widely supported.
- **If removed:** The job is invalid because GitHub does not know where to run it.
- **Indentation:** Four spaces, a child of `build`.

### Line 8

```yaml
    steps:
```

**Explanation:**
- **What:** Starts the ordered list of steps inside the job.
- **Why:** Steps are the actual instructions, executed one after another.
- **If removed:** The job has nothing to do.
- **Indentation:** Four spaces, directly below `runs-on` at the same level.

### Line 9

```yaml
      - name: Checkout code
```

**Explanation:**
- **What:** The `-` starts a new list item (a step). `name` gives the step a readable label.
- **Why:** The label appears in the logs ("Checkout code") so you can see which step ran.
- **If removed:** The step still runs; GitHub shows an auto-generated label.
- **Indentation:** Six spaces for the `-`; the keys of this step line up two spaces further in.

### Line 10

```yaml
        uses: actions/checkout@v5
```

**Explanation:**
- **What:** `uses` runs a **pre-built action**. `actions/checkout` checks out your repository under the GitHub workspace; `@v5` is the version.
- **Why:** The virtual machine starts empty. Without checkout, later steps cannot access your code.
- **If removed:** `npm install` and `npm test` would fail because the project files are missing.
- **Indentation:** Eight spaces, a key of the step started on the previous line.

### Line 11

```yaml
      - name: Set up Node.js
```

**Explanation:**
- **What:** A new step with the label "Set up Node.js".
- **Why:** Labels make the log readable.
- **If removed:** The step still works with a default label.
- **Indentation:** Six spaces for the `-`, same level as the first step.

### Line 12

```yaml
        uses: actions/setup-node@v3
```

**Explanation:**
- **What:** Uses another pre-built action, `actions/setup-node` at version `v3`, to install Node.js on the machine.
- **Why:** The project is a Node app, so the runner needs Node.js.
- **If removed:** You would rely on whatever Node.js is already on the runner and could not choose the version.
- **Indentation:** Eight spaces.

### Line 13

```yaml
        with:
```

**Explanation:**
- **What:** `with` passes **parameters (inputs)** to the action named in `uses`.
- **Why:** It lets you configure the action, here the Node version.
- **If removed:** The action runs with defaults.
- **Indentation:** Eight spaces, at the same level as `uses`. Its children are indented two spaces more.

### Line 14

```yaml
          node-version: 16
```

**Explanation:**
- **What:** Tells `setup-node` which Node.js version to install. It is a **scalar** (a number).
- **Why:** Using a fixed version makes builds predictable.
- **If changed:** A different number installs a different Node.js version.
- **Indentation:** Ten spaces, a child of `with`.

### Line 15

```yaml
      - name: Install dependencies
```

**Explanation:**
- **What:** A new step labeled "Install dependencies".
- **Why:** Shows clearly in the logs what is happening.
- **If removed:** The step still runs, with an auto-generated label.
- **Indentation:** Six spaces for the `-`.

### Line 16

```yaml
        run: npm install
```

**Explanation:**
- **What:** `run` executes a **shell command** on the runner. Here it installs the project's dependencies.
- **Why:** This is the same command you would type manually; the pipeline now does it every time.
- **If removed:** Dependencies would not be installed (this simple project has none, but real ones would).
- **Indentation:** Eight spaces. Note that `run` is for shell commands, while `uses` is for pre-built actions.

### Line 17

```yaml
      - name: Run tests
```

**Explanation:**
- **What:** The final step, labeled "Run tests".
- **Why:** Makes the test results easy to find in the logs.
- **If removed:** The step still runs, with an auto-generated label.
- **Indentation:** Six spaces for the `-`.

### Line 18

```yaml
        run: npm test
```

**Explanation:**
- **What:** Runs the `test` script from `package.json`, which executes `node test.js`.
- **Why:** This is the actual CI check. Real projects usually use Jest or another testing framework, but here the test file is run directly.
- **If removed:** The pipeline would no longer test anything.
- **If it fails:** A failing test makes the job fail and shows a failed run in the Actions tab.
- **Indentation:** Eight spaces.

### YAML keywords used in this workflow

| Keyword | Meaning |
|---|---|
| `name` | Label for the workflow or a step |
| `on` | Trigger events (here, `push`) |
| `jobs` | Section containing jobs |
| `runs-on` | Virtual machine type |
| `steps` | Ordered list of tasks in a job |
| `uses` | Run a pre-built action (`actions/checkout@v5`, `actions/setup-node@v3`) |
| `with` | Pass parameters to an action |
| `run` | Run a shell command |

### YAML Structure Summary

```text
Workflow (name: CI pipeline)
└── Trigger (on)
    └── push
        └── branches: [main]
└── Jobs (jobs)
    └── Job (build, runs-on: ubuntu-latest)
        └── Steps
            ├── Checkout code        (uses: actions/checkout@v5)
            ├── Set up Node.js       (uses: actions/setup-node@v3, with: node-version: 16)
            ├── Install dependencies (run: npm install)
            └── Run tests            (run: npm test)
```

---

## Step 5: Commit and Push to Trigger the Pipeline

The pipeline starts when you **push to `main`**:

```bash
git add .
git commit -m "feature add ci pipeline"
git push
```

---

## Step 6: Monitor GitHub Actions

1. Open your repository on GitHub. You will see your latest changes.
2. Click the **Actions** tab. Your new pipeline (**CI pipeline**) appears there.
3. Expand a run to see the job details.
4. Open the **build** job to see each step: setting up the job, setting up Node.js, installing dependencies, and running tests.
5. Expand **Run tests** to see the output: starting, waiting 3 seconds, tests complete. The job then finishes.

---

## Step 7: Re-run the Pipeline with Another Push

The pipeline runs on **every** push to `main`. To see this:

1. On GitHub, go to the **Code** tab and add a new file named `README.md` with the text "testing the CI pipeline".
2. Commit the file (this pushes it to `main`).
3. Open the **Actions** tab. A new run starts automatically and re-runs the tests for the entire application.

---

## Complete CI/CD Flow

1. Developer writes code (`index.js`, `test.js`, `package.json`) and the workflow file in `.github/workflows/`.
2. `git add .` → `git commit -m "feature add ci pipeline"` → `git push` to `main`.
3. GitHub detects the push to `main` and starts the **CI pipeline** workflow.
4. Job **build** starts on an `ubuntu-latest` virtual machine.
5. Step: **Checkout code** (`actions/checkout@v5`).
6. Step: **Set up Node.js** (`actions/setup-node@v3`, Node 16).
7. Step: **Install dependencies** (`npm install`).
8. Step: **Run tests** (`npm test`).
9. Results appear in the **Actions** tab.

---

## Complete GitHub Actions YAML

```yaml
name: CI pipeline

on:
  push:
    branches: [main]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      - name: Set up Node.js
        uses: actions/setup-node@v3
        with:
          node-version: 16

      - name: Install dependencies
        run: npm install

      - name: Run tests
        run: npm test
```

---

## Important Commands

### Git Commands

```bash
git clone <your-repository-url>
git add .
git commit -m "feature add ci pipeline"
git push
```

### npm Commands

```bash
npm init -y     # creates package.json
npm install     # installs dependencies (also run by the pipeline)
npm test        # runs test.js (also run by the pipeline)
```

### GitHub Actions

There are no special commands. Everything is done by pushing the workflow file and viewing the **Actions** tab.

---

## Common Errors and Troubleshooting

### YAML indentation

- YAML accepts **spaces only, no tabs**. Use **two spaces** per level.
- `steps` must be at the same level as `runs-on`, both indented two spaces under the job name.
- If your editor shows yellow squiggly lines, check the indentation first.

### Pipeline does not start

- The trigger only fires for pushes to `main`. Pushes to other branches are ignored by design.
- Make sure your default branch is actually named `main`.
- Confirm the file is inside `.github/workflows/` (exact folder names) and ends in `.yml` or `.yaml`.
- Check that GitHub Actions is enabled for the repository.

### Workflow fails

- Open the failed run in the **Actions** tab, open the failing step, and read its log.
- If `npm install` or `npm test` fails, run the same command locally to reproduce the problem.
- Make sure `package.json` is committed and has the `test` script.

---

## Next Steps

This project covers **Continuous Integration**. From here you can:

- Add test coverage checks.
- Deploy to staging or production.
- Use ready-made actions from the GitHub Marketplace.
- Package the application in a Docker container and automate that in the pipeline.

---

## Conclusion

You created a simple Node.js project and a GitHub Actions workflow (**CI pipeline**) that runs automatically on every push to `main`. It checks out the code, sets up Node.js, installs dependencies, and runs the tests, with all results visible in the **Actions** tab. This is the foundation for adding Docker and deployment stages later.
