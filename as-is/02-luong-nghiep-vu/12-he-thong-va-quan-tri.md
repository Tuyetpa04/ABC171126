# Luồng hệ thống, đại lý và quản trị

Màn hình: `/he-thong/*`, `/administrator/*`. Menu Hệ thống/Administrator được thêm theo `me.type` trong Topbar; điều kiện menu không chứng minh quyền API.

<!-- Tách thao tác vận hành trực tiếp khỏi thao tác cần xác nhận; không tự bổ sung bước xác nhận vào những handler đang gọi API ngay. -->

## ADMIN-01. Quản lý gói dịch vụ

Điểm bắt đầu: `/he-thong/goi-dich-vu`, menu được thêm cho admin.

| Bước | Thao tác người dùng | Xử lý FE / gọi API | Kết quả |
|---|---|---|---|
| 1 | Chọn tab theo số lượng hóa đơn hoặc dung lượng. | Cùng `Pack`, khác `type=invoice`/`capacity`, lấy `GET system/packs`. | Bảng gói theo loại. |
| 2 | Thêm/sửa. | Mở form tên, số lượng, giá; tạo gán `item.type`; POST entity hoặc PUT `system/packs/{id}`. | Reload sau thành công; form yêu cầu tên/số lượng và giới hạn số nhập. |
| 3 | API lỗi. | Theo HTTP chung và hook form. | Không có bằng chứng ở FE rằng thao tác đã thay đổi license người dùng hiện có. |

Căn cứ: [GoiDichVu](../../../src/app/he-thong/goi-dich-vu/index.tsx), [Pack](../../../src/app/he-thong/goi-dich-vu/Pack.tsx), [PacksService](../../../src/app/he-thong/goi-dich-vu/PacksService.ts).

## ADMIN-02. Quản lý đại lý và cây đại lý

Điểm bắt đầu: `/he-thong/dai-ly`, menu có với admin và agent.

| Bước | Thao tác người dùng | Xử lý FE / gọi API | Kết quả |
|---|---|---|---|
| 1 | Chọn tab Danh sách đại lý. | `GET agents/user_accounts` theo bộ lọc/phân trang. | Bảng tài khoản đại lý, thông tin gói và đơn vị cha. |
| 2 | Chỉnh sửa dòng. | Form sửa → `PUT agents/user_accounts/{id}`. | Reload bảng; action sửa dòng hiện tại có điều kiện disable. |
| 3 | Admin chọn Đặt lại mật khẩu hoặc Đổi đại lý. | Mở form tương ứng → `PATCH .../{id}/change_password` hoặc `.../{id}/change_parent`. | Reload sau thành công; chỉ mô tả nhánh action FE có dựng cho admin. |
| 4 | Chọn tab hình cây; mở rộng nút. | Lần đầu lọc parent theo `me._id`; mở nút gọi lại `getList` theo parent=node.key, ghép children vào cây. | Tải cây từng cấp, không lấy toàn bộ cây trong một request duy nhất. |
| 5 | Bấm xuất danh sách. | Handler kết xuất dữ liệu Excel tại trang danh sách. | Tạo file theo dữ liệu truy vấn/cột trong handler. |

Form tạo đại lý có render nhưng nút Thêm bị comment; không đưa thành bước tạo mới đang truy cập được từ giao diện này.

Căn cứ: [List đại lý](../../../src/app/he-thong/dai-ly/list/index.tsx), [Tree](../../../src/app/he-thong/dai-ly/tree/index.tsx), [AgentsService](../../../src/app/he-thong/dai-ly/AgentsService.ts).

## ADMIN-03. Xem, áp dụng và gia hạn license

Điểm bắt đầu: menu Gói dịch vụ của dòng đại lý; nhánh action đang đọc được dựng cho agent khi dòng khác `me._id`.

| Bước | Thao tác người dùng | Xử lý FE / gọi API | Kết quả |
|---|---|---|---|
| 1 | Mở Gói dịch vụ của tài khoản. | `GET agents/license` theo bộ lọc user. | Danh sách license và thông tin tài khoản hiện tại. |
| 2 | Chọn Áp dụng gói mới hoặc Gia hạn. | Mở form license; nạp ngày/tháng/số lượng/giá trị theo nhánh. | Cấu hình license chờ lưu. |
| 3 | Lưu mới hoặc sửa license hiện hành. | POST `agents/license` kèm user; hoặc PUT `agents/license/{id}`. | Gọi lại AgentsService và tải lại bảng license/tài khoản. |
| 4 | API lỗi. | Theo HTTP chung/hook form. | Chưa có bằng chứng runtime về tính tiền, thu tiền hay kích hoạt quyền sử dụng ở backend. |

Căn cứ: [License](../../../src/app/he-thong/dai-ly/list/License.tsx), [LicensesService](../../../src/app/he-thong/dai-ly/LicensesService.ts), [List đại lý](../../../src/app/he-thong/dai-ly/list/index.tsx).

## ADMIN-04. Theo dõi và điều khiển vận hành

Điểm bắt đầu: chọn màn hình trong nhóm Administrator, menu được thêm cho admin.

| Màn hình | Luồng thao tác / API | Kết quả và nhánh đáng chú ý |
|---|---|---|
| `/administrator/system-logs` | Mở/lọc/Refresh → `GET system/logs`; Xóa tất cả → `DELETE system/logs`. | Reload sau xóa; handler gọi trực tiếp, chưa ghi nhận xác nhận trước xóa. |
| `/administrator/sync-invoices` | Lọc lịch sử → `GET system/external_account_sync`; mở form số ngày → `PATCH system/external_account/{id}/duration/{type}`. | Làm mới bảng sau lưu; thay đổi cấu hình số ngày, không phải nút đồng bộ ngay của người dùng. |
| `/administrator/sync-invoice-assets` | Mở/Refresh → `GET system/invoices`; Refresh Pending → `GET system/invoices/pending`. | Nhận dữ liệu qua service; không suy ra GET này chỉ đọc hay có tác động phía BE ngoài phần source FE. |
| `/administrator/login-services` | Chọn người dùng/lọc → `GET system/external_accounts`; bật/tắt tự động hoặc Đăng nhập ngay → `PATCH system/external_accounts/{id}/auto_login`. | Body lần lượt `{auto}` hoặc `{run: Date.now()}`; toast và refresh sau thành công. |
| `/administrator/forever-logs` | Chọn tiến trình → `GET system/log-file/{type}`; Clear → `DELETE system/log-file/{type}`. | Nạp/xóa nội dung log theo handler; chưa ghi nhận dialog xác nhận trong component. |
| `/administrator/throttle` | Mở hoặc Reload → `GET system/throttle`. | Hiển thị dữ liệu trạng thái; không ghi nhận thao tác sửa cấu hình throttle tại trang này. |

Lỗi request ở các màn hình trên đi qua HTTP chung; không thêm nhánh tự retry hoặc rollback khi source không có.

Căn cứ: [SystemLogs](../../../src/app/administrator/system-logs/index.tsx), [SyncInvoices](../../../src/app/administrator/sync-invoices/index.tsx), [SyncInvoiceAssets](../../../src/app/administrator/sync-invoice-assets/index.tsx), [LoginServices](../../../src/app/administrator/login-services/index.tsx), [ForeverLogs](../../../src/app/administrator/forever-logs/index.tsx), [Throttle](../../../src/app/administrator/throttle/index.tsx).

## ADMIN-05. Cấu hình lịch job, trạng thái MST, link tra cứu và tham số

| Màn hình / điểm bắt đầu | Thứ tự xử lý và API | Kết quả / nhánh khác |
|---|---|---|
| Cấu hình thời gian job `/administrator/job-moment` | Nạp `system/moment-amounts` → form thêm/sửa → POST/PUT; xóa có xác nhận trước DELETE. | Nạp lại danh sách; loại job/đơn vị/giá trị theo form. |
| Trạng thái MST `/administrator/tax-code-classification` | Tab tình trạng dùng `system/tax-code-classifications`; tab MST dùng `system/tax-code-class-appl`; mở form và POST/PUT entity tương ứng. | Hai tab cùng màn hình; dữ liệu MST được lọc theo tình trạng. |
| Xóa/import MST | Xác nhận xóa một MST hoặc toàn bộ MST của tình trạng; import Excel gọi `batchStore`. | DELETE entity hoặc DELETE `system/tax-code-classifications/{id}/appl`; import POST `system/tax-code-class-appl/batch-store`. |
| Link tra cứu `/administrator/invoice-search-links` | Nạp `system/invoice-search-links` → thêm/sửa/sao chép bằng form → POST/PUT; xóa có xác nhận. | Sao chép gọi form tạo từ dữ liệu dòng; import/export Excel theo handler riêng. |
| Tham số toàn cục `/administrator/tham-so-he-thong` | Nạp `system/config` → thêm/sửa form → POST/PUT; xóa xác nhận trước DELETE. | Khác trang tham số tài khoản chỉ bật/tắt giá trị. |

Các thao tác CRUD dùng [EntityService](../../../src/service/EntityService.ts); tên entity lấy từ service từng module. Việc thay đổi có tác động thế nào lên lịch chạy/backend chưa được kiểm chứng runtime.

Căn cứ: [JobMoment](../../../src/app/administrator/job-moment/index.tsx), [Appl](../../../src/app/administrator/tax-code-classification/appl/index.tsx), [Classification](../../../src/app/administrator/tax-code-classification/classification/index.tsx), [InvoiceSearchLinks](../../../src/app/administrator/invoice-search-links/index.tsx), [ThamSoHeThong](../../../src/app/administrator/tham-so-he-thong/index.tsx).
