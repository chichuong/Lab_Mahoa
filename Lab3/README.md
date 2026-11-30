# LAB 3: Mã Hóa Khóa Công Khai

Học phần: **An Toàn và Bảo Mật Thông Tin**

## Nội dung thực hành
Project Java Maven (`LAB3_MaHoaKhoaCongKhai`, package `week_03`, JDK 17+) triển khai các thuật toán mật mã khóa công khai và tích hợp lưu nhật ký thao tác vào Microsoft SQL Server:

1. **Bài 3.1 – RSA (Console)**: `RSACipher`, `RSADemo` sử dụng `RSA/ECB/OAEPWithSHA-256AndMGF1Padding` (2048 / 3072 bit).
2. **Bài 3.2 – RSA (Swing GUI)**: `frm_RSA` hỗ trợ sinh cặp khóa, mã hóa và giải mã thông điệp ngắn.
3. **Bài 3.3 – ECC (ECIES)**: `ECCCipher`, `frm_ECC` sử dụng đường cong `secp256r1`, trao đổi khóa `ECDH`, dẫn xuất khóa `HKDF-SHA256` và mã hóa `AES-256-GCM`.
4. **Bài 3.4 – Hệ mã lai RSA + AES-GCM**: `RSA_AES_Cipher`, `frm_RSA_AES` mã hóa văn bản dài bằng `AES-256-GCM` và bọc khóa phiên AES bằng `RSA-2048 OAEP`, kèm chức năng sửa 1 ký tự bản mã để kiểm tra tính toàn vẹn.
5. **Bài 3.5 – Chữ ký số ECDSA**: `ECCSignature`, `frm_ECC_Signature` ký và xác minh chữ ký số `SHA256withECDSA` (`VALID` / `INVALID`).
6. **Kết nối & Nhật ký SQL Server**: `DbConfig`, `HistoryDao`, `frm_KetNoiSQL`, `frm_LichSu` và giao diện chính `frm_Menu`.

## Cấu trúc thư mục
- `02_SetupSan/LAB3_MaHoaKhoaCongKhai/`: Mã nguồn project Maven (`.java`, `.form`, `pom.xml`).
- `BaoCao_LAB3_MaHoaKhoaCongKhai.docx`: Báo cáo kết quả thực hành kèm ảnh chụp kiểm thử.

## Hướng dẫn chạy nhanh
```bash
cd 02_SetupSan/LAB3_MaHoaKhoaCongKhai
mvn compile
```
Hoặc mở project `02_SetupSan/LAB3_MaHoaKhoaCongKhai` trong NetBeans / VS Code và chạy lớp chính `week_03.frm_Menu` (hoặc `week_03.RSADemo` cho bài 3.1).
