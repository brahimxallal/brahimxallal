### Hi, I'm Brahim 👋

I build robots and the firmware that runs them, and lately the AI agents that control them. I've been building hardware since 2018, in Hammam-Lif, Tunisia 🇹🇳.

I'm open to embedded, robotics and AI agent roles.

#### What I'm building

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/pocket-agent-dark.png">
  <img src="assets/pocket-agent-light.png" alt="Pocket Agent. A yellow Pocket with glasses-shaped eyes, wired to a PC whose pointer it moves." width="100%">
</picture>

An ESP32-S3 captures the PC's screen at 1080p and an ATmega32U4 shows up as its USB keyboard and mouse, so nothing gets installed on that PC. My MCP server gives the agent six tools, and every action waits for my OK by default.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/tafftracker-dark.png">
  <img src="assets/tafftracker-light.png" alt="TaffTracker. A pose skeleton held in a green lock box, its earlier positions fading behind it." width="100%">
</picture>

It follows a person or a dog. YOLO pose runs on TensorRT on the PC, and an ESP32-S3 drives the two servos at 200 Hz. On 1080p60 video it runs at about 59 FPS, with about 10 ms of PC-side latency. I trained the dog pose model myself.

#### Earlier

A restaurant-service robot shown on Wataniya 2 TV in 2018, first prize in robotics at ISET Radès in 2019, and a firefighting robot driven over the internet in 2020. In 2022 I built the RFID door reader and firmware for Naro Team.

#### Links

- Email: [brahimxallal@gmail.com](mailto:brahimxallal@gmail.com)
- Public code: [Phalanx SSRF](https://github.com/brahimxallal/phalanx-ssrf), a Python tool for authorized SSRF testing

Pocket Agent and TaffTracker are private for now. Ask me for a demo.
