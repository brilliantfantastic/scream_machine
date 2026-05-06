# Development Environment Setup

## Prerequisites

✅ **Elixir 1.18.3** - Already installed via mise
✅ **Erlang/OTP 27** - Already installed

## Install Nerves

```bash
# Install the Nerves bootstrap archive
mix archive.install hex nerves_bootstrap

# Verify
mix nerves.new --version
```

## Nerves Dependencies (macOS)

Nerves needs some system tools for building firmware:

```bash
# Install via Homebrew
brew install fwup squashfs coreutils xz pkg-config

# For burning to SD cards
brew install --cask balenaetcher
```

## Create the Project

Once Nerves is installed:

```bash
cd ~/Dropbox/Brilliant\ Fantastic/Projects/scream-machine/firmware

# Generate new Nerves project targeting Pi 4
mix nerves.new scream_machine --target rpi4

cd scream_machine

# Fetch deps
export MIX_TARGET=rpi4
mix deps.get
```

## Build & Burn Firmware

```bash
# Set target (do this each terminal session, or add to shell profile)
export MIX_TARGET=rpi4

# Build firmware
mix firmware

# Burn to SD card (insert card first)
mix burn
```

## Development Workflow

1. **Build firmware** → `mix firmware`
2. **Burn to SD** → `mix burn`
3. **Boot Pi, connect via SSH** → `ssh nerves.local`
4. **Push updates over network** → `mix upload nerves.local`

The `mix upload` command is the magic — once the Pi is on your network, you push firmware updates over SSH without touching the SD card.

## Useful Nerves Commands

```bash
# Interactive shell on device (once booted)
ssh nerves.local

# Push firmware update over network
mix upload nerves.local

# Get device info
mix nerves.info

# Create firmware image file (for archiving)
mix firmware.image
```

## Project Structure (What We'll Create)

```
firmware/scream_machine/
├── config/
│   ├── config.exs
│   ├── host.exs        # Config when running on dev machine
│   ├── target.exs      # Config when running on Pi
│   └── rpi4.exs        # Pi 4 specific
├── lib/
│   └── scream_machine/
│       ├── application.ex
│       ├── audio_capture.ex    # ALSA audio input
│       ├── analyzer.ex         # DSP/FFT processing
│       ├── scream_detector.ex  # State machine
│       ├── scorer.ex           # Calculate scores
│       └── display.ex          # LCD output
├── mix.exs
└── README.md
```

## Testing Without Hardware

We can develop and test the audio analysis logic on your Mac before touching the Pi:

```bash
# Run in host mode (not targeting Pi)
unset MIX_TARGET
iex -S mix

# Test audio processing with sample files
```

## Resources

- [Nerves Getting Started](https://hexdocs.pm/nerves/getting-started.html)
- [Nerves Pi 4 target](https://github.com/nerves-project/nerves_system_rpi4)
- [Nerves SSH](https://github.com/nerves-project/nerves_ssh)
