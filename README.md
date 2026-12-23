# Bluetooth Headphones with Deneyap Kart

Turns a Deneyap Kart (ESP32-based) into a Bluetooth audio receiver. A phone pairs with the board as a speaker, the board receives the audio over Bluetooth A2DP and plays it through its built-in DAC to a pair of wired headphones.

A step-by-step build guide in Turkish is on my blog: [Bluetooth kulaklık yapımı](https://kgs.infinityfreeapp.com/blog_bluetooth_kulaklik_yapimi.html).

## How it works

- The [ESP32-A2DP](https://github.com/pschatzmann/ESP32-A2DP) library's `BluetoothA2DPSink` makes the board show up as a Bluetooth audio device named `KGS_BLE`.
- Audio is sent over I2S to the ESP32's built-in DAC at 48 kHz, so no external DAC is needed.
- Headphones connect to the DAC output pins. [TODO: name the Deneyap Kart pins used and whether you added a capacitor or amplifier]

## Requirements

- Deneyap Kart (or another ESP32 board with a built-in DAC)
- Wired headphones or a small speaker
- Arduino IDE with Deneyap Kart board support and the ESP32-A2DP library

## Usage

1. Install the ESP32-A2DP library in the Arduino IDE.
2. Open [`bluetooth_headspon_with_deneyapKart.ino`](bluetooth_headspon_with_deneyapKart.ino) and upload it to the board.
3. On your phone, pair with `KGS_BLE` and play audio.

If the sound is distorted, try a 44.1 kHz sample rate or 16 bits per sample, as noted in the code comments.

[TODO: add a photo of the build]
