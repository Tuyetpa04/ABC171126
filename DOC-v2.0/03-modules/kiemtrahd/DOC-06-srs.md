# DOC-06 — Đặc tả Yêu cầu Phần mềm Phân hệ Cổng Tra cứu & Kiểm tra Hóa đơn (KIEMTRAHD)

| Phiên bản | Ngày | Tác giả | Trạng thái |
|-----------|------|---------|------------|
| 2.0 | 2026-11-08 | BA | Baseline Unified v2.0 |

> **Phân hệ:** `KIEMTRAHD` — Cổng Kiểm tra & Tra cứu Hóa đơn Điện tử Công khai  
> **Căn cứ mã nguồn thực tế:** `kiemtrahoadon/`, `documents/c4/03-components/kiemtra-hd-portal.md`, `service/proxy-service/`.

---

## 1. Yêu cầu Chức năng (Functional Requirements Register)

| Mã FR | Tên Chức năng | Mô tả Chi tiết | Mức ưu tiên | Trace (UC / BR) |
|:---:|---|---|:---:|:---:|
| **KTHD-FR-001** | Tra cứu Trạng thái Hóa đơn Công khai từ CQT | Tiếp nhận thông tin hóa đơn và Captcha SVG, kiểm tra dữ liệu đầu vào, gọi proxy sang Cổng Thuế để lấy trạng thái hóa đơn, trạng thái xử lý, tình trạng người nộp thuế, thông báo sai sót và hóa đơn liên quan. | Must | KTHD-UC-001<br>KTHD-BR-001, 002, 006, 007, 008 |
| **KTHD-FR-002** | Tải lên và Thẩm định Tính Toàn vẹn File XML HĐĐT | Tiếp nhận tệp XML tải lên, kiểm tra cấu trúc và tính toàn vẹn, chữ ký số và chứng thư số, mã CQT, thông tin định danh người bán và cảnh báo rủi ro người bán. | Must | KTHD-UC-002<br>KTHD-BR-003 |
| **KTHD-FR-003** | Xem Bản thể hiện HTML và In Kết quả | Hiển thị bản thể hiện HTML và kết quả thẩm định trong giao diện chia đôi (Split View); hỗ trợ in hóa đơn và in kết quả kiểm tra. | Must | KTHD-UC-003<br>KTHD-BR-004 |
| **KTHD-FR-004** | Tra cứu Trạng thái CQT và Đồng bộ Hóa đơn Nội bộ | Tiếp nhận yêu cầu tra cứu trạng thái CQT đối với hóa đơn nội bộ, so sánh với trạng thái đang lưu trữ và cập nhật, lưu lịch sử khi có sai lệch. | Should | KTHD-UC-004<br>KTHD-BR-005 |

---

## 2. Đặc tả Chi tiết Dữ liệu & Giao diện

### 2.1. KTHD-FR-001: Biểu mẫu Tra cứu Hóa đơn CQT Công khai

- **Trường nhập liệu đầu vào:**
  1. `mst` (Mã số thuế bên bán): Bắt buộc; chuỗi ký tự số gồm 10, 12 hoặc 13 chữ số.
  2. `type` (Loại hóa đơn): Bắt buộc; người dùng lựa chọn loại hóa đơn. Hệ thống kiểm tra theo KTHD-BR-002.
  3. `khhdon` (Ký hiệu hóa đơn): Bắt buộc; tối đa 6 ký tự viết hoa. Nếu đầu vào có 7 ký tự, hệ thống chuẩn hóa bằng cách cắt ký tự đầu theo KTHD-BR-002.
  4. `shdon` (Số hóa đơn): Bắt buộc; chuỗi từ 1 đến 8 chữ số.
  5. `tgtttbso` (Tổng tiền thanh toán): Nhập theo điều kiện quy định tại KTHD-BR-002.
  6. `tdlap` (Ngày lập hóa đơn): Nhập theo điều kiện quy định tại KTHD-BR-002.
  7. `captcha` (Mã kiểm tra): Bắt buộc; chuỗi ký tự hiển thị từ SVG do CQT cung cấp.

- **Xử lý của hệ thống:**
  1. Hiển thị biểu mẫu tra cứu và Captcha SVG.
  2. Tiếp nhận thông tin tra cứu do người dùng nhập.
  3. Kiểm tra các trường dữ liệu đầu vào theo KTHD-BR-002; không gửi yêu cầu nếu dữ liệu không hợp lệ.
  4. Kiểm tra Captcha theo KTHD-BR-001.
  5. Gửi yêu cầu tra cứu đến CQT thông qua proxy service.
  6. Tiếp nhận và hiển thị kết quả, gồm:
     - Trạng thái hóa đơn `tthai` theo KTHD-BR-006.
     - Trạng thái xử lý hóa đơn `ttxly` theo KTHD-BR-007.
     - Tình trạng người nộp thuế theo KTHD-BR-008.
     - Danh sách thông báo sai sót `tbssList` (nếu có).
     - Danh sách hóa đơn liên quan `relatedInvoices` (nếu có).
  7. Làm mới Captcha sau mỗi lần gửi yêu cầu tra cứu.

- **Ngoại lệ:**
  - Thông tin đầu vào thiếu hoặc không đúng định dạng: thông báo lỗi và không gửi yêu cầu tra cứu.
  - Captcha không hợp lệ: thông báo lỗi xác thực và làm mới Captcha.
  - Cách xử lý khi CQT không phản hồi hoặc dịch vụ Captcha gặp lỗi chưa được xác định trong KTHD-BR-001 và KTHD-BR-002.

### 2.2. KTHD-FR-002: Tải lên và Thẩm định Tính Toàn vẹn File XML HĐĐT

- **Đầu vào:** Tệp hóa đơn điện tử định dạng `.xml` do người dùng tải lên.

- **Dữ liệu thẩm định (`XmlData`):**

| Nhóm tiêu chí | Khóa dữ liệu (Flag) | Kiểu dữ liệu | Ý nghĩa |
|---|---|:---:|---|
| **Cấu trúc XML** | `xmlnven` | Boolean | Kết quả kiểm tra cấu trúc XML theo chuẩn dữ liệu hóa đơn điện tử. |
| | `ignone_nbcks` | Boolean | Kết quả kiểm tra tính toàn vẹn dữ liệu so với chữ ký số. |
| **Chữ ký số người bán** | `nbcks` | Object | Thông tin chữ ký số người bán được trích xuất. |
| | `nbcks.SigningBy` | String | Tên pháp nhân sở hữu chứng thư số. |
| | `nbcks.Issuer` | String | Tên tổ chức cung cấp chứng thư số. |
| | `nkhdhle` | Boolean | Kết quả kiểm tra hiệu lực chứng thư số. |
| | `nkhdtnlap` | Boolean | Kết quả kiểm tra thời điểm ký trong khoảng hiệu lực chứng thư số. |
| **Cấp mã Cơ quan Thuế** | `dcma` | Boolean | Thông tin xác định hóa đơn có mã CQT. |
| | `cqtcma` | String | Mã của Cơ quan Thuế cấp cho hóa đơn. |
| | `cqtcmatnky` | String | Mã tiếp nhận theo kỳ của CQT. |
| | `is_sco` | Boolean | Thông tin phân loại hóa đơn khởi tạo từ máy tính tiền. |
| **Định danh người nộp thuế** | `owner_match` | Boolean | Kết quả đối chiếu MST và tên người bán với dữ liệu người nộp thuế. |
| | `owner_name` | String | Tên người nộp thuế theo dữ liệu đối chiếu. |
| **Rủi ro người bán** | — | — | Kết quả kiểm tra, cảnh báo rủi ro người bán (nếu có). |

- **Xử lý của hệ thống:**
  1. Tiếp nhận tệp XML do người dùng tải lên.
  2. Phân tích cấu trúc và kiểm tra tính toàn vẹn của tệp XML.
  3. Trích xuất và kiểm tra chữ ký số người bán, thông tin chứng thư số và thời hạn hiệu lực.
  4. Kiểm tra thông tin mã CQT theo dữ liệu hóa đơn.
  5. Đối chiếu MST và tên người bán với dữ liệu người nộp thuế; ghi nhận kết quả vào `owner_match` và `owner_name`.
  6. Kiểm tra thông tin rủi ro người bán và ghi nhận cảnh báo nếu có.
  7. Tổng hợp kết quả thẩm định và chuyển dữ liệu sang KTHD-FR-003 để hiển thị.

- **Ngoại lệ:**
  - Tệp không phải XML, không đọc được hoặc không phân tích được cấu trúc: thông báo lỗi và không mở màn hình đối soát.
  - Một hoặc nhiều tiêu chí kiểm tra không đạt: ghi nhận kết quả không đạt/cảnh báo tương ứng để hiển thị tại màn hình đối soát.
  - Cách xử lý khi dịch vụ đối chiếu dữ liệu người nộp thuế không khả dụng chưa được xác định trong KTHD-BR-003.

### 2.3. KTHD-FR-003: Xem Bản thể hiện HTML và In Kết quả

- **Đầu vào:** Dữ liệu hóa đơn từ KTHD-UC-001 hoặc dữ liệu hóa đơn và kết quả thẩm định XML từ KTHD-UC-002.

- **Hiển thị giao diện Split View:**
  - **Khung bên trái:** Hiển thị bản thể hiện HTML của hóa đơn.
  - **Khung bên phải:** Hiển thị kết quả thẩm định, gồm:
    - Kết quả kiểm tra cấu trúc và tính toàn vẹn XML (nếu có).
    - Thông tin chữ ký số và chứng thư số (nếu có).
    - Kết quả đối chiếu thông tin người bán (nếu có).
    - Thông tin mã CQT (nếu có).
    - Cảnh báo rủi ro người bán (nếu có).

- **Xử lý của hệ thống:**
  1. Mở màn hình đối soát dạng Split View.
  2. Tạo và hiển thị bản thể hiện HTML của hóa đơn tại khung bên trái.
  3. Hiển thị kết quả tra cứu/thẩm định tại khung bên phải.
  4. Áp dụng giới hạn thao tác đối với khách vãng lai theo KTHD-BR-004.
  5. Khi người dùng chọn **In hóa đơn**, kích hoạt chức năng in bản thể hiện hóa đơn.
  6. Khi người dùng chọn **In kết quả kiểm tra**, tạo bản in kết quả kiểm tra.

- **Ngoại lệ:**
  - Không tạo được bản thể hiện HTML: thông báo không thể hiển thị bản thể hiện; kết quả kiểm tra vẫn được hiển thị nếu có.

### 2.4. KTHD-FR-004: Tra cứu Trạng thái CQT và Đồng bộ Hóa đơn Nội bộ

- **Đầu vào:** Yêu cầu tra cứu trạng thái CQT đối với hóa đơn đã tồn tại trong kho hóa đơn nội bộ; người dùng đã đăng nhập và có quyền truy cập hóa đơn.

- **Xử lý của hệ thống:**
  1. Tiếp nhận yêu cầu **Tra cứu trạng thái CQT** từ màn hình chi tiết hóa đơn nội bộ.
  2. Kiểm tra phiên đăng nhập và quyền truy cập hóa đơn.
  3. Chuẩn bị thông tin hóa đơn và Captcha phục vụ tra cứu.
  4. Tiếp nhận Captcha do người dùng cung cấp và kiểm tra dữ liệu đầu vào.
  5. Gửi yêu cầu tra cứu trạng thái hóa đơn đến CQT thông qua proxy service.
  6. Tiếp nhận trạng thái hóa đơn từ CQT (`result.tthai`) và so sánh với trạng thái đang lưu trong kho hóa đơn nội bộ (`invoiceInfo.tthai`).
  7. Nếu trạng thái khác nhau, cập nhật trạng thái mới vào dữ liệu hóa đơn (`patchTthai`) và lưu vết lịch sử kiểm tra theo KTHD-BR-005.
  8. Nếu trạng thái không thay đổi, giữ nguyên dữ liệu hóa đơn.
  9. Thông báo kết quả tra cứu và tình trạng cập nhật cho người dùng.

- **Ngoại lệ:**
  - Trường hợp trạng thái CQT không thay đổi: không cập nhật trạng thái hóa đơn.
  - Cách xử lý khi CQT không phản hồi hoặc yêu cầu tra cứu thất bại chưa được xác định trong KTHD-BR-005.
