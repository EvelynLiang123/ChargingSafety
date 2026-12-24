English | [简体中文](DEVLOG_CN.md)

Development Log

Day 01 — 2026-12-24

Objective

Set up the cloud infrastructure and validate bidirectional MQTT communication.

Completed Tasks

* Configured Huawei Cloud IoTDA instance.
* Created the product, device, and service model with eight monitoring properties.
* Configured MQTTX connection and device authentication.
* Successfully reported simulated charging data.
* Successfully received the remote Reset command.

Design Decisions

* Adopted an MVP-first development strategy.
* Used simulated data to reduce hardware development costs.
* Prioritized single-device charging safety control.
* Reserved multi-device load management for future development.

### Test Results

| Test | Result |
|---|---|
| Device connection | PASS |
| Property reporting | PASS |
| Remote command reception | PASS |
| Command execution and response | Pending |

Next Steps

* Develop H3863 embedded firmware.
* Implement charging state simulation and overcurrent protection logic.
* Implement LED status indication and device-side MQTT communication.
