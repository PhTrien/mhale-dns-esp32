# MHALE DNS — ESP32-S3 N16R8 DNS AdBlocker

Firmware máy chủ DNS chặn quảng cáo chạy độc lập trên **ESP32-S3 N16R8** (16MB Flash + 8MB PSRAM), xây dựng bằng **PlatformIO + Arduino-ESP32 (C++20)**. Hỗ trợ chặn tới **400,000–600,000 tên miền** trực tiếp trên PSRAM, giao diện Web UI hiện đại (Dark/Light, song ngữ **VI / EN**), tự động cập nhật OTA qua GitHub Releases và nạp nhanh qua trình duyệt (Web Flasher).

---

## Tính năng chính (`v2.0.2`)

- **Lõi DNS hiệu năng cao:**
  - 3 worker bất đồng bộ xử lý truy vấn UDP cổng `53`, không nghẽn khi tải trang nhiều request đồng thời.
  - Bộ đệm DNS Cache **1,024 mục** trong PSRAM (~528 KB) tăng tốc phản hồi tên miền lặp lại.
  - Bảng băm **64-bit FNV-1a** lưu trong 8MB PSRAM (`8 byte/tên miền` → 400k tên miền ≈ 3.2 MB), tự động sắp xếp & lọc trùng tại chỗ giữa các nguồn trước khi cắt theo giới hạn.
  - Hỗ trợ 4 nguồn Blocklist (`StevenBlack`, `AdGuard DNS Filter`, `HaGeZi Multi`, và 1 URL tùy chỉnh), tự động khớp domain cha→con cho cú pháp `||domain^` (bỏ qua các quy tắc trình duyệt có `$third-party`/`$script`).
  - Lưu bản sao chụp (Snapshot) kèm CRC32 vào LittleFS để khởi động lại là chặn ngay sau ~2 giây.
  - Chống **DNS Rebinding**, chuyển đổi dự phòng 2 DNS Upstream thông minh (chống nhảy liên tục) và **đổi DNS Upstream nóng** (Cloudflare, Google, Quad9, AdGuard hoặc IP tùy chỉnh) không cần kết nối lại WiFi.
- **Quản trị & Tiện ích Web UI:**
  - Giao diện responsive hỗ trợ **Chế độ Sáng / Tối** và chuyển đổi ngôn ngữ **Tiếng Việt / English (VI / EN)** tức thì.
  - **Quy tắc thủ công (Blacklist / Whitelist):** Tùy chọn tự gom về tên miền cha hoặc chỉ chặn/mở đúng subdomain, kèm nút `×` xóa riêng từng tên miền 1 chạm.
  - **Theo dõi thiết bị LAN:** Tự nhận IP & địa chỉ MAC qua ARP (lọc bỏ thiết bị AP `192.168.4.x`), đặt tên thiết bị và chặn/mở mạng theo từng thiết bị.
  - **Nhật ký truy vấn tối ưu RAM:** Chỉ ghi tối đa 15 truy vấn gần nhất khi đang mở Web UI, hiển thị cả tên thiết bị lẫn IP và nút Chặn/Mở chặn nhanh.
  - **Khóa mật khẩu Web UI (Login):** Màn hình đăng nhập riêng dùng cookie phiên `HttpOnly` (hỗ trợ tối đa 4 thiết bị, hạn 24h), nút Đăng xuất ở góc dưới bên trái.
  - **Sao lưu & Khôi phục cấu hình (JSON):** Xuất/nhập toàn bộ cài đặt, nguồn blocklist, danh sách đen/trắng thủ công và tên thiết bị LAN chỉ trong 1 file `.json`.
  - **Lịch tự động khởi động lại ESP:** Hẹn giờ và chọn các ngày trong tuần (`T2–CN`) tự động reboot theo giờ NTP.
- **Ổn định 24/7 & OTA:**
  - **Captive Portal** tự bật popup cài đặt WiFi trên iOS/Android khi kết nối AP `ESP32-AdBlocker` (`192.168.4.1`), tự tắt AP sau khi kết nối thành công.
  - **Tự động kết nối lại WiFi sau mất điện:** Tự thử kết nối lại mỗi 10 giây khi router khởi động chậm hơn ESP32, tự tắt AP tạm và đồng bộ lại mDNS/NTP ngay khi có mạng.
  - **Cập nhật OTA tự động:** Tự quét bản phát hành mới nhất từ GitHub Releases (`PhTrien/adblocker_s3`), hiển thị trực tiếp **Release Notes** và hỗ trợ cả nạp OTA thủ công bằng file `.bin`.

---

## Yêu cầu phần cứng

| Thành phần | Thông số khuyến nghị |
| :--- | :--- |
| Vi điều khiển | **ESP32-S3 N16R8** |
| Flash | **16 MB (DIO, 80 MHz)** |
| PSRAM | **8 MB (OPI / Octal PSRAM)** — thành phần chính gánh bảng blocklist & DNS cache |
| LED trạng thái | Onboard WS2812 RGB tại **GPIO48** (có thể cấu hình chân & độ sáng `0–4` trên Web UI) |

---

## Hướng dẫn nạp Firmware

### Cách 1: Nạp mới qua trình duyệt (Web Flasher — khuyên dùng lần đầu)
1. Cắm cáp USB có truyền dữ liệu vào ESP32-S3 N16R8.
2. Mở trang Web Flasher tại **`https://fw.mhale.ggff.net/`** (hoặc chạy nội bộ `web_flasher/start_web_flasher.bat` → `http://127.0.0.1:8090`) bằng **Google Chrome** hoặc **Microsoft Edge**.
3. Chọn **1. Kết nối cổng USB** → chọn đúng cổng COM của ESP32-S3.
   - *Mẹo:* Nếu mạch không tự vào Download Mode, giữ nút **BOOT**, bấm nhả nút **RESET**, rồi thả nút **BOOT**.
4. Giữ mặc định **Factory Image (`*-factory.bin`)** ở địa chỉ **`0x0`**, bật **Xóa toàn bộ Flash trước khi nạp (Clean Flash)** rồi bấm **2. Nạp Firmware**.

### Cách 2: Cập nhật OTA không cần cắm máy tính
- **OTA tự động:** Vào Web UI → **Hệ thống & OTA** → bấm **Quét bản cập nhật** → bấm **Tải & cập nhật ngay** khi có phiên bản mới trên GitHub Releases.
- **OTA thủ công:** Tải file `mhale-adblocker-s3-vX.Y.Z-ota.bin` trong mục [Releases](https://github.com/PhTrien/adblocker_s3/releases) rồi kéo thả vào khung **Cập nhật OTA thủ công** trên Web UI (không mất cấu hình WiFi hiện có).

### Cách 3: Tự biên dịch từ mã nguồn (PlatformIO)
```powershell
python -m platformio run -d custom_firmware
```
File xuất ra trong `custom_firmware\.pio\build\esp32-s3-n16r8\`:
- `firmware.bin` — dùng cho cập nhật **OTA** (hoặc nạp ở `0x10000`).
- `adblocker-s3-factory.bin` — bản gộp đầy đủ Bootloader + Partition + App, dùng để nạp mới ở **`0x0`**.

---

## Cài đặt lần đầu & Cấu hình Router

1. Sau khi nạp xong, kết nối điện thoại/máy tính vào WiFi **`ESP32-AdBlocker`** (mở trình duyệt tới `http://192.168.4.1` nếu popup không tự hiện).
2. Vào **Cài đặt mạng** → bấm **Quét WiFi** → chọn WiFi nhà, nhập mật khẩu và **khuyên bật IP tĩnh** (ví dụ `10.0.0.10` hoặc `192.168.1.10`) để địa chỉ DNS không bị thay đổi.
3. Trỏ **DNS Server** trên router (hoặc trên từng thiết bị) về địa chỉ IP của ESP32-S3.
4. **Lưu ý quan trọng về IPv6 DNS:** Nếu router (ví dụ OpenWrt, modem nhà mạng) vẫn cấp phát **IPv6 DNS** song song với IPv4, điện thoại/PC có thể gửi truy vấn DNS qua IPv6 và lách qua ESP32-S3. Hãy tắt **Local IPv6 DNS server / DHCPv6 DNS** trên router để 100% truy vấn đi qua ESP32-S3.

---

## Ý nghĩa đèn LED trạng thái (GPIO48)

| Trạng thái đèn | Ý nghĩa |
| :--- | :--- |
| Đỏ nháy 3 nhịp rồi đứng im | Cài đặt lần đầu (chưa có WiFi), đang phát AP `ESP32-AdBlocker` |
| Đỏ nháy liên tục | Đang khởi động lại hoặc đang chờ tự kết nối lại WiFi sau mất điện |
| Xanh lá sáng 5 giây | Đã kết nối WiFi thành công, DNS sẵn sàng; sau 5 giây áp theo mức `Độ sáng LED` (`0` = tắt) |
| Xanh lá (theo `lampLevel`) | Đang hoạt động bình thường |
| Vàng cam | Đang tạm dừng lọc hoặc đang tải blocklist |

---

## Cấu trúc thư mục dự án

```text
adblocker_s3/
├── custom_firmware/          # Mã nguồn PlatformIO C++20 cho ESP32-S3 N16R8
│   ├── include/              # config.h, dns_utils.h, blocklist.h, dns_server.h, web_ui.h...
│   ├── src/                  # main.cpp, blocklist.cpp, dns_server.cpp, net_manager.cpp, web_server.cpp...
│   ├── scripts/merge_bin.py  # Script tự động ghép bản factory.bin nạp ở 0x0
│   ├── sim/pc_simulator.py   # Trình giả lập Web UI & DNS trên PC để xem trước giao diện
│   ├── partitions_16mb.csv   # Bảng phân vùng 16MB (app0, app1, LittleFS ~9.1MB)
│   └── platformio.ini
├── release/                  # Bộ file phát hành (.bin Factory, .bin OTA, SHA256SUMS.txt)
└── web_flasher/              # Giao diện Web Flasher (Web Serial API + esptool-js)
```

---

## Nhật ký thay đổi (`v2.0.2`)

- Chuyển nguồn cập nhật OTA sang repo `PhTrien/adblocker_s3` và hiển thị trực tiếp **Release Notes** từ GitHub Releases.
- Thêm **Lịch tự động khởi động lại ESP** theo giờ và ngày trong tuần.
- Đổi tên mục thành **Cài đặt mạng** và cho phép đổi **DNS Upstream** áp dụng ngay không cần kết nối lại WiFi.
- Thêm chuyển đổi ngôn ngữ **Tiếng Việt / English (VI / EN)** và chuyển nút **Đăng xuất** xuống góc dưới bên trái.
- Bổ sung khóa mật khẩu Web UI (session cookie), Sao lưu/Khôi phục cấu hình JSON, tùy chọn chặn đúng subdomain + nút `×` xóa nhanh từng tên miền, và chống đảo DNS upstream liên tục.
