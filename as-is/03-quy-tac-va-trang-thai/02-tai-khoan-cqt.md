# Quy tắc tài khoản CQT và kết nối

[Danh mục quy tắc và trạng thái](README.md)

<!-- Tách lưu metadata, đăng nhập và màu kết nối vì chúng dựa trên các điều kiện khác nhau. -->

**Luồng liên quan:** [03-tong-quan-va-tai-khoan-cqt](../02-luong-nghiep-vu/03-tong-quan-va-tai-khoan-cqt.md), [10-thue-dien-tu](../02-luong-nghiep-vu/10-thue-dien-tu.md).

## Quy tắc theo chức năng

| Mã quy tắc | Chức năng | Điều kiện / quy tắc trong source | FE cho phép, chặn hoặc xử lý | Căn cứ |
|---|---|---|---|---|
| `R-ACC-001` | Lưu tài khoản hóa đơn điện tử | Trim username; chặn rỗng và mọi khoảng trắng còn trong username. | Thông báo lỗi và return trước POST/PUT. | [app/tai-khoan-thue/Crup.tsx](../../../src/app/tai-khoan-thue/Crup.tsx) |
| `R-ACC-002` | Bật đồng bộ bán ra | `sync_invoices_sold` bật thì phải có `init_sync_sold`. | Không cho lưu cấu hình thiếu ngày. | [app/tai-khoan-thue/Crup.tsx](../../../src/app/tai-khoan-thue/Crup.tsx) |
| `R-ACC-003` | Bật đồng bộ mua vào | `sync_invoices_purchase` bật thì phải có `init_sync_purchase`. | Không cho lưu cấu hình thiếu ngày. | [app/tai-khoan-thue/Crup.tsx](../../../src/app/tai-khoan-thue/Crup.tsx) |
| `R-ACC-004` | Bật đồng bộ TNCN | Chỉ khi `sync_chung_tu` bật mới kiểm tra ngày TNCN. | Yêu cầu ngày, chặn ngày lớn hơn hôm nay; khi tắt không dùng validation ngày TNCN để chặn lưu hóa đơn. | [app/tai-khoan-thue/Crup.tsx](../../../src/app/tai-khoan-thue/Crup.tsx) |
| `R-ACC-005` | Sửa ngày bắt đầu TNCN | Đã có id và `account.sync_chung_tu.init_sync`. | Ngày mới không được sau ngày đã lưu; được giữ nguyên hoặc lùi về trước. | [app/tai-khoan-thue/Crup.tsx](../../../src/app/tai-khoan-thue/Crup.tsx) |
| `R-ACC-006` | Giới hạn chọn ngày bán/mua | Khi sửa tài khoản đã có ngày bắt đầu, state maxDate lấy ngày đã lưu. | Calendar giới hạn theo maxDate; phân biệt giới hạn widget với validation TNCN trong handler. | [app/tai-khoan-thue/Crup.tsx](../../../src/app/tai-khoan-thue/Crup.tsx) |
| `R-ACC-007` | Kết quả lưu tài khoản | Response phải có `username`. | Thiếu username báo không thể lưu; không chuyển thẳng sang thông báo lưu thành công. | [app/tai-khoan-thue/Crup.tsx](../../../src/app/tai-khoan-thue/Crup.tsx) |
| `R-ACC-008` | Đăng nhập proxy sau lưu | Tạo mới hoặc đổi mật khẩu hoặc tài khoản cũ không có token. | Gọi login với `useProxyLogin:true`; lưu metadata và đăng nhập là hai bước riêng. | [app/tai-khoan-thue/Crup.tsx](../../../src/app/tai-khoan-thue/Crup.tsx) |
| `R-ACC-009` | Đăng nhập lại CQT | Response login có username hoặc `_id`. | Đóng form/reload theo nhánh thành công; thiếu cả hai vào nhánh lỗi thủ công. Captcha cũ và lời gọi autoSubmit đang comment. | [app/tai-khoan-thue/Login.tsx](../../../src/app/tai-khoan-thue/Login.tsx) |
| `R-ACC-010` | Ghi lỗi đăng nhập thủ công | Có message sau chuẩn hóa. | Hiện lỗi và gọi ghi nhận lỗi; dù request ghi lỗi reject vẫn reload danh sách. | [app/tai-khoan-thue/Login.tsx](../../../src/app/tai-khoan-thue/Login.tsx) |
| `R-ACC-011` | Lưu thứ tự hiển thị | Có ít nhất một dòng `!sequence`. | Chặn với lỗi Số thứ tự không được để trống. Đây là phép kiểm tra truthy, không phải quy tắc chống trùng thứ tự. | [app/tai-khoan-thue/Config.tsx](../../../src/app/tai-khoan-thue/Config.tsx) |
| `R-ACC-012` | Ẩn/hiện tài khoản | Phải còn ít nhất một item.visible; ẩn tài khoản có token cần xác nhận. | Chặn ẩn toàn bộ; có xác nhận thì chỉ lưu khi đồng ý. Update từng tài khoản tuần tự. | [app/tai-khoan-thue/Config.tsx](../../../src/app/tai-khoan-thue/Config.tsx) |
| `R-ACC-013` | Đăng xuất tài khoản CQT | Người dùng đồng ý dialog xác nhận tại danh sách. | Gọi sign-out và reload sau thành công; không đăng xuất phiên mSMI. | [app/tai-khoan-thue/List.tsx](../../../src/app/tai-khoan-thue/List.tsx) |
| `R-ACC-014` | Tạo tài khoản thuế điện tử | Username tạo mới phải kết thúc đúng chuỗi `-ql`. | Chặn sai hậu tố; kiểm tra này nằm trong nhánh tạo mới, không tự áp dụng thêm vào nhánh sửa. | [app/tai-khoan-thue-dien-tu/Crup.tsx](../../../src/app/tai-khoan-thue-dien-tu/Crup.tsx) |
| `R-ACC-015` | Kết quả tạo tài khoản thuế điện tử | `statusCrawl === 2` vào nhánh lỗi; các response khác của promise tạo vào nhánh đóng/reload. | Thông báo đã thêm và đang xử lý đăng nhập; không coi đóng form là bằng chứng đăng nhập nguồn đã xong. | [app/tai-khoan-thue-dien-tu/Crup.tsx](../../../src/app/tai-khoan-thue-dien-tu/Crup.tsx) |
| `R-ACC-016` | Bổ sung tên khi sửa thuế điện tử | Thiếu profile.name hoặc profile.name bằng username. | Thử tra MST bổ sung; tra cứu reject vẫn gọi update không có tên bổ sung. | [app/tai-khoan-thue-dien-tu/Crup.tsx](../../../src/app/tai-khoan-thue-dien-tu/Crup.tsx) |

## Trạng thái hiển thị kết nối — thứ tự ưu tiên

| Ưu tiên | Điều kiện của `getExternalAccountStatusTone` | Nhãn / màu FE |
|---|---|---|
| 1 | `_passwordExpired === true`, hoặc có token, có password_expire trước hiện tại và `auto_login.auto` bật. | Mật khẩu hết hạn / vàng. |
| 2 | Không rơi vào 1; `_isConnected === true` hoặc có token. | Đã kết nối / xanh dương. |
| 3 | Không có item hoặc không thỏa các nhánh trên. | Chưa kết nối / đỏ. |

Căn cứ: [account-display.ts](../../../src/app/tai-khoan-thue/account-display.ts). Đây là trạng thái FE suy từ metadata/flag, không phải phép kiểm tra kết nối mạng trực tiếp. Dashboard còn có điều kiện cảnh báo của riêng trang tại [Dashboard](../../../src/app/dashboard/index.tsx).
