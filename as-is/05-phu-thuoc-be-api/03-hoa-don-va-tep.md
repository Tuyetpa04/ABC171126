# AS-IS — Hóa đơn và tệp

[Danh mục phụ thuộc BE/API](README.md)

<!-- Tách dữ liệu FE sử dụng khỏi bảo đảm của backend để tránh coi kiểu dữ liệu và nhánh xử lý ở FE là contract đã được BE xác nhận. -->

Xem hóa đơn, in hóa đơn và cập nhật PDF là ba chức năng riêng. Metadata chỉ được mô tả theo điều kiện FE đọc, không xác nhận file thực tế đang truy cập được.

## Danh sách và cập nhật nghiệp vụ

| Chức năng | Request quan sát trong FE | Dữ liệu FE gửi | Dữ liệu FE đọc / kết quả FE chờ |
|---|---|---|---|
| Danh sách | `GET invoices/account/{account}/type/{type}` | Query `lazyLoadEvent`. | `items`, `totalRecords`; dữ liệu header/detail, khóa hóa đơn và metadata file. |
| Thống kê / đếm | `GET` đường dẫn danh sách thêm `/aggs`, `/count` | Query `lazyLoadEvent`. | Dữ liệu tổng hợp/đếm để dựng UI. |
| Ưu tiên đồng bộ | `PATCH invoices/{id}/priority` | ID trong path. | Thành công/lỗi và nạp lại. |
| Nhãn / ghi chú | `PATCH invoices/{id}/tags`, `/comment` | Tương ứng `{tags}`, `{comment}`. | Dữ liệu lưu lại; UI cập nhật/tải lại theo caller. |
| Kỳ kê khai / ẩn / trạng thái | `PATCH invoices/{id}/nkekhai`, `/hide_status`, `/tthai` | Dữ liệu kỳ kê khai; `{hide_status}`; `{tthai}`. | Kết quả cập nhật từ BE. |
| Liên quan / thông tin | `GET invoices/{id}/relative`, `/related`, `/invoice-info` | ID trong path. | Object/danh sách hiển thị trong các phần thông tin. |
| MST trên danh sách | `GET invoices/tax-codes` | `account`, `type`, `filters` dạng chuỗi. | Danh sách cho bộ lọc. |

## Xem, in và cập nhật PDF

| Chức năng | Request quan sát trong FE | Dữ liệu FE gửi | Dữ liệu FE đọc / kết quả FE chờ |
|---|---|---|---|
| Xem hóa đơn | URL `invoices/{id}/download/pdf` hoặc `/download/invoice.html`; khi cần: `GET invoices/{id}/search-hint`, `/pdf`, hoặc crawl detail. | ID; `htmlVer` khi dựng lại HTML; crawl dùng khóa và tài khoản liên quan. | Metadata `pdf_tcgp`, `pdf`, `gmail.pdf.content`; hint đọc `invoice`, `msttcgp`, `search_key`, `hint.search_key`, `hint.search_link_1`. `/pdf` trả JSON được FE đọc, không khai báo blob. |
| In hóa đơn | URL browser `invoices/{id}/download/pdf` hoặc `/download/invoice.html`. | ID và tham số URL theo caller. | Nội dung phục vụ browser; quyết định nhánh dựa metadata file ở FE. |
| Cập nhật PDF | `POST invoices/{id}/attachments` | FormData `attachment`, `account`, `purpose: pdf`; FE kiểm tra MIME PDF. | Kết quả upload và nạp lại hóa đơn. Không dùng endpoint upload PDF riêng của TNCN. |
| Tệp đính kèm | `GET/POST invoices/{id}/attachments`; `PUT/DELETE invoices/{id}/attachments/{attachment}`; URL thêm `/download`. | Danh sách: `lazyLoadEvent`; thêm: dữ liệu upload; sửa: `{description}`. | Danh sách, kết quả lưu/xóa và file download. |

## XML và tải hàng loạt

| Chức năng | Request quan sát trong FE | Dữ liệu FE gửi | Dữ liệu FE đọc / kết quả FE chờ |
|---|---|---|---|
| XML đơn | `GET export/xml-single?id={id}` | ID trong query; responseType blob. | Service trả `{data, filename}`; filename lấy từ `content-disposition`. |
| XML hàng loạt | `POST export/xml` | `{ids, cachedZips}`; responseType blob. | `data`, `filename`, `successCount`, `totalCount`; hai số đếm đọc từ `x-success-count`, `x-total-count`. |
| PDF hàng loạt | `POST invoices/batch-download/pdf` | `{ids}`; responseType blob. | Nội dung file để lưu. |
| URL hàng loạt | URL `invoices/batch-download/{batchType}` | Query `ids` nối dấu phẩy, `type`. | Browser phục vụ nội dung theo loại; không tự đi qua interceptor Axios. |

## Điều kiện FE và phụ thuộc dữ liệu

FE kiểm tra `detail_id`/`detail.hdhhdvu`, metadata PDF và search hint để chọn crawl hay mở HTML/PDF. Luồng XML nhận kết quả crawl có `existedXml` hoặc `xmlBase64`, rồi thử tải file. Helper mặc định thử tối đa 10 lần, cách 1.500 ms; điều kiện có số lượng thành công lớn hơn 0 chưa yêu cầu toàn bộ ID đã tải đủ.

Tải hàng loạt chỉ mở phần điều phối khi còn thiếu dữ liệu theo kiểm tra của caller; đủ dữ liệu có nhánh tải trực tiếp. Không coi nút tải hàng loạt luôn mở dialog. Cần BE xác nhận ý nghĩa header số lượng, file thiếu một phần, thời điểm file sẵn sàng và kết quả khi file bị lỗi/xóa dù metadata còn tồn tại.

## Căn cứ source

[app/hoa-don/InvoicesService.ts](../../../src/app/hoa-don/InvoicesService.ts), [app/hoa-don/ExportService.ts](../../../src/app/hoa-don/ExportService.ts), [app/hoa-don/List.tsx](../../../src/app/hoa-don/List.tsx), [app/hoa-don/view-original-pdf.ts](../../../src/app/hoa-don/view-original-pdf.ts), [app/hoa-don/invoice-xml-crawl.ts](../../../src/app/hoa-don/invoice-xml-crawl.ts).
