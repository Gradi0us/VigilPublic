# Vigil v1.0

Vigil là ứng dụng Android **không cần root** kết hợp **Bảo vệ thông báo (Guard Engine v8.2)**, **Vigil Game Mode**, **HUD & Benchmark chuẩn PerfDog**, và **AOD Custom Widget + Dock Mode OLED**.

> ⚠️ **Lưu ý trước khi cài:**
> - Khi bật **Vigil Game Mode** (nâng nét / làm mượt khung hình), Vigil xử lý hình ảnh đè lên game đang chạy. Hãy cân nhắc với các game có anti-cheat nghiêm ngặt.
> - Lần đầu mở app, làm theo bảng hướng dẫn cấp đủ 8 quyền hệ thống & ghép nối Gỡ lỗi không dây (chỉ làm 1 lần).

## Tính năng chính (`v1.0.0` · ~26.3 MB)

- **Guard Engine v8.2 (Đa hãng OEM):** Bảo vệ thông báo không bị bóp nền trên vivo/OriginOS, Xiaomi/HyperOS, OPPO/ColorOS, OnePlus, Realme, Honor, Samsung; tự tắt gỡ lỗi khi mở app ngân hàng (**BankGuard** + công tắc eKYC 1 chạm).
- **Vigil Game Mode:** Nâng nét (**Vigil Optics**), làm mượt khung hình (**Vigil FluidMotion**), tăng chi tiết (**Vigil Detail**), và bộ màu **Vigil Style** (`Tắt` · `Cinematic` · `Custom` chỉnh tay Độ bão hoà / Tương phản / Nhiệt màu / Nền Cinematic).
- **5 kiểu HUD & Co giãn 4 góc:** Mặc định **Vigil Metrics** (OSD dọc phân màu GPU/CPU/NPU/MEM/BAT/FPS kèm đồ thị Frame-Time), cùng `Vigil Card`, `Vigil Strip`, `Vigil Pill`, `Vigil Graph`. Hỗ trợ ẩn/hiện HUD riêng từng game và nút **Ẩn/Hiện HUD** 1 chạm trên thanh thông báo.
- **Đo hiệu năng (Benchmark):** Chạy trực tiếp trên game gốc bên ngoài, ghi nhận FPS thực, 1%/0.1% Low, Jank/BigJank, nhiệt độ, công suất (W), hiển thị thời gian `đã đo / cho phép`, xuất báo cáo PNG / HTML / CSV / JSON.
- **AOD Custom Widget & Dock Mode (StandBy ngang khi sạc):**
  - 3 kiểu đồng hồ OLED (`Vigil Minimal`, `Vigil Stack`, `Vigil Ring`) + 5 màu nhấn + tự chuyển **Dock Mode ngang 2 cột** khi cắm sạc xoay ngang.
  - Thoát AOD linh hoạt: **Chạm 1 lần**, **Vuốt lên**, **Nhấc máy lên** (*Raise to Wake*), hoặc chạm đúp.
  - Tự dịch điểm ảnh chống burn-in, tự tắt trong túi (cảm biến tiệm cận), tự tắt pin `<15%`, hỗ trợ Android Screen Saver (Dream AOD).
- **Cập nhật trực tiếp trong app:** APK siêu nhẹ (~26.3 MB), gói dữ liệu 3D tải theo nhu cầu khi cần.

## Cài đặt

1. Tải **`Vigil-public-1.0.0.apk`** tại mục **[Releases](https://github.com/Gradi0us/VigilPublic/releases)**.
2. Cấp quyền *"Cài đặt ứng dụng không rõ nguồn gốc"* nếu hệ thống yêu cầu.
3. Mở Vigil và hoàn tất bảng kiểm tra quyền lần đầu.

## Yêu cầu

- Android 13 trở lên (`minSdk 33`), thiết bị `arm64-v8a`.
- Một số tính năng đồ hoạ thử nghiệm nâng cao (Monster / Monster+, Vigil Lumina, UI Mask) đang tiếp tục hoàn thiện cho các bản kế tiếp.
