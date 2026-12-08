# 14. GCSE Engineering CMS (GCSE Engineering CMS)

> **Category:** Web · Running · **Languages:** `PHP`, `SQL (MySQL)`, `JavaScript`, `HTML / CSS` · **Runtime:** Docker · Apache / PHP · MySQL

## Overview
- **EN:** Built and deployed the GCSE Engineering corporate website and Admin CMS (firstgreen / PHP-MH) with PHP & MySQL, supporting Vietnamese, English, and Chinese content management.
- **VI:** Xây dựng và hoàn thiện hệ thống Website & GCSE Admin CMS (firstgreen / PHP-MH) gồm 104+ trang tĩnh/động đồng bộ cơ sở dữ liệu MySQL, phục vụ doanh nghiệp kỹ thuật với 3 ngôn ngữ Việt - Anh - Trung.

## Preview

![GCSE Engineering CMS](../../assets/gcse-firstgreen.png)

## Architecture & Execution Flow

```mermaid
flowchart LR
    A["Public Visitors (VI / EN / CN)"] <-->|"Multilingual Pages & SEO"| B["PHP Backend"]
    C["Admin / Editor (RBAC)"] <-->|"CMS Dashboard"| B
    B <-->|"CRUD Data"| D["MySQL Database"]
    B -->|"Contact & Career Leads"| E["SMTP Mailer"]
```

## Key Features & Modules
### English
- Trilingual corporate site (VI / EN / CN) backed by a MySQL database.
- Full Admin CMS with RBAC permissions, news/projects/careers CRUD, and maintenance toggle.
- Built-in per-language SEO fields, media uploader, and SMTP mail integration.

### Tiếng Việt
- Website doanh nghiệp đa ngôn ngữ (Việt / Anh / Trung) với 104+ trang dữ liệu đồng bộ MySQL.
- Hệ quản trị Admin CMS: phân quyền RBAC, quản lý tin tức/dự án/tuyển dụng, chế độ bảo trì.
- Tích hợp trình cấu hình SEO (Title/Description/Keywords), upload ảnh và gửi mail SMTP.

## Tech Stack
`PHP`, `MySQL`, `HTML/CSS/JS`, `SMTP`

---
*Part of [Trương Quốc Phong's IT & Automation Portfolio](../../README.md).*
