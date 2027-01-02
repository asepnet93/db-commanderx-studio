# Security & Privacy Policy — DB CommanderX Studio

## Supported Versions

Security updates and bug fixes are provided for the latest release line:

| Version | Supported | Notes |
| --- | :---: | --- |
| `1.6.x` | ✅ | Active release (Linux `.deb` GPG-signed, Android, Windows) |
| `1.5.x` | ✅ | Previous maintenance release |
| `< 1.5.0` | ❌ | Please upgrade to the latest release |

## Verified Database Engine Compatibility

| Engine | Verified Versions / Cloud Services |
| --- | --- |
| **PostgreSQL** | 12 – 17 (AWS RDS, Supabase, Neon, Aiven, Self-Hosted) |
| **MySQL / MariaDB** | MySQL 5.7 / 8.x, MariaDB 10.x / 11.x, TiDB Cloud Serverless, AWS RDS, Aiven |
| **SQLite** | 3.x (Local Files) |
| **SQL Server** | 2017 – 2022, Azure SQL Database, AWS RDS |
| **Oracle Database** | 19c / 21c / 23ai |
| **MongoDB** | 5.x – 8.x (MongoDB Atlas `mongodb+srv://`, Self-Hosted) |
| **Redis** | 6.x – 7.x (Redis Cloud, Self-Hosted) |
| **Apache Cassandra** | Cassandra 3.x – 5.x, ScyllaDB Cloud, Self-Hosted (CQL v4) |

---

## Direct Local-First Architecture

DB CommanderX Studio is designed for database administrators, system administrators, and backend engineers who operate sensitive production and staging environments:

- **Zero Intermediary Cloud Servers:** All database traffic flows directly between your device and your target database server (or through your configured SSH Bastion tunnel).
- **Local On-Device Encryption:** Saved connection credentials, SSH private keys, and query history are stored locally on your device with encryption at rest.
- **Automatic Log Redaction:** Passwords, tokens, and sensitive connection parameters are automatically redacted from console diagnostics and query history.
- **Engine-Aware Read-Only Guardrails:** Read-Only Mode blocks write mutations, destructive commands, and DDL before execution across all 9 SQL and NoSQL engines.

---

## Verifying Linux `.deb` Packages (GPG + SHA-256)

Every official Linux release published in [GitHub Releases](https://github.com/asepnet93/db-commanderx-studio/releases) (starting with `v1.6.0`) includes both `SHA256SUMS.txt` and a detached cryptographic GPG signature `SHA256SUMS.txt.asc`.

### Official Release Signing Key

- **User ID:** `DB CommanderX Studio Release Signing Key <support@rubrikpulsa.com>`
- **Algorithm:** RSA 4096-bit
- **Fingerprint:** `E6FF 42B7 7F18 42A3 3056  61BE 4235 A9FE E8EE 3CE5`
- **Public Key:** [`GPG-KEY.asc`](./GPG-KEY.asc) *(also attached to each GitHub Release)*

### Step-by-Step Verification

```bash
# 1. Import the official DB CommanderX Studio public signing key
curl -fsSL https://raw.githubusercontent.com/asepnet93/db-commanderx-studio/main/GPG-KEY.asc | gpg --import

# 2. Confirm the imported key fingerprint matches:
#    E6FF 42B7 7F18 42A3 3056  61BE 4235 A9FE E8EE 3CE5
gpg --fingerprint support@rubrikpulsa.com

# 3. Verify the cryptographic signature on SHA256SUMS.txt
gpg --verify SHA256SUMS.txt.asc SHA256SUMS.txt

# 4. Verify the .deb package checksum
sha256sum -c SHA256SUMS.txt
```

Only download official `.deb` installers from:
- `https://github.com/asepnet93/db-commanderx-studio/releases`

---

## Reporting a Vulnerability

If you discover a security vulnerability in DB CommanderX Studio, **please do not open a public GitHub Issue**. Instead, report it privately to:

- **Email:** `support@rubrikpulsa.com`
- **Subject:** `[Security] DB CommanderX Studio — <brief summary>`

Please include steps to reproduce, affected version, and platform (Linux, Windows, Android, or iOS). We aim to acknowledge security reports within 72 hours and coordinate a fix before public disclosure.

---

*Trademark Notice: All third-party product names and trademarks mentioned are the property of their respective owners and are used solely to indicate technical compatibility. DB CommanderX Studio is an independent product and is not affiliated with or endorsed by any of these organizations.*
