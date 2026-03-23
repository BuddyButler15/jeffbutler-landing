# jeffbutler-landing

Jeffery Butler's personal landing page — a static HTML site.

## Project Structure

- `index.html` — Main entry point for the landing page
- `README.md` — Project description
- `.github/workflows/` — GitHub Actions CI/CD config (Azure Static Web Apps deployment)

## Running the Project

The project is served with `npx serve` as a static file server on port 5000.

**Workflow:** "Start application"
**Command:** `npx --yes serve -s . -l 5000`

## Deployment

Configured as a static site deployment with the root directory (`.`) as the public directory.
