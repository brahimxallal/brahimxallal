### Hi, I'm Brahim 👋

Embedded and robotics developer

I build robots and the firmware that runs them, and lately the AI agents that control them. Started as a kid breaking radios to rebuild them. The only difference now is they usually turn back on.

I'm open to embedded, robotics and Agentic AI roles. Reach me by [email](mailto:brahimxallal@gmail.com) or on [LinkedIn](https://www.linkedin.com/in/brahimxallal).

#### What I'm building

<a href="https://github.com/brahimxallal/Pocket-Agent">
  <picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/pocket-agent-dark.png">
  <img src="assets/pocket-agent-light.png" alt="Pocket Agent. A yellow Pocket with glasses-shaped eyes, wired to a PC whose pointer it moves." width="100%">
</picture></a>

An ESP32-S3 captures the PC's screen at 1080p and an ATmega32U4 shows up as its USB keyboard and mouse, so nothing gets installed on that PC. My MCP server gives the agent six tools. Every action waits for my OK by default, and a Fully Autonomous mode lets it run on its own.

<a href="https://github.com/brahimxallal/TaffTracker">
  <picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/tafftracker-dark.png">
  <img src="assets/tafftracker-light.png" alt="TaffTracker. A pose skeleton held in a green lock box, its earlier positions fading behind it." width="100%">
</picture></a>

It follows a person or a dog. YOLO pose runs on TensorRT on the PC, and an ESP32-S3 drives the two servos at 200 Hz. On 1080p60 video it runs at about 59 FPS, with about 10 ms of PC-side latency. I trained the dog pose model myself.

<a href="https://github.com/brahimxallal/Third-Hand">
  <picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/third-hand-dark.png">
  <img src="assets/third-hand-light.png" alt="Third Hand. A clip stand, like the one on a soldering bench, holds a phone over piano keys." width="100%">
</picture></a>

I also play keys. I tap Record once on my phone, and Third Hand plays the song in Ableton Live, films me with a second phone and edits the whole video by itself. It lines up Live's sound with the picture and zooms in slowly on the downbeats. The same phone switches my sounds, mixes, and shows the chords of the song while it plays.

#### Earlier

A restaurant-service robot shown on Wataniya 2 TV in 2018, first prize in robotics at ISET Radès in 2019, and a firefighting robot driven over the internet in 2020. In 2022 I built the hardware and firmware of an RFID door access prototype. I also wrote [Phalanx SSRF](https://github.com/brahimxallal/phalanx-ssrf), a Python tool for authorized SSRF testing.

#### Tools

- Firmware: C and C++ on ESP32-S3 and ESP32-C3, with ESP-IDF, FreeRTOS, Arduino and PlatformIO
- Vision and control: Python, OpenCV, YOLO, ONNX, TensorRT, Kalman filtering
- Wiring and links: I2C, UART, PWM, USB serial, Wi-Fi UDP, WebSockets
- Around the code: pytest, ruff, mypy, Git, Linux
