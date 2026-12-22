# DOC-04 — Quy tắc Nghiệp vụ Phân hệ Kết nối Cơ quan Thuế (TAXACC)

| Phiên bản | Ngày | Tác giả | Trạng thái |
|-----------|------|---------|------------|
| 2.0 | 2026-11-08 | BA | Baseline Unified v2.0 |

> **Phân hệ:** `TAXACC` — Kết nối Cơ quan Thuế & Đồng bộ HĐĐT  
> **Căn cứ tài liệu gốc:** `[mSMI] API Đăng ký, cập nhật tài khoản Thuế.docx`, `mSMI - Tài liệu HDSD...docx` (Mục 10), `mSMI - Tài liệu thiết kế CSDL.docx` (`externalaccounts`, `externalaccountsyncs`).  
> **Căn cứ mã nguồn thực tế:** `backend/service_crawl_invoices/`, `backend/routes/accounts/`, `backend/models/externalaccount.js`.

---

## 1. Danh mục Quy tắc Nghiệp vụ (Business Rules Register)

| ID | Tên Quy tắc | Mô tả Tóm tắt Rule | Loại Rule | Mức ưu tiên | Trace (UC / FR) |
|:---:|---|---|:---:|:---:|:---:|
| **TAXACC-BR-001** | Bảng Mã lỗi Đăng nhập CQT | Quá trình xác thực với Cổng HĐĐT Tổng cục Thuế bắt buộc phân loại phản hồi theo bảng mã lỗi chuẩn (`00` đến `07`) để hiển thị thông báo chính xác cho người dùng. | Validation | Must | TAXACC-UC-001<br>TAXACC-FR-001 |
| **TAXACC-BR-002** | Mã hóa Mật khẩu Tài khoản Thuế | Mật khẩu tài khoản Thuế của doanh nghiệp bắt buộc phải được mã hóa đối xứng AES-256-CBC trước khi lưu vào CSDL; chỉ giải mã trong RAM khi gửi request đăng nhập sang CQT. | Security / Crypto | Must | TAXACC-UC-001<br>TAXACC-FR-001 |




---

## 2. Chi tiết Quy tắc Nghiệp vụ (Detailed Business Rules Specification)

### 2.1. TAXACC-BR-001: Bảng Mã lỗi Đăng nhập CQT
Quá trình xác thực thông tin tài khoản thuế trên Cổng Dịch vụ Hóa đơn điện tử của Tổng cục Thuế bắt buộc chuẩn hóa theo bảng mã lỗi:

| Mã lỗi (`errorCode`) | Thông điệp nghiệp vụ hiển thị (`message`) | Hướng xử lý kỹ thuật & Hướng dẫn người dùng |
|:---:|---|---|
| `00` | Thành công | Lưu thông tin tài khoản vào bảng `externalaccounts`, kích hoạt cơ chế đồng bộ tự động. |
| `01` | Bạn chưa nhập đủ thông tin username/password | Bắt buộc điền đầy đủ cả Mã số thuế và Mật khẩu trên biểu mẫu. |
| `02` | Username không đúng định dạng mã số thuế | Kiểm tra định dạng MST: 10 chữ số (doanh nghiệp) hoặc 13 chữ số có gạch nối `-` (chi nhánh). |
| `03` | Mật khẩu phải bao gồm chữ hoa, chữ thường, chữ số, ký tự đặc biệt | Yêu cầu người dùng kiểm tra lại quy chuẩn mật khẩu theo chính sách của Tổng cục Thuế. |
| `04` | Không lấy được captcha từ CQT | Tự động thử lại kết nối 3 lần qua Proxy IP khác hoặc thông báo kiểm tra đường truyền CQT. |
| `05` | Trang web của CQT gián đoạn, vui lòng thử lại sau | Cổng Thuế bảo trì hoặc quá tải; lưu trạng thái tạm dừng và lập lịch thử lại sau 15 phút. |
| `06` | Không xác thực được Captcha, vui lòng thử lại | Tự động lấy lại Captcha SVG/hình ảnh mới và gửi lại cho module OCR/giải mã. |
| `07` | Tên đăng nhập hoặc mật khẩu không đúng | Thông báo người dùng kiểm tra đăng nhập trực tiếp trên trang `hoadondientu.gdt.gov.vn`. |

---

### 2.2. TAXACC-BR-002: Mã hóa Mật khẩu Tài khoản Thuế (AES-256-CBC)
* **Statement**: Mật khẩu tài khoản Thuế của người dùng là thông tin nhạy cảm cấp độ tối mật, bắt buộc phải được mã hóa trước khi ghi vào CSDL và tuyệt đối không bao giờ xuất hiện ở dạng plain text trong nhật ký hệ thống.
* **Condition**: Kích hoạt khi người dùng tạo mới tài khoản thuế (`POST /external-accounts`) hoặc cập nhật mật khẩu (`PUT /external-accounts/:id`).
* **Action / Algorithm**:
  1. Sinh ngẫu nhiên Vector khởi tạo `iv` (16 bytes) cho mỗi lần mã hóa.
  2. Áp dụng thuật toán mã hóa đối xứng `AES-256-CBC` kết hợp với khóa bí mật ứng dụng (`APP_SECRET_KEY`) cấu hình trong biến môi trường máy chủ.
  3. Lưu chuỗi mật mã hóa (`encryptedPassword`) và chuỗi `iv` vào bảng `externalaccounts`.
  4. Khi Worker cào hóa đơn cần gửi yêu cầu đăng nhập sang CQT:
     - Đọc dữ liệu từ DB, giải mã trong RAM.
     - Sử dụng mật khẩu trong bộ nhớ đệm để gửi payload đăng nhập lấy Token JWT từ CQT.
     - Sau khi nhận Token hoặc gặp lỗi, lập tức xóa biến plain text khỏi bộ nhớ RAM để chống rò rỉ (Garbage Collection).
  5. Cấm tuyệt đối việc in log mật khẩu (`console.log`, log file, Winston logger) ở bất kỳ tầng nào.
* **Schema / Fields**: `externalaccounts.password` (chuỗi hex/base64 mã hóa), `externalaccounts.iv`.

---
