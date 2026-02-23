![Illustration du projet](assets/dimmable_led.jpeg)

[English](README.md) | Français

# Dimmable LED — STM32F446RE

Projet embarqué STM32 pour piloter une LED dimmable (variation d’intensité) sur **STM32F446RE** avec STM32CubeIDE/HAL.

## Aperçu

Ce dépôt contient :
- la configuration CubeMX (`Dimmable_led.ioc`)
- le code applicatif (`Core/Src`, `Core/Inc`)
- les drivers STM32 HAL/CMSIS (`Drivers/`)
- les fichiers de startup et scripts linker

## Arborescence principale

- `Core/` : code utilisateur et callbacks HAL
- `Drivers/` : HAL + CMSIS
- `Startup/` : fichier startup assembleur
- `Debug/` : artefacts de compilation (ignorés via `.gitignore`)

## Prérequis

- STM32CubeIDE
- Carte Nucleo/STM32 basée sur **STM32F446RE**
- Câblage LED (et résistance) selon ton schéma matériel

## Build & Flash

1. Ouvrir le projet dans STM32CubeIDE.
2. Générer/actualiser le code depuis `.ioc` si nécessaire.
3. Compiler le projet (`Build`).
4. Flasher la cible (`Run`/`Debug`) via ST-Link.

## Notes

- Les fichiers générés de build sont exclus du versioning via `.gitignore`.
- Ajoute ici les détails de configuration PWM (timer/canal/fréquence) selon ton montage.
