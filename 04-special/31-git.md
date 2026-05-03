# အခန်း (၃၁): Git Version Control

## Git ဆိုတာ

Git သည် **distributed version control system** ဖြစ်ပြီး code changes များကို track လုပ်ပါသည်။

---

## Setup

```bash
# Install
# https://git-scm.com/ မှ download

# Configure
git config --global user.name "Your Name"
git config --global user.email "your@email.com"
```

---

## Basic Commands

### Repository စတင်ခြင်း
```bash
git init                    # စတင်ခြင်း
git clone <url>             # Copy ယူခြင်း
```

### Status စစ်ဆေးခြင်း
```bash
git status                  # လက်ရှိအခြေအနေ
git diff                    # ပြောင်းလဲမှုများ
git log                     # မှတ်တမ်း
git log --oneline           # အတိုချုံး
```

### Add နှင့် Commit
```bash
git add .                   # အားလုံး add
git add <file>              # သတ်မှတ် file
git commit -m "message"     # သိမ်းဆည်းခြင်း
```

### Remote
```bash
git remote add origin <url>  # Remote ထည့်ခြင်း
git push origin main         # ပို့ခြင်း
git pull origin main         # ဆွဲခြင်း
git fetch                    # စစ်ဆေးခြင်း
```

---

## Branch

```bash
git branch                  # Branch များ ကြည့်ခြင်း
git branch feature          # Branch ဖန်တီးခြင်း
git checkout feature        # Branch ပြောင်းခြင်း
git checkout -b feature     # ဖန်တီးပြီး ပြောင်းခြင်း
git merge feature           # ပေါင်းခြင်း
git branch -d feature       # ဖျက်ခြင်း
```

---

## .gitignore

```gitignore
# Android
*.iml
.gradle/
/local.properties
/.idea/
/build/
/captures
.externalNativeBuild/
.cxx/

# Kotlin
*.class
*.jar
*.war
*.ear

# IDE
.vscode/
*.swp
*.swo

# OS
.DS_Store
Thumbs.db

# Secrets
*.jks
*.keystore
google-services.json
```

---

## Git Workflow

### Feature Branch Workflow
```
main ─────●──────●──────●──────●
           \              /
feature ────●────●────●──●
```

### အဆင့်များ
1. `main` မှ branch ခွဲပါ
2. Feature ဖန်တီးပါ
3. Commit လုပ်ပါ
4. Push ပါ
5. Pull Request ဖန်တီးပါ
6. Code Review
7. Merge

---

## GitHub

### SSH Key
```bash
ssh-keygen -t ed25519 -C "your@email.com"
cat ~/.ssh/id_ed25519.pub
# GitHub Settings → SSH Keys → Add
```

### Pull Request
```bash
git checkout -b feature
# ... code changes ...
git add .
git commit -m "Add feature"
git push origin feature
# GitHub တွင် PR ဖန်တီးပါ
```

---

## Common Scenarios

### Undo Changes
```bash
git checkout -- <file>      # Working directory undo
git reset HEAD <file>       # Staged undo
git revert <commit>         # Commit undo
```

### Stash
```bash
git stash                   # ယာယီသိမ်းခြင်း
git stash pop               # ပြန်ယူခြင်း
git stash list              # စာရင်း
```

### Conflict Resolution
```bash
# Conflict ဖြစ်သောအခါ
# 1. File ကို edit ပြီး conflict ဖြေရှင်းပါ
# 2. git add <file>
# 3. git commit
```

---

## Git Best Practices

- ✅ အဓိပ္ပာယ်ပြည့်ဝသော commit message ရေးပါ
- ✅ အသေးစား commit များ လုပ်ပါ
- ✅ Feature branch သုံးပါ
- ✅ `.gitignore` ထည့်ပါ
- ✅ Secret files ကို commit မလုပ်ပါ

---

## Android Studio တွင် Git

| Action | Shortcut |
|---|---|
| Commit | `Ctrl + K` |
| Push | `Ctrl + Shift + K` |
| Pull | `Ctrl + T` |
| Git Log | Alt + 9 |
| Compare | Right-click → Git |

---

## နောက်တစ်ခန်း

➡️ [အခန်း (၃၂): Material Design 3](32-material-design.md)
