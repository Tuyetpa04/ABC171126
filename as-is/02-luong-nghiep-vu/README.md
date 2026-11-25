# AS-IS — Luồng nghiệp vụ hiện tại

## Danh mục tài liệu

| Tài liệu | Mã luồng | Nội dung |
|---|---|---|
| [Đăng nhập và phiên sử dụng](01-dang-nhap-va-phien.md) | `AUTH-01 → AUTH-03` | Đăng nhập ứng dụng; Quên mật khẩu; Đổi mật khẩu và đăng xuất |
| [Tra cứu và kiểm tra ngoài App](02-tra-cuu-va-kiem-tra-cong-khai.md) | `PUBLIC-01 → PUBLIC-04` | Xem thông tin hóa đơn hoặc XML; Xem thông tin chứng từ TNCN; Tra cứu hóa đơn bằng thông tin và captcha; Tải XML lên để kiểm tra |
| [Tổng quan và tài khoản CQT](03-tong-quan-va-tai-khoan-cqt.md) | `CQT-01 → CQT-05` | Xem tổng quan; Thêm/sửa tài khoản hóa đơn điện tử; Đăng nhập lại tài khoản CQT; Cấu hình hiển thị và đăng xuất tài khoản; Xem lịch sử và chi tiết đồng bộ |
| [Quản lý và tải hóa đơn](04-hoa-don.md) | `INV-01 → INV-07` | Tìm kiếm và xem tổng tiền; Xem, in và cập nhật PDF hóa đơn; Xem và tải XML một hóa đơn; Tải XML/PDF hàng loạt; Ghi chú, tệp, nhãn và ngày kê khai; Tra cứu MST và CMND/CCCD; Quản lý nhãn và xem thông báo sai sót |
| [Đồng bộ hóa đơn thủ công](05-dong-bo-hoa-don.md) | `SYNC-INV-01 → SYNC-INV-04` | Đồng bộ danh sách hóa đơn; Đồng bộ chi tiết; Đồng bộ XML; Hủy và kết thúc |
| [Chứng từ khấu trừ thuế TNCN](06-chung-tu-tncn.md) | `TNCN-01 → TNCN-05` | Tra cứu và xem chứng từ; Đồng bộ ngay; Xem/tải XML một chứng từ; Tải XML/PDF hàng loạt; Cập nhật PDF, ghi chú và tệp |
| [Hộp thư](07-hop-thu.md) | `MAIL-01 → MAIL-03` | Thêm/sửa/xóa tài khoản email; Xem thư và tệp đính kèm; Xem lịch sử đồng bộ hộp thư |
| [Danh mục hàng hóa và đối tượng](08-danh-muc.md) | `CAT-01 → CAT-04` | Xem và đồng bộ danh mục; Thêm mã hàng hoặc mã đối tượng từ form/Excel; Gán mã, sửa mã và gán tài khoản kế toán; Đổi trạng thái sử dụng và kết xuất |
| [Báo cáo, kết xuất và tờ khai 01/GTGT](09-bao-cao-va-ke-toan.md) | `REPORT-01 → REPORT-07` | Xem và xuất bảng kê hóa đơn; Kết xuất bảng kê theo mẫu kế toán; Cấu hình mẫu/cột xuất kế toán; Lập, sửa, xóa và xuất tờ khai 01/GTGT; Biểu đồ và tổng hợp thuế suất; Tình trạng doanh nghiệp; Mức sử dụng và báo cáo chứng từ TNCN |
| [Tài khoản thuế điện tử, tờ khai và giấy nộp tiền](10-thue-dien-tu.md) | `TAX-01 → TAX-07` | Thêm/sửa/đăng xuất tài khoản thuế điện tử; Tra cứu danh sách tờ khai DVC/ETAX; Đồng bộ tờ khai; Tải XML tờ khai một/nhiều hồ sơ; Xem thông báo tờ khai và xuất Excel; Tra cứu, tải XML và xuất giấy nộp tiền; Đồng bộ giấy nộp tiền |
| [Cấu hình tài khoản người dùng](11-quan-ly-tai-khoan.md) | `USER-01 → USER-04` | Quản lý token; Thêm/sửa nhân viên và gán tài khoản thuế; Cấu hình ngày kê khai; Bật/tắt tham số của tài khoản |
| [Hệ thống, đại lý và quản trị](12-he-thong-va-quan-tri.md) | `ADMIN-01 → ADMIN-05` | Quản lý gói dịch vụ; Quản lý đại lý và cây đại lý; Xem, áp dụng và gia hạn license; Theo dõi và điều khiển vận hành; Cấu hình lịch job, trạng thái MST, link tra cứu và tham số |

## Sequence diagram

<!-- Giữ phần diễn giải đã có và dẫn sang thư mục sơ đồ để đối chiếu từng mã chức năng. -->

[Sơ đồ và mapping theo 58 mã chức năng](sequence-diagrams/README.md).

## Cách đọc từng luồng

1. **Màn hình và điểm bắt đầu:** nơi người dùng khởi động thao tác.
2. **Thao tác người dùng:** chọn, nhập, bấm nút hoặc mở liên kết.
3. **Xử lý FE và API:** validation, đổi màn hình/cửa sổ, dữ liệu gửi và bước chờ kết quả.
4. **Kết quả và nhánh khác:** thành công, rỗng, lỗi, hủy hoặc thành công một phần theo handler.

Tên cửa sổ được ghi theo nội dung giao diện khi xác định được. Một thao tác tải file có thể tải trực tiếp hoặc mở cửa sổ ở nhánh thiếu dữ liệu; không coi bản thân tên thao tác hay hook tạo bảng là dialog.

<a id="xu-ly-loi-chung"></a>

## Xử lý lỗi chung

| Trường hợp | Hành vi trong HTTP client |
|---|---|
| Request thường | Bật/tắt loading qua bộ đếm; vẫn reject promise khi có lỗi để component xử lý tiếp. |
| HTTP 401 | Đổi hash về `/login`; áp dụng cả request có header bỏ loading. Không tự đồng nhất với lỗi phiên CQT trong payload. |
| Request nền có `x-skip-loading` | Không bật loading/toast chung ở nhánh lỗi tương ứng; component tự xử lý, trừ chuyển trang 401 nêu trên. |
| Mất kết nối, không có response | Hiện fallback lỗi kết nối với request thường. |
| Có response lỗi | Ưu tiên message lấy từ API; nếu không có message và HTTP từ 500 thì dùng fallback hệ thống bận. |
| Hủy hoặc timeout đồng bộ | CrawlService chuẩn hóa lỗi riêng; từng luồng còn có xử lý controller, polling và thông báo tại component. Không mặc định hủy request FE đồng nghĩa hủy job backend. |

Căn cứ: [axios.ts](../../../src/service/axios.ts), [apiError.ts](../../../src/service/apiError.ts), [CrawlService.ts](../../../src/service/CrawlService.ts), [AppLoading.tsx](../../../src/AppLoading.tsx).

## Đối chiếu màn hình và tài liệu luồng

Mỗi route chỉ xuất hiện một dòng trong bảng này; các tab cùng route được gộp. Hai route chuyển hướng/giữ chỗ được ghi rõ ở cột ghi chú.

| Màn hình | Route | Tài liệu luồng | Ghi chú |
|---|---|---|---|
| Đăng nhập | `/login` | [01-dang-nhap-va-phien](01-dang-nhap-va-phien.md) | — |
| Thông tin hóa đơn | `/invoice-info` | [02-tra-cuu-va-kiem-tra-cong-khai](02-tra-cuu-va-kiem-tra-cong-khai.md) | — |
| Thông tin XML hóa đơn | `/xml-info` | [02-tra-cuu-va-kiem-tra-cong-khai](02-tra-cuu-va-kiem-tra-cong-khai.md) | — |
| Thông tin chứng từ TNCN | `/chung-tu-info` | [02-tra-cuu-va-kiem-tra-cong-khai](02-tra-cuu-va-kiem-tra-cong-khai.md) | — |
| Kiểm tra hóa đơn | `/kiem-tra-hoa-don` | [02-tra-cuu-va-kiem-tra-cong-khai](02-tra-cuu-va-kiem-tra-cong-khai.md) | — |
| Dashboard | `/` | [03-tong-quan-va-tai-khoan-cqt](03-tong-quan-va-tai-khoan-cqt.md) | — |
| Hóa đơn bán ra | `/hoa-don/ban-ra` | [Hóa đơn](04-hoa-don.md); [đồng bộ thủ công](05-dong-bo-hoa-don.md) | — |
| Hóa đơn mua vào | `/hoa-don/mua-vao` | [Hóa đơn](04-hoa-don.md); [đồng bộ thủ công](05-dong-bo-hoa-don.md) | — |
| Kiểm tra MST / CMND / CCCD | `/hoa-don/kiem-tra-mst` | [04-hoa-don](04-hoa-don.md) | — |
| Nhãn gán hóa đơn | `/hoa-don/nhan-gan` | [04-hoa-don](04-hoa-don.md) | — |
| Thông báo hóa đơn sai sót | `/hoa-don/tbss` | [04-hoa-don](04-hoa-don.md) | — |
| Chứng từ khấu trừ thuế TNCN | `/chung-tu-tncn` | [06-chung-tu-tncn](06-chung-tu-tncn.md) | — |
| Tài khoản email | `/hop-thu/tai-khoan` | [07-hop-thu](07-hop-thu.md) | — |
| Hộp thư đến | `/hop-thu/hop-thu-den` | [07-hop-thu](07-hop-thu.md) | — |
| Nhật ký đồng bộ hộp thư | `/hop-thu/dong-bo` | [07-hop-thu](07-hop-thu.md) | — |
| Hàng hóa / dịch vụ | `/danh-muc/hang-hoa` | [08-danh-muc](08-danh-muc.md) | — |
| Đối tượng | `/danh-muc/doi-tuong` | [08-danh-muc](08-danh-muc.md) | — |
| Bảng kê hóa đơn bán ra | `/bao-cao/bang-ke-ban-ra` | [09-bao-cao-va-ke-toan](09-bao-cao-va-ke-toan.md) | — |
| Bảng kê hóa đơn mua vào | `/bao-cao/bang-ke-mua-vao` | [09-bao-cao-va-ke-toan](09-bao-cao-va-ke-toan.md) | — |
| Hóa đơn mua vào bị thay thế / điều chỉnh gần đây | `/bao-cao/hoa-don-mua-dc-tt` | [09-bao-cao-va-ke-toan](09-bao-cao-va-ke-toan.md) | — |
| Bảng kê nhận vào phần mềm kế toán | `/bao-cao/bang-ke-pmkt` | [09-bao-cao-va-ke-toan](09-bao-cao-va-ke-toan.md) | — |
| Cấu hình xuất bảng kê kế toán | `/bao-cao/bang-ke-pmkt/config` | [09-bao-cao-va-ke-toan](09-bao-cao-va-ke-toan.md) | — |
| Tờ khai thuế 01/GTGT | `/bao-cao/to-khai-thue` | [09-bao-cao-va-ke-toan](09-bao-cao-va-ke-toan.md) | — |
| Biểu đồ hóa đơn mua – bán | `/bao-cao/bieu-do-hoa-don` | [09-bao-cao-va-ke-toan](09-bao-cao-va-ke-toan.md) | — |
| Tình trạng doanh nghiệp | `/bao-cao/tinh-trang-doanh-nghiep` | [09-bao-cao-va-ke-toan](09-bao-cao-va-ke-toan.md) | — |
| Tình hình sử dụng | `/bao-cao/tinh-hinh-su-dung` | [09-bao-cao-va-ke-toan](09-bao-cao-va-ke-toan.md) | — |
| Tổng hợp theo thuế suất | `/bao-cao/bao-cao-tong-hop-theo-thue-suat` | [09-bao-cao-va-ke-toan](09-bao-cao-va-ke-toan.md) | — |
| Báo cáo chứng từ khấu trừ thuế TNCN | `/bao-cao/chung-tu-tncn` | [09-bao-cao-va-ke-toan](09-bao-cao-va-ke-toan.md) | — |
| Tài khoản hóa đơn điện tử CQT | `/tai-khoan-thue` | [03-tong-quan-va-tai-khoan-cqt](03-tong-quan-va-tai-khoan-cqt.md) | — |
| Lịch sử đồng bộ CQT | `/tai-khoan-thue/dong-bo` | [03-tong-quan-va-tai-khoan-cqt](03-tong-quan-va-tai-khoan-cqt.md) | — |
| Tài khoản thuế điện tử | `/qltk/tai-khoan-thue-dien-tu` | [10-thue-dien-tu](10-thue-dien-tu.md) | — |
| Tờ khai thuế điện tử | `/qltk/to-khai-thue` | [10-thue-dien-tu](10-thue-dien-tu.md) | — |
| Giấy nộp tiền | `/qltk/giay-nop-tien` | [10-thue-dien-tu](10-thue-dien-tu.md) | — |
| Đồng bộ tờ khai — giữ chỗ | `/qltk/dong-bo-to-khai` | — | Component chỉ render chữ List; chưa có luồng nghiệp vụ tại route này. |
| Danh sách tờ khai đăng ký — chuyển hướng | `/qltk/danh-sach-to-khai-dang-ki` | [Tờ khai thuế điện tử](10-thue-dien-tu.md) | Chuyển hướng sang /qltk/to-khai-thue; không dùng luồng module cũ cùng tên thư mục. |
| Quản lý token | `/tai-khoan/quan-ly-token` | [11-quan-ly-tai-khoan](11-quan-ly-tai-khoan.md) | — |
| Quản lý nhân viên | `/tai-khoan/quan-ly-nhan-vien` | [11-quan-ly-tai-khoan](11-quan-ly-tai-khoan.md) | — |
| Khai báo ngày kê khai | `/tai-khoan/khai-bao-ngay-ke-khai` | [11-quan-ly-tai-khoan](11-quan-ly-tai-khoan.md) | — |
| Tham số hệ thống của tài khoản | `/tai-khoan/tham-so-he-thong` | [11-quan-ly-tai-khoan](11-quan-ly-tai-khoan.md) | — |
| Gói dịch vụ | `/he-thong/goi-dich-vu` | [12-he-thong-va-quan-tri](12-he-thong-va-quan-tri.md) | — |
| Đại lý — danh sách và cây | `/he-thong/dai-ly` | [12-he-thong-va-quan-tri](12-he-thong-va-quan-tri.md) | — |
| System logs | `/administrator/system-logs` | [12-he-thong-va-quan-tri](12-he-thong-va-quan-tri.md) | — |
| Sync invoices | `/administrator/sync-invoices` | [12-he-thong-va-quan-tri](12-he-thong-va-quan-tri.md) | — |
| Sync invoice assets | `/administrator/sync-invoice-assets` | [12-he-thong-va-quan-tri](12-he-thong-va-quan-tri.md) | — |
| Login services | `/administrator/login-services` | [12-he-thong-va-quan-tri](12-he-thong-va-quan-tri.md) | — |
| Forever logs | `/administrator/forever-logs` | [12-he-thong-va-quan-tri](12-he-thong-va-quan-tri.md) | — |
| Throttle | `/administrator/throttle` | [12-he-thong-va-quan-tri](12-he-thong-va-quan-tri.md) | — |
| Cấu hình thời gian job | `/administrator/job-moment` | [12-he-thong-va-quan-tri](12-he-thong-va-quan-tri.md) | — |
| Trạng thái MST | `/administrator/tax-code-classification` | [12-he-thong-va-quan-tri](12-he-thong-va-quan-tri.md) | — |
| Cấu hình link tra cứu | `/administrator/invoice-search-links` | [12-he-thong-va-quan-tri](12-he-thong-va-quan-tri.md) | — |
| Tham số hệ thống toàn cục | `/administrator/tham-so-he-thong` | [12-he-thong-va-quan-tri](12-he-thong-va-quan-tri.md) | — |

## Các điểm cần đối chiếu tiếp

| Nhóm | Nội dung chưa được kiểm chứng runtime |
|---|---|
| Phân quyền | Quyền API/dữ liệu theo guest, employee, agent, admin; các trang ẩn hoặc truy cập URL trực tiếp. |
| Phiên và đồng bộ | Hết phiên CQT, timeout, hủy, kết quả từng chunk/dòng; trạng thái job thực tế sau khi FE dừng chờ. |
| Tài liệu và file | URL PDF/HTML/XML, tải đủ hay một phần, file do API trả về, in và popup bị browser chặn. |
| Danh mục và báo cáo | Quy tắc ghi đè dữ liệu, chống trùng, tính toán chỉ tiêu, giới hạn số dòng xuất và dữ liệu thực tế đối chiếu với nghiệp vụ. |
| Cấu hình triển khai | Giá trị enableMtaxV2, baseURL/baseApiCrawlURL và các nhánh DVC/ETAX đang được sử dụng. |

Các mục quy tắc/trạng thái, kiến trúc, phụ thuộc API và vướng mắc trong tasks.md vẫn là những phần phân tích riêng. Bộ luồng này không đánh dấu toàn bộ task 2.3 hoàn thành.
