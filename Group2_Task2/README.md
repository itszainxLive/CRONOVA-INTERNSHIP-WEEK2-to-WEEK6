# Juice Shop Security Tester

Automated security testing tool covering three attack points on an **authorized**
OWASP Juice Shop instance:

1. **Authentication** — `/rest/user/login` (SQLi login bypass + missing rate limiting)
2. **Search functionality** — `/rest/products/search` (reflected XSS + SQLi error disclosure)
3. **Broken Access Control / IDOR** — `/rest/basket/{id}` (object-level authorization)

> ⚠️ **Authorization notice**: Only run this against a Juice Shop instance you own
> or are explicitly authorized to test (e.g. your own local Docker container).
> Do not point `--target` at any third-party or production system.

## Requirements

- Python 3.8+
- `requests` library

## Installation

```bash
# (recommended) create a virtual environment
python3 -m venv venv
source venv/bin/activate      # on Windows: venv\Scripts\activate

pip install requests
```

## Running your own Juice Shop instance

If you don't already have it running:

```bash
docker run -d -p 3000:3000 bkimminich/juice-shop
```

Confirm it's up at `http://localhost:3000`.

## Usage

Run all three modules against the default local instance:

```bash
python3 juice_shop_security_tester.py --target http://localhost:3000
```

Common options:

| Flag              | Default                         | Description                                              |
|-------------------|----------------------------------|------------------------------------------------------------|
| `--target`        | `http://localhost:3000`         | Base URL of the Juice Shop instance                        |
| `--modules`        | `auth,search,idor`              | Comma-separated subset of modules to run                   |
| `--output`         | `report.json`                    | Path to write the full JSON report                         |
| `--timeout`         | `8.0`                             | Per-request timeout (seconds)                              |
| `--delay`           | `0.3`                             | Delay between requests (seconds)                           |
| `--test-email`      | `pentest_tool_user@example.com`  | Throwaway account used for the IDOR module                 |
| `--test-password`   | `PentestTool!2026`               | Password for the throwaway account                         |
| `-v, --verbose`    | off                               | Verbose/debug logging                                      |

Examples:

```bash
# Run only the authentication and search modules
python3 juice_shop_security_tester.py --target http://localhost:3000 --modules auth,search

# Run everything with verbose logging and a custom report path
python3 juice_shop_security_tester.py -v --output results/scan1.json
```

## Output

- A live console summary is printed as tests run, and a final summary table
  grouped by severity (`high` / `medium` / `low` / `info`).
- A full machine-readable report is written to `--output` (default
  `report.json`) containing every finding with: attack point, test name,
  severity, description, supporting evidence (status codes, response
  snippets, counts), the request that triggered it, and a timestamp.

## Project structure

```
juice_shop_security_tester.py   # single-file tool: all 3 modules + orchestration
README.md                        # this file
METHODOLOGY.md                   # per-attack-point testing methodology
LIMITATIONS_AND_IMPROVEMENTS.md  # short report on limitations / future work
report.json                      # generated after you run the tool
```

## Design notes

All three attack-point modules inherit from a shared `BaseAttackModule` that
provides: a shared `requests.Session`, a common error-handled request
wrapper (timeouts, connection errors handled gracefully), a shared `Finding`
data model, and a consistent `run()` contract — so the tool is one cohesive
pipeline rather than three unrelated scripts, and the same base class can be
reused to add a fourth attack point against another authorized Juice Shop
instance later.

## Reusing against another authorized instance

Point `--target` at any other Juice Shop instance you are authorized to test
— no code changes required. The `BaseAttackModule` base class and `Finding`
model are generic, so adding a new attack-point module only requires
subclassing `BaseAttackModule` and registering it in `main()`.
