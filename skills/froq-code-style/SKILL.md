---
name: froq-code-style
description: froQ's coding conventions for JavaScript and TypeScript. Use when writing or reviewing code, adding a type, splitting a file, writing tests, or touching catalogs and releases. Tool config files (oxlint/oxfmt, Nuxt, UnoCSS) live in froq-stack. One-time repo scaffolding lives in froq-create-repo.
license: MIT
metadata:
  author: froQ
  version: "0.3.0"
  source: Hand-written. https://github.com/0froq/skills-pack
---

# froq-code-style

How code reads inside a froQ repo. Covers practices inside source files and
package-level conventions (scripts, catalogs, releases). Does not cover tool
config file shapes (`froq-stack`) or one-time scaffolding files
(`froq-create-repo`).

## Coding Practices

### Code Organization

- **Single responsibility.** Each source file has a clear, focused scope
- **Split large files.** Break files when they grow or take on extra concerns
- **Type separation.** Keep types and interfaces in `types.ts` or `types/*.ts`
- **Constants extraction.** Move constants to a dedicated `constants.ts`

### Runtime Environment

- Prefer isomorphic code that runs in Node, browser, and workers
- When code is environment-specific, mark it at the top of the file:

```ts
// @env node
// @env browser
```

### Explicitness

Explicit, traceable code over implicit magic. A reader (human or agent)
should follow where every name comes from without running tooling.

- **Explicit imports everywhere.** No auto-import reliance: call custom
  composables/utils through real `import` statements, not framework runtime
  resolution. Framework conventions (`composables/`, `components/`
  directories) still apply, but importing is explicit.
- **No path aliases.** Use relative imports (`./foo`, `../bar`). Do not add
  `paths` mappings or `@/`/`~/` aliases. Workspace package-name aliases
  inside a monorepo (`@myorg/core`) are fine. Those are package names, not
  path aliases.

### TypeScript

- **Explicit return types** when possible
- **Extract complex inline types** into `type`/`interface` declarations

### Comments

- Code should be self-explanatory. Comments explain "why", not "how"

### Testing (Vitest)

- Test first. Write the failing test, watch it fail for the right reason, then
  make it pass. It applies to fixes too: the regression test exists before the
  fix does, or it is a test written to match code that is already there.
- Test files: `foo.ts` → `foo.test.ts`, same directory
- `describe`/`it` API, not `test`
- `toMatchSnapshot` for complex outputs, `toMatchFileSnapshot` with explicit
  path for language-specific snapshots

---

## Package Conventions

### Commands

`vp` (vite-plus) is the toolchain shell in a repo that has migrated to it.
Other repos use the `@antfu/ni` commands (`ni`, `nr`, `nu`, `nun`, `nci`,
`nlx`). pnpm is the package manager underneath either way.

### Checking npm package versions

Use [`fast-npm-meta`](https://github.com/antfu/fast-npm-meta) instead of
`npm view`. It makes one metadata call instead of pulling the full registry
payload:

```bash
nlx fast-npm-meta version vite              # latest version
nlx fast-npm-meta version "nuxt@^3.5"       # range-aware
nlx fast-npm-meta version vite nuxt vue     # multiple at once
```

### Knip

Do not add [Knip](https://knip.dev) unless the repo already uses it or
froQ explicitly asks. "Not mentioned" means do not add it. When a repo
already has Knip, keep it in `check`. Fix reports by deleting. Use
`ignoreDependencies` only for tools invoked outside package.json scripts.

### The `check` gate

Every repo exposes one `check` script as the aggregate gate: lint +
format check + typecheck, plus any extra checks the repo already
includes. Do not add Knip or tests to `check` unless that repo already
runs them there, or froQ asks. A separate `test` script stays
separate. Run `check` before committing. Do not commit on a failing
`check`. Fix the cause, not the rule.

### Git hooks

Pre-commit runs lint and format on staged files. The tool varies per repo,
`vp staged` or `lint-staged`. The rule does not.

### TypeScript config

```json
{
  "compilerOptions": {
    "target": "ESNext", "module": "ESNext", "moduleResolution": "bundler",
    "strict": true, "esModuleInterop": true, "skipLibCheck": true,
    "resolveJsonModule": true, "isolatedModules": true, "noEmit": true
  }
}
```

No `paths`, no `baseUrl` aliases.

### pnpm catalogs

Named catalogs in `pnpm-workspace.yaml` for version management:

| Catalog | Purpose |
|---------|---------|
| `prod` | Production dependencies |
| `inlined` | Bundler-inlined dependencies |
| `dev` | Dev tools (linter, bundler, testing) |
| `frontend` | Frontend libraries |

Never the default catalog. Names adjust per project.

## Boundaries

- No auto-import reliance in business code (see Explicitness)
- No path aliases
- No `any` unless justified in a comment
- No committing with a failing `check`

## Hand-offs

- Tool config files (oxlint/oxfmt, Nuxt, UnoCSS, catalog YAML): `froq-stack`
- One-time repo files (.gitignore, GHA workflows, base package.json):
  `froq-create-repo` → `references/setting-up.md`
- Repo creation decision flow: `froq-create-repo`
- Cloudflare deploy specifics: `froq-web-app`

## References

| Topic | Description | Reference |
|-------|-------------|-----------|
| pnpm Catalog | Named catalogs, protocol, migration | [pnpm-catalog](references/pnpm-catalog.md) |
| Release Workflow | changelogithub, tags, OIDC publishing | [release-workflow](references/release-workflow.md) |
| App Development | Vue/Nuxt/UnoCSS conventions | [app-development](references/app-development.md) |
| Monorepo | Workspaces, package naming, build order | [monorepo](references/monorepo.md) |
| Library Development | tsdown, pure ESM, exports | [library-development](references/library-development.md) |
