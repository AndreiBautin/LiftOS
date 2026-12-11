# Security maintenance

The December 2026 refresh keeps React Router on v7 and Vitest/coverage on v4.
ESLint and TypeScript ESLint stay on their existing major versions. The registry
audit is a separate check from `pnpm verify`; both must pass before shipping.

`pnpm-workspace.yaml` records patched transitive floors rather than accepting an
old lockfile merely because its manifest ranges have not changed:

- cross-spawn 7.1.1 fixes all three reported Windows spawning advisories.
- fast-uri 3.1.9 and terser 5.51.3 are patch/minor floors within the versions
  already used by the tooling.
- Workbox 7.4.1 still requests glob 11. Its scoped glob 14.0.6 override fixes
  cancellation and brace-containing path/ignore handling. It is exercised by
  the real normal and demo PWA builds, including generated service workers.
- Workbox's older Rollup terser plugin requests serialize-javascript 6. The
  parent-scoped 7.1.3 override fixes its serialization advisory. The production
  minification/PWA build is the integration check for this major-version change.

The glob and serializer overrides deliberately cross their parents' old ranges.
Remove each when an upstream compatible release includes the patched range;
do not remove it only to make the dependency tree look simpler. These packages
run in build tooling, not in the app's IndexedDB or workout domain.

Use `pnpm install --frozen-lockfile`, `pnpm audit`, and `pnpm verify`. CI also
builds the synthetic demo configuration. No third-party exploit payloads are
copied into tests: the actual app, linter and generated-worker builds exercise
the dependency integration, while the registry audit checks known versions.
Physical phone update acceptance remains separate from a successful Pages run.
