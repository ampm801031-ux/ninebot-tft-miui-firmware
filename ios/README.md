# miosflasher iOS（九号 TFT 2.5.15「米系」仪表固件 / 主题刷写器 · iOS 版）

把 Android 版 `miosflasher_v1.6.4.apk`（`com.mios.flasher`）**协议级逆向重写为 Swift / SwiftUI 的 iOS 实现**：BLE 认证（Encryption2 临时配对）、固件 OTA（TCP 16868，D2X5 四分区 A/B 包）与主题管理（MTH1，TCP/UDP 16869）与 Android 原实现逐字节一致，核心协议层有 36 项单测覆盖（含 v1.6.4 新增的 MTH1 `/data` 文件系统接口 `FS_STAT(48)` / `FS_LIST(49)` / `FS_DELETE(50)`）。

> 仅用于自己车辆仪表的固件升级与主题维护。刷机有风险，请确认 TFT 版本为 **2.5.15（0x025F）** 再操作。

## 目录结构

```text
ios/
├── App/                          SwiftUI 主程序（BLE 会话 / Wi-Fi OTA / 主题管理 / Keychain 配对密钥）
├── Packages/MiOSFlasherCore/     纯 Foundation 协议核心（Encryption2 / OTA / MTH1 + /data FS / D2X5 / NTM1 + 单测 + mios-validate）
├── Scripts/                      上游版本自动同步脚本（jadx 协议比对 → validate.py 校验 → 改写常量）
├── Support/                      Info.plist / entitlements
└── project.yml                   XcodeGen 工程描述（iOS 15+，arm64）
```

## 与 Android 版的差异

| 能力 | Android 原版 | iOS 版 |
| --- | --- | --- |
| BLE 连接 / Encryption2 认证 | ✅ | ✅ 一致（配对密钥存 Keychain） |
| 固件 OTA（TCP 16868） | ✅ | ✅ 一致（128 B 分块、批量 ack、断点续传、CRC 重传） |
| 主题管理（MTH1，16869） | ✅ | ✅ 一致（另加分片重试 / 断链续传 / 残包丢弃） |
| `/data` 容量 / 残留清理 / 文件管理 | FS_STAT / FS_LIST / FS_DELETE | ✅ 已移植（容量条、清理残留、只读保护文件管理） |
| 加入车机热点 | Wi-Fi Direct 自动 | ⚠️ **手动**：App 内读车机 Wi-Fi 参数 → 系统设置里手动连热点 → 回 App「测试连通」 |
| 内置固件 / 主题 | APK assets | 构建时从上游 Release 注入（源码仓库不存二进制） |
| 分发 | APK | 未签名 IPA（自签：AltStore / Sideloadly / TrollStore） |

## 构建

```bash
brew install xcodegen
xcodegen generate
open MiOSFlasher.xcodeproj        # 真机运行需自行配置签名 Team

# 只跑协议核心单测
cd Packages/MiOSFlasherCore && swift test
```

发布流程（GitHub Actions 云编译未签名 / ad-hoc / hotspot 三个 IPA）与最新版本见独立仓库：
**[xmgzxmgz/mios-flasher-ios](https://github.com/xmgzxmgz/mios-flasher-ios)** ｜ [Releases](https://github.com/xmgzxmgz/mios-flasher-ios/releases)

## 使用步骤

1. 安装 IPA（自签）→ 启动，授予蓝牙 / 本地网络权限。
2. 「扫描车辆」→ 选择九号设备 → 首次「临时配对」需 **60 秒内按一下车把按键**。
3. 点「通过蓝牙读取车机 Wi-Fi 参数」→ 系统设置 → 无线局域网 → 手动选择车机 SSID → 回 App 点「测试连通」。
4. 选固件包 →「校验固件包」→「开始刷机」（保持供电、不锁车、不切后台/不锁屏）；异常时用「原厂 2.5.15 回滚包」原路回退。
5. `/data` 容量：卡片 ④ 可刷新容量、一键清理残留、浏览 `/data` 并删除非系统文件（系统/原厂文件只读保护）。
6. 主题：刷新目录 → 上传 `.ntm` → 切换 / 删除槽位（新版主题不会自动覆盖旧槽位，需先切回内置或删除旧槽位）。

## 免责声明

本项目是对公开 APK 的协议级互操作实现，不含任何厂商私有密钥或后端服务。刷机、改主题可能造成仪表无法启动、车辆功能异常，风险自负；请勿在行车状态下操作。原 Android 项目、固件与主题版权归其作者所有。
