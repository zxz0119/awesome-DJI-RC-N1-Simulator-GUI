# DJI RC-N1 Simulator (GUI Version) | 大疆 RC-N1 模拟器 GUI 整合版

## v3.0 — 可靠连接、校准与新版界面

**最新下载：[v3.0 Release](https://github.com/zxz0119/awesome-DJI-RC-N1-Simulator-GUI/releases/tag/v3.0)**

- Windows 单文件程序：`DJI_RC_N1_Simulator_v3.0.exe`
- 新版教程：`DJI_RC_N1_v3.0_Tutorial_1080p.mp4`（中文字幕与普通话合成配音）
- 保留 Xbox 映射、自定义单键、作者信息和原赞赏码。
- 本仓库这次只更新说明和真实截图，应用源码未提交。GitHub 自动生成的 Source code 压缩包不是 v3.0 应用源码；运行软件请下载 EXE。

### 这次更新了什么

| 更新 | 新版行为 |
| --- | --- |
| 通信修复 | 保存半包、连续解析多个包、验证 CRC 和命令；坏包重新同步，取消积压时直接清空 |
| 连接状态 | 区分正在连接、等待有效输入、输入正常、输入中断和正在重连 |
| 输出清理 | 输入超时、停止和退出时释放键盘及手柄；按钮流单独失效也取消保持动作 |
| 查询调度 | 摇杆与按钮查询公平调度，按钮指令无回应时降级，不阻塞摇杆查询 |
| 映射修复 | 同一目标聚合输入，运行中换绑定释放旧动作；首次观察和恢复输入不误触发短按/切换 |
| 三种行为 | 持续按住、短按一次、切换保持；短按使用统一调度，不为每次拨挡创建线程 |
| 校准与布局 | 每轴中心/端点、反向、死区、Expo，Mode 1/2，拨轮滞回和可选平滑 |
| 配置 | 导入旧版普通/自定义映射，原文件备份，用户目录保存，失败不覆盖已有文件 |
| 界面与诊断 | 四页布局，真实摇杆/拨轮/按键状态、输入速率、错误日志、诊断复制/导出 |

### 新版真实截图

以下为 v3.0 实际运行截图。拍摄时没有连接实体遥控器，界面显示等待输入，未伪造摇杆或频率数据。

**连接与实时输入**

![v3.0 连接与实时输入](docs/images/v3-monitor.png)

**按键映射**

![v3.0 按键映射](docs/images/v3-mapping.png)

**校准设置**

![v3.0 校准设置](docs/images/v3-calibration.png)

**诊断**

![v3.0 诊断](docs/images/v3-diagnostics.png)

### v3.0 使用步骤

1. 下载 Release 中的 EXE，打开遥控器，用数据线连接 RC-N1 **底部 USB-C** 接口。
2. 需要 Xbox 输出时安装 **ViGEmBus**。没有串口时检查 DJI USB VCOM 驱动，可通过 DJI Assistant 2（Consumer Drones Series）安装；使用桥接程序前关闭 DJI Assistant，避免占用端口。
3. 打开“连接与实时输入”，刷新端口，选择描述包含 **For Protocol** 的接口并连接。不要选 For Debug。收到有效数据后才显示“输入正常”。
4. 选择 Xbox/键盘输出。在“按键映射”逐行选择输出类型、目标和触发方式。键盘目标是**单独按键**，不是组合键或宏；录入窗口中 Esc 取消。键盘注入作用于系统当前接收输入的窗口，录入和校准期间暂停输出。
5. 点击“应用”使修改生效，点击“保存”写入用户配置。可导入 v1/v2/copy 7 的 `key_mapping.json`；无法识别的动作会提示检查并禁用。
6. 在“校准设置”按向导采集中心与两侧完整行程，保存后到游戏里再次核对轴方向、Mode 1/2 和油门范围。平滑默认关闭，开启会增加处理等待。
7. **三档开关先确认再使用**：在映射页将实体开关分别拨到 C/N/S，对应点击确认；采集到三个不同值后才启用挡位动作。可选“挡位改变短按”或各挡位独立绑定。首次位置不触发短按。
8. 故障时打开“诊断”，检查驱动、串口、有效输入和错误日志。查看内容后可以自行复制/导出反馈，不自动上传。

### 配置与赞赏

- 新配置位置：`%APPDATA%\DJI-RC-N1-Simulator\config-v3.json`。
- EXE 旁边有旧 `key_mapping.json` 时，首次运行迁移并保留原文件及备份；其他位置请用“导入”。
- “赞赏作者”保留 **good哥** 的原二维码，图片已内置 EXE，无需旁边额外放图片。

![v3.0 赞赏作者窗口](docs/images/v3-donation.png)

### 验证范围与已知限制

- **52 项自动测试通过**：包含协议分包/坏包、重复绑定、超时与清理、缺失按钮回复、首次输入不误触发、旧配置迁移和非法导入。
- 已检查实际界面、赞赏资源，以及打包后 EXE 的启动和正常退出；键盘录入、校准保存/取消/失败回滚、关闭失败重试均已做界面检查。125%/150%/200% 为 Tk 缩放模拟检查，未验证所有实体显示器组合。
- **当前没有连接 RC-N1，也没有完成游戏实测**。固件差异、实机断线重连、实际输入速率和端到端延迟仍需验证；不承诺一个固定低延迟数字。
- 38 字节 06/01 为主摇杆路径，21 字节 06/26 为候选备用路径；后者不包含拨轮。其他型号不列为已验证支持。
- 三档解码为候选协议，必须按上述步骤确认。切换固件/设备后建议重新确认。
- RC-N1 油门自动回中。**手柄回中不等于所有游戏里的零油门**，需按具体模拟器设置。
- 本机验证使用 Windows x64，EXE 不含虚拟手柄驱动安装程序。需要驱动时自行安装上面的官方驱动。

---

> **以下保留原 README 的介绍、v2.0 视频、使用教程、下载、默认按键、许可、致谢与免责声明。旧界面操作和旧性能描述属于历史版本；v3.0 请以上面说明为准。**


> 🎮 Turn your DJI RC-N1 controller into a virtual Xbox 360 gamepad for PC simulators.
>  
> 🎮 将你的大疆 RC-N1 遥控器变身为电脑上的 Xbox 360 手柄，畅玩各类飞行模拟器。

---
<p align="center">
  <img src="unnamed.jpg" alt="背景" width="600">
</p


## 🚀 v2.0 Update: Keyboard Mode (2.0 重磅更新：键盘模式)

**Fixes the issue where the official DJI Flight Simulator cannot recognize the controller.**
**彻底解决《大疆飞行模拟器》（官方版）识别不了手柄的问题！**

很多兄弟反馈大疆官方模拟器识别不了手柄。这次 2.0 版本更新核心原理是将遥控器信号“伪装”成键盘按键，让模拟器以为你在敲键盘。

**Update Highlights (更新重点):**

* **Keyboard Switch:** One-click toggle to turn the remote into a "Keyboard".
* **新增键盘模拟开关**：一键开启，遥控器秒变键盘。


* **Perfect Adaptation:** Supports shortcuts like Photo, Video, View Switch, RTH, etc.
* **完美适配官方模拟器**：支持拍照、录像、切换视角、一键返航等所有键盘快捷键。


* **Fast Response:** Switch logic rewritten, 0.05s latency.
* **0.05s 极速响应**：三档开关切换逻辑重写，手感更干脆。



**📺 Video Tutorial (视频教程):**
**[👉 点击观看：RC-N1 模拟器 2.0 更新！新增键盘模式 (Bilibili)](https://www.bilibili.com/video/BV19fvXB4Eqy)**

### 📖 Tutorial for DJI Flight Simulator (官方模拟器小白教程)

1. **Install Driver (装驱动):** Download and install `ViGEmBus` first (essential!).
* 解压后先安装 `ViGEmBus`，不装手柄没反应。


2. **Connect (连线):** Connect controller to PC and open the app.
* 遥控器连上电脑，打开软件。


3. **Select Mode (选模式):** Check the box **"Enable Keyboard Simulation"**.
* 勾选软件界面上的 **“启用键盘模拟”**。


4. **Map Keys (映射按键):** Map B1-B4/Switches to keyboard letters (e.g., 'C' for View, 'L' for Video).
* 将 B1-B4、三档开关等映射为你习惯的键盘字母（如 C 切换视角、L 录像）。


5. **Fly (起飞):** Click **"Start" (启动映射)**, wait for green status, and open the game!
* 点击【启动映射】，状态变绿后直接进入《大疆飞行模拟器》即可开飞！



---
<p align="center">
  <img src="screenshot.png" alt="软件界面预览" width="600">
</p>

## 📖 Introduction (简介)

This application allows you to use the **DJI RC-N1** remote controller (compatible with Mini 2/3, Air 2S, Mavic 3, etc.) as a standard **Xbox 360 Controller** on Windows.

It is designed for FPV simulators like **Uncrashed**, **Liftoff**, **DRL**, and **DCL**.

**Key Features:**

* **GUI Interface:** User-friendly graphical interface with visual feedback.
* **Plug & Play:** Packaged as a single `.exe` file. No Python environment required.
* **Custom Mapping:** Fully customizable buttons (B1/B2/Fn), gimbal wheel, and flight mode switch.
* **Smart Detection:** Automatically detects if the required driver is missing and guides you to the download page.

本项目是一个 Windows 应用程序，允许你将 **DJI RC-N1** 遥控器作为标准游戏手柄在电脑上使用。特别适合用于练习 FPV 模拟器。

**主要特点：**

* **图形化界面**：拥有可视化的操作面板，状态一目了然。
* **单文件运行**：只有一个 `.exe` 文件，无需安装 Python 环境。
* **自定义映射**：支持自定义 B1/B2/Fn 键、云台波轮以及三档飞行模式开关。
* **智能检测**：程序启动时会自动检测驱动，若未安装会自动打开官方下载页面。

---

## ⚙️ Prerequisites (必要环境)

To run this simulator, you **MUST** install the virtual gamepad driver first.
运行本模拟器前，您**必须**先安装虚拟手柄驱动。

**👉 Driver Download (驱动下载):**
**[ViGEmBus Latest Release (Official GitHub)](https://github.com/nefarius/ViGEmBus/releases/latest)**

*Please download and install `ViGEmBus_Setup_x.x.x.exe` from the link above.*
*请点击上方链接，下载并安装最新的 `ViGEmBus_Setup_x.x.x.exe`。*

---

## 📥 App Download (软件下载)

Go to the  **[download](https://github.com/zxz0119/DJI-RC-N1-Simulator-GUI/releases)**  page to download the simulator:
前往右侧 **[下载](https://github.com/zxz0119/DJI-RC-N1-Simulator-GUI/releases/tag/v2.0)** 页面下载模拟器主程序：

* **DJI_Sim_VIP.exe**

---

## 🛠️ How to Use (使用方法)

1.  **Install Driver:** Ensure you have installed **ViGEmBus** (link above).
2.  **Connect Controller:** Power on your RC-N1 and connect it to PC via USB.
3.  **Run Simulator:** Double-click `DJI_Sim_VIP.exe`.
4.  **Select Port:** Choose the port named `DJI USB VCOM For Protocol` and click **"Start" (启动映射)**.
5.  **Enjoy:** Open your game (e.g., Uncrashed), set controller to "Gamepad", and fly!

1.  **安装驱动**：确保已安装 **ViGEmBus** 驱动（见上文链接）。
2.  **连接遥控器**：开启 RC-N1 遥控器，用 USB 线连接电脑。
3.  **运行软件**：双击运行 `DJI_Sim_VIP.exe`。
4.  **选择端口**：选择名为 `DJI USB VCOM For Protocol` 的端口，点击 **“启动映射”**。
5.  **开始飞行**：打开游戏，将控制方式改为“手柄”，即可开始练习。

---

## 🎮 Default Controls (默认按键)

| RC-N1 Input | Xbox Output | Suggested Function |
| --- | --- | --- |
| **Sticks** | Sticks | Pitch/Roll/Yaw/Throttle |
| **B1 (Back Left)** | RT (Right Trigger) | Throttle / Confirm |
| **B3 (Face Right)** | Y Button | Reset Drone |
| **Fn (Back Right)** | RB (Right Bumper) | Auxiliary |
| **Gimbal Wheel** | D-Pad Up/Down | Menu Navigation |
| **Mode Switch** | LB (Left Bumper) | Mode Toggle / Arm |

*Note: You can customize these mappings inside the application.*
*注：你可以在软件界面中自由修改这些映射配置。*

---

## ⚖️ License & Credits (许可与致谢)

**Core Logic based on:** [DJI_RC-N1_SIMULATOR_FLY_DCL](https://github.com/IvanYaky/DJI_RC-N1_SIMULATOR_FLY_DCL) by **IvanYaky**.

This project uses code licensed under the **Apache License 2.0**.
本项目核心逻辑引用自 IvanYaky 的开源项目，遵循 **Apache License 2.0** 协议。

**Driver Credit:**
Virtual Gamepad emulation provided by [ViGEmBus](https://github.com/nefarius/ViGEmBus) by **nefarius**.

---

## ⚠️ Disclaimer (免责声明)

This software is for educational and simulation purposes only. DO NOT use it for real-world flight control. The author is not responsible for any damage caused by the use of this software.

本软件仅供模拟器练习和学习交流使用，严禁用于任何实际飞行控制。作者不对因使用本软件造成的任何损失负责。
