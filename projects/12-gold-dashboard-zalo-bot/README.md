# 12. Gold Dashboard & Alert Bot (Web Giá Vàng & Bot Zalo)

> **Category:** Web & Bot · Running · **Languages:** `JavaScript (Node.js)`, `Python`, `HTML / CSS` · **Runtime:** Docker · Express · Python Bot

## Overview
- **EN:** Combines the gold-dashboard_3 web platform (Node.js, Express, Cheerio, node-cron) with a lightweight Python Zalo bot to track domestic and international gold prices.
- **VI:** Kết hợp dashboard web gold-dashboard_3 (Node.js, Express, Cheerio, node-cron) và bot cảnh báo Python chạy Docker để thu thập, chuẩn hóa và cảnh báo biến động giá vàng trong nước lẫn thế giới.

## Preview

![Gold Dashboard & Alert Bot](../../assets/gold-dashboard.png)

## Architecture & Execution Flow

```mermaid
flowchart LR
    A["SJC / PNJ / Mi Hong / DOJI / XAU"] -->|"Cheerio & API Cron"| B["Express Dashboard"]
    B -->|"24h-3M Charts & AI Forecast"| C["Web Browser"]
    B -->|"Price Thresholds"| D["Python Zalo Gold Bot"]
```

## Key Features & Modules
### English
- Live price board aggregating SJC, PNJ, Mi Hồng, DOJI, BTMC, and global XAU/USD.
- 24h–3M historical charts paired with an AI trend forecast & press sentiment panel.
- Companion Python Zalo bot sending scheduled digests and price threshold alerts.

### Tiếng Việt
- Dashboard realtime tổng hợp giá vàng SJC, PNJ, Mi Hồng, DOJI, BTMC và XAU/USD thế giới.
- Biểu đồ kỹ thuật 24h–3M kèm phân tích xu hướng RSI/MACD/SMA và tổng hợp tin tức.
- Bot Zalo đồng hành (zalo_gold_bot) gửi cảnh báo biến động giá theo lịch hoặc ngưỡng.

## Tech Stack
`Node.js`, `Cheerio`, `Python`, `Docker`

---
*Part of [Trương Quốc Phong's IT & Automation Portfolio](../../README.md).*
