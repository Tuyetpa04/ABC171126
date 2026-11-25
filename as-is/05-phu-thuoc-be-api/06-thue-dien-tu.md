# AS-IS — Thuế điện tử

[Danh mục phụ thuộc BE/API](README.md)

<!-- Tách dữ liệu FE sử dụng khỏi bảo đảm của backend để tránh coi kiểu dữ liệu và nhánh xử lý ở FE là contract đã được BE xác nhận. -->

Các API trong trang này dùng `baseApiCrawlURL`, ghi đè `withCredentials: false`. FE có nhánh V1/V2 theo `enableMtaxV2`; không gộp hai payload thành một contract.

## Danh sách và cấu hình

| Chức năng | Request quan sát trong FE | Dữ liệu FE gửi | Dữ liệu FE đọc / kết quả FE chờ |
|---|---|---|---|
| Tờ khai / giấy nộp tiền | `GET api/Declaration/list` | Query phân trang `maxResultCount`, `Page`; `UserId`, `CategoryCode`, `ReturnType`, `SubmissionFromDate`, `SubmissionToDate`, `TaxPeriod`, `Status`, `TransactionCode`, `SynsType`, `ProcedureCode`, `CrawlPortalType` theo màn hình. | `size`, `totalRecords`, `page`, `totalPages`, `items` được dùng trong kiểu dữ liệu danh sách. `SynsType` phân biệt ngữ cảnh tờ khai/GNT. |
| Cột hiển thị | `GET api/Config` | `type: display`, `name` theo loại/mã tờ khai; V2 có tiền tố `dvc_`/`etax_`. | Mảng config gồm `active`, `propertyName`, `displayName`, `dataType`, `width`; tên property chi phối cột FE đọc. |
| Xuất Excel | `GET api/Declaration/export-excel` | Query theo caller; responseType blob. | Nội dung file. |
| Danh mục | `GET api/Category/list`, `/paged-list`, `/global-list` | Params theo caller; global-list có `parentCode` như `TOKHAI`, `DVC_TTHC`. | Global-list dùng mảng; service fallback `[]` nếu dữ liệu null. |

## Khởi chạy và kiểm tra trạng thái

| Chức năng | Request quan sát trong FE | Dữ liệu FE gửi | Dữ liệu FE đọc / kết quả FE chờ |
|---|---|---|---|
| Tờ khai V1 | `POST api/v1/crawl/declaration` | `user`, `userId`, `qryFromDate`, `qryToDate` ở form. | Kết quả khởi chạy và dữ liệu kiểm tra trạng thái. |
| Tờ khai V2 | `POST api/v2/crawl/declaration` | `userId`, `type` (DVC 0 / ETAX 1), `fromDate`, `toDate`; tùy chọn `maToKhai`, `maNghiepVu` theo lựa chọn. Ngày được format DD/MM/YYYY. | FE đọc các field `step`, `requestId` hoặc `request`, `statusCrawl`, `message`, `code`, `error`, `data` nếu có. |
| GNT V1 | `POST api/v1/crawl/payment` | `user`, `userId`, `fromDate`, `toDate`, `tong_tien_nt_tu`, `tong_tien_nt_den`. | Kết quả chạy và trạng thái qua polling. |
| GNT V2 | `POST api/v2/crawl/payment` | `userId`, `fromDate`, `toDate`. | DTO phản hồi crawl V2 FE khai báo. |
| Đồng bộ danh mục | `POST api/v1/crawl/category`; `POST api/v2/crawl/category` | V1 params theo caller; V2 `{userId}`. | Kết quả chạy, sau đó kiểm tra trạng thái và đọc lại danh mục. |
| Polling | `POST api/v1/crawl/check-status`; `POST api/v2/crawl/check-status` | DTO trạng thái từ kết quả khởi chạy và bước fallback theo caller. | FE xử lý `statusCrawl`: 1 đang chờ, 2 lỗi, 3 thành công. |

## XML và thông báo

| Chức năng | Request quan sát trong FE | Dữ liệu FE gửi | Dữ liệu FE đọc / kết quả FE chờ |
|---|---|---|---|
| XML tờ khai / GNT | `GET api/Declaration/download-xml` | Query params theo bản ghi; GNT có `SynsType: 1`. | JSON `file.fileContents`, `file.contentType`, `file.fileDownloadName`; đồng thời đọc `message`, `code`. |
| XML nhiều tờ khai | `GET api/Declaration/download-multiple-xml` | Query theo các bản ghi được chọn. | JSON chứa file; có thể có thông báo thiếu một phần. FE lọc bản ghi `isNotDownloadable`/`is_not_downloadable`. |
| Danh sách thông báo | `GET api/Notice/list` | `transactionCode`; skip loading. | Caller hỗ trợ mảng trực tiếp hoặc dữ liệu trong `data`; có retry khi phản hồi mang dấu hiệu pending. |
| XML thông báo | `GET api/Notice/download-xml` | `noticeNo`. | Dữ liệu file theo caller; service không khai báo blob. |

## Các ràng buộc FE đang áp dụng

Form kiểm tra khoảng ngày, loại cổng và điều kiện tài khoản trước khi gọi; đây là quy tắc UI, không phải xác nhận hạn mức hay quy định pháp lý của CQT. Polling crawl dùng giới hạn 15 lần, nhịp 5 giây trong các luồng đã đối chiếu; đóng form dọn timer không đồng nghĩa hủy job.

Bootstrap danh mục chỉ coi sẵn sàng sau khi đọc lại được mảng có dữ liệu, không chỉ dựa POST thành công. Tờ khai có nhánh thử lại XML một lần sau 5 giây khi phiên hết hạn; không áp dụng suy rộng cho GNT. Thông báo có helper thử tối đa 5 lần, cách 5 giây.

Cần BE đối chiếu step/request ID, ý nghĩa `statusCrawl`, nullability của file, kết quả từng phần, mã lỗi và quyền theo `userId`. Message fallback ở FE không xác nhận nguyên nhân lỗi server.

## Căn cứ source

[app/to-khai-thue/DeclarationService.tsx](../../../src/app/to-khai-thue/DeclarationService.tsx), [app/to-khai-thue/NoticeService.tsx](../../../src/app/to-khai-thue/NoticeService.tsx), [app/danh-sach-to-khai-dang-ki/CategoryService.ts](../../../src/app/danh-sach-to-khai-dang-ki/CategoryService.ts), [service/apiError.ts](../../../src/service/apiError.ts).

[app/to-khai-thue/List.tsx](../../../src/app/to-khai-thue/List.tsx), [app/to-khai-thue/Crup.tsx](../../../src/app/to-khai-thue/Crup.tsx), [app/to-khai-thue/declaration-v2.types.ts](../../../src/app/to-khai-thue/declaration-v2.types.ts), [app/giay-nop-tien/List.tsx](../../../src/app/giay-nop-tien/List.tsx), [app/giay-nop-tien/Crup.tsx](../../../src/app/giay-nop-tien/Crup.tsx).
