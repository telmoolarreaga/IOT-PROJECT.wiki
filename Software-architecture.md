# Software architecture

The Smart Study Spot software runs on a Raspberry Pi and reads data from the sensors in real time.

## Main components

- **Sensor reading script (`hilo.py`):**
    - Reads all sensors every second.
    - Uses multithreading: one thread per desk.
    - Applies sensor-fusion logic:
        - If at least 2 out of 3 sensors are active, the desk is considered occupied.

- **Data transmission:**
    - Sends occupancy data via MQTT.
    - Data is structured as JSON and stored in InfluxDB Cloud.

- **Edge processing:**
    - Raspberry Pi processes sensor readings locally before sending to the cloud.
    - Reduces false positives and negatives using simple logic rules.

## Data flow
Sensors --> Rasperry Pi (local logic) --> InfluxDB cloud --> Grafana dashboard

