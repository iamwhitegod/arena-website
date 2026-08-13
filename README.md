# Arena Website

This repository contains the Next.js marketing and public product website for [Arena](https://github.com/iamwhitegod/arena), the open-source, local-first video clipping engine.

## Development

```bash
npm ci
npm run dev
```

Open [http://localhost:3000](http://localhost:3000). The main routes live under `src/app/`, reusable UI under `src/components/`, and global styles in `src/app/globals.css`.

## Checks

```bash
npm run lint
npm run build
```

Use Node.js 22–24. Read [`AGENTS.md`](./AGENTS.md) before changing the site because the installed Next.js version may differ from older conventions.

## Documentation sources

This website presents released product documentation, but Arena OSS remains the canonical technical source:

- [Documentation index](https://github.com/iamwhitegod/arena/blob/main/docs/README.md)
- [Installation](https://github.com/iamwhitegod/arena/blob/main/docs/getting-started/installation.md)
- [CLI reference](https://github.com/iamwhitegod/arena/blob/main/docs/reference/cli.md)
- [Arena Cloud proposals](https://github.com/iamwhitegod/arena/blob/main/docs/cloud/plan.md)

When website copy needs a technical behavior, installation requirement, or Cloud contract change, update Arena OSS first and then update this repository from the released source.

## Repository boundary

- This repository does not import Arena OSS or Cloud source through sibling filesystem paths.
- Public release facts come from published packages, releases, containers, schemas, or explicit APIs.
- Authenticated Cloud application code belongs in the private `arena-cloud` repository.

See [CONTRIBUTING.md](./CONTRIBUTING.md) for the contribution and verification workflow.
