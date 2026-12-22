# Mapping chức năng — sequence diagram

[Mục lục luồng nghiệp vụ](../README.md)

Mỗi mã luồng có một sequence diagram; các thao tác con được thể hiện bằng nhánh `alt`, `opt` hoặc vòng `loop` trong sơ đồ của mã đó. Chia file theo đúng 12 nhóm tài liệu mô tả để tra cứu cùng mã chức năng.

<!-- Ánh xạ theo mã chức năng thay vì tạo luồng backend giả định; không vẽ sơ đồ nghiệp vụ cho route giữ chỗ hoặc route chỉ chuyển hướng. -->

**Phạm vi bằng chứng:** sơ đồ chuyển các bước AS-IS đã mô tả thành tương tác người dùng, FE, API và trình duyệt. Chưa kiểm chứng runtime hoặc xử lý nội bộ backend/CQT. Các phản hồi thành công/lỗi là nhánh FE xử lý, không phải kết quả kiểm thử thực tế.

**Ký hiệu:** mũi tên liền là lời gọi/thao tác; mũi tên nét đứt là phản hồi/hiển thị; `alt` là các trường hợp khác nhau, `opt` là bước có điều kiện, `loop` là lặp theo điều kiện ghi trên sơ đồ. Hai API mSMI và crawl/mTax chỉ được vẽ riêng ở các luồng có lời gọi tương ứng.

Lỗi HTTP dùng chung theo [mục xử lý lỗi](../README.md#xu-ly-loi-chung); từng sơ đồ ghi thêm nhánh lỗi riêng của nghiệp vụ. Đóng/hủy tại FE không mặc định có nghĩa job backend đã dừng.

## Danh sách mapping

| Mã chức năng | Chức năng | Sequence diagram | Mô tả gốc |
|---|---|---|---|
| `AUTH-01` | Đăng nhập ứng dụng | [Xem sơ đồ](01-dang-nhap-va-phien.md#auth-01) | [Mô tả](../01-dang-nhap-va-phien.md) |
| `AUTH-02` | Quên mật khẩu | [Xem sơ đồ](01-dang-nhap-va-phien.md#auth-02) | [Mô tả](../01-dang-nhap-va-phien.md) |
| `AUTH-03` | Đổi mật khẩu và đăng xuất | [Xem sơ đồ](01-dang-nhap-va-phien.md#auth-03) | [Mô tả](../01-dang-nhap-va-phien.md) |
| `PUBLIC-01` | Xem thông tin hóa đơn hoặc XML | [Xem sơ đồ](02-tra-cuu-va-kiem-tra-cong-khai.md#public-01) | [Mô tả](../02-tra-cuu-va-kiem-tra-cong-khai.md) |
| `PUBLIC-02` | Xem thông tin chứng từ TNCN | [Xem sơ đồ](02-tra-cuu-va-kiem-tra-cong-khai.md#public-02) | [Mô tả](../02-tra-cuu-va-kiem-tra-cong-khai.md) |
| `PUBLIC-03` | Tra cứu hóa đơn bằng thông tin và captcha | [Xem sơ đồ](02-tra-cuu-va-kiem-tra-cong-khai.md#public-03) | [Mô tả](../02-tra-cuu-va-kiem-tra-cong-khai.md) |
| `PUBLIC-04` | Tải XML lên để kiểm tra | [Xem sơ đồ](02-tra-cuu-va-kiem-tra-cong-khai.md#public-04) | [Mô tả](../02-tra-cuu-va-kiem-tra-cong-khai.md) |
| `CQT-01` | Xem tổng quan | [Xem sơ đồ](03-tong-quan-va-tai-khoan-cqt.md#cqt-01) | [Mô tả](../03-tong-quan-va-tai-khoan-cqt.md) |
| `CQT-02` | Thêm/sửa tài khoản hóa đơn điện tử | [Xem sơ đồ](03-tong-quan-va-tai-khoan-cqt.md#cqt-02) | [Mô tả](../03-tong-quan-va-tai-khoan-cqt.md) |
| `CQT-03` | Đăng nhập lại tài khoản CQT | [Xem sơ đồ](03-tong-quan-va-tai-khoan-cqt.md#cqt-03) | [Mô tả](../03-tong-quan-va-tai-khoan-cqt.md) |
| `CQT-04` | Cấu hình hiển thị và đăng xuất tài khoản | [Xem sơ đồ](03-tong-quan-va-tai-khoan-cqt.md#cqt-04) | [Mô tả](../03-tong-quan-va-tai-khoan-cqt.md) |
| `CQT-05` | Xem lịch sử và chi tiết đồng bộ | [Xem sơ đồ](03-tong-quan-va-tai-khoan-cqt.md#cqt-05) | [Mô tả](../03-tong-quan-va-tai-khoan-cqt.md) |
| `INV-01` | Tìm kiếm và xem tổng tiền | [Xem sơ đồ](04-hoa-don.md#inv-01) | [Mô tả](../04-hoa-don.md) |
| `INV-02` | Xem, in và cập nhật PDF hóa đơn | [Xem sơ đồ](04-hoa-don.md#inv-02) | [Mô tả](../04-hoa-don.md) |
| `INV-03` | Xem và tải XML một hóa đơn | [Xem sơ đồ](04-hoa-don.md#inv-03) | [Mô tả](../04-hoa-don.md) |
| `INV-04` | Tải XML/PDF hàng loạt | [Xem sơ đồ](04-hoa-don.md#inv-04) | [Mô tả](../04-hoa-don.md) |
| `INV-05` | Ghi chú, tệp, nhãn và ngày kê khai | [Xem sơ đồ](04-hoa-don.md#inv-05) | [Mô tả](../04-hoa-don.md) |
| `INV-06` | Tra cứu MST và CMND/CCCD | [Xem sơ đồ](04-hoa-don.md#inv-06) | [Mô tả](../04-hoa-don.md) |
| `INV-07` | Quản lý nhãn và xem thông báo sai sót | [Xem sơ đồ](04-hoa-don.md#inv-07) | [Mô tả](../04-hoa-don.md) |
| `SYNC-INV-01` | Đồng bộ danh sách hóa đơn | [Xem sơ đồ](05-dong-bo-hoa-don.md#sync-inv-01) | [Mô tả](../05-dong-bo-hoa-don.md) |
| `SYNC-INV-02` | Đồng bộ chi tiết | [Xem sơ đồ](05-dong-bo-hoa-don.md#sync-inv-02) | [Mô tả](../05-dong-bo-hoa-don.md) |
| `SYNC-INV-03` | Đồng bộ XML | [Xem sơ đồ](05-dong-bo-hoa-don.md#sync-inv-03) | [Mô tả](../05-dong-bo-hoa-don.md) |
| `SYNC-INV-04` | Hủy và kết thúc | [Xem sơ đồ](05-dong-bo-hoa-don.md#sync-inv-04) | [Mô tả](../05-dong-bo-hoa-don.md) |
| `TNCN-01` | Tra cứu và xem chứng từ | [Xem sơ đồ](06-chung-tu-tncn.md#tncn-01) | [Mô tả](../06-chung-tu-tncn.md) |
| `TNCN-02` | Đồng bộ ngay | [Xem sơ đồ](06-chung-tu-tncn.md#tncn-02) | [Mô tả](../06-chung-tu-tncn.md) |
| `TNCN-03` | Xem/tải XML một chứng từ | [Xem sơ đồ](06-chung-tu-tncn.md#tncn-03) | [Mô tả](../06-chung-tu-tncn.md) |
| `TNCN-04` | Tải XML/PDF hàng loạt | [Xem sơ đồ](06-chung-tu-tncn.md#tncn-04) | [Mô tả](../06-chung-tu-tncn.md) |
| `TNCN-05` | Cập nhật PDF, ghi chú và tệp | [Xem sơ đồ](06-chung-tu-tncn.md#tncn-05) | [Mô tả](../06-chung-tu-tncn.md) |
| `MAIL-01` | Thêm/sửa/xóa tài khoản email | [Xem sơ đồ](07-hop-thu.md#mail-01) | [Mô tả](../07-hop-thu.md) |
| `MAIL-02` | Xem thư và tệp đính kèm | [Xem sơ đồ](07-hop-thu.md#mail-02) | [Mô tả](../07-hop-thu.md) |
| `MAIL-03` | Xem lịch sử đồng bộ hộp thư | [Xem sơ đồ](07-hop-thu.md#mail-03) | [Mô tả](../07-hop-thu.md) |
| `CAT-01` | Xem và đồng bộ danh mục | [Xem sơ đồ](08-danh-muc.md#cat-01) | [Mô tả](../08-danh-muc.md) |
| `CAT-02` | Thêm mã hàng hoặc mã đối tượng từ form/Excel | [Xem sơ đồ](08-danh-muc.md#cat-02) | [Mô tả](../08-danh-muc.md) |
| `CAT-03` | Gán mã, sửa mã và gán tài khoản kế toán | [Xem sơ đồ](08-danh-muc.md#cat-03) | [Mô tả](../08-danh-muc.md) |
| `CAT-04` | Đổi trạng thái sử dụng và kết xuất | [Xem sơ đồ](08-danh-muc.md#cat-04) | [Mô tả](../08-danh-muc.md) |
| `REPORT-01` | Xem và xuất bảng kê hóa đơn | [Xem sơ đồ](09-bao-cao-va-ke-toan.md#report-01) | [Mô tả](../09-bao-cao-va-ke-toan.md) |
| `REPORT-02` | Kết xuất bảng kê theo mẫu kế toán | [Xem sơ đồ](09-bao-cao-va-ke-toan.md#report-02) | [Mô tả](../09-bao-cao-va-ke-toan.md) |
| `REPORT-03` | Cấu hình mẫu/cột xuất kế toán | [Xem sơ đồ](09-bao-cao-va-ke-toan.md#report-03) | [Mô tả](../09-bao-cao-va-ke-toan.md) |
| `REPORT-04` | Lập, sửa, xóa và xuất tờ khai 01/GTGT | [Xem sơ đồ](09-bao-cao-va-ke-toan.md#report-04) | [Mô tả](../09-bao-cao-va-ke-toan.md) |
| `REPORT-05` | Biểu đồ và tổng hợp thuế suất | [Xem sơ đồ](09-bao-cao-va-ke-toan.md#report-05) | [Mô tả](../09-bao-cao-va-ke-toan.md) |
| `REPORT-06` | Tình trạng doanh nghiệp | [Xem sơ đồ](09-bao-cao-va-ke-toan.md#report-06) | [Mô tả](../09-bao-cao-va-ke-toan.md) |
| `REPORT-07` | Mức sử dụng và báo cáo chứng từ TNCN | [Xem sơ đồ](09-bao-cao-va-ke-toan.md#report-07) | [Mô tả](../09-bao-cao-va-ke-toan.md) |
| `TAX-01` | Thêm/sửa/đăng xuất tài khoản thuế điện tử | [Xem sơ đồ](10-thue-dien-tu.md#tax-01) | [Mô tả](../10-thue-dien-tu.md) |
| `TAX-02` | Tra cứu danh sách tờ khai DVC/ETAX | [Xem sơ đồ](10-thue-dien-tu.md#tax-02) | [Mô tả](../10-thue-dien-tu.md) |
| `TAX-03` | Đồng bộ tờ khai | [Xem sơ đồ](10-thue-dien-tu.md#tax-03) | [Mô tả](../10-thue-dien-tu.md) |
| `TAX-04` | Tải XML tờ khai một/nhiều hồ sơ | [Xem sơ đồ](10-thue-dien-tu.md#tax-04) | [Mô tả](../10-thue-dien-tu.md) |
| `TAX-05` | Xem thông báo tờ khai và xuất Excel | [Xem sơ đồ](10-thue-dien-tu.md#tax-05) | [Mô tả](../10-thue-dien-tu.md) |
| `TAX-06` | Tra cứu, tải XML và xuất giấy nộp tiền | [Xem sơ đồ](10-thue-dien-tu.md#tax-06) | [Mô tả](../10-thue-dien-tu.md) |
| `TAX-07` | Đồng bộ giấy nộp tiền | [Xem sơ đồ](10-thue-dien-tu.md#tax-07) | [Mô tả](../10-thue-dien-tu.md) |
| `USER-01` | Quản lý token | [Xem sơ đồ](11-quan-ly-tai-khoan.md#user-01) | [Mô tả](../11-quan-ly-tai-khoan.md) |
| `USER-02` | Thêm/sửa nhân viên và gán tài khoản thuế | [Xem sơ đồ](11-quan-ly-tai-khoan.md#user-02) | [Mô tả](../11-quan-ly-tai-khoan.md) |
| `USER-03` | Cấu hình ngày kê khai | [Xem sơ đồ](11-quan-ly-tai-khoan.md#user-03) | [Mô tả](../11-quan-ly-tai-khoan.md) |
| `USER-04` | Bật/tắt tham số của tài khoản | [Xem sơ đồ](11-quan-ly-tai-khoan.md#user-04) | [Mô tả](../11-quan-ly-tai-khoan.md) |
| `ADMIN-01` | Quản lý gói dịch vụ | [Xem sơ đồ](12-he-thong-va-quan-tri.md#admin-01) | [Mô tả](../12-he-thong-va-quan-tri.md) |
| `ADMIN-02` | Quản lý đại lý và cây đại lý | [Xem sơ đồ](12-he-thong-va-quan-tri.md#admin-02) | [Mô tả](../12-he-thong-va-quan-tri.md) |
| `ADMIN-03` | Xem, áp dụng và gia hạn license | [Xem sơ đồ](12-he-thong-va-quan-tri.md#admin-03) | [Mô tả](../12-he-thong-va-quan-tri.md) |
| `ADMIN-04` | Theo dõi và điều khiển vận hành | [Xem sơ đồ](12-he-thong-va-quan-tri.md#admin-04) | [Mô tả](../12-he-thong-va-quan-tri.md) |
| `ADMIN-05` | Cấu hình lịch job, trạng thái MST, link tra cứu và tham số | [Xem sơ đồ](12-he-thong-va-quan-tri.md#admin-05) | [Mô tả](../12-he-thong-va-quan-tri.md) |

Các route `/qltk/dong-bo-to-khai` (giữ chỗ) và `/qltk/danh-sach-to-khai-dang-ki` (chuyển hướng) không được bổ sung sơ đồ nghiệp vụ giả định; xem [bảng route](../README.md).
