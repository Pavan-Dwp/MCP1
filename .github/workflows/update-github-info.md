
---
name: update-github-info

on:
  schedule: daily
  workflow_dispatch:

permissions:
  contents: read
  pull-requests: write
  copilot-requests: write
  
 
engine:
  id: copilot
  copilot-sdk: true

tools:
  edit:
  web-fetch:
  github:
    toolsets: [repos]

network:
  allowed:
    - github.blog
    - github.com

safe-outputs:
  create-pull-request:
    title-prefix: "[github-info] "
    allowed-files:
      - site/content/github-info.md

---

# Update GitHub Information

You are responsible for keeping the GitHub information page up to date.

## Instructions

1. Read the repository notes from `notes/mona-notes.md`.

2. Read the repository's relevant guidance and reference files using the GitHub repository API tools. Do not use terminal commands, GitHub CLI commands, or sandboxed shell commands to read repository files.

3. Use the web-fetch tool to retrieve and read:
   - https://github.blog/latest/
   - https://github.blog/changelog/

4. Review the latest GitHub announcements, product updates, features, and changelog entries.

5. Compare the information gathered from the web pages with the existing content in `site/content/github-info.md`.

6. Update `site/content/github-info.md` with relevant and accurate information.
   - Follow the existing document structure and writing style.
   - Keep the information clear and concise.
   - Avoid duplicate entries.
   - Include relevant source links.
   - Do not invent information.
   - Preserve useful existing content.

7. Review the final changes to ensure they are accurate and consistent with Mona's notes.

8. Open a pull request for Mona to review.

## Pull Request Requirements

- Use the title: Update GitHub Information.
- Explain the important updates in the pull request description.
- Include the sources consulted.
- Request Mona's review.
- Do not merge the pull request.
- Do not write directly to the main branch.

## Restrictions

- Only update `site/content/github-info.md`.
- Use the create-pull-request safe output for submitting changes.
- Never push changes directly to main.
- Do not compile this workflow.
- Do not create or modify any generated workflow lock files.
