# 超级压缩系列 / QQ Super Compression Series

## 1. 产品介绍 / About the plug-ins

这套音频插件用于分轨、总线和母带。**超级压缩**控制整轨的动态，**超级分段压缩**可以只收住某个频段的峰值，保留其他频段的起伏。

Use **Super Compression** on a whole track, bus or master. **Super Multiband Compression** can catch peaks in one frequency range while leaving the others free to move.

### 超级压缩 / QQ Super Compression

超级压缩是一款干净、透明的全频压缩器。它的压缩核心采用 **0 Attack、0 Release**。打开 **TRANSPARENT**，起音和瞬态更突出。关闭它，声音更凝聚，适合在混音总线上获得 Glue 感。

This clean, transparent full-band compressor uses **zero attack and zero release**. Turn **TRANSPARENT** on for more pronounced transients. Turn it off for a more cohesive sound and mix bus glue.

![超级压缩的输入、阈值和输出曲线 / Input, threshold and output in QQ Super Compression](https://raw.githubusercontent.com/Qing-Audio/QQ-Super-Compression-Series-Release/main/images/super-compression/overview.png)

*单段界面（1.5.0）的灰线是输入，橙线是输出，虚线是 −28 dB 阈值。输入峰值高低不同，压缩后几个峰值更接近。 / In 1.5.0, the orange output peaks are more even than the grey input peaks. The dashed line marks −28 dB.*

**Compressor** 可以下压较响的部分，也可以在指定电平范围内上压较轻的部分。选 **Dual**，上下压能分别设阈值、压缩比和曲线。**Classic** 按固定的分贝比例压缩，**Super** 的比例随电平变化。需要集中处理峰值时，可切换到 **Clipper** 削峰，或使用带 Ceiling 和真峰值保护的 **Limiter** 限幅。

**Compressor** can reduce louder sounds or bring up quieter details within a selected level range. **Dual** gives each direction its own threshold, ratio and curve. **Classic** uses a fixed ratio in dB. With **Super**, the effective ratio varies with level. **Clipper** trims peaks. **Limiter** adds a ceiling and true-peak protection.

#### 为什么 0 Attack、0 Release 仍能保持正弦波形？ / How can a sine wave retain its shape?

**Lookahead** 让音频稍后输出，**Window** 决定检测器向当前采样的前后各看多远。以稳定的 100 Hz 正弦波为例，每隔 5 ms 就有一个同样大小的正峰或负峰。Window 设为 25.3 ms 时，即使采样刚好过零，窗口里仍有完整峰值。这样整个周期都按相同比例缩小。Smooth 为 0% 时，增益直接作用到对应采样。

**Lookahead** delays playback so the detector can examine both sides of each sample. **Window** sets how far it looks. A steady 100 Hz sine reaches the same absolute peak every 5 ms. A 25.3 ms window sees a peak even at a zero crossing, so the whole cycle gets the same gain. With Smooth at 0%, that gain applies directly to each sample.

![100 Hz 正弦波实测，比较 25.3 ms 和 0 ms 检测窗口 / Measured 100 Hz sine at two Window settings](https://raw.githubusercontent.com/Qing-Audio/QQ-Super-Compression-Series-Release/main/images/super-compression/sine-window-100hz-1.5.3.png)

*实测使用 Classic 4:1、阈值 −18 dBFS，输入峰值 −6 dBFS。左图输出与等比衰减 9 dB 的参考重合。右图只把 Window 缩到 0 ms，增益开始在半个周期内变化，波峰变宽。 / With Classic at 4:1, a −18 dBFS threshold and a −6 dBFS input peak, the output on the left matches the reference scaled down by 9 dB. On the right, changing only Window to 0 ms makes gain vary within each half-cycle, broadening the peaks.*

在单段版中，**Freeze** 可以在停播时保留刚才的曲线。想比较两组参数时，可单击 **AGENT**，让本机的 Agent 只读查看同一段声音调参前后的曲线。再点亮起的编号就能结束共享。使用方法见单段手册第 16 页和安装说明。

In the single-band plug-in, **Freeze** retains the curves when playback stops. Click **AGENT** to let a local agent compare the same passage before and after a setting change. Click the lit ID to stop sharing. See page 16 of the single-band manual and the installation guide.

### 超级分段压缩 / QQ Super Multiband Compression

超级分段压缩是超级压缩的分段版本，在宿主中作为独立插件加载。它最多可以划分**五个频段**。你可以只选一段处理，也可以让低、中、高频以不同的力度压缩。每段都能独立选择 Classic 或 Super、上压或下压、Single 或 Dual，并单独调整 Smooth、Mix 和输出电平。

This separate plug-in applies the same curves to **up to five frequency bands**. Set the curve, direction, Single or Dual mode, Smooth, Mix and output independently for each band.

![超级分段压缩的三段分频与当前频段动态 / Three bands and the selected band’s dynamics](https://raw.githubusercontent.com/Qing-Audio/QQ-Super-Compression-Series-Release/main/images/v1.5.0/overview-dark.png)

*分段界面（1.5.0）的分频点是 350 Hz 和 2.5 kHz。上方显示三段的变化，下方显示选中低频段的上压和下压阈值。 / Version 1.5.0 shows three bands split at 350 Hz and 2.5 kHz above the two low-band thresholds.*

**分频与削峰。** 可选 Normal 或 Linear Phase 分频，用 Slope 调整分频斜率。每段的下压比最高可到 1000:1。内置 Master Bus、Vocal Preset 和多段 Clipper 三套预设，可直接调出总线、人声或分段削峰的起始设置。

**Crossovers and peak control.** Choose Normal or Linear Phase and set the crossover slope. Downward compression reaches 1000:1 per band. Start with Master Bus, Vocal Preset or Multiband Clipper.

**侧链。** 两款都能让当前轨道、宿主侧链或 QQ ChainScope（插件护士）的多路信号触发压缩。各路发送量可单独调整。分段版点击 **INNER** 使用本轨，点击 **EX** 勾选外部来源。用 **THIS BAND / FULL BAND** 切换检测范围，两种范围都可以调侧链 EQ 和试听。无论哪种信号触发，实际处理的都是选中的频段。

**Sidechains.** Both plug-ins accept the current track, a DAW sidechain or a mix of QQ ChainScope sends with individual levels. In Multiband, **INNER** selects the current track and **EX** opens the external source list. **THIS BAND / FULL BAND** chooses what the detector hears. Sidechain EQ and Listen work in either range. Processing stays in the selected band.

## 2. 许可证 / License

两款插件均为 Qing Audio 专有闭源软件。超级压缩提供编译好的插件和手册供下载、安装，商业使用须另获 Qing Audio 授权。超级分段压缩的复制、修改、分发、再许可或销售须由版权所有者另行授权。第三方组件及先前按其他条款分发的历史副本继续适用其原有许可。

Both plug-ins are proprietary Qing Audio software. The compiled Super Compression plug-in and its manuals are available to download and install. Commercial use requires separate authorization from Qing Audio. Copying, modifying, redistributing, sublicensing or selling Super Multiband Compression requires separate permission from the copyright holder. Third-party components and copies distributed under earlier terms retain their respective licenses. [两款产品的许可原文 / Full license notices](https://github.com/Qing-Audio/QQ-Super-Compression-Series-Release/blob/main/LICENSES.md)

## 3. 最新版本下载与说明书 / Latest downloads and manuals

**1.5.13 · 2026-12-21** · [正式发布页 / Release](https://github.com/Qing-Audio/QQ-Super-Compression-Series-Release/releases/tag/v1.5.13)

按系统下载一个安装包。安装时可勾选一款或两款插件。 / Download one installer for your system and select either or both plug-ins.

| 平台或产品 / Platform or plug-in | 下载 / Downloads |
| --- | --- |
| Windows x64 · VST3 | [Windows 安装程序 / Installer (.exe)](https://github.com/Qing-Audio/QQ-Super-Compression-Series-Release/releases/download/v1.5.13/QQ-Super-Compression-Series-1.5.13-Windows-x64-Setup.exe) |
| macOS 11+ · Apple silicon & Intel · AU + VST3 | [Mac 通用安装包 / Universal installer (.pkg)](https://github.com/Qing-Audio/QQ-Super-Compression-Series-Release/releases/download/v1.5.13/QQ-Super-Compression-Series-1.5.13-macOS-Universal-Setup.pkg) |
| 超级压缩 / Super Compression | [中文手册](https://github.com/Qing-Audio/QQ-Super-Compression-Series-Release/releases/download/v1.5.13/QQ-Super-Compression-1.5.13-Chinese-User-Manual.pdf) · [English manual](https://github.com/Qing-Audio/QQ-Super-Compression-Series-Release/releases/download/v1.5.13/QQ-Super-Compression-1.5.13-English-User-Manual.pdf) · [中文安装说明](https://github.com/Qing-Audio/QQ-Super-Compression-Series-Release/releases/download/v1.5.13/QQ-Super-Compression-1.5.13-Chinese-Installation-Guide.txt) · [English installation guide](https://github.com/Qing-Audio/QQ-Super-Compression-Series-Release/releases/download/v1.5.13/QQ-Super-Compression-1.5.13-English-Installation-Guide.txt) |
| 超级分段压缩 / Super Multiband Compression | [中文手册](https://github.com/Qing-Audio/QQ-Super-Compression-Series-Release/releases/download/v1.5.13/QQ-Super-Multiband-Compression-1.5.13-Chinese-User-Manual.pdf) · [English manual](https://github.com/Qing-Audio/QQ-Super-Compression-Series-Release/releases/download/v1.5.13/QQ-Super-Multiband-Compression-1.5.13-English-User-Manual.pdf) · [中文安装说明](https://github.com/Qing-Audio/QQ-Super-Compression-Series-Release/releases/download/v1.5.13/QQ-Super-Multiband-Compression-1.5.13-Chinese-Installation-Guide.txt) · [English installation guide](https://github.com/Qing-Audio/QQ-Super-Compression-Series-Release/releases/download/v1.5.13/QQ-Super-Multiband-Compression-1.5.13-English-Installation-Guide.txt) |

保存工程并退出宿主。安装程序会更新所选插件，保留工程和用户预设。多路侧链建议配合 QQ ChainScope 1.8.39 或以上版本。Windows 已核对插件二进制文件。两款插件均在 Apple 芯片上完成 VST3 构建和 AU 加载验证。Intel 组件已交叉编译并检查架构和签名，本次交付包未在 Intel 宿主中实测。Mac 插件采用临时签名，安装包未经 Apple 公证。

Save your session and quit the host. Setup updates the selected plug-ins and preserves sessions and presets. For multiple sends, use QQ ChainScope 1.8.39 or later. Windows plug-in binaries match the verified installation. Both VST3 builds and AU loading were checked on Apple silicon. The cross-compiled Intel components passed architecture and signature checks. The packaged builds have not been tested in an Intel host. Mac plug-ins are ad hoc signed. The installer is not notarized.

## 4. 逐版本更新记录 / Version history

**1.5 系列更新对照 / Changes in 1.5.x**

[超级压缩完整记录 / Full single-band history](https://github.com/Qing-Audio/QQ-Super-Compression-Series-Release/blob/main/README.md#sc-history) · [超级分段压缩完整记录 / Full multiband history](https://github.com/Qing-Audio/QQ-Super-Compression-Series-Release/blob/main/README.md#smbc-history)

| 版本 / Version | 超级压缩 / Super Compression | 超级分段压缩 / Super Multiband Compression |
| --- | --- | --- |
| **1.5.13** | 单段 VST3 可授权读取 Display，隐藏窗口后可选保留一份曲线。 / Optional Display access and a temporary snapshot for a hidden editor. | 同步系列版本及手册。 / Updated version and manuals. |
| **1.5.12** | 按时间、拍或小节查已有曲线和响度读数。 / Query retained curves and loudness readings by time, beat or bar. | 同步系列版本和双语手册。 / Updated version and manuals. |
| **1.5.11** | 调整 AGENT 的位置和空闲行为。 / Moved AGENT and removed periodic idle work. | 同步版本。 / Version alignment. |
| **1.5.10** | 新增单个窗口的只读共享。 / Optional read-only access for one window. | 同步版本。 / Version alignment. |
| **1.5.9** | 两款统一编号，保留 1.5.6 的音频处理。 / Shared version number. Processing matches 1.5.6. | INNER 和 EX 各有按钮。左键点击 EX 可重新选源。 / Separate INNER and EX buttons. Click EX to edit sources. |
| **1.5.8** | — | 单击切换来源，右键选外部信号。 / Click to switch sources, right-click to edit sends. |
| **1.5.7** | — | 来源简化为 INNER 和 EX。 / Sources grouped under INNER and EX. |
| **1.5.6** | 仅用插件护士时可关闭宿主侧链。 / ChainScope works with the host sidechain off. | 来源和检测范围分开，侧链 EQ 两种范围都能用。 / Source and range are independent. EQ works in both ranges. |
| **1.5.5** | 多路混合、逐路调音量，可加入宿主侧链。 / Mix sends at individual levels with the host key. | 修正侧链时序，关闭宿主侧链也能触发。 / Fixed timing and triggering with the host key off. |
| **1.5.4** | 接入插件护士 A、B、C。 / Added ChainScope A, B and C. | 各段独立记忆多路来源和音量。 / Each band recalls its own sends and levels. |
| **1.5.3** | 上一版安装包，阈值按模式复位。 / Previous installer. Threshold resets by mode. | 每段可单独选插件护士来源。 / Added per-band ChainScope sources. |
| **1.5.2** | ECO 打开界面时重新测量。 / ECO restarts metering on open. | 上一版安装包，ECO 从开窗时重新测量各段。 / Previous installer. ECO restarts per-band metering on open. |

“—” 表示该产品没有单独发行此版本。以下记录含开发版本。 / A dash means no separate release. The histories include development builds.

<a name="sc-history"></a>

### 超级压缩历次更新 / Super Compression history

[1.5.x](#sc-1-5) · [1.4.x](#sc-1-4) · [1.3.x](#sc-1-3) · [1.2.x](#sc-1-2) · [1.1.x](#sc-1-1) · [1.0.x](#sc-1-0) · [0.9.x](#sc-0-9) · [0.1.x](#sc-0-1)

<a name="sc-1-5"></a>

#### 1.5.x · 多路侧链、响度测量与安装包 / Multiple sidechains, metering and installers

##### 1.5.13 · 2026-12-20 · Stable

- 兼容的宿主可在获得授权后，通过单段版 VST3 读取当前实例的 Display。读数区分播放实测、停播冻结和调参后的重算曲线。改进了同时打开多个实例时的首次识别。
- 单击 **AGENT** 开启共享，隐藏窗口时暂停读取。若要在隐藏后继续查看，请先关闭共享，再按住 **Shift** 单击 **AGENT**。编号带 **+** 时，只要宿主保留同一窗口，最后一份完整曲线就能保留最多 120 秒。隐藏期间没有实时电平或响度。单击亮起的编号关闭共享，或由宿主销毁窗口，授权随即失效。
- With permission, compatible hosts can read the single-band VST3 Display for that instance. Playback measurements, frozen history and recalculated curves are identified separately. Instances are easier to discover when several open at once.
- Click **AGENT** to share while the window is visible. To keep a graph when the window is hidden, turn sharing off and Shift-click **AGENT**. A **+** after the ID means the last complete graph remains available for up to 120 seconds if the host keeps the same editor alive. Live meters and loudness are unavailable while hidden. Clicking the lit ID or destroying the editor ends access immediately.

##### 1.5.12 · 2026-12-19 · Stable

- 共享关闭时也可查询用法。打开单段插件，单击 **AGENT** 共享当前窗口，单击亮起的编号关闭。授权后可以按时间查询已有曲线和响度读数。已知速度和拍号时，还可以按拍或小节定位。
- 停播冻结后，调整 Threshold、Ratio、Mix 或 Smooth，可以比较同一段声音在不同设置下的曲线。重算结果用于对照，实际效果请重新播放确认。响度历史只包括主动读取时保留的测量点。没有保留的部分无法补取。
- Help works with sharing off. Click **AGENT** to share the current single-band window and click its lit ID to stop. Query retained curves and loudness readings by time, or by beat and bar when tempo and meter are known.
- Freeze the display after stopping, then change Threshold, Ratio, Mix or Smooth to compare the same passage. Replay to check what you hear. Recalculated curves are identified separately from playback measurements. Loudness history contains only readings captured on request. Missing data stays unavailable.

##### 1.5.11 · 2026-12-19

- AGENT 移到模式按钮左侧。共享已开启但没有读取请求时，读取工具不会持续轮询、分析或重绘图表。
- AGENT moved to the left of the mode selector. An idle connection does not poll, analyse or redraw the display.

##### 1.5.10 · 2026-12-19

- 单段压缩新增 Display 只读共享，默认关闭。每个窗口单独授权，工程与预设不会保存授权状态。
- Added optional read-only access to the single-band Display. Sharing starts off, is per window and is never stored in sessions or presets.

##### 1.5.9 · 2026-12-13 · Stable

- 系列版本号统一为 1.5.9。单段沿用 1.5.6 的 Multi 侧链与音频处理，单段没有单独发行的 1.5.7 或 1.5.8。
- Both plug-ins now use series version 1.5.9. Single-band processing and Multi routing match 1.5.6.

##### 1.5.6 · 2026-12-12

- 配合插件护士 1.8.39，Multi 会按当前处理延迟与发送端对齐。只使用插件护士时可以关闭宿主外部侧链，播放时仍可查看侧链波形并触发压缩。
- With ChainScope 1.8.39, Multi synchronizes the senders with the compressor’s reported latency. The sidechain waveform and compression remain active during playback with the DAW sidechain bus disabled.

##### 1.5.5 · 2026-12-12

- SC → ChainScope Multi Sources 中可同时勾选多个插件护士发送源，逐路调节音量。勾选 DAW Sidechain 可叠加宿主侧链。旧工程原有的单路设置保持原音量，默认不叠加宿主信号。
- In SC → ChainScope Multi Sources, select multiple ChainScope sends and adjust their levels independently. Enable DAW Sidechain to include the host key. Existing single-source projects retain their original level without adding the host key.
- 上下拖动音量，按住 Shift 微调，Alt / Option 单击恢复 0 dB，双击可输入 −∞ 至 +24 dB。
- Drag vertically to adjust a level, hold Shift for fine control, Alt / Option-click to reset to 0 dB, or double-click to enter a value from −∞ to +24 dB.

##### 1.5.4 · 2026-12-12

- 在 SC 面板的 ChainScope 菜单中，选择已开启 Multi 的 A Send、B Return 或 C Mixboard。Key Gain、HPF 和试听沿用原侧链路径。INT 和 EXT 仍可切回内部信号或宿主侧链。
- In the SC panel, choose a Multi-enabled A Send, B Return or C Mixboard from ChainScope. Key Gain, HPF and Listen apply to that signal. INT and EXT still select the internal and host keys.
- 使用 ChainScope 侧链时，插件向宿主报告额外一个缓冲块的延迟。工程按发送源 ID 恢复路由，失联时侧链静音。
- ChainScope routing adds one prepared block of reported latency. The project recalls each source by ID and the key falls silent if that source is unavailable.

##### 1.5.3 · 2026-11-27 · Stable

- 交付方式改为可自动升级旧版的 Windows 和 macOS 安装包。 / Windows and macOS installers now automatically replace older plug-in versions.

- 中文：Alt 单击主阈值推子（Mac 使用 Option）时，Clipper 和 Limiter 复位到 0 dB，Compressor 复位到 −90 dB。Limiter 双压 UP 和 DOWN 分别为 −90 dB 和 0 dB。阈值读数的悬停说明现在显示对应的复位值。
- English: Alt-click the main Threshold fader (Option-click on Mac) to return it to 0 dB in Clipper or Limiter, or −90 dB in Compressor. In Limiter Dual, UP returns to −90 dB and DOWN to 0 dB. The threshold readout tooltip now gives the reset value for the active control.

##### 1.5.2 · 2026-11-27

- 中文：ECO 每次打开面板都重新测量。播放中打开时，Display、Limiter 输出 LUFS-I 和 Match 从开窗后的音频开始累计。有足够的新音频就可以做响度匹配。停播时重开先清空旧读数。
- English: ECO starts a fresh measurement each time the editor opens. During playback the Display, Limiter output LUFS-I and Match use the audio received since opening. Match becomes available when enough new audio has been measured. Reopening while stopped clears the previous readouts.

##### 1.5.1 · 2026-11-27 · Stable

- **中文**　FULL 会在界面关闭时保留最近约 8 秒的 Display 曲线。无论是播放中第一次打开界面，还是关窗后再次打开，都可以直接看到刚才经过的声音。ECO 重新开窗后从新音频开始绘图。
- **English**　FULL retains about eight seconds of Display history while the editor is closed. Open it for the first time during playback or reopen it later to see the signal that just passed. ECO starts a fresh graph when the editor reopens.

##### 1.5.0 — 2026-11-03 — Stable

- 中文：将已完成的 Smooth 版本统一为 1.5.0，产品内部版本和 Windows / Mac 构建元数据同步。中英文说明书均为 1.5.0、49 页，更新界面总览，把 Smooth 详细说明放在 Ratio / Mix 之前；Transparent 单独介绍瞬态与凝聚感。由用户指定为 Stable。
- English: Unifies the completed Smooth update as 1.5.0 across internal version and Windows / Mac metadata. Both manuals are 49-page 1.5.0 editions, with an updated interface overview and the detailed Smooth chapter before Ratio / Mix. Transparent is covered separately as a choice of transient detail and cohesion. Selected as Stable by the user.
- 兼容 / Compatibility: 音频和参数行为沿用 1.4.23；1.5.0 不再改变 DSP。Audio and parameter behavior are retained from 1.4.23; this version introduces no further DSP change.

<a name="sc-1-4"></a>

#### 1.4.x · 立体声联动、Display 与 Smooth / Stereo linking, Display and Smooth

##### 1.4.23 — 2026-11-02 — Stable

- 中文：Smooth 改为 0%–100%，对应 0–1 ms，默认 0%，不再显示 OFF。各模式分别记忆，历史曲线随参数实时重算。中文手册按确认后的说明更新：Smooth 通常无需使用，主要用于混响 / Delay 较大的素材或总线强力 Clipper / Limiter 下的噼啪声。
- English: Smooth now displays 0%–100% for 0–1 ms, defaults to 0%, and no longer reads OFF. Each mode stores its value and retained Display curves recalculate as it changes. The Chinese manual explains its occasional use for crackles with reverb / delay-heavy material or strongly driven bus clipping / limiting.
- 兼容 / Compatibility: 旧工程保留原毫秒值，超过 1 ms 的值限制为 1 ms；旧宿主归一化自动化需重新核对。Stored millisecond values are retained up to the new 1 ms maximum; review normalized Smooth automation created for the previous range.

##### 1.4.22 — 2026-11-02 — Delivered / 已交付

- 中文：改进 Smooth 从零开始及小幅拖动的响应，0 ms 当时显示为 OFF；避免慢速拖动和 Shift 微调丢失小幅移动。
- English: Improves Smooth response when dragging from zero or making small movements. Zero milliseconds was displayed as OFF in this version; slow drags and Shift fine adjustment retain their small increments.

##### 1.4.21 — 2026-11-02 — Delivered / 已交付

- 中文：加入 Smooth 增益平滑，替代原 Adjust 控件的位置。Adjust 继续由 Shift＋滚轮操作，仅改变图表。Smooth 作用于实际压缩增益，不增加前瞻延迟；实时显示与保留历史同步重算，支持工程、自动化、A/B 和各模式记忆。
- English: Adds Smooth gain smoothing in the former Adjust control position. Adjust remains available through Shift+wheel and changes only the graph. Smooth acts on compression gain without adding lookahead latency, updates live and retained Display history, and supports projects, automation, A/B and per-mode recall.

##### 1.4.20 — 2026-10-27 — Stable

- 中文：Threshold、UP、DOWN 和有限 Range 上限扩展至 +24 dB，保留 -inf、Range OFF 和原有 -90 / 0 dB 默认值。Shift＋滚轮直接调整显示用 Adjust，旋钮同步，波形、刻度和阈值线一起移动，保持缩放与停播时间位置。新版中英文手册各 49 页。此版本由用户指定为 Stable。
- English: Extends Threshold, UP, DOWN and finite Range to +24 dB while preserving -inf, Range OFF and existing -90 / 0 dB defaults. Shift+wheel edits display-only Adjust, updating its knob and moving waveforms, scale and threshold lines together without changing zoom or the stopped time position. Includes matching 49-page Chinese and English manuals. This version was explicitly selected as Stable by the user.
- 兼容 / Compatibility: 普通保存值保留原 dB；旧宿主阈值 / Range 自动化须重新检查。Stored parameter values retain their dB values; review older host threshold / Range automation after the range expansion. TP / recovery DSP is unchanged from 1.4.19. No new quantified CPU claim.

##### 1.4.19 — 2026-10-27 — Delivered / 已交付

- 中文：Adjust 替代 Input Gain，只平移 Display。按用户确认，旧工程 Input 增益也停用，Input / Output LINK 移除；Clipper / Limiter Output LINK 保留。全部模式和算法支持 -inf 阈值，原有默认值不变。Match 统一比较原始输入与动态压缩后、Makeup 前的 Wet，排除 Adjust、Output、Ceiling 和耳机监听。
- English: Replaces Input Gain with display-only Adjust. By user choice, legacy Input gain is also disabled in saved sessions and Input / Output LINK is retired; Clipper / Limiter Output LINK remains. All modes and algorithms support -inf thresholds without changing defaults. Match compares original input with dynamically processed Wet before Makeup, excluding Adjust, Output, Ceiling and headphone monitoring.
- 中文：Limiter 增加默认开启的 CEILING 开关。关闭时移除最终峰值保护及其额外延迟。非 TP 改为采样峰值 Limiter，TP 开关两种状态都支持 Auto / Tight / Smooth；加强原生 1x TP 极端信号保护。Clipper 不显示 LUFS-I，Match 仍可用。
- English: Adds a default-on CEILING switch in Limiter; disabling it removes final peak protection and its extra latency. TP-off now uses sample-peak limiting, with Auto / Tight / Smooth available in either TP state. Strengthens native 1x true-peak protection for extreme signals. Clipper hides LUFS-I while retaining Match.
- 兼容 / Compatibility: 非零旧 Input 和旧 TP-off 设置可能改变声音，升级前另存工程并重新试听。Non-zero legacy Input and old TP-off settings may sound different; save a session copy and audition after upgrading. Changing Ceiling state can cause host delay-compensation adjustment.

##### 1.4.18 — 2026-10-26 — Delivered / 已交付

- 中文：修复 Clipper、Limiter 和 Compressor Range OFF 在超过 0 dB 时压缩量不足，同步音频、Display 和历史重算。有限 Range、上压边界和 Output LINK 保持各自规则。
- English: Fixes insufficient downward compression above 0 dB in Clipper, Limiter and Compressor with Range OFF, including audio, Display and history recalculation. Finite Range, upward boundaries and Output LINK retain their rules.
- 兼容 / Compatibility: 受影响的高电平素材会获得正确的下压量；保存工程副本后比较。Affected high-level material receives the corrected reduction; compare using a saved session copy. No separate performance feature or new control was added.

版本覆盖 / Version coverage: previous public release 1.4.17; included 1.4.18, 1.4.19, 1.4.20; missing versions: none / 遗漏：无。

升级提示 / Upgrade: Legacy Input gain is retired; review old sessions and automation. Adjust changes only the view. Match does not match the final Ceiling/headphone path. macOS bundles are ad-hoc signed, not notarized. No claim of interactive validation in every DAW. / 旧 Input 增益取消；检查旧工程和自动化。Adjust 只改变图表，Match 不测算 Ceiling / 耳机的最终结果。Mac 使用 ad-hoc 签名，未公证；不声称全部 DAW 人工验证。

##### 1.4.17 — 2026-10-18 — Stable

- 中文：ECO 关闭 UI 后重新打开时，无论 FREEZE 是否点亮，都清空旧 Display 并从新音频重新绘制；修复 QQ Host 保留编辑器对象时仍显示旧波形的问题。保留缩放、界面持续打开时的停播冻结和 FULL 后台分析；缺失数据的播放轮次仍不能 Match。更新中文悬停，声音和参数规则不变。由用户指定 Stable；20 组原生窗口重开、12 组隐藏门控及完整行为约定通过，音频逐采样差异为 0。
- English: In ECO, reopening the UI clears the old Display and starts fresh regardless of FREEZE, including QQ Host's retained-editor case. Zoom, stop-time freezing while the UI stays open and FULL background analysis remain; an incomplete playback pass remains ineligible for Match. Updates Chinese hover help without changing audio or parameter rules. User-designated Stable; 20 native-window reopen cases, 12 hidden-gating cases and the full contracts passed, with zero sample difference.

##### 1.4.16 — 2026-10-18 — Stable

- 中文：ECO 暂停分析后，在 FREEZE 关闭时重开 UI 会清空旧历史、重算缓存和过期结果，保留缩放，从新采集的音频开始显示。保持不完整播放不能 Match 的规则。用户确认 QQ Host 问题解决并指定 Stable；20 组重开及原有回归通过，声音差异为 0。FREEZE 点亮时的旧图保留问题由 1.4.17 修复。
- English: After ECO suspends analysis, reopening with FREEZE off clears old history, replay caches and stale results while retaining zoom and drawing newly captured audio. Incomplete passes remain ineligible for Match. The user confirmed the QQ Host fix and selected Stable; 20 reopen cases and existing regressions passed with zero audio difference. Version 1.4.17 addresses retained history when FREEZE is on.

##### 1.4.15 — 2026-10-17 — Delivered / 已交付

- 中文：识别宿主仅隐藏原生外层窗口、仍保留插件编辑器的情况。ECO 在这段时间停止 Display、普通表计、LUFS 和 Match 分析；漏算的本轮播放不能用于 Match，下一轮完整的 UI 可见播放恢复。12 组 Windows 原生隐藏测试通过，声音差异为 0。重开时旧图保留的问题在后续版本继续修复；用户曾回退 1.4.14 做对比，1.4.15 未被指定 Stable。
- English: Detects a host hiding its native parent window while retaining the editor. ECO suspends Display, ordinary meters, LUFS and Match analysis during that interval. The incomplete playback pass cannot be matched; a complete UI-visible pass restores eligibility. Twelve Windows native-hidden tests passed with zero audio difference. Later versions address stale history on reopening. The user temporarily restored 1.4.14 for comparison; 1.4.15 was not designated Stable.

这三版均保留插件身份、工程参数和音频算法，未修改 QQ Host。升级前另存工程并退出宿主。Windows 原生窗口回归不能代替 macOS 的交互式宿主验证；不声称完成所有 DAW 的人工测试。

All three versions preserve plug-in identity, session parameters and audio algorithms; QQ Host itself was not modified. Save a session copy and quit hosts before upgrading. Windows native-window fixtures do not establish interactive macOS host behavior; no all-DAW manual testing is claimed.

##### 1.4.14 — 2026-10-16 — Stable

- 中文：精简 Display 中文悬停，只保留框选、滚轮缩放、Shift 平移、Ctrl 横向缩放、右键恢复与 FREEZE 的常用操作。更新中英文 49 页手册，截图与本版一致。由用户指定为 Stable；声音及参数行为不变。
- English: Shortens the Chinese Display tooltip to the basic selection, wheel zoom, Shift pan, Ctrl horizontal zoom, right-click reset and FREEZE operations. Updates both 49-page manuals and screenshots. User-designated Stable; audio and parameter behavior are unchanged.

##### 1.4.13 — 2026-10-16 — Stable

- 中文：框选放大更容易操作，可从 Display 周边开始拖动，超出的部分按绘图区边缘计算。由用户指定为 Stable；原有缩放、平移、FREEZE 与实时重算保持。
- English: Makes rectangle zoom easier to use: dragging can start around the Display and out-of-plot portions use the plot edges. User-designated Stable; existing zoom, pan, FREEZE and live recalculation remain.

##### 1.4.12 — 2026-10-16

- 中文：新增 Shift＋滚轮上下平移 Display，保持放大比例与时间位置；同步中文悬停。Ctrl 横向缩放、播放跟随及实时响应不变。
- English: Adds Shift+wheel vertical panning while preserving zoom and time position, with updated Chinese help. Ctrl horizontal zoom, live following and realtime response remain.

##### 1.4.11 — 2026-10-16

- 中文：Display 顶部也支持滚轮缩放，纵向以 0 dB 为上沿，Ctrl 横向缩放。Clipper 柱条显示实时压缩量，数字和标记线保持最大值，双击或重新播放清零。
- English: Enables wheel zoom over the Display header, with 0 dB at the top for vertical zoom and Ctrl for horizontal zoom. Clipper bars show current reduction; numbers and marker lines hold the maximum until double-click or playback restart.

##### 1.4.10 — 2026-10-16

- 中文：修复 Lookahead 的“25.3 ms”被截成省略号。只调整文字内边距和箭头占位，字号、控件尺寸、声音与参数不变；540 组真实控件适配检查及行为约定检查通过。沿用适用的 1.4.9 双语手册。
- English: Fixes ellipsis clipping of “25.3 ms” in Lookahead. Only text padding and arrow space change; font size, field dimensions, audio and parameters remain unchanged. All 540 real-control readout fixtures and behavior contracts passed. The applicable bilingual 1.4.9 manuals are included.

##### 1.4.9 — 2026-10-16

- 中文：横向缩放改为 Ctrl＋滚轮。停播时以鼠标为中心，播放时跟随最新音频；停播查看偏移不写入工程或 A/B。保留框选、细步幅纵向滚轮、Freeze 与实时参数重算。18 组停播夹具、27 组跟随及音频不变性检查通过；双语手册各 49 页、57 张截图更新。
- English: Changes horizontal zoom to Ctrl+wheel. It anchors at the pointer while stopped and follows the newest audio during playback; stopped navigation offsets are not saved in projects or A/B. Rectangle zoom, fine vertical wheel, Freeze and live parameter replay remain. Eighteen stopped fixtures, 27 live-follow cases and audio-invariance checks passed; both 49-page manuals and 57 screenshots were updated.

##### 1.4.8 — 2026-10-16

- 中文：新增 FREEZE，点亮后仅在停播时冻结 Display；首次默认打开，新实例记住上次手动选择。工程保留自身状态，A/B 不改变它；录音、离线及未知播放状态保持实时。18 组冻结/模式/ECO/FULL 与 Window/HPF 重算检查通过，音频差值为 0。
- English: Adds FREEZE, which freezes the Display only after playback stops. It initially defaults on and new instances remember the last manual choice. Projects retain their own setting and A/B does not change it; recording, offline rendering and unknown transport states remain live. Eighteen freeze/mode/ECO/FULL fixtures and Window/HPF replay checks passed, with zero audio difference.

##### 1.4.7 — 2026-10-16

- 中文：恢复左键框选放大，与细步幅滚轮并存，支持反向及连续框选。右键恢复完整视图；播放持续跟随最新音频，不恢复旧历史偏移。中文悬停说明同步更新；27 组混合缩放跟随、18 组交互和 12 组音频不变性检查通过。
- English: Restores left-drag rectangle zoom alongside fine wheel zoom, including reverse and repeated selections. Right-click restores the full view; playback stays at the newest audio without restoring old offsets. Chinese hover help was updated. Twenty-seven mixed-zoom follow cases, 18 interaction cases and 12 audio-invariance cases passed.

##### 1.4.6 — 2026-10-16

- 中文：纵向及当时 Shift 横向滚轮的缩放灵敏度降为原来的四分之一，便于小幅调整；不增加响应延时。Display 悬停说明同步修改。保留范围、鼠标电平锚点与实时重算；行为约定、18 组交互和 12 组音频不变性检查通过。横向修饰键后于 1.4.9 改为 Ctrl。
- English: Reduces vertical and then-Shift horizontal wheel sensitivity to one quarter for smaller steps, without adding response lag. Display hover help was updated. Limits, pointer-level anchoring and live replay remain; contracts, 18 interaction cases and 12 audio-invariance cases passed. Version 1.4.9 later changes the horizontal modifier to Ctrl.

##### 1.4.5 — 2026-10-16

- 中文：Display 纵轴 dB 刻度统一保留一位小数，避免缩放后出现冗长数字。仅改变文字精度，不改变实际范围、阈值或音频精度；离屏预览、行为约定与音频不变性检查通过。
- English: Formats Display dB-axis labels to one decimal place to avoid long numbers after zooming. This changes text formatting only, not actual ranges, thresholds or audio precision. Offscreen previews, behavior contracts and audio-invariance checks passed.

##### 1.4.4 — 2026-10-16

- 中文：SAFE 改名 TRANSPARENT，中文说明强调瞬态、细节和减少噼啪声；参数 ID、算法、默认关闭及零 ms 禁用规则不变。加入鼠标电平为中心的纵向滚轮、Shift 横向滚轮与右键复位，当时暂时取消框选。18 组缩放、12 组音频不变性和中文提示检查通过；框选后于 1.4.7 恢复。
- English: Renames SAFE to TRANSPARENT and explains transients, detail and click reduction in Chinese help; parameter IDs, algorithm, default-off and zero-ms disabling remain. Adds pointer-centred vertical wheel zoom, Shift horizontal zoom and right-click reset, temporarily replacing rectangle zoom. Eighteen zoom cases, 12 audio-invariance cases and Chinese tooltip checks passed; rectangle zoom returns in 1.4.7.

##### 1.4.3 — 2026-10-16

- 中文：用户试听后将最大 Lookahead 从试验用 105 ms 改为 100 ms，最终五档为 0 / 25.3 / 50.6 / 76 / 100 ms。旧 105 ms 设置恢复到 100 ms 并保留 Window 比例；Display 滞后修复保留。真实插件加载、状态迁移、36 组延迟与 15 组脉冲检查通过。
- English: After listening, the maximum Lookahead changes from the experimental 105 ms to 100 ms. Final presets are 0 / 25.3 / 50.6 / 76 / 100 ms. Saved 105 ms settings load at 100 ms while preserving Window proportion; the Display lag fix remains. Real plug-in loading, state migration, 36 latency fixtures and 15 pulse fixtures passed.

##### 1.4.2 — 2026-10-16

- 中文：修复框选后历史时间偏移累积，导致 Display 长时间落后声音的问题。缩放保留比例，播放时右端跟随最新音频；旧工程的历史偏移清零。此版真实交付的 Lookahead 为 0 / 25.3 / 50.6 / 76 / 105 ms，供用户比较高延迟；旧档位就近迁移，保留参数身份、独立模式及 A/B。27 组跟随、33 组状态迁移和实际拖动实时更新检查通过；一小时为模拟时间线，不是一小时 DAW 实测。
- English: Fixes accumulated historical offsets after rectangle zoom that could make the Display lag far behind audio. Zoom keeps its scale while playback follows the live edge, and old project offsets are cleared. This delivered version used 0 / 25.3 / 50.6 / 76 / 105 ms for high-latency comparison. Old presets map to the nearest values while parameter identity, separate modes and A/B remain. Twenty-seven follow cases, 33 migration cases and real drag replay checks passed; the one-hour case is a simulated timeline, not a one-hour DAW test.

所有以上版本均为实际交付的数字版本；未由用户另行指定为 Stable。最后用户选定的 Stable 仍为 1.4.1。Windows 自动检查与离屏渲染不等于所有宿主中的人工试听；Mac 验证等级以本次 Release 说明为准。

All versions above were delivered numeric versions, without a new user-selected Stable designation. The last user-selected Stable remains 1.4.1. Windows automated/offscreen checks do not imply manual listening in every host; see this Release for the Mac validation level.

##### 1.4.1 - Stable, 2026-10-14

- 中文：ST/LR/MS 模式按钮统一为紧凑尺寸；LR/MS 的 LINK 紧邻右侧，切换顺序为 ST → LR → MS，保留原参数编号及自动化含义。放大阈值标签，将 LUFS 表缩小移到 Display 左下角。
- English: Uses compact ST/LR/MS buttons with LINK immediately beside LR/MS, cycles ST → LR → MS and preserves saved parameter IDs. Enlarges threshold labels and moves the compact LUFS meter to the lower-left of the Display.
- 中文：Super 与 Classic 阈值范围统一为 -90 至 0 dB，取消 Super -inf。原 -inf 默认/复位改为 -90 dB，原 0 dB 默认保留。旧工程、预置和 A/B 低于 -90 dB 的阈值恢复为 -90 dB，Range OFF 保留；合法自动化位置和无条件 Output LINK 不变。
- English: Super and Classic thresholds share -90 to 0 dB; Super -inf is removed. Former -inf defaults/resets become -90 dB; existing 0 dB defaults remain. Lower legacy project/preset/A/B thresholds load as -90 dB. Range OFF, legal automation positions and unconditional Output LINK remain.
- 中文：配套中英文手册各 49 页，尽早解释 ST 的两个 Link，分开介绍 Lookahead/Window 与 SAFE；明确默认值、Alt/Option 复位与旧工程兼容。经用户指定为 Stable。
- English: Matching 49-page manuals explain both ST Links early, separate Lookahead/Window from SAFE, and distinguish defaults, Alt/Option resets and legacy recall. Stable status was explicitly selected by the user.

##### 1.4.0 - Stable, 2026-10-14

- 中文：整理 Compressor/Clipper/Limiter 三种模式。Clipper 只下压，Ratio 10:1-1000:1，无 Ceiling，L/R Link 默认/Alt 为 0%，Output LINK 默认关闭。Comp/ST 的 L/R Link、M/S Link 同时提供，默认/Alt 均为 100%；两者都为 0% 时两种独立处理各占一半。
- English: Consolidates Compressor/Clipper/Limiter. Clipper is downward-only, 10:1-1000:1, without Ceiling; L/R Link defaults/resets to 0% and Output LINK starts off. Comp/ST provides both L/R and M/S Links, each default/reset 100%; at both 0%, independent L/R and M/S processing is mixed equally.
- 中文：修正 Clipper 最低 Ratio 灯带、Window 调回 0 的 Display 一致性；Clipper 的每声道 GR 保持最大值，双击或重新播放清零。修复 Limiter Output LINK 在 Ratio 1:1 或下压关闭时失效，联动仅由开关决定，双压 UP 保持独立。
- English: Fixes the Clipper minimum-Ratio arc and Display consistency when Window returns to zero. Per-channel Clipper GR holds its maximum until double-click or new playback. Limiter Output LINK remains active at Ratio 1:1 or with DOWN off; only its switch controls linking, and Dual UP remains independent.

<a name="sc-1-3"></a>

#### 1.3.x · Window、Match 与阈值 / Window, Match and thresholds

##### 1.3.7 - Historical development delivery, 2026-10-14

- 中文：首次交付三种处理模式、Comp/ST 双 Link、零 Window/零 Lookahead 下禁用 SAFE，以及 Display 框选放大和右键恢复。缩放保持滚动，改进 Ceiling 对齐和绘制流畅性，保留参数调整时的实时历史响应。此版本当时以 Candidate 名称交付，未设为 Stable；历史标识保留，功能后续并入 1.4.0。
- English: First delivered the three processing modes, two Comp/ST Links, SAFE disabling at zero Window/Lookahead and rectangle Display zoom with right-click reset. Zoom keeps scrolling; Ceiling alignment/rendering improve while live parameter replay remains. Historically delivered as Candidate, not Stable; this historical label is retained and the work was consolidated into 1.4.0.

##### 1.3.6 — Stable, 2026-10-12

- 中文：所有悬停说明改为中文，并补齐 Input、Output、Makeup、Mix、Key Gain、模式切换和 A/B 等控件及数值栏的说明。统一 UTF-8 与中西文字体回退，覆盖 Windows 和 macOS；Alt/Option 复位说明保持一致。
- English: Converts hover help to Chinese and fills missing tips for Input, Output, Makeup, Mix, Key Gain, mode and A/B controls, including numeric readouts. Uses explicit UTF-8 and CJK font fallback on Windows and macOS, with consistent Alt/Option reset guidance.
- 中文：外部侧链曲线独立显示经过 HPF 和 Key Gain 后的信号，与主音频对齐，不再随 Window、SAFE 或 OS 改变。内部侧链的输出预览与原始曲线使用相同输入基准，修正低谷被填平、看似压缩后反而抬升的问题；未改变 Classic/Super 压缩规则。
- English: EXT history displays aligned post-HPF/Key-Gain audio independently of Window, SAFE and OS. INT output projections share the captured input reference, correcting filled valleys and apparent gain increases without changing the Classic/Super compression law.
- 中文：拖动 Window 和侧链 HPF 时可更新历史曲线；后台重算按耗时限制刷新频率，松开后完成最终刷新。高倍 OS 下显示刷新可能较慢。新实例普通模式和 Limiter 均默认 1x OS；已保存的工程、预设、A/B 和模式选择继续恢复。
- English: Window and sidechain HPF drags refresh history with bounded, adaptively paced background replay and a final refresh on release; higher OS may refresh more slowly. New Normal and Limiter instances default to 1x OS while saved project, preset, A/B and mode settings are retained.
- 中文：更新配套中英文用户手册，各 44 页。经用户确认设为 Stable；复用已验证并安装的 Windows 成品，macOS 从相同对应源码构建。
- English: Includes updated 44-page Chinese and English manuals. Promoted to Stable by user approval, reusing the verified installed Windows product and building macOS from the corresponding source.


<details>
<summary>1.3.6 历史升级说明与当时手册 / Historical migration notes and manuals</summary>

Limiter 旧 ST 设置迁移为 L/R Link 100%，旧 LR/MS 为 0%；旧 L（MS 为 M）参数成为共用值。Limiter 不再使用 Range。Display Scale 不会改变阈值；Classic 最低 -90 dB，Super 最低 -inf。如果旧 1.3.4 已将阈值存为 -45 dB，本版无法恢复更早的数值。旧双组参数工程可能改变声音，请另存工程并试听。

Older Limiter ST migrates to L/R Link 100%; LR/MS to 0%, with former L (M in MS) settings shared. Limiter Range is inactive. Display Scale does not change thresholds: Classic reaches -90 dB, Super -inf. If 1.3.4 already saved a clamped -45 dB value, earlier values cannot be reconstructed. Older split-channel sessions may sound different; save a session copy and audition it.

Window 只改变检测时长，不改变选定延迟；SAFE 可能衰减强音前后的声音。0 ms、较低 Window（尤其低于 10 ms）和 Limiter 推荐比较过采样。切换 Limiter 仍可能因 Ceiling 额外延迟触发宿主补偿。

Window changes detection duration at fixed latency. SAFE may attenuate audio around loud events. Compare OS at 0 ms, short Window (especially below 10 ms), and in Limiter. Limiter switching can still trigger host compensation because Ceiling adds latency.

1.3.6 中文手册 · 1.3.6 English manual

</details>

##### 1.3.5 — Stable, 2026-10-11

- 中文：Display 新增 Scale 按钮，在 -30 / -60 / -90 dB 之间切换，普通模式与 Limiter 共用。图表、阈值推子和拖动精度同步刻度，保留实际阈值与声音；超出视野的阈值保留真实读数并以星号提示。取消 Limiter 固定 -45 dB 限制，继续移除其 Range。Scale 随工程保存，A/B 和 Limiter 切换保持一致。更新中英文 44 页说明书。修正复用 Windows 构建目录时版号资源未更新的问题。用户已确认并指定为 Stable；双语手册配套发行。
- English: Adds a shared Display Scale button for -30 / -60 / -90 dB views in Normal and Limiter. Graphs, threshold faders and drag sensitivity follow the view without rewriting actual thresholds or changing audio; out-of-view readouts retain their value and show an asterisk. Removes the fixed Limiter -45 dB restriction while keeping Limiter Range disabled. Scale persists with the project and stays consistent across A/B and Limiter changes. Updates both 44-page manuals and fixes Windows resource-version refresh in reused build directories. Promoted to Stable by explicit user instruction, with matching bilingual manuals.

##### 1.3.4 — Stable, 2026-10-11

- 中文：Limiter 的 Display 与 Single / UP / DOWN 阈值统一为 -45 至 0 dB；移除 Limiter 的 Range 控件及其处理作用，普通压缩保持原行为。按用户要求保留切换 Limiter 时原有的延迟变化。中文手册重新整理 Lookahead / Window、独立 SAFE 章节、Range 的功能与操作顺序、噼啪声提示，以及上压和下压的对称关系。用户已确认并指定为 Stable；配套 44 页英文手册已完成。
- English: Limiter Display and Single / UP / DOWN thresholds now span -45 to 0 dB. Removes Limiter Range controls and processing while preserving normal compression behavior. Existing Limiter-switch latency behavior is retained at the user's request. The approved Chinese manual clarifies Lookahead / Window, SAFE, Range operation and crackles, and the upward/downward compression relationship. Promoted to Stable by explicit user instruction; matching 44-page English manual is included.

##### 1.3.3 — Stable, 2026-10-11

- 中文：统一 Window 毫秒控件；SAFE 移至右下，0 ms 禁用。Limiter 采用完整 ST 界面、单张 Display、一组共用阈值和 Ratio/Makeup/Mix/ON，内部保留可调关联的左右独立检测；移除参数 LINK、双压 Ratio LINK 和声道 Monitor（Limiter 固定完整立体声输出），保留 0–100% 音频 L/R Link（覆盖动态及 Ceiling）。普通 LR/MS 参数 LINK 同步对应 Dual ON。MATCH 支持播放中累计匹配，点击不清空、不重复叠加补偿；停止保留，下次播放重置。ECO 缺失分析时不提供不完整播放的 MATCH。详见新版双语用户手册。
- English: Window in ms; relocated SAFE disabled at zero Lookahead. Limiter has a full ST presentation with a single history panel and common boundaries/Ratio/Makeup/Mix/enables, while retaining independent L/R detection with adjustable gain coupling, no parameter LINK, UP/DOWN Ratio LINK or channel Monitor (always stereo output), and a numeric 0–100% audio link through dynamics and Ceiling. Normal LR/MS parameter LINK pairs matching Dual enables. MATCH retains the playback capture across clicks without re-adding correction; stop retains it and restart resets it. ECO skips are not treated as a complete capture. Promoted to Stable after user acceptance.

##### 1.3.2 — Stable, 2026-10-09

- 中文：检测切换统一为 SAFE 按钮，位于 Limiter 右侧。新实例默认关闭；点亮为黄色 Safe，关闭为 Normal。Normal 显示 Distort 百分比，Safe 显示 Window 毫秒；切换保持实际窗口长度。更新配套中英文 43 页手册。DSP 沿用已验证的 1.3.1 后续方案。
- English: A fixed SAFE button sits to the right of Limiter, off by default in new instances. Lit yellow means Safe; unlit means Normal. Normal shows Distort percent, Safe shows Window in milliseconds; switching retains the actual window. Includes matching 43-page Chinese and English manuals. DSP retains the verified final 1.3.1 design.

##### 1.3.1 — Development series consolidated into 1.3.2

- 中文：在固定 Lookahead 基础延迟内加入可调检测窗口。Normal 的 Distort 0% 对应全窗口，100% 对应零窗口；Safe 的 Window 为 0 至当前 Lookahead。手动切换 Lookahead 和 Alt 单击恢复全窗口，工程及 A/B 保留已存设置。过采样统一为 1x/4x/8x/16x，覆盖所有 Lookahead 的动态与 Ceiling；保留 1x 音频下的独立 TP 重建检测。移除 10 ms 档，旧 10/5 ms 状态迁移至 26 ms，最终档位为 0/26/40/80/100 ms。Limiter 上压阈值不再参与 Output/Makeup 联动，Super 最低 -inf、Classic 最低 -90 dB；下压和 Makeup 联动保留。修正 0 ms、Lookahead 切换及 A/B 的 Display 对齐。
- English: Adds an adjustable detector window within the fixed Lookahead base delay. Normal Distort maps 0% to the full window and 100% to zero; Safe Window spans zero to the current Lookahead. Manual Lookahead changes and Alt-click restore the full window; projects and A/B retain saved settings. Unified 1x/4x/8x/16x audio oversampling covers dynamics and Ceiling at every Lookahead, including independent TP reconstruction at native 1x audio. Removes the 10 ms preset; old 10/5 ms states migrate to 26 ms. Final presets are 0/26/40/80/100 ms. Limiter UP Threshold no longer links to Output/Makeup; its Super floor is -inf and Classic floor is -90 dB. DOWN and Makeup linking remain. Corrects Display alignment at 0 ms and across Lookahead/A/B changes.

##### 1.3.0 — Detector investigation and comparison candidate

- 中文：针对带 Delay/混响素材的持续噼啪声，引入前后窗口峰值取较小值与取较大值的对比方案，并排查 1:1 Display 参考对齐。较大峰值方案以提前压及峰后压为代价，帮助抑制快速增益变化；相关候选方案在 1.3.1 中进一步整理。本系列未采用隐藏 Attack/Release 作为动态修复。
- English: Investigates persistent crackles on delay/reverb material with a comparison between the smaller and larger of past/future window peaks, alongside unity-ratio Display reference alignment. The larger-peak approach trades pre/post-attenuation for reduced rapid gain changes; the candidate designs are consolidated in 1.3.1. No hidden Attack/Release stage was introduced as the dynamics fix.

<a name="sc-1-2"></a>

#### 1.2.x · 上压与下压、Limiter 与性能 / Upward and downward compression, Limiter and performance

##### 1.2.42 — Stable, 2026-10-01

- 中文：新增 FULL 停播极低残留保守休眠，保留实时监听与播放/录音/离线处理；无输出渐变及延迟变化。Windows 自动测试通过，Cubase ASIO-Guard 数值未量化。
- English: Added conservative FULL low-residual sleep on known Stop while retaining live monitoring and playback/recording/offline processing. No output fade or latency change. Windows automated tests passed; Cubase ASIO-Guard was not quantified.

##### 1.2.41 — Stable, 2026-10-01

- 中文：ECO 宿主明确停播即停止处理，恢复时清除旧缓存；FULL 保留实时监听。优化 DSP 环形索引，Windows 自动检查通过。
- English: ECO suspends processing on a known host Stop and clears stale state on resume; FULL retains live monitoring. DSP ring-index optimization and Windows automated checks passed.

##### 1.2.40 — Diagnostic candidate

- 中文：补充宿主停播输入峰值及侧链来源诊断，未改变音频休眠规则。
- English: Added stopped-input peak and sidechain-source diagnostics without changing sleep behavior.

##### 1.2.39 — Diagnostic candidate

- 中文：修复性能诊断提示入口及新实例 FULL/ECO 选择记忆；不宣称解决停播负载。
- English: Repaired performance diagnostics entry and last-choice recall for new FULL/ECO instances; no stopped-load fix was claimed.

##### 1.2.38 — Performance candidate

- 中文：优化 0 ms 检测器及 ECO 关窗分析，增加停播计时诊断；后续由 1.2.39 修复诊断入口。
- English: Optimized 0 ms detection and closed-editor ECO analysis and added stopped-time diagnostics; the diagnostics entry was repaired in 1.2.39.

##### 1.2.37 — Performance candidate

- 中文：尝试降低停播负载；用户 Cubase 测试未观察到改善，因此没有提升为 Stable。
- English: Attempted to reduce stopped load; the user's Cubase test did not show improvement, so this was not promoted to Stable.

##### 1.2.36 — Previous candidate

- 中文：加入独立 Core/Ceiling 过采样倍率及 Limiter 相关更新；早期 Stable 提升随后撤回。
- English: Added independent Core/Ceiling oversampling options and Limiter updates; an earlier Stable promotion was subsequently withdrawn.

| 版本 / Version | 中文 | English |
| --- | --- | --- |
| **1.2.35**<br>Windows 版 / Windows build | FULL/ECO 改为逐实例随工程保存。宿主停播、全部输入为零且尾音消退后，过采样与 Ceiling 可休眠，播放或信号恢复时唤醒。 | FULL/ECO became a per-instance session setting. Oversampling and the ceiling could sleep after silent transport stops and tail decay, then wake for playback or incoming audio. |
| **1.2.34**<br>历史开发版 / Development | 加入 FULL/ECO 以控制关窗后的分析，并让 Limiter 的 Ceiling 独立选择过采样倍率。旧工程的 Ceiling 默认 8x。 | Introduced FULL/ECO for background analysis and an independent ceiling oversampling selector in Limiter. Older sessions defaulted to an 8x ceiling. |
| **1.2.33**<br>诊断 / Diagnostic | 性能诊断版，分别考察动态计算与表头分析带来的负载，供后来的 FULL/ECO 设计参考。 | A diagnostic build examined dynamics and metering costs for the later FULL/ECO design. |
| **1.2.32**<br>诊断 / Diagnostic | 性能诊断版，单独测试声道处理分支的开销。 | A diagnostic build isolated the processing cost of the channel domains. |
| **1.2.31**<br>诊断 / Diagnostic | 性能诊断版，单独测试普通压缩核心的处理负载。 | A diagnostic build isolated the load of the normal compression core. |
| **1.2.30**<br>诊断 / Diagnostic | 性能诊断版，单独测试 Limiter 最终 Ceiling 的处理负载。 | A diagnostic build isolated the processing cost of the limiter’s final ceiling. |
| **1.2.29**<br>诊断 / Diagnostic | 性能诊断版，用于对比动态 Display 工作时产生的负载。 | A diagnostic build measured the cost of running the Dynamic Display. |
| **1.2.28**<br>Stable | 普通压缩移除仅属于 Limiter 的额外延迟。Limiter 的采样削峰与真峰值保护共用 8x 路径，切换 TP 时两者延迟一致。 | Removed limiter-only latency from normal compression. Sample clipping and true-peak protection shared an 8x limiter path with the same latency when switching TP. |
| **1.2.27**<br>历史开发版 / Development | Display 按音频采样时间绘图，连续拖动参数时历史曲线能按原速度向前。减少拖动时重复计算压缩曲线的开销。 | Timed the Display from audio samples so the history kept scrolling at the correct speed while controls were dragged. Reduced repeated curve calculations during the drag. |
| **1.2.26**<br>历史开发版 / Development | 拖动旋钮时按下或松开 Shift，数值会从当前位置继续微调，解决了突然跳值的问题。 | Pressing or releasing Shift during a knob drag now continued from the current value, fixing jumps when entering or leaving fine adjustment. |
| **1.2.25**<br>历史开发版 / Development | Limiter 下压可从 1:1 连续调到 1000:1。上下压阈值和 Makeup 与 Output 可作等量反向联动，进 Ceiling 前的力度更容易调。 | Limiter downward ratios became continuous from 1:1 to 1000:1. The active upward or downward threshold and Makeup could move inversely with Output in equal dB steps before the ceiling. |
| **1.2.24**<br>历史开发版 / Development | 修正当时 Limiter 单压 Ratio 的 Alt 单击复位值，使其回到该版本的新实例默认值 200:1。 | Fixed Alt-click on the Limiter Single Ratio. It now recalled that version’s new-instance default of 200:1. |
| **1.2.23**<br>历史开发版 / Development | 把 Limiter 单压的上压范围也收窄至 1:8–1:1，与双压一致。保存值超出新范围时，载入会取最近边界。 | Limited the upward half of Limiter Single to 1:8–1:1 to match Dual. Loading a value outside the new range clamped it to the nearest limit. |
| **1.2.22**<br>历史开发版 / Development | Limiter 双压的 UP Ratio 范围收窄至 1:8–1:1。载入较早工程时，仅该参数按新边界恢复。 | Narrowed the Limiter Dual UP Ratio to 1:8–1:1. Only that control was clamped to the new range when loading older sessions. |
| **1.2.21**<br>历史开发版 / Development | 缓存 Display 的历史重绘，改善多实例运行和拖动参数时的图形刷新。改参数后仍可用当前设置查看保留的历史。 | Cached Display projections for smoother redraws across several instances and during parameter edits. Retained history could still be viewed with the new settings. |
| **1.2.20**<br>历史开发版 / Development | 修复 Display 中检测时间错配造成的尖峰。Cut/Mix 线按当前压缩曲线与 Mix 重算，TP 开启时再计入额外衰减。 | Fixed spurious Display spikes caused by mismatched detector timing. Cut/Mix was recalculated from the current curve and mix, with extra attenuation included when TP was active. |
| **1.2.18**<br>历史开发版 / Development | Limiter 开启 TP 时新增 TIGHT、AUTO、SMOOTH 三档峰后恢复速度，三档共用同一真峰值上限。 | Added Tight, Auto and Smooth recovery choices for the true-peak limiter. They change the recovery after a peak while sharing the same ceiling. |
| **1.2.17**<br>Stable | 恢复 Limiter 的回溯显示。改变压缩、混合、输出或 TP 设置时，已有曲线随新设置重新绘制。右侧表头保留实时测量。 | Restored retrospective display in Limiter. Changing dynamics, mix, output or TP settings redrew the existing curves. The meters continued to show real-time measurements. |
| **1.2.16**<br>试验 / Test | 试验在动态处理后显示 TP 对曲线的影响。后续版本继续调整历史曲线的重算方式。 | Tested displaying the effect of true-peak processing after the dynamics stage. Later versions refined how retained curves were recalculated. |
| **1.2.15**<br>历史开发版 / Development | 减少 TP 表头换算电平时的重复计算，保留 Display、增益变化表和保持值原有的读数。 | Reduced repeated level conversions for true-peak metering while preserving the Display, gain-change meter and hold readings. |
| **1.2.14**<br>历史开发版 / Development | 将最终 Ceiling 的实际衰减计入 GAIN +/− 表和峰值保持，使表头能反映限幅造成的衰减。 | Included the actual final-ceiling attenuation in the GAIN +/− meter and its peak hold so limiter reduction was visible there. |
| **1.2.13**<br>历史开发版 / Development | 动态 Display 首次计入采样峰值或真峰值 Ceiling 产生的衰减。 | The Dynamic Display began including attenuation from the sample-peak or true-peak ceiling. |
| **1.2.12**<br>历史开发版 / Development | TP 开启时，显示的 Ceiling 成为实际真峰值目标。仅在重建峰值越界时修正，低于上限的声音保持原电平。 | With TP on, the displayed ceiling became the true-peak target. Correction ran only for reconstructed overshoots, leaving quieter material at its existing level. |
| **1.2.11**<br>历史开发版 / Development | Limiter 联动改为严格的等量反向调节。DOWN 阈值或 Makeup 变化 1 dB 时，Output 反向变化 1 dB。 | Limiter linking adopted an exact inverse relationship. Moving the DOWN threshold or Makeup by 1 dB moved Output by 1 dB in the opposite direction. |
| **1.2.10**<br>试验撤回 / Withdrawn | 试验把算法选择纳入 Limiter 的输出联动。此方案被否决，1.2.11 从 1.2.9 的实现继续开发。 | Tested linking algorithm selection to limiter output compensation. The experiment was rejected, and 1.2.11 resumed development from 1.2.9. |
| **1.2.9**<br>2026-09-28 · 历史开发版 / Development | 普通压缩和 Limiter 从首次使用开始分别保存参数。普通 Makeup 为 ±30 dB，Limiter 保留 ±120 dB，并修正 Ratio、Mix 与 Output 的补偿联动。 | Normal compression and Limiter kept separate settings from first use. Normal Makeup used ±30 dB, Limiter kept ±120 dB, and Ratio/Mix compensation linking to Output was corrected. |
| **1.2.8**<br>2026-09-28 · Stable | 在 Limiter 的 Single 与 Dual 间切换时，两个模式接续当前下压阈值。ST、L、R、M、S 各自保存，解决了切换时阈值跳回旧值的问题。 | Limiter Single and Dual carried the current downward threshold across mode changes for each of ST, L, R, M and S, fixing jumps to an old value. |
| **1.2.7**<br>2026-09-27 · Stable | 加入独立的 Limiter、最终 Ceiling 和真峰值保护。耳机监听可在限幅后抵消可见输出增益，便于听清削峰对声音的影响。 | Added a separate Limiter with a final ceiling and true-peak protection. Headphone monitoring could cancel the visible output gain after limiting for easier auditioning. |
| **1.2.6**<br>2026-09-27 · Stable | Classic 和 Super 都改用时间对齐的前后峰值检测，改善强音到来前对较弱信号的过早衰减。默认预读仍为 26 ms。 | Both curves gained time-aligned past/future peak detection, reducing premature attenuation of quieter material ahead of a loud event. Default lookahead remained 26 ms. |
| **1.2.5**<br>2026-09-27 · Stable | Classic 阈值下限改为 −90 dB。A/B 对完整处理结果作淡变，Match 移除绝对响度门限，Makeup 可达 ±120 dB。 | Set the Classic threshold floor to −90 dB, crossfaded complete A/B results, removed the absolute loudness gate from Match and expanded Makeup to ±120 dB. |
| **1.2.4**<br>2026-09-26 · 历史开发版 / Development | 加入可切换的 Classic 和 Super，支持在 A/B 中比较固定 dB 比例和原版非线性曲线。旧工程按当时使用的算法恢复。 | Added switchable Classic and Super curves so A/B could compare the fixed-dB response with the original nonlinear response. Older sessions recalled their original curve. |
| **1.2.3**<br>2026-09-26 · Stable | 正式采用固定 dB 比例处理有限阈值。上压与下压使用互为倒数的斜率，保留原有无穷小阈值的处理。 | Adopted fixed dB ratios at finite thresholds. Upward and downward processing used reciprocal slopes, with the legacy response retained at minus infinity. |
| **1.2.2**<br>2026-09-26 · Stable | 把 Ratio 范围定为 1:1000–1000:1，默认 1:1。恢复相对 Ratio Link，并加入 Input 与 Output 的等量反向联动。 | Set Ratio to 1:1000–1000:1 with a 1:1 default. Restored relative Ratio Link and added equal-and-opposite linking between Input and Output. |
| **1.2.1**<br>试验 / Test | 本地试验无穷大 Ratio。后续 1.2.2 采用有限比例，这个试验没有单独发布。 | A local experiment tested infinite ratios. The finite range in 1.2.2 superseded it, and this trial had no standalone release. |
| **1.2.0**<br>2026-09-10 · Stable | 加入上压、Range 和 Dual 两个阈值。Rev4 给上下压分支独立开关，并让有限 Range 边界的增益连续回到 0 dB，减少越界时的噼啪声。 | Introduced upward compression, Range and dual thresholds. Rev4 added independent branch switches and a continuous return to unity at finite range boundaries to reduce crackles. |

<a name="sc-1-1"></a>

#### 1.1.x · 侧链、曲线回放与界面 / Sidechain, history replay and interface

| 版本 / Version | 中文 | English |
| --- | --- | --- |
| **1.1.9**<br>2026-09-08 · Stable | 界面改为 3:2 横向布局，给历史曲线更宽的空间。插件记住用户调整后的横向窗口尺寸。 | Switched to a 3:2 landscape layout with a wider history graph and independent recall of the resized window. |
| **1.1.8**<br>2026-09-07 · Stable | 调整深色主题旋钮的立体感。Rev2 加宽、提亮并加长浅色主题指针，小幅度调节更容易辨认。 | Refined the dark knobs and their depth. Rev2 made the light-theme pointers wider, brighter and longer for clearer fine adjustments. |
| **1.1.7**<br>2026-09-07 · Stable | 加入 Dark，与 Light、Classic 三种主题间可直接切换，并记住上次选择。 | Added Dark alongside Light and Classic, with one-click theme switching and recall of the last selection. |
| **1.1.6**<br>2026-09-07 · Stable | 重新制作浅色主题的旋钮、面板与表头。第一稿被放弃，Rev2 定下旋钮，Rev3 加深暖灰面板并改善表头层次。 | Reworked the light theme’s knobs, panels and meters. The first revision was rejected, Rev2 established the knobs and Rev3 refined warm-grey panels and meter shading. |
| **1.1.5**<br>2026-09-02 · Stable | Display 提高到每秒 60 次、480 个历史点，继续显示约八秒。缓存曲线，改善大幅衰减时的绘图流畅度。 | Raised the Display to 60 Hz and 480 points across roughly eight seconds. Cached rendering made heavy gain reduction smoother to draw. |
| **1.1.4**<br>2026-09-02 · 历史开发版 / Development | 修复侧链高通改变后，最新的历史重绘请求偶尔丢失的问题，并缩短重绘等待。 | Fixed occasionally lost history redraws after changes to the sidechain high-pass filter and reduced redraw delay. |
| **1.1.3**<br>2026-09-02 · 历史开发版 / Development | 调节侧链 Key Gain 时可重新显示整段历史。调完高通频率后，插件会用保留的侧链信号更新曲线。 | Changing Key Gain could reproject the visible history. Adjusting the high-pass filter replayed retained sidechain audio to update the graph. |
| **1.1.2**<br>2026-09-02 · Stable | Display 的增益变化计入 Mix，按当前参数重新显示历史，并加入外部侧链轮廓。 | The gain-change graph began accounting for Mix. Retained history redrew with current settings, with a separate external-key trace. |
| **1.1.1**<br>2026-09-02 · Stable | 加入默认关闭的 20–500 Hz 侧链高通，可通过 Key Level 和 Listen 检查送往检测器的信号。 | Added a default-off 20–500 Hz sidechain high-pass filter. Key Level and Listen followed the signal sent to the detector. |
| **1.1.0**<br>2026-09-02 · Stable | 加入外部侧链、INT/EXT 切换、Key Gain、电平与 Listen，可用另一轨音频触发压缩。 | Added external key input, INT/EXT selection, Key Gain, a key level meter and Listen, so another track could trigger compression. |

<a name="sc-1-0"></a>

#### 1.0.x · 左右与中侧处理 / Left/right and mid/side processing

| 版本 / Version | 中文 | English |
| --- | --- | --- |
| **1.0.4**<br>2026-09-01 · Stable | 可切换 Light 和 Classic 两种主题，重新打开插件时会恢复上次的外观。 | Added Light and Classic themes with recall of the last choice when the editor reopened. |
| **1.0.3**<br>Stable | LR 可单听左或右声道，MS 可单听中或侧，并在双扬声器中央监听所选分量。增加 Universal 2 AU 构建支持。 | Added centred solo monitoring of left/right or mid/side components and support for building a Universal 2 Audio Unit. |
| **1.0.2**<br>2026-08-30 · Stable | Ratio、Threshold、Makeup、Mix 在 LR/MS 中可保持原有差值联动。拖动、Shift 微调与直接输入都遵守相同边界。 | Relative linking in LR/MS preserved offsets for Ratio, Threshold, Makeup and Mix across normal dragging, fine adjustment and numeric entry. |
| **1.0.1**<br>2026-08-30 · Stable | 恢复预读峰值检测核心，并可独立调节左右或中侧分量。动态 Display 使用 0 至 −90 dB 的刻度。 | Restored the lookahead peak detector, with independent settings for left/right or mid/side components and a 0 to −90 dB Dynamic Display. |
| **1.0.0**<br>试验撤回 / Withdrawn | 试验解析振幅映射与独立左右、中侧参数。该声音方案被否决，后续版本恢复预读峰值检测。 | Tested analytic amplitude mapping with independent LR/MS controls. The sound was rejected and later work restored lookahead peak detection. |

<a name="sc-0-9"></a>

#### 0.9.x · 增益、阈值与界面设计 / Gain, threshold and interface design

| 版本 / Version | 中文 | English |
| --- | --- | --- |
| **0.9.7**<br>试验 / Test | 从 0.9.4 的峰值检测重新实现阈值。关闭阈值保留原动态曲线，开启时设置处理下界，支持 0.01 dB 微调。 | Rebuilt threshold control on the 0.9.4 peak detector. Off kept the original curve, while an enabled threshold set the lower processing boundary with 0.01 dB adjustment. |
| **0.9.6**<br>2026-08-30 · 试验撤回 / Withdrawn | 试验按波形区段取峰，观察强音到来前弱音被提前压低的现象。该检测方案后来撤回。 | Tested a segment-based peak detector to investigate attenuation just ahead of loud events. This detector was later withdrawn. |
| **0.9.5**<br>2026-08-30 · 试验撤回 / Withdrawn | 试验可关闭的硬阈值，以及动态曲线旁的阈值推子。此分支后来撤回，阈值在 0.9.7 重新实现。 | Tested a switchable hard threshold and a fader beside the graph. This branch was withdrawn and the threshold was rebuilt in 0.9.7. |
| **0.9.4**<br>公开版 / Public release | 提高可编辑数值的文字对比度，让读取和输入参数更清楚。 | Increased contrast for editable numerical readouts so parameter values were easier to read and enter. |
| **0.9.3**<br>公开版 / Public release | 恢复浅色矢量旋钮，保留 0.9.2 新增的输入、输出增益及其工程记忆。 | Restored the light vector knobs and kept the input and output trims introduced in 0.9.2, including session recall. |
| **0.9.2**<br>2026-08-27 · 历史开发版 / Development | 加入输入和输出增益。输入增益影响检测，输出增益在 Mix 后调整最终电平。试用了新的旋钮图像。 | Added input and output trims. Input gain drives detection, while output gain trims the final post-mix level. This build also trialled a new knob design. |
| **0.9.1**<br>历史开发版 / Development | 细化暖色主题的灯光与材质，使旋钮和按钮状态更易区分。 | Refined lighting and materials in the warm theme to distinguish knob and button states more clearly. |
| **0.9.0**<br>历史开发版 / Development | 采用暖白色界面和单击循环的 ST、MS、LR 模式按钮，保留原有动态处理。 | Introduced the warm light interface and a single button to cycle through ST, MS and LR, retaining the existing dynamics. |

<a name="sc-0-1"></a>

#### 0.1.x · 首批原型、预读与响度匹配 / Prototypes, lookahead and loudness matching

| 版本 / Version | 中文 | English |
| --- | --- | --- |
| **0.1.10**<br>公开版 / Public release | 当时仅在 0 ms 预读时提供 1x、8x、16x 过采样。按钮可循环选择并记住倍率，宿主延迟补偿跟随实际路径。 | At this stage, 0 ms lookahead offered 1x, 8x or 16x oversampling. A cycling button remembered the setting, and host latency compensation followed the active signal path. |
| **0.1.9**<br>历史开发版 / Development | 加入线性相位 FIR 过采样和延迟补偿，使干声与旁通和处理路径对齐。 | Added linear-phase FIR oversampling with delay compensation to align the dry, bypass and processed paths. |
| **0.1.8**<br>历史开发版 / Development | 增强增益衰减保持值的可读性，并让界面、文字与控件在调整窗口大小时等比例缩放。 | Made the gain-reduction hold value easier to read and scaled text and controls together as the window was resized. |
| **0.1.7**<br>历史开发版 / Development | 增加两秒增益衰减峰值保持，可看到各声道或中侧分量刚刚发生的最深衰减。 | Added a two-second gain-reduction hold so the deepest recent reduction remained visible for each channel or mid/side component. |
| **0.1.6**<br>历史开发版 / Development | Match 改用门控综合 LUFS 测量干湿响度，并把补偿写入 Makeup。 | Match switched to gated integrated LUFS for comparing dry and wet signals and setting Makeup. |
| **0.1.5**<br>历史开发版 / Development | Lookahead 改为可记忆的固定档位。新实例沿用最后手选值，旧工程恢复保存的档位。 | Replaced free-entry lookahead with fixed settings. New instances recalled the last manual choice and sessions recalled their saved setting. |
| **0.1.4**<br>历史开发版 / Development | 用可调的预读峰值检测取代固定 RMS 窗口，预读时间同时决定音频延迟。 | Replaced the fixed RMS window with adjustable lookahead peak detection. The chosen lookahead also set the audio delay. |
| **0.1.3**<br>历史开发版 / Development | 加入 A/B、复制、撤销、Shift 精调和独立 Makeup，建立可等响度比较的工作方式。 | Added A/B with copying, undo, fine adjustment and independent makeup, establishing a level-matched comparison workflow. |
| **0.1.2**<br>历史开发版 / Development | 加入 ST、MS、LR 处理与双通道电平表，当时的处理路径固定为零采样延迟。 | Added ST, MS and LR processing with two-channel meters. This early signal path ran at zero samples of latency. |
| **0.1.1**<br>历史开发版 / Development | 根据检测电平计算增益，替换早期逐样本整形的 Ratio。重新整理动态 Display 并加入电平表。 | Replaced the prototype’s sample waveshaping with level-dependent gain control, rearranged the Dynamic Display and added meters. |
| **0.1.0**<br>试验 / Test | 最初原型用于试听 Ratio、Makeup、Gate 和 Mix。早期 Ratio 会产生明显失真，随即被重新设计。 | The first prototype tested Ratio, Makeup, Gate and Mix. Audible distortion in the original ratio stage led to its redesign. |

<a name="smbc-history"></a>

### 超级分段压缩历次更新 / Super Multiband Compression history

[1.5.x](#smbc-1-5) · [1.4.x](#smbc-1-4) · [1.3.x](#smbc-1-3) · [1.2.x](#smbc-1-2) · [1.1.x](#smbc-1-1) · [1.0.x](#smbc-1-0) · [0.3.x](#smbc-0-3) · [0.2.x](#smbc-0-2) · [0.1.x](#smbc-0-1)

<a name="smbc-1-5"></a>

#### 1.5.x · 逐段侧链、预设与后台测量 / Per-band sidechains, presets and background metering

##### 1.5.13 · 2026-12-20 · Stable

- 同步系列版本、安装包和双语手册。分频、压缩和侧链操作保持不变。此次 Display 读取功能仅适用于单段版。
- Updated the series version, installers and manuals. Crossovers, compression and sidechains work as before. The new Display access applies only to the single-band plug-in.

##### 1.5.12 · 2026-12-19 · Stable

- 随系列更新安装包、手册和安装说明。分段版保留原有音频处理和侧链。AGENT 只读共享仅在单段版提供。
- Updated the series installers, manuals and installation guides. Multiband processing and sidechains are unchanged. Only the single-band plug-in offers AGENT sharing.

##### 1.5.11 · 2026-12-19

- 同步系列版本号。分段版 Display 的操作保持原样。
- Series version update. Multiband Display controls are unchanged.

##### 1.5.10 · 2026-12-19

- 同步系列版本号，保留原有参数和工程兼容性。
- Series version update with existing parameters and session compatibility preserved.

##### 1.5.9 · 2026-12-13 · Stable

- 恢复独立的 INNER 和 EX 按钮。单击 EX 直接打开外部侧链列表，选中 EX 后再次单击也可修改选路。This Band / Full Band 仍为单击切换。
- INNER and EX are separate buttons again. Click EX to open the external input list or edit your current selection. Click This Band / Full Band to switch the frequency range.

##### 1.5.8 · 2026-12-13

- 左键单击来源按钮切换 INNER / EX，单击旁边的范围按钮切换 This Band / Full Band。两者都直接切换。右键单击 EX 可勾选 DAW 侧链和插件护士发送源，调整每路音量。
- Click the source button to switch between INNER and EX. Click the adjacent button to switch between This Band and Full Band. Right-click EX to select DAW and ChainScope inputs and adjust send levels.

##### 1.5.7 · 2026-12-13

- 侧链来源改为 INNER 和 EX。INNER 使用当前轨道。单击 EX 即可勾选 DAW 侧链、插件护士发送源，或同时使用两者。各频段独立保存勾选和音量，切换时保留 Full Band / This Band 和侧链 EQ。
- Click INNER to use the current track. Click EX to select the DAW sidechain, ChainScope sends or a mix of both. Each band remembers its selections and levels. Switching between INNER and EX keeps the current frequency range and sidechain EQ.

##### 1.5.6 · 2026-12-12

- 每段的侧链来源和频段范围可分别选择。This Track 使用当前轨道，DAW Input 使用宿主侧链，ChainScope 使用插件护士。选好来源后，单击 Full Band 或 This Band 切换全频和当前段。两种范围都可以使用侧链 EQ，Listen 监听送入检测器的信号。切换来源会保留 Multi 勾选和各路音量。
- Choose This Track, DAW Input or ChainScope independently for each band. Click Full Band / This Band to use the entire source or just the frequencies covered by the current band. Sidechain EQ works in both settings. Listen monitors the detector signal. Switching sources preserves selections and gains in Multi.

##### 1.5.5 · 2026-12-12

- 配合插件护士 1.8.39，Multi 会按当前处理延迟与发送端对齐。只使用插件护士时可以关闭宿主外部侧链，播放时仍可查看侧链波形并触发压缩。
- With ChainScope 1.8.39, Multi synchronizes the senders with the compressor’s reported latency. The sidechain waveform and compression remain active during playback with the DAW sidechain bus disabled.

##### 1.5.4 · 2026-12-12

- 在 SC EQ 中选择频段，点击 MULTI 即可同时勾选多个插件护士发送源。各频段分别保存选源和每路音量。勾选 DAW Sidechain 可叠加宿主侧链。旧工程原有的单路设置保持原音量，默认不叠加宿主信号。
- Choose a band in SC EQ and click MULTI to mix multiple ChainScope sends. Each band recalls its own selection and levels. Enable DAW Sidechain to include the host key. Existing single-source projects retain their original level without adding the host key.
- 上下拖动音量，按住 Shift 微调，Alt / Option 单击恢复 0 dB，双击可输入 −∞ 至 +24 dB。
- Drag vertically to adjust a level, hold Shift for fine control, Alt / Option-click to reset to 0 dB, or double-click to enter a value from −∞ to +24 dB.

##### 1.5.3 · 2026-12-12

- SC EQ 的来源菜单加入插件护士 A Send、B Return、C Mixboard。开启 Multi 后，每段可独立选源、调节侧链 EQ 和试听，也可继续使用宿主侧链。
- Each band's SC EQ source menu can select a Multi-enabled ChainScope A Send, B Return or C Mixboard independently. The band's EQ and Listen controls apply to its selected source. Host sidechains remain available.
- 使用 ChainScope 侧链时，插件向宿主报告额外一个缓冲块的延迟。工程按发送源 ID 恢复路由，失联时侧链静音。
- ChainScope routing adds one prepared block of reported latency. The project recalls each source by ID and the key falls silent if that source is unavailable.

##### 1.5.2 · 2026-11-27 · Stable

播放中打开或重新显示 ECO 面板，从这一刻的声音重新测量各段 MATCH，并重新绘制波形、主频谱、侧链频谱和电平峰值。约 400 ms 有效音频后可用 MATCH。停播时打开会等待播放，FREEZE 的选择会保留。

Opening or revealing the ECO panel during playback starts a fresh MATCH measurement for each band. Curves, main and sidechain spectra, and meter peaks use newly received audio. MATCH becomes available after about 400 ms of valid audio. Opening while stopped waits for playback and preserves your FREEZE setting.

##### 1.5.1 · 2026-11-27 · Stable

FULL 在播放时持续记录每段最近八秒的动态曲线。即使开始播放前没有打开面板，或宿主在关窗时暂停了界面，打开即可查看已有曲线。FREEZE 开启时，关窗期间停播也会保留最后的画面。

FULL retains up to eight seconds of dynamics history per band during playback. Opening the panel shows the stored curves even on the first open or after the host suspended its editor. With FREEZE enabled, stopping while the editor is closed retains the last curves.

##### 1.5.0 · 2026-11-03 · Stable

- Slope 右侧新增 FACTORY PRESETS，内置 Master Bus、Vocal Preset、多段 Clipper。一次载入完整设置，支持撤销和 A/B 比较。
- FACTORY PRESETS beside Slope loads Master Bus, Vocal Preset or Multiband Clipper as a complete setup, with undo and A/B comparison.
- Vocal Preset 预选人声三段分频与 Transparent，中段默认关闭；低频控制鼻音稳定性，高频可选 Classic 控制齿音或 Super 调整清晰度。
- Vocal Preset supplies three vocal-friendly regions and Transparent, with the middle band initially off. Use the low band for nasal-tone stability, and the high band with Classic for sibilance or Super for clarity.
- 多段 Clipper 主要用于总线、母带，可作为 Kraftur 或其他类型 Clipper 的替代方案。中英文手册同步更新为 43 页。
- Multiband Clipper is intended primarily for bus and mastering work, as an alternative to Kraftur or other types of clipper. Matching Chinese and English manuals contain 43 pages.

<a name="smbc-1-4"></a>

#### 1.4.x · 逐段联动、显示与 Smooth / Band linking, Display and Smooth

##### 1.4.12 · 2026-11-02 · 已交付 / Delivered

- 每段新增独立 Smooth（0–100%，对应 0–1 ms），默认 0%；在需要时柔化快速增益变化，减轻噼啪声。Single / Dual 共用本段数值，支持工程、A/B、自动化及 Display 历史预览。
- Each band adds Smooth (0–100%, corresponding to 0–1 ms), defaulting to 0%, to soften rapid gain changes when crackles occur. Single and Dual share the band value, including session, A/B, automation and Display-history support.
- 下压 Ratio 上限提高至 1000:1；上压维持 1:200。旧参数映射保留，新扩展参数追加。
- Downward Ratio extends to 1000:1; upward remains 1:200. Existing automation mappings are retained and new extended parameters are appended.

##### 1.4.11 · 2026-10-27 · Stable

- Threshold、UP THR、DOWN THR 均可调至 -inf；Single / UP 默认保持 −90 dB，DOWN 默认保持 0 dB。保留有限阈值与旧工程数值。
- Threshold, UP THR and DOWN THR now reach -inf. Single / UP defaults remain -90 dB and DOWN remains 0 dB. Finite thresholds and saved session values are preserved.
- Display 中文悬停明确提示右键恢复全视图。中英文 41 页手册同步更新阈值、Display 平移、全视图恢复及 ECO/FREEZE 重开窗口说明。
- The Chinese Display hint explicitly identifies right-click full-view reset. Matching 41-page Chinese and English manuals cover thresholds, panning, reset and ECO/FREEZE editor reopening.

##### 1.4.10 · 2026-10-27 · Stable

- Shift + 上下滚轮可在 -inf（静音底线）至 +24 dB 之间平移 Display，缩放比例保持不变；同步保存视图及中文悬停说明。
- Shift + vertical wheel pans Display between -inf (the silence floor) and +24 dB without changing its zoom span, with saved views and Chinese hints updated.

##### 1.4.9 · 2026-10-27 · Stable

- 修复 Range OFF 时超过 0 dB 的检测、动态处理与 Display，使高电平仍按所选算法处理。
- Corrects detection, dynamics and Display above 0 dB with Range OFF, retaining the selected compression behavior at high levels.

##### 1.4.8 · 2026-10-18 · Stable

- ECO 关闭界面再打开时，无论 FREEZE 是否点亮，Display 都清除旧图并从新采集数据开始显示；保留缩放与 FREEZE 选择。
- Reopening the editor in ECO clears old Display curves and starts with newly captured data whether FREEZE is on or off, while retaining zoom and the FREEZE choice.
- 界面持续打开时，FREEZE 仍保留停播曲线；FULL、声音处理与 MATCH 完整播放要求保持。中文 FREEZE 悬停同步更新。
- With the editor continuously open, FREEZE still retains stopped curves. FULL, audio processing and MATCH's complete-playback requirement are preserved. Chinese FREEZE help is updated.

上次完整同步/公开版本为 1.4.6，本次区间为 1.4.7、1.4.8；遗漏版本：无。 / Previous complete sync/public version: 1.4.6. Versions covered: 1.4.7 and 1.4.8; none omitted.

##### 1.4.7 · 2026-10-18 · 已交付 / Delivered

- 修复 QQ Host 等宿主保留并隐藏插件原生窗口时，ECO 未正确停止分析的问题；重开后拒绝旧表计及过期重算数据。五个频段统一处理，声音不变。
- Fixes ECO analysis remaining active when hosts such as QQ Host retain a hidden native editor. Reopening rejects stale meter and replay data across all five bands without changing audio.

##### 1.4.6 · 2026-10-16 · Stable

- 精简 Display 中文悬停说明，直接说明框选、缩放与平移操作。中英文手册各 41 页，使用本版截图，将 FREEZE、TRANSPARENT、Lookahead / Window 和侧链 EQ 开关纳入原有章节。
- Concise Chinese Display help explains selection, zoom and pan. Both 41-page manuals use current screenshots and integrate FREEZE, TRANSPARENT, Lookahead / Window and the sidechain EQ switch into the existing chapters.

##### 1.4.5 · 2026-10-16 · 已交付 / Delivered

- 每段侧链 EQ 新增独立 ON/OFF，关闭滤波时保留侧链来源、Gain、Listen 与全部频点；旧工程默认 ON。补充中文图表悬停说明：左键添加、右键移除、滚轮调整 Q / Slope，以及两侧高通/低通和中间 Bell。
- Each band gains an independent sidechain EQ ON/OFF switch. Bypassing EQ preserves source, Gain, Listen and every node; older sessions default to ON. Chinese graph help covers adding/removing nodes, wheel Q / Slope, edge high-pass/low-pass filters and centre Bell filters.

##### 1.4.4 · 2026-10-16 · 已交付 / Delivered

- 改进 Display 边缘附近的框选操作；超出曲线的选择按边缘裁切，保留阈值拖动与 FREEZE 的操作优先级。
- Improves Display selection near graph edges, clamps selections to the graph, and preserves threshold-drag and FREEZE control priority.

##### 1.4.3 · 2026-10-16 · 已交付 / Delivered

- Shift + 上下滚轮改为上下移动 Display，保持缩放比例；普通滚轮和 Ctrl + 滚轮缩放继续保留。
- Shift + vertical wheel pans Display levels without changing scale. Ordinary wheel and Ctrl + wheel retain their zoom functions.

##### 1.4.2 · 2026-10-16 · 已交付 / Delivered

- Display 顶部支持以 0 dB 为上边界进行电平缩放，并支持 Ctrl + 滚轮横向时间缩放；停播时按鼠标位置观察细节。
- The Display header supports level zoom anchored to the 0 dB upper boundary and Ctrl + wheel time zoom, with pointer-centred detail inspection while stopped.

##### 1.4.1 · 2026-10-16 · 已交付 / Delivered

- 修正 Display 历史位置导致的显示滞后，播放时右侧跟随最新音频。新增 FREEZE：停播保留曲线，首次默认打开并记住最近手动选择；工程保留自己的状态。
- Corrects Display lag caused by history offsets, keeping the right edge on current audio during playback. FREEZE retains stopped curves, starts on and remembers the last manual choice; projects retain their own state.
- Lookahead 更新为 0 / 25.3 / 50.6 / 76 / 100 ms，兼容旧档位。真正改变 Lookahead 时重置各段 Window；重复选择同一档及恢复工程/A-B 不重置。SAFE 更名为 TRANSPARENT，并修正零 Window 边界。
- Lookahead becomes 0 / 25.3 / 50.6 / 76 / 100 ms with migration from older choices. Actual Lookahead changes reset per-band Window; selecting the same value or restoring a project/A-B does not. SAFE is renamed TRANSPARENT, with corrected zero-Window handling.

##### 1.4.0 · 2026-10-14 · Stable

- 每段增加同时生效的 L/R Link 和 M/S Link，默认各 100%，支持工程、A/B、自动化与撤销。底部布局收紧，算法按钮缩短为 Classic / Super，OS 移至 FULL/ECO 左侧。
- Adds simultaneous per-band L/R Link and M/S Link, both defaulting to 100%, with project, A/B, automation and undo support. The compact footer uses shorter Classic / Super buttons; OS moves left of FULL/ECO.
- 新增 Display 框选和视图记忆，放大阈值标签。Super Single / Dual UP 默认 -90 dB，有限阈值最低 -90 dB；旧 -inf 或更低值恢复为 -90 dB，Range OFF 保留。
- Adds Display box selection and view memory, with larger threshold labels. Super Single / Dual UP default to -90 dB, with a -90 dB minimum for finite thresholds; older -inf/lower values migrate to -90 dB. Range OFF remains.

最近公开版本为 1.3.3；本次覆盖实际版本 1.4.0、1.4.1、1.4.2、1.4.3、1.4.4、1.4.5、1.4.6，遗漏版本为无。 / The previous public version was 1.3.3. This release covers every actual intermediate version, 1.4.0 through 1.4.6, with none omitted.

<a name="smbc-1-3"></a>

#### 1.3.x · 逐段 Window、阈值与侧链显示 / Per-band Window, thresholds and sidechain display

##### 1.3.3 · 2026-10-12 · Stable

- **外部侧链 Display 修复：**External key 显示选定侧链经本段 EQ 与 Gain 后的信号电平，与 Window / SAFE 的检测结果分开；历史预览正确使用各段的独立来源和滤波设置，调整 Window 或 EQ 时持续更新。 / **External-sidechain Display:** External key shows the selected sidechain level after per-band EQ and Gain, separately from the Window / SAFE detector result. History previews respect each band's source and filters and update while Window or EQ is adjusted.
- **主音频与侧链同时可见：**普通频谱在外部模式下显示 IN / OUT / EXT，SC EQ 页显示 MAIN / EXT / EQ OUT。 / **Simultaneous spectra:** external mode shows IN / OUT / EXT in the main view and MAIN / EXT / EQ OUT in SC EQ.
- **上方范围改为单击切换：**右上角 ±dB 按钮循环 ±6 / 12 / 24 / 48 dB，无需下拉菜单。下方逐段 Display 的 -30 / -60 / -90 dB 操作保留。 / **One-click upper gain range:** the +/- dB button cycles +/-6 / 12 / 24 / 48 dB without a menu. The lower per-band -30 / -60 / -90 dB Display control is retained.
- **中文悬停说明补齐：**按钮、旋钮、数值框与相关标题均提供中文帮助，包括 Makeup、Mix、Band Output、Master Out 和 Lookahead。Windows 与 Mac 使用支持中文的字体与统一换行。 / **Complete Chinese hover help:** buttons, knobs, value fields and relevant titles include help for Makeup, Mix, Band Output, Master Out and Lookahead. Windows and Mac use Chinese-capable fonts with consistent wrapping. Hover help is in Chinese; the full English manual is included.
- **双语说明书：**中文、英文各 40 页，使用 1.3.3 界面截图；频谱、侧链与悬停操作整合进对应章节。保留已整理的 MATCH、范围/阈值、Lookahead/Window 和独立 SAFE 章节顺序。 / **Bilingual manuals:** 40 pages each with 1.3.3 screenshots. Spectrum, sidechain and hover-help instructions are integrated into their chapters, preserving the MATCH, Display/threshold, Lookahead/Window and separate SAFE sequence.

从最近公开版 1.3.2 到本版，实际新增版本仅 1.3.3；历史版本记录保留在 README。 / Version 1.3.3 is the only new version since public 1.3.2; previous version records remain in the README.

##### 1.3.2 · 2026-10-11 · Stable

- **单击切换显示范围：**每个 Band 的 Display 右上角按钮依次循环 −30 → −60 → −90 → −30 dB，无下拉菜单。曲线、阈值线与右侧推子共用刻度；三档网格分别为 5 / 10 / 15 dB。 / **Single-click display range:** each band's upper-right Display button cycles −30 → −60 → −90 → −30 dB, without a menu. Curves, threshold lines and faders share the scale, with 5 / 10 / 15 dB grid divisions.
- **保留声音参数：**切换范围不改变阈值、Ratio、音量、Window、MATCH 或延迟。低于可见下限的阈值停靠底部并保留真实读数；向上拖动才进入当前范围。双击仍可输入完整参数范围，Alt 重置保持原有规则。 / **Preserved sound settings:** changing the view leaves thresholds, Ratio, gain, Window, MATCH and latency unchanged. Thresholds below the visible floor dock at the bottom while retaining their actual values. Drag upward to enter the visible range. Double-click still accepts the full parameter range and Alt-reset retains its original behavior.
- **逐段记忆：**显示范围随工程保存，重新打开窗口恢复；不参与声音 A/B，不新增音频自动化参数。旧工程及新实例默认 −90 dB。 / **Per-band recall:** ranges are saved with sessions and restored when the editor reopens. They stay outside sound A/B and add no audio automation parameter. Older states and new instances default to −90 dB.
- **重新组织的双语手册：**中文与英文各 40 页。上压、下压与补偿按实际操作顺序说明；MATCH 紧接增益补偿，Display 范围与阈值相邻，Window 与 Lookahead 合并讲解，SAFE 单独成章。 / **Reorganized bilingual manuals:** 40 pages each. Upward/downward compression and compensation follow the working sequence; MATCH follows gain, Display range sits with thresholds, Window is explained with Lookahead, and SAFE has its own chapter.

本次公开包从 1.3.0 直接升级至 1.3.2，同时包含以下 1.3.1 改动。 / This public package upgrades directly from 1.3.0 to 1.3.2 and includes the following 1.3.1 changes.

##### 1.3.1 · 2026-10-11 · Stable

- **WINDOW 恢复为毫秒控制：**Normal 与 SAFE 均直接显示每段 WINDOW，取消界面的 DISTORT 百分比；切换 SAFE 保留窗口长度。范围为 0 至当前 Lookahead。 / **WINDOW in milliseconds:** Normal and SAFE both display per-band WINDOW directly, replacing the DISTORT percentage. Switching SAFE preserves its length, from 0 to the current Lookahead.
- **Lookahead 与窗口分工：**Lookahead 为全局预读预留时间，WINDOW 决定每段实际参考的前后时长；窗口逐采样移动，增益逐采样更新。只改 WINDOW 不改变总延迟。手动改 Lookahead 会恢复五段完整窗口；工程、A/B 与撤销恢复保存值。0 ms Lookahead 禁用 WINDOW 与 SAFE 控件，并保留 SAFE 选择。 / **Lookahead and window roles:** global Lookahead reserves read-ahead time; WINDOW sets each band's actual span on either side. Detection and gain update every sample. WINDOW alone does not change total latency. Manual Lookahead edits reset all five windows to full; sessions, A/B and undo restore saved values. At 0 ms Lookahead, WINDOW and SAFE controls are disabled while the SAFE choice is retained.
- **累计 MATCH：**每段从本轮播放开始累计，点击将补偿值写入 MAKEUP。重复点击不清空历史、不叠加上次补偿。普通参数修改、循环与跳转保留统计；停播保留有效结果，重新播放开始新一轮。ECO 分析缺失、Band 关闭、旁路或分频范围变化后，需恢复分析并重新播放。 / **Cumulative MATCH:** each band accumulates from the current playback start and writes compensation into MAKEUP. Repeated clicks neither clear history nor stack adjustments. Parameter edits, loops and seeks retain statistics; stopping keeps a valid result and restarting begins a new pass. After missing ECO analysis, band-off/bypass gaps or crossover changes, restore analysis and start a fresh pass.
- **兼容与手册：**保持已有工程、自动化与逐段窗口长度；保留全局 1x/4x/8x/16x OS、Display 时序、侧链、独立 Dual 算法及 ECO/FULL 静音优化。相关操作已整合进本次中英文 40 页手册。 / **Compatibility and manuals:** preserves existing sessions, automation and per-band window lengths, global 1x/4x/8x/16x OS, Display timing, sidechain, independent Dual algorithms and ECO/FULL silence handling. These operations are integrated into the current 40-page Chinese and English manuals.

##### 1.3.0 · 2026-10-09 · Stable

- **逐段 SAFE 与检测窗口：**每段 SAFE 位于 Lookahead 上方，Window / Distort 位于下方。SAFE 使用过去与未来窗口峰值中的较大值；关闭时使用较小值。窗口可逐段调整，Distort 是窗口比例控制，不是实测失真率。 / **Per-band SAFE and detection window:** SAFE sits above Lookahead, with Window / Distort below. SAFE uses the larger past/future window peak; off uses the smaller. Each band has its own window. Distort controls window length, not measured distortion.
- **Lookahead 与迁移：**改为 0 / 26 / 40 / 80 / 100 ms，移除独立 10 ms 档。旧 10 ms 恢复为 26 ms；保留旧自动化入口，新自动化使用不带 Legacy 的 Lookahead。手动改 Lookahead 会重置各段完整窗口，工程、A/B 与撤销恢复保存值。 / **Lookahead and migration:** choices are 0 / 26 / 40 / 80 / 100 ms. Old 10 ms restores as 26 ms. Legacy automation remains; use plain Lookahead for new automation. Manual Lookahead edits reset all windows to full; sessions, A/B and undo restore saved values.
- **统一过采样：**顶部 SC EQ 左侧增加 OS，全局 1x / 4x / 8x / 16x 可用于所有 Lookahead。支持工程、A/B 和新实例偏好；没有 OS 的旧工程保持 1x。 / **Unified oversampling:** global OS to the left of SC EQ provides 1x / 4x / 8x / 16x at every Lookahead, with session, A/B and startup preference support. Old sessions without OS keep 1x.
- **Display 时序：**Lookahead、SAFE、Window、OS 和 A/B 改动会重算历史，保留采集时的音频对齐信息；过期后台结果不会覆盖新设置。 / **Display timing:** these edits recalculate history while preserving captured audio alignment; outdated background results cannot overwrite newer settings.
- **兼容与说明书：**沿用插件身份、原参数顺序、逐段侧链、独立 Dual UP/DOWN 算法与 ECO/FULL 静音优化。中英文完整手册各 39 页。 / **Compatibility and documentation:** retains plug-in identity, original parameter ordering, per-band sidechain, independent Dual UP/DOWN algorithms and ECO/FULL silence handling. Matching Chinese and English manuals have 39 pages each.

<a name="smbc-1-2"></a>

#### 1.2.x · 侧链检测与运行模式 / Sidechain detection and performance modes

##### 1.2.7 · 2026-10-02 · Stable

FULL 增加带增益与尾音保护的极低残留休眠；修正 macOS AU Ratio 参数别名标记，中英文手册更新至各 35 页。 / FULL adds gain- and tail-guarded very-low-residual sleep. macOS AU Ratio alias metadata was corrected, and both language manuals were updated to 35 pages.

---

##### 1.2.6 · 2026-10-01 · 当时的候选版 / Historical candidate

ECO 明确停播时立即静音暂停；FULL 保留实时输入与尾音安全休眠，同时减少检测器冗余计算。 / ECO immediately mutes and suspends on a known Stop; FULL retains live input and tail-safe sleep, while redundant detector calculations were reduced.

##### 1.2.5 · 2026-10-01 · 当时的候选版 / Historical candidate

新实例记住上次手动 ECO/FULL 选择；Linear Phase 在完整输入历史归零后跳过无效 FFT，重复相同参数通知不再干扰休眠。 / New instances remember the last manual ECO/FULL choice. Linear Phase skips FFT work after its full input history reaches zero, and redundant unchanged parameter notifications no longer interrupt idle waiting.

##### 1.2.4 · 2026-09-30 · 当时的候选版 / Historical candidate

加入逐实例 ECO/FULL、Dual UP/DOWN 各自独立的 Classic/Super、分析优化和全零输入的尾音安全休眠。 / Added per-instance ECO/FULL, independent Classic/Super for Dual UP/DOWN, leaner analysis and tail-safe sleep for exact-zero input.

##### 1.2.3 · 2026-09-29 · 当时的候选版 / Historical candidate

修正拖动旋钮、Master Output 或 Band Output 时切换 Shift 会让数值回跳的问题。 / Fixed value jumps when toggling Shift during knob, Master Output or Band Output dragging.

##### 1.2.2 · 2026-09-29 · 当时的候选版 / Historical candidate

Makeup 与各段 Wet Gain 收窄至 ±30 dB，MATCH 同步使用这一范围。 / Makeup and each band's Wet Gain were limited to ±30 dB, with the same bound for MATCH.

##### 1.2.1 · Stable

新菜单提供 This Band、Internal Full、External；旧 Band 1–5 路由继续按 Legacy 恢复，并更新双语手册。此前用户确认的 Stable 为 1.2.1。 / New menus offer This Band, Internal Full and External, while saved Band 1–5 routes restore as Legacy. Updated bilingual manuals. The previously user-confirmed Stable was 1.2.1.

##### 1.2.0 · 本机开发版 / Local build

逐段新增侧链来源、检测 EQ、增益与 Listen，Single Ratio 扩展至 1:200–200:1；这是本机 Windows 升级，未单独公开 macOS 包。 / Added per-band sidechain sources, detector EQ, gain and Listen, and expanded Single Ratio to 1:200–200:1. This was a local Windows upgrade without a separate public macOS package.

<a name="smbc-1-1"></a>

#### 1.1.x · 逐段 Classic / Super 曲线 / Per-band Classic and Super curves

##### 1.1.0 · 2026-09-27 · 公开版 / Public release

- **逐段算法 / Per-band algorithms:** 下方 Ratio 左上角的 ALGO 只控制当前 Band。Classic 按固定 dB Ratio 工作，最低阈值 -90 dB；Super 保留原曲线及 -inf。各段记住最后手动选择，工程与 A/B 恢复各自模式。The ALGO button affects only the selected band. Classic uses a fixed dB ratio and a -90 dB floor; Super retains the original curve and -inf. Manual choices are remembered separately, while sessions and A/B retain their saved modes.
- **Ratio:** Single 1:32–32:1，Dual UP 1:32–1:1、DOWN 1:1–32:1，默认全部 1:1。Single spans 1:32–32:1, Dual UP 1:32–unity and DOWN unity–32:1; all default to unity.
- **A/B:** 可以直接比较不同算法及整套动态设置。相同分频、侧链检测和时序配置下，完整动态结果约 20 ms 交叉淡变；直接切算法约 10 ms。Compare algorithms and complete setups. Compatible configurations crossfade complete dynamics results over approximately 20 ms; direct algorithm changes use approximately 10 ms.
- **Lookahead:** 默认 26 ms，过去与未来窗口共同对齐当前声音，减少大声到来前的提前衰减；可选 10/26/40/80/100 ms。First-use default 26 ms. Past/future windows align detection to the current audio, reducing early attenuation before loud events. Choices: 10/26/40/80/100 ms.
- **MATCH / MAKEUP:** Makeup 扩展为 ±120 dB，移除固定绝对低电平检测门限，支持深度压缩后的有效音频匹配。Makeup extends to ±120 dB and MATCH removes the fixed absolute low-level gate. Valid very quiet signals remain usable; silence cannot provide a match.
- **Display:** 只重建可见 Band 曲线；隐藏 Band 保留历史。收起动态显示不停止音频；频谱复用窗口并在无新音频时跳过 FFT。Only visible-band curves are rebuilt while hidden bands retain history. Collapsing the display does not stop audio; spectrum work reuses its window and skips FFT without new audio.
- **手册 / Manuals:** 上压门槛、Range、Dual 开关与相对 LINK、算法曲线、输出低于阈值的解释、总延迟和旧工程迁移均有说明。Covers the upward gate, Range, Dual switches, relative LINK, algorithm curves, output below threshold, total latency and session migration.

<a name="smbc-1-0"></a>

#### 1.0.x · 固定 dB 比例 / Fixed dB ratios

##### 1.0.0 · 历史开发版 / Development

引入有限阈值的固定 dB Ratio 算法，并曾将 Ratio 扩展到 1:1000–1000:1。本次 1.1.0 根据使用目标恢复 1:32–32:1，并让每段可选择 Classic 或 Super。1.0.0 没有作为独立公开 Release 发布。

Introduced fixed-dB processing for finite thresholds and temporarily extended Ratio to 1:1000–1000:1. Version 1.1.0 returns to 1:32–32:1 and adds per-band Classic / Super selection. Version 1.0.0 was not published as a separate public release.

<a name="smbc-0-3"></a>

#### 0.3.x · 分频与双压 / Crossovers and dual compression

##### 0.3.2 · 2026-09-10 · Stable

记住最后手动选择的Normal/Linear Phase与Slope，新实例沿用，工程优先恢复自己的参数。沿用移除LOW RING后的原动态逻辑。中英文说明书均更新为22页，完整说明上压、Range、双压、LINK及等音量比较。

Remembers manual Normal/Linear Phase and Slope choices for new instances while saved projects retain their own parameters. Keeps the original dynamics after LOW RING removal. Both manuals are now 22 pages, covering upward processing, Range, Dual, LINK and level-matched comparison.

##### 0.3.1 · 2026-09-10 · 试验撤回 / Withdrawn

曾测试LOW RING以减少振铃，但其对频段重叠和音量的影响不符合原动态目标，已取消，不作为本次功能提供。

Tested LOW RING to reduce ringing. Its effects on band overlap and level did not meet the original dynamic goals. The experiment was withdrawn and is not included here.

##### 0.3.0 · 2026-09-10 · 当时的候选版 / Historical candidate

每段加入双向Single Ratio、Range、Dual两阈值和两个Ratio、分支开关与LINK；显示同时呈现Boost/Cut。保留每段Match、Mix、输出和开关交叉淡变。

Adds bidirectional Single Ratio, Range, Dual thresholds and Ratios, branch switches and LINK per band. Displays show Boost and Cut. Retains per-band Match, Mix, output controls and switching fades.

<a name="smbc-0-2"></a>

#### 0.2.x · 频段编辑、频谱与界面 / Band editing, spectrum and interface

##### 0.2.9 · 2026-09-10 · 当时的候选版 / Historical candidate

修复宽屏界面高频段OUT/NET与Hz标签位置错误；压缩和分频行为不变。

Fixes misplaced high-frequency OUT/NET and Hz labels in wide layouts, without changing compression or crossovers.

##### 0.2.8 · 2026-09-08 · Stable

界面改为更宽的 3:2 布局；顶部 A/B、Bypass、Sidechain 统一控制整个插件。旧工程保留原有侧链设置，必要时显示 SC: MIXED。本次发布增加 macOS 两类 VST3 和 Universal 2 AU，并在手册末尾补充新操作。

A wider 3:2 interface and whole-plug-in A/B, Bypass and Sidechain. Older sessions retain their sidechain settings and show SC: MIXED when needed. This release adds Apple Silicon/Intel VST3 and Universal 2 AU, with new controls explained at the end of the manuals.

##### 0.2.7 · 2026-09-07 · Stable

同步新版 Light 和 Dark 外观，保留 Classic；记住最后选择的主题。

Updates the Light and Dark appearances, keeps Classic, and remembers the last theme.

##### 0.2.6 · 2026-09-07 · Stable

加入 Light 浅色风格及与 Classic 的切换，保持多段操作方式。

Introduces the Light theme and switching with Classic while retaining the multiband workflow.

##### 0.2.5 · 2026-09-07 · Stable

分频斜率首次默认改为 24 dB/oct；记住最后手动选择，新实例沿用，工程优先恢复自己的设置。

Makes 24 dB/oct the first-use slope and remembers manual choices for new instances; saved sessions restore their own settings.

##### 0.2.4 · 2026-09-07 · 当时的候选版 / Historical candidate

两种相位均可选择 6/12/24/48 dB/oct。精简重复选段及 Input Gain 控件，保留 Band Output；移除 ST/MS/LR 选择，统一立体声联动。动态显示加入 Solo，并避免两块视图同时隐藏。

Adds 6/12/24/48 dB/oct slopes to both phase modes, simplifies duplicate selection/Input Gain controls, and retains Band Output. Processing becomes stereo-linked without an ST/MS/LR selector. Adds display Solo and prevents both panels from being hidden.

##### 0.2.3 · 2026-09-07 · 当时的候选版 / Historical candidate

视图按钮改为图形图标；各段 ON/S/VIEW 移进频谱。彩色 NET 曲线加入 MAKEUP、Mix 和 Band Output 的影响，补偿超过减弱时曲线向上。

Uses graphic view buttons and moves band ON/S/VIEW controls into the spectrum. Coloured NET curves include MAKEUP, Mix and Band Output, rising above zero when compensation exceeds reduction.

##### 0.2.2 · 2026-09-06 · 当时的候选版 / Historical candidate

修复关闭某段后该频段丢声的问题。新增处理前后频谱对比、图中分界编辑与纵向 Band Output 拖动；上下显示可等分或单独展开，减少重复电平表。

Fixes missing audio when a band is switched off. Adds input/output spectrum comparison, graph-based crossover editing and vertical Band Output dragging. Supports equal split or expanded views and removes duplicate meters.

##### 0.2.1 · 2026-09-06 · 当时的候选版 / Historical candidate

修复全频已占满时 Add Band 无反应的问题，新增 Remove Band，并调整频谱与工具栏布局。

Fixes Add Band when the full spectrum is occupied, adds Remove Band, and rearranges the spectrum and toolbar.

##### 0.2.0 · 2026-09-06 · 当时的候选版 / Historical candidate

恢复 QQ Super Compression 的完整动态历史显示和 Ratio/Mix/MAKEUP/MATCH 操作；频段可创建、关闭与重开，加入总输出、尺寸记忆及撤销重做。Lookahead 提供 10/26/40/80/100 ms。

Restores the original dynamic history and Ratio/Mix/MAKEUP/MATCH workflow. Adds editable band creation/on-off control, master output, remembered size and undo/redo. Lookahead offers 10/26/40/80/100 ms.

<a name="smbc-0-1"></a>

#### 0.1.x · 首个多段原型 / First multiband prototypes

##### 0.1.1 · 中途停止 / Interrupted

中间界面方案，未作为可下载版本交付；后续回到保留原版完整动态显示的方向。

An intermediate interface revision that was not delivered as a downloadable version; later work returned to preserving the original full dynamic display.

##### 0.1.0 · 2026-09-06 · 当时的候选版 / Historical candidate

首个多段版本：最多五段，可调分界，普通/线性相位，每段 Ratio、Threshold、Wet Gain、Mix、响度匹配和输出增益，以及总输出和 Solo。

The first multiband version: up to five bands, adjustable crossovers, Normal/Linear Phase modes, per-band Ratio, Threshold, Wet Gain, Mix, loudness matching and output gain, plus master output and Solo.

## 5. 历史版本下载 / Previous release downloads

[按产品和版本查找以往的插件、安装包和手册 / Browse earlier plug-ins, installers and manuals by product and version](https://github.com/Qing-Audio/QQ-Super-Compression-Series-Release/blob/main/HISTORY.md)
