# Needed Material

To set up and run the Project, you will need the following hardware and software components:

## Hardware

*   **Raspberry Pi:**
    *   A Raspberry Pi board capable of running Docker.
    *   A microSD card (minimum 16GB recommended), or a USB boot supported USB drive.
*   **LED Lights and Resistors:**    
    *   Two LED lights are needed to display the detection results.
    *   Two resistors (typically 220 ohms) to limit the current through the LEDs.
*   **Breadboard and Jumper Wires:**
    *   A breadboard for easy circuit assembly.
    *   Jumper wires to connect the Raspberry Pi GPIO pins to the LEDs and resistors
*   **USB Webcam:**
    *   A compatible USB webcam is needed to capture video feeds.
*   **Personal Computer (PC):**
    *   A desktop or laptop computer with sufficient processing power.
    *   **NVIDIA GPU (Recommended):** For optimal performance in object detection, an NVIDIA graphics card with CUDA support is highly recommended.
*   **Network Equipment:**
    *   An Ethernet switch or Wi-Fi router to connect the Raspberry Pi and PC to the same network.
    *   Ethernet cables (if using wired connections).

## Software

*   **Docker:**
    *   Installed on both your Raspberry Pi and your PC.
*   **Docker Compose:**
    *   Installed on both your Raspberry Pi and your PC.
*   **NVIDIA Container Toolkit (for PC only):**
    *   Necessary to use an Nvidia GPU with a docker container.
*   **Any Docker Supported Linux Distribution:**
    *   On both the RPi and PC, you can use need any Linux distribution that supports Docker.