# Stackline changelog

## 1.0.6 - 2026-12-18

- The published dependency floor moves to `@rollup/pluginutils` ^5.6.1, which requires `picomatch` ^4.0.4 and so excludes picomatch 4.0.0-4.0.3 (CVE-2026-33671, CVE-2026-33672). The plugin's own runtime files are unchanged.
- Development dependencies moved to fixed releases: `cross-spawn` 7.1.2 (CVE-2026-137197, CVE-2026-137198), `css-what` 8.1.0 (CVE-2026-141399, CVE-2026-141400, CVE-2026-141401), `glob` 14.0.9 (CVE-2026-137196, CVE-2026-144291), `minimatch` 11.0.13 (CVE-2026-140006, CVE-2026-140008), `terser` 5.51.4 (CVE-2026-140012).
- The security review in `.stackline/SECURITY-TOOLCHAIN.md` documents the workspace changes; `pnpm audit` of the complete workspace reports no known vulnerabilities.
- CI and release builds run on the Node.js 24.24.0 security release (Node.js 22 and 26 lanes moved to 22.24.0 and 26.15.1 where tested).
- `npm audit` of the development install reports 0 vulnerabilities.

## 1.0.5 - 2026-11-04

- Make npm select the Stackline README by giving upstream documentation a distinct filename.
- Check the README selected by the actual npm publication parser before release.

## 1.0.4 - 2026-11-04

- Publish the Stackline README with the correct package version.
- Preserve the original upstream README separately; runtime files remain unchanged.
- Verify the README inside the exact npm artifact before publication.

## 1.0.3 - 2026-11-04

- Refresh the tested Rollup toolchain and publish matching dependency metadata while preserving the upstream runtime payload.
- Use patched Node.js, npm and pnpm, and refresh the workspace lockfile with current compatible security fixes.

## 1.0.0

- Adopt maintenance from `@rollup/plugin-inject@5.0.5` with preserved source history and license.
- Maintenance adoption with preserved runtime payload. No runtime defect correction is claimed. Reports remain visible for subsequent targeted reproduction.
- Add tested, reproducible artifact publication with npm provenance and immutable release evidence.
