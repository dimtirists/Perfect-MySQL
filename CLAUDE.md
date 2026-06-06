# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Perfect-MySQL is a Swift wrapper around the MySQL C client library (`libmysqlclient`). It provides Swift developers with typed access to MySQL servers and integrates with the [PerfectCRUD](https://github.com/PerfectlySoft/Perfect-CRUD) ORM framework. It is designed to be standalone — no other Perfect framework components are required.

## Build & Test Commands

```bash
# Build
swift build
swift build -c release

# Run all tests (requires a running MySQL server)
swift test

# Run a specific test
swift test --filter PerfectMySQLTests/testConnect

# Generate Xcode project (macOS only)
swift package generate-xcodeproj

# Generate API documentation
jazzy
```

## Prerequisites

**macOS:** Install MySQL via Homebrew:
```bash
brew install mysql@5.7
```
Then remove `-fno-omit-frame-pointer` from `/usr/local/lib/pkgconfig/mysqlclient.pc` (the file is read-only by default).

**Linux:** Install the MySQL client development headers:
```bash
sudo apt-get install libmysqlclient-dev
```
MySQL 5.6 or greater is required — Ubuntu 14's default is too old.

## Test Configuration

Tests require a live MySQL server. The test constants are defined at the top of `Tests/PerfectMySQLTests/PerfectMySQLTests.swift`:

| Constant | macOS | Linux |
|---|---|---|
| `testHost` | `"127.0.0.1"` | `"host.docker.internal"` |
| `testUser` | `"root"` | `"root"` |
| `testPassword` | `""` (empty) | `""` (empty) |
| `testDB` | `"test"` | `"test"` |

Most tests call `getDB(reset: true)`, which drops and recreates the `test` database before each run.

## Architecture

The library is structured as three abstraction layers over the MySQL C API:

### Layer 1 — `MySQL.swift`: Direct query API
`MySQL` wraps a raw `MYSQL*` pointer. It handles connection management, direct SQL string execution (`query(statement:)`), and result retrieval via `MySQL.Results` (an `IteratorProtocol` returning `[String?]` rows). Error handling is by return code; call `errorCode()` / `errorMessage()` after a failure. `mysql_server_init` is called exactly once via a lazy static.

### Layer 2 — `MySQLStmt.swift`: Prepared statement API
`MySQLStmt` wraps `MYSQL_STMT*` and handles parameterized queries. Parameter binding is done through overloaded `bindParam(_:)` methods covering all MySQL field types. Results are fetched through `MySQLStmt.Results`, which provides strongly-typed iteration with automatic conversion from MySQL field types to Swift types. Field metadata is accessible via `fieldInfo()` and `fieldNames()`.

### Layer 3 — `MySQLCRUD.swift`: PerfectCRUD integration
Bridges the prepared-statement layer to the PerfectCRUD ORM protocol. Key types:
- `MySQLDatabaseConfiguration` — the entry point consumers use to open a typed `Database<MySQLDatabaseConfiguration>`.
- `MySQLGenDelegate` — generates MySQL-dialect SQL for CRUD operations.
- `MySQLStmtExeDelegate` — executes the generated SQL via `MySQLStmt`.
- `MySQLCRUDRowReader` — a `Decoder` that maps result rows into `Decodable` Swift structs.

Swift types are mapped to MySQL column types automatically (including `UUID`, `Date`, `URL`, and `Data` via JSON/base64 serialization).

### Supporting utilities (`PerfectMySQL.swift`)
- `UTF8Encoding` / `Encoding` — byte-pointer-to-String conversion used throughout result parsing.
- `GenerateFromPointer` — iterator adapter over a raw memory buffer.
- `MySQLOpt` / `MySQLServerOpt` enums — typed wrappers for `mysql_option` and `enum_mysql_set_option` C enums.

## Platform Differences

`Package.swift` conditionally selects the MySQL client package at the preprocessor level:
- macOS: `Perfect-mysqlclient`
- Linux: `Perfect-mysqlclient-Linux`

Source files use `#if os(Linux)` / `#else` guards where platform-specific imports are needed (e.g., `SwiftGlibc` vs `Darwin`).

## Key Conventions

- **Error handling pattern:** Methods return `Bool` (or optional) on failure; callers must check `mysql.errorCode()` / `mysql.errorMessage()` to get details. There are no thrown errors in the `MySQL` / `MySQLStmt` layers. The CRUD layer throws `CRUDDecoderError` on decode failures.
- **Memory management:** C pointers (`MYSQL*`, `MYSQL_STMT*`, `MYSQL_RES*`) are freed in `deinit`. Manual `UnsafeMutableRawBufferPointer` allocation is used for binding buffers in `MySQLStmt`; these are deallocated in `MySQLStmt`'s `deinit`.
- **`@discardableResult`** is applied broadly to `setOption` and similar configuration calls that are commonly fire-and-forget.
- **`mysql_real_query`** is used instead of `mysql_query` to support binary data in query strings.
- **Character set:** Tests and CRUD configuration default to `utf8mb4`.
