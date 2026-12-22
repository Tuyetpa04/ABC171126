# Luồng cấu hình tài khoản người dùng

Màn hình: nhóm `/tai-khoan/*`. Đổi mật khẩu/đăng xuất phiên App nằm trong [AUTH-03](01-dang-nhap-va-phien.md).

<!-- Phân biệt ẩn menu với điều kiện router vì tài khoản employee bị loại khỏi một số route, còn quyền API phải được kiểm chứng riêng. -->

## USER-01. Quản lý token

Điểm bắt đầu: `/tai-khoan/quan-ly-token` qua liên kết topbar hoặc URL.

| Bước | Thao tác người dùng | Xử lý FE / gọi API | Kết quả |
|---|---|---|---|
| 1 | Mở trang. | `GET users/api_tokens`, gửi query phân trang/lọc. | Bảng token và mô tả/hạn dùng. |
| 2 | Thêm/sửa token. | Mở form, nhập mô tả và ngày hết hạn → POST entity hoặc PUT `users/api_tokens/{id}`. | Reload sau lưu theo hook. |
| 3 | Bấm sao chép. | Clipboard API; hiển thị tooltip theo kết quả. | Sao chép là thao tác trên browser, không phải dialog hoặc API gia hạn token. |
| 4 | Xóa token. | Hiện xác nhận → `DELETE users/api_tokens/{id}` → reload. | Hủy xác nhận không xóa; lỗi HTTP theo cơ chế chung. |

Căn cứ: [Quản lý token](../../../src/app/tai-khoan/quan-ly-token/index.tsx), [TokensService](../../../src/app/tai-khoan/quan-ly-token/TokensService.ts), [EntityService](../../../src/service/EntityService.ts).

## USER-02. Thêm/sửa nhân viên và gán tài khoản thuế

Điểm bắt đầu: `/tai-khoan/quan-ly-nhan-vien`. Router không đăng ký trang khi `me.type=employee`.

| Bước | Thao tác người dùng | Xử lý FE / gọi API | Kết quả |
|---|---|---|---|
| 1 | Mở danh sách. | `GET users/employees`; lấy tài khoản CQT hiển thị để dựng lựa chọn `relatives`. | Bảng nhân viên và tài khoản thuế được gán theo response. |
| 2 | Bấm Thêm. | Lấy tổng số nhân viên để gợi ý username dạng `{me.username}_smi...`; mở form. | Tên gợi ý do FE tạo, không phải bằng chứng backend chống trùng. |
| 3 | Nhập thông tin/gán tài khoản CQT và lưu. | `POST users/employees` hoặc `PUT users/employees/{id}`. | Reload danh sách sau thành công. |
| 4 | Bật/tắt Sử dụng. | `PUT users/employees/{id}` với `disabled`. | Cập nhật trạng thái rồi reload. |
| 5 | Chọn Đặt lại mật khẩu. | Mở form riêng → `PATCH users/employees/{id}/change_password`. | Reload theo hook; không phải tự đổi mật khẩu của người đang đăng nhập. |

Căn cứ: [Employees](../../../src/app/tai-khoan/quan-ly-nhan-vien/index.tsx), [EmployeesService](../../../src/app/tai-khoan/quan-ly-nhan-vien/EmployeesService.ts), [router tài khoản](../../../src/app/tai-khoan/index.tsx).

## USER-03. Cấu hình ngày kê khai

Điểm bắt đầu: `/tai-khoan/khai-bao-ngay-ke-khai`; router không đăng ký trang cho `employee`.

| Bước | Thao tác người dùng | Xử lý FE / gọi API | Kết quả |
|---|---|---|---|
| 1 | Chọn tài khoản cần cấu hình, mở cửa sổ xem/sửa. | Nạp cấu hình/ngày nguồn và tập tài khoản đã chọn. | Hiển thị bảng ánh xạ ngày kê khai. |
| 2 | Chỉnh tên, tự động áp dụng và trường ngày nguồn. | Cập nhật state form; nhánh chỉ xem không hiển thị nút lưu/khôi phục. | Cấu hình nháp. |
| 3 | Bấm Khôi phục mặc định. | Xác nhận → `setItems(originalItems)`. | Đổi dữ liệu form; không gọi API lưu ngay ở thao tác khôi phục. |
| 4 | Bấm Lưu. | Với mỗi tài khoản, `PATCH external_accounts/{id}/date_of_invoice_declaration`; body chứa cờ tự động, cấu hình và tên. Chờ `Promise.all`. | Thành công: toast, tải lại tài khoản, đóng cửa sổ; `finally` gỡ cờ gửi. |
| 5 | Chưa có tài khoản chọn, cấu hình rỗng hoặc đang gửi. | Điều kiện `onSubmit` không phát yêu cầu. | Không mô tả thành đã lưu. API lỗi không chứng minh các tài khoản đã cập nhật trước đó được rollback. |

Căn cứ: [Trang cấu hình](../../../src/app/tai-khoan/khai-bao-ngay-ke-khai/index.tsx), [Config](../../../src/app/tai-khoan/khai-bao-ngay-ke-khai/Config.tsx), [ExternalAccountsService](../../../src/app/tai-khoan-thue/ExternalAccountsService.ts).

## USER-04. Bật/tắt tham số của tài khoản

Điểm bắt đầu: `/tai-khoan/tham-so-he-thong`; router không đăng ký trang cho `employee`.

| Bước | Thao tác người dùng | Xử lý FE / gọi API | Kết quả |
|---|---|---|---|
| 1 | Mở trang. | `GET users/me`, lấy `data.configs`. | Bảng tham số/mô tả/giá trị. |
| 2 | Bấm InputSwitch tại dòng. | `PATCH system/config/{configId}/toggle`. | Promise thành công gọi lại `users/me` để lấy cấu hình. |
| 3 | API lỗi. | Xử lý HTTP chung; handler chỉ nạp lại cấu hình sau promise thành công. | Không có form CRUD tham số hoặc dialog riêng tại trang này. |

Căn cứ: [Tham số tài khoản](../../../src/app/tai-khoan/tham-so-he-thong/index.tsx), [ConfigServices](../../../src/app/administrator/tham-so-he-thong/ConfigServices.ts).
