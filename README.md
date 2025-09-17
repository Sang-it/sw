# Audio Device Switcher

A robust Python CLI tool for switching between audio input/output devices on macOS with automatic Bluetooth connection support.

## Features

- 🎧 Switch between audio input and output devices
- 📶 Automatic Bluetooth device connection
- 🔍 Smart device name matching (supports partial names)
- 📋 List all available devices
- ⚡ Fast switching with comprehensive error handling
- 🚫 No external dependencies (uses only Python standard library)

## Requirements

- macOS
- [blueutil](https://github.com/toy/blueutil) - for Bluetooth management
- [SwitchAudioSource](https://github.com/deweller/SwitchAudioSource) - for audio device switching

Install with Homebrew:
```bash
brew install blueutil switchaudio-osx
```

## Installation

1. Download `audio_switch.py`
2. Make it executable: `chmod +x audio_switch.py`
3. Optionally, move to your PATH: `mv audio_switch.py /usr/local/bin/audio_switch`

## Usage

### List all devices
```bash
python3 audio_switch.py --list
```

### Switch output device
```bash
python3 audio_switch.py "AirPods Pro"
python3 audio_switch.py "MacBook Pro Speakers"
python3 audio_switch.py airpods  # Partial matching works
```

### Switch input device
```bash
python3 audio_switch.py "AirPods Pro" --input
python3 audio_switch.py "MacBook Pro Microphone" --input
```

### Show current devices
```bash
python3 audio_switch.py --current
```

### Get help
```bash
python3 audio_switch.py --help
```

## Features in Detail

### Automatic Bluetooth Connection
When you specify a Bluetooth device that isn't connected, the tool will:
1. Automatically connect to the device using `blueutil`
2. Wait for the device to become available as an audio device
3. Switch to the device once it's ready

### Smart Name Matching
The tool supports flexible device name matching:
- Exact matches: `"Sangit's AirPods Pro"`
- Partial matches: `"airpods"`, `"macbook"`
- Case-insensitive: `"AIRPODS"`, `"MacBook"`

### Error Handling
- Validates that required tools are installed
- Handles device connection timeouts
- Provides clear error messages
- Graceful handling of interrupted operations

### Device Types
- **Output devices**: Speakers, headphones, etc.
- **Input devices**: Microphones, headsets, etc.
- **Bluetooth devices**: Automatically connects before switching

## Examples

```bash
# List all available devices
./audio_switch.py --list

# Switch to AirPods for output
./audio_switch.py "AirPods Pro"

# Switch to AirPods for input (microphone)
./audio_switch.py "AirPods Pro" --input

# Switch back to built-in speakers
./audio_switch.py "MacBook Pro Speakers"

# Check what's currently active
./audio_switch.py --current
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
- Check if device is already connected to another device

### Permission issues
- Ensure `blueutil` and `SwitchAudioSource` are properly installed
- Check that the tools are in your PATH
