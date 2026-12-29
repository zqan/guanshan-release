# 观山 · 安卓版

安卓手机上的 DNS 解析与去广告工具：**只做 DNS 过滤和广告拦截**，不抓包、不下载视频、不需要装证书或 root。

- 当前版本：**0.2.9**（versionCode 11，正式版）
- 更新日期：2026-12-29
- 成品：`guanshan-android-0.2.9.apk`（22,692,734 B，正式签名 release），校验值见发行附件 `.sha256`
- 包名 `com.sjdl.app.debug`，最低 Android 10（API 29），目标 API 35
- 源码在 GitHub 私有仓库 [`zqan/guanshan`](https://github.com/zqan/guanshan) 维护，不在本仓库公开

## 下载与校验

- GitHub（ghproxy.io 加速）：<https://ghproxy.io/https://github.com/zqan/guanshan-release/releases/download/guanshan-android-0.2.9/guanshan-android-0.2.9.apk>
  校验：<https://ghproxy.io/https://github.com/zqan/guanshan-release/releases/download/guanshan-android-0.2.9/guanshan-android-0.2.9.apk.sha256>
- GitHub 直连：<https://github.com/zqan/guanshan-release/releases/download/guanshan-android-0.2.9/guanshan-android-0.2.9.apk>
  校验：<https://github.com/zqan/guanshan-release/releases/download/guanshan-android-0.2.9/guanshan-android-0.2.9.apk.sha256>
- Gitee 备用：<https://gitee.com/zqan/guanshan-release/releases/download/guanshan-android-0.2.9/guanshan-android-0.2.9.apk>
  校验：<https://gitee.com/zqan/guanshan-release/releases/download/guanshan-android-0.2.9/guanshan-android-0.2.9.apk.sha256>
- 仓库内留档：`成品/guanshan-android-0.2.9.apk`、`成品/guanshan-android-0.2.9.apk.sha256`

```powershell
Get-FileHash .\guanshan-android-0.2.9.apk -Algorithm SHA256
# 6E419B149562E5FABD53E1CB132C8C03B2F4E8BBAB3D3D8D2A1C68AC0D4A1640
# 22,692,734 B（release）
# 与发行附件 guanshan-android-0.2.9.apk.sha256 比对
```

## 安装

1. 把 APK 传到手机点开安装，允许一次「未知来源应用」即可。
2. 这是**正式签名（release）**的包：证书与 0.1.0 起所有发行版同源、包名不变，可以直接覆盖升级，白名单、规则缓存与设置都保留。
   签名证书 SHA256 `82CB6145D1152DA976F05BCF8BAB69281D41127A010989E600D8BA361C219A09`。
3. 首次打开按引导授予 VPN 权限并开启防护；底部分「主页 / 防护 / 统计 / 设置」四页。
4. 旧版（≤0.2.7）的更新检查与规则地址原指向小工具仓库，迁出后不会自动更新，需要手动安装一次 0.2.8 或更新版本；之后恢复自动更新与规则更新。

## 这一版有什么（0.2.9，2026-12-29 正式版）

- **全新 AdGuard Android 4.x 风格界面**：白底浅灰、AdGuard 绿主色与橙色关闭态、白卡片；底部四页「主页 / 防护 / 统计 / 设置」，主页保留六个快捷开关、保护大开关与三张统计卡，防护页按「最近拦截 / 请求日志 / 我的规则 / 自动收集」分栏。
- **动作规则与网络过滤增强**：
  - 支持 `$removeparam`、`$redirect` / `$redirect-rule`、`$csp`、`$header` / `$removeheader`、`$cookie`、`$replace`、`$jsonprune`、`$xmlprune`、`$hls`、`$permissions`、`$urltransform`，以及 `$domain` / `$to` / `$denyallow` / `$third-party` / `$method` 上下文和 `@@` 例外；规则基址支持 `/pattern/flags` 与 `$match-case`。
  - `$csp` 支持值级例外（如 `@@...$csp=frame-src 'none'` 只豁免同值规则）。
  - HTML 注入提前到 `<head>` 开头并早于站内内联脚本；注入时剥离上游 CSP 响应头与 `<meta>` CSP；站点专属隐藏规则不再按首屏 token 裁剪，动态插入的广告元素也能隐藏。
- **网页元素隐藏与脚本运行时**：
  - 支持 GOODBYEADS 的 `##` / `#?#` / `#$#` / `#%#` 元素与脚本规则、高级限定与 `$$` / `$@$` HTML 规则；扩展 CSS 补 `:has-text`、`:xpath`、`:watch-attr`、`:matches-media`、`:remove-attr`、`:remove-class` 等。
  - 脚本运行时按页面实际调用按需拼装（不再整包注入），补齐 13 个空实现 scriptlet；重写 `json-prune` 为 JSONPath 裁剪引擎，修复 `json-prune-fetch-response` / `json-prune-xhr-response` 与空参数占位传参问题。
  - 只对能 MITM 的网页生效（不认用户 CA 的浏览器和原生 App 界面不生效）。
- **DNS 与 HTTPDNS 增强**：
  - 规则支持 `$dnsrewrite`（A/AAAA/CNAME/TXT/HTTPS/SVCB、REFUSED/NXDOMAIN）与 `$dnstype`；HTTPS/SVCB 响应剥离 `ech`。
  - 拦截模式支持 `0.0.0.0` / `NXDOMAIN` / `REFUSED` / 自定义 IPv4，NXDOMAIN/NODATA 负缓存；HTTPDNS 端点域名、关键词与 CIDR 直连拦截继续补强；相同上游查询并发合并且上游只查一轮。
  - 请求日志持久化到 `files/dns_query.log`，按规则来源标注命中原因并支持导出 CSV。
- **规则源与稳定性**：GitHub 规则包启用 ETag / Last-Modified 条件请求，304 时跳过下载与清洗；规则更新/导入后重载并清理 DNS 负缓存，新增入口缓存上限避免长期运行内存增长。
- **0.2.8 起已有**：HTTPDNS 漏拦修复、全流量控件与 Cubic 拥塞控制、未知长度大响应 OOM 修复、红果 CDN 不进 MITM、QUIC SNI 选择性放行、Wi-Fi 伪装无 IPv6。

## 上一版有什么（0.2.8，2026-12-27 正式版）

- HTTPDNS 端点自动识别/关键词硬拦/IP CIDR 阻断；网页元素隐藏与 HTML 过滤；全流量性能与 OOM 修复；Wi-Fi 伪装无 IPv6；QUIC SNI 选择性放行；App 内更新与 Gitee 规则包地址迁移到 `zqan/guanshan-release`。

## 能拦什么、拦不住什么

**能拦**：有独立域名的开屏广告、贴片广告、信息流广告与埋点上报；网页内嵌广告元素与经 MITM 的请求动作规则；HTTPDNS 端点与常见 HTTPDNS 服务端直连。

**拦不住**：抖音、快手信息流里与正片同域同构的广告；走私有 DNS/DoH 且未命中 HTTPDNS 端点的直连；IPv6 字面量直连（全流量只接管 IPv4）。DNS 层只看得到走系统解析的域名。

**可能有副作用**：个别 App 的统计、推送、图片 CDN 和广告共用域名。发现某个 App 变慢或图片不显示，去「请求日志」找到域名加进白名单或用户黑名单。

## 规则包

- `rules/guanshan-rules.txt`：观山自有在线规则包（223 个域名 + 4 条正则 + 11 条放行）
- `rules/guanshan-rules.version`：版本戳 `v3|202612292048|d=223|r=4|i=0|a=11`
- App 每周拉取 Gitee 规则包：<https://gitee.com/zqan/guanshan-release/raw/master/rules/guanshan-rules.txt>
- 版本戳：<https://gitee.com/zqan/guanshan-release/raw/master/rules/guanshan-rules.version>

## 说明

- 不修改 hosts、不 root、不装证书，全部走 Android 官方 VpnService，卸载即彻底清除。
- 在线规则包由 `tools/build-online-rules.ps1` 生成，只保留观山自有规则：内置基础清单 `adhosts.txt` + 真机实测补充域名 + 自有广告域正则，不含任何第三方 GitHub 规则包内容；GitHub GOODBYEADS 包由 App 每天单独拉取清洗。
- 测试版修完会升一个小版本号，正式版发布时同步更新本页与工具索引。