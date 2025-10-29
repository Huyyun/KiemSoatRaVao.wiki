<html>
<body>
<!--StartFragment--><h2 data-start="118" data-end="143">🔹 Tổng quan cải thiện</h2>
<p data-start="145" data-end="333"><strong data-start="145" data-end="173">Giữ nguyên phần giữa kỳ:</strong><br data-start="173" data-end="176">
👉 Web hiện tại (ra/vào bằng thẻ RFID hoặc Firebase log) vẫn hoạt động cho <strong data-start="251" data-end="283">Supervisor (bảo vệ/tiếp tân)</strong> để ghi nhận thời gian nhân viên quẹt thẻ, ra/vào.</p>
<p data-start="335" data-end="373"><strong data-start="335" data-end="373">Bổ sung phần mới cho Admin &amp; User:</strong></p>
<ul data-start="374" data-end="507">
<li data-start="374" data-end="461">
<p data-start="376" data-end="461"><strong data-start="376" data-end="386">Admin:</strong> có toàn quyền thống kê, chỉnh sửa ca làm, giờ công, tăng ca, phạt muộn,...</p>
</li>
<li data-start="462" data-end="507">
<p data-start="464" data-end="507"><strong data-start="464" data-end="473">User:</strong> chỉ xem được log &amp; lương cá nhân.</p>
</li>
</ul>
<hr data-start="509" data-end="512">
<h2 data-start="514" data-end="567">🔹 Cấu trúc vai trò người dùng (Role-based access)</h2>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
Vai trò | Quyền hạn chính
-- | --
👷‍♂️ User (Nhân viên) | Xem log của bản thân (giờ vào, giờ ra, số buổi, số giờ làm, lương tạm tính).Nhận email cảnh báo khi nghỉ hoặc đi muộn nhiều.
🧍‍♂️ Supervisor (Tiếp tân/Bảo vệ) | Ghi nhận quẹt thẻ (ra/vào), thêm nhân viên mới (khi đăng ký thẻ), xem danh sách nhân viên.
👨‍💼 Admin (Quản lý) | Toàn quyền thống kê, thiết lập khung giờ làm việc, mức lương/giờ, phạt đi muộn, thưởng tăng ca, xem báo cáo theo tháng, xuất Excel/PDF.

</div></div>
<hr data-start="4010" data-end="4013">
<h2 data-start="4015" data-end="4058">🔹 Gợi ý thêm để đạt mức <strong data-start="4043" data-end="4058">A+ cải tiến</strong></h2>
<p data-start="4060" data-end="4337">✅ Thêm chức năng <strong data-start="4077" data-end="4117">xuất bảng lương tháng dạng Excel/PDF</strong><br data-start="4117" data-end="4120">
✅ <strong data-start="4122" data-end="4152">Gửi email báo cáo tổng kết</strong> cho quản lý mỗi cuối tháng<br data-start="4179" data-end="4182">
✅ <strong data-start="4184" data-end="4240">Tự động chuyển nhân viên sang trạng thái “nghỉ việc”</strong> nếu nghỉ quá số ngày cho phép<br data-start="4270" data-end="4273">
✅ <strong data-start="4275" data-end="4324">Cho phép chỉnh sửa dữ liệu chấm công thủ công</strong> (Admin only)</p>
<!--EndFragment-->
</body>
</html>