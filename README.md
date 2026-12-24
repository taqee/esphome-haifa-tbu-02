# ESPHome for the haifa TBU-02 Wi-Fi double socket

A UK double wall socket with two USB ports and two buttons. Each outlet and the USB ports have their own
switch in Home Assistant, and the two buttons work without Wi-Fi.

This is the **Wi-Fi** version with an ESP8266. Zigbee sockets that look the same will not work with it.

The [Milfra TBU02](https://templates.blakadder.com/milfra_TBU02.html) looks the same and uses the same pins. That page
warns that newer units have a different Wi-Fi module, so check for an ESP8266EX on the board before flashing.

> **Status:** the pins and logic come from the configuration running on eight of these sockets with ESPHome
> 2026.12.2. This package is a cleaned-up copy of it and has not been flashed to a socket yet.

## Use it

Copy [example.yaml](example.yaml), or add this to your own YAML:

```yaml
packages:
  socket: github://taqee/esphome-haifa-tbu-02/haifa-tbu-02.yaml@main
```

To turn the light off from midnight to 05:00:

```yaml
substitutions:
  led_night_off: "true"
```

## Pins

| GPIO | Function |
|---|---|
| 12 | Right outlet relay |
| 13 | Left outlet relay |
| 14 | USB power |
| 5 | Right button (active low) |
| 16 | Left button (active low) |
| 4 | Status light (active low) |

The stock firmware's configuration lists the same pins.

## Behaviour

- After a power cut each output returns to its last state. If there is none saved, it stays off.
- A change is saved to flash within 30 seconds, so one made just before a power cut can be lost.
- The light is on when Wi-Fi is connected and blinks when it is not.

## Safety

The socket carries mains voltage. Turn the power off at the breaker before you remove it from the wall, and never
connect a USB-UART adapter while it is connected to mains.

## License

[MIT](LICENSE)
