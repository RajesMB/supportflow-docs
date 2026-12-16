# SupportFlow docs-as-code portfolio

Independent fictional documentation project prepared for Rajesh M. B. with AI assistance. Not affiliated with Cisco, Sedin, or any previous employer. No proprietary material is included.

## Project structure

| Path | Purpose |
| --- | --- |
| `docs/` | Markdown user guide, API reference, troubleshooting, and contributor instructions |
| `mkdocs.yml` | Navigation, theme, and Markdown extensions |
| `requirements.txt` | Pinned MkDocs dependency |
| `.github/workflows/docs.yml` | Build validation and Pages deployment |

## Preview locally

For an immediate preview without installing anything, extract the complete ZIP and open `site/index.html`. Keep the generated folders together so navigation and styling work. To edit and rebuild, follow the Python instructions below.

Start with `docs/contributing.md` for the complete docs-as-code practice exercise. The user guide covers workspace setup, ticket creation, assignment, resolution, and roles.

Install Python 3.12, then run these commands from the project root:

```text
python -m venv .venv
```

Activate on Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

Or on macOS/Linux:

```bash
source .venv/bin/activate
```

Then install and preview:

```text
python -m pip install -r requirements.txt
python -m mkdocs serve
```

Open the local URL printed by MkDocs. Stop the preview with Ctrl+C.

## Validate before sharing

```text
python -m mkdocs build --strict
```

Review navigation, layout, code examples, and terminology. Strict builds catch MkDocs warnings; they do not validate fictional API behavior or external links.

## Publish on GitHub

1. Create a repository named `supportflow-docs` in your GitHub account. Choose Public only when you are ready to share the source.
2. Upload the contents of this project at the repository root, preserving `.github/workflows/docs.yml`. Ensure the default branch is `main`.
3. In repository **Settings → Pages**, choose **GitHub Actions** as the build source.
4. Open **Actions → Build and publish documentation → Run workflow** and run it on `main`.
5. Wait for both jobs to succeed. Open the deployment URL shown in the workflow.
6. Verify all navigation and examples before sending the repository and site links to a recruiter.

No personal access token is required by the included workflow. Repository/account settings can restrict Actions or Pages.

## Practice a documentation change

1. Create a branch named `docs/clarify-ticket-setup`.
2. Improve one instruction in `docs/getting-started.md`.
3. Open a pull request and describe the reader problem and your change.
4. Review the strict build result and inspect the local preview.
5. Merge after review. The workflow builds and deploys `main`.

## Portfolio wording

SupportFlow — Independent docs-as-code portfolio project using Markdown, MkDocs, and a GitHub Actions publishing workflow. Includes a setup guide, illustrative REST API reference, and troubleshooting content. Prepared with AI assistance.

Add actual repository and published-site URLs only after creation and verification. Do not describe workflow runs, peer reviews, or deployment as completed until they have occurred.

## Reference

- https://www.mkdocs.org/user-guide/deploying-your-docs/
- https://docs.github.com/en/pages/getting-started-with-github-pages/using-custom-workflows-with-github-pages
