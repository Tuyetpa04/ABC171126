# AS-IS — Phiên và tài khoản kết nối

[Danh mục phụ thuộc BE/API](README.md)

<!-- Tách dữ liệu FE sử dụng khỏi bảo đảm của backend để tránh coi kiểu dữ liệu và nhánh xử lý ở FE là contract đã được BE xác nhận. -->

Phân biệt phiên người dùng mSMI với phiên tài khoản kết nối CQT. Các dấu hiệu `token`, `signout` trong dữ liệu chỉ là điều kiện FE đang dùng.

## Đăng nhập và tài khoản mSMI

| Chức năng | Request quan sát trong FE | Dữ liệu FE gửi | Dữ liệu FE đọc / kết quả FE chờ |
|---|---|---|---|
| Đăng nhập | `POST users/login` | `username`, `password`. | Promise thành công thì chuyển vào App; App tiếp tục lấy `users/me`. |
| Nạp người dùng | `GET users/me` | Không có body. | App kiểm tra `_id`; `me.type` được dùng cho menu và điều kiện UI. |
| Giấy phép và sử dụng | `GET users/license`; `GET users/in_use` | Không có body. | UI dùng `thru_date`, `invoice_quantity` và `in_use.invoice`. |
| Đăng xuất | `GET users/logout` | Không có body. | Hoàn tất request để chuyển màn hình. |
| Đổi mật khẩu | `POST users/set-password` | `newPassword`. | Caller chờ thành công/lỗi. |
| Đặt lại mật khẩu | `POST users/reset-password` | `username`, `email`. | Caller chờ phản hồi để thông báo. |

## Tài khoản CQT

| Chức năng | Request quan sát trong FE | Dữ liệu FE gửi | Dữ liệu FE đọc / kết quả FE chờ |
|---|---|---|---|
| Danh sách / thêm / sửa / xóa | CRUD `external_accounts` | Query `lazyLoadEvent`; form tài khoản. HDDT gửi username đã trim, password, type và các cấu hình đồng bộ. | Danh sách; form HDDT cần `username`, `_id` để tiếp tục đăng nhập. |
| Đăng nhập HDDT | `POST external_accounts/{id}/login` | `password`, `auto`, `useProxyLogin: true` ở caller đăng nhập. | `username` hoặc `_id` là dấu hiệu thành công trong dialog; lỗi được chuẩn hóa cho UI. |
| Ghi nhận lỗi đăng nhập | `POST external_accounts/{id}/manual-login-failed` | `message`; bỏ loading toàn cục. | Caller ghi cảnh báo thất bại. |
| Đăng xuất CQT | `PATCH external_accounts/{id}/sign-out` | ID tài khoản trong path. | FE tải lại dữ liệu sau thao tác. |
| Tài khoản thuế điện tử | `POST/PUT external_accounts[/{id}]` | `type: thuedientu-gov`, username, password, `sync_tax_return`, `init_sync_tax_return`, `sync_payment_slip`, `init_sync_payment_slip` cùng dữ liệu form. | Form kiểm tra `statusCrawl === 2` để báo lỗi; các kết quả khác có nhánh thông báo đang xử lý login. |
| Lịch sử đồng bộ | `GET external_accounts/sync`; `GET external_accounts/sync-by-trigger` | `lazyLoadEvent`; caller có thể bật skipLoading. | Danh sách lịch sử và dữ liệu gom theo trigger. |
| Cấu hình tài khoản | `PATCH external_accounts/{id}/config/to_khai_thue_01`, `/date_of_invoice_declaration`, `/display-config` | Object cấu hình do từng form dựng. | Lưu cấu hình rồi cập nhật UI/tải lại. |

## Ranh giới xử lý

| FE tự quyết định | Phụ thuộc BE/API | Cần đối chiếu với BE |
|---|---|---|
| Trim username, validation form, chọn type và cấu hình đồng bộ. | Lưu tài khoản, kết quả đăng nhập CQT và dữ liệu phiên trả về. | Điều kiện lưu mật khẩu, che dữ liệu nhạy cảm trong response, quyền trên account. |
| HDDT có thể lưu metadata trước rồi mới gọi login. | Hai request có kết quả riêng; nhánh login lỗi không chứng minh bản ghi chưa được lưu. | Tính nguyên tử và quy tắc hoàn tác khi login thất bại. |
| Ẩn/hiện chức năng theo `me.type`, cờ token và cấu hình đồng bộ. | Quyền API, hiệu lực cookie và phiên CQT phía server. | Không dùng việc menu bị ẩn làm bằng chứng endpoint đã chặn truy cập. |

## Căn cứ source

[service/UsersService.ts](../../../src/service/UsersService.ts), [app/index.tsx](../../../src/app/index.tsx), [app/tai-khoan-thue/ExternalAccountsService.ts](../../../src/app/tai-khoan-thue/ExternalAccountsService.ts), [app/tai-khoan-thue/Crup.tsx](../../../src/app/tai-khoan-thue/Crup.tsx), [app/tai-khoan-thue/Login.tsx](../../../src/app/tai-khoan-thue/Login.tsx), [app/tai-khoan-thue/account-display.ts](../../../src/app/tai-khoan-thue/account-display.ts).

[app/tai-khoan-thue-dien-tu/Crup.tsx](../../../src/app/tai-khoan-thue-dien-tu/Crup.tsx).
