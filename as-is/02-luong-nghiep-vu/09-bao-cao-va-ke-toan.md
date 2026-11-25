# Luồng báo cáo, kết xuất và tờ khai 01/GTGT

Màn hình: nhóm `/bao-cao/*`. Tác nhân: tài khoản đã đăng nhập App; các báo cáo nghiệp vụ chọn tài khoản thuế làm ngữ cảnh.

<!-- Tách tờ khai 01/GTGT được lập từ hóa đơn khỏi hồ sơ tờ khai được đồng bộ từ DVC/ETAX vì chúng có API và trình tự khác nhau. -->

## REPORT-01. Xem và xuất bảng kê hóa đơn

Màn hình: `/bao-cao/bang-ke-ban-ra`, `/bao-cao/bang-ke-mua-vao`, `/bao-cao/hoa-don-mua-dc-tt`.

| Bước | Thao tác người dùng | Xử lý FE / gọi API | Kết quả |
|---|---|---|---|
| 1 | Mở báo cáo, chọn tài khoản và bộ lọc. | Các trang truyền cấu hình bên mua/bán và hàm lấy dữ liệu vào `BangKe`; mở cửa sổ lọc nếu chọn chức năng lọc. | Điều kiện báo cáo theo tài khoản, kỳ/ngày, trạng thái/nhãn. |
| 2 | Áp dụng bộ lọc. | Bảng kê thường: `GET report/bang-ke/{sold hoặc purchase}`; điều chỉnh/thay thế: `GET report/hoa-don-dc-tt/purchase`; gửi `account`, `lazyLoadEvent`. | Danh sách và số tổng hợp lấy từ response; báo cáo điều chỉnh/thay thế có bộ lọc mặc định riêng. |
| 3 | Chuyển trang hoặc xem chi tiết cột. | Bảng cập nhật truy vấn/state theo component chung. | Không tự chuyển sang màn hình hóa đơn trừ khi có thao tác được handler hỗ trợ. |
| 4 | Chọn kết xuất. | Handler truy vấn dữ liệu cho xuất, dựng mảng theo cột và gọi XlsxService. | Tạo file Excel tại FE; không phải API đẩy dữ liệu trực tiếp sang phần mềm kế toán. |
| 5 | Chưa chọn tài khoản, validation lỗi hoặc request lỗi. | Bảng không có account trả tập rỗng; lỗi theo validation/HTTP chung. | Không trình bày số liệu rỗng như xác nhận doanh nghiệp không có hóa đơn. |

Căn cứ: [BangKe](../../../src/app/bao-cao/BangKe.tsx), [bán ra](../../../src/app/bao-cao/bang-ke-ban-ra/index.tsx), [mua vào](../../../src/app/bao-cao/bang-ke-mua-vao/index.tsx), [điều chỉnh/thay thế](../../../src/app/bao-cao/hoa-don-mua-dc-tt/index.tsx), [ReportService](../../../src/app/bao-cao/ReportService.ts).

## REPORT-02. Kết xuất bảng kê theo mẫu kế toán

Màn hình: `/bao-cao/bang-ke-pmkt`.

| Bước | Thao tác người dùng | Xử lý FE / gọi API | Kết quả |
|---|---|---|---|
| 1 | Chọn tài khoản, kỳ, loại hóa đơn, nhãn và mẫu/cấu hình xuất. | Nạp tài khoản, nhãn, cấu hình từ `config/export_excel_config`; validation form. | Có điều kiện và mapping cột xuất. |
| 2 | Bấm thực hiện xuất. | `ReportService.getBangKe` với điều kiện JSON. | Không có items thì báo Không tìm thấy hóa đơn. |
| 3 | — | Kiểm tra dòng thiếu chi tiết bằng điều kiện `!item.detail?.hdhhdvu && !item.detail_id`. | Có dòng thiếu: mở **Các hóa đơn thiếu chi tiết**, chưa xuất file ở bước này. Không có dòng thiếu: `exportExcel(items)`. |
| 4 | Chọn đồng bộ từ cửa sổ thiếu chi tiết. | Có nhánh gọi `CrawlDataSync` loại detail, dùng `Promise.allSettled`; cửa sổ con cũng có đường mở `DialogSyncInvoiceNow`. | Thông báo số thành công/tổng; còn lỗi giữ các dòng lỗi/lý do; hết lỗi đóng danh sách thiếu. |
| 5 | Thực hiện lại xuất sau khi dữ liệu sẵn sàng. | Ánh xạ hàng hóa, tài khoản kế toán và các trường theo cấu hình; chuẩn hóa giá trị theo hàm xuất. | Tạo Excel bằng `XlsxService.generateFile`; không coi việc đồng bộ xong là tự động đã xuất file. |

Căn cứ: [BangKePmkt](../../../src/app/bao-cao/bang-ke-pmkt/index.tsx), [FailInvoice](../../../src/app/bao-cao/bang-ke-pmkt/config/FailInvoice.tsx), [ExcelConfigService](../../../src/app/bao-cao/bang-ke-pmkt/config/ExcelConfigService.ts), [XlsxService](../../../src/service/XlsxService.ts).

## REPORT-03. Cấu hình mẫu/cột xuất kế toán

Màn hình: `/bao-cao/bang-ke-pmkt/config`.

| Bước | Thao tác người dùng | Xử lý FE / gọi API | Kết quả |
|---|---|---|---|
| 1 | Mở tab Cấu hình bảng kê. | `GET config/export_excel_config`. | Danh sách cấu hình; admin có thêm tab Dữ liệu mẫu và Trường dữ liệu. |
| 2 | Thêm/sửa cấu hình. | Mở `Crup`; chọn trường/mapping, sửa tiêu đề và số chữ số thập phân → POST entity hoặc PUT `/{id}`. | Lưu cấu hình, nạp lại danh sách theo handler. |
| 3 | Xóa hoặc sắp xếp cấu hình. | Xóa có xác nhận trước DELETE; sắp xếp gọi `POST .../sort` với `ids`. | Danh sách theo kết quả API. |
| 4 | Admin sửa danh mục trường cơ sở. | Nạp `GET .../base`, sửa/sắp xếp ngay trong bảng rồi `PUT .../base`. | Lưu tập trường cơ sở; không có dialog riêng cho mỗi thao tác sửa ô. |
| 5 | API lỗi hoặc hủy xác nhận. | Theo HTTP chung; hủy thì không chạy callback xóa. | Không bổ sung quy tắc rollback hoặc bảo toàn cấu hình thiếu bằng chứng. |

Căn cứ: [ExportExcelConfig](../../../src/app/bao-cao/bang-ke-pmkt/config/ExportExcelConfig.tsx), [Config](../../../src/app/bao-cao/bang-ke-pmkt/config/Config.tsx), [Crup](../../../src/app/bao-cao/bang-ke-pmkt/config/Crup.tsx), [Base](../../../src/app/bao-cao/bang-ke-pmkt/config/Base.tsx), [ExcelConfigService](../../../src/app/bao-cao/bang-ke-pmkt/config/ExcelConfigService.ts).

## REPORT-04. Lập, sửa, xóa và xuất tờ khai 01/GTGT

Màn hình: `/bao-cao/to-khai-thue`.

| Bước | Thao tác người dùng | Xử lý FE / gọi API | Kết quả |
|---|---|---|---|
| 1 | Chọn tài khoản, mở cấu hình hồ sơ kê khai. | Nạp thông tin cấu hình, tra cơ quan thuế qua `report/tax-authorities`; lưu `PATCH external_accounts/{id}/config/to_khai_thue_01`. | Cấu hình đơn vị/cơ quan thuế/đại lý thuế phục vụ lập hồ sơ. |
| 2 | Bấm Thêm và chọn kỳ tính thuế. | `PreCreate` nhận kỳ; `doCreate` lấy dữ liệu mua vào/bán ra bằng `report/to-khai-thue-01/data/{type}`. | Kiểm tra dữ liệu đầu vào; có nhánh phát hiện hóa đơn thiếu chi tiết. |
| 3 | Xử lý hóa đơn thiếu chi tiết nếu có. | Mở `FailInvoice`; thực hiện các nhánh đồng bộ detail và báo số kết quả theo từng dòng. | Còn lỗi giữ danh sách; không tự coi dữ liệu đã đủ để lập tờ khai. |
| 4 | Mở form tờ khai, xem/sửa chỉ tiêu và bảng kê. | `Crup` xử lý dữ liệu/form; có tab hóa đơn mua/bán và nhánh phụ lục; gọi các API lấy dữ liệu/bảng kê/phụ lục của ReportService theo bước. | Nội dung tờ khai chờ lưu; có thể mở xem hóa đơn trong form. |
| 5 | Lưu mới hoặc sửa. | `POST report/to-khai-thue-01` hoặc `PUT report/to-khai-thue-01/{id}`. | Cập nhật hồ sơ và tải lại danh sách theo handler. |
| 6 | Tải XML hoặc xóa hồ sơ. | XML: `GET .../{id}/download-xml` dạng blob, tạo tên theo MST/kỳ. Xóa: xác nhận → `DELETE .../{id}` → reload. | File tải về hoặc hồ sơ bị xóa theo kết quả API; không có bước nộp hồ sơ tới CQT trong luồng này. |

Căn cứ: [Trang tờ khai](../../../src/app/bao-cao/to-khai-thue/index.tsx), [PreCreate](../../../src/app/bao-cao/to-khai-thue/PreCreate.tsx), [Crup](../../../src/app/bao-cao/to-khai-thue/Crup.tsx), [ReportService](../../../src/app/bao-cao/ReportService.ts).

## REPORT-05. Biểu đồ và tổng hợp thuế suất

| Màn hình / điểm bắt đầu | Thứ tự xử lý FE / API | Kết quả / nhánh lỗi |
|---|---|---|
| `/bao-cao/bieu-do-hoa-don` | Chọn tài khoản → `DashboardService.getLineData` → `GET report/line-data`. | Dựng biểu đồ mua/bán theo dữ liệu; lỗi qua HTTP chung. |
| `/bao-cao/bao-cao-tong-hop-theo-thue-suat` | Chọn tài khoản/bộ lọc → `GET report/bao-cao-tong-hop-theo-thue-suat/{type}` → lập nhóm thuế suất tại FE. | Hiển thị số liệu theo nhóm; cửa sổ lọc được định nghĩa tại file trang. |
| Xuất tổng hợp thuế suất | Bấm xuất → dựng mảng theo nhóm thuế suất từ state → `XlsxService.generateFile`. | File Excel tại FE; không mặc định server đã tổng hợp/kiểm tra mọi quy tắc thuế ngoài payload trả về. |

Căn cứ: [Biểu đồ](../../../src/app/bao-cao/bieu-do-hoa-don/index.tsx), [tổng hợp thuế suất](../../../src/app/bao-cao/bao-cao-tong-hop-theo-thue-suat/index.tsx), [DashboardService](../../../src/app/dashboard/DashboardService.ts), [ReportService](../../../src/app/bao-cao/ReportService.ts).

## REPORT-06. Tình trạng doanh nghiệp

Màn hình: `/bao-cao/tinh-trang-doanh-nghiep`.

| Bước | Thao tác người dùng | Xử lý FE / gọi API | Kết quả |
|---|---|---|---|
| 1 | Chọn tài khoản, lọc MST/tình trạng. | `GET report/account/{account}/tax-codes`; component thống kê có các API overview tương ứng. | Danh sách và phần tổng hợp theo dữ liệu backend. |
| 2 | Bấm Kiểm tra lại. | `POST report/account/{account}/tax-codes/sync` → reload. | Nạp lại danh sách; không phải tra từng mã bằng API trình duyệt độc lập ở trang này. |
| 3 | Mở hóa đơn của một doanh nghiệp. | Mở `Invoices` → truy vấn danh sách hóa đơn → chọn Xem để mở `View`. | Xem các hóa đơn liên quan theo nhánh đã chọn. |
| 4 | Bấm Export Excel. | Bỏ tham số phân trang khỏi query hiện tại, lấy lại danh sách, tạo file theo cột. | Không có dữ liệu thì báo Không tìm thấy dữ liệu. |

Căn cứ: [Trang doanh nghiệp](../../../src/app/bao-cao/tinh-trang-doanh-nghiep/index.tsx), [TaxCodeStatus](../../../src/app/bao-cao/tinh-trang-doanh-nghiep/TaxCodeStatus.tsx), [Invoices](../../../src/app/bao-cao/tinh-trang-doanh-nghiep/Invoices.tsx), [TaxCodeInfoService](../../../src/app/bao-cao/tinh-trang-doanh-nghiep/TaxCodeInfoService.ts).

## REPORT-07. Mức sử dụng và báo cáo chứng từ TNCN

| Màn hình / điểm bắt đầu | Thứ tự xử lý FE / API | Kết quả / nhánh khác |
|---|---|---|
| `/bao-cao/tinh-hinh-su-dung` | Mở trang → `UsersService.getLicense`, `getInUse`. | Hiển thị hạn gói, số lượng cấp và số lượng đã dùng theo API; không đồng nhất với trang quản trị gói. |
| `/bao-cao/chung-tu-tncn` | Chọn tài khoản → mở lọc → áp dụng → `GET chung-tu-tncn/account/{account}` theo query do helper báo cáo dựng. | Bảng chứng từ theo điều kiện; form validation định danh trước truy vấn. |
| Xuất báo cáo TNCN | Lấy dữ liệu với `rows=CHUNG_TU_REPORT_MAX_ROWS`; nếu tổng vượt giới hạn thì cảnh báo; tạo file bằng `generateFileExact` và tên theo MST. | Excel chỉ gồm số dòng tối đa theo hằng số FE, không khẳng định xuất đủ mọi dòng khi vượt giới hạn. |

Căn cứ: [Mức sử dụng](../../../src/app/bao-cao/tinh-hinh-su-dung/index.tsx), [báo cáo TNCN](../../../src/app/bao-cao/chung-tu-tncn/index.tsx), [Filter](../../../src/app/bao-cao/chung-tu-tncn/Filter.tsx), [buildFilters](../../../src/app/bao-cao/chung-tu-tncn/buildFilters.ts).
