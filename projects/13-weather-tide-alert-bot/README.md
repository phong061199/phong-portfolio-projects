# 13. Weather & Tide Alert Bot (Bot Thời Tiết & Triều Cường)

> **Category:** Monitor · Running · **Languages:** `Python` · **Runtime:** Docker · Python Cron Bot

## Overview
- **EN:** Dubaothoitiet is a localized monitoring bot for District 7 (Ho Chi Minh City) aggregating weather forecasts, tidal curves, and upstream reservoir release feeds into Zalo alerts.
- **VI:** Dubaothoitiet là bot giám sát môi trường cá nhân hóa cho khu vực Quận 7 (TP.HCM), tổng hợp dữ liệu thời tiết, thủy triều và cảnh báo xả lũ thượng nguồn để gửi thông báo kịp thời qua Zalo.

## Architecture & Execution Flow

```mermaid
flowchart LR
    A["Hourly Scheduler (Docker)"] -->|"Fetch Weather & Tide"| B["District 7 & Saigon River Feeds"]
    A -->|"Parse Google News RSS"| C["Tri An / Dau Tieng Dam Releases"]
    B --> D["Python Aggregator"]
    C --> D
    D -->|"Send Alert"| E["Zalo Bot"]
```

## Key Features & Modules
### English
- Hourly rainfall monitoring localized for District 7, Ho Chi Minh City.
- Saigon River tidal level tracking combined with Trị An / Dầu Tiếng dam-release RSS feeds.
- Automated hourly notifications dispatched to Zalo.

### Tiếng Việt
- Bot giám sát thời tiết và dự báo mưa theo giờ cho khu vực Quận 7 (TP.HCM).
- Theo dõi mực nước đỉnh triều sông Sài Gòn và nguồn tin Google News RSS xả lũ Trị An / Dầu Tiếng.
- Tự động tổng hợp và gửi cảnh báo qua Zalo Bot.

## Tech Stack
`Python`, `Google News RSS`, `Zalo Bot`, `Docker`

---
*Part of [Trương Quốc Phong's IT & Automation Portfolio](../../README.md).*
