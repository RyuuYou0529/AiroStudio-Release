# 3. Inspector User Manual

English | [简体中文](../zh-CN/03-inspector-manual.md) | [Back to README](../../README.md)

---

## 1. Launch, Loading, and Interface Layout

### 1.1 Launching Inspector

- **Standalone Window**: Run `airostudio inspector` (or `airostudio-inspector`) in a terminal.
- **napari Plugin**: Select `Plugins` → `Airo Studio` → `Airo Inspector` from the napari menu bar.

### 1.2 Loading a Workspace

Enter a directory path or click `Browse` in the right-dock `Data Workspace` panel. Three input forms are accepted:

1. **Experiment root directory** (containing `AiroStudio/session.zarr`);
2. **Direct workspace directory** (containing `session.zarr` directly, such as `AiroStudio/` or a TIFF-imported workspace);
3. **The `session.zarr` directory itself**.

> Note: If the workspace resides on read-only storage, Inspector opens in **read-only mode** automatically. Browsing and exporting to another writable directory remain available, while saving curation labels or editing analysis events displays a permission warning.

After loading the workspace, choose a rate under `Frame Group` (e.g., `25 Hz`) and click **`Load`**.

### 1.3 Window Layout

1. **Central 2D Multi-Camera Canvas**:
   - Automatically arranges channels in a grid (`1×1`, `1×2`, `1×3`, `2×2`, or `2×3` for 1–5 channels; when present, the behavior camera is loaded alongside activity cameras and scaled to match, placed in the top-right slot for 5 channels).
   - The first activity channel with movie data acts as the master timeline; other activity channels and the behavior camera follow the nearest workstation timestamp.
   - A **cyan highlight border** marks the active channel viewport.
   - To the right of the playback slider, elapsed time from frame 0 (`HH:MM:SS.mmm`) is displayed (hover to view absolute workstation time). When an event category is selected in the `Events` tab, **purple ticks** appear along the slider groove, with the currently selected event record highlighted by a **thicker amber/orange tick**.
   - While viewing `Motion Corrected Movie` or `Demixed Movie`, if the current frame is excluded or results were computed under an older mask, the canvas overlay displays:
     - `<channel>: excluded from analysis`
     - `<channel>: results use an earlier mask`
2. **Right Dock (`Airo Inspector`)**: Ordered top to bottom—`Data Workspace`, `Frame Group`, `Active Channel`, `Neuron List`, and `Changes & Export`.
3. **Bottom Dock (`Inspector Panels`)**: Contains 3 tabs—`Activity`, `Events`, and `Neurons`.

![Inspector main window overview](../assets/inspector_01_overview.png)

### 1.4 Switching Views (`Active Channel`)

Use the `Active Channel` section to switch the active camera and displayed dataset:

- **`Channel`**: Select the active channel (also switchable by clicking a camera tile or selecting its layer in napari).
- **`Movie`**: Switch among up to 5 views (shown based on available data):
  - `Motion Corrected Movie` (default): motion-corrected video;
  - `Raw Movie`: raw video;
  - `Demixed Movie`: color-coded demixed activity video (rendered on demand when not pre-saved to disk);
  - `Correlation Image`: static local correlation map;
  - `PNR Image`: static peak-to-noise ratio map.
- **`Show movie`** / **`Show selected contours`**: Toggle visibility of the movie layer and neuron contour overlay for the active channel.

---

## 2. Neuron Browsing and Curation

### 2.1 Selecting a Neuron

Select an individual neuron in any of three ways:

- **Double-click on canvas**: Double-click a cell in any activity viewport to select the neuron with the highest spatial footprint weight at that pixel (switching the active channel if needed);
- **Click in `Neuron List`**: Click any row in the right-dock table;
- **Use the bottom slider**: Scrub the neuron slider at the top of the `Activity` tab.

In single-selection mode, the active neuron is outlined in **red** on the canvas.

### 2.2 Curation States and Keyboard Shortcut

`Neuron List` has 6 columns: `ID`, `SNR`, `A` (`Accepted`), `R` (`Rejected`), `U` (`Uncertain`), and `Manual` (or its custom name). Click any column header to sort ascending or descending.

| Column / Status | Indicator | Zarr Code | Description |
|---|---|---|---|
| `A` (`Accepted`) | Green `✓` | `1` | Accepted neuron |
| `R` (`Rejected`) | Red `✕` | `0` | Rejected / false positive |
| `U` (`Uncertain`) | Amber `?` | `2` | Uncertain (default for new extractions) |
| `Manual` (renamable) | Purple `M` | `3` | Custom manual label |

- **Click a status badge** in any row to change that neuron's status.
- **Shortcut `s`**: In single-selection mode, press **`s`** to cycle the active neuron through `Accepted → Rejected → Uncertain → Manual → Accepted` (paused while `Multi-Neurons Selection` is active).
- **Renaming `Manual`**: Click `Rename Manual Label…` in the bottom `Neurons` tab to change the display name across the session; updates persist immediately to `session.zarr` and refresh headers, badges, and export subfolder names.

![Right-dock Active Channel, Neuron List, and Changes & Export panel](../assets/inspector_02_curation_panel.png)

### 2.3 Important: Staged vs. Immediate Saves

Distinguish between the two persistence modes to avoid losing unapplied edits:

- **Staged Edits (require `Apply Changes`)**: Status changes made in **`Neuron List`** or with the **`s`** shortcut are staged in memory first. Modified rows are highlighted with an **amber tint and left accent bar**, and `Changes & Export` shows `N change(s) pending`.
  - Click **`Apply Changes`** and confirm to write updates to `session.zarr`. Reloading a frame group or closing Inspector without applying discards staged changes.
  - Before exporting neuron files, Inspector prompts you to apply any pending staged changes first.
- **Immediate Saves**: **`Apply Label to All`** and **`Rename Manual Label…`** in the `Neurons` tab, as well as all event creation/renaming/recording/deletion actions in the `Events` tab, write directly to `session.zarr` immediately.

---

## 3. Signal Inspection (`Activity` Tab)

The bottom **`Activity`** tab displays the spatial footprint and temporal traces of the selected neuron:

- **Top Bar**: Standard Matplotlib toolbar (home, back/forward, pan, zoom-to-rectangle, save figure), neuron index readout, status pill (`ACCEPTED` / `REJECTED` / `UNCERTAIN` / custom label), and neuron slider.
- **Left Subplot (`Neuron Weight Map`)**: Local crop of the spatial footprint centered on its weighted centroid.
- **Right Subplot (Activity Trace)**:
  - Plots raw fitted fluorescence **`C_raw`** (blue) and denoised trace **`C`** (red) against relative time in seconds.
  - **Excluded frames**: Masked-out frames are plotted as **`0.0`** in the `Activity` tab and exported neuron PNGs for visual continuity, while stored Zarr arrays, exported CSVs, multi-neuron plots, and correlation scores keep them as `NaN`.
  - **Orange vertical cursor**: Synced bidirectionally with the napari playback slider.
- **Mouse Interactions**:
  - **Wheel / touchpad scroll**: Zooms the time axis around the pointer. Moving the napari slider while zoomed keeps the window width fixed and pans to center the cursor; switching neurons within the same channel preserves the zoom window.
  - **Left-click on trace** (when toolbar pan/zoom mode is inactive): Seeks the video to the nearest frame, including excluded frames.

![Bottom Activity tab](../assets/inspector_03_activity_tab.png)

---

## 4. Experiment Events (`Events` Tab)

The bottom **`Events`** tab splits into a trace pane on the left (overlaying purple dashed lines for the chosen event category, supporting **both click and click-drag scrubbing** to seek frames) and an event management pane on the right.

### 4.1 Event Sources

Switch between two experiment-wide sources at the top right (shared across cameras and automatically aligned to each camera and resampled rate group via original acquisition frames and timestamps):

- **`Acquisition`** (read-only): Hardware acquisition events (`D01`, `D02`, `EventA`, `EventB`) imported by Processor; columns show `No.`, `Frame`, `Workstation time`, and `Device time (µs)`.
- **`Analysis`** (editable): Custom events annotated during analysis (`Device time (µs)` column hidden).

### 4.2 Recording Custom Analysis Events

1. Switch the source dropdown to **`Analysis`**.
2. Click **`New Event`** to create a category (or **`Rename`** to rename the selected category).
3. Click or drag on the left trace (or move the napari slider) to position the cursor at the target frame.
4. Click **`Record`** to capture the matching original acquisition frame index and millisecond workstation timestamp and save immediately to `session.zarr`.
5. Select a row in the table and click **`Delete Record`** to remove an entry.

> Tip: Selecting a row in the events table highlights its corresponding tick on the napari playback slider in **thicker amber/orange**.

![Bottom Events tab](../assets/inspector_04_events_tab.png)

---

## 5. Multi-Neuron Analysis and Plotting (`Neurons` Tab)

The bottom **`Neurons`** tab lets you assemble a list of neurons across one or more activity cameras for batch labeling, correlation discovery, and comparative plots. The left pane shows the collected table (`Cam`, `Neuron` with color swatch, `Label`); the right pane holds `Selection`, `Labels`, and `Plotting` controls.

### 5.1 Collecting Neurons

- **Cross-Camera Canvas Selection**: Toggle **`Multi-Neurons Selection`** on. **Single-click** cells in any activity viewport to append them to the list; all collected neurons render with distinct colored contours and white ID labels. Click the button again (or switch away from the `Neurons` tab) to exit multi-selection mode and return to the single-neuron outline.
- **Find Correlated Neurons**: With a single neuron selected, click **`Find Correlated…`** and enter a minimum Pearson correlation threshold (default `0.80`, range `-1.00` to `1.00`). Correlation runs in the background across all loaded activity channels and appends the reference neuron plus all matching neurons sorted by descending score.
- **List Controls**: Click **`Remove Selected`** to drop highlighted rows, or **`Clear`** to empty the list and reset colors.

### 5.2 Batch Labeling

Select a target status in `Labels` (`Accepted`, `Rejected`, `Uncertain`, or the custom `Manual` label) and click **`Apply Label to All`** to update and save every neuron currently in the list across all cameras immediately.

### 5.3 Multi-Neuron Plots and Event Windows (`Setting` & `Plot`)

Click **`Setting`** to open `Plot Settings`:

- **`Sort by correlation`**: Sorts plotted neurons by descending `Pearson` correlation against a chosen reference neuron (default: first selected neuron).
- **`Plot event windows`**: Selects an `Acquisition` or `Analysis` event category and configures **`Before`** (default `2.000 s`) and **`After`** (default `2.000 s`) window durations.

Click **`Plot`** to open the modeless `Multi-Neuron C Activity` (full traces) or `Event Windows` window:

- **Full Traces Mode**: Vertically stacks denoised `C` traces with gaps on excluded (`NaN`) frames.
- **Event Windows Mode**: Displays a subplot grid with **one row per neuron and one column per event occurrence** spanning `[-Before, +After]`, with a purple dashed line at `t = 0`.
- **Pagination**: Displays up to **5 neurons** and **4 events** per page; `Neuron page` and `Event page` controls appear automatically when exceeded, alongside the Matplotlib toolbar for zoom and figure export.

![Bottom Neurons tab with cross-camera multi-selection](../assets/inspector_05_neurons_tab.png)

![Event Windows multi-neuron comparison plot](../assets/inspector_06_event_windows_plot.png)

---

## 6. Exporting Results (`Export Results`)

Click **`Export Results`** in `Changes & Export` to open the export dialog (all checkboxes start unchecked):

![Export Results dialog](../assets/inspector_07_export_dialog.png)

1. **Select `Labels`**: Choose any combination of `Accepted`, `Rejected`, `Uncertain`, and `Manual` (custom name shown in tooltip).
2. **Select `Files`**:
   - **`Neuron Profile (PNG)`**: Writes `neuron_{id}.png` for each neuron in the chosen labels;
   - **`Activity CSV`**: Writes `activities.csv` (`C`), `activities_raw.csv` (`C_raw`), and `timestamp_provenance.json`;
   - **`Spatial Centroid CSV`**: Writes `spatial.csv` per exported status folder;
   - **`Events CSV`**: Writes experiment-wide acquisition and analysis events to `events.csv` (can be exported even before loading an activity channel).
3. **Choose `Directory`**:
   - Defaults to `AiroStudio/results/<rate_key>/<channel>/` (switches automatically to `AiroStudio/results/` if only `Events CSV` is checked).
   - The `Events file` preview displays the exact target path: `AiroStudio/results/events.csv` when using the default channel directory, or `<custom_dir>/events.csv` when a custom directory is entered.
4. Click **`Export`** to run export in the background. Selected file types are refreshed inside each chosen status folder (`accepted/`, `rejected/`, `uncertain/`, `<Manual label>/`).

For exact CSV columns and formats, see [1. Software Architecture, Data Schema, Algorithms, and Hardware — 2.4 Exported File Schema](01-architecture-schema.md#24-exported-file-schema).

---

## 7. Common Notices and Tips

- **Canvas notice `results use an earlier mask`**: The video mask was modified in Processor after source extraction completed. Viewing and exporting continue to align accurately with the saved `frame_valid` snapshot of those results; rerun `Pipeline` in Processor if you want results recomputed under the new mask.
- **Message `Neuron results changed. Reload the frame group before applying labels.`**: Source extraction was rerun externally while Inspector was open. Click `Load` under `Frame Group` to refresh before applying labels.
- **Export scope**: Neuron files (PNG, Activity CSV, Spatial CSV) export only the **currently active channel**; `Events CSV` always exports **all events for the experiment**.
- **Protected layers**: Video and contour layers are locked in napari and cannot be deleted or edited directly from the layer list.
