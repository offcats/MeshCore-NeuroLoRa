# MeshCore-NeuroLoRa

Dual-mode fork of [MeshCore](https://github.com/meshcore-dev/MeshCore) integrating [**esp32-neurolora**](https://github.com/offcats/esp32-neurolora) — a **3.43 KB `int8` 1D-CNN neural FEC & blind multi-frame soft combiner** for stock ESP32-S3 + SX1262 hardware (no SDR, no hardware mods).

## How Dual-Mode Works

In `src/helpers/radiolib/RadioLibWrappers.cpp` (`ENABLE_NEUROLORA=1`):
- **Standard MeshCore packets (`CRC ON`):** decoded identically to upstream MeshCore — 100% compatible with existing MeshCore networks, repeaters, and companion apps.
- **NeuroLoRa packets (`38 bytes`, `CRC OFF` in Explicit Header):** automatically intercepted on the same SX1262 receiver and passed through `neurolora_combiner_push()` (Pass-1 Hard Viterbi → `3.43 KB int8` Micro-NN Soft-Viterbi → blind multi-frame Bayesian LLR stitching).

## Build & Flash (Heltec Wireless Stick Lite V3 / Heltec V3)

```bash
pio run -e Heltec_WSL3_neurolora_repeater -t upload --upload-port /dev/cu.usbserial-0001
```

Build footprint on ESP32-S3 (8 MB Flash, no PSRAM, 240 MHz):
- **RAM:** `19.6%` (`64,208` / `327,680` bytes)
- **Flash:** `36.0%` (`1,204,565` / `3,342,336` bytes)
- **On-chip decode latency:** `7.46 ms` (Pass-1 Hard Viterbi), `60.2 ms` (single-frame `3.43 KB int8` 1D-CNN Soft-Viterbi rescue).

## Added Live Serial CLI Commands (115200 baud, No Reboot Needed)

| Command | Description |
|---|---|
| `tune <freq>,<bw>,<sf>,<cr>` | Live-tune SX1262 without reboot (e.g. `tune 868.825,250,7,5`) |
| `syncword <hex>` | Switch SX1262 sync word live (`syncword 12` MeshCore, `syncword 2B` Meshtastic sniffer) |
| `nltx <text>` | Encode up to 16 bytes via `neurolora_encode()` and transmit a live 38-byte NeuroLoRa frame |
| `nlstats` | Print NeuroLoRa Hard / Single-NN / Multi-NN rescue counters |
| `nlreset` | Clear blind multi-frame combiner buffer and counters |

## Live Real-World City Interference Benchmark (`868.825 MHz`, `BW 250 kHz`, `SF7`, `R=2`)

Tested live on a flashed Heltec ESP32-S3 + SX1262 directly inside a real `+40 dB` urban ISM interferer (`868.650–868.750 MHz`, raising SX1262 noise floor on `868.825 MHz` by `+9 dB` to `-98 dBm`) — **zero synthetic noise, zero synthetic jammer**:

| USRP Clean TX Gain (Measured SNR) | Stock `CR 4/5` | Stock `CR 4/8` | **`MeshCore-NeuroLoRa`** | FP |
|---|---:|---:|---:|---:|
| `60 dB` (`-9.7 dB`) | 1/15 (7%) | 1/15 (7%) | **3/15 (20%)** (**3×**, live `int8` NN rescue!) | 0 |
| `64 dB` (`-7.8 dB`) | 3/15 (20%) | 8/15 (53%) | **6/15 (40%)** (**2× `CR 4/5`**, live `int8` NN rescue!) | 0 |
| `68 dB` (`-5.5 dB`) | 5/15 (33%) | 7/15 (47%) | **11/15 (73%)** (**2.2× `CR 4/5`**, `+26%` vs `CR 4/8`) | 0 |
