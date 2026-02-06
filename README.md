# TOPST Internship – Embedded Autonomous Driving System

This repository contains the results of a **fabless internship program project** focused on  
**embedded autonomous driving system integration** using the **Telechips TOPST platform**.

The project emphasizes **system-level understanding**, **multi-board integration**, and  
**CAN-based communication**, rather than isolated algorithm development.

---

## 📌 Project Overview

The main goal of this project was to design and implement an **autonomous driving system architecture**
by integrating multiple embedded boards, each with a clear responsibility.

Instead of building all functions on a single board, the system was intentionally separated into
perception, decision-making, and execution layers to reflect a **real-world automotive embedded system structure**.

### Key Objectives
- Understand the overall flow of an embedded autonomous driving system
- Implement reliable **CAN communication** between control boards
- Integrate perception results into decision logic
- Translate decisions into real physical control (motor, steering, braking)

---

## 🧩 System Architecture

The system is composed of three main boards:

### 1️⃣ AI-G Board (Perception)
- Runs **YOLOv8-based object detection**
- Detects pedestrians and vehicles from camera input
- Extracts bounding box information and object classes
- Sends processed detection results to the D3-G board via **Ethernet socket communication**

### 2️⃣ D3-G Board (Decision & Control Logic)
- Acts as the **central controller** of the system
- Receives:
  - Object detection results from AI-G
  - Lane-related information (OpenCV-based processing)
- Performs:
  - Object priority 판단 (사람 > 차량)
  - 위험 상황 판단 (접근 거리, 위치 변화)
  - 주행 / 감속 / 회피 / 긴급제동 결정
- Sends control commands to VCP-G using **CAN communication**
- Uses a **multi-threaded structure** to keep perception, communication, and decision logic responsive

### 3️⃣ VCP-G Board (Execution)
- Receives CAN messages from D3-G
- Interprets CAN IDs as functional control commands
- Directly controls:
  - Motor
  - Steering
  - LEDs (for debugging and status indication)
- Executes the physical actions determined by D3-G

---

## 🔗 Communication Design

### Ethernet (AI-G ↔ D3-G)
- Used for high-bandwidth data transfer
- Object detection results are serialized and transmitted using socket communication
- Separation of perception and decision layers improves scalability and stability

### CAN Communication (D3-G ↔ VCP-G)
- CAN ID is treated not just as an identifier, but as a **functional control interface**
- Priority-based control design:
  - Critical commands (emergency brake) must be handled before non-critical ones
- Emphasis on:
  - Reliability
  - Deterministic behavior
  - Clear command semantics

---

## 🛠️ Development Environment

- Embedded Linux (D3-G, AI-G)
- FreeRTOS (VCP-G / R5 core)
- Python (AI-G inference, IPC examples)
- C / C++ (CAN driver, control logic)
- Tools:
  - Yocto
  - Bitbake
  - SSH / MobaXterm
  - VSCode + WSL
  - Git / GitHub

---

## ⚠️ Challenges & Lessons Learned

### 1. CAN Communication Is a System Design Problem
- CAN ID design directly affects system priority and safety
- Control logic must consider message ordering and queue behavior

### 2. Board Bring-up & Environment Issues
- CAN communication failures required:
  - Board state comparison
  - Driver-level verification
  - Step-by-step isolation of problem scope

### 3. Importance of System-Level Thinking
- Autonomous driving is not just an algorithm problem
- Stability, timing, and communication reliability are equally important
- Separating roles across boards made debugging and reasoning much clearer

---

## 🚀 Future Work

- Improve object tracking across frames
- More robust risk estimation based on object size and motion
- Refined steering control during avoidance maneuvers
- Full autonomous driving loop with recovery after obstacle avoidance

---

## 📝 Notes

This project was conducted as part of a **hands-on fabless internship program**.
The focus was on **learning through integration**, real embedded constraints,
and understanding how individual components come together to form a complete system.
