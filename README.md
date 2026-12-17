# AiroStudio

English | [简体中文](README.zh-CN.md)

AiroStudio is a napari-based toolkit for calcium fluorescence movie processing and analysis. It includes two graphical plugins—**Airo Processor** and **Airo Inspector**—along with a command-line interface, covering raw multi-channel acquisition import, neuron activity extraction, manual curation, event annotation, and structured export.

---

## Key Features

- **Multi-Channel Import and Storage**: Converts raw activity camera (TIFF) and behavior camera (JPEG) folders, or single grayscale TIFF files, into a channel-aware Zarr v3 workspace (`session.zarr`), parsing frame timestamps and interpolating dropped frames.
- **Video Masking and Resampling (Optional)**: Supports synchronized multi-camera preview, timestamp-based shared or per-channel exclusion intervals (`Video Mask`), and mask-isolated target frame-rate resampling (`Resample`).
- **GPU-Accelerated Motion Correction and Source Extraction**: Integrates Suite2p (rigid + non-rigid) motion correction and PyTorch-accelerated CNMF-E neuron source extraction, with CPU execution support and adaptive RAM/VRAM scheduling.
- **Synchronized Multi-Camera Inspection and Curation**: Reviews multiple activity cameras alongside behavior video on a shared timeline, switching across raw, motion-corrected, real-time demixed, correlation, and PNR views, with four curation states and batch labeling.
- **Experiment Events and Multi-Neuron Analysis**: Supports read-only acquisition events and custom analysis event annotation, cross-camera multi-neuron selection, Pearson correlation search, stacked trace plots, and event-window grid plots.
- **Open Data Formats**: Stores all intermediate arrays and results in standard Zarr v3 directories and exports CSV, JSON, and PNG files for downstream analysis in Python or MATLAB.

---

## Workflow Overview

```mermaid
flowchart LR
    In["Raw Acquisition Folders (Cam* / Behav*)<br/>or Single TIFF File"] --> Conv["Raw to Zarr / TIFF Import"]
    Conv --> Mask["Video Mask Editing<br/>(Optional)"]
    Mask --> Resamp["Resample Frame Rate<br/>(Optional)"]
    Resamp --> Pipe["Pipeline Processing<br/>Suite2p Motion Correction → CNMF-E Source Extraction"]
    Conv -. "Acquisition Events (Optional)" .-> Sync["Sync Events"]
    Sync -.-> Zarr
    Pipe --> Zarr[("session.zarr<br/>(Zarr v3)")]
    Zarr --> Insp["Airo Inspector<br/>Multi-Camera Review · Curation · Events · Correlation"]
    Insp --> Out["Export Results<br/>CSV / JSON / PNG"]
```

---

## Documentation

| Document | Description |
|---|---|
| [0. Overview and Quick Start](docs/en/00-overview.md) | Product overview, end-to-end workflow, installation, licensing, and environment check |
| [1. Architecture, Data Schema, Algorithms, and Hardware](docs/en/01-architecture-schema.md) | Design characteristics, full Zarr v3 and export schemas, core algorithms, and reference test configuration |
| [2. Processor User Manual](docs/en/02-processor-manual.md) | Interface layout, conversion, video masking, resampling, parameters, pipeline execution, and CLI reference |
| [3. Inspector User Manual](docs/en/03-inspector-manual.md) | Multi-camera review, neuron curation, traces and events, multi-neuron analysis, and result export |
| [Changelog](CHANGELOG.md) | Added features, improvements, and bug fixes across published releases |

---

## Downloads and Licensing

- **Release Packages**: Wheel files (`.whl`) and `SHA256SUMS` checksums for current releases (Windows 64-bit, CPython 3.12) are published on the [Releases](https://github.com/RyuuYou0529/AiroStudio-Release/releases) page. Per-version dependency lists are stored under [`requirements/`](requirements/).
- **License**: Release packages require a **Virbox hardware user lock**. Contact the administrator to obtain an authorized user lock and license before use. License renewal is performed by importing a D2C file in Virbox User Tools without reinstalling the software.

---

## Quick Installation and Launch

In an activated **Python 3.12 (x86-64)** environment, install the downloaded wheel (using `20261203.1` as an example):

```bash
python -m pip install "./airo_studio-20261203.1-cp312-cp312-win_amd64.whl[all]"
```

- The default installation includes data processing, Suite2p, and CUDA PyTorch dependencies.
- Appending `[all]` or `[gui]` installs the napari and PyQt6 graphical interface dependencies.
- For offline installation steps, see [Overview and Quick Start](docs/en/00-overview.md#23-offline-installation).

Insert the authorized Virbox user lock and verify the environment:

```bash
airostudio doctor
```

Launch the graphical tools:

```bash
airostudio processor
airostudio inspector
```

---

## Support and Contact

For licensing inquiries, technical documentation details, or issue reports, contact the project administrator or technical support team.
