# Neuron TS Labs — Portfolio & Legal Compliance Hub

> The centralized production showcase, architectural index, and statutory privacy documentation hub for mobile software and games engineered by **NEURON TS LABS**.

---

## 🌐 Live Portal

* **Production URL:** [https://shaikhtahir3162-bit.github.io/](https://shaikhtahir3162-bit.github.io/)
* **Platform:** GitHub Pages (Static Edge CDN)
* **Status:** Operational (All legal endpoints active and compliant with Google Play Console Data Safety requirements)

---

## ⚡ Core Architectural Manifesto

All software engineered at **NEURON TS LABS** adheres to three non-negotiable principles:

1. **Zero Remote Telemetry & Cloud Decoupling:** Personal profiles, converted media files, sensor tracks, and puzzle boards never leave the device. Computation runs locally on physical silicon (CPU, GPU, NPU).
2. **Permission Minimization:** Hardware APIs (GPS, Camera, Storage, Vibrator) are invoked on-demand with transparent, scoped lifecycles.
3. **Data Isolation & User Sovereignty:** Data stores are sandboxed inside Android internal storage (`Room SQLite` and `DataStore`) with one-tap user erasure mechanics.

---

## 📱 Production Software & Games Fleet

| # | Application / Game | Package Identifier | Category / Tech Stack | Privacy Policy Endpoint | Play Store Link |
| --- | --- | --- | --- | --- | --- |
| **01** | **Media Tools** | `com.neurontslabs.mediatools` | Audio & Video DSP / NDK | [`media-tools-privacy.html`](https://www.google.com/search?q=media-tools-privacy.html) | [Google Play](https://www.google.com/search?q=https://play.google.com/store/apps/details%3Fid%3Dcom.neurontslabs.mediatools) |
| **02** | **Hearthwood Blocks** | `com.neurontslabs.hearthwoodblocks` | Spatial Puzzle Game / Canvas | [`hearthwood-blocks-privacy.html`](https://www.google.com/search?q=hearthwood-blocks-privacy.html) | [Google Play](https://play.google.com/store/apps/details?id=com.neurontslabs.hearthwoodblocks) |
| **03** | **Lite Video Compress & Upscale** | `com.neurontslabs.litevideocompressandupscale` | MediaCodec / AI Super-Res | [`lite-video-compress-and-upscale-privacy.html`](https://www.google.com/search?q=lite-video-compress-and-upscale-privacy.html) | [Google Play](https://play.google.com/store/apps/details?id=com.neurontslabs.litevideocompressandupscale) |
| **04** | **WeatherGlow** | `com.neurontslabs.weatherglow` | Live Weather & Glass Widgets | [`weatherglow-privacy.html`](https://www.google.com/search?q=weatherglow-privacy.html) | [Google Play](https://play.google.com/store/apps/details?id=com.neurontslabs.weatherglow) |
| **05** | **Multi QR Scanner & Generator** | `com.neurontslabs.multiqrscanner` | ML Kit / Batch Scanner | [`multi-qr-scanner.html`](https://www.google.com/search?q=multi-qr-scanner.html) | [Google Play](https://play.google.com/store/apps/details?id=com.neurontslabs.multiqrscanner) |
| **06** | **VX Player** | `com.neurontslabs.vxplayer` | Media3 / Biometric Vault | [`vx-player.html`](https://www.google.com/search?q=vx-player.html) | [Google Play](https://play.google.com/store/apps/details?id=com.neurontslabs.vxplayer) |
| **07** | **TTS Expert** | `com.neurontslabs.ttsexpert` | Neural Audio Synthesis | [`tts-expert.html`](https://www.google.com/search?q=tts-expert.html) | [Google Play](https://play.google.com/store/apps/details?id=com.neurontslabs.ttsexpert) |
| **08** | **Lite Photo Compressor** | `com.neurontslabs.litecompressor` | Quantization & Scoped Storage | [`lite-photo-compressor.html`](https://www.google.com/search?q=lite-photo-compressor.html) | [Google Play](https://play.google.com/store/apps/details?id=com.neurontslabs.litecompressor) |
| **09** | **FallGuard** | `com.tahir.fallguard` | Accelerometer Sensor Fusion | [`fallguard.html`](https://www.google.com/search?q=fallguard.html) | [Google Play](https://play.google.com/store/apps/details?id=com.tahir.fallguard) |
| **10** | **SCI-CAL Calculator** | `com.tahir.scical` | Jetpack Compose / Math Engine | [`sci-cal.html`](https://www.google.com/search?q=sci-cal.html) | [Google Play](https://play.google.com/store/apps/details?id=com.tahir.scical) |

---

## 🗂️ Repository Structure

All asset files and privacy policy pages are maintained in the root directory to guarantee strict Linux URI route compatibility on GitHub Pages:

```text
shaikhtahir3162-bit.github.io/
├── index.html                                    # 3D Galaxy Warp Landing Page & Portfolio Hub
├── README.md                                     # Project Documentation & Architecture Spec
│
├── 📜 Privacy Policies (Google Play Compliant)
│   ├── media-tools-privacy.html                  # Media Tools Policy
│   ├── hearthwood-blocks-privacy.html            # Hearthwood Blocks Policy (COPPA/Family)
│   ├── lite-video-compress-and-upscale-privacy.html # Lite Video Compress & Upscale Policy
│   ├── weatherglow-privacy.html                  # WeatherGlow Transparency & GPS Policy
│   ├── multi-qr-scanner.html                     # Multi QR Scanner Policy
│   ├── vx-player.html                            # VX Player Local Media Policy
│   ├── tts-expert.html                           # TTS Expert Audio Engine Policy
│   ├── lite-photo-compressor.html                # Lite Photo Compressor Policy
│   ├── fallguard.html                            # FallGuard Emergency Sensor Policy
│   └── sci-cal.html                              # SCI-CAL Calculator Policy
│
└── 🎨 Studio Visual Assets (Lowercase Root Naming)
    ├── media-tools-icon.png                      # Official App Launcher Icon
    ├── hearthwood-blocks-icon.png                # Official 3D Wood Tile Launcher Icon
    ├── lite-video-compress-icon.png              # Official App Launcher Icon
    ├── weatherglow-icon.png                      # Official App Launcher Icon
    ├── multi-qr-scanner-icon.png                 # Official App Launcher Icon
    ├── vx-player-icon.png                        # Official App Launcher Icon
    ├── tts-expert-icon.png                       # Official App Launcher Icon
    ├── lite-photo-compressor-icon.png            # Official App Launcher Icon
    ├── fallguard-icon.png                        # Official App Launcher Icon
    └── sci-cal-icon.png                          # Official App Launcher Icon

```

---

## 💻 Frontend Web Architecture (`index.html`)

The master portfolio interface is engineered without bloated JavaScript frameworks, running on pure semantic HTML5, CSS3, and HTML5 2D Canvas:

### 1. 60 FPS Hyperspace Galaxy Warp Canvas

* Rendered via an unthrottled `requestAnimationFrame` loop tracking 550 dynamic coordinate vectors.
* Depth calculations apply relative velocity transforms ($z = z - v$) with automatic star respawning and chromatic dispersion (`#ffffff`, `#00f2fe`, `#9d4dff`).

### 2. Interactive 3D Perspective Tilt & Specular Glare

* Every application card is wrapped inside a CSS perspective coordinate space (`perspective: 1000px`).
* Dynamic Euler angle rotation formulas:

$$\text{rotateX} = \left(\frac{y - \text{center}_y}{\text{center}_y}\right) \times -16^\circ$$


$$\text{rotateY} = \left(\frac{x - \text{center}_x}{\text{center}_x}\right) \times 16^\circ$$


* Floating depth hierarchy implemented with hardware-accelerated `translateZ` styling for icons (`50px`), badges (`35px`), titles (`30px`), and buttons (`40px`).
* Responsive radial specular glare tracks real-time mouse vectors across card boundaries.

### 3. Fail-Safe Asset Fallbacks

* Every `<img>` tag implements an inline `onerror` fallback switch that immediately activates a vector SVG alternative if an image fails to resolve or is pending upload.

---

## 🔒 Legal & Data Governance Framework

Each hosted policy file is drafted to satisfy statutory audit standards across international regulatory frameworks:

* **Google Play Store Data Safety:** Disclosures provide package-specific permission listings, declaring local scoped operations vs. third-party advertising SDK telemetry (Google AdMob).
* **GDPR (European Union & UK):** Software requires zero user identification or data registration. Erasure and access rights are operationalized directly on-device via cache clear routines.
* **COPPA (Children’s Online Privacy Protection Act):** Full disclosures for family-friendly releases (such as *Hearthwood Blocks*), maintaining zero interest-based ad targeting or personal identification collection.
* **CCPA / CPRA (California, USA):** Explicit non-sale certifications confirming no consumer data is harvested, packaged, or traded with third-party data brokers.
* **Digital Personal Data Protection Act (DPDP, India):** Strict adherence to digital purpose limitation, processing data strictly within ephemeral memory registers.

---

## 🛠️ Local Development & Deployment

### Run Locally

Clone the repository and spin up a lightweight local server:

```bash
# Clone the repository
git clone https://github.com/shaikhtahir3162-bit/shaikhtahir3162-bit.github.io.git

# Navigate into the project root
cd shaikhtahir3162-bit.github.io

# Start a local HTTP server using Python 3
python -m http.server 8080

```

Open `http://localhost:8080/` in any modern web browser to test the interactive 3D canvas and verify link routing.

### Deploy Updates to GitHub Pages

GitHub Pages automatically builds from the root branch whenever new commits are pushed:

```bash
git add .
git commit -m "feat: update portfolio fleet and legal documentation"
git push origin main

```

---

## 👨‍💻 Developer & Legal Attribution

* **Studio Entity:** NEURON TS LABS
* **Founder & Lead Software Engineer:** Mohd Tahir Shaikh
* **Location:** Mumbai, Maharashtra, India
* **Primary Developer Contact:** [shaikhtahir3162@gmail.com](https://www.google.com/search?q=mailto%3Ashaikhtahir3162%40gmail.com)
* **GitHub Profile:** [@shaikhtahir3162-bit](https://github.com/shaikhtahir3162-bit)

---

Copyright © 2026 NEURON TS LABS. All rights reserved. Built for high-efficiency, privacy-first mobile environments.
