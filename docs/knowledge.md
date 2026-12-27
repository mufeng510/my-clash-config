# 项目知识

## 规则文件格式约定
- `rules/*.list` 条目统一写法：`DOMAIN, xxx`（逗号后一个空格），文件末尾保留换行。
- 历史提交 `1b922f9` 专门修正过空格与末尾换行，新增条目须遵循，避免风格回归。
- Clash 解析时会 trim 逗号后空格，两种写法功能等价，但以项目约定为准。

## 规则加载顺序与域名路由决策
- `config.ini` 中 `ruleset` 顺序即匹配优先级（首条匹配生效）：`rules/Proxy.list`（🚀 节点选择）在 `rules/OpenCode.list`（🌐 OpenCode）之前加载。
- `rules/OpenCode.list` 已有 `DOMAIN-SUFFIX, opencode.ai`，可覆盖 `models.opencode.ai` 子域。
- 用户确认（2026-11-21）：`models.opencode.ai` 故意放在 `rules/Proxy.list` 走 🚀 节点选择组，而非 OpenCode 专用组。**后续不要因为看到 OpenCode.list 的覆盖率而把它"修正"移走。**
- `models.dev` 同批加入 `rules/Proxy.list`，无歧义。
- Apple 认证域名 `gsa.apple.com`、`idmsa.apple.com`、`developerservices2.apple.com` 放在 `rules/Direct.list`（`config.ini` 第一条 ruleset，优先于 `Proxy.list` 和 ACL4SSR `Apple.list`），并已从 `rules/Proxy.list` 删除 `DOMAIN, gsa.apple.com`，避免冲突。原因：机场节点 IP 常被 Apple 风控拉黑，登录会误报密码错误。

## 订阅生成器规则语法
- `config.ini` 的第 3 字段（策略组）由 subconverter 插入，第 4 字段及之后会被静默丢弃。因此 `rules/*.list` 和 `[]` 内联规则中**不要写策略名（如 `DIRECT`）**；`no-resolve` 要放在第 3 位，例如 `IP-CIDR,127.0.0.0/8,no-resolve`，生成后为 `IP-CIDR,127.0.0.0/8,🎯 全球直连,no-resolve`。若写成 `IP-CIDR,127.0.0.0/8,DIRECT,no-resolve`，会生成 `IP-CIDR,127.0.0.0/8,🎯 全球直连,DIRECT`，`no-resolve` 丢失。
- 私有/保留网段（127/8、10/8、172.16/12、192.168/16、169.254/16、224/4、::1/128、fc00::/7、fe80::/10 等）已由 `config.ini` 的 `ACL4SSR/Clash/LocalAreaNetwork.list` 覆盖，不重复自托管（用户确认 2026-12-27）。

## 规则集来源
- 自定义规则托管在本仓库 `main` 分支（raw.githubusercontent.com/mufeng510/my-clash-config/main/...），由 `config.ini` 的 `ruleset` / `clash_rule_base` 引用；修改规则文件后需推送到远程才会在订阅端生效。
