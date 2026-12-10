<div align="center">

![header](https://capsule-render.vercel.app/api?type=waving&color=0:6495ed,100:00C2FF&height=260&section=header&text=Gangmin%20Lee&fontSize=60&fontColor=ffffff&fontAlignY=36&desc=Product%20Manager%20and%20Developer&descSize=18&descAlignY=56&animation=twinkling)

I am an undergraduate student at **Ajou University**, double-majoring in **Digital Media** and **Software Engineering**.<br/>

<br/>
</div>

---


## 🔬 Research & Projects

### 🎧 Scene Talk! — Multimodal Audio Description for Visually Impaired Users

**Hyundai AutoEver Barrier-Free Contest — Finalist (Top 7 Teams)** · `2026 – Ongoing`<br/>
`Vision-Language Models` `Video Understanding` `Accessibility`

**Problem** — Much of a video's story is carried by visuals alone. Visually impaired viewers miss it, and any description has to fit into the gaps between dialogue.

**Approach**
* **Product scope:** Generate context-aware audio descriptions by jointly analyzing audio, visual, and language modalities.
* **Where to speak:** Built a preprocessing pipeline combining VAD, FFmpeg scene detection, and STT to find non-dialogue intervals and reconstruct scene-level temporal context across long-form video.
* **What to look at:** Integrated Vision-Language Models with selective keyframe sampling, cutting redundant visual input and inference cost while preserving narrative coherence.

**Status** — Selected as a **finalist (Top 7 teams)**; building toward the final round.

<br/>

### 🎬 CutPilot — Conversational AI Video Editing Agent with Negotiable Edit Plans

[![GitHub Project](https://img.shields.io/badge/GitHub-Project-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/grace-mi71/CutPilot)

**Ajou University SW-Centered University 2026-2 Media Project** · `2026.09 – 2026.12`<br/>
`LLM Agent` `Human-in-the-Loop` `Multi-Object Tracking` `Video Editing`

**Problem** — AI editing tools execute instructions immediately, so a misunderstood intent is only discovered after a slow render; for face mosaics, a single miss means a privacy leak.

**Approach**
* **Negotiation loop:** Designed an agent that turns a natural-language edit plan into a structured spec, asks only the ambiguous or confirmation-worthy items one at a time (by text or by clicking on the frame), and renders only after the user approves the final spec.
* **Grounding:** Split the roles so Gemini picks *who* a description refers to while YOLO11 + ByteTrack measure *where* in every frame; split tracks at FFmpeg-detected shot cuts so IDs never jump between people, and let the vertical reframe follow one person across shots.
* **Evaluation & cost:** Built an oracle-based harness comparing immediate execution vs. negotiation, and a budget guard with response caching to cap LLM spending.

**Result** — Task success rose from **94% to 100%**, and over-masking on an ambiguous instruction dropped from **59s to 0s** with a single question. **Encouragement Award (joint 3rd place)**.

<br/>

### 🧭 Nest Compass — AI-Powered Travel Accommodation Recommendation

**Ajou University PBL Project — PM / Product Owner** · `2026.01 – 2026.02`<br/>
`Product Planning` `AI Agent` `RAG` `Service Development`

**Problem** — Finding accommodation that fits a travel itinerary requires comparing prices, locations, transportation routes, and personal preferences across multiple services.

**Approach**

* **Product ownership:** Led problem definition, MVP scoping, feature prioritization, and project scheduling, translating team discussions into actionable development tasks.
* **Service design:** Defined an itinerary-based recommendation workflow that considers destinations, travel routes, budgets, and user preferences.
* **AI integration:** Coordinated the development of an AI-powered recommendation service combining multi-agent workflows, retrieval-augmented generation, and evidence-based recommendation explanations.

**Result** — Delivered a functional web-based MVP with the team, integrating itinerary analysis, AI-powered accommodation recommendations, and operational monitoring.

<br/>

### 🎭 Preset-Based Patchwise Decomposition for 3D Avatar Expression Transfer

**Computer Graphics Lab, Ajou University** · `2026.03 – 2026.06`<br/>
`Computer Graphics` `3D Avatar` `Facial Animation` `Expression Transfer`

**Problem** — VRM/VRoid-style avatars come with a limited set of built-in expression presets, which limits how precisely a target expression can be reproduced.

**Approach**
* Decomposed built-in presets into semantic regions (mouth, eyes, brows, jaw) to construct localized deformation bases.
* Reconstructed target expressions as nonnegative least-squares combinations of patch-wise components.
* Designed synthetic ground-truth experiments using ARKit 52 blendshapes, comparing against preset-only selection and global preset mixing.

**Result** — Published and presented at **KCGS 2026 (First author, Oral Presentation)**.

<br/>

### 🧱 Diffusion-based Unsupervised Crack Anomaly Detection

[![GitHub Project](https://img.shields.io/badge/GitHub-Project-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/KENTECH-AD-project/Infer_by_4_ways)

**ENVI Lab, KENTECH Winter Internship** · `2025.12 – 2026.04`<br/>
`Diffusion Models` `Anomaly Detection` `Structural Priors` `Computer Vision`

**Problem** — Diffusion-based reconstruction loses thin, linear structures during denoising, producing structural false positives in unsupervised anomaly detection.

**Approach**
* Designed a structure-aware pixel-wise weighted loss using **Structure Tensor** and **Frangi Filter** priors to preserve thin structures.
* Proposed **Diffusion-based Saliency Verification**, reinterpreting reconstruction residuals through structural priors and consistency checks.

**Result** — Published and presented at **JCCI 2026 (First author, Poster Presentation)**.

<br/>

### 🤟 SIGN UP! — Real-time Sign Language Learning System

[![GitHub Project](https://img.shields.io/badge/GitHub-Project-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/GooChiSo)

**Google–Ajou University AI Capstone Design Competition** · `2025.09 – 2025.12`<br/>
`Temporal Modeling` `Human Motion` `Keypoint Processing` `HCI`

**Problem** — Learning sign language by imitating videos gives learners no feedback on whether their own motion is correct.

**Approach**
* **Product:** Designed an interaction where users learn through motion-based real-time feedback instead of passive video imitation.
* **Engineering:** Built a temporal preprocessing pipeline for hand keypoint streams that handles missing frames, unstable detections, and variable-length inputs for real-time inference.

**Result** — **Excellence Award**, ranked **5th out of 64 teams**.


---

# Skills 💪🏻

### ⌨️ Languages
[![Python](https://img.shields.io/badge/Python3-3776AB?style=flat-square&logo=python&logoColor=white)](https://docs.python.org/3/)
[![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white)](https://en.cppreference.com/w/)

### 📦 ML / Vision
[![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)](https://pytorch.org/docs/stable/index.html)
[![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)](https://numpy.org/doc/)
[![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)](https://pandas.pydata.org/docs/)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)](https://scikit-learn.org/stable/)
[![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)](https://docs.opencv.org/)
[![MediaPipe](https://img.shields.io/badge/MediaPipe-0097A7?style=flat-square&logo=google&logoColor=white)](https://ai.google.dev/edge/mediapipe)
[![FFmpeg](https://img.shields.io/badge/FFmpeg-007808?style=flat-square&logo=ffmpeg&logoColor=white)](https://ffmpeg.org/documentation.html)

### 🎮 Graphics / Simulation
[![Unity](https://img.shields.io/badge/Unity-000000?style=flat-square&logo=unity&logoColor=white)](https://docs.unity3d.com/)

### 🛠 Tools
[![Git](https://img.shields.io/badge/git-F05032?style=flat-square&logo=git&logoColor=white)](https://git-scm.com)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)](https://github.com)
[![LaTeX](https://img.shields.io/badge/LaTeX-008080?style=flat-square&logo=latex&logoColor=white)](https://www.latex-project.org)
[![Overleaf](https://img.shields.io/badge/Overleaf-47A141?style=flat-square&logo=overleaf&logoColor=white)](https://www.overleaf.com)
<br/>
[![Photoshop](https://img.shields.io/badge/Photoshop-31A8FF?style=flat-square&logo=adobephotoshop&logoColor=white)](https://www.adobe.com/products/photoshop.html)
[![Illustrator](https://img.shields.io/badge/Illustrator-FF9A00?style=flat-square&logo=adobeillustrator&logoColor=white)](https://www.adobe.com/products/illustrator.html)
[![Lightroom](https://img.shields.io/badge/Lightroom-31A8FF?style=flat-square&logo=adobelightroom&logoColor=white)](https://www.adobe.com/products/photoshop-lightroom.html)

### 📜 Qualifications
![AICE Associate](https://img.shields.io/badge/AICE-Associate-1E3A8A?style=flat-square)

---

## 🏆 Awards & Presentations

* **Hyundai AutoEver Barrier-Free Contest** — Finalist (Top 7 Teams), *Scene Talk!*
* **Ajou University SW-Centered University 2026-2 Media Project** — Encouragement Award, ranked **joint 3rd**, *CutPilot*
* **KCGS 2026** — Oral Presentation, *Preset-Based Patchwise Decomposition of Facial Deformation Bases for 3D Avatar Expression Transfer*
* **JCCI 2026** — Poster Presentation, *Unsupervised Crack Detection via Diffusion-based Saliency Verification*
* **Google–Ajou University AI Capstone Design Competition** — Excellence Award, ranked **5th out of 64 teams**
* **Ajou University SW-Centered University “2025-2 Mogakso” Program** — Winner, ranked **1st out of 25 teams**
* **Ajou University SW-Centered University “2026-1 Mogakso” Program** — Award, ranked **5th out of 24 teams**
* **2026-1 아주대학교 자기개발장학(Self-Development Scholarship)**

---

## 📷 Artistic & Extracurricular

**아주대학교 중앙사진동아리(A.SA.)** — Treasurer (2022), Research Team member (2023), Vice President (2025)

* **Exhibition planning:** Selected exhibition spaces to match each series' theme, and designed olfactory elements (custom perfume) and interactive programs to shape the audience experience.
* Planned and exhibited series **"전람회"** (Insa-dong, Seoul / 2026.11)
* Planned and exhibited series **"현실과 이상"** (Seongsu-dong, Seoul / 2025.11)
* Planned and exhibited series **“빛, 갈피”** (Itaewon, Seoul / 2022.11)

---

## 📫 Contact

<div align="center">

[![Email](https://img.shields.io/badge/Email-0701jerry%40gmail.com-0078D4?style=flat-square&logo=maildotru&logoColor=white)](mailto:0701jerry@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-grace--mi71-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/grace-mi71)

[![Portfolio](https://img.shields.io/badge/Portfolio-Coming%20soon-lightgrey?style=flat-square)](#)
[![Solved.ac Profile](http://mazassumnida.wtf/api/mini/generate_badge?boj=jerry3708)](https://solved.ac/profile/jerry3708)

</div>

![footer](https://capsule-render.vercel.app/api?type=waving&color=0:6495ed,100:00C2FF&height=120&section=footer)
