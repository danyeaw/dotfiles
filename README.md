# dotfiles

My personal dotfiles, managed with [chezmoi](https://www.chezmoi.io/).

SSH and GPG keys are stored in my password manager and are not part of this repository.

## Requirements

- [chezmoi](https://www.chezmoi.io/install/)
- [fish shell](https://fishshell.com/)

## Initial Setup

```bash
chezmoi init https://github.com/danyeaw/dotfiles.git
chezmoi apply
```

You'll be prompted for:

- Full name
- Personal email address
- Work email address
- Default email (personal or work)

## Email Management

Git aliases make it easy to switch emails per repository:

```bash
# Switch current repository to personal email
git personal

# Switch current repository to work email
git work

# Check current email
git whoami
```
