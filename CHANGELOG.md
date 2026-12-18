# Changelog

## 1.0.6 - 2026-12-18

- Development and build dependencies moved to fixed releases: `cross-spawn` 7.1.2 (CVE-2026-137197, CVE-2026-137198), `glob` 14.0.9 (CVE-2026-137196), `minimatch` 11.0.18 (CVE-2026-140006, CVE-2026-140008).
- CI and release builds run on the Node.js 24.24.0 security release (Node.js 22 and 26 lanes moved to 22.24.0 and 26.15.1 where tested).
- `npm audit` of the development install reports 0 vulnerabilities (previously 7).

## 1.0.5 - 2026-11-04

- Correct the current package version and installation examples in the published README.
- Reject stale README version claims in the packed artifact before npm publication.

## 1.0.4 - 2026-11-04

- Update development dependency overrides for current security fixes.
- Use patched Node.js tooling and validate release metadata against the package manifest.

## [1.0.1] - 2026-09-28

- Organize package documentation, preserve API and migration examples, and add Stackline community links.
- Improve package discovery keywords with precise domain terms and `stackline`.
- Pin GitHub Actions release tooling and require an explicit missing-version response before publication.


All notable changes to `@stackline/dev-null` are documented here.

## 1.0.0

- Preserve the callable `dev-null@0.1.1` writable sink and asynchronous timer boundary.
- Preserve all Node `Writable` options, backpressure, lifecycle events, and errors.
- Add native ESM with default, `devNull`, and `DevNull` exports.
- Add first-party TypeScript declarations compatible with TypeScript 3.9 and newer.
- Add differential, object-mode, backpressure, abort, error, packed-install, and runtime-matrix tests.
- Add an explicit package allowlist, CI, CodeQL, SBOM and checksum release gates, security policy, provenance audit, and public documentation.
