# Quy tắc phân loại phản hồi, lỗi và pending

[Danh mục quy tắc và trạng thái](README.md)

<!-- Phân biệt mã phản hồi API, lỗi HTTP và trạng thái giao diện để không gộp mọi lỗi phiên thành HTTP 401 hoặc tự retry mọi request. -->

**Luồng liên quan:** [01-dang-nhap-va-phien](../02-luong-nghiep-vu/01-dang-nhap-va-phien.md), [04-hoa-don](../02-luong-nghiep-vu/04-hoa-don.md), [10-thue-dien-tu](../02-luong-nghiep-vu/10-thue-dien-tu.md).

## Quy tắc theo chức năng

| Mã quy tắc | Chức năng | Điều kiện / quy tắc trong source | FE cho phép, chặn hoặc xử lý | Căn cứ |
|---|---|---|---|---|
| `R-API-001` | HTTP 401 | error.response.status===401. | Chuyển login trước nhánh skipLoading; vẫn reject lỗi để caller xử lý tiếp. | [service/axios.ts](../../../src/service/axios.ts) |
| `R-API-002` | Request nền | hasSkipLoadingHeader nhận diện header x-skip-loading. | Bỏ loading/toast chung ở nhánh tương ứng, trừ chuyển login 401. Component tự xử lý phản hồi/lỗi. | [service/axios.ts](../../../src/service/axios.ts) |
| `R-API-003` | Mạng không có response | Request thường lỗi không có error.response. | Toast fallback Không thể kết nối máy chủ; không suy ra nguyên nhân cụ thể phía CQT. | [service/axios.ts](../../../src/service/axios.ts) |
| `R-API-004` | Lỗi có response | Ưu tiên extractApiResponseMessage; không có message và HTTP>=500. | Dùng fallback hệ thống bận. Không mặc định mọi 4xx có cùng một thông báo cứng. | [service/axios.ts](../../../src/service/axios.ts) |
| `R-API-005` | Message body | Ưu tiên message/Message, hỗ trợ object.message; sau đó string không phải HTML hoặc description. | Description được bỏ phần ExceptionDetail và tiền tố Exception theo helper. | [service/apiError.ts](../../../src/service/apiError.ts) |
| `R-API-006` | Nhận diện pending | Code thuộc PENDING_MTAX_CODES, hoặc message khớp các marker đang tải/phiên/chưa sẵn sàng. | isMtaxPending có thể true với busy/expired; không đồng nhất pending helper với status_code=PENDING của lịch sử. | [service/apiError.ts](../../../src/service/apiError.ts) |
| `R-API-007` | Phân loại XML | Có code được switch nhận diện thì ưu tiên code, sau đó mới fallback message. | Ví dụ code XmlNotAvailable trả not_downloadable; code không có case không tự được giải nghĩa theo tên. | [service/apiError.ts](../../../src/service/apiError.ts) |
| `R-API-008` | XML thành công | Type khai báo success nhưng classifyXmlDownload đã đọc không có nhánh trả success. | Caller kiểm tra fileContents riêng trước helper; không coi nhãn type là trạng thái đã tải file. | [service/apiError.ts](../../../src/service/apiError.ts) |
| `R-API-009` | Message XML chưa sẵn sàng | Message chứa chưa sẵn sàng. | Helper classify vào session_expired; đây là cách phân loại FE, không chứng minh token thực sự hết hạn. | [service/apiError.ts](../../../src/service/apiError.ts) |
| `R-API-010` | Crawl hủy | ERR_CANCELED, CanceledError, AbortError hoặc signal đã aborted theo CrawlService. | Ném lỗi có code ERR_CANCELED và thông báo hủy; không chuyển thành crawl thành công. | [service/CrawlService.ts](../../../src/service/CrawlService.ts) |
| `R-API-011` | Crawl timeout | ECONNABORTED hoặc message chứa timeout. | CrawlService ném message CQT không phản hồi; nội dung message không xác định nguyên nhân thực tế phía mạng/server. | [service/CrawlService.ts](../../../src/service/CrawlService.ts) |

## Mapping code XML được xử lý trực tiếp

| Code | kind trả về |
|---|---|
| XML_NOT_AVAILABLE | not_downloadable |
| CRAWL_SESSION_BUSY, PAYMENT_CRAWL_BUSY, XML_BATCH_PAYMENT_BUSY | session_busy |
| CRAWL_SESSION_EXPIRED, XML_BATCH_SESSION_EXPIRED | session_expired |
| XML_PENDING, CRAWL_PENDING, XML_BATCH_PENDING, XML_BATCH_PARTIAL | pending |
| Code khác | Đi tiếp fallback theo message; không tự tạo diễn giải chỉ từ tên code. |

Căn cứ: [classifyXmlDownload](../../../src/service/apiError.ts). Các code còn được khai báo nhưng chưa có case xử lý cụ thể được liệt kê nguyên tên ở mục 20 của [danh mục trạng thái](10-danh-muc-trang-thai.md); nhãn enum không được dùng thay message nghiệp vụ đã được xác nhận.
