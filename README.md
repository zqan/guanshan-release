# 观山 · 安卓版

安卓手机上的 DNS 解析与去广告工具：**只做 DNS 过滤和广告拦截**，不抓包、不下载视频、不需要装证书或 root。

- 当前版本：**0.2.10**（versionCode 12，正式版）
- 更新日期：2026-12-30
- 成品：`guanshan-android-0.2.10.apk`（22,829,598 B，正式签名 release），校验值见发行附件 `.sha256`
- 包名 `com.sjdl.app.debug`，最低 Android 10（API 29），目标 API 35
- 源码在 GitHub 私有仓库 [`zqan/guanshan`](https://github.com/zqan/guanshan) 维护，不在本仓库公开

## 下载与校验

- GitHub（ghproxy.io 加速）：<https://ghproxy.io/https://github.com/zqan/guanshan-release/releases/download/guanshan-android-0.2.10/guanshan-android-0.2.10.apk>
  校验：<https://ghproxy.io/https://github.com/zqan/guanshan-release/releases/download/guanshan-android-0.2.10/guanshan-android-0.2.10.apk.sha256>
- GitHub 直连：<https://github.com/zqan/guanshan-release/releases/download/guanshan-android-0.2.10/guanshan-android-0.2.10.apk>
  校验：<https://github.com/zqan/guanshan-release/releases/download/guanshan-android-0.2.10/guanshan-android-0.2.10.apk.sha256>
- Gitee 备用：<https://gitee.com/zqan/guanshan-release/releases/download/guanshan-android-0.2.10/guanshan-android-0.2.10.apk>
  校验：<https://gitee.com/zqan/guanshan-release/releases/download/guanshan-android-0.2.10/guanshan-android-0.2.10.apk.sha256>
- 仓库内留档：`成品/guanshan-android-0.2.10.apk`、`成品/guanshan-android-0.2.10.apk.sha256`

```powershell
Get-FileHash .\guanshan-android-0.2.10.apk -Algorithm SHA256
# AC977AECC8C67432C3F83FCED4AFF120C371A684003A9AEDCB60FE54C36B8B1B
# 22,829,598 B（release）
# 与发行附件 guanshan-android-0.2.10.apk.sha256 比对
```

## 安装

1. 把 APK 传到手机点开安装，允许一次「未知来源应用」即可。
2. 这是**正式签名（release）**的包：证书与 0.1.0 起所有发行版同源、包名不变，可以直接覆盖升级，白名单、规则缓存与设置都保留。
   签名证书 SHA256 `82CB6145D1152DA976F05BCF8BAB69281D41127A010989E600D8BA361C219A09`。
3. 首次打开按引导授予 VPN 权限并开启防护；底部分「主页 / 防护 / 统计 / 设置」四页。
4. 旧版（≤0.2.7）的更新检查与规则地址原指向小工具仓库，迁出后不会自动更新，需要手动安装一次 0.2.8 或更新版本；之后恢复自动更新与规则更新。

## 这一版有什么（0.2.10，2026-12-30 正式版）

- **IPv6 全流量管控**：
  - 全流量下所有 IPv6 模式都始终接管进 tun、绝不回落物理网络；Wi-Fi/有线与移动数据可分别选择「自动 / 强制双栈 / 仅 IPv4」。
  - 「自动」按物理承载是否真有公网 IPv6 出口判定：没有全局 IPv6 或没有真实默认路由时自动回空 AAAA、剔除 HTTPDNS 中的 IPv6 地址；旧「无 IPv6」手动开关已移除。
  - API 33+ 使用 `::/0` 加 `excludeRoute` 排除链路本地、组播与 ULA，同时保留 tun 自身网段；Android 10~12 使用 `2000::/3` + `64:ff9b::/96` 公网分段。v6 路由写入失败时由系统直接阻断 IPv6，不放行到物理网络。
  - 补齐 IPv6 DNS（UDP/TCP 53）、ICMPv6 Echo、端口不可达与 Packet Too Big、IPv6 扩展头剥除、IPv4/IPv6 有界分片重组、孤立 TCP RST 与真实 PMTU 反馈。
  - 纯 IPv6 承载支持 RFC 7050 NAT64 前缀探测与 DNS64 AAAA 合成（保留 CNAME 链与逐条 TTL），并支持 HTTPS/SVCB 应答附加 AAAA 合成。
- **HTTPS / MITM 加固**：
  - MITM 上游连接固定绑定物理网络，不再绕回自己的 tun；支持 `Transfer-Encoding: chunked` 请求体、请求头 32KB / 请求体 16MB 边界与 WebSocket/Upgrade 透传。
  - 修复 CONNECT 预读吞掉 ClientHello、证书信任缓存 5 秒失效、非 443 端口与 IPv6 字面量证书/上游链路、HTTP/1.1 keep-alive 复用与流式响应中断误写 502 等问题。
- **HTTP/2 MITM**：新增 `H2ServerConnection`（复用 OkHttp 内部 h2 服务端），ALPN 协商 `h2` / `http/1.1`，支持并发多路复用、POST 与流式正文；h2 与 HTTP/1.1 响应统一剥离 `Alt-Svc`，减少已接管域名的 HTTP/3 逃逸。
- **HTTP/3（QUIC）**：修复 QUIC Initial 密钥派生（补齐 RFC 9001 `client in` 标签），支持 v1/v2、CRYPTO 乱序合并、ClientHello 跨多个 Initial 等待期间暂存并重放；修复 `*##` 全域通配符导致所有域名被误判进 MITM；QUIC SNI 支持 allow / block / mitm-block 选择性处理。
- **AdGuard 规则语义补齐**：支持 `$app`、`$badfilter`、`$domain`/`$to`/`$from` 正则与通配、`$header`/`$removeheader`、`$cookie`、`$redirect`、`$urltransform`、`$content`、`#@#` 脚本例外、`!#if`/`!#else`/`!#endif`/`!#include` 预处理器；DNS `$dnsrewrite` 补齐 NS/PTR/MX/SRV；JSONPath 裁剪支持顶层数组、索引与递归键。
- **自更新**：升级主地址改为 GitHub 成品直链走 ghproxy.io 加速，失败自动回退 Gitee 发行版附件。

## 上一版有什么（0.2.9，2026-12-29 正式版）

- 全新 AdGuard Android 4.x 风格界面（主页 / 防护 / 统计 / 设置）；动作规则与 DNS 重写、HTTPDNS 增强、元素隐藏与 HTML 过滤、脚本运行时与 JSONPath 裁剪；规则源 ETag 条件请求。

## 能拦什么、拦不住什么

**能拦**：有独立域名的开屏广告、贴片广告、信息流广告与埋点上报；网页内嵌广告元素与经 MITM 的请求动作规则；HTTPDNS 端点与常见 HTTPDNS 服务端直连；全流量下的 IPv4/IPv6 转发与 QUIC SNI 选择性拦截。

**拦不住**：抖音、快手信息流里与正片同域同构的广告；走私有 DNS/DoH 且未命中 HTTPDNS 端点的直连；证书固定的 App 不进入 MITM 的 HTTPS 内容；未命中规则的 QUIC 加密载荷。DNS 层只负责解析策略，真实内容过滤依赖全流量 SNI/MITM/HTTPDNS。

**可能有副作用**：个别 App 的统计、推送、图片 CDN 和广告共用域名。发现某个 App 变慢或图片不显示，去「请求日志」找到域名加进白名单或用户黑名单。

## 规则包

- `rules/guanshan-rules.txt`：观山自有在线规则包（223 个域名 + 4 条正则 + 11 条放行）
- `rules/guanshan-rules.version`：版本戳 `v3|202612292048|d=223|r=4|i=0|a=11`
- 在线规则包（ghproxy 代理直链）：<https://ghproxy.io/https://raw.githubusercontent.com/zqan/guanshan-release/master/rules/guanshan-rules.txt>
  原始直链：<https://raw.githubusercontent.com/zqan/guanshan-release/master/rules/guanshan-rules.txt>
- 版本戳（ghproxy 代理直链）：<https://ghproxy.io/https://raw.githubusercontent.com/zqan/guanshan-release/master/rules/guanshan-rules.version>
  原始直链：<https://raw.githubusercontent.com/zqan/guanshan-release/master/rules/guanshan-rules.version>

## 说明

- 不修改 hosts、不 root、不装证书，全部走 Android 官方 VpnService，卸载即彻底清除。
- 在线规则包由 `tools/build-online-rules.ps1` 生成，只保留观山自有规则：内置基础清单 `adhosts.txt` + 真机实测补充域名 + 自有广告域正则，不含任何第三方 GitHub 规则包内容；GitHub GOODBYEADS 包由 App 每天单独拉取清洗。
- 测试版修完会升一个小版本号，正式版发布时同步更新本页与工具索引。
