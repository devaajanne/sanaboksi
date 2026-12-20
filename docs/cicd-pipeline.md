<a id="top"></a>

# CI/CD Pipeline Documentation

<ol>
  <li>
    <a href="#overview">Overview</a>
  </li>
  <li>
    <a href="#pre-commit-hook">Pre-commit Hook</a>
  </li>
  <li>
    <a href="#continuous-integration-ci">Continuous Integration (CI)</a>
  </li>
  <li>
    <a href="#continuous-deployment-cd">Continuous Deployment (CD)</a>
  </li>
</ol>

## Overview
This documentation describes the CI/CD pipeline for the **Sanaboksi** project with Java backend and TypeScript/React frontend. The pipeline consists of three components:
1. **Pre-commit** hook that automatically formats and lints code locally before commits
2. **Continuous Integration (CI)** workflow that validates pull requests with formatting, lint, build, unit, integration, end-to-end, and version-label checks
3. **Continuous Deployment (CD)** workflow that creates a version tag after a PR is merged to `main` and deploys that version to Azure, or deploys a selected tag manually

<p align="right">(<a href="#top">back to top</a>)</p>

## Pre-commit Hook
A pre-commit hook automatically formats and lints staged files before each commit to maintain code quality standards.

### Location: [`.githooks/pre-commit`](../.githooks/pre-commit)

### Setup
Run this command in project root to enable the pre-commit hook from a custom directory:
```bash
git config core.hooksPath .githooks
```

### Formatting Backend (Java) Files
- **Purpose**: Formats any staged `.java` files in the `backend/` directory before committing them
- **Steps**:
  1. Runs `./gradlew spotlessApply` to format Java code
  2. Re-stages previously staged and now formatted files
  3. Exits with error if formatting fails

### Formatting And Linting Frontend (TypeScript/React) Files
- **Purpose**: Formats and lints any staged `.js`, `.ts`, `.jsx`, `.tsx`, `.html` or `.css` files in the `frontend/` directory before committing them
- **Steps**:
  1. Runs `npx prettier --write <staged-frontend-files>` to format staged files
  2. Runs `npx eslint --fix <staged-frontend-files> -c "frontend/eslint.config.js"` to lint staged files
  3. Re-stages previously staged and now formatted and linted files
  4. Exits with error if formatting or linting fails

<p align="right">(<a href="#top">back to top</a>)</p>

## Continuous Integration (CI)
The [Continuous Integration workflow](../.github/workflows/continuous-integration.yaml) is the build-and-check entrypoint. It runs on `opened`, `reopened`, and `synchronize` pull request events. A new run for a PR cancels any in-progress CI run for that PR, so the latest commit is checked.

It calls the build and checks reusable workflows in the same run:

- The build runs on each listed PR event.
- The checks start after the build succeeds. The E2E job can download the image artifacts produced by the build in that same run.

#### Build workflow
Location: [`.github/workflows/ci-build-backend-and-frontend.yaml`](../.github/workflows/ci-build-backend-and-frontend.yaml)

The build workflow:

1. Builds the backend with `./gradlew build -x test` and the frontend with `npm ci` and `npm run build`.
2. Builds Docker images for the backend and frontend.
3. Uploads `sanaboksi-backend.image` and `sanaboksi-frontend.image` artifacts with a one-day retention period.

#### Checks workflow
Location: [`.github/workflows/ci-run-backend-and-frontend-checks.yaml`](../.github/workflows/ci-run-backend-and-frontend-checks.yaml)

The checks workflow runs formatting checks (Spotless and Prettier), frontend linting (ESLint), JUnit backend unit tests, JUnit integration tests, and Playwright end-to-end tests. Integration tests run after unit tests and initialize the SQLite database before running.

The end-to-end job runs after integration tests. It downloads the two Docker image artifacts from the same CI run, starts the backend and frontend containers, runs `npx playwright test`, and removes the containers afterward. Unit, integration, and end-to-end test reports are uploaded when their respective tests fail.

#### Version-label check workflow
Location: [`.github/workflows/ci-run-update-version-label-check.yaml`](../.github/workflows/ci-run-update-version-label-check.yaml)

This standalone workflow runs on `opened`, `reopened`, `synchronize`, `labeled`, and `unlabeled` pull request events. It checks the pull request's labels and fails unless exactly one supported version-update label is present. A newer label-check run for the same PR cancels an older one; label changes do not rerun or cancel the build-and-check workflow. The label determines how deployment increments the next version tag.

<p align="right">(<a href="#top">back to top</a>)</p>

## Continuous Deployment (CD)
The [Continuous Deployment workflow](../.github/workflows/continuous-deployment.yaml) is the CD entrypoint. It starts when a pull request targeting `main` is closed, and also supports manual dispatch. Tag creation and automatic deployment proceed only when the PR was merged.

#### Create version tag workflow
Location: [`.github/workflows/cd-create-new-tag.yaml`](../.github/workflows/cd-create-new-tag.yaml)

For a merged PR, this reusable workflow reads the latest semantic-version tag and the PR's version-update label, increments the appropriate version component, validates the new tag, and pushes it. The new tag is exposed as a workflow output for the deployment job.

#### Deploy to Azure workflow
Location: [`.github/workflows/cd-deploy-to-azure.yaml`](../.github/workflows/cd-deploy-to-azure.yaml)

After tag creation, the entrypoint workflow passes the new tag to the deployment workflow as `version_tag`. For a manual run, it passes the selected Git ref name, which must be an existing tag in the expected `vX.Y.Z` format.

The deployment workflow:

1. Validates the tag and extracts its version number.
2. Checks whether matching backend and frontend images exist in Azure Container Registry (ACR).
3. Deploys the backend container app, reusing its tagged image when available or building a new image from [`backend/Dockerfile`](../backend/Dockerfile).
4. Deploys the frontend container app after the backend, reusing its tagged image when available or building a new image from [`frontend/Dockerfile`](../frontend/Dockerfile).

The entrypoint workflow passes the available repository secrets to the reusable deployment workflow. The deployment workflow requires the configured Azure credentials, registry credentials, resource group, and Container Apps environment.

<p align="right">(<a href="#top">back to top</a>)</p>

*Docs have been written with the help of AI*