# ZoneID showcase

Free tools built by Otabek Ibragimov, a Python/FastAPI backend developer from Namangan, Uzbekistan. More details: https://zoneid.uz

## ZoneID Guard

<img src="https://github.com/user-attachments/assets/7f54a646-e23c-4ab3-9fb3-65f6077bc071" alt="ZoneID Guard poster: smart security system" width="700" />

A free Windows app that turns your PC and webcam into a smart security assistant for the owner's own computer. If someone enters your room while you are away, the app detects the person, saves a clear face snapshot, records a short video and sends you an alert in Telegram. Current client version: v3.8.1.

### Features

- Monitoring: photo, video (start/stop), 10 s audio and 15 s screen recording. A new person triggers an automatic video and a Telegram alert
- AI recognition of known and unknown faces, with a separate mode when the owner is away
- Live view: separate temporary (10-minute) real-time links for the camera and for the screen
- PC control (owner only): keyboard and mouse lock (unlocks itself after 60 minutes), webcam on/off, Windows lock, Windows shutdown
- USB security (v3.8.1): optional removable-drive block, plus control of unknown USB devices (flash drive, keyboard, mouse). New unknown devices are blocked automatically and you allow or reject them from the bot. Devices that are already connected are not touched
- Hardware monitoring: checks the motherboard, BIOS, CPU, disk, RAM and Wi-Fi/Bluetooth module every 6 hours and alerts you in Telegram if something is replaced or removed
- Communication (v3.8): text-to-speech through the PC speakers, voice message playback, and a full-screen large-text message (10/30/60 seconds or closed manually)
- Guard control: QR-code lock, auto-recording on/off, stopping surveillance without turning Windows off
- Multiple computers: connect several PCs to one account and choose the active one
- Two control channels: a Telegram bot with a button panel and a redesigned Mini App
- Signed auto-updates: updates are verified with an ECDSA signature, so a fake file is not installed
- Photos, video and audio are mostly stored locally on your own computer

Deliberately not included: fully disabling the keyboard and mouse, and blocking Task Manager. They would take away the PC owner's right to regain control of their own computer.

Intended for protecting your own computer.

Website: https://zoneid.uz  
Article: https://dev.to/o1bragimov/zoneid-guard-a-free-ai-security-system-for-your-pc-controlled-from-telegram-4nkb

### Screenshots

| Desktop app: live view, connection status and lock controls | Desktop app: About screen with the feature list |
| --- | --- |
| <img src="https://github.com/user-attachments/assets/29825734-7be3-44bd-b120-da9cb5978c56" alt="ZoneID Guard desktop app with live camera view" width="320" /> | <img src="https://github.com/user-attachments/assets/19024b60-0912-44a5-94d4-e5a834345403" alt="ZoneID Guard About screen with feature list" width="420" /> |

### Telegram bot and Mini App (v3.8.1)

| Telegram bot: control panel (media, live view, communication, PC and Guard control, settings, computers) | Mini App: protection status and quick actions (photo, video, audio, screen) |
| --- | --- |
| <img src="https://github.com/user-attachments/assets/c33f0d70-1bd9-4d5f-93fc-8f8f8b186650" alt="ZoneID Guard Telegram bot control panel" width="280" /> | <img src="https://github.com/user-attachments/assets/d0d7003a-01f1-410b-a6b1-db75d10313ad" alt="ZoneID Guard Mini App control screen with protection status" width="280" /> |

| Mini App: PC control (Windows lock, keyboard, mouse, webcam, USB drive block, unknown USB guard, shutdown) | Mini App: devices (computers, cameras, microphones) | Mini App: communication (text-to-speech, voice message, full-screen message) |
| --- | --- | --- |
| <img src="https://github.com/user-attachments/assets/617f4964-708e-4b7d-b4f7-e0b2f1e88ca7" alt="ZoneID Guard Mini App PC control with unknown USB guard" width="260" /> | <img src="https://github.com/user-attachments/assets/10156dc4-8935-4cc5-88c4-58f453bc1f15" alt="ZoneID Guard Mini App devices screen" width="260" /> | <img src="https://github.com/user-attachments/assets/7f481eb1-3d82-4c52-a80a-2f896ada4e14" alt="ZoneID Guard Mini App communication screen" width="260" /> |

## ZoneID Translit

A Telegram bot and web tool that converts Uzbek text and documents between Latin and Cyrillic.

- Latin to Cyrillic and Cyrillic to Latin
- Plain text, Word (.docx), Excel (.xlsx) and PowerPoint (.pptx)
- Keeps the existing document structure and formatting as much as possible

Web: https://translit.zoneid.uz  
Article: https://dev.to/o1bragimov/zoneid-translit-convert-uzbek-latin-and-cyrillic-in-text-word-excel-and-powerpoint-files-4ml4

## Contact

Telegram: https://t.me/o1bragimov  
GitHub: https://github.com/o1bragimov
