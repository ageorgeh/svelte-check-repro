# svelte-check project references repro

Minimal repro for `svelte-check` with TypeScript project references in a monorepo-style setup.

## Structure

- `app/` is a Svelte package with its own `tsconfig.json` and `svelte.config.js`
- `t/` is a referenced workspace package with its own `tsconfig.json` and `svelte.config.js`
- `app/tsconfig.json` references `../t/tsconfig.json`
- `app/src/App.svelte` imports from `t` via the workspace package name
- neither project disables emit

`app/src/App.svelte` intentionally contains a real TypeScript error:

```ts
Text.hi;
```

That line is there so all check modes should at least report one normal diagnostic from the Svelte file itself.

## Versions

- `svelte-check@4.4.8`
- `svelte@5.55.5`
- `typescript@6.0.3`
- `@typescript/native-preview@7.0.0-dev.20260511.1`

## Scripts

```bash
pnpm install
pnpm run clean
pnpm run check
pnpm run check:tsgo:tsconfig
pnpm run check:tsgo:workspace
```

## Patch

This repo uses pnpm's native patch support:

- `patches/svelte-check@4.4.8.patch`
- `package.json` `pnpm.patchedDependencies`

The patch makes the `--tsgo --incremental` path use TypeScript build mode when the generated overlay tsconfig has project references. It also writes generated overlay tsconfigs for referenced projects so their declaration output and `.tsbuildinfo` files go under the hidden `svelte-check` cache instead of the referenced package's real `dist/`.

## Expected

All three commands should report the same real TypeScript error from `app/src/App.svelte`.

`--tsgo --incremental` should not change project-reference correctness compared to regular `svelte-check`.

## Original Actual

### `pnpm run check`

Reports the expected Svelte/TypeScript error from `app/src/App.svelte`:

```text
Property 'hi' does not exist on type '{ new (data?: string | undefined): Text; prototype: Text; }'.
```

### `pnpm run check:tsgo:tsconfig`

Reports `0 errors and 0 warnings`.

This is incorrect because it misses the intentional `Text.hi` error in `app/src/App.svelte`.

### `pnpm run check:tsgo:workspace`

Reports the real `Text.hi` error, but also fails on the project reference with TS6305 output errors:

```text
Output file '.../t/dist/src/index.d.ts' has not been built from source file '.../t/src/index.ts'
```

## Patched Actual

Both `pnpm run check:tsgo:tsconfig` and `pnpm run check:tsgo:workspace` report only the real `Text.hi` error.

Referenced project output is written under the hidden cache, for example:

```text
.svelte-check/references/t-*/dist/index.d.ts
.svelte-check/references/t-*/tsconfig.tsbuildinfo
```
