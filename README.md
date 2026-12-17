# FreeDNS Keepalive

Monthly login keepalive for FreeDNS (afraid.org) via GitHub Actions. Free subdomains are reclaimed after 6 months without login; this logs in once a month, with Telegram notification (domain-list image on top, text below).

## 使用说明

### 1. 建 Secrets
Settings → Secrets and variables → Actions → New repository secret，建 4 个：

- `FREEDNS_ACCOUNTS`：账号密码，一行一个账号，格式 `账号|密码`。多账号就多写几行，**不用复制 workflow 文件**：
  ```
  zhangsan|mima123
  lisi|mima456
  wangwu|mima789
  ```
- `FREEDNS_PROXY`：代理链接，和青蛙保活一样格式，一条链接填进去就行，支持这几种：
  ```
  socks5://用户名:密码@节点地址:端口
  socks://base64编码串@节点地址:端口
  vless://uuid@节点地址:端口?encryption=none&security=tls&sni=域名&type=ws&path=/路径
  vless://uuid@节点地址:端口?security=reality&pbk=公钥&sid=短id&sni=域名&flow=xtls-rprx-vision
  hy2://密码@节点地址:端口?sni=域名&insecure=1
  hysteria2://密码@节点地址:端口?sni=域名
  ```
  留空直连；代理失效自动改直连，TG 里会写清用的什么代理、哪个地区。
- `TG_BOT_TOKEN`：TG 机器人 token
- `TG_CHAT_ID`：TG 聊天 ID

### 2. 启用并试跑
Actions 页启用，手动 Run workflow 试一次。TG 收到图片+文字即成功，格式：
```
🌐 FreeDNS 保活
https://freedns.afraid.org/
✅ zamzhang
🌍 zamsub.us.to
🔀 代理登录成功 [JP] hysteria2
🕐 2026-12-17 17:11 北京时间
```
账号名、域名、代理地区（如日本 [JP]、韩国 [KR]）都是自动识别的。

### 3. 定时
默认每月 5 号 10:23（北京时间）自动登录。改时间改 `.github/workflows/keepalive.yml` 里 cron 那行（分钟/小时/日期，UTC 时间）。

## Notes
- Passwords only go in Secrets, never in code or chat.
- Old run records are auto-cleaned, only the latest is kept.
