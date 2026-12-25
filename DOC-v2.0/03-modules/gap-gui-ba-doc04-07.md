# Gap DOC-04–07 
**24/12/2026** · Module: INVOIC, RISK, SYNC, TAXACC, TBSS

## Bảng gap và quyết định

| # | Gap (tóm tắt) | Quyết định BA |
|---|----------------|---------------|
| 1 | **SYNC FR:** DOC-06 có **10** FR; FS / DOC-05·07 còn **9** FR (gộp danh sách+chi tiết ở FR-003…). BE đang theo DOC-06. | Giữ 10 FR theo DOC-06. FR-003 là danh sách hóa đơn; FR-004 là chi tiết hóa đơn và XML. Các FR còn lại giữ nội dung theo DOC-06. Cập nhật DOC-05, DOC-07 và FS để thống nhất ánh xạ 10 FR. |
| 2 | **SYNC BR:** DOC-04 có BR-001–006, BR-008–017; **không BR-007**. DOC-05·06·07 vẫn cite BR-018–026 (BRD cũ). BR-021→BR-001/015; BR-025/026→BR-003 (+ TAXACC-BR-011); BR-018→BR-013; BR-023→DOC-06 §3.2.3. | Giữ nội dung nghiệp vụ của 16 BR hiện có trong DOC-04; đánh số liên tục từ BR-001 đến BR-016, không để khoảng trống. Cập nhật các trích dẫn BR tương ứng trong DOC-05, DOC-06, DOC-07 và FS. |
| 3 | **RISK:** DOC-06 đổi nghĩa FR-001–009 so với FS (vd. FR-001=sự kiện, FR-002=MST). Hủy: DOC-04/06 `tthai=6` vs DOC-07 `tthai=4`. DOC-07 map AC↔FR lệch. AC-001 “chặn kê khai” vs BR-002. BR-009 **6** nhóm vs FR-008 **5** nhóm. | Giữ ý nghĩa và thứ tự FR theo DOC-06. Trạng thái hóa đơn bị hủy sử dụng `tthai=6`. Thống nhất 5 nhóm kiểm tra giữa BR-009, FR-008 và DOC-07. DOC-07 sử dụng AC-001–AC-009 và trace về FR-001–FR-009 tương ứng. |
| 4 | **TAXACC đăng nhập tự động:** BR-007 / FS FR-007 **toàn hệ** vs DOC-06 FR-007 / AC-008 **theo tài khoản**. | Cấu hình bật/tắt đăng nhập tự động CQT độc lập theo từng tài khoản thuế. Thay đổi cấu hình của một tài khoản không làm ảnh hưởng tài khoản khác. Cập nhật DOC-04 và FS thống nhất với DOC-06. |
| 5 | **TAXACC phiên:** FS gộp FR-010; DOC-06 tách FR-010 (phiên cho SYNC) và FR-011 (báo đổi luồng). | Giữ TAXACC-FR-010 về cung cấp thông tin tài khoản/phiên CQT cho SYNC; bỏ TAXACC-FR-011. Gộp nội dung thông báo thay đổi cấu hình luồng vào TAXACC-FR-002. DOC-07 AC-012 trace về TAXACC-FR-002. |
| 6 | **Event:** TBSS-FR-006 (từ INVOIC) vs SYNC-BR-013 (sau commit SYNC); RISK cùng nhánh commit. | SYNC phát event sau khi commit thành công theo SYNC-BR-012. TBSS-FR-006 và RISK nhận event từ SYNC; INVOIC không phát event riêng cho luồng liên kết 04/SS. Module nhận event tự quyết định xử lý nghiệp vụ tiếp theo. |
| 7 | **Ngày kê khai:** INVOIC-BR-009 (tay: ngày cấp mã / ngày lập) vs TAXACC-BR-010/011 (sync, thêm ngày ký). SYNC-BR-003: không ghi đè field INVOIC (hide_status, nhãn…). | Tách hai luồng: SYNC tự động gán ngày kê khai khi đồng bộ hóa đơn mới theo cấu hình tài khoản thuế, với các lựa chọn Ngày ký, Ngày lập, Ngày cấp mã; INVOIC cho phép người dùng chủ động gán ngày kê khai cho một hoặc nhiều hóa đơn đã có trong hệ thống, với các lựa chọn Ngày lập, Ngày cấp mã. Theo SYNC-BR-003, chỉ gán ngày khi tạo hóa đơn mới; khi đồng bộ lại không ghi đè `nkekhai`, `hide_status`, nhãn và dữ liệu do người dùng quản lý. |
| 8 | **INVOIC / TBSS:** Số FR trùng FS; không lệch nghĩa lớn ngoài mục 6–7. | Giữ nguyên số lượng, ID và chủ đề FR hiện có: INVOIC-FR-001–013 và TBSS-FR-001–006. Chỉ cập nhật nội dung mô tả liên quan đến các quyết định tại Gap 6 và Gap 7; không đổi ID hoặc chủ đề của các FR. |

## SYNC — ánh xạ FR (nếu chốt theo DOC-06)

| FS cũ | DOC-06 |
|-------|--------|
| FR-003 danh sách+chi tiết | FR-003 + FR-004 |
| FR-004 bổ sung | FR-005 |
| FR-005 04/SS | FR-006 |
| FR-006–009 | FR-007–010 |
| FR-001/002 | Giữ |

## RISK — ánh xạ nghĩa FR (DOC-06)

| FR | Nội dung DOC-06 | Gần FS cũ |
|----|-----------------|-----------|
| 001 | Sự kiện / kích hoạt | ~ FR-009 |
| 002 | Tình trạng MST | ~ FR-001 |
| 009 | Tra cứu MST/CCCD | ~ FR-002 |
| 003–008 | Giữ chủ đề, đối chiếu từng dòng DOC-06 | |

## Sau khi chốt

BA cập nhật DOC-04–07 (hoặc file quyết định kèm bảng trên) → BE chỉnh citation / mở GĐ1.