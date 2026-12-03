# cosmic-greeter
libcosmic greeter for greetd, which can be run inside cosmic-comp

## Additional Display Users — development fork

**Project Lead:** G. Scott Wells  
**Developed under:** Savvy Mac Systems, LLC

This fork is developing administrator-configured username shortcuts for COSMIC Greeter, including directory-managed accounts. The enhancement is frontend-only and reuses the existing manual username authentication workflow. It does not change the privileged daemon, UID filtering, or PAM authorization.

Development baseline: COSMIC Greeter 1.12.0 (`d01786a`). The enhancement source is carried forward unchanged from the 1.11.0 development branch, where formatting, locked workspace compilation checks and five targeted unit tests passed. On 2026-12-03, commit `4061929` passed formatting, locked workspace checks and all five targeted unit tests against the 1.12.0 dependencies.

### Configuration (experimental)

An administrator may define literal username shortcuts in `/etc/cosmic-greeter/additional-display-users.conf`, one per line. For example:

```text
# Example identities only
alice@example.com
bob@example.com
```

Use a root-owned, non-group/world-writable directory and regular file (for example, directory mode 0755 and file mode 0644). Symlinks and untrusted ownership/modes are rejected. The parser accepts up to 64 additional entries, each at most 256 bytes, within a 16 KiB file. Blank lines, comments, invalid names and exact duplicates are skipped. No configuration file means the normal upstream list is used. A shortcut does not grant access: it invokes existing username authentication.

### Validation status

The earlier branch remains available for historical comparison. The next milestone adds ten unprivileged filesystem tests and one explicitly ignored, privileged ownership test. These use private temporary fixtures rather than the live system configuration. The production loader still fixes the trusted owner to UID 0 and the configuration path to `/etc/cosmic-greeter/additional-display-users.conf`. On 2026-12-03, commit `f6dbb64` passed formatting, locked workspace compilation and all 15 unprivileged tests (one privileged test intentionally ignored). Run `cargo test --locked --package cosmic-greeter additional_display_users_tests` as an ordinary user (the named-pipe test requires `mkfifo`). Run the ignored ownership test only in an isolated privileged test environment using an already-built test executable. The planned branch-specific CI uses a disposable GitHub-hosted Ubuntu 26.04 runner, Rust 1.95.0 and locked dependencies. It checks formatting, workspace compilation, unprivileged tests, and the ignored real-ownership test using a prebuilt test executable in the disposable runner. CI execution, isolated GUI/authentication testing and Debian packaging/deployment validation remain pending. Do not install on a primary workstation until these gates pass. Run the upstream mock only in an isolated test environment with fictitious credentials; it can log authentication requests and may interact with the graphics stack.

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
