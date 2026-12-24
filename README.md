English | [简体中文](README_CN.md)

ChargingSafety

An IoT-based charging safety monitoring and control system designed for electric bicycle charging stations.

Project Overview

This project explores a low-cost approach to charging safety through real-time monitoring, overcurrent protection, and remote device management.

The initial MVP uses simulated charging data and embedded hardware to validate system functionality.

Core Features

* Real-time voltage, current, and power monitoring
* Overcurrent warning and automatic power cutoff
* Remote monitoring and reset control
* Embedded LED status indication
* MQTT-based bidirectional communication

Technology Stack

* Hardware: BearPi-Pico H3863
* Operating System: OpenHarmony
* Embedded Development: C
* Communication: Wi-Fi / MQTT
* Cloud Platform: Huawei Cloud IoTDA
* Mobile Application: Android (planned)

Development Roadmap

* [x]	Cloud infrastructure and device registration
* [x]	MQTT communication verification
* [ ]	Embedded firmware development
* [ ]	Charging safety control logic
* [ ]	Android application development
* [ ]	System integration and testing
* [ ]	Multi-device load management

Development Status

Work in progress.

This project is currently an educational engineering prototype using simulated charging data. It is not intended for direct deployment in real-world charging infrastructure.
