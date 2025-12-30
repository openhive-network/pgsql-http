# CLAUDE.md - pgsql-http

## Project Overview

PostgreSQL extension providing HTTP client functionality accessible from SQL. Enables making HTTP requests (GET, POST, PUT, PATCH, DELETE, HEAD) directly from SQL queries, useful for:
- Fetching web content within queries
- Triggering webhooks from database triggers
- Integrating with external REST APIs

**Version:** 1.5 | **License:** MIT | **Maintainer:** Paul Ramsey

## Tech Stack

- **C** - Core extension implementation (`http.c`)
- **PostgreSQL PL/SQL** - Extension wrapper functions
- **libcurl** - HTTP client library (minimum version 7.20.0)
- **PostgreSQL** - Versions 10-14 supported (requires >= 9.1)

## Directory Structure

```
├── http.c              # Main C implementation (~1600 lines)
├── http.control        # Extension metadata (version, description)
├── http--1.5.sql       # Current version schema/functions
├── http--*.sql         # Migration scripts (1.0→1.1→...→1.5)
├── Makefile            # PGXS-based build configuration
├── sql/http.sql        # Regression test input
├── expected/http.out   # Expected test output
├── ci/pg_hba.conf      # CI PostgreSQL auth config
└── .github/workflows/  # GitHub Actions CI
```

## Development Commands

```bash
# Build
make DEBUG=1 all          # Compile with debug symbols

# Install
sudo make install         # Install to PostgreSQL

# Test
PGUSER=postgres make installcheck   # Run regression tests

# In PostgreSQL
CREATE EXTENSION http;              # Load extension
ALTER EXTENSION http UPDATE;        # Upgrade existing installation
```

**Dependencies:**
- `postgresql-server-dev-XX` (dev headers for your PG version)
- `libcurl4-gnutls-dev` (or equivalent libcurl dev package)

## Key Files

| File | Purpose |
|------|---------|
| `http.c` | C implementation: HTTP requests, CURL options, types |
| `http.control` | Extension metadata, default version |
| `http--1.5.sql` | Schema definition: types, domains, functions |
| `Makefile` | Build config using PGXS |
| `sql/http.sql` | Test suite (uses httpbin.org) |

## SQL API

**Types:**
- `http_method` - Domain: GET, POST, PUT, DELETE, PATCH, HEAD
- `http_header` - (field VARCHAR, value VARCHAR)
- `http_request` - (method, uri, headers[], content_type, content)
- `http_response` - (status, content_type, headers[], content)

**Functions:**
- `http(request http_request)` - Generic request
- `http_get(uri)` / `http_get(uri, data JSONB)` - GET requests
- `http_post(uri, content, content_type)` / `http_post(uri, data JSONB)` - POST
- `http_put()`, `http_patch()`, `http_delete()`, `http_head()` - Other methods
- `http_set_curlopt(opt, val)` / `http_reset_curlopt()` / `http_list_curlopt()` - CURL config
- `urlencode(string)` / `urlencode(data JSONB)` - URL encoding

**GUC Variables:**
- `http.keepalive` - Boolean, connection reuse (default: false)
- `http.timeout_msec` - Request timeout in ms (default: 5000)

## Coding Conventions

- **C indentation:** Tabs (enforced via `.editorconfig`)
- **YAML indentation:** 4 spaces
- Use PostgreSQL internal API conventions (PG_FUNCTION_INFO_V1, elog/ereport, palloc/pfree)
- Version-aware preprocessor conditionals for PG compatibility
- SQL functions use `@extschema@` for relocatable installation

## CI/CD Notes

**GitHub Actions** (`.github/workflows/ci.yml`):
- Triggers on push and pull_request
- Matrix build: PostgreSQL 10, 11, 12, 13, 14
- Runner: ubuntu-20.04
- Steps: Install PG version → Build with DEBUG=1 → Install → Run `make installcheck`
- On failure: outputs `regression.diffs`

**No GitLab CI** - This is a GitHub-hosted project.
