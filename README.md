# NXT Retro Launcher 1.3.3

Dành cho **TrimUI Smart Pro S** và **TrimUI Brick Pro** chạy ROM stock. Mỗi dòng máy có bộ cài riêng. Không dùng hai gói này cho NX-Redux, Brick thường hoặc Smart Pro thường.

[Video giới thiệu 1.3.3](https://github.com/SpringThong/NXT-Retro-Launcher/releases/download/v1.3.3/NXT-Retro-Launcher-1.3.3.mp4) · [Trang NXT Retro](https://nxt-retro-website.vercel.app/#app/launcher) · [Gói cài và mã SHA-256](https://github.com/SpringThong/NXT-Retro-Launcher/releases/tag/v1.3.3)

## Ẩn và hiện ứng dụng

- Chọn một app trong **Ứng dụng** rồi nhấn **MENU → Ẩn ứng dụng này**.
- Mở **Cài đặt → Cài đặt launcher → Ẩn/hiện ứng dụng** để xem tất cả các app. Dùng ↑↓ để chọn, A để đổi trạng thái và B để quay lại. Nếu đã đảo A/B, làm theo gợi ý trên màn hình. Máy lưu ngay mỗi lần đổi.
- Nếu đã ẩn hết, nhấn **MENU → Ẩn/hiện ứng dụng** ngay trong tab **Ứng dụng**.

Ứng dụng đã ẩn cũng biến mất khỏi Home, Bộ sưu tập, Gần đây, tìm kiếm và Chạy ứng dụng trong NXT. Khi hiện lại, ghim và yêu thích vẫn còn. Lựa chọn được giữ sau khi đổi chủ đề, quét lại hay khởi động lại. Ứng dụng vẫn có thể mở từ giao diện gốc.

## Cập nhật qua Wi-Fi

**Smart Pro S chạy 1.1, 1.2.x hoặc 1.3.0** cần vá trình cập nhật cũ một lần. Nếu thấy “Không giải nén được gói đã ký”, việc tải lại cùng gói sẽ vẫn gặp lỗi.

1. Sao lưu thẻ, tắt máy và giải nén [ZIP OTA-Fix TG5050 (2,3 KB)](https://github.com/SpringThong/NXT-Retro-Launcher/releases/download/v1.3.1/NXT-Retro-Launcher-TG5050-OTA-Fix-v1.3.1.zip) vào gốc thẻ, cho phép ghi đè `Apps/LauncherStudio/ota.sh`.
2. Bật máy và cập nhật qua Wi-Fi. Nếu đã cài ZIP đầy đủ từ 1.3.1 trở lên thì máy đã có bản vá. Bạn cũng có thể cài thẳng ZIP đầy đủ 1.3.3 bên dưới.

**Smart Pro S 1.3.1** và **Brick Pro 1.1 hoặc 1.3.0** có thể cập nhật thẳng lên 1.3.3 qua Wi-Fi. ZIP OTA-Fix chỉ dành cho Smart Pro S.

Sao lưu thẻ, lưu game và cắm sạc. Kết nối Wi-Fi, mở **Cài đặt → Cập nhật qua Wi-Fi → Kiểm tra và cài bản mới**. Nên để trống ít nhất 600 MB trên thẻ. Nếu từng đổi kho cập nhật, chuyển tệp `LauncherStudio-data/update-repository.txt` ra PC để trở về kho mặc định.

**Máy sẽ tự khởi động lại một lần** sau khi xác minh chữ ký, kiểm tra SHA-256 và mở thành công bản mới. Giữ nguyên thẻ và nguồn điện cho tới khi máy khởi động xong. Nếu ROM từ chối lệnh, hãy khởi động lại thủ công sau khi NXT mở. Các tệp `nxt-tg…` chỉ dùng cho OTA.

## Bộ cài trên thẻ

| Máy | Tải ZIP | Mặc định khi cài sạch |
|---|---|---|
| Smart Pro S · TG5050 | [1.3.3 · 1280 × 720](https://github.com/SpringThong/NXT-Retro-Launcher/releases/download/v1.3.3/NXT-Retro-Launcher-TG5050-v1.3.3.zip) | Ô vừa, chữ vừa, icon 140%, hiệu ứng 60 fps |
| Brick Pro · TG4040 | [1.3.3 · 1024 × 768](https://github.com/SpringThong/NXT-Retro-Launcher/releases/download/v1.3.3/NXT-Retro-Launcher-TG4040-v1.3.3.zip) | Ô lớn, chữ rất lớn, icon 140%, hiệu ứng 60 fps |

1. Tắt máy, sao lưu thẻ stock đang dùng. Chọn đúng một ZIP theo model.
2. Để giữ cài đặt khi nâng cấp, giữ lại `LauncherStudio-data`. Để cài sạch, chuyển cả `Apps/LauncherStudio` và `LauncherStudio-data` cũ ra PC trước khi giải nén.
3. Giải nén vào gốc thẻ để có `Apps/LauncherStudio` và `System/starts/92-launcher-studio.sh`. Mở NXT Retro Launcher từ Apps nếu máy đang ưu tiên giao diện gốc.
4. Muốn về stock, chọn **Về giao diện gốc** hoặc tạo `LAUNCHER-STOCK.txt` ở gốc thẻ khi máy đã tắt.

## Điểm mới của dòng 1.3

- 24 chủ đề, mỗi chủ đề có hai kiểu Hiện đại và Pocket Arcade. Thêm Liên Minh Huyền Thoại và Marvel, làm mới Pokémon và Cosmic Pop.
- Studio dùng chung tùy chỉnh giữa 48 giao diện. Khi nâng cấp, NXT lấy thiết lập của giao diện đã lưu gần nhất. Tab Cài đặt luôn hiện.
- Vào **Studio → Hình nền → Khung hình nền**. Mặc định là **Giữ trọn ảnh**. Nếu thanh tab che nhân vật, chọn **Tránh thanh tab** và bấm Y xem trước. **Phủ kín** có thể cắt mép.
- HOME bên hông mở bảng theo chủ đề trong NXT. MENU mở tùy chọn của mục đang chọn. Khi về stock, máy dùng bảng TrimUI hoặc RetroHub theo cấu hình hiện có.
- Cải thiện cách nhận diện hệ máy, ứng dụng và ảnh bìa, cập nhật đồng hồ và pin khi đứng yên, giảm vẽ lại lúc không thao tác.

## Lưu ý

- Hai gói đã qua kiểm tra trên môi trường mô phỏng. Mức 60 fps là thiết lập cho hiệu ứng. Tốc độ thực tế và thời lượng pin tùy máy.
- Smart Pro S có thể bật lại loa tối đa 6/20 nếu ROM lưu âm lượng dương và đang tắt tiếng. Đặt âm lượng về 0 hoặc tạo `LauncherStudio-data/keep-mute.txt` để giữ im lặng.
- Không kèm ROM game hay hệ điều hành. Hướng dẫn có trong ZIP. Nguồn tranh được ghi trong `Apps/LauncherStudio/ART-CREDITS.txt`.

Nguyễn Xuân Thông · SpringThong
