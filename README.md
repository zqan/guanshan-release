# 观山 · 安卓版

安卓手机上的 DNS 解析与去广告工具：**只做 DNS 过滤和广告拦截**，不抓包、不下载视频、不需要装证书或 root。

- 当前版本：**0.2.8**（versionCode 10，正式版）
- 更新日期：2026-12-27
- 成品：`guanshan-android-0.2.8.apk`（22,176,693 B，正式签名 release），校验值见发行附件 `.sha256`
- 包名 `com.sjdl.app.debug`，最低 Android 10（API 29），目标 API 35
- 源码在 GitHub 私有仓库 [`zqan/guanshan`](https://github.com/zqan/guanshan) 维护，不在本仓库公开

## 下载与校验

- GitHub：<https://github.com/zqan/guanshan-release/releases/download/guanshan-android-0.2.8/guanshan-android-0.2.8.apk>
  校验：<https://github.com/zqan/guanshan-release/releases/download/guanshan-android-0.2.8/guanshan-android-0.2.8.apk.sha256>
- Gitee：<https://gitee.com/zqan/guanshan-release/releases/download/guanshan-android-0.2.8/guanshan-android-0.2.8.apk>
  校验：<https://gitee.com/zqan/guanshan-release/releases/download/guanshan-android-0.2.8/guanshan-android-0.2.8.apk.sha256>
- 仓库内留档：`成品/guanshan-android-0.2.8.apk`、`成品/guanshan-android-0.2.8.apk.sha256`

```powershell
Get-FileHash .\guanshan-android-0.2.8.apk -Algorithm SHA256
# DCF98AA1E902F63D7A3E3559187D3D58E0C2230F01D19BD5172B9545A01D7884
# 22,176,693 B（release）
# 与发行附件 guanshan-android-0.2.8.apk.sha256 比对
```

## 安装

1. 把 APK 传到手机点开安装，允许一次「未知来源应用」即可。
2. 这是**正式签名（release）**的包：证书与 0.1.0 起所有发行版同源、包名不变，可以直接覆盖升级，白名单、规则缓存与设置都保留。
   签名证书 SHA256 `82CB6145D1152DA976F05BCF8BAB69281D41127A010989E600D8BA361C219A09`。
3. 首次打开按引导授予 VPN 权限并开启防护；底部分「防护 / 设置」两页。
4. 旧版（≤0.2.7）的更新检查与规则地址原指向小工具仓库，迁出后不会自动更新到 0.2.8，需要手动安装一次 0.2.8；之后恢复自动更新与规则更新。

## 这一版有什么（0.2.8，2026-12-27 正式版）

- **HTTPDNS 漏拦修复**：
  - 域名关键词 `httpdns` / `httpsdns` / `http-dns` 在规则引擎入口直接判黑，新端点无需等规则包收录。
  - 全流量 NAT 层按社区 HTTPDNS 服务端 IP/CIDR 拦截 80/443/8080/8443 的直连（不拦 53/853，避免误伤普通 DNS/DoT），HTTPDNS 接口拿到的 IP 直连会被直接 RST 或回 ICMP 不可达。
  - HTTPDNS 响应自动识别：未登记域名按响应结构（host/域名字段 + IP + TTL）识别并持久化为端点，随后按规则清洗命中域名的 IP；新增 `httpdns.gslb.yy.com`、`httpdns.bcelive.com`、`httpdns.ocloud.oppomobile.com`、`amdcopen.m.taobao.com`、`amdcwiptibfy.in` 与 `/https?dns/`，当前 Gitee 自有规则 **221 个域名 + 4 条正则 + 11 条放行**。
  - 注意：IP 阻断仅在全流量接管（增强）开启时生效；仅 DNS 模式只能拦域名与 DNS 规则。
- **网页元素隐藏与 HTML 过滤**：
  - 支持 GOODBYEADS 的 `##` / `#?#` / `#$#` / `#%#` 元素与脚本规则、高级限定 `[$domain=…,path=…,url=…]`，以及 `$$` / `$@$` HTML 元素删除规则（内置 69,114 条元素规则 + 296 条 HTML 规则）。
  - 只对能 MITM 的网页生效（不认用户 CA 的浏览器和原生 App 界面不生效）。
- **全流量性能与稳定性**：
  - TCP 缓冲 512KB（窗口缩放生效）、事件驱动收发与突发限制、Cubic 拥塞控制，单流下载明显提速且短视频不再周期性卡缓冲。
  - 修复 MITM 把未知长度大响应整段读进 Java 堆导致的 OOM 崩溃。
  - 红果正片 CDN 不再误进 MITM；QUIC Initial 解密按 SNI 区分处理，命中广告规则照拦、需 MITM 的域名回落 TCP、直播/分片 CDN 放行 QUIC，修复抖音直播黑屏。
- **Wi-Fi 下伪装无 IPv6**（默认开）：Wi-Fi 下 AAAA 查询返回空应答，避免 IPv6 路线的 HTTPDNS/广告绕过；蜂窝网络保持真实 IPv6。
- **仓库迁移**：App 内更新与 Gitee 规则包地址切换到 `zqan/guanshan-release`。

## 上一版有什么（0.2.7，2026-12-23 正式版）

- **修正 GitHub 规则包转换逻辑**：
  - 严格按顶层 `$` 修饰符解析：`$replace` 正则里的 `!important` 不再误判为 `$important`，`wp.pl`、`o2.pl` 等不再被整站误拦。
  - `$badfilter` 只在裸 `||domain^$badfilter` 时取消基础拦截；`$document,badfilter` / `$popup,badfilter` 不再误删基础规则，恢复 `linksprf.com`、`ojrq.net`、`zenaps.com`。
  - 含 `*` 的通配残片、前后点、非法 TLD、`arpa` 反查域、带路径/查询的规则和 URL/路径正则整条丢弃；域名校验新增 IANA TLD 清单（1435 个 + onion）。
  - 正则只保留能匹配纯 host 的规则；最新 GOODBYEADS 包转换后为 **121,705 个域名 + 8 条正则**（51 条放行），旧缓存 `VER 7→8` 自动清空重拉。
- **修复 `$badfilter` 跨来源误删与统计多算**：内置 adhosts、GitHub、Gitee、本地导入、遗留文件各自独立应用 `$badfilter` 后再合并；缓存不再写空 `B\t` 标记；拦截数量改为实际生效的「域名 + 正则」。
- **Gitee 观山自有规则包补漏**：补入 11 个被严格转换丢弃的带作用域广告域，当前自有规则包持续更新。

## 能拦什么、拦不住什么

**能拦**：有独立域名的开屏广告、贴片广告、信息流广告与埋点上报；网页内嵌广告元素；HTTPDNS 端点与常见 HTTPDNS 服务端直连。

**拦不住**：抖音、快手信息流里与正片同域同构的广告；走私有 DNS/DoH 且未命中 HTTPDNS 端点的直连；IPv6 字面量直连（全流量只接管 IPv4）。DNS 层只看得到走系统解析的域名。

**可能有副作用**：个别 App 的统计、推送、图片 CDN 和广告共用域名。发现某个 App 变慢或图片不显示，去「请求日志」找到域名加进白名单或用户黑名单。

## 规则包

- `rules/guanshan-rules.txt`：观山自有在线规则包（221 个域名 + 4 条正则 + 11 条放行）
- `rules/guanshan-rules.version`：版本戳 `v3|202612271803|d=221|r=4|i=0|a=11`
- App 每周拉取 Gitee 规则包：<https://gitee.com/zqan/guanshan-release/raw/master/rules/guanshan-rules.txt>
- 版本戳：<https://gitee.com/zqan/guanshan-release/raw/master/rules/guanshan-rules.version>

## 说明

- 不修改 hosts、不 root、不装证书，全部走 Android 官方 VpnService，卸载即彻底清除。
- 在线规则包由 `tools/build-online-rules.ps1` 生成，只保留观山自有规则：内置基础清单 `adhosts.txt` + 真机实测补充域名 + 自有广告域正则，不含任何第三方 GitHub 规则包内容；GitHub GOODBYEADS 包由 App 每天单独拉取清洗。
- 测试版修完会升一个小版本号，正式版发布时同步更新本页与工具索引。