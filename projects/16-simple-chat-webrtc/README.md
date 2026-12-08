# 16. Simple Chat & Video Call (Simple Chat & Video Call)

> **Category:** Web App · Running · **Languages:** `TypeScript`, `JavaScript (Node.js)`, `SQL (SQLite)` · **Runtime:** Node.js · WebRTC · WebSocket

## Overview
- **EN:** Simple Chat (Call) is a dedicated messaging and HD voice/video app using WebRTC P2P (Google/Cloudflare STUN) with automatic WebSocket Media Relay fallback behind strict NATs.
- **VI:** Simple Chat (Call) là ứng dụng chuyên biệt cho nhắn tin nội bộ và gọi điện thoại/video HD, sử dụng WebRTC P2P kết hợp STUN của Google/Cloudflare và cơ chế chuyển tiếp WebSocket khi mạng chặn UDP.

## Preview

![Simple Chat & Video Call](../../assets/simple-chat.png)

## Architecture & Execution Flow

```mermaid
flowchart LR
    A["Client A"] <-->|"WebRTC P2P (<60ms)"| B["Client B"]
    A -.->|"NAT / 4G Fallback (PCM + Video)"| C["WebSocket Media Relay"]
    C -.-> B
    A <-->|"Messages & Files"| D["Node.js + SQLite WAL"]
```

## Key Features & Modules
### English
- Real-time 1-on-1 & group messaging with file attachments backed by SQLite WAL.
- Sub-60ms HD Voice & Video calls over WebRTC P2P with Google/Cloudflare STUN.
- Automatic WebSocket Media Relay fallback (PCM 16kHz + video) behind restrictive NATs.

### Tiếng Việt
- Nhắn tin 1-1 và nhóm chat theo thời gian thực, hỗ trợ đính kèm tệp và lưu SQLite WAL.
- Gọi thoại & Video HD qua WebRTC Peer-to-Peer (<60ms) với Google/Cloudflare STUN.
- Cơ chế WebSocket Media Relay (canvas video + PCM 16kHz) tự động dự phòng khi mạng 4G/NAT chặn UDP.

## Tech Stack
`Node.js`, `WebRTC`, `WebSocket`, `SQLite`

---
*Part of [Trương Quốc Phong's IT & Automation Portfolio](../../README.md).*
