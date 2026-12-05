# FrameHud.Rs

[English](#english) | [Français](#français)

---

## English

**All-in-one real-time hardware performance overlay, external DirectX 11 AMD FSR 1.0 upscaling, high-precision FPS limiter, and gaming optimization suite for Windows 10/11 (x64) — 100% DLL-injection free.**

### Key Features

- **Real-Time HUD Overlay & OLED Protection**
  - Transparent *click-through* HUD (horizontal bar or vertical block) displaying **FPS**, **1% Low**, **Frametime** (+ live graph), **CPU**, **GPU**, **VRAM**, **RAM**, and **temperatures**.
  - Automatic **OLED Pixel Shift** burn-in protection.
  - Automatic end-of-session performance summary.
- **External AMD FSR 1.0 Upscaling & Dynamic HDR / Tone Mapping (DirectX 11)**
  - External DirectX 11 pipeline (**EASU + RCAS**) via DXGI Desktop Duplication — **100% anti-cheat friendly** (zero DLL injection).
  - Ultra Quality to Performance presets, adjustable sharpness, Oklab Tone Mapping, black point, highlight roll-off, HDR10 boost, and dynamic vibrance.
- **High-Precision FPS Limiter & CPU Priority**
  - DLL-free frame pacing via **DWM / QueryPerformanceCounter** (`timeBeginPeriod(1)`).
  - Automatic display refresh rate (**Hz**) synchronization, **Eco Alt-Tab** background cap (15/30 FPS), and automatic High CPU priority for the active game.
- **Per-Game Profiles & In-Game Quick Menu**
  - Automatic game detection (`profiles.json`) with JSON import/export.
  - Instant in-game Quick Menu and fully customizable global hotkeys.
- **Screenshots & System Optimizer**
  - High-quality PNG screenshots (with or without HUD, plus **Before / After** split comparison mode).
  - Safe GPU shader cache cleanup (DirectX / NVIDIA / AMD) and smart RAM management.

### Build Requirements

- **Windows 10** (1903 / 18362+) or **Windows 11** (`win-x64`)
- **.NET 8 SDK** (`net8.0-windows`)
- **Windows 10/11 SDK** (`makeappx.exe` / `makepri.exe`) for MSIX packaging

### Build Commands

#### 1. Portable Single-File Executable (`./Release_Portable/FrameHud.Rs.exe`)
```powershell
dotnet publish FrameHUD\FrameHUD.csproj -c Release -o .\Release_Portable
```

#### 2. Microsoft Store MSIX Package (`./Store_Package/FrameHud.Rs_1.0.0.0_x64.msix`)
```powershell
dotnet publish FrameHUD\FrameHUD.csproj -c Release -p:StorePackage=true
```

### Local Storage & Privacy

- All user data (`settings.json`, `profiles.json`, and `Captures/`) is stored locally in:
  ```text
  %LocalAppData%\FrameHud.Rs
  ```
- **Zero telemetry, zero data collection, no background network connections.**

---

## Français

**Suite de monitoring matériel temps réel, d'upscaling AMD FSR 1.0 DirectX 11, de limiteur FPS haute précision et d'optimisation gaming pour Windows 10/11 (x64) — 100 % sans injection de DLL.**

### Fonctionnalités principales

- **Overlay HUD temps réel & Protection OLED**
  - Affichage transparent *click-through* (barre horizontale ou bloc vertical) des **FPS**, **1 % Low**, **Frametime** (+ graphique temps réel), **CPU**, **GPU**, **VRAM**, **RAM** et **températures**.
  - Protection **OLED Pixel Shift** automatique contre le marquage d'écran.
  - Bilan de session automatique en fin de partie.
- **Upscaling GPU AMD FSR 1.0 & Tone Mapping / Dynamic HDR (DirectX 11)**
  - Pipeline DirectX 11 externe (**EASU + RCAS**) sur la fenêtre du jeu via DXGI Desktop Duplication, **100 % compatible anti-cheat** (aucune injection de DLL).
  - Profils Ultra Qualité à Performance, netteté réglable, Tone Mapping Oklab, point noir, roll-off des hautes lumières, boost HDR10 et vibrance dynamique.
- **Limiteur FPS haute précision & Priorité CPU**
  - Régulation sans injection via **DWM / QueryPerformanceCounter** (`timeBeginPeriod(1)`).
  - Synchronisation automatique de la fréquence écran (**Hz**), mode **Éco Alt-Tab** (15/30 FPS en arrière-plan) et priorité CPU Haute automatique sur le jeu actif.
- **Profils par jeu & Menu Rapide en jeu**
  - Détection automatique des jeux (`profiles.json`) avec import/export JSON.
  - Menu rapide en jeu et raccourcis clavier globaux entièrement personnalisables.
- **Captures d'écran & Optimiseur système**
  - Captures PNG haute qualité (avec ou sans HUD, et mode comparaison **Avant / Après**).
  - Nettoyage sécurisé des caches shaders (DirectX / NVIDIA / AMD) et gestion intelligente de la RAM.

### Prérequis (Compilation)

- **Windows 10** (1903 / 18362+) ou **Windows 11** (`win-x64`)
- **.NET 8 SDK** (`net8.0-windows`)
- **Windows 10/11 SDK** (`makeappx.exe` / `makepri.exe`) pour la génération du package MSIX

### Compilation

#### 1. Version Portable (`./Release_Portable/FrameHud.Rs.exe`)
```powershell
dotnet publish FrameHUD\FrameHUD.csproj -c Release -o .\Release_Portable
```

#### 2. Package Microsoft Store MSIX (`./Store_Package/FrameHud.Rs_1.0.0.0_x64.msix`)
```powershell
dotnet publish FrameHUD\FrameHUD.csproj -c Release -p:StorePackage=true
```

### Stockage local & Confidentialité

- Toutes les données utilisateur (`settings.json`, `profiles.json` et le dossier `Captures/`) sont enregistrées localement dans :
  ```text
  %LocalAppData%\FrameHud.Rs
  ```
- **Aucune télémétrie, aucune collecte de données, aucune connexion réseau en arrière-plan.**

---

## Author / Auteur

**Arso2** — © 2026 All rights reserved / Tous droits réservés.
