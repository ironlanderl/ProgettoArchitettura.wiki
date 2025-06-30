# How to Connect the LED

This page explains how to connect the LED(s) to your Raspberry Pi for visual feedback from the `rpi_app`.

## GPIO Pins Numbering

The `rpi_app` uses the `gpiozero` library, which uses the **BCM (Broadcom SOC channel) pin numbering**. This is different from the physical pin numbers on the Raspberry Pi header. Always refer to a Raspberry Pi GPIO pinout diagram (such as [this](https://pinout.xyz/)) to ensure you are connecting to the correct pin.

## LED Connections

The `rpi_app` is configured to use the following GPIO pins for LEDs:

*   **LED 1:** BCM Pin 4
*   **LED 2:** BCM Pin 17

**Detailed Steps:**

1.  **Identify LED Legs:** The longer leg of an LED is the anode (positive), and the shorter leg is the cathode (negative).
2.  **Connect Resistor:** Connect one end of the resistor to the cathode of the LED.
3.  **Connect to GND:** Connect the other end of the resistor to a Ground pin on your Raspberry Pi.
4.  **Connect to GPIO Pin:** Connect the anode of the LED directly to the desired GPIO pin on your Raspberry Pi.

### Connection Example
![KiCad Connection Example](https://github.com/user-attachments/assets/8eb775cd-2df2-46be-b34d-8586a987e56a)

*This is an example of a connection with two LEDs, drawn in KiCad.*