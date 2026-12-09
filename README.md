<div align="center">

<img src="Assets/AppIcon-1024.png" alt="微信截图恢复图标" width="112" />

# 微信截图恢复

**为 macOS 官方微信恢复系统截图与窗口捕获能力**

[![Platform: macOS 13+](https://img.shields.io/badge/macOS-13%2B-000000.svg?logo=apple)](https://www.apple.com/macos/)
[![Arch: Universal](https://img.shields.io/badge/Arch-arm64%20%2B%20x86__64-0A84FF.svg)](./scripts/package-macos-app.sh)
[![Swift 6](https://img.shields.io/badge/Swift-6.0-F05138.svg?logo=swift)](https://swift.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)
[![GitHub Releases](https://img.shields.io/github/v/release/Aanlik/wechat-screenshot-restore?label=Release)](https://github.com/Aanlik/wechat-screenshot-restore/releases)

</div>

---

## 项目简介

**微信截图恢复** 是一款仅适用于 macOS 的轻量级修复与回滚工具。它通过范围受限的 Objective-C 运行时组件，仅在官方微信进程内拦截 AppKit `NSWindow.setSharingType:` 的调用：当微信请求将窗口设为不可捕获（`0`）时，改为允许截图的 `1`，其余取值与调用原样透传。

### 安全与隐私边界

| 维度 | 说明 |
|---|---|
| 作用目标 | 仅限官方 `/Applications/WeChat.app`（核验 Tencent Team ID 与 Bundle ID） |
| 数据零接触 | **不读取**聊天记录、账号信息或微信沙盒容器数据 |
| 事务与回滚 | 安装前完整备份并校验腾讯原版，采用暂存验证后原子替换，支持一键恢复原版 |
| 系统权限边界 | 不修改系统 TCC、Gatekeeper 或隔离标记，也不自动启动微信 |

---

## 使用指南

> 前往 [GitHub Releases](https://github.com/Aanlik/wechat-screenshot-restore/releases) 下载打包好的 `微信截图恢复.app`，或按下方说明从源码构建。

1. **完全退出微信**：确保当前 `/Applications/WeChat.app` 已正常退出。
2. **预检与安装修复**：打开 `微信截图恢复.app`，核对预检状态后点击 **「备份并修复截图」**。安装器会先备份并核验腾讯原版，再原子替换主程序包。
3. **重开并验收**：手动打开微信，分别测试 macOS 系统截图（如 `⌘⇧4`）与微信自带截图是否恢复正常。
4. **若微信自带截图提示“无权限”**：
   - 前往 **系统设置 → 隐私与安全性 → 屏幕与系统音频录制**；
   - 删除列表中旧的微信授权条目，重新添加当前 `/Applications/WeChat.app`；
   - 完全退出微信后重新打开（改签或恢复原版后均可能需要重新绑定该授权）。
5. **一键恢复原版**：撤销修改前先正常退出微信，在工具中选择 **「恢复原版」** 即可还原官方 App 程序包。

> [!TIP]
> **实测观察（临时性限制）**：使用修复版后的第二天尝试恢复腾讯原版，发现反截图限制已解除、截图恢复正常。这表明该限制可能具有临时性（解除时机因环境而异）。建议过一段时间后尝试恢复原版验收；若仍受限，可重新安装修复版。

> [!WARNING]
> **签名与使用注意**：
> - 修复安装会将腾讯官方签名替换为本机 **ad-hoc 签名**，并为主程序增加运行时库加载例外；登录态、钥匙串读取、应用组身份或后续官方增量更新可能受影响。
> - 恢复原版会还原 App 程序包，但不会回滚在此期间产生的微信聊天或账户数据。
> - 发布包使用 ad-hoc 签名且未经 Apple 公证，首次打开时 Gatekeeper 可能提示“无法验证开发者”。

---

## 支持与验证范围

本工具 **仅支持 macOS 13+**（Apple Silicon / Intel 通用架构），**不适用于 Windows**。

| 微信版本 | Bundle 元数据 / Build | 验证状态 |
|---|---|---|
| WeChat `4.1.15` | build `270135` | ✅ macOS Apple Silicon 实测通过 |
| WeChat `4.2.0.12` | `CFBundleShortVersionString=4.2.0` / `CFBundleVersion=270348` | ✅ macOS Apple Silicon 实测通过 |

- 安装器会精确标记已验证的版本与 build 组合；**其他版本不会仅因版本号被硬性拦截**，只要支持的 Mach-O 架构与结构预检通过即可继续，并在安装前明确提示“未经实测”。

---

## 原理解析：为什么会出现截图限制？

1. **已验证机制（Window Sharing Type）**：本机 AppKit 对照测试表明，当微信窗口 `sharingType=0` 时 macOS 系统截图失败，设为 `1` 后立即成功；静态分析也在微信二进制中定位到传入 `0` 的 setter 调用路径（但尚无法证明所有微信窗口均触发该路径）。推测为微信主动将部分窗口排除在屏幕共享与捕获之外。
2. **待确认的触发假设**：限制出现前本机曾使用 Codex 等智能体对微信进行自动化操作，微信可能将此类控制识别为异常风险并开启反截图策略；但目前缺乏自动化操作前后的对比证据，二者因果关系尚未确认。
3. **关于“无权限”提示**：改签后微信自带截图出现“无权限”属于 TCC 对应用签名身份重新匹配权限的问题，与 `sharingType=0` 窗口限制相互独立。

---

## 从源码构建与项目结构

### 环境要求与打包

- **系统与工具链**：macOS 13 或更新版本、Swift 6 工具链（零第三方 Swift 包依赖）。

```sh
scripts/package-macos-app.sh
```

脚本会编译 `arm64` 与 `x86_64` 双架构产物并通过 `lipo` 合并为通用 App，输出至上级目录 `../微信截图恢复.app`。推送代码更新到 `main` 后，GitHub Actions（[build-macos.yml](.github/workflows/build-macos.yml)）会自动构建并上传保留 14 天的构建产物包；正式版本同步发布在 [GitHub Releases](https://github.com/Aanlik/wechat-screenshot-restore/releases)。

### 代码模块

```text
wechat-screenshot-restore/
├── Sources/
│   ├── WeChatScreenshotRestoreApp/        # SwiftUI 图形界面：展示预检、备份、风险提示与安装/回滚状态
│   ├── WeChatScreenshotRestoreCore/       # 路径边界校验 (PathGuard) 与核心守卫逻辑
│   ├── WeChatScreenshotRestoreInstaller/  # 安装事务：Team ID/签名/架构/进程校验、原子替换、CodeSigner 与 dylib 注入
│   └── WindowSharingRuntime/              # Objective-C 运行时动态库：仅对官方微信生效，按 AppKit selector 定位 setter
├── scripts/
│   └── package-macos-app.sh               # 双架构 Release 编译与 .app 打包脚本
├── Assets/                                # 应用图标与赞赏码资源
└── Package.swift                          # Swift Package Manager 清单
```

---

## 开源协议

本项目采用 **[MIT License](LICENSE)** 开源。

---

## 赞赏支持

如果本项目对你有帮助，欢迎微信赞赏支持：

<p align="center">
  <img src="Assets/wechat-sponsor.jpg" alt="微信赞赏码" width="260" />
</p>
