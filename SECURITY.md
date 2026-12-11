# Security Policy

## Responsible use
Attack Surface Scanner is an **authorized-only** reconnaissance and blue-team
monitoring toolkit. Only scan systems you own or have explicit written
permission to test. `--scope` filters discovered subdomains, but it always
includes the primary `-d` target and is not an authorization gate. `--fast`
reduces selected scan phases; `--redteam-safe` maps and pre-fills actions but
does not execute them automatically. Neither option replaces written-scope
verification.

## Reporting a vulnerability
Please report security issues **privately** (GitHub Security Advisories or
direct email) rather than public issues.

## What counts as a vulnerability
- Unauthenticated command execution via dashboard/terminal endpoints
- Path traversal in report/template/DB endpoints
- Credential leakage in logs/reports (we scrub these before release)
- Unsafe auto-execution of red-team tools (we require operator consent by default)

## Hardening defaults
- Dashboard binds loopback by default (`--host 127.0.0.1`).
- The baseline scanner includes network probes and bounded active checks; do not describe the complete tool as passive or universally read-only.
- Optional API fuzzing, Nuclei templates, and operator-selected Action Center tools can send intrusive requests or cause changes. Background action execution requires explicit operator approval; terminal commands are pre-filled and require a separate manual Enter action. This is an operator gate, not a guarantee that every selected tool is harmless.
- No exploit command is automatically executed by the scan pipeline itself. Red-team mapping and hunt plans are recommendations; verify the exact command and target before approving or running it.
- msfrpcd/sliver bind loopback by default in Docker.
