# GAIA Sentinel — project collection

Reports, photographs, MicroPython sensor-node firmware and a Python desktop application for GAIA Sentinel. This repository mixes several project versions rather than one installable package.

**Tech stack:** Python, CustomTkinter/Tkinter, SQLite, OpenCV/Ultralytics and ESP32/ESP8266 MicroPython.

## Layout

- `USER app 2.0/`: desktop application, firmware experiments, bundled models and firmware images.
- `Air Node/`, `Water Node/`, `Hepa Node/`, `Genesis Node/`: node code and supporting material.
- Other directories: project reports and screenshots.

## Run or inspect

For the desktop application, use a Python virtual environment with Tk support:

```sh
cd "USER app 2.0"
python3 -m venv .venv
. .venv/bin/activate
pip install -r requirements.txt
export GAIA_EMAIL_PASSWORD=''  # Set privately only if using email alerts.
python iPT_UA_main.py
```

TODO: Verify this desktop entry point, dependency completeness, database initialization, model provenance and supported operating system. It is identified from the source, not a successful end-to-end run.

MicroPython files require a supported device; they cannot be run as ordinary desktop Python. For the firmware experiments in `USER app 2.0/`, copy `local_config.example.py` to ignored `local_config.py`, fill Wi-Fi values privately, and upload it alongside the selected firmware. Each node's `*_code/` directory similarly includes an AP-password example: copy it to `local_config.py`, set a unique password of at least 8 characters and upload it with `website.py`. TODO: confirm board variants, wiring, firmware versions and flashing steps. Keep `gaia_wifi.json` private.

## Status and proposed cleanup

TODO: Owner to confirm active / finished / archived. Propose splitting a curated documentation/firmware collection from the desktop app and then archiving the old bundle. No split, rename, archive or visibility change has been performed. PDFs, photographs, model files and firmware images remain pending an ownership/provenance review.

## Credential rotation

An email app password and Wi-Fi passwords were embedded in the desktop/firmware sources, and four node implementations shared a fixed AP password. Replace/rotate those values on the actual accounts, networks and devices. The cleanup moves them into private environment/device configuration. The desktop programmer also prefilled a Wi-Fi password; it now starts blank and writes/uploads ignored device configuration instead of embedding passwords in tracked firmware. Old Git history still contains them.

## Reuse

TODO: Confirm reuse intent, contributor and model/media/firmware rights, then choose a license. Do not assume all bundled third-party material can be relicensed.
