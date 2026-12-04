# Changelog

Ce document répertorie les principales évolutions du projet **MuseRadio** pour ses versions stables et correctives, disponible sur [GitHub](https://github.com/afer92/MuseRadio/releases).

---

## [v1.0.5] - 2026-11-26
* **Écran de veille Horloge (`clockP`)** : ajouts des réglages de luminosité jour/nuit et délai d'inactivité dans Home Assistant, adaptation astronomique via les données solaires, indicateurs visuels `MIC OFF` / `USB`, et raccourcis de transition rapide (touche IR `Bin`, arrêt Web Radio ou Music Assistant).
* **Coupure du microphone** : nouveau switch dans Home Assistant et activation physique par appui long sur l'encodeur gauche (`GPIO45`).
* **Télécommande IR (NEC - `GPIO47`)** : navigation dans les presets Music Assistant, changement/lecture de stations Web Radio, arrêt global (`Bin`) et redémarrage sécurisé avec confirmation par double appui sur le bouton rouge.
* **Audio et Documentation** : affichage permanent du statut `CASQUE` et ajout de schémas illustrés de la télécommande.
* **Prérequis** : ajout des coordonnées géographiques (`latitude` / `longitude`) dans `secrets.yaml`.
---
* **Smart & Configurable Clock Screensaver (`clockP`)**:
  * **Astronomical Day/Night Brightness (`sun`)**: Automatically adjusts backlight brightness based on local sunrise and sunset times.
  * **Home Assistant Controls**: Added **Clock Brightness Day** (default 75%), **Clock Brightness Night** (default 25%), and **Clock Standby Timeout** (default 60 s) sliders.
  * **Status Badges**: Displays top **`MIC OFF`** and **`USB`** charging indicators on the clock screen.
  * **Fast Transitions**: Immediate switch to the clock via the IR `Bin` key, `1.5 s` after stopping local Web Radio (Button 4), and `5 s` after Music Assistant stops.
* **Microphone Mute Control (`Mute Microphone`)**:
  * Added a **Mute Microphone** switch in Home Assistant, also toggleable via a **long press (≥ 1 s)** on the left rotary encoder click (`GPIO45`).
* **Full Infrared Remote Control (`GPIO47`, NEC protocol)**:
  * **Up / Down Arrows**: Cycle through the 3 Music Assistant presets (Buttons 1–3).
  * **Left / Right Arrows & `OK`**: Switch Web Radio stations (previous / next) and toggle playback.
  * **`Bin` Key**: Immediately stops all active playback (Music Assistant, Web Radio, TTS announcements) and switches straight to the clock screen.
  * **`Red` Button (double-press)**: On-screen confirmation (`REBOOT ? (2x)`) followed by a safe device reboot (also available via the **Restart Radio** button in Home Assistant).
* **Headphone / Speaker Output Feedback**:
  * Permanent **`CASQUE`** indicator above the volume bar when headphones are plugged in, plus on-screen feedback on jack insertion/removal.
* **Remote Package & Illustrated Documentation**:
  * Added **`examples/raspiaudio-minimal.yaml`** for minimal remote package deployment in ESPHome Dashboard.
  * Redesigned bilingual GitHub Pages Web Installer (EN / FR) and added illustrated IR remote diagrams (`docs/remote_en.jpg` / `docs/remote_fr.jpg`).
## [v1.0.4] - 2026-11-25
* **Écran de veille & Audio** : intégration des badges `MIC OFF` / `USB`, gestion physique du micro et indicateurs de prise casque.
* **Télécommande & Package** : extension des contrôles IR et ajout de l'exemple de configuration distant ESPHome (`raspiaudio-minimal.yaml`).
---
* **Enhanced Clock Screensaver (`clockP`)**:
  * Added top status badges: red **`MIC OFF`** indicator when muted and teal **`USB`** indicator while charging.
  * **Astronomical Day/Night Brightness (`sun`)**: Automatically adjusts backlight brightness to **75%** during daytime and **25%** at night based on local sunrise and sunset times.
  * **Fast Clock Transitions**: Immediate switch via the IR `Bin` key, `1.5 s` after stopping local Web Radio (Button 4), and `5 s` after Music Assistant stops.
* **Microphone Mute Control (`Mute Microphone`)**:
  * Added a **Mute Microphone** switch in Home Assistant, also toggleable via a **long press (≥ 1 s)** on the left rotary encoder button (`GPIO45`).
* **Extended Infrared Remote Support**:
  * **Up / Down Arrows**: Cycle through the 3 Music Assistant presets (Buttons 1–3).
  * **`Bin` Key**: Immediately stops all active playback (Music Assistant, Web Radio, TTS announcements) and switches straight to the clock screen.
  * Direct Web Radio station navigation (next / previous) and playback toggle.
* **Headphone / Speaker Output Feedback**:
  * Permanent **`CASQUE`** indicator above the volume bar when headphones are connected, plus on-screen feedback on jack insertion/removal.
* **Remote Package Example & Redesigned Web Installer (EN / FR)**:
  * Added **`examples/raspiaudio-minimal.yaml`** for minimal remote package deployment in ESPHome Dashboard.
  * Modernized GitHub Pages flasher matching the radio's UI theme with interactive *Player* and *Clock* screen previews.
## [v1.0.3] - 2026-11-25
* **Luminosité astronomique** : calcul dynamique jour/nuit basé sur l'heure solaire et réduction du délai d'inactivité à 60 s.
* **Volume et Web** : adoucissement du volume de démarrage initial à 20 % et refonte de l'installateur Web bilingue (FR/EN) sur GitHub Pages.
---
* **Smart Clock Screensaver (`clockP`)**:
  * Automatically activates after `60 s` of inactivity, displaying the current time, date, outdoor temperature, weather icon, and battery gauge.
  * **Astronomical Day/Night Brightness (`sun`)**: Automatically adjusts backlight brightness to **75%** during daytime and **25%** at night based on local sunrise and sunset times.
* **Extended Infrared Remote Support**:
  * Added direct Web Radio station navigation (next / previous) and local Web Radio start/stop toggle.
* **Softer Startup & Web Radio Volume**:
  * Lowered initial local Web Radio volume and boot chime cap to **20%** (`0.20`).
* **Redesigned Bilingual Web Installer (EN / FR)**:
  * Modernized GitHub Pages flasher matching the radio's UI theme, including interactive previews for both *Player* and *Clock* screens.
## [v1.0.2] - 2026-11-24
* **Horloge & Météo (`clockP`)** : introduction de l'écran de veille après 1 h d'inactivité avec luminosité horaire variable.
* **Infrarouge & Docs** : élargissement des commandes NEC et mise à jour bilingue du `README.md`.
---
* **Clock & Weather Screensaver (`clockP`) with Adaptive Day/Night Brightness**:
  * After 1 hour (`3600 s`) of idle inactivity, the display switches to a clean digital clock showing the French date, outdoor temperature, weather icon, and battery level.
  * **Automatic Day/Night Backlight (`update_clock_brightness`)**: Adjusts screen brightness to **75% during daytime** (07:00–21:59) for better readability and **25% at night** (22:00–06:59), updating automatically every minute.
* **Extended Infrared Remote Controls (NEC)**:
  * Added Next/Previous Web Radio station navigation (`0xF50A` / `0xFD02`) and direct Local Web Radio toggle (`0xF906`).
* **Documentation & Attribution**:
  * Updated bilingual `README.md` (EN/FR) with upstream attribution to [RASPIAUDIO/esphomeRadio](https://github.com) and clock screensaver details.
## [v1.0.1] - 2026-11-23
* **Automatisation** : mise en place de la compilation automatique des binaires (`.bin`) pour le flashage Web.

## [v1.0.0] - 2026-11-23
* **Lancement initial** : mode double Radio (Music Assistant / Web Radio MP3), assistant vocal local avec `microWakeWord` et Home Assistant Assist, interface ST7789V (320×240) et gestion matérielle avancée (codec ES8388, batterie, télécommande IR).
---
* **Dual Radio Modes:** Seamless integration with **Music Assistant** (48 kHz FLAC multiroom playback via Sendspin, presets on Buttons 1–3) alongside a **standalone MP3 Web Radio** mode (Button 4 + rotary station selector) that works independently of Home Assistant.
* **Smart Voice Assistant:** Local wake word detection (`microWakeWord`) and **Home Assistant Assist** support with automatic I2S bus switching (`temporary_assist`) to pause and resume music cleanly.
* **Event-Driven UI (ST7789V 320×240):** High-performance display featuring Home Assistant weather, battery gauge, Wi-Fi signal strength, and visual action feedback.
* **Hardware Optimization:** ES8388 codec fine volume curve, automatic headphone jack detection, 22-point polynomial battery curve, and NEC IR remote support.
