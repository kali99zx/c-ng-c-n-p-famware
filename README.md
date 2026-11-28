[readme_cyber_autoflash_platform (1).md](https://github.com/user-attachments/files/35552700/readme_cyber_autoflash_platform.1.md)
<div align="center">

# TRẦN TIÊN · CYBER AUTOFLASH PLATFORM v5.0

### Nền tảng nạp Firmware tự động qua Web Serial & Giám sát thiết bị nhúng đa năng

<img src="assets/cyber-autoflash-workspace.png" alt="Góc làm việc và giao diện Trần Tiên Cyber Autoflash Platform v5.0" width="760">

**Phiên bản:** v5.0 ULTIMATE (FSOCIETY EDITION)  ·  **Công nghệ lõi:** Web Serial API & `esptool-js`  ·  **Giao diện:** Cyber Terminal UI

</div>

---

## 1. Giới thiệu dự án

**TRẦN TIÊN – CYBER AUTOFLASH PLATFORM v5.0** là ứng dụng web chạy trực tiếp trên trình duyệt (Single-Page Web App), cho phép người dùng kết nối, giám sát dữ liệu Serial và nạp trực tiếp tệp firmware (`.bin`) xuống các vi điều khiển như **ESP32**, **ESP32-S3**, **ESP8266** và **BW16 (RTL8720DN)** mà không cần cài đặt phần mềm phức tạp trên máy tính.

Ứng dụng được thiết kế theo phong cách giao diện terminal bảo mật (Cyber/Hacker UI) với hiệu ứng nền Matrix, tối ưu thao tác nhanh cho người làm kỹ thuật, vọc sĩ phần cứng và cộng đồng phát triển firmware tùy biến.

## 2. Hình ảnh giao diện thực tế

### Giao diện Danh mục Firmware & Mạch hỗ trợ

Màn hình hiển thị thanh trạng thái kết nối, thông tin liên hệ nhanh, khu vực trưng bày phần cứng và lưới danh sách 14+ firmware kèm chức năng tìm kiếm tức thì.

<img width="1836" height="896" alt="Screenshot 2026-11-28 232942" src="https://github.com/user-attachments/assets/d8b15fc9-d43f-4ab2-883b-ede0f70be6aa" />


### Bảng điều khiển nạp Flash & Serial Monitor Console

Khu vực thao tác chính gồm bảng chọn tệp `.bin` tùy chỉnh, thiết lập địa chỉ Offset, tốc độ Baudrate, nút nạp/xóa chip, cấu hình Wi-Fi động qua Serial và cửa sổ Console theo dõi log thời gian thực.

<img width="1897" height="900" alt="Screenshot 2026-11-28 233009" src="https://github.com/user-attachments/assets/fbbb7ffe-2ad0-41ce-a8e3-e7f6330db6a5" />


## 3. Tính năng nổi bật

### 3.1. Kho danh mục Firmware & Mạch hỗ trợ trực quan

* **Danh mục tích hợp sẵn (14+ cấu hình):** Hỗ trợ sẵn danh sách các firmware phổ biến như *Bruce Mod (Uchiha Madara, Smoochie, Main)*, *CYD ESP32-S3*, *BW16 Deauther 5GHz*, *ESP32-S3 SuperMini Repeater*, *ESP-HACK*, *RF Jammer*, *Cyber AI Movie v2.1*...
* **Tìm kiếm tức thì:** Lọc nhanh firmware theo tên dự án hoặc dòng chip hỗ trợ (`ESP32`, `ESP32-S3`, `BW16`, `ESP8266`).
* **Nạp tệp `.bin` tùy chỉnh:** Cho phép tải trực tiếp tệp binary từ máy tính cá nhân để nạp lên bo mạch.

### 3.2. Bộ điều khiển nạp Flash (Web Serial Engine)

* **Nạp trực tiếp từ trình duyệt:** Tích hợp thư viện `esptool-js` (`v0.4.3`) giao tiếp qua chuẩn **Web Serial API**.
* **Tùy chỉnh thông số nạp:**
  * **Offset Address:** Hỗ trợ `0x0` (Full Firmware), `0x10000` (Factory App), `0x8000` (Partition Table).
  * **Baudrate:** Tùy chọn tốc độ nạp `921600`, `460800` hoặc `115200`.
* **Xóa sạch bộ nhớ (Erase Flash):** Tích hợp nút xóa toàn bộ vùng nhớ chip trước khi nạp bản mới.
* **Thanh tiến trình trực quan:** Hiển thị phần trăm (`0% - 100%`) và log chi tiết từng khối dữ liệu đang ghi.

### 3.3. Serial Monitor Console & Cấu hình Wi-Fi động

* **Giám sát Serial thời gian thực:** Đọc dữ liệu phản hồi từ thiết bị và gửi lệnh trực tiếp qua khung chat terminal.
* **Gửi cấu hình Wi-Fi nhanh:** Hỗ trợ gửi chuỗi định dạng `SSID:PASSWORD` qua cổng Serial để thiết bị lưu vào bộ nhớ NVS/Preferences mà không cần biên dịch lại code.

### 3.4. Bảng điều khiển Quản trị viên (Admin Dashboard)

* Tích hợp giao diện quản lý danh sách firmware (thêm mới tên firmware, chọn loại chip, địa chỉ offset, đường dẫn `.bin`, ảnh minh họa bo mạch hoặc xóa mục cũ) ngay trên giao diện web.

## 4. Công nghệ sử dụng

| Thành phần | Công nghệ / Thư viện | Mục đích |
|---|---|---|
| **Giao diện & Bố cục** | HTML5, Tailwind CSS (CDN) | Thiết kế responsive, bảng điều khiển lưới 12 cột |
| **Biểu tượng & Font** | FontAwesome 6.4, Orbitron, Share Tech Mono | Tạo phong cách hiển thị kỹ thuật số / terminal |
| **Giao tiếp phần cứng** | Web Serial API (`navigator.serial`) | Kết nối trực tiếp cổng COM / USB UART từ trình duyệt |
| **Lõi nạp Firmware** | `esptool-js@0.4.3` | Giao tiếp bootloader, xóa flash và ghi tệp `.bin` |
| **Hiệu ứng & Âm thanh** | HTML5 Canvas & Web Audio API | Hiệu ứng mưa chữ Matrix và âm thanh phản hồi thao tác |

## 5. Yêu cầu hệ thống & Trình duyệt

Để sử dụng tính năng kết nối cổng COM và nạp firmware qua **Web Serial API**, thiết bị của bạn cần đáp ứng:

1. **Trình duyệt hỗ trợ:** Google Chrome, Microsoft Edge, Opera hoặc Brave phiên bản mới trên máy tính (Windows, macOS, Linux). *(Lưu ý: Safari và trình duyệt di động chưa hỗ trợ đầy đủ Web Serial)*.
2. **Giao thức chạy trang:** Trang HTML cần được mở qua `localhost` hoặc giao thức bảo mật `HTTPS` (ví dụ: GitHub Pages, Vercel, Netlify, Live Server) để trình duyệt cấp quyền truy cập cổng Serial.
3. **Driver USB-to-UART:** Máy tính đã cài đặt driver phù hợp với chip nạp trên mạch (CH340, CP2102, FT232 hoặc USB JTAG/Serial tích hợp trên ESP32-S3).

## 6. Hướng dẫn sử dụng

### Bước 1: Kết nối thiết bị

1. Cắm cáp USB kết nối bo mạch (ESP32 / ESP32-S3 / BW16) với máy tính.
2. Nhấn nút **CONNECT** ở góc trên bên phải để kiểm tra log trên **Serial Monitor** (hoặc nhấn thẳng **NẠP FIRMWARE NGAY** để chọn cổng nạp).

### Bước 2: Chọn Firmware & Thông số

1. Chọn một firmware trong **Danh mục Firmware & Mạch hỗ trợ**, hoặc bấm **Chọn tệp** ở mục *Tải file .bin tùy chỉnh*.
2. Kiểm tra lại **Offset Address** (mặc định `0x0` cho bản full) và **Baudrate** (`921600` hoặc hạ xuống `115200` nếu cáp USB dài/nhiễu).

### Bước 3: Nạp Firmware

1. Nhấn **NẠP FIRMWARE NGAY** và chọn đúng cổng COM của thiết bị trên hộp thoại trình duyệt.
2. Nếu bo mạch không tự vào chế độ nạp (Bootloader), hãy giữ nút **BOOT**, nhấn nhả nút **RST (EN)** rồi thả nút **BOOT**.
3. Chờ thanh tiến trình đạt `100%` và màn hình Console báo `✅ NẠP FIRMWARE THÀNH CÔNG!`.

## 7. Cấu trúc thư mục triển khai gợi ý

Khi đưa dự án lên GitHub hoặc máy chủ web, hãy lưu các ảnh chụp màn hình vào thư mục `assets/` và các tệp binary vào `firmwares/` theo cấu trúc sau để hiển thị đầy đủ:

```text
cyber-autoflash-platform/
├── index.html                                # Trang giao diện chính (TRẦN TIÊN CYBER AUTOFLASH v5.0)
├── README.md                                 # Tài liệu hướng dẫn dự án
├── assets/
│   ├── cyber-autoflash-workspace.png         # Ảnh góc làm việc và giao diện tổng quan
│   ├── cyber-autoflash-firmware-list.jpg     # Ảnh chụp danh mục firmware
│   └── cyber-autoflash-flasher-console.jpg   # Ảnh chụp bảng điều khiển nạp & console
└── firmwares/                                # Thư mục chứa các tệp firmware .bin thực tế
    ├── madara.bin
    ├── smoochie.bin
    ├── uart.bin
    ├── v44.bin
    ├── cyds3.bin
    ├── deauther5g.bin
    ├── oled.bin
    ├── repeater.bin
    ├── esphack.bin
    ├── bruce.bin
    ├── jammer.bin
    ├── smooch147.bin
    ├── tft154.bin
    └── cyberai.bin
```

## 8. Lưu ý bảo mật & Vận hành

* **Cấu hình mật khẩu Admin:** Trong mã nguồn hiện tại, biến `ADMIN_PASSWORD_SECRET` đang để chuỗi rỗng (`""`). Nếu triển khai công khai lên Internet, bạn nên đặt mật khẩu mạnh hoặc chuyển phần xác thực sang phía máy chủ (Backend) để tránh bị chỉnh sửa danh sách hiển thị trên trình duyệt.
* **Tệp Firmware thực tế:** Đảm bảo các tệp `.bin` được đặt đúng đường dẫn trong thư mục `firmwares/` khớp với thuộc tính `url` trong mảng `firmwareDatabase`.
* **Sử dụng có trách nhiệm:** Các công cụ kiểm thử mạng không dây (Wi-Fi/RF/BLE) chỉ được sử dụng cho mục đích học tập, nghiên cứu và kiểm tra trên thiết bị/hệ thống thuộc quyền sở hữu của bạn hoặc được cấp phép hợp pháp.

## 9. Thông tin tác giả & Liên hệ

* **Tác giả / Thiết kế:** TRẦN TIÊN (Ultimate Fsociety Edition)
* **Facebook:** `vuc.google.comx.remxi.sky`
* **Zalo hỗ trợ:** `0328795804`

---

<div align="center">

**TRẦN TIÊN // CYBER AUTOFLASH PLATFORM v5.0**  
*Web Serial Flasher · Multi-Device Support · Embedded Engineering*

</div>
