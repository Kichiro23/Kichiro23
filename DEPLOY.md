# Deployment Guide — Kichiro23 Profile

## What "Deployment" Means Here

This repository has **no build step**, **no CI/CD pipeline**, and **no external hosting**.  
"Deployment" = pushing `README.md` (and any supporting docs) to the default branch of the GitHub profile repository. GitHub renders the Markdown directly on the profile page.

## Prerequisites

- Repository name **must** match the GitHub username exactly: `Kichiro23`
- Repository must be **public**
- `README.md` must exist at the repository root

## Deploy Checklist

```bash
# 1. Stage all changes
git add README.md DESCRIPTION.md AGENTS.md DEPLOY.md REPO_DESCRIPTION.txt

# 2. Commit with a descriptive message
git commit -m "docs: update profile README and supporting docs"

# 3. Push to the default branch (main)
git push origin main
```

## Verification Steps

1. Visit `https://github.com/Kichiro23`
2. Confirm the new content appears below the profile header
3. Check that all badges load (Shields.io may take a few seconds on first load)
4. Verify all Simple Icons images display correctly
5. Spot-check links (LinkedIn, email, portfolio, project demo)

## Troubleshooting

| Issue | Fix |
|-------|-----|
| Profile README not showing | Ensure repo is **public** and named exactly `Kichiro23` |
| Broken icon image | Verify the slug at [simpleicons.org](https://simpleicons.org); replace with a valid slug |
| Badge not loading | Shields.io occasionally rate-limits; wait 30–60 seconds and refresh |
| Typing SVG not animating | `readme-typing-svg.demolab.com` may be slow; hard-refresh the page |
| Stats cards show `0` | `github-readme-stats` can hit rate limits; they usually self-heal within minutes |

## Rollback

If a change breaks the profile appearance:

```bash
git revert HEAD
git push origin main
```

Or manually revert the specific file via the GitHub web UI.

## Update Frequency

- **Content updates** (projects, skills, experience): As needed
- **Dependency checks** (external badge/image URLs): Quarterly
- **Design refresh**: Annually or when GitHub changes profile layout
