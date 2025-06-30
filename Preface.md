This project demonstrates a real-time object detection solution leveraging a Raspberry Pi and a powerful PC, interconnected via the MQTT messaging protocol.

![ProgettoArchitettura](https://github.com/user-attachments/assets/de08f760-d883-4884-97fd-fdb525b02afd)

The system operates with two primary components:

*   **Raspberry Pi Application (rpi_app):** Responsible for capturing live video feeds (e.g., from a camera connected to the RPi) and transmitting raw image data to the central MQTT broker.
*   **PC Application (pc_app):** Subscribes to the raw image stream, performs advanced object detection using YOLO (You Only Look Once) models, and then publishes the detected object labels and bounding box information back to the MQTT broker. This application utilizes the PC's GPU for accelerated processing.

The Mosquitto MQTT broker acts as the communication backbone, facilitating seamless data exchange between the Raspberry Pi and the PC. This setup allows for flexible deployment and scalability, enabling the use of edge devices for data collection while centralizing heavy-duty analytics.

Throughout this wiki, you will find detailed instructions on setting up each component, configuring environment variables, deploying the Dockerized applications, and troubleshooting common issues. We aim to provide a comprehensive guide for anyone looking to understand, replicate, or extend this distributed object detection framework.