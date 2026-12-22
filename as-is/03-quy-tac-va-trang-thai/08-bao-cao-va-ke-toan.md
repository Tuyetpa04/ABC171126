# Quy tắc báo cáo, kết xuất và tờ khai 01/GTGT

[Danh mục quy tắc và trạng thái](README.md)

<!-- Ghi điều kiện xuất và giới hạn từng báo cáo riêng để không mặc định mọi file Excel đều lấy hết dữ liệu hoặc cùng validation. -->

**Luồng liên quan:** [09-bao-cao-va-ke-toan](../02-luong-nghiep-vu/09-bao-cao-va-ke-toan.md).

## Quy tắc theo chức năng

| Mã quy tắc | Chức năng | Điều kiện / quy tắc trong source | FE cho phép, chặn hoặc xử lý | Căn cứ |
|---|---|---|---|---|
| `R-RPT-001` | Bảng kê hóa đơn — chưa có tài khoản | account chưa có giá trị tại getList của BangKe. | Trả items rỗng và totalRecords=0; không gọi getData của báo cáo. | [app/bao-cao/BangKe.tsx](../../../src/app/bao-cao/BangKe.tsx) |
| `R-RPT-002` | Bảng kê điều chỉnh/thay thế | Trang HoaDonMuaDcTt cấu hình defaultFilter tthai=[4,5]. | Dùng bộ lọc mặc định hóa đơn mua vào đã bị thay thế/điều chỉnh; không gán mặc định đó cho bảng kê thường. | [app/bao-cao/hoa-don-mua-dc-tt/index.tsx](../../../src/app/bao-cao/hoa-don-mua-dc-tt/index.tsx) |
| `R-RPT-003` | Xuất kế toán — form | valid() trả false. | Dừng apply trước getBangKe; các trường required theo cấu hình form, không đồng nhất với bảng kê chung. | [app/bao-cao/bang-ke-pmkt/index.tsx](../../../src/app/bao-cao/bang-ke-pmkt/index.tsx) |
| `R-RPT-004` | Xuất kế toán — không có hóa đơn | API getBangKe trả items rỗng/thiếu. | Báo Không tìm thấy hóa đơn và return, không xuất workbook trống như kết quả thành công. | [app/bao-cao/bang-ke-pmkt/index.tsx](../../../src/app/bao-cao/bang-ke-pmkt/index.tsx) |
| `R-RPT-005` | Xuất kế toán — thiếu chi tiết | `!item.detail?.hdhhdvu && !item.detail_id`. | Đưa vào invoiceFail, mở cửa sổ thiếu chi tiết và dừng trước exportExcel. Không thay điều kiện AND này bằng OR. | [app/bao-cao/bang-ke-pmkt/index.tsx](../../../src/app/bao-cao/bang-ke-pmkt/index.tsx) |
| `R-RPT-006` | Bổ sung chi tiết trước xuất | Promise.allSettled các lần crawl. | Đếm fulfilled; còn reject thì giữ dòng lỗi/lý do, đủ thành công thì đóng danh sách thiếu. Handler không tự gọi exportExcel ngay khi đóng. | [app/bao-cao/bang-ke-pmkt/index.tsx](../../../src/app/bao-cao/bang-ke-pmkt/index.tsx) |
| `R-RPT-007` | Sắp xếp cấu hình xuất | onRowReorder lọc row.type bằng type tab và row.user bằng me._id. | Chỉ gửi các id lọc được tới Service.sort; không gửi mọi dòng đang nhìn thấy. | [app/bao-cao/bang-ke-pmkt/config/Config.tsx](../../../src/app/bao-cao/bang-ke-pmkt/config/Config.tsx) |
| `R-RPT-008` | Xóa cấu hình xuất | Người dùng xác nhận doDelete. | Mới DELETE cấu hình; không đồng nhất với xóa hóa đơn hoặc dữ liệu báo cáo. | [app/bao-cao/bang-ke-pmkt/config/Config.tsx](../../../src/app/bao-cao/bang-ke-pmkt/config/Config.tsx) |
| `R-RPT-009` | Lưu tờ khai 01/GTGT — địa điểm | ct10 có giá trị, độ dài 5. | Yêu cầu đúng 5 chữ số; sai thì đặt valid=false và không lưu. | [app/bao-cao/to-khai-thue/Crup.tsx](../../../src/app/bao-cao/to-khai-thue/Crup.tsx) |
| `R-RPT-010` | Lưu tờ khai 01/GTGT — MST | ct10 có giá trị và độ dài khác 5. | Dùng validateTaxCode của thư viện; không đạt thì không lưu. ct10 rỗng không bị riêng nhánh này chặn. | [app/bao-cao/to-khai-thue/Crup.tsx](../../../src/app/bao-cao/to-khai-thue/Crup.tsx) |
| `R-RPT-011` | Lưu tờ khai 01/GTGT — đang gửi | Chỉ chạy nhánh lưu khi !submitting và valid. | Có display._id thì update, còn lại create và gắn period; không tự suy đây là thao tác nộp CQT. | [app/bao-cao/to-khai-thue/Crup.tsx](../../../src/app/bao-cao/to-khai-thue/Crup.tsx) |
| `R-RPT-012` | Tờ khai — điều kiện phụ lục comment | Đoạn chặn thiếu dữ liệu phụ lục ở đầu onSave đang comment. | Không ghi thành business gate đang thực thi. | [app/bao-cao/to-khai-thue/Crup.tsx](../../../src/app/bao-cao/to-khai-thue/Crup.tsx) |
| `R-RPT-013` | Báo cáo TNCN — ngày | Thiếu ngày thì resolvePeriodDates; from sau to thì lỗi. | Báo và không search; helper preset có nhánh cap đến ngày về hôm nay. | [app/bao-cao/chung-tu-tncn/Filter.tsx](../../../src/app/bao-cao/chung-tu-tncn/Filter.tsx) |
| `R-RPT-014` | Báo cáo TNCN — ký hiệu | ky_hieu sau trim dài hơn 50. | Chặn với thông báo Ký hiệu tối đa 50 ký tự. | [app/bao-cao/chung-tu-tncn/Filter.tsx](../../../src/app/bao-cao/chung-tu-tncn/Filter.tsx) |
| `R-RPT-015` | Báo cáo TNCN — MST đơn vị | Có mst_don_vi sau trim nhưng isValidMstDonVi trả false. | Chặn trước search; không mặc định dùng validator định danh cá nhân cho trường đơn vị. | [app/bao-cao/chung-tu-tncn/Filter.tsx](../../../src/app/bao-cao/chung-tu-tncn/Filter.tsx) |
| `R-RPT-016` | Báo cáo TNCN — định danh NNT | Có mst_nnt sau trim và validateTaxCodeOrId trả false. | Chặn trước search; giá trị rỗng được bỏ qua theo form. | [app/bao-cao/chung-tu-tncn/Filter.tsx](../../../src/app/bao-cao/chung-tu-tncn/Filter.tsx) |
| `R-RPT-017` | Báo cáo TNCN — chọn trạng thái | Tập trạng thái đi qua normalizeReportTrangThaiSelection. | ALL là lựa chọn bỏ lọc, không phải trạng thái chứng từ; bộ lựa chọn hiện không có Hủy. | [app/bao-cao/chung-tu-tncn/buildFilters.ts](../../../src/app/bao-cao/chung-tu-tncn/buildFilters.ts) |
| `R-RPT-018` | Xuất báo cáo TNCN — số dòng | CHUNG_TU_REPORT_MAX_ROWS=10000; totalRecords lớn hơn giới hạn. | Xuất các dòng đầu theo giới hạn và cảnh báo; không khẳng định file gồm đủ totalRecords. | [app/bao-cao/chung-tu-tncn/index.tsx](../../../src/app/bao-cao/chung-tu-tncn/index.tsx) |

## Trạng thái và phép tính cần giữ đúng ngữ cảnh

| Nội dung | Căn cứ mô tả hiện trạng |
|---|---|
| tthai=4,5 trong báo cáo điều chỉnh/thay thế. | Bộ lọc của báo cáo, không phải thao tác FE chuyển tthai sang 4/5. |
| ttxly=6 trong xuất kế toán. | Code có nhánh xử lý tổng tiền; danh mục ttxly ghi Tổng cục thuế đã nhận không mã. Không quy mọi bản ghi mã 6 thành hóa đơn bảng tổng hợp chỉ theo comment. |
| Không có metadata tổng hợp. | BangKe đặt footerValue về object rỗng; không giữ tổng cũ như số liệu của bộ lọc mới. |
| Mẫu xuất và chỉ tiêu tờ khai. | Là các phép ánh xạ/tính trong FE; tài liệu này không xác nhận tính tuân thủ pháp lý hoặc đối soát số liệu production. |

Căn cứ: [BangKe](../../../src/app/bao-cao/BangKe.tsx), [xuất kế toán](../../../src/app/bao-cao/bang-ke-pmkt/index.tsx), [tờ khai](../../../src/app/bao-cao/to-khai-thue/Crup.tsx).
