# 21. Exam Laptop Setup Tool (IGCSE / A-Level & MAPTEST)

> **Category:** App · Running · **Languages:** `C# (.NET)`, `PowerShell` · **Runtime:** Windows 10/11 (.exe · Portable USB)

## Overview
- **EN:** Portable Windows C# (.NET) + PowerShell provisioning suite (`ExamEngine.ps1`) built for IT teams to standardize exam laptops from USB: automatically targets the active Desktop user across UAC elevation, configures Office/AutoRecover, installs offline VS Code `.vsix` extensions, locks allowed exam Wi-Fi SSIDs, tunes Windows power/startup settings, and runs an 8-point final check.
- **VI:** Ứng dụng Windows (`.exe`) viết bằng C# (.NET) kết hợp engine PowerShell (`ExamEngine.ps1`) hỗ trợ IT triển khai hàng loạt laptop phòng thi chuẩn hóa từ USB: tự động nhận diện tài khoản đang đăng nhập Desktop dù chạy UAC bằng tài khoản Admin IT, cấu hình Office, cài đặt VS Code Offline (`.vsix`), khóa Wi-Fi phòng thi, tối ưu Windows và kiểm tra nghiệm thu 8 hạng mục.

## Architecture & Execution Flow

```mermaid
flowchart TD
    A["Portable USB (ExamLaptopSetup.exe)"] -->|"UAC Elevation + Active User Detect"| B["C# GUI + ExamEngine.ps1"]
    B -->|"1-Click Run Full or Per-Step"| C["Desktop Shortcuts & Office / QAT"]
    B -->|"Offline .vsix / Online"| D["VS Code & Extensions"]
    B -->|"netsh wlan filter"| E["Lock Exam Wi-Fi SSIDs"]
    B -->|"Registry & PowerCfg"| F["Windows OS Optimization"]
    B -->|"8-Point Audit"| G["Final Readiness Check"]
```

## Key Features & Modules
### English
- Supports running individual steps or 1-click Run Full across 11 automated provisioning tasks from USB.
- Automatically detects the active Desktop student/mocktest user even when elevated via IT Admin UAC.
- Configures Office exam defaults (Desktop Save/AutoRecover, Centimeters, Ruler, XLOOKUP check) and blocks cloud sync.
- Updates VS Code and installs bundled `.vsix` extensions offline for Internet-restricted exam rooms.
- Enforces allowed exam Wi-Fi SSID filters with a one-click post-exam restore button.

### Tiếng Việt
- Chạy độc lập từng mục hoặc 1-click Run Full tuần tự 11 bước chuẩn hóa từ USB.
- Tự động nhận diện đúng user đang mở Desktop khi nâng quyền UAC bằng tài khoản IT Admin.
- Tạo shortcut Desktop, cấu hình Office chuẩn thi (lưu & AutoRecover ra Desktop) và chặn lưu lên Cloud.
- Cập nhật VS Code & cài đặt Extensions offline từ USB (`.vsix`) cho phòng thi chặn Internet.
- Khóa bộ lọc Wi-Fi chỉ cho phép SSID phòng thi và khôi phục lại bình thường sau kỳ thi.

## Tech Stack
`C# WinForms`, `PowerShell`, `UAC / Registry`, `VSIX Offline`

---
*Part of [Trương Quốc Phong's IT & Automation Portfolio](../../README.md).*
