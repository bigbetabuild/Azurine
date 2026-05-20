# Azurine - Linux Media Player

A modern, feature-rich GUI media player for Linux built with PyQt6 and FFmpeg.

## Features

- 🎵 Play audio and video files
- 📁 File browser and playlist management
- 🎚️ Volume and playback controls
- ⏱️ Seek bar with time display
- 📊 Metadata display (title, artist, duration)
- 🎨 Modern, intuitive UI
- 🔄 Shuffle and repeat modes
- 🎛️ Equalizer support

## Requirements

- Python 3.8+
- PyQt6
- python-vlc (VLC backend)
- FFmpeg

## Installation

```bash
# Clone the repository
git clone https://github.com/bigbetabuild/Azurine.git
cd Azurine

# Install dependencies
pip install -r requirements.txt

# Install system dependencies (Ubuntu/Debian)
sudo apt-get install python3-pyqt6 vlc libvlc-dev ffmpeg

# Run the application
python3 -m azurine.main
```

## Usage

1. Launch the application: `python3 -m azurine.main`
2. Click "Open File" to load media files
3. Use the playback controls to play/pause, seek, adjust volume
4. Create playlists and manage your media library

## Project Structure

```
Azurine/
├── azurine/
│   ├── __init__.py
│   ├── main.py              # Application entry point
│   ├── ui/
│   │   ├── __init__.py
│   │   ├── main_window.py   # Main UI window
│   │   ├── widgets.py       # Custom widgets
│   │   └── styles.py        # UI styling
│   ├── player/
│   │   ├── __init__.py
│   │   └── vlc_player.py    # VLC backend
│   └── utils/
│       ├── __init__.py
│       ├── file_handler.py  # File operations
│       └── metadata.py      # Metadata extraction
├── requirements.txt
└── README.md
```

## License

MIT License

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.
