# SEN0311 (Ultrasonic) Sensor Node

This repository contains the ESPHome configuration (`a02yyuw` platform) and ROS 2 driver for the DFRobot SEN0311 Ultrasonic distance sensor.

## Directory Structure
- `firmware/`: Contains the ESPHome configuration (`atomlite-distance.yaml`) and related files for the [Atom Lite board](https://shop.m5stack.com/products/atom-lite-esp32-development-kit) with [Grove cable](https://docs.m5stack.com/en/accessory/cable/grove_cable) to the [SEN0311 sensor](https://wiki.dfrobot.com/sen0311/).

- `ros_node/`: Contains the `sen0311_driver` ROS 2 package to interface with the sensor over HTTP.

## Sensor Wiring

For full specs see [Atom Lite Documentation](https://docs.m5stack.com/en/core/Atom-Lite) and [SEN0311 Wiki](https://wiki.dfrobot.com/sen0311/#tech_specs).

| Sensor Wire | Jumper Wire | M5 Grove Cable | Atom Lite Pin | Function |
| ----------- | ----------- | -------------- | ------------- | -------- |
| Red         | Red         | Red            | 5V            | VCC      |
| Black       | Brown       | Black          | GND           | GND      |
| Blue (RX)   | Yellow      | Yellow         | GPIO26        | ESP32 TX |
| Green (TX)  | White       | White          | GPIO32        | ESP32 RX |

## Build and Flash Instructions

Run from the `firmware/` directory:
```bash
pixi run compile
pixi run upload
```

## Network Configuration

The sensor is configured to use a static IP address (`192.168.40.21`) on a private network. Use `firmware/secrets.yaml` to set the network credentials. To switch to a different network, update `firmware/secrets.yaml` or use the ESPHome captive portal.

Format of `firmware/secrets.yaml`:
```yaml
wifi_ssid: "YourWiFiSSID"
wifi_password: "YourWiFiPassword"
```

## ROS 2 Node
The corresponding ROS 2 node for this sensor is `sen0311_node`. It polls the ESPHome web server to retrieve distance measurements (converted from mm to meters) and publishes them as a `sensor_msgs/Range` message.

- **Default IP:** `192.168.40.21`
- **ESPHome Endpoint:** `/sensor/distance`
- **Output Topic:** `/sen0311/range` (Range in meters)
- **Frame ID:** `sen0311_link` (configurable via ROS parameter `frame_id`)

### Usage
Run the node (after building `ros_node/` inside your ROS 2 workspace with `colcon build`):
```bash
source <ROS Workspace>/install/setup.bash
ros2 run sen0311_driver sen0311_node --ros-args -p sensor_ip:="192.168.40.21"
```

## Setup Instructions
1. (Recommended, not necessary) Connect the M5 Atom Lite to a PC and flash it with the factory firmware.
2. Go to `web.esphome.io` and connect to your desired Wi-Fi network. Check the device IP and modify `firmware/atomlite-distance.yaml` and `ros_node/sen0311_driver/sen0311_node.py` to reflect this.
3. Compile and flash the firmware using pixi (from the `firmware/` directory):
   ```bash
   pixi run compile
   pixi run upload --device {ip_address}
   ```
4. Verify that the device runs properly, either by checking the web server, endpoint (`curl -s http://<device_ip>/sensor/distance`), or ROS node (if something isn't working, debugging in this order is recommended).
