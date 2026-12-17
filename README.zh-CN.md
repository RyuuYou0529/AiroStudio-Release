# AiroStudio

[English](README.md) | 简体中文

AiroStudio 是基于 napari 的钙成像荧光视频处理与分析工具套件。软件包含 **Airo Processor** 与 **Airo Inspector** 两个图形界面插件及配套命令行工具，支持从原始多通道采集数据到神经元活动提取、人工筛选、事件标注与结构化导出的完整流程。

---

## 核心功能

- **多通道数据整理与存储**：将原始活动相机（TIFF）和行为相机（JPEG）目录，或单个灰度 TIFF 文件，转换为通道感知的 Zarr v3 工作区（`session.zarr`），自动解析帧时间戳并处理丢帧。
- **时间掩码与重采样（可选）**：支持多相机联动预览、基于时间戳的共享或单通道排除区间编辑（`Video Mask`），以及掩码边界隔离的目标帧率重采样（`Resample`）。
- **GPU 加速运动校正与源提取**：内置 Suite2p（刚性 + 非刚性）运动校正与 PyTorch 加速 CNMF-E 神经元源提取；支持 CPU 运行与内存/显存自适应调度。
- **多相机交互式质检与筛选**：在统一时间轴下同步浏览多路活动相机与行为视频，查看原始、运动校正、实时去混合、相关性图及 PNR 图，支持四类神经元标签管理与批量筛选。
- **实验事件与多神经元协同分析**：支持只读采集事件与自定义分析事件标注，提供跨相机多神经元选择、Pearson 相关性检索、全时程堆叠图与事件时间窗网格图。
- **开放的数据格式**：全部中间数据与分析结果存储在标准 Zarr v3 目录中，支持导出 CSV、JSON 与 PNG 图像，便于在 Python 或 MATLAB 中继续分析。

---

## 工作流程概览

```mermaid
flowchart LR
    In["原始采集目录 (Cam* / Behav*)<br/>或单个 TIFF 文件"] --> Conv["Raw to Zarr / TIFF 导入"]
    Conv --> Mask["Video Mask 掩码编辑<br/>(Optional)"]
    Mask --> Resamp["Resample 帧率重采样<br/>(Optional)"]
    Resamp --> Pipe["Pipeline 处理<br/>Suite2p 运动校正 → CNMF-E 源提取"]
    Conv -. "采集事件 (Optional)" .-> Sync["Sync Events"]
    Sync -.-> Zarr
    Pipe --> Zarr[("session.zarr<br/>(Zarr v3)")]
    Zarr --> Insp["Airo Inspector<br/>多相机浏览 · 筛选 · 事件标注 · 相关性分析"]
    Insp --> Out["结果导出<br/>CSV / JSON / PNG"]
```

---

## 文档导航

| 文档 | 内容说明 |
|---|---|
| [0. 概述与快速开始](docs/zh-CN/00-overview.md) | 产品定位、端到端流程、安装与授权、环境自检 |
| [1. 软件架构、数据 Schema、算法与硬件环境](docs/zh-CN/01-architecture-schema.md) | 设计特性、完整 Zarr v3 与导出文件 Schema、核心算法与参考实验环境 |
| [2. Processor 使用说明书](docs/zh-CN/02-processor-manual.md) | 界面布局、转换、掩码编辑、重采样、参数配置、流水线运行与 CLI 用法 |
| [3. Inspector 使用说明书](docs/zh-CN/03-inspector-manual.md) | 多相机浏览、神经元筛选、波形与事件标注、多神经元分析与结果导出 |
| [更新日志](CHANGELOG.zh-CN.md) | 已发布版本的功能新增、优化与问题修复记录 |

---

## 获取安装包与授权

- **安装包下载**：当前发布版本（Windows 64 位，CPython 3.12）的 `.whl` 文件及 `SHA256SUMS` 校验文件位于本仓库的 [Releases](https://github.com/RyuuYou0529/AiroStudio-Release/releases) 页面。各版本对应的依赖清单存放在 [`requirements/`](requirements/) 目录中。
- **使用授权**：AiroStudio 发布版采用 Virbox 硬件加密狗授权。正式使用前请联系管理员获取授权加密狗与许可；许可续期可通过 Virbox 用户工具导入 D2C 文件完成，无需重新安装软件。

---

## 快速安装与启动

在激活的 **Python 3.12（x86-64）** 环境中安装下载好的 wheel 包（以最新版本 `20261203.1` 为例）：

```bash
python -m pip install "./airo_studio-20261203.1-cp312-cp312-win_amd64.whl[all]"
```

- 默认安装包含数据处理、Suite2p 与 CUDA PyTorch 后端依赖。
- 追加 `[all]` 或 `[gui]` 会一并安装 napari 与 PyQt6 图形界面依赖。
- 离线安装方法请参阅 [概述与快速开始](docs/zh-CN/00-overview.md#23-离线安装)。

安装完成后，插入已授权的 Virbox 加密狗并验证环境：

```bash
airostudio doctor
```

启动图形界面：

```bash
airostudio processor
airostudio inspector
```

---

## 技术支持与联系

如需申请软件授权、了解算法与系统细节，或反馈使用问题，请联系项目管理员或技术支持团队。
