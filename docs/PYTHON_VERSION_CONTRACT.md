# Installed Python wheel version contract

Use this reusable check for distributions that explicitly promise a top-level
`__version__` matching installed package metadata. Distribution names and import
names are explicit; hyphen-to-underscore guessing is not an authority mapping.

Prefer a single source of version truth (build-system-supported static or dynamic
metadata). The check remains useful even with single-sourcing because it tests
what is actually installed, not merely a source constant.

In a credentialless CI job, build a wheel from the exact reviewed revision, then
install it into a fresh isolated environment. From outside the source checkout,
run the installed-wheel contract against the known distribution/import pair:

```sh
/path/to/clean-venv/bin/python -I -B /path/to/scripts/python_version_contract.py example-pkg example_pkg
```

The gate verifies installed distribution metadata, membership of the import
origin in the wheel's RECORD, containment under the distribution root, and
exact runtime-version equality. Unknown metadata, an editable installation
without RECORD, missing runtime version, an out-of-record import or a shadowed
checkout all fail. Exit 0 means this specific contract passed; 1 means a contract
failure; 2 means an internal error or invalid CLI usage.

The check imports the target package, so use only in a credentialless, isolated
environment intended to run the reviewed package. It does not prove dependency
security, whole-wheel integrity, attestation identity, publication, deployment
or runtime service health. Preserve all existing release and security gates.

For packages with a different runtime version policy, namespace packages, or
nonstandard import layouts, adopt an explicit reviewed contract rather than
silently bypassing this check.

Reference: [PyPA single-sourcing the project version](https://packaging.python.org/en/latest/guides/single-sourcing-package-version/).
