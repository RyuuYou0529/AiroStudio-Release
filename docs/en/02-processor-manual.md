# 2. Processor User Manual

English | [简体中文](../zh-CN/02-processor-manual.md) | [Back to README](../../README.md)

---

## 1. Launch and Interface Layout

### 1.1 Launching Processor

- **Standalone Window**: Run `airostudio processor` (or `airostudio-processor`) in a terminal.
- **napari Plugin**: Select `Plugins` → `Airo Studio` → `Airo Processor` from the napari menu bar.

### 1.2 Window Layout

The Processor interface is divided into three main areas:

1. **Central 2D Preview Canvas**:
   - Automatically tiles all converted activity movies (`raw`) and the behavior movie side by side, drawing a **cyan highlight border** around the currently selected channel.
   - Each viewport label displays `<channel> · Shared`, `<channel> · Only`, or `behavior · Behavior`.
   - The native **Frame** slider at the bottom tracks the zero-based frame index of the active activity channel; other activity channels and the behavior video follow the nearest matching workstation timestamp. Selecting the behavior viewport highlights it without changing the active activity timeline or mask scope.
   - When the current frame is excluded by the video mask, the canvas overlay displays `Excluded from analysis`.
   - Preview layers are locked as read-only, and irrelevant napari controls (3D view, layer deletion, new annotation layers) are hidden to prevent accidental changes.
2. **Right Dock (`Airo Processor`)**: Contains 7 vertical sections—`Workspace`, `Experiment`, `Channels`, `Raw to Zarr`, `Video Mask`, `Resample`, and `Pipeline`—plus a `Cancel Current Task` button (or `Cancel Scan` during directory scanning) at the bottom while a task is running.
3. **Bottom Dock (`Airo Processor Info`)**: Contains 3 tabs—`Time Summary`, `Video Mask`, and `Processing Log`.

![Processor main window overview](../assets/processor_01_overview.png)

---

## 2. Standard Workflow

### Step 1: Select Experiment Folder and Review Time Summary

1. Enter the experiment root directory in the right-dock `Workspace` field, or click `Browse` to select the folder containing raw camera subfolders (`Cam*`, `Behav*`).
2. Processor scans the directory in the background and initializes `AiroStudio/` inside the experiment root (creating `logs/`, `config.yaml`, and `experiment.yaml`). Click `Cancel Scan` if you need to abort discovery.
3. Once loaded:
   - The `Experiment` summary shows the number of discovered activity and behavior cameras and how many channels are converted to Zarr.
   - Open the bottom `Time Summary` tab to inspect frame counts (`Frames`), nominal and measured rates (`Nominal FPS` / `Measured FPS`), `Duration`, `First` / `Last` timestamps, dropped frames (`Gaps`), and `Status`.

![Bottom Time Summary table](../assets/processor_02_time_summary.png)

#### Channel Status Reference

| `Status` | Meaning |
|---|---|
| `raw` | Not yet converted to Zarr |
| `converted` | `raw` dataset converted; motion correction and source extraction not yet run |
| `motion corrected` | Motion correction completed |
| `processed` | Motion correction and source extraction completed |
| `results need processing` | Prior results exist, but a video mask change invalidated processing flags; rerun needed |

- The checkbox in column 1 of `Channels` applies to **activity cameras only** (checked by default) and selects which channels participate in `Resample` and `Pipeline`. Behavior video does not enter resampling or the activity pipeline.
- Click any row in `Channels` or `Time Summary`, or click a viewport on the central canvas, to switch the active channel.

---

### Step 2: Configure Processing Parameters (`Processing Parameters...`)

Click `Processing Parameters...` under `Experiment` to open the parameter dialog. Click `Apply` to save changes atomically to `AiroStudio/config.yaml`.

![Processing Parameters dialog](../assets/processor_03_processing_parameters.png)

Commonly used parameter tabs:

#### 1. `Raw to Zarr`

| Field | Default | Description |
|---|---|---|
| `Time chunk` | `512` | Zarr write shard size in frames |
| `Convert input frames to grayscale` | Checked | Convert input frames to grayscale |
| `Compress Zarr data` | Checked | Enable Blosc compression |
| `Compressor` | `lz4` | Compression codec (`lz4`, `zstd`, `zlib`, `blosclz`) |
| `Compression level` | `1` | Compression level (`0`–`9`) |
| `Shuffle` | `bitshuffle` | Byte/bit shuffle mode (`bitshuffle`, `shuffle`, `none`) |
| `Read workers` | `Auto` | Concurrent read threads (`0` = automatic) |
| `Write workers` | `2` | Concurrent write threads |

#### 2. `Resample`

| Field | Default | Description |
|---|---|---|
| `Time chunk` | `512` | Write shard size for resampled arrays |
| `Compress resampled Zarr data` | Checked | Enable compression |
| `Allowed target rates` | `10, 15, 20, 25, 30, 40, 50` | Comma-separated positive frame rates shown in the `Resample` dropdown |

#### 3. `Motion Correction`

Enabled by default using `Suite2p`:

| Field | Default | Description |
|---|---|---|
| `Enable motion correction` | Checked | Run motion correction stage |
| `Backend` | `Suite2p` | Motion correction backend |
| `Torch device` | `cuda` | Compute device (`cuda`, `cuda:0`, or `cpu`) |
| `Batch size` | `100` | Frames registered per batch |
| `Reference frames` | `400` | Initial frames used to build the reference image |
| `Use nonrigid registration` | Checked | Enable block-wise non-rigid registration |
| `Block size (Y × X)` | `128 × 128` | Non-rigid block size in pixels |
| `Max rigid shift` | `0.1` | Maximum rigid shift as a fraction of FOV (`0.0`–`1.0`) |
| `Max nonrigid shift (px)` | `8` | Maximum non-rigid shift in pixels |
| `XY smoothing sigma` | `4.0` | Spatial phase-correlation Gaussian smoothing sigma |
| `Time smoothing sigma` | `0.0` | Temporal smoothing sigma (`0` disables) |
| `Edge taper width` | `40.0` | Edge taper width; **must satisfy `>= 3 × XY smoothing sigma`** |
| `Bad-frame threshold` | `1.0` | Threshold for bad-frame detection |
| `Normalize frames when estimating shifts` | Checked | Normalize frames before estimating shifts |
| `Nonrigid SNR threshold` | `1.2` | SNR threshold for non-rigid block shifts |
| `Subpixel precision` | `10` | Subpixel registration upsampling factor |

#### 4. `Source Extraction`

Enabled by default using `CNMF-E (PyTorch)` with fixed system presets:

| Field | Default | Description |
|---|---|---|
| `Enable source extraction` | Checked | Run source extraction stage |
| `Backend` | `CNMF-E (PyTorch)` | Source extraction backend |
| `Torch device` | `cuda:0` | Compute device (`cuda:0` or `cpu`) |

---

### Step 3: Convert Raw Data and Sync Events

1. Click **`Convert`** in the `Raw to Zarr` section.
   - Converts **all** discovered activity and behavior channels into `session.zarr` (regardless of `Channels` checkboxes), interpolating dropped frames and importing acquisition event files found inside camera folders.
   - Re-running `Convert` overwrites existing `raw` datasets and clears prior `motion_corrected` and `source` outputs for those channels, while preserving and reapplying existing video masks.
   - Once finished, the central canvas loads synchronized previews for all converted channels.
2. To import or refresh acquisition event files into an existing session without re-converting video frames, click **`Sync Events`** (enabled once at least one activity channel is converted).

---

### Step 4: Edit Video Mask (`Video Mask`, Optional)

If an experiment contains motion artifacts, lighting disturbances, or epochs that should not enter analysis, exclude them with `Video Mask`. Skip this step if all frames are valid.

1. Click **`Edit Video Mask`** in the right dock, or switch directly to the bottom **`Video Mask`** tab.
2. The left side displays one timeline bar per activity channel (up to 4 visible simultaneously, scrollable):
   - Click a channel button to make it active;
   - Use the dropdown beside each channel to switch between **`Shared`** (shared experiment mask) and **`Only`** (independent per-channel override):
     - Switching to `Only` copies the current shared intervals into an independent channel override;
     - Returning to `Shared` removes the override and follows the shared mask again.
   - Timeline colors: **white line** = current frame playhead; **red blocks** = saved excluded intervals; **yellow block/ticks** = pending draft endpoints.
3. **Add an excluded interval**:
   - Click **`Add Mask`** (button changes to `Cancel`), adding a blank row to the interval table on the right;
   - Move the native napari **Frame** slider to the start frame and click **`Set Start Frame`**;
   - Move the slider to the end frame and click **`Set End Frame`** (both endpoints are included).
   - Valid pairs save to `session.zarr` automatically; overlapping or adjacent intervals merge automatically. Click **`Cancel`** to discard an unfinished draft.
4. **Modify or delete an existing interval**:
   - Click any `Start Frame` or `End Frame` cell in the right-hand table to jump to that frame and display downward red triangles above both bounds. Move the slider and click `Set Start Frame` or `Set End Frame` to update and save immediately. Click the same cell again to clear selection.
   - Select a saved row and click **`Delete Mask`** to remove and save immediately.

![Bottom Video Mask tab](../assets/processor_04_video_mask.png)

**Notes**:
- While a new mask draft is unfinished, switching channels, changing workspace, launching tasks, or closing the plugin is blocked (`Mask In Progress`). Finish setting both endpoints or click `Cancel` first.
- Saving mask changes updates excluded frame masks across all activity channels and frame-rate groups by workstation timestamp, marking affected channels as `results need processing` without deleting existing arrays.

---

### Step 5: Resample Frame Rate (`Resample`, Optional)

To analyze movies at a target frame rate different from the capture rate:

1. Check the target activity channels in the `Channels` table (channels must be converted first).
2. Choose `Target rate` (e.g., `10 Hz`) in the `Resample` section and click **`Resample`**.
3. The new frame-rate group appears in the `Frame groups` column of `Channels` and the `Frame group` dropdown of `Pipeline`.

> Note: If you modify the video mask after resampling, running `Pipeline` on the resampled frame group automatically detects the mask change and rebuilds the resampled input before running motion correction or source extraction.

---

### Step 6: Run the Processing Pipeline (`Pipeline`)

1. Confirm that the intended activity channels are checked in `Channels`.
2. Select the target `Frame group` in `Pipeline`.
3. **When to check `Redo` options**:
   - Leave both unchecked by default. Incomplete stages, changed masks, and modified algorithm parameters are detected and run automatically, while valid completed stages are skipped.
   - Check **`Redo motion correction`** (which automatically forces source extraction to rerun as well) or **`Redo source extraction`** only when you explicitly want to overwrite a valid completed result.
4. **`Clear cache after completion`**: Checked by default; removes intermediate exchange files once Zarr outputs are verified complete, while preserving Inspector export folders.
5. Click **`Run Pipeline`**. Selected channels are processed sequentially (motion correction followed by source extraction).

![Right-dock Pipeline section and bottom Processing Log](../assets/processor_05_pipeline_log.png)

#### Progress, Logs, and Cancellation

- Timestamped progress messages and compute subprocess output stream to the bottom **`Processing Log`** tab and are saved to `AiroStudio/logs/YYYYMMDD_HHMMSS.log`.
- To abort an active conversion, resampling job, or pipeline run, click **`Cancel Current Task`** at the bottom of the right dock and wait for graceful termination rather than force-closing the window.

---

## 3. Command-Line Reference (CLI)

In addition to the GUI, `airostudio` provides CLI commands for batch scripts and single-file TIFF imports (run `--help` on any subcommand for full options):

### 3.1 Convert Raw Acquisition Folders to Zarr

```bash
# Default workspace: <experiment>/AiroStudio
airostudio raw-to-zarr --experiment /path/to/exp01

# Custom workspace, channel subset, or skipping behavior video
airostudio raw-to-zarr --experiment /path/to/exp01 --workspace /path/to/out_exp01 --channels cam1 --skip-behavior
```

### 3.2 Import a Single Grayscale TIFF File

For standalone multi-page grayscale TIFF stacks (`uint16` or `int16`, shape `TYX` or `YX`):

```bash
airostudio tiff-to-zarr \
  --input /path/to/movie.tiff \
  --frame-rate 25 \
  --channel cam1 \
  --workspace /path/to/out_exp02
```

- Pass `--start-time YYYY-MM-DDTHH:MM:SS` to specify a local start timestamp (otherwise timestamps start from a relative zero origin).
- The resulting workspace can be processed via CLI or opened directly in Inspector.
- Overwriting an existing channel requires explicit `--overwrite`.

### 3.3 Run Motion Correction, Source Extraction, or Full Pipeline

```bash
# Motion correction only (Suite2p)
airostudio correct-motion --workspace /path/to/out_exp02 --frame-rate 25 --channels cam1 --backend suite2p --device cuda

# Source extraction only (CNMF-E PyTorch; requires valid motion_corrected matching current mask)
airostudio extract-source --workspace /path/to/out_exp02 --frame-rate 25 --channels cam1 --backend cnmfe_torch --device cuda:0

# Run motion correction followed by source extraction
airostudio run-pipeline --workspace /path/to/out_exp02 --frame-rate 25 --channels cam1 --motion-device cuda --source-device cuda:0
```

- Explicit CLI arguments override `--config` and workspace `config.yaml`.
- Pass `cpu` for `--device`, `--motion-device`, or `--source-device` on machines without a CUDA GPU.
- CLI pipeline logs are written to `<workspace>/logs/cli-pipeline.log`.

---

## 4. Common Dialogs and Troubleshooting

| Message / Symptom | Cause | Action |
|---|---|---|
| `Mask In Progress` | A new mask draft is missing its start or end frame | Complete both endpoints or click `Cancel` in `Video Mask` |
| `Invalid Mask` | End frame precedes start frame, or a shared interval contains no frames in this channel | Set a valid frame order or edit on a channel covering that interval |
| `Invalid Parameters` (`Edge taper width`) | Suite2p `Edge taper width` is less than `3 × XY smoothing sigma` | Increase `Edge taper width` or reduce `XY smoothing sigma` |
| `Conversion Required` / `Frame Group Required` | Selected channel is unconverted or missing `raw` in the chosen rate group | Run `Convert` or `Resample` for the checked channels first |
| Channel status shows `results need processing` | Video mask changed after prior results were generated | Run `Pipeline` to recompute invalidated stages |
| CUDA initialization or VRAM error | Driver/CUDA issue or GPU memory occupied by another process | Run `airostudio doctor` to verify CUDA, or switch device to `cpu` in `Processing Parameters...` |
| All frames excluded error | `Video Mask` covers every frame of the channel | Remove or shorten excluded intervals in `Video Mask` |
| License dialog or non-zero exit code | Missing Virbox user lock, stopped service, expired license, or invalid system clock | Check user lock and Virbox User Tools, run `airostudio doctor`, and contact the administrator |
| Pipeline process failed | Error occurred in the compute child process | Check the bottom `Processing Log` and full log files under `AiroStudio/logs/` |
