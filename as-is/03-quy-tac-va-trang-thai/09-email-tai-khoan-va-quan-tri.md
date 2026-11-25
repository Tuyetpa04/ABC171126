# Quy tắc hộp thư, tài khoản và quản trị

[Danh mục quy tắc và trạng thái](README.md)

<!-- Tách điều kiện xác nhận và ràng buộc từng màn hình, không bổ sung bước bảo vệ mà handler hiện tại không có. -->

**Luồng liên quan:** [07-hop-thu](../02-luong-nghiep-vu/07-hop-thu.md), [11-quan-ly-tai-khoan](../02-luong-nghiep-vu/11-quan-ly-tai-khoan.md), [12-he-thong-va-quan-tri](../02-luong-nghiep-vu/12-he-thong-va-quan-tri.md).

## Quy tắc theo chức năng

| Mã quy tắc | Chức năng | Điều kiện / quy tắc trong source | FE cho phép, chặn hoặc xử lý | Căn cứ |
|---|---|---|---|---|
| `R-OPS-001` | Lưu tài khoản email | Email phải khớp emailRegex; form có các trường required. | Regex không đạt thì báo Email không hợp lệ và reject trước create/update. | [app/hop-thu-email/tai-khoan/index.tsx](../../../src/app/hop-thu-email/tai-khoan/index.tsx) |
| `R-OPS-002` | Tạo tài khoản Gmail | Nhánh create và tab Gmail. | Gợi ý host imap.gmail.com, port 993, TLS=true; Email Server chuyển sang nhập cấu hình. Đây không phải đường OAuth cũ. | [app/hop-thu-email/tai-khoan/index.tsx](../../../src/app/hop-thu-email/tai-khoan/index.tsx) |
| `R-OPS-003` | Xóa tài khoản email | Người dùng đồng ý cảnh báo xóa tài khoản/dữ liệu liên quan. | Mới gọi DELETE; phạm vi xóa thực tế không được xác nhận chỉ bằng nội dung cảnh báo. | [app/hop-thu-email/tai-khoan/index.tsx](../../../src/app/hop-thu-email/tai-khoan/index.tsx) |
| `R-OPS-004` | Danh sách thư | Có tài khoản được chọn; query luôn gắn hasMimeXml=true. | Chỉ lấy danh sách theo bộ lọc này, không mô tả như hiển thị tất cả thư từ provider. | [app/hop-thu-email/hop-thu-den/index.tsx](../../../src/app/hop-thu-email/hop-thu-den/index.tsx) |
| `R-OPS-005` | Xem tệp thư PDF | contentType bằng application/pdf. | Giải mã base64 thành Blob và mở dialog PDF; bản thân nội dung thư hiển thị ngay trong trang. | [app/hop-thu-email/hop-thu-den/Content.tsx](../../../src/app/hop-thu-email/hop-thu-den/Content.tsx) |
| `R-OPS-006` | Kiểm tra tệp thư XML | contentType bằng text/xml. | Giải mã nội dung và gọi CheckXml; các loại khác không được render thành mục xem trong nhánh danh sách tệp này. | [app/hop-thu-email/hop-thu-den/Content.tsx](../../../src/app/hop-thu-email/hop-thu-den/Content.tsx) |
| `R-OPS-007` | Xóa token | Người dùng xác nhận. | Mới DELETE token. Form ngày hết hạn có Calendar/showTime; không có căn cứ từ form này để khẳng định mọi ngày quá khứ bị chặn. | [app/tai-khoan/quan-ly-token/index.tsx](../../../src/app/tai-khoan/quan-ly-token/index.tsx) |
| `R-OPS-008` | Tạo nhân viên — username gợi ý | Bấm Thêm, lấy totalRecords hiện tại. | Gợi ý từ me.username, hậu tố _smi và số đếm padStart(3); không chứng minh backend có unique constraint. | [app/tai-khoan/quan-ly-nhan-vien/index.tsx](../../../src/app/tai-khoan/quan-ly-nhan-vien/index.tsx) |
| `R-OPS-009` | Bật/tắt nhân viên | Checkbox sử dụng đảo thành disabled. | Gửi update disabled và reload sau thành công; không tự xóa nhân viên. | [app/tai-khoan/quan-ly-nhan-vien/index.tsx](../../../src/app/tai-khoan/quan-ly-nhan-vien/index.tsx) |
| `R-OPS-010` | Lưu cấu hình ngày kê khai | !submitting, selectedAccounts có phần tử và items có phần tử. | Mới gửi PATCH từng tài khoản; chờ Promise.all, thành công thì reload/đóng. | [app/tai-khoan/khai-bao-ngay-ke-khai/Config.tsx](../../../src/app/tai-khoan/khai-bao-ngay-ke-khai/Config.tsx) |
| `R-OPS-011` | Khôi phục mặc định ngày kê khai | Người dùng xác nhận Khôi phục. | Chỉ setItems(originalItems) trong form; phải Lưu mới phát API cập nhật. | [app/tai-khoan/khai-bao-ngay-ke-khai/Config.tsx](../../../src/app/tai-khoan/khai-bao-ngay-ke-khai/Config.tsx) |
| `R-OPS-012` | Xem cấu hình ngày kê khai | display.isView===true. | Không hiện nút Lưu/Khôi phục; các trường editor theo trạng thái view. | [app/tai-khoan/khai-bao-ngay-ke-khai/Config.tsx](../../../src/app/tai-khoan/khai-bao-ngay-ke-khai/Config.tsx) |
| `R-OPS-013` | Tham số tài khoản | Bấm InputSwitch tại dòng configs lấy từ users/me. | Gọi toggle theo configId; sau thành công lấy lại users/me, không dùng form tạo tham số toàn cục. | [app/tai-khoan/tham-so-he-thong/index.tsx](../../../src/app/tai-khoan/tham-so-he-thong/index.tsx) |
| `R-OPS-014` | Lưu gói dịch vụ | Tên/số lượng required; amount có min=1 và price có min=0 trên InputNumber. | Create gắn type từ tab; phân biệt giới hạn widget và kiểm tra backend chưa có bằng chứng. | [app/he-thong/goi-dich-vu/Pack.tsx](../../../src/app/he-thong/goi-dich-vu/Pack.tsx) |
| `R-OPS-015` | Tạo đại lý | Form tạo có render nhưng nút Thêm ở JSX bị comment. | Không ghi chức năng bấm Thêm như hiện hành từ giao diện đó. | [app/he-thong/dai-ly/list/index.tsx](../../../src/app/he-thong/dai-ly/list/index.tsx) |
| `R-OPS-016` | Sửa license | Chỉ gắn action sửa khi currentUser.license._id bằng item._id. | FE cho sửa license hiện hành theo điều kiện; không gắn action cho mọi bản ghi lịch sử. | [app/he-thong/dai-ly/list/License.tsx](../../../src/app/he-thong/dai-ly/list/License.tsx) |
| `R-OPS-017` | Login services — action | Chỉ dựng action khi !item.sign_out; tùy auto_login.auto mà có bật/tắt và Đăng nhập ngay. | Đăng nhập ngay gửi run=Date.now; bật/tắt gửi auto. Không phải mở form mật khẩu người dùng. | [app/administrator/login-services/index.tsx](../../../src/app/administrator/login-services/index.tsx) |
| `R-OPS-018` | Xóa tất cả system logs | Bấm action Xóa tất cả. | Handler gọi Service.deleteMany trực tiếp, không có dialog xác nhận trong component đã đọc. | [app/administrator/system-logs/index.tsx](../../../src/app/administrator/system-logs/index.tsx) |
| `R-OPS-019` | Xóa nội dung Forever logs | Bấm Clear cho loại tiến trình. | Gọi clear của service theo type; không tự bổ sung bước xác nhận không có trong handler. | [app/administrator/forever-logs/index.tsx](../../../src/app/administrator/forever-logs/index.tsx) |
| `R-OPS-020` | Tạo/sao chép link tra cứu | MST TCGP, link tra cứu 1 và mã tra cứu required. | Trước create, query cặp MSTTCGP và mstNBan hoặc NULL; có totalRecords thì reject. Không quy kiểm tra create này thành ràng buộc DB cho mọi update. | [app/administrator/invoice-search-links/index.tsx](../../../src/app/administrator/invoice-search-links/index.tsx) |
| `R-OPS-021` | Xóa cấu hình quản trị | Các màn hình job, link tra cứu, tham số có gọi ConfirmDialogService.confirm. | Chỉ chạy callback DELETE khi đồng ý; phân biệt với system logs/Forever logs ở hai dòng trên. | [app/administrator/job-moment/index.tsx](../../../src/app/administrator/job-moment/index.tsx) |

## Bằng chứng xác nhận theo màn hình quản trị

| Màn hình | Thao tác | Source |
|---|---|---|
| Job moment | Xác nhận trước xóa cấu hình. | [JobMoment](../../../src/app/administrator/job-moment/index.tsx) |
| Link tra cứu | Xác nhận trước xóa link. | [InvoiceSearchLinks](../../../src/app/administrator/invoice-search-links/index.tsx) |
| Tham số toàn cục | Xác nhận trước xóa tham số. | [ThamSoHeThong](../../../src/app/administrator/tham-so-he-thong/index.tsx) |
| MST trong nhóm phân loại | Xác nhận xóa một MST hoặc xóa toàn bộ MST của tình trạng. | [Appl](../../../src/app/administrator/tax-code-classification/appl/index.tsx) |

Không khai báo thêm một enum trạng thái nghiệp vụ cho mọi form CRUD. Các cờ submitting/display/disabled là state điều khiển tại component; nhãn trạng thái nghiệp vụ chỉ liệt kê khi có map/nhánh riêng trong source.
