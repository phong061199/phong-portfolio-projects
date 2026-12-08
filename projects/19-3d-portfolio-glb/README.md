# 19. 3D Portfolio & GLB Avatar (Portfolio 3D & Avatar GLB)

> **Category:** Web · Running · **Languages:** `JavaScript (Three.js / GLSL)`, `HTML / CSS` · **Runtime:** Docker · Nginx · Cloudflare Tunnel

## Overview
- **EN:** This very portfolio site (phong-portfolio & File GLB): features custom decimated .glb 3D avatars animated directly in GLSL vertex shaders (typing, breathing, pointer-tracking gaze) with VI/EN localization and Dark/Light themes.
- **VI:** Chính website bạn đang xem (phong-portfolio & File GLB): kết hợp nhân vật 3D tạo từ file .glb được decimate và điều khiển trực tiếp trong vertex shader (gõ phím, thở, nhìn theo con trỏ chuột) cùng hệ thống song ngữ VI/EN và Dark/Light mode.

## Preview

![3D Portfolio & GLB Avatar](../../assets/phong-portfolio-3d.png)

## Architecture & Execution Flow

```mermaid
flowchart LR
    A["Visitor Browser"] -->|"HTTPS"| B["Cloudflare Tunnel"]
    B -->|"Proxy"| C["Nginx (Docker)"]
    C -->|"Serve Static + GLB/Shaders"| A
```

## Key Features & Modules
### English
- Custom .glb 3D avatars animated via GLSL vertex shaders (typing, breathing, gaze tracking).
- Scroll-linked 3D camera choreography across portfolio sections.
- Full VI/EN localization, Dark/Light themes, interactive grid, and dedicated /mywork detail view.

### Tiếng Việt
- Nhân vật 3D tạo từ file .glb tùy biến, chuyển động gõ phím/thở/quay đầu trực tiếp trong GLSL shader.
- Camera 3D tự động chuyển góc quay theo từng phần nội dung khi người dùng cuộn trang.
- Hỗ trợ song ngữ VI/EN, Dark/Light mode, danh sách 24 dự án và trang chi tiết riêng (/mywork).

## Tech Stack
`Three.js`, `GLB`, `Nginx`, `Cloudflare Tunnel`

---
*Part of [Trương Quốc Phong's IT & Automation Portfolio](../../README.md).*
