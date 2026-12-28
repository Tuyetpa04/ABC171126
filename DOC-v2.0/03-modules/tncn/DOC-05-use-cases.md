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
  2. EU chọn **Tài khoản thuế đang quản lý** và nhập/chọn các điều kiện tìm kiếm.
  3. EU nhấn **Tìm kiếm**.
  4. EU xem danh sách chứng từ và thông tin được hiển thị.
  5. EU có thể nhấn **Xem tổng tiền** để xem tổng các chỉ tiêu tiền theo kết quả tìm kiếm hiện tại.
- **Alternative Flow**:
  - **AF-01 — Bỏ tìm kiếm:** EU nhấn **Bỏ tìm kiếm** để trở về danh sách theo điều kiện mặc định.
  - **AF-02 — Cấu hình cột hiển thị:** EU thay đổi trạng thái ẩn/hiện, độ rộng hoặc thứ tự cột.
  - **AF-03 — Quay lại danh sách:** Sau khi xem chi tiết chứng từ, EU quay lại danh sách.
- **Exceptions**:
  - **EX-01:** EU nhập khoảng ngày không hợp lệ; EU nhận thông báo yêu cầu điều chỉnh điều kiện tìm kiếm.
  - **EX-02:** Không có chứng từ phù hợp; EU nhận thông báo không có dữ liệu.
  - **EX-03:** Không thể tải danh sách hoặc tổng tiền; EU nhận thông báo lỗi.
- **Postconditions**: EU xem được danh sách chứng từ và/hoặc tổng tiền theo điều kiện tìm kiếm đã chọn.

### 2.2. TNCN-UC-002 — Xem chi tiết chứng từ TNCN

- **Actor**: ACT-001 (Kế toán viên), ACT-003 (Đại lý/Kế toán Dịch vụ).
- **Preconditions**: Chứng từ nằm trong phạm vi tài khoản CQT mà EU được phân quyền.
- **Main Flow**:
  1. EU nhấn **Xem** tại một dòng chứng từ trên danh sách.
  2. EU xem nội dung chi tiết chứng từ được hiển thị.
  3. EU có thể chọn **Tải xuống**, **In**, **Cập nhật PDF đơn vị**, **File đính kèm** hoặc **Ghi chú**.
- **Alternative Flow**:
  - **AF-01 — Thực hiện chức năng từ màn hình chi tiết:** EU chọn **Tải xuống**, **In**, **File đính kèm** hoặc **Ghi chú** để thực hiện UC tương ứng (TNCN-UC-004, UC-005, UC-006 hoặc UC-007).
  - **AF-02 — Cập nhật PDF đơn vị:** EU chọn tệp PDF chứng từ từ thiết bị và nhấn **Lưu**.
- **Exceptions**:
  - **EX-01:** Không thể mở nội dung chi tiết; EU nhận thông báo lỗi.
  - **EX-02:** Không có bản thể hiện để xem; EU nhận thông báo tương ứng.
  - **EX-03:** Tệp PDF đơn vị không được chấp nhận hoặc không thể cập nhật; EU nhận thông báo lỗi.
- **Postconditions**: EU xem được nội dung chi tiết chứng từ hoặc nhận thông báo lý do không thể xem.

### 2.3. TNCN-UC-003 — Xem XML chứng từ TNCN

- **Actor**: ACT-001 (Kế toán viên), ACT-003 (Đại lý/Kế toán Dịch vụ).
- **Preconditions**: Chứng từ nằm trong phạm vi tài khoản CQT mà EU được phân quyền.
- **Main Flow**:
  1. EU chọn **Xem XML** tại menu chức năng của một chứng từ trên danh sách.
  2. EU xem nội dung XML được mở trên tab trình duyệt mới.
- **Alternative Flow**:
  - Không có luồng thay thế do người dùng khởi tạo.
- **Exceptions**:
  - **EX-01:** XML chưa thể hiển thị; EU nhận thông báo yêu cầu đang được xử lý hoặc không thể xem XML.
- **Postconditions**: EU xem được XML ở chế độ chỉ đọc; thao tác không tự động tải tệp về thiết bị.

### 2.4. TNCN-UC-004 — Tải XML/PDF chứng từ TNCN (đơn lẻ và hàng loạt)

- **Actor**: ACT-001 (Kế toán viên), ACT-003 (Đại lý/Kế toán Dịch vụ).
- **Preconditions**: EU đang ở màn hình danh sách hoặc màn hình xem chi tiết và có quyền truy cập chứng từ cần tải.
- **Main Flow**:
  1. EU chọn chức năng **Tải nhiều XML** tại màn hình danh sách chứng từ.
  2. EU chọn từ 1 đến 100 chứng từ cần tải.
  3. EU nhấn **Tải nhiều XML** để thực hiện tải.
  4. EU nhận kết quả tải xuống và danh sách chứng từ chưa tải được (nếu có).
- **Alternative Flow**:
  - **AF-01 — Tải một XML:** EU chọn **Tải XML** tại dòng chứng từ trên danh sách hoặc tại màn hình xem chi tiết.
  - **AF-02 — Tải PDF:** EU chọn **Tải PDF** hoặc **Tải nhiều PDF**, chọn chứng từ cần tải (đối với tải nhiều) và xác nhận thao tác.
- **Exceptions**:
  - **EX-01:** EU chưa chọn chứng từ khi thực hiện tải hàng loạt.
  - **EX-02:** EU chọn quá 100 chứng từ.
  - **EX-03:** Một hoặc nhiều chứng từ không thể tải; EU nhận thông báo/danh sách các chứng từ tương ứng.
- **Postconditions**: EU nhận được các tệp tải xuống thành công và thông tin về chứng từ không tải được (nếu có).

### 2.5. TNCN-UC-005 — In chứng từ TNCN (đơn lẻ và hàng loạt)

- **Actor**: ACT-001 (Kế toán viên), ACT-003 (Đại lý/Kế toán Dịch vụ).
- **Preconditions**: EU đang ở màn hình danh sách hoặc chi tiết chứng từ và có quyền truy cập chứng từ cần in.
- **Main Flow**:
  1. EU chọn chức năng **In nhiều** tại màn hình danh sách chứng từ.
  2. EU chọn từ 1 đến 100 chứng từ cần in.
  3. EU nhấn **In nhiều**.
  4. EU xem bản xem trước và thực hiện in hoặc lưu PDF theo chức năng của trình duyệt.
  5. EU nhận thông báo về các chứng từ không thể đưa vào bản in (nếu có).
- **Alternative Flow**:
  - **AF-01 — In một chứng từ:** EU nhấn **In** tại dòng chứng từ trên danh sách hoặc tại cửa sổ xem chi tiết; EU xem bản xem trước và thực hiện in.
- **Exceptions**:
  - **EX-01:** EU chưa chọn chứng từ khi thực hiện **In nhiều**.
  - **EX-02:** EU chọn quá 100 chứng từ.
  - **EX-03:** Không có chứng từ nào có thể in; EU nhận thông báo và không có bản xem trước để in.
- **Postconditions**: EU đã thực hiện thao tác in hoặc lưu PDF đối với các chứng từ có bản thể hiện hợp lệ; các chứng từ không thể in được thông báo riêng.

### 2.6. TNCN-UC-006 — Quản lý tệp đính kèm chứng từ

- **Actor**: ACT-001 (Kế toán viên), ACT-003 (Đại lý/Kế toán Dịch vụ).
- **Preconditions**: EU đang ở màn hình chi tiết chứng từ và có quyền quản lý tệp đính kèm của chứng từ.
- **Main Flow**:
  1. EU mở khu vực **File đính kèm** trong màn hình chi tiết chứng từ.
  2. EU xem danh sách tệp đính kèm hiện có.
  3. EU thực hiện một trong các thao tác:
     - **Thêm tệp:** Chọn tệp, nhập mô tả (nếu cần) và tải lên.
     - **Sửa mô tả tệp:** Cập nhật nội dung mô tả của tệp đã tải lên.
     - **Xem/tải tệp:** Chọn tệp cần mở hoặc tải về.
     - **Xóa tệp:** Chọn xóa và xác nhận.
  4. EU xem danh sách tệp đính kèm sau thao tác.
- **Alternative Flow**:
  - **AF-01 — Hủy xóa:** EU không xác nhận xóa.
  - **AF-02 — Hủy cập nhật:** EU đóng/hủy thao tác trước khi lưu.
- **Exceptions**:
  - **EX-01:** Tệp không đáp ứng điều kiện tiếp nhận; EU nhận thông báo về định dạng hoặc dung lượng.
  - **EX-02:** Không thể thêm, sửa, mở, tải hoặc xóa tệp; EU nhận thông báo lỗi.
- **Postconditions**: EU xem được danh sách tệp đính kèm sau thao tác; thay đổi chỉ được phản ánh khi thao tác tương ứng thành công.

### 2.7. TNCN-UC-007 — Quản lý ghi chú nội bộ chứng từ

- **Actor**: ACT-001 (Kế toán viên), ACT-003 (Đại lý/Kế toán Dịch vụ).
- **Preconditions**: EU đang ở màn hình danh sách hoặc màn hình chi tiết chứng từ và có quyền thao tác trên chứng từ.
- **Main Flow**:
  1. EU nhấn **Ghi chú** tại dòng chứng từ trên danh sách hoặc tại màn hình chi tiết.
  2. EU xem nội dung ghi chú hiện tại (nếu có).
  3. EU nhập mới hoặc chỉnh sửa nội dung ghi chú.
  4. EU nhấn **Lưu**.
  5. EU xem nội dung ghi chú sau khi lưu.
- **Alternative Flow**:
  - **AF-01 — Xóa ghi chú:** EU xóa trắng nội dung và nhấn **Lưu**.
  - **AF-02 — Hủy nhập:** EU nhấn **Đóng/Hủy** để hủy thay đổi đang nhập.
- **Exceptions**:
  - **EX-01:** Nội dung ghi chú không đáp ứng giới hạn nhập liệu; EU nhận thông báo yêu cầu điều chỉnh.
  - **EX-02:** Không thể lưu ghi chú; EU nhận thông báo lỗi.
- **Postconditions**: Ghi chú được cập nhật theo thao tác lưu thành công của EU.

### 2.8. TNCN-UC-008 — Yêu cầu đồng bộ chứng từ TNCN ngay

- **Actor**: ACT-001 (Kế toán viên), ACT-003 (Đại lý/Kế toán Dịch vụ).
- **Preconditions**:
  1. EU đã đăng nhập hệ thống và có quyền truy cập phân hệ TNCN.
  2. EU có tài khoản CQT được phân quyền để thực hiện yêu cầu đồng bộ.
- **Main Flow**:
  1. EU chọn chức năng **Đồng bộ ngay** tại phân hệ TNCN.
  2. EU chọn tài khoản CQT.
  3. EU nhập **Từ ngày** và **Đến ngày**.
  4. EU xác nhận yêu cầu đồng bộ.
  5. EU xem thông báo kết quả tiếp nhận yêu cầu.
- **Alternative Flow**:
  - Không có luồng thay thế do người dùng khởi tạo.
- **Exceptions**:
  - **EX-01:** EU chưa chọn tài khoản hoặc chưa nhập đủ khoảng ngày; EU nhận thông báo yêu cầu bổ sung thông tin.
  - **EX-02:** Thông tin tài khoản hoặc khoảng ngày không hợp lệ; EU nhận thông báo để điều chỉnh.
  - **EX-03:** Điều kiện tài khoản không đáp ứng yêu cầu đồng bộ; EU nhận thông báo tương ứng.
  - **EX-04:** Yêu cầu không được tiếp nhận; EU nhận thông báo lỗi/trạng thái từ hệ thống.
- **Postconditions**: EU nhận được kết quả tiếp nhận yêu cầu đồng bộ.


