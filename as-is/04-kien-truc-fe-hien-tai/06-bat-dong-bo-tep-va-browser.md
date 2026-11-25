# Bất đồng bộ, tệp và tương tác trình duyệt

[Mục lục kiến trúc](README.md)

<!-- Tách yêu cầu crawl, dữ liệu đã lưu và tệp tải được vì các mốc này không kết thúc cùng thời điểm trong các helper FE. -->

## 1. Các mẫu điều phối bất đồng bộ

| Mẫu | Vị trí | Trách nhiệm FE |
|---|---|---|
| Phát crawl qua backend ứng dụng | CrawlDataSync. | Gửi payload tài khoản/hóa đơn, metadata phiên, timeout, AbortSignal; chuẩn hóa lỗi rồi trả/throw. |
| Điều phối nhiều request hóa đơn | runStaggeredInvoiceCrawls. | Chọn overlap/sequential, phát request theo lịch, callback từng dòng, xử lý hết phiên/hủy. |
| Chờ file sau crawl | downloadInvoiceXmlAfterCrawl. | Lặp API export với giới hạn; đọc metadata thành công một phần hoặc Blob khi không có header. |
| Phiên đồng bộ TNCN | chung-tu-manual-crawl và ChungTuTncnService. | Mở/đọc trạng thái phiên, phát danh sách/chi tiết/XML, chờ dữ liệu theo nhánh helper. |
| Poll tác vụ thuế | Crup tờ khai/giấy nộp tiền dùng useInterval. | Theo statusCrawl, step/requestId, bộ đếm retry; V1/V2 gọi API kiểm tra khác nhau. |
| Retry thông báo | DialogThongBao dùng setTimeout và sequence ref. | Chỉ retry pending còn lượt, bỏ response cũ sau đóng/đổi. |
| Chặn request trùng | List tờ khai dùng map ref theo transactionCode. | Không phát thêm request XML cùng mã khi lần trước chưa kết thúc. |

Căn cứ: [CrawlService](../../../src/service/CrawlService.ts), [bộ điều phối](../../../src/app/hoa-don/staggered-invoice-crawls.ts), [chờ XML](../../../src/app/hoa-don/invoice-xml-crawl.ts), [helper TNCN](../../../src/app/chung-tu-tncn/chung-tu-manual-crawl.ts), [Crup tờ khai](../../../src/app/to-khai-thue/Crup.tsx), [Crup giấy nộp tiền](../../../src/app/giay-nop-tien/Crup.tsx), [List tờ khai](../../../src/app/to-khai-thue/List.tsx).

Không có một job runner tập trung tại root trong các file trên; các dialog/helper sở hữu lịch, ref và trạng thái của tác vụ mình quản lý. Không gán API hoặc thời gian polling của TNCN cho hóa đơn/thuế điện tử nếu source mỗi nhánh khác nhau.

## 2. Hủy, cleanup và kết quả cũ

| Cơ chế | Nơi có bằng chứng | Phạm vi |
|---|---|---|
| AbortController / signal | Cửa sổ tải chung và helper crawl. | Hủy request/lịch chờ theo khả năng của caller và helper; chưa xác nhận job server đã dừng. |
| Dọn timer | useInterval, DialogThongBao và timer retry XML tờ khai. | clearInterval/clearTimeout theo effect/đóng/unmount. |
| Sequence ref | Tải thông báo tờ khai. | Không dùng response của lần mở cũ để cập nhật cửa sổ mới. |
| Cờ cancelled cục bộ | Effect mở View hóa đơn và tra cứu trạng thái MST công khai. | Bỏ cập nhật khi effect đã cleanup; không đồng nghĩa mọi request mạng bị abort. |
| isSettledStatus | SharedBulkDownloadDialog. | Không cho callback cancelled ghi đè success/error/no_xml đã chốt. |

Căn cứ: [SharedBulkDownloadDialog](../../../src/app/shared/components/SharedBulkDownloadDialog.tsx), [useInterval](../../../src/hooks/useInterval.tsx), [List tờ khai](../../../src/app/to-khai-thue/List.tsx), [View hóa đơn](../../../src/app/hoa-don/View.tsx), [thông tin TNCN](../../../src/pages/chung-tu-info/index.tsx).

## 3. Các đường đọc và tải tài liệu

| Đường đi | Dữ liệu / cơ chế | Ví dụ |
|---|---|---|
| Axios → Blob → saveAs | File nhị phân từ API, tên tệp theo service/handler. | XML hóa đơn, XML/PDF TNCN theo từng nhánh. |
| API → base64 → data URL → anchor click | Response fileContents/contentType/fileDownloadName. | XML tờ khai/giấy nộp tiền/thông báo. |
| URL trực tiếp → iframe | Browser tự tải tài liệu HTML/PDF. | View hóa đơn, View TNCN, CheckXml, thông báo sai sót. |
| URL trực tiếp → window.open | Tab hoặc cửa sổ tài liệu/in. | Xem XML, in hóa đơn/thông tin. |
| Form POST của browser | Form chứa các ID, đích tải PDF theo nhánh. | Tải PDF nhiều TNCN khi đã đủ dữ liệu và wrapper PDF TNCN. |
| FileReader → parser Excel/XML | Đọc file người dùng chọn trên máy. | XlsxService, UploadXml. |
| Mảng dòng → workbook → Blob | Tạo Excel ngay tại FE. | Bảng kê, danh mục và báo cáo TNCN. |

Căn cứ: [List hóa đơn](../../../src/app/hoa-don/List.tsx), [ExportService](../../../src/app/hoa-don/ExportService.ts), [List TNCN](../../../src/app/chung-tu-tncn/List.tsx), [PDF wrapper TNCN](../../../src/app/chung-tu-tncn/BulkDownloadPdfDialog.tsx), [List tờ khai](../../../src/app/to-khai-thue/List.tsx), [XlsxService](../../../src/service/XlsxService.ts), [UploadXml](../../../src/app/dashboard/UploadXml.tsx).

Các đường browser trực tiếp không chạy qua interceptor Axios của app. Khả năng đọc cookie, mở popup, CORS, CSP hoặc URL tài liệu ở môi trường thực tế cần browser/API để xác nhận.

## 4. Chủ sở hữu xử lý tài liệu

| Loại | FE thực hiện | FE chưa có bằng chứng để xác nhận |
|---|---|---|
| PDF hóa đơn | Quyết định bản xem từ metadata/mã/link; gọi lấy PDF hoặc upload tệp; mở iframe/in. | Metadata đồng nghĩa file luôn đọc được, hoặc mọi nhà cung cấp hỗ trợ cùng cơ chế. |
| XML | Gửi kiểm tra, nhận ID/kết quả, nhận/lưu Blob hoặc base64, chờ file sau crawl. | FE tự kiểm chứng đầy đủ chữ ký hay mọi quy tắc pháp lý của hóa đơn. |
| Excel | Đọc sheet đầu, ánh xạ/format cột và tạo workbook ở các nhánh XlsxService; có nhánh nhận file từ API. | Mọi file đều được tạo tại FE hoặc mọi export đều gồm toàn bộ dữ liệu. |
| ZIP | Có nhánh nhận ZIP từ API và nhánh xử lý nội dung XML/ZIP bằng helper. | Chỉ thấy ZIP trả về là đã tải đủ mọi file dự kiến. |

Căn cứ: [PDF helper](../../../src/app/hoa-don/view-original-pdf.ts), [CheckXml](../../../src/shared/components/check-xml/index.tsx), [XlsxService](../../../src/service/XlsxService.ts), [List TNCN](../../../src/app/chung-tu-tncn/List.tsx).

## 5. Script hỗ trợ và kết nối cục bộ

| Thành phần | Bằng chứng source | Ghi nhận kiến trúc |
|---|---|---|
| SignalR | signalrConnection tạo hubConnection tại localhost:16080 và handlerHub. Dashboard start/stop kết nối trong effect. | Kết nối trực tiếp từ browser tới dịch vụ cục bộ; callback ReceiveMessage đã đọc chưa cập nhật state vì setMessage đang comment. |
| Plugin cục bộ | Topbar có liên kết tải bộ cài. | Liên kết cài đặt không chứng minh plugin đã cài hoặc đang chạy trên máy người dùng. |
| Analytics | public/index.html có gtag và Clarity script. | Được khai báo ngoài cây React; chưa kiểm tra request runtime. Không cần chép ID cấu hình vào tài liệu kiến trúc. |
| Widget hỗ trợ | public/index.html inject Subiz, có gate iframe/excludeTawk/excludeSubiz. Trang kiểm tra hóa đơn còn inject tawk.js riêng. | Có nhiều điểm tải script; chưa khẳng định chúng hoạt động giống nhau trên mọi route. |

Căn cứ: [SignalR](../../../src/service/signalrConnection.ts), [Dashboard](../../../src/app/dashboard/index.tsx), [Topbar](../../../src/app/AppTopbar.tsx), [public/index.html](../../../public/index.html), [trang kiểm tra](../../../src/pages/kiem-tra-hoa-don/index.tsx).
