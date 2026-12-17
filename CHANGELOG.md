# Changelog

English | [简体中文](CHANGELOG.zh-CN.md)

This file records added features, performance and usability improvements, and bug fixes for published AiroStudio releases (currently Windows 64-bit, Python 3.12). Release versions use the `YYYYMMDD.N` format.

---

## [20261203.1] - 2026-12-03

### Added
- **On-Demand Virtual Demixed Playback**: Inspector renders colorful `Demixed Movie` frames on the fly without pre-generating large RGB movie arrays on disk.
- **Task Cancellation**: Processor adds `Cancel Current Task` to stop running conversions, resampling jobs, and processing pipelines safely while cleaning up temporary directories.
- **Disk Pre-Flight Checks and Scratch Routing**: Checks available disk space before conversion, resampling, and processing; supports custom scratch location via `AIROSTUDIO_TEMP_DIR` with automatic fallback to the workspace directory.

### Improved
- **Adaptive RAM and VRAM Scheduling**: Suite2p and CNMF-E (PyTorch) automatically choose between in-memory execution and disk memmap fallback based on available RAM, and stream GPU batches when free VRAM is insufficient for full-buffer residency, reducing out-of-memory failures on long recordings.
- **Zarr Read/Write Throughput**: Improved storage chunking and read caching for long-recording conversion and interactive playback.

---

## [20261201.1] - 2026-12-01

### Added
- **Environment Diagnostics Command**: Added `airostudio doctor` (with `--json` output) to inspect version, license status, dependencies, CUDA/GPU availability, and hardware specs in one command.

### Improved
- **Workspace Load Performance**: Moved experiment folder scanning and preview initialization off the GUI thread to reduce wait times when switching experiments, with `Cancel Scan` support during discovery.
- **Legacy Frame Naming Compatibility**: Added support for earlier acquisition frame names without hardware timestamps, falling back to workstation timestamps automatically.

---

## [20261130.2] - 2026-11-30

### Added
- **Experiment Events System**:
  - Processor imports acquisition event files (`D01`, `D02`, `EventA`, `EventB`) during raw conversion and provides a standalone `Sync Events` button.
  - Inspector adds the `Events` tab to view read-only acquisition events, create/rename custom analysis event categories, record/delete events via trace cursor scrubbing, and display synchronized event ticks on the playback slider.
  - Export dialog adds `Events CSV` to export all acquisition and analysis events for the experiment.
- **Inspector Multi-Neuron Analysis and Batch Curation**:
  - Added the `Neurons` tab with cross-camera single-click canvas selection (`Multi-Neurons Selection`) and color-coded contours with neuron IDs.
  - Added cross-camera Pearson correlation search (`Find Correlated…`), automatically using CUDA acceleration for large candidate batches.
  - Added multi-neuron plotting (`Plot`) and `Setting` dialog supporting full-trace stacked plots, event-window grid plots, and correlation sorting.
  - Added batch status assignment (`Apply Label to All`) and custom `Manual` label renaming (`Rename Manual Label…`).

### Improved
- **UI Readability and Responsiveness**:
  - Improved visual contrast of neuron curation states (`Accepted` / `Rejected` / `Uncertain` / `Manual`) and staged edits; unified table styling across Processor and Inspector.
  - Improved Inspector slider throttling, background chunk prefetching, and trace zoom interaction.
  - Reduced Windows window-resize stalls by default, with `AIROSTUDIO_VSYNC=1` available to restore default Qt synchronization.
- **License Launch Messaging**: Unified CLI and GUI launchers to report license issues clearly in terminal output or GUI dialogs.

### Fixed
- Resolved Windows concurrent file-locking conflicts during multi-process Zarr metadata updates.
- Fixed an issue where resizing the Inspector window could clear active trace plots.

---

## [20261103.1] - 2026-11-03

### Added
- Initial Windows (CPython 3.12) release package.
- **Airo Processor**: Multi-channel activity and behavior folder conversion to Zarr v3, single-file TIFF import, synchronized multi-channel preview, shared/per-channel `Video Mask` editing, mask-isolated polyphase resampling, Suite2p motion correction, and PyTorch-accelerated CNMF-E source extraction.
- **Airo Inspector**: Synchronized multi-camera playback and view switching (`Motion Corrected` / `Raw` / `Demixed` / `Correlation Image` / `PNR Image`), four-state neuron curation (`Accepted` / `Rejected` / `Uncertain` / `Manual`), `Activity` trace and weight-map inspection, and export of neuron profile PNGs, activity CSVs, and spatial centroid CSVs.
- Unified `airostudio` CLI for GUI launch and headless batch processing.

### Fixed
- Fixed degenerate histogram baseline fitting during CNMF-E initialization.
- Standardized UTF-8 output across CLI and pipeline processes to prevent garbled logs in Windows terminals.
