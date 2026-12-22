# Sequence diagram — hệ thống, đại lý và quản trị

[Danh mục sơ đồ](README.md) · [Mô tả nghiệp vụ](../12-he-thong-va-quan-tri.md)

<!-- Giữ mã luồng của tài liệu gốc để kiểm tra ánh xạ; các nhánh chỉ thể hiện hành vi FE và lời gọi API đã mô tả, không suy diễn xử lý nội bộ backend. -->

<a id="admin-01"></a>

## ADMIN-01. Quản lý gói dịch vụ

**Mapping:** `ADMIN-01` — [Mô tả chức năng](../12-he-thong-va-quan-tri.md).

```mermaid
%%{init: {'theme': 'neutral', 'sequence': {'useMaxWidth': true, 'wrap': true, 'actorMargin': 35, 'messageMargin': 25}}}%%
sequenceDiagram
    autonumber
    actor U as Người dùng
    participant FE as Frontend mSMI
    participant API as API mSMI
    %% Chỉ thể hiện tương tác quan sát từ FE để tránh suy diễn cách backend xử lý.
    U->>FE: Mở Gói dịch vụ, chọn tab hóa đơn hoặc dung lượng
    FE->>FE: Dùng Pack chung với type=invoice hoặc capacity
    FE->>API: GET system/packs theo ngữ cảnh
    API-->>FE: Các gói
    U->>FE: Thêm hoặc sửa gói
    FE-->>U: Form tên, số lượng và giá
    U->>FE: Lưu
    FE->>FE: Validation trường bắt buộc và giới hạn số
    alt Tạo mới
        FE->>API: POST system/packs với type của tab
    else Sửa
        FE->>API: PUT system/packs/{id}
    end
    alt Promise thành công
        API-->>FE: Response
        FE->>API: Reload danh sách
        FE-->>U: Gói dịch vụ sau nạp lại
    else Request reject
        API-->>FE: Lỗi HTTP
        FE-->>U: Xử lý lỗi chung
    end
    Note over FE,API: Không suy ra thay đổi license đang cấp từ việc lưu danh mục gói
```

**Căn cứ source:** [GoiDichVu](../../../../src/app/he-thong/goi-dich-vu/index.tsx), [Pack](../../../../src/app/he-thong/goi-dich-vu/Pack.tsx), [PacksService](../../../../src/app/he-thong/goi-dich-vu/PacksService.ts).

<a id="admin-02"></a>

## ADMIN-02. Quản lý đại lý và cây đại lý

**Mapping:** `ADMIN-02` — [Mô tả chức năng](../12-he-thong-va-quan-tri.md).

```mermaid
%%{init: {'theme': 'neutral', 'sequence': {'useMaxWidth': true, 'wrap': true, 'actorMargin': 35, 'messageMargin': 25}}}%%
sequenceDiagram
    autonumber
    actor U as Người dùng
    participant FE as Frontend mSMI
    participant API as API mSMI
    participant BR as Trình duyệt
    %% Chỉ thể hiện tương tác quan sát từ FE để tránh suy diễn cách backend xử lý.
    U->>FE: Mở Đại lý
    alt Tab danh sách
        FE->>API: GET agents/user_accounts
        API-->>FE: Các tài khoản đại lý
        FE-->>U: Bảng đại lý
        alt Sửa dòng được phép theo action FE
            U->>FE: Mở form sửa và Lưu
            FE->>API: PUT agents/user_accounts/{id}
            API-->>FE: Kết quả
            FE->>API: Reload sau thành công
        else Admin đặt lại mật khẩu hoặc đổi đại lý
            U->>FE: Mở form tương ứng và Lưu
            FE->>API: PATCH .../{id}/change_password hoặc change_parent
            API-->>FE: Kết quả
            FE->>API: Reload sau thành công
        else Xuất Excel
            U->>FE: Chọn xuất
            FE->>API: Truy vấn dữ liệu theo handler xuất
            API-->>FE: Các dòng
            FE->>BR: Tạo và lưu Excel
        end
    else Tab hình cây
        FE->>API: GET agents/user_accounts với parent=me._id
        API-->>FE: Cấp đầu
        FE-->>U: Cây đại lý
        loop Khi người dùng mở rộng nút
            U->>FE: Mở nút
            FE->>API: GET agents/user_accounts với parent=node.key
            API-->>FE: Các nút con
            FE->>FE: Ghép children vào cây hiện tại
            FE-->>U: Cấp được mở rộng
        end
    end
    Note over FE: Form tạo có render nhưng nút Thêm bị comment, không vẽ bước tạo mới từ nút đó
```

**Căn cứ source:** [List đại lý](../../../../src/app/he-thong/dai-ly/list/index.tsx), [Tree](../../../../src/app/he-thong/dai-ly/tree/index.tsx), [AgentsService](../../../../src/app/he-thong/dai-ly/AgentsService.ts).

<a id="admin-03"></a>

## ADMIN-03. Xem, áp dụng và gia hạn license

**Mapping:** `ADMIN-03` — [Mô tả chức năng](../12-he-thong-va-quan-tri.md).

```mermaid
%%{init: {'theme': 'neutral', 'sequence': {'useMaxWidth': true, 'wrap': true, 'actorMargin': 35, 'messageMargin': 25}}}%%
sequenceDiagram
    autonumber
    actor U as Người dùng
    participant FE as Frontend mSMI
    participant API as API mSMI
    %% Chỉ thể hiện tương tác quan sát từ FE để tránh suy diễn cách backend xử lý.
    U->>FE: Agent mở Gói dịch vụ của dòng khác tài khoản hiện tại
    FE->>API: GET agents/license theo user của dòng
    API-->>FE: Các license
    FE-->>U: Danh sách license và gói hiện tại
    alt Áp dụng gói mới hoặc gia hạn
        U->>FE: Chọn thao tác
        FE-->>U: Form tháng, ngày, số lượng, giá trị
        U->>FE: Lưu form mới
        FE->>API: POST agents/license kèm user
    else Sửa license hiện hành
        U->>FE: Sửa thông tin và Lưu
        FE->>API: PUT agents/license/{id}
    end
    alt Promise thành công
        API-->>FE: Response
        FE->>API: Nạp lại tài khoản đại lý và license
        API-->>FE: Dữ liệu mới
        FE-->>U: Cập nhật bảng
    else Request reject
        API-->>FE: Lỗi HTTP
        FE-->>U: Xử lý lỗi chung
    end
    Note over FE,API: Chưa kiểm chứng thu tiền hoặc kích hoạt quyền ở backend
```

**Căn cứ source:** [License](../../../../src/app/he-thong/dai-ly/list/License.tsx), [LicensesService](../../../../src/app/he-thong/dai-ly/LicensesService.ts), [List đại lý](../../../../src/app/he-thong/dai-ly/list/index.tsx).

<a id="admin-04"></a>

## ADMIN-04. Theo dõi và điều khiển vận hành

**Mapping:** `ADMIN-04` — [Mô tả chức năng](../12-he-thong-va-quan-tri.md).

```mermaid
%%{init: {'theme': 'neutral', 'sequence': {'useMaxWidth': true, 'wrap': true, 'actorMargin': 35, 'messageMargin': 25}}}%%
sequenceDiagram
    autonumber
    actor U as Người dùng
    participant FE as Frontend mSMI
    participant API as API mSMI
    %% Chỉ thể hiện tương tác quan sát từ FE để tránh suy diễn cách backend xử lý.
    U->>FE: Chọn màn hình và thao tác vận hành
    alt System logs
        FE->>API: GET system/logs theo bộ lọc
        API-->>FE: Log
        opt Xóa tất cả
            U->>FE: Xóa tất cả
            FE->>API: DELETE system/logs, không có bước xác nhận trong handler
            API-->>FE: Kết quả
            FE->>API: Reload
        end
    else Sync invoices
        FE->>API: GET system/external_account_sync
        API-->>FE: Lịch sử
        U->>FE: Mở form số ngày đồng bộ và Lưu
        FE->>API: PATCH system/external_account/{id}/duration/{type}
        API-->>FE: Kết quả
    else Sync invoice assets
        FE->>API: GET system/invoices
        API-->>FE: Tài nguyên hóa đơn
        opt Refresh Pending
            U->>FE: Bấm Refresh Pending
            FE->>API: GET system/invoices/pending
            API-->>FE: Kết quả
        end
    else Login services
        FE->>API: GET system/external_accounts theo bộ lọc
        API-->>FE: Tài khoản dịch vụ đăng nhập
        U->>FE: Bật, tắt tự động hoặc Đăng nhập ngay
        FE->>API: PATCH system/external_accounts/{id}/auto_login<br/>auto hoặc run=Date.now
        API-->>FE: Kết quả
    else Forever logs
        U->>FE: Chọn tiến trình
        FE->>API: GET system/log-file/{type}
        API-->>FE: Nội dung log
        opt Clear
            U->>FE: Bấm Clear
            FE->>API: DELETE system/log-file/{type}
            API-->>FE: Kết quả
        end
    else Throttle
        FE->>API: GET system/throttle
        API-->>FE: Dữ liệu trạng thái
    end
    FE-->>U: Nội dung hoặc lỗi theo handler từng màn hình
    Note over FE,API: Không bổ sung xác nhận, retry hay xử lý nội bộ BE khi không có căn cứ FE
```

**Căn cứ source:** [SystemLogs](../../../../src/app/administrator/system-logs/index.tsx), [SyncInvoices](../../../../src/app/administrator/sync-invoices/index.tsx), [SyncInvoiceAssets](../../../../src/app/administrator/sync-invoice-assets/index.tsx), [LoginServices](../../../../src/app/administrator/login-services/index.tsx), [ForeverLogs](../../../../src/app/administrator/forever-logs/index.tsx), [Throttle](../../../../src/app/administrator/throttle/index.tsx).

<a id="admin-05"></a>

## ADMIN-05. Cấu hình lịch job, trạng thái MST, link tra cứu và tham số

**Mapping:** `ADMIN-05` — [Mô tả chức năng](../12-he-thong-va-quan-tri.md).

```mermaid
%%{init: {'theme': 'neutral', 'sequence': {'useMaxWidth': true, 'wrap': true, 'actorMargin': 35, 'messageMargin': 25}}}%%
sequenceDiagram
    autonumber
    actor U as Người dùng
    participant FE as Frontend mSMI
    participant API as API mSMI
    participant BR as Trình duyệt
    %% Chỉ thể hiện tương tác quan sát từ FE để tránh suy diễn cách backend xử lý.
    U->>FE: Chọn nhóm cấu hình
    alt Thời gian job
        FE->>API: GET system/moment-amounts
    else Trạng thái MST
        FE->>API: GET system/tax-code-classifications<br/>hoặc system/tax-code-class-appl theo tab
    else Link tra cứu
        FE->>API: GET system/invoice-search-links
    else Tham số toàn cục
        FE->>API: GET system/config
    end
    API-->>FE: Danh sách entity tương ứng
    FE-->>U: Bảng cấu hình
    alt Thêm, sửa hoặc sao chép link tra cứu
        U->>FE: Mở form và Lưu
        FE->>FE: Validation theo form, sao chép link mở form tạo
        FE->>API: POST entity hoặc PUT entity/{id}
        API-->>FE: Kết quả lưu
        FE->>API: Reload sau thành công
    else Xóa có xác nhận trong handler
        U->>FE: Chọn xóa
        FE-->>U: Xác nhận
        opt Đồng ý
            U->>FE: Đồng ý
            FE->>API: DELETE entity/{id}<br/>hoặc tax-code-classifications/{id}/appl cho toàn bộ MST của tình trạng
            API-->>FE: Kết quả
            FE->>API: Reload sau thành công
        end
    else Import hoặc export tại các màn hình có handler
        U->>FE: Chọn file hoặc xuất Excel
        FE->>BR: Đọc hoặc tạo workbook theo handler
        opt Import MST
            FE->>API: POST system/tax-code-class-appl/batch-store
            API-->>FE: Kết quả
        end
        opt Import link tra cứu
            FE->>API: POST system/invoice-search-links theo từng bản ghi
            API-->>FE: Kết quả
        end
    end
    Note over FE: entity chỉ thuộc nhóm đã chọn, không gán cùng thao tác cho mọi màn hình
```

**Căn cứ source:** [EntityService](../../../../src/service/EntityService.ts), [JobMoment](../../../../src/app/administrator/job-moment/index.tsx), [Appl](../../../../src/app/administrator/tax-code-classification/appl/index.tsx), [Classification](../../../../src/app/administrator/tax-code-classification/classification/index.tsx), [InvoiceSearchLinks](../../../../src/app/administrator/invoice-search-links/index.tsx), [ThamSoHeThong](../../../../src/app/administrator/tham-so-he-thong/index.tsx).

