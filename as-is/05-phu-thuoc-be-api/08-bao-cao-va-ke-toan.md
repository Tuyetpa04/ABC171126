# AS-IS — Báo cáo và kế toán

[Danh mục phụ thuộc BE/API](README.md)

<!-- Tách dữ liệu FE sử dụng khỏi bảo đảm của backend để tránh coi kiểu dữ liệu và nhánh xử lý ở FE là contract đã được BE xác nhận. -->

FE vừa nhận dữ liệu báo cáo từ API vừa tính toán/dựng file theo cấu hình ở một số màn hình. Không quy toàn bộ kết quả xuất ra cho BE.

## Các lời gọi dữ liệu

| Chức năng | Request quan sát trong FE | Dữ liệu FE gửi | Dữ liệu FE đọc / kết quả FE chờ |
|---|---|---|---|
| Dashboard | `GET report/stats`, `/recent-adjust`, `/line-data` | Query `account`. | Dữ liệu thống kê, biểu đồ và danh sách điều chỉnh; recent-adjust có `items`. |
| Bảng kê | `GET report/bang-ke/{type}` | `account`, `lazyLoadEvent`. | Caller đọc `items` và `aggs`; bảng kê dùng phần tử đầu của aggs cho tổng. |
| Điều chỉnh / thay thế | `GET report/hoa-don-dc-tt/{type}` | `account`, `lazyLoadEvent`. | Dữ liệu báo cáo. |
| Cơ quan thuế | `GET report/tax-authorities` | `lazyLoadEvent`. | Danh sách. |
| Tổng hợp theo thuế suất | `GET report/bao-cao-tong-hop-theo-thue-suat/{type}` | `account`, `lazyLoadEvent`. | Dữ liệu báo cáo. |
| Dữ liệu tờ khai 01 | `GET report/to-khai-thue-01/phu-luc-43`; `/data/{type}`; `/{id}/bang-ke` | Query params theo chức năng hoặc ID. | Dữ liệu nguồn để form/bảng kê dựng nội dung. |
| Lưu hồ sơ tờ khai 01 | `GET/POST report/to-khai-thue-01`; `PUT/DELETE …/{id}` | Danh sách lazy; body lưu gồm account, description, config, data chỉ tiêu; kỳ theo nhánh tạo mới. | Bản ghi được lưu; caller có thể dùng ID để tải XML sau lưu. |
| XML tờ khai 01 | `GET report/to-khai-thue-01/{id}/download-xml` | ID; responseType blob. | Nội dung file. |
| Tình trạng doanh nghiệp | `GET report/account/{account}/tax-codes`, `/overview`, `/smi-overview`; `POST …/tax-codes/sync` | List có lazy; account trong path. | Dữ liệu tra cứu/tổng hợp và kết quả yêu cầu đồng bộ. |
| Cấu hình xuất Excel | `GET/PUT config/export_excel_config/base`; `GET/POST config/export_excel_config`; `PUT/DELETE …/{id}`; `POST …/sort` | Object cấu hình theo caller; sắp xếp `{ids}`; form cấu hình có `type`, `config.fields`. | Cấu hình dùng để mapping cột/dữ liệu xuất. |

## Phân chia trách nhiệm

| Chức năng | FE xử lý | Phụ thuộc BE/API |
|---|---|---|
| Bảng kê PMKT | Chọn dòng, kiểm tra detail còn thiếu, map cột, tính giá trị theo cấu hình và dựng file Excel. | Dữ liệu hóa đơn/header/detail và danh mục mã; cấu hình đã lưu. |
| Tờ khai 01 | Tính chỉ tiêu trong form, chọn kỳ, dựng payload lưu và thao tác tải file. | Dữ liệu đầu vào, lưu hồ sơ và sinh XML qua endpoint download. |
| Cấu hình báo cáo | Chọn field/công thức và thứ tự theo UI. | Lưu/trả cấu hình và quyền theo tài khoản. |

## Điểm cần đối chiếu

Đối chiếu ý nghĩa các tổng/đếm, đơn vị tiền và quy tắc làm tròn; cấu trúc detail thiếu/rỗng; phạm vi dữ liệu theo account; phiên bản cấu hình tại thời điểm xuất và tính nhất quán giữa dữ liệu form đã tính với XML BE sinh. Công thức hiện có trong FE chỉ chứng minh cách UI đang tính, không xác nhận quy tắc thuế/kế toán đã được nghiệp vụ duyệt.

## Căn cứ source

[app/dashboard/DashboardService.ts](../../../src/app/dashboard/DashboardService.ts), [app/bao-cao/ReportService.ts](../../../src/app/bao-cao/ReportService.ts), [app/bao-cao/tinh-trang-doanh-nghiep/TaxCodeInfoService.ts](../../../src/app/bao-cao/tinh-trang-doanh-nghiep/TaxCodeInfoService.ts), [app/bao-cao/bang-ke-pmkt/index.tsx](../../../src/app/bao-cao/bang-ke-pmkt/index.tsx), [app/bao-cao/bang-ke-pmkt/config/ExcelConfigService.ts](../../../src/app/bao-cao/bang-ke-pmkt/config/ExcelConfigService.ts).

[app/bao-cao/to-khai-thue/Crup.tsx](../../../src/app/bao-cao/to-khai-thue/Crup.tsx).
