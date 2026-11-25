# Sequence diagram — tài khoản thuế điện tử, tờ khai và giấy nộp tiền

[Danh mục sơ đồ](README.md) · [Mô tả nghiệp vụ](../10-thue-dien-tu.md)

<!-- Giữ mã luồng của tài liệu gốc để kiểm tra ánh xạ; các nhánh chỉ thể hiện hành vi FE và lời gọi API đã mô tả, không suy diễn xử lý nội bộ backend. -->

<a id="tax-01"></a>

## TAX-01. Thêm/sửa/đăng xuất tài khoản thuế điện tử

**Mapping:** `TAX-01` — [Mô tả chức năng](../10-thue-dien-tu.md).

```mermaid
%%{init: {'theme': 'neutral', 'sequence': {'useMaxWidth': true, 'wrap': true, 'actorMargin': 35, 'messageMargin': 25}}}%%
sequenceDiagram
    autonumber
    actor U as Người dùng
    participant FE as Frontend mSMI
    participant API as API mSMI
    %% Chỉ thể hiện tương tác quan sát từ FE để tránh suy diễn cách backend xử lý.
    U->>FE: Mở tài khoản thuế điện tử
    FE->>API: GET external_accounts theo ngữ cảnh trang
    API-->>FE: Danh sách
    alt Tạo tài khoản
        U->>FE: Nhập tài khoản, mật khẩu và cấu hình đồng bộ
        FE->>FE: Kiểm tra hậu tố -ql
        alt Hậu tố hợp lệ
            FE->>API: Tra tên theo MST trước -ql
            API-->>FE: Thông tin MST
            FE->>API: POST external_accounts với type=thuedientu-gov
            alt statusCrawl bằng 2
                API-->>FE: Lỗi đăng nhập DVC
                FE-->>U: Báo không đăng nhập được
            else Nhánh khác của create
                API-->>FE: Response tạo tài khoản
                FE-->>U: Đóng form, báo đã thêm và đang xử lý đăng nhập
                FE->>FE: Lưu state kiểm tra tiếp
                FE->>API: Reload danh sách
            end
        else Hậu tố không hợp lệ
            FE-->>U: Yêu cầu tài khoản kết thúc -ql
        end
    else Sửa tài khoản
        U->>FE: Sửa thông tin và Lưu
        opt Thiếu tên profile
            FE->>API: Thử tra MST để bổ sung tên
            API-->>FE: Kết quả hoặc lỗi, vẫn đi nhánh update
        end
        FE->>API: PUT external_accounts/{id}
        API-->>FE: Kết quả
        FE-->>U: Đóng và reload sau thành công hoặc báo lỗi
    else Đăng xuất tài khoản
        U->>FE: Chọn đăng xuất, đồng ý xác nhận
        FE->>API: PATCH external_accounts/{id}/sign-out
        API-->>FE: Kết quả
        FE->>API: Reload sau thành công
    end
```

**Căn cứ source:** [List tài khoản](../../../../src/app/tai-khoan-thue-dien-tu/List.tsx), [Crup tài khoản](../../../../src/app/tai-khoan-thue-dien-tu/Crup.tsx), [ExternalAccountsService](../../../../src/app/tai-khoan-thue/ExternalAccountsService.ts).

<a id="tax-02"></a>

## TAX-02. Tra cứu danh sách tờ khai DVC/ETAX

**Mapping:** `TAX-02` — [Mô tả chức năng](../10-thue-dien-tu.md).

```mermaid
%%{init: {'theme': 'neutral', 'sequence': {'useMaxWidth': true, 'wrap': true, 'actorMargin': 35, 'messageMargin': 25}}}%%
sequenceDiagram
    autonumber
    actor U as Người dùng
    participant FE as Frontend mSMI
    participant API as API mSMI
    participant MT as API crawl / mTax
    %% Chỉ thể hiện tương tác quan sát từ FE để tránh suy diễn cách backend xử lý.
    U->>FE: Mở danh sách tờ khai và chọn tài khoản
    FE->>API: Nạp tài khoản external_accounts
    API-->>FE: Danh sách tài khoản
    FE->>MT: DeclarationService.config và danh mục theo nhánh
    MT-->>FE: Cấu hình cột và danh mục
    opt enableMtaxV2 bật
        U->>FE: Chọn tab DVC hoặc ETAX
        FE->>FE: Đổi CrawlPortalType, danh mục và bộ trạng thái
    end
    U->>FE: Nhập điều kiện, tìm hoặc chuyển trang
    FE->>FE: Chuẩn hóa mã 00 thành null<br/>DVC chuẩn hóa mã theo mapping
    FE->>MT: GET api/Declaration/list<br/>điều kiện và CrawlPortalType nếu V2
    alt Request thành công
        MT-->>FE: Danh sách hồ sơ
        FE->>FE: Xóa lựa chọn cũ, cập nhật bảng
        FE-->>U: Kết quả theo portal và điều kiện
    else Request lỗi
        MT-->>FE: Lỗi HTTP
        FE-->>U: Xử lý lỗi tại trang và HTTP chung
    end
```

**Căn cứ source:** [List tờ khai](../../../../src/app/to-khai-thue/List.tsx), [DeclarationService](../../../../src/app/to-khai-thue/DeclarationService.tsx), [CategoryService](../../../../src/app/danh-sach-to-khai-dang-ki/CategoryService.ts), [kiểu portal V2](../../../../src/app/to-khai-thue/declaration-v2.types.ts).

<a id="tax-03"></a>

## TAX-03. Đồng bộ tờ khai

**Mapping:** `TAX-03` — [Mô tả chức năng](../10-thue-dien-tu.md).

```mermaid
%%{init: {'theme': 'neutral', 'sequence': {'useMaxWidth': true, 'wrap': true, 'actorMargin': 35, 'messageMargin': 25}}}%%
sequenceDiagram
    autonumber
    actor U as Người dùng
    participant FE as Frontend mSMI
    participant API as API mSMI
    participant MT as API crawl / mTax
    %% Chỉ thể hiện tương tác quan sát từ FE để tránh suy diễn cách backend xử lý.
    U->>FE: Mở Đồng bộ tờ khai, chọn ngày và thực hiện
    FE->>FE: Validate account, ngày, khoảng tối đa 365 ngày<br/>và giới hạn ngày ETAX V2
    FE->>API: GET external_accounts/{id}
    API-->>FE: Tài khoản hiện tại
    alt Thiếu tài khoản, sign_out hoặc chưa bật sync_tax_return
        FE-->>U: Báo không được đồng bộ
    else Đạt điều kiện
        alt V1
            FE->>MT: POST api/v1/crawl/declaration<br/>user, userId, qryFromDate, qryToDate
        else V2
            FE->>MT: ensureGlobalCatalogBootstrapped theo CategoryService
            MT-->>FE: ready, unreachable hoặc lỗi
            alt Danh mục sẵn sàng
                FE->>MT: POST api/v2/crawl/declaration<br/>userId, type, ngày DD/MM/YYYY và mã tùy chọn
            else Chưa sẵn sàng hoặc mất kết nối
                FE-->>U: Dừng và báo lỗi tương ứng
            end
        end
        opt Đã phát yêu cầu crawl
            MT-->>FE: statusCrawl, step và request
            alt statusCrawl bằng 3
                FE->>MT: Reload danh sách và kết thúc chờ
            else statusCrawl bằng 2
                FE-->>U: Message lỗi
            else statusCrawl bằng 1
                loop Mỗi 5 giây khi đang xử lý, theo bộ đếm retry 15
                    FE->>MT: check-status V1 hoặc api/v2/crawl/check-status
                    MT-->>FE: Trạng thái mới
                    FE->>FE: Xét thành công, lỗi, còn chờ hoặc hết lượt
                end
            end
        end
    end
    Note over FE,MT: V2 chỉ gửi maNghiepVu cho DVC, đóng cửa sổ dừng chờ FE, chưa xác minh hủy job
```

**Căn cứ source:** [Crup tờ khai](../../../../src/app/to-khai-thue/Crup.tsx), [DeclarationService](../../../../src/app/to-khai-thue/DeclarationService.tsx), [CategoryService](../../../../src/app/danh-sach-to-khai-dang-ki/CategoryService.ts).

<a id="tax-04"></a>

## TAX-04. Tải XML tờ khai một/nhiều hồ sơ

**Mapping:** `TAX-04` — [Mô tả chức năng](../10-thue-dien-tu.md).

```mermaid
%%{init: {'theme': 'neutral', 'sequence': {'useMaxWidth': true, 'wrap': true, 'actorMargin': 35, 'messageMargin': 25}}}%%
sequenceDiagram
    autonumber
    actor U as Người dùng
    participant FE as Frontend mSMI
    participant MT as API crawl / mTax
    participant BR as Trình duyệt
    %% Chỉ thể hiện tương tác quan sát từ FE để tránh suy diễn cách backend xử lý.
    alt Tải một tờ khai
        U->>FE: Tải XML theo transactionCode
        FE->>FE: Chặn request trùng đang chạy
        FE->>MT: GET api/Declaration/download-xml với SynsType=0
        alt Có file.fileContents
            MT-->>FE: File base64, contentType và tên
            FE->>BR: Tạo data URL và lưu file
        else Response chưa có file
            MT-->>FE: code và message
            FE->>FE: classifyXmlDownload
            FE-->>U: Không tải được, bận, hết phiên, pending hoặc lỗi
            opt Response session_expired và còn lượt tự thử
                FE->>FE: Chờ 5 giây, tối đa một lần
                FE->>MT: Gọi lại tải XML theo transactionCode
                MT-->>FE: Kết quả lần thử lại
            end
        end
    else Tải nhiều tờ khai
        U->>FE: Chọn nhiều hồ sơ và tải
        FE->>FE: Chặn chưa chọn, loại hồ sơ không tải được
        alt Còn hồ sơ hợp lệ
            FE-->>U: Báo số hồ sơ bị bỏ qua nếu có
            FE->>MT: GET api/Declaration/download-multiple-xml<br/>transactionCodes, SynsType=0
            MT-->>FE: File và message hoặc kết quả chưa có file
            opt Có file
                FE->>BR: Lưu file
            end
            FE-->>U: Thành công hoặc cảnh báo kết quả một phần theo message
        else Không còn hồ sơ hợp lệ
            FE-->>U: Báo không thể tải, không gửi request
        end
    end
```

**Căn cứ source:** [downloadXml/downloadMultipleXml](../../../../src/app/to-khai-thue/List.tsx), [DeclarationService](../../../../src/app/to-khai-thue/DeclarationService.tsx), [apiError](../../../../src/service/apiError.ts).

<a id="tax-05"></a>

## TAX-05. Xem thông báo tờ khai và xuất Excel

**Mapping:** `TAX-05` — [Mô tả chức năng](../10-thue-dien-tu.md).

```mermaid
%%{init: {'theme': 'neutral', 'sequence': {'useMaxWidth': true, 'wrap': true, 'actorMargin': 35, 'messageMargin': 25}}}%%
sequenceDiagram
    autonumber
    actor U as Người dùng
    participant FE as Frontend mSMI
    participant MT as API crawl / mTax
    participant BR as Trình duyệt
    %% Chỉ thể hiện tương tác quan sát từ FE để tránh suy diễn cách backend xử lý.
    alt Xem thông báo tờ khai
        U->>FE: Mở Tờ khai, phụ lục và thông báo
        FE->>MT: GET api/Notice/list với transactionCode
        alt Response danh sách
            MT-->>FE: Mảng trực tiếp hoặc res.data
            FE-->>U: Bảng thông báo
        else Lỗi được nhận diện pending
            MT-->>FE: Payload pending
            loop Còn lượt trong tối đa 5 lần thử, cách 5 giây
                FE->>MT: GET api/Notice/list
                MT-->>FE: Danh sách hoặc payload lỗi
                FE->>FE: Kiểm tra sequence và điều kiện retry
            end
            FE-->>U: Kết quả hoặc lỗi sau giới hạn
        else Lỗi khác
            MT-->>FE: Lỗi
            FE-->>U: Hiện lỗi, không retry mọi lỗi
        end
        opt Tải một thông báo
            U->>FE: Chọn tải XML
            FE->>MT: GET api/Notice/download-xml?noticeNo=...
            MT-->>FE: File hoặc lỗi
            FE->>BR: Lưu khi có dữ liệu file
        end
        opt Đóng cửa sổ
            U->>FE: Đóng
            FE->>FE: Tăng sequence, dọn timer và state
        end
    else Xuất Excel tờ khai
        U->>FE: Xuất Excel theo điều kiện
        FE->>MT: GET api/Declaration/export-excel
        MT-->>FE: Blob
        FE->>BR: Lưu workbook từ API
    end
```

**Căn cứ source:** [DialogThongBao và export](../../../../src/app/to-khai-thue/List.tsx), [NoticeService](../../../../src/app/to-khai-thue/NoticeService.tsx), [DeclarationService](../../../../src/app/to-khai-thue/DeclarationService.tsx).

<a id="tax-06"></a>

## TAX-06. Tra cứu, tải XML và xuất giấy nộp tiền

**Mapping:** `TAX-06` — [Mô tả chức năng](../10-thue-dien-tu.md).

```mermaid
%%{init: {'theme': 'neutral', 'sequence': {'useMaxWidth': true, 'wrap': true, 'actorMargin': 35, 'messageMargin': 25}}}%%
sequenceDiagram
    autonumber
    actor U as Người dùng
    participant FE as Frontend mSMI
    participant MT as API crawl / mTax
    participant BR as Trình duyệt
    %% Chỉ thể hiện tương tác quan sát từ FE để tránh suy diễn cách backend xử lý.
    U->>FE: Chọn tài khoản, kỳ và trạng thái giấy nộp tiền
    FE->>MT: GET api/Declaration/list với bộ lọc giấy nộp tiền
    MT-->>FE: Danh sách
    FE-->>U: Bảng kết quả, xóa lựa chọn cũ
    alt Tải XML một dòng
        U->>FE: Chọn tải
        FE->>MT: GET api/Declaration/download-xml<br/>transactionCode, SynsType=1
        alt Có fileContents
            MT-->>FE: File base64 và tên
            FE->>BR: Lưu file
        else Thiếu file hoặc request lỗi
            MT-->>FE: Message hoặc lỗi
            FE-->>U: Báo lỗi theo handler giấy nộp tiền
        end
    else Xuất Excel
        U->>FE: Xuất Excel
        FE->>FE: Đổi Status=-1 thành null
        FE->>MT: GET api/Declaration/export-excel<br/>điều kiện và phân trang
        MT-->>FE: Blob hoặc lỗi
        FE->>BR: Lưu giay-nop-tien.xlsx khi thành công
    end
    Note over FE: Nút tải XML hàng loạt bị comment, không vẽ như thao tác đang hiển thị
```

**Căn cứ source:** [List giấy nộp tiền](../../../../src/app/giay-nop-tien/List.tsx), [DeclarationService](../../../../src/app/to-khai-thue/DeclarationService.tsx).

<a id="tax-07"></a>

## TAX-07. Đồng bộ giấy nộp tiền

**Mapping:** `TAX-07` — [Mô tả chức năng](../10-thue-dien-tu.md).

```mermaid
%%{init: {'theme': 'neutral', 'sequence': {'useMaxWidth': true, 'wrap': true, 'actorMargin': 35, 'messageMargin': 25}}}%%
sequenceDiagram
    autonumber
    actor U as Người dùng
    participant FE as Frontend mSMI
    participant MT as API crawl / mTax
    %% Chỉ thể hiện tương tác quan sát từ FE để tránh suy diễn cách backend xử lý.
    U->>FE: Mở Đồng bộ giấy nộp tiền và nhập ngày
    FE->>FE: Chặn thiếu tài khoản, ngày sai hoặc đang gửi
    alt Form không đạt
        FE-->>U: Báo validation hoặc chặn request lặp
    else Được phép gửi
        alt V1
            FE->>MT: POST api/v1/crawl/payment với payload V1
        else V2
            FE->>MT: POST api/v2/crawl/payment<br/>userId và ngày DD/MM/YYYY
        end
        MT-->>FE: statusCrawl, step và requestId
        FE->>FE: V2 giữ step gốc, mặc định 31 khi thiếu
        alt statusCrawl bằng 3
            FE->>MT: Reload danh sách
            FE->>FE: Dừng loading và guard
        else statusCrawl bằng 2
            FE-->>U: Thông báo lỗi
        else statusCrawl bằng 1
            loop Poll mỗi 5 giây theo retry 15 khi còn xử lý
                FE->>MT: check-status V1 hoặc api/v2/crawl/check-status
                MT-->>FE: Trạng thái mới
                FE->>FE: Xét thành công trước hết lượt, hoặc dừng nếu lỗi
            end
        end
    end
    opt Lỗi mạng, status lạ, hết lượt hoặc đóng cửa sổ
        FE->>FE: Dọn state và loading, dừng chờ
        FE-->>U: Thông báo theo nhánh
    end
    Note over FE,MT: Đóng cửa sổ không chứng minh job đã hủy, kiểm tra license trước mở đang bị comment
```

**Căn cứ source:** [Crup giấy nộp tiền](../../../../src/app/giay-nop-tien/Crup.tsx), [List](../../../../src/app/giay-nop-tien/List.tsx), [DeclarationService](../../../../src/app/to-khai-thue/DeclarationService.tsx).

