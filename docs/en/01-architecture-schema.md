# 1. Software Architecture, Data Schema, Algorithms, and Hardware

English | [简体中文](../zh-CN/01-architecture-schema.md) | [Back to README](../../README.md)

---

## 1. Software Architecture and Design Characteristics

AiroStudio separates interactive viewing, task orchestration, numerical computation, and persistent storage into distinct layers:

```mermaid
flowchart TB
    UI["Interaction Layer<br/>Airo Processor (GUI) · Airo Inspector (GUI) · airostudio (CLI)"]
    Ctrl["Workspace & Orchestration Layer<br/>Experiment Discovery · Config Management · Async Preview · Task Cancellation"]
    Iso["Isolated Compute Process<br/>Decouples GUI from GPU/Compute Runtime · Crash Isolation & Logging"]
    Algo["Core Algorithm Layer<br/>Drop Interpolation · Mask-Isolated Resampling · Suite2p · CNMF-E (PyTorch) · Correlation"]
    Store[("Storage Layer<br/>Native Zarr v3 (session.zarr) · Sharded Chunk Compression · Cross-Process Metadata Lock")]

    UI --> Ctrl
    Ctrl --> Iso
    Ctrl <--> Store
    Iso --> Algo
    Algo <--> Store
```

For daily experimental and analysis workflows, this design provides five key properties:

1. **GUI and Compute Process Isolation**: Motion correction and source extraction execute in a dedicated child process separate from napari's graphical runtime. This avoids native conflicts between GPU compute libraries and OpenGL rendering, and ensures a compute error or out-of-memory failure is reported in the log without crashing the main window.
2. **Hierarchical Zarr v3 Storage and Responsive Playback**: All camera channels, frame-rate groups, and derived outputs reside in a single native Zarr v3 store. Movie arrays use large write shards paired with small temporal read chunks for fast sequential writes and low-latency random scrubbing. Bounded chunk caches and asynchronous prefetching support time-synchronized multi-camera playback without duplicating movies on disk.
3. **Traceable State and Incremental Reruns**: Every processing stage records its parameter fingerprint, video-mask snapshot, and completion status. Valid completed stages are skipped automatically; editing a video mask or changing parameters invalidates only affected downstream flags while preserving prior results until recomputed.
4. **Cross-Process Metadata Protection**: Store metadata updates are serialized through a sibling lock file compatible with both Windows and Linux locking semantics, preventing concurrent reads or writes from corrupting metadata.
5. **Adaptive Resource Management**: Before running heavy stages, AiroStudio checks available system RAM, GPU VRAM, and disk space. Data stays in RAM when within budget and falls back automatically to temporary disk memory maps (memmap) or chunked GPU streaming when larger than available memory.

---

## 2. Data Schema

This section documents the raw input conventions, workspace directory layout, `session.zarr` (Schema v3) hierarchy, and exported file formats so users can read datasets directly in Python or MATLAB.

### 2.1 Raw Acquisition Directory and Naming Conventions

When Processor scans an experiment root folder, it inspects direct child directories using the rules below (unrelated `.txt` files and `FramePara.ini` are ignored):

#### Camera Folders and Frame Filenames

| Role | Folder Naming Pattern (case-insensitive) | Channel ID | Frame Filename Pattern | Frame Rate Determination |
|---|---|---|---|---|
| **Activity** | `Cam<id>_YYYY_MM_DD-HH_MM_SS[_<suffix>]` | `cam<id>` (lowercase, e.g., `cam1`) | `<index>_HH_MM_SS_mmm[-<hw_us>].tif[f]` | Measured rate rounded to nearest supported capture rate: `10, 15, 20, 25, 30, 40, 50` Hz |
| **Behavior** | `BehavYYYY_MM_DD-HH_MM_SS` | `behavior` | `<index>_HH_MM_SS_mmm.jp[e]g` | Measured rate retained as-is |

- **Timestamp Rules**: `HH_MM_SS_mmm` represents naive local workstation time at millisecond precision. The calendar date comes from the folder name; if frame time-of-day jumps backward by more than 12 hours relative to the start or previous frame, it is treated as a midnight rollover (`+1 day`).
- **Hardware Timestamps (Optional)**: The trailing `-<hw_us>` field on activity frames stores strictly increasing integer microseconds since device boot. Presence must be consistent within a camera folder (all present or all absent); when absent, workstation timestamps are used.

#### Acquisition Event Files

Activity camera folders may contain event text files matching:

- `D01.txt`, `D02.txt`
- `EventA-<tag>.txt`, `EventB-<tag>.txt` (`<tag>` is a custom label)

Each line follows:

```text
<sequence>_<frame_index>_YYYY-MM-DD_HH:MM:SS.mmm-<hardware_us>.000000
```

When multiple cameras are recorded, events are aligned to the reference camera (`cam1` if present, otherwise the first activity camera alphabetically) and deduplicated.

---

### 2.2 Workspace Directory Layout

Selecting an experiment root in Processor creates an `AiroStudio/` folder inside it (CLI single-TIFF import accepts any target workspace path):

```text
<experiment_root>/
├── Cam1_YYYY_MM_DD-HH_MM_SS/       # Raw activity TIFFs and optional event TXTs
├── Cam2_YYYY_MM_DD-HH_MM_SS/
├── BehavYYYY_MM_DD-HH_MM_SS/       # Raw behavior JPEGs
└── AiroStudio/                     # Workspace root
    ├── config.yaml                 # Processing parameters
    ├── experiment.yaml             # Discovered channel metadata and provenance
    ├── session.zarr/               # Native Zarr v3 data store
    ├── .session.zarr.lock          # Cross-process metadata lock file
    ├── logs/                       # GUI session logs (YYYYMMDD_HHMMSS.log) and CLI logs
    └── results/                    # Exported results and metrics
        ├── events.csv              # Default experiment-wide events export
        └── <rate_key>/             # e.g., 25Hz, 10Hz
            └── <channel>/          # e.g., cam1
                ├── accepted/       # Accepted neuron exports
                ├── rejected/       # Rejected neuron exports
                ├── uncertain/      # Uncertain neuron exports
                └── <Manual>/       # Manual (or renamed label) neuron exports
```

---

### 2.3 Complete `session.zarr` Structure (Schema v3)

`session.zarr` is a native **Zarr v3** (`zarr_format = 3`) store with root attributes:

- `schema_name`: `"AiroStudio"`
- `schema_version`: `3`

#### Hierarchy

```text
session.zarr/
├── activity/
│   └── <rate_key>/                         # e.g., "25Hz", "10Hz" (attrs: frame_rate)
│       └── <channel>/                      # e.g., "cam1" (attrs: source_folder, processing_state, interpolation?)
│           ├── raw                         # (T, H, W) uint16 / int16 / uint8
│           ├── motion_corrected            # (T, H, W) int16
│           ├── demixed                     # (T, H, W, 3) uint8 (optional; virtualized on demand by default)
│           ├── timestamps/
│           │   ├── frame_index             # (T,) int32
│           │   ├── source_frame_index      # (T,) int32
│           │   ├── interpolated            # (T,) bool
│           │   ├── workstation_timestamp   # (T,) datetime64[ms]
│           │   ├── hardware_timestamp      # (T,) int64 (microseconds, optional)
│           │   └── source_position         # (T,) float64 (present on resampled groups only)
│           ├── frame_labels/
│           │   └── excluded                # (T,) bool, current editable video mask
│           ├── processing/
│           │   └── frame_selection/        # Frame selection snapshot used by motion correction
│           │       ├── selected_indices    # (T_valid,) int64
│           │       └── valid               # (T,) bool
│           └── source/
│               ├── all/                    # Source extraction results (attrs: complete, selection_hash, backend, ...)
│               │   ├── frame_valid         # (T,) bool, frame validity for this source result
│               │   ├── indices             # (K,) int32, 1-based cell IDs sorted by descending SNR
│               │   ├── orig_idx            # (K,) int32, pre-sorting cell IDs (optional)
│               │   ├── traces              # (K, T) float32, denoised calcium traces C (NaN on excluded frames)
│               │   ├── traces_raw          # (K, T) float32, raw fitted traces C_raw (NaN on excluded frames)
│               │   ├── snr                 # (K,) float32, signal-to-noise ratio
│               │   ├── r_values            # (K,) float32 (reserved, currently NaN)
│               │   ├── cnn_preds           # (K,) float32 (reserved, currently NaN)
│               │   ├── footprints_csc/     # Spatial footprint matrix A (sparse CSC, shape [H*W, K])
│               │   │   ├── data            # (nnz_A,) float32
│               │   │   ├── indices         # (nnz_A,) int64 (C-order row-major pixel index y*W + x)
│               │   │   └── indptr          # (K+1,) int64
│               │   └── spike_csc/          # Deconvolved spikes S (sparse CSC, shape [K, T], optional)
│               │       ├── data            # (nnz_S,) float32
│               │       ├── indices         # (nnz_S,) int64
│               │       └── indptr          # (T+1,) int64
│               ├── curation/
│               │   └── status              # (K,) int8, manual curation status codes
│               ├── correlation_image       # (H, W) float32, local correlation map (optional)
│               └── pnr_image               # (H, W) float32, peak-to-noise ratio map (optional)
├── behavior/                               # attrs: role="behavior", frame_rate, source_folder
│   ├── raw                                 # (T_b, H_b, W_b[, 3]) uint8
│   └── timestamps/                         # Same schema as activity/timestamps without hardware_timestamp
├── time_mask/
│   ├── shared/                             # attrs: intervals_ms, time_basis, bounds
│   └── overrides/
│       └── <channel>/                      # Independent per-channel intervals (inherits shared when absent)
├── events/                                 # attrs: reference_camera, acquisition, analysis
└── curation/                               # attrs: manual_label (custom display name for status code 3)
```

#### Key Arrays and Metadata Details

1. **Sharding, Chunking, and Compression**
   - Movie arrays (`raw`, `motion_corrected`, `demixed`) write aligned to Zarr v3 **shards** of `chunk_size_t = 512` frames by default, with inner read **chunks** automatically sized to at most `16` frames and `10 MiB` (evenly dividing the shard) for fast interactive seeking.
   - Default compression: `raw_to_zarr` and `tiff-to-zarr` use Blosc `lz4` (level `1`) with `bitshuffle`; `resample` uses `zstd` (level `5`) with `bitshuffle`; `motion_corrected` inherits the compressor of `raw`.

2. **Processing State and Validity Flags**
   - Each activity channel group stores `processing_state: {"motion_correction": bool, "source_extraction": bool}`.
   - Result arrays and groups store `complete`, `selection_hash`, `backend`, and `backend_params_hash`. Downstream consumers should verify `complete == True`.

3. **Video Mask (`time_mask`) and Frame Validity Semantics**
   - Excluded intervals are stored in `intervals_ms` under `time_mask/shared` or `time_mask/overrides/<channel>` as `[[start_ms, stop_ms], ...]`, representing **half-open `[start, stop)`** absolute workstation timestamps in milliseconds.
   - Channels without an entry under `overrides/` follow `shared`; an empty override list retains all frames for that channel.
   - **`frame_labels/excluded` vs. `frame_valid`**:
     - `frame_labels/excluded` represents the **currently edited** mask.
     - `processing/frame_selection/valid` and `source/all/frame_valid` preserve the exact frame selection snapshot used when those results were computed. Editing the mask later does not invalidate the correspondence between stored results and their saved validity arrays.
   - **Stored values on excluded frames**:
     - `motion_corrected` fills excluded frames with `0` (zero pixels alone do not denote exclusion; always check `valid`).
     - `traces` and `traces_raw` fill excluded samples with `NaN`.
     - `spike_csc` retains full `(K, T)` shape with empty columns on excluded frames; check `frame_valid` to distinguish excluded frames from genuine zero activity.

4. **Spatial Footprint Matrix (`footprints_csc`) Indexing**
   - Group attributes include `format="csc"`, `shape=[H*W, K]`, `d1=H`, `d2=W`, and `linear_index_order="C"`.
   - `indices` uses C-order (row-major) flattened pixel indices `y * W + x`. The 2D footprint of neuron `k` is reconstructed directly via `A[:, k].toarray().reshape(H, W)`.

5. **Curation Status Codes (`source/curation/status`)**

| Code (`int8`) | Status Name | Description |
|---|---|---|
| `0` | `Rejected` | Rejected component |
| `1` | `Accepted` | Accepted neuron |
| `2` | `Uncertain` | Uncertain (default status for newly extracted neurons) |
| `3` | `Manual` | Custom manual label (display name stored in root `curation.attrs["manual_label"]`) |

6. **Events Storage (`events` Group Attributes)**
   - `reference_camera`: Reference activity channel ID.
   - `acquisition`: Mapping by event code (`D01`, `D02`, `EventA`, `EventB`), each containing `tags` and `records` formatted as `[sequence, acquisition_frame, workstation_iso_ms, hardware_us_or_null]`.
   - `analysis`: Mapping by UUID key, each containing `name` and `records` (`hardware_us` is always `null`).

#### Minimal Python Read Example

```python
import numpy as np
import scipy.sparse as sp
import zarr

root = zarr.open("path/to/AiroStudio/session.zarr", mode="r")
ch = root["activity/25Hz/cam1"]

# 1. Read timestamps and frame validity
t_ms = ch["timestamps/workstation_timestamp"][:]       # datetime64[ms], (T,)
frame_valid = ch["source/all/frame_valid"][:]          # bool, (T,)

# 2. Read neuron IDs, curation status, and calcium traces
cell_ids = ch["source/all/indices"][:]                 # int32, (K,)
status = ch["source/curation/status"][:]               # int8, (K,)  1=Accepted
C = ch["source/all/traces"][:]                         # float32, (K, T), NaN on excluded frames
C_raw = ch["source/all/traces_raw"][:]                 # float32, (K, T)

# 3. Reconstruct sparse spatial footprints A and extract 2D map for neuron 0
fp = ch["source/all/footprints_csc"]
H, W = fp.attrs["d1"], fp.attrs["d2"]
A = sp.csc_matrix(
    (fp["data"][:], fp["indices"][:], fp["indptr"][:]),
    shape=tuple(fp.attrs["shape"]),
)
footprint_0 = A[:, 0].toarray().reshape(H, W)

# 4. Select traces for all Accepted neurons
accepted_mask = (status == 1)
accepted_ids = cell_ids[accepted_mask]
accepted_C = C[accepted_mask]
```

---

### 2.4 Exported File Schema

Files exported from Inspector via `Export Results` are placed into status subfolders (`accepted/`, `rejected/`, `uncertain/`, `<Manual label>/`) inside the chosen directory (default `AiroStudio/results/<rate_key>/<channel>/`):

| Filename | Contents and Column Specification |
|---|---|
| `neuron_{id}.png` | Neuron summary image (`2048×1024`, 150 DPI): full field of view (top-left), local crop centered on the weighted centroid (top-right), and `C_raw` (blue) / `C` (red) traces vs. relative time (bottom; excluded frames drawn as `0.0`). |
| `activities.csv` / `activities_raw.csv` | Denoised `C` / raw fitted `C_raw` trace tables. Columns: `frame_index,workstation_timestamp,hardware_timestamp_us,analysis_valid,mask,<cell_id_1>,<cell_id_2>,...`. Workstation timestamp uses `YYYY-MM-DD-HH-MM-SS-mmm`; both `analysis_valid` and `mask` use `1` (used) and `0` (excluded); excluded/non-finite cells are left blank; numeric values are formatted to 6 decimal places. |
| `timestamp_provenance.json` | Written alongside `activities.csv`; stores timestamp source metadata, `parser_version`, `derived`, resampling ratio, and `hardware_timestamps_available`. |
| `spatial.csv` | Spatial centroids for neurons in that status group. Columns: `cell_id,status,x,y`. Zero-based pixel coordinates (`x` increases right, `y` increases down), computed as footprint-weighted centroids to 6 decimal places. |
| `events.csv` | Experiment-wide acquisition and analysis events (defaults to `AiroStudio/results/events.csv`, or `<custom_dir>/events.csv` when a custom directory is selected). Columns: `source,category_id,category_name,sequence,acquisition_frame,workstation_timestamp,hardware_timestamp_us`. |

---

## 3. Core Algorithms Overview

AiroStudio's default pipeline combines **Suite2p motion correction** with **PyTorch-accelerated CNMF-E source extraction**, running entirely in Python without external commercial runtimes.

### 3.1 Dropped-Frame Detection and Interpolation

During raw acquisition import, internal gaps in frame indices are detected automatically. Missing frames are filled by copying the nearest available frame in time, while missing workstation and hardware timestamps are linearly interpolated and flagged in `timestamps/interpolated`.

### 3.2 Mask-Isolated Polyphase Resampling

Converting recordings to a different target frame rate (default allowed rates: `10, 15, 20, 25, 30, 40, 50` Hz) uses rational-ratio polyphase filtering with a Kaiser window. When a video mask is present, filtering is segmented strictly at mask boundaries so excluded artifacts cannot bleed into adjacent retained frames.

### 3.3 Motion Correction (Suite2p)

Motion correction uses **Suite2p** registration:

- Performs global rigid registration followed by optional block-wise non-rigid registration to correct local field distortion and drift.
- Invalid border pixels introduced by frame shifts are filled using the nearest valid edge pixels to prevent artificial black borders in downstream source extraction.
- Configurable parameters (editable in Processor's `Processing Parameters...` and saved to `config.yaml`): compute device (`cuda` / `cpu`), `batch_size` (`100`), `nimg_init` (`400`), `nonrigid` (`true`), `block_size` (`128×128`), `maxregshift` (`0.1`), `maxregshiftNR` (`8` px), `smooth_sigma` (`4.0`), `smooth_sigma_time` (`0.0`), `spatial_taper` (`40.0`, must satisfy `>= 3 × smooth_sigma`), `th_badframes` (`1.0`), `norm_frames` (`true`), `snr_thresh` (`1.2`), and `subpixel` (`10`).

### 3.4 Source Extraction (CNMF-E PyTorch)

Source extraction uses **CNMF-E (Constrained Non-negative Matrix Factorization for microEndoscopic data)** designed for one-photon microendoscopic calcium imaging, configured with fixed presets tuned for the acquisition system and accelerated on GPU or CPU:

- **Patch Initialization and Background Modeling**: Identifies candidate cells from local correlation and peak-to-noise ratio (PNR) maps and separates out-of-focus background fluorescence via a ring background model.
- **Alternating Spatial/Temporal Updates**: Iteratively refines spatial footprints $A$ and temporal traces $C$ with spatial connectivity constraints and **OASIS AR(2)** sparse spike deconvolution ($S$).
- **Merging, Filtering, and Ordering**: Merges overlapping correlated components, removes false positives based on footprint size, spike presence, and signal-to-noise criteria, and orders outputs by descending SNR.
- **Masked-Frame Semantics**: Motion correction and CNMF-E receive retained frames concatenated in original order (boundary effects from temporal filtering or deconvolution may occur across excised gaps). Outputs are re-expanded onto the complete original timeline, filling excluded movie frames with `0` and excluded trace samples with `NaN`.

### 3.5 Virtual Demixed Rendering and Correlation Analysis

- **Demixed Video (`Demixed Movie`)**: Synthesizes RGB activity video on demand from spatial footprints and denoised traces using a deterministic golden-ratio HSV color palette. Brightness scaling is calibrated at the 99.5th percentile over sampled valid frames and cached after source extraction; excluded frames render as black.
- **Cross-Camera Correlation**: Inspector computes pairwise **Pearson correlation** between a selected reference neuron and all neurons across loaded activity cameras, aligning cross-camera timelines on their overlapping window via nearest timestamps while ignoring excluded (`NaN`) samples. Large batches automatically offload to CUDA when available.

---

## 4. Hardware and Reference Test Configuration

### 4.1 Software and License Environment

| Item | Requirement |
|---|---|
| **Operating System** | Windows 64-bit (current release); architecture compatible with Linux x86-64 |
| **Python** | CPython 3.12 (x86-64) |
| **GPU Acceleration (Optional)** | CUDA-capable NVIDIA GPU and compatible driver (release bundles PyTorch CUDA 13.2 dependency); `cpu` device can be selected when no GPU is present |
| **Licensing** | Virbox User Tools and an authorized Virbox hardware user lock (contact administrator) |

### 4.2 Adaptive RAM, VRAM, and Disk Behavior

- **System RAM**: Before running Suite2p or CNMF-E (PyTorch), AiroStudio estimates memory needs from movie dimensions. If estimated usage fits within **75%** of currently available RAM, processing runs in memory; otherwise (or on allocation failure), it falls back automatically to temporary disk memmap storage and removes temporary files upon completion.
- **GPU VRAM**: CNMF-E (PyTorch) checks free VRAM dynamically and keeps full patch buffers on GPU only when they fit within **50%** of free VRAM, streaming in smaller temporal batches otherwise.
- **Scratch Directory and Disk Checks**: Conversion, resampling, and memmap fallback check available disk space beforehand. Scratch storage is chosen in the following priority order:
  1. `AIROSTUDIO_TEMP_DIR` environment variable (if sufficient free space exists);
  2. System temp directory (if sufficient space plus at least 20 GiB reserve exists);
  3. Fallback to the workspace results directory.

### 4.3 Reference Test Configuration

The table below lists one of the Windows workstations used during development and validation. It serves as a reference test environment rather than a strict minimum specification:

| Component | Reference Test Configuration |
|---|---|
| **Operating System** | Microsoft Windows 11 Pro 64-bit |
| **CPU** | 12th Gen Intel Core i7-12700 (12 cores / 20 threads) |
| **Memory** | 128 GB RAM |
| **GPU** | NVIDIA GeForce RTX 3090 (24 GB VRAM, CUDA 13.2) |
| **Storage** | 1 TB NVMe SSD (Samsung PM9A1) |
| **Software Baseline** | Python 3.12.13, PyTorch 2.13.0+cu132, Suite2p 1.1.0, Zarr 3.3.0, napari 0.8.0 |
