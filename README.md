# esp-tesla-ble
Ble controll over your Tesla via Esp32  
ESP32 TTGO LCD  
2 dashboards, switch by using button 1 on esp32 ttgo lcd  
<img width="632" height="358" alt="image" src="https://github.com/user-attachments/assets/fad92419-eda5-4b83-8c9d-72355a6ccc00" />  
<img width="613" height="358" alt="image" src="https://github.com/user-attachments/assets/840c8db9-02e2-435f-beb6-45901d9d5291" />  

## ESPHOME
Create new device in ESPHOME using the provided YAML  

use esp-tesla-ble-display.yaml for esp32 ttgo with lcd  
use esp-tesla-ble.yaml for generic esp32 without screen  

Upload the 2 image files to your esphome directory in HA (\config\esphome\car_150x75.jpg and \config\esphome\tesla_header.png)  
Start your ESP and add to Home Assistant via the Esphome integration

## Adding your Car
Follow the instructions about the VIN and MAC address from the original code owner.  
https://github.com/yoziru/esphome-tesla-ble
