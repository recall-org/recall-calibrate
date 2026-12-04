# recall-calibrate

This repository contains the standalone Recall extension for agent configuration advice.
Core Recall owns the index, storage, synchronization, and migrations.
Consume Recall through its public CLI JSON/JSONL protocol.
Do not read recall.db or depend on Recall Rust internals.
Keep machine output on stdout and diagnostics on stderr.
Preserve THIRD_PARTY_NOTICES and its attribution.
Do not add code comments or documentation comments.

Before a push, run these gates:

```sh
cargo audit --file Cargo.lock
cargo fmt --all -- --check
cargo clippy --all-targets --locked -- -D warnings
cargo test --locked
cargo run --locked -- --recall-extension-manifest
cargo run --locked -- --help
```

The manifest must declare name `calibrate`, protocol `2`, a valid `min_recall`, and the package version.
Keep Cargo.lock tracked and use locked builds.
Cargo.toml is the version source.
Use SemVer 2.0.0 with `-alpha.N`, `-beta.N`, or `-rc.N` for prereleases.
A release requires separate authorization.
Before a release, increase the version above the latest version in the extension catalog.
Version `0.2.0` is already published in the catalog. Do not publish it again from this repository.
The release workflow accepts `v<version>` tags and builds four platform archives.
It uses the local GITHUB_TOKEN and never writes to another repository.
The catalog-sync.yml workflow in recall-org/extensions imports published releases.
Do not modify a published tag or replace published assets.
