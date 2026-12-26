<h1 align="center">Smart Blind Assistant Walking Stick</h1>

<p align="center">
  <b>A walking stick that beeps faster as an obstacle gets closer, and calls for help at the press of a button.</b><br />
  An ESP32 prototype that you can run in a browser simulator, with no hardware to buy.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/ESP32-DevKit_C_V4-E7352C?logo=espressif&logoColor=white" alt="ESP32 DevKit C V4" />
  <img src="https://img.shields.io/badge/Arduino-C++-00979D?logo=arduino&logoColor=white" alt="Arduino C++" />
  <img src="https://img.shields.io/badge/simulator-Wokwi-6C47FF" alt="Runs in the Wokwi simulator" />
  <img src="https://img.shields.io/badge/alerts-Telegram-26A5E4?logo=telegram&logoColor=white" alt="Telegram alerts" />
</p>

<p align="center">
  <a href="#what-it-does">What it does</a> ·
  <a href="#try-it">Try it</a> ·
  <a href="#parts-and-wiring">Wiring</a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="#known-limits">Known limits</a>
</p>

![The closer the obstacle, the faster the beeps: constant tone under 15 cm, fast from 15 to 30, medium from 30 to 50, slow from 50 to 100 cm](docs/alert-zones.svg)

## The problem

A normal white cane finds an obstacle by touching it. This project adds a sensor that warns the user
**before** contact, using sound, and a simple way to tell someone when help is needed.

## What it does

| Feature | How it behaves |
|---|---|
| **Obstacle warning** | An ultrasonic sensor measures the distance, and the buzzer gets faster and higher as it shrinks |
| **Adjustable range** | A dial sets how far ahead to warn, from 20 to 100 cm |
| **SOS button** | Sends a Telegram message with a map link, then flashes the light and sounds the alarm five times |
| **Light in the dark** | A light sensor turns the LED on in low light, so other people can see the stick |

## Try it

You need a free [Wokwi](https://wokwi.com) project. Nothing has to be installed.

1. Open a [new ESP32 project](https://wokwi.com/projects/new/esp32) on Wokwi.
2. Paste [`sketch.ino`](Smart-blind-assistant-walking-stick/sketch.ino) into its `sketch.ino` tab.
3. Paste [`Diagram.json`](Smart-blind-assistant-walking-stick/Diagram.json) into its `diagram.json` tab.
4. Press **Start**, click the ultrasonic sensor and drag its distance down. The beeps speed up.
5. Turn the dial to change the range, and click the light sensor to make it dark.

**To receive the SOS message on your own phone:**

1. In Telegram, create a bot with [@BotFather](https://t.me/BotFather).
2. Set `BOT_TOKEN` to your bot's token and `CHAT_ID` to your chat number, at the top of `sketch.ino`.
3. Change the name and the map location inside `sendTelegramSOS()`.

> [!WARNING]
> A bot token works like a password. Keep yours in your private copy and never commit it.

## Parts and wiring

| Part | ESP32 pin | Purpose |
|---|---|---|
| HC-SR04 ultrasonic sensor | `TRIG` 5, `ECHO` 18 | Measures the distance |
| Buzzer | 21 | Sound warning |
| LED with 220 Ω resistor | 25 | Low-light lamp and SOS flash |
| Light sensor (LDR module) | 34 | Detects darkness |
| Potentiometer | 35 | Range dial |
| Push button | 23 | SOS |

## How it works

```mermaid
flowchart LR
    U["Ultrasonic sensor"] --> E["ESP32"]
    P["Range dial"] --> E
    L["Light sensor"] --> E
    S["SOS button"] --> E
    E --> B["Buzzer<br/>warning beeps"]
    E --> D["LED"]
    E -- WiFi --> T["Telegram<br/>SOS message"]
```

The sensor sends a pulse of sound and times its echo. Sound travels about 0.034 cm per microsecond, so:

> distance = echo time × 0.034 ÷ 2

It is halved because the sound travels there and back. The board repeats this check continuously, compares
the distance with the dial, and picks the matching beep.

## Known limits

- **The SOS location is fixed in the code.** There is no GPS module yet.
- **The SOS message needs WiFi.** Without it, only the light and sound work.
- **One sensor looks in one direction**, so it can miss drops, steps and objects at head height.
- **This is a student prototype.** It has not been tested with visually impaired users and is not a
  replacement for a white cane.

## Next steps

- [ ] GPS module for a live location
- [ ] Vibration as well as sound, for noisy streets
- [ ] A second sensor for steps and head-height objects
- [ ] Battery and enclosure for a real stick

## Project structure

```text
Smart-blind-assistant-walking-stick/
├── sketch.ino              Code for the ESP32
└── Diagram.json            Wokwi circuit
docs/alert-zones.svg        Picture on this page
PROJECT_DOCUMENTATION.md    General background of the project
```

## Credits

Made as a group project (Group 4). Repository by **Rehan SV**, Computer Science and Engineering,
Amrita Vishwa Vidyapeetham: [GitHub](https://github.com/Rehan-sv) · [LinkedIn](https://www.linkedin.com/in/rehan-sv/)

Ideas from people who use a white cane are especially welcome:
[open an issue](https://github.com/Rehan-sv/Smart-blind-assistant-walking-stick/issues).
