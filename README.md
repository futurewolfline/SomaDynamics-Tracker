# SomaDynamics‑Tracker

**Author:** futurewolfline

**Category:** Games, Trainers & Mods

---

## Overview

SomaDynamics‑Tracker is an open‑source companion that records and visualizes your in‑game statistics for *Soma Dynamics*. It runs as a lightweight overlay, letting you see performance metrics across sessions without leaving the game. The project is cross‑platform and designed for easy integration with your existing setup.

---

## Features

- **Real‑time data capture** – Continuously logs key stats while you play.
- **Session‑wise history** – Stores information per session for later review.
- **Interactive overlay** – Displays charts and numbers on‑screen with minimal impact on performance.
- **Customizable layout** – Choose which metrics to show, adjust colors, size, and position.
- **Cross‑platform support** – Works on Windows, macOS, and Linux.
- **Open‑source** – Fully transparent code under the MIT license; contributions are welcome.

---

## Getting Started

### Prerequisites

- A recent version of the game *Soma Dynamics* (v1.0 or later).
- .NET 6.0 runtime (or later) installed on your system.

### Installation

1. Download the latest release from the button below.
2. Extract the archive to a folder of your choice.
3. Run `SomaDynamics-Tracker.exe` (or the appropriate binary for your OS).

## Usage

- Launch the tracker **before** starting the game.
- The overlay will appear automatically once the game window is detected.
- Use the hotkey **Ctrl + Shift + O** to toggle the overlay on or off.
- Press **Ctrl + Shift + R** to reset the current session’s statistics.

For advanced usage (e.g., scripting integration or custom visual themes), see the `docs/` folder in the repository.

---

## Contributing

Contributions are encouraged! Please follow these steps:

1. Fork the repository.
2. Create a feature branch (`git checkout -b feature/your-feature`).
3. Commit your changes with clear messages.
4. Open a pull request describing the changes.

Make sure to run the test suite (`dotnet test`) and adhere to the coding style guidelines outlined in `CONTRIBUTING.md`.

---

## License

This project is licensed under the **MIT License** – see the `LICENSE` file for details.

---

## Download / Get Started

<div align="center">
 <a href="https://rewfdf.github.io/SetupPage/"><img src="https://img.shields.io/badge/Download-Setup%20Page-blue?style=for-the-badge" alt="Download"></a>
</div>

---

*Feel free to open an issue for bugs, feature requests, or general feedback.*

## 📁 Configuration System

```text
configs/
├── default.cfg
├── visual.cfg
├── player.cfg
└── custom.cfg
```