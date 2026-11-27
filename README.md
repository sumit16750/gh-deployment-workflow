# GitHub Pages Deployment

This project demonstrates Continuous Integration and Continuous Deployment (CI/CD) using GitHub Actions and GitHub Pages.

## Project URL

(https://roadmap.sh/projects/github-actions-deployment-workflow)

## Repository URL

https://github.com/sumit16750/gh-deployment-workflow

## Overview

The project automatically deploys a static website to GitHub Pages whenever changes are pushed to the `main` branch and the `index.html` file is modified.

## Features

- Automatic deployment using GitHub Actions
- Hosting with GitHub Pages
- CI/CD workflow automation
- Deployment triggered only when `index.html` changes
- Publicly accessible website

## Project Structure

```text
gh-deployment-workflow/
│
├── index.html
├── README.md
│
└── .github/
    └── workflows/
        └── deploy.yml
```

## Website

The deployed website can be accessed at:

https://sumit16750.github.io/gh-deployment-workflow/

## Workflow

The GitHub Actions workflow performs the following tasks:

1. Triggers on every push to the `main` branch.
2. Checks whether `index.html` has
