# Quy tắc và trạng thái chứng từ TNCN

[Danh mục quy tắc và trạng thái](README.md)

<!-- Phân biệt trạng thái chứng từ với trạng thái tài sản và phiên đồng bộ để không suy từ có XML sang chứng từ hợp lệ. -->

**Luồng liên quan:** [06-chung-tu-tncn](../02-luong-nghiep-vu/06-chung-tu-tncn.md).

## Quy tắc theo chức năng

| Mã quy tắc | Chức năng | Điều kiện / quy tắc trong source | FE cho phép, chặn hoặc xử lý | Căn cứ |
|---|---|---|---|---|
| `R-CT-001` | Tìm chứng từ — khoảng ngày | Có hai mốc ngay_lap và mốc đầu lớn hơn mốc cuối. | Báo Từ ngày phải nhỏ hơn hoặc bằng Đến ngày; không áp dụng tìm kiếm. | [app/chung-tu-tncn/List.tsx](../../../src/app/chung-tu-tncn/List.tsx) |
| `R-CT-002` | Tìm theo MST/CCCD | Có mst_nnt sau trim. | Escape ký tự regex rồi tạo điều kiện OR chứa mst_nnt hoặc cccd, không đưa nguyên chuỗi như biểu thức regex của người dùng. | [app/chung-tu-tncn/List.tsx](../../../src/app/chung-tu-tncn/List.tsx) |
| `R-CT-003` | Tìm theo kết quả đồng bộ | xml_done/xml_pending/pdf_done/detail_done. | Ánh xạ sang assets.xml.done true/false, assets.pdf.done=true, assets.detail.done=true; không phải trạng thái pháp lý. | [app/chung-tu-tncn/List.tsx](../../../src/app/chung-tu-tncn/List.tsx) |
| `R-CT-004` | Xem chứng từ | Request getDetail resolve có view, warning tùy response. | Nạp view; có warning thì hiển thị cảnh báo. Request reject thì báo không tải được chi tiết và đóng cửa sổ. | [app/chung-tu-tncn/View.tsx](../../../src/app/chung-tu-tncn/View.tsx) |
| `R-CT-005` | Xem PDF chứng từ | previewType=pdf và view có has_pdf_don_vi hoặc has_pdf. | Dùng URL PDF, ưu tiên nguồn don_vi nếu có; còn lại dùng HTML. | [app/chung-tu-tncn/View.tsx](../../../src/app/chung-tu-tncn/View.tsx) |
| `R-CT-006` | Cập nhật PDF chứng từ — chọn tệp | Không có file đầu tiên. | Báo Vui lòng chọn file PDF và reject trước upload. | [app/chung-tu-tncn/View.tsx](../../../src/app/chung-tu-tncn/View.tsx) |
| `R-CT-007` | Cập nhật PDF chứng từ — loại tệp | Chấp nhận MIME application/pdf hoặc tên tệp kết thúc .pdf không phân biệt hoa thường. | Không đạt cả hai thì reject; khác handler cập nhật PDF hóa đơn chỉ kiểm tra MIME. | [app/chung-tu-tncn/View.tsx](../../../src/app/chung-tu-tncn/View.tsx) |
| `R-CT-008` | Cập nhật PDF chứng từ — dung lượng | file.size lớn hơn 5*1024*1024 byte. | Chặn upload; bằng giới hạn không bị chặn bởi điều kiện > này. | [app/chung-tu-tncn/View.tsx](../../../src/app/chung-tu-tncn/View.tsx) |
| `R-CT-009` | Đồng bộ chứng từ — ngày bắt đầu | minDate có giá trị và một mốc nhỏ hơn ngày đó. | Chặn; validateSyncDates còn kiểm tra thứ tự, ngày tương lai và token. | [app/chung-tu-tncn/DialogSyncChungTuNow.tsx](../../../src/app/chung-tu-tncn/DialogSyncChungTuNow.tsx) |
| `R-CT-010` | Đồng bộ chứng từ — khoảng ngày | Từ ngày sau đến ngày, ngày sau hôm nay, hoặc chênh lệch hai mốc >30 ngày. | Chặn từng trường hợp; thông báo khoảng tối đa 31 ngày. | [app/chung-tu-tncn/DialogSyncChungTuNow.tsx](../../../src/app/chung-tu-tncn/DialogSyncChungTuNow.tsx) |
| `R-CT-011` | Đồng bộ chứng từ — token | Tài khoản hiện tại không có token. | Chặn yêu cầu đăng nhập trước đồng bộ. | [app/chung-tu-tncn/DialogSyncChungTuNow.tsx](../../../src/app/chung-tu-tncn/DialogSyncChungTuNow.tsx) |
| `R-CT-012` | Đồng bộ chứng từ — cấu hình | account.sync_chung_tu.sync không bằng true. | Chặn bằng SYNC_CHUNG_TU_DISABLED_MESSAGE; không chỉ dựa vào việc tài khoản có token. | [app/chung-tu-tncn/DialogSyncChungTuNow.tsx](../../../src/app/chung-tu-tncn/DialogSyncChungTuNow.tsx) |
| `R-CT-013` | Đồng bộ danh sách — chia khoảng | MANUAL_CHUNK_DAYS=7; MANUAL_MAX_SPAN_DAYS=31. | Helper chia khoảng lấy danh sách; không dùng kích thước chunk hóa đơn thay thế. | [app/chung-tu-tncn/chung-tu-manual-crawl.ts](../../../src/app/chung-tu-tncn/chung-tu-manual-crawl.ts) |
| `R-CT-014` | Poll phiên — kết thúc | status_code thuộc SUCCESS, ERROR, LIMIT, TOKEN_EXPIRED. | Helper nhận diện terminal; PENDING không thuộc tập terminal. Khi expectTerminal=false còn có nhánh trả PENDING không có state cho bước tiếp. | [app/chung-tu-tncn/chung-tu-manual-crawl.ts](../../../src/app/chung-tu-tncn/chung-tu-manual-crawl.ts) |
| `R-CT-015` | Chọn tải nhiều chứng từ | Không chọn dòng hoặc số chọn lớn hơn MAX_BULK=100. | Chặn trước thao tác; 100 dòng không vượt điều kiện >100. | [app/chung-tu-tncn/List.tsx](../../../src/app/chung-tu-tncn/List.tsx) |
| `R-CT-016` | Tải nhiều PDF — đủ dữ liệu | Handler chia nhóm bằng Boolean(item.assets.detail.done). | Có nhóm thiếu thì mở cửa sổ xử lý chi tiết; không dùng nhãn Đã có PDF thay cho điều kiện này. | [app/chung-tu-tncn/List.tsx](../../../src/app/chung-tu-tncn/List.tsx) |
| `R-CT-017` | Xem XML — thiếu XML | Chưa có XML theo hasStoredXml. | viewXml gọi handler tải XML để đồng bộ/lưu, không mở tab giống nhánh đã có XML. | [app/chung-tu-tncn/List.tsx](../../../src/app/chung-tu-tncn/List.tsx) |
| `R-CT-018` | Xem XML — browser chặn tab | window.open trả giá trị falsy. | Thu hồi object URL, báo cho phép popup; tab mở thành công thì hẹn thu hồi URL sau 60 giây. | [app/chung-tu-tncn/List.tsx](../../../src/app/chung-tu-tncn/List.tsx) |
| `R-CT-019` | Trạng thái chứng từ thiếu/lạ | resolveChungTuTrangThai không nhận diện giá trị hoặc giá trị rỗng. | Fallback mã moi, nhãn Chứng từ mới; đây là fallback FE, không phải xác nhận bản ghi thực sự mới. | [app/chung-tu-tncn/constants.ts](../../../src/app/chung-tu-tncn/constants.ts) |
| `R-CT-020` | Lọc trạng thái hủy | Label map có huy/6 nhưng TRANG_THAI_CT_OPTIONS không có lựa chọn Hủy. | Không tự thêm lựa chọn Hủy vào dropdown khi mô tả hiện trạng. | [app/chung-tu-tncn/constants.ts](../../../src/app/chung-tu-tncn/constants.ts) |

## Thứ tự đọc trạng thái chứng từ

`trang_thai ?? header.tthai ?? detail.tthai ?? null`; đây là nullish fallback, không phải chọn trường đầu tiên có nhãn hợp lệ. Nếu trang_thai là chuỗi rỗng hoặc mã lạ thì helper trả mới, không thử chuyển sang trường header/detail.

Helper chấp nhận mã chuỗi đã trim/lowercase hoặc mã số ánh xạ 1–6. CSS được tạo dạng tthai-N. Các nhãn và bộ lọc tài sản ở mục 4–5 của [danh mục trạng thái](10-danh-muc-trang-thai.md).

## Các mốc chờ khai báo trong helper

| Hằng số | Giá trị trong source | Phạm vi |
|---|---|---|
| LIST_CRAWL_TIMEOUT_MS | 12 phút. | Mặc định timeout của helper poll phiên khi không có override. |
| LIST_CHUNK_POLL_TIMEOUT_MS | 10 phút. | Timeout khai báo cho poll chunk danh sách. |
| SESSION_POLL_INTERVAL_MS | 3000 ms. | Khoảng polling phiên mặc định. |
| DETAIL_CRAWL_TIMEOUT_PER_ITEM_MS | 60000 ms. | Timeout khai báo cho chờ chi tiết từng chứng từ. |
| XML_CRAWL_TIMEOUT_PER_ITEM_MS | 60000 ms. | Timeout khai báo cho chờ XML từng chứng từ. |
| XML_BATCH_GAP_MS | 2000 ms. | Khoảng cách khai báo khi tải nhiều XML. |
| XML_BATCH_DOWNLOAD_WAIT_MS | 90000 ms. | Giới hạn chờ khai báo cho tải nhiều XML. |

Căn cứ: [chung-tu-manual-crawl.ts](../../../src/app/chung-tu-tncn/chung-tu-manual-crawl.ts). Thời gian trên là cấu hình chờ của FE/helper, không phải cam kết thời gian xử lý backend; caller có thể truyền override tại những hàm cho phép.
