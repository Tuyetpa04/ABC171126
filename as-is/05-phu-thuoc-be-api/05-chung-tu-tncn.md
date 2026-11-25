# AS-IS — Chứng từ TNCN

[Danh mục phụ thuộc BE/API](README.md)

<!-- Tách dữ liệu FE sử dụng khỏi bảo đảm của backend để tránh coi kiểu dữ liệu và nhánh xử lý ở FE là contract đã được BE xác nhận. -->

Chứng từ có service danh sách/đồng bộ và service view riêng. Không dùng cấu trúc upload PDF hoặc sửa attachment của hóa đơn để suy ra contract TNCN.

## Danh sách, xem và tệp

| Chức năng | Request quan sát trong FE | Dữ liệu FE gửi | Dữ liệu FE đọc / kết quả FE chờ |
|---|---|---|---|
| Danh sách / tổng hợp | `GET chung-tu-tncn/account/{account}`; thêm `/aggs` | `lazyLoadEvent`. | Danh sách, tổng số và dữ liệu tổng hợp theo caller. |
| Chi tiết | `GET chung-tu-tncn/{id}/detail` | ID. | Kiểu FE khai báo `{chung_tu, view, warning?}`; view chứa thông tin đơn vị/NNT, khoản thu nhập, thuế, `has_detail`, `has_xml`, `has_pdf`, `has_pdf_don_vi`, `assets`, `pdf_don_vi`. |
| Ghi chú | `PATCH chung-tu-tncn/{id}/comment` | `{comment}`. | Kết quả lưu. |
| Xem HTML / PDF | URL `chung-tu-tncn/{id}/download/chung-tu.html`; `/download/pdf` | `htmlVer`; PDF có `source: don_vi` hoặc `cqt`. | Browser đọc nội dung; file PDF đơn trong service còn có query `download: 1` và responseType blob. |
| Upload PDF đơn vị | `POST chung-tu-tncn/{id}/upload-pdf` | FormData multipart. | Kiểu FE khai báo `{ok, pdf_don_vi?, view?}`. |
| Attachment | `GET/POST chung-tu-tncn/{id}/attachments`; `PATCH/DELETE …/{attachment}`; URL `/download` | Query lazy; FormData; sửa `{description}`. | Danh sách/kết quả/file. Sửa mô tả dùng PATCH, trong hóa đơn dùng PUT. |
| XML đơn / hàng loạt | `GET chung-tu-tncn/{id}/download/xml`; `POST chung-tu-tncn/download-xml-batch` | Batch `{ids}`; responseType blob. | File; batch đọc thêm header số lượng nếu có. |
| PDF hàng loạt | `POST chung-tu-tncn/batch-download/pdf` | `{ids}`; service khai báo blob; List còn có nhánh native form POST. | File browser nhận; điều kiện chia nhóm trong List dựa `assets.detail.done`. |

## Phiên đồng bộ thủ công

| Chức năng | Request quan sát trong FE | Dữ liệu FE gửi | Dữ liệu FE đọc / kết quả FE chờ |
|---|---|---|---|
| Tạo phiên | `POST chung-tu-tncn/account/{account}/manual-sync-sessions` | `{fromDate, toDate}`. | Kiểu FE chờ `chunks: [{idLog, fromDate, toDate, ge?, le?}]`. |
| Đọc nhiều phiên | `GET …/manual-sync-sessions/status` | Query `idLogs` nối dấu phẩy; mảng rỗng trả `{items: []}` tại FE, không gửi request. | `items` với `idLog`, `total`, `synced`, `created`, `status_code`, `status`, `description`. |
| Đọc phiên đơn | `GET …/sync-session/{sessionId}` | ID phiên. | `_id`, `status`, `status_code`, `description`, phạm vi và số đếm. |
| Hủy / xóa lô lịch sử | `POST …/manual-sync-sessions/cancel`; `/purge-batch` | `{idLogs, message?}` cho cancel; `{idLogs}` cho purge. | Kiểu FE có `matched?`, `modified?`; không phải bằng chứng mọi job đã dừng. |
| Dữ liệu thiếu detail/XML | `GET …/type/chung-tu/sync` | Query `from`, `to`, `type: detail` hoặc `xml`. | Mảng khóa chứng từ: `_id`, `mau_so`, `ky_hieu`, `so_chung_tu`, `ngay_lap`, `hsgoc`. |

## Ranh giới tiến độ

FE đặt nhịp polling, giới hạn chờ và timeout theo bước; đồng thời gọi crawl dùng chung cho danh sách/detail/XML. Helper phân biệt các mã kết thúc `SUCCESS`, `ERROR`, `LIMIT`, `TOKEN_EXPIRED`; có nhánh cho phép trả `PENDING` khi không yêu cầu chờ kết thúc. Không coi một request tạo phiên thành công là mọi chứng từ đã tải xong.

BE cần xác nhận ý nghĩa các số đếm, quan hệ `idLog`–session–trigger, thời điểm `assets.*.done`/file sẵn sàng, mức hỗ trợ hủy và kết quả tải thiếu một phần. Kiểu TypeScript nêu trên là kỳ vọng của FE, chưa phải schema do BE cung cấp.

## Căn cứ source

[app/chung-tu-tncn/ChungTuTncnService.ts](../../../src/app/chung-tu-tncn/ChungTuTncnService.ts), [app/chung-tu-tncn/ChungTuTncnViewService.ts](../../../src/app/chung-tu-tncn/ChungTuTncnViewService.ts), [app/chung-tu-tncn/DialogSyncChungTuNow.tsx](../../../src/app/chung-tu-tncn/DialogSyncChungTuNow.tsx), [app/chung-tu-tncn/List.tsx](../../../src/app/chung-tu-tncn/List.tsx).

[app/chung-tu-tncn/chung-tu-manual-crawl.ts](../../../src/app/chung-tu-tncn/chung-tu-manual-crawl.ts).
