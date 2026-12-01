# LAB 4: Trao Đổi Khóa Diffie–Hellman và TCP Socket

Học phần: **An Toàn và Bảo Mật Thông Tin**

## Nội dung thực hành
Project Java Maven (`LAB4_DHSocket`, package `week_04`, JDK 17+) triển khai giao thức trao đổi khóa Diffie–Hellman, mã hóa DES / AES-GCM qua TCP Socket và lưu nhật ký thao tác vào Microsoft SQL Server:

1. **Bài 4.1 – Giao thức Diffie–Hellman (Alice – Bob – DESCS)**:
   - `CryptoUtil`, `LocalExchange`, `FileTextIO`: sinh cặp khóa DH 2048-bit, trao đổi khóa công khai (`A.pub`, `B.pub`), tính bí mật chung, đối chiếu vân tay SHA-256 và dẫn xuất khóa DES 8 byte (`A.txt`, `B.txt`).
   - `frm_Alice`, `frm_Bob`, `frm_DESCS`: giao diện thực hiện trao đổi khóa và mã hóa/giải mã DES-CBC bằng khóa chung.
2. **Bài 4.2 – Diffie–Hellman với TCP Socket**:
   - `SocketProtocol`, `ServerWorker`: bắt tay Diffie–Hellman trên kênh TCP (mặc định cổng `12345`), dẫn xuất khóa phiên AES 16 byte và mã hóa từng bản tin bằng `AES/GCM/NoPadding`.
   - `socket_Server`, `socket_Client`: phiên bản chạy dòng lệnh (CLI).
   - `frm_socket_Server`, `frm_socket_Client`: phiên bản giao diện Swing (server chạy nền qua `ServerWorker`).
3. **Kết nối & Nhật ký SQL Server**:
   - `DbConfig`, `HistoryDao`, `frm_KetNoiSQL`, `frm_LichSu` và giao diện chính `frm_Menu` (chỉ lưu sự kiện thao tác vào bảng `dbo.EventHistory`, không lưu plaintext, private key hay shared secret).

## Cấu trúc thư mục
- `LAB4_DHSocket/`: Project Maven (`pom.xml`, `src/main/java/week_04/`, `03_SQL_SERVER/`).

## Hướng dẫn chạy nhanh
```bash
cd LAB4_DHSocket
mvn compile
```
Hoặc mở project `LAB4_DHSocket` trong NetBeans / VS Code và chạy lớp chính `week_04.frm_Menu` (hoặc `week_04.socket_Server` / `week_04.socket_Client` cho chế độ CLI).
