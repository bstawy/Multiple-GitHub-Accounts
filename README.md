# Multi-GitHub Accounts & Automatic Git Identity Setup (Windows / macOS / Linux)

![GitHub stars](https://img.shields.io/github/stars/bstawy/Multiple-GitHub-Accounts?style=social)
![GitHub forks](https://img.shields.io/github/forks/bstawy/Multiple-GitHub-Accounts?style=social)
![License](https://img.shields.io/badge/license-MIT-green)

> Complete guide to managing multiple GitHub accounts, folder-based Git identities, SSH commit signing, and per-project overrides.

---

## Overview

We will:
1. Create and configure SSH keys for multiple GitHub accounts
2. Add SSH keys to the SSH agent
3. Configure GitHub to use the SSH keys
4. Set up a folder-based Git identity (Personal / Company)
5. Configure global `.gitconfig` and `.gitignore`
6. Enable SSH commit signing
7. Verify everything
8. Provide Windows / macOS/Linux commands separately where needed

---

## Folder Structure (Example)

```
C:/Users/mbast/dev/Projects/Personal   # personal repos
C:/Users/mbast/dev/Projects/[Company-Name]        # company repos
```

macOS / Linux:
```
~/dev/Projects/Personal
~/dev/Projects/[Company-Name]
```

All configuration files will be in your **home directory**:
- `~/.ssh` (SSH keys)
- `~/.gitconfig` (global Git config)
- `~/.gitconfig-personal` (personal identity)
- `~/.gitconfig-[company-name]` (company identity)
- `~/.gitignore_global` (global ignores)

On Windows, replace `~` with `C:/Users/USERNAME`

---

## Step 1: Create SSH Folder

### macOS / Linux
```bash
mkdir -p ~/.ssh
chmod 700 ~/.ssh
```

### Windows (Git Bash)
```bash
mkdir -p ~/.ssh
chmod 700 ~/.ssh
```

---

## Step 2: Generate SSH Keys for Each GitHub Account

**Recommended:** `ed25519` keys

### Personal
```bash
ssh-keygen -t ed25519 -C "your-personal-email@example.com" -f ~/.ssh/github-personal
```

### Company
```bash
ssh-keygen -t ed25519 -C "your-work-email@example.com" -f ~/.ssh/github-work
```

---

## Step 3: Add SSH Keys to the SSH Agent

### Start Agent
```bash
eval "$(ssh-agent -s)"
```

### Add Keys
```bash
ssh-add ~/.ssh/github-personal
ssh-add ~/.ssh/github-work
```

---

## Step 4: Register Public Keys on GitHub

### Get Public Key
```bash
cat ~/.ssh/github-personal.pub
cat ~/.ssh/github-work.pub
```

### Add to GitHub
1. Log in to GitHub
2. Settings → SSH and GPG Keys → New SSH Key
3. Paste key & give a descriptive title
4. Repeat for other account

---

## Step 5: Configure SSH Config File

### Create / Open
```bash
touch ~/.ssh/config
nano ~/.ssh/config
```

### Example Config
```ssh
# Personal GitHub
Host bstawy   [here you type prefered name]
  HostName github.com
  User git
  IdentityFile ~/.ssh/github-personal

# Company GitHub
Host company  [here you type prefered name]
  HostName github.com
  User git
  IdentityFile ~/.ssh/github-work
```

> **Note:** Use forward slashes `/` on Windows, and paths must match actual location

---

## Step 6: Global Git Config (.gitconfig)

### Create Global Config
```bash
touch ~/.gitconfig
```

### Configure Conditional Includes (Folder-based identity)

**Windows paths:**
```ini
[includeIf "gitdir:C:/Users/mbast/dev/Projects/Personal/"]
    path = C:/Users/mbast/.gitconfig-personal
[includeIf "gitdir:C:/Users/mbast/dev/Projects/[Company-Name]/"]
    path = C:/Users/mbast/.gitconfig-[company-name]
```

**macOS / Linux paths:**
```ini
[includeIf "gitdir:~/dev/Projects/Personal/"]
    path = ~/.gitconfig-personal
[includeIf "gitdir:~/dev/Projects/[Company-Name]/"]
    path = ~/.gitconfig-[company-name]
```

### Per-Identity Files

**~/.gitconfig-personal**
```ini
[user]
    name = Personal Name
    email = your-personal-email@gmail.com
    signingkey = ~/.ssh/github-personal.pub
```

**~/.gitconfig-tcz**
```ini
[user]
    name = Personal Name
    email = your-company-email@company.com
    signingkey = ~/.ssh/github-work.pub
```

---

## Step 8: Enable SSH Commit Signing

```bash
git config --global gpg.format ssh
git config --global commit.gpgsign true
```

Verify in repo:
```bash
git log --show-signature -1
```

---

## Step 9: Verify Everything

```bash
# Check identity
git config user.name
git config user.email
# Show origin of values
git config --show-origin --list
# Test SSH to GitHub
ssh -T git@personal-github
ssh -T git@company-github
```

---

## Step 10: Per-Project Override (Optional)

Inside a repo:
```bash
git config user.name "Custom Name"
git config user.email "custom@email.com"
```

Reset to folder-based defaults:
```bash
git config --unset user.name
git config --unset user.email
```

---

## Step 11: Common Git Commands Per Account

Now that your SSH aliases are configured (e.g., `bstawy` for personal, `company` for work), you must use the **SSH alias** defined in `~/.ssh/config` instead of `github.com` when running remote-related Git commands.

> **Key Rule:** Replace `github.com` with your SSH Host alias (`bstawy` or `company`) whenever working with remotes.

---

### Add Remote Origin

When connecting a local repo to GitHub, use your SSH alias instead of `github.com`.

**Personal account:**
```bash
# Instead of: git remote add origin git@github.com:personal-username/repo-name.git
git remote add origin git@bstawy:personal-username/repo-name.git
```

**Company account:**
```bash
# Instead of: git remote add origin git@github.com:company-org/repo-name.git
git remote add origin git@company:company-org/repo-name.git
```

---

### Clone a Repository

**Personal account:**
```bash
# Instead of: git clone git@github.com:personal-username/repo-name.git
git clone git@bstawy:personal-username/repo-name.git
```

**Company account:**
```bash
# Instead of: git clone git@github.com:company-org/repo-name.git
git clone git@company:company-org/repo-name.git
```

> **Tip:** After cloning, move the repo into the correct folder (e.g., `~/dev/Projects/Personal/`) so the folder-based Git identity kicks in automatically.

---

### Push

**Push to personal account:**
```bash
git push origin main
```

**Push to company account:**
```bash
git push origin main
```

> No special syntax needed here — Git uses the remote URL you already set (with the correct alias), so pushing works the same way for both accounts.

**Push and set upstream (first push):**
```bash
git push -u origin main
```

---

### Pull

```bash
git pull origin main
```

Again, the remote URL handles the correct SSH key automatically. No extra flags needed.

**Pull with rebase (recommended to keep history clean):**
```bash
git pull --rebase origin main
```

---

### Check & Update Remote URL

If you need to verify or fix a remote URL (e.g., after cloning with `github.com` instead of your alias):

```bash
# Check current remote URL
git remote -v

# Update remote URL to use the correct SSH alias
# Personal:
git remote set-url origin git@bstawy:personal-username/repo-name.git

# Company:
git remote set-url origin git@company:company-org/repo-name.git
```

---

### Quick Reference Table

| Action | Personal | Company |
|---|---|---|
| Add remote | `git remote add origin git@bstawy:user/repo.git` | `git remote add origin git@company:org/repo.git` |
| Clone | `git clone git@bstawy:user/repo.git` | `git clone git@company:org/repo.git` |
| Test SSH | `ssh -T git@bstawy` | `ssh -T git@company` |
