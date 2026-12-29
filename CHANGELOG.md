# Changelog

Notable user-facing changes are recorded here.

## Unreleased

- Remove current distribution and release-status wording from the public overview.
### Documentation

- Remove current publication-status statements from the development guide.

- Correct `PermissionAuthorizer` documentation to describe explicit role inheritance.
- Install the built wheel and source distribution into isolated targets and import the installed
  package in CI.
- Remove checkout-specific installation instructions from public documentation.
- Add exact permission checks for trusted role subjects, with bounded acyclic role inheritance and
  optional subject-to-resource attribute bindings.
- Deny anonymous subjects, unknown roles, and missing or mismatched attributes; expose a generic
  structured `PermissionDenied` error without permission or grant details.
- Enforce configured limits while iterating custom policy and resource mappings, even when their
  reported lengths are inaccurate.
- Remove stale local test, lint, type-check, audit, and build results from project documentation.
