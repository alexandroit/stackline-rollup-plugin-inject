# Security tooling review: 2026-12-18

The published inject runtime files remain byte-identical to upstream. The published manifest raises `@rollup/pluginutils` to `^5.6.1`, whose `picomatch ^4.0.4` requirement excludes picomatch 4.0.0-4.0.3 (CVE-2026-33671, CVE-2026-33672). CI uses Node 24.24.0, npm 11.19.1 and pnpm 11.22.0.

The whole workspace lock now reports no known vulnerabilities (`pnpm audit --audit-level low`):

- Overrides move glob to 14.0.9 (CVE-2026-137196, CVE-2026-144291), minimatch to 11.0.13 (CVE-2026-140006, CVE-2026-140008), cross-spawn to 7.1.2 (CVE-2026-137197, CVE-2026-137198) and css-what to 8.1.0 (CVE-2026-141399, CVE-2026-141400, CVE-2026-141401). rimraf 3 resolves glob 14.0.9: here it only reaches `glob.hasMagic`/`glob.sync` (del passes `glob: false`), which glob 14 keeps.
- The unpublished sibling workspaces leave glob 7/8: commonjs uses glob 14's named API, multi-entry uses tinyglobby instead of matched, and the node-resolve, pluginutils and typescript tests use @rollup/plugin-commonjs 26. One node-resolve fixture expectation follows commonjs 24's documented `browser: false` interop change. Their pre-existing snapshot failures are unchanged.
- The terser workspace uses terser 5.51.4 (CVE-2026-140012).

The deepmerge advisory (GHSA-gcqx-w48m-w2h4) named below was withdrawn on 2026-11-16, and the cached GHSA-g3hv-75wg-m249 is no longer reported.

## Previous review: 2026-11-04

The published inject runtime remains byte-identical to upstream. Its published dependency and development dependency minimums now match the tested build. CI uses Node 24.22.2, npm 11.19.1 and pnpm 11.22.0. The pnpm 8 lockfile was migrated and all compatible dependency resolutions refreshed across the upstream workspace.

The shared coverage tool uses NYC 18 to remove the vulnerable UUID dependency chain. The targeted glob 14/minimatch 11 overrides apply only to modern named-API consumers (NYC/test-exclude); older callable minimatch consumers retain compatible patched major versions. The inject coverage test uses AVA child processes because AVA 4 worker threads time out under NYC 18 on Node 24. Coverage exercises the real built plugin.

The unused sibling Terser workspace had a vulnerable serializer; it now uses serialize-javascript 7.1.3 and declares its required Node >=20. Its build, 19 runtime tests (including worker function serialization), and types are checked in CI. Inject runtime, type, coverage and packed consumer checks also run.

### Remaining advisory (2026-11-04)

The complete upstream workspace lock still includes deepmerge 4.3.1 through sibling node-resolve workspace trees. GHSA-gcqx-w48m-w2h4 is low severity, has no published upstream fix, and is absent from inject's installed dependency tree and published consumer. It is not suppressed or represented as fixed. The existing high-severity audit threshold is now enforced in CI; the complete audit report remains visible.

The only other raw advisory is cached GHSA-g3hv-75wg-m249 on minimatch 3.1.5/5.1.9. The reviewed upstream affected range was narrowed to >=7 on 2026-11-04; all actual affected modern versions in this workspace were updated to 11.0.4. No high or critical advisories remain in the whole lockfile.

Sources: https://github.com/advisories/GHSA-gcqx-w48m-w2h4 and https://github.com/advisories/GHSA-g3hv-75wg-m249.
