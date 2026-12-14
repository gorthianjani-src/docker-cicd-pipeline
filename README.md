# Docker CI/CD Pipeline Demo

![CI/CD Pipeline](https://github.com/gorthianjani-src/docker-cicd-pipeline/actions/workflows/ci-cd.yml/badge.svg)

A small static website with a fully automated CI/CD pipeline built with
Docker and GitHub Actions.

**Live demo:** https://gorthianjani-src.github.io/docker-cicd-pipeline/

## How the pipeline works
1. Code is pushed to the `main` branch.
2. GitHub Actions builds a Docker image (nginx).
3. A container is started and a smoke test checks that the page loads.
4. If the test passes, the commit ID and build time are written into the page.
5. The site is deployed to GitHub Pages.

## Tech
Docker, nginx, GitHub Actions, GitHub Pages, Git

## Files
- `Dockerfile` — packages the site into an nginx image
- `.dockerignore` — keeps unneeded files out of the image
- `.github/workflows/ci-cd.yml` — the pipeline definition
- `index.html` — the web page
