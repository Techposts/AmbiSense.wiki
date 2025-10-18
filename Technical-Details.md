# 🧠 Technical Details

## 🔧 Hardware
- ESP32-C3 (WiFi + Bluetooth)
- LD2410 (24GHz radar, up to 6m)
- WS2812B LED support (up to 2000 LEDs)

## 💻 Software
- Framework: Arduino Core for ESP32  
- Data Storage: EEPROM with CRC validation  
- Communication: UART, ESP-NOW, WiFi  

## 📡 Network
- WiFi + Access Point modes  
- ESP-NOW range up to 100m  
- mDNS for easy access (`http://ambisense.local`)

## 🔒 Privacy
- Local processing, no cloud dependency  
- Radar detection = no camera required  

## ⚡ Performance
- Response time <50ms  
- Update rate 20Hz  
- Power <500mA @5V (30 LEDs active)
