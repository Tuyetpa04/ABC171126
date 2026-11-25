# Luồng tổng quan và tài khoản CQT

Màn hình: `/`, `/tai-khoan-thue`, `/tai-khoan-thue/dong-bo`. Tác nhân: tài khoản đã đăng nhập App; điều kiện dữ liệu/quyền API chưa được kiểm chứng.

<!-- Không dùng trạng thái token trên FE thay cho kết quả kiểm tra phiên CQT thực tế; tách bước lưu tài khoản và đăng nhập proxy vì có thể lưu thành công nhưng đăng nhập thất bại. -->

## CQT-01. Xem tổng quan

Điểm bắt đầu: mở Dashboard `/`.

| Bước | Thao tác người dùng | Xử lý FE / gọi API | Kết quả |
|---|---|---|---|
| 1 | Mở Dashboard. | Lấy tài khoản qua `ExternalAccountsService.getList` với bộ lọc hiển thị và loại `hoadondientu-gov`; gọi `GET users/license`, `GET users/in_use`. | Danh sách tài khoản, gói dịch vụ và mức sử dụng. |
| 2 | Chọn tài khoản thuế. | Gọi `GET report/stats?account=...`, `GET report/recent-adjust?account=...`. | Số liệu và hóa đơn điều chỉnh gần đây theo tài khoản. |
| 3 | — | Đếm tài khoản không có token; phát hiện tài khoản có token, đã quá `profile.password_expire` và bật tự động đăng nhập. | Hiển thị cảnh báo; tự mở danh sách mật khẩu hết hạn nếu có. |
| 4 | Bấm Đăng nhập lại ở tài khoản mất kết nối. | Mở form `Login`; theo CQT-03. | Sau đăng nhập, tải lại danh sách tài khoản. |
| 5 | Không có tài khoản hoặc API lỗi. | Không gọi thống kê khi chưa có tài khoản được chọn; lỗi HTTP theo xử lý chung. | Không tự sinh số liệu thay cho API. |

Dashboard còn khởi động SignalR tại localhost và xử lý callback Gmail khi có query `state`/`code`; callback Gmail không phải đường thêm tài khoản email hiện tại trong `hop-thu-email`. Handler `ReceiveMessage` đã đọc không cập nhật state giao diện.

Căn cứ: [Dashboard](../../../src/app/dashboard/index.tsx), [DashboardService](../../../src/app/dashboard/DashboardService.ts), [UsersService](../../../src/service/UsersService.ts), [DialogExpiredAccounts](../../../src/app/dashboard/DialogExpiredAccounts.tsx).

## CQT-02. Thêm/sửa tài khoản hóa đơn điện tử

Điểm bắt đầu: tại danh sách tài khoản, chọn Thêm hoặc Chỉnh sửa.

| Bước | Thao tác người dùng | Xử lý FE / gọi API | Kết quả |
|---|---|---|---|
| 1 | Mở form tài khoản. | Nạp tài khoản/mật khẩu và cấu hình đồng bộ bán ra, mua vào, TNCN, MST phụ thuộc. Với bản ghi đã có ngày bắt đầu, form đặt giới hạn ngày tương ứng. | Hiển thị dữ liệu hiện tại hoặc mặc định tạo mới. |
| 2 | Nhập thông tin và bấm lưu. | Trim tài khoản; chặn rỗng/khoảng trắng; yêu cầu ngày khi bật đồng bộ; riêng TNCN chặn ngày tương lai hoặc đẩy ngày đã lưu về sau. | Có lỗi thì báo và dừng trước API lưu. |
| 3 | — | Tạo: `POST external_accounts`; sửa: `PUT external_accounts/{id}` với `type=hoadondientu-gov` và cấu hình. | FE kiểm tra response có `username`; thiếu thì báo không lưu được. |
| 4 | — | Nếu tạo mới, đổi mật khẩu hoặc tài khoản cũ thiếu token: gọi `POST external_accounts/{id}/login` với `useProxyLogin=true`, `auto=true`. | Có bước đăng nhập proxy sau bước lưu metadata. |
| 5 | — | Lưu/đăng nhập đạt nhánh thành công: báo đã lưu, đóng form, tải lại bảng. Đăng nhập proxy reject: hiện message nếu có, vẫn đóng form và tải lại. | Không đồng nhất “đã lưu tài khoản” với “đã đăng nhập CQT thành công”. |

Căn cứ: [List](../../../src/app/tai-khoan-thue/List.tsx), [Crup](../../../src/app/tai-khoan-thue/Crup.tsx), [ExternalAccountsService](../../../src/app/tai-khoan-thue/ExternalAccountsService.ts), [EntityService](../../../src/service/EntityService.ts).

## CQT-03. Đăng nhập lại tài khoản CQT

Điểm bắt đầu: chọn đăng nhập tại danh sách, Dashboard hoặc nhánh tải hóa đơn yêu cầu kết nối lại.

| Bước | Thao tác người dùng | Xử lý FE / gọi API | Kết quả |
|---|---|---|---|
| 1 | Mở form Đăng nhập. | Nạp mật khẩu và cờ tự động từ tài khoản; xóa lỗi lần trước trên form. | Hiển thị form mật khẩu và lựa chọn tự động đồng bộ. |
| 2 | Bấm Đăng nhập. | `POST external_accounts/{id}/login` với `password`, `auto`, `useProxyLogin=true`. | Chờ phản hồi, chặn gửi lặp. |
| 3 | — | Response có `username` hoặc `_id`: báo thành công, đóng form và reload. | Danh sách lấy lại trạng thái/cảnh báo. |
| 4 | Response không đạt hoặc request lỗi. | Chuẩn hóa message; hiện lỗi trên form/toast; gọi `recordManualLoginFailed`, rồi reload cả khi ghi lỗi không thành công. | Giữ thông tin lỗi để người dùng xử lý tiếp. |

Phần captcha và lời gọi `getCaptcha` trong component `Login` đang bị comment. `autoSubmit` cũng không tự gọi đăng nhập vì lệnh `login(null)` bị comment. Không mô tả các đoạn này thành thao tác hiện hành.

Căn cứ: [Login](../../../src/app/tai-khoan-thue/Login.tsx), [ExternalAccountsService](../../../src/app/tai-khoan-thue/ExternalAccountsService.ts), [warning-message](../../../src/app/tai-khoan-thue/warning-message.ts).

## CQT-04. Cấu hình hiển thị và đăng xuất tài khoản

Điểm bắt đầu: danh sách tài khoản CQT.

| Bước | Thao tác người dùng | Xử lý FE / gọi API | Kết quả |
|---|---|---|---|
| 1 | Mở Cấu hình hiển thị. | Nạp danh sách, cho chỉnh thứ tự và ẩn/hiện. | Cửa sổ cấu hình tài khoản. |
| 2 | Lưu cấu hình. | Chặn thiếu số thứ tự hoặc không còn MST nào hiển thị. Nếu có MST có token bị ẩn: yêu cầu xác nhận ẩn/thoát đồng bộ; gọi `updateDisplayConfig` tuần tự từng tài khoản. | Lưu cấu hình qua `PATCH external_accounts/{id}/display-config`, cập nhật danh sách theo handler. |
| 3 | Chọn Đăng xuất tài khoản CQT. | Hỏi xác nhận; đồng ý gọi `PATCH external_accounts/{id}/sign-out`. | Toast thành công và reload bảng. Không phải đăng xuất phiên mSMI. |
| 4 | API lỗi hoặc hủy xác nhận. | Hủy thì không chạy callback thay đổi; lỗi HTTP theo cơ chế chung. | Không ghi nhận thành công nếu callback chưa hoàn tất. |

Căn cứ: [Config](../../../src/app/tai-khoan-thue/Config.tsx), [List](../../../src/app/tai-khoan-thue/List.tsx), [ExternalAccountsService](../../../src/app/tai-khoan-thue/ExternalAccountsService.ts).

## CQT-05. Xem lịch sử và chi tiết đồng bộ

Điểm bắt đầu: mở `/tai-khoan-thue/dong-bo` hoặc chuyển từ dòng tài khoản.

| Bước | Thao tác người dùng | Xử lý FE / gọi API | Kết quả |
|---|---|---|---|
| 1 | Chọn tài khoản, loại dữ liệu, tự động/thủ công và kỳ. | Dựng bộ lọc và gọi `ExternalAccountsService.getSyncByTrigger`. | Bảng lịch sử theo trigger, trạng thái và số lượng. |
| 2 | Bấm chi tiết một nhóm. | Mở `DialogSyncTriggerDetail`; dùng `getSync` lấy các bản ghi của nhóm. | Bảng chi tiết và tổng hợp kết quả thành công/lỗi/đang xử lý theo dữ liệu trả về. |
| 3 | Đổi bộ lọc hoặc phân trang. | Nạp lại dữ liệu theo điều kiện mới. | Xem lịch sử tương ứng; không phải thao tác phát đồng bộ mới. |
| 4 | Không có dữ liệu hoặc lỗi. | Bảng thể hiện dữ liệu nhận được; request lỗi theo cơ chế chung. | Không tự suy ra một phiên đã hoàn tất từ việc không có dòng lịch sử. |

Căn cứ: [Sync](../../../src/app/tai-khoan-thue/Sync.tsx), [DialogSyncTriggerDetail](../../../src/app/tai-khoan-thue/DialogSyncTriggerDetail.tsx), [ExternalAccountsService](../../../src/app/tai-khoan-thue/ExternalAccountsService.ts).
