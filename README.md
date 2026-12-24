# Medi-Reminder

A smart pill dispenser with two tubes, and a website to control it from anywhere. The device reminds you when a dose is due, drops the pills, counts them, and keeps the website up to date.

**Website:** https://YOUR-USERNAME.github.io/medi-reminder/

> **Prototype only.** This is a student project, not a medical device. Test it with sweets or empty capsules, not real medicine.

## Features

- **Two tubes, two pill sizes.** Each tube has its own disc, made for one pill size.
- **Live status.** See the time until the next dose, the pills left, and whether the device is online.
- **AI assistant.** Type, speak, or attach a photo or document to fill in a tube. You check every change before it is saved.
- **Telegram messages** when a dose is due or not recorded, when pills run low, or when a tube has a problem.
- **Pill counting** with an infrared sensor in each tube.
- **WiFi setup from a phone.** No WiFi password in the code.
- **Works without internet.** The schedule is saved on the device, so its alarm still sounds.

## How it works

```mermaid
flowchart LR
    W[Website<br>GitHub Pages] <--> S[Server<br>Google Apps Script]
    D[Dispenser<br>ESP32] <--> S
    S <--> G[(Google Sheet)]
    S --> T[Telegram]
    S <--> A[Groq AI]
```

1. At the set time, the buzzer sounds, the light flashes and Telegram sends a reminder.
2. Someone presses the button on the device, or **Dispense** on the website.
3. A stepper motor turns the disc, which carries one pill at a time to the chute.
4. The infrared sensor counts each pill as it falls.
5. If the count is right, a servo opens the gate and the pills drop into the cup. If not, the gate stays closed and the website shows a warning.

The website and device sync about every 10 seconds.

## Files

| File | What it is |
|---|---|
| `index.html` | The website |
| `Code.gs` | The server, which runs in Google Apps Script |
| `medi_reminder.ino` | The ESP32 code |
| `SETUP.md` | Full setup and wiring guide |

## Hardware

| Qty | Part |
|---|---|
| 1 | ESP32 DevKit V1 (WROOM-32) |
| 2 | 28BYJ-48 stepper motor with ULN2003 driver |
| 2 | MG90S or SG90 servo |
| 2 | Infrared LED and phototransistor pair |
| 1 | DS3231 clock module |
| 1 | 0.96" OLED screen (SSD1306, I2C) |
| 1 each | Push button, active buzzer, LED |
| 1 | 5 V 2 A adapter and 470 µF capacitor |

The case clicks together. It is 3D printed (FDM) in PETG and uses about 395 g of filament.

## Setup

`SETUP.md` has every step. In short:

1. Create a Google Sheet, paste `Code.gs` into **Extensions > Apps Script**, run `setup`, and deploy it as a web app.
2. Add `GROQ_API_KEY` and `TELEGRAM_BOT_TOKEN` in **Project Settings > Script Properties**.
3. Put the web app address in `API_URL` in `index.html`, then host the file on GitHub Pages.
4. Wire the parts, fill in the top of `medi_reminder.ino`, and upload it with Arduino IDE.
5. Join the device's hotspot with a phone to connect it to WiFi.
6. Sign up on the website and connect the device with its ID and key.

**Never commit API keys, the Telegram token or the device key to this repository.**

## Known limits

- After a jam, pills left in the chute can fall with the next dose. Empty the chute and cup by hand after every warning.
- The chute holds only about three large pills. Keep each dose to 2 pills or fewer.
- After a warning, later alarms for that tube stay silent until it is cleared on the website.
- Pills much smaller or thinner than the disc is made for can drop two at a time.
- The tubes are not airtight, and the lids are not certified child-resistant.

## Built with

HTML, CSS and JavaScript · Google Apps Script and Google Sheets · Arduino (C++) · Groq API · Telegram Bot API

## Team

- YOUR NAME
- YOUR SCHOOL OR UNIVERSITY
