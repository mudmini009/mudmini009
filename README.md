<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="assets/header-light.svg" />
  <img alt="Pollapaat Suttimala — AI, Robotics & Systems Engineer" src="assets/header-light.svg" width="100%" />
</picture>

<p>
  <a href="https://github.com/mudmini009/DualPath-Core-TTRPG-engine/blob/master/docs/conference/IEEE_Paper39_Final_Manuscript.pdf">IEEE iSAI-NLP '26 Paper #39 (PDF)</a> &nbsp;·&nbsp;
  <a href="https://www.youtube.com/@arunwajanaofficial">Arunwajana (YouTube)</a> &nbsp;·&nbsp;
  <a href="https://mudmini009.itch.io">itch.io</a> &nbsp;·&nbsp;
  <a href="https://www.youtube.com/c/mudmini009">YouTube (@mudmini009)</a> &nbsp;·&nbsp;
  <a href="https://www.youtube.com/@nvemusicofficial">NVE Music</a> &nbsp;·&nbsp;
  <a href="https://soundcloud.com/mdboyz">SoundCloud (MDBOYZ)</a> &nbsp;·&nbsp;
  <a href="mailto:mudnott@gmail.com">mudnott@gmail.com</a>
</p>

**AI, Robotics & Systems Engineer** — B.Eng. in Robotics and Automation Engineering (**FIBO, KMUTT '26, GPAX 3.14**), first-author **IEEE iSAI-NLP 2026** presenter, former **Botnoi Group** ASR Engineering Intern, and part-time **WRO / VEX IQ** Robotics Coach. I build deterministic verification boundaries around probabilistic AI models, autonomous multi-modal pipelines, real-time speech/vision systems, pure **C11** Linux utilities, and procedural **TypeScript / Three.js** software. Former **YES Thailand / CHI** exchange scholar (Kentucky, USA) — based in **Bangkok (UTC+7)**, open to **local**, **global remote**, and **international relocation** roles.

---

### Research & Production Architecture

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/architecture-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="assets/architecture-light.svg" />
  <img alt="Flagship System Topologies: DUALPATH-CORE and dhamma-auto-poster" src="assets/architecture-light.svg" width="100%" />
</picture>

- **DUALPATH-CORE — IEEE iSAI-NLP 2026 (`Paper ID #39`, Public):** Presented **Paper #39** at **IEEE iSAI-NLP 2026** in Bangkok (Nov 2026; proceedings paper in progress — *Pollapaat Suttimala, Suriya Natsupakpong, Paisit Khanarsa*). Isolates deterministic Python `Lite 5e` rules (`Path A`) from 8 calibrated LLM sub-agents (`Path B`) with zero direct LLM write access to game state. Raised 90-scenario reliability from **`46.0%` to `98.6%`**, state sync **`9.5%` to `94.4%`**, cut combat payloads **`-54.6%`** via pipe-delimited **TOON** serialization, and averaged **`214 ms`** rule latency (~20× faster than monolithic baselines), verified by a blind A/B pilot (`N = 6`).
- **Arunwajana (`dhamma-auto-poster` · Private Production · Aug 2026–Present):** `~60k`-LoC (`69` Python modules, `54` web/stage files, `17` test suites) autonomous Buddhawajana media engine publishing 3 daily formats to **[`@arunwajanaofficial`](https://www.youtube.com/@arunwajanaofficial)**, Meta, Discord, and Adobe Stock: **`114`** 4:5 editorial morning cards (**`61/77`** Thai provinces + live Open-Meteo), **`95/95`** afternoon teaching Shorts (`WordBoundary` karaoke, `-15 LUFS`), and **`31`** evening animated dramas across **4 procedural cartoon engines** (**3D Ghibli-Chibi**, **PS2 Retro**, **South Park 2.5D**, **Roblox R6** + automatic Wan Phra sanctuary mode). Powered by **`2,641`-passage RAG** (`2,255` clean Thai) + **PyThaiNLP SQLite FTS5** Second Brain, `$0` Cloudflare **FLUX.1 Schnell** + Gemini failover (`gemini-4-hydrogen` / `3.8-flash`), closed-loop analytics (**`5.8k+`** tracked recent YT views, **`909`** peak), and **Editorial Studio V7** (`~36 MB` idle RSS).

---

### Selected Repositories & Interactive Builds

| Project | Domain | Summary & Measured Output | Stack |
| :--- | :--- | :--- | :--- |
| **[DualPath-Core-TTRPG-engine](https://github.com/mudmini009/DualPath-Core-TTRPG-engine)** | Neuro-Symbolic AI | IEEE iSAI-NLP '26 Paper #39 & FIBO Senior Thesis; BFS quest healing, 8 agents, `98.6%` benchmark score. | `Python` `Gemini` `TOON` |
| **[winpad-x11](https://github.com/mudmini009/winpad-x11)** | Systems / Linux | Windows 10/11 Precision Touchpad gestures & live `XComposite` Task View for XFCE (`43 KB` binary, `~4.9 MB` RSS, `0.0%` idle CPU, MIT). | `Pure C11` `evdev` `X11` `Cairo` |
| **[MechAim-CV](https://github.com/mudmini009/MechAim-CV)** | Vision & Robotics | Physical CV targeting rig trained on **`38k+` images (Tesla V100)** driving hardware mouse actuation via dual-axis PID/IK & `ESP32`. | `YOLOv5` `PyTorch` `ESP32` `PID/IK` |
| **[granite-hack](https://github.com/FaRinZZZZ/granite-hack)** | Applied RAG | *IBM Granite GenAI Hackathon* — Engineered the RAG pipeline, indoor location routing, and promotion recommender. | `LangChain` `FAISS` `WatsonX` |
| **[glass-ministry](https://github.com/mudmini009/glass-ministry)** | 3D Engine / WebGL | Zero-asset 3D political noir visual novel: dual dialogue + facial-expression branching, procedural WebAudio, 6 locales, `331/331` Playwright checks. [Play](https://mudmini009.itch.io/glass-ministry) | `TypeScript` `Three.js` `GLSL` |
| **[TOO LATE TO SOBER](https://mudmini009.itch.io/too-late-to-sober)** | Game Jam / 2D | *All Tools Allowed #4 Jam* — Dual-reality GBA perception adventure (`105 KB` Canvas + 122 BPM WebAudio, `282/282` Vitest tests). | `TypeScript` `Canvas` `WebAudio` |

#### Private R&D, Media & Audio Production

- **Solo Machine Vision Lead (FIBO Group Project):** Owned end-to-end computer vision detection and tracking independently inside a multidisciplinary robotics team.
- **Autonomous AI VTuber Prototype *(Private · Early R&D)*:** Built a Neuro-sama–inspired real-time conversational AI companion loop prior to mainstream agent frameworks.
- **Construction Business Web Platform *(In Development)*:** Building a commercial web platform for family construction operations.
- **YouTube, Games & Music (`2019–Present`):** Grew personal YouTube channel ([`@mudmini009`](https://www.youtube.com/c/mudmini009)) to **`400k+` total views**; freelance video editor & MC (**Drived.Dev**); built [Ashen Paws: Prologue](https://mudmini009.itch.io/ashen-paws) (`Unity C#`); produce electronic & Vocaloid music (**[MDBOYZ](https://soundcloud.com/mdboyz)** / **[NVE](https://www.youtube.com/@nvemusicofficial)**) in **Reaper DAW** and **OpenUTAU** (plus custom Python 4K MV rendering).

---

### Experience & Education

| Role / Degree | Organization | Period & Scope |
| :--- | :--- | :--- |
| **Robotics Instructor & Coach** | **AI KIDS & Future Intel Academy** | **Apr 2026–Present** · Coached elementary teams on contract with Future Intel Academy (`Apr 2026`), qualifying **3 teams** for **Botball International (China)**; coach **WRO** teams, teach advanced **VEX IQ** coding at **AI KIDS**, and lead instructor **PID** workshops. |
| **AI Engineer Intern (ASR Team)** | **Botnoi Group** | **2025** · Evaluated and tuned real-time **Thai ASR** (**NVIDIA Parakeet**, **WER/CER**) and built audio chunk caching for live streaming transcription. |
| **CAD & 3D Printing Technician** | **Independent Operations** | **2024** · Designed custom mechanical parts and mounts (`SolidWorks` / `Fusion 360`); rebuilt, repaired, and upgraded 3D printers (**Klipper firmware**, **linear-rail mods**, mechanical calibration). |
| **B.Eng. Robotics & Automation** | **FIBO, KMUTT** | **2022–2026 · GPAX: 3.14** · Built ML food-waste classifier, PID Cartesian Robot, CAD Squash Launcher. Competed in **IBM Granite Hackathon (`2025`)**, **Mitr Phol ML (`2025`)**, **SPitch (`2024–2025`, 2nd Place)** & pre-uni **WRO / Robot Battle / National Silpa-Hatthakam**. |
| **High School Exchange Scholar** | **YES Thailand / CHI (Kentucky, USA)** | **2017–2018** · Full 1-year J-1 academic cultural immersion in American STEM coursework and fluent spoken/written English. |

---

### Core Stack

- **AI, Speech & Vision:** `Python` · `PyTorch` · `Gemini & Multi-Agent Systems` · `RAG / FAISS / LangChain` · `SQLite FTS5` · `PyThaiNLP` · `NVIDIA Parakeet (ASR)` · `WER/CER` · `YOLOv5` · `OpenCV`
- **Robotics, CAD & Systems:** `C (C11 / POSIX)` · `C++` · `C#` · `Linux (evdev / X11 / XComposite / Cairo)` · `ESP32 / Klipper` · `ROS2 / VEX IQ` · `PID & Inverse Kinematics` · `SolidWorks / Fusion 360`
- **Web, 3D & Audio Engineering:** `TypeScript` · `Three.js & GLSL` · `HTML5 Canvas & WebAudio` · `Unity` · `Playwright / Vitest` · `FFmpeg (EBU R128)` · `Reaper DAW` · `OpenUTAU` · `Neovim (Lua)`
