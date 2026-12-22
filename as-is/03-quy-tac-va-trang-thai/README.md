# AS-IS — Quy tắc và trạng thái

Thuộc phần **3. Quy tắc và trạng thái** trong [tasks.md](../../tasks.md). Tham chiếu [phạm vi hệ thống](../01-pham-vi-he-thong.md) và [luồng nghiệp vụ](../02-luong-nghiep-vu/README.md).

<!-- Dùng mã riêng cho từng quy tắc để tách Xem, In và Cập nhật PDF dù tài liệu luồng hiện tại còn gộp các thao tác; không dùng một enum để đại diện cả nghiệp vụ, tác vụ đồng bộ và UI. -->

**Phạm vi bằng chứng:** đối chiếu source frontend ngày **05/11/2026**. Các bảng ghi điều kiện và hành vi trong FE; chưa kiểm thử browser/API hoặc xác nhận production. Quyền menu/router không thay cho kiểm tra quyền backend; tên trạng thái FE không tự xác nhận hiệu lực pháp lý hay kết quả xử lý ở hệ thống nguồn.

Mỗi quy tắc có mã riêng, tên chức năng, điều kiện, phản ứng cho phép/chặn/xử lý và liên kết source. Các tính năng **Xem hóa đơn**, **In hóa đơn**, **Cập nhật PDF hóa đơn** được tách thành các dòng riêng. Phần chuyển trạng thái chỉ ghi những chuyển đổi có nhánh FE, không suy từ thứ tự dropdown thành quy trình backend.

## Danh mục tài liệu quy tắc

| Tài liệu | Mã quy tắc | Số quy tắc |
|---|---|---|
| [Phân quyền FE và phiên ứng dụng](01-phan-quyen-va-phien.md) | `R-AUTH-001` → `R-AUTH-015` | 15 |
| [Quy tắc tài khoản CQT và kết nối](02-tai-khoan-cqt.md) | `R-ACC-001` → `R-ACC-016` | 16 |
| [Quy tắc hóa đơn — xem, in, PDF và XML](03-hoa-don.md) | `R-INV-001` → `R-INV-025` | 25 |
| [Quy tắc đồng bộ hóa đơn và tải nhiều file](04-dong-bo-va-tai-hang-loat.md) | `R-SYNC-001` → `R-SYNC-016` | 16 |
| [Quy tắc và trạng thái chứng từ TNCN](05-chung-tu-tncn.md) | `R-CT-001` → `R-CT-020` | 20 |
| [Quy tắc tờ khai và giấy nộp tiền](06-thue-dien-tu.md) | `R-TAX-001` → `R-TAX-024` | 24 |
| [Quy tắc danh mục và tra cứu định danh](07-danh-muc-va-tra-cuu.md) | `R-CAT-001` → `R-CAT-019` | 19 |
| [Quy tắc báo cáo, kết xuất và tờ khai 01/GTGT](08-bao-cao-va-ke-toan.md) | `R-RPT-001` → `R-RPT-018` | 18 |
| [Quy tắc hộp thư, tài khoản và quản trị](09-email-tai-khoan-va-quan-tri.md) | `R-OPS-001` → `R-OPS-021` | 21 |
| [Quy tắc phân loại phản hồi, lỗi và pending](11-ma-loi-va-phan-hoi.md) | `R-API-001` → `R-API-011` | 11 |

## Mapping nhóm trạng thái

| Nhóm | Trường / phạm vi | Danh mục mã và nhãn | Quy tắc xử lý |
|---|---|---|---|
| Trạng thái nghiệp vụ hóa đơn | `tthai` | [6 giá trị/điều kiện](10-danh-muc-trang-thai.md#state-01) | [03-hoa-don.md](03-hoa-don.md) |
| Trạng thái xử lý hóa đơn | `ttxly` | [9 giá trị/điều kiện](10-danh-muc-trang-thai.md#state-02) | [03-hoa-don.md](03-hoa-don.md) |
| Kết quả kiểm tra hóa đơn | `warning.status` | [2 giá trị/điều kiện](10-danh-muc-trang-thai.md#state-03) | [03-hoa-don.md](03-hoa-don.md) |
| Trạng thái chứng từ TNCN | `trang_thai / header.tthai / detail.tthai` | [6 giá trị/điều kiện](10-danh-muc-trang-thai.md#state-04) | [05-chung-tu-tncn.md](05-chung-tu-tncn.md) |
| Trạng thái tài sản chứng từ | `assets.*.done qua form ket_qua_kiem_tra` | [4 giá trị/điều kiện](10-danh-muc-trang-thai.md#state-05) | [05-chung-tu-tncn.md](05-chung-tu-tncn.md) |
| Trạng thái hồ sơ ETAX | `Status/status` | [3 giá trị/điều kiện](10-danh-muc-trang-thai.md#state-06) | [06-thue-dien-tu.md](06-thue-dien-tu.md) |
| Trạng thái hồ sơ DVC | `Status/status` | [3 giá trị/điều kiện](10-danh-muc-trang-thai.md#state-07) | [06-thue-dien-tu.md](06-thue-dien-tu.md) |
| Trạng thái giấy nộp tiền | `Status/status` | [19 giá trị/điều kiện](10-danh-muc-trang-thai.md#state-08) | [06-thue-dien-tu.md](06-thue-dien-tu.md) |
| Kết quả tác vụ crawl | `statusCrawl` | [3 giá trị/điều kiện](10-danh-muc-trang-thai.md#state-09) | [06-thue-dien-tu.md](06-thue-dien-tu.md) |
| Trạng thái lịch sử/phiên | `status_code` | [5 giá trị/điều kiện](10-danh-muc-trang-thai.md#state-10) | [04-dong-bo-va-tai-hang-loat.md](04-dong-bo-va-tai-hang-loat.md) |
| Trạng thái kết nối suy từ metadata | `getExternalAccountStatusTone` | [3 giá trị/điều kiện](10-danh-muc-trang-thai.md#state-11) | [02-tai-khoan-cqt.md](02-tai-khoan-cqt.md) |
| Mã kiểm tra license khai báo tại FE | `LICENSE_CODE` | [5 giá trị/điều kiện](10-danh-muc-trang-thai.md#state-12) | [04-dong-bo-va-tai-hang-loat.md](04-dong-bo-va-tai-hang-loat.md) |
| Tình trạng người nộp thuế | `tax_code.tthai / msttthaiMap` | [9 giá trị/điều kiện](10-danh-muc-trang-thai.md#state-13) | [07-danh-muc-va-tra-cuu.md](07-danh-muc-va-tra-cuu.md) |
| Tiến trình chunk UI | `ExcelSyncOutcome.status / ChungTuListChunkOutcome.status` | [4 giá trị/điều kiện](10-danh-muc-trang-thai.md#state-14) | [04-dong-bo-va-tai-hang-loat.md](04-dong-bo-va-tai-hang-loat.md) |
| Kết quả từng dòng đồng bộ hóa đơn | `ManualSyncStatus.status` | [4 giá trị/điều kiện](10-danh-muc-trang-thai.md#state-15) | [04-dong-bo-va-tai-hang-loat.md](04-dong-bo-va-tai-hang-loat.md) |
| Kết quả dòng tải nhiều | `ItemStatus.status` | [6 giá trị/điều kiện](10-danh-muc-trang-thai.md#state-16) | [04-dong-bo-va-tai-hang-loat.md](04-dong-bo-va-tai-hang-loat.md) |
| Tải thông báo tờ khai | `NoticeLoadStatus` | [4 giá trị/điều kiện](10-danh-muc-trang-thai.md#state-17) | [06-thue-dien-tu.md](06-thue-dien-tu.md) |
| Pha điều khiển đồng bộ | `syncPhase` | [3 giá trị/điều kiện](10-danh-muc-trang-thai.md#state-18) | [06-thue-dien-tu.md](06-thue-dien-tu.md) |
| Phân loại phản hồi tải XML | `XmlDownloadFeedbackKind` | [6 giá trị/điều kiện](10-danh-muc-trang-thai.md#state-19) | [11-ma-loi-va-phan-hoi.md](11-ma-loi-va-phan-hoi.md) |
| Code phản hồi mTax | `MtaxErrorCode / payload.code` | [34 giá trị/điều kiện](10-danh-muc-trang-thai.md#state-20) | [11-ma-loi-va-phan-hoi.md](11-ma-loi-va-phan-hoi.md) |
| Tiếp nhận thông báo sai sót | `tbss.kqtnhan với tbss.ttxly` | [3 giá trị/điều kiện](10-danh-muc-trang-thai.md#state-21) | [03-hoa-don.md](03-hoa-don.md) |

## Các lớp thông tin được phân biệt

| Lớp | Ví dụ | Cách đọc |
|---|---|---|
| Trạng thái bản ghi nghiệp vụ | tthai, ttxly, trạng thái hồ sơ thuế. | Nhãn/lọc theo field; không tự suy rằng FE cho chuyển thủ công. |
| Trạng thái tác vụ/phiên | statusCrawl, status_code. | Quyết định còn chờ, kết thúc hoặc lỗi theo handler của tác vụ. |
| Trạng thái giao diện | syncPhase, ItemStatus, NoticeLoadStatus. | Điều khiển loading, nút, dòng kết quả; có thể reset khi đóng. |
| Trạng thái tài sản | assets.xml.done, assets.pdf.done, assets.detail.done. | Có/thiếu tài liệu hoặc dữ liệu chi tiết, khác trạng thái pháp lý. |
| Code phản hồi | MtaxErrorCode, LICENSE_CODE. | Chỉ giải nghĩa theo map/nhánh FE có căn cứ; không bổ sung ý nghĩa cho code vắng hoặc chưa được xử lý. |

## Những phần cần xác nhận ngoài source FE

| Nội dung | Bằng chứng cần bổ sung |
|---|---|
| Quyền API và phạm vi dữ liệu từng vai trò. | Authorization backend và kiểm thử tài khoản thực tế. |
| Mã ngoài map, nhãn cấu hình động và ý nghĩa nghiệp vụ phía nguồn. | Contract API, dữ liệu trả về và chủ nghiệp vụ. |
| Chuyển trạng thái hóa đơn/chứng từ/hồ sơ tại CQT. | Quy tắc của hệ thống nguồn và kết quả đối chiếu; không đủ từ dropdown FE. |
| Hủy, timeout, retry và thành công một phần. | Job/server thực tế, dữ liệu/file sau tác vụ và kiểm thử API/browser. |
| Giới hạn widget có được server kiểm tra lại hay không. | Validation backend; giới hạn UI không tự chứng minh ràng buộc server. |

Tài liệu trạng thái cũ [04-11-2026-danh-sach-trang-thai-va-y-nghia.md](../../04-11-2026-danh-sach-trang-thai-va-y-nghia.md) được dùng để đối chiếu danh mục; các quy tắc bổ sung ở đây có liên kết source cụ thể. Những nội dung ngoài phạm vi bằng chứng được ghi như câu hỏi cần xác nhận, không bổ sung thành business rule.
