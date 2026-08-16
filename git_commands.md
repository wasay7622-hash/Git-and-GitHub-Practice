# Git Commands Practice

## 1. Configure Git

```bash
git config --global user.name "Your Name"
git config --global user.email "your@email.com"
```

## 2. Create a Repository

```bash
mkdir github-assignment
cd github-assignment
git init
```

## 3. Check Status

```bash
git status
```

## 4. Add Files

```bash
git add .
```

## 5. Commit

```bash
git commit -m "feat: add initial project files"
```

## 6. Connect GitHub Repository

```bash
git remote add origin https://github.com/YOUR-USERNAME/github-assignment.git
git branch -M main
```

## 7. Push

```bash
git push -u origin main
```

## 8. Pull

```bash
git pull origin main
```

## 9. Create a Branch

```bash
git checkout -b feature/example
```

## 10. Merge a Branch

```bash
git checkout main
git merge feature/example
git push origin main
```

## 11. View History

```bash
git log --oneline
```

## 12. View Remote

```bash
git remote -v
```
