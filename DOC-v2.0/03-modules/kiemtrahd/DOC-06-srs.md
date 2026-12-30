# DOC-06 — Đặc tả Yêu cầu Phần mềm Phân hệ Cổng Tra cứu & Kiểm tra Hóa đơn (KIEMTRAHD)

| **Phiên bản** | **Ngày** | **Tác giả** | **Trạng thái** |
| ------------- | -------- | ----------- | -------------- |
| 2.0 | 2026-11-08 | BA | Baseline Unified v2.0 |

> **Phân hệ:** `KIEMTRAHD` — Cổng Kiểm tra & Tra cứu Hóa đơn Điện tử Công khai  
> **Căn cứ mã nguồn thực tế:** `kiemtrahoadon/`, `documents/c4/03-components/kiemtra-hd-portal.md`, `service/proxy-service/`.

---

## 1. Yêu cầu Chức năng (Functional Requirements Register)

| FR ID | Tên Yêu cầu | Mô tả Chi tiết | Mức ưu tiên | Source (UC / BR) |
|:---:|---|---|:---:|:---:|
| **KTHD-FR-001** | Tra cứu Trạng thái Hóa đơn Công khai từ CQT | Tiếp nhận thông tin hóa đơn và Captcha SVG, kiểm tra dữ liệu đầu vào, gọi proxy sang Cổng Thuế để lấy trạng thái hóa đơn, trạng thái xử lý, tình trạng người nộp thuế, thông báo sai sót và hóa đơn liên quan. | Must | KTHD-UC-001; KTHD-BR-001, 002, 006, 007, 008 |
| **KTHD-FR-002** | Tải lên và Thẩm định Tính Toàn vẹn File XML HĐĐT | Tiếp nhận tệp XML tải lên, kiểm tra cấu trúc và tính toàn vẹn, chữ ký số và chứng thư số, mã CQT, thông tin định danh người bán và cảnh báo rủi ro người bán. | Must | KTHD-UC-002; KTHD-BR-003 |
| **KTHD-FR-003** | Xem Bản thể hiện HTML và In Kết quả | Hiển thị bản thể hiện HTML và kết quả thẩm định trong giao diện chia đôi (Split View); hỗ trợ in hóa đơn và in kết quả kiểm tra. | Must | KTHD-UC-003; KTHD-BR-004 |
| **KTHD-FR-004** | Tra cứu Trạng thái CQT và Đồng bộ Hóa đơn Nội bộ | Tiếp nhận yêu cầu tra cứu trạng thái CQT đối với hóa đơn nội bộ, so sánh với trạng thái đang lưu trữ và cập nhật, lưu lịch sử khi có sai lệch. | Should | KTHD-UC-004; KTHD-BR-005 |

---

## 2. Đặc tả Chi tiết Yêu cầu Chức năng

### 2.1. KTHD-FR-001: Tra cứu Trạng thái Hóa đơn Công khai từ CQT

- **Mục tiêu:** Cho phép tra cứu trạng thái hóa đơn công khai từ CQT thông qua thông tin hóa đơn và Captcha; hiển thị trạng thái hóa đơn, trạng thái xử lý, tình trạng người nộp thuế và thông tin liên quan nếu có.
- **Đầu vào:**
  1. `mst` (Mã số thuế bên bán): Bắt buộc; chuỗi ký tự số gồm 10, 12 hoặc 13 chữ số.
  2. `type` (Loại hóa đơn): Bắt buộc; người dùng lựa chọn loại hóa đơn. Hệ thống kiểm tra theo KTHD-BR-002.
  3. `khhdon` (Ký hiệu hóa đơn): Bắt buộc; tối đa 6 ký tự viết hoa. Nếu đầu vào có 7 ký tự, hệ thống chuẩn hóa bằng cách cắt ký tự đầu theo KTHD-BR-002.
  4. `shdon` (Số hóa đơn): Bắt buộc; chuỗi từ 1 đến 8 chữ số.
  5. `tgtttbso` (Tổng tiền thanh toán): Nhập theo điều kiện quy định tại KTHD-BR-002.
  6. `captcha` (Mã kiểm tra): Bắt buộc; chuỗi ký tự hiển thị từ SVG do CQT cung cấp.
- **Xử lý:**
  1. Hệ thống hiển thị biểu mẫu tra cứu và Captcha SVG.
  2. Hệ thống tiếp nhận thông tin tra cứu do người dùng nhập.
  3. Hệ thống kiểm tra các trường dữ liệu đầu vào theo KTHD-BR-002; nếu thông tin thiếu hoặc không đúng định dạng, thông báo lỗi và không gửi yêu cầu tra cứu.
  4. Hệ thống kiểm tra Captcha theo KTHD-BR-001. Nếu Captcha không hợp lệ, thông báo lỗi xác thực và làm mới Captcha.
  5. Nếu dữ liệu đầu vào và Captcha hợp lệ, hệ thống gửi yêu cầu tra cứu đến CQT thông qua proxy service.
  6. Hệ thống tiếp nhận và hiển thị kết quả, gồm:
     - Trạng thái hóa đơn `tthai` theo KTHD-BR-006.
     - Trạng thái xử lý hóa đơn `ttxly` theo KTHD-BR-007.
     - Tình trạng người nộp thuế theo KTHD-BR-008.
     - Danh sách thông báo sai sót `tbssList` (nếu có).
     - Danh sách hóa đơn liên quan `relatedInvoices` (nếu có).
  7. Hệ thống làm mới Captcha sau mỗi lần gửi yêu cầu tra cứu.
  8. Cách xử lý khi CQT không phản hồi hoặc dịch vụ Captcha gặp lỗi chưa được xác định trong KTHD-BR-001 và KTHD-BR-002.
- **Đầu ra:** Kết quả tra cứu gồm trạng thái hóa đơn, trạng thái xử lý, tình trạng người nộp thuế, danh sách thông báo sai sót và hóa đơn liên quan (nếu có); hoặc thông báo lỗi dữ liệu/Captcha.

### 2.2. KTHD-FR-002: Tải lên và Thẩm định Tính Toàn vẹn File XML HĐĐT

- **Mục tiêu:** Cho phép người dùng tải lên tệp XML hóa đơn điện tử để hệ thống thẩm định cấu trúc, tính toàn vẹn, chữ ký số, chứng thư số, mã CQT, thông tin định danh và rủi ro người bán.

- **Đầu vào:**
  - Tệp hóa đơn điện tử định dạng `.xml` do người dùng tải lên.

- **Xử lý:**
  1. Hệ thống tiếp nhận tệp XML do người dùng tải lên.
  2. Hệ thống kiểm tra tệp. Nếu tệp không phải XML, không đọc được hoặc không phân tích được cấu trúc, hệ thống thông báo lỗi và dừng xử lý thẩm định.
  3. Hệ thống phân tích cấu trúc XML và kiểm tra tính toàn vẹn dữ liệu:
     - `xmlnven = true`: cấu trúc XML hợp lệ; `xmlnven = false`: cấu trúc XML không hợp lệ.
     - `ignone_nbcks = false`: dữ liệu không bị can thiệp, chỉnh sửa sau khi ký số và khớp với chữ ký số; `ignone_nbcks = true`: dữ liệu không đáp ứng điều kiện toàn vẹn/chữ ký số.
  4. Hệ thống trích xuất thông tin chữ ký số người bán tại `nbcks`, gồm:
     - `SigningBy`: tên đơn vị sở hữu chứng thư số.
     - `Issuer`: tổ chức cung cấp dịch vụ chứng thực chữ ký số.
     - `nkhdhle = true`: chứng thư số hợp lệ tại thời điểm ký; `nkhdhle = false`: chứng thư số không hợp lệ.
     - `nkhdtnlap = true`: thời điểm ký nằm trong thời hạn hiệu lực của chứng thư số; `nkhdtnlap = false`: thời điểm ký nằm ngoài thời hạn hiệu lực.
  5. Hệ thống kiểm tra thông tin mã CQT:
     - `dcma = true`: hóa đơn có mã CQT; `dcma = false`: hóa đơn không có mã CQT.
     - `cqtcma`: mã CQT cấp cho hóa đơn.
     - `cqtcmatnky`: mã tiếp nhận của CQT theo kỳ.
     - `is_sco`: thông tin phân loại hóa đơn khởi tạo từ máy tính tiền.
     - Đối với hóa đơn thuộc trường hợp phải có mã CQT, hệ thống kiểm tra thông tin mã CQT và ghi nhận cảnh báo nếu thiếu mã.
  6. Hệ thống đối soát MST và tên người bán với dữ liệu người nộp thuế:
     - `owner_match = true`: MST và tên người bán khớp dữ liệu đối soát; `owner_match = false`: thông tin không khớp.
     - `owner_name`: tên người nộp thuế theo dữ liệu đối soát.
     - Khi thông tin không khớp, hệ thống ghi nhận cảnh báo tương ứng.
  7. Hệ thống kiểm tra thông tin rủi ro người bán và ghi nhận cảnh báo nếu người bán thuộc diện rủi ro cao về thuế, ngừng hoạt động nhưng chưa hoàn thành thủ tục đóng MST hoặc có thông tin bỏ trốn.
  8. Hệ thống ghi nhận dữ liệu thẩm định `XmlData` theo từng tiêu chí, bao gồm các trường sau:

| Nhóm tiêu chí | Khóa dữ liệu | Kiểu dữ liệu | Ý nghĩa |
|---|---|:---:|---|
| **Cấu trúc XML** | `xmlnven` | Boolean | `true`: cấu trúc XML hợp lệ; `false`: cấu trúc XML không hợp lệ. |
| | `ignone_nbcks` | Boolean | `false`: dữ liệu toàn vẹn, khớp chữ ký số; `true`: dữ liệu không đáp ứng điều kiện toàn vẹn/chữ ký số. |
| **Chữ ký số người bán** | `nbcks` | Object | Thông tin chữ ký số người bán được trích xuất. |
| | `nbcks.SigningBy` | String | Tên đơn vị sở hữu chứng thư số. |
| | `nbcks.Issuer` | String | Tên tổ chức cung cấp dịch vụ chứng thực chữ ký số. |
| | `nkhdhle` | Boolean | `true`: chứng thư số hợp lệ tại thời điểm ký; `false`: không hợp lệ. |
| | `nkhdtnlap` | Boolean | `true`: thời điểm ký nằm trong thời hạn hiệu lực; `false`: nằm ngoài thời hạn hiệu lực. |
| **Cấp mã Cơ quan Thuế** | `dcma` | Boolean | `true`: hóa đơn có mã CQT; `false`: hóa đơn không có mã CQT. |
| | `cqtcma` | String | Mã CQT cấp cho hóa đơn. |
| | `cqtcmatnky` | String | Mã tiếp nhận của CQT theo kỳ. |
| | `is_sco` | Boolean | Thông tin phân loại hóa đơn khởi tạo từ máy tính tiền. |
| **Định danh người nộp thuế** | `owner_match` | Boolean | `true`: MST và tên người bán khớp; `false`: thông tin không khớp. |
| | `owner_name` | String | Tên người nộp thuế theo dữ liệu đối soát. |
| **Rủi ro người bán** | — | — | Kết quả kiểm tra và cảnh báo rủi ro người bán (nếu có). |

  9. Nếu một hoặc nhiều tiêu chí kiểm tra không đạt, hệ thống ghi nhận kết quả không đạt hoặc cảnh báo tương ứng. Các trường thông tin trích xuất và đối soát không mặc nhiên được xem là lỗi chỉ vì có giá trị.
  10. Hệ thống tổng hợp kết quả thẩm định và chuyển dữ liệu sang KTHD-FR-003 để hiển thị.
  11. Cách xử lý khi dịch vụ đối soát dữ liệu người nộp thuế không khả dụng chưa được xác định trong KTHD-BR-003.

- **Đầu ra:**
  - Dữ liệu thẩm định `XmlData`, gồm kết quả kiểm tra cấu trúc, tính toàn vẹn, chữ ký số, chứng thư số, mã CQT, định danh người nộp thuế và cảnh báo rủi ro người bán.
  - Kết quả không đạt hoặc cảnh báo tương ứng theo từng tiêu chí để chuyển sang KTHD-FR-003 hiển thị.
  - Thông báo lỗi nếu tệp không hợp lệ hoặc không thể phân tích.

### 2.3. KTHD-FR-003: Xem Bản thể hiện HTML và In Kết quả

- **Mục tiêu:** Hiển thị bản thể hiện HTML của hóa đơn và kết quả tra cứu/thẩm định trong giao diện Split View; hỗ trợ in hóa đơn và in kết quả kiểm tra.
- **Đầu vào:**
  - Dữ liệu hóa đơn từ KTHD-UC-001 hoặc dữ liệu hóa đơn và kết quả thẩm định XML từ KTHD-UC-002.
  - Kết quả hiển thị, nếu có:
    - Kết quả kiểm tra cấu trúc và tính toàn vẹn XML.
    - Thông tin chữ ký số và chứng thư số.
    - Kết quả đối chiếu thông tin người bán.
    - Thông tin mã CQT.
    - Cảnh báo rủi ro người bán.
- **Xử lý:**
  1. Hệ thống mở màn hình đối soát dạng Split View.
  2. Hệ thống tạo và hiển thị bản thể hiện HTML của hóa đơn tại khung bên trái.
  3. Hệ thống hiển thị kết quả tra cứu/thẩm định tại khung bên phải, gồm các thông tin có sẵn theo dữ liệu đầu vào.
  4. Hệ thống áp dụng giới hạn thao tác đối với khách vãng lai theo KTHD-BR-004.
  5. Khi người dùng chọn **In hóa đơn**, hệ thống kích hoạt chức năng in bản thể hiện hóa đơn.
  6. Khi người dùng chọn **In kết quả kiểm tra**, hệ thống tạo bản in kết quả kiểm tra.
  7. Nếu không tạo được bản thể hiện HTML, hệ thống thông báo không thể hiển thị bản thể hiện; kết quả kiểm tra vẫn được hiển thị nếu có.
- **Đầu ra:** Màn hình Split View hiển thị bản thể hiện HTML và kết quả tra cứu/thẩm định; bản in hóa đơn hoặc bản in kết quả kiểm tra theo thao tác người dùng; hoặc thông báo không thể hiển thị bản thể hiện.

### 2.4. KTHD-FR-004: Tra cứu Trạng thái CQT và Đồng bộ Hóa đơn Nội bộ

- **Mục tiêu:** Cho phép tra cứu trạng thái hóa đơn nội bộ trên CQT, so sánh với trạng thái đang lưu trong kho hóa đơn và cập nhật, lưu lịch sử khi có sai lệch.
- **Đầu vào:**
  - Yêu cầu tra cứu trạng thái CQT đối với hóa đơn đã tồn tại trong kho hóa đơn nội bộ.
  - Người dùng đã đăng nhập và có quyền truy cập hóa đơn.
  - Captcha do người dùng cung cấp theo yêu cầu tra cứu.
- **Xử lý:**
  1. Hệ thống tiếp nhận yêu cầu **Tra cứu trạng thái CQT** từ màn hình chi tiết hóa đơn nội bộ.
  2. Hệ thống kiểm tra phiên đăng nhập và quyền truy cập hóa đơn.
  3. Hệ thống chuẩn bị thông tin hóa đơn và Captcha phục vụ tra cứu.
  4. Hệ thống tiếp nhận Captcha do người dùng cung cấp và kiểm tra dữ liệu đầu vào.
  5. Hệ thống gửi yêu cầu tra cứu trạng thái hóa đơn đến CQT thông qua proxy service.
  6. Hệ thống tiếp nhận trạng thái hóa đơn từ CQT (`result.tthai`) và so sánh với trạng thái đang lưu trong kho hóa đơn nội bộ (`invoiceInfo.tthai`).
  7. Nếu trạng thái khác nhau, hệ thống cập nhật trạng thái mới vào dữ liệu hóa đơn (`patchTthai`) và lưu vết lịch sử kiểm tra theo KTHD-BR-005.
  8. Nếu trạng thái không thay đổi, hệ thống giữ nguyên dữ liệu hóa đơn, không cập nhật trạng thái.
  9. Hệ thống thông báo kết quả tra cứu và tình trạng cập nhật cho người dùng.
  10. Cách xử lý khi CQT không phản hồi hoặc yêu cầu tra cứu thất bại chưa được xác định trong KTHD-BR-005.
- **Đầu ra:** Kết quả tra cứu trạng thái CQT; trạng thái hóa đơn nội bộ và lịch sử kiểm tra được cập nhật nếu có sai lệch; hoặc thông báo kết quả không thay đổi/lỗi tra cứu.
