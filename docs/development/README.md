# Orbit Auth RBAC: development

The package declares Python `>=3.11,<3.15` support. Confirm actual per-version hosted CI results
before claiming that the full range has been exercised.

## Local checks

Use an environment with the required Orbit Auth and Core dependencies available, then run:

```bash
python -m pip install -e '.[dev]'
pip-audit --skip-editable --progress-spinner off
pytest
ruff check src tests
ruff format --check src tests
mypy
```

The tests need no database, network service, or external identity provider. They cover exact grant
union, default denial, immutable policy snapshots, role subject validation, identifier/cardinality
bounds, sanitized errors, and membership checks that avoid unnecessary permission materialization.

## Contract changes

Preserve the separation between authenticated identity and permission evaluation. When changing role
or permission identifier rules, check compatibility with `orbit-auth` roles and add tests for
boundary lengths, invalid characters, mutation of source mappings after construction, and unknown
roles. Document any change to grant semantics, exception codes, role cardinality, or policy lifecycle
in the README and architecture/security guides.

Report exact Python/tool versions and test results. Local tests verify this evaluator's behavior;
they do not verify upstream role provenance or application authorization policy.

## Release readiness

Artifact creation, installation from a built artifact, publication controls, and release provenance
are separate checks. A successful local build establishes artifact creation only.

Before a first release:

- Update the project version and move the shipped changes from `Unreleased` into a dated changelog
  entry. Review `requires-python`, dependency bounds, license metadata, and the packaged README.
- Require the hosted Python 3.11–3.14 matrix, including dependency audit and wheel/source builds, on
  the exact commit intended for release.
- Install and exercise the wheel and source distribution in clean environments against released
  Orbit Auth and Core dependencies, and inspect each artifact's metadata and file contents.
- Add and review a protected publishing workflow that records build provenance and uses short-lived
  credentials, such as trusted publishing with OIDC where the registry supports it. Verify registry
  ownership and release permissions before enabling publication.

Until those gates and the publishing workflow are in place, do not publish this package from a local
checkout or describe it as a published release.

Hosted CI installs each built archive into a separate temporary target without resolving
dependencies and verifies imports from both targets. This covers packaging and import boundaries;
application route protection and authorization-policy review remain responsibilities of the
integrating application.
