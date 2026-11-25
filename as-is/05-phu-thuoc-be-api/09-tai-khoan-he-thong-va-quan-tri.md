# AS-IS — Tài khoản, hệ thống và quản trị

[Danh mục phụ thuộc BE/API](README.md)

<!-- Tách dữ liệu FE sử dụng khỏi bảo đảm của backend để tránh coi kiểu dữ liệu và nhánh xử lý ở FE là contract đã được BE xác nhận. -->

Bảng ghi entity/phương thức trong service được các module sử dụng. CRUD là mẫu tại [quy ước request](01-quy-uoc-request-va-response.md), không khẳng định mọi method kế thừa đều có nút trên màn hình.

## Tài khoản và dịch vụ

| Module | Entity / request bổ sung | Dữ liệu và phụ thuộc |
|---|---|---|
| Token API | `users/api_tokens` (EntityService). | Danh sách và form token; quyền tạo/xóa, hiệu lực và thu hồi token cần BE xác nhận. |
| Nhân viên | `users/employees`; `PATCH …/{id}/change_password`. | Form tài khoản và dữ liệu đổi mật khẩu; FE dùng dữ liệu danh sách trong thao tác tạo username. Không suy ra tính duy nhất do DB bảo đảm. |
| Đại lý / tài khoản | `agents/user_accounts`; `PATCH …/{id}/change_password`, `/change_parent`. | Dữ liệu form và quan hệ cấp trên; BE lưu và kiểm soát quyền. |
| Giấy phép | `agents/license` (EntityService). | Form có month, from_date, thru_date, invoice_quantity, grand_total, description; tạo mới có user. Ngày/giá FE tính không xác nhận giao dịch thanh toán. |
| Gói dịch vụ | `system/packs` (EntityService). | Form có description, amount, price, type; danh sách/kết quả CRUD. |
| Nhãn hóa đơn | `invoices/tags` (EntityService). | Dữ liệu nhãn và kết quả lưu/xóa. |
| Thông báo sai sót | `hdtbssrses`; URL `hdtbssrses/{id}/tbss-html`. | Danh sách và HTML browser. |

## Module administrator

| Module | Request / entity | Phần FE phụ thuộc |
|---|---|---|
| Đồng bộ hóa đơn | `system/external_account_sync`; `PATCH system/external_account/{id}/duration/{type}` body `{duration}`. | Lịch đồng bộ, dữ liệu tài khoản và kết quả cập nhật chu kỳ. |
| Tài nguyên hóa đơn | `GET system/invoices`; `GET system/invoices/pending`. | List có lazy; kết quả pending. Không suy ra GET không có tác động server. |
| Dịch vụ đăng nhập | `system/external_accounts`; `PATCH …/{id}/auto_login`. | Body từ caller có `{auto}` hoặc `{run: Date.now()}`; BE quyết định kết quả chạy. |
| Log hệ thống | `system/logs`; DELETE entity cho xóa nhiều. | Danh sách log và kết quả xóa. |
| Log file | `GET/DELETE system/log-file/{type}`. | Nội dung log và kết quả xóa theo loại. |
| Throttle | `GET system/throttle`. | Dữ liệu trạng thái được UI hiển thị. |
| Số lượng job | `system/moment-amounts` (EntityService). | Dữ liệu/cấu hình job theo form. |
| Phân loại MST | `system/tax-code-classifications`; `DELETE …/{id}/appl`. | Dữ liệu phân loại và thao tác xóa quan hệ áp dụng. |
| Đối tượng áp dụng phân loại | `system/tax-code-class-appl`; `POST …/batch-store` body `{items}`. | Dữ liệu lưu theo lô và danh sách. |
| Tham số hệ thống | `system/config`; `PATCH …/{id}/toggle`. | Cấu hình và kết quả bật/tắt. |
| Liên kết tra cứu hóa đơn | `system/invoice-search-links` (EntityService). | Caller kiểm tra trùng trước khi tạo qua query MST và `totalRecords`; không chứng minh có unique constraint server. |

## Phụ thuộc quyền và tác động vận hành

FE chọn module theo loại người dùng và điều kiện menu. Cần đối chiếu BE về quyền từng endpoint, phạm vi nhân viên/đại lý, quan hệ cấp trên, hiệu lực giấy phép, nhật ký thay đổi và tác động của thao tác chạy/xóa/bật tắt. Không thực hiện các API quản trị để lập bộ tài liệu này.

## Căn cứ source

[app/tai-khoan/quan-ly-token/TokensService.ts](../../../src/app/tai-khoan/quan-ly-token/TokensService.ts), [app/tai-khoan/quan-ly-nhan-vien/EmployeesService.ts](../../../src/app/tai-khoan/quan-ly-nhan-vien/EmployeesService.ts), [app/he-thong/dai-ly/AgentsService.ts](../../../src/app/he-thong/dai-ly/AgentsService.ts), [app/he-thong/dai-ly/LicensesService.ts](../../../src/app/he-thong/dai-ly/LicensesService.ts), [app/he-thong/goi-dich-vu/PacksService.ts](../../../src/app/he-thong/goi-dich-vu/PacksService.ts), [app/administrator/sync-invoices/SyncInvoicesService.ts](../../../src/app/administrator/sync-invoices/SyncInvoicesService.ts), [app/administrator/sync-invoice-assets/SyncInvoiceAssetsService.ts](../../../src/app/administrator/sync-invoice-assets/SyncInvoiceAssetsService.ts), [app/administrator/login-services/LoginServices.ts](../../../src/app/administrator/login-services/LoginServices.ts), [app/administrator/system-logs/SystemLogsService.ts](../../../src/app/administrator/system-logs/SystemLogsService.ts), [app/administrator/forever-logs/ForeverLogsService.ts](../../../src/app/administrator/forever-logs/ForeverLogsService.ts), [app/administrator/throttle/ThrottleService.ts](../../../src/app/administrator/throttle/ThrottleService.ts), [app/administrator/job-moment/JobMomentService.ts](../../../src/app/administrator/job-moment/JobMomentService.ts), [app/administrator/tax-code-classification/classification/ClassificationService.ts](../../../src/app/administrator/tax-code-classification/classification/ClassificationService.ts), [app/administrator/tax-code-classification/appl/ApplService.ts](../../../src/app/administrator/tax-code-classification/appl/ApplService.ts), [app/administrator/tham-so-he-thong/ConfigServices.ts](../../../src/app/administrator/tham-so-he-thong/ConfigServices.ts), [app/administrator/invoice-search-links/InvoiceSearchLinkService.ts](../../../src/app/administrator/invoice-search-links/InvoiceSearchLinkService.ts).

[app/hoa-don/nhan-gan/TagsService.ts](../../../src/app/hoa-don/nhan-gan/TagsService.ts), [app/hoa-don/tbss/HdtbssService.ts](../../../src/app/hoa-don/tbss/HdtbssService.ts).
