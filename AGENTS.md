# Agent Instructions — Kichiro23 Profile Repository

## Repository Type
This is a **GitHub Profile Repository** (`github.com/Kichiro23/Kichiro23`).
The `README.md` at the repository root renders directly on the GitHub profile page.

## Critical Rules

1. **README.md must remain at the repository root.** Do not move it into subdirectories.
2. **All Simple Icons slugs must be valid.** Before using a new icon, verify it exists at [simpleicons.org](https://simpleicons.org). Invalid slugs produce 404/broken images.
3. **Zero emojis in design.** Use Simple Icons (`cdn.simpleicons.org`) and Shields.io badges only.
4. **Preserve HTML section comments.** The `<!-- ═════════════════════════════════ ... -->` style comments are used for readability and navigation.
5. **Dark-first aesthetic.** Maintain the Tokyo Night-inspired palette: background `0D1117`, cyan accent `00E5FF`, secondary text `94A3B8`, primary text `C9D1D9`.
6. **All stats are live.** Do not hardcode numbers; use external APIs (github-readme-stats, streak-stats, etc.).

## File Structure

```
Kichiro23/
├── README.md              # Profile page content (root only)
├── DESCRIPTION.md         # Human-readable project overview
├── AGENTS.md              # This file
├── DEPLOY.md              # Deployment & update checklist
├── REPO_DESCRIPTION.txt   # One-liner for GitHub repo settings
└── .git/
```

## Allowed Changes
- Tech stack badges (add/remove/reorder)
- Project entries (keep the table format)
- Social/contact links
- Experience & certifications
- Header/footer typing animation strings

## Forbidden Changes
- Do not add build systems (no `package.json`, no CI/CD workflows for the README itself).
- Do not add local image assets unless absolutely necessary (prefer external CDN URLs).
- Do not change the repository name.
- Do not move `README.md`.

## How to Validate
1. Open `README.md` in a Markdown previewer (VS Code, GitHub web UI).
2. Verify all `cdn.simpleicons.org` images load.
3. Verify all Shields.io badges render.
4. Check that no emoji characters (`U+1F600`–`U+1F64F`, etc.) appear in the document.
