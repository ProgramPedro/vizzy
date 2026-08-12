# Vizzy - Music Visualizer

A real-time music visualizer that syncs with Spotify playback, extracting colors from album cover art and displaying them on your screen with dynamic pulsing effects that respond to bass frequencies.

## Overview

Vizzy brings your music to life by creating an immersive visual experience. As you listen on Spotify, the application analyzes the audio in real-time and generates color-coordinated animations that match your music's energy and bass intensity.

## Features

- **Spotify Integration**: Real-time connection to your Spotify playback
- **Dynamic Color Extraction**: Intelligently pulls dominant colors from album cover art
- **Color Cycling**: Smoothly transitions through extracted colors during playback
- **Bass-Responsive Pulsing**: Screen pulses with intensity synchronized to bass frequencies
- **Real-Time Audio Analysis**: Analyzes audio data to detect bass hits and musical energy
- **Screen Display**: Beautiful, fullscreen visualization
- **LED Support**: Designed with expandability to control RGB LEDs based on detected colors and bass

## How It Works

1. **Spotify Connection**: Connects to Spotify's Web API to track current song and retrieve album artwork
2. **Color Extraction**: Analyzes album cover art to identify the most prominent and complementary colors
3. **Audio Analysis**: Monitors real-time audio frequencies to detect bass presence and intensity
4. **Visualization**: Displays animated color transitions and pulsing effects that sync with the music
5. **LED Ready**: Architecture supports controlling external RGB LED strips for a full room experience

## Technology Stack

- **Spotify Web API**: For playback tracking and album art retrieval
- **Audio Analysis**: Real-time frequency analysis for bass detection
- **Python**: Core application logic
- **GUI Framework**: Screen display and rendering

## Installation

(To be updated with specific setup instructions)

```bash
# Clone the repository
git clone [repository-url]

# Install dependencies
pip install -r requirements.txt

# Configure Spotify API credentials
# (Instructions to follow)
```

## Configuration

### Spotify API Setup

1. Create an application at [Spotify Developer Dashboard](https://developer.spotify.com/dashboard)
2. Obtain your Client ID and Client Secret
3. Configure authentication credentials in the application

## Usage

(To be updated with usage instructions)

```bash
python vizzy.py
```

## Roadmap

### Current Phase
- ✅ Project setup and planning
- 🔄 Spotify API integration
- 🔄 Color extraction from cover art
- 🔄 Screen visualization

### Future Enhancements
- [ ] Bass frequency detection and response
- [ ] Smooth color transitions
- [ ] Advanced audio analysis
- [ ] LED strip support (addressable RGB strips like WS2812B)
- [ ] Customizable visualization modes
- [ ] Audio device input (microphone fallback)
- [ ] Web interface for configuration
- [ ] Performance optimization

## Future: LED Integration

Once the core screen visualization is complete, Vizzy can be expanded to control:
- Addressable RGB LED strips (WS2812B/NeoPixel)
- Connected microcontroller (Arduino, Raspberry Pi)
- Full-room ambient lighting synchronized with music

## Requirements

- Python 3.8+
- Spotify Premium or Free account (for API access)
- Active internet connection
- Display for visualization

## Contributing

Contributions welcome! Feel free to submit issues and enhancement requests.

---
