# DOC-06 — Đặc tả Yêu cầu Phần mềm Phân hệ Quản lý Hóa đơn (INVOIC)

| Phiên bản | Ngày | Trạng thái | Căn cứ |
|---|---|---|---|
| 1.0 | 22/12/2026 | Draft for review | FS-INVOIC v0.2; BRD-INVOIC v0.2 |

## 1. Mục đích và quy ước

Tài liệu đặc tả hành vi hệ thống INVOIC phải cung cấp. Mỗi FR là một yêu cầu chức năng có thể truy vết tới UC và BR. Nội dung dưới đây không biến quy tắc nghiệp vụ thành thao tác người dùng; các ràng buộc BR được dẫn chiếu tại từng FR.

## 2. Danh mục Yêu cầu Chức năng

| FR ID | Tên yêu cầu | Hệ thống phải làm | UC | BR |
|---|---|---|---|---|
| INVOIC-FR-001 | Tra cứu và lọc danh sách hóa đơn | Hiển thị danh sách theo chiều/tài khoản/loại; hỗ trợ lọc kết hợp, phân trang, sắp xếp, tổng số và cấu hình cột. | UC-001 | BR-002,003,004,018,022 |
| INVOIC-FR-002 | Xem chi tiết bản thể hiện hóa đơn | Hiển thị PDF/HTML cùng thông tin người mua/bán, thanh toán, kết quả kiểm tra và tình trạng MST; hỗ trợ tra cứu CQT bằng CAPTCHA. | UC-002 | BR-005,015,016,020,022 |
| INVOIC-FR-003 | Xem XML gốc | Cho phép xem XML gốc ở chế độ chỉ đọc; yêu cầu SYNC bổ sung nếu thiếu theo điều kiện nghiệp vụ. | UC-003 | BR-005,006,020 |
| INVOIC-FR-004 | Tải hóa đơn đơn lẻ và hàng loạt | Cho phép tải XML/PDF; tối đa 100 hóa đơn/lần, xử lý dòng thiếu qua SYNC và tạo ZIP/log phần lỗi. | UC-004 | BR-005,006,007,020 |
| INVOIC-FR-005 | Gán nhãn hóa đơn | Cho phép gán/gỡ một hoặc nhiều nhãn cho một hoặc nhiều hóa đơn. | UC-005 | BR-003,013,014 |
| INVOIC-FR-006 | Gán/Hủy ngày kê khai | Cho phép gán ngày kê khai theo tiêu chí được hỗ trợ và hủy kê khai; cảnh báo trước khi gán hóa đơn bị hủy/thay thế. | UC-006 | BR-009,010 |
| INVOIC-FR-007 | Quản lý tệp đính kèm chứng từ | Cho phép tải lên, xem/tải và quản lý tệp chứng từ/PDF NCC theo giới hạn và quyền. | UC-007 | BR-003,011,015 |
| INVOIC-FR-008 | Ghi chú nội bộ | Cho phép tạo/cập nhật/xóa ghi chú nội bộ của hóa đơn. | UC-008 | BR-003,012 |
| INVOIC-FR-009 | In một hoặc nhiều hóa đơn | Cho phép mở bản thể hiện để in; tối đa 100 hóa đơn/lần và xử lý thiếu dữ liệu qua SYNC. | UC-009 | BR-005,008,016,020 |
| INVOIC-FR-010 | Quản lý danh mục nhãn | Cho phép tạo, đổi tên và xóa nhãn phục vụ phân loại hóa đơn. | UC-010 | BR-013,014 |
| INVOIC-FR-011 | Ẩn/Hiện cảnh báo | Cho phép ẩn cảnh báo đã xác minh và hiện lại để RISK đánh giá; bảo toàn trạng thái nghiệp vụ gốc. | UC-011 | BR-003,017,021,022 |
| INVOIC-FR-012 | Xem thông tin liên quan của hóa đơn | Cho phép xem nhanh thông tin 04/SS và danh sách hóa đơn thay thế/điều chỉnh liên quan đã đồng bộ. | UC-012 | BR-022,023 |
| INVOIC-FR-013 | Đồng bộ hóa đơn ngay | Cho phép tạo yêu cầu đồng bộ theo tài khoản, loại hóa đơn, khoảng ngày và phạm vi; theo dõi job do SYNC thực hiện. | UC-013 | BR-003,019,020,021 |

## 3. Đặc tả chi tiết Yêu cầu Chức năng

### 3.1. INVOIC-FR-001 — Tra cứu và lọc danh sách hóa đơn
- **Mô tả:** Hiển thị danh sách theo tài khoản, chiều mua vào/bán ra và loại thường/MTT; cho phép lọc kết hợp các tiêu chí trong FS.
- **Đầu vào:** Tài khoản; chiều/loại; khoảng ngày lập/ngày ký; MST/tên đối tác; trạng thái hóa đơn/kê khai/CQT; ký hiệu mẫu số; số/ký hiệu; kết quả kiểm tra; nhãn.
- **Xử lý:** Kiểm tra quyền và điều kiện lọc; truy vấn; trả kết quả phân trang, tổng số và tổng tiền theo FS. Hỗ trợ sắp xếp và cấu hình cột lưu tại trình duyệt.
- **Đầu ra:** Danh sách phù hợp, tổng số bản ghi và thông báo không có dữ liệu/lỗi đầu vào.
- **BR:** 002,003,004,018,022. **AC:** AC-001.

### 3.2. INVOIC-FR-002 — Xem chi tiết bản thể hiện hóa đơn
- **Mô tả:** Hiển thị bản thể hiện hóa đơn và dữ liệu kiểm tra liên quan.
- **Đầu vào:** Định danh hóa đơn; CAPTCHA khi chủ động tra cứu CQT.
- **Xử lý:** Kiểm tra dữ liệu chi tiết; nếu thiếu thì yêu cầu SYNC theo BR-005 và theo dõi trạng thái; chọn PDF theo BR-016, nếu không có PDF thì hiển thị HTML. Hiển thị thông tin người bán/mua, thanh toán, kết quả kiểm tra và tình trạng MST.
- **Đầu ra:** Màn hình chi tiết; thông báo trạng thái đồng bộ/tra cứu.
- **BR:** 005,015,016,020,022. **AC:** FS chưa tách AC ID độc lập; cần bổ sung kịch bản nghiệm thu (xem DOC-07).

### 3.3. INVOIC-FR-003 — Xem XML gốc
- **Mô tả:** Cho phép xem XML gốc ở chế độ chỉ đọc.
- **Đầu vào:** Định danh hóa đơn.
- **Xử lý:** Kiểm tra XML; nếu thiếu thì yêu cầu SYNC bổ sung. Ưu tiên XML CQT. Chặn yêu cầu với hóa đơn không mã gửi bảng tổng hợp; nếu SYNC trả không có tệp thì thông báo không có XML.
- **Đầu ra:** XML hoặc thông báo không có XML/lỗi/Chờ phiên.
- **BR:** 005,006,020. **AC:** FS chưa tách AC ID độc lập; cần bổ sung.

### 3.4. INVOIC-FR-004 — Tải hóa đơn đơn lẻ và hàng loạt
- **Mô tả:** Cung cấp tải XML hoặc PDF cho một/nhiều hóa đơn.
- **Đầu vào:** Danh sách ID hóa đơn; loại tệp XML/PDF.
- **Xử lý:** Kiểm tra tối đa 100 hóa đơn/lần; xử lý từng dòng; yêu cầu SYNC bổ sung dòng thiếu; tạo ZIP cho phần tải được và log phần lỗi. XML BTH bị bỏ qua theo BR-006/007.
- **Đầu ra:** Tệp đơn lẻ hoặc ZIP và log danh sách không tải được.
- **BR:** 005,006,007,020. **AC:** INVOIC-AC-002.

### 3.5. INVOIC-FR-005 — Gán nhãn hóa đơn
- **Mô tả:** Cho phép gán/gỡ nhãn trên một hoặc nhiều hóa đơn.
- **Đầu vào:** Danh sách hóa đơn và nhãn.
- **Xử lý:** Bổ sung nhãn được chọn, bảo toàn nhãn hiện có; kiểm tra quyền và tính hợp lệ của nhãn.
- **Đầu ra:** Danh sách nhãn cập nhật trên hóa đơn.
- **BR:** 003,013,014. **AC:** INVOIC-AC-005.

### 3.6. INVOIC-FR-006 — Gán/Hủy ngày kê khai
- **Mô tả:** Cho phép gán hoặc hủy ngày kê khai của hóa đơn.
- **Đầu vào:** Hóa đơn; tiêu chí Ngày cấp mã hoặc Ngày lập; thao tác hủy nếu có.
- **Xử lý:** Kiểm tra tiêu chí áp dụng; cảnh báo hóa đơn bị hủy/thay thế trước khi gán; lưu ngày kê khai hoặc đặt rỗng sau xác nhận hủy. Không sửa tờ khai 01/GTGT đã lưu.
- **Đầu ra:** Ngày kê khai/trạng thái hiển thị được cập nhật.
- **BR:** 009,010. **AC:** INVOIC-AC-003, INVOIC-AC-004.

### 3.7. INVOIC-FR-007 — Quản lý tệp đính kèm chứng từ
- **Mô tả:** Cho phép tải lên và truy xuất tệp chứng từ/PDF NCC gắn với hóa đơn.
- **Đầu vào:** Hóa đơn; tệp; thao tác xem/tải/quản lý.
- **Xử lý:** Kiểm tra định dạng, dung lượng, số lượng và quyền; lưu trữ mã hóa; chỉ cung cấp tệp cho người có quyền.
- **Đầu ra:** Danh sách tệp và tệp được xem/tải khi hợp lệ.
- **BR:** 003,011,015. **AC:** FS chưa tách AC ID độc lập cho toàn bộ vòng đời tệp; cần bổ sung.

### 3.8. INVOIC-FR-008 — Ghi chú nội bộ
- **Mô tả:** Cho phép lưu một ghi chú nội bộ trên mỗi hóa đơn.
- **Đầu vào:** Định danh hóa đơn và nội dung ghi chú.
- **Xử lý:** Kiểm tra giới hạn 500 ký tự; cập nhật nội dung; xóa ghi chú khi lưu nội dung rỗng.
- **Đầu ra:** Ghi chú mới/cập nhật hoặc ghi chú đã gỡ.
- **BR:** 003,012. **AC:** FS chưa tách AC ID độc lập; cần bổ sung.

### 3.9. INVOIC-FR-009 — In một hoặc nhiều hóa đơn
- **Mô tả:** Mở bản thể hiện để người dùng in bằng trình duyệt.
- **Đầu vào:** Một/nhiều hóa đơn, tối đa 100.
- **Xử lý:** Kiểm tra dữ liệu chi tiết; yêu cầu SYNC nếu thiếu; chọn bản thể hiện theo BR-016; bỏ qua dòng lỗi/Chờ phiên và tổng hợp lỗi.
- **Đầu ra:** Tài liệu mở để in và thông báo các hóa đơn không xử lý được.
- **BR:** 005,008,016,020. **AC:** FS chưa tách AC ID độc lập; cần bổ sung.

### 3.10. INVOIC-FR-010 — Quản lý danh mục nhãn
- **Mô tả:** Cho phép tạo, đổi tên và xóa nhãn.
- **Đầu vào:** Tên/định danh nhãn và thao tác.
- **Xử lý:** Kiểm tra tên bắt buộc, không trùng, tối đa 50 ký tự; cảnh báo/xác nhận khi xóa nhãn đang dùng; cập nhật tên trên hóa đơn liên quan.
- **Đầu ra:** Danh mục nhãn và liên kết được cập nhật.
- **BR:** 013,014. **AC:** INVOIC-AC-006.

### 3.11. INVOIC-FR-011 — Ẩn/Hiện cảnh báo
- **Mô tả:** Cho phép ẩn cảnh báo đã xác minh và hiện lại để RISK đánh giá.
- **Đầu vào:** Một/nhiều hóa đơn; thao tác ẩn/hiện.
- **Xử lý:** Khi ẩn, đặt hide_status=true nhưng không đổi tthai/ttxly; giới hạn 100 hóa đơn/lần và xác nhận thao tác hàng loạt. Khi hiện, bỏ cờ và yêu cầu RISK đánh giá lại; nếu lỗi, giữ kết quả gần nhất.
- **Đầu ra:** Kết quả kiểm tra hiển thị theo cờ ẩn và kết quả RISK.
- **BR:** 003,017,021,022. **AC:** INVOIC-AC-007.

### 3.12. INVOIC-FR-012 — Xem thông tin liên quan của hóa đơn
- **Mô tả:** Cho phép xem nhanh thông tin 04/SS và danh sách hóa đơn liên quan.
- **Đầu vào:** Định danh hóa đơn.
- **Xử lý:** Truy xuất 04/SS, hiển thị ngày thông báo, tính chất, lý do, tình trạng tiếp nhận CQT; hiển thị danh sách hóa đơn thay thế/điều chỉnh/bị thay thế/bị điều chỉnh đã đồng bộ.
- **Đầu ra:** Thông tin xem nhanh hoặc thông báo không có dữ liệu/lỗi.
- **BR:** 022,023. **AC:** INVOIC-AC-008.

### 3.13. INVOIC-FR-013 — Đồng bộ hóa đơn ngay
- **Mô tả:** Tiếp nhận lựa chọn đồng bộ thủ công, kiểm tra điều kiện và gửi yêu cầu cho SYNC; INVOIC không tự thực thi đồng bộ CQT.
- **Đầu vào:** Tài khoản thuế, loại/luồng hóa đơn, khoảng ngày, phạm vi dữ liệu (Danh sách/Chi tiết/XML).
- **Xử lý:** Lấy cấu hình/phiên/ngày bắt đầu từ TAXACC; chỉ cho chọn luồng bật; kiểm tra khoảng ngày và quyền; gửi yêu cầu riêng cho từng loại nếu chọn nhiều; nhận mã job và theo dõi API trạng thái; hiển thị kết quả SYNC trả về.
- **Đầu ra:** Mã job, tiến độ, kết quả và thống kê thiếu chi tiết/XML/không tải được hoặc thông báo lỗi.
- **BR:** 003,019,020,021. **AC:** INVOIC-AC-009.

## 4. Yêu cầu phi chức năng tham chiếu

| NFR ID | Nhóm | Yêu cầu | FR áp dụng |
|---|---|---|---|
| NFR-01 | Hiệu năng | Tìm kiếm/lọc phản hồi nhanh trên tập hóa đơn lớn; tải ZIP ổn định với 100 hóa đơn; mục tiêu ưu tiên đồng bộ chi tiết ≤ 5 giây. | FR-001,002,004,009 |
| NFR-02 | Độ tin cậy | Không mất/ghi đè dữ liệu kế toán (kê khai, nhãn, ghi chú, hide_status) khi đồng bộ lại/lỗi giữa chừng; thao tác hàng loạt báo rõ từng hóa đơn. | FR-004–FR-011 |
| NFR-03 | Nhất quán | Chiều/loại hóa đơn và số liệu kê khai nhất quán giữa INVOIC và REPORT. | FR-001,006 |
| NFR-04 | Bảo mật | Phân quyền theo MST; tệp đính kèm mã hóa, chặn tệp thực thi; chỉ người có quyền được xem/tải tệp và XML/PDF. | FR-001,002,004,007,011,013 |
| NFR-05 | Khả năng sử dụng | Giữ tên nút/vị trí thao tác chính như v1; thông báo lỗi/cảnh báo rõ nguyên nhân và cách khắc phục. | FR-001–FR-013 |
| NFR-06 | Tương thích | Hỗ trợ Chrome, Firefox; in/xem trước dùng lệnh in trình duyệt. | FR-001–FR-013 |

## 5. Ma trận truy vết

| FR | UC | BR |
|---|---|---|
| FR-001 | UC-001 | BR-002,003,004,018,022 |
| FR-002 | UC-002 | BR-005,015,016,020,022 |
| FR-003 | UC-003 | BR-005,006,020 |
| FR-004 | UC-004 | BR-005,006,007,020 |
| FR-005 | UC-005 | BR-003,013,014 |
| FR-006 | UC-006 | BR-009,010 |
| FR-007 | UC-007 | BR-003,011,015 |
| FR-008 | UC-008 | BR-003,012 |
| FR-009 | UC-009 | BR-005,008,016,020 |
| FR-010 | UC-010 | BR-013,014 |
| FR-011 | UC-011 | BR-003,017,021,022 |
| FR-012 | UC-012 | BR-022,023 |
| FR-013 | UC-013 | BR-003,019,020,021 |

## 6. Điểm cần xác nhận trước baseline

1. FS có một số tham chiếu BR không đồng nhất với danh mục BR-001…BR-023 trong BRD; cần BA xác nhận mapping chính thức.
2. FS-INVOIC v0.2 không cung cấp mức ưu tiên cho đủ 13 FR; không tự gán mức ưu tiên baseline.
3. Với FR-002, FR-003, FR-007, FR-008 và FR-009, FS chưa tách AC độc lập đầy đủ; DOC-07 ghi rõ phần còn thiếu, không suy diễn.
