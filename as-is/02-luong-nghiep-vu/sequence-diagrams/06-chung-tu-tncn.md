# Sequence diagram — chứng từ khấu trừ thuế TNCN

[Danh mục sơ đồ](README.md) · [Mô tả nghiệp vụ](../06-chung-tu-tncn.md)

<!-- Giữ mã luồng của tài liệu gốc để kiểm tra ánh xạ; các nhánh chỉ thể hiện hành vi FE và lời gọi API đã mô tả, không suy diễn xử lý nội bộ backend. -->

<a id="tncn-01"></a>

## TNCN-01. Tra cứu và xem chứng từ

**Mapping:** `TNCN-01` — [Mô tả chức năng](../06-chung-tu-tncn.md).

```mermaid
%%{init: {'theme': 'neutral', 'sequence': {'useMaxWidth': true, 'wrap': true, 'actorMargin': 35, 'messageMargin': 25}}}%%
sequenceDiagram
    autonumber
    actor U as Người dùng
    participant FE as Frontend mSMI
    participant API as API mSMI
    participant BR as Trình duyệt
    %% Chỉ thể hiện tương tác quan sát từ FE để tránh suy diễn cách backend xử lý.
    U->>FE: Chọn tài khoản và bộ lọc, bấm Tìm
    FE->>FE: Validate và xóa lựa chọn, tổng tiền cũ
    FE->>API: GET chung-tu-tncn/account/{account}<br/>lazyLoadEvent
    API-->>FE: Danh sách chứng từ
    FE-->>U: Bảng kết quả
    opt Xem tổng tiền
        U->>FE: Xem tổng tiền
        FE->>API: GET chung-tu-tncn/account/{account}/aggs
        API-->>FE: Số tổng hợp
        FE-->>U: Tổng tiền theo điều kiện
    end
    U->>FE: Chọn Xem chứng từ
    FE->>API: GET chung-tu-tncn/{id}/detail
    alt Lấy được chi tiết
        API-->>FE: view và warning nếu có
        FE->>BR: Iframe HTML, cho chuyển PDF theo metadata
        FE-->>U: Cửa sổ chứng từ và cảnh báo
        opt In hoặc tải PDF
            U->>FE: Chọn thao tác tài liệu
            FE->>BR: Mở URL in hoặc lưu PDF theo handler
        end
    else Request chi tiết lỗi
        API-->>FE: Request reject
        FE-->>U: Báo không tải được chi tiết và đóng cửa sổ
    end
```

**Căn cứ source:** [List](../../../../src/app/chung-tu-tncn/List.tsx), [View](../../../../src/app/chung-tu-tncn/View.tsx), [Service](../../../../src/app/chung-tu-tncn/ChungTuTncnService.ts), [ViewService](../../../../src/app/chung-tu-tncn/ChungTuTncnViewService.ts).

<a id="tncn-02"></a>

## TNCN-02. Đồng bộ ngay

**Mapping:** `TNCN-02` — [Mô tả chức năng](../06-chung-tu-tncn.md).

```mermaid
%%{init: {'theme': 'neutral', 'sequence': {'useMaxWidth': true, 'wrap': true, 'actorMargin': 35, 'messageMargin': 25}}}%%
sequenceDiagram
    autonumber
    actor U as Người dùng
    participant FE as Frontend mSMI
    participant API as API mSMI
    participant C as Bộ điều phối FE
    %% Chỉ thể hiện tương tác quan sát từ FE để tránh suy diễn cách backend xử lý.
    U->>FE: Chọn tài khoản, mở Đồng bộ ngay và nhập ngày
    FE->>FE: Chặn thiếu tài khoản, ngày sai hoặc khoảng quá 31 ngày
    alt Hợp lệ
        FE->>C: Chia khoảng tối đa 7 ngày và điều phối phiên danh sách
        C->>API: Mở phiên qua API manual-sync-sessions theo helper
        API-->>C: Thông tin phiên
        loop Từng khoảng ngày
            C->>API: POST crawl-api/build-request với chung-tu-list
            API-->>C: Kết quả phát yêu cầu
        end
        loop Khi cần chờ kết quả phiên
            C->>API: Lấy trạng thái phiên hoặc nhiều phiên theo helper
            API-->>C: Trạng thái và số chứng từ
            C-->>FE: Kết quả từng khoảng và lý do
            FE-->>U: Tiến độ danh sách
        end
        opt Chọn đồng bộ chi tiết hoặc XML
            U->>FE: Chọn bước tiếp
            FE->>C: Chạy helper detail hoặc XML
            C->>API: Crawl chung-tu-detail hoặc chung-tu-xml
            API-->>C: Kết quả
            C->>API: Kiểm tra hoặc chờ dữ liệu sau yêu cầu
            API-->>C: Dữ liệu hoặc trạng thái
            C-->>FE: Kết quả từng chứng từ
        end
    else Không hợp lệ
        FE-->>U: Báo điều kiện không đạt, chưa gửi crawl
    end
    opt Hủy hoặc gặp lỗi
        U->>FE: Xác nhận đóng khi đang chạy
        FE->>C: Hủy và dọn trạng thái theo helper
        FE-->>U: Lý do lỗi, timeout hoặc trạng thái hủy
    end
```

**Căn cứ source:** [DialogSyncChungTuNow](../../../../src/app/chung-tu-tncn/DialogSyncChungTuNow.tsx), [helper đồng bộ](../../../../src/app/chung-tu-tncn/chung-tu-manual-crawl.ts), [Service phiên](../../../../src/app/chung-tu-tncn/ChungTuTncnService.ts).

<a id="tncn-03"></a>

## TNCN-03. Xem/tải XML một chứng từ

**Mapping:** `TNCN-03` — [Mô tả chức năng](../06-chung-tu-tncn.md).

```mermaid
%%{init: {'theme': 'neutral', 'sequence': {'useMaxWidth': true, 'wrap': true, 'actorMargin': 35, 'messageMargin': 25}}}%%
sequenceDiagram
    autonumber
    actor U as Người dùng
    participant FE as Frontend mSMI
    participant API as API mSMI
    participant C as Bộ điều phối FE
    participant BR as Trình duyệt
    %% Chỉ thể hiện tương tác quan sát từ FE để tránh suy diễn cách backend xử lý.
    U->>FE: Chọn Xem hoặc Tải XML một chứng từ
    alt Xem XML và đã có XML lưu
        FE->>API: GET chung-tu-tncn/{id}/download/xml
        API-->>FE: Blob
        FE->>FE: Xử lý XML hoặc ZIP bằng resolveXmlBlob
        FE->>BR: Mở object URL trong tab mới
        alt Browser chặn tab
            BR-->>FE: Không mở được
            FE-->>U: Cho phép popup để xem XML
            FE->>BR: Thu hồi object URL
        else Tab được mở
            BR-->>U: Nội dung XML
            FE->>BR: Hẹn thu hồi object URL
        end
    else Tải XML hoặc chọn Xem khi chưa có XML
        FE->>C: ensureXmlFromCqt
        C->>API: Bổ sung hoặc chờ XML theo điều kiện helper
        API-->>C: Kết quả XML hoặc lỗi
        C-->>FE: ok và xmlBase64 nếu có
        alt Có XML dùng được
            opt Cần lấy file thay vì dùng xmlBase64
                FE->>API: GET chung-tu-tncn/{id}/download/xml
                API-->>FE: Blob
            end
            FE->>BR: Lưu CT_{so_chung_tu hoặc id}.xml
        else Helper không đạt hoặc request lỗi
            FE-->>U: Dừng và thông báo lỗi theo handler
        end
    end
    FE->>FE: Dừng loading trong finally
```

**Căn cứ source:** [downloadXml/viewXml](../../../../src/app/chung-tu-tncn/List.tsx), [helper XML](../../../../src/app/chung-tu-tncn/chung-tu-manual-crawl.ts), [Service](../../../../src/app/chung-tu-tncn/ChungTuTncnService.ts).

<a id="tncn-04"></a>

## TNCN-04. Tải XML/PDF hàng loạt

**Mapping:** `TNCN-04` — [Mô tả chức năng](../06-chung-tu-tncn.md).

```mermaid
%%{init: {'theme': 'neutral', 'sequence': {'useMaxWidth': true, 'wrap': true, 'actorMargin': 35, 'messageMargin': 25}}}%%
sequenceDiagram
    autonumber
    actor U as Người dùng
    participant FE as Frontend mSMI
    participant API as API mSMI
    participant DL as Cửa sổ xử lý file
    participant BR as Trình duyệt
    %% Chỉ thể hiện tương tác quan sát từ FE để tránh suy diễn cách backend xử lý.
    U->>FE: Chọn các chứng từ và tải XML hoặc PDF
    alt Không chọn hoặc chọn quá 100
        FE-->>U: Báo giới hạn và không tải
    else Tập chọn hợp lệ
        FE->>FE: Chia nhóm đủ và thiếu dữ liệu theo handler
        opt Nhánh cần xử lý dữ liệu thiếu
            FE->>DL: Mở wrapper XML hoặc PDF
            U->>DL: Đồng bộ phần thiếu
            DL->>API: Gọi onSync của wrapper
            API-->>DL: Kết quả từng dòng
            DL-->>U: Nhóm sẵn sàng và lý do lỗi
            opt Còn dòng chưa đủ trước khi tải
                DL-->>U: Hỏi xác nhận tải phần đủ
                U->>DL: Đồng ý hoặc hủy
            end
        end
        opt Được phép tải theo nhánh hiện tại
            FE->>API: POST chung-tu-tncn/download-xml-batch<br/>hoặc batch-download/pdf với ids
            API-->>FE: Blob và metadata XML nếu có
            FE->>BR: Lưu tệp ZIP
        end
    end
    Note over FE: DownloadXmlFail được mount nhưng chưa thấy lệnh mở trong List đã đọc
```

**Căn cứ source:** [List](../../../../src/app/chung-tu-tncn/List.tsx), [XML wrapper](../../../../src/app/chung-tu-tncn/BulkDownloadXmlDialog.tsx), [PDF wrapper](../../../../src/app/chung-tu-tncn/BulkDownloadPdfDialog.tsx), [cửa sổ chung](../../../../src/app/shared/components/SharedBulkDownloadDialog.tsx), [Service](../../../../src/app/chung-tu-tncn/ChungTuTncnService.ts).

<a id="tncn-05"></a>

## TNCN-05. Cập nhật PDF, ghi chú và tệp

**Mapping:** `TNCN-05` — [Mô tả chức năng](../06-chung-tu-tncn.md).

```mermaid
%%{init: {'theme': 'neutral', 'sequence': {'useMaxWidth': true, 'wrap': true, 'actorMargin': 35, 'messageMargin': 25}}}%%
sequenceDiagram
    autonumber
    actor U as Người dùng
    participant FE as Frontend mSMI
    participant API as API mSMI
    participant BR as Trình duyệt
    %% Chỉ thể hiện tương tác quan sát từ FE để tránh suy diễn cách backend xử lý.
    alt Cập nhật PDF của đơn vị
        U->>FE: Chọn file PDF trong cửa sổ xem
        FE->>FE: Kiểm tra loại tệp và dung lượng tối đa 5 MB
        alt File hợp lệ
            FE->>API: POST chung-tu-tncn/{id}/upload-pdf<br/>FormData attachment và account
            API-->>FE: view nếu có
            FE->>FE: Cập nhật mô hình xem và chọn PDF
            FE->>BR: Làm mới iframe
        else Không hợp lệ
            FE-->>U: Báo lỗi và dừng upload
        end
    else Ghi chú
        U->>FE: Mở ghi chú, sửa và lưu
        FE->>API: PATCH chung-tu-tncn/{id}/comment
        API-->>FE: Kết quả lưu
        FE->>API: Reload theo handler
    else Tệp đính kèm
        U->>FE: Mở danh sách tệp
        FE->>API: GET chung-tu-tncn/{id}/attachments
        API-->>FE: Danh sách tệp
        U->>FE: Thêm, sửa mô tả, xóa hoặc xem
        alt Thêm, sửa hoặc xóa
            FE->>API: POST multipart, PATCH hoặc DELETE attachment tương ứng
            API-->>FE: Kết quả
            FE->>API: Nạp lại danh sách tệp
        else Xem tệp
            FE->>BR: Mở URL attachment từ ViewService
        end
    end
```

**Căn cứ source:** [View](../../../../src/app/chung-tu-tncn/View.tsx), [Comment](../../../../src/app/chung-tu-tncn/Comment.tsx), [Attachment](../../../../src/app/chung-tu-tncn/Attachment.tsx), [ViewService](../../../../src/app/chung-tu-tncn/ChungTuTncnViewService.ts).

