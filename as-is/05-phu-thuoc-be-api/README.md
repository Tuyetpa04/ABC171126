# AS-IS — Phụ thuộc BE/API

Thuộc phần **5. Phụ thuộc BE/API** trong [tasks.md](../../tasks.md).

<!-- Ghi nhận contract theo phía gọi để việc đối chiếu backend không bị lẫn với đề xuất core mới hoặc kết luận vận hành. -->

**Căn cứ:** lời gọi service, payload được caller dựng, field phản hồi được FE đọc và nhánh xử lý trong source frontend, đối chiếu ngày **05/11/2026**. Đây là mô tả phụ thuộc từ phía FE; không phải đặc tả API do BE xác nhận. Chưa gọi API, kiểm thử browser hoặc đối chiếu source backend/OpenAPI trong lần lập tài liệu này. Tôi không thể xác minh hoạt động runtime từ việc đọc source frontend.

## Danh mục tài liệu

| Tài liệu | Nội dung |
|---|---|
| [01 — Quy ước request và response](01-quy-uoc-request-va-response.md) | Đích API, credentials, query, CRUD, kiểu file, loading và lỗi. |
| [02 — Phiên và tài khoản kết nối](02-phien-va-tai-khoan-ket-noi.md) | Người dùng mSMI, giấy phép, tài khoản CQT và kết quả đăng nhập. |
| [03 — Hóa đơn và tệp](03-hoa-don-va-tep.md) | Danh sách, cập nhật nghiệp vụ, xem, in, cập nhật PDF, attachment và XML. |
| [04 — Crawl và điều phối bất đồng bộ](04-crawl-va-dieu-phoi-bat-dong-bo.md) | Body crawl thực gửi, phiên/trigger, tiến độ, hủy và timeout. |
| [05 — Chứng từ TNCN](05-chung-tu-tncn.md) | Detail/view, file, upload và API phiên đồng bộ thủ công. |
| [06 — Thuế điện tử](06-thue-dien-tu.md) | Tờ khai/GNT V1–V2, danh mục, polling, XML và thông báo. |
| [07 — Hộp thư, danh mục và tra cứu](07-hop-thu-danh-muc-va-tra-cuu.md) | Email, hàng hóa/đối tượng, MST/CCCD và các chức năng guest. |
| [08 — Báo cáo và kế toán](08-bao-cao-va-ke-toan.md) | Dữ liệu tổng hợp, tờ khai 01, PMKT, XML và cấu hình Excel. |
| [09 — Tài khoản, hệ thống và quản trị](09-tai-khoan-he-thong-va-quan-tri.md) | Token, nhân viên, đại lý, giấy phép, log, job và tham số hệ thống. |

## Cách đọc

1. **Request quan sát** ghi method/path tại service hoặc URL do browser mở; không khẳng định endpoint đang hoạt động ở môi trường triển khai.
2. **FE gửi** ghi body/query mà source dựng; danh sách field được nêu không thay thế schema đầy đủ của backend.
3. **FE đọc / chờ** ghi field hoặc kết quả mà caller sử dụng; không phải bảo đảm server luôn trả đủ field đó.
4. **FE tự quyết định** gồm validation UI, dựng payload, chọn nhánh, polling và tạo file tại browser.
5. **Phụ thuộc BE/API** gồm dữ liệu, lưu trữ, xác thực/quyền, kết quả crawl và nội dung file. Các câu hỏi đối chiếu nằm ở từng nhóm để gắn với đúng chức năng.

## Những khác biệt ảnh hưởng trực tiếp tới FE

| Phụ thuộc | Hành vi có căn cứ source |
|---|---|
| Hai đích API | API ứng dụng mặc định credentials true; API crawl thuế ghi đè false. |
| Dữ liệu danh sách | Nhiều caller đọc items/totalRecords; tờ khai có cấu trúc phân trang riêng. |
| File | Có blob, JSON chứa base64 và URL browser; không thể coi mọi download là cùng một kiểu phản hồi. |
| Hóa đơn / TNCN | PDF hóa đơn upload qua attachments với purpose; PDF đơn vị TNCN có upload-pdf riêng. Sửa mô tả attachment dùng PUT so với PATCH. |
| Bất đồng bộ | HTTP hoàn tất, phiên đã tạo, trạng thái tiến độ FE và file tải đủ là các điều kiện được kiểm tra ở những bước khác nhau. |
| Lỗi | FE có mã nghiệp vụ và fallback dò message; pending không chỉ được biểu diễn bằng HTTP status. |

## Đối chiếu với tài liệu khác

- [Luồng nghiệp vụ và sequence diagram](../02-luong-nghiep-vu/README.md): thứ tự thao tác và các nhánh kết quả.
- [Quy tắc và trạng thái](../03-quy-tac-va-trang-thai/README.md): validation, điều kiện chặn và ý nghĩa mã theo từng ngữ cảnh.
- [Kiến trúc FE](../04-kien-truc-fe-hien-tai/README.md): cấu trúc source, HTTP và component dùng chung.
- [Tài liệu phụ thuộc BE/API và core mới trước đó](../../03-11-2026-logic-phu-thuoc-be-api-va-core-moi.md): tài liệu riêng có nội dung đề xuất core; bộ AS-IS này chỉ mô tả phía FE hiện có.
