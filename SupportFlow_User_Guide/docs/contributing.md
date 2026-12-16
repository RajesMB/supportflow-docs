# Maintain this guide with docs-as-code

This page explains how to change the sample guide. It is a contributor guide, separate from the product instructions.

## Source and publishing responsibilities

| File or folder | Purpose |
| --- | --- |
| `docs/*.md` | User-guide and reference content. |
| `mkdocs.yml` | Site name, navigation, theme, and extensions. |
| `requirements.txt` | MkDocs dependency. |
| `.github/workflows/docs.yml` | Proposed build checks and deployment workflow. |
| `site/` | Generated HTML; excluded from source control. |

## Preview locally

From the project root, with Python and the dependencies installed:

```bash
python -m mkdocs serve
```

Open the URL printed in the terminal. This renders the actual MkDocs theme rather than only the editor's Markdown preview.

## Make a documentation change

With a clean local working tree and an up-to-date `main` branch:

```bash
git switch -c docs/clarify-ticket-priority
```

1. Edit `docs/tickets.md` to improve one priority example.
2. Preview the page and check its links and table formatting.
3. Validate the build:

    ```bash
    python -m mkdocs build --strict
    ```

4. Inspect and commit only your intended changes:

    ```bash
    git diff
    git add docs/tickets.md
    git commit -m "Clarify ticket priority examples"
    git push -u origin docs/clarify-ticket-priority
    ```

5. Open a pull request on GitHub. Explain the reader problem, your change, and validation performed.
6. Ask a reviewer to check technical accuracy and clarity. Incorporate feedback before merging.
7. After an approved merge, check the publishing workflow and verify the live page.

!!! note "What is already implemented?"
    The source and workflow configuration are included. A GitHub repository, remote pull request, and public deployment must be created separately. Do not describe those steps as completed before performing them.

## Review checklist

- Does the page identify its audience and prerequisites?
- Are steps in the order a user performs them?
- Do labels match the sample product contract?
- Are expected results and recovery steps clear?
- Do relative links and images resolve?
- Does the actual site build pass?

## Add a page

Create the Markdown file under `docs/`, then add its relative path to the `nav` section in `mkdocs.yml`. Update related cross-links, preview the site, and repeat the review process.
