# VITALINK
A weather-adaptive heat-strain monitoring system for construction workers. A light wearable measures heart rate and skin temperature. A site hub measures air temperature and humidity and acts as the gateway to the cloud. The cloud combines the body and weather data and decides one of three alert stages, which reach the worker as vibration and the supervisor as a dashboard message.

# Objective
To design and prototype a low-cost, lightweight wearable monitoring system for construction workers. It combines body measurements with site weather, processes them in the cloud, and gives each worker a staged vibration alert while keeping the supervisor informed.
# System Architecture
<p align="center">
  <img width="600" alt="architecture" src="https://github.com/user-attachments/assets/69595931-8061-43ce-8e55-298068a99d26" />
</p>
# **Components**

| Unit | Component | Role |
| :--- | :--- | :--- |
| Wearable node | Seeed Studio XIAO nRF52840 | Controller: reads the sensors over I2C,  motor control, BLE radio, sleeps between readings |
| Wearable node | MAX30102 | Heart rate (optical, red and infrared light) |
| Wearable node | STS35 | Skin temperature, pressed against the skin |
| Wearable node | Vibration module | Small motor with driver, 3 alert stages |
| Wearable node | LiPo battery, 100 to 200 mAh | Power |
| Hub and gateway | Raspberry Pi | Receives BLE data, adds weather, uploads to the cloud, relays alerts back |
| Hub and gateway | DHT11 | Air temperature and humidity |
| Hub and gateway | Hub power | Mains or battery |
| Hub and gateway | Buzzer, LED | Site alert |
| Cloud | Cloud | MQTT or HTTPS from the gateway |
| Supervisor dashboard | Supervisor dashboard and alerts | Worker status, weather, alert messages |
