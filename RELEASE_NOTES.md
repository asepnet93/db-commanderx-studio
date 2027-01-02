# DB CommanderX Studio — Public Release Notes

> **Official Changelog & Version History**  
> **Publisher:** RUBRIKPULSA SOFTWARE  
> **Platforms:** Linux (`.deb` Freeware, Zero-Telemetry) • Android (Google Play) • Windows (Microsoft Store) • iOS *(Coming Soon)* *(also compatible with ChromeOS via Google Play or Debian Linux environment)*  
> **Supported Engines (9):** PostgreSQL, MySQL, MariaDB, SQLite, Microsoft SQL Server, Oracle Database, MongoDB, Redis, and Apache Cassandra

**Security & Privacy Commitment:** DB CommanderX Studio connects directly from your device to your database servers with zero intermediary cloud servers. Credentials, SSH keys, and query history are encrypted locally on-device, and sensitive tokens are automatically redacted from logs.

---

## [v1.6.1] — January 2027
**Platforms:** Linux (`.deb` GPG-Signed), Android *(Shared Core — ready for upcoming Windows & iOS updates)*  
**Highlights:** Manual Zero-Telemetry Desktop Update Check, All-9-Engine Safety Guardrails Across All Environments, and MQL/CQL/MySQL/PostgreSQL Parser & Splitter Hardening.

### Added
- **Manual Zero-Telemetry "Check for Updates" (Desktop):**
  - Added a dedicated **Software Updates** card in **Settings** (`Check for Updates`) that checks GitHub Releases **only when you click**, displaying *Up to Date* or a direct *Download vX.Y.Z* button with zero background network calls.
- **All-9-Engine Safety Guardrails (All Environments — `DEV`, `STG`, `PROD`):**
  - **SQL Engines (PostgreSQL, MySQL, MariaDB, SQLite, SQL Server, Oracle):** Confirmation prompts before destructive DDL (`DROP DATABASE`, `DROP SCHEMA`, `DROP TABLE`, `TRUNCATE`) and unbounded DML warnings (`DELETE` / `UPDATE` without a `WHERE` clause).
  - **MongoDB (MQL):** Confirmation prompts before `.drop()` / `.dropDatabase()` and unbounded mutation warnings for `.deleteMany({})` and `.updateMany({}, ...)`.
  - **Redis:** Blocking command warning for `KEYS <pattern>` (recommending `SCAN 0 COUNT 100` while allowing intentional execution) and confirmation prompts for `FLUSHALL`, `FLUSHDB`, `SHUTDOWN`, and `DEBUG`.
  - **Apache Cassandra / ScyllaDB (CQL):** Performance warnings for `ALLOW FILTERING` and unbounded `SELECT *` without `LIMIT`, plus confirmation prompts for `TRUNCATE`, `DROP KEYSPACE`, and `DROP TABLE`.

### Fixed
- **MongoDB MQL Parser (`DBC-MQL-001`):** Added native JavaScript regex literal support (`/pattern/flags`, including inner semicolons, character classes, and escaped slashes `\/`) without breaking `//` or `/* */` comments or `{ $regex, $options }` syntax.
- **Cassandra CQL Splitter (`DBC-CQL-001`):** Kept malformed batch headers (e.g. `BEGIN LOGGED BATCH ... APPLY BATCH;`) intact as a single `[1/1]` statement so the server reports syntax errors cleanly, and enabled `$$...$$` dollar-quoting in CQL safety checks.
- **MySQL / MariaDB SQL Splitter (`DBC-MYSQL-001`):** Added client-side `DELIMITER <token>` / `DELIMITER ;` directive handling for `CREATE PROCEDURE`/`TRIGGER`/`FUNCTION` blocks and preserved executable conditional comments (`/*!40101 ... */`).
- **PostgreSQL SQL Splitter & Console Log Preview (`DBC-PG-001`):** Added nested block comment depth tracking (`/* outer /* inner */ outer */`) across splitting, safety checks, and console log snippets so outer comment text never leaks into logs.

---

## [v1.6.0] — January 2027
**Platforms:** Linux (`.deb` GPG-Signed), Android *(Shared Core — ready for upcoming Windows & iOS updates)*  
**Highlights:** Cryptographic GPG Release Signing (Linux `.deb`), Run Statement at Cursor (`Ctrl+Enter`), Large Value Cell Inspector, Configurable Stop/Continue on Error, Commercial Seat License Activation (Desktop), and Live End-to-End Verification Across All 9 Engines (including Oracle 23ai & SQL Server 2022).

### Added
- **Cryptographic GPG Release Signing (Linux `.deb`):**
  - Linux releases now include `SHA256SUMS.txt.asc` detached RSA-4096 GPG signatures alongside `SHA256SUMS.txt` and the official public key (`GPG-KEY.asc`) for enterprise `gpg --verify` workflows.
- **Run Statement at Cursor (`Ctrl+Enter` / `Cmd+Enter`) vs Run All (`Ctrl+Shift+Enter`):**
  - Execute a single statement at your cursor or highlighted selection without running the entire script, or run the full script with one shortcut across all 9 SQL and NoSQL engines.
- **Large Value Preview & Cell Inspector Dialog:**
  - Caps DataGrid cell previews safely at 64 KB to keep scrolling smooth, and opens a dedicated **Cell Inspector** on double-click with **Raw / Pretty JSON** toggle, payload size badge, truncation indicator, and one-click Copy.
- **Stop on Error / Continue on Error Batch Toggle:**
  - Switch between default **Stop on Error** (fail-fast) and **Continue on Error** directly from the Console toolbar across all 9 engines.
- **Cassandra / ScyllaDB Keyspace Switcher & Visual Create Keyspace:**
  - Switch keyspaces (`USER` vs `SYSTEM` read-only) directly from the Schema Explorer without reconnecting, create new keyspaces visually (including ScyllaDB `tablets = false` support), and insert `uuid()` / `toTimestamp(now())` with one click.
- **Commercial Seat License Activation (Desktop):**
  - Organizations and IT teams on Desktop (Linux / Windows) can activate Commercial Seat License keys in **Settings** with encrypted local storage and a 30-day offline grace period, while remaining **100% Free for Individual Developers & Students** with Zero-Telemetry.

### Improved
- **Oracle Database 23ai & SQL Server 2022 Console Intelligence:**
  - Added native Oracle PL/SQL block (`DECLARE ... BEGIN ... END;`) and standalone `/` delimiter support so semicolons inside PL/SQL blocks are preserved intact.
  - Added native SQL Server standalone `GO` batch separator support in the query splitter and cursor resolver.
  - Accelerated Oracle schema discovery, table opening, primary keys, and ERD loading using fast `USER_*` data dictionary views and bulk column counts.
- **Real-Time Explorer Auto-Sync:**
  - Schema Explorer and keyspace lists now automatically synchronize after Console DDL (`CREATE`/`DROP TABLE`, `CREATE`/`DROP KEYSPACE`, `USE`, `db.col.drop()`).

### Fixed
- **MongoDB Empty-Collection Insert:** Enabled `+ Add Document` on newly created 0-document collections with dynamic schema-less `+ Field` input.
- **PostgreSQL Typed Insert & Defaults:** Enabled automatic server-side type resolution (`stringtype=unspecified`) and omitted untouched blank columns on Insert Row so `SERIAL`/`BIGSERIAL` and `DEFAULT` expressions apply cleanly.
- **Create Table Modal Feedback:** Added inline error banners and loading indicators directly inside the Create Table modal so server errors are never hidden behind the sheet.

---

## [v1.5.2] — January 2027
**Platforms:** Linux (`.deb`), Android *(Shared Core — ready for upcoming Windows & iOS updates)*  
**Highlights:** Cross-Engine Session Persistence (PostgreSQL `search_path`, Cassandra `USE`), MongoDB Bracket Notation & Clean DDL Logs, Multi-Dialect Table Creation Hardening, and RFC-4180 CSV/JSON/SQL Import-Export Reliability.

### Improved
- **Session Context Persistence:**
  - **PostgreSQL:** Preserves `SET search_path` directives across separate console `RUN` executions and automatically replays active `search_path` after connection reconnects or transaction-pooled endpoints (while honoring `RESET search_path` / `RESET ALL` and keeping `SET LOCAL` transaction-scoped).
  - **Apache Cassandra / ScyllaDB:** Preserves active `USE <keyspace>` context across separate `RUN` executions and restores it automatically on reconnect.
- **MongoDB Console & Explorer:**
  - Added full bracket notation support (`db["col-name"].find(...)` and `db['col-name'].find(...)`) for collection names containing hyphens, dots, spaces, or special characters across Console, Table Browser, CRUD actions, and ERD inspection.
  - Standardized `drop()`, `createCollection()`, `dropDatabase()`, and `use <db>` console logs to display clear operation statuses (e.g. `DROP Collection 'orders'`) instead of `1 doc affected`.
- **Cassandra / ScyllaDB Console:**
  - Formatted `USE <keyspace>`, `CREATE`, `ALTER`, `DROP`, and non-DML `VOID` statements as concise `OK` status messages instead of `1 row`.
- **SQL Query Formatter:**
  - Preserved `--` single-line comments and `/* ... */` block comments cleanly when formatting SQL so queries following a comment line are never commented out.

### Fixed
- **Visual Add Table & Object CRUD (All 9 Engines):**
  - Fixed Cassandra `CREATE TABLE` DDL generation by omitting unsupported CQL `NOT NULL` / `DEFAULT` clauses and ensuring a valid `PRIMARY KEY` is always emitted.
  - Fixed composite `PRIMARY KEY` generation across all SQL dialects and Cassandra to emit a table-level `PRIMARY KEY (col1, col2)` clause instead of duplicate inline keys.
  - Fixed Oracle `CREATE TABLE` execution by removing the trailing semicolon that could trigger `ORA-00911`.
  - Fixed MongoDB collection rename to target the active database consistently and added empty-input guards for Cassandra and Redis CRUD dialogs.
- **Import & Export (`CSV`, `JSON`, `SQL`):**
  - Fixed RFC-4180 CSV import parsing for escaped double quotes (`""`) and multiline quoted cells, and added `\r` (CRLF) escaping to CSV export.
  - Fixed JSON import to preserve SQL `NULL` values and nested JSON objects/arrays without stripping brackets, and hardened JSON export against ragged/short rows.
  - Fixed SQL dump import splitting to respect semicolons inside string literals and PostgreSQL dollar-quoted (`$$...$$`) blocks.

---

## [v1.5.1] — December 2026
**Platforms:** Android, Windows, Linux (`.deb`) *(Shared Core — also prepared for upcoming iOS release)*  
**Highlights:** Multi-Engine Console Stability, MongoDB Shell BSON Constructors, Consistent Redis `*SCAN` Inspection, Atomic Cassandra `BATCH` Scripting, and Cleaner Execution Diagnostics.

### Added
- **MongoDB Console — BSON Shell Constructors & Helpers:**
  - Added native parsing for common MongoDB shell constructors: `new Date()` / `Date()` / `ISODate()` (ISO-8601, epoch milliseconds, or current timestamp), `NumberLong()` / `Long()`, `NumberInt()` / `Int32()`, `new ObjectId()` / `ObjectId()`, and `Double()` / `NumberDecimal()`.
  - Added support for `db.version()` and `.explain(...)` inspection commands.
  - Formatted BSON `DateTime` values as readable ISO-8601 timestamps in table cells and JSON output.
- **Cassandra / ScyllaDB Console — Quick CQL Templates:**
  - Added built-in CQL templates for listing keyspace tables (`system_schema.tables`) and inspecting cluster/node metadata (`system.local`).

### Improved
- **Universal Multi-Statement Script Execution:**
  - **MongoDB (MQL):** Improved statement splitting across newlines and `//` or `/* ... */` comments even when semicolons (`;`) are omitted, while rejecting invalid trailing syntax explicitly instead of silently skipping subsequent statements.
  - **Cassandra / ScyllaDB (CQL):** Preserved `BEGIN [UNLOGGED|COUNTER] BATCH ... APPLY BATCH;` blocks as single atomic statements alongside dollar-quoted strings (`$$...$$`) and comments.
  - **Redis CLI:** Unified `SCAN`, `HSCAN`, `SSCAN`, and `ZSCAN` result formatting to consistently expose `next_cursor` metadata and accurate unwrapped item counts.
- **Console Log Clarity & Telemetry:**
  - Added clear per-statement progress (`[1/N]`) and script completion summaries across SQL and NoSQL consoles.
  - Displayed engine-native result units (`docs` for MongoDB, `items` for Redis, `rows` for SQL/CQL) and distinguished read/metadata outputs from write mutations (`docs affected`).
  - Omitted placeholder `fetch: 0ms` telemetry when separate fetch timing is not reported, keeping timing logs concise and accurate.

### Fixed
- **MongoDB Console:** Fixed a parser stall and high memory usage (`OutOfMemoryError`) when parsing `insertMany` or documents containing shell constructors (`new Date(...)`, `NumberLong(...)`) or malformed syntax; invalid expressions now fail fast with clear syntax errors.
- **MongoDB Console:** Fixed `insertMany` mutation counts so multi-document inserts report the exact number of affected documents instead of `1`, and empty metadata queries report `0 docs retrieved` instead of `0 rows affected`.
- **Redis Console:** Fixed argument tokenization for empty quoted strings (`""`) and escaped JSON payloads so valid commands no longer trigger false wrong-number-of-arguments errors.

---

## [v1.5.0] — December 2026
**Platforms:** Android, Windows, Linux (`.deb`) *(iOS Coming Soon)*  
**Highlights:** Rebrand to **DB CommanderX Studio**, Full 9-Engine SQL & NoSQL Expansion (MongoDB, Redis, Apache Cassandra), SQL Schema Objects (`Views`, `Indices`, `Triggers`), Compact Connection Form, and Linux `.deb` Freeware Packaging.

### Added
- **3 Native NoSQL Engines (9 Engines Total):**
  - **MongoDB (BSON):** Direct support for MongoDB Atlas (`mongodb+srv://`) with verified TLS and SCRAM authentication, Collection Explorer, MQL Console with 1-tap snippets, Server-Side MQL Filtering, and Collapsible JSON/BSON Tree Viewer.
  - **Redis (RESP):** Direct support for Redis Cloud and self-hosted instances, automatic colon-prefix Key Groups, Key Explorer with TableGrid CRUD, TTL inspection, and 1-tap RESP Console commands.
  - **Apache Cassandra & ScyllaDB (Native CQL v4):** Direct port `9042` CQL binary connectivity with TLS, Keyspace Explorer, `Copy as CQL INSERT`, and CQL Console.
- **SQL Schema Objects Explorer (6 SQL Engines):**
  - Live **Views**, **Indices**, and **Triggers** inspection for PostgreSQL, MySQL, MariaDB, SQLite, Microsoft SQL Server, and Oracle Database.
  - Tap any View to browse live data in TableGrid; tap any Index or Trigger to open a monospace **DDL Viewer** with 1-tap Copy DDL, Open in Console, and Read-Only-guarded Drop.
- **Server-Side Advanced Filtering:**
  - Pushdown server-side `WHERE` filtering across all 6 SQL engines and server-side `MQL` filtering for MongoDB with accurate filtered row/document counts and pagination.
- **Encrypted Query History:**
  - Automatic on-device encrypted logging of executed queries across all 9 engines with search, `All / Success / Errors` filters, secret redaction, copy, and 1-tap **Open in Console**.
- **SQL Academy — Learn NoSQL & Cloud Guides:**
  - Added dedicated **Learn NoSQL** lessons for **MongoDB (MQL)**, **Redis (RESP)**, and **Apache Cassandra (CQL)**, plus step-by-step cloud setup guides for **MongoDB Atlas**, **Redis Cloud**, and **Apache Cassandra / ScyllaDB Cloud**.
  - Added quick top-bar access to SQL Academy from the main screen.
- **Redesigned Zero-Scroll Connection Form (Mobile) & 2-Group Engine Picker:**
  - Compact Engine Selector card with a categorized 2-group picker (**Relational SQL (6)** & **NoSQL (3)**) and collapsible **Safety & Environment** and **Security & Tunneling** sections.
- **Linux `.deb` Freeware Edition (`amd64`):**
  - Standalone ~80 MB Debian/Ubuntu/Linux Mint `.deb` package with a bundled Java 17 runtime (zero external Java installation required) and SHA-256 verification checksums.

### Improved
- **Enterprise Dialect-Aware UI:**
  - Engine-native terminology across every screen: `Collection Explorer` & `Documents` (MongoDB), `Keyspace` & `Key Explorer` (Redis), `Keyspace` & `CQL v4` (Cassandra), `Service Name / SID` (Oracle), `DB Index (0–15)` (Redis).
  - Automatically hides SQL-only controls (`Views/Indices/Triggers`, `Tx: Manual / Commit / Rollback`, `SQL Script Import/Export`, `VACUUM`, Foreign Key `References`, and relational ERD for Redis) on NoSQL connections while replacing the console transaction slot with a language badge (`Redis CLI`, `Mongo MQL`, `CQL v4`).
  - Engine-aware **Format** and **Explain Plan** that preserve MongoDB JSON, Redis multi-line commands, and quoted SQL literals.
  - Desktop parity updates: 2-group SQL/NoSQL selector in Desktop New Connection, neutral navigation icons, single non-redundant loading indicator in Explorer, OS-aware **Check for Updates** (Microsoft Store on Windows vs `.deb` on Linux), and `File → Settings` / `Tools → Query History` menu shortcuts.
- **Google Play In-App Updates (Android):** Flexible in-app updates without interrupting active database sessions.

### Security
- **9-Engine Parser & Read-Only Safety Hardening:**
  - Refined read-only allowlists so safe read commands in Redis (`PING`, `GET`, `HGETALL`, `SCAN`, `TTL`, `CONFIG GET`), MongoDB (`find`, `findOne`, `countDocuments`, non-writing `aggregate`), and Cassandra (`USE`, `SELECT`) work smoothly in Read-Only Mode while strictly blocking all writes, destructive mutations (`SET/DEL/FLUSHALL/EVAL`, `$out/$merge`, `BEGIN BATCH`), and DDL.
  - Read-Only lock enforcement added to ERD Design Mode and all NoSQL/SQL mutation dialogs.

### Fixed
- Resolved Android `mongodb+srv://` connectivity and TLS certificate verification for MongoDB Atlas.
- Fixed immediate responsiveness of Diagnostics, Theme, and Biometric App Lock switches in Settings.
- Fixed duplicate top + center loading indicators in Table/Collection Explorer.

---

## [v1.4.1] — November 2026
**Platforms:** Android, Windows, iOS *(Pre-release)*  
**Highlights:** Full Global English Localization & 5-Level Learn SQL Masterclass.

### Added
- **SQL Academy 3-Tab Learning Hub:**
  - **Overview:** Complete user guide covering all supported engines, safety locks, multi-select, export/import, ERD, and transparent Free vs Pro comparison.
  - **Learn SQL Masterclass (5 Levels):** Interactive lessons with copy-ready queries covering Fundamentals (`SELECT`/`WHERE`), Aggregation (`GROUP BY`/`HAVING`), Multi-Table Joins & Antijoins, Schema DDL & ACID Transactions, and Advanced Analytics (CTEs, Window Functions, Multi-Dialect Cheat Sheet).
  - **Cloud Setup Guides:** Full English walkthroughs for **AWS RDS & Aurora**, **Supabase**, **Neon Tech**, **Aiven Cloud**, **Microsoft Azure SQL Free Tier**, and **SSH Bastion Tunnels**.

### Fixed
- Fixed iOS native TCP/TLS socket stream initialization for Apple Silicon simulators and devices.

---

## [v1.4.0] — November 2026
**Platforms:** iOS *(Pre-release)*, Android, Windows  
**Highlights:** Native iOS Database Connectivity & Azure SQL Setup Guide.

### Added
- **Direct iOS Database Connectivity (PostgreSQL, MySQL/MariaDB, SQL Server):**
  - Full TLS negotiation and modern authentication support (`SCRAM-SHA-256`, `caching_sha2_password`, `mysql_native_password`, and SQL Server login) directly from iOS devices.
- **Microsoft Azure SQL Database Free Tier Guide:** Step-by-step setup including Entra-Only authentication unlock and SQL Authentication configuration.

---

## [v1.3.1] — November 2026
**Platforms:** Android, Windows  
**Highlights:** Launch of In-App SQL Academy & Cloud Connection Guides.

### Added
- Dedicated full-screen **SQL Academy** accessible from the Desktop sidebar, Top Menu Bar (`Help`), Settings, and the contextual `?` button inside the Connection Form.
- Verified cloud connection guides for AWS RDS (PostgreSQL, MySQL, MariaDB, SQL Server), Supabase IPv4 Session Pooler, Neon Tech, Aiven Cloud, and SSH Bastion setups.

---

## [v1.3.0] — November 2026
**Platforms:** Android, Windows, iOS  
**Highlights:** Cross-Platform Core Architecture & Native iOS Foundation.

### Added
- **Native iOS Foundation:** Dedicated iOS app with **iOS Keychain** credential storage, **Face ID / Touch ID** biometric lock, native document picker, and built-in local SQLite support.
- **Cross-Platform Security Verification:** Built-in SHA-256 SSH Host Key Pinning (TOFU) and X.509 PEM certificate validation across all platforms.

---

## [v1.2.0] — August – October 2026
**Platforms:** Android, Windows  
**Highlights:** Enterprise Security Suite (SSH2 TOFU & Custom CA TLS), Server-Side Pagination, and Multi-Tab Desktop Workspace.

### Added
- **In-Memory SSH2 Bastion Tunneling:** Loopback-bound port forwarding with private keys loaded strictly in memory (zero temp key files on disk) and SHA-256 Host Key Pinning (TOFU).
- **Custom Root CA PEM & Cross-Tunnel TLS Verification:** Verifies real target database hostnames and CA chains even over SSH tunnels (compatible with AWS RDS, Supabase, Aiven, and internal CAs).
- **Server-Side Console Pagination:** Automatic dialect-aware `LIMIT/OFFSET` and `OFFSET FETCH NEXT` rewriting with cell truncation safeguards to prevent OutOfMemory crashes on multi-million-row tables.
- **Production Safety Suite:** Environment tags (`DEV`, `STAGING`, `PROD`), Read-Only Mode, Production write confirmation prompts, and **Manual Transaction Mode (`Tx: Manual`)** with explicit `COMMIT` / `ROLLBACK`.
- **Desktop Multi-Tab Workspace & Right Inspector Dock:** Parallel query console tabs, table tabs, Foreign Key reference row preview, and **PlantUML** ERD export.

### Security
- Fail-closed AES-256-GCM local credential vault and automatic secret redaction across UI, logs, and history.

---

## [v1.0.0] — June 2026
**Platforms:** Windows (Microsoft Store — June 2, 2026) • Android (Google Play — June 8, 2026)  
**Highlights:** Initial Public Launch of DB CommanderX SQL Client.

### Added
- **Multi-RDBMS Connectivity:** Support for PostgreSQL, MySQL, MariaDB, Microsoft SQL Server, Oracle Database (Desktop), and SQLite with isolated console & browser sessions and 1-click Connection URI parsing.
- **Context-Aware Autocomplete & Syntax Highlighting:** Intelligent SQL suggestions based on table aliases, primary/foreign keys, and usage frequency.
- **DataGrid & Visual Table Builder:** Auto-fitting columns, Multi-Select batch operations, CSV/JSON/SQL export and import, and interactive **ERD Schema Designer** with multiple connector routing styles.
- **Device-Level Security:** Hardware-backed **Android Keystore**, Biometric App Lock, and screen capture protection on Android, plus an owner-only encrypted credential vault on Desktop.
