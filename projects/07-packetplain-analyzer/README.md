# 07. PacketPlain Analyzer (PacketPlain Analyzer)

> **Category:** Monitor · Running · **Languages:** `Python`, `JavaScript`, `HTML / CSS` · **Runtime:** Python http.server · SSE · tshark

## Overview
- **EN:** GóiTinRõ (PacketPlain) is a browser-based packet analyzer built with Python http.server, SSE, tshark, and a pure-Python PCAP parser to make network debugging accessible and visual.
- **VI:** PacketPlain Analyzer là công cụ phân tích gói tin mạng chạy trên trình duyệt bằng Python http.server + Server-Sent Events, tích hợp tshark và bộ parser Pure-Python PCAP để hỗ trợ chẩn đoán sự cố mạng nhanh chóng.

## Architecture & Execution Flow

```mermaid
flowchart LR
    A["Live NIC / .pcapng File"] -->|"Capture / Parse"| B["tshark & Pure-Python Reader"]
    B -->|"Stream Events (SSE)"| C["Python http.server"]
    C -->|"4-Layer Timeline"| D["Web UI (DNS / TCP / TLS / HTTP)"]
```

## Key Features & Modules
### English
- Live interface packet capture and .pcap / .pcapng file parsing via tshark & pure-Python reader.
- 4-layer protocol timeline (DNS, TCP, TLS, HTTP) streamed in real time over SSE.
- Plain-language diagnostic explanations highlighting DNS failures, resets, and TLS issues.

### Tiếng Việt
- Module bắt gói tin trực tiếp (live capture) và đọc file .pcap / .pcapng không cần cài đặt nặng.
- Trình phân tích 4 tầng (DNS, TCP Handshake, TLS, HTTP) hiển thị timeline trực quan qua SSE.
- Bộ diễn giải lỗi kết nối bằng tiếng Việt dễ hiểu cho quá trình troubleshoot mạng.

## Tech Stack
`Python SSE`, `tshark`, `PCAP`, `Web UI`

---
*Part of [Trương Quốc Phong's IT & Automation Portfolio](../../README.md).*
