# 1. 软件设计架构、数据 Schema、核心算法与硬件环境

[English](../en/01-architecture-schema.md) | 简体中文 | [返回主页](../../README.zh-CN.md)

---

## 1. 软件设计架构与核心特性

AiroStudio 采用分层解耦设计，将交互界面、后台调度、算法计算与底层存储清晰分离。以下为系统的整体结构示意：

```mermaid
flowchart TB
    UI["交互层<br/>Airo Processor (GUI) · Airo Inspector (GUI) · airostudio (CLI)"]
    Ctrl["工作区与任务调度层<br/>实验目录发现 · 参数管理 · 后台异步预览 · 任务取消"]
    Iso["独立计算进程<br/>隔离 GUI 与 GPU/计算运行时 · 崩溃保护与日志记录"]
    Algo["核心算法层<br/>丢帧插值 · 掩码隔离重采样 · Suite2p 运动校正 · CNMF-E (PyTorch) 源提取 · 相关性分析"]
    Store[("存储层<br/>原生 Zarr v3 (session.zarr) · 分片分块压缩 · 跨进程元数据锁")]

    UI --> Ctrl
    Ctrl --> Iso
    Ctrl <--> Store
    Iso --> Algo
    Algo <--> Store
```

面向日常实验与数据分析场景，系统架构体现了以下设计特性：

1. **界面与计算隔离**：运动校正与源提取在独立子进程中运行，与 napari 图形渲染环境解耦。一方面避免 GPU 计算库与图形界面的底层冲突，另一方面即便单次计算发生异常或显存不足，主界面仍能保留日志并给出提示，不会导致软件闪退。
2. **现代分层存储与高效回放**：统一采用原生 Zarr v3 存储多路相机、多帧率组及全部分析结果。视频数组采用“写入大分片 + 读取小分块”布局，兼顾高速顺序写入与交互拖动帧时的低延迟随机读取；预览层通过有界内存缓存与后台异步预取，支持多相机时间同步播放而不产生额外磁盘副本。
3. **状态可追踪与增量续算**：每个处理阶段均记录参数摘要、视频掩码快照与完成标记。参数未变更的已完成阶段自动跳过；修改视频掩码或算法参数后，仅使受影响的下游阶段失效并保留历史结果供核对，不会无故删除已有数据。
4. **跨进程并发保护**：工作区元数据读写使用独立的锁文件进行跨进程串行保护，兼容 Windows 与 Linux 文件系统机制，避免并发访问损坏元数据。
5. **自适应资源管理**：算法阶段在启动前自动评估当前可用系统内存、显存与磁盘空间，在内存充裕时优先驻留内存以获得更高速度，数据超出预算时自动回退至磁盘内存映射（Memmap）或显存分块流式计算。

---

## 2. 数据 Schema

本节详细说明原始输入格式、工作区目录、`session.zarr`（Schema v3）内部结构及导出文件规范，便于用户使用 Python 或 MATLAB 直接读取数据进行二次分析。

### 2.1 原始采集目录与命名约定

使用 Processor 导入原始实验目录时，软件按以下规则识别直接子目录中的相机数据与事件文件（发现阶段会忽略其他无关 TXT 文件及 `FramePara.ini`）：

#### 相机目录与帧文件

| 类型 | 目录命名规则（不区分大小写） | 通道标识 | 帧文件命名规则 | 帧率确定方式 |
|---|---|---|---|---|
| **活动相机（Activity）** | `Cam<id>_YYYY_MM_DD-HH_MM_SS[_<suffix>]` | `cam<id>`（小写，如 `cam1`） | `<index>_HH_MM_SS_mmm[-<hw_us>].tif[f]` | 实测帧率四舍五入至最近标准采集帧率：`10, 15, 20, 25, 30, 40, 50` Hz |
| **行为相机（Behavior）** | `BehavYYYY_MM_DD-HH_MM_SS` | `behavior` | `<index>_HH_MM_SS_mmm.jp[e]g` | 保留实测帧率 |

- **时间戳规则**：文件名中的 `HH_MM_SS_mmm` 为工作站本地时间（毫秒精度）；日期取自文件夹名，若帧时间相对起点或前一帧回退超过 12 小时，自动判定为跨午夜并顺延一天。
- **硬件时间戳（可选）**：活动相机帧名末尾的 `-<hw_us>` 为设备开机起的微秒计数（整数，严格递增）。同一相机目录内需保持一致（全部有或全部无）；缺失时自动回退至工作站时间戳。

#### 采集事件文件

活动相机目录内支持以下命名格式的事件文本文件：

- `D01.txt`、`D02.txt`
- `EventA-<tag>.txt`、`EventB-<tag>.txt`（`<tag>` 为自定义标签名）

每行记录格式为：

```text
<sequence>_<frame_index>_YYYY-MM-DD_HH:MM:SS.mmm-<hardware_us>.000000
```

多相机同时采集时，事件以参考相机（优先 `cam1`，否则按字典序首个活动相机）对齐并自动去重。

---

### 2.2 工作区目录结构

在 Processor 中选择实验根目录后，软件会在该目录下创建 `AiroStudio/` 工作区（CLI 导入单文件 TIFF 时可直接指定任意工作区路径）：

```text
<experiment_root>/
├── Cam1_YYYY_MM_DD-HH_MM_SS/       # 原始活动相机 TIFF 与可选事件 TXT
├── Cam2_YYYY_MM_DD-HH_MM_SS/
├── BehavYYYY_MM_DD-HH_MM_SS/       # 原始行为相机 JPEG
└── AiroStudio/                     # 工作区根目录
    ├── config.yaml                 # 处理参数配置
    ├── experiment.yaml             # 发现的通道元信息与来源记录
    ├── session.zarr/               # 核心 Zarr v3 数据仓库
    ├── .session.zarr.lock          # 元数据读写跨进程锁文件
    ├── logs/                       # GUI 运行日志 (YYYYMMDD_HHMMSS.log) 与 CLI 日志
    └── results/                    # 导出结果及运行指标
        ├── events.csv              # 默认实验级事件导出文件
        └── <rate_key>/             # 例如 25Hz、10Hz
            └── <channel>/          # 例如 cam1
                ├── accepted/       # Accepted 神经元导出目录
                ├── rejected/       # Rejected 神经元导出目录
                ├── uncertain/      # Uncertain 神经元导出目录
                └── <Manual>/       # Manual（或自定义标签名）神经元导出目录
```

---

### 2.3 `session.zarr` 完整结构（Schema v3）

`session.zarr` 为原生 **Zarr v3**（`zarr_format = 3`）目录，根属性固定包含：

- `schema_name`: `"AiroStudio"`
- `schema_version`: `3`

#### 目录树

```text
session.zarr/
├── activity/
│   └── <rate_key>/                         # 如 "25Hz"、"10Hz"（attrs: frame_rate）
│       └── <channel>/                      # 如 "cam1"（attrs: source_folder, processing_state, interpolation?）
│           ├── raw                         # (T, H, W) uint16 / int16 / uint8
│           ├── motion_corrected            # (T, H, W) int16
│           ├── demixed                     # (T, H, W, 3) uint8（可选；默认按需虚拟渲染）
│           ├── timestamps/
│           │   ├── frame_index             # (T,) int32
│           │   ├── source_frame_index      # (T,) int32
│           │   ├── interpolated            # (T,) bool
│           │   ├── workstation_timestamp   # (T,) datetime64[ms]
│           │   ├── hardware_timestamp      # (T,) int64（微秒，可选）
│           │   └── source_position         # (T,) float64（仅重采样组存在）
│           ├── frame_labels/
│           │   └── excluded                # (T,) bool，当前可编辑掩码状态
│           ├── processing/
│           │   └── frame_selection/        # 运动校正实际使用的帧选择快照
│           │       ├── selected_indices    # (T_valid,) int64
│           │       └── valid               # (T,) bool
│           └── source/
│               ├── all/                    # 源提取结果（attrs: complete, selection_hash, backend, ...）
│               │   ├── frame_valid         # (T,) bool，源提取结果对应的帧有效性
│               │   ├── indices             # (K,) int32，按 SNR 降序排列的 1-based 细胞编号
│               │   ├── orig_idx            # (K,) int32，排序前原始编号（可选）
│               │   ├── traces              # (K, T) float32，去噪钙信号 C（排除帧为 NaN）
│               │   ├── traces_raw          # (K, T) float32，原始拟合钙信号 C_raw（排除帧为 NaN）
│               │   ├── snr                 # (K,) float32，信噪比
│               │   ├── r_values            # (K,) float32（预留字段，当前为 NaN）
│               │   ├── cnn_preds           # (K,) float32（预留字段，当前为 NaN）
│               │   ├── footprints_csc/     # 空间权重矩阵 A（稀疏 CSC，形状 [H*W, K]）
│               │   │   ├── data            # (nnz_A,) float32
│               │   │   ├── indices         # (nnz_A,) int64（C-order 行优先索引 y*W + x）
│               │   │   └── indptr          # (K+1,) int64
│               │   └── spike_csc/          # 去卷积发放矩阵 S（稀疏 CSC，形状 [K, T]，可选）
│               │       ├── data            # (nnz_S,) float32
│               │       ├── indices         # (nnz_S,) int64
│               │       └── indptr          # (T+1,) int64
│               ├── curation/
│               │   └── status              # (K,) int8，人工筛选状态编码
│               ├── correlation_image       # (H, W) float32，局部相关性图（可选）
│               └── pnr_image               # (H, W) float32，峰噪比图（可选）
├── behavior/                               # attrs: role="behavior", frame_rate, source_folder
│   ├── raw                                 # (T_b, H_b, W_b[, 3]) uint8
│   └── timestamps/                         # 结构同 activity/timestamps（不含 hardware_timestamp）
├── time_mask/
│   ├── shared/                             # attrs: intervals_ms, time_basis, bounds
│   └── overrides/
│       └── <channel>/                      # 单通道独立覆盖区间（缺失时继承 shared）
├── events/                                 # attrs: reference_camera, acquisition, analysis
└── curation/                               # attrs: manual_label（状态码 3 的自定义显示名称）
```

#### 关键数组与属性详解

1. **分片、分块与压缩**
   - 视频数组（`raw`、`motion_corrected`、`demixed`）默认以 `chunk_size_t = 512` 帧作为 Zarr v3 **Shard（分片）** 边界对齐写入，内部读取 **Chunk（块）** 自动切分为不超过 `16` 帧且不超过 `10 MiB` 的整除时间块，兼顾顺序写吞吐与随机拖动性能。
   - 默认压缩器：`raw_to_zarr` 与 `tiff-to-zarr` 使用 Blosc `lz4`（级别 `1`）+ `bitshuffle`；`resample` 使用 `zstd`（级别 `5`）+ `bitshuffle`；`motion_corrected` 继承 `raw` 的压缩器设置。

2. **处理状态与有效性校验**
   - 通道组属性 `processing_state` 记录 `{"motion_correction": bool, "source_extraction": bool}`。
   - 结果数组/组均记录 `complete`（是否完整写入）、`selection_hash`（掩码帧选择指纹）、`backend` 及参数指纹 `backend_params_hash`。读取数据时应以 `complete == True` 为准。

3. **时间掩码（`time_mask`）与帧有效性语义**
   - 掩码区间保存在 `time_mask/shared` 或 `time_mask/overrides/<channel>` 的 `intervals_ms` 属性中，格式为 `[[start_ms, stop_ms], ...]`，采用基于工作站时间戳的**左闭右开区间 `[start, stop)`**（毫秒）。
   - 若某通道在 `overrides/` 下无节点，则自动继承 `shared`；若存在空列表覆盖，则保留该通道的全部帧。
   - **`frame_labels/excluded` vs. `frame_valid`**：
     - `frame_labels/excluded` 反映**当前正在编辑**的掩码。
     - `processing/frame_selection/valid` 与 `source/all/frame_valid` 分别记录运动校正与源提取**生成结果当时**实际使用的有效帧快照。即使事后修改了掩码，旧结果仍与当时的 `frame_valid` 一一对应。
   - **被排除帧的存储值**：
     - `motion_corrected` 在排除帧位置填充 `0`（仅凭像素为 0 不能判断是否为排除帧，需读取 `valid`）。
     - `traces` 与 `traces_raw` 在排除帧位置填充 `NaN`。
     - `spike_csc` 保持完整形状 `(K, T)`，排除帧对应的列为空，需结合 `frame_valid` 区分“排除帧”与“真实零发放”。

4. **空间权重矩阵（`footprints_csc`）索引约定**
   - `footprints_csc` 组属性包含 `format="csc"`、`shape=[H*W, K]`、`d1=H`、`d2=W`、`linear_index_order="C"`。
   - `indices` 采用 C-order（行优先）一维像素下标 `y * W + x`，第 `k` 个神经元的二维空间权重图可通过 `A[:, k].toarray().reshape(H, W)` 直接还原。

5. **筛选状态编码（`source/curation/status`）**

| 编码 (`int8`) | 状态名称 | 说明 |
|---|---|---|
| `0` | `Rejected` | 已拒绝 |
| `1` | `Accepted` | 已接受 |
| `2` | `Uncertain` | 待定（新提取神经元的默认状态） |
| `3` | `Manual` | 手动分类（可在 Inspector 中自定义显示名称，存于根组 `curation.attrs["manual_label"]`） |

6. **事件存储（`events` 组属性）**
   - `reference_camera`：参考活动相机标识。
   - `acquisition`：按事件代码（`D01`、`D02`、`EventA`、`EventB`）组织的字典，每项包含 `tags` 列表与 `records` 记录列表，每条记录为 `[sequence, acquisition_frame, workstation_iso_ms, hardware_us_or_null]`。
   - `analysis`：按 UUID 键组织的自定义分析事件字典，每项包含 `name` 与 `records`（`hardware_us` 固定为 `null`）。

#### Python 直接读取示例

```python
import numpy as np
import scipy.sparse as sp
import zarr

root = zarr.open("path/to/AiroStudio/session.zarr", mode="r")
ch = root["activity/25Hz/cam1"]

# 1. 读取时间轴与帧有效性
t_ms = ch["timestamps/workstation_timestamp"][:]       # datetime64[ms], (T,)
frame_valid = ch["source/all/frame_valid"][:]          # bool, (T,)

# 2. 读取神经元编号、状态与钙信号曲线
cell_ids = ch["source/all/indices"][:]                 # int32, (K,)
status = ch["source/curation/status"][:]               # int8, (K,)  1=Accepted
C = ch["source/all/traces"][:]                         # float32, (K, T), 排除帧为 NaN
C_raw = ch["source/all/traces_raw"][:]                 # float32, (K, T)

# 3. 还原稀疏空间权重矩阵 A，并取第 0 个神经元的 2D 空间图
fp = ch["source/all/footprints_csc"]
H, W = fp.attrs["d1"], fp.attrs["d2"]
A = sp.csc_matrix(
    (fp["data"][:], fp["indices"][:], fp["indptr"][:]),
    shape=tuple(fp.attrs["shape"]),
)
footprint_0 = A[:, 0].toarray().reshape(H, W)

# 4. 筛选全部 Accepted 神经元的曲线
accepted_mask = (status == 1)
accepted_ids = cell_ids[accepted_mask]
accepted_C = C[accepted_mask]
```

---

### 2.4 导出文件 Schema

在 Inspector 中通过 `Export Results` 导出的文件位于目标目录（默认 `AiroStudio/results/<rate_key>/<channel>/`）下的各标签子目录（`accepted/`、`rejected/`、`uncertain/`、`<Manual标签名>/`）中：

| 文件名 | 内容与字段格式 |
|---|---|
| `neuron_{id}.png` | 单个神经元概览图（`2048×1024`，150 DPI）：左上全视野位置、右上以加权质心为中心的局部放大图、底部 `C_raw`（蓝）与 `C`（红）随相对时间曲线（排除帧在图中按 `0.0` 绘制）。 |
| `activities.csv` / `activities_raw.csv` | 去噪信号 `C` / 原始拟合信号 `C_raw` 表格。列顺序：`frame_index,workstation_timestamp,hardware_timestamp_us,analysis_valid,mask,<cell_id_1>,<cell_id_2>,...`。工作站时间格式为 `YYYY-MM-DD-HH-MM-SS-mmm`；`analysis_valid` 与 `mask` 均以 `1` 表示参与分析、`0` 表示被排除；排除帧或非有限信号值留空；数值保留 6 位小数。 |
| `timestamp_provenance.json` | 随 `activities.csv` 一并导出，记录时间轴来源、`parser_version`、`derived`、重采样比率及 `hardware_timestamps_available` 等溯源信息。 |
| `spatial.csv` | 当前标签组内神经元的空间质心表。列顺序：`cell_id,status,x,y`。坐标为 0-based 像素坐标（`x` 向右递增、`y` 向下递增，按空间权重矩阵加权计算，保留 6 位小数）。 |
| `events.csv` | 实验级采集与分析事件汇总表（默认写至 `AiroStudio/results/events.csv`，指定自定义导出目录时写至该目录根下）。列顺序：`source,category_id,category_name,sequence,acquisition_frame,workstation_timestamp,hardware_timestamp_us`。 |

---

## 3. 核心算法概览

AiroStudio 的默认处理管线采用 **Suite2p 运动校正 + PyTorch 加速 CNMF-E 源提取**，全流程在 Python 环境中运行，无需额外商业运行时依赖。

### 3.1 丢帧检测与插值

导入原始采集目录时，软件按帧序号检测内部缺失区间：缺失帧的图像像素通过复制时间上最近的已有帧补齐，对应的工作站时间戳与硬件时间戳采用线性插值估算，并在 `timestamps/interpolated` 中完整标记插值帧位置。

### 3.2 掩码边界隔离的多相重采样

当需要将原始采集帧率转换为目标帧率（默认支持 `10, 15, 20, 25, 30, 40, 50` Hz）时，采用有理比率近似的多相滤波重采样（Polyphase Resampling，Kaiser 窗）。若已设置视频掩码，重采样会按掩码边界自动分段处理，滤波窗口不跨越排除区间与保留区间的交界，防止异常片段的荧光伪影向邻近有效帧扩散。

### 3.3 运动校正（Suite2p）

默认采用 **Suite2p** 图像配准算法：

- 支持先全局刚性配准（Rigid），再按网格分块执行局部非刚性配准（Non-rigid），校正视场内的局部形变与漂移。
- 配准完成后，视场四周因位移产生的无效边缘像素自动以最近有效边缘像素填充，避免在下游源提取阶段引入人工黑边梯度。
- 常用可调参数（均可在 Processor 的 `Processing Parameters...` 中修改并保存至 `config.yaml`）：设备（`cuda` / `cpu`）、批处理帧数（`batch_size`，默认 `100`）、参考帧数（`nimg_init`，默认 `400`）、是否开启非刚性配准（`nonrigid`，默认开启）、分块尺寸（`block_size`，默认 `128×128`）、最大刚性/非刚性位移（`maxregshift` 默认 `0.1`，`maxregshiftNR` 默认 `8` px）、空间/时间平滑参数（`smooth_sigma` 默认 `4.0`，`smooth_sigma_time` 默认 `0.0`）、边缘衰减宽度（`spatial_taper`，默认 `40.0`，需满足 `>= 3 × smooth_sigma`）、坏帧阈值（`th_badframes`，默认 `1.0`）、帧归一化（`norm_frames`，默认开启）、非刚性信噪比阈值（`snr_thresh`，默认 `1.2`）与亚像素精度（`subpixel`，默认 `10`）。

### 3.4 神经元源提取（CNMF-E PyTorch）

默认采用面向单光子显微内窥镜钙成像的 **CNMF-E（Constrained Non-negative Matrix Factorization for microEndoscopic data）** 算法，并针对 AiroStudio 成像系统配置了固定预设参数与 GPU/CPU 加速执行：

- **分块初始化与背景建模**：在局部相关性图与峰噪比（PNR）图基础上提取候选神经元，采用环形（Ring）背景模型分离宽场离焦背景荧光。
- **空间与时间迭代更新**：交替优化神经元空间权重矩阵 $A$ 与时间活动曲线 $C$，结合空间连通性约束与 **OASIS AR(2)** 稀疏去卷积估计神经发放事件 $S$。
- **合并、过滤与排序**：自动合并高度重叠且时间高度相关的重复成分，剔除面积过小、无有效发放或信噪比不达标的假阳性成分，并按信噪比降序排列输出。
- **掩码帧处理说明**：当配置了视频掩码时，运动校正与 CNMF-E 仅对保留帧按原时间顺序拼接计算（因此时间平滑与去卷积在被删片段拼接处可能存在轻微边界效应）；结果写回 Zarr 时会自动还原至原始完整时间轴，排除帧对应位置在视频中填 `0`、在曲线中填 `NaN`。

### 3.5 实时去混合渲染与相关性分析

- **去混合视频渲染（`Demixed Movie`）**：根据空间权重矩阵与去噪活动曲线实时合成彩色 RGB 视频。每个神经元采用黄金比例 HSV 配色方案分配固定颜色，亮度在源提取结束后基于抽样帧的 99.5 分位自动标定并缓存；排除帧显示为全黑。
- **跨相机相关性分析**：在 Inspector 中支持计算任意参考神经元与当前所有已加载活动相机内全部神经元的 **Pearson 相关系数**。跨相机比较时自动按公共时间窗口与最近时间戳对齐，排除帧（`NaN`）自动忽略；候选数据规模较大且 CUDA 可用时自动启用 GPU 加速。

---

## 4. 软硬件环境与参考实验配置

### 4.1 软件与授权环境

| 项目 | 要求说明 |
|---|---|
| **操作系统** | Windows 64 位（当前发布版）；架构兼容 Linux x86-64 |
| **Python 环境** | CPython 3.12（x86-64） |
| **GPU 加速（可选）** | 支持 CUDA 的 NVIDIA 显卡及匹配驱动（发布版随附 PyTorch CUDA 13.2 依赖）；无 GPU 时可在参数中将设备切换为 `cpu` |
| **授权组件** | Virbox 用户工具及已授权的 Virbox 加密狗（请联系管理员获取） |

### 4.2 内存、显存与磁盘自适应说明

- **系统内存**：Suite2p 与 CNMF-E（PyTorch）运行前会按视频尺寸估算所需内存。当估算需求不超过当前可用内存的 **75%** 时，直接在内存中处理以获得更高速度；超出阈值或内存分配失败时，自动切换为临时磁盘内存映射（Memmap）模式，计算结束后自动清理临时文件。
- **GPU 显存**：CNMF-E（PyTorch）在 GPU 上运行时会动态检测当前剩余显存，仅当缓冲区需求不超过剩余显存的 **50%** 时整块驻留，否则自动分批流式计算。
- **临时目录与磁盘预检**：数据转换、重采样及磁盘 Memmap 会提前校验目标盘剩余空间。临时目录按以下优先级选择：
  1. 环境变量 `AIROSTUDIO_TEMP_DIR` 指定的目录（若剩余空间满足需求）；
  2. 系统默认临时目录（若满足需求且保留至少 20 GiB 裕量）；
  3. 自动回退至当前工作区下的结果目录。

### 4.3 参考实验环境配置

以下为开发与日常测试使用的其中一台 Windows 工作站配置（仅作为实际验证过的实验环境参考，并非最低硬件限制）：

| 组件 | 参考实验环境配置 |
|---|---|
| **操作系统** | Microsoft Windows 11 专业版 64 位 |
| **处理器** | 12th Gen Intel Core i7-12700（12 核 20 线程） |
| **内存** | 128 GB |
| **显卡** | NVIDIA GeForce RTX 3090（24 GB 显存，CUDA 13.2） |
| **存储** | 1 TB NVMe SSD（Samsung PM9A1） |
| **软件基线** | Python 3.12.13、PyTorch 2.13.0+cu132、Suite2p 1.1.0、Zarr 3.3.0、napari 0.8.0 |
