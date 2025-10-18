# 💻 Software Setup

## Option 1: Arduino IDE (Recommended)

### 1. Clone or Download the Repository
```bash
git clone https://github.com/Techposts/AmbiSense.git
```

### 2. Install Required Libraries
- Adafruit NeoPixel
- ArduinoJson
- WebServer
- WiFi
- LD2410

### 3. Configure IDE Settings
- **Board:** ESP32C3 Dev Module
- **Flash Size:** 4MB
- **Upload Speed:** 921600

### 4. Upload and Connect
1. Upload the code to your ESP32C3
2. Connect to WiFi network **"AmbiSense"** (password: `12345678`)
3. Open your browser and navigate to: **http://192.168.4.1**

---

## Option 2: Precompiled Binaries

### 1. Install esptool
```bash
pip install esptool
```

### 2. Flash Firmware to the Device
```bash
esptool.exe --chip esp32c3 --port COM3 --baud 921600 \
  write_flash -z \
  0x0 bootloader.bin \
  0x8000 partitions.bin \
  0x10000 firmware.bin
```

> **Note:** Replace `COM3` with your actual serial port (e.g., `/dev/ttyUSB0` on Linux/Mac)