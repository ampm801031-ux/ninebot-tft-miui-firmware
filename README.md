# 九号 TFT 2.5.15「米系」仪表主题固件

> **Ninebot TFT 2.5.15 · MIUI-Style Dashboard Theme Firmware**
>
> 平台：**BES2003**（Cortex-M33 AP + 双核 Cortex-A7，NuttX + LVGL）
> 适用设备：九号（Segway-Ninebot）电动两轮车 **TFT 彩色仪表** 系列
> 仓库内容：米系固件 · 主题资源包 · 安卓 / iOS 刷写工具 · 界面预览

---

## 📌 置顶：开源 NTM 动态主题制作工具

> **工具仓库**：**[shaun071212-cell/MiOS-NTM-Theme-Design](https://github.com/shaun071212-cell/MiOS-NTM-Theme-Design)**（含网页原型模板、`ntm_sdk.py` 打包器与 `ntm_preview.py` 离线预览对拍工具）

- **致谢**：特别感谢 **[@shaun071212-cell](https://github.com/shaun071212-cell)** 协助制作并开源本套 NTM 动态主题制作工具链。
- **关于 `spec` 规范的声明**：该仓库内的 `spec/` 设计与动效规范**仅供参考，均为本人（`ampm801031-ux`）个人意见，与工具作者无关**。如果觉得 `spec` 规范不够合适或过于束缚，可自行删去相关规范部分，**仅保留核心的主题制作、打包与预览工作流**即可。
- **AI 制作推荐**：推荐使用 **Agent Harness**（支持本地文件读写、终端执行构建校验与截图预览闭环的智能体环境/CLI）搭配目前效果较好的**三大家旗舰 AI（Claude / OpenAI GPT·Codex / Google Gemini）**来跑完整套主题制作工作流。
- **实战参考主题（KTM 赛道 · 大数字）**：制作主题时可以直接参考本仓库内的 **[`themes/ktm_track_big/`](themes/ktm_track_big/)**（源码路径：`themes/ktm_track_big/`，内含网页原型 `index.html`、`build_ktm_track_big.py` 编译脚本、字体、验证报告与成品 [`ktm_track_big.ntm`](themes/ktm_track_big/ktm_track_big.ntm)）。这个主题就是通过上述工作流**直接把设计文件丢进去**做的：**10 分钟**就做完了初版原型，小调了 **2 版**、微调了 **4～5 版**之后生成主题文件，再经实机测试调整了 **2～3 次**就复刻完了——在此感谢 **王ly** 开源的设计文件！

---

## 🎨 社区第三方主题分享

> 说明：以下主题均由**社区其他开发者独立制作并开源分享**（非本仓库作者制作），欢迎前往对应作者的 GitHub 仓库查看详情、下载 `.ntm` 主题包并点 Star 支持！

| 主题名 | 主题预览 | 作者 | 作者 GitHub |
| :-- | :--: | :--: | :-- |
| [**鸣潮 · 爱弥斯（星海唱片）**](https://github.com/huoranxuanyuan/MiOS-NTM-Aemeath) | <a href="https://github.com/huoranxuanyuan/MiOS-NTM-Aemeath"><img src="https://raw.githubusercontent.com/huoranxuanyuan/MiOS-NTM-Aemeath/main/previews/record.png" width="260" alt="鸣潮 · 爱弥斯（星海唱片）"/></a> | `huoranxuanyuan` | [@huoranxuanyuan](https://github.com/huoranxuanyuan) · [主题仓库](https://github.com/huoranxuanyuan/MiOS-NTM-Aemeath) |
| [**鸣潮 · 爱弥斯（隧者装甲）**](https://github.com/huoranxuanyuan/MiOS-NTM-Aemeath) | <a href="https://github.com/huoranxuanyuan/MiOS-NTM-Aemeath"><img src="https://raw.githubusercontent.com/huoranxuanyuan/MiOS-NTM-Aemeath/main/previews/armor.png" width="260" alt="鸣潮 · 爱弥斯（隧者装甲）"/></a> | `huoranxuanyuan` | [@huoranxuanyuan](https://github.com/huoranxuanyuan) · [主题仓库](https://github.com/huoranxuanyuan/MiOS-NTM-Aemeath) |

---

## 一、更新记录

### 2026-12-20 - v1.6.2 固件、刷写工具与来电通话交互修复

- **修复来电响铃通知与蓝牙通话全流程交互（对齐原厂 2.5.15）**：手机来电响铃阶段（`bts_incoming_status == 1 / 6`）实时弹出持续可操作的来电界面与操作提示，支持**滚轮向下接听**、**滚轮向上拒接/挂断**；接通通话阶段（`bts_incoming_status == 2`）持续显示联系人与通话计时，支持**按滚轮确认键挂断**、**滚轮上下键调节通话音量**并联动音量 HUD 反馈
- **开放 NTM1 通话状态寄存器与纯净 `DYN_POPUP_BODY` 子索引接口**：新增只读通话寄存器 `EXT_CALL_STATE (285)`（`0=空闲, 1=来电响铃, 2=通话中`）与 `EXT_CALL_ELAPSED_S (286)`（通话秒数）；`DYN_POPUP_BODY (4)` 默认 `sub_idx = 0` 输出不拼操作提示语的干净正文，并开放 `sub_idx = 1` 纯联系人 `"姓名 (号码)"` 与 `sub_idx = 2` 通话计时 `"MM:SS"`；`eva_system01.ntm` 同步接入来电响铃与通话中双态交互弹窗
- **修正设置菜单「动能回收」三档选项文案**：对齐原厂 2.5.15 车辆属性语义，将米系内置设置与 NTM 设置页中的动能回收三档文案修正为 **「关闭 / 弱 / 标准」**
- **升级提醒**：重新上传新版主题不会自动覆盖正在启用中的旧主题槽位，更新 `eva_system01.ntm` 时请在刷写软件主题管理中**先切回内置或主动删除旧主题槽位**后再上传启用新版

### 2026-12-19 - v1.6.1 固件、刷写工具与 EVA 倒车动画更新

- **蓝牙多媒体未连接音量守卫 & NTM1 音量接口开放**：对齐原厂 2.5.15 规则，蓝牙多媒体未连接时在音乐页拨滚轮上/下键不再弹音量提示且不下发音量指令；新增只读音量寄存器 `EXT 136..139` 与 `NTM_FLAG_CUSTOM_VOLUME (1<<12)`（未声明该标志的旧外置主题由固件自动叠显约 3 秒音量提示窗，EVA 主题同步接入自绘 NERV 音量 HUD）
- **NTM1 原厂级天气预报寄存器与 20 枚内置 `30×38` 天气图标**：开放天气只读寄存器 `EXT 280..284`、动态天气文本槽 `DYN_WEATHER_TEXT (9)` 并修正昼夜极性，同时在 `HOST_BODY_TB_ICON (11)` 中扩展 `TB_ICON 20..39` 共 20 枚内置 `30×38` 原厂级天气图标掩码（晴/夜晴/多云/雨/雪/雾/霾/雷阵雨等）
- **NTM1 独立倒车状态寄存器 `EXT_IND_REVERSE (198)` & EVA 红色氮气倒车动画**：60 FPS 直接映射车辆真实倒车状态，与 ~3 秒系统通知超时彻底解耦（保持 `NR_GEAR_ID` / `NR_READY` 编码兼容）；米系内置界面支持实时 `R` 挡倒车显示；`eva_system01.ntm` 接入红色氮气风格倒车界面（中央显示「倒車中」与 `REVERSE 倒車模式`，持续超 3 秒保持红底不切紫并自动屏蔽冗余系统倒车提示条，退出后平滑恢复常规驾驶舱）
- **升级提醒**：重新上传新版主题不会自动覆盖正在启用中的旧主题槽位，更新 `eva_system01.ntm` 时请在刷写软件主题管理中**先切回内置或主动删除旧主题槽位**后再上传启用新版

### 2026-12-19 - v1.6.0 固件、刷写工具与内置三主题更新

- **NTM1 顶部状态栏全自定义与 20 枚原厂状态图标开放**：新增 `NTM_FLAG_CUSTOM_TOPBAR (1<<11)`、扩展状态寄存器 `EXT 189 / 194..197` 与 `HOST_BODY_TB_ICON (11)` 绘制接口，向 `.ntm` 主题直接开放 20 枚原厂车规状态图标掩码（自由排版与着色）；未声明该标志的旧版主题 100% 沿用固件默认顶栏
- **NTM1 顶部提示 / 故障 / 来电弹窗自定义（`PROG_POPUP`）**：新增 `NTM_FLAG_HAS_POPUP (1<<10)`、`NTM_PROG_POPUP (10)`、`EXT 130..135` 与 `DYN 13..16`，`eva_system01.ntm` 率先接入 NERV/MAGI 战术提示弹窗
- **米系动能回收标题修复 & EVA 设置页去闪烁（Issue #51）**：修复米系动能回收状态下「动能回收」偶发折行错位，补强 `face_zh -> face_num` XIP 字库回退与 ARMv7-A SMP `DCCIMVAC` 缓存回写；固件为外置静态弹窗增加 0Hz 防抖跳帧，配合 EVA 预烘焙无压缩设置页字库彻底根治多处文字闪烁与时钟漏帧
- **米系恢复 3 秒音量 `+/-` 提示弹窗 & NTM1 电压接口扩展**：米系内置界面全路径恢复约 3 秒自动隐藏的右上角音量加减图标；NTM1 新增电池包/12V 辅助电压浮点与毫伏寄存器（`EXT 190..193`）及 `NTM_FMT_2DEC (21)` 两位小数格式化
- **刷机工具内置三套成品主题一键上传**：`miosflasher v1.6.0` 内嵌 **`eva_system01.ntm`（EVA 战术蜂窝）**、**`bmw_id8.ntm`（BMW iDrive 8）** 与 **`ktm_track_big.ntm`（KTM 赛道 · 大数字）**，支持卡片 4 一键上传并启用
- **升级提醒**：重新上传新版主题不会自动覆盖正在启用中的旧主题槽位，更新主题时请在刷写软件主题管理中**先切回内置或主动删除旧主题槽位**后再上传启用新版

### 2026-12-17 - v1.5.0 固件、刷写工具与全自绘弹窗主题更新

- **NTM1 虚拟机消息 / 导航 / 设置全自绘扩展**：开放消息队列、导航状态、完整设置分类/行元数据及设备投屏诊断只读扩展寄存器（`EXT 100..279`）、动态 UTF-8 文本槽（`DYN 0..29`，支持动态索引、超宽省略截断与位移透明度联动）、矢量路口转向图标（`HOST_BODY_NAVI_ICON`）与原生设置页入口 `PROG_MODAL_SET (9)`，主题可彻底脱离固件卡片布局自主绘制全部页面，并 100% 向后兼容旧版 `.ntm` 主题包
- **EVA 10 程序全原生弹窗升级 + Release 附带 KTM 赛道主题**：`eva_system01.ntm` 全面升级为 10 程序原生自绘消息/导航/设置页并在音乐弹窗新增实时歌词行；本次 [v1.5.0 Release](https://github.com/ampm801031-ux/ninebot-tft-miui-firmware/releases/tag/v1.5.0) 额外附带适配 10 程序全自绘架构的 **`ktm_track_big.ntm`（KTM 赛道 · 大数字）** 主题包供下载体验
- **KTM 赛道主题完整源码与自适应功率尺带入库**：[`themes/ktm_track_big/`](themes/ktm_track_big/) 已完整上传至本仓库（含 `index.html`、`build_ktm_track_big.py`、字体、多场景/QEMU 验证图与成品 [`ktm_track_big.ntm`](themes/ktm_track_big/ktm_track_big.ntm)，支持默认 `2000 W` 起步、按实机峰值自动顶高的自适应功率上限与 7 档动态刻度密度尺带，以及顶栏 `READY` / `MAX` 居中徽章）
- **车载蓝牙歌词与蓝牙耳机播控修复（Issue #34）**：修复手机开启「车载蓝牙歌词」（`<歌名> - <歌手>` 及 `\n` 双行滚动歌词）时歌名被歌词覆盖的问题；修复手机连蓝牙耳机听歌时仪表显示「已暂停」/播放按钮回弹以及进度条停滞不动的问题（支持滚动歌词识别播放态、滚轮播放/暂停持久锁存及总线进度冻结时 60Hz 平滑软推演）
- **升级提醒**：重新上传新版主题不会自动覆盖正在启用中的旧主题槽位，更新 `eva_system01.ntm` 时请在刷写软件主题管理中**先切回内置或主动删除旧主题槽位**后再上传启用新版；`ktm_track_big.ntm` 需配合 `v1.5.0` 固件使用

### 2026-12-16 - v1.4.0 固件、刷写工具与 EVA 主题更新

- **外置主题引擎扩容与底层特效升级**：单主题包上限由 `384 KB` 提升至 `1 MB`（先释放后加载消除双份堆峰值），支持无损 A8 RLE 精灵/字库压缩、通用 2D 内置特效指令集（裁剪/线段/圆弧/多边形/路径/旋转精灵/渐变光晕/数学扩展/子程序）、双闪寄存器 `NR_HAZARD (41)` 与外置主题自定义待机充电页 `PROG_CHARGE (8)`
- **开机充电与待机充电动画解耦**：开机解锁状态下插充不再强制锁死全屏，可正常操控菜单与卡片（EVA 主题同步支持开机绿光充电条与待机全屏绿光充电界面）
- **投屏顶栏 HUD 与行车体验优化**：投屏导航期间顶栏中央新增车速与档位简洁显示；支持坡道驻车 `H` 档显示、新国标 `25 码限速模式` 掉电记忆、顶栏气温 `°C` 单位显示、手机连蓝牙耳机时的音乐播控状态同步、手机来电弹窗独立提示（修复误报胎压异常）、当前行程时长 `hh:mm` 格式与去闪烁修复
- **多槽位外置主题切换与回切内置加固**：修复安装多套外置主题后设置页/手机端切回内置默认主题异常、删除重传槽位切换报槽位不一致及后台转正后列表按钮版本过期问题
- **升级提醒**：重新上传新版主题不会自动覆盖正在启用中的旧主题槽位，更新 `eva_system01.ntm` 时请在刷写软件主题管理中**先切回内置或主动删除旧主题槽位**后再上传启用新版

### 2026-12-15 - v1.3.0 固件、刷写工具与 EVA 主题更新

- 修复蓝牙音乐播放/暂停显示状态反转问题（对齐原厂 `status==2` 播放、`1/3` 暂停极性）
- 修复远光灯常亮显示为近光灯问题（接入原厂 `auto_high_beam` 四态大灯），补全米系与 EVA 顶栏全套功能指示灯并拉宽图标间距余量
- 优化 EVA 主题氮气逻辑：保持原始氮气算法与菜单延时，红色氮气持续 3 秒后自动进入紫色氮气，松油门即时退出
- 重构底层主界面滚轮逻辑：主仪表未打开卡片时滚轮上/下切换菜单、左/右直接切歌（米系与 EVA 主题均生效；进入设置或功能卡片后保留原有上下左右五向逻辑）
- 修复解锁驻车态插充需等待约 3 分钟才出现充电动画的问题（插枪立即触发充电动画、拔枪即退）
- **升级提醒**：重新上传新版主题不会自动覆盖正在启用中的旧主题槽位，更新 `eva_system01.ntm` 时请在刷写软件主题管理中**主动删除旧主题**后再上传新版

### 2026-12-15 - v1.2.0（重发版）固件、刷写工具与 EVA 主题修复

- **重发修复**：修复 16869 外置主题无线上传中途断开与「响应包头校验不匹配」问题（默认启用 UDP 16869 单包传输、分页目录查询与断点自动重连切换；已安装初版 v1.2 的用户可直接覆盖安装新版 APK 并重新刷入固件）
- 修复 EVA 主题音乐界面左键上一首与确认键播放/暂停失效问题，移除音乐弹窗底部多余提示
- 修复 EVA 主题激活状态下蓝牙投屏黑屏问题
- 修复外置主题偶发开机回退默认主题问题，新增内置显示偏好掉电记忆（氛围背景/功率单位/地平线/氮气/亮度）
- **升级提醒**：重新上传新版主题不会自动覆盖正在启用中的旧主题槽位，请在刷写软件主题管理中**主动删除旧主题**（先切回内置或上传新主题后将旧主题槽位删除）

### 2026-12-14 · 新增固件、刷写工具与 EVA 主题

| 类型 | 新增文件 | 说明 |
| :-- | :-- | :-- |
| 固件 | [`firmware/mios-tft.bin`](firmware/mios-tft.bin) | 米系固件新版，更新 A7 PSRAM XIP 资源镜像（内含新主题资源） |
| 工具 | [`apk/miosflasher.apk`](apk/miosflasher.apk) | 安卓端刷写工具，经 BLE / Wi-Fi Direct 与仪表通信 |
| 主题 | [`themes/eva_system01.ntm`](themes/eva_system01.ntm) | **EVA 战术蜂窝**主题包（`NTM1` 容器） |
| 预览 | [`previews/`](previews) | 3 张新主题实机效果图：主界面 / 换档极速 / 氮气驱动 |
| 文档 | 本 README | 新增 **「如何把主题上传到 TFT 屏幕」** 操作步骤（刷写软件上传流程） |

### 2026-12-13 · 初次归档

- 固件本体 [`tft_2.5.15_firmware.bin`](tft_2.5.15_firmware.bin)
- 4 张米系界面截图（主仪表盘 / 高能输出 / 设置 / 实时功率）
- 界面功能介绍与免责声明

---

## 二、本次新增资源

<p align="center">
  <img src="previews/eva_system01_01-main.png" width="48%" alt="EVA 主题主界面"/>
  <img src="previews/eva_system01_02-gear-full.png" width="48%" alt="EVA 主题换档极速"/>
</p>

### 1. 固件：`firmware/mios-tft.bin`

OTA 打包件（ZIP 容器），结构与此前一致，共 4 个 NuttX 镜像 + 4 个 MD5 校验：

| 包内文件 | 大小 | 变化 |
| :-- | --: | :-- |
| `nuttx_ap.bin` | 2,424,700 | 同此前 AP |
| `nuttx_a7.bin` | 197,092 | 同此前 A7 |
| `nuttx_ota.bin` | 507,468 | 同此前引导镜像 |
| `nuttx_a7_psram_xip.bin` | 4,698,116 | **已更新**，资源镜像内容变化（新主题素材） |

```text
文件大小 : 4,160,624 字节
SHA-256  : C00844A285EEA982A388307FDA6DBB584A6C417A9898238932CB5CBCE95A09E0
```

### 2. 刷写工具：`apk/miosflasher.apk`

安卓端固件刷写工具，申请 `BLUETOOTH_LE` / `WIFI_DIRECT` / 定位与网络权限，用于与仪表建立通道并推送固件包；内置 **EVA 战术蜂窝**、**BMW iDrive 8**、**KTM 赛道 · 大数字** 三套 `.ntm` 主题一键上传。

> **⬇ 直接下载（Release）**：[`miosflasher_v1.6.2.apk`](https://github.com/ampm801031-ux/ninebot-tft-miui-firmware/releases/download/v1.6.2/miosflasher_v1.6.2.apk)
> ｜ [Release 说明页](https://github.com/ampm801031-ux/ninebot-tft-miui-firmware/releases/tag/v1.6.2)

```text
文件大小 : 15,687,664 字节
SHA-256  : 4B7CAB91553623F7D104EDCEE2200B4AACF3570BAC4941A4D5042B982DA28D68
```

### 2.1 iOS 版刷写工具：`ios/`（miosflasher iOS · SwiftUI 重制）

把 `miosflasher_v1.6.2.apk` 协议级逆向重写为 Swift / SwiftUI 的 iOS 实现：BLE 认证（Encryption2 临时配对）、固件 OTA（TCP 16868，D2X5 四分区 A/B 包）与主题管理（MTH1，TCP/UDP 16869）与安卓版逐字节一致；构建时同样注入 v1.6.2 固件包与三套成品主题。iOS 受系统限制无法自动加入车机热点，需在系统设置中手动连接；配对密钥保存在 Keychain。

- 源码目录：[`ios/`](ios/)（App / 协议核心 MiOSFlasherCore / 上游自动同步脚本 / XcodeGen 工程）
- 未签名 IPA 与 Releases：[xmgzxmgz/mios-flasher-ios](https://github.com/xmgzxmgz/mios-flasher-ios)（[v1.6.2 Release](https://github.com/xmgzxmgz/mios-flasher-ios/releases/tag/v1.6.2)，自签后安装）

### 3. 内置主题包：`themes/*.ntm`

以下三套 `NTM1` 主题包均已随 `v1.6.2` 同步发布并直接内置于 `miosflasher v1.6.2`（支持一键上传，亦可单独下载手动导入）：

| 主题包 | 显示名 | 大小 | SHA-256 |
| :-- | :-- | --: | :-- |
| [`themes/eva_system01.ntm`](themes/eva_system01.ntm) | **EVA 战术蜂窝**（含双态来电响铃/通话交互弹窗、红色氮气「倒車中」倒车动画、NERV 音量/提示弹窗与 0Hz 防闪烁设置页） | 439,936 字节 | `549F2597DDF945C2E908C7F545DD04BFB6306F0D23CEA222E88548C64B15FDFC` |
| [`themes/bmw_id8.ntm`](themes/bmw_id8.ntm) | **BMW iDrive 8** | 950,664 字节 | `D0BFC31A0DBBD896E9B9138DAB099427E02B62E765EE2D4C56B428E2DB511F1A` |
| [`themes/ktm_track_big.ntm`](themes/ktm_track_big.ntm) | **KTM 赛道 · 大数字** | 482,000 字节 | `DE5BF4AD90FB6C656D62E5077027C0D66138DC281A2187200BC4C33E960A2E05` |

其中 `eva_system01.ntm` 整体为 EVA 初号机配色：黑色蜂窝底纹 + 荧光橙 / 荧光绿描边，中英双语标签：

| 页面 | 特征 |
| :-- | :-- |
| 主界面 | 内部电源 `76%` 电池条、续航 `41 km`、同步率 `SYNC 100%`、中央速度大字、助力档 `A` 六边形、输出 `0.0 kW` 与峰值、底部双胎压 `2.4 / 2.5 bar` 与实时波形 |
| 换档极速 | 顶部 `換檔 GEAR UP 03 → 05` 红色横幅、`X1 極速 MODE: FULL`、档位同步 `68%`、右侧功率条与 `OUTPUT` |
| 氮气驱动 | 紫色蜂窝背景 + 上下滚动「超載 / 氮气驱动 / 暴走」警示带，中央大号速度 `26 KM/H` |
| 倒车模式 | 红色蜂窝呼吸底纹 + 上下反向滚动「警告 / 倒車注意」警示带，中央 CRT 扫描线大字「倒車中」 |

### 4. 如何把主题上传到 TFT 屏幕（用刷写软件）

主题包 `.ntm` 不能直接放进手机里的普通文件夹就完事，**必须通过刷写软件 `miosflasher` 上传到 TFT 仪表**，流程如下：

1. **装软件**：安装 [`apk/miosflasher.apk`](apk/miosflasher.apk)（[Release 直链下载](https://github.com/ampm801031-ux/ninebot-tft-miui-firmware/releases/download/v1.6.2/miosflasher_v1.6.2.apk)），安装时允许「未知来源应用」。
2. **授权**：首次打开授予 **蓝牙 / 附近设备 / 定位** 权限，否则扫描不到仪表。
3. **准备仪表**：TFT 仪表通电点亮、保持未锁车状态，手机靠近仪表（1～2 米内）。
4. **打开刷写软件并连接**：在 `miosflasher` 内扫描设备，选中目标 TFT 仪表并建立 Wi-Fi Direct 直连。
5. **一键上传或导入本地 `.ntm`**：在卡片 4「外部主题管理与无线上传」中，可直接点击内置的 **EVA 战术蜂窝 / BMW iDrive 8 / KTM 赛道 · 大数字** 一键上传按钮，或点击「选择本地 `.ntm` 主题包」选取任意第三方主题上传。
6. **上传到 TFT**：等待上传与校验进度条走完，软件会自动激活并刷新已装主题列表。
7. **生效**：上传完成后仪表即时热切换生效（支持防变砖试跑自动保护）；如需回退，点击「切回内置默认主题」或在仪表设置中切换即可。

> ⚠️ **更新主题提醒**：上传新版 `.ntm` 不会自动覆盖当前正在使用中的旧主题槽位，更新主题时请在 `miosflasher` 主题列表中**主动删除旧的主题槽位**。
> ⚠️ 上传过程中**保持仪表供电、不要锁车、不要远离蓝牙范围**；中途断开可能导致主题残缺，重试前先给仪表断电重启一次。
> 主题包需与仪表固件版本匹配（本仓库主题适配 `tft_2.5.15` / `mios-tft`），跨版本上传可能显示异常。

---

## 三、米系 UI 界面预览

<p align="center">
  <img src="images/01-dashboard-main.png" width="48%" alt="主仪表盘"/>
  <img src="images/02-dashboard-high-power.png" width="48%" alt="高能输出模式"/>
</p>
<p align="center">
  <img src="images/03-settings-vehicle-control.png" width="48%" alt="设置 · 车辆控制"/>
  <img src="images/04-performance-live-power.png" width="48%" alt="性能与行程 · 实时功率"/>
</p>

整体采用「**米系 UI**」视觉语言：纯黑底、圆角卡片、蓝色胶囊开关、超大字号数字，以颜色表达状态语义（绿 `READY` / 红 `运动`），
并配合点阵光效、渐变功率环、实时功率曲线等动效。

- **顶部**：电量与剩余续航（`82%` / `65km`）、近光灯、`TCS`、`ABS`、`READY`、蓝牙音乐、4G 信号、环境温度 `26℃`、时间 `23:42`。
- **底部**：总里程 `2609.0km`、前胎 `2.4bar / 28℃`、后胎 `2.6bar / 31℃`、五个页签（车辆信息 / 行程 / 主仪表 / 音乐 / 设置）、当前骑行模式。

---

## 四、界面与功能

### 1. 主仪表盘

![主仪表盘](images/01-dashboard-main.png)

- **中央超大车速** + `km/h`，两侧弧形刻度环（0～50，40 处红色警戒线）。
- **左侧**：单次里程 `0.1 km`、骑行时长 `0h 25 min`。
- **右侧**：档位圆标 + **瞬时功率** `34 W` 与渐变进度条。
- **底部**：红色渐变光晕，呼应 `运动` 模式。

### 2. 高能输出模式

![高能输出模式](images/02-dashboard-high-power.png)

- 左右**金色点阵矩阵**随功率呼吸点亮。
- 车速放大至 `41`，标题切换「**高能输出**」并显示 `2850 W`。

### 3. 设置 · 车辆控制

![设置 · 车辆控制](images/03-settings-vehicle-control.png)

| 设置项 | 功能说明 |
| :-- | :-- |
| **25 码限速模式** | 仪表车速上限锁定显示为 `25 km/h`（国标电自合规显示） |
| **驻车感应** | 监测边撑是否收起，关闭后仍可正常骑行 |
| **坐垫感应** | 检测乘员状态，防止误触转把 |
| **TCS 防滑控制** | 实车总线已开启时，可在九号出行 App 内调整 |
| **ABS 制动系统** | 实车总线已开启时，可在九号出行 App 内调整 |
| **自动上锁延时** | `2s / 3s / 5s / 10s / 15s / 25s / 40s / 60s` 分段选择 |

### 4. 性能与行程 · 实时功率

![性能与行程 · 实时功率](images/04-performance-live-power.png)

- 数据卡：**当前功率** `88 W`、**峰值输出** `3757 W`、**峰值回收** `0 W`。
- **实时功率曲线**：`+100%` / `-REG` 双轴标注与 `0 W` 基准线。

---

## 五、固件包信息汇总

| 固件 | 大小 | SHA-256（前 16 位） | 备注 |
| :-- | --: | :-- | :-- |
| `tft_2.5.15_firmware.bin` | 4,116,326 | `E4FE099CA788B1B9` | 初版米系固件 |
| `firmware/mios-tft.bin` | 4,160,624 | `C00844A285EEA982` | v1.6.2，修复蓝牙来电响铃/通话全流程滚轮操作、动能回收三档文案，新增 NTM1 通话状态寄存器与纯净 DYN_POPUP_BODY 接口 |

---

## 六、目录结构

```text
ninebot-tft-miui-firmware/
├── README.md
├── tft_2.5.15_firmware.bin          # 初版固件
├── firmware/
│   └── mios-tft.bin                 # 新版米系固件
├── apk/
│   └── miosflasher.apk              # 安卓刷写工具
├── ios/                             # iOS 版刷写工具（SwiftUI 重制，源码）
├── themes/
│   ├── eva_system01.ntm             # EVA 战术蜂窝主题包
│   ├── bmw_id8.ntm                  # BMW iDrive 8 主题包
│   ├── ktm_track_big.ntm            # KTM 赛道 · 大数字主题包
│   └── ktm_track_big/               # KTM 赛道 · 大数字主题参考示例与成品包
├── previews/                        # 新主题实机预览（3 张）
└── images/                          # 米系 UI 界面截图（4 张）
```

---

## 七、刷写前请注意

1. 固件与主题包须与设备型号、仪表版本严格匹配，跨版本刷写存在变砖风险。
2. 刷写前完整备份原机固件，确保供电稳定、过程中不中断。
3. 主题包（`.ntm`）通过仪表或 App 的主题功能导入，避免与固件版本不匹配。
4. 本仓库内容均在实验环境中测试，未经实车长时间验证。

---

## 八、免责声明

**本项目所提供的一切固件、主题包、工具与文档，仅供个人学习、技术研究与交流探讨之用。使用者不得将其用于任何形式的商业盈利行为，亦不得用于任何违反法律法规的行为。**

本项目内容仅在实验环境中完成测试，未经实车、实机长时间验证，其功能完整性、稳定性与安全性均不作任何明示或默示的保证。**因刷写、改装或使用本项目内容所导致的仪表、主控、电池、线束等设备损坏，以及由此产生的一切直接或间接损失（含人身伤害、财产损失、交通事故及法律纠纷），本项目作者概不负责，亦不承担任何赔偿或修复义务。**

本项目与九号公司（Segway-Ninebot）及其关联企业无任何隶属、合作或授权关系；文中出现的商标、型号与固件名称，仅用于客观指称与技术说明。**若您不同意上述内容，请立即停止下载、使用并删除本仓库全部文件。**
