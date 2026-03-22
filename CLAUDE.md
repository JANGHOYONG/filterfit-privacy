# CLAUDE.md — FilterFit Privacy Policy Repository

## Repository Overview

This repository hosts the **static privacy policy webpage** for the **필터핏 (FilterFit)** Android application. It contains a single self-contained HTML file served as a static page.

- **App name**: 필터핏 (FilterFit)
- **Purpose**: Filter replacement tracking and reminder app
- **Developer**: HOYONG JANG (ghdyd6913@gmail.com)
- **Repository type**: Static website (privacy policy only)

---

## Repository Structure

```
filterfit-privacy/
└── index.html      # Privacy policy page (Korean, self-contained)
```

There is only one file. No build system, no dependencies, no backend.

---

## The Single File: `index.html`

A fully self-contained Korean-language privacy policy document. Key characteristics:

- **Language**: Korean (한국어), `lang="ko"`
- **Font**: Google Fonts — Noto Sans KR (weights 300, 400, 500, 700)
- **No external JS or CSS files** — all styles are embedded in `<style>` tags
- **No JavaScript** — purely static HTML + CSS
- **Responsive**: Mobile-first with a breakpoint at `max-width: 480px`

### CSS Design Tokens (CSS Variables)

| Variable        | Value      | Usage                        |
|----------------|------------|------------------------------|
| `--green`       | `#1D9E75`  | Primary brand color          |
| `--green-light` | `#E8F5F0`  | Highlight backgrounds        |
| `--amber`       | `#FAC775`  | Accent/link color in contact |
| `--text`        | `#1a1a1a`  | Primary text                 |
| `--text-sub`    | `#555`     | Secondary/body text          |
| `--bg`          | `#F8F7F3`  | Page background              |
| `--white`       | `#ffffff`  | Card/section backgrounds     |
| `--border`      | `#e5e5e5`  | Section borders              |

### Page Sections

1. **Header** — Logo (🔧 필터핏) + page title + last-updated date
2. **Intro box** — Brief privacy overview statement
3. **수집하는 정보** (Collected Information) — Filter data, replacement history, app settings — all stored locally only
4. **정보 저장 방식** (Storage Method) — Local-only via Android SharedPreferences, no cloud, no accounts
5. **제3자 서비스** (Third-party Services) — Coupang Partners (affiliate links), Google Play Services
6. **알림 권한** (Notification Permission) — Filter replacement reminders only, optional
7. **아동 개인정보 보호** (Child Privacy) — Not targeted at under-14s
8. **개인정보 처리방침 변경** (Policy Changes) — How updates are communicated
9. **Contact box** — Developer name and email
10. **Footer** — Copyright notice

---

## Making Changes

### Editing the Privacy Policy

Edit `index.html` directly. There is no build step.

- **Text content changes**: Update the relevant `<section>` in the `<body>`
- **Date updates**: Update the `<p>최종 업데이트: ...` in the `<header>` and the `.highlight` block in the policy-changes section
- **Style changes**: Update the `<style>` block in `<head>`

### No Build Process

There is no `npm install`, no compilation, no linting pipeline. Open the file in a browser to preview changes.

---

## Git Workflow

- **Main branch**: `master`
- **Feature/task branches**: Follow the `claude/<description>-<id>` naming pattern (e.g., `claude/add-claude-documentation-cyx2V`)
- Single commit history — the repository was initialized with one upload commit

### Branch naming for AI assistants

When working on this repository via automated tooling, use the designated branch:
```
claude/add-claude-documentation-cyx2V
```
Always push with:
```bash
git push -u origin <branch-name>
```

---

## No Infrastructure to Configure

The following do **not** exist in this repository and should **not** be added unless explicitly requested:

- Package managers (npm, pip, etc.)
- Build tools (webpack, vite, etc.)
- Test frameworks
- CI/CD pipelines
- Docker / containers
- Environment variables / `.env` files
- Linters or formatters

---

## Content Reference (Privacy Policy Key Points)

The FilterFit app's privacy stance (as documented):

- All user data stored **locally only** via Android `SharedPreferences`
- **No cloud storage**, no user accounts, no login required
- App functions **fully offline**
- All data **deleted on app uninstall**
- Uses **Coupang Partners** affiliate links for filter purchases
- Requests **notification permission** for replacement reminders (optional)
- **Not targeted at children** under 14 years old
- Developer contact: `ghdyd6913@gmail.com`
