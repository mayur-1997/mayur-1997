# Hi, I'm Mayur 👋

Ph.D. candidate in Electrical and Computer Engineering at **NC State University** (May 2027), advised by Prof. Edgar Lobaton in the Active Robotic Sensing (ARoS) Lab. I work on **embedded AI, on-device ML and ML for wearable health**: how cough and speech reach a body-worn sensor, how well audio foundation models read those signals, and how to run them on microcontrollers.

- 🔬 **Research:** audio foundation models on wearable sensors · TinyML (INT8, distillation) on MCUs · FEM simulation of body acoustics
- 🛠️ **Embedded:** FreeRTOS C firmware on MAX78000, STM32 and ESP32 · custom wearable PCBs
- 💼 **Open to:** spring 2027 internships and full-time roles from May 2027 in embedded AI, on-device ML and ML for wearable health

## Embedded AI on wearables

| Repository | What it is |
|---|---|
| [bcough](https://github.com/mayur-1997/bcough) | Chest-worn bone-conduction cough detection on the MAX78000: INT8 CNN in 90 KB peak RAM, 15–16 ms per inference (MDPI Electronics 2026) |
| [Multimodal-Cough-Detection-On-Edge](https://github.com/mayur-1997/Multimodal-Cough-Detection-On-Edge) | Audio + IMU cough detection with an on-device out-of-distribution filter on the MAX78000 (IEEE EMBC 2026, co-author; fork of Feiya Xiang's repo) |
| [Edge-to-Cloud-Framework-for-Wearable-Devices](https://github.com/mayur-1997/Edge-to-Cloud-Framework-for-Wearable-Devices) | ESP32-C3 BLE firmware, Flutter iOS app and AWS backend for loss-tolerant wearable data upload |

## Foundation-model benchmarks

| Repository | What it is |
|---|---|
| [bcoughbench](https://github.com/mayur-1997/bcoughbench) | 5 respiratory audio foundation models under 5 simulated body-coupled sensors; mean AUROC falls from 0.785 to 0.689–0.723 (KDD RelSciFM 2026) |
| [cough-regression-benchmark](https://github.com/mayur-1997/cough-regression-benchmark) | Beyond Classification: predicting age, BMI and clinical scores from cough audio with foundation models (ICML SD4H 2026) |
| CoughBench | 5 foundation models on 43 phone and wearable tasks (journal, in revision; code after review) |

## Robotics and other projects

| Repository | What it is |
|---|---|
| [pepper-voice-assistant](https://github.com/mayur-1997/pepper-voice-assistant) | Offline voice assistant for the Pepper robot: Whisper ASR + Phi-3.5 on Jetson AGX Orin, 4–6 s replies, no cloud |
| [Mussel-3DImager](https://github.com/mayur-1997/Mussel-3DImager) | Low-cost ESP32-CAM turntable imager with NeRF 3D reconstruction (ASEE 2025; ARoS Lab) |

## Student projects I mentor

| Repository | What it is |
|---|---|
| [secure-ai](https://github.com/mayur-1997/secure-ai) | SECURE-AI: uncertainty quantification for trustworthy cough detection (arXiv 2026; lead author Sejal Solkhan) |
| [NiclaVoice-CoughDetection](https://github.com/mayur-1997/NiclaVoice-CoughDetection) | Cough detection on Arduino Nicla Voice (Syntiant NDP120) with Edge Impulse (Sejal Solkhan) |

## In progress

- **FM2MCU-Bench:** distilling 5 health-audio foundation models into INT8 students for MCUs from ADI, ST and Espressif
- **Cough Monitor V2:** custom MAX78000 chest patch with an IMU, a bone-conduction mic and an air mic
- **Physics simulation:** FEM modeling of bone conduction through a tissue phantom, and an MRI-to-voice pipeline

## Links

🌐 [Website](https://mayur-1997.github.io) · 💼 [LinkedIn](https://www.linkedin.com/in/mayur-sanap) · 📚 [Google Scholar](https://scholar.google.com/citations?user=S5GfEiMAAAAJ) · ✉️ msanap@ncsu.edu
