# cosmic-greeter
libcosmic greeter for greetd, which can be run inside cosmic-comp

## Additional Display Users — development fork

**Project Lead:** G. Scott Wells  
**Developed under:** Savvy Mac Systems, LLC

This fork is developing administrator-configured username shortcuts for COSMIC Greeter, including directory-managed accounts. The enhancement is frontend-only and reuses the existing manual username authentication workflow. It does not change the privileged daemon, UID filtering, or PAM authorization.

Development baseline: COSMIC Greeter 1.12.0 (`d01786a`). The enhancement source is carried forward unchanged from the 1.11.0 development branch, where formatting, locked workspace compilation checks and five targeted unit tests passed. On 2026-12-03, commit `4061929` passed formatting, locked workspace checks and all five targeted unit tests against the 1.12.0 dependencies.

Current development milestone: **v0.4.0**. Installed local enhancement package: **v0.3.0**, based on upstream 1.12.0. See [CHANGELOG.md](CHANGELOG.md) for milestone history. Documentation-only updates do not change the installed binary version.

### Configuration (experimental)

An administrator may define literal username shortcuts in `/etc/cosmic-greeter/additional-display-users.conf`, one per line. For example:

```text
# Example identities only
alice@example.com
bob@example.com
```

Use a root-owned, non-group/world-writable directory and regular file (for example, directory mode 0755 and file mode 0644). Symlinks and untrusted ownership/modes are rejected. The parser accepts up to 64 additional entries, each at most 256 bytes, within a 16 KiB file. Blank lines, comments, invalid names and exact duplicates are skipped. No configuration file means the normal upstream list is used. A shortcut does not grant access: it invokes existing username authentication.

### Validation status — 2026-12-03

- Commit `f6dbb64`: formatting, locked workspace compilation and 15 unprivileged tests passed (one privileged test intentionally ignored). The loader checks root ownership, directory/file permissions, regular-file type, bounded size and opened-file identity. It assumes trusted administrator-controlled parent directories; the metadata/open sequence is not an atomic no-follow operation.
- Commit `0620377a7ecf5d5a0111ea41f21d02a780e72a49`: [branch CI passed](https://github.com/SavvyMac/cosmic-greeter/actions/runs/47206057189), including the separate real-root-ownership test on a disposable runner (15 ordinary tests plus one privileged test).
- The locked optimized frontend built successfully. A local experimental Debian package was reconstructed from the matching vendor package with only the executable, version/installed-size metadata and executable checksum changed. Dependency checks, package comparison and installation simulation passed. The original daemon and existing PAM/greetd configuration were preserved during installation.
- Physical-workstation testing succeeded for both configured directory accounts. Operator reports and journal evidence confirm successful SSSD authentication, distinct user sessions, unlocked login keyrings and a subsequent login to the first account. Local-account and manual-login regression tests, intentional invalid-password rejection, reboot persistence and rollback execution remain unverified.
- Known issue ADU-001: the operator reports that the login background disappears on selecting a configured directory account. The selection path clears cached images, and an account without native UserData uses the embedded fallback. Actual rendering failure and comparison with Other user remain to be investigated.

This is an experimental development branch, not an official distribution package or upstream-ready release. Preserve the original matching vendor package and independent administrative recovery access before testing installation. Do not replace the privileged daemon merely to enable shortcuts. No full security audit or recovery execution is claimed.

Run `cargo test --locked --package cosmic-greeter additional_display_users_tests` as an ordinary user (the named-pipe test requires `mkfifo`). Run the ignored ownership test only in an isolated privileged environment using an already-built test executable. Run the upstream mock only in an isolated test environment with fictitious credentials; it can log authentication requests and may interact with the graphics stack.

The original COSMIC Greeter project remains credited to System76 and its contributors, and the existing GPL-3.0-only licensing is retained.

## Development

This project uses [just](https://github.com/casey/just) as a command runner.

### Available Commands

#### Building
- `just build-debug` - Compile with debug profile
- `just build-release` - Compile with release profile (default)
- `just build-vendored` - Compile release profile with vendored dependencies
    - Requires vendoring first, which can be done with `just vendor`

#### Testing & Development
- `just mock` - Run greeter in a windowed compositor for quick testing (builds and runs the mock server example)
- `just run` - Run with debug logs (`RUST_LOG=debug` and `RUST_BACKTRACE=full`)

#### Code Quality
- `just check` - Run clippy linter with pedantic warnings
- `just check-json` - Run clippy with JSON output format

#### Installation
- `just install` - Install all files (binary, daemon, D-Bus config, systemd files)
- `just install-debian` - Install only Debian package required files
- `just uninstall` - Remove all installed files

#### Cleanup
- `just clean` - Run `cargo clean`
- `just clean-dist` - Run `cargo clean` and remove vendored dependencies

#### Vendoring
- `just vendor` - Vendor dependencies locally and create vendor.tar
- `just vendor-extract` - Extract vendored dependencies from vendor.tar
