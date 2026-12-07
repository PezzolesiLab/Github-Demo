## Contents

- [1. Introduction to Git and GitHub](#1-introduction-to-git-and-github)
- [2. Initial setup](#2-initial-setup)
- [3. Creating an empty repository](#3-creating-an-empty-repository)
- [4. Cloning a repository](#4-cloning-a-repository)
- [5. Best practices for research](#5-best-practices-for-research)

## 1. Introduction to Git and GitHub

### Why use GitHub?

- Track what changed, when, and why.
- Recover previous versions of scripts.
- Avoid multiple copies of the same file.
- Collaborate with other researchers.
- Document and reproduce analyses.
- Share code and pipelines with the lab.

| Without Git | With Git |
|---|---|
| `analysis.R` | `analysis.R` |
| `analysis_v1.R` | Initial commit |
| `analysis_v2.R` | Add quality control filters |
| `analysis_final.R` | Update covariates |
| `analysis_final_v2.R` | Fix regression model |
| `analysis_actual_final.R` | Update plots |
| `analysis_actual_final_FIXED.R` | Correct figure labels |

### Git vs. GitHub

**Git**

- Software that tracks changes to files.
- Records version history on CHPC.
- Works without an internet connection.

**GitHub**

- Online platform that hosts Git repositories.
- Makes code and version history accessible to collaborators.
- Provides tools for sharing and reviewing changes.

### How the process works

```mermaid
flowchart LR
    A[Edit files] --> B[Stage]
    B --> C[Commit]
    C --> D[Push to GitHub]
```

## 2. Initial setup

### Configure your Git identity

If you have not already configured Git on CHPC, run:

```bash
git config --global user.name "Your Name"
git config --global user.email "your-email@example.com"
```

Check the configuration:

```bash
git config --global --get user.name
git config --global --get user.email
```

Use an email associated with your GitHub account, or your GitHub-provided no-reply address. These settings identify your commits; they do not authenticate you to GitHub.

### Sign into GitHub in VS Code

1. Click the **Accounts** icon in VS Code.
2. Sign into GitHub using your individual GitHub account when prompted. If the sign-in option is not shown, initiate a GitHub operation and follow the authentication prompt.
3. Complete browser authorization and return to VS Code.

## 3. Creating an empty repository

Create a disposable example folder in your CHPC home directory. Replace `firstname-lastname` with your own name so everyone has a separate folder and GitHub repository.

```bash
mkdir -p ~/github-demo-firstname-lastname
cd ~/github-demo-firstname-lastname
```

Open this folder in the remote VS Code window using **File → Open Folder**.

Create two files in the Explorer sidebar:

```text
github-demo-firstname-lastname/
├── README.md
└── .gitignore
```

Example `README.md`:

```markdown
# GitHub Workshop

A demonstration of version control using VS Code.
```

### What should be in a README?

- **Project overview:** What is the project and what question does it address?
- **Repository structure:** Where are the scripts and what does each one do?
- **Data provenance:** Who created or generated the data? When was it created? Where did it originate, and how was it processed?
- **Data location:** What inputs are needed and where can authorized lab members find them?
- **Requirements:** Software, packages, versions and CHPC modules needed to run the analysis.
- **Workflow:** Which scripts should be run, in what order, and with what commands or parameters?
- **Outputs:** What files are produced and where are they saved?

Write the README so another lab member can understand and rerun the analysis without having to ask you for every step.

### Create .gitignore

Create this file before staging anything. Use the provided `.gitignore` template.

To ignore additional files, open `.gitignore` and add one filename or pattern per line:

```gitignore
sample_ids.txt
config/private.csv
results/
*.vcf.gz
```

- `sample_ids.txt` ignores files with that name.
- `config/private.csv` ignores that specific file relative to the repository root.
- `results/` ignores a directory named `results` and its contents.
- `*.vcf.gz` ignores all files ending in `.vcf.gz`.

Save `.gitignore` before staging files.

### Initialize the repository on CHPC

1. Open **Source Control** (the branching icon, or `Ctrl+Shift+G`).
2. Click **Initialize Repository**.
3. Review the listed files and click the **+** next to each intended file to stage it.
4. Enter `Initial commit` in the message box and click **Commit**.

### Create an empty repository under the lab organization

1. Open [PezzolesiLab](https://github.com/PezzolesiLab) in your browser.
2. Open the **Repositories** tab and click **New**.
3. Enter the same name as your CHPC folder.
4. Leave the README, `.gitignore` and license initialization options unchecked.
5. Click **Create repository**.
6. Copy the **HTTPS** URL from the Quick Setup page.

```text
https://github.com/PezzolesiLab/github-demo-firstname-lastname.git
```

### Connect VS Code to the lab repository

1. Open the Command Palette (`Cmd+Shift+P` on Mac; `Ctrl+Shift+P` on Windows/Linux).
2. Select **Git: Add Remote**.
3. Supply the copied HTTPS URL and name the remote `origin` when prompted.
4. In Source Control, click **Publish Branch**. Select `origin` if prompted.
5. Refresh the lab repository in your browser to confirm that the files and commit are present.

### Making changes and pushing to GitHub

1. Edit and save `README.md`.
2. Open **Source Control** and click the changed file to review the differences.
3. Click the **+** beside the file to stage it.
4. Enter a commit message.
5. Open the dropdown beside **Commit** and select **Commit & Push** (or commit, then select **Push**).
6. Refresh GitHub to see the updated README.

## 4. Cloning a repository

### Clone the demo repository

1. Open [PezzolesiLab/Github-Demo](https://github.com/PezzolesiLab/Github-Demo).
2. Click **Code** and copy the HTTPS URL.
3. In VS Code, open the Command Palette and select **Git: Clone**.
4. Paste the repository URL.
5. Select your CHPC home directory as the destination.
6. Open the cloned folder when prompted.

### Pull changes

1. Open **Source Control → ... → Pull** to check for any initial updates.
2. Open `README.md` and review its contents.
3. Wait for the presenter to update the README on GitHub.
4. Select **Source Control → ... → Pull** again.
5. Open `README.md` to see the new changes.

Pull before starting work on a shared repository so you have the latest version. For this demonstration, leave the cloned files unchanged.

## 5. Best practices for research

### Keep scripts together

- Store project scripts in one dedicated directory rather than interspersing them with data and results.
- Organize scripts by analysis step or purpose.
- Keep input data, intermediate files and results separate from code.
- Keep restricted data in approved CHPC storage, not GitHub.
- Use `.gitignore` to exclude data and outputs, and review staged files before committing.

Example project structure:

```text
research-project/
├── README.md
├── .gitignore
├── scripts/
│   ├── 01_qc.sh
│   ├── 02_analysis.R
│   └── 03_plots.R
├── data/       # Not tracked by Git
├── logs/       # Not tracked by Git
└── results/    # Not tracked by Git
```

### Keep sensitive information out of GitHub

- Do not commit patient information, restricted genetic data, credentials or sensitive metadata.
- A private repository is not automatically approved for restricted data. Confirm that transfers from Redwood are authorized.
- `.gitignore` does not remove files that have already been tracked or committed.
