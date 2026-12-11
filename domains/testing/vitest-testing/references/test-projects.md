# Test Projects

Apply this reference when one repository needs more than one test configuration — a monorepo, a Node suite beside a browser suite, or fast and slow tiers with different isolation.

Verified against Vitest 4.1.10 — <https://vitest.dev/guide/projects>

## Projects Replaced Three Mechanisms

`test.projects` is the single way to run several configurations in one process. It replaced the v3 `workspace` option **and** the separate `vitest.workspace.ts` file, and it is also the replacement for `poolMatchGlobs` and `environmentMatchGlobs`, which were removed with no like-for-like option.

A project list accepts glob patterns, paths to config files, and inline configuration objects, and `!` negates an entry. Nested layouts use bracket syntax — `packages/!(business)` includes a parent's subfolders while excluding the parent itself.

**Guidelines:**

- MUST express per-glob environment or pool differences as projects; the matching options that once did this no longer exist.
- MUST NOT keep a `vitest.workspace.ts` file on v4; it is not read.

## Node and Browser Projects

For a suite with Node tests under `tests/unit/` and browser tests under `tests/browser/`, only the browser project needs Playwright in `vitest.config.ts`.

```ts
import { playwright } from "@vitest/browser-playwright";
import { defineConfig } from "vitest/config";

export default defineConfig({
  test: {
    projects: [
      {
        test: {
          name: "unit",
          environment: "node",
          include: ["tests/unit/**/*.test.ts"],
        },
      },
      {
        test: {
          name: "browser",
          include: ["tests/browser/**/*.test.ts"],
          browser: {
            enabled: true,
            provider: playwright(),
            instances: [{ browser: "chromium" }],
          },
        },
      },
    ],
  },
});
```

**Guidelines:**

- MUST adapt the patterns to the suite so every existing Node test still runs in Node and each browser test runs only in the browser project. For shared setup files or aliases, see [Inheritance Is Off by Default](#inheritance-is-off-by-default).

## Naming Rules

A file used as a project config must be named `vitest.config.*`, `vite.config.*`, or the `vitest.<name>.config.*` / `vite.<name>.config.*` form where `<name>` is letters, digits, underscores, or hyphens. A file outside those patterns is not picked up.

Every project must have a unique `name`; duplicates are an error, not a warning. `--project` filters by that name and is repeatable.

**Guidelines:**

- MUST give every project an explicit, unique `name`, since it is what `--project` and the reporters address.
- MUST name a project config file to match the required patterns, or it is silently not a project.

## Inheritance Is Off by Default

A project does **not** inherit the root config. This surprises people: shared aliases, setup files, and environment settings are absent from every project until asked for.

Two ways to opt in — `extends: true` on the project entry, or `mergeConfig` composing a shared base explicitly. And the root config is not itself treated as a project unless it appears in the list.

**Guidelines:**

- MUST set `extends: true`, or compose with `mergeConfig`, on any project that needs root-level plugins, aliases, or setup files.
- MUST include the root config in the project list if it should run as a project. Explicit inline projects can also select its former tests.

## Process-Wide Options

Some options configure the whole run and are therefore illegal inside a project: `coverage`, `reporters`, and `resolveSnapshotPath`. Coverage is collected once across everything; reporters format one run.

**Guidelines:**

- MUST configure `coverage`, `reporters`, and `resolveSnapshotPath` at the root only.
- SHOULD keep per-project configuration to what genuinely differs — environment, pool, isolation, setup files, timeouts — rather than duplicating the root.

## What Projects Are Actually For

Integration tests that share a database can use a project with `fileParallelism: false`. Tests that provably clean up after themselves can use `isolate: false` in their project.

**Guidelines:**

- SHOULD split by what the tests need from the runner — environment, isolation, timeout — rather than by directory alone.
- SHOULD scope a risky performance setting to one project instead of applying it globally.
