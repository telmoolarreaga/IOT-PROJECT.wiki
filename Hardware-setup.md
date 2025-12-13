# Hardware setup

The Smart Study Spot system uses the following sensors for each desk:

- **Distance sensor (ultrasonic):** detects the presence of a person in front of the desk.
- **Light sensor:** detects desk activity such as a laptop screen or desk lamp.
- **Pressure sensor (button):** placed on the chair and activated when someone sits down.

## Sensor connections

- **Desk 1**
    - Light sensor: analog port A0
    - Ultrasonic sensor: digital port D16
    - Button: GPIO pin D24
- **Desk 2**
    - Light sensor: analog port A2
    - Ultrasonic sensor: digital port D18
    - Button: GPIO pin D26

## Notes
- All sensors are connected to the Raspberry Pi via the Grove Base Hat.
- Make sure the pins correspond to the ones configured in the Python script.
