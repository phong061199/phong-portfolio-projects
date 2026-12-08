# 01. Handover form (Biên bản bàn giao)

> **Category:** Web · Running · **Languages:** `JavaScript (Node.js)`, `HTML / CSS` · **Runtime:** Docker · Express · Cloudflare Tunnel

## Overview
- **EN:** Internal web platform (Bienbanbangiao) replacing manual Word/paper IT equipment handover and return forms. Supports direct browser signatures, standardized PDF export, SharePoint sync via Power Automate, and containerized hosting via Docker + Cloudflare Tunnel.
- **VI:** Nền tảng web nội bộ (Bienbanbangiao) thay thế hoàn toàn quy trình lập biên bản bàn giao và thu hồi thiết bị IT bằng Word/giấy truyền thống. Tích hợp ký số trực tiếp trên trình duyệt, xuất bản PDF chuẩn hóa, đồng bộ dữ liệu sang SharePoint qua Power Automate và đóng gói chạy trên Docker + Cloudflare Tunnel.

## Preview

![Handover form](../../assets/bangiao.png)

## Architecture & Execution Flow

```mermaid
flowchart LR
    A["IT Staff / Recipient"] -->|"Fill Form & Sign"| B["Web Portal (Express + Canvas)"]
    B -->|"Generate PDF"| C["Standardized PDF"]
    B -->|"Webhook / Sync"| D["Power Automate"]
    D -->|"Archive"| E["SharePoint / OneDrive"]
    B -->|"Persist Records"| F["Admin Console & Backup"]
```

## Key Features & Modules
### English
- Online asset handover/return form with interactive HTML5 Canvas e-signature.
- Admin dashboard for searching handover records, tracking staff assets, and backups.
- Standardized PDF generator paired with Power Automate hooks to SharePoint/OneDrive.

### Tiếng Việt
- Form lập biên bản bàn giao / thu hồi thiết bị trực tuyến có chữ ký điện tử Canvas.
- Trang Admin quản lý biên bản, tìm kiếm theo nhân sự/thiết bị và sao lưu dữ liệu.
- Trình xuất PDF chuẩn mẫu EMASI + luồng Power Automate lưu tự động lên SharePoint/OneDrive.

## Tech Stack
`Web form`, `Power Automate`, `SharePoint`, `Docker`

---
*Part of [Trương Quốc Phong's IT & Automation Portfolio](../../README.md).*
