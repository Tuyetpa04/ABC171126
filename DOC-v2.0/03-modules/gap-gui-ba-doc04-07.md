# Gap DOC-04–07 
**24/12/2026** · Module: INVOIC, RISK, SYNC, TAXACC, TBSS

## Bảng gap và quyết định

| # | Gap (tóm tắt) | Quyết định BA |
|---|----------------|---------------|
| 1 | **SYNC FR:** DOC-06 có **10** FR; FS / DOC-05·07 còn **9** FR (gộp danh sách+chi tiết ở FR-003…). BE đang theo DOC-06. | |
| 2 | **SYNC BR:** DOC-04 có BR-001–006, BR-008–017; **không BR-007**. DOC-05·06·07/FS/BRD còn tham chiếu bộ BR cũ. | Đã đồng bộ trace DOC-05 và danh mục BRD theo DOC-04; sửa trace FR trong DOC-04; chuyển tham chiếu BR-025/026 về BR-003; loại BR-023 khỏi danh mục vì đây là yêu cầu cung cấp dữ liệu/API, không phải BR độc lập. BR-007 cũ đã nằm trong BR-004; BR-018–022/024 được thay thế hoặc phân rã vào các BR hiện hành. |
| 3 | **RISK:** DOC-06 đổi nghĩa FR-001–009 so với FS (vd. FR-001=sự kiện, FR-002=MST). Hủy: DOC-04/06 `tthai=6` vs DOC-07 `tthai=4`. DOC-07 map AC↔FR lệch. AC-001 “chặn kê khai” vs BR-002. BR-009 **6** nhóm vs FR-008 **5** nhóm. | |
| 4 | **TAXACC đăng nhập tự động:** BR-007 / FS FR-007 **toàn hệ** vs DOC-06 FR-007 / AC-008 **theo tài khoản**. | |
| 5 | **TAXACC phiên:** FS gộp FR-010; DOC-06 tách FR-010 (phiên cho SYNC) và FR-011 (báo đổi luồng). | |
| 6 | **Event:** TBSS-FR-006 (từ INVOIC) vs SYNC-BR-013 (sau commit SYNC); RISK cùng nhánh commit. | |
| 7 | **Ngày kê khai:** INVOIC-BR-009 (tay: ngày cấp mã / ngày lập) vs TAXACC-BR-010/011 (sync, thêm ngày ký). SYNC-BR-003: không ghi đè field INVOIC (hide_status, nhãn…). | |
| 8 | **INVOIC / TBSS:** Số FR trùng FS; không lệch nghĩa lớn ngoài mục 6–7. | Xác nhận hoặc ghi ngoại lệ |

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