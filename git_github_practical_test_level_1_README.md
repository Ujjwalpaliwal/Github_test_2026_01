# Ujjwalit – Git & GitHub Practical Test (Level 1)

**Assessment:** Beginner  
**Duration:** 45 minutes  
**Maximum Marks:** 50  
**Test Type:** Hands-on practical  
**Tools:** Git Bash or VS Code terminal, GitHub account

---

## Instructions

1. All questions are compulsory.
2. Complete each task independently.
3. Do not copy commands from another team member.
4. Use meaningful commit messages.
5. Submit your GitHub repository link and the requested screenshots.
6. Do not upload passwords, API keys, or other real secrets to GitHub.

---

## Task 1 – Git Installation & Configuration (5 Marks)

1. Check whether Git is installed on your system.
2. Find the installed Git version.
3. Configure your Git username.
4. Configure your Git email.
5. Verify your Git configuration.

**Deliverable:** Screenshot of the terminal showing the Git version and configuration.

---

## Task 2 – Create Your First Repository (8 Marks)

Create a project named `my-first-git-project`.

Inside the project, create these three files:

```text
my-first-git-project/
├── index.html
├── about.html
└── README.md
```

Requirements:

1. Initialize a Git repository.
2. Add basic HTML content to both HTML files.
3. Add your introduction to `README.md`.
4. Check the repository status.
5. Add all three files to the staging area.
6. Create your first commit with a meaningful message.

**Deliverable:** Local project folder and commit history.

---

## Task 3 – Understanding Git Status (7 Marks)

Perform the following activities:

1. Modify `index.html`.
2. Create a new file named `contact.html`.
3. Check the Git status.
4. Stage only `index.html`.
5. Check the Git status again.
6. Now stage `contact.html`.
7. Create a commit containing both files.

**Question:** Why did Git show different file statuses before and after staging?

**Deliverable:** Screenshot(s) showing the status before and after staging.

---

## Task 4 – Multiple Commits (8 Marks)

You are developing a simple portfolio website.

Perform these changes separately:

1. Add your name and introduction to `index.html`.
2. Commit the changes.
3. Add your educational details.
4. Commit the changes again.
5. Add your skills.
6. Commit the changes again.

**Condition:** All three commits must have different and meaningful commit messages.

**Deliverable:** Screenshot of your commit history showing all three commits.

---

## Task 5 – Connect Local Repository to GitHub (10 Marks)

1. Create a new **public** repository on GitHub named `my-first-git-project`.
2. Connect your local repository to this GitHub repository.
3. Upload all your committed files.
4. Open GitHub and verify that all files are visible.
5. Verify that your commit history is also visible.

**Deliverable:** GitHub repository URL.

---

## Task 6 – Update Existing GitHub Project (7 Marks)

Assume your manager asks you to update the existing project.

1. Add a new file named `services.html`.
2. Add basic content describing three services.
3. Update `README.md` with information about the new file.
4. Commit both changes.
5. Push the latest changes to GitHub.
6. Verify that the changes are visible on GitHub.

**Deliverable:** Updated GitHub repository link and latest commit screenshot.

---

## Task 7 – Git Ignore Challenge (5 Marks)

Your project contains the following files and folders:

```text
project/
├── index.html
├── README.md
├── .env
├── node_modules/
└── secret.txt
```

**Tasks:**

1. Create a `.gitignore` file.
2. Configure Git to ignore `.env`, `node_modules/`, and `secret.txt`.
3. Verify that these files are not included in your next Git commit.

**Important:** Do not put real passwords, API keys, or secrets in these files or upload them to GitHub. If a file was already tracked by Git, adding it to `.gitignore` alone will not untrack it.

**Deliverable:** Screenshot of `.gitignore` and the Git status showing the ignored files are not staged.

---

## Final Submission Checklist

Submit the following:

- [ ] Git version and configuration screenshot
- [ ] Local project folder
- [ ] Git commit history screenshot
- [ ] GitHub repository URL
- [ ] Latest push verification screenshot
- [ ] `.gitignore` verification screenshot

---

## Evaluation Criteria

| Marks | Performance |
|---:|---|
| 45–50 | Excellent |
| 38–44 | Good |
| 30–37 | Average |
| 20–29 | Needs practice |
| Below 20 | Beginner – additional practice required |

## Assessment Rules

1. Complete the tasks independently.
2. Use the terminal to perform Git operations; do not make changes only through the GitHub website.
3. The evaluator may ask you to repeat one task and explain the commands you used.
4. Commit history, repository contents, and the ability to explain your workflow will be considered during evaluation.

**Good luck!**
