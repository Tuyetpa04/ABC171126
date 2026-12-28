# DOC-05 — Ca sử dụng Phân hệ Chứng từ Thuế TNCN (TNCN)

| **Phiên bản** | **Ngày** | **Tác giả** | **Trạng thái** |
| ------------- | -------- | ----------- | -------------- |
| 0.1 | 2026-12-28 | BA | Draft |

> **Phân hệ:** `TNCN` — Quản lý Chứng từ Khấu trừ Thuế Thu nhập Cá nhân Điện tử  
> **Căn cứ tài liệu:** `mSMI - Tài liệu HDSD phần mềm quản lý rủi ro hóa đơn` (tháng 6/2023).  
> **Căn cứ pháp lý:** Nghị định 254/2026/NĐ-CP; Thông tư 91/2026/TT-BTC; Quyết định 1233/QĐ-CT ngày 27/08/2026.

---

## 0. Tác nhân

| **Actor ID** | **Tên** | **Vai trò trên TNCN** |
| ------------ | ------- | --------------------- |
| **ACT-001** | Kế toán viên | Thực hiện các thao tác nghiệp vụ TNCN hằng ngày: tra cứu, xem, tải, in chứng từ; quản lý tệp đính kèm và ghi chú; khởi tạo yêu cầu đồng bộ trong phạm vi tài khoản CQT được phân quyền. |
| **ACT-002** | Kế toán trưởng / Chủ DN | Chịu trách nhiệm quản lý, giám sát hoạt động đồng bộ và tra cứu chứng từ TNCN; theo dõi việc thực hiện nghiệp vụ trong phạm vi doanh nghiệp. |
| **ACT-003** | Đại lý / Kế toán Dịch vụ | Thực hiện tra cứu, xem, tải, in và quản lý hồ sơ chứng từ TNCN cho các doanh nghiệp/MST được phân công, trong phạm vi tài khoản CQT được phân quyền. |

Trong các luồng đặc tả, **EU** là người dùng trực tiếp thao tác, tương ứng ACT-001 (Kế toán viên) hoặc ACT-003 (Đại lý/Kế toán Dịch vụ). ACT-002 là bên chịu trách nhiệm quản lý/giám sát theo ma trận RACI; không được gán làm tác nhân trực tiếp cho thao tác giao diện nếu không có luồng tương tác riêng được mô tả trong FS.

**Tác nhân hệ thống liên quan:**

- **SYNC:** Tiếp nhận và thực hiện yêu cầu đồng bộ dữ liệu; quản lý job và lịch sử đồng bộ. TNCN gửi yêu cầu đồng bộ ngay hoặc yêu cầu bổ sung XML sang SYNC.
- **TAXACC:** Quản lý tài khoản CQT và phiên/kết nối CQT; cung cấp thông tin điều kiện tài khoản, phiên cho luồng đồng bộ. TAXACC không thực hiện các chức năng tra cứu, xem, tải, in và quản lý hồ sơ chứng từ của TNCN.

---

## 1. Danh sách Ca sử dụng (Use Cases Register)

| **UC ID** | **Tên** | **Actor chính** | **Priority** | **Trace (BR / FR)** |
| --------- | ------- | --------------- | ------------ | ------------------- |
| **TNCN-UC-001** | Tra cứu và lọc danh sách chứng từ TNCN | ACT-001, ACT-003 | Must | TNCN-BR-001, BR-002, BR-003, BR-004; TNCN-FR-001 |
| **TNCN-UC-002** | Xem chi tiết chứng từ TNCN | ACT-001, ACT-003 | Must | TNCN-BR-001, BR-005, BR-007; TNCN-FR-002 |
| **TNCN-UC-003** | Xem XML chứng từ TNCN | ACT-001, ACT-003 | Must | TNCN-BR-001, BR-007; TNCN-FR-003 |
| **TNCN-UC-004** | Tải XML/PDF chứng từ TNCN (đơn lẻ và hàng loạt) | ACT-001, ACT-003 | Must | TNCN-BR-001, BR-006, BR-007; TNCN-FR-004 |
| **TNCN-UC-005** | In chứng từ TNCN (đơn lẻ và hàng loạt) | ACT-001, ACT-003 | Must | TNCN-BR-005, BR-006, BR-007; TNCN-FR-005 |
| **TNCN-UC-006** | Quản lý tệp đính kèm chứng từ | ACT-001, ACT-003 | Could | TNCN-BR-008; TNCN-FR-006 |
| **TNCN-UC-007** | Quản lý ghi chú nội bộ chứng từ | ACT-001, ACT-003 | Could | TNCN-BR-010; TNCN-FR-007 |
| **TNCN-UC-008** | Yêu cầu đồng bộ chứng từ TNCN ngay | ACT-001, ACT-003 | Must | TNCN-BR-001, BR-009; TNCN-FR-008 |

---

## 2. Đặc tả Chi tiết Ca sử dụng

### 2.1. TNCN-UC-001 — Tra cứu và lọc danh sách chứng từ TNCN

- **Actor**: ACT-001 (Kế toán viên), ACT-003 (Đại lý/Kế toán Dịch vụ).
- **Preconditions**:
  1. EU đã đăng nhập hệ thống và có quyền truy cập phân hệ TNCN.
  2. EU có ít nhất một tài khoản CQT được phân quyền tại TNCN.
- **Main Flow**:
  1. EU truy cập **Quản lý hóa đơn → Chứng từ khấu trừ thuế TNCN**.
  2. Hệ thống hiển thị khu vực bộ lọc và danh sách chứng từ theo trạng thái khởi tạo của tài khoản mặc định.
  3. EU chọn **Tài khoản thuế đang quản lý** và nhập/chọn các điều kiện tìm kiếm.
  4. EU nhấn **Tìm kiếm**.
  5. Hệ thống kiểm tra điều kiện đầu vào: **Từ ngày không lớn hơn Đến ngày**; tự động loại bỏ khoảng trắng đầu/cuối của giá trị MST/CCCD.
  6. Hệ thống xóa lựa chọn dòng cũ và kết quả tổng tiền đã tính trước đó.
  7. Hệ thống truy vấn Kho chứng từ theo điều kiện và hiển thị danh sách có phân trang/lazy load.
  8. Danh sách hiển thị thông tin chứng từ gồm MST/CCCD người nộp thuế, mẫu số, ký hiệu, số chứng từ, ngày lập, ngày ký, họ tên người nộp thuế, các chỉ tiêu tiền, tiền tệ, kết quả đồng bộ, ghi chú và chức năng thao tác.
  9. EU có thể nhấn **Xem tổng tiền**; hệ thống tính và hiển thị tổng của ba chỉ tiêu: tổng thu nhập chịu thuế phải khấu trừ, tổng thu nhập tính thuế và số thuế thu nhập đã khấu trừ theo bộ lọc hiện tại.
- **Alternative Flow**:
  - **AF-01 — Bỏ tìm kiếm:** EU nhấn **Bỏ tìm kiếm**; hệ thống xóa các điều kiện lọc về mặc định, làm mới lựa chọn dòng và tổng tiền, sau đó tải lại danh sách khởi tạo.
  - **AF-02 — Tìm theo MST/CCCD:** Hệ thống tìm kiếm theo điều kiện chứa (contains) đồng thời trên hai trường `mst_nnt` và `cccd`.
  - **AF-04 — Cấu hình cột hiển thị:** EU thay đổi trạng thái ẩn/hiện, độ rộng hoặc thứ tự cột; hệ thống lưu cấu hình tại localStorage của trình duyệt.
  - **AF-05 — Giữ bộ lọc khi quay lại:** Sau khi EU mở chi tiết và quay lại danh sách, hệ thống giữ nguyên bộ lọc đã sử dụng.
- **Exceptions**:
  - **EX-01:** Từ ngày lớn hơn Đến ngày; hệ thống thông báo khoảng ngày không hợp lệ và không thực hiện truy vấn.
  - **EX-02:** Không có dữ liệu phù hợp; hệ thống hiển thị bảng trống kèm thông báo.
  - **EX-03:** Lỗi truy vấn danh sách hoặc tổng tiền; hệ thống hiển thị thông báo lỗi, không cập nhật tổng tiền sai.
- **Postconditions**: Danh sách phản ánh dữ liệu trong Kho chứng từ tại thời điểm truy vấn gần nhất; lựa chọn dòng và tổng tiền cũ không còn hiệu lực sau một lần tìm kiếm mới.

### 2.2. TNCN-UC-002 — Xem chi tiết chứng từ TNCN

- **Actor**: ACT-001 (Kế toán viên), ACT-003 (Đại lý/Kế toán Dịch vụ).
- **Preconditions**: Chứng từ tồn tại trong Kho chứng từ; EU có quyền truy cập chứng từ thuộc tài khoản CQT tương ứng.
- **Main Flow**:
  1. EU nhấn **Xem** tại một dòng chứng từ trên danh sách.
  2. Hệ thống kiểm tra dữ liệu chi tiết của chứng từ.
  3. Nếu dữ liệu chi tiết đã sẵn sàng, hệ thống mở cửa sổ xem chi tiết.
  4. Nếu dữ liệu chi tiết chưa sẵn sàng, hệ thống thực hiện luồng bổ sung dữ liệu trước khi mở màn hình chi tiết.
  5. Hệ thống hiển thị bản thể hiện chứng từ theo thứ tự ưu tiên: **PDF đơn vị → PDF khác (CQT/hệ thống) → HTML**.
  6. Hệ thống hiển thị các nhóm thông tin: thông tin đơn vị trả thu nhập; thông tin người nộp thuế; thông tin thu nhập và thuế TNCN.
  7. EU có thể sử dụng các chức năng **Tải xuống**, **In**, **Cập nhật PDF đơn vị**, **File đính kèm** và **Ghi chú**.
- **Alternative Flow**:
  - **AF-01 — Thực hiện chức năng từ màn hình chi tiết:** EU chọn Tải xuống, In, File đính kèm hoặc Ghi chú; hệ thống chuyển sang UC tương ứng (TNCN-UC-004, UC-005, UC-006 hoặc UC-007).
  - **AF-02 — Cập nhật PDF đơn vị:** EU chọn tệp PDF chứng từ từ thiết bị và nhấn **Lưu**; khi tải lên thành công, hệ thống ưu tiên hiển thị PDF đơn vị thay cho bản thể hiện khác. Tệp PDF gốc của CQT được giữ nguyên.
  - **AF-03 — Không có PDF:** Nếu không có PDF đơn vị và PDF khác, hệ thống hiển thị bản thể hiện HTML.
- **Exceptions**:
  - **EX-01:** Chưa có dữ liệu chi tiết; hệ thống yêu cầu bổ sung dữ liệu trước khi mở màn hình. Nếu việc bổ sung thất bại, hệ thống không mở màn hình chi tiết và thông báo lỗi.
  - **EX-02:** Không truy xuất được bản thể hiện; hệ thống thông báo lỗi và không hiển thị nội dung không đầy đủ như một bản thể hiện hoàn chỉnh.
- **Postconditions**: Nội dung chứng từ được hiển thị theo đúng thứ tự ưu tiên; thao tác xem không làm thay đổi dữ liệu gốc trong Kho chứng từ.

### 2.3. TNCN-UC-003 — Xem XML chứng từ TNCN

- **Actor**: ACT-001 (Kế toán viên), ACT-003 (Đại lý/Kế toán Dịch vụ).
- **Preconditions**: Chứng từ tồn tại trong Kho chứng từ và EU có quyền thao tác.
- **Main Flow**:
  1. EU chọn **Xem XML** tại menu chức năng của một chứng từ trên danh sách.
  2. TNCN kiểm tra và truy xuất tệp XML của chứng từ từ Kho chứng từ.
  3. Khi XML đã sẵn sàng, hệ thống nhận dữ liệu XML và mở tab trình duyệt mới để hiển thị nội dung ở chế độ chỉ đọc.
- **Alternative Flow**:
  - **AF-01 — XML chưa có trong kho:** TNCN gửi yêu cầu bổ sung XML sang SYNC và thông báo yêu cầu đang được xử lý. Sau khi SYNC hoàn tất và XML có trong Kho chứng từ, TNCN truy xuất và hiển thị XML.
- **Exceptions**:
  - **EX-01:** XML không thể bổ sung hoặc yêu cầu bổ sung thất bại/timeout; hệ thống hiển thị thông báo lỗi và không mở màn hình XML.
  - **EX-02:** Không truy xuất được XML sau khi dữ liệu đã sẵn sàng; hệ thống thông báo lỗi, không tạo nội dung XML thay thế.
- **Postconditions**: XML được hiển thị trên tab mới nếu đã sẵn sàng; thao tác **Xem XML** không tự động tải tệp về thiết bị.

### 2.4. TNCN-UC-004 — Tải XML/PDF chứng từ TNCN (đơn lẻ và hàng loạt)

- **Actor**: ACT-001 (Kế toán viên), ACT-003 (Đại lý/Kế toán Dịch vụ).
- **Preconditions**: EU đang ở màn hình danh sách hoặc màn hình xem chi tiết và có quyền truy cập chứng từ cần tải.
- **Main Flow**:
  1. EU chọn **Tải nhiều XML** tại màn hình danh sách chứng từ.
  2. EU chọn từ 1 đến 100 chứng từ và nhấn **Tải hàng loạt**.
  3. Hệ thống kiểm tra trạng thái XML của từng chứng từ trong Kho chứng từ.
  4. Với các chứng từ chưa có XML hoặc XML còn thiếu dữ liệu, TNCN tự động gửi yêu cầu đồng bộ bổ sung XML sang SYNC.
  5. TNCN chờ SYNC thực hiện xong yêu cầu đồng bộ bổ sung.
  6. Sau khi SYNC hoàn tất, TNCN kiểm tra lại trạng thái XML của các chứng từ được yêu cầu bổ sung.
  7. Hệ thống đóng gói và tải về các XML đã có đủ dữ liệu.
  8. Hệ thống liệt kê các chứng từ vẫn thiếu XML hoặc XML chưa đủ dữ liệu vào tệp `DanhSachChungTuChuaTaiDuoc.txt` riêng trong kết quả tải.
- **Alternative Flow**:
  - **AF-01 — Tải một XML:** EU chọn **Tải XML** tại chứng từ cần tải. Hệ thống kiểm tra trạng thái XML; nếu XML chưa có hoặc còn thiếu dữ liệu, TNCN tự động gửi yêu cầu đồng bộ bổ sung XML sang SYNC và chờ SYNC thực hiện xong. Sau đó, TNCN kiểm tra lại trạng thái XML. Nếu XML đã đủ dữ liệu, hệ thống tải XML về thiết bị; nếu XML vẫn thiếu hoặc chưa đủ dữ liệu, hệ thống thông báo và ghi nhận chứng từ trong tệp `DanhSachChungTuChuaTaiDuoc.txt`.
  - **AF-02 — Tải PDF:** EU chọn **Tải PDF** hoặc **Tải nhiều PDF**. Hệ thống kiểm tra trạng thái dữ liệu chi tiết `assets.detail.done` và metadata PDF hiện có để xác định bản thể hiện đủ điều kiện tải. Với chứng từ thiếu dữ liệu/bản thể hiện, TNCN gửi yêu cầu bổ sung dữ liệu sang SYNC và xử lý kết quả trước khi tải PDF.
  - **AF-03 — Chỉ một phần chứng từ tải được:** Sau khi SYNC hoàn tất và hệ thống kiểm tra lại, nếu chỉ một phần chứng từ có XML đủ dữ liệu, hệ thống chỉ tải các XML hợp lệ; các chứng từ còn thiếu được ghi vào tệp `DanhSachChungTuChuaTaiDuoc.txt`. Việc một chứng từ không tải được không làm dừng tải các chứng từ hợp lệ khác.
- **Exceptions**:
  - **EX-01:** Chưa chọn chứng từ khi thực hiện tải hàng loạt; hệ thống cảnh báo yêu cầu chọn ít nhất một chứng từ.
  - **EX-02:** Chọn quá 100 chứng từ; hệ thống chặn và thông báo giới hạn.
  - **EX-03:** SYNC không tiếp nhận hoặc thực hiện yêu cầu bổ sung thất bại/timeout; hệ thống ghi nhận chứng từ tương ứng là chưa tải được và không tải XML chưa đủ dữ liệu.
  - **EX-04:** Sau khi SYNC hoàn tất, không có XML nào đủ dữ liệu; hệ thống không tạo gói ZIP XML và thông báo cho EU; danh sách chứng từ chưa tải được được ghi nhận trong tệp riêng.
  - **EX-05:** Không truy xuất được tệp XML đã được xác định là sẵn sàng; hệ thống thông báo lỗi và ghi nhận chứng từ tương ứng trong danh sách chưa tải được.
- **Postconditions**: Chỉ XML đã có đủ dữ liệu mới được tải về; các chứng từ không tải được được liệt kê riêng trong tệp `DanhSachChungTuChuaTaiDuoc.txt`. TNCN gửi yêu cầu bổ sung và kiểm tra kết quả, không trực tiếp thực hiện đồng bộ hoặc quản lý job/lịch sử đồng bộ.

### 2.5. TNCN-UC-005 — In chứng từ TNCN (đơn lẻ và hàng loạt)

- **Actor**: ACT-001 (Kế toán viên), ACT-003 (Đại lý/Kế toán Dịch vụ).
- **Preconditions**: EU đang ở màn hình danh sách hoặc chi tiết chứng từ và có quyền truy cập chứng từ cần in.
- **Main Flow**:
  1. EU chọn chức năng **In nhiều** tại danh sách chứng từ.
  2. EU chọn từ 1 đến 100 chứng từ và nhấn **In nhiều**.
  3. Hệ thống tìm bản thể hiện của từng chứng từ theo thứ tự ưu tiên: **PDF đơn vị → PDF khác → HTML**.
  4. Với chứng từ chưa có bản thể hiện HTML và chưa đủ thông tin/dữ liệu cần thiết để tạo HTML, TNCN tự động gửi yêu cầu đồng bộ bổ sung dữ liệu sang SYNC.
  5. TNCN chờ SYNC thực hiện xong yêu cầu đồng bộ; sau đó kiểm tra lại dữ liệu và tạo/tìm bản thể hiện HTML cho chứng từ có đủ thông tin.
  6. Hệ thống tổng hợp các bản thể hiện tìm được, ghép nối tiếp theo từng trang; mỗi chứng từ bắt đầu trên một trang mới.
  7. Hệ thống mở tab xem trước bản in và hộp thoại in của trình duyệt.
  8. Nếu vẫn có chứng từ không tạo/tìm được bản thể hiện, hệ thống thông báo danh sách chứng từ tương ứng trên giao diện và không đưa các chứng từ đó vào bản in.
- **Alternative Flow**:
  - **AF-01 — In một chứng từ:** EU nhấn **In** tại một chứng từ trên danh sách hoặc trong cửa sổ xem chi tiết. Hệ thống tìm bản thể hiện theo thứ tự ưu tiên: **PDF đơn vị → PDF khác → HTML**. Nếu chưa có HTML và dữ liệu chưa đủ để tạo HTML, TNCN tự động gửi yêu cầu đồng bộ bổ sung dữ liệu sang SYNC, chờ SYNC thực hiện xong, sau đó kiểm tra lại dữ liệu và tạo/tìm HTML. Nếu tìm được bản thể hiện, hệ thống mở để EU in; nếu vẫn không tìm được hoặc không thể tạo, hệ thống thông báo và không thực hiện in chứng từ đó.
  - **AF-02 — Chỉ một phần chứng từ có bản thể hiện:** Khi in nhiều, nếu chỉ một phần chứng từ tìm/tạo được bản thể hiện, hệ thống chỉ đưa các chứng từ đó vào bản in; các chứng từ còn lại được thông báo riêng trên giao diện. Việc một chứng từ không có bản thể hiện không làm dừng in các chứng từ còn lại.
  - **AF-03 — Không cần đồng bộ bổ sung:** Nếu đã tìm được PDF đơn vị hoặc PDF khác, hoặc HTML đã tồn tại, hệ thống sử dụng bản thể hiện tìm được theo thứ tự ưu tiên và không gửi yêu cầu đồng bộ bổ sung cho chứng từ đó.
- **Exceptions**:
  - **EX-01:** Chưa chọn chứng từ khi thực hiện In nhiều; hệ thống cảnh báo yêu cầu chọn ít nhất một chứng từ.
  - **EX-02:** Chọn vượt quá 100 chứng từ; hệ thống cảnh báo giới hạn và không mở tab in.
  - **EX-03:** SYNC không tiếp nhận hoặc thực hiện yêu cầu bổ sung thất bại/timeout; hệ thống không tiếp tục tạo HTML bằng dữ liệu chưa đủ và thông báo chứng từ tương ứng không thể in.
  - **EX-04:** Sau khi bổ sung dữ liệu, vẫn không đủ thông tin để tạo HTML hoặc không tạo/truy xuất được bản thể hiện; hệ thống thông báo và loại chứng từ tương ứng khỏi bản in.
  - **EX-05:** Không tìm/tạo được bản thể hiện cho bất kỳ chứng từ nào; hệ thống thông báo không có dữ liệu hợp lệ để in và không mở tab in.
- **Postconditions**: Hệ thống sử dụng bản thể hiện theo thứ tự ưu tiên **PDF đơn vị → PDF khác → HTML**. Chỉ khi chưa có bản thể hiện HTML và dữ liệu cần thiết để tạo HTML chưa đủ, TNCN mới gửi yêu cầu đồng bộ bổ sung sang SYNC; TNCN không trực tiếp thực hiện đồng bộ hoặc quản lý job/lịch sử đồng bộ.

### 2.6. TNCN-UC-006 — Quản lý tệp đính kèm chứng từ

- **Actor**: ACT-001 (Kế toán viên), ACT-003 (Đại lý/Kế toán Dịch vụ).
- **Preconditions**: EU đang ở màn hình chi tiết chứng từ và có quyền quản lý tệp đính kèm của chứng từ.
- **Main Flow**:
  1. EU mở khu vực **File đính kèm** trong màn hình chi tiết chứng từ.
  2. Hệ thống tải và hiển thị danh sách tệp đính kèm hiện có.
  3. EU thực hiện một trong các thao tác:
     - **Thêm tệp:** Chọn tệp có định dạng hợp lệ và dung lượng không vượt quá 5 MB; nhập mô tả (nếu cần) và tải lên.
     - **Sửa mô tả tệp:** Cập nhật nội dung mô tả của tệp đã tải lên.
     - **Xem/tải tệp:** Mở hoặc tải tệp từ dịch vụ lưu trữ.
     - **Xóa tệp:** Chọn xóa và xác nhận.
  4. Sau khi thao tác thành công, hệ thống nạp lại và hiển thị danh sách tệp đính kèm mới nhất.
- **Alternative Flow**:
  - **AF-01 — Hủy xóa:** EU không xác nhận xóa; hệ thống giữ nguyên tệp và danh sách hiện tại.
  - **AF-02 — Hủy cập nhật:** EU đóng/hủy thao tác trước khi lưu; hệ thống không thay đổi dữ liệu đã lưu.
- **Exceptions**:
  - **EX-01:** Tệp vượt quá 5 MB; hệ thống từ chối và thông báo giới hạn dung lượng.
  - **EX-02:** Tệp không thuộc định dạng được hỗ trợ; hệ thống từ chối và thông báo định dạng hợp lệ.
  - **EX-03:** Đã đạt giới hạn 10 tệp trên một chứng từ; hệ thống từ chối thêm tệp.
  - **EX-04:** Tệp thực thi/mã lệnh; hệ thống chặn tiếp nhận.
- **Postconditions**: Tệp được lưu và liên kết với đúng chứng từ khi thêm; mô tả được cập nhật khi sửa; tệp được gỡ khỏi chứng từ khi xóa thành công.

### 2.7. TNCN-UC-007 — Quản lý ghi chú nội bộ chứng từ

- **Actor**: ACT-001 (Kế toán viên), ACT-003 (Đại lý/Kế toán Dịch vụ).
- **Preconditions**: EU đang ở màn hình danh sách hoặc màn hình chi tiết chứng từ và có quyền thao tác trên chứng từ.
- **Main Flow**:
  1. EU nhấn **Ghi chú** tại dòng chứng từ trên danh sách hoặc tại màn hình chi tiết.
  2. Hệ thống mở hộp thoại và hiển thị nội dung ghi chú hiện tại (nếu có).
  3. EU nhập mới hoặc chỉnh sửa nội dung ghi chú, tối đa 500 ký tự.
  4. EU nhấn **Lưu**.
  5. Hệ thống lưu ghi chú và cập nhật nội dung tại cột **Ghi chú** trên danh sách.
- **Alternative Flow**:
  - **AF-01 — Xóa ghi chú:** EU xóa trắng nội dung và nhấn **Lưu**; hệ thống gỡ ghi chú của chứng từ.
  - **AF-02 — Hủy nhập:** EU nhấn **Đóng/Hủy**; hệ thống không lưu thay đổi và giữ nguyên nội dung ghi chú trước đó.
- **Exceptions**:
  - **EX-01:** Nội dung vượt quá 500 ký tự; hệ thống không cho lưu và thông báo giới hạn.
  - **EX-02:** Lưu ghi chú thất bại; hệ thống thông báo lỗi và giữ nội dung người dùng đang nhập để có thể thao tác lại.
- **Postconditions**: Ghi chú mới nhất được lưu cho chứng từ; mỗi chứng từ có tối đa một ghi chú nội bộ.

### 2.8. TNCN-UC-008 — Yêu cầu đồng bộ chứng từ TNCN ngay

- **Actor**: ACT-001 (Kế toán viên), ACT-003 (Đại lý/Kế toán Dịch vụ).
- **Preconditions**:
  1. EU đã đăng nhập hệ thống và có quyền truy cập phân hệ TNCN.
  2. EU có quyền thao tác trên tài khoản CQT được chọn.
- **Main Flow**:
  1. EU chọn chức năng **Đồng bộ ngay** tại phân hệ TNCN.
  2. Hệ thống hiển thị hộp thoại yêu cầu đồng bộ.
  3. EU chọn tài khoản CQT, nhập **Từ ngày** và **Đến ngày**.
  4. EU xác nhận yêu cầu đồng bộ.
  5. TNCN kiểm tra tài khoản thuộc phạm vi được phân quyền; kiểm tra Từ ngày không lớn hơn Đến ngày, Đến ngày không ở tương lai và khoảng thời gian không vượt quá 31 ngày.
  6. TNCN kiểm tra điều kiện token/kết nối và cấu hình cho phép đồng bộ của tài khoản, bao gồm `account.sync_chung_tu.sync = true`.
  7. Nếu các điều kiện hợp lệ, TNCN gửi yêu cầu đồng bộ sang SYNC với tài khoản và khoảng ngày đã chọn.
  8. TNCN tiếp nhận phản hồi từ SYNC và thông báo kết quả tiếp nhận yêu cầu cho EU.
- **Alternative Flow**:
  - Không có luồng thay thế; các trường hợp không đáp ứng điều kiện được xử lý tại Exceptions.
- **Exceptions**:
  - **EX-01:** Tài khoản CQT không thuộc phạm vi được phân quyền; TNCN từ chối thao tác và không gửi yêu cầu.
  - **EX-02:** Thiếu thông tin tài khoản hoặc khoảng ngày; TNCN yêu cầu bổ sung thông tin và không gửi yêu cầu.
  - **EX-03:** Từ ngày lớn hơn Đến ngày, Đến ngày nằm trong tương lai hoặc khoảng thời gian vượt quá 31 ngày; TNCN thông báo điều kiện không hợp lệ và không gửi yêu cầu.
  - **EX-04:** Token/kết nối không đáp ứng hoặc cấu hình đồng bộ chưa bật; TNCN thông báo lý do và không gửi yêu cầu sang SYNC.
  - **EX-05:** SYNC không tiếp nhận yêu cầu hoặc trả về lỗi; TNCN hiển thị trạng thái/lỗi theo phản hồi, không thông báo yêu cầu đã tiếp nhận thành công.
- **Postconditions**: Nếu SYNC tiếp nhận thành công, yêu cầu đồng bộ được chuyển sang SYNC xử lý. TNCN không trực tiếp thực hiện đồng bộ, tạo/quản lý job hoặc quản lý lịch sử đồng bộ.

