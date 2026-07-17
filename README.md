# qc-video

A batch **video/audio quality-control (QC) scanner** packaged as a
[Claude Code](https://claude.com/claude-code) skill. Point it at one or more
video files and it writes a report listing — for every issue — **which video,
which frame, which timecode, and what the problem is**.

Detection only: it finds and reports defects with timestamps. It never edits,
re-encodes, or overwrites your source files.

Runs on **macOS, Linux, and Windows**.

## What it detects

| Category | Checks |
|----------|--------|
| Frame-level | black segments, freeze/stuck frames, dropped/duplicate frames, interlacing/field order |
| Picture | letterbox/pillarbox, flash frames/flicker\*, blur/out-of-focus\* |
| Audio | silence/dropouts, clipping, loudness (EBU R128) |
| Container | decode errors / corruption |

\* Flash and blur are optional detectors that need the Python venv (numpy /
opencv-python). Without it, the scanner still runs and just skips those two,
noting what it skipped.

## Requirements

- **`ffmpeg` + `ffprobe`** (required — the analysis engine):
  - macOS: `brew install ffmpeg`
  - Windows: `winget install Gyan.FFmpeg`
  - Linux: `apt install ffmpeg`
- **Python 3.8+** (required to run the scanner; the core uses only the standard library)
- **numpy + opencv-python** (optional — for flash/blur detectors; installed into a venv by the setup script)

## Setup

```bash
# macOS / Linux
bash scripts/setup.sh
```
```powershell
# Windows (PowerShell)
powershell -ExecutionPolicy Bypass -File scripts\setup.ps1
```

This checks `ffmpeg`/`ffprobe` and builds a `.venv/` with the optional detector
packages.

## Usage

```bash
# macOS / Linux (venv interpreter enables flash + blur)
.venv/bin/python scripts/qc-scan.py video1.mp4 video2.mov [more ...] \
  [--format md|csv|json|txt] [--output PATH]
```
```powershell
# Windows
.venv\Scripts\python.exe scripts\qc-scan.py video1.mp4 video2.mov `
  [--format md|csv|json|txt] [--output PATH]
```

- Multiple files are scanned and reported independently.
- Default output is a Markdown file (`qc-report.md`); `--format` supports
  `md`, `csv`, `json`, `txt`.
- Without the venv, run with plain `python3`/`python` — flash and blur are
  skipped, everything else works.

### Example output

| Frame | Timecode | Severity | Issue | Detail |
|------:|----------|----------|-------|--------|
| 3422 | 00:01:54:02 | High | Black segment | 0.53s black (to 00:01:54:18) |
| 2446 | 00:01:21:16 | Medium | Freeze / stuck frame | 0.67s held |
| — | — | Info | Loudness (verify vs. delivery spec) | integrated -18.5 LUFS, true peak 0.3 dBFS |

## Layout

```
qc-video/
├── SKILL.md                      # skill instructions (for Claude)
├── README.md                     # this file
├── requirements.txt              # optional detector packages
├── references/
│   └── detection-rules.md        # per-defect commands, thresholds, false-positive traps
└── scripts/
    ├── qc-scan.py                # cross-platform batch scanner (primary)
    ├── setup.sh / setup.ps1      # environment setup (macOS-Linux / Windows)
    └── qc-scan.sh                # quick single-file console sweep (macOS/Linux)
```

## Notes on accuracy

Thresholds are sensible defaults, not universal truths. Loudness has no single
target — compare the reported LUFS against your own delivery spec. Blur and flash
are advisory (drama footage has legitimate motion blur, shallow focus, and
scene-cut flashes). See [`references/detection-rules.md`](references/detection-rules.md)
for how to tune each detector and the false-positive traps to watch for.

## License

MIT
