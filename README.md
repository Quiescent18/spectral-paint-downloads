# Spectral Paint — Kisatchie Audio

Windows x64 standalone audio editor and ARA-enabled VST3.

![Spectral Paint cymbal bleed example from the user manual](assets/Cymbal-Bleed-Noise-Threshold.png)

## Download — Latest Windows x64 build (November 29, 2026)

**[Download Spectral Paint 1.0.10 — Keyboard Navigation Update](https://github.com/Quiescent18/spectral-paint-downloads/releases/download/v1.0.10/SpectralPaint-1.0.10-Windows-x64.zip)**

This is the latest published Windows x64 standalone application and ARA-enabled VST3. It includes **Tab selection navigation**, **Left/Right arrow panning**, and the previous **linked-selection resizing fix**. The application is now **version 1.0.10**, with the existing plug-in and ARA identifiers preserved.

The Windows ZIP contains **only four top-level items**:

- `Spectral Paint.exe` — Windows x64 standalone audio editor.
- `Spectral Paint.vst3/` — complete ARA-enabled VST3 plug-in folder.
- `SpectralPaint-1.0.10-Users-Manual.pdf` — illustrated user manual with new keyboard shortcuts.
- `README.txt` — installation instructions and licensing notices.

### Install

Extract the ZIP completely. For the VST3, close REAPER or your DAW, then copy the **entire `Spectral Paint.vst3` folder** to `C:\\Program Files\\Common Files\\VST3` (administrator permission may be required). Restart the DAW, rescan plug-ins if needed, and enable ARA source access. For standalone use, open `Spectral Paint.exe` and select your audio device.

### New keyboard controls in 1.0.10

- **Tab:** Highlights the first individual selection after the displayed playhead. Press Tab again to advance through regions in timeline order; after the last, it wraps to the first.
- **Left / Right arrow keys:** Pan the current timeline view backward or forward by **10% of the visible width** per keypress, without changing zoom or moving the playhead.
- Keyboard panning turns **Follow playhead** off to prevent the view snapping back. Turn it on again using the checkbox when wanted.
- Click either waveform or frequency plot to focus the editor. Text fields and DAW-level shortcuts can intercept keys.
- These shortcuts change the highlight or view, not the underlying audio.

### Linked-selection resizing fix (included)

- Larger selected regions can shrink past the limits of smaller linked regions.
- Regions that collapse to zero width or duration are removed when the mouse is released.
- Remaining linked selections keep resizing, and the gesture remains one Undo step.
- Moving linked regions preserves their relative positions.

The [Windows build and automated tests](https://github.com/Quiescent18/spectral-paint/actions/runs/46291220885) completed successfully.

### Verify your download

**SHA-256 (latest ZIP):** `5546672b3bbcbc37b107dee244a62e2250ae3ad761d4b1635618aab789f37e87`

On Windows, run `Get-FileHash -Algorithm SHA256 .\\SpectralPaint-1.0.10-Windows-x64.zip` in PowerShell and compare the hash above. The binaries are unsigned; Kisatchie Audio metadata is not a digital signing certificate.

## Manual and previous release

The ZIP includes the illustrated manual. You can also [download the updated Spectral Paint 1.0.10 manual](https://github.com/Quiescent18/spectral-paint-downloads/releases/download/v1.0.10/SpectralPaint-1.0.10-Users-Manual.pdf). Page 6 covers linked selections, page 7 Invert Selection, page 9 visual playback synchronization, page 12 the cymbal-bleed example, and page 14 the keyboard shortcuts.

[Previous Spectral Paint 1.0.9 linked-resize release](https://github.com/Quiescent18/spectral-paint-downloads/releases/tag/v1.0.9-linked-resize) — retained for reference. Its ZIP does not include the new Tab or arrow-key controls.

## Features and playback synchronization

**Playback Offset** above Follow playhead lets you synchronize the visual playhead with the sound: new VST3 instances default to **−500 ms**, while standalone defaults to **0 ms**. Saved offsets are preserved; adjustment ranges from −5000 ms to +5000 ms, and double-click resets the slider to zero. This affects the visual display only, not audio timing or exports. Other features include Invert Selection, Full Spectrum initial frequency tolerance, and a 60 Hz playhead display.

## Features

- Color and Frequency matching across source audio.
- Colored waveform and frequency spectrum with editable time/frequency areas.
- Select All, Invert Selection, custom areas and linked selection editing.
- Alt-left-drag in either visualizer toggles touched areas in the linked group; Hand mode remains active for panning.
- Remove, Reduce and Crop spectral audio edits.
- Solo audition, original comparison, Undo/Redo, transport and looping.
- Timeline zoom, pan, playhead following and adjustable visual Playback Offset.
- Save edit decisions and export processed WAV audio.

Audio timing and duration are preserved. Color matching is not instrument recognition or guaranteed source separation. The software edits existing source audio; a host must support ARA source access for plug-in editing.

## Licensing and distribution

The ZIP's README includes installation instructions and licensing notices. Third-party components retain their own terms. Source-code archives on GitHub are not the Windows installer ZIP.
