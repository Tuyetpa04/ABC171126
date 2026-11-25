# AS-IS — Hộp thư, danh mục và tra cứu

[Danh mục phụ thuộc BE/API](README.md)

<!-- Tách dữ liệu FE sử dụng khỏi bảo đảm của backend để tránh coi kiểu dữ liệu và nhánh xử lý ở FE là contract đã được BE xác nhận. -->

Các phần này có cả dữ liệu lưu tại API ứng dụng và lời gọi dịch vụ bên ngoài. Đường dẫn có chữ `public` hoặc trang guest không chứng minh endpoint đã được kiểm tra quyền truy cập.

## Hộp thư và danh mục

| Chức năng | Request quan sát trong FE | Dữ liệu FE gửi | Dữ liệu FE đọc / kết quả FE chờ |
|---|---|---|---|
| Tài khoản email | CRUD `email` | Form có name, email, password, host, port, tls và cấu hình sync. | Dữ liệu tài khoản, kết quả lưu/xóa. |
| Lịch sử / email | `GET email/sync`; `GET email/email_messages`; `GET email/email_messages/{id}` | Query lazy; filter account, `hasMimeXml`, nội dung tìm và sort theo caller. | `items`, `totalRecords`; chi tiết dùng `detail.subject/from/date/html/attachments`; attachment có filename, contentType, content base64. |
| Callback Gmail còn trong source | `GET gmail/getNewToken`; `POST gmail/makeToken` | Tương ứng `state`; `{id, code}`. | Response theo callback; không đồng nhất với form tài khoản IMAP của module email. |
| Đồng bộ hàng hóa / đối tượng | `POST category/{account}/products/sync` hoặc `/parties/sync` | Account trong path. | Kết quả đồng bộ rồi nạp danh sách. |
| Danh sách hàng hóa / đối tượng | `GET category/{account}/products` hoặc `/parties` | `lazyLoadEvent`, `hidden`. | Dữ liệu danh mục và các phần product/party lồng trong item ở caller. |
| Sửa tên / gán mã | `POST category/product-names/{id}/update`, `/set-code`; tương tự `party-names` | Dữ liệu từ form. | Kết quả cập nhật quan hệ tên/mã. |
| Sửa mã / bản ghi | `POST category/products/{id}/update-code`, `/update`; tương tự `parties` | Dữ liệu từ form. | Kết quả lưu. |
| Tìm và nhập mã theo lô | `GET category/{account}/find-one-product`, `/find-products`; tương tự party/parties; `POST …/batch-store-product-code` hoặc `/batch-store-party-code` | GET params/lazy; POST `{items}`. | Kết quả đối chiếu/lưu; validation mã và dựng file import/export ở FE không thay thế validation BE. |

## Tra cứu và trang ngoài App

| Chức năng | Request quan sát trong FE | Dữ liệu FE gửi | Dữ liệu FE đọc / kết quả FE chờ |
|---|---|---|---|
| Thông tin doanh nghiệp theo MST | `GET org-by-tax-code/{taxCode}` | MST. | Caller có fallback tên `tennnt`, `ten_cty`, `ten_nnt` theo ngữ cảnh. |
| Tra cứu qua proxy | `GET category/public/dsdkts/{mst}/manager` | MST hoặc khóa định danh theo caller; timeout 15 giây. | Tra cứu MST đọc `mst`, `tennnt`, `tthai`, các trường địa chỉ; CCCD có bước đổi tên field để hiển thị. |
| Tra cứu M-Invoice | `GET https://mst.minvoice.com.vn/api/System/SearchTaxCodeV2`; `/SearchCMND` | Query `tax` hoặc `cid`; withCredentials false. | Dữ liệu dịch vụ ngoài. Luồng CCCD có nhánh fallback khi proxy reject. |
| Kiểm tra hóa đơn guest | `GET external_accounts/captcha`; `GET query/guest-invoices` | Captcha; query `type`, `mst`, `khmshdon`, `khhdon`, `shdon`, `tgtttbso`, `tdlap`, `cvalue`, `ckey`. | Captcha `key/content`; tra cứu đọc trạng thái `tthai`, `ttxly`, thông báo sai sót/quan hệ hóa đơn và message. |
| Upload XML kiểm tra | `POST upload_xml_data` | `{xmlContent}`. | `_id` để chuyển tới thông tin; thiếu ID có nhánh báo XML không hợp lệ. |
| Thông tin XML / hóa đơn | `GET upload_xml_data/{id}`; `GET invoices/{id}/invoice-info`; URL `upload_xml_data/{id}/html` | ID. | JSON để dựng thông tin hoặc HTML để browser hiển thị. Việc render không tự chứng minh chữ ký hợp lệ. |

## Phụ thuộc cần đối chiếu

Quyền xem nội dung thư và file, lọc theo account, định dạng MIME/base64, kết quả tra cứu rỗng so với lỗi, quota/timeout dịch vụ ngoài và quyền guest cần kiểm tra tại API. FE phân biệt một số MIME để hiển thị PDF/XML; không xác nhận mọi MIME hoặc attachment đều được xử lý. Không đưa password/token hay nội dung hồ sơ thật vào tài liệu.

## Căn cứ source

[app/hop-thu-email/EmailService.ts](../../../src/app/hop-thu-email/EmailService.ts), [app/hop-thu/GmailService.ts](../../../src/app/hop-thu/GmailService.ts), [app/danh-muc/hang-hoa/ProductService.ts](../../../src/app/danh-muc/hang-hoa/ProductService.ts), [app/danh-muc/doi-tuong/PartyService.ts](../../../src/app/danh-muc/doi-tuong/PartyService.ts), [service/TaxCodeService.ts](../../../src/service/TaxCodeService.ts), [service/MstMivService.ts](../../../src/service/MstMivService.ts), [pages/kiem-tra-hoa-don/HDDTService.ts](../../../src/pages/kiem-tra-hoa-don/HDDTService.ts), [pages/invoice-info/InvoiceInfoService.ts](../../../src/pages/invoice-info/InvoiceInfoService.ts), [shared/components/check-xml/CheckXmlService.ts](../../../src/shared/components/check-xml/CheckXmlService.ts).
