# Security & Privacy Policy — DB CommanderX Studio

## Direct Local-First Architecture

DB CommanderX Studio is designed for database administrators, system administrators, and backend engineers who operate sensitive production and staging environments:

- **Zero Intermediary Cloud Servers:** All database traffic flows directly between your device and your target database server (or through your configured SSH Bastion tunnel).
- **Local On-Device Encryption:** Saved connection credentials, SSH private keys, and query history are stored locally on your device with encryption at rest.
- **Automatic Log Redaction:** Passwords, tokens, and sensitive connection parameters are automatically redacted from console diagnostics and query history.
- **Engine-Aware Read-Only Guardrails:** Read-Only Mode blocks write mutations, destructive commands, and DDL before execution across all 9 SQL and NoSQL engines.

---

## Verifying Linux `.deb` Packages

Every official Linux release published in [GitHub Releases](https://github.com/asepnet93/db-commanderx-studio/releases) includes a `SHA256SUMS.txt` checksum file. Always verify the package integrity before installing:

```bash
sha256sum -c SHA256SUMS.txt
```

Only download official `.deb` installers from:
- `https://github.com/asepnet93/db-commanderx-studio/releases`

---

## Reporting a Vulnerability

If you discover a security vulnerability in DB CommanderX Studio, **please do not open a public GitHub Issue**. Instead, report it privately to:

- **Email:** `support@rubrikpulsa.com`
- **Subject:** `[Security] DB CommanderX Studio — <brief summary>`

Please include steps to reproduce, affected version, and platform (Linux, Windows, Android, or iOS). We will acknowledge receipt promptly and coordinate a fix before public disclosure.
