<div align="center">

<img src="assets/icon.png" width="88" height="88" alt="Haloa Tool 图标" />

# Haloa Tool

**完全免费的 macOS 菜单栏状态助手 —— 集实时系统监控、CPU 变速跑猫动效、双风扇控温、稳态温度排行与智能内存管理于一体。**

[English](README.md) | 简体中文

[![支持系统](https://img.shields.io/badge/macOS-14.0%2B-0A84FF?style=flat-square&logo=apple&logoColor=white)](https://haloa.cc/zh-hans/apps/haloa/)
[![芯片架构](https://img.shields.io/badge/%E6%9E%B6%E6%9E%84-Apple%20%E8%8A%AF%E7%89%87%20%26%20Intel-34C759?style=flat-square)](#安装与安全说明)
[![软件定价](https://img.shields.io/badge/%E5%AE%9A%E4%BB%B7-%E5%AE%8C%E5%85%A8%E5%85%8D%E8%B4%B9-FF9500?style=flat-square)](https://haloa.cc/zh-hans/apps/haloa/)
[![签名公证](https://img.shields.io/badge/Apple-%E5%B7%B2%E7%AD%BE%E5%90%8D%E5%85%AC%E8%AF%81-5856D6?style=flat-square)](#安装与安全说明)
[![官网主页](https://img.shields.io/badge/%E5%AE%98%E7%BD%91-haloa.cc-1D2C4A?style=flat-square)](https://haloa.cc/zh-hans/apps/haloa/)

**[官方网站与在线交互演示](https://haloa.cc/zh-hans/apps/haloa/)** &nbsp;·&nbsp; **[下载最新版安装包](https://github.com/Mazrer/Haloa-Tool/releases/latest)** &nbsp;·&nbsp; **[提交问题反馈](https://github.com/Mazrer/Haloa-Tool/issues/new/choose)**

</div>

<p align="center">
  <img src="assets/hero-showcase.png" alt="Haloa Tool 概览面板、双风扇控制与应用内存管理" width="100%" />
</p>

---

## 核心亮点

### 1. 菜单栏跑猫动效与系统状态一览
- **双独立菜单栏项目**：状态字符与数值栏相互独立，可自由搭配显示 **CPU、内存、存储使用率、电量** 与 **实时上传/下载网速**。
- **8 种内置动效 + 自定义 PNG 序列**：包含小猫、小狗、史莱姆、水滴、咖啡、牛顿摆、发动机、麻薯等动效角色、4 种旋转符号，以及自定义 PNG 帧动画，节奏随 CPU 负载平滑变化。
- **一眼掌握核心状态**：CPU 使用率、内存占比与压力状态条、真实外网接口上下行网速（自动过滤回环与虚拟隧道干扰）、iPhone 风格电池图标、磁盘占比、风扇转速与 VPN 状态。

### 2. 双风扇调节与稳态温度排行
<p align="center">
  <img src="assets/fan-thermal.png" alt="Haloa Tool 左右双风扇调节与稳态温度排行" width="92%" />
</p>

- **左右双风扇独立控制**：支持在**系统控制**、**Haloa 自动**（按温度曲线智能调速）与**低 / 中 / 高**预设档位间切换，始终尊重硬件过热保护机制。
- **关键传感器集中显示**：同屏呈现 CPU / GPU 最高温度以及电池、存储、风道、无线模块温度。
- **非对称热惯性稳态温度排行**：综合内核 CPU 时间、空闲唤醒次数与磁盘写入计算热负荷，用慢速冷却平滑 1–2 秒偶发毛刺，揪出真正的持续发热应用。
- **无需终端命令行**：仅在主动开启调速时通过 Apple 原生 `SMAppService` 请求注册随包 Helper（`org.marzer.HaloaTool.FanControlHelper`），不启用也可零权限使用全部监控功能。

### 3. 应用级网速拆解与磁盘详情
<p align="center">
  <img src="assets/monitor-network-storage.png" alt="Haloa Tool 应用网速占用排行与本机磁盘详情" width="92%" />
</p>

- **实时网速占用排行**：支持拆包识别各应用与代理流量的上传/下载带宽占比，短时重开保留最近缓存。
- **本机启动盘详情**：直接显示启动盘名称、文件系统（如 `APFS`）、使用率以及「已用 / 可用 / 总容量」与系统可清除空间提示。
- **外接硬盘安全推出**：自动识别已连接外接设备与多卷分区，常规安全推出，被占用时不强制破坏数据。

### 4. 应用内存 / CPU 管理与原生设置中心
<p align="center">
  <img src="assets/settings-window.png" alt="Haloa Tool 设置中心界面" width="92%" />
</p>

- **前 10 高占用应用管理**：按内存或 CPU 排序查看主要进程归属合并结果，支持多选退出闲置应用与**受保护应用**防误关名单。
- **智能清理缓存**：尝试回收系统可丢弃内存缓存，不删除任何个人文件，也不强制退出应用。
- **原生 macOS 设置中心**：支持外观模式切换、**多语言即时切换（跟随系统 / 简体中文 / 繁體中文 / English）**、登录启动、隐藏 Dock 图标与采样间隔自定义。

---

## 多语言支持（简体中文 / 繁體中文 / English）

可在「**设置 → 通用设置 → 语言**」中一键即时切换 **简体中文**、**繁體中文** 与 **English**（默认跟随系统语言），无需重启软件即可实时生效：

<p align="center">
  <img src="assets/showcase-zh-hant.png" alt="Haloa Tool 繁體中文介面" width="96%" />
</p>

<p align="center">
  <img src="assets/showcase-en.png" alt="Haloa Tool English Interface" width="96%" />
</p>

---

## 安装与安全说明

1. **获取安装包**：
   - **海外直链 / GitHub 用户**：前往 **[GitHub Releases](https://github.com/Mazrer/Haloa-Tool/releases/latest)** 下载已签名公证的通用架构 `.dmg`（支持 Apple Silicon 与 Intel）。
   - **中国大陆用户**：访问官网 **[haloa.cc/zh-hans/apps/haloa/](https://haloa.cc/zh-hans/apps/haloa/)** 获取网盘分流与最新更新通知。
2. **安装步骤**：打开 `.dmg` 镜像，将 `Haloa Tool.app` 拖入「应用程序（Applications）」后打开使用。
3. **系统要求**：**macOS 14.0 或更高版本**，原生支持 Apple 芯片与 Intel Mac。
4. **免费与安全承诺**：软件**所有功能完全免费**，不含任何订阅、内购或付费激活码；正式包已通过 Developer ID 签名与 Apple 公证，无需关闭 SIP 或运行任何 `sudo` 脚本。

---

## 关于本仓库（闭源免费分发）

- **100% 免费共享**：Haloa Tool 是纯粹免费分享给 Mac 用户的效率工具。
- **仓库用途**：本仓库用于公开托管正式公证安装包（Releases）、版本更新日志、使用文档与 Issue 反馈入口。
- **为何暂不开放源码**：主工程直接依赖 Haloa 内部多款应用共用的私有 UI 组件库（`MarzerUI`），因此主仓库代码不公开；我们对所有参考与使用的上游开源项目均在 [`NOTICES.md`](NOTICES.md) 中完整署名致谢。

---

## 致谢与开源许可

Haloa Tool 的实现基于或参考了以下优秀开源项目，完整协议正文与声明见 [`NOTICES.md`](NOTICES.md)：

- **[RunCat Neo](https://github.com/runcat-dev/RunCatNeo)** *(Apache-2.0)* — 基础代码架构与菜单栏跑猫机制
- **[SystemInfoKit](https://github.com/Kyome22/SystemInfoKit)** *(Apache-2.0)* — 系统硬件状态采集底座
- **[Stats](https://github.com/exelban/stats)** — 传感器映射与 SMC 读取参考
- **[Vitals](https://github.com/imeelinew/Vitals)** — 应用进程与资源管理参考
- **[Kick](https://github.com/ofbakirci/kick)** — 外接磁盘识别与安全推出参考
- **[swift-async-algorithms](https://github.com/apple/swift-async-algorithms)** & **[swift-collections](https://github.com/apple/swift-collections)** *(Apache-2.0)*

---

<div align="center">

### 更多 Haloa 独立 Mac 应用

欢迎访问官网 **[haloa.cc](https://haloa.cc/)** 体验网页版交互演示及 Haloa 旗下更多 Mac 工具（AirCalendar、PasteNook、Clipture、TeachingInk、EchoKeys、LociMark、Haloa Astro）。

使用反馈或建议请提交 [Issue](https://github.com/Mazrer/Haloa-Tool/issues) 或发送邮件至 **[hello@haloa.cc](mailto:hello@haloa.cc)**。

</div>
