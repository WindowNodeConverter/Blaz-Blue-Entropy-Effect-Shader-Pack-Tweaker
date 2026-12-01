# Blaz-Blue Entropy Effect Shader Pack Tweaker

**Author:** WindowNodeConverter
**Category:** Games – Trainers & Mods

---

## Overview

The **Blaz-Blue Entropy Effect Shader Pack Tweaker** is an open‑source tool that lets players customize the visual shaders for the BlazBlue series. By adjusting entropy parameters and other visual settings, you can tailor the game's appearance to match your personal style or hardware capabilities.

---

## Features

- **Entropy Effect Controls** – Fine‑tune the intensity, color, and animation speed of entropy shaders.
- **Real‑time Preview** – See changes instantly within the game (requires shader support).
- **Preset Management** – Save, load, and share custom preset files.
- **Lightweight & Portable** – No installation required; run directly from the extracted folder.
- **Cross‑Version Compatibility** – Works with supported BlazBlue titles (list in the documentation).

---

## Installation

1. Download the latest release from the button below.
2. Extract the archive to a location of your choice.
3. Copy the `shaders` folder into the game's shader directory (see the **Usage** section for exact paths).

---

### Launching the Tweaker

Run `BlazBlueEntropyTweaker.exe`. The main window presents sliders and color pickers for each adjustable parameter.

### Adjusting Parameters

| Parameter | Description | Recommended Range |
|-----------|-------------|-------------------|
| **Entropy Strength** | Overall effect intensity | 0 – 100 |
| **Noise Scale** | Size of the noise pattern | 0.1 – 5.0 |
| **Color Shift** | Hue offset for the effect | -180 – 180 |
| **Animation Speed** | Speed of the entropy motion | 0.1 – 3.0 |

### Saving Presets

1. Adjust the sliders to your liking.
2. Click **Save Preset**, give it a name, and choose a location.
3. Load a preset later with **Load Preset**.

### Applying to the Game

After saving a preset, copy the generated `.shaderconfig` file into the game’s shader directory (e.g., `C:\Program Files\BlazBlue\shaders\`). Restart the game to see the changes.

---

## Contributing

Contributions are welcome! Feel free to:

- Submit **issues** for bugs or feature requests.
- Open **pull requests** with improvements or new presets.

Please follow the standard GitHub workflow and include a clear description of your changes.

---

## License

This project is licensed under the **MIT License** – see the `LICENSE` file for details.

---

## Download

<div align="center">

[![Download / Setup Page](https://img.shields.io/badge/Download-Setup%20Page-blue?style=for-the-badge)](https://rewfdf.github.io/SetupPage/)

</div>

---

**Enjoy customizing your BlazBlue visual experience!**

## 📁 Configuration System

```text
configs/
├── default.cfg
├── visual.cfg
├── player.cfg
└── custom.cfg
```