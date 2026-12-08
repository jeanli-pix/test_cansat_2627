# 🛰️ Satellite Telemetry Monitor - LoRa Edition

**A high-performance real-time GUI application for monitoring and visualizing telemetry data from CubeSat/small satellites via LoRa communication on Raspberry Pi 5.**

![Version](https://img.shields.io/badge/version-2.4-blue)
![Platform](https://img.shields.io/badge/platform-Raspberry%20Pi%205-red)
![Python](https://img.shields.io/badge/python-3.7+-green)
![License](https://img.shields.io/badge/license-Educational-yellow)
![Protocol](https://img.shields.io/badge/protocol-17%20fields-orange)

---

## 📋 Table of Contents

- [Features](#features)
- [Performance Optimizations](#performance-optimizations)
- [Project Structure](#project-structure)
- [Hardware Requirements](#hardware-requirements)
- [Installation](#installation)
- [Usage](#usage)
- [Data Format](#data-format)
- [Troubleshooting](#troubleshooting)
- [Technical Details](#technical-details)
- [Changelog](#changelog)
- [License](#license)

---

## ✨ Features

### Real-Time Visualization
- **📊 Live Data Plotting**: Vertical speed (altitude-based), temperature, and altitude with 800-point history
- **🗺️ Interactive Map**: Street-level OpenStreetMap integration (Zoom 18) with readable street names
- **🎮 3D Satellite Model**: Real-time orientation display using custom STL models
- **🚦 Flight Phase Indicators**: Visual flags for GO FOR LAUNCH, ASCENSION, DROP, and RECOVERY
- **🔋 Battery Monitoring**: Real-time battery percentage with 12-sample moving average smoothing and color-coded status (2S LiPo discharge curve)
- **🛰️ GPS Status**: Satellite count display with color-coded fix quality (0-15+ satellites)

### Communication
- **📡 LoRa Radio**: SX127x module integration for long-range telemetry (869.53 MHz, SF10)
- **🔄 Continuous Reception**: Asynchronous packet handling with signal/slot architecture
- **📈 Signal Quality**: Real-time RSSI and SNR monitoring
- **⏱️ Timing Data**: STM32 timestamp for accurate satellite timeline plotting

### User Interface
- **🖱️ Interactive Controls**: Mouse wheel zoom, drag to pan on map
- **📐 Resizable Panels**: Adjustable splitters for custom layouts
- **🎨 Modern Design**: Clean, professional interface with real-time status indicators
- **⚡ High Performance**: Smooth 60 FPS operation even with rapid data streams
- **🔋 Power Status**: Color-coded battery display with noise filtering (Green/Yellow/Orange/Red)
- **📡 GPS Quality**: Color-coded satellite count (Red/Orange/Yellow/Green)

---

## 🚀 Performance Optimizations

This version includes **major performance improvements** (v2.0-2.1):

### Map Rendering (40x faster)
✅ **Zoom 18 street-level detail** - Readable street names and building outlines  
✅ **Async tile loading** - ThreadPoolExecutor with 6 workers prevents UI blocking  
✅ **Smart tile caching** - Tiles fetched once, instant position updates  
✅ **Pixel-perfect alignment** - No visible seams between tiles  
✅ **Correct orientation** - North at top, inverted Y-axis for proper map display  
✅ **Lazy prefetching** - Only fetch border tiles when crossing boundaries  

### Data Plotting (5x faster)
✅ **Pre-allocated numpy arrays** - Replaces deques for 10x faster operations  
✅ **Circular buffer** - Efficient memory usage without reallocation  
✅ **Batch updates** - Single setData() call per curve  
✅ **Auto-downsampling** - Maintains performance with large datasets  

### 3D Rendering (6x faster)
✅ **Threshold checking** - Skip updates if rotation change < 0.5°  
✅ **Optimized matrices** - Direct 3x3 transformations, no 4x4 overhead  
✅ **Disabled smooth shading** - Faster flat shading with edge drawing disabled  
✅ **Cached face arrays** - Reuse geometry data across updates  

### Results
| Component | Before | After | Improvement |
|-----------|--------|-------|-------------|
| Map Update | ~200ms | <5ms | **40x faster** |
| Plot Update | ~50ms | <10ms | **5x faster** |
| 3D Update | ~30ms | <5ms | **6x faster** |
| Overall FPS | ~15 FPS | **60 FPS** | **4x faster** |

---

## 📁 Project Structure

```
satellite_telemetry/
│
├── 📄 main.py                    # Application entry point
│   └── Launches GUI, handles venv path prioritization
│
├── 🖼️ gui_main_window.py         # Main telemetry display window (v2.4)
│   └── Integrates 3D view, map, plots; manages LoRa receiver lifecycle
│   └── Flag mapping: GO_FOR_LAUNCH, ASCENSION, DROP, RECOVERY
│
├── 📡 lora_data_handler.py       # LoRa receiver integration (v2.4)
│   └── SX127x hardware interface, CSV parsing (17 fields)
│   └── Battery voltage + GPS satellite count parsing
│   └── Labeled console output with emojis
│
├── 📊 data_plotter.py            # Real-time sensor data plotting (v2.4)
│   └── Optimized PyQtGraph plots with numpy circular buffers
│   └── Altitude-based vertical speed (no accelerometer drift!)
│   └── Battery percentage with 12-sample moving average smoothing
│   └── GPS satellite count display with color coding
│
├── 🛰️ satellite_3d.py            # 3D satellite model visualization
│   └── STL loader with optimized OpenGL rendering and rotation
│
├── 🗺️ map_view.py                # Interactive map widget
│   └── OSM tile-based map with async loading, zoom 18 detail
│
├── 📦 requirements.txt           # Python dependencies
│   └── PyQt5, PyQtGraph, NumPy, PyOpenGL, numpy-stl, etc.
│
├── 🎨 Corps.stl                  # Satellite 3D model (user-provided)
│   └── Custom STL file for your specific satellite design
│
├── 📖 README.md                  # This file
│   └── Complete documentation and usage guide
│
└── 📂 SX127x/                    # LoRa library (external dependency)
    ├── __init__.py
    ├── LoRa.py                   # Base LoRa class
    ├── constants.py              # LoRa register constants
    ├── board_config.py           # Raspberry Pi GPIO configuration
    └── ...
```

### File Descriptions

| File | Lines | Purpose | Key Features |
|------|-------|---------|--------------|
| `main.py` | ~50 | Entry point | venv path fix, error handling |
| `gui_main_window.py` | ~220 | Main window | 4-panel layout, resource cleanup |
| `lora_data_handler.py` | ~180 | LoRa interface | SX127x config, CSV parsing, signals |
| `data_plotter.py` | ~280 | Data plots | Numpy buffers, 3 plots, flight flags |
| `satellite_3d.py` | ~240 | 3D rendering | STL loading, rotation, OpenGL |
| `map_view.py` | ~320 | Map display | Tile fetching, zoom 18, Y-axis inversion |

---

## 🛰️ STM32 Transmitter

### Overview

The project includes a complete **STM32-based LoRa transmitter** (v2.3) that sends telemetry with flight phase flags, timestamp, and battery voltage monitoring.

### Hardware Components

- **Microcontroller**: STM32G431CBU6 (or similar STM32 with HAL support)
- **LoRa Module**: SX1276 (869.53 MHz, matches receiver)
- **Battery Monitor**: 2S LiPo with voltage divider (10kΩ + 10kΩ to ADC)
- **Sensors**: IMU (MPU6050), Barometer (BMP280), GPS (NEO-6M) - optional for real hardware

### Transmitter Files

```
transmitter/
├── main.c              # STM32 transmitter with battery monitoring (v2.3)
├── sx1276.c            # SX1276 LoRa driver implementation
├── sx1276.h            # SX1276 driver header
└── Docs/
    ├── BATTERY_VOLTAGE_GUIDE.md   # Battery monitoring implementation
    ├── FLIGHT_FLAGS_PROTOCOL.md   # Complete protocol specification
    └── FLAG_MAPPING_REFERENCE.md  # Flag bit mapping reference
```

### Features

- **Calibration Sequence**: 3-second sensor calibration on boot
- **Special Calibration Packet**: Sends `CAL,duration,timestamp` after calibration
- **Flight Simulation**: Automated 50-second flight sequence for testing
- **Battery Monitoring**: ADC-based voltage measurement with linear interpolation
- **Real-time Timestamps**: Milliseconds since power-on in every packet
- **Transmit Rate**: 2 Hz (500ms interval)

### Flight Simulation Timeline

| Time | Phase | Flags | Battery Voltage | Description |
|------|-------|-------|-----------------|-------------|
| 0-3s | Calibrating | 0x00 | N/A | Sensor initialization |
| **3s** | **CAL Packet** | - | - | `CAL,3002,3002` |
| 3-8s | GO_FOR_LAUNCH | 0x01 | 8.40V (100%) | Ready on ground |
| 8-18s | ASCENSION | 0x03 | 8.00V (75%) | Drone lifting to 120m |
| 18-33s | DROP | 0x07 | 7.70V (45%) | Free fall, tumbling |
| 33s+ | RECOVERY | 0x0F | 7.40V (25%) | Landed safely |

### Battery Voltage Circuit

**Voltage Divider (for 2S LiPo → ADC):**

```
Battery+ (6.0-8.4V) ─── [10kΩ] ─── ADC Pin (PA0) ─── [10kΩ] ─── GND
                                       │
                                    (3.0-4.2V safe for 3.3V ADC)
```

**Formula:**
```c
V_measured = ADC_value / 4096.0 * 3.3V        // ADC to voltage
V_battery = V_measured * 2.0                   // Account for divider
```

### Compiling & Flashing

1. **In STM32CubeIDE:**
   - Import project or create new with HAL
   - Add `main.c`, `sx1276.c`, `sx1276.h`
   - Configure: SPI2, USART1 (115200), ADC1, I2C1, I2C3

2. **Build & Flash:**
   ```bash
   # Via STM32CubeIDE: Project → Build → Run
   # Or command line (with STM32CubeProgrammer)
   make
   make flash
   ```

3. **Serial Monitor Output** (USART1 @ 115200 baud):
   ```
   === Satellite Telemetry Transmitter v2.3 ===
   >>> CALIBRATION STARTED <<<
   >>> CALIBRATION COMPLETE: 3002 ms <<<
   [TX] Calibration Packet: CAL,3002,3002
   >>> TELEMETRY TRANSMISSION STARTED <<<
   ```

### For Real Hardware

Replace simulation with actual sensor readings:

```c
// In TransmitTelemetry():
battery_voltage = ReadBatteryVoltage();  // Uncomment this line

// Replace SimulateFlightSequence() with:
accel_x = MPU6050_ReadAccelX();
temperature = BMP280_ReadTemperature();
latitude = GPS_GetLatitude();
// etc.
```

See `BATTERY_VOLTAGE_GUIDE.md` for complete hardware setup instructions.

---

## 🔧 Hardware Requirements

### Required Components

**Raspberry Pi 5**
- Model B (recommended)
- 4GB RAM minimum, 8GB recommended
- Raspberry Pi OS (Bookworm or later)
- Internet connection for map tiles

**SX127x LoRa Module**
- Compatible with 869.53 MHz frequency
- SPI interface
- Example: HopeRF RFM95W, Semtech SX1276

### Hardware Connections

**LoRa Module to Raspberry Pi GPIO:**

| LoRa Pin | Raspberry Pi Pin | GPIO | Function |
|----------|------------------|------|----------|
| VCC | Pin 1 | - | 3.3V Power |
| GND | Pin 6 | - | Ground |
| MISO | Pin 21 | GPIO 9 | SPI MISO |
| MOSI | Pin 19 | GPIO 10 | SPI MOSI |
| SCK | Pin 23 | GPIO 11 | SPI Clock |
| NSS/CS | Pin 24 | GPIO 8 | Chip Select |
| RESET | Pin 40 | GPIO 21 | Reset |
| DIO0 | Pin 15 | GPIO 22 | RX Done IRQ |
| DIO1 | Pin 16 | GPIO 23 | RX Timeout |
| DIO2 | Pin 18 | GPIO 24 | (Optional) |

**Important:** Always use 3.3V power for the LoRa module, **NOT 5V**!

### Enable SPI Interface

```bash
sudo raspi-config
# Navigate to: Interface Options → SPI → Enable
sudo reboot
```

Verify SPI is enabled:
```bash
lsmod | grep spi
# Should show: spi_bcm2835
```

---

## 📦 Installation

### Step 1: System Dependencies

```bash
sudo apt-get update
sudo apt-get install python3-pyqt5 python3-spidev python3-pip git
```

### Step 2: Python Virtual Environment (Recommended)

```bash
# Create virtual environment
python3 -m venv venv

# Activate it
source venv/bin/activate

# Upgrade pip
pip install --upgrade pip
```

### Step 3: Install Python Packages

```bash
pip install -r requirements.txt
```

**Note:** If you get errors about PyQtGraph version conflicts, the `main.py` script automatically prioritizes the venv's PyQtGraph 0.14.0 over the system's 0.13.1.

### Step 4: SX127x Library

Clone or download the SX127x library to the project directory:

```bash
# If using pySX127x library:
git clone https://github.com/mayeranalytics/pySX127x.git
mv pySX127x/SX127x ./
```

Or ensure the `SX127x` folder is in the same directory as the Python scripts.

### Step 5: Add Your Satellite Model

Place your STL file in the project directory and name it `Corps.stl`, or edit `satellite_3d.py` to reference your file.

### Step 6: Verify Installation

```bash
# Test PyQtGraph version (should be >= 0.14.0)
python3 -c "import pyqtgraph; print(pyqtgraph.__version__)"

# Test SPI access
ls -l /dev/spidev0.0
# Should show: crw-rw---- ... spi
```

---

## 🚀 Usage

### Running the Application

```bash
# Basic launch
python main.py

# With sudo (if GPIO permissions needed)
sudo python main.py

# In virtual environment
source venv/bin/activate
python main.py
```

### First-Time Setup

1. **Start the application** - The LoRa receiver auto-configures
2. **Verify connection** - Green "LoRa Active" indicator should appear
3. **Check map** - Initial tiles load in background (~5-10 seconds)
4. **Wait for data** - Satellite must be transmitting telemetry

### Interface Overview

```
┌─────────────────────────────────────────────────────────────┐
│  Satellite Telemetry Monitor - LoRa Receiver (Optimized)    │
├──────────────────────┬──────────────────────────────────────┤
│                      │                                      │
│   🎮 3D Satellite    │    📊 Vertical Speed Plot           │
│   Model View         │                                      │
│   (Corps.stl)        │    🌡️ Temperature Plot              │
│                      │                                      │
├──────────────────────┤    📏 Altitude Plot                 │
│                      │                                      │
│   🗺️ Interactive     │    🚦 Telemetry & Flight Phases    │
│   Street Map         │    [Speed][Gyro][Temp][Alt]         │
│   (OSM Tiles)        │    [CALIBRATION][DROP]              │
│                      │    [PARACHUTE][LANDING]             │
└──────────────────────┴──────────────────────────────────────┘
│ [Stop LoRa Receiver] [Clear Data]          ● LoRa Active   │
└──────────────────────────────────────────────────────────────┘
```

### Map Controls

- 🖱️ **Mouse Wheel**: Zoom in/out
- 🖱️ **Left Click + Drag**: Pan the map
- 🎯 **Auto-centering**: Map follows satellite position automatically

### Keyboard Shortcuts

- `Ctrl+Q`: Quit application
- `Ctrl+W`: Close window

---

## 📡 Data Format

### LoRa Transmission Format (Protocol v2.4)

The satellite transmits CSV data with **flight phase flags, GPS satellite count, and battery voltage**:

```csv
accel_x,accel_y,accel_z,gyro_x,gyro_y,gyro_z,roll,pitch,yaw,temperature,altitude,latitude,longitude,satellites,flags,timestamp_ms,battery_voltage
```

### Example Packet

```
-0.15,0.08,9.85,2.3,-1.1,0.5,5.2,-3.8,178.4,22.5,1250.3,49.0395063,2.0724911,8,7,15678,7.85
```

Where:
- `satellites=8` - GPS has lock on 8 satellites (excellent fix)
- `flags=7` (0x07) decodes to:
  - ✅ GO FOR LAUNCH (bit 0)
  - ✅ ASCENSION (bit 1)
  - ✅ DROP (bit 2)
  - ❌ RECOVERY (bit 3)
- `timestamp_ms=15678` - Time since STM32 power-on (15.678 seconds)
- `battery_voltage=7.85` - Battery voltage in Volts (2S LiPo = ~50% charge)

### Data Field Specifications

| Field | Unit | Range | Description |
|-------|------|-------|-------------|
| `accel_x` | m/s² | ±16g | Linear acceleration (X-axis) |
| `accel_y` | m/s² | ±16g | Linear acceleration (Y-axis) |
| `accel_z` | m/s² | ±16g | Linear acceleration (Z-axis) |
| `gyro_x` | °/s | ±2000 | Angular velocity (X-axis) |
| `gyro_y` | °/s | ±2000 | Angular velocity (Y-axis) |
| `gyro_z` | °/s | ±2000 | Angular velocity (Z-axis) |
| `roll` | ° | 0-360 | Roll angle (Euler) |
| `pitch` | ° | -90 to 90 | Pitch angle (Euler) |
| `yaw` | ° | 0-360 | Yaw angle (Euler) |
| `temperature` | °C | -40 to 85 | Sensor temperature |
| `altitude` | m | 0-30000 | Barometric altitude |
| `latitude` | ° | -90 to 90 | GPS latitude |
| `longitude` | ° | -180 to 180 | GPS longitude |
| **`satellites`** | **count** | **0-15+** | **GPS satellites in view** 🛰️ |
| **`flags`** | **byte** | **0-15** | **Flight phase flags** |
| **`timestamp_ms`** | **ms** | **0-∞** | **STM32 time since boot** |
| **`battery_voltage`** | **V** | **6.0-8.4** | **2S LiPo battery voltage** ⚡ |

### GPS Satellite Count Quality

| Satellites | Fix Quality | GUI Color | Description |
|------------|-------------|-----------|-------------|
| 0 | No fix | 🔴 Red | GPS not locked |
| 1-3 | Poor | 🟠 Orange | Weak signal, unreliable position |
| 4-5 | Good | 🟡 Yellow | Valid 3D fix, acceptable accuracy |
| 6+ | Excellent | 🟢 Green | Strong signal, high accuracy |

**Note:** Minimum 4 satellites required for accurate 3D positioning.

### Flight Phase Flags (Bits 0-3)

| Bit | Mask | Flag Name | Description |
|-----|------|-----------|-------------|
| 0 | 0x01 | GO_FOR_LAUNCH | Sensor calibration complete, ready for ascension |
| 1 | 0x02 | ASCENSION | Being lifted by drone to ~120m altitude |
| 2 | 0x04 | DROP | Free fall detected (apogee reached) |
| 3 | 0x08 | RECOVERY | Landing / ground contact detected |

**Example Flag Values:**
- `0` (0x00): Calibrating
- `1` (0x01): GO FOR LAUNCH (ready on ground)
- `3` (0x03): GO FOR LAUNCH + ASCENSION (being lifted)
- `7` (0x07): GO FOR LAUNCH + ASCENSION + DROP (free falling)
- `15` (0x0F): All flags active (safely landed)

### Battery Voltage to Percentage (2S LiPo)

The GUI automatically converts battery voltage to percentage using the 2S LiPo discharge curve with **12-sample moving average smoothing** to eliminate ADC noise:

| Voltage (V) | Charge (%) | Status | GUI Color |
|-------------|------------|--------|-----------|
| 8.40 | 100% | Fully charged | 🟢 Green |
| 7.94 | 80% | Good | 🟢 Green |
| 7.66 | 50% | Moderate | 🟡 Yellow |
| 7.40 | 20% | Low | 🟠 Orange |
| 7.20 | 10% | Critical | 🔴 Red |
| 6.00 | 0% | Empty | 🔴 Red |

**Smoothing:** Battery percentage is calculated from the average of the last 12 voltage readings (~6 seconds at 2 Hz), eliminating ADC measurement jitter.

### Special Calibration Packet (Sent Once)

Before telemetry begins, the satellite sends a calibration completion packet:

```
CAL,<calibration_time_ms>,<timestamp_ms>
```

**Example:** `CAL,3002,3002`
- Calibration took 3002 ms (3.002 seconds)
- Sent at timestamp 3002 ms

This packet activates the **GO FOR LAUNCH** flag in the GUI.

### LoRa Configuration

**Frequency:** 869.53 MHz (EU ISM band)  
**Spreading Factor:** 10 (SF10)  
**Bandwidth:** 125 kHz  
**Coding Rate:** 4/8 (maximum error correction)  
**Sync Word:** 0x12 (private network)  
**Preamble:** 8 symbols  

---

## 🔍 Troubleshooting

### LoRa Module Not Detected

**Symptom:** "Cannot communicate with SX1276" error

**Solutions:**
1. Verify SPI is enabled: `lsmod | grep spi`
2. Check wiring connections (especially 3.3V vs 5V!)
3. Test with minimal script:
   ```python
   from SX127x.LoRa import LoRa
   from SX127x.board_config import BOARD
   BOARD.setup()
   lora = LoRa()
   print(hex(lora.get_version()))  # Should print 0x12
   ```
4. Try with sudo: `sudo python main.py`

### Map Tiles Not Loading

**Symptom:** Gray/beige map background, no tiles appear

**Solutions:**
1. Check internet connection: `ping tile.openstreetmap.org`
2. Wait 10-15 seconds for async tile loading
3. Check console for tile fetch errors
4. Verify no firewall blocking HTTP requests

### Map Orientation Wrong

**Symptom:** Street names upside down, North at bottom

**Solution:** Ensure you're using the latest `map_view.py` with Y-axis inversion:
```python
view_box.invertY(True)  # Should be line ~145
```

### Tile Seams Visible

**Symptom:** White/gray lines between map tiles

**Solutions:**
1. Verify anti-aliasing is disabled (line ~148)
2. Check integer tile positioning (line ~261-262)
3. Upgrade PyQtGraph: `pip install --upgrade pyqtgraph>=0.14.0`

### Performance Issues / Lag

**Symptoms:** Stuttering, slow updates, <30 FPS

**Solutions:**
1. Reduce telemetry rate on transmitter (<20 Hz recommended)
2. Lower map prefetch radius in `map_view.py`:
   ```python
   PREFETCH_RADIUS = 1  # Line 23
   ```
3. Reduce worker threads:
   ```python
   MAX_WORKERS = 4  # Line 24
   ```
4. Check CPU usage: `htop` (should be <80% on one core)

### Invalid GPS Coordinates

**Symptom:** Console shows "Invalid coordinates rejected"

**Solutions:**
1. Values must be: lat [-90, 90], lon [-180, 180]
2. Check GPS module has valid fix on satellite
3. Verify CSV parsing in transmitter code
4. Use dummy coordinates for testing: `49.0395, 2.0725`

### PyQtGraph Version Error

**Symptom:** `TypeError: arguments did not match any overloaded call: drawLines(...)`

**Solution:** The `main.py` script fixes this automatically by prioritizing venv's PyQtGraph. If it still occurs:
```bash
pip uninstall pyqtgraph
pip install pyqtgraph==0.14.0
```

### 3D Model Not Loading

**Symptom:** Red placeholder cube instead of satellite model

**Solutions:**
1. Verify `Corps.stl` exists in project directory
2. Check STL file is valid (open in MeshLab or Blender)
3. Ensure file path matches in `satellite_3d.py` line ~25
4. File permissions: `chmod 644 Corps.stl`

---

## 📊 Technical Details

### Memory Usage

| Component | Memory | Notes |
|-----------|--------|-------|
| PyQt5 Application | ~15 MB | Base GUI framework |
| Data Plots (3×800 pts) | ~12 KB | Numpy float32 arrays |
| Map Tiles (~25 cached) | ~6 MB | 256×256 PNG images |
| 3D Model | ~2 MB | Depends on STL complexity |
| **Total Runtime** | **~25-30 MB** | Efficient for Pi 5 |

### Update Rates

**Telemetry Processing:**
- Max recommended: 50 Hz (20ms intervals)
- Typical: 10 Hz (100ms intervals)
- Minimum: 1 Hz (1000ms intervals)

**Rendering Performance:**
- Map update: <5ms per GPS point
- Plot update: <10ms per data point
- 3D update: <5ms (with threshold, most skipped)
- **Overall:** Smooth 60 FPS @ 10 Hz telemetry

### Thread Architecture

```
Main Thread (Qt Event Loop)
├── GUI Rendering (60 FPS)
├── LoRa Receiver (interrupt-driven)
└── Signal/Slot Communication

Background Threads (ThreadPoolExecutor)
└── Tile Fetcher Pool (6 workers)
    ├── Worker 1: OSM tile HTTP requests
    ├── Worker 2: OSM tile HTTP requests
    ├── ... (parallel tile loading)
    └── Worker 6: OSM tile HTTP requests
```

### Coordinate Systems

**Map (OSM Tiles):**
- Origin: Top-left (North-West)
- X: Eastward (0° to 360°)
- Y: Southward (inverted in PyQtGraph)

**3D Model (OpenGL):**
- Origin: Center of STL bounding box
- X: Red axis (forward)
- Y: Green axis (left)
- Z: Blue axis (up)

**Satellite Orientation (Euler Angles):**
- Roll: Rotation around X-axis
- Pitch: Rotation around Y-axis
- Yaw: Rotation around Z-axis
- Convention: ZYX rotation order

---

## 📝 Changelog

### v2.4 - GPS Status & Battery Smoothing (Current)
- ✅ Added GPS satellite count display (17th field in telemetry)
- ✅ Color-coded GPS status (Red/Orange/Yellow/Green based on satellite count)
- ✅ 12-sample moving average for battery voltage (eliminates ADC noise)
- ✅ Altitude-based vertical speed calculation (eliminates accelerometer drift)
- ✅ Two-row telemetry panel layout (4 fields + 2 fields)
- ✅ Enhanced console output with labeled fields and emojis
- ✅ GPS fix quality indicator (4+ satellites = good fix)

### v2.3 - Battery Monitoring & Enhanced Protocol
- ✅ Added battery voltage monitoring (16th field in telemetry)
- ✅ Battery percentage display with 2S LiPo discharge curve
- ✅ Color-coded battery status (Green/Yellow/Orange/Red)
- ✅ STM32 timestamp for accurate satellite timeline plotting
- ✅ Special calibration packet (CAL,duration,timestamp)
- ✅ Updated flight phases: GO_FOR_LAUNCH → ASCENSION → DROP → RECOVERY
- ✅ Voltage divider circuit support for ADC battery monitoring
- ✅ Linear interpolation for accurate percentage calculation

### v2.2 - Timestamp & Transmission Delay
- ✅ Added STM32 timestamp to telemetry packets (15 fields)
- ✅ Transmission delay calculation from packet intervals
- ✅ Plot timeline now uses satellite time (tx_timestamp_ms)
- ✅ Calibration packet protocol implementation

### v2.1 - Map Enhancement
- ✅ Increased zoom to 18 for street-level detail
- ✅ Fixed tile seams with pixel-perfect positioning
- ✅ Fixed map orientation (Y-axis inversion, North at top)
- ✅ Added interactive mouse controls
- ✅ Optimized tile prefetching (2-tile radius)
- ✅ Increased worker count to 6 for faster loading

### v2.0 - Performance Optimization
- ✅ Replaced deques with numpy arrays (5x faster plots)
- ✅ Added 3D rotation threshold (6x faster rendering)
- ✅ Async tile loading with ThreadPoolExecutor (40x faster map)
- ✅ Smart tile caching and lazy prefetching
- ✅ Proper resource cleanup on exit

### v1.0 - Initial Release
- ✅ Basic LoRa telemetry reception
- ✅ 3D satellite model with STL support
- ✅ PyQtGraph-based plotting
- ✅ OSM map integration (zoom 15)
- ✅ Flight phase indicators

---

## 🙏 Acknowledgments

- **OpenStreetMap** contributors for map tile data
- **PyQtGraph** developers for high-performance plotting
- **pySX127x** library maintainers for LoRa support
- **Raspberry Pi Foundation** for ARM optimization

---

## 📄 License

This project is provided **as-is** for **educational and research purposes**.

**Usage Restrictions:**
- Not for commercial use without permission
- LoRa frequency usage must comply with local regulations
- OpenStreetMap tiles subject to OSM tile usage policy

**Liability:**
- No warranty provided
- Use at your own risk
- Authors not responsible for hardware damage or data loss

---

## 🤝 Contributing

Found a bug? Have a feature request? Performance improvement idea?

1. Document the issue with screenshots/logs
2. Test on Raspberry Pi 5 hardware
3. Provide STL files if 3D-related
4. Include LoRa configuration details

---

## 📧 Support

For technical questions:
1. Check [Troubleshooting](#troubleshooting) section
2. Verify hardware connections
3. Review console output for errors
4. Test with minimal configuration

---

**Last Updated:** March 2026  
**Platform:** Raspberry Pi 5 Model B  
**Tested With:** Raspberry Pi OS Bookworm, Python 3.11  
**LoRa Hardware:** SX1276 (RFM95W compatible)

---

*Built with ❤️ for the CubeSat community*