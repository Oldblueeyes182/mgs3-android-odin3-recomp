# MGS3 HD (Shield Recompilation) — Odin 3 / ARM64 Android Patches

Community patches, runtime fixes, and build scripts for running the *Metal Gear Solid 3: Snake Eater HD* Android recompilation build kit cleanly on ARM64 Android handhelds such as the AYN Odin 3.

> **Important — No Game Assets Included:** This repository contains **zero** copyrighted game assets, binaries, textures, audio, save files, or proprietary Konami/NVIDIA files. You must supply your own legally obtained copy of the game and build kit files locally on your machine.

## What's Included / Current Status

* **Input & Hardware:** Native D-pad input support (`dpadNativo` / `dpadFisico`), physical D-pad handling in `ControleMGS3.java`, and hardware volume button passthrough (`KEYCODE_VOLUME_UP` / `KEYCODE_VOLUME_DOWN` / `KEYCODE_VOLUME_MUTE`) in `ArranqueTelaCheiaMGS3HD.java`.
* **Rendering:** Stabilized 3D projection and shader uniform scanning for terrain, foliage, skybox, and character rendering on Adreno / ARM64 targets.
* **Stability & Saves:** Null-object and invalid-method-ID guards in `jni_ponte.c` and `jni_auto.c` so missing Shield cloud-save (`SaveGameManager`) objects do not abort ART during codec saves, allowing local saves to `saveData/` to complete cleanly.
* **UI Polish:** Updated menu labeling from MGS2 to MGS3.

## Requirements & Legal Notice

* **Own Your Game Files:** This project does not distribute game ROMs, ISOs, APKs, or extracted assets. Any game files used during recompilation or packaging must come from media/software you legally own.
* **Upstream Attribution:** Built on top of the open MGS3 HD Android recompilation build kit (`mgs3-build-kit` / `mgs3-android`). Respect all upstream licenses and third-party notices.
* **Signing Key:** Do not commit release or personal signing keystores to Git. Generate or use a local debug/release keystore on your machine when signing APKs.

## Basic Build & Sign Workflow (Windows / PowerShell)

1. Place your local recompilation build kit and required game input files in your local workspace (excluded from Git via `.gitignore`).
2. Apply the Java (`java_tela`) and C (`runtime`) patches from this repository.
3. Build `classes2.dex` (`compilar.sh`), compile the target native libraries (`construir_android.py`), and package the APK (`empacotar.py`).
4. Sign the resulting APK locally with `apksigner` and install via `adb`.

## Roadmap / Next Up

* Add an optional in-game performance overlay / menu hotkey toggle.
* Document controller mapping and per-area stability notes as playthrough testing progresses.