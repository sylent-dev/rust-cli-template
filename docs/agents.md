# Facts for the agents

The facts of this project that the shared review agents read: their method and the rules of each ecosystem live in [claude-skills](https://github.com/sylent-dev/claude-skills), installed in `~/.claude/agents/` and `~/.claude/agent-references/`. One `##` section per topic: an agent runs `grep -n '^## ' docs/agents.md`, then reads only its sections, and applies its generic rule when one is missing. When a fact here contradicts a rule of an ecosystem file, this file wins.

A fact already written elsewhere is referred to, not copied. Sections read so far: `dependency-reviewer` reads Project, Stack, Reviewed files, Read when and Dependencies; `code-reviewer` reads Project, Stack, Reviewed files, Read when and Code review.

The template writes the facts it knows; a new project fills in what is in angle brackets at its setup, and adds each fact as soon as it is true (a dependency that touches the system, versions that must move together).

## Project

<!-- What the application does, for whom, how it is released, and what is at stake (an external service whose rules it must not break, the user's files it writes, what installs code on the user's machine). For example: « Counts the lines of the files given on the command line. Released as archives for Linux, Windows and macOS. » -->

## Stack

- Type: command-line application, released as an executable per system (`CLAUDE.md`, Releases).
- Languages: Rust.
- Dependency ecosystems: `cargo`, `rust-toolchain`, `github-actions` (`.github/dependabot.yml`).

## Reviewed files

`src/` (with its tests), `build.rs` if any, `Cargo.toml`, `rust-toolchain.toml`, `clippy.toml`, `deny.toml`, `about.toml`, `about.hbs`, `.github/` (`CLAUDE.md`, Code review).

## Code review

- Checks: `cargo clippy --workspace --all-targets --all-features -- -D warnings` and `cargo test --workspace --all-features`.
- Critical code: <what a quiet mistake would cost most, named with its modules>; in every project, the guardrails of an external service, the matching of outside data and what installs code on the user's machine (`CLAUDE.md`, Code review).
- The recorded numbers of the ignored tests of measures, and the files a tool of the project generates, stay the same in a refactoring.

## Read when

- A version upgrade set aside, or one to note for later: `backlog.md`.
- The libraries and why each one is there: `docs/technical-choices.md`.
- <An external service the application calls: its note, `docs/<service>-usage.md`.>

## Dependencies

- Manifests: `Cargo.toml` at the root, with `Cargo.lock`. `rust-toolchain.toml` pins the Rust that builds the checks and the releases (Dependabot proposes the next one); `rust-version` is the minimum (`CLAUDE.md`, Development).
- CI (`.github/workflows/ci.yml`): format, Clippy and tests on Linux, and a build with the minimum Rust version; skipped when only Markdown files and `docs/` change. Nothing runs on Windows or macOS there.
- Release workflow (`.github/workflows/release.yml`): on a pull request that changes `Cargo.toml`, `Cargo.lock`, `rust-toolchain.toml`, `deny.toml`, `about.toml`, `about.hbs` or the workflow itself, it checks the advisories and the licenses (`cargo deny --locked check advisories licenses`, `cargo about`) and builds the four archives (Linux musl, macOS x86_64 and aarch64, Windows): read its result too, above all for a crate of one system.
- Advisories workflow (`.github/workflows/advisories.yml`): `cargo deny --locked check advisories` every day, not on the pull requests.
- Licenses: `deny.toml` (each license one the application may ship under `MIT OR Apache-2.0`), with `accepted` of `about.toml` kept the same.
- Actions: each one pinned to a commit with its version in a comment; `.github/scripts/pinned-actions.sh`, run by the CI, fails on a tag or a branch.
- Move together: <the crates that share one version, as the comments of `Cargo.toml` say; none in the template>. The comments of `Cargo.toml` are the source.
- Sensitive, and their check by hand: <the crates that touch the system (the terminal, the clipboard, the files, the network), with the check to run; none in the template>.
- Must stay off: <the features that must never be turned on, and why; none in the template>.
