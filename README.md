# FreeDNS Keepalive

Monthly login keepalive for FreeDNS (afraid.org) via GitHub Actions. Free subdomains are reclaimed after 6 months without login; this logs in once a month, with Telegram notification.

## 使用说明
1. Settings → Secrets → Actions，新建：
   - `FREEDNS_ACCOUNTS`：一行一个账号，格式 `账号|密码`，可多账号
     ```
     zhangsan|mima123
     lisi|mima456
     ```
   - `FREEDNS_PROXY`：代理链接，和青蛙保活一样格式，支持 `socks5://`、`socks://`（含 base64 编码串）、`vless://`、`hy2://` / `hysteria2://`，留空直连
   - `TG_BOT_TOKEN`、`TG_CHAT_ID`：TG 通知
2. Actions 页启用，手动 Run workflow 试一次，收到 TG 成功通知即可。
3. 默认每月 5 号 10:23（北京时间）自动登录，改时间改 workflow 里 cron 那行。

## Notes
- Passwords only go in Secrets, never in code or chat.
- Old run records are auto-cleaned, only latest kept.
