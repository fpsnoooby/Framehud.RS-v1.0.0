<div align="center">

<img src="Wide310x150Logo.png" alt="FrameHud.Rs" width="310" />

# FrameHud.Rs

**Real-Time Performance HUD Overlay • External DirectX 11 AMD FSR 1.0 • Dynamic HDR • DLL-Free FPS Limiter**

[![Release](https://img.shields.io/github/v/release/fpsnoooby/Framehud.RS-v1.0.0?color=E50914&label=Download&style=for-the-badge)](https://github.com/fpsnoooby/Framehud.RS-v1.0.0/releases/latest)
[![Platform](https://img.shields.io/badge/Windows-10%20%2F%2011%20x64-0A0A0C?style=for-the-badge&logo=windows)](https://github.com/fpsnoooby/Framehud.RS-v1.0.0/releases/latest)
[![DirectX 11](https://img.shields.io/badge/DirectX-11-E50914?style=for-the-badge)](https://github.com/fpsnoooby/Framehud.RS-v1.0.0)
[![Anti-Cheat Safe](https://img.shields.io/badge/Anti--Cheat%20Safe-Zero%20DLL%20Injection-16A34A?style=for-the-badge)](https://github.com/fpsnoooby/Framehud.RS-v1.0.0)

[English](#english) • [Français](#français) • [Screenshots](#screenshots) • [Download](https://github.com/fpsnoooby/Framehud.RS-v1.0.0/releases/latest)

</div>

---

## Screenshots

<table>
  <tr>
    <td><img src="FrameHudRs_2026-12-05_14-28-53.png" alt="FrameHud.Rs Screenshot 1" /></td>
    <td><img src="FrameHudRs_2026-12-05_14-28-56.png" alt="FrameHud.Rs Screenshot 2" /></td>
  </tr>
  <tr>
    <td><img src="FrameHudRs_2026-12-05_14-29-04.png" alt="FrameHud.Rs Screenshot 3" /></td>
    <td><img src="FrameHudRs_2026-12-05_14-29-09.png" alt="FrameHud.Rs Screenshot 4" /></td>
  </tr>
  <tr>
    <td><img src="FrameHudRs_2026-12-05_14-29-14.png" alt="FrameHud.Rs Screenshot 5" /></td>
    <td><img src="FrameHudRs_2026-12-05_14-32-41.png" alt="FrameHud.Rs Screenshot 6" /></td>
  </tr>
</table>

---

## English

**FrameHud.Rs** is an all-in-one hardware monitoring, GPU upscaling, and gaming optimization suite for Windows 10 and Windows 11 (`win-x64`), engineered for maximum smoothness while remaining **100% anti-cheat friendly** (zero DLL injection into games).

### Key Features

| Module | Capabilities |
| :--- | :--- |
| **Overlay HUD & OLED Protection** | Transparent click-through horizontal bar or vertical block displaying **FPS**, **1% Low**, **Frametime** (+ live graph), **CPU**, **GPU**, **VRAM**, **RAM**, and **temperatures**. Includes automatic **OLED Pixel Shift** burn-in protection and end-of-session summaries. |
| **AMD FSR 1.0 & Dynamic HDR (DX11)** | External DirectX 11 pipeline (**EASU + RCAS**) via DXGI Desktop Duplication — **zero DLL injection**. Ultra Quality to Performance presets, adjustable sharpness, Oklab Tone Mapping, black point, highlight roll-off, HDR10 boost, and dynamic vibrance. |
| **FPS Limiter & CPU Priority** | DLL-free frame pacing via **DWM / QueryPerformanceCounter** (`timeBeginPeriod(1)`), automatic display refresh rate (**Hz**) sync, **Eco Alt-Tab** background cap (15/30 FPS), and automatic High CPU priority for the active game. |
| **Per-Game Profiles & Quick Menu** | Automatic game detection (`profiles.json`) with JSON import/export, instant in-game Quick Menu, and fully customizable global hotkeys. |
| **Screenshots & System Optimizer** | High-quality PNG screenshots (with or without HUD, plus **Before / After** split comparison), safe GPU shader cache cleanup (DirectX / NVIDIA / AMD), and smart RAM management. |

### Quick Start
1. Download the latest portable archive from **[Releases](https://github.com/fpsnoooby/Framehud.RS-v1.0.0/releases/latest)**.
2. Extract and launch `FrameHud.Rs.exe` *(requires Windows 10 1903+ / Windows 11 x64, DirectX 11 GPU, and .NET 8 Desktop Runtime)*.
3. All settings, profiles, and screenshots are stored locally in `%LocalAppData%\FrameHud.Rs`.

### Privacy & Security
- **100% Local**: Zero telemetry, zero analytics, zero background network connections.
- **100% External**: No DLL injection into game processes.

---

## Français

**FrameHud.Rs** est une suite complète de monitoring matériel, d'upscaling GPU et d'optimisation gaming pour Windows 10 et Windows 11 (`win-x64`), conçue pour une fluidité maximale tout en restant **100 % compatible anti-cheat** (aucune injection de DLL).

### Fonctionnalités principales

- **Overlay HUD temps réel & Protection OLED** : barre horizontale ou bloc vertical transparent (*click-through*) affichant **FPS**, **1 % Low**, **Frametime** (+ graphique temps réel), **CPU**, **GPU**, **VRAM**, **RAM** et **températures**, avec protection **OLED Pixel Shift** et bilan automatique en fin de session.
- **Upscaling AMD FSR 1.0 & Tone Mapping / Dynamic HDR (DirectX 11)** : pipeline DirectX 11 externe (**EASU + RCAS**) via DXGI Desktop Duplication, profils Ultra Qualité à Performance, netteté réglable, Tone Mapping Oklab, point noir, roll-off des hautes lumières, boost HDR10 et vibrance dynamique.
- **Limiteur FPS haute précision & Priorité CPU** : régulation sans injection via **DWM / QPC**, synchronisation automatique de la fréquence écran (**Hz**), mode **Éco Alt-Tab** (15/30 FPS) et priorité CPU Haute automatique sur le jeu actif.
- **Profils par jeu, Menu Rapide & Optimiseur système** : détection automatique des jeux (`profiles.json`) avec import/export, menu rapide en jeu par raccourcis globaux personnalisables, captures d'écran **Avant / Après** et nettoyage sécurisé des caches shaders (DirectX / NVIDIA / AMD).

### Démarrage rapide
1. Téléchargez la dernière archive portable dans **[Releases](https://github.com/fpsnoooby/Framehud.RS-v1.0.0/releases/latest)**.
2. Extrayez et lancez `FrameHud.Rs.exe` *(Windows 10 1903+ / Windows 11 x64, GPU DirectX 11, Runtime Desktop .NET 8)*.
3. Vos réglages, profils et captures sont enregistrés localement dans `%LocalAppData%\FrameHud.Rs`.

---

<div align="center">

**Author / Auteur : Arso2** — © 2026 All rights reserved / Tous droits réservés.

</div>
