# 08. LiveSub Studio PCCC (LiveSub Studio PCCC)

> **Category:** App · Running · **Languages:** `Python (PyQt5)` · **Runtime:** Windows Desktop (.exe · PyQt5)

## Overview
- **EN:** LiveSub Studio (DichPCCC) built with Python, PyQt5, and SoundDevice, combining Google Cloud Translation/STT, Gemini Live API, and a WebSocket Relay with an 80+ term trilingual Fire Safety glossary.
- **VI:** LiveSub Studio (DichPCCC) xây dựng bằng Python + PyQt5 + SoundDevice, kết hợp 3 engine AI (Google Cloud Translation + STT, Gemini Live API, WebSocket Relay) và bộ từ điển chuyên ngành PCCC 3 ngôn ngữ.

## Preview

![LiveSub Studio PCCC](../../assets/livesub-pccc.png)

## Architecture & Execution Flow

```mermaid
flowchart TD
    A["Microphone Audio"] -->|"SoundDevice Stream"| B["STT Engine (Google Cloud / Gemini Live)"]
    B -->|"Inject 91-Term PCCC Glossary"| C["Translation Engine (VI / EN / CN)"]
    C -->|"Render Live Subtitles"| D["PyQt5 Transparent Overlay (PowerPoint)"]
```

## Key Features & Modules
### English
- Always-on-top transparent subtitle overlay over PowerPoint with global hotkeys.
- 3 translation backends: Google Cloud STT + Translate, Gemini Live API, and WebSocket Relay.
- Custom 80+ term trilingual Fire Safety glossary (VI ↔ EN ↔ CN) with live editor dialog.

### Tiếng Việt
- Overlay phụ đề nổi trong suốt chạy đè lên PowerPoint / trình chiếu, điều khiển bằng phím tắt.
- 3 chế độ AI: Google Cloud Translation + STT, Gemini Live API giọng nói, và WebSocket Relay.
- Từ điển chuyên ngành PCCC 3 ngôn ngữ (VI ↔ EN ↔ CN) với 80+ thuật ngữ và trình chỉnh sửa riêng.

## Tech Stack
`Python PyQt5`, `Gemini Live`, `Cloud STT`, `WebSocket`

---
*Part of [Trương Quốc Phong's IT & Automation Portfolio](../../README.md).*
