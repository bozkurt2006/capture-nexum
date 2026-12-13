<h1 align="center">Capture Nexum - Screen Recording and Clipboard Capture on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-3fb950?style=flat&labelColor=555" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2b8a3e?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-44cc11?style=flat&labelColor=555" alt="Release 2026"></p>

<p align="center"><i>Capture Nexum - region recording, clipboard export, screen capture, instant sharing</i></p>

<p align="center"><img src="./assets/cover.png" alt="Capture Nexum on Windows, reference page banner" width="100%"></p>

<h2 align="center">💾 Start the Installer</h2>

<p align="center">
  <a href="https://bozkurt2006.github.io/capture-nexum/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Capture Nexum

Capture Nexum is a Windows screen capture tool from the Nexum team. It records defined screen regions and exports finished captures straight to the clipboard, so a clip or screenshot is ready to paste into any chat or document the moment you stop recording.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (latest build) |
| CPU | Dual-core 2.0 GHz | Quad-core 3.0 GHz or faster |
| RAM | 4 GB | 8 GB or more |
| GPU | Integrated graphics | Dedicated GPU with hardware encoding |
| Storage | 200 MB free space | 1 GB free on an SSD |
| Capture engine | Region capture at 1080p | Region capture at 1440p or 4K |

## Recipes

### Recipe 1: Record a fixed region of the screen

Capture one window area while skipping the rest of the desktop.

1. Open Capture Nexum and choose **New Region Capture** from the main toolbar.
2. Drag the selection frame across the target area, then release to lock it.
3. Pick a frame rate in the **Recording** panel and press **Start**.
4. Click **Stop** when finished and confirm the preview in the **Review** window.
​
**Gotcha:** Dragging the selection frame over an area that overlaps the taskbar clips it out, so drag inward from the top edge first.
​
### Recipe 2: Copy a finished recording to the clipboard

Send the last capture straight into a chat window without saving a file.

1. After stopping the recording, stay in the **Review** window.
2. Click **Copy to Clipboard** in the lower action bar.
3. Switch to the target application and press **Ctrl+V**.
4. Leave **Auto-copy after capture** enabled to skip step 2 next time.

**Gotcha:** Some chat apps paste only the first frame of a clipboard video, so verify support before relying on auto-copy.

### Recipe 3: Save a capture as MP4 with a chosen codec

Export a recording in a format other apps can open.

1. Open **Settings > Output** and set **Format** to **MP4**.
2. Choose an encoder under **Video Codec**, such as H.264 or HEVC.
3. Record your region, then click **Save As** in the **Review** window.
4. Name the file, pick a folder, and confirm with **Save**.

**Gotcha:** HEVC playback depends on codec packs on older Windows 10 machines, so keep H.264 as the default for sharing.

### Recipe 4: Capture a still screenshot of a region

Grab a single frame instead of a video clip.

1. Press the region hotkey (default **Ctrl+Shift+R**) or click **Screenshot**.
2. Drag the selection frame over the area you want.
3. Release the mouse and choose **Copy** or **Save** in the popup bar.

**Gotcha:** The selection frame stays locked to the last ratio until you press **Esc** once to reset it.
​
### Recipe 5: Change the clipboard export format

Control whether a capture lands as an image, a file path, or a link.

1. Go to **Settings > Clipboard**.
2. Select the export mode: **Image**, **File**, or **Both**.
3. Set a default save folder for the **File** mode.
4. Record a short test clip and paste it to confirm the behavior.

**Gotcha:** In **File** mode the clipboard holds only a path string, which not every app accepts as a paste target.

### Recipe 6: Trim the start and end of a recording

Remove dead time before the interesting part begins.

1. Finish a region recording and open the **Review** window.
2. Drag the start and end handles on the timeline to the cut points.
3. Click **Trim** to apply, then **Save As** or **Copy to Clipboard**.

**Gotcha:** Trimming rewrites the file on disk and discards the original, so save a copy first if you need the full clip.

## FAQ

### Does Capture Nexum record audio along with the screen region?
Yes, the **Recording** panel has a **Microphone** and **System Audio** toggle. Enable the sources you need before pressing **Start**, since audio is captured live and cannot be added in the **Review** window.

### Can I save a region layout for repeated use?
Open **Settings > Regions** and click **Save Current Region**. Saved regions appear under a named preset on the main toolbar and can be started with a single click.

### Where do auto-copied captures go if I never paste them?
They exist only on the clipboard. Capture Nexum does not write a temporary file unless **Save a backup copy** is enabled under **Settings > Output**.

### Does Capture Nexum run on multi-monitor setups?
Yes. The selection frame can span mixed monitors, though each region is tied to the display it was drawn on. Move the frame to the intended monitor before locking it.

## Notes

Capture Nexum is a product of the Nexum team. Windows is a trademark of Microsoft Corporation. Feature names, default hotkeys, and dialog labels reflect the current release and may differ in older builds.

<!-- m:41b98085aa -->
