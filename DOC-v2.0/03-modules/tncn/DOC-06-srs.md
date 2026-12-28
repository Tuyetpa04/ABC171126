# DOC-06 — Đặc tả Yêu cầu Phần mềm Phân hệ Chứng từ Khấu trừ Thuế TNCN (TNCN)

| **Phiên bản** | **Ngày** | **Tác giả** | **Trạng thái** |
| ------------- | -------- | ----------- | -------------- |
| 0.1 | 2026-12-28 | BA | Draft |

> **Phân hệ:** `TNCN` — Quản lý Chứng từ Khấu trừ Thuế Thu nhập Cá nhân Điện tử  
> **Căn cứ tài liệu:** `BRD-TNCN.md`; `FS-TNCN.md`; `DOC-05-use-cases.md`.  
> **Căn cứ pháp lý:** Nghị định 254/2026/NĐ-CP; Thông tư 91/2026/TT-BTC; Quyết định 1233/QĐ-CT ngày 27/08/2026.

---

## 1. Yêu cầu Chức năng (Functional Requirements Register)

| FR ID | Tên Yêu cầu | Mô tả Chi tiết | Mức ưu tiên | Source (UC / BR) |
|:---:|---|---|:---:|:---:|
| **TNCN-FR-001** | Tra cứu và lọc danh sách chứng từ TNCN | Hiển thị danh sách chứng từ theo tài khoản CQT; hỗ trợ lọc đa tiêu chí, phân trang/lazy load, cấu hình cột và xem tổng các chỉ tiêu tiền. | Must | TNCN-UC-001; TNCN-BR-001, 002, 003, 004 |
| **TNCN-FR-002** | Xem chi tiết chứng từ TNCN | Hiển thị bản thể hiện và thông tin chi tiết chứng từ; ưu tiên PDF đơn vị, sau đó PDF khác và HTML; hỗ trợ cập nhật PDF đơn vị. | Must | TNCN-UC-002; TNCN-BR-005, 007, 008 |
| **TNCN-FR-003** | Xem XML chứng từ TNCN | Hiển thị XML gốc ở chế độ chỉ đọc trên tab mới; gửi yêu cầu bổ sung XML khi dữ liệu chưa có trong kho. | Must | TNCN-UC-003; TNCN-BR-005, 007 |
| **TNCN-FR-004** | Tải XML/PDF chứng từ TNCN | Tải XML hoặc PDF đơn lẻ; tải hàng loạt từ 1 đến 100 chứng từ dưới dạng ZIP; xử lý và ghi nhận các dòng thiếu/không tải được. | Must | TNCN-UC-004; TNCN-BR-005, 006, 007, 008 |
| **TNCN-FR-005** | In chứng từ TNCN | Mở bản thể hiện để in một chứng từ hoặc nhiều chứng từ; in hàng loạt tối đa 100 chứng từ/lần và chỉ in dữ liệu đủ điều kiện. | Must | TNCN-UC-005; TNCN-BR-005, 006, 007 |
| **TNCN-FR-006** | Quản lý tệp đính kèm chứng từ | Cho phép thêm, xem/tải, sửa mô tả và xóa tệp đính kèm; kiểm soát định dạng, dung lượng và số lượng tệp. | Could | TNCN-UC-006; TNCN-BR-008 |
| **TNCN-FR-007** | Quản lý ghi chú nội bộ chứng từ | Cho phép tạo, cập nhật và xóa ghi chú nội bộ của từng chứng từ; mỗi chứng từ có tối đa một ghi chú, tối đa 500 ký tự. | Could | TNCN-UC-007; TNCN-BR-010 |
| **TNCN-FR-008** | Yêu cầu đồng bộ chứng từ TNCN ngay | Cho phép chọn tài khoản và khoảng ngày, kiểm tra điều kiện đồng bộ, gửi yêu cầu sang SYNC và tiếp nhận phản hồi. | Must | TNCN-UC-008; TNCN-BR-001, 009 |

---

## 2. Đặc tả Chi tiết Yêu cầu Chức năng

### 2.1. TNCN-FR-001: Tra cứu và lọc danh sách chứng từ TNCN

- **Mục tiêu:** Cho phép người dùng tra cứu danh sách chứng từ khấu trừ thuế TNCN trong Kho chứng từ theo tài khoản CQT và các điều kiện nghiệp vụ; hỗ trợ tổng hợp nhanh các chỉ tiêu tiền.
- **Đầu vào:**
  - Tài khoản CQT thuộc phạm vi người dùng được phân quyền.
  - MST/CCCD người nộp thuế; tên người nộp thuế.
  - Trạng thái chứng từ; khoảng ngày lập.
  - Kết quả đồng bộ/trạng thái tài sản: XML đã có, XML chưa có, PDF đã có, chi tiết đã có.
  - Số chứng từ và ký hiệu chứng từ.
  - Tham số phân trang, sắp xếp và cấu hình cột hiển thị.
- **Xử lý:**
  1. Người dùng truy cập màn hình Chứng từ khấu trừ thuế TNCN.
  2. Hệ thống hiển thị bộ lọc và danh sách chứng từ theo tài khoản mặc định hoặc tài khoản người dùng chọn.
  3. Người dùng chọn tài khoản CQT và nhập/chọn điều kiện tìm kiếm.
  4. Hệ thống kiểm tra điều kiện ngày; Từ ngày không được lớn hơn Đến ngày. Giá trị MST/CCCD được loại bỏ khoảng trắng đầu/cuối trước khi tìm kiếm.
  5. Hệ thống kết hợp các điều kiện lọc và truy vấn dữ liệu thuộc phạm vi tài khoản người dùng được phép truy cập.
  6. Điều kiện MST/CCCD được tìm theo dạng chứa trên cả trường MST và CCCD của người nộp thuế.
  7. Hệ thống hiển thị danh sách có phân trang/lazy load; thông tin gồm định danh người nộp thuế, mẫu số, ký hiệu, số chứng từ, ngày lập, ngày ký, tên người nộp thuế, các chỉ tiêu tiền, tiền tệ, kết quả đồng bộ, ghi chú và thao tác.
  8. Khi người dùng thực hiện tìm kiếm mới, hệ thống xóa lựa chọn dòng cũ và kết quả tổng tiền đã tính trước đó.
  9. Người dùng có thể yêu cầu xem tổng tiền; hệ thống tính tổng thu nhập chịu thuế phải khấu trừ, tổng thu nhập tính thuế và số thuế TNCN đã khấu trừ theo bộ lọc hiện tại.
  10. Người dùng có thể thay đổi trạng thái ẩn/hiện, độ rộng và thứ tự cột; cấu hình được lưu trên trình duyệt.
- **Đầu ra:** Danh sách chứng từ phù hợp điều kiện, tổng số bản ghi và tổng các chỉ tiêu tiền khi được yêu cầu; hoặc thông báo lỗi điều kiện/truy vấn.
- **Quy tắc nghiệp vụ:** TNCN-BR-001, TNCN-BR-002, TNCN-BR-003, TNCN-BR-004.

### 2.2. TNCN-FR-002: Xem chi tiết chứng từ TNCN

- **Mục tiêu:** Hiển thị bản thể hiện và các thông tin nghiệp vụ của chứng từ để người dùng kiểm tra, đối soát.
- **Đầu vào:**
  - Chứng từ được chọn từ danh sách.
  - Dữ liệu chi tiết chứng từ và các nguồn bản thể hiện hiện có.
  - Tệp PDF đơn vị do người dùng chọn để tải lên (nếu có).
- **Xử lý:**
  1. Người dùng chọn xem một chứng từ từ danh sách.
  2. Hệ thống kiểm tra dữ liệu chi tiết. Nếu dữ liệu chi tiết chưa sẵn sàng, hệ thống thực hiện luồng yêu cầu bổ sung dữ liệu; chỉ hiển thị đầy đủ chi tiết khi dữ liệu sẵn sàng.
  3. Hệ thống hiển thị thông tin đơn vị trả thu nhập, thông tin người nộp thuế và thông tin thu nhập/thuế TNCN.
  4. Hệ thống chọn bản thể hiện theo thứ tự ưu tiên: PDF đơn vị `has_pdf_don_vi` → PDF khác (CQT/hệ thống) → HTML.
  5. Người dùng có thể chuyển sang các chức năng tải xuống, in, quản lý tệp đính kèm và ghi chú.
  6. Khi người dùng tải lên PDF đơn vị hợp lệ, hệ thống cập nhật nguồn bản thể hiện ưu tiên; không xóa hoặc ghi đè PDF gốc của CQT.
- **Đầu ra:** Màn hình chi tiết với bản thể hiện theo thứ tự ưu tiên và các nhóm thông tin nghiệp vụ; hoặc thông báo trạng thái/lỗi nếu dữ liệu chi tiết chưa thể bổ sung.
- **Quy tắc nghiệp vụ:** TNCN-BR-005, TNCN-BR-007, TNCN-BR-008.

### 2.3. TNCN-FR-003: Xem XML chứng từ TNCN

- **Mục tiêu:** Cho phép người dùng xem nội dung XML gốc của chứng từ ở chế độ chỉ đọc.
- **Đầu vào:** Chứng từ được chọn và tệp XML tương ứng trong Kho chứng từ (nếu đã sẵn sàng).
- **Xử lý:**
  1. Người dùng chọn **Xem XML** tại một chứng từ.
  2. TNCN kiểm tra và truy xuất XML từ Kho chứng từ.
  3. Nếu XML đã sẵn sàng, hệ thống mở tab trình duyệt mới và hiển thị nội dung XML ở chế độ chỉ đọc; thao tác xem không tự động tải tệp về thiết bị.
  4. Nếu XML chưa có, TNCN gửi yêu cầu bổ sung XML sang SYNC và thông báo trạng thái xử lý.
  5. Khi SYNC hoàn tất và XML được ghi nhận trong Kho chứng từ, TNCN truy xuất và hiển thị XML.
  6. Nếu yêu cầu bổ sung thất bại/timeout hoặc không truy xuất được XML, hệ thống thông báo lỗi; không tạo XML thay thế.
- **Đầu ra:** Tab trình duyệt hiển thị XML gốc ở chế độ chỉ đọc hoặc thông báo trạng thái/lỗi.
- **Quy tắc nghiệp vụ:** TNCN-BR-001, TNCN-BR-007.

### 2.4. TNCN-FR-004: Tải XML/PDF chứng từ TNCN

- **Mục tiêu:** Cho phép tải XML hoặc PDF của một chứng từ hoặc nhiều chứng từ; tự động yêu cầu SYNC bổ sung XML khi XML chưa có hoặc chưa đủ dữ liệu và chỉ tải XML đã đủ dữ liệu.
- **Đầu vào:**
  - Một hoặc nhiều chứng từ được chọn.
  - Loại tệp cần tải: XML hoặc PDF.
  - Phạm vi tải: đơn lẻ hoặc hàng loạt; hàng loạt tối đa 100 chứng từ/lần.
- **Xử lý:**
  1. Người dùng chọn chứng từ và loại tệp cần tải.
  2. Với tải XML hàng loạt, hệ thống kiểm tra trạng thái XML của từng chứng từ trong Kho chứng từ.
  3. Với chứng từ chưa có XML hoặc XML còn thiếu dữ liệu, TNCN tự động gửi yêu cầu đồng bộ bổ sung XML sang SYNC.
  4. TNCN chờ SYNC thực hiện xong yêu cầu bổ sung; sau đó kiểm tra lại trạng thái XML của các chứng từ được yêu cầu bổ sung.
  5. Hệ thống chỉ đóng gói và tải về các XML đã có đủ dữ liệu. Chứng từ vẫn thiếu XML hoặc XML chưa đủ dữ liệu được liệt kê trong tệp `DanhSachChungTuChuaTaiDuoc.txt` riêng trong kết quả tải.
  6. Với tải XML đơn lẻ, hệ thống áp dụng cùng quy trình kiểm tra, tự động yêu cầu bổ sung qua SYNC khi cần, chờ SYNC hoàn tất và kiểm tra lại; chỉ tải XML khi đã đủ dữ liệu. Nếu vẫn thiếu hoặc chưa đủ dữ liệu, hệ thống thông báo và ghi nhận chứng từ trong tệp `DanhSachChungTuChuaTaiDuoc.txt`.
  7. Với tải PDF đơn lẻ hoặc hàng loạt, hệ thống kiểm tra trạng thái dữ liệu chi tiết `assets.detail.done` và metadata PDF hiện có để xác định bản thể hiện đủ điều kiện tải. Với chứng từ thiếu dữ liệu/bản thể hiện, TNCN gửi yêu cầu bổ sung dữ liệu sang SYNC và xử lý kết quả trước khi tải PDF.
  8. Khi tải hàng loạt, hệ thống đóng gói các tệp tải thành công thành ZIP; các chứng từ không tải được được ghi nhận trong tệp danh sách riêng đặt kèm gói ZIP nếu có tệp tải thành công.
  9. Nếu không có tệp nào đủ điều kiện tải, hệ thống không tạo ZIP rỗng và thông báo cho người dùng.
- **Đầu ra:** Tệp đơn lẻ hoặc gói ZIP chứa các XML/PDF tải được và danh sách chứng từ không tải được; hoặc thông báo không có dữ liệu tải.
- **Quy tắc nghiệp vụ:** TNCN-BR-001, TNCN-BR-006, TNCN-BR-007, TNCN-BR-008.

### 2.5. TNCN-FR-005: In chứng từ TNCN

- **Mục tiêu:** Cho phép người dùng xem trước và in bản thể hiện của một hoặc nhiều chứng từ bằng chức năng in của trình duyệt; tự động bổ sung dữ liệu qua SYNC khi chưa đủ thông tin để tạo bản thể hiện HTML.
- **Đầu vào:**
  - Một hoặc nhiều chứng từ được chọn.
  - Dữ liệu chi tiết và nguồn bản thể hiện PDF/HTML hiện có.
  - Số lượng chứng từ in hàng loạt từ 1 đến 100 chứng từ/lần.
- **Xử lý:**
  1. Người dùng chọn **In** tại một chứng từ hoặc chọn **In nhiều** trên danh sách.
  2. Với in nhiều, hệ thống kiểm tra số lượng chứng từ được chọn; từ chối nếu không thuộc giới hạn 1–100.
  3. Với từng chứng từ, hệ thống tìm bản thể hiện theo thứ tự ưu tiên: **PDF đơn vị → PDF khác → HTML**.
  4. Nếu đã tìm được PDF đơn vị hoặc PDF khác, hệ thống sử dụng bản thể hiện tìm được và không gửi yêu cầu đồng bộ bổ sung cho chứng từ đó.
  5. Nếu chưa có HTML và dữ liệu chưa đủ thông tin cần thiết để tạo HTML, TNCN tự động gửi yêu cầu đồng bộ bổ sung dữ liệu sang SYNC.
  6. TNCN chờ SYNC thực hiện xong yêu cầu bổ sung; sau đó kiểm tra lại dữ liệu và tạo/tìm bản thể hiện HTML cho chứng từ đã đủ thông tin.
  7. Với in nhiều, hệ thống tổng hợp các bản thể hiện hợp lệ, ghép nối tiếp theo từng trang; mỗi chứng từ bắt đầu trên một trang mới.
  8. Hệ thống mở tab/cửa sổ xem trước và hộp thoại in của trình duyệt.
  9. Nếu một hoặc nhiều chứng từ vẫn không tìm/tạo được bản thể hiện, hệ thống thông báo riêng các chứng từ đó trên giao diện và không đưa chúng vào bản in. Việc một chứng từ không có bản thể hiện không làm dừng in các chứng từ còn lại.
- **Đầu ra:** Bản thể hiện hợp lệ được mở để in; chứng từ không tìm/tạo được bản thể hiện được thông báo và không đưa vào bản in. Nếu không có chứng từ nào có bản thể hiện hợp lệ, hệ thống thông báo và không mở tab in.
- **Quy tắc nghiệp vụ:** TNCN-BR-005, TNCN-BR-006, TNCN-BR-007.

### 2.6. TNCN-FR-006: Quản lý tệp đính kèm chứng từ

- **Mục tiêu:** Cho phép người dùng bổ sung và quản lý hồ sơ liên quan gắn với chứng từ TNCN.
- **Đầu vào:**
  - Chứng từ cần quản lý tệp.
  - Tệp đính kèm thuộc định dạng PDF, PNG, JPG/JPEG, DOCX hoặc XLSX.
  - Mô tả tệp (nếu có), tối đa 255 ký tự.
  - Thao tác thêm, xem/tải, sửa mô tả hoặc xóa tệp.
- **Xử lý:**
  1. Người dùng mở khu vực **File đính kèm** tại màn hình chi tiết.
  2. Hệ thống hiển thị danh sách tệp hiện có.
  3. Khi thêm tệp, hệ thống kiểm tra định dạng, dung lượng tối đa 5 MB/tệp và giới hạn tối đa 10 tệp trên một chứng từ.
  4. Hệ thống từ chối tệp thực thi/mã lệnh; tệp hợp lệ được lưu và liên kết với đúng chứng từ.
  5. Người dùng có thể xem/tải tệp, sửa mô tả hoặc xóa tệp; thao tác xóa cần xác nhận.
  6. Sau thao tác thành công, hệ thống cập nhật danh sách tệp đính kèm.
- **Đầu ra:** Danh sách tệp đính kèm được cập nhật; tệp hợp lệ có thể xem/tải hoặc được xóa theo yêu cầu.
- **Quy tắc nghiệp vụ:** TNCN-BR-008.

### 2.7. TNCN-FR-007: Quản lý ghi chú nội bộ chứng từ

- **Mục tiêu:** Cho phép người dùng lưu thông tin ghi chú nội bộ gắn với từng chứng từ.
- **Đầu vào:**
  - Chứng từ cần ghi chú.
  - Nội dung ghi chú dạng văn bản, tối đa 500 ký tự.
- **Xử lý:**
  1. Người dùng mở chức năng **Ghi chú** tại danh sách hoặc màn hình chi tiết.
  2. Hệ thống hiển thị nội dung ghi chú hiện tại nếu có.
  3. Người dùng nhập mới hoặc chỉnh sửa nội dung và chọn **Lưu**.
  4. Hệ thống kiểm tra giới hạn 500 ký tự và lưu nội dung mới; mỗi chứng từ có tối đa một ghi chú.
  5. Nếu người dùng xóa trắng nội dung và lưu, hệ thống gỡ ghi chú khỏi chứng từ.
  6. Nếu người dùng hủy thao tác, hệ thống không lưu thay đổi.
- **Đầu ra:** Ghi chú mới nhất được lưu và hiển thị tại chứng từ; hoặc thông báo lỗi nếu nội dung vượt giới hạn.
- **Quy tắc nghiệp vụ:** TNCN-BR-010.

---


### 2.8. TNCN-FR-008: Yêu cầu đồng bộ chứng từ TNCN ngay

- **Mục tiêu:** Cho phép người dùng khởi tạo yêu cầu đồng bộ chứng từ theo tài khoản CQT và khoảng ngày; TNCN kiểm tra điều kiện và chuyển yêu cầu sang SYNC.
- **Đầu vào:**
  - Tài khoản CQT thuộc phạm vi người dùng được phân quyền tại TNCN.
  - Từ ngày và Đến ngày.
  - Thông tin phiên/kết nối và cấu hình đồng bộ của tài khoản do hệ thống kiểm tra theo tích hợp hiện có.
- **Xử lý:**
  1. Người dùng mở chức năng **Đồng bộ ngay**, chọn tài khoản CQT và nhập khoảng ngày.
  2. TNCN kiểm tra quyền thao tác trên tài khoản được chọn.
  3. TNCN kiểm tra Từ ngày không lớn hơn Đến ngày, Đến ngày không nằm trong tương lai và khoảng thời gian yêu cầu không vượt quá 31 ngày.
  4. TNCN kiểm tra điều kiện token/kết nối và cấu hình đồng bộ của tài khoản, bao gồm `account.sync_chung_tu.sync = true`.
  5. Nếu dữ liệu và điều kiện hợp lệ, TNCN gửi yêu cầu đồng bộ sang SYNC với tài khoản và khoảng ngày đã chọn.
  6. TNCN tiếp nhận phản hồi từ SYNC và thông báo trạng thái tiếp nhận cho người dùng.
  7. SYNC chịu trách nhiệm tạo/thực hiện đồng bộ, chia chunk thời gian tối đa 7 ngày/lần và quản lý job/lịch sử; TAXACC chịu trách nhiệm quản lý tài khoản CQT và phiên/kết nối CQT.
- **Đầu ra:** Thông báo lỗi kiểm tra nếu yêu cầu không hợp lệ/không đủ điều kiện; hoặc trạng thái tiếp nhận yêu cầu theo phản hồi của SYNC. TNCN không tự tạo job, thực thi đồng bộ hoặc quản lý lịch sử đồng bộ.
- **Quy tắc nghiệp vụ:** TNCN-BR-001, TNCN-BR-009.

## 3. Yêu cầu Phi chức năng (Non-Functional Requirements)

| Mã NFR | Nhóm chất lượng | Yêu cầu chi tiết | FR áp dụng |
|:---:|---|---|---|
| **NFR-01** | Hiệu năng | Truy vấn danh sách hỗ trợ phân trang/lazy load; thao tác tải và in hàng loạt vận hành ổn định với tối đa 100 chứng từ/lần. | TNCN-FR-001, 004, 005 |
| **NFR-02** | Toàn vẹn dữ liệu | PDF đơn vị không được xóa hoặc ghi đè PDF gốc của CQT; không tạo XML/PDF/bản thể hiện giả định khi dữ liệu chưa sẵn sàng; trạng thái từng dòng phản ánh kết quả xử lý thực tế. | TNCN-FR-002, 003, 004, 005 |
| **NFR-03** | Tích hợp và phân định trách nhiệm | TNCN gửi yêu cầu đồng bộ/bổ sung dữ liệu sang SYNC; SYNC thực hiện đồng bộ và quản lý job/lịch sử; TAXACC quản lý tài khoản CQT và phiên/kết nối CQT. | TNCN-FR-003, 004, 008 |
| **NFR-04** | Bảo mật và phân quyền | Chỉ người dùng có quyền trên tài khoản CQT tương ứng mới được truy cập dữ liệu chứng từ và tệp đính kèm; phân quyền TNCN độc lập với TAXACC. | TNCN-FR-001–007 |
| **NFR-05** | Kiểm soát tệp | Kiểm tra định dạng và dung lượng tệp tải lên; chặn tệp thực thi/mã lệnh; không tiếp nhận tệp vượt giới hạn cấu hình. | TNCN-FR-002, 006 |
| **NFR-06** | Khả dụng và phản hồi lỗi | Thông báo rõ lỗi điều kiện tìm kiếm, lỗi truy xuất, lỗi tải/in, điều kiện đồng bộ và trạng thái yêu cầu bổ sung dữ liệu; không hiển thị dữ liệu chưa hoàn chỉnh như kết quả thành công. | TNCN-FR-001–008 |

---

## 4. Ma trận truy vết FR – UC – BR

| FR | UC | BR liên quan |
|---|---|---|
| TNCN-FR-001 | TNCN-UC-001 | TNCN-BR-001, 002, 003, 004 |
| TNCN-FR-002 | TNCN-UC-002 | TNCN-BR-005, 007, 008 |
| TNCN-FR-003 | TNCN-UC-003 | TNCN-BR-001, 007 |
| TNCN-FR-004 | TNCN-UC-004 | TNCN-BR-001, 006, 007, 008 |
| TNCN-FR-005 | TNCN-UC-005 | TNCN-BR-005, 006, 007 |
| TNCN-FR-006 | TNCN-UC-006 | TNCN-BR-008 |
| TNCN-FR-007 | TNCN-UC-007 | TNCN-BR-010 |
| TNCN-FR-008 | TNCN-UC-008 | TNCN-BR-001, 009 |

