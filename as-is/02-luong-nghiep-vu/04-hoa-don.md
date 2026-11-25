# Luồng quản lý và tải hóa đơn

Màn hình: `/hoa-don/ban-ra`, `/hoa-don/mua-vao`, `/hoa-don/kiem-tra-mst`, `/hoa-don/nhan-gan`, `/hoa-don/tbss`.

Hai trang mua vào/bán ra dùng `List` chung với `type=purchase`/`sold`; khác bộ lọc/cột bên bán hoặc bên mua. Tác nhân: tài khoản đã đăng nhập App và có tài khoản thuế để chọn.

<!-- Ghi điều kiện tải thẳng hoặc mở cửa sổ dữ liệu thiếu vì tên thao tác tải hàng loạt không có nghĩa mọi lần bấm đều mở dialog. -->

## INV-01. Tìm kiếm và xem tổng tiền

Điểm bắt đầu: mở danh sách hóa đơn mua vào hoặc bán ra.

| Bước | Thao tác người dùng | Xử lý FE / gọi API | Kết quả |
|---|---|---|---|
| 1 | Mở màn hình, chọn tài khoản thuế. | Nạp tài khoản hiển thị và nhãn; dựng form kỳ/ngày, bên mua/bán, trạng thái và điều kiện khác. | Có lựa chọn/bộ lọc theo ngữ cảnh mua hoặc bán. |
| 2 | Nhập bộ lọc, bấm tìm. | `validateSearchForm`; hợp lệ thì cập nhật `requiredParams`, xóa chọn dòng và tổng tiền cũ. | Bảng truy vấn lại; không giữ tổng cũ như kết quả của bộ lọc mới. |
| 3 | — | `GET invoices/account/{account}/type/{type}`, gửi `lazyLoadEvent` dạng JSON string. | Danh sách, phân trang theo response. |
| 4 | Chọn xem tổng tiền. | `getAggs` gọi endpoint `/aggs` theo tài khoản, loại và bộ lọc. | Cập nhật giá trị tổng ở bảng. |
| 5 | Điều kiện không hợp lệ hoặc API lỗi. | Validation dừng truy vấn; lỗi HTTP theo cơ chế chung. | Không tự thay lỗi bằng kết quả hóa đơn hợp lệ. |

Căn cứ: [List](../../../src/app/hoa-don/List.tsx), [InvoicesService](../../../src/app/hoa-don/InvoicesService.ts), [lazyLoadEvent](../../../src/service/lazyLoadEvent.ts).

## INV-02. Xem, in và cập nhật PDF hóa đơn

Điểm bắt đầu: chọn Xem/In trên một hóa đơn.

| Bước | Thao tác người dùng | Xử lý FE / gọi API | Kết quả |
|---|---|---|---|
| 1 | Bấm Xem. | Nếu thiếu `detail_id` hoặc hàng hóa chi tiết: gọi `CrawlDataSync` với `crawlType=detail`; sau đó chờ theo handler rồi mở `View`. | Bắt đầu nhánh xem; có thông báo đồng bộ khi thiếu chi tiết. |
| 2 | — | `View` kiểm tra metadata PDF. Có PDF dùng được theo helper: chọn PDF. Nếu chưa có: gọi `getSearchHint`, ghép mã và nhà cung cấp. | Quyết định loại tài liệu trước khi mở nội dung. |
| 3 | — | Thiếu điều kiện tự lấy PDF: chọn HTML. Đủ điều kiện helper: gọi `GET invoices/{id}/pdf`. | Thành công cập nhật metadata, đổi sang PDF, làm mới iframe/list. Nhánh `NOT_FOUND` hoặc lỗi ở lần tự lấy vẫn chuyển sang chế độ PDF theo handler. |
| 4 | Chọn cập nhật PDF của nhà cung cấp. | Form `renderCreatePdf` kiểm tra MIME PDF; tạo FormData chứa `attachment`, `account`, `purpose=pdf`, gọi API thêm attachment. | Làm mới iframe theo hook; sai loại tệp thì báo và reject. Nhãn form ghi tối đa 5 MB nhưng handler đã đọc không kiểm tra `file.size` như luồng TNCN. |
| 5 | Bấm In từ danh sách. | Thiếu chi tiết thì crawl trước; mở URL `/invoices/{id}/download/pdf` hoặc `/download/invoice.html` theo metadata. | Mở tài liệu ở cửa sổ/tab mới. Crawl lỗi tại handler in thì báo và dừng. |

Nhánh `view` ở List có thông báo thành công sau khi promise crawl resolve; đó là thông báo trong FE, không thay cho kiểm chứng chi tiết đã được lưu đủ ở backend.

Căn cứ: [List](../../../src/app/hoa-don/List.tsx), [View](../../../src/app/hoa-don/View.tsx), [quyết định PDF](../../../src/app/hoa-don/view-original-pdf.ts), [InvoicesService](../../../src/app/hoa-don/InvoicesService.ts).

## INV-03. Xem và tải XML một hóa đơn

Điểm bắt đầu: thao tác XML trên một dòng hóa đơn.

| Bước | Thao tác người dùng | Xử lý FE / gọi API | Kết quả |
|---|---|---|---|
| 1 | Chọn Xem XML. | `GET export/xml-single?id={id}`; tạo Blob XML và mở tab. | Xem nội dung XML trả về. Đây là handler khác với tải XML. |
| 2 | Chọn Tải XML. | Nếu `!header.nky` và `header.hthdon === 2`: báo hóa đơn không mã gửi theo bảng tổng hợp, dừng. | Không gọi nhánh tải trong trường hợp bị chặn. |
| 3 | — | Đã có `item.xml`: gọi `POST export/xml` với danh sách một ID. | Lưu file bằng `saveAs`. |
| 4 | — | Chưa có XML: `POST crawl-api/build-request` với `crawlType=xml`; kiểm tra kết quả bằng `hasInvoiceXmlCrawlSuccess`; tiếp tục gọi helper tải/chờ XML. | Có dữ liệu tải thì lưu file; hẹn reload bảng để cập nhật dấu hiệu XML. |
| 5 | Crawl không trả kết quả XML, tải lỗi hoặc phản hồi yêu cầu đăng nhập CQT. | Hiện message; riêng nhánh file đã có đọc được lỗi blob `{status:401, account}` thì mở form đăng nhập CQT. | Không coi HTTP crawl thành công là đã có file tải được. |

Căn cứ: [List](../../../src/app/hoa-don/List.tsx), [ExportService](../../../src/app/hoa-don/ExportService.ts), [invoice-xml-crawl](../../../src/app/hoa-don/invoice-xml-crawl.ts).

## INV-04. Tải XML/PDF hàng loạt

Điểm bắt đầu: chọn chế độ thao tác nhiều dòng, đánh dấu hóa đơn, thực hiện tải.

| Bước | Thao tác người dùng | Xử lý FE / gọi API | Kết quả |
|---|---|---|---|
| 1 | Chọn hóa đơn và loại tệp. | Phân nhóm đủ dữ liệu, thiếu dữ liệu; XML còn có nhóm bảng tổng hợp bị bỏ qua. | Quyết định tải trực tiếp hay mở cửa sổ xử lý dữ liệu thiếu. |
| 2 | Tải XML khi tất cả dòng hợp lệ đã có XML. | `POST export/xml` với `ids`. | Lưu ZIP trực tiếp, không mở cửa sổ danh sách tải XML. |
| 3 | Tải XML có dòng thiếu XML. | Mở **Danh sách hóa đơn tải XML** qua `BulkDownloadXmlDialog`. Người dùng chọn đồng bộ; wrapper gọi crawl XML và cập nhật trạng thái từng dòng. | Tách các dòng đã sẵn sàng và còn lỗi/thiếu dữ liệu. |
| 4 | Tải PDF khi có dòng thiếu dữ liệu. | Mở cửa sổ của `BulkDownloadPdfDialog`; wrapper xử lý phần thiếu. Nhánh đã đủ dữ liệu gọi tải PDF theo handler. | Dùng API `invoices/batch-download/pdf` khi tải nhóm PDF. |
| 5 | Bấm tải phần đã sẵn sàng hoặc đóng khi đang đồng bộ. | `SharedBulkDownloadDialog` hỏi xác nhận nếu còn dòng chưa đủ hoặc tác vụ đang chạy; nhận callback tải từ wrapper. | Tải phần được chọn theo nhánh; đóng/dừng cập nhật trạng thái FE. |
| 6 | XML chỉ còn nhóm bảng tổng hợp và dòng đủ XML. | Nếu không có dòng tải được: báo đã bỏ qua; nếu còn dòng tải được: hỏi xác nhận rồi tải chúng. | Không gán nhóm bảng tổng hợp thành XML tải thành công. |

Helper `downloadInvoiceXmlAfterCrawl` mặc định thử tải tối đa 10 lần, cách 1.500 ms giữa các lượt cần chờ. Khi có metadata, điều kiện trả kết quả có thể chỉ yêu cầu ít nhất một file thành công; thông báo số lượng không đồng nghĩa toàn bộ file đã đủ.

Căn cứ: [List](../../../src/app/hoa-don/List.tsx), [XML wrapper](../../../src/app/hoa-don/BulkDownloadXmlDialog.tsx), [PDF wrapper](../../../src/app/hoa-don/BulkDownloadPdfDialog.tsx), [cửa sổ chung](../../../src/app/shared/components/SharedBulkDownloadDialog.tsx), [helper tải XML](../../../src/app/hoa-don/invoice-xml-crawl.ts).

## INV-05. Ghi chú, tệp, nhãn và ngày kê khai

Điểm bắt đầu: thao tác dòng hoặc nhóm hóa đơn được chọn.

| Thao tác | Thứ tự xử lý FE / API | Kết quả và nhánh lỗi |
|---|---|---|
| Ghi chú | Mở `Comment` → sửa → `PATCH invoices/{id}/comment` → reload. | Thông báo/làm mới sau khi lưu; lỗi HTTP theo cơ chế chung. |
| Tệp đính kèm | Mở `Attachment` → lấy danh sách → thêm tệp/sửa mô tả/xóa qua endpoint `invoices/{id}/attachments`. | Thêm dùng POST, sửa dùng PUT, xóa dùng DELETE; xem tệp qua URL attachment. Không mặc định xóa tệp có dialog xác nhận. |
| Gán nhãn | Mở `Tags` → chọn nhãn; có thể tạo nhãn mới → lưu bằng `patchTags`. | Nhãn mới thuộc entity `invoices/tags`; lưu gán hóa đơn qua PATCH. |
| Ngày kê khai | Mở `SetDateOfInvoiceDeclaration` → chọn thông tin/ngày → `patchNkekhai`. | Áp dụng theo đối tượng đầu vào của thao tác; điều kiện chi tiết ở component. |
| Hủy kê khai / ẩn cảnh báo | Chọn các dòng → hiện xác nhận → chạy lần lượt các promise PATCH tương ứng, chờ `Promise.all` → reload. | Hủy xác nhận thì không đổi; không suy ra rollback nếu một promise lỗi. |
| Hóa đơn liên quan | Chọn dòng có trạng thái thuộc nhánh `showRelative` → mở `Relative` → lấy dữ liệu liên quan → chọn xem hóa đơn. | Hiện thông tin/danh sách liên quan; không phải màn hình route mới. |

Căn cứ: [Comment](../../../src/app/hoa-don/Comment.tsx), [Attachment](../../../src/app/hoa-don/Attachment.tsx), [Tags](../../../src/app/hoa-don/Tags.tsx), [ngày kê khai](../../../src/app/hoa-don/SetDateOfInvoiceDeclaration.tsx), [Relative](../../../src/app/hoa-don/Relative.tsx), [List](../../../src/app/hoa-don/List.tsx), [InvoicesService](../../../src/app/hoa-don/InvoicesService.ts).

## INV-06. Tra cứu MST và CMND/CCCD

Điểm bắt đầu: mở `/hoa-don/kiem-tra-mst`, nhập một định danh, import Excel hoặc đi từ danh sách hóa đơn với query tài khoản/loại/bộ lọc.

| Bước | Thao tác người dùng | Xử lý FE / gọi API | Kết quả |
|---|---|---|---|
| 1 | Chọn tab MST hoặc CMND/CCCD. | Khởi tạo bộ tra cứu tương ứng; nhánh MST có thể lấy danh sách MST từ hóa đơn theo query. | Danh sách đầu vào. |
| 2 | Nhập một mã hoặc import Excel. | Đọc sheet và dòng bắt đầu qua `XlsxService`; lập danh sách giá trị. | File không có dữ liệu thì báo, không chạy tra cứu hợp lệ giả định. |
| 3 | Tra cứu MST. | Dùng cache trong component; chưa có thì gọi `TaxCodeService.searchTaxCode` → `GET category/public/dsdkts/{mst}/manager`; chuẩn hóa địa chỉ và nhãn trạng thái. | Hiển thị kết quả; nhiều mã được khử trùng, phát cách nhau 300 ms trong handler đã đọc. |
| 4 | Tra cứu CMND/CCCD. | Gọi proxy `searchCMNDv2`; nếu request reject mới fallback `searchCMND` tới M-Invoice. Proxy resolve nhưng không có MST thì trả dòng Không tìm thấy, không đi fallback đó. | Ánh xạ tên, MST cá nhân, địa chỉ, trạng thái theo response. |
| 5 | Bấm xuất kết quả. | Tạo Excel tại FE từ dữ liệu tra cứu. | Có dữ liệu thì lưu file; không có thì báo Không tìm thấy dữ liệu. |

Căn cứ: [MST](../../../src/app/hoa-don/kiem-tra-mst/MST.tsx), [CCCD](../../../src/app/hoa-don/kiem-tra-mst/CCCD.tsx), [TaxCodeService](../../../src/service/TaxCodeService.ts), [MstMivService](../../../src/service/MstMivService.ts).

## INV-07. Quản lý nhãn và xem thông báo sai sót

| Luồng / điểm bắt đầu | Thao tác và API | Kết quả / nhánh khác |
|---|---|---|
| Danh sách nhãn `/hoa-don/nhan-gan` | Nạp `GET invoices/tags` → mở form thêm/sửa → POST hoặc PUT entity; xóa có xác nhận trước DELETE. | Reload danh sách sau thành công; hủy xác nhận không xóa. |
| Thông báo `/hoa-don/tbss` | Chọn tài khoản, loại hóa đơn, khoảng ngày → lấy `hdtbssrses` theo bộ lọc → chọn thông báo. | Mở **Thông báo hóa đơn điện tử có sai sót 04/SS-HĐĐT** với iframe `hdtbssrses/{id}/tbss-html`. |
| In thông báo | Bấm In thông báo → mở cùng URL HTML ở cửa sổ in. | Không có bước FE phát hành/gửi thông báo sai sót trong luồng này. |

Căn cứ: [Nhãn](../../../src/app/hoa-don/nhan-gan/index.tsx), [TagsService](../../../src/app/hoa-don/nhan-gan/TagsService.ts), [danh sách thông báo](../../../src/app/hoa-don/tbss/index.tsx), [ThongBaoSS](../../../src/app/hoa-don/tbss/ThongBaoSS.tsx).
