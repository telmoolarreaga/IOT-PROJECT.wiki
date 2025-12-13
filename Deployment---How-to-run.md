# Deployment / How to Run

This page explains how to set up and run the Smart Study Spot project.

## Requirements
- Raspberry Pi with Raspberry Pi OS
- Grove Base Hat
- Sensors:
    - 2 x Grove light sensors (A0, A2)
    - 2 x Grove ultrasonic sensors (D16, D18)
    - 2 x Grove buttons (D24, D26)
- Python 3

## Python dependencies
Install the required libraries:

`pip3 install influxdb-client grove.py`

## Configuration
1. Connect the sensor to the Raspberry Pi:
   * Light sensors to analog ports (A0 and A2)
   * Ultrasonic sensors to digital ports (D16 and D18)
   * Buttons to GPIO pins (D24 and D26)
2. Update the InfluxDB configuration in the script:
   * url
   * token
   * org
   * bucket

## Execution
Run the script:

`python hilo.py`

The script continuously reads sensor data every second and updates the occupancy state for each desk.
