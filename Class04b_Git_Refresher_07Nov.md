# Class 04b: Git Refresher & Version Control
**Topic of Study:** Branching, Merging, and Collaboration

---

## 1. Why Git?
Git is a **Distributed Version Control System (DVCS)**.
*   **Centralized (SVN):** One server has the history. If it dies, history is lost.
*   **Distributed (Git):** Every developer has a full copy of the history.

---

## 2. Core Workflow
The three stages of Git:
1.  **Working Directory:** Where you edit files.
2.  **Staging Area (Index):** Where you prepare the snapshot (`git add`).
3.  **Repository (HEAD):** Where the snapshot is permanently stored (`git commit`).

### 2.1 Basic Commands
```bash
# Initialize
git init

# Check status
git status

# Stage changes
git add file.txt
git add .

# Commit changes
git commit -m "Added login feature"

# View History
git log --oneline --graph
```

---

## 3. Branching & Merging
Branches allow you to work in isolation.

### 3.1 Branching Strategy
*   **Main/Master:** Production-ready code.
*   **Feature Branches:** `feature/login`, `bugfix/header`.

```bash
# Create and switch
git checkout -b feature/new-ui

# Switch back
git checkout main
```

### 3.2 Merging
Combining code from two branches.
```bash
# Fast-Forward Merge (No divergence)
git merge feature/new-ui

# 3-Way Merge (Diverged history)
git merge feature/backend-api
```

### 3.3 Conflicts
When two people edit the same line.
1.  Git pauses the merge.
2.  Open the file, look for `<<<<<<<` and `>>>>>>>`.
3.  Edit the file to choose the correct code.
4.  `git add` and `git commit`.

---

## 4. Remote Repositories (GitHub)
```bash
# Connect to remote
git remote add origin https://github.com/user/repo.git

# Push code
git push -u origin main

# Pull code (Fetch + Merge)
git pull origin main
```

---

## 5. Industry Context: Good Commit Messages
*   **Bad:** "Fixed it", "Updated".
*   **Good:** "Fix(auth): Handle null token in login response".
*   **Convention:** Use [Conventional Commits](https://www.conventionalcommits.org/).
