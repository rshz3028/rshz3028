# Hi, I'm Rishikesh Sudheer

Engineer who builds **agentic AI workflows and automation software**, with a background in embedded systems: **MSc Automotive Embedded Systems at ESIGELEC** (Rouen, France), BTech in Electrical & Computer Engineering from Amrita Vishwa Vidyapeetham.

I like turning repetitive, multi-step work into pipelines that run on their own: LLM agents with tools, guardrails and a human in the loop where it matters, plus the firmware and sensor-fusion side when the problem touches hardware.

📍 Paris region, France · 💼 [LinkedIn](https://www.linkedin.com/in/rishikesh-sudheer-31977522a)

---

## 🤖 Agentic workflows & automation

### [AI Job Search](https://github.com/rshz3028/ai-job-search): an AI agent that runs a full job search end to end
Fork of an open-source Claude Code framework that I extended into an autonomous pipeline: it finds postings, ranks them, writes a tailored CV and cover letter for each, submits the application through the employer's portal, reads the replies, and follows up with recruiters.

- **Agent orchestration:** Claude Code skills, slash commands and hooks drive a find → rank → draft → submit → follow-up loop, with an `/autopilot` mode that keeps going on its own
- **Browser & portal automation:** scripted logins with OS-keyring credentials, injected form-filling for ATS portals (Workday, SmartRecruiters, JobTeaser and more), emailed verification codes read over IMAP
- **Data pipeline:** 56 job boards and employer ATS sources feeding a SQLite database, with deduplication, keyword search per market, and a ranking stage tuned by which applications actually got interviews
- **Safety & cost:** every posting is treated as untrusted input and passes a prompt-injection guard; hard rules (excluded employers, never-claim facts) are enforced in code; token-usage telemetry keeps each run cheap
- **Results:** 25,000+ postings processed, 1,000+ tailored applications submitted, 4 interviews and an internship offer

`Claude Code` `LLM agents` `MCP` `Python` `Browser automation` `IMAP` `SQLite` `Node.js` `DOCX/PDF generation`

### [Clipping Farm](https://github.com/rshz3028/clipping-farm): automated video production pipeline
Turns licence-checked archival film (NASA, Prelinger) into narrated YouTube Shorts every day, with a human approving every upload. About 3,500 lines of my own Python around MoneyPrinterTurbo.

- **Staged, swappable pipeline:** download → transcribe → shot detection → moment selection → LLM script → originality check → narration → captions → render, each stage with a file contract and config-driven re-runs
- **LLM in the loop, not in charge:** Claude scores sources and writes scripts; licence checks and attribution come from code, never from the model
- **Local AI on a 4 GB GPU:** faster-whisper, Kokoro TTS and FFmpeg NVENC, one model per process
- **Daily automation:** resumable runs, SQLite registry, YouTube Data & Analytics API for private uploads and stats

`Python` `Claude API` `faster-whisper` `Kokoro TTS` `FFmpeg` `YouTube API` `SQLite`

---

## 🔧 Embedded & real-time

| Project | What it is | Stack |
|---|---|---|
| [**IMU-Visualizer**](https://github.com/rshz3028/IMU-Visualizer) | Real-time 3D tool that runs five orientation filters (complementary, Mahony, Madgwick, MEKF…) side by side on live dual-IMU serial data and logs them for comparison. Part of my MSc R&D project on dual-IMU sensor fusion (graded 20/20). | C++20, OpenGL, SDL3, Dear ImGui |
| [**Computer Vision lab work**](https://github.com/rshz3028/Computer_Vision_ESIGELEC_AES_2026) | Real-time webcam programs: colour tracking, an invisibility cloak, a motion alarm, a gesture-controlled cursor and air piano, and YOLOv8 detection. | C++, OpenCV, Python, MediaPipe, YOLOv8 |
| [**Search-Algorithms-in-SDL**](https://github.com/rshz3028/Search-Algorithms-in-SDL) | BFS pathfinding visualised in real time, with a hand-written queue and hash table. | C, SDL2 |

### Other work (not public)

- **Embedded fault detection for brake-by-wire**: a quantized MLP running on a Kendryte K210, tested with fault injection
- **Autonomous navigation & perception**: ROS2 on a DJI RoboMaster EP, with OpenCV and YOLOv8
- **24 V solar MPPT charger with BMS**: SEPIC converter designed in KiCad and simulated in Simulink
- **OBD-II reader prototype** (Innspark): circuit design, embedded C firmware, CAN bus
- **Smaller projects**: LTE signal-strength heatmap (Python, Folium), procedural Pygame exploration game, Flask + PostgreSQL web scraper (Playwright)

## Toolbox

- **AI & automation:** Claude Code (skills, hooks, slash commands) · LLM agents & tool use · MCP · prompt-injection guarding · browser automation · Playwright · local models (Whisper, TTS)
- **Languages:** Python · C · C++ · JavaScript / Node.js · MATLAB
- **Data & backend:** SQLite · PostgreSQL · Flask · REST APIs · IMAP
- **Embedded:** STM32 · ESP32 · Kendryte K210 · FreeRTOS · Embedded Linux (Yocto) · CAN · OBD-II / UDS · UART · SPI · I²C
- **Robotics, vision & ML:** ROS2 · Kalman filtering / sensor fusion · OpenCV · YOLOv8 · PyTorch
- **Tools:** Git · Docker · FFmpeg · MATLAB/Simulink · KiCad
