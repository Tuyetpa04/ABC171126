# AS-IS — Quy ước request và response

[Danh mục phụ thuộc BE/API](README.md)

<!-- Tách dữ liệu FE sử dụng khỏi bảo đảm của backend để tránh coi kiểu dữ liệu và nhánh xử lý ở FE là contract đã được BE xác nhận. -->

Các đường dẫn trong bộ tài liệu là đường dẫn ghép ở FE. `{id}`, `{account}`, `{type}` là tham số; không phải giá trị môi trường hay dữ liệu thực tế.

## Đích gọi và cơ chế chung

| Phụ thuộc | Cách FE sử dụng | Giới hạn kết luận |
|---|---|---|
| API ứng dụng | `Service.baseURL` lấy từ `REACT_APP_BASE_URL`; Axios chung mặc định `withCredentials: true`. | Không xác nhận URL triển khai, cookie được cấp hay quyền thực tế. |
| API crawl thuế | `baseApiCrawlURL` lấy từ `REACT_APP_API_CRAWL_URL`; Declaration/Category/Notice dùng URL đầy đủ và `withCredentials: false`. | Vẫn đi qua Axios chung; không suy ra dùng cùng cơ chế xác thực với API ứng dụng. |
| Query danh sách | `lazyLoadEvent` là chuỗi JSON chứa phân trang, sắp xếp, filter do caller dựng. Helper giữ nguyên đầu vào đã là chuỗi. | Không trải chuỗi thành object query. Filter và tên field thay đổi theo module. |
| CRUD dùng chung | `GET entity?lazyLoadEvent=…`, `GET entity/{id}`, `POST entity`, `PUT entity/{id}`, `DELETE entity/{id}`; trả `res.data`. | Chỉ áp dụng phương thức kế thừa không bị service ghi đè; khai báo method không chứng minh màn hình có thao tác tương ứng. |
| Danh sách và biểu mẫu | Nhiều caller đọc `items`, `totalRecords`; form gửi dữ liệu từ hook và field bổ sung tại caller. | Không có một DTO chung được kiểm tra runtime cho toàn bộ API. Các bảng sau chỉ liệt kê field FE sử dụng. |
| Loading và lỗi | Header `x-skip-loading` để request bỏ loading/toast toàn cục; caller tự quản lý. HTTP 401 vẫn chuyển login. | Header này không phải bằng chứng API bỏ xác thực hoặc hủy xử lý. |
| Tùy chọn HTTP | `responseType`, `timeout`, `signal`, `withCredentials` nằm trong Axios config. | Không coi chúng là field body hoặc query BE nhận. |

## Các kiểu phản hồi cần phân biệt

| Kiểu | Ví dụ | Phụ thuộc |
|---|---|---|
| JSON nghiệp vụ | Danh sách hóa đơn, detail TNCN, trạng thái crawl. | Tên field, kiểu ID, null và cấu trúc lồng nhau phải khớp cách caller đọc. |
| Blob | `export/xml`, PDF/ZIP TNCN, Excel tờ khai. | FE cần nội dung file; một số luồng đọc thêm header tên file và số lượng. |
| JSON chứa file | XML tờ khai/thông báo: `file.fileContents`, `contentType`, `fileDownloadName`. | FE giải mã nội dung và tạo file; không thay thế bằng blob mà không sửa caller. |
| URL browser | PDF/HTML hóa đơn, HTML/XML/file đính kèm TNCN. | Navigation, iframe hoặc form browser không chạy qua interceptor Axios. Cần kiểm tra quyền và cách trả lỗi riêng. |

## Lỗi và trạng thái không có một hệ mã chung

`apiError.ts` đọc `message`/`Message`, `code`/`Code`, một số dạng message lồng nhau và `description`. Phân loại XML ưu tiên mã rồi mới dò nội dung thông báo. `statusCrawl` của crawl thuế, `status_code` của phiên TNCN, `tthai`/`ttxly` hóa đơn và trạng thái tiến độ cục bộ là các ngữ cảnh khác nhau; không đổi chúng thành một trạng thái chung. Chi tiết mã ở [phần 3](../03-quy-tac-va-trang-thai/10-danh-muc-trang-thai.md).

## Căn cứ source

[config.ts](../../../src/config.ts), [service/Service.ts](../../../src/service/Service.ts), [service/EntityService.ts](../../../src/service/EntityService.ts), [service/axios.ts](../../../src/service/axios.ts), [service/lazyLoadEvent.ts](../../../src/service/lazyLoadEvent.ts), [service/apiError.ts](../../../src/service/apiError.ts).
