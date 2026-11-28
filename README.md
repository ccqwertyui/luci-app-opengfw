# luci-app-opengfw

OpenGFW 是基于 Linux Netfilter NFQUEUE 的深度报文检测（DPI）与流量过滤引擎。  
本项目是面向 **OpenWrt** 与 **iStoreOS** 的可视化管理控制面板（WebUI 与 LuCI 插件），内置对应架构的 OpenGFW 核心与面板程序。

---

## 最新版本 v1.2.0-26 更新内容

对比上一版本（v1.1.2-16），主要新增与调整如下：

- **支持 OpenWrt 25.12+ 与通用安装**：提供原生 `.apk`（APKv3）安装包以及兼容 `apk` / `opkg` 的 `.run` 通用安装包；
- **Reality 伪装检测与 3D 流量地球**：展示外联节点归属地、ASN 与协议状态，支持核验 TLS SNI 与节点归属是否一致，Fake-IP 环境下支持 DoH 兜底核验；
- **三种防御模式切换**：支持「旁路观察」「智能过滤」「全局防御」切换，旁路观察下黑名单状态明确标记为已挂起；
- **高危机房 ASN 库管理**：内置 34 条高危 IDC ASN（支持总开关与逐条开关）并独立提供自定义 ASN 库，支持单条维护、`.txt`/`.csv`/`.json` 批量导入及导出，移除宽泛关键字匹配以避免误判国内运营商 IDC；
- **流量卸载一键开关**：自动检测软件/硬件 Flow Offloading 与 Turbo ACC，支持一键关闭（自动备份配置）或恢复，避免流量绕过 NFQUEUE；
- **协议识别与设备策略完善**：细化 Shadowsocks、VMess、Trojan、Reality、WireGuard、OpenVPN、SSH、QUIC 审计归类，局域网设备策略支持 IPv4/IPv6、CIDR 网段和地址范围。

---

## 安装包下载

| 硬件架构 | 最新版 `.run`（推荐，兼容 apk / opkg） | 最新版 `.apk`（OpenWrt / iStoreOS 25.12+） | 历史版 `.ipk`（v1.1.2-16） | 适用设备 |
| :--- | :--- | :--- | :--- | :--- |
| **x86_64** | [v1.2.0-26 x86_64.run](https://github.com/ccqwertyui/luci-app-opengfw/releases/download/v1.2.0-26/luci-app-opengfw_1.2.0-26_x86_64.run) | [v1.2.0-26 x86_64.apk](https://github.com/ccqwertyui/luci-app-opengfw/releases/download/v1.2.0-26/luci-app-opengfw_1.2.0-26_x86_64.apk) | [v1.1.2-16 x86_64.ipk](https://github.com/ccqwertyui/luci-app-opengfw/releases/download/v1.1.2-16/luci-app-opengfw_1.1.2-16_x86_64.ipk) | x86 软路由、工控机（J4125 / N100 等）、虚拟机 |
| **ARM64** | [v1.2.0-26 aarch64.run](https://github.com/ccqwertyui/luci-app-opengfw/releases/download/v1.2.0-26/luci-app-opengfw_1.2.0-26_aarch64_generic.run) | [v1.2.0-26 aarch64.apk](https://github.com/ccqwertyui/luci-app-opengfw/releases/download/v1.2.0-26/luci-app-opengfw_1.2.0-26_aarch64_generic.apk) | [v1.1.2-16 aarch64.ipk](https://github.com/ccqwertyui/luci-app-opengfw/releases/download/v1.1.2-16/luci-app-opengfw_1.1.2-16_aarch64_generic.ipk) | NanoPi R4S / R5S / R6S、MT798x、树莓派 4/5 等 |

全部历史版本与校验值请前往 **[Releases 页面](../../releases)** 查看。

---

## 主要功能

1. **运行状态与流量统计**：查看 OpenGFW 进程状态、PID、运行时长及各类协议的放行/拦截计数，支持启动、停止、重启与规则热重载。
2. **协议识别与管控**：支持 Shadowsocks、VMess、Trojan、Reality、WireGuard、OpenVPN、SSH、QUIC 等协议的审计或阻断，支持按协议配置放行端口。
3. **3D 地球与实时审计看板**：实时查看局域网外联记录（源/目标 IP、端口、ASN、归属地、SNI、协议与动作），支持筛选搜索和快捷加白/阻断；审计日志存放在内存环形缓冲区中，不写入闪存。
4. **域名与设备策略**：支持 HTTP Host、HTTPS SNI 与 DNS 域名的黑白名单及通配符匹配；支持按设备 IPv4 / IPv6、CIDR 网段或地址范围配置策略，支持 DNS 重定向。
5. **高危 ASN 库与 GeoIP 管理**：内置高危 IDC ASN 库可按需开关，支持自定义 ASN 批量导入导出及自定义 IP 段归属地覆盖。
6. **防火墙适配与流量卸载检测**：自动适配 `nftables (fw4)` 与 `iptables`，核心未启动或重载时自动旁路绕行避免断网；支持检测并一键开关 Flow Offloading / Turbo ACC。
7. **多语言界面**：支持简体中文、繁體中文和 English 切换。

---

## 安装方法

### 方式一：`.run` 通用安装包（推荐）
兼容使用 `apk` 的新版本固件（OpenWrt / iStoreOS 25.12+）以及使用 `opkg` 的旧版本固件：
- **iStoreOS 网页端**：打开 **iStore 软件中心 -> 手动安装**，上传对应架构的 `.run` 文件执行安装；
- **SSH 命令行**：上传安装包至 `/tmp` 目录后运行：
  ```bash
  sh /tmp/luci-app-opengfw_1.2.0-26_*.run
  ```

### 方式二：`.apk` 原生安装包（OpenWrt / iStoreOS 25.12+）
上传对应架构的 `.apk` 文件至 `/tmp` 目录后运行：
```bash
apk add --allow-untrusted /tmp/luci-app-opengfw_1.2.0-26_*.apk
```

### 访问面板
- **直接访问**：`http://路由器IP:9880`
- **LuCI 菜单**：登录路由器后台，在「服务 -> OpenGFW」中打开

---

## 致谢与说明

- **底层核心引擎**：本项目所使用的 OpenGFW 流量分析与过滤引擎由 **[Apernet 团队](https://github.com/apernet)**（[apernet/OpenGFW](https://github.com/apernet/OpenGFW)）开源开发。
- **本项目定位**：`luci-app-opengfw` 为 OpenGFW 的第三方可视化管理面板及 OpenWrt / iStoreOS 打包适配项目。

## 许可证

本项目采用 [MIT License](LICENSE) 开源。OpenGFW 核心引擎的著作权及许可协议归 [Apernet 团队](https://github.com/apernet/OpenGFW) 所有。
