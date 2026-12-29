# 📋 Lịch sử cập nhật (CHANGELOG)

Tất cả thay đổi chính thức của các bản cài **TiviNgoan** *(trước đây là KidTV Guard)* cho **TV LG (webOS)** được ghi nhận tại đây.

---

## Phiên bản hiện hành — Android `v1.1.2` · Windows `v1.1.2` (2026-12-29)

### 🔴 Sửa triệt để lỗi TV LG hiện màn hình trắng thay vì màu đỏ khi khóa
- **Chọn chuẩn IP Wi-Fi cùng lớp mạng `/24` với TV LG (Android `v1.1.2` & Windows `v1.1.2`):** Loại bỏ hoàn toàn card mạng SIM/VoLTE (`rmnet`, `ccmni`, `ims`) trên điện thoại 2 SIM và card mạng ảo/VPN (`tun`, `WSL`, `Hyper-V`, `Docker`, `Tailscale`, `WARP`...) — chấm dứt lỗi app gửi nhầm IP `10.x.x.x` sang TV khiến trình duyệt TV không tải được trang đỏ và hiện màn trắng.
- **Tự động dự phòng sang trang cảnh báo đỏ Cloud:** Nếu router nhà bạn bật chế độ *Cách ly Wi-Fi (AP Isolation)* hoặc tường lửa Windows chặn cổng nội bộ `18456`, sau 1 nhịp kiểm tra app tự chuyển sang mở màn hình đỏ trực tiếp từ máy chủ Cloud (vẫn hiển thị đúng lời nhắn bố mẹ gửi).
- **Đồng bộ thiết kế màn đỏ rượu vang `TiviNgoan` & tương thích webOS đời cũ:** Bổ sung màu nền đỏ cứng + cỡ chữ dự phòng cho trình duyệt LG webOS 3.0–4.0 đời cũ để luôn hiển thị rõ ràng, sắc nét.

---

## Android `v1.1.1` · Windows `v1.1.1` (2026-12-29)

### 🏷️ Chính thức đổi tên thương hiệu sang **TiviNgoan**
- Đồng bộ tên thương hiệu mới **TiviNgoan** xuyên suốt trên Web 4G, trang Hướng dẫn, Màn hình khóa đỏ TV LG, Chính sách bảo mật, app Android (`v1.1.1`, `versionCode 29`) và app Windows (`v1.1.1`, `versionCode 10`).
- **Tương thích ngược 100% khi cập nhật:** Giữ nguyên mã gói Android (`com.kidtvguard.app`), kho lưu cấu hình Windows, đường dẫn trang chủ (`kidtvvn.duckdns.org`) và mã gia đình — cài đè lên bản cũ giữ trọn ghép nối TV LG, mã PIN và toàn bộ cài đặt!

---

## Android `v1.1.0` · Windows `v1.1.0` (2026-12-29)

### ✨ Nâng cấp giao diện Premium đồng bộ toàn hệ thống (Web 4G · Android · Windows · TV LG)
- **Nhận diện thương hiệu & hệ thống Icon vector thống nhất:** Thay bộ emoji rời rạc bằng **Logo khiên SVG thương hiệu** và bộ icon vector nét mảnh đồng nhất xuyên suốt từ Web 4G, trang Hướng dẫn, KidTiVi đến app Android và Windows.
- **Vòng tròn đếm giờ Screen Time:** Trực quan hóa ngay số phút còn lại ở trung tâm màn hình Tổng quan (tự đổi màu xanh ngọc → hổ phách → đỏ theo mức tiêu thụ, hỗ trợ chế độ Bố Mẹ xem).
- **Web 4G & Màn hình khóa đỏ TV LG (`alert.html`) + KidTiVi TV:** Thanh trên cùng gọn đúng **1 dòng** trên điện thoại, công tắc gạt mượt kiểu iOS/Material, bảng màu Sáng/Tối tinh tế; màn hình khóa đỏ trên TV LG nâng cấp lên nền đỏ rượu vang trầm kèm đồng hồ nghỉ mắt sắc nét mà vẫn siêu nhẹ RAM cho TV đời cũ; KidTiVi TV ấm áp và rõ viền focus điều khiển hơn.

### 📱 Điện thoại Android (trạm LG) — `v1.1.0` (`versionCode: 28`)
- **Font tiếng Việt `Be Vietnam Pro` nhúng sẵn:** Đồng bộ 100% kiểu chữ tiếng Việt sắc nét như trên Web, hoạt động hoàn toàn offline.
- **Tự động Sáng / Tối theo hệ thống (Material 3 DayNight):** Kèm nút đổi nhanh *Tự động / Sáng / Tối* ngay góc trên (giữ nguyên trạng thái tab và phiên mở khóa PIN khi đổi giao diện).
- **Chia 3 tab gọn nhẹ (Bottom Navigation):** *Tổng quan* (kèm vòng tròn Screen Time) · *TV & Luật* · *4G & Hệ thống* — thay cho trang cuộn dọc dài trước đây.

### 💻 Máy tính Windows (trạm LG) — `v1.1.0` (`versionCode: 9`)
- **Chia 3 tab gọn gàng:** *Tổng quan* (vẽ vòng tròn Screen Time khử răng cưa bằng GDI+) · *TV & Luật* · *4G & Hệ thống*.
- **Hỗ trợ Sáng / Tối theo Windows:** Tự nhận diện theme Windows 10/11 (kể cả thanh tiêu đề cửa sổ) kèm nút đổi nhanh Sáng/Tối ngay góc trên.
- Giữ trọn toàn bộ tính năng từ `v1.0.7`: khóa PIN chặt khi mở `.exe` & ở khay đồng hồ, giữ máy thức 24/7 và nút mở cài đặt *Gập nắp không ngủ* (`141.5 KB` chạy ngay không cần cài đặt).

---

## Android `v1.0.25` · Windows `v1.0.7` (2026-12-29)

### 📱 Điện thoại Android (trạm LG) — `v1.0.25` (`versionCode: 27`)
- **⚡ Bật "Pin → Không hạn chế" bằng 1 chạm:** Khi bấm nút chạy ngầm (hoặc trong **🩺 Kiểm tra nhanh**), app mở thẳng hộp thoại hệ thống của Android (`REQUEST_IGNORE_BATTERY_OPTIMIZATIONS`) — chỉ cần bấm **Cho phép** 1 lần là xong, không phải tự tìm trong Cài đặt.
- **🚀 Gợi ý & mở thẳng mục Tự khởi động (AutoStart) theo hãng:** Ngay trong **🩺 Kiểm tra nhanh**, app tự nhận diện máy **Xiaomi / Redmi / Poco, Oppo / Realme / OnePlus, Vivo / iQOO, Huawei / Honor** và hiện nút 1 chạm mở thẳng trang cài đặt Tự khởi động tương ứng của hãng (kèm hướng dẫn chi tiết từng hãng).

### 🌐 Máy chủ Cloud & Thông báo đẩy (Web Push)
- **🪫 Cảnh báo đẩy khi điện thoại trạm sắp hết pin (≤15%, chưa cắm sạc):** Tự gửi thông báo đẩy về iPhone/Android của bố mẹ để kịp cắm sạc trước khi máy trạm tắt nguồn (chỉ báo 1 lần mỗi chu kỳ xả pin, không gây spam; tự bỏ qua máy tính Windows).

---

## Windows `v1.0.7` · Android `v1.0.24` (2026-12-28)

### 💻 Máy tính Windows (trạm LG) — `v1.0.7` (`versionCode: 8`)
- **Giữ máy thức 24/7 khi chạy ngầm (mặc định bật):** Gọi API nguồn Windows (`SetThreadExecutionState`) để ngăn laptop/PC tự đưa vào chế độ ngủ (*Idle Sleep*) sau 15–30 phút không dùng — màn hình vẫn tắt bình thường để tiết kiệm điện nhưng CPU & Wi-Fi giữ kết nối liên tục.
- **Nút 1 chạm mở cài đặt "Gập nắp không ngủ":** Bổ sung nút mở thẳng trang *Choose what closing the lid does* trong Control Panel kèm hướng dẫn đổi *When I close the lid → Do nothing* cho gia đình dùng laptop gập màn hình.
- **Tự nối lại tức thì khi máy tính tỉnh dậy:** Bắt sự kiện `PowerModeChanged (Resume)` để nối lại Cloud và TV LG ngay sau 2 giây.
- **Giữ đầy đủ tính năng khóa PIN chặt từ `v1.0.6`:** Bắt buộc nhập mã PIN 4 số khi mở trực tiếp `.exe`, khi bấm menu chuột phải ở khay đồng hồ (*Thoát / Khóa / Tắt TV*) và khi đổi/tắt PIN.

---

## Windows `v1.0.6` · Android `v1.0.24` (2026-12-28)

### 💻 Máy tính Windows (trạm LG) — `v1.0.6` (`versionCode: 7`)
- **Khóa PIN bố mẹ ngay khi mở trực tiếp `.exe`:** Khi đã bật mã PIN 4 số, mọi lần bấm đúp mở lại file `.exe` (từ Downloads / Desktop hay bất kỳ thư mục nào) đều bắt buộc nhập đúng mã PIN mới hiện giao diện chỉnh sửa; nếu bấm Hủy hoặc nhập sai, app vẫn chạy ẩn dưới khay đồng hồ tiếp tục canh TV (trừ lúc tự khởi động ẩn cùng Windows `--minimized`).
- **Khóa PIN menu chuột phải ở khay đồng hồ:** Bắt buộc nhập đúng mã PIN trước khi **Thoát hẳn KidTV Guard**, **Khóa / Mở khóa TV LG** hoặc **Tắt TV LG** từ biểu tượng góc đồng hồ — chống trẻ bấm chuột phải tắt app để lách khóa.
- **Tự bật hộp thoại PIN khi bấm đúp `.exe` lúc app đang chạy ngầm:** Tự đánh thức phiên đang chạy để hỏi mã PIN ngay thay vì chỉ hiện thông báo.
- **Cải thiện hộp thoại mã PIN:** Hỏi lại PIN cũ khi muốn tắt/đổi PIN, yêu cầu nhập 2 lần xác nhận khi đặt PIN mới, tự focus ô nhập, chỉ nhận chữ số và tự mở khóa ngay khi nhập đủ 4 số.

### 🌐 Web 4G & TV LG (cập nhật trực tiếp trên máy chủ)
- **Tối ưu RAM cho KidTiVi & Màn hình cảnh báo đỏ trên TV LG đời cũ:** Hủy hẳn trình phát YouTube khi đóng video / khóa đỏ, nén ảnh đại diện, tải từng đợt 12 video nhẹ giúp tránh lỗi tràn bộ nhớ trình duyệt webOS.
- **Nâng cấp Web 4G:** Giữ đăng nhập 365 ngày tự gia hạn, thêm nút **🔓 Mở khóa** riêng, thẻ tóm tắt & so sánh xu hướng 7 ngày, lịch sử video KidTiVi & nhật ký thao tác gần đây trong tab Báo cáo, form góp ý/báo lỗi trực tiếp.

---

## Android `v1.0.24` · Windows `v1.0.5` (2026-12-27)

### 📱 Điện thoại Android (trạm LG) — `v1.0.24` (`versionCode: 26`)
- **Chống treo kết nối Cloud (socket "ma"):** Thêm bộ giám sát 65 giây — nếu sau khi điện thoại ngủ tiết kiệm pin (Doze) hoặc Wi-Fi chập chờn mà không nhận phản hồi từ Cloud, app tự ép cắt kết nối treo và nối lại ngay lập tức.
- **Tự nối lại tức thì khi có Wi-Fi:** Lắng nghe sự kiện phục hồi mạng (`ConnectivityManager.NetworkCallback`) để nối lại Cloud và TV LG ngay sau 1,5 giây mà không cần mở lại app.
- **Ghi rõ nguyên nhân lỗi Cloud:** Nhật ký hiển thị mã lỗi cụ thể (mạng / DNS / HTTP 401) để dễ chẩn đoán hơn.

### 💻 Máy tính Windows (trạm LG) — `v1.0.5` (`versionCode: 6`)
- **Chống treo kết nối Cloud & tự nối lại khi phục hồi mạng:** Thêm bộ giám sát 65 giây chống socket treo và lắng nghe `NetworkAvailabilityChanged` để tự nối lại ngay khi máy tính tỉnh dậy từ chế độ ngủ hoặc mạng LAN/Wi-Fi có lại.

### 🌐 Máy chủ Cloud & Web 4G (iPhone / Android)
- **Tự làm mới ngay khi quay lại Safari/PWA:** Bắt sự kiện `visibilitychange`, `pageshow`, `focus`, `online` để cập nhật trạng thái mới nhất tức thì, kèm nút **🔄 Kiểm tra lại** ngay trên khung cảnh báo.
- **Tự dọn socket zombie trên máy chủ:** Tự động đóng các kết nối không phản hồi ping/pong quá 65 giây để phản ánh trạng thái online/offline chuẩn xác.

---

## Android `v1.0.23` · Windows `v1.0.4` (2026-12-26)

### 📱 Điện thoại Android (trạm LG) — `v1.0.23` (`versionCode: 25`)
- **Phiên xem thời gian thực:** Ghi nhận thời điểm bắt đầu phiên xem hiện tại và thời lượng đang xem liên tục của ứng dụng / cổng HDMI đang mở.
- **Âm lượng & tắt tiếng TV từ xa:** Theo dõi mức âm lượng hiện tại, trạng thái tắt tiếng (mute) và hỗ trợ bố mẹ tăng/giảm âm lượng, tắt/bật tiếng TV LG từ xa qua Web 4G (giữ nguyên ghép nối TV cũ).
- **Sức khỏe máy trạm & pin:** Gửi kèm phần trăm pin và trạng thái đang cắm sạc ngay trong gói heartbeat hiện có (không tạo kết nối riêng, không cần thêm quyền nhạy cảm).
- **Chi tiết kỹ thuật TV:** Đọc phiên bản webOS, model TV, địa chỉ IP nội bộ và phiên bản app trạm để hiển thị gọn trong mục chi tiết kỹ thuật trên Web 4G.

### 💻 Máy tính Windows (trạm LG) — `v1.0.4` (`versionCode: 5`)
- **Phiên xem, âm lượng & điều khiển âm lượng TV từ xa:** Theo dõi phiên xem hiện tại, mức âm lượng / tắt tiếng và hỗ trợ tăng/giảm/tắt tiếng TV LG từ xa qua Web 4G (bỏ qua mục pin vì chạy trên PC/Mini PC).
- **Chi tiết kỹ thuật TV:** Gửi phiên bản webOS, model TV và phiên bản app trạm kèm heartbeat.

### 🌐 Bảng điều khiển Web 4G & Chính sách bảo mật
- **Bố cục gọn 1 khung màn hình trên điện thoại:** Hiển thị ngay 5 thông tin chính (đang xem gì, phiên này bao lâu, đã xem/còn lại, âm lượng + nút `− / 🔇 / +`, sức khỏe máy trạm & pin) mà không cần cuộn; thông tin nào TV không hỗ trợ sẽ tự ẩn.
- **Cảnh báo mất liên lạc quá 5 phút:** Hiện khung cảnh báo đỏ trên Web 4G và gửi thông báo đẩy (Web Push) nếu đã bật.
- **Chính sách bảo mật (`privacy.html`):** Cập nhật minh bạch các dữ liệu kỹ thuật mới (vẫn không thu thập email, SĐT hay dữ liệu cá nhân).

---

## Android `v1.0.22` · Windows `v1.0.3` (2026-12-26)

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
