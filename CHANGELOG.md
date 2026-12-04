# Additional Display Users — changelog

Project Lead: G. Scott Wells  
Developed under: Savvy Mac Systems, LLC

This changelog tracks the enhancement, not upstream COSMIC releases. Milestone numbers describe development and validation progress; the installed local package version identifies the actual binary. Documentation-only changes do not imply a new binary release.

## Unreleased

- Investigate ADU-001 and optional per-user Greeter backgrounds without expanding privileged user discovery.
- Verify manual Other user authentication, deliberate invalid-password rejection and reboot persistence in a future controlled test.
- Verify rollback execution and prepare a reproducible distribution build before upstream submission.

## Package v0.3.1 — Upstream maintenance and local acceptance (2026-12-04)

- Integrated upstream 1.12.0 revision `28c79aa`, including the missing-session fallback fix; preserved the existing frontend-only enhancement and dependency lockfile.
- Local optimized build and regression checks passed; [hosted CI run 47256931865](https://github.com/SavvyMac/cosmic-greeter/actions/runs/47256931865) passed including the real-root-ownership test on a disposable runner.
- Reconstructed and verified the local Debian frontend package `1.12.0~1796251867~26.04~28c79aa+sms.adu.0.3.1`. Installed with the corresponding unmodified upstream daemon package. Existing authentication configuration, compositor and frontend package hold were preserved.
- Operator confirmed successful graphical login for two directory accounts and a local recovery account. Rollback artifacts retained and checksum verified; actual rollback and reboot were not exercised during acceptance.
- Validated source: `8c18839d1a9067e7b4a674dfe53d9be338e87d23`. This is a locally accepted maintenance package, not an official distribution release. The historical v0.4.0 heading below refers to the earlier development milestone for package v0.3.0, not a personalization feature release.

## v0.4.0 — Physical workstation deployment and initial validation (2026-12-03)

- Installed the v0.3.0 local frontend package on a physical Pop!_OS workstation. Verified installed executable hashes, unchanged vendor daemon and PAM/greetd configuration, package integrity and active services.
- Configured two fully qualified directory usernames locally. Operator confirmed successful graphical login with both; journal records confirm successful SSSD authentication, sessions opened under distinct directory identities, and login keyring unlocking. Subsequent login to the first account also succeeded.
- Post-login checks reported no failed system or current-user units and no matching GPU hang/Xid messages in the current boot. These are point-in-time observations.
- ADU-001: background disappears on selecting a configured directory account. Source inspection found cached images are cleared on selection and missing native UserData causes fallback rendering. Exact rendering behavior and comparison with Other user remain open.
- Authentication conversation cancellation/failure messages were observed during account transitions; they do not by themselves establish an incorrect-password test or a local-account login failure.
- Local account, Other user, intentional invalid-password rejection, reboot persistence and rollback execution remain unverified.

Deployed source: `0620377a7ecf5d5a0111ea41f21d02a780e72a49`. No binary change in this milestone.

## v0.3.0 — Local packaging and recovery preparation (2026-12-03)

- Locked optimized frontend build from the validated commit.
- Retained matching original vendor packages and verified installed binary hashes.
- Constructed an experimental local Debian package with only the frontend executable, version/installed-size fields and executable checksum changed; matching library requirements and APT simulation confirmed.
- Local package: `1.12.0~1795559728~26.04~d01786a+sms.adu.0.3.0`.
- Preserved configuration and rollback packages in a root-controlled location. Temporarily held only the modified frontend for testing. The vendor daemon was not replaced.
- This reconstructed package is for local testing, not an official distribution release.

## v0.2.3 — Continuous integration (2026-12-03)

- Branch-specific CI with pinned Rust 1.95.0 and locked dependencies. Formatting and workspace checks passed; 15 ordinary tests and one separate privileged ownership test passed on a disposable runner.
- Commit `0620377`; [CI run](https://github.com/SavvyMac/cosmic-greeter/actions/runs/47206057189).

## v0.2.2 — Filesystem validation tests (2026-12-03)

- Added ten unprivileged filesystem tests and one ignored privileged ownership test.
- Validated missing files, ownership and write permissions, symlinks, non-regular files, invalid UTF-8 and size limits. 15 ordinary tests passed.
- Loader remains frontend-only; trusted root-controlled parents are assumed, and metadata/open checks are not atomic no-follow operations.
- Validated commit `f6dbb64`.

## v0.2.1 — Upstream 1.12.0 port (2026-12-03)

- Carried enhancement forward from upstream 1.11.0 to 1.12.0 (`d01786a`) on a separate development branch.
- Formatting, locked workspace checks and five targeted tests passed at `4061929`.
- Preserved earlier development branch and upstream daemon behavior.

## v0.2.0 — Initial implementation on 1.11.0

- Administrator-configured literal username shortcuts using a bounded root-controlled configuration file.
- Reuses the existing authentication path without changing privileged daemon enumeration, UID filters or PAM authorization.
- Five targeted parser/list tests passed. Earlier branch retained for historical comparison.

The upstream project remains credited to System76 and its contributors. GPL-3.0-only licensing is retained.
