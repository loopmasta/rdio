# rdio

**rdio** turns your iPhone into a VHF/UHF radio. It connects to one or more ESP32-powered devices equipped with radio modules over Wi-Fi. Listen to transmissions, talk with push-to-talk, save your favourite channels and repeaters, and exchange APRS messages in a familiar chat-style interface.

**[Get the app on the App Store](https://apps.apple.com/de/app/rdio/id6831735571?l=en-GB)**

<table>
  <tr>
    <td align="center"><img src="docs/screenshots/1-main.png" width="150" alt="Main screen: receiving, frequency, audio level, channel list"></td>
    <td align="center"><img src="docs/screenshots/2-transmit.png" width="150" alt="Transmitting: on air with the transmit timer, push-to-talk"></td>
    <td align="center"><img src="docs/screenshots/3-aprs.png" width="150" alt="APRS chat with heard stations"></td>
    <td align="center"><img src="docs/screenshots/4-editor.png" width="150" alt="Channel editor: frequency, simplex, duplex or scan, tones, tone burst"></td>
    <td align="center"><img src="docs/screenshots/5-settings.png" width="150" alt="Settings sheet: squelch, transmit sound, APRS beacon"></td>
  </tr>
  <tr>
    <td align="center">Main screen</td>
    <td align="center">Transmit</td>
    <td align="center">APRS chat</td>
    <td align="center">Channel editor</td>
    <td align="center">Settings</td>
  </tr>
</table>

## How it works

- The ESP32 opens its own Wi-Fi network (or joins one you configure). The phone connects to it and talks to the radio over a WebSocket. Radios on a shared network are found automatically (Bonjour), so one app can control several of them.
- Receive audio goes from the radio to the phone as 8 kHz mono G.711 A-law, in 20 ms frames. Transmit audio goes the other way in the same format while you hold the push-to-talk button.
- The module is tuned, squelched and keyed by the ESP32 through its UART and PTT lines, and a further line sets its transmit power.
- Bluetooth is not used.

## Features

- **Receive and transmit** in the selected band (VHF 134–174 MHz or UHF 400–480 MHz).
- **Channel list** with simplex and duplex (repeater) entries, shift direction and offset, CTCSS transmit and receive tones, and a 1750 Hz tone burst. Reorder by dragging, swipe to edit or delete.
- **APRS** on 1200 baud AFSK: the app decodes received packets (positions, Mic-E, messages, status) on APRS channels, shows them as a chat with distance and a link to Maps, links call signs to QRZ.com. You can also send: type a message in the chat to a call sign or to CQ. Messages to a station are repeated until it acknowledges them, the app acknowledges messages addressed to you, and everything is sent only while the channel is clear. A periodic position beacon is available too.
- **Several radios:** each radio announces itself on the network as a Bonjour service (`_rdio._tcp`, with its name, module type and firmware version). The app lists the radios it finds in Settings → Radio and switches between them with one tap. Give every radio its own name (Settings → Radio Name), because the name is also its Wi-Fi and host name.
- **Phone microphone chain** with a compressor and a mic level setting, the radio limits the transmit level so the deviation cannot be exceeded.
- **Native iOS design**: system controls, Light and Dark Mode, Dynamic Type, VoiceOver, haptics, no navigation bar.
- **Transmit safety**: the app only transmits inside the selected band, and the firmware releases the push-to-talk line when the connection drops, when no audio arrives, and at the time limit (5 minutes by default; a received signal that lasts longer is muted). Only one client can transmit.
- **Transmit power:** high (1 W) or low (0.5 W) with a switch in Settings → Radio. The radio remembers the choice; low power draws about half as much from the battery while transmitting.
- Firmware updates over Wi-Fi.

## Status

Working on a real radio: receive, transmit, channel handling, tones, tone burst, scan, APRS decoding, and the APRS position beacon (tested over the air).

The carrier board below is designed and routed; its [README](hardware/radio/README.md) lists the checks it passes and what is still to be verified at the bench. The harmonic filters below are **designed but not built or measured yet**. They are simulated only; check them with a NanoVNA before relying on them.

## Firmware

Install the rdio firmware on the carrier board from the browser, over USB: **[loopmasta.github.io/rdio/flash](https://loopmasta.github.io/rdio/flash/)** (Chrome or Edge on a computer). After the install the radio opens its own Wi-Fi network `rdio` (password `12345678`); join it with the phone and set the radio up in the app (band, Wi-Fi network, password).

## rdiospot: the board as a hotspot

**[rdiospot](https://github.com/loopmasta/rdiospot)** is a second firmware for the carrier board below: a simplex SvxLink hotspot. Your handheld talks on one fixed 2 m or 70 cm frequency to the board, and the board carries the audio over Wi-Fi to the FM-Funknetz talk groups. It is set up and run from a web page on the board itself, no app needed. Install it from the browser: [loopmasta.github.io/rdiospot](https://loopmasta.github.io/rdiospot/).

## Hardware

Everything is KiCad 10 and is generated by scripts, so the boards can be rebuilt and changed in code.

### Carrier board

A 57.4 × 26.0 mm two-layer board for an ESP32 38-pin DevKit (NodeMCU-32S style) and an SA818S / DRA818 module. The DevKit sits on top of the board plugged onto two 19-pin headers soldered into it from the bottom, the radio module sits on the bottom side, and an SMA jack on the end opposite the DevKit's USB port carries the antenna signal on a short track. There are two footprints for the jack, an edge-mount one and a right-angle one on top of the board; you fit one of them. Design files, parts and notes: [hardware/radio/README.md](hardware/radio/README.md).

<table>
  <tr>
    <td align="center">Top: DevKit (the audio and supply parts are under it), SMA jack</td>
    <td align="center">Bottom: radio module, SMA jack, DevKit pin rows</td>
  </tr>
  <tr>
    <td align="center"><img src="hardware/radio/rdio-pcb-3d.png" width="420" alt="Top side of the carrier board with the DevKit on top and the SMA jack"></td>
    <td align="center"><img src="hardware/radio/rdio-pcb-bottom.png" width="420" alt="Bottom side of the carrier board with the radio module, the SMA jack and the DevKit below"></td>
  </tr>
  <tr>
    <td align="center">Photo of the assembled board, top</td>
    <td align="center">Photo of the assembled board, bottom</td>
  </tr>
  <tr>
    <td align="center"><img src="hardware/radio/rdio-live-top.png" width="420" alt="Photo of the assembled carrier board from the top: DevKit plugged on, right-angle SMA jack"></td>
    <td align="center"><img src="hardware/radio/rdio-live-bottom.png" width="420" alt="Photo of the assembled carrier board from the bottom: radio module and SMA jack"></td>
  </tr>
</table>

| Function | ESP32 pin |
|---|---|
| Module UART (RX / TX) | GPIO16 / GPIO17 |
| PTT (low = transmit) | GPIO21, with a 10 k pull-up to 3.3 V |
| Squelch in | GPIO22 |
| High / low power | GPIO19 (open drain: the firmware pulls it low for 0.5 W and releases it for 1 W; it never drives it high) |
| RX audio in (ADC) | GPIO34, through a coupling capacitor and a 1.65 V bias divider |
| TX audio out | GPIO25, through an attenuator of about 1/100 |
| Power down | none: the module's power-down pin is tied to 3.3 V |

- The module's supply pin is fed from the DevKit's VIN pin (5 V from its USB-C) through a 0 Ω link, with a 220 µF and a 100 nF capacitor next to the module. The module draws up to 0.75 A while transmitting at high power, so use a 5 V source that can deliver at least 1 A (2 A is better) and check the voltage on the DevKit's VIN pin before the first power-up.
- Pin numbers and the antenna end are printed on the bottom silkscreen inside the module outline, to help with placing it.
- Connect an antenna or a dummy load before the first transmission and start the bench tests at low power. Details and the open points: [hardware/radio/README.md](hardware/radio/README.md).

### Harmonic filters (2 m and 70 cm)

Two small all-SMD low-pass filters (7th-order Chebyshev, 0.1 dB ripple, 50 Ω) that go between the board's SMA jack and the antenna and cut the radio module's harmonics. Details, simulation and parts notes: [hardware/filter/README.md](hardware/filter/README.md).

<table>
  <tr>
    <td align="center"><img src="hardware/filter/vhf/rdio-filter-vhf-3d.png" width="420" alt="2 m low-pass filter board"></td>
    <td align="center"><img src="hardware/filter/uhf/rdio-filter-uhf-3d.png" width="420" alt="70 cm low-pass filter board"></td>
  </tr>
  <tr>
    <td align="center">2 m, 144–146 MHz</td>
    <td align="center">70 cm, 430–440 MHz</td>
  </tr>
</table>

| | 2 m | 70 cm |
|---|---|---|
| Passband | 144–146 MHz | 430–440 MHz |
| Insertion loss (simulated) | 0.56 dB | 0.50 dB |
| 2nd harmonic (simulated) | 52 dB down | 63 dB down |
| Board size | 38.6 × 12.4 mm | 35.0 × 12.4 mm |

### Ordering the boards

Gerber, drill, bill of materials and placement files for JLCPCB are in [hardware/jlcpcb/](hardware/jlcpcb/README.md): `radio/` for the carrier board and `filters/vhf`, `filters/uhf` for the filters. Check the LCSC part numbers in the bills of materials against JLCPCB's parts library before you order; the filter boards have none yet, because their inductors are still to be chosen. The electrolytic capacitors, the SMA connectors, the DevKit headers and the radio module are soldered by hand.

## Legal

Transmitting needs an amateur radio licence and must follow the rules that apply to you. The app limits the transmit frequency to the selected band, but you are responsible for staying within your licence and the local regulations.

**Privacy:** the app has no accounts, analytics or tracking. See the [privacy policy](https://loopmasta.github.io/rdio/privacy/).

## Repository contents

This repository lets a small group of testers order the hardware, build it and install the app, with no software knowledge or development tools. It holds the hardware design (`hardware/`), the screenshots and the firmware installer (`docs/`) and this description.

The software is not included and does not need to be built:

- **iOS app:** [download rdio from the App Store](https://apps.apple.com/de/app/rdio/id6831735571?l=en-GB) (version 2.0 or later; it needs the firmware below).
- **Firmware:** the built firmware is installed from the browser ([loopmasta.github.io/rdio/flash](https://loopmasta.github.io/rdio/flash/), images and notices in `docs/flash/`).
- **rdiospot (hotspot firmware):** in its own repository, [loopmasta/rdiospot](https://github.com/loopmasta/rdiospot), with a browser installer.
