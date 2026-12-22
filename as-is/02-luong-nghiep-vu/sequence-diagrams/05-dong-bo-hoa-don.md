# Sequence diagram — đồng bộ hóa đơn thủ công

[Danh mục sơ đồ](README.md) · [Mô tả nghiệp vụ](../05-dong-bo-hoa-don.md)

<!-- Giữ mã luồng của tài liệu gốc để kiểm tra ánh xạ; các nhánh chỉ thể hiện hành vi FE và lời gọi API đã mô tả, không suy diễn xử lý nội bộ backend. -->

<a id="sync-inv-01"></a>

## SYNC-INV-01. Đồng bộ danh sách hóa đơn

**Mapping:** `SYNC-INV-01` — [Mô tả chức năng](../05-dong-bo-hoa-don.md).

```mermaid
%%{init: {'theme': 'neutral', 'sequence': {'useMaxWidth': true, 'wrap': true, 'actorMargin': 35, 'messageMargin': 25}}}%%
sequenceDiagram
    autonumber
    actor U as Người dùng
    participant FE as Frontend mSMI
    participant API as API mSMI
    %% Chỉ thể hiện tương tác quan sát từ FE để tránh suy diễn cách backend xử lý.
    U->>FE: Mở Đồng bộ hóa đơn ngay, chọn tài khoản, loại và ngày
    FE->>API: GET /system/invoice-chunk-size
    alt Lấy được cấu hình
        API-->>FE: Kích thước chia khoảng ngày
    else Lỗi cấu hình
        API-->>FE: Request reject
        FE->>FE: Dùng cấu hình mặc định của handler
    end
    U->>FE: Bấm đồng bộ danh sách
    FE->>FE: Validate, chia khoảng, tạo manualSessionId và trigger_id
    loop Từng khoảng ngày và loại hóa đơn
        FE->>API: POST crawl-api/build-request<br/>crawlType theo loại danh sách, metadata cùng phiên
        alt Nhánh phản hồi đạt điều kiện
            API-->>FE: Kết quả và số lượng theo payload
            FE-->>U: Tiến độ từng khoảng và dữ liệu bước tiếp
        else Lỗi, timeout hoặc phiên CQT hết hạn
            API-->>FE: Payload lỗi
            FE->>FE: Chuẩn hóa và xử lý nhánh dừng theo lỗi
            FE-->>U: Trạng thái và lý do tại dòng
        end
    end
    Note over FE,API: Một khoảng thành công không chứng minh cả phiên đã thành công
```

**Căn cứ source:** [DialogSyncInvoiceNow](../../../../src/app/tai-khoan-thue/DialogSyncInvoiceNow.tsx), [CrawlService](../../../../src/service/CrawlService.ts), [lỗi crawl](../../../../src/app/hoa-don/manual-invoice-crawl-error.ts).

<a id="sync-inv-02"></a>

## SYNC-INV-02. Đồng bộ chi tiết

**Mapping:** `SYNC-INV-02` — [Mô tả chức năng](../05-dong-bo-hoa-don.md).

```mermaid
%%{init: {'theme': 'neutral', 'sequence': {'useMaxWidth': true, 'wrap': true, 'actorMargin': 35, 'messageMargin': 25}}}%%
sequenceDiagram
    autonumber
    actor U as Người dùng
    participant FE as Frontend mSMI
    participant API as API mSMI
    participant C as Bộ điều phối FE
    %% Chỉ thể hiện tương tác quan sát từ FE để tránh suy diễn cách backend xử lý.
    U->>FE: Chọn Đồng bộ chi tiết
    FE->>FE: Xác định tập hóa đơn và sắp ưu tiên crawl
    FE->>C: runStaggeredInvoiceCrawls với các dòng toManualSyncRow
    loop Mỗi dòng theo chế độ điều phối
        C->>API: POST crawl-api/build-request với crawlType=detail
        alt Payload chi tiết đạt điều kiện helper
            API-->>C: Kết quả chi tiết
            C-->>FE: Callback dòng thành công
        else Payload không đạt hoặc request lỗi
            API-->>C: Kết quả thiếu hoặc lỗi
            C-->>FE: Callback lỗi và lý do
        end
        FE-->>U: Cập nhật bảng tiến độ
    end
    opt Người dùng hủy
        U->>FE: Xác nhận hủy
        FE->>C: AbortController theo handler
        C-->>FE: Kết quả hủy các request liên quan
    end
    Note over C,API: Chưa kiểm chứng trạng thái job server sau tín hiệu hủy FE
```

**Căn cứ source:** [handler chi tiết](../../../../src/app/tai-khoan-thue/DialogSyncInvoiceNow.tsx), [bộ điều phối](../../../../src/app/hoa-don/staggered-invoice-crawls.ts), [kiểm tra chi tiết](../../../../src/app/hoa-don/invoice-detail-crawl.ts), [dòng tiến độ](../../../../src/app/hoa-don/manual-sync-row.ts).

<a id="sync-inv-03"></a>

## SYNC-INV-03. Đồng bộ XML

**Mapping:** `SYNC-INV-03` — [Mô tả chức năng](../05-dong-bo-hoa-don.md).

```mermaid
%%{init: {'theme': 'neutral', 'sequence': {'useMaxWidth': true, 'wrap': true, 'actorMargin': 35, 'messageMargin': 25}}}%%
sequenceDiagram
    autonumber
    actor U as Người dùng
    participant FE as Frontend mSMI
    participant API as API mSMI
    participant C as Bộ điều phối FE
    %% Chỉ thể hiện tương tác quan sát từ FE để tránh suy diễn cách backend xử lý.
    U->>FE: Chọn Đồng bộ XML
    FE->>FE: Dựng và sắp tập dòng XML
    FE->>C: Chạy bộ điều phối
    loop Từng dòng theo lịch điều phối
        C->>API: POST crawl-api/build-request với crawlType=xml
        API-->>C: Kết quả crawl hoặc lỗi
        C->>C: Kiểm tra dấu hiệu XML theo helper
        C-->>FE: Trạng thái và lý do từng dòng
        FE-->>U: Cập nhật kết quả đồng bộ
    end
    opt Người dùng tiếp tục tải file
        U->>FE: Chọn Tải XML
        FE->>API: Gọi API xuất hoặc helper chờ file của luồng tải
        API-->>FE: File, chưa sẵn sàng hoặc lỗi
        FE-->>U: Kết quả theo INV-03 hoặc INV-04
    end
    Note over FE,API: Đồng bộ và file tải được là hai mốc riêng
```

**Căn cứ source:** [handler XML](../../../../src/app/tai-khoan-thue/DialogSyncInvoiceNow.tsx), [invoice-xml-crawl](../../../../src/app/hoa-don/invoice-xml-crawl.ts).

<a id="sync-inv-04"></a>

## SYNC-INV-04. Hủy và kết thúc

**Mapping:** `SYNC-INV-04` — [Mô tả chức năng](../05-dong-bo-hoa-don.md).

```mermaid
%%{init: {'theme': 'neutral', 'sequence': {'useMaxWidth': true, 'wrap': true, 'actorMargin': 35, 'messageMargin': 25}}}%%
sequenceDiagram
    autonumber
    actor U as Người dùng
    participant FE as Frontend mSMI
    participant API as API mSMI
    participant C as Bộ điều phối FE
    %% Chỉ thể hiện tương tác quan sát từ FE để tránh suy diễn cách backend xử lý.
    alt Chế độ overlap
        FE->>C: Chạy các request theo lịch overlap
        loop Các lượt được phát cách nhau 5 giây
            C->>API: Phát request, không đợi lượt trước xong
        end
        API-->>C: Request cuối kết thúc
        C->>C: Hủy request trước còn pending theo nhánh điều phối
    else Chế độ sequential
        FE->>C: Chạy tuần tự
        loop Từng request
            C->>API: Gửi request
            API-->>C: Kết thúc request
            C->>C: Chờ giữa các lượt
        end
    end
    alt Người dùng đóng khi đang chạy
        U->>FE: Đóng cửa sổ
        FE-->>U: Hỏi xác nhận hủy
        opt Đồng ý
            U->>FE: Xác nhận
            FE->>C: Hủy controller và dọn state
        end
    else Nhận diện phiên CQT hết hạn
        C-->>FE: Nhánh dừng và lỗi phiên
        FE-->>U: Kết quả kèm lý do
    end
    opt Xem lại lịch sử
        U->>FE: Mở lịch sử theo tài khoản hoặc trigger
        FE-->>U: Chuyển sang luồng CQT-05
    end
```

**Căn cứ source:** [handleClose](../../../../src/app/tai-khoan-thue/DialogSyncInvoiceNow.tsx), [staggered-invoice-crawls](../../../../src/app/hoa-don/staggered-invoice-crawls.ts), [CrawlService](../../../../src/service/CrawlService.ts).

