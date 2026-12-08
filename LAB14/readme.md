# LAB 5 - HÀM BĂM – CHỨNG CHỈ SỐ – BCRYPT

- **Họ và tên:** Võ Anh Kiệt
- **MSSV:** 1150080143
- **Lớp:** 11CNPM2
- **Học phần:** An toàn và Bảo mật Hệ thống Thông tin

---

## 1. Giới thiệu bài thực hành
Chương trình xây dựng ứng dụng Java Swing (Maven) kết hợp giao tiếp với Microsoft SQL Server nhằm minh họa các kỹ thuật hàm băm mật mã, kiểm tra toàn vẹn tệp, tạo chứng chỉ X.509 tự ký và băm mật khẩu BCrypt:
- **5.1 Hàm băm MD5 (`MD5Util`, `frm_MD5`):** Băm văn bản đầu vào (UTF-8) thành chuỗi HEX 32 ký tự (128 bit) để minh họa tính một chiều, hiệu ứng tuyết lở và giá trị chuẩn (lưu ý MD5 đã bị phá, chỉ dùng cho mục đích học tập).
- **5.2 Các hàm băm SHA (`SHAUtil`, `frm_SHA`):** Tính đồng thời giá trị băm `SHA-1` (160 bit / 40 ký tự HEX), `SHA-256` (256 bit / 64 ký tự HEX) và `SHA-512` (512 bit / 128 ký tự HEX) cho văn bản đầu vào.
- **5.3 Kiểm tra tính toàn vẹn tệp tin (`FileHashUtil`, `HashUtil`, `FileTextIO`, `frm_FileHash`):** Đọc tệp theo từng khối 8 KB để tính mã băm `SHA-256`, lưu tệp băm cạnh tệp gốc (`ten_tep.sha256` theo định dạng `<64 hex> ten_tep`) và đối chiếu trạng thái `MATCH` / `MISMATCH` khi kiểm tra lại.
- **5.4 Tạo chứng chỉ X.509 (`SSLUtil`, `frm_SSL`):** Sinh cặp khóa `RSA 2048-bit`, xây dựng tên chủ thể (`CN`, `O`, `OU`, `L`, `ST`, `C`), ký tự ký bằng thuật toán `SHA256withRSA` (hạn 365 ngày), tự kiểm tra chữ ký, tính vân tay `SHA-256` và xuất định dạng PEM (`-----BEGIN CERTIFICATE-----`).
- **5.5 Băm mật khẩu bằng BCrypt (`BCryptUtil`, `UserDao`, `frm_BCrypt`):** Băm mật khẩu (tối thiểu 8 ký tự) bằng `BCrypt` với salt ngẫu nhiên và hệ số lặp `cost = 12` ($2^{12}$ vòng lặp), hỗ trợ xác minh mật khẩu cũng như đăng ký/đăng nhập lưu trữ chuỗi băm vào bảng `dbo.PasswordUsers` (không lưu mật khẩu gốc).
- **Menu chính, Kết nối & Lịch sử (`frm_Menu`, `DbConfig`, `HistoryDao`, `frm_KetNoiSQL`, `frm_LichSu`):** Điều hướng các chức năng từ `frm_Menu`, cấu hình kết nối JDBC tới SQL Server (mật khẩu chỉ giữ trong bộ nhớ khi chạy) và ghi/xem lịch sử trên `dbo.HashHistory` và `dbo.CertificateHistory`[cite: 1].

---

## 2. Yêu cầu môi trường
- **JDK:** 17 trở lên
- **IDE:** Apache NetBeans 20+ (Maven)
- **CSDL:** Microsoft SQL Server Express & SSMS (bật TCP/IP cổng `14333` và Mixed Mode Authentication)
- **Thư viện (tự động tải qua `pom.xml`):** `mssql-jdbc` (`12.8.1.jre11`), `bcprov-jdk18on` (`1.78.1`), `bcpkix-jdk18on` (`1.78.1`), `jbcrypt` (`0.4`)[cite: 1]

---

## 3. Hướng dẫn cấu hình và chạy chương trình

### Bước 1: Khởi tạo cơ sở dữ liệu SQL Server
1. Mở **SQL Server Management Studio (SSMS)** bằng quyền quản trị (Windows Authentication) và đảm bảo dịch vụ `SQLEXPRESS` đang chạy với TCP/IP bật tại cổng `14333`.
2. Mở và thực thi tệp `03_SQL_SERVER\01_TAO_CSDL.sql` để tạo cơ sở dữ liệu `LAB5_HamBam` cùng các bảng `dbo.HashHistory`, `dbo.PasswordUsers` và `dbo.CertificateHistory`.
3. Mở và thực thi tệp `02_TAO_TAI_KHOAN.sql` để tạo tài khoản SQL `lab5_user` (mật khẩu mặc định của lab: `LabUser@2026`, cấp quyền `SELECT`, `INSERT` trên các bảng tương ứng).
4. Sau khi thao tác trên ứng dụng, chạy tệp `03_KIEM_TRA.sql` để kiểm tra dữ liệu mới nhất trong `dbo.HashHistory`, `dbo.PasswordUsers` và `dbo.CertificateHistory`[cite: 1].

### Bước 2: Chạy ứng dụng Java Swing (NetBeans)
1. Mở project Maven `LAB5_HamBam` tại thư mục `C:\BaoMat\LAB5_HamBam` trong Apache NetBeans (package `week_05`).
2. Nhấp chuột phải vào project → chọn **Clean and Build** (`Shift + F11`) để Maven tải các thư viện phụ thuộc.
3. Trong quá trình xây dựng từng bài, có thể chạy thử độc lập từng form bằng **Run File** (`Shift + F6`) trên các lớp `frm_KetNoiSQL`, `frm_LichSu`, `frm_MD5`, `frm_SHA`, `frm_FileHash`, `frm_SSL`, `frm_BCrypt`.
4. **Chạy giao diện chính:** Nhấp chuột phải vào project → chọn **Run** (`F6`) để mở cửa sổ `week_05.frm_Menu` (`<exec.mainClass>week_05.frm_Menu</exec.mainClass>`).
5. Bấm **Kết nối SQL Server**, nhập thông tin kết nối (`127.0.0.1`, port `14333`, database `LAB5_HamBam`, user `lab5_user` và mật khẩu `LabUser@2026` hoặc mật khẩu đã cấu hình trên máy) → bấm **Test Connection**, sau đó trải nghiệm lần lượt các chức năng `5.1` – `5.5` và kiểm tra nhật ký tại **Xem lịch sử băm**[cite: 1].