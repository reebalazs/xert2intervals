# xert2intervals

Syncs your Xert fitness signature to intervals.icu.

## What it syncs

| Xert | intervals.icu |
|------|---------------|
| Threshold Power (TP) | FTP + Indoor FTP |
| Peak Power (PP) | Pmax |
| High Intensity Energy (HIE) | W' (converted to joules) |

## Requirements

- `curl`
- `jq`

## Setup

```bash
./xert2intervals --configure
```

You'll be prompted for:

- **Xert client key and secret** — create them in Xert under Integrations > My App (the secret is shown only once). The old email + password login via the shared `xert_public` client returns only demo data since 19 Oct 2026
- **Intervals.icu Athlete ID** — found in Settings (e.g. `i12345`)
- **Intervals.icu API key** — generate one in Settings > Developer Settings

Credentials are stored in `~/.config/xert2intervals/config` (chmod 600).

## Usage

```bash
./xert2intervals
```

### Automate with cron

```bash
crontab -e
# daily at 8am:
0 8 * * * /path/to/xert2intervals
```
