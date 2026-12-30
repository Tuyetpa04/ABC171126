# DOC-05 — Ca sử dụng Phân hệ Cổng Tra cứu & Kiểm tra Hóa đơn (KIEMTRAHD)

| **Phiên bản** | **Ngày** | **Tác giả** | **Trạng thái** |
| ------------- | ---------- | ----------- | -------------- |
| 2.0 | 2026-11-08 | BA | Baseline Unified v2.0 |

> **Phân hệ:** `KIEMTRAHD` — Cổng Kiểm tra & Tra cứu Hóa đơn Điện tử Công khai  
> **Căn cứ tài liệu & mã nguồn:** `kiemtrahoadon/`, `documents/c4/03-components/kiemtra-hd-portal.md`.

---

## 0. Tác nhân

| Actor ID | Tên | Vai trò trên KIEMTRAHD |
| -------- | --- | ---------------------- |
| **ACT-001** | Kế toán viên | Tra cứu hóa đơn công khai và thực hiện tra cứu trạng thái CQT đối với hóa đơn nội bộ. |
| **ACT-007** | Khách vãng lai | Tra cứu hóa đơn công khai và tải XML để kiểm tra; không cần đăng nhập mSMI. |

Nguồn mã actor: DOC-02.

---

## 1. Danh sách Ca sử dụng (Use Cases Register)

| **UC ID** | **Tên** | **Actor chính** | **Priority** | **Trace (BR/FR)** |
| -------- | ------- | --------------- | ------------ | ----------------- |
| **KTHD-UC-001** | Tra cứu trạng thái hóa đơn công khai từ CQT | ACT-001; ACT-007 | Must | KTHD-BR-001, BR-002, BR-006, BR-007, BR-008; KTHD-FR-001 |
| **KTHD-UC-002** | Tải lên và thẩm định tính toàn vẹn file XML | ACT-001; ACT-007 | Must | KTHD-BR-003; KTHD-FR-002 |
| **KTHD-UC-003** | Xem bản thể hiện HTML và in kết quả | ACT-001; ACT-007 | Must | KTHD-BR-004; KTHD-FR-003 |
| **KTHD-UC-004** | Tra cứu trạng thái CQT và đồng bộ hóa đơn nội bộ | ACT-001 | Should | KTHD-BR-005; KTHD-FR-004 |

---

## 2. Đặc tả Chi tiết Ca sử dụng

### 3.1. KTHD-UC-001: Tra cứu Trạng thái Hóa đơn Công khai từ Cơ quan Thuế

- **Actor:** ACT-001; ACT-007.
- **Preconditions:** Người dùng có thông tin về hóa đơn cần tra cứu, tối thiểu gồm MST người bán, ký hiệu hóa đơn và số hóa đơn.
- **Main Flow:**
  1. Người dùng truy cập Cổng tra cứu công khai `kiemtrahoadon.vn`.
  2. Hệ thống hiển thị biểu mẫu tra cứu và mã Captcha do Cổng Cơ quan Thuế cung cấp.
  3. Người dùng nhập MST người bán, loại hóa đơn, ký hiệu hóa đơn, số hóa đơn và thông tin bổ sung theo loại hóa đơn. Danh mục loại hóa đơn gồm Mẫu 1, Mẫu 2, Mẫu 3, Mẫu 4, Mẫu 5, Mẫu 6, Mẫu 06_01, Mẫu 06_02, Mẫu 7, Mẫu 8 và Mẫu 9 theo KTHD-BR-002.
  4. Người dùng nhập mã Captcha.
  5. Người dùng chọn **Tìm kiếm**.
  6. Hệ thống kiểm tra thông tin đầu vào theo KTHD-BR-002 và gửi yêu cầu tra cứu đến CQT.
  7. Hệ thống hiển thị kết quả tra cứu, gồm trạng thái hóa đơn, trạng thái xử lý hóa đơn, tình trạng người nộp thuế theo các mã 00–07, 09 và 10 (không có mã 08), thông báo sai sót và hóa đơn liên quan (nếu có).
  8. Hệ thống làm mới Captcha để chuẩn bị cho lượt tra cứu tiếp theo.
- **Alternative Flow:**
  - **AF-01 — Làm mới Captcha:** Người dùng yêu cầu đổi Captcha; hệ thống hiển thị Captcha mới và giữ nguyên các thông tin đã nhập.
  - **AF-02 — Tra cứu Mẫu 6:** Khi người dùng chọn Mẫu 6, hệ thống ẩn trường Tổng tiền thanh toán và hiển thị trường Ngày lập hóa đơn bắt buộc.
- **Exceptions:**
  - **EX-01 — Captcha không hợp lệ:** Hệ thống thông báo mã xác thực không chính xác, làm mới Captcha và giữ nguyên các thông tin đã nhập.
  - **EX-02 — Không tìm thấy hóa đơn:** Hệ thống thông báo không tìm thấy hóa đơn khớp với thông tin tra cứu.
  - **EX-03 — Thông tin đầu vào không hợp lệ:** Hệ thống thông báo trường thông tin thiếu hoặc không đúng định dạng; không gửi yêu cầu tra cứu.
- **Postconditions:** Nếu tra cứu thành công, kết quả từ CQT được hiển thị cho người dùng; thao tác tra cứu công khai không lưu hóa đơn vào kho dữ liệu doanh nghiệp.

### 3.2. KTHD-UC-002: Tải lên và Thẩm định Tính Toàn vẹn File XML Hóa đơn

- **Actor:** ACT-001; ACT-007.
- **Preconditions:** Người dùng có tệp hóa đơn điện tử định dạng `.xml`.
- **Main Flow:**
  1. Người dùng truy cập khu vực **Kiểm tra hóa đơn bằng tệp XML**.
  2. Người dùng kéo-thả hoặc chọn tệp XML từ thiết bị.
  3. Hệ thống tiếp nhận tệp và kiểm tra theo KTHD-BR-003.
  4. Hệ thống kiểm tra cấu trúc XML và tính nguyên vẹn của tệp.
  5. Hệ thống kiểm tra chữ ký số người bán và thời hạn hiệu lực của chứng thư số.
  6. Hệ thống kiểm tra thông tin mã CQT cấp theo loại hóa đơn.
  7. Hệ thống đối chiếu MST và tên người bán với dữ liệu người nộp thuế.
  8. Hệ thống kiểm tra thông tin rủi ro của người bán.
  9. Hệ thống thông báo hoàn tất kiểm tra và mở màn hình đối soát theo KTHD-UC-003.
- **Alternative Flow:**
  - **AF-01 — Chữ ký số hoặc chứng thư số không hợp lệ:** Hệ thống ghi nhận kết quả kiểm tra tương ứng và hiển thị cảnh báo trong màn hình đối soát.
  - **AF-02 — Tải tệp XML khác:** Người dùng chọn một tệp XML khác; hệ thống tiếp nhận và thực hiện kiểm tra tệp được chọn.
- **Exceptions:**
  - **EX-01 — Tệp không phải XML hoặc cấu trúc XML không đọc được:** Hệ thống thông báo tệp không đúng định dạng hoặc không thể phân tích; không mở màn hình đối soát.
- **Postconditions:** Kết quả thẩm định tệp XML được hiển thị tại màn hình đối soát để người dùng xem và in.

### 3.3. KTHD-UC-003: Xem Bản thể hiện HTML và In Kết quả

- **Actor:** ACT-001; ACT-007.
- **Preconditions:** Người dùng truy cập cổng công khai, không có phiên đăng nhập nội bộ (`me = null`) và đã có dữ liệu hóa đơn từ thao tác tra cứu công khai tại KTHD-UC-001 hoặc kết quả kiểm tra XML tại KTHD-UC-002.
- **Main Flow:**
  1. Hệ thống mở màn hình đối soát dạng Split View theo KTHD-BR-004.
  2. Hệ thống hiển thị bản thể hiện HTML của hóa đơn ở khung bên trái.
  3. Hệ thống hiển thị kết quả kiểm tra ở khung bên phải, gồm thông tin chữ ký số, trạng thái mã CQT và cảnh báo rủi ro người nộp thuế (nếu có).
  4. Người dùng chọn **In hóa đơn** nếu muốn in bản thể hiện hóa đơn.
  5. Hệ thống kích hoạt hộp thoại in của trình duyệt.
  6. Người dùng chọn **In kết quả kiểm tra** nếu muốn in kết quả thẩm định.
  7. Hệ thống tạo bản in kết quả kiểm tra.
- **Alternative Flow:**
  - **AF-01 — Người dùng là khách vãng lai:** Hệ thống chỉ cho phép xem bản thể hiện, xem kết quả kiểm tra, in hóa đơn và in kết quả kiểm tra; ẩn các thao tác nội bộ như tải XML gốc, thêm ghi chú và gắn nhãn.
- **Exceptions:**
  - **EX-01 — Không tạo được bản thể hiện HTML:** Hệ thống thông báo không thể hiển thị bản thể hiện hóa đơn; kết quả kiểm tra vẫn được hiển thị nếu có.
- **Postconditions:** Người dùng xem hoặc in được bản thể hiện hóa đơn và/hoặc kết quả kiểm tra; các thao tác xem và in không làm thay đổi dữ liệu hóa đơn.

### 3.4. KTHD-UC-004: Tra cứu Trạng thái CQT và Đồng bộ Hóa đơn Nội bộ

- **Actor:** ACT-001.
- **Preconditions:** Hóa đơn đã tồn tại trong kho hóa đơn nội bộ; người dùng đã đăng nhập và có quyền truy cập hóa đơn.
- **Main Flow:**
  1. Người dùng mở màn hình chi tiết hóa đơn trong kho lưu trữ mSMI.
  2. Người dùng chọn thao tác **Tra cứu trạng thái CQT**.
  3. Hệ thống mở hộp thoại tra cứu và điền sẵn thông tin hóa đơn cần tra cứu.
  4. Hệ thống hiển thị Captcha.
  5. Người dùng nhập Captcha và xác nhận tra cứu.
  6. Hệ thống gửi yêu cầu tra cứu trạng thái hóa đơn đến CQT.
  7. Hệ thống so sánh trạng thái nhận được từ CQT với trạng thái hiện tại của hóa đơn trong kho nội bộ.
  8. Nếu trạng thái khác nhau, hệ thống cập nhật trạng thái hóa đơn theo kết quả CQT và lưu vết lịch sử kiểm tra.
  9. Hệ thống thông báo kết quả tra cứu và tình trạng cập nhật.
- **Alternative Flow:**
  - **AF-01 — Trạng thái không thay đổi:** Nếu trạng thái CQT trùng với trạng thái đang lưu trữ, hệ thống thông báo trạng thái không thay đổi và không cập nhật hóa đơn.
- **Exceptions:**
  - Các trường hợp CQT không trả lời, không tìm thấy hóa đơn hoặc cập nhật trạng thái thất bại chưa được xác định trong KTHD-BR-005.
- **Postconditions:** Nếu trạng thái CQT khác trạng thái đang lưu trữ, trạng thái hóa đơn được cập nhật và lưu vết lịch sử kiểm tra; nếu trạng thái không thay đổi thì dữ liệu hóa đơn được giữ nguyên.
