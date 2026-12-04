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
* **Smart & Configurable Clock Screensaver (`clockP`)**
* **Microphone Mute Control (`Mute Microphone`)**
* **Full Infrared Remote Control (`GPIO47`, NEC protocol)**
* **Headphone / Speaker Output Feedback**
* **Remote Package & Illustrated Documentation**
## [v1.0.4] - 2026-11-25
* **Écran de veille & Audio** : intégration des badges `MIC OFF` / `USB`, gestion physique du micro et indicateurs de prise casque.
* **Télécommande & Package** : extension des contrôles IR et ajout de l'exemple de configuration distant ESPHome (`raspiaudio-minimal.yaml`).
---
* **Enhanced Clock Screensaver (`clockP`)**
* **Microphone Mute Control (`Mute Microphone`)**
* **Extended Infrared Remote Support**
* **Headphone / Speaker Output Feedback**
* **Remote Package Example & Redesigned Web Installer (EN / FR)**
## [v1.0.3] - 2026-11-25
* **Luminosité astronomique** : calcul dynamique jour/nuit basé sur l'heure solaire et réduction du délai d'inactivité à 60 s.
* **Volume et Web** : adoucissement du volume de démarrage initial à 20 % et refonte de l'installateur Web bilingue (FR/EN) sur GitHub Pages.
---
* **Smart Clock Screensaver (`clockP`)**
* **Extended Infrared Remote Support**
* **Softer Startup & Web Radio Volume**
* **Redesigned Bilingual Web Installer (EN / FR)**
## [v1.0.2] - 2026-11-24
* **Horloge & Météo (`clockP`)** : introduction de l'écran de veille après 1 h d'inactivité avec luminosité horaire variable.
* **Infrarouge & Docs** : élargissement des commandes NEC et mise à jour bilingue du `README.md`.
---
* **Clock & Weather Screensaver (`clockP`) with Adaptive Day/Night Brightness**:
* **Extended Infrared Remote Controls (NEC)**
## [v1.0.1] - 2026-11-23
* **Automatisation** : mise en place de la compilation automatique des binaires (`.bin`) pour le flashage Web.

## [v1.0.0] - 2026-11-23
* Initial release featuring core playback and radio streaming capabilities.

