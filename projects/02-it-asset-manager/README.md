# 02. IT Equipment Management (Quản lý thiết bị IT)

> **Category:** Web · Running · **Languages:** `JavaScript (React / Node.js)`, `HTML / CSS` · **Runtime:** Docker · Vite · Express

## Overview
- **EN:** Full-stack IT Asset & Repair Tracking portal (ASSET MANAGER) built with React 18, Vite, Tailwind CSS, and Node.js/Express. Seeded with 486+ school IT assets (laptops, iPads, APs, projectors, TVs) and 18+ repair records imported from Excel.
- **VI:** Cổng quản lý tài sản & lịch sử sửa chữa thiết bị IT (ASSET MANAGER) xây dựng bằng React 18, Vite, Tailwind CSS và Node.js/Express. Hệ thống chuẩn hóa và quản lý hơn 486 thiết bị (laptop, iPad, Wi-Fi AP, máy chiếu, TV) cùng hơn 18 hồ sơ bảo hành/sửa chữa nhập từ Excel.

## Preview

![IT Equipment Management](../../assets/it-equipment.png)

## Architecture & Execution Flow

```mermaid
flowchart LR
    A["12 Excel Sheets (~1,187 Assets)"] -->|"Import & Normalize"| B["Node.js / Express API"]
    B -->|"Store"| C["SQLite Database"]
    D["IT Helpdesk UI (React 18)"] <-->|"Search / CRUD / Repair Tickets"| B
    D -->|"Export"| E["Excel Reports"]
```

## Key Features & Modules
### English
- Inventory dashboard tracking 486+ IT assets (laptops, iPads, APs, projectors, TVs).
- Asset lifecycle assignment, serial search, and campus-level filtering.
- Repair & warranty ticketing module tracking vendor escalations.

### Tiếng Việt
- Dashboard thống kê 486+ thiết bị IT (Laptop, iPad, Wi-Fi AP, Máy chiếu, TV) theo cơ sở.
- Quản lý vòng đời thiết bị, gán người dùng và tra cứu nhanh theo serial/tên máy.
- Module theo dõi 18+ phiếu sửa chữa, bảo hành và làm việc với nhà cung cấp.

## Tech Stack
`React 18`, `Node.js`, `Playwright`, `Docker`

---
*Part of [Trương Quốc Phong's IT & Automation Portfolio](../../README.md).*
