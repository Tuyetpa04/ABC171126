# Luồng đồng bộ hóa đơn thủ công

Điểm bắt đầu: cửa sổ **Đồng bộ hóa đơn ngay** tại luồng hóa đơn hoặc luồng xử lý hóa đơn thiếu chi tiết trong báo cáo. Thành phần chính: `DialogSyncInvoiceNow`.

<!-- Tách phát yêu cầu, kết quả từng dòng và dữ liệu tải được vì chúng là các mốc khác nhau trong luồng đồng bộ bất đồng bộ. -->

## SYNC-INV-01. Đồng bộ danh sách hóa đơn

| Bước | Thao tác người dùng | Xử lý FE / gọi API | Kết quả |
|---|---|---|---|
| 1 | Mở cửa sổ, chọn tài khoản, loại hóa đơn và khoảng ngày. | Nạp cấu hình chia khoảng ngày qua `GET /system/invoice-chunk-size`; có nhánh mặc định khi request cấu hình lỗi. | Có các khoảng xử lý dựa trên cấu hình và lựa chọn. |
| 2 | Bấm đồng bộ danh sách. | Kiểm tra dữ liệu đầu vào tại form; tạo ID phiên; truyền cả `manualSessionId` và `trigger_id` để gom các yêu cầu cùng lần. | Khởi tạo tiến độ theo khoảng ngày/loại hóa đơn. |
| 3 | — | Với từng yêu cầu, gọi `POST crawl-api/build-request`; `crawlType` lấy theo loại danh sách đang chọn; gửi tài khoản, khoảng ngày và metadata phiên. | Nhận phản hồi, cập nhật kết quả/số lượng/lý do theo nhánh xử lý. |
| 4 | Theo dõi kết quả. | Cập nhật bảng kết quả và các dữ liệu để thao tác chi tiết/XML. | Có thể tiếp tục các bước tương ứng; các dòng lỗi giữ lý do. |
| 5 | Request lỗi, timeout hoặc phiên CQT hết hạn. | Chuẩn hóa lỗi crawl; helper nhận diện lỗi phiên và chặn/đánh dấu các bước phù hợp. | Không trình bày toàn bộ phiên thành công chỉ vì một chunk thành công. |

Căn cứ: [DialogSyncInvoiceNow](../../../src/app/tai-khoan-thue/DialogSyncInvoiceNow.tsx), [CrawlService](../../../src/service/CrawlService.ts), [lỗi crawl](../../../src/app/hoa-don/manual-invoice-crawl-error.ts).

## SYNC-INV-02. Đồng bộ chi tiết

| Bước | Thao tác người dùng | Xử lý FE / gọi API | Kết quả |
|---|---|---|---|
| 1 | Chọn đồng bộ chi tiết trong cửa sổ. | Xác định tập hóa đơn, sắp xếp theo ưu tiên crawl và chuyển thành dòng tiến độ bằng `toManualSyncRow`. | Bảng theo từng hóa đơn. |
| 2 | — | Gọi `runStaggeredInvoiceCrawls`; từng dòng gửi `CrawlDataSync` với `crawlType=detail`, khóa hóa đơn, tài khoản và metadata liên quan. | Mỗi dòng chuyển qua trạng thái xử lý và kết thúc theo callback. |
| 3 | — | Kiểm tra payload bằng helper chi tiết, không chỉ HTTP status. | Đánh dấu thành công hoặc lý do lỗi từng dòng. |
| 4 | Thử thao tác tiếp hoặc hủy. | Dùng tập kết quả/state hiện tại; hủy request qua controller ở nhánh hủy. | Kết quả các dòng đã kết thúc được phản ánh trên UI. |

Căn cứ: [handler chi tiết](../../../src/app/tai-khoan-thue/DialogSyncInvoiceNow.tsx), [bộ điều phối](../../../src/app/hoa-don/staggered-invoice-crawls.ts), [kiểm tra chi tiết](../../../src/app/hoa-don/invoice-detail-crawl.ts), [dòng tiến độ](../../../src/app/hoa-don/manual-sync-row.ts).

## SYNC-INV-03. Đồng bộ XML

| Bước | Thao tác người dùng | Xử lý FE / gọi API | Kết quả |
|---|---|---|---|
| 1 | Chọn đồng bộ XML. | Dựng/sắp xếp tập dòng và điều kiện hóa đơn theo nhánh XML. | Danh sách dòng cần xử lý. |
| 2 | — | Bộ điều phối gọi `POST crawl-api/build-request` với `crawlType=xml`. | Nhận kết quả crawl từng dòng. |
| 3 | — | Kiểm tra kết quả XML qua helper thay vì coi mọi response là thành công. | Hiển thị trạng thái và lý do tại dòng. |
| 4 | Chuyển sang thao tác tải. | Luồng tải còn gọi API xuất/tải và có thể chờ file sẵn sàng. | Xem [INV-03/INV-04](04-hoa-don.md); bước đồng bộ không tự chứng minh file đã tải xuống máy. |

Căn cứ: [handler XML](../../../src/app/tai-khoan-thue/DialogSyncInvoiceNow.tsx), [invoice-xml-crawl](../../../src/app/hoa-don/invoice-xml-crawl.ts).

## SYNC-INV-04. Hủy và kết thúc

| Tình huống | Hành vi trong source | Giới hạn của kết quả |
|---|---|---|
| Đóng khi đang chạy | Hiện xác nhận hủy; nhánh chấp nhận hủy request/controller và dọn state theo handler. | Đây là hành vi FE; chưa xác minh công việc phía server đã dừng. |
| Chế độ điều phối `overlap` | Phát yêu cầu cách nhau 5 giây, không chờ yêu cầu trước xong; sau khi request cuối kết thúc có nhánh hủy request trước còn pending. | Không mô tả thành đợi mọi request tự hoàn tất. |
| Chế độ `sequential` | Chờ từng request kết thúc rồi chờ khoảng cách giữa các lượt. | Không đồng nhất lịch phát của hai chế độ. |
| Phiên CQT hết hạn | Bộ điều phối nhận diện lỗi phiên và có nhánh dừng; lưu lý do ở kết quả. | Tách khỏi lỗi HTTP 401 của phiên đăng nhập mSMI. |
| Xem lại lịch sử | Chuyển sang màn hình lịch sử theo tài khoản/trigger. | Theo [CQT-05](03-tong-quan-va-tai-khoan-cqt.md); lịch sử do API trả về. |

Căn cứ: [handleClose](../../../src/app/tai-khoan-thue/DialogSyncInvoiceNow.tsx), [staggered-invoice-crawls](../../../src/app/hoa-don/staggered-invoice-crawls.ts), [CrawlService](../../../src/service/CrawlService.ts).
