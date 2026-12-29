# Contributor guidance

Start with the [user guide](README.md) and [project context](CONTEXT.md). Identify the mapping, backend and platform affected before editing. Keep unrelated settings, local device profiles and packaging files intact.

## Verification

<!-- MAINTENANCE
Extend the shared checks when behavior changes across platforms. Keep a single-device regression with the relevant backend tests.
-->

For Rust changes, follow the [CI prerequisites](.github/workflows/ci.yml), then run `cargo build --verbose` and `cargo test --verbose` from the repository root. Report the platform and any skipped hardware paths. For a mapping change, check both press and release behavior in a controlled test target.

Documentation changes need a link and example review. Publishing packages, changing system permissions and deploying the website are separate operations and require explicit approval.
