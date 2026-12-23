# Changelog

Notable user-facing changes are recorded here.

## Unreleased

- Add exact permission checks for trusted role subjects, with bounded acyclic role inheritance and
  optional subject-to-resource attribute bindings.
- Deny anonymous subjects, unknown roles, and missing or mismatched attributes; expose a generic
  structured `PermissionDenied` error without permission or grant details.
