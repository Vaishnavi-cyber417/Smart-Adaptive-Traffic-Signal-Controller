# Smart Adaptive Traffic Signal Controller

A smart traffic management system that dynamically adjusts traffic signal timings using **mmWave Radar**, **edge computing**, and **adaptive scheduling**. The system is designed specifically for Indian traffic conditions, reducing congestion while ensuring priority passage for emergency vehicles.

---

## Overview

Traditional traffic lights rely on fixed timers that cannot adapt to real-time traffic demand. This project proposes an adaptive controller that continuously monitors traffic density, queue lengths, and waiting times to allocate green signals intelligently.

The system also detects approaching emergency vehicles using acoustic sensors and safely preempts signal timings to provide a clear route.

---

## Problem Statement

Current traffic signal systems suffer from:

- Fixed-time signal operation
- Poor adaptation to traffic fluctuations
- Long waiting times
- Queue spillback between intersections
- Lack of emergency vehicle prioritization
- High fuel wastage and emissions

---

## Proposed Solution

The system combines:

- mmWave Radar for vehicle detection
- Acoustic siren detection for emergency vehicles
- Edge computing for local decision making
- Adaptive priority-based signal allocation
- Fail-safe fixed timer fallback

Unlike camera-based systems, radar works reliably during:

- Rain
- Fog
- Night
- Poor visibility

---

## Features

- Real-time adaptive traffic signal control
- Queue length estimation
- Vehicle density measurement
- Waiting-time based fairness
- Starvation prevention
- Emergency vehicle detection
- Green time optimization
- Spillback detection
- Wireless edge communication
- Safe fallback mode during sensor failures

---

## System Architecture

Sensors:

- TI IWR6843 mmWave Radar
- MEMS Microphone

Controller:

- MSP432 Microcontroller

Communication:

- CC1352P Wireless MCU

Output:

- Traffic Signal Controller

---

## Priority Algorithm

Each approach receives a priority score based on:

Priority = α × Density + β × Waiting Time + Emergency Weight

where:

- Density improves throughput
- Waiting time guarantees fairness
- Emergency weight immediately overrides normal traffic

Additional mechanisms:

- Starvation prevention
- Queue spillback handling
- Dynamic green time allocation
- Maximum waiting time enforcement

---

## Hardware Components

- TI IWR6843 mmWave Radar
- MSP432E401Y Microcontroller
- CC1352P Wireless MCU
- MEMS Microphone
- Relay Driver
- Existing Traffic Signal Infrastructure

---

## Estimated Cost

Approximate implementation cost per junction:

**₹5,300 – ₹6,300**

---

## Advantages

- Works in all weather conditions
- No cloud dependency
- Low latency decisions
- Scalable architecture
- Reduced congestion
- Lower fuel consumption
- Reduced emissions
- Faster emergency response

---

## Future Scope

- Connected smart intersections
- Inter-junction communication
- Predictive traffic management
- City-wide adaptive traffic network
- AI-based traffic forecasting

---

## Team

- Vaishnavi Singh
- Lavanya Sharma
- Radhika Chopra
- Shreya Birmechha

---

## Technologies Used

- Edge Computing
- mmWave Radar
- Embedded Systems
- Wireless Communication
- Traffic Signal Optimization
- Adaptive Scheduling
- Priority-Based Algorithms

---

## License

This repository is intended for educational and research purposes.
