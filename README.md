# UniFi Protect UBV to MP4 Converter

Convert UniFi Protect `.ubv` video files to standard `.mp4` format on Linux x86_64.

## Overview

UniFi Protect stores security camera recordings in a proprietary `.ubv` format. This repo contains pre-built tools to convert those files to MP4 on any x86_64 Linux system.

## Included Tools

| File | Description | Source |
|------|-------------|--------|
| `remux` | Converts .ubv to MP4 using ffmpeg | [petergeneric/unifi-protect-remux](https://github.com/petergeneric/unifi-protect-remux) |
| `ubnt_ubvinfo` | Parses .ubv files (required by remux) | [archive.org](https://archive.org/download/ubnt_ubvinfo/ubnt_ubvinfo) |

## Requirements

- Linux x86_64
- ffmpeg installed (`sudo apt install ffmpeg`)

## Installation

```bash
# Clone this repo
git clone https://github.com/YOUR_USERNAME/unifi-protect-ubv-converter.git
cd unifi-protect-ubv-converter

# Make tools executable
chmod +x remux ubnt_ubvinfo

# Option 1: Add to PATH temporarily
export PATH="$(pwd):$PATH"

# Option 2: Install system-wide
sudo cp ubnt_ubvinfo /usr/bin/
sudo cp remux /usr/local/bin/
```

## Usage

### Convert a single file
```bash
remux /path/to/recording.ubv
```

### Convert to a specific output folder
```bash
remux -output-folder ~/Videos /path/to/recording.ubv
```

### Convert multiple files
```bash
remux -output-folder ~/Videos /srv/unifi-protect/video/2025/01/28/*.ubv
```

### Options
```
-output-folder <path>   Where to save MP4 files (default: current directory)
-with-audio             Include audio (default: true)
-with-video             Include video (default: true)
-force-rate <fps>       Override detected frame rate
-mp4                    Create MP4 output (default: true)
```

## How It Works

1. `ubnt_ubvinfo` parses the proprietary .ubv container format
2. `remux` extracts H.264 video (and AAC audio if present)
3. ffmpeg remuxes the streams into a standard MP4 container

This is a **remux** operation (no transcoding), so it's very fast.

## Output

Each `.ubv` file may contain multiple recording segments (motion events). Each segment becomes a separate MP4 file with the timestamp in the filename:

```
F4E2C60E8ED2_0_rotating_2025-01-28T06.56.23-05.00.mp4
F4E2C60E8ED2_0_rotating_2025-01-28T10.49.23-05.00.mp4
...
```

## Finding .ubv Files

On UniFi Protect devices, recordings are stored at:
- **CloudKey/UDMP/UNVR**: `/srv/unifi-protect/video/YYYY/MM/DD/`

You can copy these files to your Linux machine via SCP or by mounting the storage.

## Credits

- [petergeneric/unifi-protect-remux](https://github.com/petergeneric/unifi-protect-remux) - The remux tool
- Ubiquiti - ubnt_ubvinfo utility

## License

The `remux` tool is from [unifi-protect-remux](https://github.com/petergeneric/unifi-protect-remux) - check that repo for license details.
