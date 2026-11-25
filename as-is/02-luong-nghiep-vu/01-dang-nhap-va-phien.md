# Luồng đăng nhập và phiên sử dụng

Màn hình: `/login` và các màn hình trong App. Tác nhân: **guest**, sau đăng nhập là tài khoản do API trả về.

<!-- Tách phiên ứng dụng khỏi phiên CQT vì đăng nhập mSMI không đồng nghĩa tài khoản thuế đã kết nối. -->

## AUTH-01. Đăng nhập ứng dụng

Điểm bắt đầu: guest truy cập `/login`.

| Bước | Thao tác người dùng | Xử lý FE / gọi API | Kết quả hiển thị hoặc chuyển bước |
|---|---|---|---|
| 1 | Nhập tài khoản, mật khẩu; bấm Đăng nhập. | Form yêu cầu hai trường; chặn gửi tiếp khi `submitting`. Gọi `POST users/login` với `username`, `password`. | Chờ phản hồi đăng nhập. |
| 2 | — | Promise đăng nhập thành công thì đổi hash về `/`. | Đi vào App. |
| 3 | — | App gọi `GET users/me`. Có `data._id` thì gán `me`; không có thì đổi hash về `/login`. | Render khung ứng dụng và menu khi có `me`. |
| 4 | — | Form đăng nhập đặt lại `submitting` trong `finally`. Lỗi HTTP đi qua xử lý chung ở [README](README.md#xu-ly-loi-chung). | Có thể gửi lại form sau khi request kết thúc. |

Checkbox **Nhớ tài khoản** chỉ cập nhật state `rememberMe` trong trang; lời gọi `UsersService.login` đang đọc không gửi trường này. Không ghi nhận bước lưu tài khoản từ checkbox trong handler đăng nhập.

Căn cứ: [Login](../../../src/pages/login/index.tsx), [UsersService](../../../src/service/UsersService.ts), [App](../../../src/app/index.tsx).

## AUTH-02. Quên mật khẩu

Điểm bắt đầu: tại `/login`, bấm **Quên mật khẩu?**.

| Bước | Thao tác người dùng | Xử lý FE / gọi API | Kết quả |
|---|---|---|---|
| 1 | Bấm Quên mật khẩu. | Đổi `forgotPassword` để thay form ngay trong trang. | Hiện ô tài khoản và email; không mở dialog. |
| 2 | Nhập tài khoản, email; gửi yêu cầu. | Gọi `POST users/reset-password` với `username`, `email`; dùng cờ `submitting`. | Chờ phản hồi. |
| 3 | — | Promise thành công: hiện thông báo yêu cầu hoàn tất và mật khẩu mới được gửi qua email; chuyển lại form đăng nhập. | FE hiển thị thông báo; việc email thực tế được gửi/nhận chưa được kiểm chứng. |
| 4 | Bấm Quay lại đăng nhập, hoặc thử lại sau lỗi. | Nút quay lại đổi state; `finally` gỡ `submitting`. | Trở lại form tương ứng. |

Căn cứ: [Login](../../../src/pages/login/index.tsx), [UsersService](../../../src/service/UsersService.ts).

## AUTH-03. Đổi mật khẩu và đăng xuất

Điểm bắt đầu: menu tài khoản trên topbar sau khi App đã có `me`.

| Bước | Thao tác người dùng | Xử lý FE / gọi API | Kết quả |
|---|---|---|---|
| 1 | Chọn Đổi mật khẩu. | Mở dialog Đổi mật khẩu. | Nhập mật khẩu mới theo form. |
| 2 | Gửi form. | So sánh mật khẩu mới với ô nhập lại; khớp thì gọi `POST users/set-password` với `newPassword`. | Nhánh thành công thông báo và đóng dialog theo handler `changePassword`. |
| 3 | Chọn Đăng xuất. | Gọi `GET users/logout`. | Promise thành công đổi hash về `/login`; không có dialog đăng xuất trong handler này. |
| 4 | Tiếp tục sử dụng nhưng API trả 401. | HTTP interceptor đổi hash về `/login`, rồi reject lỗi. | Chuyển về trang đăng nhập; không coi đây là bằng chứng backend đã thu hồi toàn bộ phiên. |

Nhánh nhập lại mật khẩu không khớp hiện thông báo lỗi nhưng không đặt lại `submitting=false` sau khi cờ đã bật ở đầu handler. Theo source, lần gửi tiếp còn bị điều kiện `!submitting` chặn; chưa kiểm thử biểu hiện trên browser.

Căn cứ: [AppTopbar](../../../src/app/AppTopbar.tsx), [UsersService](../../../src/service/UsersService.ts), [HTTP client](../../../src/service/axios.ts).
