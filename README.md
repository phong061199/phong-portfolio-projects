# Trương Quốc Phong — IT System, Automation & Web Portfolio Showcase

Tổng hợp sơ đồ kiến trúc, luồng hoạt động và mô tả kỹ thuật của **20 dự án** thực tế thuộc các mảng **Vận hành IT (IT Operations)**, **Giám sát hạ tầng**, **AI & Bot tự động hóa**, và **Web/App Full-stack**.

> Repository này lưu trữ tài liệu kỹ thuật (`README.md`), sơ đồ luồng chạy (`Mermaid`) và ảnh giao diện minh họa — không chứa mã nguồn nội bộ hay thông tin cấu hình nhạy cảm.

## Tổng quan hệ sinh thái dự án

```mermaid
flowchart LR
    A["IT Operations & Infra"] --> B["EduSchedule, Asset Manager, Handover, Zabbix, IT Tools, PacketPlain"]
    C["Desktop & Automation"] --> D["FaceCrop 3x4, AutoMail Outlook, LiveSub PCCC"]
    E["AI & Zalo Bots"] --> F["Zalo Agent Bridge, NLP Chatbot, Parcel Bot, Gold & Weather Bots"]
    G["Web & Full-stack"] --> H["GCSE CMS, 1Tech Workplace, Simple Chat, WeddingPlan, Tattoo, 3D Portfolio"]
```

## Danh sách 20 dự án

| # | Dự án | Ngôn ngữ | Môi trường |
|---|---|---|---|
| 01 | [Biên bản bàn giao](projects/01-handover-portal/README.md) | JavaScript (Node.js), HTML / CSS | Docker · Express · Cloudflare Tunnel |
| 02 | [Quản lý thiết bị IT](projects/02-it-asset-manager/README.md) | JavaScript (React / Node.js), HTML / CSS | Docker · Vite · Express |
| 03 | [Cắt ảnh thẻ 3x4](projects/03-facecrop-3x4/README.md) | C# (.NET 8) | Windows Desktop (.NET WinForms) |
| 04 | [Giám sát hạ tầng](projects/04-zabbix-zalo-monitoring/README.md) | SQL, Bash / Python, YAML | Docker Compose · Zabbix Server · MySQL 8.0 |
| 05 | [Gửi mail hàng loạt](projects/05-automail-outlook/README.md) | Python, HTML / CSS | Windows Desktop (.exe · PyInstaller) |
| 06 | [IT Tools Suite](projects/06-it-tools-suite/README.md) | Python (Flask), JavaScript, HTML / Tailwind | Python Flask · Web App |
| 07 | [PacketPlain Analyzer](projects/07-packetplain-analyzer/README.md) | Python, JavaScript, HTML / CSS | Python http.server · SSE · tshark |
| 08 | [LiveSub Studio PCCC](projects/08-livesub-studio-pccc/README.md) | Python (PyQt5) | Windows Desktop (.exe · PyQt5) |
| 09 | [Zalo Agent Bridge](projects/09-zalo-agent-bridge/README.md) | JavaScript (Node.js) | Node.js CLI · zca-js · Gemini API |
| 10 | [Chatbot AI Đoàn Hội](projects/10-student-union-nlp-chatbot/README.md) | Python (FastAPI) | FastAPI · Uvicorn · ML Pipeline |
| 11 | [Bot Tracking Vận Đơn](projects/11-multi-carrier-parcel-bot/README.md) | Python, SQL | Docker · Python · SQLite |
| 12 | [Web Giá Vàng & Bot Zalo](projects/12-gold-dashboard-zalo-bot/README.md) | JavaScript (Node.js), Python, HTML / CSS | Docker · Express · Python Bot |
| 13 | [Bot Thời Tiết & Triều Cường](projects/13-weather-tide-alert-bot/README.md) | Python | Docker · Python Cron Bot |
| 14 | [GCSE Engineering CMS](projects/14-gcse-engineering-cms/README.md) | PHP, SQL (MySQL), JavaScript, HTML / CSS | Docker · Apache / PHP · MySQL |
| 15 | [1Tech Workplace & Store](projects/15-1tech-workplace-store/README.md) | TypeScript, JavaScript (Node.js), HTML / Tailwind | Web · Android APK · iOS (Capacitor 8) · Docker |
| 16 | [Simple Chat & Video Call](projects/16-simple-chat-webrtc/README.md) | TypeScript, JavaScript (Node.js), SQL (SQLite) | Node.js · WebRTC · WebSocket |
| 17 | [WeddingPlan — Thiệp Cưới Online](projects/17-weddingplan-cms/README.md) | TypeScript (Next.js 15), HTML / Tailwind | Docker · Next.js · Cloudflare Tunnel |
| 18 | [Tattoo Studio & CMS](projects/18-tattoo-studio-cms/README.md) | JavaScript (Node.js), HTML / CSS | Node.js · Express 5 · Multer |
| 19 | [Portfolio 3D & Avatar GLB](projects/19-3d-portfolio-glb/README.md) | JavaScript (Three.js / GLSL), HTML / CSS | Docker · Nginx · Cloudflare Tunnel |
| 20 | [EduSchedule — Đặt Phòng & Thiết Bị](projects/20-eduschedule-booking/README.md) | PHP, SQL (MySQL), HTML / CSS | Apache / PHP · MySQL |
