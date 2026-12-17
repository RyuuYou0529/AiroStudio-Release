# 0. 概述与快速开始

[English](../en/00-overview.md) | 简体中文 | [返回主页](../../README.zh-CN.md)

---

## 1. 软件简介

AiroStudio 是一套面向钙成像荧光视频处理与神经元活动分析的桌面工具，以 napari 插件及独立桌面应用的形式运行。软件围绕统一的数据工作区（`session.zarr`）分为两个核心模块：

- **Airo Processor（上游处理）**：负责原始采集目录或单个 TIFF 文件的导入、时间同步预览、时间掩码编辑、帧率重采样、运动校正与神经元源提取。
- **Airo Inspector（下游质检与分析）**：负责多相机同步回放、神经元人工筛选、信号波形与实验事件标注、跨相机多神经元相关性分析以及结果导出。

### 端到端数据流

下图标注了标准工作流中的必选与可选步骤（标有 `Optional` 的环节按实验需要决定是否执行）：

```mermaid
flowchart TB
    subgraph Input["数据输入"]
        Raw["原始采集目录<br/>Cam* (TIFF) + Behav* (JPEG) + 事件 TXT"]
        Tiff["单个灰度 TIFF 文件<br/>(通过 CLI 导入)"]
    end

    subgraph Proc["Airo Processor（数据处理）"]
        Conv["1. 数据转换 Raw to Zarr"]
        Sync["采集事件同步 Sync Events<br/>(Optional)"]
        Mask["2. 视频掩码编辑 Video Mask<br/>(Optional)"]
        Resamp["3. 帧率重采样 Resample<br/>(Optional)"]
        MC["4. 运动校正 Motion Correction<br/>(Suite2p)"]
        SE["5. 源提取 Source Extraction<br/>(CNMF-E PyTorch)"]
    end

    Store[("统一存储<br/>AiroStudio/session.zarr (Zarr v3)")]

    subgraph Insp["Airo Inspector（质检与分析）"]
        View["多相机同步浏览与图层切换"]
        Curate["神经元人工筛选 (Accepted / Rejected / Uncertain / Manual)"]
        Event["实验事件浏览与自定义标注 (Optional)"]
        Multi["多神经元选择、相关性检索与绘图 (Optional)"]
        Exp["结果导出 (CSV / JSON / PNG)"]
    end

    Raw --> Conv
    Tiff --> Store
    Conv --> Store
    Raw -.-> Sync
    Sync -.-> Store
    Store --> Mask
    Mask --> Resamp
    Resamp --> MC
    MC --> SE
    SE --> Store
    Store --> View
    View --> Curate
    View --> Event
    View --> Multi
    Curate --> Exp
    Event --> Exp
```

---

## 2. 安装与授权

### 2.1 运行前提

- **操作系统**：Windows 64 位（当前公开发布版本；架构同时支持 Linux x86-64）。
- **Python 版本**：CPython 3.12（x86-64）。
- **GPU 与驱动**：使用 GPU 加速时需配备支持的 NVIDIA 显卡及对应驱动；若无可用 GPU，运动校正与源提取也可切换至 CPU 模式运行。
- **授权许可**：发布版软件需配合 **Virbox 用户加密狗** 及 **Virbox 用户工具** 使用。安装前请联系管理员获取授权加密狗与有效许可。

### 2.2 在线安装

从本仓库的 [Releases](https://github.com/RyuuYou0529/AiroStudio-Release/releases) 页面下载对应版本的 `.whl` 文件（如 `airo_studio-20261203.1-cp312-cp312-win_amd64.whl`），在已激活的 Python 3.12 环境中执行：

```bash
# 完整安装（包含数据处理后端、Processor 与 Inspector 图形界面）
python -m pip install "./airo_studio-20261203.1-cp312-cp312-win_amd64.whl[all]"
```

如仅需无界面命令行处理（不含 napari 图形界面），可省略 `[all]`：

```bash
python -m pip install "./airo_studio-20261203.1-cp312-cp312-win_amd64.whl"
```

> 说明：默认安装会自动从 PyTorch 官方索引拉取与该版本匹配的 CUDA PyTorch 依赖。各版本的精确依赖清单可在仓库的 `requirements/<版本号>/` 目录中查阅。

### 2.3 离线安装

在无外网环境的实验室工作站上安装时：

1. 在有网络的同平台（Windows x86-64，Python 3.12）环境中，参照 `requirements/<版本号>/windows-cp312-gui.txt`（或 `windows-cp312.txt`）提前下载所有依赖的 wheel 包（含对应版本的 PyTorch wheel）。
2. 将依赖 wheel 包与 AiroStudio 的 `.whl` 文件拷贝至离线机器。
3. 先本地安装全部依赖包，再用 `--no-deps` 安装 AiroStudio，并运行依赖完整性检查：

```bash
python -m pip install --no-index --find-links ./offline_wheels -r requirements/20261203.1/windows-cp312-gui.txt
python -m pip install --no-deps "./airo_studio-20261203.1-cp312-cp312-win_amd64.whl"
python -m pip check
```

> 说明：仅使用 `--no-index` 无法屏蔽 wheel 元数据中记录的 PyTorch 直链地址，因此离线场景需按上述步骤先装依赖，再使用 `--no-deps` 安装主包。

### 2.4 许可获取与续期

- **首次使用**：安装完成后不会自动激活许可。运行软件前需先安装 Virbox 用户工具并插入已授权的加密狗。
- **许可续期**：许可到期或需延长时，请联系管理员获取 D2C 升级文件，在 Virbox 用户工具中导入即可完成续期，无需重新安装 AiroStudio。

---

## 3. 环境自检与启动

### 3.1 环境自检

插入加密狗后，运行以下命令检查当前环境、授权状态、依赖版本、CUDA 及硬件信息：

```bash
airostudio doctor
```

如需以 JSON 格式输出以便记录或反馈给技术支持，可附加 `--json` 参数：

```bash
airostudio doctor --json
```

### 3.2 启动方式

AiroStudio 提供独立命令启动和 napari 插件菜单启动两种方式：

1. **命令行直接启动独立窗口**：

```bash
# 启动 Processor
airostudio processor

# 启动 Inspector
airostudio inspector
```

也可使用等效命令 `airostudio-processor`、`airostudio-inspector` 或 `python -m airo_studio processor` / `inspector`。

2. **在已打开的 napari 中通过插件菜单加载**：
   - `Plugins` → `Airo Studio` → `Airo Processor`
   - `Plugins` → `Airo Studio` → `Airo Inspector`

> 提示：在 Windows 环境下，独立窗口启动时默认关闭 Qt 垂直同步以减少窗口缩放卡顿。若在连续重绘时发现画面撕裂或 GPU 占用偏高，可在启动前设置环境变量 `AIROSTUDIO_VSYNC=1` 恢复默认同步。
