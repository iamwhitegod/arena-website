# Contributing to Arena Website

Thanks for helping improve Arena's public website.

## Before changing product claims

Arena OSS is canonical for CLI behavior, installation requirements, technical architecture, security, privacy, and public artifact contracts. Update and release the canonical source in [`iamwhitegod/arena`](https://github.com/iamwhitegod/arena) before presenting a changed technical claim here.

## Local development

Use Node.js 22–24:

```bash
npm ci
npm run dev
```

## Required checks

```bash
npm run lint
npm run build
```

Keep dependencies and deployment configuration inside this repository. Do not add relative imports from sibling `arena` or `arena-cloud` checkouts.

Open focused pull requests and describe affected routes, product claims, screenshots, and verification performed.
