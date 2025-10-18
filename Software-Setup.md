# 💻 Software Setup

## Option 1: Arduino IDE (Recommended)

1. **Clone or download the repository:**
   ```bash
   git clone https://github.com/Techposts/AmbiSense.git
Install Required Libraries:

Adafruit NeoPixel

ArduinoJson

WebServer

WiFi

LD2410

Configure IDE Settings:

Board: ESP32C3 Dev Module

Flash Size: 4MB

Upload Speed: 921600

Upload and Connect:

Connect to WiFi “AmbiSense” (password: 12345678)

Open your browser and go to: http://192.168.4.1

Option 2: Precompiled Binaries
Install esptool:

bash
Copy code
pip install esptool
Flash Firmware to the Device:

bash
Copy code
esptool.exe --chip esp32c3 --port COM3 --baud 921600 \
  write_flash -z \
  0x0 bootloader.bin \
  0x8000 partitions.bin \
  0x10000 firmware.bin