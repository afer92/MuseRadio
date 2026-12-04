# Changelog

🇫🇷 Ce document répertorie les principales évolutions du projet **MuseRadio** pour ses versions stables et correctives, disponible sur [GitHub](https://github.com/afer92/MuseRadio/releases).  
🇬🇧 This document lists the main updates to the **MuseRadio** project across its stable and patch releases, available on [GitHub](https://github.com/afer92/MuseRadio/releases).

---

## [Unreleased]

---

## [v1.0.5] - 2026-11-26

### 🇫🇷 Français
* **Écran de veille Horloge (`clockP`)** : luminosité astronomique adaptative (`sun`), réglages Home Assistant (curseurs et délai), indicateurs `MIC OFF` et `USB`, et transitions rapides.
* **Coupure du microphone (`Mute Microphone`)** : switch dans Home Assistant et appui long (≥ 1 s) sur l'encodeur gauche (`GPIO45`).
* **Télécommande Infrarouge (`GPIO47`, NEC)** : navigation des presets, stations Web Radio, touche `Bin` pour retour à l'horloge et double appui rouge pour redémarrage sécurisé.
* **Sortie audio & Documentation** : indicateur permanent `CASQUE`, package minimal ESPHome (`examples/raspiaudio-minimal.yaml`), installateur web bilingue et schémas de télécommande, avec prérequis solaires (`secrets.yaml`).

### 🇬🇧 English
* **Smart Clock Screensaver (`clockP`)**: Astronomical day/night brightness (`sun`), Home Assistant sliders/timeout, top `MIC OFF` and `USB` status badges, and fast transitions.
* **Microphone Mute Control**: Home Assistant switch and long-press (≥ 1 s) physical toggle on left rotary encoder (`GPIO45`).
* **Full Infrared Remote Control (`GPIO47`, NEC)**: Preset and station navigation, `Bin` key for clock return, and red button double-press safe reboot.
* **Audio Feedback & Documentation**: Permanent `CASQUE` headphone indicator, ESPHome minimal package (`examples/raspiaudio-minimal.yaml`), bilingual web installer, remote diagrams, and solar prerequisites (`secrets.yaml`).

---

## [v1.0.4] - 2026-11-25

### 🇫🇷 Français
* **Écran de veille enrichi (`clockP`)** : badges `MIC OFF` et `USB`, luminosité astronomique (75 % / 25 %) et transitions rapides.
* **Coupure du microphone & Télécommande** : switch Home Assistant, appui long sur encodeur gauche, navigation des presets et touche `Bin`.
* **Sortie audio & Package** : indicateur `CASQUE`, `examples/raspiaudio-minimal.yaml` et installateur Web bilingue.

### 🇬🇧 English
* **Enhanced Clock Screensaver (`clockP`)**: `MIC OFF` and `USB` status badges, astronomical brightness (75% / 25%), and fast transitions.
* **Microphone Mute & Remote**: Home Assistant switch, rotary encoder long-press, preset navigation, and `Bin` key.
* **Audio Feedback & Package**: Permanent `CASQUE` indicator, `examples/raspiaudio-minimal.yaml`, and bilingual Web Installer.

---

## [v1.0.3] - 2026-11-25

### 🇫🇷 Français
* **Horloge (`clockP`) & Volume** : activation après 60 s, luminosité solaire adaptative (75 % jour / 25 % nuit), navigation Web Radio et volume initial à 20 %.
* **Installateur Web** : refonte de la page de flashage GitHub Pages en version bilingue FR / EN.

### 🇬🇧 English
* **Smart Clock (`clockP`) & Volume**: 60 s idle activation, solar-based astronomical brightness (75% day / 25% night), direct Web Radio navigation, and 20% initial volume cap.
* **Web Installer**: Redesigned GitHub Pages flasher with a bilingual EN / FR interface.

---

## [v1.0.2] - 2026-11-24

### 🇫🇷 Français
* **Horloge & Commandes IR** : écran de veille après 1 h avec luminosité horaire (75 % / 25 %), codes NEC Web Radio et mise à jour bilingue du `README.md`.

### 🇬🇧 English
* **Clock & IR Controls**: Idle screensaver after 1 hour with scheduled brightness (75% / 25%), NEC codes for Web Radio, and updated bilingual `README.md`.

---

## [v1.0.1] - 2026-11-23

### 🇫🇷 Français
* **Automatisation** : mise en place de la compilation automatique des binaires (`.bin`) pour le flashage web.

### 🇬🇧 English
* **Automation**: Automated binary (`.bin`) builds setup for browser-based flashing.

---

## [v1.0.0] - 2026-11-23

### 🇫🇷 Français
* **Double mode Radio & Assistant** : intégration de Music Assistant (FLAC multiroom) et mode Web Radio MP3 autonome, assistant vocal local (`microWakeWord`) et Home Assistant Assist (`temporary_assist`).
* **Interface & Matériel** : écran ST7789V 320×240, courbe ES8388, prise casque, jauge batterie 22 points et télécommande IR NEC.

### 🇬🇧 English
* **Dual Radio Modes & Assistant**: Music Assistant integration alongside standalone MP3 Web Radio mode, local wake word detection (`microWakeWord`), and Home Assistant Assist support (`temporary_assist`).
* **UI & Hardware**: ST7789V 320×240 display, ES8388 volume curve, headphone detection, 22-point battery curve, and NEC IR remote support.

[Unreleased]: https://github.com/afer92/MuseRadio/compare/v1.0.5...HEAD
[v1.0.5]: https://github.com/afer92/MuseRadio/compare/v1.0.4...v1.0.5
[v1.0.4]: https://github.com/afer92/MuseRadio/compare/v1.0.3...v1.0.4
[v1.0.3]: https://github.com/afer92/MuseRadio/compare/v1.0.2...v1.0.3
[v1.0.2]: https://github.com/afer92/MuseRadio/compare/v1.0.1...v1.0.2
[v1.0.1]: https://github.com/afer92/MuseRadio/compare/v1.0.0...v1.0.1
[v1.0.0]: https://github.com/afer92/MuseRadio/releases/tag/v1.0.0
