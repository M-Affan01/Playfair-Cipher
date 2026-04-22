# Playfair Cipher

[![Language](https://img.shields.io/badge/Language-JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![Status](https://img.shields.io/badge/Status-Stable-00ff9d?style=for-the-badge)](https://github.com/)
[![Version](https://img.shields.io/badge/Version-4.2.0-blue?style=for-the-badge)](https://github.com/)
[![License](https://img.shields.io/badge/License-MIT-white?style=for-the-badge)](https://opensource.org/licenses/MIT)
[![UI Style](https://img.shields.io/badge/UI_Style-Elite_Tactical-emerald?style=for-the-badge)](https://github.com/)

A premium, high-fidelity cryptographic workstation designed for professional-grade Playfair Cipher transformations. Featuring a state-of-the-art **macOS Terminal Aesthetic**, this application combines classic intelligence-agency cryptography with modern, responsive web technologies.

---

## Project Overview

The **Playfair Elite Responsive Console** is more than just a cipher tool; it's a sophisticated data-processing environment. It implements the classic Playfair polyalphabetic substitution algorithm—first invented in 1854—and wraps it in a high-density, "military-grade" tactical HUD. 

Optimized for real-world cryptographic workflows, the console provides real-time transformation logs, signal entropy analysis, and a seamless buffer-swapping system for rapid encryption-decryption cycles.

---

## Core Features

### Cryptographic Engine
- **Full Playfair Implementation**: High-performance engine handling pair-based digraph substitution.
- **Consolidated I/J Support**: Configurable matrix generation that handles the classic 5x5 grid limitations.
- **Automated Padding**: Intelligent "X" padding for duplicate characters in pairs and odd-length strings.
- **Robust Decryption**: Precision decryption flow that restores original plaintext with 100% fidelity.

### Enterprise UI/UX
- **macOS Window Aesthetic**: Premium panels featuring "Traffic Light" decorations and 10px rounded glass corners.
- **Elite Tactical HUD**: A dark-mode workstation with emerald accents, animated 3D grid backgrounds, and CRT scanline overlays.
- **Full Responsiveness**: Adaptive grid architecture that scales from 4K monitors to mobile devices with a dedicated bottom navigation bar.
- **Typing Effect**: High-baud-rate data streaming effect for realistic "Data Decrypt" simulations.

### Intelligence Tools
- **Data Trace Log**: Step-by-step real-time logging of every character pair transformation (e.g., `HE → QB`).
- **Complexity Analysis**: Simulated Shannon Entropy and character length tracking for signal density estimation.
- **Buffer Management**: Instant "Swap Buffer" (⇄) feature to move output streams back into processing inputs.
- **Export Suite**: One-click "Copy to Clipboard" and "Download as .TXT" for secure data handling.

---

## Technical Architecture

The system follows a modular **Engine-Controller-View** pattern implemented in pure Vanilla JavaScript:

- **Cryptographic Core (`Playfair`)**: A stateless functional module responsible for matrix generation, coordinate mapping, and transformation logic.
- **UI Controller (`UI`)**: A state-driven singleton that manages DOM interactions, live analysis, and the real-time typing buffer.
- **Reactive HUD**: A CSS3-driven visual layer utilizing CSS Grid and Flexbox for high-performance responsive rendering without external frameworks.

---

## Technical Stack

- **Frontend**: HTML5 (Semantic), CSS3 (Custom Properties & Animations)
- **Logic**: ES6+ JavaScript
- **Typography**: 
  - `Orbitron`: Professional HUD Branding
  - `Inter`: High-Readability UI Text
  - `JetBrains Mono`: Cryptographic Data Density
- **Iconography**: FontAwesome 6.5.0 (CDN)

---

## Quick Start

### Installation
No complex setup or build steps required. The project is fully portable and runs directly in any modern web browser.

1.  **Clone the repository**:
    ```bash
    git clone https://github.com/yourusername/playfair-elite.git
    ```
2.  **Launch the console**:
    Open `index.html` in your preferred browser (Chrome/Edge/Safari/Firefox).

---

## Usage Guide

1.  **Configure Master Key**: Enter your secret passphrase in the "Control Node" to generate the 5x5 matrix.
2.  **Input Data**: Paste or type your data into the `INPUT_STREAM` buffer.
3.  **Select Operation**: 
    - Click **ENCRYPT** to transform plaintext into tactical cipher.
    - Click **DECRYPT** to restore ciphertext to readable form.
4.  **Manage Data**: Use the **⇄** (Swap) button to cycle transformed data back into the input for multi-layer processing.
5.  **Export**: Click **SAVE** or **COPY** in the "Data Trace" panel to secure your results.

---

## Project Structure

```text
Playfair-Elite/
├── index.html          # Main Application Entry (Engine, Styles, UI)
```

---

## Performance & Optimization
- **Zero Dependencies**: Pure vanilla code ensures 60FPS animations even on mobile devices.
- **Hardware Acceleration**: Background grid and CRT overlays use `transform: translateZ(0)` to leverage GPU rendering.
- **Baud-Rate Simulation**: The output typing effect is throttled to ensure UI responsiveness during long data streams.

---

## Contributing

We welcome tactical enhancements!
1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the Branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## License
Distributed under the **MIT License**. See `LICENSE` for more information.

---

## Contact

- **Project Lead:** [Affan Nexor](mailto:maffan2830@gmail.com)
- **LinkedIn:** [Affan Nexor](https://www.linkedin.com/in/affan-nexor-66abb8321/)

---
