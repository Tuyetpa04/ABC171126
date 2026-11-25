# Quy tắc tờ khai và giấy nộp tiền

[Danh mục quy tắc và trạng thái](README.md)

<!-- Không áp cùng một gate và retry cho tờ khai và giấy nộp tiền vì hai màn hình có handler khác nhau. -->

**Luồng liên quan:** [10-thue-dien-tu](../02-luong-nghiep-vu/10-thue-dien-tu.md).

## Quy tắc theo chức năng

| Mã quy tắc | Chức năng | Điều kiện / quy tắc trong source | FE cho phép, chặn hoặc xử lý | Căn cứ |
|---|---|---|---|---|
| `R-TAX-001` | Đồng bộ tờ khai — tài khoản | Chưa có userId. | Báo chọn đơn vị, dừng trước crawl. | [app/to-khai-thue/Crup.tsx](../../../src/app/to-khai-thue/Crup.tsx) |
| `R-TAX-002` | Đồng bộ tờ khai — ngày bắt buộc | Thiếu from hoặc to. | Báo chọn Từ ngày/Đến ngày, dừng. | [app/to-khai-thue/Crup.tsx](../../../src/app/to-khai-thue/Crup.tsx) |
| `R-TAX-003` | Đồng bộ tờ khai — thứ tự ngày | moment(from).isAfter(to, day). | Chặn từ ngày lớn hơn đến ngày. | [app/to-khai-thue/Crup.tsx](../../../src/app/to-khai-thue/Crup.tsx) |
| `R-TAX-004` | Đồng bộ tờ khai — độ dài | Đếm ngày từ startOf(day) và cộng 1; kết quả >365. | Chặn; phép đếm bao gồm cả hai mốc. Không đồng nhất với giới hạn 31 ngày hóa đơn/TNCN. | [app/to-khai-thue/Crup.tsx](../../../src/app/to-khai-thue/Crup.tsx) |
| `R-TAX-005` | Đồng bộ tờ khai ETAX V2 — ngày tối đa | enableMtaxV2 bật và portal ETAX; từ hoặc đến sau mốc 01/07/2026 trong FE. | Handler chặn, widget có nhánh clamp; đây là mốc hardcode của frontend, không khẳng định quy định thực tế của cổng thuế. | [app/to-khai-thue/Crup.tsx](../../../src/app/to-khai-thue/Crup.tsx) |
| `R-TAX-006` | Đồng bộ tờ khai — quyền cấu hình | Lấy lại tài khoản: không tồn tại, sign_out=true hoặc sync_tax_return.sync !== true. | ensureSyncTaxReturnAllowed throw trước gọi crawl. Đây là gate cấu hình FE. | [app/to-khai-thue/Crup.tsx](../../../src/app/to-khai-thue/Crup.tsx) |
| `R-TAX-007` | Đồng bộ tờ khai V2 — danh mục | ensureGlobalCatalogBootstrapped trả ready=false hoặc reject. | Dừng crawl tờ khai, phân biệt mất kết nối với danh mục chưa sẵn sàng trong thông báo. | [app/to-khai-thue/Crup.tsx](../../../src/app/to-khai-thue/Crup.tsx) |
| `R-TAX-008` | Payload tờ khai V2 — mã tờ khai | maToKhai sau trim có giá trị và khác 00. | Mới đưa maToKhai vào payload; ngày gửi dạng DD/MM/YYYY. | [app/to-khai-thue/Crup.tsx](../../../src/app/to-khai-thue/Crup.tsx) |
| `R-TAX-009` | Payload tờ khai V2 — mã nghiệp vụ | Portal DVC, maNghiepVu có giá trị sau trim và khác 00. | Mới gửi maNghiepVu; không gửi ở nhánh ETAX. | [app/to-khai-thue/Crup.tsx](../../../src/app/to-khai-thue/Crup.tsx) |
| `R-TAX-010` | Poll tờ khai — phân nhánh | statusCrawl 3/2/1. | 3 hoàn tất/reload; 2 lỗi; 1 tiếp tục khi còn retry. Mã khác dừng bằng nhánh lỗi kết nối. | [app/to-khai-thue/Crup.tsx](../../../src/app/to-khai-thue/Crup.tsx) |
| `R-TAX-011` | Poll tờ khai — giới hạn | POLL_INTERVAL_MS=5000, POLL_RETRY=15; chỉ schedule khi statusCrawl===1. | Giảm retry ở nhánh còn xử lý; xét success/error trước kiểm tra hết lượt; hết lượt dừng chờ FE. | [app/to-khai-thue/Crup.tsx](../../../src/app/to-khai-thue/Crup.tsx) |
| `R-TAX-012` | Tải XML tờ khai một hồ sơ — trùng request | Thiếu transactionCode hoặc đã có request đang chạy cùng mã. | Return không phát thêm request. | [app/to-khai-thue/List.tsx](../../../src/app/to-khai-thue/List.tsx) |
| `R-TAX-013` | Tải XML tờ khai một hồ sơ — file | Response có file.fileContents. | Lưu file theo contentType/tên từ API; nhánh có file được xử lý trước classifyXmlDownload. | [app/to-khai-thue/List.tsx](../../../src/app/to-khai-thue/List.tsx) |
| `R-TAX-014` | Tải XML tờ khai — thử lại hết phiên | Response không có file được classify session_expired và còn autoRetryLeft. | Hẹn sau 5000 ms, tối đa một lần. Không tự áp nhánh retry này cho mọi catch hoặc giấy nộp tiền. | [app/to-khai-thue/List.tsx](../../../src/app/to-khai-thue/List.tsx) |
| `R-TAX-015` | Tải XML nhiều — điều kiện loại hồ sơ | isNotDownloadable===true hoặc is_not_downloadable===true. | Loại khỏi tập tải; không có hồ sơ được chọn hoặc không còn hồ sơ hợp lệ thì chặn. | [app/to-khai-thue/List.tsx](../../../src/app/to-khai-thue/List.tsx) |
| `R-TAX-016` | Tải XML nhiều — kết quả một phần | Có file và message được classify busy/expired/pending. | Vẫn lưu file nhưng hiện cảnh báo; không gán toàn bộ hồ sơ đã chọn thành công. | [app/to-khai-thue/List.tsx](../../../src/app/to-khai-thue/List.tsx) |
| `R-TAX-017` | Tải thông báo — retry | isMtaxPending(payload) và attempt+1 <5. | Thử lại sau 5000 ms; lỗi không thuộc pending hoặc hết lượt thì error. Mỗi lần đóng/đổi có sequence guard. | [app/to-khai-thue/List.tsx](../../../src/app/to-khai-thue/List.tsx) |
| `R-TAX-018` | Đồng bộ giấy nộp tiền — validation | Thiếu userId/ngày hoặc from>to. | Chặn trước crawl; handler này không chứa phép kiểm tra khoảng 365 ngày như tờ khai. | [app/giay-nop-tien/Crup.tsx](../../../src/app/giay-nop-tien/Crup.tsx) |
| `R-TAX-019` | Đồng bộ giấy nộp tiền — request lặp | paymentInFlightRef.current hoặc syncPhase khác idle. | Return, không phát đồng bộ mới. | [app/giay-nop-tien/Crup.tsx](../../../src/app/giay-nop-tien/Crup.tsx) |
| `R-TAX-020` | Payload giấy nộp tiền V2 | Gửi userId, fromDate/toDate dạng DD/MM/YYYY. | Giữ step/request từ response, chỉ mặc định step=31 nếu thiếu; không tự gửi toàn bộ bộ lọc bảng vào body crawl. | [app/giay-nop-tien/Crup.tsx](../../../src/app/giay-nop-tien/Crup.tsx) |
| `R-TAX-021` | Poll giấy nộp tiền | 5 giây/lần, retry khởi tạo 15; success/error được xét trước hết lượt. | 3 hoàn tất/reload, 2 báo lỗi, 1 tiếp tục hoặc hết lượt; mạng lỗi/status lạ dừng theo handler. | [app/giay-nop-tien/Crup.tsx](../../../src/app/giay-nop-tien/Crup.tsx) |
| `R-TAX-022` | Tải XML giấy nộp tiền | SynsType=1; response có fileContents thì tải, thiếu thì báo message. | Không có logic tự retry hết phiên một lần như XML tờ khai trong handler này. | [app/giay-nop-tien/List.tsx](../../../src/app/giay-nop-tien/List.tsx) |
| `R-TAX-023` | Tải nhiều XML giấy nộp tiền | Hàm còn tồn tại nhưng nút tải hàng loạt bị comment ở JSX. | Không mô tả thành nút hiện hành mà người dùng đang được bấm. | [app/giay-nop-tien/List.tsx](../../../src/app/giay-nop-tien/List.tsx) |
| `R-TAX-024` | Mở đồng bộ giấy nộp tiền — license | Khối kiểm tra license trong handleOpenSync bị comment. | Handler mở cửa sổ; không ghi thành gate license đang chạy tại đây. | [app/giay-nop-tien/List.tsx](../../../src/app/giay-nop-tien/List.tsx) |

## Chuyển trạng thái điều khiển FE

| Đối tượng | Điều kiện / sự kiện | Trạng thái hoặc kết quả tiếp theo |
|---|---|---|
| syncPhase tờ khai | Khởi động nhánh V2 sau guard. | declaration. |
| syncPhase giấy nộp tiền | Khởi động gửi đồng bộ sau guard. | payment. |
| syncPhase | Thành công, lỗi, hết lượt chờ hoặc đóng theo handler. | idle; idle không phải riêng nhãn thành công. |
| statusCrawl=1 | Response tiếp theo vẫn 1 và còn lượt. | Giữ chờ, giảm retry. |
| statusCrawl=1 | Nhận 3. | Hoàn tất/reload theo handler; không đổi thành lỗi chỉ vì lượt cuối. |
| statusCrawl=1 | Nhận 2 hoặc lỗi/status ngoài tập. | Dừng và thông báo lỗi tương ứng. |
| NoticeLoadStatus=idle | Bắt đầu request thông báo. | loading. |
| NoticeLoadStatus=loading | Response danh sách, kể cả mảng rỗng. | success; rỗng có thông báo Không có thông báo. |
| NoticeLoadStatus=loading | Lỗi pending còn lượt. | Tiếp tục loading và hẹn retry. |
| NoticeLoadStatus=loading | Lỗi khác hoặc hết retry. | error, lưu errorMessage. |
| NoticeLoadStatus bất kỳ | Đóng/reset cửa sổ. | idle; tăng sequence và dọn timer. |

Căn cứ: [Crup tờ khai](../../../src/app/to-khai-thue/Crup.tsx), [Crup giấy nộp tiền](../../../src/app/giay-nop-tien/Crup.tsx), [DialogThongBao](../../../src/app/to-khai-thue/List.tsx).

Các trạng thái hồ sơ DVC/ETAX và giấy nộp tiền được FE dùng để hiển thị/lọc. Source đã đọc không có state machine xác định mọi bước CQT/ngân hàng được phép chuyển; không suy từ thứ tự dropdown thành thứ tự xử lý thực tế. Danh mục tương ứng tại mục 6–9, 17–19 của [danh mục trạng thái](10-danh-muc-trang-thai.md).
