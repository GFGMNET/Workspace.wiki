# Known security issues

All known security issues and their status: **fixed** (with the version), **open — being fixed**, or **not fixed** (the issue says why, e.g. the app doesn't use the weak part).
Security holes are closed as soon as possible, with an urgent fix version if needed.

**[→ All security issues on GitHub](https://github.com/GFGMNET/Workspace/issues?q=is%3Aissue+label%3Asecurity)**

## The list

<!-- list:start -->
| Issue | Reported | Status | What happened |
|---|---|---|---|
| [Security: cookie 0.18.2 → 0.18.3 (RUSTSEC-2026-0594)](https://github.com/GFGMNET/Workspace/issues/107) | 2026-11-24 | fixed (v1.0 (Rust)) | Found by the Rust security check after #106: cookie 0.18.2 (used by Tauri/wry) — private cookie nonces can repeat in processes that fork (RUSTSEC-2026-0594). |
| [Security: url 2.5.8 → 2.5.9 (RUSTSEC-2026-0592)](https://github.com/GFGMNET/Workspace/issues/106) | 2026-11-24 | fixed (v1.0 (Rust)) | The Rust security check (cargo-deny) has failed since 2026-11-23: url 2.5.8 has a known problem (stack overflow in Url::origin() with many nested blob: addre… |
| [Rust security check found a problem (2026-11-23)](https://github.com/GFGMNET/Workspace/issues/103) | 2026-11-23 | fixed | The weekly cargo-deny check failed: https://github.com/GFGMNET/Workspace/actions/runs/45204028304 — usually a crate with a known vulnerability that needs an … |
| [Dependabot: glib 0.18.5 (GHSA-wrw7-89jp-8q8g, moderate) — wait for Tauri](https://github.com/GFGMNET/Workspace/issues/81) | 2026-11-20 | not fixed — see the issue for why | Dependabot alert #1: glib 0.18.5 is affected by GHSA-wrw7-89jp-8q8g / RUSTSEC-2024-0429 (unsoundness in VariantStrIter), fixed in 0.20.0. |
| [1.0: cargo-deny / cargo-audit in CI and Cargo.lock committed](https://github.com/GFGMNET/Workspace/issues/72) | 2026-11-18 | fixed (v1.0 (Rust)) | Planned in DESIGN.md §10 (security work for 1.0): check crates for advisories, licences and duplicates in CI; commit rust/Cargo.lock so builds are reproducible. |
| [Version 1.0: core in Rust with Tauri (fewer CVEs: no bundled browser engine)](https://github.com/GFGMNET/Workspace/issues/41) | 2026-11-16 | open — being fixed | Goal: fewer security fixes to ship ourselves. |

*As of 2026-11-25 — updated once a day, newest first.*
<!-- list:end -->

Good to know:
- Found a security problem? Please report it **privately**: on GitHub open the **Security** tab of the project → **Report a vulnerability**. Not as a normal issue.
- How the app protects you: [[Security]].
