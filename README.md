# 🚀 Git Cheat Sheet (Beginner → Advanced)

> A simple, visual, and easy-to-remember guide to mastering Git step by step.

---

# 🎯 Git Workflow Overview

```
Working Directory → Staging Area → Local Repo → Remote Repo
```

```
Edit → Add → Commit → Push
```

---

# 🟢 Beginner Level

## 📌 1. Setup Git (One Time Only)

```bash
git config --global user.name "Your Name"
git config --global user.email "your@email.com"
```

✅ Verify:

```bash
git config --list
```

---

## 📌 2. Initialize Repository

```bash
git init
```

---

## 📌 3. Clone Repository

```bash
git clone https://github.com/user/repo.git
```

---

## 📌 4. Check Status

```bash
git status
```

---

## 📌 5. Add Files

```bash
git add file.txt
git add .
```

---

## 📌 6. Commit Changes

```bash
git commit -m "Your message"
```

---

## 📌 7. Push Code

```bash
git push origin main
```

---

## 📌 8. Pull Latest Code

```bash
git pull origin main
```

---

### 🧠 Memory Trick

```
ADD → COMMIT → PUSH
```

---

# 🟡 Intermediate Level

## 🌿 1. Branching

```bash
git branch
git branch feature-x
git checkout feature-x
```

👉 Shortcut:

```bash
git checkout -b feature-x
```

---

## 🔀 2. Merge Branch

```bash
git checkout main
git merge feature-x
```

---

## 🔄 3. Fetch Updates

```bash
git fetch
```

---

## 📊 4. View Logs

```bash
git log
git log --oneline
```

---

## 🧹 5. Undo Changes

```bash
git restore file.txt
```

---

## ⏪ 6. Undo Last Commit

```bash
git reset --soft HEAD~1
```

---

## 📌 7. Delete File

```bash
git rm file.txt
```

---

### 🧠 Memory Trick

```
Branch → Work → Merge → Push
```

---

# 🔴 Advanced Level

## ⚡ 1. Rebase (Clean History)

```bash
git rebase main
```

---

## 🧨 2. Hard Reset (Danger ⚠️)

```bash
git reset --hard HEAD~1
```

---

## 🔁 3. Cherry Pick

```bash
git cherry-pick <commit-id>
```

---

## 🧩 4. Stash Changes

```bash
git stash
git stash pop
```

---

## 🔍 5. Compare Changes

```bash
git diff
```

---

## 🏷️ 6. Tagging

```bash
git tag v1.0
git push origin v1.0
```

---

## 🔗 7. Change Remote URL

```bash
git remote set-url origin https://github.com/user/repo.git
```

---

## 🚀 8. Force Push (Use Carefully ⚠️)

```bash
git push --force
```

---

### 🧠 Memory Trick

```
Stash → Fix → Rebase → Push
```

---

# 🎨 Visual Git Flow

```
         feature-branch
              ↓
main → commit → commit → merge → push
```

---

# ⚡ Daily Commands (Quick Use)

```bash
git status
git add .
git commit -m "message"
git pull
git push
```

---

# 🛑 Common Mistakes

❌ Forgetting `git pull` before push
❌ Using `--force` incorrectly
❌ Committing without message
❌ Working directly on main branch

---

# 🧠 Pro Tips

✅ Always pull before push
✅ Use feature branches
✅ Write clear commit messages
✅ Keep commits small

---

# 💡 Commit Message Style

```
feat: add login API
fix: resolve payment bug
docs: update README
```

---

# ⭐ Support

If this helped you, give this repo a ⭐

---

# 📌 Author

Made with ❤️ for developers learning Git
