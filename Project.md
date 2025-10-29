# 🚪 HỆ THỐNG KIỂM SOÁT RA VÀO – GIỮA KỲ

## I. PHẦN CỨNG

### 1. Thiết bị sử dụng
- **ESP32**
- **RFID RC522**
- **LCD I2C**
- **Servo SG90**

### 2. Cấu trúc hệ thống
[RFID] → [ESP32] → [Firebase Realtime Database] → [Website quản lý]
↓
[Servo + LCD I2C]

less
Sao chép mã

### 3. Mô tả chức năng
- **RFID:** Đọc mã thẻ người dùng  
- **ESP32:** Xử lý logic xác thực và gửi dữ liệu lên Firebase  
- **Servo:** Mở/đóng cửa khi thẻ hợp lệ  
- **LCD I2C:** Hiển thị trạng thái hoạt động  
- **Firebase:** Lưu trữ dữ liệu ra/vào (UID, thời gian, trạng thái)  
- **Website:** Quản lý và hiển thị log ra/vào theo thời gian thực  

### 4. Ưu điểm khi sử dụng Firebase
- **Realtime Database:** Dữ liệu từ ESP32 cập nhật tức thì lên website  
- **Authentication:** Dễ dàng triển khai đăng nhập (admin, user)  
- **Hosting:** Có thể deploy website trực tiếp lên Firebase Hosting  
- **Thư viện hỗ trợ:** Firebase-ESP-Client giúp giao tiếp nhanh và ổn định  

---

## II. PHẦN MỀM

### 1. Quy trình hoạt động
1. ESP32 đọc dữ liệu RFID và gửi lên **Firebase Realtime Database** hoặc **Firestore**  
2. Website (HTML + JavaScript) hiển thị dữ liệu theo **thời gian thực**  
3. Website được triển khai trên **Firebase Hosting**

### 2. Các bước triển khai
1. Tạo **Firebase Project**
2. Cấu hình **Realtime Database** hoặc **Firestore**
3. Bật **Hosting** và deploy website
4. Kết nối **ESP32** tới Firebase bằng thư viện `Firebase-ESP-Client`

### 3. Giao diện Website

#### 📊 Dashboard
**Thống kê nhanh:**
- Số người đã check-in hôm nay  
- Số người đang ở trong tòa nhà  
- Tổng lượt check-in/out hôm nay  

**Biểu đồ:**
- Biểu đồ cột: Số lượt check-in theo giờ  
- Biểu đồ tròn: Tỷ lệ check-in / check-out  

#### 👥 Tính năng người dùng
**Đăng nhập:**  
- Firebase Authentication + Google Sign-in  

**Phân quyền:**
- **Admin:**
  - Thêm/sửa/xóa thẻ (user)
  - Xem log theo thời gian thực
  - Lọc log theo UID hoặc theo ngày  
- **User:**
  - Chỉ xem log ra/vào của chính mình  

**Chức năng khác:**
- Quản lý user + logs realtime  
- Lọc log theo ngày / UID  
- Xuất file **Excel (.xlsx)** và **PDF (.pdf)**  
- Dashboard hiển thị biểu đồ theo **giờ, ngày, tuần**

---

## III. TRƯỜNG HỢP MẤT ĐIỆN

### 1. ESP32 + RFID + Servo + LCD
- Nếu **mất điện toàn bộ**, ESP32 và Servo sẽ **ngừng hoạt động** → cửa không thể mở/đóng được.  
- **Giải pháp:**
  - Sử dụng **nguồn pin dự phòng (UPS hoặc pin 18650)** để duy trì hoạt động tạm thời.  
  - Thêm **chìa khóa cơ học** để **override** trong trường hợp khẩn cấp.

### 2. Firebase + Website
- **Firebase** là cloud nên **không bị ảnh hưởng** bởi mất điện cục bộ.  
- Tuy nhiên, khi **ESP32 mất điện**, log không thể gửi trong thời gian đó.  
- **Giải pháp:**
  - Dùng **EEPROM/Flash** trên ESP32 để **lưu tạm log** (UID, thời gian, trạng thái).  
  - Khi có điện trở lại → ESP32 **tự động đồng bộ dữ liệu** chưa gửi lên Firebase.

---

## IV. KẾT NỐI PHẦN CỨNG

### 🔹 LCD I2C (0x27)
| Chân LCD | Kết nối với ESP32 |
|-----------|------------------|
| VCC | 3.3V hoặc 5V *(khuyên dùng 5V)* |
| GND | GND |
| SDA | GPIO 21 |
| SCL | GPIO 22 |

### 🔹 RFID RC522
| Chân RFID | Kết nối với ESP32 |
|------------|------------------|
| VCC | 3.3V ⚠️ *(không dùng 5V vì dễ hỏng module)* |
| GND | GND |
| SDA | GPIO 5 |
| SCK | GPIO 18 |
| MOSI | GPIO 23 |
| MISO | GPIO 19 |
| RST | GPIO 4 |

### 🔹 Servo (SG90 / MG90S)
| Dây Servo | Kết nối với ESP32 |
|------------|------------------|
| VCC (đỏ) | 5V |
| GND (nâu/đen) | GND |
| Signal (cam/vàng) | GPIO 25 |

---

## V. THỐNG KÊ TỔNG QUAN

| **Chỉ số** | **Giải thích** | **Ví dụ minh họa** |
|-------------|----------------|--------------------|
| Đang trong | Số người hiện tại trong khu vực (đã check-in nhưng chưa check-out). | 12 người |
| Check-in hôm nay | Tổng lượt check-in từ 0h đến hiện tại. | 25 lượt |
| Tổng lượt | Tổng lượt ra/vào trong ngày (check-in + check-out). | 40 lượt (25 vào + 15 ra) |

---

## VI. ĐƯỜNG DẪN CƠ SỞ DỮ LIỆU

👉 [Firebase Realtime Database](https://chamcong-mini-default-rtdb.asia-southeast1.firebasedatabase.app/)

---

## VII. HƯỚNG DẪN CHẠY CHƯƠNG TRÌNH FIREBASE

### 🔹 A. Trên ESP32
1. Cài thư viện **Firebase-ESP-Client** trong Arduino IDE  
2. Cấu hình WiFi và Firebase trong code:
   ```cpp
   #include <FirebaseESP32.h>

   #define WIFI_SSID "your_wifi_name"
   #define WIFI_PASSWORD "your_wifi_password"
   #define API_KEY "your_firebase_api_key"
   #define DATABASE_URL "https://your-project-id.firebaseio.com/"
Upload code lên ESP32

Mở Serial Monitor để xem log gửi dữ liệu lên Firebase

### 🔹 B. Trên Website

Mở thư mục chứa file HTML + JS.

🔹 Bước 1: Cài đặt Firebase CLI

Mở Terminal / CMD, chạy lệnh:
```bash
npm install -g firebase-tools
```

 🔹 Bước 2: Đăng nhập Firebase
```bash
firebase login
```

👉 Một tab trình duyệt sẽ mở ra để bạn xác nhận tài khoản Google
(phải là tài khoản có quyền trong project Firebase).

 🔹 Bước 3: Khởi tạo dự án Firebase

Trong thư mục dự án web (đã clone từ GitHub), chạy:
```bash
firebase init
```

Khi được hỏi, chọn các mục cần dùng:

Hosting → để deploy web app

Firestore / Realtime Database / Functions → nếu bạn cần backend

Sau đó chọn dự án Firebase có sẵn
(đã được add bạn vào project trên [console.firebase.google.com](https://console.firebase.google.com/)
).

Sau khi hoàn tất, sẽ xuất hiện các file/thư mục như:
```bash
/public
firebase.json
```

 🔹 Bước 4: Chạy thử website trên máy (local)
```bash
firebase serve
```

Hoặc (phiên bản mới hơn):
```bash
firebase emulators:start
```

Truy cập vào địa chỉ:
👉 http://localhost:5000/

 🔹 Bước 5: Deploy website lên Firebase Hosting

Khi bạn đã kiểm tra web chạy ổn định, chạy lệnh:
```bash
firebase deploy --only hosting
```

Sau khi hoàn tất, CLI sẽ hiển thị đường dẫn website, ví dụ:
👉 https://your-project-id.web.app/