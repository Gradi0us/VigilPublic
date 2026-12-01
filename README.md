# Vigil

Vigil là ứng dụng Android kết hợp **Bảo vệ thông báo (Guard Engine)**, **Vigil Game Mode**, **HUD & Benchmark chuẩn PerfDog**, và **AOD Custom Widget OLED** — chạy hoàn toàn **không cần root**.

> ⚠️ **Đọc trước khi cài:**
> - Khi dùng **Vigil Game Mode** (nâng nét / làm mượt khung hình), Vigil xử lý hình ảnh đè lên game đang chạy. Một số game có anti-cheat nghiêm ngặt có thể hạn chế overlay — hãy cân nhắc trước khi bật.
> - Lần đầu cần ghép nối Gỡ lỗi không dây (Wireless ADB) và cấp các quyền nền theo danh sách hướng dẫn trong app (chỉ làm 1 lần).

## Tính năng nổi bật (`v0.2.9` · ~26.3 MB)

- **Guard Engine v8.2 (Bảo vệ thông báo đa hãng OEM):** Giữ thông báo của app quan trọng không bị bóp nền trên vivo/OriginOS, Xiaomi/HyperOS, OPPO/ColorOS, OnePlus, Realme, Honor, Samsung; tự tắt gỡ lỗi khi mở app ngân hàng (BankGuard + chế độ eKYC 1 chạm).
- **Vigil Game Mode:** Nâng nét (**Vigil Optics**), làm mượt chuyển động (**Vigil FluidMotion**), tăng chi tiết (**Vigil Detail**), và bộ màu **Vigil Style** (`Tắt` · `Cinematic` · `Custom` chỉnh tay Độ bão hoà / Tương phản / Nhiệt màu).
- **5 kiểu HUD & Co giãn 4 góc:** Mặc định **Vigil Metrics** (OSD dọc phân màu GPU/CPU/NPU/MEM/BAT/FPS kèm đồ thị Frame-Time), cùng `Vigil Card`, `Vigil Strip`, `Vigil Pill`, `Vigil Graph`. Hỗ trợ ẩn/hiện HUD riêng từng game và nút **Ẩn/Hiện HUD** nhanh ngay trên thanh thông báo.
- **Đo hiệu năng (Benchmark):** Chạy trực tiếp trên game gốc bên ngoài, ghi nhận FPS thực, 1%/0.1% Low, Jank/BigJank, nhiệt độ, công suất (W), hiển thị thời gian `đã đo / cho phép` và xuất báo cáo PNG / HTML / CSV / JSON.
- **AOD Custom Widget (OLED `#000000`):** 3 kiểu đồng hồ (`Vigil Minimal`, `Vigil Stack`, `Vigil Ring`), 5 màu nhấn, hiển thị Guard / Pin / Công suất sạc / CPU Temp / Chữ ký cá nhân, tự dịch điểm ảnh chống burn-in, tự tắt trong túi qua cảm biến tiệm cận, hỗ trợ cả Android Screen Saver (Dream AOD).
- **Cập nhật trực tiếp trong app:** APK siêu nhẹ (~26.3 MB), gói dữ liệu 3D tải theo nhu cầu khi cần.

## Cài đặt

1. Tải `Vigil-public-0.2.9.apk` mới nhất ở mục **[Releases](https://github.com/Gradi0us/VigilPublic/releases)**.
2. Cho phép **"Cài đặt ứng dụng không rõ nguồn gốc"** nếu hệ thống yêu cầu.
3. Mở Vigil và làm theo hộp thoại kiểm tra quyền lần đầu.

## Yêu cầu

- Android 13 trở lên (`minSdk 33`), thiết bị `arm64-v8a`.
- Một số tính năng đồ hoạ thử nghiệm nâng cao (Monster / Monster+, Vigil Lumina, UI Mask) đang trong quá trình hoàn thiện cho các bản phát hành tiếp theo.
