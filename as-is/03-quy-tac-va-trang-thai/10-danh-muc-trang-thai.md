# Danh mục trạng thái và mã phản hồi FE

[Danh mục quy tắc và trạng thái](README.md)

<!-- Tách từng field và tác vụ vì cùng một mã số hoặc chuỗi success/pending không có cùng ý nghĩa giữa các nghiệp vụ. -->

Các giá trị dưới đây được đối chiếu với enum, map và nhánh xử lý FE. Cột nhãn/nhận diện có cả nhãn hiển thị và tên nhánh code; không tự gán ý nghĩa pháp lý hoặc chuyển trạng thái backend. `Tất cả` là lựa chọn bỏ lọc, không phải trạng thái bản ghi.

<a id="state-01"></a>

## 1. Trạng thái nghiệp vụ hóa đơn

**Trường / phạm vi:** `tthai`.

Map tthais/m_tthais dùng cho nhãn và bộ lọc; không định nghĩa chuỗi chuyển trạng thái pháp lý.

**Quy tắc liên quan:** [03-hoa-don.md](03-hoa-don.md).

| Mã / điều kiện | Nhãn / nhận diện trong FE |
|---|---|
| 1 | Hóa đơn mới |
| 2 | Hóa đơn thay thế |
| 3 | Hóa đơn điều chỉnh |
| 4 | Hóa đơn đã bị thay thế |
| 5 | Hóa đơn đã bị điều chỉnh |
| 6 | Hóa đơn đã bị hủy |

**Căn cứ source:** [app/hoa-don/InvoicesService.ts](../../../src/app/hoa-don/InvoicesService.ts).

<a id="state-02"></a>

## 2. Trạng thái xử lý hóa đơn

**Trường / phạm vi:** `ttxly`.

Bộ mã khác tthai. Mã 6 có nhãn đã nhận không mã; không tự đồng nhất mọi mã 6 với bảng tổng hợp.

**Quy tắc liên quan:** [03-hoa-don.md](03-hoa-don.md).

| Mã / điều kiện | Nhãn / nhận diện trong FE |
|---|---|
| 0 | Tổng cục Thuế đã nhận |
| 1 | Đang tiến hành kiểm tra điều kiện cấp mã |
| 2 | CQT từ chối hóa đơn theo từng lần phát sinh |
| 3 | Hóa đơn đủ điều kiện cấp mã |
| 4 | Hóa đơn không đủ điều kiện cấp mã |
| 5 | Đã cấp mã hóa đơn |
| 6 | Tổng cục thuế đã nhận không mã |
| 7 | Đã kiểm tra định kỳ HĐĐT không có mã |
| 8 | Tổng cục thuế đã nhận hóa đơn có mã khởi tạo từ máy tính tiền |

**Căn cứ source:** [app/hoa-don/InvoicesService.ts](../../../src/app/hoa-don/InvoicesService.ts), [app/bao-cao/bang-ke-pmkt/index.tsx](../../../src/app/bao-cao/bang-ke-pmkt/index.tsx).

<a id="state-03"></a>

## 3. Kết quả kiểm tra hóa đơn

**Trường / phạm vi:** `warning.status`.

Hai nhãn dùng cho hiển thị/lọc; source danh mục không định nghĩa đầy đủ thuật toán backend xác định hợp lệ.

**Quy tắc liên quan:** [03-hoa-don.md](03-hoa-don.md).

| Mã / điều kiện | Nhãn / nhận diện trong FE |
|---|---|
| 'Cảnh báo' | Cảnh báo |
| 'Hợp lệ' | Hợp lệ |

**Căn cứ source:** [app/hoa-don/InvoicesService.ts](../../../src/app/hoa-don/InvoicesService.ts).

<a id="state-04"></a>

## 4. Trạng thái chứng từ TNCN

**Trường / phạm vi:** `trang_thai / header.tthai / detail.tthai`.

Helper chuẩn hóa mã chuỗi/số; thiếu hoặc mã lạ fallback moi. Nhãn Hủy có trong map nhưng không ở dropdown lọc hiện tại.

**Quy tắc liên quan:** [05-chung-tu-tncn.md](05-chung-tu-tncn.md).

| Mã / điều kiện | Nhãn / nhận diện trong FE |
|---|---|
| moi / 1 | Chứng từ mới |
| thay_the / 2 | Chứng từ thay thế |
| dieu_chinh / 3 | Chứng từ điều chỉnh |
| bi_thay_the / 4 | Chứng từ bị thay thế |
| bi_dieu_chinh / 5 | Chứng từ bị điều chỉnh |
| huy / 6 | Chứng từ hủy |

**Căn cứ source:** [app/chung-tu-tncn/constants.ts](../../../src/app/chung-tu-tncn/constants.ts).

<a id="state-05"></a>

## 5. Trạng thái tài sản chứng từ

**Trường / phạm vi:** `assets.*.done qua form ket_qua_kiem_tra`.

Đây là lựa chọn lọc XML/PDF/chi tiết; xml_pending nghĩa lọc chưa có XML, không chứng minh có job đang chạy.

**Quy tắc liên quan:** [05-chung-tu-tncn.md](05-chung-tu-tncn.md).

| Mã / điều kiện | Nhãn / nhận diện trong FE |
|---|---|
| xml_done | Đã có XML |
| xml_pending | Chưa có XML |
| pdf_done | Đã có PDF |
| detail_done | Đã có chi tiết |

**Căn cứ source:** [app/chung-tu-tncn/constants.ts](../../../src/app/chung-tu-tncn/constants.ts).

<a id="state-06"></a>

## 6. Trạng thái hồ sơ ETAX

**Trường / phạm vi:** `Status/status`.

Giá trị bộ lọc là chuỗi thông báo. Không coi ba lựa chọn này là toàn bộ trạng thái cổng thuế có thể phát sinh.

**Quy tắc liên quan:** [06-thue-dien-tu.md](06-thue-dien-tu.md).

| Mã / điều kiện | Nhãn / nhận diện trong FE |
|---|---|
| 'Cơ quan thuế chấp nhận hồ sơ khai thuế điện tử của NNT' | Cơ quan thuế chấp nhận hồ sơ khai thuế điện tử của NNT |
| 'Chấp nhận việc nộp HSKT điện tử' | Chấp nhận việc nộp HSKT điện tử |
| 'Không chấp nhận việc nộp HSKT điện tử' | Không chấp nhận việc nộp HSKT điện tử |

**Căn cứ source:** [app/to-khai-thue/List.tsx](../../../src/app/to-khai-thue/List.tsx).

<a id="state-07"></a>

## 7. Trạng thái hồ sơ DVC

**Trường / phạm vi:** `Status/status`.

Giá trị bộ lọc là chuỗi; không suy thứ tự chuyển trạng thái từ thứ tự option.

**Quy tắc liên quan:** [06-thue-dien-tu.md](06-thue-dien-tu.md).

| Mã / điều kiện | Nhãn / nhận diện trong FE |
|---|---|
| 'Đã chấp nhận' | Đã chấp nhận |
| 'Không chấp nhận' | Không chấp nhận |
| 'Không tiếp nhận' | Không tiếp nhận |

**Căn cứ source:** [app/to-khai-thue/List.tsx](../../../src/app/to-khai-thue/List.tsx).

<a id="state-08"></a>

## 8. Trạng thái giấy nộp tiền

**Trường / phạm vi:** `Status/status`.

Giữ nguyên mã chuỗi trong typeOptions, kể cả ký tự Ð/Đ. Không suy kết quả thanh toán từ các nhãn trước Nộp thuế thành công.

**Quy tắc liên quan:** [06-thue-dien-tu.md](06-thue-dien-tu.md).

| Mã / điều kiện | Nhãn / nhận diện trong FE |
|---|---|
| 'Đã xóa' | Đã xóa |
| 'Đã lập GNT' | Đã lập GNT |
| 'Đã trình ký' | Đã trình ký |
| 'Ðã phê duyệt' | Ðã phê duyệt |
| 'Bị từ chối phê duyệt' | Bị từ chối phê duyệt |
| 'Chờ phê duyệt' | Chờ phê duyệt |
| 'Ðã gửi GNT' | Ðã gửi GNT |
| 'Lỗi chữ ký số NNT' | Lỗi chữ ký số NNT |
| 'Lỗi chữ ký số TCT' | Lỗi chữ ký số TCT |
| 'Lỗi đăng ký sử dụng dịch vụ' | Lỗi đăng ký sử dụng dịch vụ |
| 'Lỗi sai cấu trúc chứng từ' | Lỗi sai cấu trúc chứng từ |
| 'Quá giờ COT, chuyển xử lý sang ngày làm việc tiếp theo' | Quá giờ COT, chuyển xử lý sang ngày làm việc tiếp theo |
| 'Lỗi GD không thành công do không đủ số dư' | Lỗi GD không thành công do không đủ số dư |
| 'Lỗi GD không thành công do không tìm thấy thông tin KBNN' | Lỗi GD không thành công do không tìm thấy thông tin KBNN |
| 'Nộp thuế thành công' | Nộp thuế thành công |
| 'Lỗi chữ ký số NHTM' | Lỗi chữ ký số NHTM |
| 'Xử lý chứng từ không thành công tại Ngân hàng' | Xử lý chứng từ không thành công tại Ngân hàng |
| 'Hoàn trả giấy nộp tiền' | Hoàn trả giấy nộp tiền |
| 'GNT đã gửi đến ngân hàng. Trong 15 phút NNT không nhận được thông báo, NNT liên hệ với ngân hàng' | GNT đã gửi đến ngân hàng. Trong 15 phút NNT không nhận được thông báo, NNT liên hệ với ngân hàng |

**Căn cứ source:** [app/giay-nop-tien/List.tsx](../../../src/app/giay-nop-tien/List.tsx).

<a id="state-09"></a>

## 9. Kết quả tác vụ crawl

**Trường / phạm vi:** `statusCrawl`.

Handler 1 tiếp tục chờ, 2 lỗi, 3 hoàn tất/reload theo tác vụ. Hết lượt FE không khẳng định server đã hủy.

**Quy tắc liên quan:** [06-thue-dien-tu.md](06-thue-dien-tu.md).

| Mã / điều kiện | Nhãn / nhận diện trong FE |
|---|---|
| 1 | Đang xử lý |
| 2 | Lỗi |
| 3 | Thành công |

**Căn cứ source:** [app/to-khai-thue/Crup.tsx](../../../src/app/to-khai-thue/Crup.tsx), [app/giay-nop-tien/Crup.tsx](../../../src/app/giay-nop-tien/Crup.tsx).

<a id="state-10"></a>

## 10. Trạng thái lịch sử/phiên

**Trường / phạm vi:** `status_code`.

Ưu tiên code có mapping; fallback row.status nếu không nhận diện. Badge gộp ERROR/LIMIT/TOKEN_EXPIRED thành Lỗi.

**Quy tắc liên quan:** [04-dong-bo-va-tai-hang-loat.md](04-dong-bo-va-tai-hang-loat.md).

| Mã / điều kiện | Nhãn / nhận diện trong FE |
|---|---|
| PENDING | Đang tải |
| SUCCESS | Thành công |
| ERROR | Tải lỗi |
| LIMIT | Quá giới hạn |
| TOKEN_EXPIRED | Tải lỗi |

**Căn cứ source:** [app/tai-khoan-thue/constants.ts](../../../src/app/tai-khoan-thue/constants.ts), [app/chung-tu-tncn/chung-tu-manual-crawl.ts](../../../src/app/chung-tu-tncn/chung-tu-manual-crawl.ts).

<a id="state-11"></a>

## 11. Trạng thái kết nối suy từ metadata

**Trường / phạm vi:** `getExternalAccountStatusTone`.

Không phải enum status API độc lập. Xét hết hạn mật khẩu trước, rồi token/flag connected, cuối cùng chưa kết nối.

**Quy tắc liên quan:** [02-tai-khoan-cqt.md](02-tai-khoan-cqt.md).

| Mã / điều kiện | Nhãn / nhận diện trong FE |
|---|---|
| _passwordExpired hoặc điều kiện token/password_expire/auto_login | Mật khẩu hết hạn |
| _isConnected=true hoặc có token | Đã kết nối |
| Không có item hoặc không thỏa điều kiện trên | Chưa kết nối |

**Căn cứ source:** [app/tai-khoan-thue/account-display.ts](../../../src/app/tai-khoan-thue/account-display.ts).

<a id="state-12"></a>

## 12. Mã kiểm tra license khai báo tại FE

**Trường / phạm vi:** `LICENSE_CODE`.

Mã 0,2,3,4,5 được khai báo; không có mã 1 trong constant đã đọc. Việc khai báo không chứng minh mọi endpoint đều kiểm tra license.

**Quy tắc liên quan:** [04-dong-bo-va-tai-hang-loat.md](04-dong-bo-va-tai-hang-loat.md).

| Mã / điều kiện | Nhãn / nhận diện trong FE |
|---|---|
| 0 | OK |
| 2 | QUOTA_EXCEEDED |
| 3 | EXPIRED |
| 4 | NOT_REGISTERED |
| 5 | ERROR |

**Căn cứ source:** [app/tai-khoan-thue/constants.ts](../../../src/app/tai-khoan-thue/constants.ts).

<a id="state-13"></a>

## 13. Tình trạng người nộp thuế

**Trường / phạm vi:** `tax_code.tthai / msttthaiMap`.

Giữ số 0 đầu trong mã chuỗi; map không có 08. Nhãn cấu hình động từ API cần được đọc riêng nếu có.

**Quy tắc liên quan:** [07-danh-muc-va-tra-cuu.md](07-danh-muc-va-tra-cuu.md).

| Mã / điều kiện | Nhãn / nhận diện trong FE |
|---|---|
| 00 | NNT đang hoạt động (đã được cấp GCN ĐKT) |
| 01 | NNT ngừng hoạt động và đã đóng MST |
| 02 | NNT đã chuyển cơ quan thuế quản lý |
| 03 | NNT ngừng hoạt động nhưng chưa hoàn thành thủ tục đóng MST |
| 04 | NNT đang hoạt động (được cấp thông báo MST) |
| 05 | NNT tạm nghỉ kinh doanh có thời hạn |
| 06 | NNT không hoạt động tại địa chỉ đã đăng ký |
| 07 | NNT chờ làm thủ tục phá sản |
| 09 | NNT chờ xác minh tình trạng hoạt động tại địa chỉ đã đăng ký |

**Căn cứ source:** [service/TaxCodeService.ts](../../../src/service/TaxCodeService.ts).

<a id="state-14"></a>

## 14. Tiến trình chunk UI

**Trường / phạm vi:** `ExcelSyncOutcome.status / ChungTuListChunkOutcome.status`.

State theo khoảng ngày ở FE, khác trạng thái phiên status_code.

**Quy tắc liên quan:** [04-dong-bo-va-tai-hang-loat.md](04-dong-bo-va-tai-hang-loat.md).

| Mã / điều kiện | Nhãn / nhận diện trong FE |
|---|---|
| pending | Chờ xử lý |
| processing | Đang xử lý |
| success | Thành công |
| error | Lỗi |

**Căn cứ source:** [app/tai-khoan-thue/DialogSyncInvoiceNow.tsx](../../../src/app/tai-khoan-thue/DialogSyncInvoiceNow.tsx), [app/chung-tu-tncn/chung-tu-manual-crawl.ts](../../../src/app/chung-tu-tncn/chung-tu-manual-crawl.ts).

<a id="state-15"></a>

## 15. Kết quả từng dòng đồng bộ hóa đơn

**Trường / phạm vi:** `ManualSyncStatus.status`.

State của row nhẹ theo id. retrying là thao tác tải lại, không phải statusCrawl API.

**Quy tắc liên quan:** [04-dong-bo-va-tai-hang-loat.md](04-dong-bo-va-tai-hang-loat.md).

| Mã / điều kiện | Nhãn / nhận diện trong FE |
|---|---|
| pending | Đang chờ/xử lý |
| success | Thành công |
| error | Lỗi / Tải lại |
| retrying | Đang tải lại |

**Căn cứ source:** [app/hoa-don/manual-sync-row.ts](../../../src/app/hoa-don/manual-sync-row.ts), [app/tai-khoan-thue/DialogSyncInvoiceNow.tsx](../../../src/app/tai-khoan-thue/DialogSyncInvoiceNow.tsx).

<a id="state-16"></a>

## 16. Kết quả dòng tải nhiều

**Trường / phạm vi:** `ItemStatus.status`.

success/error/no_xml đã chốt không bị callback cancelled ghi đè; dòng error hoặc cancelled có thể được chọn đồng bộ lại theo bộ lọc startSync.

**Quy tắc liên quan:** [04-dong-bo-va-tai-hang-loat.md](04-dong-bo-va-tai-hang-loat.md).

| Mã / điều kiện | Nhãn / nhận diện trong FE |
|---|---|
| pending | Spinner khi đang sync |
| syncing | Spinner khi đang sync |
| success | Thành công |
| error | Có lỗi |
| cancelled | Bị hủy |
| no_xml | Không có XML |

**Căn cứ source:** [app/shared/components/SharedBulkDownloadDialog.tsx](../../../src/app/shared/components/SharedBulkDownloadDialog.tsx).

<a id="state-17"></a>

## 17. Tải thông báo tờ khai

**Trường / phạm vi:** `NoticeLoadStatus`.

State của cửa sổ: danh sách rỗng vẫn có thể success; khác trạng thái hồ sơ tại cổng thuế.

**Quy tắc liên quan:** [06-thue-dien-tu.md](06-thue-dien-tu.md).

| Mã / điều kiện | Nhãn / nhận diện trong FE |
|---|---|
| idle | Chưa tải/reset |
| loading | Đang tải thông báo từ Cơ quan thuế... |
| success | Danh sách hoặc “Không có thông báo” |
| error | Thông báo lỗi |

**Căn cứ source:** [app/to-khai-thue/List.tsx](../../../src/app/to-khai-thue/List.tsx).

<a id="state-18"></a>

## 18. Pha điều khiển đồng bộ

**Trường / phạm vi:** `syncPhase`.

idle có thể là chưa chạy, đã xong, đã lỗi hoặc đóng; không đồng nghĩa thành công.

**Quy tắc liên quan:** [06-thue-dien-tu.md](06-thue-dien-tu.md).

| Mã / điều kiện | Nhãn / nhận diện trong FE |
|---|---|
| idle | Không ở pha đang đồng bộ |
| declaration | Pha đồng bộ tờ khai |
| payment | Pha đồng bộ giấy nộp tiền |

**Căn cứ source:** [app/to-khai-thue/Crup.tsx](../../../src/app/to-khai-thue/Crup.tsx), [app/giay-nop-tien/Crup.tsx](../../../src/app/giay-nop-tien/Crup.tsx).

<a id="state-19"></a>

## 19. Phân loại phản hồi tải XML

**Trường / phạm vi:** `XmlDownloadFeedbackKind`.

Helper ưu tiên code rồi message. Type có success nhưng classifyXmlDownload không có nhánh trả success; caller xử lý file riêng.

**Quy tắc liên quan:** [11-ma-loi-va-phan-hoi.md](11-ma-loi-va-phan-hoi.md).

| Mã / điều kiện | Nhãn / nhận diện trong FE |
|---|---|
| success | Nhóm thành công trong type |
| not_downloadable | Tờ khai không có XML trên Cơ quan thuế |
| session_busy | Đang đồng bộ / phiên bận |
| session_expired | Phiên hết hạn/chưa sẵn sàng |
| pending | Đang tải/chưa hoàn tất |
| error | Lỗi hoặc fallback |

**Căn cứ source:** [service/apiError.ts](../../../src/service/apiError.ts).

<a id="state-20"></a>

## 20. Code phản hồi mTax

**Trường / phạm vi:** `MtaxErrorCode / payload.code`.

Bảng dưới giữ tên constant. Chỉ các code được helper xử lý mới có mapping nêu ở tài liệu phản hồi; không giải nghĩa mọi tên code như trạng thái workflow.

**Quy tắc liên quan:** [11-ma-loi-va-phan-hoi.md](11-ma-loi-va-phan-hoi.md).

| Mã / điều kiện | Nhãn / nhận diện trong FE |
|---|---|
| CRAWL_DISABLED | CrawlDisabled |
| VALIDATION_USER_ID_REQUIRED | ValidationUserIdRequired |
| ACCOUNT_NOT_FOUND | AccountNotFound |
| CONFIG_CATEGORY_NOT_READY | ConfigCategoryNotReady |
| CRAWL_PENDING | CrawlPending |
| XML_PENDING | XmlPending |
| NOTICE_PENDING | NoticePending |
| CRAWL_SESSION_BUSY | CrawlSessionBusy |
| PAYMENT_CRAWL_BUSY | PaymentCrawlBusy |
| CRAWL_SESSION_EXPIRED | CrawlSessionExpired |
| CRAWL_STALE_JOB | CrawlStaleJob |
| XML_NOT_AVAILABLE | XmlNotAvailable |
| CRAWL_GENERIC_FAILED | CrawlGenericFailed |
| CRAWL_CAPTCHA_INVALID | CrawlCaptchaInvalid |
| CRAWL_LOGIN_FAILED | CrawlLoginFailed |
| CRAWL_DETAIL_PARSE_FAILED | CrawlDetailParseFailed |
| CRAWL_CATEGORY_PAGE_INVALID | CrawlCategoryPageInvalid |
| CRAWL_CATEGORY_SAVE_FAILED | CrawlCategorySaveFailed |
| CRAWL_HUB_ERROR | CrawlHubError |
| PAYMENT_SYNC_FAILED | PaymentSyncFailed |
| CRAWL_UPSTREAM_REJECTED | CrawlUpstreamRejected |
| CRAWL_ACCESS_DENIED | CrawlAccessDenied |
| CRAWL_ACCESS_ERROR | CrawlAccessError |
| CRAWL_ETAX_SSO_FAILED | CrawlEtaxSsoFailed |
| CRAWL_ETAX_SESSION_TIMEOUT | CrawlEtaxSessionTimeout |
| CRAWL_ETAX_SERVER_ERROR | CrawlEtaxServerError |
| CRAWL_UPSTREAM_WAF | CrawlUpstreamWaf |
| CRAWL_UPSTREAM_SYSTEM_ERROR | CrawlUpstreamSystemError |
| XML_BATCH_SUCCESS | XmlBatchSuccess |
| XML_BATCH_PENDING | XmlBatchPending |
| XML_BATCH_PARTIAL | XmlBatchPartial |
| XML_BATCH_SESSION_EXPIRED | XmlBatchSessionExpired |
| XML_BATCH_PAYMENT_BUSY | XmlBatchPaymentBusy |
| XML_SYNC_MISMATCH | XmlSyncMismatch |

**Căn cứ source:** [service/apiError.ts](../../../src/service/apiError.ts).

<a id="state-21"></a>

## 21. Tiếp nhận thông báo sai sót

**Trường / phạm vi:** `tbss.kqtnhan với tbss.ttxly`.

Nhánh tiếp nhận chỉ xét kqtnhan khi tbss.ttxly thuộc 8,9. ttxly của thông báo không được giải nghĩa bằng bảng ttxly hóa đơn.

**Quy tắc liên quan:** [03-hoa-don.md](03-hoa-don.md).

| Mã / điều kiện | Nhãn / nhận diện trong FE |
|---|---|
| 0 | Cơ quan thuế không tiếp nhận |
| 1 | Cơ quan thuế tiếp nhận |
| tbss.ttxly ngoài [8,9] | Cán bộ thuế đang xử lý |

**Căn cứ source:** [pages/kiem-tra-hoa-don/index.tsx](../../../src/pages/kiem-tra-hoa-don/index.tsx).

