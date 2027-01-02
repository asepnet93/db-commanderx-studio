# DB CommanderX Studio

**Universal Cross-Platform SQL & NoSQL Database Client — 9 Engines Out of the Box.**

> **Publisher:** RUBRIKPULSA SOFTWARE  
> **Official Platforms:** Linux (`.deb` Freeware, Zero-Telemetry) • Android (Google Play) • Windows (Microsoft Store) • iOS *(Coming Soon)*  
> *(Also compatible with ChromeOS via Google Play or Debian Linux environment)*

---

## Downloads

| Platform | Distribution | Link |
|---|---|---|
| **Linux (`amd64` `.deb`)** | Freeware — Ubuntu, Linux Mint, Debian, Pop!_OS | [**Download Latest `.deb` Release**](https://github.com/asepnet93/db-commanderx-studio/releases/latest) |
| **Android** | Official Google Play Store | [**Get it on Google Play**](https://play.google.com/store/apps/details?id=com.dbcommanderx.sqluniversal) |
| **Windows** | Official Microsoft Store | [**Get it on Microsoft Store**](https://apps.microsoft.com/detail/9NH5VBF0667C) |
| **iOS** | Apple App Store | *Coming Soon* |

> **Zero External Java Required on Linux:** The `.deb` package bundles a self-contained Java 17 runtime (~80 MB). No separate JDK or external JDBC driver downloads are needed.

---

## Screenshots (Linux Desktop)

### Multi-Engine Welcome Hub (9 SQL & NoSQL Engines)
![DB CommanderX Studio Welcome Screen](docs/screenshots/01-welcome.png)

### SQL Console, Schema Explorer & DataGrid (PostgreSQL)
![PostgreSQL SQL Console and DataGrid](docs/screenshots/02-sql-console.png)

### NoSQL Console & Collapsible JSON / BSON Tree Viewer (MongoDB)
![MongoDB MQL Console and JSON/BSON Tree Viewer](docs/screenshots/03-mongodb-json.png)

### Visual ERD Schema Designer (Orthogonal Auto-Layout & Relations)
![ERD Schema Designer](docs/screenshots/04-erd-diagram.png)

---

## Supported Database Engines (9)

### Relational SQL (6)
- **PostgreSQL** (including AWS RDS, Supabase, Neon Tech, Aiven)
- **MySQL** (including TiDB Cloud Serverless, AWS RDS, Aiven)
- **MariaDB**
- **SQLite**
- **Microsoft SQL Server** (including Azure SQL Database)
- **Oracle Database**

### NoSQL (3)
- **MongoDB** (including MongoDB Atlas `mongodb+srv://`, BSON/JSON Tree Viewer, MQL Console with `new Date()`, `ISODate()`, `NumberLong()`, `ObjectId()`, `.explain()`)
- **Redis** (including Redis Cloud, RESP CLI Console, unified `*SCAN` cursor inspection, TTL & Key Groups)
- **Apache Cassandra & ScyllaDB** (Native CQL v4 over port `9042`, UDTs, frozen collections, LWT, atomic `BEGIN ... APPLY BATCH`)

---

## Key Capabilities

- **Direct Local-First Connections:** Connects straight from your device to your database servers with zero intermediary cloud servers.
- **Safety Guardrails:** Engine-aware **Read-Only Mode**, destructive statement protection, SSH Bastion tunneling, and TLS/SSL encryption.
- **Multi-Statement Query Console:** Dialect-aware splitting across SQL, MQL, CQL, and Redis CLI with per-statement progress (`[1/N]`), engine-native result counters (`rows`, `docs`, `items`), and clear diagnostics.
- **Schema & Data Inspection:** Views, Indices, Triggers, DDL Viewer, Server-Side Filtering, ERD Schema Diagram (SQL), JSON/BSON Tree Viewer, and CSV/JSON Export.
- **Built-in SQL Academy:** Interactive SQL & NoSQL lessons plus step-by-step cloud connection guides (AWS RDS, Supabase, Neon, Aiven, Azure SQL, TiDB Cloud, MongoDB Atlas, Redis Cloud, ScyllaDB Cloud, SSH Bastion).
- **Encrypted On-Device History:** Searchable query history with automatic secret redaction.

---

## Quick Install on Linux (Debian / Ubuntu / Linux Mint)

Download the latest `.deb`, `SHA256SUMS.txt`, and `SHA256SUMS.txt.asc` from [**GitHub Releases**](https://github.com/asepnet93/db-commanderx-studio/releases/latest), then verify and install:

```bash
# 1. (First time) Import the official release signing key
curl -fsSL https://raw.githubusercontent.com/asepnet93/db-commanderx-studio/main/GPG-KEY.asc | gpg --import

# 2. Verify cryptographic GPG signature & SHA-256 checksum
gpg --verify SHA256SUMS.txt.asc SHA256SUMS.txt
sha256sum -c SHA256SUMS.txt

# 3. Install (or upgrade an existing installation safely)
sudo apt install ./db-commanderx-studio_*.deb
```

For the official GPG fingerprint (`E6FF 42B7 7F18 42A3 3056  61BE 4235 A9FE E8EE 3CE5`), see [SECURITY.md](SECURITY.md). For detailed installation, ChromeOS Debian Linux notes, and uninstall steps, see [docs/INSTALL_LINUX.md](docs/INSTALL_LINUX.md).

---

## Changelog, Security & Support

- **Release Notes:** See [RELEASE_NOTES.md](RELEASE_NOTES.md) for the complete public version history.
- **Security & Privacy Policy:** See [SECURITY.md](SECURITY.md).
- **Report a Bug or Request a Feature:** Open a ticket in [**GitHub Issues**](https://github.com/asepnet93/db-commanderx-studio/issues).
- **Support Contact:** `support@rubrikpulsa.com`

---

## Licensing (Free for Individuals • Commercial for Teams)

| Tier | Intended Use | Pricing |
|---|---|---|
| **Individual / Evaluation** | Personal non-commercial use, students, & pre-purchase team evaluation | **Free** *(via GitHub Releases)* |
| **Commercial / Team Seat** | Companies, IT teams, & enterprise commercial workflows *(includes official B2B invoice, unique license key, & priority support)* | **$39 / seat / year** — [**Purchase Commercial License**](https://buy.polar.sh/polar_cl_OSCV4quceeyQvHiVBNPkaVp3Ob1rkUptb3agz2YF0xu) |

See [LICENSE.md](LICENSE.md) for full licensing terms. For custom enterprise volume quotes or procurement questions, contact `support@rubrikpulsa.com`.

*Trademark Notice: All third-party product names and trademarks mentioned are the property of their respective owners and are used solely to indicate technical compatibility. DB CommanderX Studio is an independent product and is not affiliated with or endorsed by any of these organizations.*

© 2026 Asep Ridwan / RUBRIKPULSA SOFTWARE. All Rights Reserved.
