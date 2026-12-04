# cosmic-greeter
libcosmic greeter for greetd, which can be run inside cosmic-comp

## Additional Display Users — development fork

**Project Lead:** G. Scott Wells  
**Developed under:** Savvy Mac Systems, LLC

This fork is developing administrator-configured username shortcuts for COSMIC Greeter, including directory-managed accounts. The enhancement is frontend-only and reuses the existing manual username authentication workflow. It does not change the privileged daemon, UID filtering, or PAM authorization.

Current validated local enhancement package: **v0.3.1**, based on COSMIC Greeter 1.12.0 upstream revision `28c79aa`. This maintenance release incorporates the upstream missing-session fallback fix while preserving the Additional Display Users implementation. See [CHANGELOG.md](CHANGELOG.md) for package and historical development milestones. Documentation-only commits do not change the installed binary.

### Configuration (experimental)

An administrator may define literal username shortcuts in `/etc/cosmic-greeter/additional-display-users.conf`, one per line. For example:

```text
# Example identities only
alice@example.com
bob@example.com
```

Use a root-owned, non-group/world-writable directory and regular file (for example, directory mode 0755 and file mode 0644). Symlinks and untrusted ownership/modes are rejected. The parser accepts up to 64 additional entries, each at most 256 bytes, within a 16 KiB file. Blank lines, comments, invalid names and exact duplicates are skipped. No configuration file means the normal upstream list is used. A shortcut does not grant access: it invokes existing username authentication.

### Validation status — 2026-12-04

- Validated source: `8c18839d1a9067e7b4a674dfe53d9be338e87d23`; upstream merge `19d0eddaf6a5ba22704487dfcd9ba4d894f8b192`.
- Formatting, locked workspace checks, 15 unprivileged regression tests and the isolated privileged ownership test passed. [Hosted CI run](https://github.com/SavvyMac/cosmic-greeter/actions/runs/47256931865).
- Optimized build, shared-library dependency comparison, package integrity and installation simulation passed. Installed the custom frontend and matching unmodified upstream daemon package; authentication configuration remained byte-identical and the compositor was left unchanged.
- Operator confirmed graphical authentication and desktop access for both configured directory accounts and a local recovery account. No new functional regression reported in these tests.
- Known issue ADU-001: additional directory accounts lack native user metadata for wallpaper personalization. Background behavior remains a separate investigation. Manual Other user login, deliberate invalid-password rejection, reboot persistence and actual rollback execution were not retested for this release.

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
