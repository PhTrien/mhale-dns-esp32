# MHALE DNS — ESP32-S3 DNS AdBlocker

**MHALE DNS** là firmware máy chủ DNS chặn quảng cáo chạy độc lập trên mạch **ESP32-S3 N16R8**, giúp chặn quảng cáo, trình theo dõi (tracker) và tên miền độc hại cho toàn bộ thiết bị trong mạng WiFi gia đình (điện thoại, TV, máy tính, máy chơi game…) mà không cần cài thêm ứng dụng trên từng máy.

---

## Tính năng nổi bật

- **Chặn quảng cáo cấp mạng (400,000 – 600,000 tên miền):** Xử lý trực tiếp trên 8MB PSRAM với tốc độ phản hồi cực nhanh, tích hợp sẵn bộ đệm DNS Cache **1,024 ô** và hỗ trợ 4 nguồn Blocklist tự động lọc trùng.
- **Khởi động tức thì:** Lưu bản sao chụp Blocklist vào Flash để sau khi mất điện có lại là hoạt động ngay trong vài giây mà không cần chờ tải lại từ Internet.
- **Giao diện quản trị Web UI hiện đại:** Hỗ trợ **Chế độ Sáng / Tối**, chuyển đổi ngôn ngữ **Tiếng Việt / English (VI / EN)** và khóa bảo vệ bằng **Mật khẩu đăng nhập**.
- **Quy tắc thủ công linh hoạt (Blacklist / Whitelist):** Tùy chọn chặn cả tên miền cha hoặc chỉ chặn đúng subdomain, kèm nút xóa nhanh từng tên miền 1 chạm.
- **Quản lý thiết bị trong mạng LAN:** Tự nhận diện IP & địa chỉ MAC, cho phép đặt tên thiết bị và chặn/mở truy cập mạng riêng từng thiết bị.
- **Đổi DNS Upstream trực tiếp:** Chuyển nhanh giữa Cloudflare, Google, Quad9, AdGuard hoặc DNS tùy chỉnh mà không cần kết nối lại WiFi.
- **Tiện ích quản trị đầy đủ:**
  - **Sao lưu & Khôi phục cấu hình (JSON):** Xuất/nhập toàn bộ cài đặt, quy tắc thủ công và tên thiết bị chỉ trong 1 file `.json`.
  - **Lịch tự động khởi động lại:** Hẹn giờ và chọn ngày trong tuần để thiết bị tự làm mới định kỳ.
  - **Tự kết nối lại WiFi sau mất điện:** Tự động dò và kết nối lại khi router khởi động lại.
  - **Cập nhật OTA tự động:** Tự kiểm tra phiên bản mới kèm ghi chú thay đổi ngay trên Web UI mà không cần cắm máy tính.

---

## Phần cứng hỗ trợ

| Thông số | Yêu cầu |
| :--- | :--- |
| Mạch | **ESP32-S3 N16R8** |
| Bộ nhớ Flash | **16 MB (DIO)** |
| Bộ nhớ PSRAM | **8 MB (OPI / Octal PSRAM)** |
| Đèn LED trạng thái | WS2812 RGB onboard (**GPIO48**) |

---

## Hướng dẫn cài đặt & Cập nhật

### 1. Nạp lần đầu qua trình duyệt (Web Flasher)
1. Cắm cáp USB có truyền dữ liệu nối ESP32-S3 N16R8 với máy tính.
2. Mở **`https://fw.mhale.ggff.net/`** bằng **Google Chrome** hoặc **Microsoft Edge**.
3. Bấm **1. Kết nối cổng USB** → chọn cổng COM của mạch.
   - *Mẹo:* Nếu mạch không tự nhận chế độ nạp, giữ nút **BOOT**, bấm nhả nút **RESET**, rồi thả nút **BOOT**.
4. Bật **Xóa toàn bộ Flash trước khi nạp (Clean Flash)** rồi bấm **2. Nạp Firmware**.

### 2. Thiết lập WiFi lần đầu
1. Sau khi nạp xong, dùng điện thoại hoặc máy tính kết nối vào WiFi **`ESP32-AdBlocker`** (mở `http://192.168.4.1` nếu cửa sổ cài đặt không tự bật).
2. Vào mục **Cài đặt mạng** → bấm **Quét WiFi** → chọn WiFi gia đình, nhập mật khẩu và **khuyên bật IP tĩnh** (ví dụ `192.168.1.10` hoặc `10.0.0.10`).
3. Trỏ **DNS Server** trên router (hoặc từng thiết bị) về địa chỉ IP của ESP32-S3.
4. **Lưu ý về IPv6:** Nếu router có cấp phát **IPv6 DNS** song song, hãy tắt **Local IPv6 DNS server / DHCPv6 DNS** trên router để tránh thiết bị đi vòng qua IPv6 làm lọt quảng cáo.

### 3. Cập nhật phiên bản mới (OTA)
- **Tự động qua mạng:** Vào Web UI → **Hệ thống & OTA** → bấm **Quét bản cập nhật** → bấm **Tải & cập nhật ngay** khi có bản mới.
- **Thủ công:** Tải file `*-ota.bin` trong mục [Releases](https://github.com/PhTrien/adblocker_s3/releases) rồi kéo thả vào khung **Cập nhật OTA thủ công** trên Web UI (giữ nguyên toàn bộ WiFi và cấu hình).

---

## Ý nghĩa đèn LED trạng thái

| Trạng thái đèn | Ý nghĩa |
| :--- | :--- |
| Đỏ nháy 3 nhịp rồi đứng im | Cài đặt lần đầu (chưa có WiFi), đang phát WiFi `ESP32-AdBlocker` |
| Đỏ nháy liên tục | Đang khởi động lại hoặc đang chờ kết nối lại WiFi sau mất điện |
| Xanh lá sáng 5 giây | Đã kết nối WiFi thành công; sau 5 giây áp theo mức `Độ sáng LED` (`0` = tự tắt) |
| Xanh lá | Đang hoạt động và bảo vệ DNS bình thường |
| Vàng cam | Đang tạm dừng lọc hoặc đang cập nhật danh sách chặn |

---

## Nhật ký thay đổi (`v2.0.2`)

- Chuyển nguồn cập nhật OTA sang repo `PhTrien/adblocker_s3` và hiển thị trực tiếp **Release Notes**.
- Thêm **Lịch tự động khởi động lại ESP** theo giờ và ngày trong tuần.
- Đổi tên mục thành **Cài đặt mạng** và hỗ trợ đổi **DNS Upstream** trực tiếp không cần kết nối lại WiFi.
- Thêm chuyển đổi ngôn ngữ **Tiếng Việt / English (VI / EN)** và chuyển nút **Đăng xuất** xuống góc dưới bên trái.
- Bổ sung khóa mật khẩu Web UI, Sao lưu/Khôi phục cấu hình JSON, tùy chọn chặn đúng subdomain, nút xóa nhanh từng tên miền thủ công và tối ưu chuyển đổi DNS upstream.
