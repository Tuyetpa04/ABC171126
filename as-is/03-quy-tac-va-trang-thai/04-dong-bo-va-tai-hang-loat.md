# Quy tắc đồng bộ hóa đơn và tải nhiều file

[Danh mục quy tắc và trạng thái](README.md)

<!-- Tách trạng thái chunk, trạng thái dòng và trạng thái tải file để không gộp các giá trị pending hoặc success của những tác vụ khác nhau. -->

**Luồng liên quan:** [05-dong-bo-hoa-don](../02-luong-nghiep-vu/05-dong-bo-hoa-don.md), [04-hoa-don](../02-luong-nghiep-vu/04-hoa-don.md), [06-chung-tu-tncn](../02-luong-nghiep-vu/06-chung-tu-tncn.md).

## Quy tắc theo chức năng

| Mã quy tắc | Chức năng | Điều kiện / quy tắc trong source | FE cho phép, chặn hoặc xử lý | Căn cứ |
|---|---|---|---|---|
| `R-SYNC-001` | Đồng bộ danh sách hóa đơn — loại | Chuẩn hóa selectedInvoiceTypes và chỉ giữ loại nằm trong getEnabledCrawlInvoiceTypes của tài khoản. | Không còn loại hợp lệ thì chặn Chưa chọn loại hóa đơn cần đồng bộ. | [app/tai-khoan-thue/DialogSyncInvoiceNow.tsx](../../../src/app/tai-khoan-thue/DialogSyncInvoiceNow.tsx) |
| `R-SYNC-002` | Đồng bộ danh sách hóa đơn — ngày bắt đầu | Nếu minDate có giá trị thì cả fromDate/toDate không được trước ngày đó. | Chặn với message nêu ngày bắt đầu cấu hình. | [app/tai-khoan-thue/DialogSyncInvoiceNow.tsx](../../../src/app/tai-khoan-thue/DialogSyncInvoiceNow.tsx) |
| `R-SYNC-003` | Đồng bộ danh sách hóa đơn — thứ tự ngày | fromDate phải cùng hoặc trước toDate. | Sai thứ tự thì return trước crawl. | [app/tai-khoan-thue/DialogSyncInvoiceNow.tsx](../../../src/app/tai-khoan-thue/DialogSyncInvoiceNow.tsx) |
| `R-SYNC-004` | Đồng bộ danh sách hóa đơn — ngày tương lai | Một trong hai mốc sau hôm nay theo đơn vị day. | Chặn Không đồng bộ dữ liệu tương lai. | [app/tai-khoan-thue/DialogSyncInvoiceNow.tsx](../../../src/app/tai-khoan-thue/DialogSyncInvoiceNow.tsx) |
| `R-SYNC-005` | Đồng bộ danh sách hóa đơn — độ dài | Chênh lệch toDate-fromDate lớn hơn 30 ngày. | Chặn thông báo quá giới hạn 31 ngày; ghi đúng phép tính code thay vì tự quy về 30 ngày bao gồm hai đầu. | [app/tai-khoan-thue/DialogSyncInvoiceNow.tsx](../../../src/app/tai-khoan-thue/DialogSyncInvoiceNow.tsx) |
| `R-SYNC-006` | Đồng bộ danh sách hóa đơn — token | selectedAccount không có token. | Chặn và yêu cầu đăng nhập tài khoản trước đồng bộ. | [app/tai-khoan-thue/DialogSyncInvoiceNow.tsx](../../../src/app/tai-khoan-thue/DialogSyncInvoiceNow.tsx) |
| `R-SYNC-007` | Đồng bộ chi tiết hóa đơn | Thiếu khoảng ngày, thiếu token hoặc không có loại được bật. | Handler chi tiết có các gate riêng và return; không chỉ dựa vào disabled của nút. | [app/tai-khoan-thue/DialogSyncInvoiceNow.tsx](../../../src/app/tai-khoan-thue/DialogSyncInvoiceNow.tsx) |
| `R-SYNC-008` | Đồng bộ XML hóa đơn | Thiếu khoảng ngày, thiếu token hoặc không có loại được bật. | Handler XML chặn trước khi dựng/gọi bộ điều phối. | [app/tai-khoan-thue/DialogSyncInvoiceNow.tsx](../../../src/app/tai-khoan-thue/DialogSyncInvoiceNow.tsx) |
| `R-SYNC-009` | Điều phối overlap | Lượt phát cách nhau theo cấu hình; không đợi request trước kết thúc. | Sau khi request cuối kết thúc, nhánh điều phối hủy các request trước còn pending và gán lỗi tương ứng. | [app/hoa-don/staggered-invoice-crawls.ts](../../../src/app/hoa-don/staggered-invoice-crawls.ts) |
| `R-SYNC-010` | Điều phối sequential | Đợi từng request hoàn tất rồi chờ giữa các lượt. | Lịch phát khác overlap; không đồng nhất hai chế độ. | [app/hoa-don/staggered-invoice-crawls.ts](../../../src/app/hoa-don/staggered-invoice-crawls.ts) |
| `R-SYNC-011` | Mở cửa sổ tải nhiều | Dòng missing có reason thì khởi tạo error; không có reason thì pending. | Tab ban đầu ưu tiên nhóm thiếu nếu có; khởi tạo có lỗi thì hasAttemptedSync=true. | [app/shared/components/SharedBulkDownloadDialog.tsx](../../../src/app/shared/components/SharedBulkDownloadDialog.tsx) |
| `R-SYNC-012` | Đồng bộ lại phần thiếu | Chỉ chọn dòng thiếu chưa có status hoặc status khác success và no_xml. | Dòng error/cancelled có thể được chọn lại; success/no_xml không được chạy lại trong lần chọn này. | [app/shared/components/SharedBulkDownloadDialog.tsx](../../../src/app/shared/components/SharedBulkDownloadDialog.tsx) |
| `R-SYNC-013` | Chuyển dòng đủ dữ liệu | Dòng trong missingItems có status=success. | Thêm vào successItems nếu chưa có id, bỏ khỏi missingItems. | [app/shared/components/SharedBulkDownloadDialog.tsx](../../../src/app/shared/components/SharedBulkDownloadDialog.tsx) |
| `R-SYNC-014` | Hủy tải nhiều — trạng thái đã chốt | partial.status=cancelled và trạng thái hiện tại là success, error hoặc no_xml. | updateStatus/updateAllStatuses giữ trạng thái hiện có, không ghi đè bằng cancelled. | [app/shared/components/SharedBulkDownloadDialog.tsx](../../../src/app/shared/components/SharedBulkDownloadDialog.tsx) |
| `R-SYNC-015` | Tải phần đã sẵn sàng | Còn dòng chưa success và chưa no_xml ở nhánh handleDownload. | Hỏi xác nhận; danh sách tải gồm dòng đủ và dòng thiếu đã success. Không có dòng tải được thì processDownload return. | [app/shared/components/SharedBulkDownloadDialog.tsx](../../../src/app/shared/components/SharedBulkDownloadDialog.tsx) |
| `R-SYNC-016` | Đóng cửa sổ tải nhiều | isSyncing=true. | Hỏi ở lại hoặc đóng/dừng; nếu không đang chạy thì đóng theo handler. Hủy FE không chứng minh hủy job server. | [app/shared/components/SharedBulkDownloadDialog.tsx](../../../src/app/shared/components/SharedBulkDownloadDialog.tsx) |

## Chuyển trạng thái UI quan sát trong source

| Đối tượng | Từ | Sự kiện / điều kiện | Sang / kết quả |
|---|---|---|---|
| Dòng đồng bộ ngay hóa đơn | Chưa khởi tạo | buildPendingSyncStatuses có row._id. | pending. |
| Dòng đồng bộ ngay hóa đơn | error | Handler tải lại bắt đầu. | retrying, sau đó success hoặc error theo kết quả. |
| Dòng đồng bộ ngay hóa đơn | pending/retrying hoặc trạng thái chưa chốt khác | markPendingManualSyncErrors. | error; giữ nguyên success/error cũ. |
| Dòng tải nhiều | Chưa có state | Mở cửa sổ và dòng thiếu không có reason. | pending. |
| Dòng tải nhiều | Chưa có state | Mở cửa sổ và dòng thiếu có reason. | error. |
| Dòng tải nhiều | Dòng thiếu | Wrapper gọi callback cập nhật thành công. | success; effect chuyển dòng sang nhóm đủ. |
| Dòng tải nhiều | Chưa chốt | Nhánh cập nhật cancelled. | cancelled. |
| Dòng tải nhiều | success/error/no_xml | Nhánh cập nhật cancelled. | Giữ nguyên trạng thái đã chốt. |
| Phiên lịch sử | Bất kỳ payload | status_code có mapping. | Ưu tiên nhãn từ status_code; không có thì fallback row.status hoặc rỗng. |

Căn cứ: [manual-sync-row.ts](../../../src/app/hoa-don/manual-sync-row.ts), [DialogSyncInvoiceNow](../../../src/app/tai-khoan-thue/DialogSyncInvoiceNow.tsx), [SharedBulkDownloadDialog](../../../src/app/shared/components/SharedBulkDownloadDialog.tsx), [constants lịch sử](../../../src/app/tai-khoan-thue/constants.ts).

Danh mục chunk, dòng, ItemStatus, status_code và license xem mục 10, 12, 14–16 của [danh mục trạng thái](10-danh-muc-trang-thai.md). Bảng chuyển ở đây chỉ mô tả nhánh FE có bằng chứng, không bổ sung vòng đời server.
