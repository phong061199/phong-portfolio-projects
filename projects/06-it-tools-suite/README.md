# 06. IT Tools Suite (IT Tools Suite)

> **Category:** Web · Running · **Languages:** `Python (Flask)`, `JavaScript`, `HTML / Tailwind` · **Runtime:** Python Flask · Web App

## Overview
- **EN:** Full-stack Flask + Tailwind CSS IT toolkit consolidating 12 daily engineering utilities, from live SSH MAC port tracing across multi-vendor switches to DNS/SSL diagnostics, subnet math, and PDF utilities.
- **VI:** Phát triển bộ 12 công cụ hỗ trợ vận hành mạng và hệ thống trên nền Flask + Tailwind CSS, phục vụ tác nghiệp nhanh cho kỹ sư IT từ dò port thiết bị trên Switch đến kiểm tra bản ghi DNS, chứng chỉ SSL và xử lý PDF.

## Preview

![IT Tools Suite](../../assets/it-tools.png)

## Architecture & Execution Flow

```mermaid
flowchart LR
    A["IT Engineer Browser"] <-->|"Web UI + SSE"| B["Flask Backend"]
    B -->|"ICMP + Paramiko SSH"| C["Network Switches (Cisco/H3C/Arista)"]
    B -->|"dnspython / OpenSSL"| D["DNS, MAC & SSL Checks"]
    B -->|"PyPDF"| E["PDF Compress & Encrypt"]
```

## Key Features & Modules
### English
- Live SSE MAC Port Tracer over SSH for Cisco IOS, H3C, NX-OS, Arista, and Juniper switches.
- Network utilities: Switch Config generator/translator, DNS Lookup, MAC Vendor, SSL/TLS, Subnet Calc.
- DevOps & PDF tools: RAID/Chmod/Cron helpers, Password/QR generator, and PDF encrypt/compress.

### Tiếng Việt
- Port Tracer thời gian thực (SSE + Paramiko SSH) dò MAC trên Cisco IOS, H3C, NX-OS, Arista, Juniper.
- Bộ công cụ mạng: Switch Config generator/translator, DNS Lookup, MAC Vendor, SSL Check, Subnet Calc.
- Tiện ích văn phòng & DevOps: RAID Calc, Chmod Calc, Cron Helper, Password/QR Gen & nén/khóa PDF.

## Tech Stack
`Python Flask`, `Paramiko SSH`, `SSE`, `Tailwind`

---
*Part of [Trương Quốc Phong's IT & Automation Portfolio](../../README.md).*
