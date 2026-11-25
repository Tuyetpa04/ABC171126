# Sequence diagram — tra cứu và kiểm tra ngoài App

[Danh mục sơ đồ](README.md) · [Mô tả nghiệp vụ](../02-tra-cuu-va-kiem-tra-cong-khai.md)

<!-- Giữ mã luồng của tài liệu gốc để kiểm tra ánh xạ; các nhánh chỉ thể hiện hành vi FE và lời gọi API đã mô tả, không suy diễn xử lý nội bộ backend. -->

<a id="public-01"></a>

## PUBLIC-01. Xem thông tin hóa đơn hoặc XML

**Mapping:** `PUBLIC-01` — [Mô tả chức năng](../02-tra-cuu-va-kiem-tra-cong-khai.md).

```mermaid
%%{init: {'theme': 'neutral', 'sequence': {'useMaxWidth': true, 'wrap': true, 'actorMargin': 35, 'messageMargin': 25}}}%%
sequenceDiagram
    autonumber
    actor U as Người dùng
    participant FE as Frontend mSMI
    participant API as API mSMI
    participant BR as Trình duyệt
    %% Chỉ thể hiện tương tác quan sát từ FE để tránh suy diễn cách backend xử lý.
    U->>BR: Mở liên kết thông tin hóa đơn hoặc XML có id
    BR->>FE: Route và query
    alt Route invoice-info
        FE->>API: GET invoices/{id}/invoice-info
    else Route xml-info
        FE->>API: GET upload_xml_data/{id}
    end
    alt Có dữ liệu
        API-->>FE: Thông tin hóa đơn hoặc inspected_data
        FE->>FE: Ánh xạ trạng thái, bên mua/bán và chữ ký
        FE->>API: Tra cứu thông tin MST qua TaxCodeInfo
        API-->>FE: Dữ liệu tra cứu
        FE-->>U: Thông tin hóa đơn
        opt Chọn trạng thái hóa đơn
            U->>FE: Mở InvoiceStatus và nhập captcha
            FE->>API: Lấy captcha rồi query/guest-invoices
            API-->>FE: Kết quả tra cứu
            FE-->>U: Trạng thái theo response
        end
    else Request lỗi hoặc thiếu dữ liệu
        API-->>FE: Lỗi hoặc response không đủ dữ liệu
        FE-->>U: Xử lý lỗi hoặc không có nội dung để dựng
    end
    Note over FE: Form gán mã có khai báo nhưng thiếu renderPatchKey trong JSX
```

**Căn cứ source:** [Root router](../../../../src/index.tsx), [InvoiceInfo](../../../../src/pages/invoice-info/index.tsx), [InvoiceInfoService](../../../../src/pages/invoice-info/InvoiceInfoService.ts), [InvoiceStatus](../../../../src/pages/invoice-info/InvoiceStatus.tsx), [TaxCodeInfo](../../../../src/shared/components/TaxCodeInfo.tsx).

<a id="public-02"></a>

## PUBLIC-02. Xem thông tin chứng từ TNCN

**Mapping:** `PUBLIC-02` — [Mô tả chức năng](../02-tra-cuu-va-kiem-tra-cong-khai.md).

```mermaid
%%{init: {'theme': 'neutral', 'sequence': {'useMaxWidth': true, 'wrap': true, 'actorMargin': 35, 'messageMargin': 25}}}%%
sequenceDiagram
    autonumber
    actor U as Người dùng
    participant FE as Frontend mSMI
    participant API as API mSMI
    %% Chỉ thể hiện tương tác quan sát từ FE để tránh suy diễn cách backend xử lý.
    U->>FE: Mở chung-tu-info với query id
    FE->>FE: Đọc id
    alt Thiếu id
        FE-->>U: Thiếu mã chứng từ
    else Có id
        FE->>API: GET chung-tu-tncn/{id}/detail
        alt Promise thành công
            API-->>FE: view
            FE->>API: Tra cứu MST đơn vị và người nộp thuế
            API-->>FE: Thông tin trạng thái MST
            FE-->>U: Đơn vị, người nộp thuế, tiền và trạng thái
        else Request reject
            API-->>FE: Lỗi
            FE->>FE: Xóa view, đặt error
            FE-->>U: Không tải được thông tin chứng từ
        end
    end
```

**Căn cứ source:** [ChungTuInfo](../../../../src/pages/chung-tu-info/index.tsx), [ViewService](../../../../src/app/chung-tu-tncn/ChungTuTncnViewService.ts).

<a id="public-03"></a>

## PUBLIC-03. Tra cứu hóa đơn bằng thông tin và captcha

**Mapping:** `PUBLIC-03` — [Mô tả chức năng](../02-tra-cuu-va-kiem-tra-cong-khai.md).

```mermaid
%%{init: {'theme': 'neutral', 'sequence': {'useMaxWidth': true, 'wrap': true, 'actorMargin': 35, 'messageMargin': 25}}}%%
sequenceDiagram
    autonumber
    actor U as Người dùng
    participant FE as Frontend mSMI
    participant API as API mSMI
    %% Chỉ thể hiện tương tác quan sát từ FE để tránh suy diễn cách backend xử lý.
    U->>FE: Mở trang Kiểm tra hóa đơn
    FE->>API: GET /external_accounts/captcha
    API-->>FE: Khóa và nội dung captcha
    FE-->>U: Form thông tin hóa đơn và captcha
    U->>FE: Nhập dữ liệu và bấm tra cứu
    FE->>FE: Chuẩn hóa ký hiệu, kiểm tra tổng tiền, xóa kết quả cũ
    alt Dữ liệu không hợp lệ hoặc đang gửi
        FE-->>U: Thông báo hoặc chặn gửi lặp
    else Được phép tra cứu
        FE->>API: GET /query/guest-invoices với điều kiện và captcha
        alt Có tthai
            API-->>FE: Trạng thái, thông báo và dữ liệu liên quan
            FE-->>U: Kết quả sau ánh xạ
        else Có message hoặc không tìm thấy
            API-->>FE: Message hoặc response không có kết quả
            FE-->>U: Thông báo tương ứng
        else Request reject
            API-->>FE: Lỗi
            FE-->>U: Message lỗi và xử lý HTTP chung
        end
        FE->>API: Nạp captcha mới trong finally
        API-->>FE: Captcha mới
        FE->>FE: Gỡ submitting
    end
```

**Căn cứ source:** [Trang kiểm tra](../../../../src/pages/kiem-tra-hoa-don/index.tsx), [HDDTService](../../../../src/pages/kiem-tra-hoa-don/HDDTService.ts).

<a id="public-04"></a>

## PUBLIC-04. Tải XML lên để kiểm tra

**Mapping:** `PUBLIC-04` — [Mô tả chức năng](../02-tra-cuu-va-kiem-tra-cong-khai.md).

```mermaid
%%{init: {'theme': 'neutral', 'sequence': {'useMaxWidth': true, 'wrap': true, 'actorMargin': 35, 'messageMargin': 25}}}%%
sequenceDiagram
    autonumber
    actor U as Người dùng
    participant FE as Frontend mSMI
    participant API as API mSMI
    participant BR as Trình duyệt
    %% Chỉ thể hiện tương tác quan sát từ FE để tránh suy diễn cách backend xử lý.
    alt Chọn XML từ máy
        U->>FE: Chọn file
        FE->>BR: FileReader đọc nội dung
        BR-->>FE: Chuỗi XML
    else Chọn XML trong thư
        U->>FE: Bấm tệp XML
        FE->>FE: Giải mã base64 thành chuỗi
    end
    FE->>API: POST upload_xml_data với xmlContent
    alt Response có _id
        API-->>FE: ID dữ liệu XML
        FE->>BR: Mở iframe HTML và xml-info theo id
        FE-->>U: Cửa sổ kết quả kiểm tra
        opt In hóa đơn hoặc kết quả
            U->>FE: Chọn In
            FE->>BR: Mở URL HTML hoặc route xml-info
        end
    else Response không có _id
        API-->>FE: Response không đạt điều kiện
        FE-->>U: Đóng kết quả và showInvalid
    else Request reject
        API-->>FE: Lỗi HTTP
        FE-->>U: Xử lý lỗi chung
    end
    FE->>FE: Gỡ submitting
    Note over FE: Nút không có handler không được coi là bước nghiệp vụ hoạt động
```

**Căn cứ source:** [UploadXml](../../../../src/app/dashboard/UploadXml.tsx), [CheckXml](../../../../src/shared/components/check-xml/index.tsx), [CheckXmlService](../../../../src/shared/components/check-xml/CheckXmlService.ts).

