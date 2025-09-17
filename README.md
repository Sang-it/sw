# switch

A Python CLI tool for switching between audio input/output devices on macOS with automatic Bluetooth connection support.

## Features

- Switch between audio input and output devices
- Automatic Bluetooth device connection
- Smart device name matching with partial name support
- List all available audio and Bluetooth devices
- Show current active devices
- Comprehensive error handling with clear messages

## Requirements

- macOS
- Python 3.6+
- [blueutil](https://github.com/toy/blueutil) for Bluetooth management
- [SwitchAudioSource](https://github.com/deweller/SwitchAudioSource) for audio device switching

Install dependencies with Homebrew:
```bash
brew install blueutil switchaudio-osx
```

## Installation

1. Clone or download the `switch` script
2. Make it executable: `chmod +x switch`
3. Optionally, add to your PATH: `mv switch /usr/local/bin/switch`

## Usage

### List all devices
```bash
./switch --list
```

### Switch output device
```bash
./switch "AirPods Pro"
./switch "MacBook Pro Speakers"
./switch airpods  # Partial matching works
```

### Switch input device
```bash
./switch "AirPods Pro" --input
./switch "MacBook Pro Microphone" --input
```

### Show current devices
```bash
./switch --current
```

### Get help
```bash
./switch --help
```

## How it works

### Automatic Bluetooth Connection
When switching to a Bluetooth device that isn't connected:
1. Automatically connects to the device using blueutil
2. Waits for the device to appear as an available audio device
3. Switches to the device once ready

### Smart Name Matching
Supports flexible device name matching:
- Exact matches: "AirPods Pro"
- Partial matches: "airpods", "macbook"
- Case-insensitive matching

### Error Handling
- Validates required tools are installed at startup
- Handles connection timeouts gracefully
- Provides clear error messages for common issues
- Supports keyboard interrupt cancellation

## Examples

```bash
# List all available devices
./switch --list

# Switch to AirPods for output
./switch "AirPods Pro"

# Switch to AirPods microphone for input
./switch "AirPods Pro" --input

# Switch back to built-in speakers
./switch "MacBook Pro Speakers"

# Check current active devices
./switch --current
```

## Exit Codes

- `0`: Success
- `1`: Error (device not found, connection failed, etc.)

## Troubleshooting

### Device not found
- Use `--list` to see available devices
- Check device name spelling
- Ensure Bluetooth devices are paired

### Connection failed
- Ensure Bluetooth is enabled
- Try manually connecting the device first
- Check if device is already connected to another source

### Tool not found errors
- Ensure blueutil and SwitchAudioSource are installed via Homebrew
- Verify tools are accessible in your PATH
