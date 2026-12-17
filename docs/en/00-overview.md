# 0. Overview and Quick Start

English | [简体中文](../zh-CN/00-overview.md) | [Back to README](../../README.md)

---

## 1. Introduction

AiroStudio is a desktop toolkit for calcium fluorescence movie processing and neuron activity analysis, running as napari plugins or standalone desktop windows. Centered on a shared Zarr workspace (`session.zarr`), it consists of two core modules:

- **Airo Processor (Upstream Processing)**: Handles raw acquisition folder or single TIFF import, time-synchronized preview, video mask editing, frame-rate resampling, motion correction, and neuron source extraction.
- **Airo Inspector (Downstream Review and Analysis)**: Handles synchronized multi-camera playback, manual neuron curation, trace and event annotation, cross-camera multi-neuron correlation analysis, and result export.

### End-to-End Data Flow

The diagram below outlines the standard workflow, marking optional stages (`Optional`) that can be skipped depending on experimental needs:

```mermaid
flowchart TB
    subgraph Input["Data Input"]
        Raw["Raw Acquisition Folders<br/>Cam* (TIFF) + Behav* (JPEG) + Event TXT"]
        Tiff["Single Grayscale TIFF File<br/>(Imported via CLI)"]
    end

    subgraph Proc["Airo Processor (Processing)"]
        Conv["1. Convert Raw to Zarr"]
        Sync["Sync Acquisition Events<br/>(Optional)"]
        Mask["2. Edit Video Mask<br/>(Optional)"]
        Resamp["3. Resample Frame Rate<br/>(Optional)"]
        MC["4. Motion Correction<br/>(Suite2p)"]
        SE["5. Source Extraction<br/>(CNMF-E PyTorch)"]
    end

    Store[("Unified Storage<br/>AiroStudio/session.zarr (Zarr v3)")]

    subgraph Insp["Airo Inspector (Curation & Analysis)"]
        View["Synchronized Multi-Camera Viewing"]
        Curate["Manual Curation (Accepted / Rejected / Uncertain / Manual)"]
        Event["Event Review & Analysis Annotation (Optional)"]
        Multi["Multi-Neuron Selection, Correlation & Plots (Optional)"]
        Exp["Export Results (CSV / JSON / PNG)"]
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

## 2. Installation and Licensing

### 2.1 Prerequisites

- **Operating System**: Windows 64-bit (current public release; architecture also supports Linux x86-64).
- **Python**: CPython 3.12 (x86-64).
- **GPU and Driver**: A supported NVIDIA GPU and driver for CUDA acceleration; both motion correction and source extraction can also be switched to CPU mode when no GPU is available.
- **License**: Release packages require a **Virbox hardware user lock** and **Virbox User Tools**. Contact the administrator to obtain an authorized user lock and license before use.

### 2.2 Online Installation

Download the `.whl` file for your version from the [Releases](https://github.com/RyuuYou0529/AiroStudio-Release/releases) page (e.g., `airo_studio-20261203.1-cp312-cp312-win_amd64.whl`), activate a Python 3.12 environment, and run:

```bash
# Full installation (processing backends + Processor and Inspector GUI)
python -m pip install "./airo_studio-20261203.1-cp312-cp312-win_amd64.whl[all]"
```

For headless CLI processing without the napari GUI, omit `[all]`:

```bash
python -m pip install "./airo_studio-20261203.1-cp312-cp312-win_amd64.whl"
```

> Note: The default installation fetches the matching CUDA PyTorch wheel from PyTorch's official index. Exact dependency lists for each release are available under `requirements/<version>/`.

### 2.3 Offline Installation

On an offline workstation:

1. On an online machine matching the same platform (Windows x86-64, Python 3.12), download all dependency wheels listed in `requirements/<version>/windows-cp312-gui.txt` (or `windows-cp312.txt`), including the matching PyTorch wheel.
2. Copy the dependency wheels and the AiroStudio `.whl` file to the offline machine.
3. Install all dependencies locally first, then install AiroStudio with `--no-deps` and verify with `pip check`:

```bash
python -m pip install --no-index --find-links ./offline_wheels -r requirements/20261203.1/windows-cp312-gui.txt
python -m pip install --no-deps "./airo_studio-20261203.1-cp312-cp312-win_amd64.whl"
python -m pip check
```

> Note: `--no-index` alone does not disable the direct PyTorch wheel URL recorded in the package metadata. Installing dependencies first and then running `--no-deps` is required for fully offline installations.

### 2.4 License Activation and Renewal

- **First Use**: Installing the package does not activate a license. Install Virbox User Tools and insert the authorized user lock before running AiroStudio.
- **Renewal**: When a license needs renewal, obtain the D2C update file from the administrator and import it through Virbox User Tools. Reinstalling AiroStudio is not required.

---

## 3. Diagnostics and Launch

### 3.1 Environment Check

With the user lock inserted, verify the installation, license status, dependencies, CUDA availability, and hardware information:

```bash
airostudio doctor
```

Pass `--json` for machine-readable output:

```bash
airostudio doctor --json
```

### 3.2 Launching the GUI

AiroStudio can be launched as standalone windows or from within napari:

1. **Standalone commands**:

```bash
# Launch Processor
airostudio processor

# Launch Inspector
airostudio inspector
```

Equivalent commands `airostudio-processor`, `airostudio-inspector`, and `python -m airo_studio processor` / `inspector` are also supported.

2. **From napari plugin menu**:
   - `Plugins` → `Airo Studio` → `Airo Processor`
   - `Plugins` → `Airo Studio` → `Airo Inspector`

> Note: On Windows, standalone GUI launchers disable Qt VSync by default to reduce window-resize stalls. If you observe screen tearing or elevated GPU usage during continuous redraws, set `AIROSTUDIO_VSYNC=1` before launching to restore Qt's default synchronization.
