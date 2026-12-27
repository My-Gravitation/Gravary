<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/icon-dark.png" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/icon.png" />
    <img src="./assets/icon.png" alt="万有 Gravary 图标" width="96" />
  </picture>
  <h1>万有 Gravary</h1>
  <p>
    <strong>原名「本地素材管理器 / Local Asset Manager」</strong><br/>
    像引力一样聚合几乎所有多媒体 · 本地优先（Local-First）的 Windows &amp; Android 跨端素材图库<br/>
    直接索引现有硬盘目录 · 绝不搬运和锁定原文件 · 支持瀑布流、三栏拖拽归档、6 级评分、本地 AI 评估、双内核/全景视频、压缩包漫画与局域网手机协同
  </p>
  <p>
    <img src="https://img.shields.io/badge/Platform-Windows%2010%2F11%20x64%20%7C%20Android-0078D6?style=flat-square" alt="Windows x64 & Android" />
    <img src="https://img.shields.io/badge/Release-v1.1.0-2EA44F?style=flat-square" alt="Release v1.1.0" />
    <img src="https://img.shields.io/badge/Architecture-Local--First%20%C2%B7%20SQLite-4B5563?style=flat-square" alt="Local-First SQLite" />
    <img src="https://img.shields.io/badge/License-Proprietary%20(Personal%20Only)-B91C1C?style=flat-square" alt="Proprietary License" />
  </p>
  <p>
    <a href="https://github.com/My-Gravitation/Gravary/releases/latest"><strong>📦 下载最新版（v1.1.0）</strong></a>
    ·
    <a href="./CHANGELOG.md">更新日志</a>
    ·
    <a href="https://github.com/My-Gravitation/Gravary/releases">全部版本</a>
    ·
    <a href="./LICENSE">许可协议</a>
    ·
    <a href="https://github.com/My-Gravitation/Gravary/issues">问题反馈</a>
  </p>
</div>

> [!CAUTION]
> **版权与使用限制声明（闭源专有软件 · 拟商业化发行）**
> `Copyright (c) 2026 My-Gravitation. All Rights Reserved.`
>
> 本软件（含安装包、文档、界面资源及相关内容）为**闭源专有软件（Not Open Source）**，版权所有者保留全部权利。目前仅允许个人用户免费下载官方发布的安装包用于**个人学习与个人非商业使用**。
> 未经版权所有者事先明确书面许可，**严禁任何个人、组织或第三方平台**：
> - 对本软件进行任何形式的**修改、二次开发、衍生创作或篡改**；
> - 对安装包或任何衍生版本进行**重新打包、镜像搬运、转售、收费或免费二次分发**；
> - **去除或隐藏**本软件与文档中的版权声明及许可提示；
> - 对二进制发行版进行**反向工程、反编译或反汇编**；
> - 将本软件用于**任何商业用途、盈利项目或托管服务**。
>
> 完整条款请阅读 [LICENSE](./LICENSE)。

---

## ✨ 为什么选择万有 Gravary

- **绝不搬运、不锁死原文件**：直接面向你硬盘中已有的文件夹建立可重建索引，保留原始目录层级；所有浏览、筛选、标签、评分与缩略图生成过程对原素材保持**只读**。
- **三套组织维度相互独立**：真实**物理磁盘目录**、支持层级与“像相册一样多归属”的**虚拟素材文件夹**、支持树形嵌套与软删除回收站的**多维标签树**各自独立，互不打架。
- **随素材文件夹整夹迁移**：除 `<素材目录>/.lam-library/index.db` 外，标签、评分、虚拟分类与回收站会实时镜像写入 `<素材目录>/.media_meta/`。备份或换电脑时，只需拷贝素材根目录即可带走全部整理成果。
- **独立线程 SQLite 与读写分离查图**：主索引运行在独立 Worker 线程，查图/缩略图/原图流使用独立只读连接，配合虚拟滚动网格与分批核对，十万级大库搜索期间依旧毫秒级跟手。

---

## 🖼️ 界面与功能预览

| 桌面端暗色磨砂瀑布流工作台 | 桌面端三栏看图与右侧文件夹墙 |
| :---: | :---: |
| <img src="./assets/pc-workbench.png" alt="万有 Gravary 桌面暗色瀑布流工作台" width="460" /> | <img src="./assets/pc-viewer.png" alt="万有 Gravary 桌面三栏看图与文件夹墙" width="460" /> |
| **安卓端手机相册（本地直读）** | **安卓端横屏多栏看图工作台** |
| <img src="./assets/android-gallery.png" alt="万有 Gravary 安卓本机相册" width="240" /> | <img src="./assets/android-landscape-viewer.png" alt="万有 Gravary 安卓横屏看图工作台" width="460" /> |

---

## 🚀 核心功能一览

| 模块 | 主要能力 |
| --- | --- |
| **多视图与敏捷检索** | 最短列**瀑布流**（横屏视频跨两列、竖屏视频 9:16 居中裁切）、**1:1 裁剪**、**1:1 适应**；底部 `88px–640px` 无级缩放滑块；关键词、文件类型、多标签（AND）、6 级评分、AI 评估状态与保存筛选条件。 |
| **本地 AI 评估与原位标注** | 支持选择**评估范围**（整个资料库普通图片 / 当前浏览范围 / 指定磁盘目录 / 指定素材文件夹，默认排除压缩包）与批量张数，实时展示进度条与统计；星级与标签筛选合并匹配人工与 AI 结果；网格、右侧检查器与全屏看图器均在**正常评分/标签位置用紫色标明 AI 建议**，点击即确认转正且不污染人工训练样本。 |
| **三栏看图与六屏同播** | 同窗口沉浸式看图器：左栏混排缩略图瀑布条、中央原图/播放舞台、右栏虚拟与磁盘文件夹墙，拖拽即可虚拟归类或安全挪动磁盘原文件；双端支持**六屏同播**、独立声音/静音与独立循环控制。 |
| **多格式、全景与压缩包** | **图片**：主流格式原图自定义协议流式加载；<br>**视频**：支持 **Chromium** 原片直解与 **FFmpeg** 独立内核切换、倍速、进度定位与 **视频主动修复**（另存 MP4 副本，不改原件），支持 **180° / 360° 等距柱状全景视频**（单目/左右/上下）拖拽环顾；<br>**压缩包漫画 & 设计稿**：原生只读浏览 `ZIP / CBZ / RAR / CBR` 包内成员、逐级返回、单图独立评分、多处文件夹「引用」归类及三处「包内」角标；支持 `PSD / PSB` 合成缩略图。 |
| **6 级星心评分 & 标签树** | 顶栏、卡片、检查器、看图底栏全联动 `★ ★ ★ ★ ★ ♥`（1–5 星 + 第 6 级 ❤️ 最爱）；回车快速打标、逗号批量添加；删除标签先入回收站，恢复时连同关联与祖先一并还原。 |
| **安全文件操作 & 回收站** | 移动前预演清单确认、冲突永不静默覆盖（跳过或自动重命名）、跨盘复制校验后删源、支持撤销移动；应用内素材回收站支持查看大图与流式播视频并一键还原；重复检测先尺寸预筛再分块 SHA-256。 |
| **Android 协同与满幅看图** | **扫码配对**一键连接电脑局域网服务（断流有限重连与续播）；本机相册离线直读；**单图/长图满宽居中显示** + **三槽位跟手滑页切图动画**，支持长图纵向阅读、置顶文件夹与自定义快捷栏、外观主题与屏幕挖孔位置校准。 |

---

## 📦 下载与快速开始

前往 [**Releases 页面**](https://github.com/My-Gravitation/Gravary/releases/latest) 下载对应安装包，并建议核对 SHA-256 校验值（完整版本变更见 [CHANGELOG.md](./CHANGELOG.md)）：

| 平台 | 安装包 | 版本 | 大小 | SHA-256 |
| --- | --- | --- | ---: | --- |
| Windows 10/11 (x64) | `Gravary-1.1.0-setup.exe` | `1.1.0` | 119.2 MB | `AE2F02065143CEEA1EB2B2606B8C143C643EA2EB2B3BA045AA62BDDD7289756F` |
| Android | `Gravary-1.1.0.apk` | `1.1.0` (39) | 83.3 MB | `99B977A61567ED7DB97E775676EB7149B80AE33683772ABADE025BBAFADB8EA6` |

PowerShell 校验示例：
```powershell
Get-FileHash .\Gravary-1.1.0-setup.exe -Algorithm SHA256
```

1. **Windows 端**：运行 `Gravary-1.1.0-setup.exe` 安装向导（支持自选安装路径，卸载不会删除你的素材与资料目录，旧版 `1.0.x` 可直接覆盖升级）。
2. **Android 端**：安装 `Gravary-1.1.0.apk`（正式版 `1.0.x` 可直接覆盖升级）后可先离线浏览手机相册，或在电脑端「设置 → 局域网同步」打开二维码，在手机端点「扫码连接」配对。

> [!IMPORTANT]
> **旧安卓试用版（原 `LocalAssetManager` 调试签名）用户升级提醒**：正式版起使用自有发布签名，无法直接覆盖旧调试包。请先在旧版「手机相册 → 本地标签与备份 → 备份标签与评分」保存到系统「文档」下的独立目录，另行备份照片/视频与需要保留的设置，再卸载旧版、安装新版并恢复备份。

> [!NOTE]
> 当前 Windows 安装程序尚未附带商业 Authenticode 代码签名。如首次运行触发 SmartScreen 提示，请在确认 SHA-256 与发布页完全一致后点击 **「更多信息」→「仍要运行」**。

---

## ⌨️ 常用快捷键（Windows）

| 快捷键 | 功能 | 作用域 |
| --- | --- | --- |
| `Space` / 双击 | 打开或关闭同窗口查看器 | 主网格 / 看图器 |
| `←` / `→` | 切换上一张 / 下一张素材 | 看图器 / 回收站大图 |
| `1`–`5` / `6` / `0` | 设为 1–5 星 / ❤️ 第 6 级最爱 / 清除评分 | 主网格 / 看图器 |
| `Ctrl + 滚轮` | 无级调整缩略图尺寸（或看图缩放大图） | 主网格 / 查看器侧栏 |
| `0` / `1` / `+` / `-` | 适应窗口 / 1:1 原始大小 / 放大 / 缩小 | 看图器 |
| `Ctrl + T` / `Ctrl + Shift + M` | 快速添加标签 / 加入素材文件夹 | 主网格 |
| `F2` / `Ctrl + F2` | 单项重命名 / 批量重命名 | 主网格 / 检查器 |
| `Backspace` / 侧键后退 | 返回压缩包上一级或退出包内视图 | 压缩包浏览 |
| `Ctrl + A` / `Delete` / `Esc` | 全选已加载项 / 移入回收站 / 分层取消或关闭 | 全局 |

---

## 💾 数据存放与备份原则

- `<素材目录>/.lam-library/index.db`：可重建的本地 SQLite 索引（`1.1.0` 仍使用 v19 兼容基础结构，AI 建议与已评估记录保存在独立扩展/惰性表中，无缝兼容 `1.0.x`）。
- `<素材目录>/.media_meta/`：用户整理成果镜像（标签树、评分、虚拟文件夹归属及 `trash/` 应用内回收文件），扫描与监控自动跳过。
- **备份方法**：退出软件后，连同素材根目录下的 `.lam-library` 与 `.media_meta` 一起备份或拷贝至新设备，即可无损继承全部整理结果。

---

## 📜 版权与许可协议

`Copyright (c) 2026 My-Gravitation. All Rights Reserved.`

本项目**不开源**。仅允许个人用户免费下载官方发布的安装包及查看本仓库内容，用于个人学习与个人非商业用途；未经版权所有者事先书面许可，**严禁对代码、安装包、文档或界面资源进行任何形式的修改、二次开发、衍生创作、重新打包/镜像搬运、二次分发、去除署名、逆向工程/反编译以及任何商业使用**。完整条款见 [LICENSE](./LICENSE)。
