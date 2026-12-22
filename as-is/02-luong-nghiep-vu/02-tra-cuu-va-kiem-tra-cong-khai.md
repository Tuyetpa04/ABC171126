# Luồng tra cứu và kiểm tra ngoài App

Màn hình: `/invoice-info`, `/xml-info`, `/chung-tu-info`, `/kiem-tra-hoa-don`. Tác nhân: **guest**. Đây là các route được đăng ký ngoài App; quyền đọc dữ liệu tại API chưa được kiểm chứng.

<!-- Chỉ mô tả kết quả do FE hiển thị, vì việc gửi XML lên API không chứng minh FE tự kiểm chứng chữ ký hoặc tính hợp pháp của hóa đơn. -->

## PUBLIC-01. Xem thông tin hóa đơn hoặc XML

Điểm bắt đầu: mở `/invoice-info?id=...` hoặc `/xml-info?id=...`.

| Bước | Thao tác người dùng | Xử lý FE / gọi API | Kết quả |
|---|---|---|---|
| 1 | Mở liên kết. | Root router dùng cùng `InvoiceInfo`, truyền `from=invoice` hoặc `from=xml`; trang đọc `id` từ query. | Xác định ngữ cảnh lấy dữ liệu. |
| 2 | — | Hóa đơn: `GET invoices/{id}/invoice-info`. XML: `GET upload_xml_data/{id}`. | Nhận dữ liệu hóa đơn hoặc `inspected_data`, thông tin kiểm tra liên quan. |
| 3 | — | Ánh xạ trạng thái, các bên mua/bán và thông tin chữ ký từ dữ liệu trả về; component `TaxCodeInfo` tra cứu MST. | Hiển thị thông tin hóa đơn và thông tin các bên. |
| 4 | Chọn xem/tra cứu trạng thái. | Mở `InvoiceStatus`; lấy captcha và gửi điều kiện tới API tra cứu hóa đơn khách. | Hiển thị kết quả trạng thái theo response. |
| 5 | Gặp phản hồi thiếu dữ liệu hoặc request lỗi. | Theo xử lý tại trang và HTTP client; không có bước FE tự tái tạo dữ liệu hóa đơn bị thiếu. | Không kết luận dữ liệu công khai luôn truy cập được. |

Form **Gán mã tra cứu** có khai báo hook trong trang nhưng không có lời gọi `renderPatchKey()` ở JSX; không mô tả thành một bước hoàn chỉnh mà người dùng có thể mở tại hai route này.

Căn cứ: [Root router](../../../src/index.tsx), [InvoiceInfo](../../../src/pages/invoice-info/index.tsx), [InvoiceInfoService](../../../src/pages/invoice-info/InvoiceInfoService.ts), [InvoiceStatus](../../../src/pages/invoice-info/InvoiceStatus.tsx), [TaxCodeInfo](../../../src/shared/components/TaxCodeInfo.tsx).

## PUBLIC-02. Xem thông tin chứng từ TNCN

Điểm bắt đầu: mở `/chung-tu-info` kèm query thông tin chứng từ.

| Bước | Thao tác người dùng | Xử lý FE / gọi API | Kết quả |
|---|---|---|---|
| 1 | Mở liên kết chứng từ. | Trang đọc query, lấy chi tiết qua `ChungTuTncnViewService.getDetail`. | Nhận mô hình chứng từ để hiển thị. |
| 2 | — | Ghép thông tin đơn vị, người nộp thuế, số tiền, trạng thái theo dữ liệu nhận; tra cứu thông tin MST liên quan. | Hiển thị nội dung chứng từ. |
| 3 | Thiếu ID hoặc API lỗi. | Thiếu ID đặt lỗi “Thiếu mã chứng từ”; request reject đặt lỗi “Không tải được thông tin chứng từ” và xóa `view`. | Render lỗi tại trang thay cho nội dung chứng từ. |

Căn cứ: [ChungTuInfo](../../../src/pages/chung-tu-info/index.tsx), [ViewService](../../../src/app/chung-tu-tncn/ChungTuTncnViewService.ts).

## PUBLIC-03. Tra cứu hóa đơn bằng thông tin và captcha

Điểm bắt đầu: `/kiem-tra-hoa-don`.

| Bước | Thao tác người dùng | Xử lý FE / gọi API | Kết quả |
|---|---|---|---|
| 1 | Mở trang. | `HDDTService.getCaptcha()` gọi `GET /external_accounts/captcha`. | Hiển thị captcha; chọn mặc định loại hóa đơn đầu tiên. |
| 2 | Nhập thông tin hóa đơn và captcha; bấm tra cứu. | Chuẩn hóa ký hiệu; kiểm tra độ dài phần nguyên/thập phân của tổng tiền; xóa kết quả cũ; chặn gửi lặp khi đang xử lý. | Nếu không hợp lệ, hiển thị lỗi ngay tại trang. |
| 3 | — | `GET /query/guest-invoices`, gửi loại hóa đơn, MST bên bán, ký hiệu, số hóa đơn, tổng tiền/ngày và khóa/nội dung captcha. | Nhận kết quả tra cứu. |
| 4 | — | Có `tthai`: ánh xạ trạng thái, kết quả xử lý, thông báo sai sót và hóa đơn liên quan. Có `message`: hiện message; không có kết quả: báo không tìm thấy. | Hiển thị kết quả tương ứng, không tự suy ra trạng thái từ dữ liệu nhập. |
| 5 | Request kết thúc hoặc bấm làm mới. | `finally` gỡ cờ gửi và nạp captcha mới; thao tác reset xóa dữ liệu/kết quả theo handler. | Sẵn sàng tra cứu tiếp; lỗi có message được đưa vào vùng thông báo. |

Căn cứ: [Trang kiểm tra](../../../src/pages/kiem-tra-hoa-don/index.tsx), [HDDTService](../../../src/pages/kiem-tra-hoa-don/HDDTService.ts).

## PUBLIC-04. Tải XML lên để kiểm tra

Điểm bắt đầu: chức năng chọn XML trong trang kiểm tra, hoặc tệp XML trong [hộp thư](07-hop-thu.md).

| Bước | Thao tác người dùng | Xử lý FE / gọi API | Kết quả |
|---|---|---|---|
| 1 | Chọn XML từ máy hoặc từ thư. | `UploadXml` đọc file; với thư, `Content` giải mã base64. Truyền chuỗi vào `CheckXml`. | Có nội dung XML đầu vào. |
| 2 | — | `POST upload_xml_data` với `{ xmlContent }`. | Chờ API kiểm tra. |
| 3 | — | Response có `_id`: lưu ID và mở cửa sổ kết quả; không có `_id`: đóng cửa sổ và gọi `showInvalid`. | Hiện bản HTML cùng trang `/xml-info?id=...`, hoặc thông báo định dạng/dữ liệu không hợp lệ do FE quy định. |
| 4 | Chọn In hóa đơn hoặc In kết quả kiểm tra. | Mở URL HTML của XML hoặc route `/xml-info`. | Chuyển sang trang/cửa sổ in; đây không phải bước tải XML hàng loạt. |
| 5 | API lỗi. | `finally` gỡ cờ xử lý; lỗi HTTP theo cơ chế chung. | Không có nhánh xác nhận thành công chỉ từ việc file đã được đọc. |

Các nút Tải xuống/Ghi chú/Gắn nhãn trong `CheckXml` khi có `me` chưa có handler `onClick` tại JSX đã đọc; không mô tả thành luồng nghiệp vụ đã thực hiện.

Căn cứ: [UploadXml](../../../src/app/dashboard/UploadXml.tsx), [CheckXml](../../../src/shared/components/check-xml/index.tsx), [CheckXmlService](../../../src/shared/components/check-xml/CheckXmlService.ts).
