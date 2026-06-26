# Publishing `tabler-icons-react-esm`

This package is published to **npmjs** (public, unscoped) with build **provenance**
via npm **trusted publishing** (OIDC) from GitHub Actions — no long-lived
`NPM_TOKEN` secret is stored.

> **Why not just `pnpm publish`?** pnpm does not support OIDC trusted publishing
> ([pnpm/pnpm#9812](https://github.com/pnpm/pnpm/issues/9812)). The CI workflow
> therefore **packs** with pnpm (which substitutes the `catalog:` / `workspace:`
> protocol versions into the tarball's `package.json`) and **publishes the
> tarball with the npm CLI**, which performs the OIDC exchange and generates
> provenance. This is the same workaround Stripe uses
> ([stripe/bun-toolkit#15](https://github.com/stripe/bun-toolkit/pull/15)).

## Requirements (handled by the workflow)

- GitHub Actions job permission `id-token: write` (+ `contents: read`).
- Node ≥ 22.14 and **npm CLI ≥ 11.5.1** (the workflow uses Node 24 and runs
  `npm install -g npm@latest`).
- `repository` in `package.json` must point at `github.com/classdojo/tabler-icons`
  (case-sensitive) — already set.

---

## One-time bootstrap

Trusted publishing is configured on the package's npmjs settings page, which only
exists **after** the package has been published once. So the very first publish is
manual; every release after that goes through CI with OIDC.

### 1. Publish `1.0.0` manually (creates the package on npmjs)

```bash
npm login                 # an account with publish rights
cd packages/icons-react
pnpm publish --access public --no-git-checks
# add --otp=123456 if your npm account enforces 2FA for publishing
```

`pnpm publish` runs `prepublishOnly` (a fresh `build` + `imports-check`) and
substitutes `catalog:` versions. This first version is published **without**
provenance — that's expected; CI releases below get provenance.

### 2. Configure the Trusted Publisher on npmjs

On npmjs.com → the package → **Settings** → **Trusted Publisher** → **GitHub
Actions**, enter:

| Field                  | Value                |
| ---------------------- | -------------------- |
| Organization or user   | `classdojo`          |
| Repository             | `tabler-icons`       |
| Workflow filename      | `publish-react.yml`  |
| Environment            | _(leave blank)_      |

(If you uncomment `environment:` in the workflow, set the same name here.)

---

## Releasing a new version (CI, with provenance)

1. Bump the version (the registry rejects republishing an existing version):
   ```bash
   cd packages/icons-react
   npm version patch --no-git-tag-version   # or minor / major
   ```
2. Commit and push the version bump.
3. Run the **“Publish icons-react to npm”** workflow from the GitHub Actions tab
   (`workflow_dispatch`), optionally choosing a `dist-tag` (defaults to `latest`).

The workflow builds the full icon set, runs the attw gate, packs with pnpm, and
runs `npm publish <tarball> --provenance` — publishing tokenlessly via OIDC with a
provenance attestation linked to the commit and workflow run.

## Notes

- **Don't use `npm publish` from the package directory** for a normal release: npm
  does not substitute `catalog:` and would leak `"react": "catalog:"` into the
  published `devDependencies`. Always pack with pnpm first (the workflow does).
- **Token fallback:** if you ever need to publish without OIDC, generate a npmjs
  *granular automation* token (Account → Access Tokens), add it as the
  `NPM_TOKEN` repo secret, and set `NODE_AUTH_TOKEN: ${{ secrets.NPM_TOKEN }}` as
  `env` on the publish step. Keep `--provenance` (it still works with a token).
