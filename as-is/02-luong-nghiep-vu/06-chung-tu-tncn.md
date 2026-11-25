# Luồng chứng từ khấu trừ thuế TNCN

Màn hình: `/chung-tu-tncn`. Tác nhân: tài khoản đã đăng nhập App; chọn tài khoản CQT để làm việc.

<!-- Giữ luồng chứng từ riêng vì các API chi tiết, phiên đồng bộ và cách tải file khác hóa đơn dù có dùng cùng cửa sổ tải hàng loạt. -->

## TNCN-01. Tra cứu và xem chứng từ

| Bước | Thao tác người dùng | Xử lý FE / gọi API | Kết quả |
|---|---|---|---|
| 1 | Mở trang, chọn tài khoản và bộ lọc, bấm tìm. | Validation → cập nhật `requiredParams`, xóa chọn dòng/tổng cũ → `GET chung-tu-tncn/account/{account}` với `lazyLoadEvent`. | Bảng chứng từ theo bộ lọc. |
| 2 | Bấm Xem tổng tiền. | `GET chung-tu-tncn/account/{account}/aggs` theo điều kiện. | Cập nhật tổng tiền tại bảng. |
| 3 | Chọn xem chứng từ. | Mở `View`; gọi `GET chung-tu-tncn/{id}/detail`, nạp `view` và cảnh báo từ response. | Hiển thị tài liệu HTML; có PDF theo metadata thì cho chuyển sang PDF. |
| 4 | Chi tiết lỗi. | Toast không thể tải chi tiết và đóng cửa sổ; `finally` dừng loading. | Không giữ cửa sổ chi tiết như một lần xem thành công. |
| 5 | In/tải PDF. | Dùng URL HTML/PDF từ ViewService hoặc API `GET chung-tu-tncn/{id}/download/pdf`. | Mở/in hoặc lưu PDF theo thao tác. Chưa kiểm chứng việc tạo file phía BE. |

Căn cứ: [List](../../../src/app/chung-tu-tncn/List.tsx), [View](../../../src/app/chung-tu-tncn/View.tsx), [Service](../../../src/app/chung-tu-tncn/ChungTuTncnService.ts), [ViewService](../../../src/app/chung-tu-tncn/ChungTuTncnViewService.ts).

## TNCN-02. Đồng bộ ngay

Điểm bắt đầu: chọn tài khoản và bấm Đồng bộ ngay.

| Bước | Thao tác người dùng | Xử lý FE / gọi API | Kết quả |
|---|---|---|---|
| 1 | Mở cửa sổ, nhập khoảng ngày. | Chặn khi chưa chọn tài khoản; form kiểm tra ngày và giới hạn khoảng thủ công 31 ngày. | Không phát đồng bộ nếu không đạt điều kiện. |
| 2 | Đồng bộ danh sách. | Chia khoảng tối đa 7 ngày; helper quản lý phiên và phát crawl loại `chung-tu-list` qua `crawl-api/build-request`. | Hiển thị kết quả từng khoảng, phân biệt yêu cầu đã phát và số chứng từ được xác nhận qua polling. |
| 3 | Theo dõi tiến độ. | Service có API mở phiên, lấy trạng thái nhiều phiên và lấy trạng thái một phiên dưới `chung-tu-tncn/account/{account}`; helper/cửa sổ điều phối việc chờ. | Cập nhật số lượng, thành công/lỗi và lý do theo response. |
| 4 | Đồng bộ chi tiết/XML. | Phát `chung-tu-detail` hoặc `chung-tu-xml`; các helper có bước kiểm tra/chờ dữ liệu sau phát yêu cầu. | Kết quả từng chứng từ; không lấy việc promise crawl resolve làm bằng chứng duy nhất đã đủ file. |
| 5 | Đóng khi đang chạy hoặc lỗi. | Có xác nhận khi đóng giữa phiên; hủy/dọn tác vụ theo controller/helper. Lỗi phiên, cấu hình tắt đồng bộ, timeout được đưa vào nhánh thông báo/trạng thái tương ứng. | UI kết thúc/dừng chờ; chưa xác minh tác vụ phía server đã dừng. |

Căn cứ: [DialogSyncChungTuNow](../../../src/app/chung-tu-tncn/DialogSyncChungTuNow.tsx), [helper đồng bộ](../../../src/app/chung-tu-tncn/chung-tu-manual-crawl.ts), [Service phiên](../../../src/app/chung-tu-tncn/ChungTuTncnService.ts).

## TNCN-03. Xem/tải XML một chứng từ

| Bước | Thao tác người dùng | Xử lý FE / gọi API | Kết quả |
|---|---|---|---|
| 1 | Bấm Tải XML. | `ensureXmlFromCqt` kiểm tra/tìm cách bổ sung XML khi thiếu. | Nếu helper không đạt điều kiện thì dừng, không lưu file giả định. |
| 2 | — | Có thể dùng `xmlBase64` trả về hoặc gọi `GET chung-tu-tncn/{id}/download/xml`; helper xử lý dạng blob/ZIP trước lưu. | Lưu `CT_{so_chung_tu hoặc id}.xml`. |
| 3 | Bấm Xem XML khi đã có XML lưu. | Tải XML, tạo object URL và mở tab. | Nếu browser chặn tab: thu hồi URL và báo cho phép popup. |
| 4 | Bấm Xem XML khi chưa có XML. | Gọi lại handler tải XML, thực hiện đồng bộ rồi lưu. | Không mặc định mở cùng loại cửa sổ như khi đã có XML. |
| 5 | Bất kỳ bước tải/đồng bộ lỗi. | Hiển thị message/fallback; dừng loading trong `finally`. | Người dùng có thể thử lại; chưa chứng minh nguyên nhân phía CQT từ lỗi FE đơn lẻ. |

Căn cứ: [downloadXml/viewXml](../../../src/app/chung-tu-tncn/List.tsx), [helper XML](../../../src/app/chung-tu-tncn/chung-tu-manual-crawl.ts), [Service](../../../src/app/chung-tu-tncn/ChungTuTncnService.ts).

## TNCN-04. Tải XML/PDF hàng loạt

| Bước | Thao tác người dùng | Xử lý FE / gọi API | Kết quả |
|---|---|---|---|
| 1 | Chọn loại tải và các chứng từ. | `requireSelection`: cần ít nhất một dòng, tối đa 100 chứng từ mỗi lần. | Không phát tải nếu thiếu chọn hoặc vượt giới hạn. |
| 2 | Thực hiện tải. | Phân nhóm đủ/thiếu dữ liệu theo handler XML/PDF; có nhánh mở cửa sổ wrapper để xử lý phần thiếu. | Phân biệt thao tác tải với cửa sổ chỉ mở ở nhánh tương ứng. |
| 3 | Chọn đồng bộ phần thiếu nếu cửa sổ xuất hiện. | Wrapper cung cấp `onSync`, trạng thái dòng cho `SharedBulkDownloadDialog`. | Theo dõi đủ/chưa đủ, lỗi và hủy. |
| 4 | Tải các dòng sẵn sàng. | XML: `POST chung-tu-tncn/download-xml-batch`; PDF: `POST chung-tu-tncn/batch-download/pdf`, body `ids`. | Nhận/lưu file ZIP; XML có metadata số lượng nếu API gửi header tương ứng. |
| 5 | Còn dòng chưa đủ hoặc đóng giữa lúc đồng bộ. | Cửa sổ chung hỏi xác nhận theo nhánh đang chạy. | Có thể tải phần đủ hoặc đóng/dừng theo lựa chọn; không tự gán toàn bộ danh sách thành công. |

`DownloadXmlFail` được mount tại List nhưng chưa tìm thấy lệnh đặt `displayDownloadXmlFail=true` trong file đã đọc; không mô tả thành bước cửa sổ lỗi chắc chắn được mở.

Căn cứ: [List](../../../src/app/chung-tu-tncn/List.tsx), [XML wrapper](../../../src/app/chung-tu-tncn/BulkDownloadXmlDialog.tsx), [PDF wrapper](../../../src/app/chung-tu-tncn/BulkDownloadPdfDialog.tsx), [cửa sổ chung](../../../src/app/shared/components/SharedBulkDownloadDialog.tsx), [Service](../../../src/app/chung-tu-tncn/ChungTuTncnService.ts).

## TNCN-05. Cập nhật PDF, ghi chú và tệp

| Thao tác / điểm bắt đầu | Xử lý FE / API | Kết quả và nhánh lỗi |
|---|---|---|
| Cập nhật PDF của đơn vị từ cửa sổ xem | Chọn file → kiểm tra loại PDF và tối đa 5 MB → tạo FormData → `POST chung-tu-tncn/{id}/upload-pdf`. | Có `result.view` thì cập nhật mô hình xem/chuyển PDF; làm mới iframe và bảng; không đạt validation thì dừng trước upload. |
| Ghi chú chứng từ | Mở form ghi chú → sửa → `PATCH chung-tu-tncn/{id}/comment`. | Reload sau lưu theo handler; lỗi qua HTTP chung. |
| Quản lý tệp | Nạp `GET .../{id}/attachments`; thêm POST multipart, sửa mô tả PATCH, xóa DELETE. | Cập nhật danh sách tệp; thao tác xem dùng URL tệp từ ViewService. |

Căn cứ: [View](../../../src/app/chung-tu-tncn/View.tsx), [Comment](../../../src/app/chung-tu-tncn/Comment.tsx), [Attachment](../../../src/app/chung-tu-tncn/Attachment.tsx), [ViewService](../../../src/app/chung-tu-tncn/ChungTuTncnViewService.ts).
