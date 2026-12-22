# AS-IS — Crawl và điều phối bất đồng bộ

[Danh mục phụ thuộc BE/API](README.md)

<!-- Tách dữ liệu FE sử dụng khỏi bảo đảm của backend để tránh coi kiểu dữ liệu và nhánh xử lý ở FE là contract đã được BE xác nhận. -->

FE dựng yêu cầu và quản lý tiến độ thao tác; mô tả này không xác nhận cấu trúc hàng đợi, worker hay cơ chế khóa trong BE.

## Request crawl dùng chung

| Thành phần | Dữ liệu quan sát |
|---|---|
| Endpoint | `POST {baseURL}/crawl-api/build-request` qua Axios ứng dụng. |
| Người dùng / tài khoản | Body: `user`, `account`, `username`, `password`, `token`. |
| Phạm vi / loại | Body: `fromDate`, `toDate`, `crawlType`, `invoiceType`. |
| Khóa hóa đơn | Body: `nbmst`, `khhdon`, `shdon`, `khmshdon`, `taxCodeCrawl`, `invoiceKey`. |
| Chứng từ | Body: `hsgoc`, `chungTuId`, `chungTuItems`. |
| Phiên thủ công | Body: `openManualSession`, `manualSessionId`, `trigger_id` (fallback manualSessionId), `isLastManualChunk`, `isLastManualItem`, `manualSubAction`, `sessionScopeFrom`, `sessionScopeTo`, `manualExpectedTotal`. |
| Tùy chọn cục bộ | `timeout`, `signal`, `skipLoading` được chuyển thành Axios options/header, không phải body. |
| Sai khác interface và wire payload | `index` có trong interface nhưng không được đưa vào body do method dựng. Không sao chép toàn bộ interface thành schema request. |
| Phản hồi | Trả `response.data`; caller kiểm tra theo loại crawl. Không có DTO phản hồi chung được validate runtime trong service. |

## Điều phối và quan sát tiến độ

| Chức năng | Request quan sát trong FE | Dữ liệu FE gửi | Dữ liệu FE đọc / kết quả FE chờ |
|---|---|---|---|
| Cấu hình chia đoạn hóa đơn | `GET system/invoice-chunk-size` | Không có body. | Dialog sử dụng cấu hình để chia khoảng đồng bộ. |
| Đồng bộ tức thời | `POST crawl-api/build-request` | Phạm vi ngày, account, loại và khóa phiên/trigger do FE dựng. | Callback/kết quả từng đoạn để cập nhật dòng tiến độ. |
| Dọn phiên hóa đơn | `DELETE crawl-api/manual-session/{manualSessionId}` | ID phiên trong path. | Kết quả cleanup; cần đối chiếu tác động thực tế tới job đang chạy. |
| Tra cứu dữ liệu còn thiếu | `GET invoices/account/{account}/type/{type}/sync` | Query params do luồng tải/crawl dựng; có skipLoading. | Các bản ghi cần xử lý tiếp. |
| Lịch sử | `GET external_accounts/sync`, `/sync-by-trigger` | `lazyLoadEvent`. | Kết quả lưu từ BE để dựng lịch sử, khác state tiến độ trong bộ nhớ FE. |

## Ai quyết định điều gì

| FE | BE/API phụ thuộc | Điểm cần làm rõ |
|---|---|---|
| Chia khoảng, dựng ID phiên, chọn thứ tự và nhịp gửi. Có helper chạy tuần tự và helper gửi lệch nhịp. | Tiếp nhận request, lấy dữ liệu CQT, lưu kết quả và lịch sử. | Giới hạn đồng thời và cách chống trùng giữa nhiều tab/người dùng. |
| Đặt timeout, abort request, ngừng cập nhật khi đóng/hủy. | Request đã tiếp nhận có thể có vòng đời riêng tại server. | Hủy HTTP, cleanup phiên và hủy job có cùng hiệu lực hay không? |
| Dựng trạng thái pending/syncing/success/error/cancelled/no_xml cho dòng thao tác. | Kết quả crawl và file được trả/lưu thực tế. | Không suy ra state server từ riêng nhãn dòng FE. |
| Phân loại lỗi hủy/timeout, chuẩn hóa message. | HTTP status, body lỗi và mã nghiệp vụ. | Timeout có để lại dữ liệu một phần không; retry có tạo thêm lần chạy không? |

## Căn cứ source

[service/CrawlService.ts](../../../src/service/CrawlService.ts), [app/tai-khoan-thue/DialogSyncInvoiceNow.tsx](../../../src/app/tai-khoan-thue/DialogSyncInvoiceNow.tsx), [app/tai-khoan-thue/manual-sync-crawl-order.ts](../../../src/app/tai-khoan-thue/manual-sync-crawl-order.ts), [app/hoa-don/manual-sync-row.ts](../../../src/app/hoa-don/manual-sync-row.ts), [app/hoa-don/InvoicesService.ts](../../../src/app/hoa-don/InvoicesService.ts).
