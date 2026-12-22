# Sequence diagram — hộp thư

[Danh mục sơ đồ](README.md) · [Mô tả nghiệp vụ](../07-hop-thu.md)

<!-- Giữ mã luồng của tài liệu gốc để kiểm tra ánh xạ; các nhánh chỉ thể hiện hành vi FE và lời gọi API đã mô tả, không suy diễn xử lý nội bộ backend. -->

<a id="mail-01"></a>

## MAIL-01. Thêm/sửa/xóa tài khoản email

**Mapping:** `MAIL-01` — [Mô tả chức năng](../07-hop-thu.md).

```mermaid
%%{init: {'theme': 'neutral', 'sequence': {'useMaxWidth': true, 'wrap': true, 'actorMargin': 35, 'messageMargin': 25}}}%%
sequenceDiagram
    autonumber
    actor U as Người dùng
    participant FE as Frontend mSMI
    participant API as API mSMI
    %% Chỉ thể hiện tương tác quan sát từ FE để tránh suy diễn cách backend xử lý.
    U->>FE: Mở tài khoản email
    FE->>API: GET email với lazyLoadEvent
    API-->>FE: Danh sách tài khoản
    alt Thêm hoặc sửa
        U->>FE: Chọn Gmail hoặc Email Server, nhập thông tin
        FE->>FE: Gmail gợi ý IMAP, 993, TLS<br/>Email Server cho nhập cấu hình
        U->>FE: Lưu
        FE->>FE: Validate email theo regex
        alt Email hợp lệ
            FE->>API: POST email hoặc PUT email/{id}
            API-->>FE: Kết quả lưu
            FE->>API: Reload sau thành công
        else Email không hợp lệ
            FE-->>U: Báo lỗi, không lưu
        end
    else Xóa tài khoản
        U->>FE: Chọn xóa
        FE-->>U: Cảnh báo dữ liệu liên quan và xác nhận
        opt Đồng ý
            U->>FE: Đồng ý
            FE->>API: DELETE email/{id}
            API-->>FE: Kết quả xóa
            FE->>API: Reload sau thành công
        end
    end
    Note over FE: Luồng hiện tại dùng mật khẩu ứng dụng, không tự thêm bước OAuth cũ
```

**Căn cứ source:** [Tài khoản email](../../../../src/app/hop-thu-email/tai-khoan/index.tsx), [EmailService](../../../../src/app/hop-thu-email/EmailService.ts), [EntityService](../../../../src/service/EntityService.ts), [App router](../../../../src/app/index.tsx).

<a id="mail-02"></a>

## MAIL-02. Xem thư và tệp đính kèm

**Mapping:** `MAIL-02` — [Mô tả chức năng](../07-hop-thu.md).

```mermaid
%%{init: {'theme': 'neutral', 'sequence': {'useMaxWidth': true, 'wrap': true, 'actorMargin': 35, 'messageMargin': 25}}}%%
sequenceDiagram
    autonumber
    actor U as Người dùng
    participant FE as Frontend mSMI
    participant API as API mSMI
    participant BR as Trình duyệt
    %% Chỉ thể hiện tương tác quan sát từ FE để tránh suy diễn cách backend xử lý.
    U->>FE: Mở Hộp thư đến và chọn tài khoản
    FE->>API: GET email
    API-->>FE: Tài khoản hộp thư
    FE->>API: GET email/email_messages<br/>account, hasMimeXml=true, tìm kiếm và phân trang
    API-->>FE: Danh sách thư
    U->>FE: Chọn một thư
    FE->>API: GET email/email_messages/{id}
    API-->>FE: Chi tiết thư và tệp
    FE-->>U: Nội dung thư ở cột trong trang
    alt Bấm tệp PDF
        U->>FE: Xem PDF
        FE->>FE: Giải mã base64 thành Blob
        FE->>BR: Object URL trong iframe dialog PDF
    else Bấm tệp XML
        U->>FE: Kiểm tra XML
        FE->>FE: Giải mã base64 thành chuỗi
        FE->>API: POST upload_xml_data
        API-->>FE: ID kết quả hoặc response không hợp lệ
        FE-->>U: Cửa sổ kết quả hoặc thông báo theo PUBLIC-04
    end
    Note over FE: Nội dung thư không phải dialog, chỉ tệp PDF và kết quả XML mở cửa sổ
```

**Căn cứ source:** [Hộp thư đến](../../../../src/app/hop-thu-email/hop-thu-den/index.tsx), [Content](../../../../src/app/hop-thu-email/hop-thu-den/Content.tsx), [EmailService](../../../../src/app/hop-thu-email/EmailService.ts).

<a id="mail-03"></a>

## MAIL-03. Xem lịch sử đồng bộ hộp thư

**Mapping:** `MAIL-03` — [Mô tả chức năng](../07-hop-thu.md).

```mermaid
%%{init: {'theme': 'neutral', 'sequence': {'useMaxWidth': true, 'wrap': true, 'actorMargin': 35, 'messageMargin': 25}}}%%
sequenceDiagram
    autonumber
    actor U as Người dùng
    participant FE as Frontend mSMI
    participant API as API mSMI
    %% Chỉ thể hiện tương tác quan sát từ FE để tránh suy diễn cách backend xử lý.
    U->>FE: Mở lịch sử đồng bộ hộp thư
    FE->>API: GET email để chọn tài khoản
    API-->>FE: Danh sách tài khoản
    U->>FE: Chọn tài khoản, lọc hoặc chuyển trang
    FE->>API: GET email/sync với lazyLoadEvent
    alt Request thành công
        API-->>FE: Các lần đồng bộ
        FE-->>U: Thời gian, query, trạng thái, ghi chú và số lượng
    else Request lỗi
        API-->>FE: Lỗi HTTP
        FE-->>U: Xử lý lỗi chung
    end
    Note over FE: Trang này xem lịch sử, chưa ghi nhận nút phát đồng bộ mới
```

**Căn cứ source:** [Nhật ký](../../../../src/app/hop-thu-email/dong-bo/index.tsx), [EmailService](../../../../src/app/hop-thu-email/EmailService.ts).

