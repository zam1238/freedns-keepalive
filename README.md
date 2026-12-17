# FreeDNS Keepalive

Monthly login keepalive for FreeDNS (afraid.org) accounts via GitHub Actions. Free subdomains are reclaimed after 6 months without login; this logs in once a month.

## Setup
1. Fork / copy this repo.
2. Settings → Secrets → Actions, add:
   - `FREEDNS_ACCOUNTS`: one account per line, `username|password`
   - `FREEDNS_PROXY`: proxy URL like `socks5://user:pass@host:port`, empty for direct
   - `TG_BOT_TOKEN` / `TG_CHAT_ID`: optional
3. Enable Actions, run manually once to verify.

Schedule: monthly on day 5, 10:23 Beijing time. Edit cron in `.github/workflows/keepalive.yml`.
