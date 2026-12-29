# Loon 简洁版

目标：Loon 3.5.5（1037）及以上。保留 12 个配置段落与必要备注，纯 IPv4、极简日更规则、无插件/无 MITM。

## 方案
- **DNS（加密且免引导）**：使用阿里 IP 直连 **DoH + DoQ** 并发查询（`https://223.5.5.5/dns-query` + `quic://223.5.5.5:853`），采用先返回的有效结果；直接使用 IP 形式避免先经明文 UDP 解析 DoH 域名。Host 留空，不配置普通 DNS。
- **纯 IPv4 对齐**：`ip-mode = v4-only` 搭配 `ipv6-vif = off`，适配无 IPv6 的代理节点，消除 App 请求纯 IPv6 域名导致的空响应与回退延迟。
- **苹果防卡顿与纯 IP 直连**：增加 `real-ip = *.apple.com,*.icloud.com` 避免苹果系统服务/iCloud 缓存 Fake IP 后切网超时，并补上 `IP-CIDR,17.0.0.0/8,国内直连,no-resolve` 防止苹果纯 IP（APNs/iCloud 等）落入 `FINAL` 误走代理；`internet-test-url` 使用轻量 204 接口。
- **日更规则源（6 份精简订阅）**：核心域名规则统一从 [MetaCubeX/meta-rules-dat](https://github.com/MetaCubeX/meta-rules-dat)（`meta` 分支 `geo/geosite/classical/*.list`，每日自动同步社区上游）订阅，并与 `geoip-url` 同源；Telegram 规则使用 [Repcz/Tool](https://github.com/Repcz/Tool) 原生 Loon 二合一规则（含域名与 `no-resolve` IP 段）。
  - **代理**：GitHub、Google（已含 YouTube）、Telegram（`TG`）分配到 `全球代理`，其余未命中流量由 `FINAL` 走 `漏网之鱼`（仅 `全球代理`）。
  - **直连**：Apple（已含 iCloud）、Microsoft、国内域名（`geolocation-cn.list`）、本地 `.cn` / 局域网段 / `GEOIP,CN` 分配到 `国内直连`（`DIRECT`）。已移除冗余的 1.9 万条 `ChinaIPs.list`，总规则数精简至约 1.2 万条。
- **策略组**：共三个（`国内直连`、`全球代理`、`漏网之鱼`）。`全球代理` 为 `select` 手动选节点（更省电，避免单节点后台定时测速报错），不设 `DIRECT` 回退。
- **安全与精简**：局域网代理访问默认关闭，通过 `skip-proxy` 与 `bypass-tun` 在路由层直接绕过局域网、CGNAT/Tailscale 与组播流量（同时保留本地规则双保险）；脚本、远程脚本、插件、MITM 不配置，不复制第三方证书。

## 使用前
1. 在设备本地添加自建节点或订阅。名称过滤器 `全部节点` 自动纳入匹配节点并在 `全球代理` 组中手动选择；不要添加不可信订阅，名称过滤不保证排除全部通知/回国节点。无可用节点时没有 `DIRECT` 备用。
2. 到 Loon **DNS 服务器** 页面关闭「加密 DNS 失败回落普通 DNS」。本配置不提供普通 DNS，不使用 `system` 兜底。
3. 确认 6 份远程规则和 GeoIP 数据库下载成功。建议规则每天更新、GeoIP 每周更新（在 App 中设置周期）。
4. 不要把含节点密码、订阅 token、私钥、证书的设备完整配置上传公开仓库。
5. 日常只需更新远程规则与节点订阅；完整重新导入主配置可能覆盖本地节点/订阅，请先备份。

## 服务覆盖与规则顺序核对（2026-12-29 iOS 实机验证）
- **GitHub 必须排在 Microsoft 之前**：MetaCubeX 的 `microsoft.list` 包含 GitHub 相关域名（`github.com`、`githubusercontent.com`、`githubcopilot.com`、`npmjs.org` 等）。将 `GitHub服务` 置于 `微软服务` 之前后，经 iOS 实机 `loon_rule_match` 验证全部精准命中 `全球代理`，`outlook.office365.com` / `onedrive.live.com` / `www.bing.com` 命中 `微软服务` 直连。
- **Apple 单列表覆盖 iCloud**：`apple.list` 已包含 `icloud.com`、`icloud-content.com`、`apple-cloudkit.com`、`me.com` 等核心域名，实机验证 `www.icloud.com`、`p55-contacts.icloud.com`、`gspe1-ssl.ls.apple.com` 均命中 `苹果服务` 直连。
- **Google 单列表覆盖 YouTube**：`google.list` 已包含 `youtube.com`、`googlevideo.com`、`ytimg.com`、`youtu.be`、`ggpht.com`，实机验证 `www.youtube.com`、`music.youtube.com`、`*.googlevideo.com` 均命中 `谷歌服务` 代理。
- **Telegram 二合一规则（`TG`）**：使用 `Repcz/Tool` 原生 Loon 规则（51 条，域名 + 全员带 `no-resolve` 的 `IP-CIDR` / `IP-CIDR6`），避免 MetaCubeX `geoip/classical/telegram.list` 将 IPv6 写为 `IP-CIDR` 导致 Loon 导入失败的问题；实机验证 `t.me`、`api.telegram.org`、`149.154.167.50`、`91.108.56.100` 均命中 `TG → 全球代理`。
- **国内域名精简**：采用 `geolocation-cn.list`（约 8,600 条主流国内服务域名）而非含 10 万条冷门后缀的 `cn.list`，配合本地 `DOMAIN-SUFFIX,cn` 与 `GEOIP,CN` 实现高覆盖与低内存占用。
- **不兼容语法说明**：MetaCubeX 列表中极个别 `DOMAIN-REGEX` 行（共约 5 行）会被 Loon 自动跳过，核心域名均已有 `DOMAIN-SUFFIX` 兜底，不影响正常分流。

## 安全边界
- 加密 DNS（DoH/DoQ）保护传输不被链路劫持，但不隐藏查询对阿里 DNS 服务商的可见性。
- 本地 `GEOIP,CN` 不带 `no-resolve`，目的是让未被 `geolocation-cn.list` 收录的小众国内/物联网域名也能准确直连；代价是未命中前面域名规则的海外域名在落入 `FINAL` 之前会触发一次本地加密 DNS 查询。若更看重极致防本地 DNS 解析泄露，可自行改为 `GEOIP,CN,国内直连,no-resolve`（相应地，未收录的小众国内域名将走代理）。
- 若处于限制 UDP 853 的公共 Wi-Fi 环境，DoQ 可能超时，由并发的 DoH（TCP 443）无缝兜底。
- `hijack-dns` 不能拦截所有应用内自建 DoH/DoT；代理不可用时配置拒绝请求，但 Loon 关闭或崩溃不构成系统级断网保护。

---

仓库：https://github.com/likmm/loon
配置下载：https://raw.githubusercontent.com/likmm/loon/main/loon.conf
参考：https://nsloon.app/docs/General/ 、https://nsloon.app/docs/DNS/ 、https://nsloon.app/docs/Rule/
