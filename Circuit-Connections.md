# 🔌 Circuit Connections

## ESP32-C3 SuperMini ↔ LD2410 Radar

| ESP32-C3 Pin | LD2410 Pin | Function |
|---------------|-------------|-----------|
| GPIO3 (RX) | TX | Serial Communication |
| GPIO4 (TX) | RX | Serial Communication |
| 5V | VCC | Power |
| GND | GND | Ground |

## ESP32-C3 SuperMini ↔ WS2812B LED Strip

| ESP32-C3 Pin | WS2812B Pin | Function |
|---------------|--------------|-----------|
| GPIO5 | DIN | Data Signal |
| 5V | VCC | Power |
| GND | GND | Ground |

## ⚠️ Power Notes
- Use a **5V 2A+ supply** for LED strips longer than 50 LEDs  
- Each LED consumes ~60mA at full brightness  
- Connect power directly to the LED strip for long runs  

<p align="center">
  <img src="https://github.com/Techposts/AmbiSense/blob/main/Assets/circuit-diagram.svg" width="800" alt="Circuit Diagram">
</p>
