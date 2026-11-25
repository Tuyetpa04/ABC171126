# Phân quyền FE và phiên ứng dụng

[Danh mục quy tắc và trạng thái](README.md)

<!-- Tách điều kiện menu, router và lời gọi API vì ẩn menu không chứng minh backend đã phân quyền. -->

**Luồng liên quan:** [01-dang-nhap-va-phien](../02-luong-nghiep-vu/01-dang-nhap-va-phien.md), [11-quan-ly-tai-khoan](../02-luong-nghiep-vu/11-quan-ly-tai-khoan.md), [12-he-thong-va-quan-tri](../02-luong-nghiep-vu/12-he-thong-va-quan-tri.md).

## Quy tắc theo chức năng

| Mã quy tắc | Chức năng | Điều kiện / quy tắc trong source | FE cho phép, chặn hoặc xử lý | Căn cứ |
|---|---|---|---|---|
| `R-AUTH-001` | Vào App | Response `users/me` có `data._id`. | Gán `me` và render shell; response không có `_id` đổi hash về `/login`. | [app/index.tsx](../../../src/app/index.tsx) |
| `R-AUTH-002` | Trang ngoài App | Root đăng ký login, invoice-info, xml-info, chung-tu-info và kiem-tra-hoa-don riêng. | Các trang này không đi qua bước `getMe` của App; không suy ra API công khai vô điều kiện. | [index.tsx](../../../src/index.tsx) |
| `R-AUTH-003` | Gửi đăng nhập | Tài khoản và mật khẩu là required; `submitting` đang bật thì handler không gửi thêm. | POST đăng nhập khi form cho phép; `finally` gỡ submitting. Checkbox nhớ tài khoản không được gửi trong `UsersService.login`. | [pages/login/index.tsx](../../../src/pages/login/index.tsx) |
| `R-AUTH-004` | Khôi phục mật khẩu | Form yêu cầu tài khoản và email; dùng cờ submitting. | Gửi yêu cầu reset; thành công quay lại form đăng nhập. Thông báo email là nội dung FE hiển thị. | [pages/login/index.tsx](../../../src/pages/login/index.tsx) |
| `R-AUTH-005` | Đổi mật khẩu | Mật khẩu mới phải bằng ô nhập lại trước lời gọi `setPassword`. | Không khớp thì báo lỗi. Nhánh đó không gỡ submitting sau khi đã bật; đây là hành vi source, chưa kiểm thử browser. | [app/AppTopbar.tsx](../../../src/app/AppTopbar.tsx) |
| `R-AUTH-006` | Đăng xuất App | Promise `UsersService.logout` resolve. | Đổi hash về `/login`; không có bước mở dialog xác nhận trong handler. | [app/AppTopbar.tsx](../../../src/app/AppTopbar.tsx) |
| `R-AUTH-007` | HTTP 401 | Response lỗi HTTP có status 401. | Interceptor chuyển `/login`, kể cả request bỏ loading; vẫn reject promise. | [service/axios.ts](../../../src/service/axios.ts) |
| `R-AUTH-008` | Menu admin | `me.type` bằng `admin`. | Thêm menu Hệ thống gồm Gói dịch vụ, Đại lý và nhóm Administrator. Đây là điều kiện dựng menu. | [app/AppTopbar.tsx](../../../src/app/AppTopbar.tsx) |
| `R-AUTH-009` | Menu agent | `me.type` bằng `agent`. | Thêm Hệ thống → Danh sách đại lý; không thêm nhóm Administrator trong nhánh này. | [app/AppTopbar.tsx](../../../src/app/AppTopbar.tsx) |
| `R-AUTH-010` | Route nhân viên | `me.type` bằng `employee`. | Không đăng ký ba route quản lý nhân viên, ngày kê khai và tham số tài khoản. Route token vẫn được khai báo. | [app/tai-khoan/index.tsx](../../../src/app/tai-khoan/index.tsx) |
| `R-AUTH-011` | Menu Tài khoản | Nhóm menu nghiệp vụ Tài khoản có `visible:false`. | Không coi menu bị ẩn là route đã bị xóa; topbar còn liên kết theo điều kiện riêng. | [app/AppTopbar.tsx](../../../src/app/AppTopbar.tsx) |
| `R-AUTH-012` | Tab cấu hình xuất dành cho admin | `me?.type === admin`. | Mới render hai tab Dữ liệu mẫu và Trường dữ liệu; tab Cấu hình bảng kê luôn có trong component. | [app/bao-cao/bang-ke-pmkt/config/ExportExcelConfig.tsx](../../../src/app/bao-cao/bang-ke-pmkt/config/ExportExcelConfig.tsx) |
| `R-AUTH-013` | Sửa tài khoản đại lý hiện tại | Dòng có `_id === me._id`. | Action chỉnh sửa bị disabled theo FE. | [app/he-thong/dai-ly/list/index.tsx](../../../src/app/he-thong/dai-ly/list/index.tsx) |
| `R-AUTH-014` | Đặt lại mật khẩu/đổi đại lý | Nhánh action của `me.type=admin`. | Dựng các menu đặt lại mật khẩu và đổi đại lý; không áp dụng cho mọi vai trò chỉ từ việc có form. | [app/he-thong/dai-ly/list/index.tsx](../../../src/app/he-thong/dai-ly/list/index.tsx) |
| `R-AUTH-015` | Mở license của đại lý | Nhánh `agent`, dòng khác `me._id`. | Thêm action Gói dịch vụ. Nhánh admin tại vị trí tương ứng đang comment action này. | [app/he-thong/dai-ly/list/index.tsx](../../../src/app/he-thong/dai-ly/list/index.tsx) |

## Cách hiểu quyền trong tài liệu này

| Lớp kiểm tra | Bằng chứng đang có | Điều không được kết luận từ bằng chứng này |
|---|---|---|
| Menu | `switch`, `visible`, điều kiện tạo action. | Người không thấy menu bị backend chặn mọi API. |
| Router | Route có hoặc không được render theo `me.type`. | Không thể gọi API bằng cách khác. |
| Form/handler | `disabled`, validation và điều kiện return trước request. | Backend dùng cùng quy tắc hoặc bảo vệ cùng phạm vi dữ liệu. |
| API | Tên phương thức/đường dẫn FE gọi. | Quyền thực tế, quyền theo doanh nghiệp/MST và hiệu lực session ở server. |
