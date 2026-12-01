# LAB 4 - TRAO ĐỔI KHÓA DIFFIE–HELLMAN VÀ TCP SOCKET

- **Họ và tên:** Võ Anh Kiệt
- **MSSV:** 1150080143
- **Lớp:** 11CNPM2
- **Học phần:** An toàn và Bảo mật Hệ thống Thông tin
- **LINK Youtube:** https://youtu.be/8MAnLbhpRBs

---

## 1. Giới thiệu bài thực hành
Chương trình xây dựng ứng dụng Java Swing (Maven) kết hợp giao tiếp mạng TCP Socket và Microsoft SQL Server nhằm minh họa quy trình trao đổi khóa Diffie–Hellman (DH 2048-bit), dẫn xuất khóa phiên đối xứng (DES / AES-GCM) và lưu vết lịch sử thao tác:
- **4.1 Trao đổi khóa Diffie–Hellman (`frm_Alice`, `frm_Bob`):** Alice tạo cặp khóa DH 2048-bit (chọn tham số $p, g$), Bob sinh cặp khóa trên cùng bộ tham số $(p, g)$, trao đổi khóa công khai qua kênh tệp cục bộ (`data_lab4\A.pub`, `B.pub`), tính bí mật chung, đối chiếu dấu vân tay SHA-256 (16 ký tự HEX) và dẫn xuất khóa DES 8 byte (`A.txt`, `B.txt`).
- **4.1 Mã hóa DES với khóa chung (`frm_DESCS`):** Nạp khóa DES 8 byte (HEX) của Alice hoặc Bob để mã hóa (`DES/CBC/PKCS5Padding`) và giải mã thông điệp, hỗ trợ lưu/mở bản mã dưới dạng tệp `.txt`.
- **4.2 TCP Socket CLI (`socket_Server`, `socket_Client`, `SocketProtocol`):** Giao tiếp dòng lệnh qua cổng TCP `12345`, tự động bắt tay Diffie–Hellman khi kết nối để thiết lập khóa phiên AES 16 byte (SHA-256) và mã hóa xác thực từng bản tin bằng `AES/GCM/NoPadding`.
- **4.2 TCP Socket Swing (`frm_socket_Server`, `frm_socket_Client`, `ServerWorker`):** Giao diện đồ họa đa luồng (Server chạy nền qua `ServerWorker` không gây treo UI) cho phép kết nối, đối chiếu vân tay khóa AES, gửi/nhận thông điệp tiếng Việt có dấu (UTF-8) và hiển thị đồng thời bản mã (Ciphertext) cùng bản rõ (Plaintext).
- **Quản lý kết nối & Lịch sử (`frm_KetNoiSQL`, `frm_LichSu`):** Kết nối JDBC tới SQL Server và ghi nhận nhật ký các sự kiện thao tác (`GENERATE_KEY`, `READ_B.PUB`, `MAKE_SECRET`, `SAVE_A.TXT`, `ENCRYPT`, `DECRYPT`, `START`, `CONNECT`, `SEND`, `RECEIVE`, `DISCONNECT`) vào bảng `dbo.EventHistory` (không lưu bản rõ, khóa riêng hay bí mật chung).

---

## 2. Yêu cầu môi trường
- **JDK:** 17 trở lên
- **IDE:** Apache NetBeans 20+ (Maven)
- **CSDL:** Microsoft SQL Server Express & SSMS (bật TCP/IP cổng `14333` và Mixed Mode Authentication)
- **Thư viện:** `mssql-jdbc` phiên bản `12.8.1.jre11` (tự động tải qua `pom.xml`)

---

## 3. Hướng dẫn cấu hình và chạy chương trình

### Bước 1: Khởi tạo cơ sở dữ liệu SQL Server
1. Mở **SQL Server Management Studio (SSMS)** bằng quyền quản trị (Windows Authentication).
2. Mở và thực thi tệp `01_Tao_CSDL.sql` để tạo cơ sở dữ liệu `LAB4_DHSocket` cùng bảng `dbo.EventHistory`.
3. Mở và thực thi tệp `02_Tao_User_SQL.sql` để tạo tài khoản SQL `lab4_user` (chỉ cấp quyền `SELECT`, `INSERT` trên `dbo.EventHistory`).
4. Sau khi thao tác trên ứng dụng, chạy tệp `03_Kiem_Tra.sql` để kiểm tra danh sách bản ghi mới nhất và tổng số sự kiện đã lưu.

### Bước 2: Chạy ứng dụng Java Swing (NetBeans)
1. Mở project Maven `LAB4_DHSocket` tại thư mục `D:\VoAnhKiet_1150080143_Lab4\LAB4_DHSocket` (hoặc `C:\BaoMat\LAB4_DHSocket`) trong Apache NetBeans.
2. Nhấp chuột phải vào project → chọn **Clean and Build** (`Shift + F11`) để Maven tải thư viện `mssql-jdbc`.
3. **Chạy Bài 4.2 chế độ dòng lệnh (CLI):** Nhấp chuột phải vào `week_04/socket_Server.java` → **Run File** (`Shift + F6`), sau đó chạy `week_04/socket_Client.java` (`Shift + F6`) để nhập và gửi thông điệp mã hóa AES-GCM qua cửa sổ Output.
4. **Chạy giao diện chính (Bài 4.1 – 4.2):** Nhấp chuột phải vào project → chọn **Run** (`F6`) để mở cửa sổ `week_04.frm_Menu`.
5. Bấm **Kết nối SQL Server**, nhập thông tin kết nối (`127.0.0.1`, port `14333`, database `LAB4_DHSocket`, user `lab4_user` và mật khẩu đã cấu hình trên máy) → bấm **Test Connection**, sau đó trải nghiệm lần lượt các chức năng `4.1` và `4.2` rồi kiểm tra nhật ký tại **Xem lịch sử**[cite: 1].