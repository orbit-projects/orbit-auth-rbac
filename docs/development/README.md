# Orbit Auth RBAC: development

The package declares Python `>=3.11,<3.15` support. Confirm actual per-version hosted CI results
before claiming that the full range has been exercised.

## Local checks

In a workspace checkout, install the sibling capability followed by this package's development
tools:

```bash
python -m pip install -e ../orbit-auth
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

This package is an unpublished `0.1.0` alpha candidate. The upstream repository has no version tag
or GitHub release, and its CI workflow builds artifacts but has no package-publishing job. A
successful `python -m build` therefore verifies artifact creation only; it does not verify
installation from a built artifact or release provenance.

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

The current local quality matrix passes on CPython 3.11, 3.12, 3.13, and 3.14: all 20 tests, Ruff
lint and format checks, strict mypy, dependency audits, and wheel/sdist builds pass on each
interpreter. Editable Core and Auth distributions are skipped by pip-audit and are audited in their
own repositories. Hosted CI also installs each built archive into a separate temporary target
without resolving dependencies and verifies imports from both targets. This covers deterministic
policy evaluation only; application route protection and authorization-policy review remain
responsibilities of the integrating application.
