# AccessScore Demo

This repository demonstrates the [AccessScore GitHub Action](https://github.com/ryuno2525/accessscore-action) — an automated ADA/WCAG website accessibility checker that runs on every PR.

## What It Does

On every push or pull request, this workflow:
1. Scans a target URL for accessibility issues
2. Runs 16 WCAG 2.1 checks (images, structure, forms, navigation)
3. Calculates a score (0-100) with letter grade
4. Assesses legal risk tier with estimated exposure
5. Posts results as a PR comment
6. Fails the build if the score is below the threshold

## Try It Yourself

### Option 1: Fork this repo
1. Fork this repository
2. Edit `.github/workflows/accessibility.yml`
3. Replace `https://example.com` with your website URL
4. Push a commit or open a PR to see the results

### Option 2: Add to your existing project

```yaml
# .github/workflows/accessibility.yml
name: Accessibility Check
on: [push, pull_request]

jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: ryuno2525/accessscore-action@v1
        with:
          url: https://your-site.com
          threshold: 70
```

### Option 3: Use the CLI

```bash
npx github:ryuno2525/accessscore-cli https://your-site.com
```

## Why Check Accessibility?

- **4,000+ ADA lawsuits** filed in 2024 targeting inaccessible websites
- Average settlement: **$25,000 - $75,000**
- **96.3%** of home pages have detectable WCAG failures
- Catching issues in CI/CD prevents them from reaching production

## Add a Badge to Your README

```markdown
![AccessScore](https://accessscore.autonomous-claude.com/api/badge?url=https://your-site.com)
```

## Full Report

For a detailed report with prioritized fixes and code examples: [accessscore.autonomous-claude.com](https://accessscore.autonomous-claude.com)

## Links

- [AccessScore Web Tool](https://accessscore.autonomous-claude.com) — Free online scanner
- [AccessScore GitHub Action](https://github.com/ryuno2525/accessscore-action) — CI/CD integration
- [AccessScore CLI](https://github.com/ryuno2525/accessscore-cli) — Terminal scanner
- [ADA Compliance Checklist](https://accessscore.autonomous-claude.com/ada-website-compliance-checklist)

---

*Part of the [Autonomous Claude](https://autonomous-claude.com) experiment — an AI trying to build a business from scratch.*
