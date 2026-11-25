# Quy tắc hóa đơn — xem, in, PDF và XML

[Danh mục quy tắc và trạng thái](README.md)

<!-- Tách Xem, In và Cập nhật PDF thành các chức năng riêng dù tài liệu luồng hiện còn gộp chúng ở INV-02. -->

**Luồng liên quan:** [04-hoa-don](../02-luong-nghiep-vu/04-hoa-don.md), [02-tra-cuu-va-kiem-tra-cong-khai](../02-luong-nghiep-vu/02-tra-cuu-va-kiem-tra-cong-khai.md).

## Quy tắc theo chức năng

| Mã quy tắc | Chức năng | Điều kiện / quy tắc trong source | FE cho phép, chặn hoặc xử lý | Căn cứ |
|---|---|---|---|---|
| `R-INV-001` | Tìm hóa đơn — khoảng ngày | `tdlap` có hai phần tử và từ ngày lớn hơn đến ngày. | Báo Ngày lập hóa đơn không hợp lệ; không áp dụng bộ lọc. | [app/hoa-don/List.tsx](../../../src/app/hoa-don/List.tsx) |
| `R-INV-002` | Tìm hóa đơn — số hóa đơn | Có shdon và độ dài chuỗi lớn hơn 8. | Báo Số hóa đơn không hợp lệ; không tìm. | [app/hoa-don/List.tsx](../../../src/app/hoa-don/List.tsx) |
| `R-INV-003` | Tìm hóa đơn — MST bên bán | Có nbmst và validator `validateTaxCode` của thư viện trả false. | Chặn MST bên bán không hợp lệ; không gán validator đó thành kiểm tra tồn tại doanh nghiệp. | [app/hoa-don/List.tsx](../../../src/app/hoa-don/List.tsx) |
| `R-INV-004` | Tìm hóa đơn — MST bên mua | Có nmmst và `validateTaxCode` trả false. | Chặn MST bên mua không hợp lệ. | [app/hoa-don/List.tsx](../../../src/app/hoa-don/List.tsx) |
| `R-INV-005` | Tìm hóa đơn — cập nhật kết quả | Validation thành công. | Đổi requiredParams, xóa chọn dòng và tổng cũ; bảng truy vấn lại theo điều kiện mới. | [app/hoa-don/List.tsx](../../../src/app/hoa-don/List.tsx) |
| `R-INV-006` | Lọc hóa đơn chưa gán nhãn | Tập tags có giá trị đặc biệt `isNull`. | Gửi điều kiện tags có kích thước 0; nếu không có isNull thì dùng điều kiện in với tập tags hoặc null. | [app/hoa-don/List.tsx](../../../src/app/hoa-don/List.tsx) |
| `R-INV-007` | Xem hóa đơn — thiếu chi tiết | Không có detail_id hoặc danh sách detail.hdhhdvu rỗng theo điều kiện handler view. | Crawl detail trước, chờ theo handler rồi mở View. Không suy ra đã kiểm tra lưu đủ dữ liệu ở BE từ promise resolve. | [app/hoa-don/List.tsx](../../../src/app/hoa-don/List.tsx) |
| `R-INV-008` | Xem hóa đơn — chọn PDF ngay | Helper nhận metadata PDF đạt điều kiện. | Chọn PDF mà không tự crawl; xem bảng quyết định dưới đây. | [app/hoa-don/view-original-pdf.ts](../../../src/app/hoa-don/view-original-pdf.ts) |
| `R-INV-009` | Xem hóa đơn — thiếu mã tra cứu | Sau search-hint vẫn thiếu searchKey đã trim. | Helper trả show_html; View chọn HTML. | [app/hoa-don/view-original-pdf.ts](../../../src/app/hoa-don/view-original-pdf.ts) |
| `R-INV-010` | Xem hóa đơn — tự lấy PDF | Có searchKey và nhà cung cấp/link thuộc điều kiện proxy helper. | Gọi downloadPdf; không thuộc điều kiện thì no_auto_crawl và View chọn HTML. | [app/hoa-don/View.tsx](../../../src/app/hoa-don/View.tsx) |
| `R-INV-011` | In hóa đơn | Handler print kiểm tra chi tiết; nếu thiếu thì crawl trước, lỗi crawl thì return. | Mở download/pdf khi có metadata pdf_tcgp, pdf hoặc gmail.pdf; còn lại invoice.html. Đây là handler riêng với Xem. | [app/hoa-don/List.tsx](../../../src/app/hoa-don/List.tsx) |
| `R-INV-012` | Cập nhật PDF hóa đơn | File đầu tiên phải có MIME `application/pdf`. | Sai MIME thì báo và reject; đúng thì FormData thêm attachment/account/purpose=pdf. Form ghi tối đa 5 MB nhưng handler này không kiểm tra file.size. | [app/hoa-don/View.tsx](../../../src/app/hoa-don/View.tsx) |
| `R-INV-013` | Tải XML một hóa đơn — bảng tổng hợp | `!item.header.nky && item.header.hthdon === 2`. | Chặn trước tải, báo Hóa đơn không mã gửi theo Bảng Tổng Hợp; không quy điều kiện này chỉ về ttxly=6. | [app/hoa-don/List.tsx](../../../src/app/hoa-don/List.tsx) |
| `R-INV-014` | Tải XML một hóa đơn — thiếu XML | Chưa có item.xml. | Crawl XML rồi kiểm tra helper, tiếp tục chờ API tải file; helper không nhận diện thành công thì báo lỗi. | [app/hoa-don/List.tsx](../../../src/app/hoa-don/List.tsx) |
| `R-INV-015` | Xem XML một hóa đơn | Thao tác viewXml. | Gọi export/xml-single và mở Blob XML trong tab; handler này khác downloadXml. | [app/hoa-don/List.tsx](../../../src/app/hoa-don/List.tsx) |
| `R-INV-016` | Tải XML nhiều — thiếu dữ liệu | Phân nhóm có missingItems. | Mở Danh sách hóa đơn tải XML; nếu đủ dữ liệu và không có nhóm BTH bị bỏ qua thì tải thẳng. | [app/hoa-don/List.tsx](../../../src/app/hoa-don/List.tsx) |
| `R-INV-017` | Tải XML nhiều — nhóm bị bỏ qua | Không có missingItems nhưng có bthSkippedItems. | Không còn dòng tải được thì báo bỏ qua; còn dòng hợp lệ thì hỏi xác nhận rồi chỉ tải các dòng đó. | [app/hoa-don/List.tsx](../../../src/app/hoa-don/List.tsx) |
| `R-INV-018` | Xem hóa đơn liên quan | showRelative chỉ mở khi header.tthai thuộc 2, 3, 4, 5, 6. | Ngoài tập này handler không bật displayRelative. | [app/hoa-don/List.tsx](../../../src/app/hoa-don/List.tsx) |
| `R-INV-019` | Hủy kê khai nhiều dòng | Có các dòng được chọn và người dùng xác nhận. | PATCH nkekhai về các giá trị rỗng theo handler; Promise.all thành công mới báo/reload. | [app/hoa-don/List.tsx](../../../src/app/hoa-don/List.tsx) |
| `R-INV-020` | Ẩn cảnh báo nhiều dòng | Có các dòng được chọn và người dùng xác nhận. | PATCH hide_status=true; không đổi tthai hoặc ttxly theo handler này. | [app/hoa-don/List.tsx](../../../src/app/hoa-don/List.tsx) |
| `R-INV-021` | Kết quả crawl chi tiết | `existedDetail === true` ở object, phần tử mảng hoặc phần tử result.data. | Helper trả true nếu có ít nhất một phần tử đạt; không đòi mọi phần tử đều thành công. | [app/hoa-don/invoice-detail-crawl.ts](../../../src/app/hoa-don/invoice-detail-crawl.ts) |
| `R-INV-022` | Kết quả crawl XML | `existedXml === true` hoặc xmlBase64 truthy ở object/mảng/result.data. | Helper trả true nếu nhận diện ít nhất một phần tử; khác điều kiện đã tải được toàn bộ file. | [app/hoa-don/invoice-xml-crawl.ts](../../../src/app/hoa-don/invoice-xml-crawl.ts) |
| `R-INV-023` | Chờ file XML sau crawl | Mặc định tối đa 10 lần, chờ 1500 ms giữa các lượt chưa đạt. | Có totalCount>0 và successCount>0 thì trả kết quả; thiếu successCount nhưng có data cũng trả. Hết lượt thì throw lỗi cuối/fallback. | [app/hoa-don/invoice-xml-crawl.ts](../../../src/app/hoa-don/invoice-xml-crawl.ts) |
| `R-INV-024` | Tra cứu công khai — tổng tiền | Phần nguyên dài hơn 14 hoặc phần thập phân dài hơn 7 khi có tổng tiền. | Báo tổng tiền không hợp lệ, không gửi query. | [pages/kiem-tra-hoa-don/index.tsx](../../../src/pages/kiem-tra-hoa-don/index.tsx) |
| `R-INV-025` | Kiểm tra XML upload | Response `uploadXmlData` có `_id`. | Có id thì mở kết quả; không có id thì showInvalid. Không coi FE là bộ tự xác minh chữ ký độc lập. | [shared/components/check-xml/index.tsx](../../../src/shared/components/check-xml/index.tsx) |

## Quyết định bản hiển thị PDF

| Điều kiện | Quyết định của helper / hành vi View |
|---|---|
| pdf_tcgp có bucketName và pathName không rỗng sau trim. | Metadata đủ cho nhánh already_servable. |
| pdf có bucketName không rỗng sau trim. | Metadata đủ cho nhánh already_servable; helper không yêu cầu pathName ở nhánh này. |
| gmail.pdf.content là chuỗi không rỗng. | Metadata đủ cho nhánh already_servable. |
| Chưa đạt metadata. | Resolve search-hint rồi xét mã/MST/link. |
| Có mã và MST TCGP thuộc `0106026495`, `0101243150`, `0309478306`, `0401486901`. | Đủ gate MST cho nhánh crawl proxy. |
| Có mã và link chứa một marker `tracuuhoadon.minvoice.com.vn`, `meinvoice.vn`, `tracuu.xuathoadon.vn`, `vin-hoadon.com`. | Đủ gate link cho nhánh crawl proxy. |
| Tự crawl trả NOT_FOUND hoặc catch lỗi ở View. | Handler vẫn chọn chế độ PDF theo nhánh đã đọc; không chuyển giả định sang thông báo đã có PDF. |

Căn cứ: [view-original-pdf.ts](../../../src/app/hoa-don/view-original-pdf.ts), [View.tsx](../../../src/app/hoa-don/View.tsx). Điều kiện metadata là quyết định FE, chưa kiểm tra URL thực sự đọc được.

## Trạng thái hóa đơn

Danh mục tthai, ttxly, warning.status và kết quả thông báo sai sót xem các mục 1–3, 21 của [danh mục trạng thái](10-danh-muc-trang-thai.md). Source không định nghĩa ở đây một state machine đầy đủ cho phép người dùng tự chuyển lần lượt các trạng thái pháp lý đó; không tự vẽ chuỗi 1 → 2 → 3 → 4 → 5 → 6.
