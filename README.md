# RESQDROP – Drone-Assisted Deployable Mesh Network
Smart India Hackathon 2025

Problem Statement ID: SIH25122

Theme: Disaster Management

Category: Hardware

Team Name: RESQDROP

# Problem Statement

During natural disasters, cellular networks fail, leaving victims unable to communicate their location, condition, or needs to rescue teams.
As a result, search and rescue forces must manually sweep vast areas—wasting time, resources, and lives.

There is no efficient way to determine:

Where survivors are located

How many are in critical condition

What essential resources (food, water, medical) are urgently required


# Our Solution: RESQDROP

A two-part system combining drone reconnaissance and deployable mesh communication nodes.

1️⃣ Drone Reconnaissance

Autonomous drones equipped with RGB + thermal cameras survey disaster-hit areas.
An AI model (YOLO + thermal fusion) detects deployable spots such as rooftops, open fields, or towers.

2️⃣ Deployable Communication Nodes

At identified safe locations, the drone drops small communication nodes.

Each node features:

   Wi-Fi Hotspot & Captive Portal → Victims connect and fill a rescue form

   GPS Module (NEO-6M) → Automatically tags its exact location

   LoRa Radio (SX1262) → Transmits victim data via LoRa mesh network to the Receiver Node with rescue teams
 
   The receiver node collects all data and displays it on a dashboard for rapid rescue coordination.


# Technical Overview

Drone System

| Component    | Description                                                                                  |
| ------------ | -------------------------------------------------------------------------------------------- |
|   Hardware   | Raspberry Pi 5, ESP32 Dev Board, MPU6050, Pi Camera V3, NEO-6M GPS, BMP388, NRF24L01         |
|   Software   | ML-based deployable spot detection using YOLO + thermal fusion, Drone telemetry via NRF24L01 |


Communication Nodes

| Component    | Description                                                                                                   |
| ------------ | ------------------------------------------------------------------------------------------------------------- |
|   Hardware   | HT-CT62 (ESP32-C3 + SX1262), WeMOS D1 Mini, NEO6M GPS, LiPo + Solar Charger                                   |
|   Software   | Wi-Fi AP + Captive Portal for form submission, LoRa Mesh firmware (TTL, ACK, deduplication, CBOR compression) |


# Technologies Used

Embedded Platforms: ESP32-C3, Raspberry Pi 5, ESP32 Devkit

Networking: LoRa (SX1262), Wi-Fi AP (ESP8266)

Sensors: GPS (NEO6M), BMP388 (altitude), MPU6050 (stability)

Machine Learning: YOLO + thermal image fusion

Software Frameworks: Meshtastic (LoRa mesh base), Python, Arduino, C++, HTML, CSS, JS

Compression & Optimization: CBOR encoding for compact payloads


# Feasibility & Viability


Components are low-cost and easily available

LoRa mesh networks are proven for long-range disaster communication

Wi-Fi captive portals are compatible with all smartphones


# Challenges & Risk Mitigation

| Challenge               | Mitigation                                                       |
| ----------------------- | ---------------------------------------------------------------- |
| LoRa airtime congestion | Use compact payloads with CBOR compression and TTL deduplication |
| GPS inaccuracies        | Combine drone drop coordinates with node GPS data                |
| Power management        | Solar trickle charging + Wi-Fi duty cycling                      |
| Network resilience      | Use redundant backup nodes to maintain mesh continuity           |

# Impact & Benefits

| Type                | Benefit                                                                                        |
| ------------------- | ---------------------------------------------------------------------------------------------- |
|   Social            | Victims can communicate needs quickly, saving lives                                            |
|   Economic          | Reduces unnecessary rescue resource deployment                                                 |
|   Environmental     | Solar-powered, reusable modules                                                                |
|   Innovative Edge   | First integration of drone ML detection + Wi-Fi captive portal + LoRa mesh for disaster rescue |


