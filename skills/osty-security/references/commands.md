# osty command reference for the osty-security skill

This covers the commands the skill uses.
Flags use Go syntax, so `-json` and `--json` are the same flag, and `--help` on any command prints its flags and exits 0.
The complete reference is <https://osty.dev/docs/cli>.

## Exit codes

| Code | Meaning |
| --- | --- |
| 0 | Success, or `--help` |
| 1 | A check failed, a dependency was held or blocked, or a file could not be read |
| 2 | Usage error: unknown command, unknown flag or a missing required flag |

## Environment variables

| Variable | Default for | Commands |
| --- | --- | --- |
| `OSTY_EDGE_CACHE` | `--cache` | `osty verify`, `osty explain`, `osty airgap import` |
| `OSTY_POLICY_PATH` | `--policy` | `osty verify`, `osty explain` |
| `OSTY_SIGNING_KEY` | `--signing-key` | `osty stamp` |

## osty version

```bash
osty version
```

Prints `osty <version> (<go version>, <os>/<arch>)`.

## osty policy validate

```bash
osty policy validate .osty/policy.yaml
```

Takes one path and no flags.
Prints `valid osty.io/v1 FleetPolicy digest=sha256:<hex>` on success.

## osty verify

```bash
osty verify --lockfile package-lock.json --cache edge-cache.sqlite --policy .osty/policy.yaml --origin prod-ci --json
```

| Flag | Default | Meaning |
| --- | --- | --- |
| `--lockfile` | required | `package-lock.json`, `go.sum`, `go.mod`, `requirements.txt` or `uv.lock` |
| `--cache` | `$OSTY_EDGE_CACHE` | SQLite edge cache with signed verdicts |
| `--policy` | `$OSTY_POLICY_PATH` | Policy whose `blockVerdicts` and `proxyFailureMode` apply |
| `--origin` | `prod-ci` | `prod-ci` or `dev-laptop` |
| `--json` | false | Print the JSON report |

JSON fields: `path`, `format`, `total`, `allowed`, `quarantined`, `blocked`, `findings[]` (`ecosystem`, `name`, `version`, `decision`, `verdict`, `reasons`, `forensic_trace_uri`) and `parse_issues`.
Exit 1 when `quarantined` or `blocked` is above zero.

## osty explain

```bash
osty explain --package npm:left-pad@1.3.0 --cache edge-cache.sqlite --json
osty explain --lockfile package-lock.json --cache edge-cache.sqlite --json
osty explain --cve CVE-2024-5535 --cache edge-cache.sqlite --brain-public-key brain.pub.pem --json
```

| Flag | Default | Meaning |
| --- | --- | --- |
| `--package` | none | `<npm\|pypi\|go\|oci\|cargo\|maven>:<name>@<version>` |
| `--lockfile` | none | Explain every dependency in a lockfile |
| `--cve` | none | `CVE-` or `GHSA-` advisory key |
| `--cache` | `$OSTY_EDGE_CACHE` | Edge cache to read; required |
| `--policy` | `$OSTY_POLICY_PATH` | Policy applied to the explanation |
| `--origin` | `prod-ci` | `prod-ci` or `dev-laptop` |
| `--brain-public-key` | none | Re-verify cached bundle signatures |
| `--json` | false | Print the JSON evidence report |

Choose exactly one of `--package`, `--lockfile` and `--cve`.
Package JSON fields include `decision` (`ALLOW`, `HOLD_QUARANTINE` or `BLOCK`), `pull_decision`, `rule`, `matched_policy`, `reasons`, `policy`, `verdict`, `advisories` and `upgrade_transitions`.
Exit 1 when an explained package or lockfile is held or blocked; `--cve` exits 0 whenever it can report.

## osty stamp

```bash
osty stamp keygen --private-key stamp.pem --public-key stamp.pub.pem
osty stamp --artifact-digest sha256:<digest> --signing-key stamp.pem --out provenance.json
osty stamp --artifact-digest sha256:<digest> --signing-key stamp.pem --repo acme/api --commit-sha <sha> --ci-provider GITHUB_ACTIONS --ci-run-id 9137 --out provenance.json
osty stamp verify --attestation provenance.json --public-key stamp.pub.pem --artifact-digest sha256:<digest>
```

| Command | Flags |
| --- | --- |
| `osty stamp` | `--artifact-digest` (required), `--signing-key` (default `$OSTY_SIGNING_KEY`), `--out`, `--forge`, `--repo`, `--commit-sha`, `--ci-provider`, `--ci-run-id`, `--ci-run-url`, `--base-image-digest`, `--build-sbom-digest`, `--runtime-sbom-digest`, `--built-at`, `--deployed-at` |
| `osty stamp verify` | `--attestation` (required), `--public-key` (required, comma-separated), `--artifact-digest` |
| `osty stamp keygen` | `--private-key` (required), `--public-key` (required) |

`osty stamp` writes a JSON attestation whose base64 `statement` binds the digest, repository, commit and CI run.
`osty stamp verify` prints `verified provenance attestation` and the statement fields.

## osty airgap

```bash
osty airgap export --out osty-intel.tar.gz --brain-public-key brain.pub.pem --bundles bundles/ --json
osty airgap export --out osty-intel.tar.gz --brain-public-key brain.pub.pem --brain-url https://brain.example.com --signing-key courier.pem --json
osty airgap import --archive osty-intel.tar.gz --brain-public-key brain.pub.pem --verify-only --json
osty airgap import --archive osty-intel.tar.gz --brain-public-key brain.pub.pem --cache edge-cache.sqlite --json
```

| Command | Flags |
| --- | --- |
| `osty airgap export` | `--out` (required, must not exist), `--brain-public-key` (required), one of `--brain-url` or `--bundles`, `--namespace-batches`, `--after-sequence`, `--after-namespace-sequence`, `--signing-key`, `--signing-key-id`, `--json` |
| `osty airgap import` | `--archive` (required), `--brain-public-key` (required), `--cache` or `--verify-only`, `--manifest-public-key`, `--verdict-override-keys`, `--private-packages`, `--json` |

Export JSON fields: `path`, `archive_sha256`, `bundle_count`, `verdicts`, `advisories`, `manifest_signature`.
Import JSON fields: `archive`, `verify_only`, `verification` (the same summary), `cache` (`applied_sequences`, `skipped_sequences`, `verdicts`, `advisories`) and `prechecked_targets`.
