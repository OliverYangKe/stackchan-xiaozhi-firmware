# Project agent memory

This file is the project's committed home for project-intrinsic agent knowledge: build, test, release, architecture, and sharp-edge notes that should travel with the code.

- Add durable project-specific notes here as they are discovered through real work.

## Wake-word detection (M5Stack CoreS3 / ESP32-S3)

The on-device wake detector is the ONLY thing that wakes the robot (`on_wake_word_detected` →
`MAIN_EVENT_WAKE_WORD_DETECTED` in `application.cc`); VAD does not wake from idle.

**The detector class is chosen at runtime by which model prefix is packed, NOT by the
`CONFIG_USE_*_WAKE_WORD` compile-time choice.** In `AudioService::SetModelsList`
(`main/audio/audio_service.cc`), on S3/P4: if the models list contains a MultiNet (`ESP_MN_PREFIX`)
model → `CustomWakeWord`; else if a WakeNet (`ESP_WN_PREFIX`) model → `AfeWakeWord`; else none.

The models list comes from the **assets bundle** `generated_assets.bin` (`main/assets.cc` loads the
`srmodels` entry and calls `SetModelsList`), NOT the `model` partition at 0x10000
(`esp_srmodel_init("model")` is only a fallback when the list is null). That bundle is built by
`scripts/build_default_assets.py`, which packs WakeNet models only when
`USE_ESP/AFE_WAKE_WORD`, and MultiNet models only when `USE_CUSTOM_WAKE_WORD`. So the packed set —
and therefore the detector class — is driven by the wake-word TYPE in `sdkconfig.defaults`.

Consequences:
- **MultiNet (`USE_CUSTOM_WAKE_WORD`) is the wrong tool for wake gating**: it matches all audio onto
  its single command and false-fires on any sound regardless of `set_det_threshold`. Tightening
  `CONFIG_WAKE_WORD_SENSITIVITY_*` (baked into the bundle's `index.json`, HIGH→0.20/MED→0.35/LOW→0.50)
  does NOT fix this.
- For "wake only on 你好小智", use **WakeNet via AFE**: `CONFIG_USE_AFE_WAKE_WORD=y` plus a WakeNet
  model (`CONFIG_SR_WN_WN9_NIHAOXIAOZHI_TTS=y`, already in `sdkconfig.defaults.esp32s3`). AFE's
  threshold is compile-time in `afe_wake_word.cc` (LOW→0.70/MED→0.55/HIGH→0.45), baked into the APP
  binary — not the assets bundle.

**Flashing:** the wake threshold/model live in different images depending on the path — MultiNet
threshold in `generated_assets.bin` (@0xa10000); AFE/WakeNet threshold in the app binary
(@0x410000); the WakeNet model in the bundle's `srmodels.bin`. A change to any of these needs the
corresponding image reflashed. `srmodels.bin`@0x10000, app@0x410000, `generated_assets.bin`@0xa10000
are all above the WiFi/NVS region (0x9000), so flashing them individually preserves WiFi pairing;
the merged binary @0x0 wipes it.

## Build / CI
- No local ESP-IDF; builds run in GitHub Actions (`.github/workflows/build-cores3.yaml`,
  `espressif/idf` container). The workflow triggers on push to `main`/`codex-refactor`,
  `pull_request`, and `workflow_dispatch` — feature-branch pushes alone do not build.
- `build_default_assets.py` reads the **merged** generated `sdkconfig` (defaults +
  `sdkconfig.defaults.esp32s3`), so board-file selections (e.g. the WakeNet model) are visible to it.
