# 11. Multi-Carrier Parcel Bot (Bot Tracking Vận Đơn)

> **Category:** Bot · Running · **Languages:** `Python`, `SQL` · **Runtime:** Docker · Python · SQLite

## Overview
- **EN:** Evolved across two iterations (Zalo bot Tracking 2 to lightweight edition): monitors shipments from 5 major Vietnamese couriers and pushes real-time status updates to Zalo.
- **VI:** Phát triển qua 2 phiên bản (Zalo bot Tracking 2 -> bot tracking bản nhẹ): theo dõi tự động trạng thái giao hàng của 5 đơn vị vận chuyển phổ biến tại Việt Nam và đẩy thông báo thay đổi hành trình về Zalo.

## Architecture & Execution Flow

```mermaid
flowchart LR
    A["Cron Scheduler (Docker)"] -->|"Read Waybills"| B["SQLite DB"]
    A -->|"TLS Impersonation (curl_cffi)"| C["SPX / GHN / J&T / BEST / VTP APIs"]
    C -->|"Status Changed"| D["Zalo Bot Alert"]
```

## Key Features & Modules
### English
- Multi-carrier tracker supporting SPX, GHN, J&T Express, BEST, and Viettel Post.
- Refactored from headless Chromium to curl_cffi TLS-impersonating APIs (~800MB RAM saved).
- SQLite state tracking with instant Zalo alerts on shipment status transitions.

### Tiếng Việt
- Tra cứu tự động 5 hãng vận chuyển: SPX, GHN, J&T Express, BEST và Viettel Post.
- Tối ưu kiến trúc từ Playwright/Chromium sang API giả lập TLS (curl_cffi), giảm ~800MB RAM.
- Lưu mã vận đơn trong SQLite và gửi thông báo Zalo ngay khi đơn đổi trạng thái.

## Tech Stack
`Python`, `curl_cffi`, `SQLite`, `Docker`

---
*Part of [Trương Quốc Phong's IT & Automation Portfolio](../../README.md).*
