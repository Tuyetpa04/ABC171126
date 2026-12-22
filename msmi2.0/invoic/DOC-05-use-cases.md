# DOC-05 — Ca sử dụng Phân hệ Quản lý Hóa đơn (INVOIC)

| Phiên bản | Ngày | Trạng thái | Căn cứ |
|---|---|---|---|
| 1.0 | 22/12/2026 | Draft for review | BRD-INVOIC v0.2; FS-INVOIC v0.2 |

## 1. Mục đích và quy ước

UC mô tả mục tiêu của tác nhân và tương tác với INVOIC để đạt mục tiêu. UC không phải tên màn hình, không thay thế BR hoặc FR. Giữ nguyên mã UC-001 đến UC-013 từ BRD/FS.

**Quy ước tác nhân:** Sử dụng Actor ID theo DOC-02. ACT-001 (Kế toán viên) và ACT-003 (Đại lý/Kế toán dịch vụ) là các tác nhân trực tiếp thực hiện nghiệp vụ hóa đơn; ACT-002 (Kế toán trưởng/Chủ DN) chịu trách nhiệm giám sát/đảm bảo nghiệp vụ theo ma trận RACI. ACT-004 (Admin) chỉ được xác định là tác nhân trực tiếp tại UC-013 theo phạm vi hiện mô tả. Người dùng phải đăng nhập và chỉ thao tác trong phạm vi tài khoản thuế được phân quyền (BR-003).

## 2. Danh sách Ca sử dụng

| UC ID | Tên | Tác nhân | Kết quả mong muốn | BR liên quan | FR liên quan |
|---|---|---|---|---|---|
| INVOIC-UC-001 | Tra cứu và lọc danh sách hóa đơn | ACT-001, ACT-002, ACT-003 | Tìm hóa đơn theo chiều, tài khoản và điều kiện lọc | BR-002, BR-003, BR-004, BR-018, BR-022 | INVOIC-FR-001 |
| INVOIC-UC-002 | Xem chi tiết bản thể hiện hóa đơn | ACT-001, ACT-002, ACT-003 | Xem bản thể hiện và thông tin kiểm tra | BR-005, BR-015, BR-016, BR-020, BR-022 | INVOIC-FR-002 |
| INVOIC-UC-003 | Xem XML gốc | ACT-001, ACT-002, ACT-003 | Xem XML ở chế độ chỉ đọc | BR-005, BR-006, BR-020 | INVOIC-FR-003 |
| INVOIC-UC-004 | Tải hóa đơn đơn lẻ và hàng loạt | ACT-001, ACT-002, ACT-003 | Tải XML/PDF của hóa đơn được chọn | BR-005, BR-006, BR-007, BR-020 | INVOIC-FR-004 |
| INVOIC-UC-005 | Gán nhãn hóa đơn | ACT-001, ACT-002, ACT-003 | Phân loại một/nhiều hóa đơn | BR-003, BR-013, BR-014 | INVOIC-FR-005 |
| INVOIC-UC-006 | Gán/Hủy ngày kê khai | ACT-001, ACT-002, ACT-003 | Ghi nhận hoặc hủy ngày kê khai | BR-009, BR-010 | INVOIC-FR-006 |
| INVOIC-UC-007 | Quản lý tệp đính kèm chứng từ | ACT-001, ACT-002, ACT-003 | Quản lý tệp chứng từ gắn với hóa đơn | BR-003, BR-011, BR-015 | INVOIC-FR-007 |
| INVOIC-UC-008 | Ghi chú nội bộ | ACT-001, ACT-002, ACT-003 | Lưu hoặc gỡ ghi chú | BR-003, BR-012 | INVOIC-FR-008 |
| INVOIC-UC-009 | In một hoặc nhiều hóa đơn | ACT-001, ACT-002, ACT-003 | In bản thể hiện hóa đơn | BR-005, BR-008, BR-016, BR-020 | INVOIC-FR-009 |
| INVOIC-UC-010 | Quản lý danh mục nhãn | ACT-001, ACT-002, ACT-003 | Quản lý nhãn phân loại | BR-013, BR-014 | INVOIC-FR-010 |
| INVOIC-UC-011 | Ẩn/Hiện cảnh báo | ACT-001, ACT-002, ACT-003 | Ẩn hoặc hiện cảnh báo theo kết quả đánh giá hiện có | BR-003, BR-017, BR-021, BR-022 | INVOIC-FR-011 |
| INVOIC-UC-012 | Xem thông tin liên quan của hóa đơn | ACT-001, ACT-002, ACT-003 | Xem nhanh 04/SS và hóa đơn liên quan | BR-022, BR-023 | INVOIC-FR-012 |
| INVOIC-UC-013 | Đồng bộ hóa đơn ngay | ACT-001, ACT-003, ACT-004 | Gửi yêu cầu SYNC và theo dõi kết quả | BR-003, BR-019, BR-020, BR-021 | INVOIC-FR-013 |

## 3. Đặc tả chi tiết Ca sử dụng

### 3.1. INVOIC-UC-001 — Tra cứu và lọc danh sách hóa đơn
- **Mục tiêu:** Tìm tập hóa đơn phù hợp để xem hoặc xử lý.
- **Tác nhân:** ACT-001, ACT-002, ACT-003.
- **Tiền điều kiện:** Đã đăng nhập; có ít nhất một tài khoản thuế được phân quyền.
- **Kích hoạt:** Mở Quản lý hóa đơn và chọn mua vào/bán ra.
- **Luồng chính:**
  1. Chọn chiều hóa đơn và tài khoản thuế.
  2. Hệ thống hiển thị danh sách hóa đơn tương ứng.
  3. Chọn loại hóa đơn thường/MTT và nhập điều kiện lọc.
  4. Yêu cầu hệ thống tìm kiếm.
  5. Hệ thống kiểm tra điều kiện, truy vấn và hiển thị kết quả kèm thông tin phân trang/tổng số.
- **Luồng thay thế:** Bỏ tìm kiếm; sắp xếp/đổi số dòng; lọc “Chưa gán nhãn”; cấu hình cột.
- **Ngoại lệ:** Khoảng ngày sai, số hóa đơn quá 8 ký tự hoặc MST sai định dạng thì không truy vấn; không có kết quả thì hiển thị danh sách trống.
- **Hậu điều kiện:** Danh sách theo bộ lọc hiển thị; trạng thái bộ lọc/trang được giữ khi quay lại.
- **BR:** 002,003,004,018,022. **FR:** INVOIC-FR-001.

### 3.2. INVOIC-UC-002 — Xem chi tiết bản thể hiện hóa đơn
- **Mục tiêu:** Xem bản thể hiện hóa đơn và thông tin kiểm tra liên quan.
- **Tác nhân:** ACT-001, ACT-002, ACT-003.
- **Tiền điều kiện:** Có quyền xem hóa đơn.
- **Kích hoạt:** Chọn hóa đơn và yêu cầu Xem.
- **Luồng chính:**
  1. Hệ thống kiểm tra dữ liệu chi tiết của hóa đơn.
  2. Nếu dữ liệu còn thiếu, hệ thống yêu cầu SYNC bổ sung và theo dõi job.
  3. Khi dữ liệu sẵn sàng, hệ thống hiển thị bản thể hiện PDF theo thứ tự ưu tiên hoặc HTML.
  4. Hệ thống hiển thị kèm thông tin người mua/bán, thanh toán, kết quả kiểm tra và tình trạng MST.
- **Luồng thay thế:** Tra cứu trạng thái CQT bằng CAPTCHA; in kết quả kiểm tra; gọi nhanh UC-003/004/005/007/008/009/011.
- **Ngoại lệ:** SYNC thất bại/Chờ phiên hoặc không gọi được API thì không mở phần cần dữ liệu và hiển thị lỗi; CAPTCHA sai thì yêu cầu nhập lại.
- **Hậu điều kiện:** Chi tiết được hiển thị; dữ liệu người dùng không bị ghi đè.
- **BR:** 005,015,016,020,022. **FR:** INVOIC-FR-002.

### 3.3. INVOIC-UC-003 — Xem XML gốc
- **Mục tiêu:** Kiểm tra XML gốc.
- **Tác nhân:** ACT-001, ACT-002, ACT-003.
- **Tiền điều kiện:** Có quyền xem; XML có sẵn hoặc có thể yêu cầu đồng bộ.
- **Kích hoạt:** Chọn Xem XML.
- **Luồng chính:**
  1. Hệ thống kiểm tra tình trạng XML của hóa đơn.
  2. Nếu XML còn thiếu, hệ thống yêu cầu SYNC bổ sung.
  3. Khi có XML, hệ thống hiển thị cấu trúc XML ở chế độ chỉ đọc.
- **Ngoại lệ:** Hóa đơn không mã gửi bảng tổng hợp không có XML riêng; SYNC báo không có tệp thì thông báo không có XML; lỗi/Chờ phiên thì hiển thị trạng thái tương ứng.
- **Hậu điều kiện:** XML được hiển thị, dữ liệu không bị thay đổi.
- **BR:** 005,006,020. **FR:** INVOIC-FR-003.

### 3.4. INVOIC-UC-004 — Tải hóa đơn đơn lẻ và hàng loạt
- **Mục tiêu:** Lưu XML hoặc PDF của một/nhiều hóa đơn.
- **Tác nhân:** ACT-001, ACT-002, ACT-003.
- **Tiền điều kiện:** Có quyền tải.
- **Kích hoạt:** Chọn hóa đơn và loại tệp.
- **Luồng chính:**
  1. Hệ thống kiểm tra số lượng hóa đơn được chọn và tình trạng tệp tương ứng.
  2. Tải các hóa đơn đã có đủ dữ liệu.
  3. Với hóa đơn còn thiếu dữ liệu, hệ thống yêu cầu SYNC bổ sung.
  4. Đóng gói các tệp tải được và ghi nhận các hóa đơn không tải được.
- **Luồng thay thế:** Tải một hóa đơn hoặc tối đa 100 hóa đơn; tiếp tục tải phần thành công dù có dòng lỗi.
- **Ngoại lệ:** Vượt 100; XML không áp dụng/không tồn tại; SYNC lỗi hoặc Chờ phiên.
- **Hậu điều kiện:** Tệp được tải hoặc người dùng nhận thông báo/log.
- **BR:** 005,006,007,020. **FR:** INVOIC-FR-004.

### 3.5. INVOIC-UC-005 — Gán nhãn hóa đơn
- **Mục tiêu:** Gắn nhãn phân loại.
- **Tác nhân:** ACT-001, ACT-002, ACT-003.
- **Tiền điều kiện:** Có quyền; danh mục nhãn khả dụng.
- **Kích hoạt:** Chọn Gán nhãn.
- **Luồng chính:**
  1. Chọn một hoặc nhiều nhãn cần gán.
  2. Hệ thống bổ sung nhãn được chọn vào hóa đơn và giữ nguyên các nhãn đã có.
  3. Hệ thống hiển thị kết quả gán nhãn.
- **Luồng thay thế:** Tạo nhãn ngay trong hộp thoại; gỡ nhãn.
- **Ngoại lệ:** Nhãn không hợp lệ/trùng hoặc không đủ quyền.
- **Hậu điều kiện:** Tập nhãn được cập nhật.
- **BR:** 003,013,014. **FR:** INVOIC-FR-005.

### 3.6. INVOIC-UC-006 — Gán/Hủy ngày kê khai
- **Mục tiêu:** Ghi nhận hóa đơn vào kỳ kê khai hoặc bỏ ghi nhận.
- **Tác nhân:** ACT-001, ACT-002, ACT-003.
- **Tiền điều kiện:** Có quyền thao tác hóa đơn.
- **Kích hoạt:** Chọn Gán ngày kê khai/Hủy kê khai.
- **Luồng chính:**
  1. Khi gán ngày kê khai, chọn Ngày cấp mã hoặc Ngày lập.
  2. Xác nhận thao tác gán ngày kê khai.
  3. Hệ thống kiểm tra điều kiện và cảnh báo nếu hóa đơn bị hủy/thay thế.
  4. Hệ thống lưu ngày kê khai cho hóa đơn.
  5. Khi hủy ngày kê khai, người dùng xác nhận thao tác.
  6. Hệ thống đặt ngày kê khai của hóa đơn về rỗng.
- **Ngoại lệ:** Hóa đơn không có mã CQT không áp dụng Ngày cấp mã; hủy xác nhận thì không đổi dữ liệu.
- **Hậu điều kiện:** Ngày kê khai được lưu/xóa; tờ khai 01/GTGT đã lưu không bị sửa.
- **BR:** 009,010. **FR:** INVOIC-FR-006.

### 3.7. INVOIC-UC-007 — Quản lý tệp đính kèm chứng từ
- **Mục tiêu:** Lưu và truy xuất chứng từ đi kèm hóa đơn.
- **Tác nhân:** ACT-001, ACT-002, ACT-003.
- **Tiền điều kiện:** Có quyền truy cập hóa đơn.
- **Kích hoạt:** Mở khu vực tệp đính kèm.
- **Luồng chính:**
  1. Người dùng chọn tệp cần đính kèm.
  2. Hệ thống kiểm tra định dạng, dung lượng, số lượng tệp và quyền truy cập.
  3. Hệ thống lưu tệp theo cơ chế bảo vệ.
  4. Hệ thống hiển thị danh mục tệp để người dùng xem hoặc tải.
- **Luồng thay thế:** Tải PDF NCC theo quy tắc riêng; quản lý/xóa tệp theo phạm vi FS.
- **Ngoại lệ:** Định dạng không hỗ trợ, vượt giới hạn hoặc không đủ quyền.
- **Hậu điều kiện:** Tệp hợp lệ được gắn với hóa đơn.
- **BR:** 003,011,015. **FR:** INVOIC-FR-007.

### 3.8. INVOIC-UC-008 — Ghi chú nội bộ
- **Mục tiêu:** Ghi nhận thông tin trao đổi/hạch toán nội bộ.
- **Tác nhân:** ACT-001, ACT-002, ACT-003.
- **Tiền điều kiện:** Có quyền thao tác.
- **Kích hoạt:** Mở Ghi chú.
- **Luồng chính:**
  1. Người dùng nhập mới hoặc chỉnh sửa nội dung ghi chú, tối đa 500 ký tự.
  2. Người dùng thực hiện lưu ghi chú.
  3. Hệ thống cập nhật và hiển thị ghi chú.
- **Luồng thay thế:** Xóa trắng và lưu để gỡ.
- **Ngoại lệ:** Vượt giới hạn hoặc không có quyền thì không lưu.
- **Hậu điều kiện:** Ghi chú được cập nhật/gỡ.
- **BR:** 003,012. **FR:** INVOIC-FR-008.

### 3.9. INVOIC-UC-009 — In một hoặc nhiều hóa đơn
- **Mục tiêu:** Có bản thể hiện để in.
- **Tác nhân:** ACT-001, ACT-002, ACT-003.
- **Tiền điều kiện:** Có quyền xem/in.
- **Kích hoạt:** Chọn In.
- **Luồng chính:**
  1. Hệ thống kiểm tra dữ liệu chi tiết của hóa đơn.
  2. Nếu dữ liệu còn thiếu, hệ thống yêu cầu SYNC bổ sung.
  3. Hệ thống chọn bản thể hiện PDF theo thứ tự ưu tiên hoặc HTML.
  4. Hệ thống mở bản thể hiện để người dùng thực hiện lệnh in của trình duyệt.
- **Luồng thay thế:** In hàng loạt tối đa 100 hóa đơn.
- **Ngoại lệ:** SYNC lỗi/Chờ phiên thì bỏ qua hóa đơn lỗi và thông báo danh sách lỗi.
- **Hậu điều kiện:** Bản thể hiện được mở; dữ liệu không đổi.
- **BR:** 005,008,016,020. **FR:** INVOIC-FR-009.

### 3.10. INVOIC-UC-010 — Quản lý danh mục nhãn
- **Mục tiêu:** Duy trì danh mục nhãn.
- **Tác nhân:** ACT-001, ACT-002, ACT-003.
- **Tiền điều kiện:** Tài khoản thuế hợp lệ.
- **Kích hoạt:** Mở quản lý nhãn.
- **Luồng chính:**
  1. Người dùng chọn thao tác tạo mới, sửa hoặc xóa nhãn.
  2. Hệ thống kiểm tra tên nhãn bắt buộc, không trùng và không vượt quá 50 ký tự (đối với thao tác tạo/sửa).
  3. Hệ thống cập nhật danh mục nhãn theo thao tác hợp lệ.
- **Luồng thay thế:** Xóa nhãn đang dùng phải cảnh báo/xác nhận; đổi tên cập nhật trên hóa đơn đang gắn.
- **Ngoại lệ:** Tên trống, trùng hoặc quá 50 ký tự.
- **Hậu điều kiện:** Danh mục và liên kết nhãn được cập nhật.
- **BR:** 013,014. **FR:** INVOIC-FR-010.

### 3.11. INVOIC-UC-011 — Ẩn/Hiện cảnh báo
- **Mục tiêu:** Ẩn cảnh báo đã xác minh hoặc yêu cầu hiển thị lại để RISK đánh giá.
- **Tác nhân:** ACT-001, ACT-002, ACT-003.
- **Tiền điều kiện:** Có quyền; hóa đơn đang Cảnh báo và chưa ẩn khi thực hiện ẩn.
- **Kích hoạt:** Chọn Ẩn/Hiện cảnh báo.
- **Luồng chính:**
  1. Khi ẩn hàng loạt, người dùng chọn tối đa 100 hóa đơn.
  2. Người dùng xác nhận thao tác ẩn cảnh báo.
  3. Hệ thống đặt `hide_status = true` cho các hóa đơn đủ điều kiện.
  4. Khi hiện lại cảnh báo, hệ thống bỏ trạng thái ẩn (`hide_status`) để cảnh báo được hiển thị theo kết quả đánh giá hiện có.
- **Luồng thay thế:** Ẩn một hóa đơn từ chi tiết thực hiện ngay, không cần xác nhận.
- **Ngoại lệ:** Không chọn hóa đơn hoặc hóa đơn không ở trạng thái Cảnh báo; nếu đánh giá lại lỗi, giữ kết quả gần nhất.
- **Hậu điều kiện:** Kết quả hiển thị phản ánh hide_status/kết quả RISK; tthai và ttxly không đổi.
- **BR:** 003,017,021,022. **FR:** INVOIC-FR-011.

### 3.12. INVOIC-UC-012 — Xem thông tin liên quan của hóa đơn
- **Mục tiêu:** Xem nhanh 04/SS và hóa đơn có quan hệ thay thế/điều chỉnh.
- **Tác nhân:** ACT-001, ACT-002, ACT-003.
- **Tiền điều kiện:** Có quyền xem; dữ liệu liên quan đã đồng bộ nếu có.
- **Kích hoạt:** Chọn Thông tin liên quan hoặc nhấn trạng thái liên quan.
- **Luồng chính:**
  1. Người dùng yêu cầu xem thông tin liên quan của hóa đơn.
  2. Hệ thống hiển thị thông tin 04/SS gồm ngày thông báo, tính chất, lý do và tình trạng tiếp nhận CQT; hoặc danh sách hóa đơn liên quan đã được đồng bộ.
- **Luồng thay thế:** Đóng popup/cửa sổ và quay lại danh sách.
- **Ngoại lệ:** Không có dữ liệu thì thông báo; lỗi truy xuất thì hiển thị lỗi chung.
- **Hậu điều kiện:** Thông tin được hiển thị; dữ liệu không đổi.
- **BR:** 022,023. **FR:** INVOIC-FR-012.

### 3.13. INVOIC-UC-013 — Đồng bộ hóa đơn ngay
- **Mục tiêu:** Chủ động yêu cầu đồng bộ một luồng hóa đơn và theo dõi kết quả.
- **Tác nhân:** ACT-001 (Kế toán viên), ACT-003 (Đại lý/Kế toán dịch vụ), ACT-004 (Admin) trong phạm vi tài khoản thuế được phân quyền.
- **Tiền điều kiện:** Tài khoản có phiên CQT hợp lệ; luồng bật tại TAXACC.
- **Kích hoạt:** Chọn Đồng bộ ngay.
- **Luồng chính:**
  1. Người dùng chọn tài khoản thuế, loại hóa đơn, khoảng ngày và phạm vi dữ liệu cần đồng bộ.
  2. INVOIC kiểm tra yêu cầu theo BR-019.
  3. INVOIC gửi yêu cầu đồng bộ tới SYNC.
  4. Hệ thống nhận mã job từ SYNC.
  5. Người dùng theo dõi trạng thái job và hệ thống hiển thị thống kê kết quả.
- **Luồng thay thế:** Chọn nhiều loại thì gửi yêu cầu riêng; đóng hộp thoại không dừng job.
- **Ngoại lệ:** Khoảng ngày sai/tương lai/trước ngày bắt đầu luồng, phiên CQT không hợp lệ hoặc SYNC từ chối; yêu cầu trùng hiển thị job hiện có; Chờ phiên/quota hiển thị theo phản hồi SYNC.
- **Hậu điều kiện:** Job được tạo hoặc job hiện có hiển thị; không đổi last_sync_date; dữ liệu người dùng không bị ghi đè.
- **BR:** 003,019,020,021. **FR:** INVOIC-FR-013.

## 4. Quan hệ UC–FR–BR

| UC | FR | BR |
|---|---|---|
| UC-001 | FR-001 | BR-002,003,004,018,022 |
| UC-002 | FR-002 | BR-005,015,016,020,022 |
| UC-003 | FR-003 | BR-005,006,020 |
| UC-004 | FR-004 | BR-005,006,007,020 |
| UC-005 | FR-005 | BR-003,013,014 |
| UC-006 | FR-006 | BR-009,010 |
| UC-007 | FR-007 | BR-003,011,015 |
| UC-008 | FR-008 | BR-003,012 |
| UC-009 | FR-009 | BR-005,008,016,020 |
| UC-010 | FR-010 | BR-013,014 |
| UC-011 | FR-011 | BR-003,017,021,022 |
| UC-012 | FR-012 | BR-022,023 |
| UC-013 | FR-013 | BR-003,019,020,021 |

## 5. Điểm cần xác nhận

FS có chỗ mô tả thao tác sửa/xóa tệp đính kèm và ghi chú; DOC-05 chỉ giữ phạm vi có căn cứ trong BRD/FS. Chi tiết phân quyền riêng cho quản lý danh mục nhãn chưa được tách rõ trong nguồn, cần BA xác nhận trước baseline.
