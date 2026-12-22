# Luồng hộp thư

Màn hình: `/hop-thu/tai-khoan`, `/hop-thu/hop-thu-den`, `/hop-thu/dong-bo`. Router hiện tại dùng module `hop-thu-email`.

<!-- Theo module đang được mount để không trộn luồng email dùng mật khẩu ứng dụng với module Gmail OAuth cũ còn trong source. -->

## MAIL-01. Thêm/sửa/xóa tài khoản email

Điểm bắt đầu: danh sách tài khoản email; tài khoản đã đăng nhập App.

| Bước | Thao tác người dùng | Xử lý FE / gọi API | Kết quả |
|---|---|---|---|
| 1 | Mở danh sách. | `GET email` qua EntityService, có `lazyLoadEvent`. | Bảng tài khoản email. |
| 2 | Bấm Thêm, chọn Gmail hoặc Email Server. | Mở form; Gmail gợi ý `imap.gmail.com`, port 993, TLS; Email Server cho cấu hình host/port/TLS. | Form tên, email, mật khẩu, server và ngày bắt đầu đồng bộ. |
| 3 | Nhập và lưu. | Kiểm tra email bằng regex; `POST email` hoặc `PUT email/{id}`. | Hook form làm mới bảng sau nhánh lưu thành công; email không hợp lệ bị reject trước lưu. |
| 4 | Chọn sửa tài khoản. | Nạp dữ liệu, đổi `sync.init_sync` sang dạng ngày dùng trong form rồi gọi update. | Cập nhật cấu hình tài khoản. |
| 5 | Chọn xóa. | Hiện cảnh báo xóa tài khoản/dữ liệu liên quan; đồng ý thì `DELETE email/{id}`, toast và reload. | Hủy xác nhận không xóa. Cảnh báo là nội dung FE; chưa kiểm chứng phạm vi xóa thực tế phía BE. |

Form Gmail hiện tại hướng dẫn dùng mật khẩu ứng dụng. Không bổ sung bước OAuth vào luồng này chỉ vì Dashboard còn handler callback Gmail cũ.

Căn cứ: [Tài khoản email](../../../src/app/hop-thu-email/tai-khoan/index.tsx), [EmailService](../../../src/app/hop-thu-email/EmailService.ts), [EntityService](../../../src/service/EntityService.ts), [App router](../../../src/app/index.tsx).

## MAIL-02. Xem thư và tệp đính kèm

Điểm bắt đầu: mở Hộp thư đến.

| Bước | Thao tác người dùng | Xử lý FE / gọi API | Kết quả |
|---|---|---|---|
| 1 | Mở trang, chọn hộp thư. | Nạp tài khoản `GET email`; chọn tài khoản đầu nếu có. Lấy thư qua `GET email/email_messages` với bộ lọc account và `hasMimeXml=true`. | Danh sách thư có XML theo điều kiện FE, không phải toàn bộ thư trong hộp thư. |
| 2 | Nhập tìm kiếm hoặc chuyển trang. | Gửi lại query JSON với `search_key`, phân trang, sắp `detail.date` giảm dần. | Cập nhật danh sách/số lượng. |
| 3 | Chọn thư. | Gán `selectedItem`, render `Content` ngay trong cột nội dung; gọi `GET email/email_messages/{id}`. | Nội dung thư nằm trong trang, không phải dialog xem thư. |
| 4 | Bấm tệp PDF. | Giải mã base64 → Blob PDF → object URL → bật `displayPdf`. | Mở dialog xem PDF qua iframe. |
| 5 | Bấm tệp XML. | Giải mã chuỗi → truyền `CheckXml` → `POST upload_xml_data`. | Theo [PUBLIC-04](02-tra-cuu-va-kiem-tra-cong-khai.md): kết quả kiểm tra XML hoặc thông báo không hợp lệ. |
| 6 | Không có tài khoản, không có thư hoặc request lỗi. | Không gọi danh sách thư khi chưa có account; lỗi HTTP qua cơ chế chung. | Không tự tạo thư hay coi nội dung cũ là dữ liệu tải mới thành công. |

Căn cứ: [Hộp thư đến](../../../src/app/hop-thu-email/hop-thu-den/index.tsx), [Content](../../../src/app/hop-thu-email/hop-thu-den/Content.tsx), [EmailService](../../../src/app/hop-thu-email/EmailService.ts).

## MAIL-03. Xem lịch sử đồng bộ hộp thư

Điểm bắt đầu: `/hop-thu/dong-bo`.

| Bước | Thao tác người dùng | Xử lý FE / gọi API | Kết quả |
|---|---|---|---|
| 1 | Mở trang, chọn tài khoản. | Lấy tài khoản, dựng bộ lọc cho bảng nhật ký. | Điều kiện theo tài khoản đã chọn. |
| 2 | Lọc/chuyển trang. | `EmailService.getSync` → `GET email/sync` với `lazyLoadEvent`. | Hiển thị các lần đồng bộ, thời gian, query, trạng thái, ghi chú và số lượng. |
| 3 | API trả lỗi hoặc không có dòng. | Lỗi theo cơ chế HTTP; dữ liệu bảng theo response. | Đây là luồng xem lịch sử, chưa ghi nhận nút phát đồng bộ mới tại trang này. |

Căn cứ: [Nhật ký](../../../src/app/hop-thu-email/dong-bo/index.tsx), [EmailService](../../../src/app/hop-thu-email/EmailService.ts).
