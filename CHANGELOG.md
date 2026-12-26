# 📋 Lịch sử cập nhật (CHANGELOG)

Tất cả thay đổi chính thức của các bản cài **KidTV Guard** cho **TV LG (webOS)** được ghi nhận tại đây.

---

## Phiên bản hiện hành — Android `v1.0.22` · Windows `v1.0.3` (2026-12-26)

### 📱 Điện thoại Android (trạm LG) — `v1.0.22` (`versionCode: 24`)
- **Cải thiện bàn phím mã PIN bố mẹ:** Tự động focus vào ô nhập và tự bật bàn phím số khi màn hình hỏi PIN xuất hiện; nhập đủ 4 chữ số tự động mở khóa và tự ẩn bàn phím ngay.
- **Loại trừ ứng dụng & cổng HDMI (TVBox / TV360):** Tự đọc danh sách ứng dụng đã cài và các cổng HDMI trên TV LG (kèm mặc định Live TV & HDMI 1–4), thêm nút **🛡️ Loại trừ App & cổng HDMI (TVBox)** giúp bố mẹ tích chọn những app/cổng HDMI không bị tính giờ và không bị khóa đỏ; đồng bộ 2 chiều với Web 4G.
- **Bao gồm các tính năng ổn định đã phát hành trước đó:**
  - **KidTiVi:** Chọn danh sách kênh YouTube an toàn, lọc Shorts, nút bắn thẳng lên TV LG, hỗ trợ phím Back trên điều khiển TV và tùy chọn khóa YouTube gốc tự chuyển về KidTiVi.
  - **🩺 Kiểm tra nhanh:** Chẩn đoán Wi-Fi cùng mạng, quyền chạy ngầm, cổng 3000/3001 TV LG và ghép thử / gửi thử 1 chạm.
  - Tự nối lại TV LG nhanh khi có lệnh điều khiển từ xa lúc TV vừa bật, và sửa lỗi xung đột giữa nút **🔒 Khóa TV ngay** với chế độ **👔 Bố Mẹ xem**.

### 💻 Máy tính Windows (trạm LG) — `v1.0.3` (`versionCode: 4`)
- **Loại trừ ứng dụng & cổng HDMI (TVBox / TV360):** Tự đọc danh sách ứng dụng & cổng HDMI từ TV LG, thêm nút **🛡 Loại trừ App & cổng HDMI (TVBox)** với bảng tích chọn và đồng bộ 2 chiều với bảng điều khiển Web 4G.
- **Bao gồm các tính năng ổn định đã phát hành trước đó:** Hỗ trợ KidTiVi (khóa YouTube gốc chuyển về KidTiVi), tự đánh thức kết nối TV LG nhanh cho lệnh từ xa, sửa xung đột giữa **Khóa TV ngay** và **Bố Mẹ xem**, chạy ẩn khay hệ thống và tự khởi động cùng Windows.

### 🌐 Bảng điều khiển Web 4G (`https://kidtvvn.duckdns.org`)
- Nâng cấp mục **🛡️ Loại trừ ứng dụng & cổng HDMI / TVBox** trong tab **⚙️ Luật & Giờ**: hiển thị danh sách app thật & cổng HDMI từ TV LG kèm nút gạt loại trừ bên cạnh từng mục.
