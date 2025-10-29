# 💼 CẢI THIỆN TỪ BÀI GIỮA KỲ – HỆ THỐNG CHẤM CÔNG & TÍNH LƯƠNG MINI

## 🔹 Tổng quan cải thiện

Giữ nguyên phần giữa kỳ:  
👉 **Web hiện tại (ra/vào bằng thẻ RFID hoặc Firebase log)** vẫn hoạt động cho **Supervisor (bảo vệ / tiếp tân)** để ghi nhận thời gian nhân viên quẹt thẻ ra/vào.

Bổ sung phần mới cho **Admin & User**:

- **Admin:** có toàn quyền thống kê, chỉnh sửa ca làm, giờ công, tăng ca, phạt muộn,...
- **User:** chỉ xem được log & lương cá nhân.

---

## 🔹 Cấu trúc vai trò người dùng (Role-based Access)

| Vai trò | Quyền hạn chính |
|----------|----------------|
| 👷‍♂️ **User (Nhân viên)** | - Xem log của bản thân (giờ vào, giờ ra, số buổi, số giờ làm, lương tạm tính).<br>- Nhận email cảnh báo khi nghỉ hoặc đi muộn nhiều. |
| 🧍‍♂️ **Supervisor (Tiếp tân / Bảo vệ)** | - Ghi nhận quẹt thẻ (ra/vào).<br>- Thêm nhân viên mới khi đăng ký thẻ.<br>- Xem danh sách nhân viên. |
| 👨‍💼 **Admin (Quản lý)** | - Toàn quyền thống kê.<br>- Thiết lập khung giờ làm việc, mức lương/giờ.<br>- Phạt đi muộn, thưởng tăng ca.<br>- Xem báo cáo theo tháng.<br>- Xuất Excel / PDF. |

---

## 🔹 Các chức năng chính cần thêm / cải thiện

### 1. 💳 Quản lý nhân viên (Firebase Database)

Giữ danh sách nhân viên với các thông tin:

- Họ tên  
- Mã thẻ  
- Email  
- Vai trò  
- Ngày vào làm  
- Trạng thái (đang làm / nghỉ việc)

**Chức năng:**

- Supervisor thêm nhân viên mới khi quẹt thẻ lần đầu.  
- Admin có thể chỉnh sửa / xóa / thay đổi vai trò / cập nhật thông tin nhân viên.

---

### 2. 🕒 Cấu hình ca làm & thời gian chấm công

Admin có thể định nghĩa các ca làm linh hoạt, ví dụ:

| Ca làm | Thời gian |
|--------|------------|
| Ca sáng | 8h00 – 12h00 |
| Ca chiều | 13h00 – 17h00 |

**Tùy chỉnh thêm:**

- Mức lương theo giờ  
- Mức phạt nếu đi muộn (VD: 20.000đ/lần hoặc 5.000đ/phút)  
- Mức thưởng nếu tăng ca (VD: 1.5× lương/giờ)  
- Cho phép làm thêm giờ (Overtime) hoặc giới hạn số giờ/ngày

---

### 3. ⏱️ Ghi nhận chấm công (Supervisor)

Supervisor chỉ cần để nhân viên quẹt thẻ, dữ liệu sẽ lưu trong Firebase:

```json
{
  "employee_id": "E001",
  "name": "Nguyễn Văn A",
  "date": "2025-10-01",
  "check_in": "08:05",
  "check_out": "17:10",
  "status": "Đi muộn",
  "work_hours": 8.5
}
```
Hệ thống tự động tính:

Giờ làm thực tế = check_out - check_in

Trạng thái = Đúng giờ / Đi muộn / Nghỉ / Tăng ca

Cập nhật vào bảng thống kê tháng

4. 💰 Tính lương tự động theo tháng
Admin chọn khoảng thời gian thống kê, ví dụ:

Từ ngày 01/10/2025 đến 31/10/2025

Tên nhân viên	Số buổi đi làm	Số buổi đi muộn	Số buổi nghỉ	Số buổi tăng ca	Tổng lương
Nguyễn Văn A	20	2	1	3	8.500.000đ
Trần Thị B	18	1	2	2	7.900.000đ

Công thức tính mẫu:

```bash
Tổng lương = (Số giờ làm × Lương/giờ)
           + (Số buổi tăng ca × Thưởng)
           - (Số buổi đi muộn × Phạt)
```
5. 🧾 Popup chi tiết lương
Khi click vào dòng nhân viên → mở popup chi tiết hiển thị:

Lương cơ bản

Thưởng tăng ca

Phạt đi muộn

Tổng số giờ làm

Lương thực nhận (sau cộng thưởng, trừ phạt)

👉 Cho phép tải về PDF hoặc Excel bằng jsPDF / SheetJS (XLSX).

6. 📧 Gửi email cảnh báo tự động
Sử dụng Firebase Functions + Nodemailer / EmailJS để gửi mail tự động:

Điều kiện	Hành động
Đi muộn > 3 lần / tháng	Gửi email nhắc nhở nhân viên
Nghỉ > 2 buổi / tháng	Gửi cảnh báo cho HR hoặc Admin
Nghỉ liên tục quá số ngày cho phép	Tự động chuyển trạng thái sang “Nghỉ việc”

7. 📊 Thống kê / Dashboard
Hiển thị bằng Chart.js hoặc Google Charts:

Tỷ lệ đi muộn / nghỉ / tăng ca theo tháng

Lương trung bình theo nhân viên

Top nhân viên chăm chỉ / đi muộn nhiều nhất

Biểu đồ lọc theo khoảng thời gian tùy chọn

8. 🧩 Giao diện đề xuất

🔸 Supervisor Dashboard
Ghi nhận thẻ (ra/vào)

Xem log thời gian thực

Thêm nhân viên mới khi quẹt thẻ

🔸 Admin Dashboard
Quản lý danh sách nhân viên

Thiết lập ca làm, mức lương, thưởng, phạt

Tính lương, xuất Excel/PDF

Gửi email cảnh báo tự động

🔸 User Dashboard
Xem lịch sử làm việc

Xem chi tiết lương cá nhân

Nhận thông báo hoặc email nhắc nhở


🔹 Gợi ý thêm để đạt mức A+ cải tiến

✅ Xuất bảng lương tháng dạng Excel / PDF

✅ Gửi email báo cáo tổng kết cho quản lý cuối tháng

✅ Tự động cập nhật trạng thái nghỉ việc nếu nghỉ quá giới hạn

✅ Admin có thể chỉnh sửa thủ công dữ liệu chấm công

✅ Bộ lọc tìm kiếm thông minh (tên, tháng, tình trạng, vai trò)

✅ Giao diện responsive cho điện thoại / máy tính bảng

✅ Lưu log chỉnh sửa để theo dõi lịch sử thay đổi lương và chấm công