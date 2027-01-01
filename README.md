<a id="视频演示"></a>

<table>
<tr>
<td width="50%" align="center">
  <a href="https://youtu.be/tJDsPxPQFvc"><img src="screenshots/video-demo-operation.jpg" alt="点击观看红果桌面版操作展示视频（YouTube）" width="100%"></a>
  <br>
  <a href="https://youtu.be/tJDsPxPQFvc"><b>▶ 红果桌面版操作展示（YouTube）</b></a>
</td>
<td width="50%" align="center">
  <a href="https://youtu.be/_b2HWrcXNf8"><img src="screenshots/video-demo-themes.jpg" alt="点击观看 21 套主题切换展示视频（YouTube）" width="100%"></a>
  <br>
  <a href="https://youtu.be/_b2HWrcXNf8"><b>▶ 21 套主题切换展示（YouTube）</b></a>
</td>
</tr>
</table>

<div align="center">

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="screenshots/readme-title-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="screenshots/readme-title-light.svg">
  <img src="screenshots/readme-title-light.svg" alt="红果桌面版 V5.2.1" width="100%">
</picture>

<p><strong>Windows 便携影音桌面端 × 原生 Android 局域网遥控副屏，解压即用，大屏看剧、掌上随控。</strong></p>

<p>
  <a href="https://github.com/cc652464876/hongguo-desktop/releases/latest"><strong>下载最新版 V5.2.1</strong></a>
  &nbsp;·&nbsp;
  <a href="#快速开始">快速开始</a>
  &nbsp;·&nbsp;
  <a href="#界面一览">界面一览</a>
  &nbsp;·&nbsp;
  <a href="docs/v5.2.1-evolution.md">V5.2.1 架构演进长文</a>
  &nbsp;·&nbsp;
  <a href="#视频演示">视频演示</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/cc652464876/hongguo-desktop-feedback/issues">问题反馈</a>
</p>

<p>
  <a href="https://github.com/cc652464876/hongguo-desktop/releases/latest"><img src="https://img.shields.io/github/v/release/cc652464876/hongguo-desktop?style=flat-square&label=Release&color=e86a2c" alt="Latest Release"></a>
  <img src="https://img.shields.io/badge/Platform-Windows%2010%2F11%20x64-1f2937?style=flat-square" alt="Windows 10/11 x64">
  <img src="https://img.shields.io/badge/Android%20Remote-v1.0.40%20(Android%208%2B)-2f855a?style=flat-square" alt="Android Remote v1.0.40">
  <img src="https://img.shields.io/badge/Portable-Zero%20Dependencies-4b5563?style=flat-square" alt="Portable Zero Dependencies">
</p>

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="screenshots/readme-highlights-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="screenshots/readme-highlights-light.svg">
  <img src="screenshots/readme-highlights-light.svg" alt="核心卖点：红果APP、PC端、遥控器三端同步；手机局域网远程遥控；实时弹幕互动；评论点赞收藏；掌上选片不打扰大屏；RTX超分与光流插帧；Anime4K增强；1080p全解码；独立双窗置顶摸鱼；离线下载与本地片库；搜索排行追更；21套主题9种动效；解压即用零依赖；毫秒切剧与免重启热清缓存" width="100%">
</picture>

</div>

<a id="界面一览"></a>

<table>
<tr>
<td colspan="2" align="center">
  <img src="screenshots/showcase-pc-main.jpg" alt="红果桌面版 PC 端主界面：剧场、筛选、排行、新剧、追剧、下载与本地片库" width="100%">
  <br>
  <sub><b>PC 桌面端主界面</b> · 聚合剧场、筛选、排行、新剧、追剧、下载与本地片库，支持漫剧 / 真人剧 / AI 剧分类检索与一键播放</sub>
</td>
</tr>
<tr>
<td width="50%" align="center">
  <img src="screenshots/showcase-remote-home.jpg" alt="红果手机遥控器主页控制：独立筛选、搜索与浏览" width="100%">
  <br>
  <sub><b>手机遥控 · 主页控制</b> · 顶部实时同步电脑播放状态，手机端独立搜剧、筛选与浏览封面，掌上选片零打扰</sub>
</td>
<td width="50%" align="center">
  <img src="screenshots/showcase-remote-player.jpg" alt="红果手机遥控器播放控制：海报、实时弹幕、选集与全能播控" width="100%">
  <br>
  <sub><b>手机遥控 · 播放控制</b> · 同屏呈现海报、实时弹幕流与百集选集，进度 / 音量 / 倍速与收藏 / 点赞 / 评论一站直控</sub>
</td>
</tr>
</table>

---

## 快速开始

全量运行组件（Electron、CPython、FFmpeg、NVEncC 与专用解码器）已随包内置，**无需配置任何系统环境**。

### 1. 桌面端：3 步解压即用

1. 前往 [**Releases 最新版本**](https://github.com/cc652464876/hongguo-desktop/releases/latest) 下载 `HongguoDesktop_V5.2.1_Windows_x64.zip`（可选同时下载同名 `.sha256`）。
2. 将压缩包**完整解压**至任意可写目录（如 `D:\Apps\HongguoDesktop`），切勿在压缩包内直接运行或单独移动 EXE。
3. 双击 `红果桌面版.exe` 启动；如需校验随目录组件完整性，可运行以下 PowerShell 命令或双击 `环境检查.cmd`：

```powershell
# 1. 可选：校验下载包 SHA256
Get-FileHash .\HongguoDesktop_V5.2.1_Windows_x64.zip -Algorithm SHA256

# 2. 解压并启动桌面端
Expand-Archive .\HongguoDesktop_V5.2.1_Windows_x64.zip -DestinationPath D:\Apps\HongguoDesktop
Start-Process D:\Apps\HongguoDesktop\红果桌面版.exe
```

### 2. 手机遥控端：3 步局域网直连

1. 在 [**Releases**](https://github.com/cc652464876/hongguo-desktop/releases/latest) 下载并安装配套原生安卓应用 `HongguoRemote_V1.0.40_Android.apk`（支持 Android 8.0 及以上）。
2. 在电脑端打开 **设置 → 手机遥控** 并开启服务（默认关闭，仅在局域网按需启用）。
3. 确保手机与电脑处于同一局域网，打开手机端**扫码配对**或输入 **6 位一次性配对码**，即可一步直连。

> [!TIP]
> **升级提示**：V3.2.8 及以上版本支持在程序内「设置 → 关于与反馈 → 检查更新」**一键增量下载更新**；使用完整包覆盖升级前，请先关闭旧版并备份程序目录下的 `用户数据` 文件夹。

---

## 核心特性

### 1. 双端协同：手机掌上选片，电脑大屏零打扰

专为客厅大屏与沙发追剧打造的原生 Android 伴随副屏（Kotlin + Material Design 3）。手机独立浏览剧场、检索演员、翻看数百集选集、发弹幕与刷评论——**整个选片过程与电脑主界面完全解耦，不会打断正在播放的任何一帧画面**。

- **完整播控闭环**：播放/暂停、上下集、快退/快进（3s–30s 自定义步长）、倍速、1080p 画质切换、清屏、锁定比例与窗口控制；原生支持**手机侧边物理音量键**直接调节电脑音量。
- **双模无感直连**：支持扫码配对与局域网 UDP 自动发现 + 数字配对，网关自动过滤 `WSL` / `VMware` / `Clash` 等虚拟网卡，兼容「电脑网线 + 手机 Wi-Fi」。
- **轻量省流与安全隔离**：不传输音视频流、不暴露任何账号凭据；封面经服务端缩略图压缩后体积缩小 **6.0 倍**（`106.5 KB → 17.7 KB`），滑动选片轻快省流。

<table>
<tr>
<td width="25%" align="center"><img src="screenshots/remote-player-control.jpg" alt="手机端播放控制主面板" width="100%"><br><sub><b>掌上播控面板</b><br>进度 · 音量 · 解码摘要</sub></td>
<td width="25%" align="center"><img src="screenshots/remote-theater.jpg" alt="手机端剧场独立选片" width="100%"><br><sub><b>独立逛剧场</b><br>搜剧选片不打断大屏</sub></td>
<td width="25%" align="center"><img src="screenshots/remote-episodes.jpg" alt="手机端剧集详情与 180 集选集" width="100%"><br><sub><b>百集抽屉选集</b><br>详情 · 剧评 · 一键投播</sub></td>
<td width="25%" align="center"><img src="screenshots/remote-danmaku.jpg" alt="手机端实时弹幕互动" width="100%"><br><sub><b>实时弹幕互动</b><br>点赞 · 回复 · 加一 · 发弹幕</sub></td>
</tr>
</table>

<details>
<summary>展开查看手机遥控器更多界面（更多控制抽屉、评论表情键盘、扫码/数字配对、遥控设置）</summary>

<br>

<table>
<tr>
<td width="25%" align="center"><img src="screenshots/remote-more-controls.jpg" alt="手机端更多功能抽屉" width="100%"><br><sub><b>更多控制抽屉</b><br>画质 · 清屏 · 窗口 · 受控关机</sub></td>
<td width="25%" align="center"><img src="screenshots/remote-comments.jpg" alt="手机端评论与原生表情键盘" width="100%"><br><sub><b>评论与表情</b><br>手机输入法畅快互动</sub></td>
<td width="25%" align="center"><img src="screenshots/remote-pairing.jpg" alt="手机端扫码与局域网数字配对" width="100%"><br><sub><b>双模局域网配对</b><br>扫码直连 · 数字配对</sub></td>
<td width="25%" align="center"><img src="screenshots/remote-settings.jpg" alt="手机端主题同步与遥控交互设置" width="100%"><br><sub><b>偏好与同步设置</b><br>侧键调音量 · 主题同步 · WOL</sub></td>
</tr>
</table>

</details>

---

### 2. 桌面端沉浸观影：找剧、独立播放、云端同步一站完成

- **双端账号同步**：登录同一红果账号即可同步观看历史、播放进度、收藏与点赞；手机看过，电脑无缝续看。
- **全维找剧与追更**：支持剧名/演员搜索、题材筛选、排行榜、上新日历与新剧预约，涵盖真人剧、漫剧、AI 剧等分类。
- **独立双窗播放**：浏览与播放彻底分窗；支持同屏选集、断点续播、倍速、画质切换、置顶、窗口吸附、摸鱼隐藏与自定义快捷键。
- **离线下载与本地片库**：支持剧集批量下载离线观看、视频静帧 PNG 导出、导入本地片库文件夹与最近播放进度记忆。

<div align="center">
  <img src="screenshots/player-interface.gif" alt="桌面端独立播放器界面轮播展示" width="100%">
  <br>
  <sub><b>桌面端独立播放器界面轮播</b> · 选集面板、评论区、实时弹幕与播放设置一站触达</sub>
</div>

<br>

<table>
<tr>
<td width="50%" align="center"><img src="screenshots/player-episodes.jpg" alt="独立播放器：播放画面与选集面板" width="100%"><br><sub><b>独立播放 · 同屏选集</b></sub></td>
<td width="50%" align="center"><img src="screenshots/player-comments.jpg" alt="播放中查看评论与回复" width="100%"><br><sub><b>评论互动 · 边看边聊</b></sub></td>
</tr>
<tr>
<td width="50%" align="center"><img src="screenshots/search-dark.jpg" alt="剧名与演员搜索、题材筛选" width="100%"><br><sub><b>搜索筛选 · 题材与演员检索</b></sub></td>
<td width="50%" align="center"><img src="screenshots/release-calendar-dark.jpg" alt="上新日历与新剧预约" width="100%"><br><sub><b>上新日历 · 预约追更</b></sub></td>
</tr>
</table>

---

### 3. 硬件级影音增强与全栈解码管线

针对大屏观影与低码率片源深度打磨，集成 **D3D11 共享纹理低开销渲染管线** 与 **NVIDIA 硬件 AI 增强**，同时提供 FFmpeg Full 全编码高兼容与 ByteVC2 专用软解兜底。

| 能力维度 | 核心特性与可调参数 | 适用场景 |
| :--- | :--- | :--- |
| **NVIDIA 光流插帧（FRUC）** | 硬件光流生成中间帧，输出双倍帧率（如 `30 → 60 fps`），改善动态拖影 | ≤ 1080p 且低于 60 fps 片源，需 Turing 及更新 N 卡 |
| **NVIDIA RTX 超分（VSR）** | AI 实时放大视频并重构纹理细节，提供 **1～4 档** 强度可调 | 低分辨率片源放大至 2K/4K 大屏，需 RTX 20 系列及更新显卡 |
| **画面修复与质感** | **Anime4K**（3 模式 × 2 策略）、3 种锐化（Unsharp / CAS / OpenCL）、去色带、去压缩块、胶片质感（0～30）、去黑边与比例锁定 | 漫剧/动画修复、清晰度微调与黑边裁剪 |
| **音质增强与音轨** | 响度均衡、对话增强（突出人声对白）、3 种均衡预设（低音/人声/高音）、多音轨与声道切换 | 消除片段音量起伏、增强对白清晰度 |
| **多路解码与自动恢复** | 支持 **Electron 内置 / FFmpeg Full / WASM** 与 GPU 硬解 / CPU 软解，内置 **ByteVC2 专用解码**；不兼容组合自动降级恢复 | 兼顾极限画质与老旧设备高兼容播放 |

> [!IMPORTANT]
> **NVIDIA 增强使用要求**：FRUC 需 Turing 及更新架构（驱动参考 ≥ 528.24），RTX VSR 需 RTX 20 系列及更新显卡（驱动参考 ≥ 550.58）；AMD / Intel 显卡不支持这两项 NVIDIA 增强。开启路径：**播放器设置 → 解码选择 FFmpeg → 确认**，随后按需开启插帧或超分；如出现卡顿或掉帧请主动关闭或降档。普通播放与常规音画增强不限显卡品牌。

<div align="center">
  <img src="screenshots/player-settings.jpg" alt="桌面端播放器设置：解码、FRUC 插帧、RTX VSR 超分与音频增强" width="88%">
  <br>
  <sub><b>播放器增强控制面板</b> · 实时切换解码管线、FRUC 插帧、RTX VSR 超分与音画滤镜</sub>
</div>

---

### 4. 外观定制：21 套主题 × 9 种动效，DIY 专属追剧桌面

内置 **21 套主题（42 组深浅配色）**，支持浅色 / 深色 / 跟随系统；主窗口、独立播放器、选集、评论与菜单全界面视觉统一，并同步传递至手机遥控端配色。支持自定义主色/背景色/文字色（含屏幕吸色）、本地壁纸、常规/粗体字体与替换程序图标。

<div align="center">
  <img src="screenshots/themes-light-dark.gif" alt="21 套内置主题 42 组深浅配色切换展示" width="100%">
  <br>
  <sub><b>21 套主题 · 42 组深浅配色切换演示</b></sub>
</div>

<br>

<table>
<tr>
<td width="50%" align="center"><img src="screenshots/wallpaper-light.jpg" alt="浅色主题搭配自定义壁纸" width="100%"><br><sub><b>浅色主题 + 自定义壁纸</b></sub></td>
<td width="50%" align="center"><img src="screenshots/wallpaper-dark.jpg" alt="深色主题搭配自定义壁纸" width="100%"><br><sub><b>深色主题 + 自定义壁纸</b></sub></td>
</tr>
<tr>
<td colspan="2" align="center"><img src="screenshots/appearance-settings.jpg" alt="外观设置：主题、字体、图标、动效、壁纸" width="100%"><br><sub><b>全维外观自定义</b> · 配色 · 字体 · 图标 · 壁纸 · 9 种动态背景特效</sub></td>
</tr>
</table>

<details>
<summary>展开查看完整主题/动效清单与更多桌面界面（弹幕、排行榜、本地片库、剧集详情）</summary>

<br>

- **21 套内置主题**：默认、绯霞、暖砂、绝对、Ayu、猫布奇诺、德古拉、常青森林、GitHub、Gruvbox、Linear、龙虾、东京之夜、材质、Monokai、北欧、Notion、一、玫瑰松、日光、Codex。
- **9 种动态背景特效**：星空穿梭、圆圈粒子、群鸟飞翔、蝴蝶飞舞、烟花绽放、鼠标流体、粒子海浪（4 档浪况）、车流光轨（6 档曝光）、数字火焰（燃烧量可调），按需开启并可随时关闭。

<table>
<tr>
<td width="50%" align="center"><img src="screenshots/player-danmaku.jpg" alt="桌面端弹幕显示与播放控制" width="100%"><br><sub><b>弹幕显示与播放控制</b></sub></td>
<td width="50%" align="center"><img src="screenshots/rankings-light.jpg" alt="桌面端排行榜" width="100%"><br><sub><b>多维热播排行榜</b></sub></td>
</tr>
<tr>
<td width="50%" align="center"><img src="screenshots/local-library-dark.jpg" alt="桌面端本地片库与最近播放" width="100%"><br><sub><b>本地片库 · 最近播放</b></sub></td>
<td width="50%" align="center"><img src="screenshots/series-detail.jpg" alt="桌面端剧集详情与选集" width="100%"><br><sub><b>剧集详情 · 演员 · 选集</b></sub></td>
</tr>
</table>

</details>

---

### 5. V5.2.1 性能与数据治理实测基准

V5.2.1 完成了跨端共享 **LRU + Singleflight 单飞缓存**、锁与网络 I/O 分离、`StorageJanitor` 生命周期治理与全仓架构重构。以下为隔离环境与真实联网验收实测指标（详见 [V5.2.1 架构演进长文](docs/v5.2.1-evolution.md)）：

| 评测维度 | 优化前 / 基线 | V5.2.1 实测表现 | 对应的日常观影体验 |
| :--- | :--- | :--- | :--- |
| **剧场列表热命中** | `6,033.8 ms` | **`0.7 ms`**（**提速 8,619×**） | 切换频道与栏目几乎零等待 |
| **660 集大剧详情热命中** | `20,867 ms` | **`11.7 ms`**（**提速 1,783×**） | 数百集选集目录瞬时展开，双端共享结果 |
| **弹幕窗口热命中** | `1,244 ms` | **`0.1 ms`** | 电脑播剧、手机同看弹幕，零额外上游请求 |
| **历史进度单行存储** | 最高 `~470 KB` | **`2,745 B`**（**瘦身 99.4%**） | 追剧数月翻页与 SQLite WAL 写入依然轻快 |
| **在线热清理缓存** | 需手动排查 / 重启 | **`24.9 ms` 免重启热清理** | 随手释放缓存空间，历史、收藏、点赞与下载 **100% 保留** |
| **手机遥控封面体积** | `106.5 KB` | **`17.7 KB`**（**缩小 6.0×**） | 局域网滑图轻快省流，不传音视频流 |
| **全栈交付质量防线** | — | **1,690+ 项**自动化校验 + **3,824 文件** SHA256 | 后端、网关、桌面 UI、Android 端全栈覆盖核验 |

---

## 系统架构

红果桌面版采用 **「桌面展示层 — 主进程安全网关 — 本机回环业务后端 — 独立硬件渲染管线」** 四层解耦架构；手机遥控端仅通过局域网受控网关交互，绝不触碰媒体流或上游账号凭据。

<!-- 架构图展示位：当前使用 GitHub 原生 Mermaid 实时渲染；如后续导出自定义高清 SVG/PNG，可替换为 <picture> 图片位 -->

```mermaid
flowchart TB
    subgraph MOBILE["Android 原生遥控端 (Kotlin · M3 · v1.0.40)"]
        MUI["剧场选片 / 播控面板 / 弹幕评论 / 离线目录缓存"]
        MNET["UDP 局域网发现 · 扫码/PIN 配对 · HMAC 挑战鉴权"]
        MUI <--> MNET
    end

    subgraph ELECTRON["Windows 桌面端 (Electron 44.5.1 · React)"]
        subgraph UI["桌面视图层 (独立双窗)"]
            MAINWIN["主浏览窗口 (剧场 / 搜索 / 日历 / 21 主题)"]
            PLAYWIN["独立播放窗口 (轻量 DOM 弹幕池 / D3D11 共享纹理)"]
        end
        subgraph MAINPROC["Electron 主进程 (唯一外部入口)"]
            GW["局域网遥控网关 (默认关闭 · 虚拟网卡过滤 · 禁暴露 /media/)"]
            IPC["IPC / 窗口编排 / 程序内增量更新助手"]
        end
        MAINWIN <--> IPC
        PLAYWIN <--> IPC
        GW <--> IPC
    end

    subgraph PYTHON["Python 3.12 本机业务后端 (严格绑定 127.0.0.1)"]
        CACHE["跨端共享 LRU + Singleflight 单飞缓存"]
        GATE["UpstreamGate 分车道闸门 (匿名取流 / 账号同步 / Pillow 缩略图)"]
        STORE["SQLite WAL + StorageJanitor (T0–T3 生命周期治理 / 24.9ms 热清理)"]
        CACHE <--> GATE
        GATE <--> STORE
    end

    subgraph MEDIA["本地媒体代理与硬件解码增强管线 (仅 127.0.0.1)"]
        PROXY["本地媒体代理 (解密 / 预热 / 分段调度)"]
        DEC["FFmpeg 9.0.2 Full · ByteVC2 软解 · frame-host"]
        GPU["NVEncC 9.40 (NVIDIA RTX VSR 超分 · FRUC 光流插帧)"]
        PROXY --> DEC --> GPU
    end

    MNET <-->|"局域网 JSON + 压缩缩略图 (HTTP / WebSocket)"| GW
    IPC <-->|"本机回环 RPC (127.0.0.1)"| CACHE
    GATE --> PROXY
    GPU -->|"D3D11 Shared Texture / 本地流"| PLAYWIN
```

<div align="center">
  <sub><b>红果桌面版 V5.2.1 双端协同与全栈系统架构图</b> · 严格区分局域网控制面与本机回环数据面</sub>
</div>

### 核心模块流转与安全边界

1. **双端互为加速的请求编排**：电脑端与手机端共用同一 Python 后端的 **LRU + Singleflight 单飞缓存**；电脑播放时已拉取的选集与当前弹幕窗口，手机打开瞬间毫秒级命中，零重复上游请求。`UpstreamGate` 将前台交互、常规浏览与后台预取分车道调度，锁不跨网络 I/O。
2. **严格的网络与凭据隔离**：Python 后端与本地媒体代理始终仅绑定 `127.0.0.1`，绝不对外监听；局域网服务由 Electron 主进程统一收口且**默认关闭**，手机端永不接触音视频流地址、上游 Cookie、Token 或设备签名。
3. **T0–T3 数据分层治理**：观看历史、收藏、点赞、本地下载视频及账号偏好划为 **T0 核心资产**（永不自动淘汰、手动清缓存绝不触碰）；封面缓存、浏览快照与孤儿临时文件由 `StorageJanitor` 在线回收，保障软件长期运行不臃肿。

---

## 文档与进阶配置

- **版本深度解读**：[《从“更流畅”到“越级体验”：红果桌面版 V5.2.1 全栈架构重塑与双端联动详解》](docs/v5.2.1-evolution.md)
- **播放链路回顾**：[《红果桌面版 V3.2.6：为更稳定、更流畅的观看体验》](docs/v3.2.6-experience.md)
- **版本下载归档**：[全部历史版本与校验文件（Releases）](https://github.com/cc652464876/hongguo-desktop/releases)
- **问题反馈通道**：[红果桌面版公开问题反馈仓库](https://github.com/cc652464876/hongguo-desktop-feedback/issues)

<details>
<summary>发布包附件说明（完整包 / 增量更新包 / Android APK）</summary>

<br>

每次正式发布均附带同名 `.sha256` 校验文件，不包含任何个人账号、设备身份、观看记录或调试日志：

| 文件名 | 大小参考 | 适用场景 |
| :--- | :--- | :--- |
| `HongguoDesktop_V5.2.1_Windows_x64.zip` | ~682 MB | 首次安装、跨大版本完整部署，或运行时组件升级时的便携完整包 |
| `HongguoDesktop_V5.2.1_AppUpdate.zip` | ~7.0 MB | V3.2.8+ 已安装用户的程序内轻量增量更新包（仅更新自有程序文件） |
| `HongguoRemote_V1.0.40_Android.apk` | ~2.1 MB | 配套原生 Android 局域网遥控器（已启用 R8 混淆与独立持久化正式签名） |

</details>

<details>
<summary>内置便携运行时与组件版本清单</summary>

<br>

| 组件 | 版本 | 用途与说明 |
| :--- | :--- | :--- |
| **Electron** | `44.5.1` | 桌面主进程、独立双窗渲染、局域网遥控网关与 D3D11 共享纹理宿主 |
| **CPython** | `3.12.15` | 本机回环业务后端、Singleflight 缓存、SQLite WAL 治理与 Pillow 缩略图压缩 |
| **Koffi** | `2.16.3` | 高性能原生 FFI 桥接组件 |
| **FFmpeg / ffprobe** | `9.0.2 Full` | 全编码高兼容音视频解码、滤镜增强、静帧导出与媒体处理 |
| **ByteVC2 解码器** | `9.0.2-bvc2` | ByteVC2 专用软件解码兜底组件 |
| **NVEncC** | `9.40` | NVIDIA 硬件编解码、RTX VSR 视频超分与 FRUC 光流插帧 |
| **Android Remote** | `1.0.40` | Kotlin 原生遥控副屏（`minSdk 26` / `targetSdk 35` / OkHttp 4 / ZXing） |

</details>

<details>
<summary>本地数据目录、多机型隔离与缓存清理规则</summary>

<br>

- **默认数据目录**：位于程序根目录 `用户数据`，完全便携；在「设置 → 播放与运行 → 机型选择」切换模拟机型时，各机型数据独立存放于 `用户数据/.device-profiles/<机型>`，互不干扰。
- **共享下载库**：所有机型共用下载目录（默认 `用户数据/downloads`，可自定义）与独立下载库 `用户数据/download-library.db`；重置设备不会删除已下载视频或下载记录。
- **在线热清理边界**：执行缓存清理仅清理可再生封面缓存、浏览快照与临时静帧，**100% 保留观看历史、收藏、点赞、离线下载与账号配置**。
- **离线观看**：找剧、同步与在线播放需联网；已下载视频与本地导入片库支持离线观看。

</details>

---

## 反馈与致谢

### 问题反馈

推荐直接在软件内进入 **设置 → 关于与反馈** 填写内容并点击「在 GitHub 提交」（自动预填软件与系统版本，不会上传敏感信息），或前往 [**问题反馈仓库**](https://github.com/cc652464876/hongguo-desktop-feedback/issues) 新建 Issue。

> [!CAUTION]
> 问题反馈区公开可见，提交截图或日志时请**切勿包含密码、验证码、Cookie、Token、设备身份或签名播放地址**。

### 开源致谢与第三方许可

本项目的构建与播放能力得益于以下优秀开源项目与工具（完整许可证随发布包保留在对应组件目录中）：

- [Electron](https://github.com/electron/electron) · [python-build-standalone](https://github.com/astral-sh/python-build-standalone) · [FFmpeg](https://ffmpeg.org/) · [NVEnc](https://github.com/rigaya/NVEnc) · [Koffi](https://koffi.dev/)
- APP 播放鉴权技术参考与致谢：[N3urda/hongguoTV](https://github.com/N3urda/hongguoTV) · [zfdang/hongguo-open-player](https://github.com/zfdang/hongguo-open-player)

<sub>本仓库用于红果桌面版便携程序发布、版本说明与更新通道维护；第三方运行组件均遵循其各自原有开源协议分发。</sub>
