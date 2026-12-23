# DOC-05 — Ca sử dụng Phân hệ Quản lý Hóa đơn (INVOIC)

| Phiên bản | Ngày | Tác giả | Trạng thái |
|:---:|:---:|:---:|:---:|
| 2.0 | 2026-11-08 | BA | Baseline Unified v2.0 |

> **Phân hệ:** `INVOIC` — Quản lý Hóa đơn Mua vào / Bán ra  
> **Căn cứ:** BRD-INVOIC v0.2 và FS-INVOIC v0.2.  


---

## 1. Danh sách Ca sử dụng (Use Cases Register)

| UC ID | Tên Use Case | người dùng chính | Mức ưu tiên | Trace (BR / FR) |
|:---:|---|---|:---:|---|
| **INVOIC-UC-001** | Tra cứu và lọc danh sách hóa đơn | ACT-001; ACT-003 | Must | INVOIC-BR-001, BR-002, BR-003, BR-004; INVOIC-FR-001 |
| **INVOIC-UC-002** | Xem chi tiết bản thể hiện hóa đơn | ACT-001; ACT-003 | Must | INVOIC-BR-001, BR-003, BR-005, BR-015, BR-016; INVOIC-FR-002 |
| **INVOIC-UC-003** | Xem XML gốc | ACT-001; ACT-003 | Must | INVOIC-BR-001, BR-003, BR-005, BR-006; INVOIC-FR-003 |
| **INVOIC-UC-004** | Tải hóa đơn đơn lẻ và hàng loạt | ACT-001; ACT-003 | Must | INVOIC-BR-001, BR-003, BR-005, BR-006, BR-007, BR-011, BR-015; INVOIC-FR-004 |
| **INVOIC-UC-005** | Gán nhãn hóa đơn | ACT-001; ACT-003 | Should | INVOIC-BR-003, BR-013; INVOIC-FR-005 |
| **INVOIC-UC-006** | Gán / Hủy ngày kê khai | ACT-001; ACT-003 | Must | INVOIC-BR-003, BR-009, BR-010; INVOIC-FR-006 |
| **INVOIC-UC-007** | Quản lý tệp đính kèm chứng từ | ACT-001; ACT-003 | Could | INVOIC-BR-001, BR-003, BR-011, BR-015; INVOIC-FR-007 |
| **INVOIC-UC-008** | Ghi chú nội bộ | ACT-001; ACT-003 | Could | INVOIC-BR-003, BR-012; INVOIC-FR-008 |
| **INVOIC-UC-009** | In một hoặc nhiều hóa đơn | ACT-001; ACT-003 | Must | INVOIC-BR-001, BR-003, BR-005, BR-008, BR-016; INVOIC-FR-009 |
| **INVOIC-UC-010** | Quản lý danh mục nhãn | ACT-001; ACT-003 | Should | INVOIC-BR-003, BR-013, BR-014; INVOIC-FR-010 |
| **INVOIC-UC-011** | Ẩn / Hiện cảnh báo | ACT-001; ACT-003 | Should | INVOIC-BR-003, BR-017; INVOIC-FR-011 |
| **INVOIC-UC-012** | Xem thông tin liên quan của hóa đơn | ACT-001; ACT-003 | Should | INVOIC-BR-001, BR-003; INVOIC-FR-012 |
| **INVOIC-UC-013** | Đồng bộ hóa đơn ngay | ACT-001; ACT-003 | Must | INVOIC-BR-003; INVOIC-FR-013 |

---

## 2. Đặc tả Chi tiết Ca sử dụng

### 2.1. INVOIC-UC-001 — Tra cứu và lọc danh sách hóa đơn

- **Tác nhân:** ACT-001; ACT-003.
- **Tiền điều kiện:** EU đã đăng nhập và có ít nhất một tài khoản thuế được quyền quản lý.
- **Luồng chính:**
  1. Người dùng truy cập chức năng **Quản lý hóa đơn**.
  2. Người dùng chọn chiều hóa đơn và tài khoản thuế cần tra cứu.
  3. Người dùng nhập hoặc chọn các điều kiện tìm kiếm.
  4. Người dùng thực hiện tìm kiếm.
  5. Hệ thống hiển thị danh sách hóa đơn phù hợp với điều kiện đã chọn.
- **Luồng thay thế:**
  - **AF-01 — Bỏ tìm kiếm:** EU chọn **Bỏ tìm kiếm**; hệ thống xóa điều kiện lọc và trở về danh sách mặc định.
  - **AF-02 — Lọc chưa gán nhãn:** EU chọn điều kiện **Chưa gán nhãn**; hệ thống chỉ trả về hóa đơn chưa được gán nhãn.
  - **AF-03 — Cấu hình cột:** EU thay đổi tên cột, độ rộng, trạng thái ẩn/hiện hoặc thứ tự cột; hệ thống lưu cấu hình trên trình duyệt, không đồng bộ giữa các thiết bị. EU có thể đặt lại cấu hình mặc định.
  - **AF-04 — Đồng bộ hóa đơn ngay:** EU chọn chức năng này; hệ thống chuyển sang UC-013.
- **Luồng ngoại lệ:**
  - **EX-01:** Không có dữ liệu phù hợp; hiển thị danh sách trống và thông báo.
  - **EX-02:** Từ ngày lớn hơn Đến ngày; thông báo lỗi và không truy vấn.
  - **EX-03:** Số hóa đơn vượt quá 8 ký tự; thông báo lỗi và không truy vấn.
  - **EX-04:** MST người mua/người bán sai định dạng; thông báo lỗi và không truy vấn.
- **Hậu điều kiện:** Danh sách được hiển thị theo bộ lọc; bộ lọc và trang hiện tại được giữ khi EU quay lại danh sách từ thao tác khác.
- **Quy tắc nghiệp vụ:** INVOIC-BR-001, BR-002, BR-003, BR-004.
- **Chức năng:** INVOIC-FR-001.

### 2.2. INVOIC-UC-002 — Xem chi tiết bản thể hiện hóa đơn

- **Tác nhân:** ACT-001; ACT-003.
- **Tiền điều kiện:** EU đang ở danh sách hóa đơn và có quyền xem hóa đơn thuộc tài khoản thuế tương ứng.
- **Luồng chính:**
  1. Người dùng chọn một hóa đơn trong danh sách.
  2. Người dùng yêu cầu xem chi tiết hóa đơn.
  3. Hệ thống hiển thị màn hình chi tiết và bản thể hiện hóa đơn để người dùng xem.
- **Luồng thay thế:**
  - **AF-01 — Tra cứu trạng thái trên CQT:** EU chọn chức năng tra cứu, nhập CAPTCHA và xác nhận; hệ thống thực hiện thao tác tra cứu theo chức năng được đặc tả tại FR-002.
  - **AF-02 — In kết quả kiểm tra:** EU chọn **In kết quả kiểm tra**; hệ thống xuất bản in kết quả kiểm tra.
  - **AF-03 — Mở chức năng liên quan:** EU có thể chuyển tới xem XML (UC-003), tải hóa đơn (UC-004), gán nhãn (UC-005), quản lý tệp (UC-007), ghi chú (UC-008), in hóa đơn (UC-009) hoặc ẩn/hiện cảnh báo (UC-011).
- **Luồng ngoại lệ:**
  - **EX-01:** SYNC báo bổ sung thất bại hoặc Chờ phiên; không mở màn hình chi tiết và hiển thị trạng thái/lỗi do SYNC trả về.
  - **EX-02:** Không gọi được API SYNC hoặc lỗi kết nối; hiển thị thông báo lỗi chung, không tự suy luận nguyên nhân phía CQT.
  - **EX-03:** CAPTCHA không chính xác; thông báo lỗi và làm mới CAPTCHA để nhập lại.
- **Hậu điều kiện:** Chi tiết hóa đơn được hiển thị khi đủ dữ liệu; dữ liệu nguồn được cập nhật theo kết quả SYNC/CQT, không ghi đè dữ liệu người dùng do INVOIC quản lý.
- **Quy tắc nghiệp vụ:** INVOIC-BR-001, BR-003, BR-005, BR-015, BR-016.
- **Chức năng:** INVOIC-FR-002.

### 2.3. INVOIC-UC-003 — Xem XML gốc

- **Tác nhân:** ACT-001; ACT-003.
- **Tiền điều kiện:** EU đang xem chi tiết hóa đơn hoặc đã chọn hóa đơn có quyền truy cập.
- **Luồng chính:**
  1. Người dùng chọn hóa đơn cần xem XML.
  2. Người dùng yêu cầu **Xem XML gốc**.
  3. Hệ thống hiển thị nội dung XML của hóa đơn để người dùng xem.
- **Luồng thay thế:**
  - **AF-01 — Thiếu XML:** INVOIC xác nhận dữ liệu thực sự thiếu, kiểm tra trạng thái kết nối CQT theo thông tin cảnh báo sớm của TAXACC và gửi yêu cầu bổ sung tới SYNC theo BR-005. Khi SYNC báo thành công, hệ thống mở XML.
- **Luồng ngoại lệ:**
  - **EX-01:** SYNC báo không có tệp; hiển thị thông báo không có XML và không tự động yêu cầu thử lại.
  - **EX-02:** Không gọi được SYNC hoặc SYNC báo lỗi/Chờ phiên; hiển thị trạng thái tương ứng, không mở XML khi dữ liệu vẫn thiếu.
- **Hậu điều kiện:** XML được hiển thị ở chế độ chỉ đọc; dữ liệu hóa đơn không bị thay đổi.
- **Quy tắc nghiệp vụ:** INVOIC-BR-001, BR-003, BR-005, BR-006.
- **Chức năng:** INVOIC-FR-003.

### 2.4. INVOIC-UC-004 — Tải hóa đơn đơn lẻ và hàng loạt

- **Tác nhân:** ACT-001; ACT-003.
- **Tiền điều kiện:** EU đã chọn hóa đơn thuộc phạm vi tài khoản thuế được phân quyền.
- **Luồng chính:**
  1. Người dùng chọn một hoặc nhiều hóa đơn cần tải.
  2. Người dùng chọn chức năng **Tải hóa đơn** và loại tệp cần tải.
  3. Người dùng xác nhận yêu cầu tải.
  4. Hệ thống cung cấp tệp hóa đơn tải được và thông báo kết quả đối với các hóa đơn đã chọn.
- **Luồng thay thế:**
  - **AF-01 — Tải đơn lẻ:** EU chọn một hóa đơn; hệ thống tải trực tiếp tệp tương ứng nếu dữ liệu đã sẵn sàng.
  - **AF-02 — Tải một phần:** Các hóa đơn đủ dữ liệu hoặc bổ sung thành công vẫn được tải; các dòng lỗi được ghi vào tệp danh sách chưa tải được.
- **Luồng ngoại lệ:**
  - **EX-01:** Chọn quá 100 hóa đơn; từ chối lượt tải và yêu cầu giảm số lượng.
  - **EX-02:** Hóa đơn BTH thuộc trường hợp không có XML riêng; bỏ qua khi tải XML, không gửi yêu cầu bổ sung và không tính là tải thành công.
  - **EX-03:** Không có tệp nào tải được; thông báo không có dữ liệu tải xuống, không tạo ZIP rỗng.
  - **EX-04:** SYNC báo lỗi hoặc Chờ phiên; ghi nhận trạng thái/lý do cho hóa đơn tương ứng, không tự suy luận lỗi phía CQT.
- **Hậu điều kiện:** Tệp sẵn sàng được tải; các hóa đơn chưa tải được và lý do được thông báo.
- **Quy tắc nghiệp vụ:** INVOIC-BR-001, BR-003, BR-005, BR-006, BR-007, BR-011, BR-015.
- **Chức năng:** INVOIC-FR-004.

### 2.5. INVOIC-UC-005 — Gán nhãn hóa đơn

- **Tác nhân:** ACT-001; ACT-003.
- **Tiền điều kiện:** EU có quyền thao tác trên các hóa đơn được chọn; danh mục nhãn của tài khoản có thể được truy cập.
- **Luồng chính:**
  1. Người dùng chọn một hoặc nhiều hóa đơn cần gán nhãn.
  2. Người dùng chọn chức năng **Gán nhãn**.
  3. Người dùng chọn nhãn cần gán và xác nhận.
  4. Hệ thống cập nhật và hiển thị nhãn trên các hóa đơn đã chọn.
- **Luồng thay thế:**
  - **AF-01 — Gỡ nhãn:** EU bỏ chọn nhãn cần gỡ và xác nhận; hệ thống cập nhật liên kết nhãn tương ứng.
  - **AF-02 — Tạo nhãn trong hộp thoại gán:** EU chọn tạo nhãn mới; hệ thống yêu cầu tên nhãn, kiểm tra tên bắt buộc, không trùng và tối đa 50 ký tự; nhãn mới sử dụng màu mặc định rồi có thể được chọn để gán.
- **Luồng ngoại lệ:**
  - **EX-01:** Chưa chọn hóa đơn; thông báo và không thực hiện.
  - **EX-02:** Tên nhãn trống, trùng hoặc vượt 50 ký tự; từ chối tạo nhãn và thông báo nguyên nhân.
- **Hậu điều kiện:** Nhãn được gán/gỡ theo lựa chọn; dữ liệu hóa đơn nguồn không thay đổi.
- **Quy tắc nghiệp vụ:** INVOIC-BR-003, BR-013.
- **Chức năng:** INVOIC-FR-005.

### 2.6. INVOIC-UC-006 — Gán / Hủy ngày kê khai

- **Tác nhân:** ACT-001; ACT-003.
- **Tiền điều kiện:** EU có quyền thao tác trên hóa đơn được chọn.
- **Luồng chính — Gán ngày kê khai:**
  1. Người dùng chọn một hoặc nhiều hóa đơn cần gán ngày kê khai.
  2. Người dùng chọn chức năng **Gán ngày kê khai**.
  3. Người dùng chọn tiêu chí ngày kê khai và xác nhận thao tác.
  4. Hệ thống cập nhật ngày kê khai cho các hóa đơn đủ điều kiện.
- **Luồng thay thế:**
  - **AF-01 — Cập nhật ngày kê khai:** EU thực hiện lại thao tác gán và chọn tiêu chí/ngày mới; hệ thống cập nhật giá trị `nkekhai`.
  - **AF-02 — Hủy ngày kê khai:** EU chọn **Hủy kê khai**; hệ thống yêu cầu xác nhận. Sau khi xác nhận, hệ thống xóa giá trị `nkekhai`.
- **Luồng ngoại lệ:**
  - **EX-01:** Hóa đơn không có mã CQT nhưng chọn tiêu chí Ngày cấp mã; không áp dụng tiêu chí này cho hóa đơn đó.
  - **EX-02:** EU không xác nhận cảnh báo hóa đơn bị hủy/thay thế; dừng thao tác gán cho hóa đơn tương ứng.
  - **EX-03:** EU không xác nhận hủy kê khai; giữ nguyên ngày kê khai hiện tại.
- **Hậu điều kiện:** Giá trị `nkekhai` được cập nhật hoặc xóa. Việc gán/hủy không làm thay đổi tờ khai 01/GTGT đã lưu; hóa đơn không có ngày kê khai bị loại khỏi bảng kê/tờ khai lập mới theo ngày kê khai nhưng vẫn được xét khi lập theo ngày lập hóa đơn.
- **Quy tắc nghiệp vụ:** INVOIC-BR-003, BR-009, BR-010.
- **Chức năng:** INVOIC-FR-006.

### 2.7. INVOIC-UC-007 — Quản lý tệp đính kèm chứng từ

- **Tác nhân:** ACT-001; ACT-003.
- **Tiền điều kiện:** EU có quyền truy cập hóa đơn cần quản lý tệp.
- **Luồng chính:**
  1. Người dùng mở chi tiết hóa đơn và truy cập khu vực **Tài liệu đính kèm**.
  2. Người dùng chọn tệp cần đính kèm.
  3. Hệ thống tiếp nhận tệp hợp lệ và hiển thị trong danh sách tệp đính kèm.
  4. Người dùng có thể chọn xem, tải xuống hoặc xóa tệp.
- **Luồng thay thế:**
  - **AF-01 — Tải PDF nhà cung cấp:** EU tải lên một tệp PDF NCC cho hóa đơn; tệp được quản lý theo BR-015, tính vào giới hạn 10 tệp và bản mới nhất được ưu tiên hiển thị.
  - **AF-02 — Xóa PDF NCC mới nhất:** Khi xóa bản mới nhất, hệ thống sử dụng bản tải lên trước đó nếu còn.
- **Luồng ngoại lệ:**
  - **EX-01:** Tệp không thuộc định dạng PDF, PNG, JPG/JPEG, DOCX, XLSX hoặc là tệp thực thi/mã lệnh; từ chối tiếp nhận.
  - **EX-02:** Tệp vượt 5 MB hoặc tổng số tệp đã đạt 10; từ chối tải lên và thông báo giới hạn.
  - **EX-03:** Người dùng không có quyền xem/tải; từ chối truy cập.
- **Hậu điều kiện:** Tệp hợp lệ được lưu và liên kết với đúng hóa đơn; XML/PDF nhận từ email được quản lý tách biệt với tệp người dùng đính kèm.
- **Quy tắc nghiệp vụ:** INVOIC-BR-001, BR-003, BR-011, BR-015.
- **Chức năng:** INVOIC-FR-007.

### 2.8. INVOIC-UC-008 — Ghi chú nội bộ

- **Tác nhân:** ACT-001; ACT-003.
- **Tiền điều kiện:** EU có quyền thao tác trên hóa đơn.
- **Luồng chính:**
  1. Người dùng mở chức năng **Ghi chú** tại hóa đơn.
  2. Hệ thống hiển thị ghi chú hiện có (nếu có).
  3. Người dùng nhập hoặc chỉnh sửa nội dung ghi chú và chọn lưu.
  4. Hệ thống lưu và hiển thị ghi chú của hóa đơn.
- **Luồng thay thế:**
  - **AF-01 — Xóa ghi chú:** EU xóa trắng nội dung và lưu; hệ thống gỡ ghi chú khỏi hóa đơn.
- **Luồng ngoại lệ:**
  - **EX-01:** Nội dung vượt 500 ký tự; hệ thống từ chối lưu và thông báo giới hạn.
- **Hậu điều kiện:** Hóa đơn có tối đa một ghi chú nội bộ; ghi chú mới thay thế ghi chú cũ hoặc được gỡ khi lưu nội dung trống.
- **Quy tắc nghiệp vụ:** INVOIC-BR-003, BR-012.
- **Chức năng:** INVOIC-FR-008.

### 2.9. INVOIC-UC-009 — In một hoặc nhiều hóa đơn

- **Tác nhân:** ACT-001; ACT-003.
- **Tiền điều kiện:** EU có quyền xem và in các hóa đơn được chọn.
- **Luồng chính:**
  1. Người dùng chọn một hoặc nhiều hóa đơn cần in.
  2. Người dùng chọn chức năng **In**.
  3. Hệ thống mở bản thể hiện của các hóa đơn có thể in.
  4. Người dùng thực hiện thao tác in.
- **Luồng thay thế:**
  - **AF-01 — In một hóa đơn:** Mở bản thể hiện của hóa đơn ở tab/cửa sổ mới.
  - **AF-02 — In nhiều hóa đơn:** Tiếp tục xử lý các hóa đơn còn đủ điều kiện; tổng hợp các hóa đơn không in được.
- **Luồng ngoại lệ:**
  - **EX-01:** Chọn quá 100 hóa đơn; từ chối yêu cầu.
  - **EX-02:** SYNC báo lỗi hoặc Chờ phiên; bỏ qua hóa đơn tương ứng và ghi nhận vào danh sách lỗi; không tự suy luận nguyên nhân phía CQT.
- **Hậu điều kiện:** Bản thể hiện sẵn sàng để in được mở; các hóa đơn không in được được thông báo kèm trạng thái/lý do.
- **Quy tắc nghiệp vụ:** INVOIC-BR-001, BR-003, BR-005, BR-008, BR-016.
- **Chức năng:** INVOIC-FR-009.

### 2.10. INVOIC-UC-010 — Quản lý danh mục nhãn

- **Tác nhân:** ACT-001; ACT-003.
- **Tiền điều kiện:** EU có quyền quản lý nhãn trong tài khoản thuế tương ứng.
- **Luồng chính:**
  1. Người dùng mở chức năng **Quản lý danh mục nhãn**.
  2. Hệ thống hiển thị danh mục nhãn của tài khoản.
  3. Người dùng chọn tạo mới, đổi tên hoặc xóa nhãn.
  4. Hệ thống cập nhật danh mục nhãn theo thao tác được xác nhận.
- **Luồng thay thế:**
  - **AF-01 — Hủy xóa:** EU không xác nhận; hệ thống giữ nguyên nhãn và các liên kết hiện có.
- **Luồng ngoại lệ:**
  - **EX-01:** Tên nhãn trống, trùng hoặc vượt 50 ký tự; từ chối tạo/cập nhật và thông báo nguyên nhân.
- **Hậu điều kiện:** Danh mục nhãn và các liên kết hóa đơn được cập nhật nhất quán.
- **Quy tắc nghiệp vụ:** INVOIC-BR-003, BR-013, BR-014.
- **Chức năng:** INVOIC-FR-010.

### 2.11. INVOIC-UC-011 — Ẩn / Hiện cảnh báo

- **Tác nhân:** ACT-001; ACT-003.
- **Tiền điều kiện:** EU có quyền thao tác trên hóa đơn; hóa đơn đang có kết quả kiểm tra **Cảnh báo** hoặc đã được ẩn.
- **Luồng chính — Ẩn cảnh báo:**
  1. Người dùng chọn một hoặc nhiều hóa đơn đang có cảnh báo.
  2. Người dùng chọn chức năng **Ẩn cảnh báo** và xác nhận khi hệ thống yêu cầu.
  3. Hệ thống cập nhật trạng thái hiển thị cảnh báo của các hóa đơn được chọn.
- **Luồng thay thế:**
  - **AF-01 — Ẩn một hóa đơn từ chi tiết:** EU chọn **Ẩn cảnh báo** tại màn hình chi tiết; hệ thống thực hiện ngay, không yêu cầu xác nhận.
  - **AF-02 — Hiện cảnh báo:** EU chọn **Hiện cảnh báo**; INVOIC đặt `hide_status = false` và hiển thị lại kết quả đánh giá RISK hiện có (**Cảnh báo** hoặc **Hợp lệ**), không yêu cầu đánh giá lại.
- **Luồng ngoại lệ:**
  - **EX-01:** Chưa chọn hóa đơn; thông báo và không thay đổi dữ liệu.
  - **EX-02:** Hóa đơn không ở trạng thái Cảnh báo hoặc đã ẩn; không cho thực hiện thao tác ẩn.
  - **EX-03:** EU không xác nhận; giữ nguyên trạng thái.
  - **EX-04:** Nếu đánh giá lại gặp lỗi, sử dụng kết quả kiểm tra gần nhất, không tự chuyển sang Hợp lệ.
- **Hậu điều kiện:** `hide_status` được cập nhật; `tthai`, `ttxly` và dữ liệu vi phạm không thay đổi. Cờ ẩn được giữ nguyên khi SYNC cập nhật hóa đơn.
- **Quy tắc nghiệp vụ:** INVOIC-BR-003, BR-017.
- **Chức năng:** INVOIC-FR-011.

### 2.12. INVOIC-UC-012 — Xem thông tin liên quan của hóa đơn

- **Tác nhân:** ACT-001; ACT-003.
- **Tiền điều kiện:** EU có quyền xem hóa đơn; thông tin 04/SS hoặc dữ liệu hóa đơn liên quan đã có trong hệ thống (nếu có).
- **Luồng chính:**
  1. Người dùng truy cập danh sách hóa đơn.
  2. Người dùng chọn xem thông tin liên quan của một hóa đơn.
  3. Hệ thống hiển thị thông tin 04/SS hoặc danh sách hóa đơn liên quan (nếu có).
- **Luồng thay thế:**
  - **AF-01 — Xem 04/SS của hóa đơn đã bị hủy:** EU mở thông tin liên quan; hệ thống vẫn hiển thị thông báo 04/SS gắn với hóa đơn đã bị hủy nếu dữ liệu có sẵn.
  - **AF-02 — Đóng thông tin:** EU đóng cửa sổ/popup; hệ thống quay lại màn hình trước đó, không thay đổi dữ liệu.
- **Luồng ngoại lệ:**
  - **EX-01:** Không có hóa đơn liên quan đã đồng bộ; hiển thị thông báo không có dữ liệu liên quan.
  - **EX-02:** Không truy xuất được thông tin 04/SS hoặc danh sách hóa đơn liên quan; hiển thị thông báo lỗi chung.
- **Hậu điều kiện:** Thông tin 04/SS hoặc danh sách hóa đơn liên quan được hiển thị để EU xem; không phát sinh thay đổi dữ liệu hóa đơn.
- **Quy tắc nghiệp vụ:** Phạm vi truy cập theo INVOIC-BR-003; dữ liệu 04/SS do TBSS quản lý, dữ liệu hóa đơn liên quan được INVOIC hiển thị theo thông tin đã có.
- **Chức năng:** INVOIC-FR-012.

### 2.13. INVOIC-UC-013 — Đồng bộ hóa đơn ngay

- **Tác nhân:** ACT-001; ACT-003 (trong phạm vi tài khoản thuế/MST được phân quyền).
- **Tiền điều kiện:** Tài khoản thuế có phiên CQT hợp lệ; luồng tương ứng đang bật trên TAXACC.
- **Luồng chính:**
  1. Người dùng chọn chức năng **Đồng bộ hóa đơn ngay**.
  2. Người dùng chọn tài khoản thuế, loại hóa đơn, khoảng thời gian và phạm vi dữ liệu cần đồng bộ.
  3. Người dùng xác nhận yêu cầu.
  4. Hệ thống tiếp nhận yêu cầu và hiển thị trạng thái, kết quả đồng bộ để người dùng theo dõi.
- **Luồng thay thế:**
  - **AF-01 — Đóng hộp thoại khi job đang chạy:** Job tiếp tục chạy; EU có thể theo dõi tại Lịch sử đồng bộ.
  - **AF-02 — Chọn nhiều loại hóa đơn:** INVOIC gửi một yêu cầu riêng cho từng loại hóa đơn.
  - **AF-03 — Yêu cầu trùng:** Nếu SYNC trả về job đang chạy/chờ tương ứng, INVOIC hiển thị job hiện có, không tạo job thứ hai.
- **Luồng ngoại lệ:**
  - **EX-01:** Từ ngày lớn hơn Đến ngày hoặc có ngày tương lai; từ chối và không gọi SYNC.
  - **EX-02:** Từ ngày trước ngày bắt đầu của luồng; từ chối và không gọi SYNC.
  - **EX-03:** Tài khoản không thuộc phạm vi quyền hoặc luồng chưa bật; không cho chọn/gửi yêu cầu.
  - **EX-04:** Chưa có phiên CQT hợp lệ; từ chối yêu cầu và hướng dẫn đăng nhập lại qua TAXACC.
  - **EX-05:** SYNC từ chối yêu cầu do trùng job; hiển thị job hiện có.
  - **EX-06:** SYNC từ chối do lỗi kỹ thuật; hiển thị thông tin lỗi do SYNC trả về.
  - **EX-07:** Job chuyển sang Chờ phiên; hướng dẫn EU đăng nhập lại CQT và thực hiện lại thao tác theo trạng thái job.
  - **EX-08:** SYNC trả `QUOTA_EXCEEDED`; áp dụng với phạm vi **Danh sách** (hóa đơn mới), thông báo lỗi và giữ phần dữ liệu đã tải.
- **Hậu điều kiện:** Yêu cầu được SYNC tiếp nhận và có mã job hoặc được thông báo lý do từ chối. Đồng bộ thủ công không làm thay đổi `last_sync_date`; dữ liệu người dùng không bị ghi đè.
- **Quy tắc nghiệp vụ:** INVOIC-BR-003; các điều kiện khởi tạo và theo dõi job được thực hiện theo INVOIC-FR-013 và hợp đồng tích hợp với TAXACC/SYNC.
- **Chức năng:** INVOIC-FR-013.

---

## 3. Tài liệu tham chiếu

| Tài liệu | Vai trò |
|---|---|
| BRD-INVOIC v0.2 | Nguồn yêu cầu nghiệp vụ, danh sách 13 UC và 13 FR. |
| FS-INVOIC v0.2 | Nguồn đặc tả luồng chính, luồng thay thế, ngoại lệ và hành vi hệ thống cho FR-001 đến FR-013. |
| DOC-04 — Quy tắc nghiệp vụ INVOIC | Quy tắc BR-001 đến BR-017 được các ca sử dụng tham chiếu. |
| BRD/FS-SYNC | Cơ chế thực thi đồng bộ và trạng thái job; INVOIC chỉ gửi yêu cầu và hiển thị kết quả. |
| BRD/FS-TAXACC | Tài khoản thuế, phiên CQT, trạng thái kết nối, cấu hình luồng và ngày bắt đầu. |
| BRD/FS-RISK | Kết quả đánh giá rủi ro; INVOIC chỉ hiển thị và quản lý trạng thái ẩn cảnh báo. |
| BRD/FS-TBSS | Thông báo sai sót 04/SS; INVOIC chỉ liên kết/hiển thị thông tin. |
| BRD/FS-REPORT | Bảng kê và tờ khai 01/GTGT; INVOIC quản lý ngày kê khai, không sửa tờ khai đã lưu. |
