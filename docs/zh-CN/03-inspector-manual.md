# 3. Inspector 使用说明书

[English](../en/03-inspector-manual.md) | 简体中文 | [返回主页](../../README.zh-CN.md)

---

## 1. 启动、数据加载与界面布局

### 1.1 启动方式

- **独立窗口启动**：在终端运行 `airostudio inspector`（或 `airostudio-inspector`）。
- **napari 插件启动**：在 napari 菜单栏选择 `Plugins` → `Airo Studio` → `Airo Inspector`。

### 1.2 加载工作区

在右侧 `Data Workspace` 区域输入路径或点击 `Browse`，支持打开以下三种目录路径之一：

1. **实验根目录**（内部包含 `AiroStudio/session.zarr`）；
2. **直接工作区目录**（内部直接包含 `session.zarr`，如 `AiroStudio/` 目录或 CLI `tiff-to-zarr` 生成的工作区）；
3. **`session.zarr` 目录本身**。

> 说明：若目录为只读权限（例如共享只读存储），Inspector 会自动以**只读模式**打开，支持正常浏览与导出结果至其他可写目录；尝试保存标签修改或编辑分析事件时会弹出权限提示。

加载路径后，在右侧 `Frame Group` 下拉菜单选择目标帧率组（如 `25 Hz`），点击 **`Load`** 载入通道与神经元数据。

### 1.3 界面结构

1. **中央 2D 多相机网格画布**：
   - 自动按通道数量排版（1～5 路分别采用 `1×1`、`1×2`、`1×3`、`2×2`、`2×3` 网格；存在行为相机时自动一并载入并缩放对齐显示，5 通道时行为相机固定在右上格）。
   - 以首个包含视频数据的活动通道为主时间轴，其余活动相机与行为相机按工作站时间戳自动匹配最近帧同步播放。
   - 当前激活通道外围显示**青色高亮框**。
   - 底部播放滑块右侧显示相对起点的经过时间（`HH:MM:SS.mmm`，鼠标悬停可查看绝对工作站时间）；当 `Events` 标签页选中某个事件类别时，滑块轨道上方会绘制对应事件的**紫色刻度线**（当前选中事件记录以**橙色加粗刻度**高亮）。
   - 当正在查看 `Motion Corrected Movie` 或 `Demixed Movie` 时，若当前帧被掩码排除或当前结果使用了旧掩码，画布叠层会自动显示提示：
     - `<channel>: excluded from analysis`
     - `<channel>: results use an earlier mask`
2. **右侧停靠面板（`Airo Inspector`）**：自上而下依次为 `Data Workspace`、`Frame Group`、`Active Channel`、`Neuron List` 与 `Changes & Export`。
3. **底部停靠面板（`Inspector Panels`）**：包含 3 个标签页，依次为 `Activity`、`Events` 与 `Neurons`。

![Inspector 主界面总览](../assets/inspector_01_overview.png)

### 1.4 图层切换（`Active Channel`）

在右侧 `Active Channel` 区域可切换当前激活通道与显示图层：

- **`Channel`**：切换当前通道（也可直接点击画布对应通道或在 napari 图层列表中选中）。
- **`Movie`** 下拉菜单提供 5 种视图（依实际已生成数据动态显示）：
  - `Motion Corrected Movie`（默认）：运动校正后的视频；
  - `Raw Movie`：原始视频；
  - `Demixed Movie`：彩色去混合神经元活动视频（未预存磁盘文件时自动按需实时渲染）；
  - `Correlation Image`：局部相关性静态图；
  - `PNR Image`：峰噪比静态图。
- **`Show movie`** / **`Show selected contours`**：分别控制当前通道视频图层与神经元轮廓图层的显示/隐藏。

---

## 2. 神经元浏览与人工筛选（Curation）

### 2.1 选择神经元

可通过以下任意方式切换当前选中的单个神经元：

- **画布双击**：在任意活动相机视口内**双击**某细胞位置，自动定位并选中该位置空间权重最高的神经元（同时自动切换为该通道）；
- **列表点击**：在右侧 `Neuron List` 表格中点击某行；
- **底部滑块**：拖动 `Activity` 标签页上方的神经元滑块逐个浏览。

单选模式下，画布上会以**红色轮廓**标出当前选中神经元。

### 2.2 四类筛选状态与快捷键

`Neuron List` 表格包含 6 列：`ID`、`SNR`、`A`（`Accepted`）、`R`（`Rejected`）、`U`（`Uncertain`）与 `Manual`（或自定义名称）。点击任意列标题可按升序/降序排列（再次点击反向排序）。

| 列标 / 状态 | 标识颜色 | Zarr 编码 | 说明 |
|---|---|---|---|
| `A`（`Accepted`） | 绿色 `✓` | `1` | 确认接受的神经元 |
| `R`（`Rejected`） | 红色 `✕` | `0` | 拒绝/假阳性成分 |
| `U`（`Uncertain`） | 琥珀色 `?` | `2` | 待定（新提取神经元默认状态） |
| `Manual`（可改名） | 紫色 `M` | `3` | 自定义手动分类标签 |

- **点击列内单选标识**：即可更改该神经元的筛选状态。
- **快捷键 `s`**：在单选模式下按键盘 **`s`** 键，可按 `Accepted → Rejected → Uncertain → Manual → Accepted` 顺序循环切换当前选中神经元的状态（开启 `Multi-Neurons Selection` 多选模式时该快捷键暂停）。
- **自定义 `Manual` 标签名**：可在底部 `Neurons` 标签页点击 `Rename Manual Label…` 修改，修改后立即保存至 `session.zarr` 并同步更新列表表头、状态徽章与导出目录名。

![右侧 Active Channel、Neuron List 与 Changes & Export 面板](../assets/inspector_02_curation_panel.png)

### 2.3 重要：暂存修改与即时保存的区别

使用 Inspector 时，请区分以下两类保存机制，避免未保存更改意外丢失：

- **暂存修改（需手动应用）**：在右侧 **`Neuron List`** 表格点击状态标识或按 **`s`** 键所做的修改仅暂存于内存中，对应行会以**琥珀色背景与左侧色条**标示，且 `Changes & Export` 区域会显示 `N change(s) pending`。
  - 点击 **`Apply Changes`** 确认后才真正写入 `session.zarr`（若未点击即直接重新 `Load` 帧率组或关闭窗口，暂存更改将被丢弃）。
  - 执行包含神经元文件的导出前，若仍有未应用的暂存更改，软件会主动弹出确认提示询问是否先应用。
- **即时写入（立即落盘）**：底部 `Neurons` 标签页的 **`Apply Label to All`**、**`Rename Manual Label…`**，以及 `Events` 标签页的全部新建/重命名/记录/删除操作，均在执行时**立即写入** `session.zarr`，无需再点 `Apply Changes`。

---

## 3. 信号曲线检查（`Activity` 标签页）

底部 **`Activity`** 标签页用于检查当前选中神经元的空间形态与时间荧光曲线：

- **顶部信息栏**：显示工具栏（复位、前进/后退、平移、框选放大、保存图片）、当前神经元序号与状态徽章（`ACCEPTED` / `REJECTED` / `UNCERTAIN` / 自定义标签）及快速切换滑块。
- **左侧子图（`Neuron Weight Map`）**：以加权质心为中心自动裁切的神经元局部空间权重图。
- **右侧子图（信号曲线）**：
  - 同时绘制原始拟合曲线 **`C_raw`**（蓝色）与去噪钙信号 **`C`**（红色），横轴为相对时间（秒）。
  - **被掩码帧显示说明**：被视频掩码排除的帧在 `Activity` 波形图及导出的神经元 PNG 中按 **`0.0`** 绘制，以保持视觉连续；底层 `session.zarr`、导出 CSV、多神经元对比图及相关性计算中均保留为 `NaN` 不参与统计。
  - **橙色竖线**为当前视频帧游标，与 napari 主滑块双向同步。
- **常用鼠标交互**：
  - **滚轮 / 触控板滚动**：围绕鼠标所在时间点对横轴进行缩放；保持缩放状态下拖动主滑块时，视窗会自动平移以保持游标居中；同一通道内切换不同神经元时保留当前缩放范围。
  - **左键点击曲线**（在未激活工具栏平移/框选放大模式时）：直接将视频跳转至最接近点击时间的帧（含被排除帧）。

![底部 Activity 标签页](../assets/inspector_03_activity_tab.png)

---

## 4. 实验事件浏览与标注（`Events` 标签页）

底部 **`Events`** 标签页以左右分栏呈现：左侧为当前神经元的波形图（叠加所选事件类别的紫色虚线，支持**左键点击与按住拖动**同步视频帧），右侧为事件管理面板。

### 4.1 事件来源

在右侧顶部下拉框中可切换两类实验级事件（跨相机共享，按原始采集帧号与时间戳自动对齐各相机与重采样帧率组）：

- **`Acquisition`**（只读）：由 Processor 转换或 `Sync Events` 导入的硬件采集事件（`D01`、`D02`、`EventA`、`EventB`），表格包含 `No.`、`Frame`、`Workstation time` 与 `Device time (µs)` 四列。
- **`Analysis`**（可编辑）：用户在分析过程中人工标记的自定义事件，表格隐藏 `Device time (µs)` 列。

### 4.2 人工标注分析事件步骤

1. 将右侧事件来源切换为 **`Analysis`**。
2. 点击 **`New Event`** 输入名称新建事件类别（也可对已有类别点击 **`Rename`** 改名）。
3. 在左侧波形图点击或拖动游标（或拖动 napari 主滑块）定位到目标帧。
4. 点击 **`Record`**，系统自动换算并记录对应的原始采集帧号与毫秒级工作站时间，立即写入 `session.zarr`。
5. 如需删除单条记录，在表格中选中该行后点击 **`Delete Record`**。

> 提示：在右侧事件表中选中某条记录时，napari 主时间滑块上对应的事件刻度会以**橙色加粗**高亮，便于快速定位。

![底部 Events 标签页](../assets/inspector_04_events_tab.png)

---

## 5. 多神经元协同分析与绘图（`Neurons` 标签页）

底部 **`Neurons`** 标签页支持跨多个活动相机收集一组神经元，进行批量打标、相关性搜索与对比绘图。左侧为已选神经元表格（`Cam`、`Neuron` 含颜色标识、`Label`），右侧分为 `Selection`、`Labels` 与 `Plotting` 三个操作区。

### 5.1 收集神经元

- **跨相机画布多选**：点击 **`Multi-Neurons Selection`** 进入多选模式。此时在任意活动相机视口中**单击**细胞即可将其加入左侧列表，画布会以不同颜色的轮廓与白色编号同时标出所有已选神经元。再次点击该按钮（或切换离开 `Neurons` 标签页）退出多选模式并恢复单选轮廓。
- **相关性自动检索**：在单选状态下选中一个参考神经元，点击 **`Find Correlated…`**，在弹窗中输入最小 Pearson 相关系数阈值（默认 `0.80`，范围 `-1.00`～`1.00`）。软件会在后台跨全部已加载活动相机计算相关性，并将参考神经元及所有达标神经元按相关系数降序加入左侧列表。
- **列表维护**：点击 **`Remove Selected`** 移除高亮行，点击 **`Clear`** 清空列表并重置配色。

### 5.2 批量应用标签

在 `Labels` 区域下拉选择目标状态（`Accepted`、`Rejected`、`Uncertain` 或自定义 `Manual` 名称），点击 **`Apply Label to All`**，可将左侧列表中的全部神经元（可跨多路相机）一次性更新并立即保存至 `session.zarr`。

### 5.3 多神经元绘图与事件时间窗（`Setting` & `Plot`）

点击 **`Setting`** 打开 `Plot Settings` 对话框配置绘图选项：

- **`Sort by correlation`**：勾选后可选择方法（`Pearson`）与参考神经元（默认首个已选神经元），绘图时将按与参考神经元的相关性降序排列。
- **`Plot event windows`**：勾选后选择某个 `Acquisition` 或 `Analysis` 事件类别，并设置事件前 **`Before`**（默认 `2.000 s`）与事件后 **`After`**（默认 `2.000 s`）时间窗长度。

配置完成后点击 **`Plot`**，弹出独立的 `Multi-Neuron C Activity`（全时程堆叠模式）或 `Event Windows`（事件时间窗模式）窗口：

- **全时程模式**：按纵轴堆叠绘制各神经元去噪信号 `C`（排除帧处自动断开）。
- **事件时间窗模式**：以**每行一个神经元、每列一次事件发生**的网格展示 `[-Before, +After]` 时间窗内的活动波形，在 `t = 0` 处以紫色虚线标记事件触发时刻。
- **分页浏览**：窗口每页最多显示 **5 个神经元** 和 **4 次事件**；超出时顶部自动显示 `Neuron page` 与 `Event page` 翻页控件，同时支持 Matplotlib 工具栏缩放与图片保存。

![底部 Neurons 标签页与跨相机多选轮廓](../assets/inspector_05_neurons_tab.png)

![Event Windows 多神经元事件时间窗对比图](../assets/inspector_06_event_windows_plot.png)

---

## 6. 结果导出（`Export Results`）

点击右侧 `Changes & Export` 区域的 **`Export Results`** 打开导出对话框（所有勾选框默认未勾选）：

![Export Results 导出设置对话框](../assets/inspector_07_export_dialog.png)

1. **选择标签组（`Labels`）**：按需勾选 `Accepted`、`Rejected`、`Uncertain`、`Manual`（自定义名称以悬浮提示显示）。
2. **选择导出文件类型（`Files`）**：
   - **`Neuron Profile (PNG)`**：为每个选中神经元生成 `neuron_{id}.png` 概览图；
   - **`Activity CSV`**：导出 `activities.csv`（去噪 `C`）、`activities_raw.csv`（原始 `C_raw`）与 `timestamp_provenance.json`；
   - **`Spatial Centroid CSV`**：导出各标签组的 `spatial.csv` 空间质心表；
   - **`Events CSV`**：导出整个实验的全部采集与分析事件至 `events.csv`（即使尚未加载活动相机也可单独勾选导出）。
3. **设置输出目录（`Directory`）**：
   - 默认指向 `AiroStudio/results/<rate_key>/<channel>/`（若仅勾选 `Events CSV`，自动切换至 `AiroStudio/results/`）。
   - `Events CSV` 的实际写入路径会实时预览：使用默认通道目录时写至 `AiroStudio/results/events.csv`，指定自定义目录时直接写至 `<自定义目录>/events.csv`。
4. 点击 **`Export`** 启动后台导出，完成后各标签子目录（`accepted/`、`rejected/`、`uncertain/`、`<Manual标签名>/`）内会按本次勾选的文件类型刷新输出。

各导出文件的精确列名与格式规范请参阅 [1. 软件架构、数据 Schema、算法与硬件环境 — 2.4 导出文件 Schema](01-architecture-schema.md#24-导出文件-schema)。

---

## 7. 常见问题与使用注意

- **画布提示 `results use an earlier mask`**：表示在源提取完成后又在 Processor 中编辑过视频掩码。当前浏览与导出仍使用历史结果对应的 `frame_valid` 快照，不会错位；如需按新掩码重新提取，请在 Processor 中重新运行 `Pipeline`。
- **提示 `Neuron results changed. Reload the frame group before applying labels.`**：表示在 Inspector 打开期间外部进程重新运行了源提取，导致神经元列表发生变化。请先在右侧 `Frame Group` 重新点击 `Load` 加载最新结果后再保存标签。
- **导出作用范围**：神经元相关文件（PNG、Activity CSV、Spatial CSV）仅导出**当前激活通道**的结果；`Events CSV` 始终导出**整个实验**的全部事件。
- **快捷刷新与防误删**：所有视频与轮廓图层在 napari 中均已锁定，不支持在图层列表中手动删除或编辑原始图像像素。
