# 20. EduSchedule — Room & Resource Booking (EduSchedule — Đặt Phòng & Thiết Bị)

> **Category:** Web · Running · **Languages:** `PHP`, `SQL (MySQL)`, `HTML / CSS` · **Runtime:** Apache / PHP · MySQL

## Overview
- **EN:** Web-based EduSchedule enabling teachers and staff to reserve rooms and shared facilities by time slot with automated conflict checking and role-based administration.
- **VI:** Hệ thống web đặt phòng họp & phòng chức năng (EduSchedule) phục vụ giáo viên và nhân sự đặt lịch sử dụng phòng theo khung giờ, tự động kiểm tra trùng lịch và phân quyền quản trị.

## Preview

![EduSchedule — Room & Resource Booking](../../assets/eduschedule.png)

## Architecture & Execution Flow

```mermaid
flowchart LR
    A["Teachers & Staff"] <-->|"Select Room / Equipment & Slot"| B["EduSchedule Web UI"]
    B -->|"Conflict Check & RBAC"| C["PHP Backend"]
    C <-->|"Bookings & Inventory"| D["MySQL Database"]
```

## Key Features & Modules
### English
- Visual day/week/month room availability calendar organized by area and campus.
- Quick time-slot reservations with recurring bookings and automatic conflict prevention.
- Role-based user access control and room/resource inventory management.

### Tiếng Việt
- Xem lịch đặt phòng trực quan theo ngày, tuần, tháng và từng khu vực/cơ sở.
- Đặt lịch nhanh theo khung giờ, hỗ trợ đặt lặp lại và tự động chặn trùng lịch.
- Phân quyền người dùng, quản lý danh sách phòng và thiết bị đi kèm.

## Tech Stack
`MRBS`, `PHP`, `MySQL`, `Web UI`

---
*Part of [Trương Quốc Phong's IT & Automation Portfolio](../../README.md).*
