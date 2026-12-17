# 2. Processor 使用说明书

[English](../en/02-processor-manual.md) | 简体中文 | [返回主页](../../README.zh-CN.md)

---

## 1. 启动与界面布局

### 1.1 启动方式

- **独立窗口启动**：在终端运行 `airostudio processor`（或 `airostudio-processor`）。
- **napari 插件启动**：在 napari 菜单栏选择 `Plugins` → `Airo Studio` → `Airo Processor`。

### 1.2 界面结构

Processor 窗口分为三个主要区域：

1. **中央 2D 预览画布**：
   - 自动以网格方式并排平铺所有已转换的活动相机视频（`raw`）与行为相机视频，并在当前选中通道外围绘制**青色高亮框**。
   - 每个视口显示 `<通道名> · Shared` / `<通道名> · Only` 或 `behavior · Behavior`。
   - 底部原生 **Frame** 滑块对应当前选中活动相机的 0-based 帧索引；其余活动相机与行为视频按工作站时间戳自动匹配最近帧实现同步播放。选中行为视频时仅高亮其视口，不改变当前活动时间轴与掩码编辑对象。
   - 若当前帧已被视频掩码排除，画布叠层会提示 `Excluded from analysis`。
   - 为避免误操作破坏数据映射，预览图层已设为只读锁定状态，且隐藏了 3D 视图、图层删除与新建标注图层等无关控件。
2. **右侧停靠面板（`Airo Processor`）**：包含 7 个纵向功能区，依次为 `Workspace`、`Experiment`、`Channels`、`Raw to Zarr`、`Video Mask`、`Resample` 与 `Pipeline`；运行任务时底部会出现 `Cancel Current Task`（扫描目录时为 `Cancel Scan`）取消按钮。
3. **底部停靠面板（`Airo Processor Info`）**：包含 3 个标签页，依次为 `Time Summary`、`Video Mask` 与 `Processing Log`。

![Processor 主界面总览](../assets/processor_01_overview.png)

---

## 2. 标准操作流程

### 步骤 1：选择实验目录与核查时间摘要

1. 在右侧 `Workspace` 区域输入实验根目录路径，或点击 `Browse` 选择包含原始相机文件夹（`Cam*`、`Behav*`）的目录。
2. 软件会在后台自动扫描目录并在实验根目录下初始化 `AiroStudio/` 工作区（创建 `logs/`、`config.yaml` 与 `experiment.yaml`）。扫描期间如需中断，可点击底部 `Cancel Scan`。
3. 加载完成后：
   - `Experiment` 区域会显示发现的活动相机与行为相机数量，以及已完成 Zarr 转换的通道进度。
   - 切换到底部 `Time Summary` 标签页，核对各通道的帧数（`Frames`）、标称帧率（`Nominal FPS`）、实测帧率（`Measured FPS`）、时长（`Duration`）、首尾时间（`First` / `Last`）、丢帧数（`Gaps`）及当前状态（`Status`）。

![底部 Time Summary 时间摘要表格](../assets/processor_02_time_summary.png)

#### 通道状态说明

右侧 `Channels` 表格会列出全部通道及其状态：

| 状态（`Status`） | 含义 |
|---|---|
| `raw` | 尚未转换为 Zarr |
| `converted` | 已完成 `raw` 转换，尚未运行运动校正或源提取 |
| `motion corrected` | 已完成运动校正 |
| `processed` | 已完成运动校正与源提取 |
| `results need processing` | 已有历史结果，但视频掩码发生变更导致处理状态失效，需重新运行对应阶段 |

- `Channels` 表格首列复选框仅针对**活动相机**提供，默认全选，用于指定参与后续 `Resample` 和 `Pipeline` 的通道。行为相机不参与重采样与算法管线。
- 点击 `Channels` 或 `Time Summary` 中的任意行，或直接点击中央预览画布中的对应视口，均可切换当前激活通道。

---

### 步骤 2：配置处理参数（`Processing Parameters...`）

在右侧 `Experiment` 区域点击 `Processing Parameters...` 打开参数配置对话框。确认修改后点击 `Apply`，参数会自动写入 `AiroStudio/config.yaml`。

![Processing Parameters 参数配置对话框](../assets/processor_03_processing_parameters.png)

对话框包含以下常用配置标签页：

#### 1. `Raw to Zarr`（原始转换参数）

| 界面项 | 默认值 | 说明 |
|---|---|---|
| `Time chunk` | `512` | Zarr 写入时间分片大小（帧数） |
| `Convert input frames to grayscale` | 勾选 | 将输入帧转为灰度图 |
| `Compress Zarr data` | 勾选 | 启用 Blosc 压缩 |
| `Compressor` | `lz4` | 压缩算法（可选 `lz4`、`zstd`、`zlib`、`blosclz`） |
| `Compression level` | `1` | 压缩等级（`0`–`9`） |
| `Shuffle` | `bitshuffle` | 字节重排模式（`bitshuffle`、`shuffle`、`none`） |
| `Read workers` | `Auto` | 并发读线程数（`0` 为自动） |
| `Write workers` | `2` | 并发写线程数 |

#### 2. `Resample`（重采样参数）

| 界面项 | 默认值 | 说明 |
|---|---|---|
| `Time chunk` | `512` | 重采样数据的写入时间分片大小 |
| `Compress resampled Zarr data` | 勾选 | 启用压缩 |
| `Allowed target rates` | `10, 15, 20, 25, 30, 40, 50` | `Resample` 下拉菜单中允许选择的目标帧率列表（逗号分隔正数） |

#### 3. `Motion Correction`（运动校正参数）

默认启用且后端为 `Suite2p`：

| 界面项 | 默认值 | 说明 |
|---|---|---|
| `Enable motion correction` | 勾选 | 是否执行运动校正阶段 |
| `Backend` | `Suite2p` | 运动校正后端 |
| `Torch device` | `cuda` | 计算设备，如 `cuda`、`cuda:0` 或 `cpu` |
| `Batch size` | `100` | 单批配准帧数 |
| `Reference frames` | `400` | 用于构建参考图像的初始帧数 |
| `Use nonrigid registration` | 勾选 | 开启网格分块非刚性配准 |
| `Block size (Y × X)` | `128 × 128` | 非刚性配准分块尺寸（像素） |
| `Max rigid shift` | `0.1` | 刚性配准最大位移占视场边长比例（`0.0`–`1.0`） |
| `Max nonrigid shift (px)` | `8` | 非刚性配准最大允许位移（像素） |
| `XY smoothing sigma` | `4.0` | 空间相位相关高斯平滑标准差 |
| `Time smoothing sigma` | `0.0` | 时间平滑标准差（`0` 表示关闭） |
| `Edge taper width` | `40.0` | 边缘衰减宽度，**必须满足 `>= 3 × XY smoothing sigma`** |
| `Bad-frame threshold` | `1.0` | 坏帧判定阈值 |
| `Normalize frames when estimating shifts` | 勾选 | 估计位移时对帧进行归一化 |
| `Nonrigid SNR threshold` | `1.2` | 非刚性分块位移信噪比阈值 |
| `Subpixel precision` | `10` | 亚像素配准细分数 |

#### 4. `Source Extraction`（源提取参数）

默认启用且后端为 `CNMF-E (PyTorch)`（使用针对成像系统固化的算法预设）：

| 界面项 | 默认值 | 说明 |
|---|---|---|
| `Enable source extraction` | 勾选 | 是否执行源提取阶段 |
| `Backend` | `CNMF-E (PyTorch)` | 源提取后端 |
| `Torch device` | `cuda:0` | 计算设备，如 `cuda:0` 或 `cpu` |

---

### 步骤 3：转换原始数据与同步事件

1. 在右侧 `Raw to Zarr` 区域点击 **`Convert`**。
   - 该操作会将**全部**已发现的活动相机与行为相机转换为 `session.zarr`（不受 `Channels` 复选框筛选影响），并自动补齐丢帧及导入相机目录内的采集事件文件。
   - 若此前已有转换结果，再次点击 `Convert` 会覆盖原有 `raw` 数据，并清除该通道已有的运动校正与源提取结果，同时保留并重新应用现有视频掩码。
   - 转换完成后，中央画布自动加载全部通道的同步预览。
2. 如需在不重跑转换的情况下补导或刷新采集事件文件，可点击 **`Sync Events`**（至少有一个活动通道已转换时可用）。

---

### 步骤 4：编辑视频掩码（`Video Mask`，可选）

若实验中存在剧烈运动伪影、光线干扰或无需参与分析的片段，可通过视频掩码排除这些时间区间；若全部帧均有效，可跳过此步骤。

1. 点击右侧 `Video Mask` 区域的 **`Edit Video Mask`**，或直接切换到窗口底部的 **`Video Mask`** 标签页。
2. 左侧为各活动相机的时间条（同屏最多显示 4 路，超出可滚动）：
   - 点击通道名按钮可切换当前编辑通道；
   - 每个通道旁的下拉框可在 **`Shared`**（共享全局掩码）与 **`Only`**（该通道独立掩码）间切换：
     - 切换为 `Only` 会复制当前共享区间作为独立副本；
     - 切回 `Shared` 会删除独立覆盖并重新跟随共享掩码。
   - 时间条上的颜色含义：**白色竖线**为当前播放位置，**红色色块**为已保存的排除区间，**黄色色块/竖线**为尚未完成的草稿端点。
3. **新增排除区间**：
   - 点击 **`Add Mask`**（按钮变为 `Cancel`），右侧区间表末尾会新增一行空记录；
   - 拖动 napari 原生 **Frame** 滑块至起始帧，点击 **`Set Start Frame`**；
   - 拖动滑块至结束帧，点击 **`Set End Frame`**（起止两帧均包含在排除区间内）。
   - 起止帧顺序合法时自动保存至 `session.zarr`；重叠或首尾相接的区间会自动合并。若需放弃未完成草稿，点击 **`Cancel`**。
4. **修改或删除已有区间**：
   - 在右侧表格（`Start Frame` / `End Frame`）点击某单元格，画面会自动跳转至该帧，时间条上会在区间两端标出红色倒三角；此时拖动滑块并点击 `Set Start Frame` 或 `Set End Frame` 即可即时更新保存。再次点击同一单元格可取消选中。
   - 选中某行后点击 **`Delete Mask`** 会立即删除该区间并保存。

![底部 Video Mask 标签页](../assets/processor_04_video_mask.png)

**注意事项**：
- 存在未完成的新建掩码草稿时，软件会阻止切换通道、切换工作区、运行处理任务或关闭插件（弹窗提示 `Mask In Progress`），请先完成或点击 `Cancel`。
- 保存变更后的掩码会按毫秒级工作站时间同步更新所有活动通道与帧率组的掩码状态，并将受影响通道标记为 `results need processing`（不删除旧结果，等待下次重算）。

---

### 步骤 5：帧率重采样（`Resample`，可选）

如需以低于或不同于原始采集的帧率进行分析：

1. 在右侧 `Channels` 表格中勾选需要重采样的活动通道（需先完成 `Convert`）。
2. 在右侧 `Resample` 区域选择 `Target rate`（如 `10 Hz`），点击 **`Resample`**。
3. 完成后，`Channels` 表格的 `Frame groups` 列及 `Pipeline` 的 `Frame group` 下拉菜单会出现新生成的帧率组。

> 说明：若重采样完成后又修改了视频掩码，下次针对该重采样帧率组运行 `Pipeline` 时，软件会自动检测掩码指纹变化并在处理前自动重建重采样数据，无需手动重跑。

---

### 步骤 6：运行处理流水线（`Pipeline`）

1. 确认右侧 `Channels` 表格中已勾选目标活动通道。
2. 在右侧 `Pipeline` 区域选择目标 `Frame group`（帧率组）。
3. **关于 `Redo` 选项的勾选原则**：
   - 默认不勾选。软件会自动识别未完成的阶段、修改过的视频掩码或变更后的算法参数并按需执行；已完成且参数/掩码一致的阶段会自动跳过。
   - 仅当需要强制覆盖已有完整结果时，才勾选 **`Redo motion correction`**（会联动勾选并强制重跑源提取）或 **`Redo source extraction`**。
4. **`Clear cache after completion`**：默认勾选，在结果完整写入 `session.zarr` 后自动清理中间交换文件，保留 Inspector 导出目录。
5. 点击 **`Run Pipeline`** 开始处理。各选中通道按顺序依次执行运动校正与源提取。

![右侧 Pipeline 控制区与底部 Processing Log](../assets/processor_05_pipeline_log.png)

#### 进度查看、日志与取消任务

- 处理期间，实时进度与子进程输出会带时间戳显示在底部 **`Processing Log`** 标签页，并同步写入 `AiroStudio/logs/YYYYMMDD_HHMMSS.log`。
- 如需中止当前正在进行的转换、重采样或流水线任务，请点击右侧面板底部的 **`Cancel Current Task`** 等待安全停止，不要直接强杀主窗口进程。

---

## 3. 命令行批处理参考（CLI）

除图形界面外，`airostudio` 提供面向批处理脚本和单文件 TIFF 导入的命令行子命令（均支持 `--help` 查看完整参数）：

### 3.1 原始目录转 Zarr

```bash
# 默认输出至 <experiment>/AiroStudio
airostudio raw-to-zarr --experiment /path/to/exp01

# 指定输出工作区，并按需选择通道或跳过行为相机
airostudio raw-to-zarr --experiment /path/to/exp01 --workspace /path/to/out_exp01 --channels cam1 --skip-behavior
```

### 3.2 单个灰度 TIFF 文件导入 Zarr

适用于非标准相机目录结构的单个多页灰度 TIFF 文件（`uint16` 或 `int16`，维度 `TYX` / `YX`）：

```bash
airostudio tiff-to-zarr \
  --input /path/to/movie.tiff \
  --frame-rate 25 \
  --channel cam1 \
  --workspace /path/to/out_exp02
```

- 可选 `--start-time YYYY-MM-DDTHH:MM:SS` 指定本地起始时间（不指定时从相对零点生成时间轴）。
- 导入后的工作区可直接用于后续 CLI 处理或直接在 Inspector 中打开。
- 若目标通道已存在数据，需显式添加 `--overwrite` 才会覆盖。

### 3.3 运行运动校正、源提取或完整流水线

```bash
# 仅运行运动校正（Suite2p）
airostudio correct-motion --workspace /path/to/out_exp02 --frame-rate 25 --channels cam1 --backend suite2p --device cuda

# 仅运行源提取（CNMF-E PyTorch；需先有匹配当前掩码的 motion_corrected 数据）
airostudio extract-source --workspace /path/to/out_exp02 --frame-rate 25 --channels cam1 --backend cnmfe_torch --device cuda:0

# 依次运行运动校正 + 源提取
airostudio run-pipeline --workspace /path/to/out_exp02 --frame-rate 25 --channels cam1 --motion-device cuda --source-device cuda:0
```

- 命令行显式传入的参数优先级高于 `--config` 或工作区 `config.yaml`。
- 无 GPU 环境可将 `--device` / `--motion-device` / `--source-device` 设为 `cpu`。
- CLI 处理日志写入 `<workspace>/logs/cli-pipeline.log`。

---

## 4. 常见提示与故障排查

| 提示/现象 | 原因 | 处理方式 |
|---|---|---|
| `Mask In Progress` | 存在尚未设置完起止帧的新建掩码草稿 | 在 `Video Mask` 中补全起止帧保存，或点击 `Cancel` 取消草稿 |
| `Invalid Mask` | 结束帧早于起始帧，或所选共享区间在当前通道无帧 | 重新设置合法的起止帧顺序，或切换到包含该时间段的通道编辑 |
| `Invalid Parameters`（`Edge taper width`） | Suite2p 边缘衰减宽度小于 `3 × XY smoothing sigma` | 增大 `Edge taper width` 或减小 `XY smoothing sigma` |
| `Conversion Required` / `Frame Group Required` | 所选通道尚未转换或目标帧率组缺少 `raw` 数据 | 先点击 `Convert` 或针对勾选通道执行 `Resample` |
| 通道状态显示 `results need processing` | 保存了变更后的视频掩码，既有结果与当前掩码不一致 | 直接点击 `Run Pipeline` 自动重算受影响阶段 |
| CUDA 初始化失败或显存错误 | GPU 驱动/CUDA 环境异常或显存被其他进程占用 | 运行 `airostudio doctor` 核查 CUDA 状态，或在 `Processing Parameters...` 中将设备改为 `cpu` |
| 提示全部帧被排除 | 当前通道的所有帧都被 `Video Mask` 覆盖 | 打开 `Video Mask` 删除或缩短排除区间后再运行 |
| 授权错误弹窗或非零退出码 | 未插 Virbox 加密狗、服务未运行、许可过期或系统时间异常 | 检查加密狗连接与 Virbox 用户工具状态，运行 `airostudio doctor` 并联系管理员 |
| 任务异常中止 | 子进程计算发生错误 | 查看底部 `Processing Log` 及 `AiroStudio/logs/` 下完整日志文件定位原因 |
