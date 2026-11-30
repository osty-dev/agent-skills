---
name: osty-security
description: Use the osty CLI to gate dependencies before they install, write and validate .osty/policy.yaml, explain offline why a package or CVE is allowed, held or blocked, sign and verify Ed25519 CI provenance with osty stamp, and move signed intelligence into air-gapped networks with osty airgap export and import. Use when a task adds, upgrades or audits npm, PyPI or Go dependencies, touches a lockfile, asks whether a package or CVE is safe, sets up CI supply-chain gates or provenance, or edits .osty/policy.yaml.
---

# Osty security

Osty (osty.dev) is a pre-install supply-chain firewall, runtime lineage, upgrade intelligence, and policy-governed fleet remediation platform for cloud-native software fleets.
This skill drives its Apache 2.0 `osty` CLI.
Every command below exists in the released binary; run `osty <command> --help` to see its flags.

## Ground rules

- Exit codes are the contract: 0 success, 1 a check failed or a dependency is held or blocked, 2 usage error.
- Results go to stdout and errors go to stderr as `osty <command>: <error>`, so `--json` output stays parseable.
- Flags come before positional arguments, and `-json` and `--json` are the same flag.
- `osty verify` and `osty explain` read only a local SQLite edge cache, never call the network, and fail closed when a verdict is missing.
- Never weaken `.osty/policy.yaml` or delete a lockfile entry to make a gate pass; report the blocked package and its reasons instead.
- Never print, commit or upload a private key such as `stamp.pem`.

## 1. Verify dependencies before install

Run the gate after any change to a lockfile and before `npm install`, `pip install` or `go mod download` in CI.
It reads `package-lock.json`, `go.sum`, `go.mod`, `requirements.txt` and `uv.lock`.

```bash
osty verify --lockfile package-lock.json --cache edge-cache.sqlite --policy .osty/policy.yaml --json
```

`OSTY_EDGE_CACHE` and `OSTY_POLICY_PATH` set the defaults for `--cache` and `--policy`.
`--origin dev-laptop` applies the policy's `proxyFailureMode.devLaptop` instead of `prodCI`.

Read the JSON report like this:

- `blocked` and `quarantined` are counts, and any non-zero value means exit 1.
- `findings` lists only held or blocked packages, each with `decision`, `verdict` and `reasons`.
- `PULL_DECISION_BLOCK_MALICIOUS` with `SUPPLY_CHAIN_VERDICT_CONFIRMED_MALICIOUS` is a confirmed malicious package: remove or downgrade it, never allowlist it.
- `PULL_DECISION_QUARANTINE_HOLD` with `SUPPLY_CHAIN_VERDICT_UNSPECIFIED` means no signed verdict is cached yet: import fresh intelligence (section 5) and run the gate again.

## 2. Author and validate the policy

`.osty/policy.yaml` is one strict YAML document with `apiVersion: osty.io/v1` and `kind: FleetPolicy`.
The sections `supplyChain`, `cadence`, `ciGovernor`, `autonomy`, `patchVerifier` and `killSwitch` are required, and `releaseGates` is optional.
Unknown keys, quoted booleans and a second document are rejected.
LLM-generated code edits are capped at `VERIFIED_PR`, so `patchVerifier.agenticMigrationMaxAutonomy` cannot be higher.
Start from [references/policy-example.yaml](references/policy-example.yaml) and validate every edit:

```bash
osty policy validate .osty/policy.yaml
```

A valid file prints `valid osty.io/v1 FleetPolicy digest=sha256:<hex>` and exits 0.
An invalid file lists every issue by key path and exits 1; fix each path it names.

## 3. Explain a decision offline

Use `osty explain` to answer "why is this package blocked?" or "does this CVE affect us?" from signed evidence only.
Choose exactly one of `--package`, `--lockfile` or `--cve`.

```bash
osty explain --package npm:left-pad@1.3.0 --cache edge-cache.sqlite --json
osty explain --lockfile package-lock.json --cache edge-cache.sqlite --policy .osty/policy.yaml
osty explain --cve CVE-2024-5535 --cache edge-cache.sqlite
```

Package references are `<npm|pypi|go|oci|cargo|maven>:<name>@<version>`.
The JSON report carries `decision` (`ALLOW`, `HOLD_QUARANTINE` or `BLOCK`), the `rule` and `matched_policy` that decided it, the signed `verdict` with its `behavioral_delta` and `forensic_trace_uri`, the signed bundle it came from, and any `advisories` with their `fixed_version` and distro `backport_status`.
Add `--brain-public-key brain.pub.pem` to re-verify the cached bundle signature, which sets `signature_verification` to `VERIFIED`.
When no signed advisory is cached, Osty says so and makes no claim; do not treat that as "not affected".

## 4. Sign and verify CI provenance

`osty stamp` signs an Ed25519 attestation that binds an artifact digest to its repository, commit and CI run.
In GitHub Actions and CircleCI it reads those from the environment; elsewhere pass `--repo`, `--commit-sha`, `--ci-provider` and `--ci-run-id`.

```bash
osty stamp keygen --private-key stamp.pem --public-key stamp.pub.pem
osty stamp --artifact-digest sha256:<digest> --signing-key stamp.pem --out provenance.json
osty stamp verify --attestation provenance.json --public-key stamp.pub.pem --artifact-digest sha256:<digest>
```

`OSTY_SIGNING_KEY` sets the default for `--signing-key`.
Compute the digest from the exact bytes you ship, for example `sha256:$(sha256sum dist/app.tgz | cut -d' ' -f1)`.
`osty stamp verify` prints `verified provenance attestation` and exits 0, or exits 1 when the signature, key or digest does not match.

## 5. Move intelligence into an air gap

`osty airgap export` packs signed intelligence bundles into one archive on a connected host.
`osty airgap import` checks every bundle signature, the chain and verdict downgrades before it writes anything.

```bash
osty airgap export --out osty-intel.tar.gz --brain-public-key brain.pub.pem --bundles bundles/ --signing-key courier.pem --json
osty airgap import --archive osty-intel.tar.gz --brain-public-key brain.pub.pem --manifest-public-key courier.pub.pem --verify-only --json
osty airgap import --archive osty-intel.tar.gz --brain-public-key brain.pub.pem --manifest-public-key courier.pub.pem --cache edge-cache.sqlite --json
```

Use `--brain-url <url>` instead of `--bundles` to stream from a live `osty-brain`.
The import report's `verification.verdicts` counts the verdicts the archive carries, and `cache.verdicts` counts what it wrote.
Run `--verify-only` first on any archive that crossed a trust boundary.

## In GitHub Actions

Use `osty-dev/osty-action@v1`; it runs `osty policy validate`, `osty airgap import`, `osty verify` and `osty stamp` with the same flags and writes a job summary.

## References

- [references/commands.md](references/commands.md): every command, flag, environment variable, exit code and JSON field this skill uses.
- [references/policy-example.yaml](references/policy-example.yaml): a complete policy that passes `osty policy validate`.
- <https://osty.dev/docs/cli> and <https://osty.dev/docs/policy>: the full CLI and policy references.
- <https://osty.dev/llms.txt>: the machine-readable index of Osty's documentation.
