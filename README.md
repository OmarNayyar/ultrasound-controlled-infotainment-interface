# Ultrasound-Controlled Infotainment Interface

**Python · PyQt6 · Serial communication · Embedded systems**

I built this PyQt6 dashboard for an embedded systems course. It reads gesture labels over a serial connection and uses them to control media playback and simulated calls. You can also try it with a keyboard.

[Installation](#installation) · [Run the demo](#how-to-run) · [Hardware and interface](#screenshots) · [Limitations](#limitations)

![Main interface](assets/screenshots/home.png)

## Key Features

- Gesture-driven track navigation using serial input labels such as `SWIPE_LEFT`, `SWIPE_RIGHT`, `PUSH`, and `PULL`
- Desktop infotainment-style interface built with PyQt6
- Simulated music playback controls with playlist, volume, shuffle, and repeat toggles
- Simulated incoming-call flow with accept, reject, and end-call states
- Keyboard fallback controls for demonstrations when hardware is unavailable
- Portable asset loading and configurable serial port settings

## Tech Stack

- Python
- PyQt6
- pyserial
- Desktop UI programming
- Embedded systems / sensor-to-interface interaction logic

## Project Structure

```text
.
|-- app.py
|-- audio_manager.py
|-- serial_reader.py
|-- state.py
|-- ui_mainwindow.py
|-- requirements.txt
|-- assets/
|   |-- audio/
|   |-- images/
|   `-- screenshots/
`-- README.md
```

## Installation

1. Create and activate a virtual environment.
2. Install dependencies:

```bash
pip install -r requirements.txt
```

## How to Run

Run the desktop app with:

```bash
python app.py
```

By default, the app looks for an Arduino or compatible serial device on `COM4` at `9600` baud. You can override that for your setup:

```powershell
$env:ULTRASONIC_SERIAL_PORT="COM6"
$env:ULTRASONIC_BAUDRATE="9600"
python app.py
```

If no serial device is connected, the interface still opens and can be demonstrated using the keyboard:

- `Left` / `Right`: previous or next track
- `Space`: play or pause
- `S`: toggle shuffle
- `R`: toggle repeat
- `Up`: accept an incoming call
- `Down`: reject or end a call

## Screenshots

### Media Playback

![Media playback](assets/screenshots/media_playback.png)

Keyboard shortcuts and sensor gestures trigger the same playback controls.

### Incoming Call Simulation

![Incoming call](assets/screenshots/incoming_call.png)

The incoming call screen lets you accept or decline a simulated call.

### Active Call State

![Ongoing call](assets/screenshots/ongoing_call.png)

The active call screen shows the timer and call controls.

### Hardware and System Context

![Hardware setup](assets/screenshots/hardware_setup.png)

The sensor setup used in the demo.

![Circuit schematic](assets/screenshots/circuit_schematic.png)

Circuit diagram for the sensor interface.

### Final Prototype View

![Final prototype](assets/screenshots/final_prototype.png)

The assembled prototype with the dashboard running.

## Project Background

I took inspiration from BMW iDrive and explored how a driver could navigate a dashboard using simple hand gestures.

## Limitations

- The app expects gesture labels over serial. It does not classify raw sensor signals.
- The calling and music experiences are simulations intended for interaction demos
- The current implementation uses a lightweight global-state approach to keep the project easy to follow
- Audio assets included here are demonstration media and may need replacement if you want fully original distribution-ready content

## Future Improvements

- Replace simulated gesture labels with documented firmware-side gesture classification
- Add a small settings panel for selecting serial ports at runtime
- Refactor state handling into a more structured model-controller design
- Record a short demo showing how gestures map to controls
- Document the hardware wiring and sensor calibration process

## Author

Omar Nayyar
