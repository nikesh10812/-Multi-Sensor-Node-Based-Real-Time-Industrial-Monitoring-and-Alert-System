# 🚀 Multi Sensor Node Based Real-Time Industrial Monitoring and Alert System

---

## 📌 Overview

This project presents a **real-time industrial monitoring system** using multiple ESP32-based sensor nodes, CAN bus communication, and IoT integration.

The system continuously monitors environmental and machine parameters and generates alerts during abnormal conditions. It follows a **distributed architecture**, where multiple nodes communicate with a central server for monitoring and visualization.

---

## 🎯 Problem Statement

Industrial systems often lack real-time monitoring, which leads to:

* ⚠️ Delayed fault detection
* ⚠️ Equipment damage
* ⚠️ Safety risks

✅ This project provides a **reliable, scalable, and real-time solution**.

---

## 🧠 System Architecture

### 🔹 Sensor Nodes (ESP32)

* Collect environmental & machine data
* Display data on OLED
* Generate local alerts (buzzer/LED)

### 🔹 CAN Communication (MCP2515)

* Reliable node-to-node communication
* Noise-resistant (industrial use)

### 🔹 Central Server (Raspberry Pi 5)

* MQTT broker
* Data processing & storage
* Alert generation

### 🔹 Cloud Visualization

* Node-RED dashboard
* Real-time monitoring

---

## ⚙️ Technologies Used

### 🔸 Hardware

* ESP32 Microcontroller
* MCP2515 CAN Module
* Raspberry Pi 5
* Sensors:

  * Temperature & Humidity (SHT40, BMP280)
  * Flame Sensor
  * Shock/Vibration Sensor
  * LDR (Laser interruption detection)
  * INA219 (Power monitoring)

### 🔸 Software

* Arduino IDE (Embedded C)
* FreeRTOS
* MQTT Protocol
* Node-RED
* Raspberry Pi OS

---

## 🔄 Working Principle

### 📍 Step 1: Data Collection

* Temperature
* Humidity
* Shock/Vibration
* Fire detection
* Electrical parameters

### 📍 Step 2: Local Processing

* ESP32 processes data
* Displays on OLED
* Triggers alerts

### 📍 Step 3: CAN Communication

* Data transmitted using MCP2515
* SPI interface used

### 📍 Step 4: IoT Communication

* MQTT over Wi-Fi
* Data sent to Raspberry Pi

### 📍 Step 5: Monitoring & Alerts

* Node-RED dashboard
* Excel data logging
* Alert generation

---

## 💻 Code Description

### 📁 Project Structure

* `NODE1/` → Sensor node
* `NODE2/` → CAN + MQTT node
* `NODE3/` → Additional node

### 🔹 CAN IDs Used

* `0x101` → Temperature
* `0x102` → Shock
* `0x103` → Laser status

---

## 🚨 Key Features

* ✅ Real-time monitoring
* ✅ Distributed sensor nodes
* ✅ Reliable CAN communication
* ✅ IoT-based cloud monitoring
* ✅ Alert system (LED + buzzer)
* ✅ Data logging & visualization

---

## 📊 Applications

* Industrial safety monitoring
* Smart factories (Industry 4.0)
* Machine health monitoring
* Fire & hazard detection

---

## 📄 Project Report

📎 Refer: `Project_Report.pdf`

---
