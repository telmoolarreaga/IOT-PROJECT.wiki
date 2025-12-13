- **Sensing layer**
   - Grove light sensor
   - Grove ultrasonic distance sensor
   - Grove button (pressure sensor)

- **Edge processing**
   - Raspberry Pi
   - Python script with multithreading (one thread per desk)

- **Data and communication layer**
   - InfluxDB Cloud (time-series database)
   - MQTT-based data publishing (via InfluxDB client)

- **Application layer**
   - Grafana dashboard
   - Real-time desk occupancy visualization
