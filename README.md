# FlightController

A desktop ground station for a custom flight controller. It connects to the flight computer over a serial (USB) link, plots live orientation and altitude telemetry, renders the vehicle in 3D, shows sensor health, and logs every sample to CSV and JSON.

The GUI was first built for a rocket flight computer. This repository is also becoming the home for a drone build, so the hardware and firmware will live here alongside the GUI (see [Roadmap](#roadmap)).

<!-- TODO screenshot: full main window while connected, plots and 3D view active -->

## What the GUI does

- **Serial connection.** Lists available COM / serial ports, refreshes the list on demand, and connects at 115200 baud. Once connected it polls for new data every 50 ms.
- **Live plots** (pyqtgraph):
  - Orientation: roll, pitch and yaw in degrees over time.
  - Altitude (m) and velocity (m/s) over time, on dual axes.
  - Plots keep a rolling window of the most recent 500 samples. A **Clear Data** button resets them.
- **3D vehicle view** (PyOpenGL inside a Qt OpenGL widget). A rocket model with a ground grid, horizon ring and axes rotates with the incoming roll, pitch and yaw. Drag to orbit the camera, scroll to zoom.
- **Telemetry readout** of the latest roll, pitch, yaw, altitude and velocity values.
- **Sensor health panel** for the BNO055, two ADXL345s and the BMP390. Each turns green when the flight computer reports `OK` and red otherwise.
- **Data logging.** Writes each session to `logs/telemetry_<YYYYMMDD_HHMMSS>.csv` and a matching `.json` file (with start time, end time and sample count metadata). Logging can start automatically on connect (the **Auto-log data** checkbox, on by default) or be toggled by hand. When logging stops, a summary dialog shows sample count, duration, max altitude, max roll and max pitch.

<!-- TODO screenshot: 3D vehicle visualization panel -->
<!-- TODO screenshot: sensor health panel showing OK / fault states -->
<!-- TODO screenshot: "Logging Complete" statistics dialog -->

## Hardware it talks to

The GUI talks to any device that streams newline-terminated JSON over a serial port at 115200 baud. The code comments refer to the device as an Arduino, and the GUI waits 2 seconds after opening the port to allow for a board reset.

Sensors the GUI expects the flight computer to report on:

| Sensor | Role in the GUI |
| --- | --- |
| BNO055 | Orientation (roll, pitch, yaw) and acceleration (`bno_ax`, `bno_ay`, `bno_az`), plus health status |
| ADXL345 (x2) | Health status (`adxl1_status`, `adxl2_status`) |
| BMP390 | Health status (`bmp_status`); altitude is plotted from the `altitude` field |

The flight computer firmware and board design are not in this repository yet.

<!-- TODO screenshot: photo of the flight computer board connected over USB -->

### Telemetry format

Each line must be a single JSON object starting with `{` and ending with `}`. A line is only plotted when it contains `roll`, `pitch`, `yaw` and `altitude`. The other fields are optional.

```json
{"roll": 0.0, "pitch": 0.0, "yaw": 0.0, "altitude": 0.0, "velocity": 0.0,
 "bno_status": "OK", "adxl1_status": "OK", "adxl2_status": "OK", "bmp_status": "OK",
 "bno_ax": 0.0, "bno_ay": 0.0, "bno_az": 0.0}
```

The GUI adds its own `time` (seconds since connect) and `timestamp` (ISO 8601) to each sample. Values above are placeholders showing the shape, not real data.

## Install and run

There is no `requirements.txt` yet. These are the third-party packages the code imports:

```bash
git clone https://github.com/Elsh22/FlightController.git
cd FlightController
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install PyQt6 pyqtgraph pyserial PyOpenGL numpy
python main.py
```

Then pick your port from the **COM Port** list, press **Connect**, and telemetry starts flowing. Log files are written to `logs/` in the folder you run from.

> **Known issue:** `main.py` currently imports `src.gui.main_window_spacex_3d`, but the window module in the repo is `src/gui/main_window_spacex.py`. Until that import is updated to `from src.gui.main_window_spacex import MainWindow`, `python main.py` will fail with `ModuleNotFoundError`.

## Repository layout

```
FlightController/
├── main.py                              # Entry point: creates the Qt app and main window
├── Readme.MD                            # Older empty readme (superseded by this file)
└── src/
    ├── communication/
    │   └── serial_handler.py            # Port discovery, connect/disconnect, JSON line parsing, write
    ├── data/
    │   └── data_logger.py               # CSV + JSON session logging and summary stats
    └── gui/
        ├── main_window_spacex.py        # Main window: controls, plots, telemetry, sensor health
        └── rocket_orientation_widget_3d.py  # OpenGL 3D vehicle view with mouse camera control
```

The repo also tracks some `__pycache__/*.pyc` files, which can be removed and added to a `.gitignore`.

## Suggested structure for the hardware project

As the drone build lands here, a layout like this keeps hardware, firmware and software side by side. Nothing has been moved yet; this is a proposal.

```
FlightController/
├── hardware/       # Schematics, PCB layouts (e.g. KiCad), BOM, wiring diagrams
├── firmware/       # Flight controller firmware that produces the telemetry stream
├── gui/            # This ground station (today's main.py and src/)
└── docs/
    └── images/     # Screenshots, board photos, build photos used in this README
```

## Roadmap

Planned, not yet in the code:

- [ ] **Drone build.** Use this repo as the home for an upcoming drone project: frame, flight controller hardware, firmware and ground station.
- [ ] Fix the `main.py` import so the app launches as-is.
- [ ] Add `requirements.txt`, a `.gitignore` for `__pycache__/` and `logs/`, and remove tracked `.pyc` files.
- [ ] Add the flight controller firmware and board design to `firmware/` and `hardware/`.
- [ ] Adapt the 3D model and telemetry panels for a multirotor in addition to the rocket.
- [ ] GPS position telemetry and display.
- [ ] Long-range wireless telemetry (for example LoRa) as an alternative to the USB serial link.
- [ ] Use the existing `write_data` path to send commands from the GUI to the vehicle.
- [ ] Replay a saved CSV/JSON log in the GUI.

## Author

Hussein Elshowaya ([@Elsh22](https://github.com/Elsh22))
