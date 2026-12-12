# NXT Retro Launcher 1.1

Giao diện cho TrimUI **Smart Pro S** và **Brick Pro** chạy ROM stock. Chọn trong 44 giao diện, sắp xếp tab, chỉnh biểu tượng và đổi hiệu ứng LED trong Task Manager của NXT.

| Máy | Bộ cài 1.1 |
|---|---|
| Smart Pro S · TG5050 | [Tải ZIP cho Smart Pro S](https://github.com/SpringThong/NXT-Retro-Launcher/releases/download/v1.1.0/NXT-Retro-Launcher-TG5050-v1.1.0.zip) |
| Brick Pro · TG4040 | [Tải ZIP cho Brick Pro](https://github.com/SpringThong/NXT-Retro-Launcher/releases/download/v1.1.0/NXT-Retro-Launcher-TG4040-v1.1.0.zip) |

[Video giới thiệu](https://github.com/SpringThong/NXT-Retro-Launcher/releases/download/v1.1.0/NXT-Retro-Launcher-1.1.mp4) · [Trang NXT Retro](https://nxt-retro-website.vercel.app/#app/launcher)

## Cài đặt trên thẻ stock
1. Tắt máy. Sao lưu thẻ, chọn đúng **một** ZIP. Không dùng cho Brick thường, Smart Pro thường hoặc NX-Redux.
2. Để cài sạch từ bản cũ, chuyển Apps/LauncherStudio và LauncherStudio-data ra PC. Nếu muốn giữ tùy chỉnh, giữ lại LauncherStudio-data.
3. Giải nén vào gốc thẻ để có Apps/LauncherStudio và System/starts/92-launcher-studio.sh. Có thể mở NXT Retro Launcher từ Apps và bật tự khởi động trong Cài đặt launcher.
4. Muốn về giao diện stock, chọn Về giao diện gốc hoặc tạo LAUNCHER-STOCK.txt ở gốc thẻ.

## Cập nhật qua Wi-Fi
Bản cũ cần cài ZIP 1.1 một lần để đổi địa chỉ cập nhật. Từ 1.1, vào Cài đặt → Cập nhật. Máy kiểm tra model, chữ ký và SHA-256. Các tệp nxt-tg… dành cho OTA. Không cần chép thủ công. Giữ nguồn trong lúc cập nhật.

## Lưu ý
- Không kèm ROM game hoặc hệ điều hành. Hai gói đã được kiểm tra bằng mô phỏng. Cách mở Task Manager có thể khác khi cài RetroHub.
- Smart Pro S có thể bật lại loa tối đa 6/20 nếu ROM lưu âm lượng dương và bật mute. Đặt âm lượng bằng 0 hoặc tạo LauncherStudio-data/keep-mute.txt để giữ tắt tiếng.
- Hiệu ứng LED động chạy trong NXT. Hướng dẫn chi tiết nằm trong ZIP.

Nguyễn Xuân Thông · SpringThong
