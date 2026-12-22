# Luồng tài khoản thuế điện tử, tờ khai và giấy nộp tiền

Màn hình: `/qltk/tai-khoan-thue-dien-tu`, `/qltk/to-khai-thue`, `/qltk/giay-nop-tien`.

<!-- Giữ riêng nhánh V1/V2 và tờ khai/giấy nộp tiền vì cổng, payload, polling và cách tải XML có khác biệt trong source hiện tại. -->

API `DeclarationService`, `NoticeService`, `CategoryService` sử dụng `baseApiCrawlURL`; API tài khoản vẫn đi qua `external_accounts` của ứng dụng. `enableMtaxV2` quyết định nhánh FE, chưa xác minh giá trị cấu hình trên môi trường triển khai.

## TAX-01. Thêm/sửa/đăng xuất tài khoản thuế điện tử

Điểm bắt đầu: danh sách tài khoản thuế điện tử.

| Bước | Thao tác người dùng | Xử lý FE / gọi API | Kết quả |
|---|---|---|---|
| 1 | Mở danh sách; chọn Thêm hoặc Sửa. | Nạp danh sách và form tài khoản, mật khẩu, cờ/ngày bắt đầu đồng bộ tờ khai và giấy nộp tiền. | Thông tin tài khoản chờ lưu. |
| 2 | Tạo mới. | Yêu cầu username kết thúc `-ql`; tra tên qua MST trước `-ql`; `POST external_accounts` với `type=thuedientu-gov`. | Sai hậu tố thì dừng; tra cứu/lưu reject thì báo lỗi. |
| 3 | — | Response `statusCrawl=2`: báo không đăng nhập được DVC; còn lại reload, đóng form, thông báo tài khoản đã thêm và đang xử lý đăng nhập; lưu state kiểm tra tiếp. | Không coi việc đóng form sau create là đã đăng nhập nguồn thành công. |
| 4 | Sửa tài khoản. | Nếu thiếu tên profile thì thử tra MST bổ sung; dù tra cứu reject vẫn gọi nhánh update không có tên bổ sung. `PUT external_accounts/{id}`. | Thành công đóng form/reload; lỗi lưu hiện thông báo. |
| 5 | Đăng xuất tài khoản. | Xác nhận → `PATCH external_accounts/{id}/sign-out` → reload. | Dừng theo trạng thái API trả về; không phải đăng xuất phiên App. |

Căn cứ: [List tài khoản](../../../src/app/tai-khoan-thue-dien-tu/List.tsx), [Crup tài khoản](../../../src/app/tai-khoan-thue-dien-tu/Crup.tsx), [ExternalAccountsService](../../../src/app/tai-khoan-thue/ExternalAccountsService.ts).

## TAX-02. Tra cứu danh sách tờ khai DVC/ETAX

Điểm bắt đầu: `/qltk/to-khai-thue`.

| Bước | Thao tác người dùng | Xử lý FE / gọi API | Kết quả |
|---|---|---|---|
| 1 | Mở trang/chọn tài khoản. | Khởi tạo tài khoản, cấu hình cột qua `DeclarationService.config`, danh mục theo nhánh V1/V2. | Form kỳ, loại, trạng thái và bảng tờ khai. |
| 2 | Với V2, chọn tab DVC hoặc ETAX. | Cập nhật `CrawlPortalType`, danh mục và bộ trạng thái theo portal; handler đổi tab nạp lại dữ liệu theo ngữ cảnh. | Điều kiện tìm kiếm tương ứng cổng. |
| 3 | Nhập điều kiện, tìm/chuyển trang. | `GET {baseApiCrawlURL}/api/Declaration/list`. Mã “tất cả” `00` chuyển null; nhánh DVC chuẩn hóa mã danh mục; V2 gửi thêm `CrawlPortalType`. | Cập nhật danh sách và xóa chọn cũ sau truy vấn. |
| 4 | Không có dữ liệu hoặc API lỗi. | Danh sách theo response, lỗi theo HTTP/xử lý tại trang. | Không chuyển trạng thái hồ sơ chỉ vì truy vấn rỗng. |

Căn cứ: [List tờ khai](../../../src/app/to-khai-thue/List.tsx), [DeclarationService](../../../src/app/to-khai-thue/DeclarationService.tsx), [CategoryService](../../../src/app/danh-sach-to-khai-dang-ki/CategoryService.ts), [kiểu portal V2](../../../src/app/to-khai-thue/declaration-v2.types.ts).

## TAX-03. Đồng bộ tờ khai

Điểm bắt đầu: tại danh sách tờ khai, bấm Đồng bộ ngay.

| Bước | Thao tác người dùng | Xử lý FE / gọi API | Kết quả |
|---|---|---|---|
| 1 | Chọn khoảng ngày và thực hiện. | Chặn thiếu tài khoản/ngày, từ ngày sau đến ngày, khoảng vượt 365 ngày; nhánh ETAX V2 có giới hạn ngày riêng trong helper. | Thông báo validation, chưa phát crawl nếu bị chặn. |
| 2 | — | Lấy lại tài khoản bằng `ExternalAccountsService.get`: chặn nếu không có tài khoản, `sign_out=true` hoặc `sync_tax_return.sync !== true`. | Không phát đồng bộ khi cấu hình không cho phép. |
| 3 | Nhánh V1. | `POST .../api/v1/crawl/declaration`, body `user`, `userId`, `qryFromDate`, `qryToDate`; theo dõi bằng `CategoryService.checkStatus`. | Xử lý `statusCrawl` ngay hoặc chuyển sang polling. |
| 4 | Nhánh V2. | Gọi `ensureGlobalCatalogBootstrapped`; chưa sẵn sàng/mất kết nối thì dừng. Sau đó `POST .../api/v2/crawl/declaration` với `userId`, `type`, ngày `DD/MM/YYYY`, mã tờ khai nếu có; mã nghiệp vụ chỉ gửi cho DVC. | Giữ bước/request của phiên để polling đúng ngữ cảnh DVC/ETAX. |
| 5 | — | `statusCrawl=3`: kết thúc thành công và reload; `2`: lỗi; `1`: polling `.../api/v2/crawl/check-status` ở V2 hoặc API V1 tương ứng, khoảng 5 giây với bộ đếm retry 15. | Tiến độ/kết quả hiển thị theo response, không chỉ theo HTTP 200. |
| 6 | Hết lượt chờ, lỗi mạng/status lạ hoặc đóng cửa sổ. | Gỡ loading, xóa trạng thái/guard theo nhánh; timeout hiện thông báo tiếp tục xử lý/thử lại sau. Đóng dọn state và dừng lịch polling. | Dừng chờ tại FE; chưa có bằng chứng từ bước đóng rằng job server đã hủy. |

Căn cứ: [Crup tờ khai](../../../src/app/to-khai-thue/Crup.tsx), [DeclarationService](../../../src/app/to-khai-thue/DeclarationService.tsx), [CategoryService](../../../src/app/danh-sach-to-khai-dang-ki/CategoryService.ts).

## TAX-04. Tải XML tờ khai một/nhiều hồ sơ

| Bước | Thao tác người dùng | Xử lý FE / gọi API | Kết quả |
|---|---|---|---|
| 1 | Chọn tải một hồ sơ. | Khóa request đang chạy theo `transactionCode`; `GET .../api/Declaration/download-xml` với `transactionCode`, `SynsType=0`. | Có `file.fileContents` thì tạo data URL và lưu theo tên API. |
| 2 | Response chưa có file. | Phân loại `code/message` bằng `classifyXmlDownload`: không tải được, bận, hết phiên, pending hoặc lỗi. | Thông báo phù hợp; riêng response session expired có nhánh tự thử lại tối đa một lần sau 5 giây. |
| 3 | Chọn nhiều hồ sơ rồi tải. | Chặn chưa chọn; loại các hồ sơ `isDeclarationNotDownloadable`; báo số bị bỏ qua. Nếu còn dòng hợp lệ: `GET .../download-multiple-xml` với chuỗi `transactionCodes`, `SynsType=0`. | Có file thì tải; có message pending/busy/expired kèm file thì cảnh báo kết quả một phần. |
| 4 | Không có hồ sơ hợp lệ hoặc request lỗi. | Không gửi khi toàn bộ không tải được; lỗi mạng/thông điệp API được phân loại theo handler. | Không mặc định mở dialog để tải XML, không áp dụng retry hết phiên của tờ khai sang giấy nộp tiền. |

Căn cứ: [downloadXml/downloadMultipleXml](../../../src/app/to-khai-thue/List.tsx), [DeclarationService](../../../src/app/to-khai-thue/DeclarationService.tsx), [apiError](../../../src/service/apiError.ts).

## TAX-05. Xem thông báo tờ khai và xuất Excel

| Bước | Thao tác người dùng | Xử lý FE / gọi API | Kết quả |
|---|---|---|---|
| 1 | Bấm xem thông báo tại hồ sơ. | Mở **Tờ khai/Phụ lục – Thông báo**; gọi `GET .../api/Notice/list` với `transactionCode`. | Nạp danh sách thông báo; có thể đọc mảng trực tiếp hoặc `res.data`. |
| 2 | API báo pending. | Chỉ retry nếu `isMtaxPending` và còn lượt, tối đa 5 lần thử cách 5 giây. Sequence guard bỏ kết quả của yêu cầu/cửa sổ cũ. | Đang chờ, thành công hoặc lỗi có message; không retry vô hạn mọi lỗi. |
| 3 | Chọn tải thông báo. | `GET .../api/Notice/download-xml?noticeNo=...`, lưu file theo response. | XML thông báo tải về hoặc thông báo lỗi. |
| 4 | Đóng thông báo. | Tăng sequence, dọn timer/state. | Không để response cũ cập nhật cửa sổ mới. |
| 5 | Chọn xuất Excel tờ khai. | `GET .../api/Declaration/export-excel` với điều kiện trang; response blob → object URL tải file. | Workbook từ API; không phải XlsxService dựng bảng tại FE. |

Căn cứ: [DialogThongBao và export](../../../src/app/to-khai-thue/List.tsx), [NoticeService](../../../src/app/to-khai-thue/NoticeService.tsx), [DeclarationService](../../../src/app/to-khai-thue/DeclarationService.tsx).

## TAX-06. Tra cứu, tải XML và xuất giấy nộp tiền

Điểm bắt đầu: `/qltk/giay-nop-tien`.

| Bước | Thao tác người dùng | Xử lý FE / gọi API | Kết quả |
|---|---|---|---|
| 1 | Chọn tài khoản/kỳ/trạng thái và tìm. | `DeclarationService.List` → `GET .../api/Declaration/list` với bộ điều kiện của giấy nộp tiền. | Cập nhật bảng và xóa lựa chọn cũ. |
| 2 | Tải XML một dòng. | `GET .../api/Declaration/download-xml`, `SynsType=1`. | Có `fileContents` thì lưu; thiếu file thì báo `res.message`; catch báo lỗi. |
| 3 | Xuất Excel. | `GET .../api/Declaration/export-excel` với điều kiện và phân trang; trạng thái `-1` chuyển null. | Blob lưu tên `giay-nop-tien.xlsx`; thông báo thành công/lỗi. |
| 4 | Xem thao tác tải nhiều. | Hàm `downloadMultipleXml` còn trong source nhưng nút tải hàng loạt trong render bị comment. | Không mô tả thành thao tác đang được cung cấp trên giao diện này. |

Căn cứ: [List giấy nộp tiền](../../../src/app/giay-nop-tien/List.tsx), [DeclarationService](../../../src/app/to-khai-thue/DeclarationService.tsx).

## TAX-07. Đồng bộ giấy nộp tiền

| Bước | Thao tác người dùng | Xử lý FE / gọi API | Kết quả |
|---|---|---|---|
| 1 | Bấm Đồng bộ ngay, chọn khoảng ngày. | Mở `Crup`; chặn thiếu tài khoản/ngày, từ ngày lớn hơn đến ngày, request đang chạy. | Không gửi khi validation hoặc guard chặn. |
| 2 | Thực hiện, nhánh V1. | `POST .../api/v1/crawl/payment` với user, tài khoản, ngày và các trường handler quy định. | Trả thành công/lỗi ngay hoặc bắt đầu polling V1. |
| 3 | Thực hiện, nhánh V2. | `POST .../api/v2/crawl/payment` với `userId`, `fromDate`, `toDate` dạng `DD/MM/YYYY`; không tự đưa bộ lọc bảng vào body crawl. | Lưu `step`, `requestId/request`; step mặc định 31 chỉ khi thiếu. |
| 4 | Theo dõi. | V2 gọi `checkStatusV2`; polling 5 giây, bộ đếm retry 15; thành công được xử lý trước nhánh hết lượt. | `3`: reload/kết thúc; `2`: báo lỗi; `1`: tiếp tục nếu còn lượt. |
| 5 | Mạng lỗi/status lạ, hết lượt hoặc đóng. | Dừng chờ, gỡ loading/guard và thông báo theo nhánh. | Không mặc định tác vụ server đã dừng; khác luồng TNCN có các API phiên riêng. |

Phần kiểm tra license trước khi mở cửa sổ đồng bộ trong List giấy nộp tiền đang bị comment; không mô tả thành bước chặn hiện hành tại handler đó.

Căn cứ: [Crup giấy nộp tiền](../../../src/app/giay-nop-tien/Crup.tsx), [List](../../../src/app/giay-nop-tien/List.tsx), [DeclarationService](../../../src/app/to-khai-thue/DeclarationService.tsx).
