# Getting Started

## Prerequisites

- [uv](https://docs.astral.sh/uv/) (Step 1 below installs it)
- Python 3.10+, which uv downloads for you if you don't already have it
- No GPU, no database, no special hardware

## Install

IONIS uses [uv](https://docs.astral.sh/uv/) to install its tools, the same as the QSO Graph MCP
servers. uv puts `ionis-validate` in its own isolated environment, so it never touches your system
Python, and it fetches a suitable Python for you if you don't have one.

### Step 1 — Install uv (once)

=== "Windows"

    Open **PowerShell**:

    ```
    powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
    ```

=== "macOS / Linux"

    Open **Terminal**:

    ```bash
    curl -LsSf https://astral.sh/uv/install.sh | sh
    ```

Then open a new terminal so `uv` is on your PATH. Other ways to install it are in the
[uv documentation](https://docs.astral.sh/uv/getting-started/installation/).

### Step 2 — Install ionis-validate

```
uv tool install ionis-validate
```

This installs:

- `ionis-validate` — the CLI tool, on your PATH
- The V22-gamma model weights and config (safetensors, under 1 MB)
- PyTorch, NumPy and safetensors, pulled in automatically (several hundred MB)

!!! tip "Just trying it?"
    `uvx ionis-validate info` runs it once without installing anything.

## Verify Installation

```
ionis-validate info
```

Expected output includes model version (V22-gamma), parameter count (205,621),
PhysicsOverrideLayer status, and your system's PyTorch device (CPU, CUDA, or MPS).

## First Run

Run the full test suite:

```
ionis-validate test
```

This executes 29 tests across 2 groups:

| Group | Tests | What It Checks |
|-------|-------|----------------|
| KI7MT Operator Tests | 18 | Operator-grounded paths from 49K QSOs + 5.7M contest signatures |
| TST-900 Band x Time | 11 | Band discrimination across day/night/twilight periods |

Expected: KI7MT 18/18 PASS, TST-900 9/11 (TST-903 and TST-904 are known).
If any KI7MT test fails, see [Reporting Issues](reporting.md).

## Try a Prediction

Predict a 20m path from your grid:

=== "Windows"

    ```
    ionis-validate predict --tx-grid FN20 --rx-grid IO91 --band 20m --sfi 150 --kp 2 --hour 14 --month 6 --day-of-year 172
    ```

=== "macOS / Linux"

    ```bash
    ionis-validate predict \
        --tx-grid FN20 --rx-grid IO91 \
        --band 20m --sfi 150 --kp 2 \
        --hour 14 --month 6 --day-of-year 172
    ```

The output shows predicted SNR (in sigma and dB) and per-mode verdicts:
WSPR, FT8, CW, RTTY, and SSB — open or closed.

## Browser UI

The optional browser UI wraps every command in a point-and-click dashboard.
Install the UI extras and launch:

```
uv tool install "ionis-validate[ui]"
ionis-validate ui
```

This opens a browser tab at `http://localhost:8765` with tabs for
Predict, Custom, Report, and Info.

## Cleanup

When you are done testing, one command removes it and everything it installed:

```
uv tool uninstall ionis-validate
```

## What's Next

- [Test Suite](test-suite.md) — understand what each test group validates
- [Single Path Prediction](predict.md) — full CLI reference
- [Custom Path Tests](custom-paths.md) — batch-test your own paths
