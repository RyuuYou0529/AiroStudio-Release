# 更新日志

[English](CHANGELOG.md) | 简体中文

本文档记录 AiroStudio 已公开发布版本（当前为 Windows 64 位，Python 3.12）的新增功能、性能与体验优化及问题修复。版本号格式为 `YYYYMMDD.N`。

---

## [20261203.1] - 2026-12-03

### 新增
- **实时虚拟去混合视频播放**：Inspector 支持按需实时渲染去混合彩色视频（`Demixed Movie`），无需在硬盘预先生成大体积 RGB 视频文件。
- **任务取消功能**：Processor 新增运行中任务的安全取消入口（`Cancel Current Task`），支持中止数据转换、重采样与处理流水线并清理临时目录。
- **磁盘空间预检与临时目录调度**：在转换、重采样与计算前自动检查可用磁盘空间；支持通过 `AIROSTUDIO_TEMP_DIR` 指定临时目录，空间不足时自动降级回工作区目录。

### 优化
- **内存与显存自适应调度**：Suite2p 与 CNMF-E（PyTorch）支持按当前可用内存自动选择内存模式或磁盘 Memmap 模式，并在 GPU 显存不足以整块驻留时自动分块计算，降低长时程高分辨率数据的内存溢出风险。
- **Zarr 读写性能**：优化存储分块与读取缓存策略，改善长时程视频转换与回放响应。

---

## [20261201.1] - 2026-12-01

### 新增
- **环境自检命令**：新增 `airostudio doctor`（支持 `--json` 输出），用于一次性检查版本、授权状态、依赖包、CUDA/GPU 与硬件信息。

### 优化
- **工作区加载速度**：将实验目录扫描与预览初始化移至后台执行，减少切换实验时的界面等待时间，并支持在扫描过程中取消（`Cancel Scan`）。
- **历史数据兼容性**：兼容早期无硬件时间戳的采集帧命名格式，并在缺少硬件时间戳时自动回退至工作站时间戳。

---

## [20261130.2] - 2026-11-30

### 新增
- **实验事件系统**：
  - Processor 在原始数据转换时自动导入采集事件文件（`D01`、`D02`、`EventA`、`EventB`），并提供独立的 `Sync Events` 同步按钮。
  - Inspector 新增 `Events` 标签页，支持浏览只读采集事件、创建/重命名自定义分析事件类别、在波形上拖动游标记录与删除事件，并在视频进度条上同步显示事件刻度。
  - 导出对话框新增 `Events CSV` 选项，可导出整个实验的采集与分析事件。
- **Inspector 多神经元分析与批量筛选**：
  - 新增 `Neurons` 标签页，支持跨相机多神经元画布单击选择（`Multi-Neurons Selection`）及彩色轮廓编号显示。
  - 新增跨相机 Pearson 相关性检索（`Find Correlated…`），大批量计算自动使用 CUDA 加速。
  - 新增多神经元绘图（`Plot`）与绘图设置（`Setting`），支持全时程堆叠波形图、事件时间窗网格图及按相关性排序。
  - 新增批量标签应用（`Apply Label to All`）与自定义 `Manual` 标签名称（`Rename Manual Label…`）。

### 优化
- **界面交互与视觉一致性**：
  - 提升神经元筛选状态（`Accepted` / `Rejected` / `Uncertain` / `Manual`）及未保存修改行的视觉辨识度，统一 Processor 与 Inspector 的表格样式。
  - 优化 Inspector 连续拖动滑块时的节流、预取与波形缩放体验。
  - 优化 Windows 环境下窗口缩放时的界面流畅度，并提供 `AIROSTUDIO_VSYNC=1` 环境变量按需恢复默认垂直同步。
- **授权启动提示**：统一命令行与 GUI 启动流程，授权异常时给出明确的终端信息或弹窗提示。

### 修复
- 修复 Windows 环境下多进程并发读写 Zarr 元数据时的文件锁冲突问题。
- 修复调整 Inspector 窗口大小时波形图像意外清空的问题。

---

## [20261103.1] - 2026-11-03

### 新增
- 首个 Windows（CPython 3.12）正式发布版本。
- **Airo Processor**：支持多路活动相机与行为相机目录转 Zarr v3、单文件 TIFF 导入、多通道时间同步预览、`Video Mask` 共享/独立排除区间编辑、掩码边界隔离的多相重采样、Suite2p 运动校正与 PyTorch 加速 CNMF-E 源提取。
- **Airo Inspector**：支持多相机同步回放与图层切换（`Motion Corrected` / `Raw` / `Demixed` / `Correlation Image` / `PNR Image`）、神经元四态筛选（`Accepted` / `Rejected` / `Uncertain` / `Manual`）、`Activity` 波形与权重图检查，以及 PNG 概览图、活动曲线 CSV 与空间质心 CSV 导出。
- 提供统一命令行入口 `airostudio`（含 GUI 启动与无界面批处理子命令）。

### 修复
- 修复 CNMF-E 初始化阶段在退化直方图情况下的基线拟合异常。
- 统一命令行与处理流水线的 UTF-8 文本输出编码，避免 Windows 终端日志乱码。
