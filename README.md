# 🖥️ HP-safe.exe — Mô phỏng hiệu ứng đồ họa GDI & Bytebeat (Bản An Toàn)

![Platform](https://shields.io)
![Language](https://shields.io)
![Safety](https://shields.io)

**HP-safe.exe** là một chương trình trình diễn nghệ thuật đồ họa Windows GDI kết hợp âm thanh điện tử 8-bit (**Bytebeat**) kéo dài đúng **5 phút**, lấy cảm hứng từ các hiệu ứng thị giác nổi tiếng của `Solaris.exe`.

> 🛡️ **CAM KẾT AN TOÀN TUYỆT ĐỐI:** 
> Đây là phiên bản mô phỏng thuần túy về mặt hình ảnh và âm thanh (`Safe Version`). Chương trình **KHÔNG** can thiệp vào hệ thống, **KHÔNG** chỉnh sửa Registry, **KHÔNG** xóa file và **KHÔNG** gây hại cho máy tính của bạn.

---

## ✨ Các hiệu ứng có trong HP-safe.exe

Chương trình tự động chuyển đổi qua **6 phân cảnh GDI** kết hợp **5 giai điệu Bytebeat** biến đổi liên tục trong vòng 300 giây:
1. **Đa giác đồng tâm đảo màu (Concentric Inverted Polygons):** Các vòng ngũ giác và lục giác xoay lồng vào nhau tạo hiệu ứng âm bản xuyên qua màn hình.
2. **Khối lập phương 3D xoay (3D Spinning Cube):** Tính toán chiếu phối cảnh 3 trục (X, Y, Z) nảy khắp màn hình kết hợp mưa tam giác.
3. **Làm tối & Vỡ hạt (Pixelate & Darken):** Thu phóng khung hình tạo hiệu ứng vỡ điểm ảnh cổ điển.
4. **Sóng Sin uốn lượn (Sine Wave Distortion):** Làm gợn sóng toàn bộ giao diện desktop theo thời gian thực.
5. **Khối vuông nhiễu loạn (Glitch Squares):** Đảo màu ngẫu nhiên từng vùng chữ nhật trên màn hình.
6. **Cao trào tổng hợp (Climax Tunnel):** Kết hợp đường hầm thu phóng, đa giác xoay và chớp màu theo nhịp nhạc.

---

## 🎮 Hướng dẫn sử dụng & Phím tắt

* **Cách chạy:** Tải file `HP-safe.exe` ở mục **[Releases](../../releases)** bên phải, mở file và bấm **Yes** ở hộp thoại xác nhận để bắt đầu.
* **Tự động kết thúc:** Chương trình sẽ tự tắt và khôi phục màn hình sạch sẽ sau đúng **5 phút**.
* **Thoát khẩn cấp bất cứ lúc nào:** Nhấn giữ phím **`ESC`** trên bàn phím trong khoảng 1 giây để dừng ngay lập tức.

*(Lưu ý: Hiệu ứng có chứa hình ảnh chớp nháy màu sắc liên tục, vui lòng cân nhắc nếu bạn nhạy cảm với ánh sáng nhấp nháy).*

---

## 🛠️ Hướng dẫn tự biên dịch từ mã nguồn (`main.cpp`)

Nếu muốn tự build file `.exe` bằng phần mềm **Code::Blocks** (MinGW GCC):
1. Tạo dự án **Console application** (C++).
2. Vào **Project > Build options... > Linker settings**, thêm 2 thư viện: `gdi32` và `winmm`.
3. Thêm `-static-libgcc -static-libstdc++ -static` vào mục *Other linker options* để đóng gói độc lập.
4. Dán mã nguồn từ file `main.cpp` và nhấn **F9** để biên dịch.
