# Sequence diagram — quản lý và tải hóa đơn

[Danh mục sơ đồ](README.md) · [Mô tả nghiệp vụ](../04-hoa-don.md)

<!-- Giữ mã luồng của tài liệu gốc để kiểm tra ánh xạ; các nhánh chỉ thể hiện hành vi FE và lời gọi API đã mô tả, không suy diễn xử lý nội bộ backend. -->

<a id="inv-01"></a>

## INV-01. Tìm kiếm và xem tổng tiền

**Mapping:** `INV-01` — [Mô tả chức năng](../04-hoa-don.md).

```mermaid
%%{init: {'theme': 'neutral', 'sequence': {'useMaxWidth': true, 'wrap': true, 'actorMargin': 35, 'messageMargin': 25}}}%%
sequenceDiagram
    autonumber
    actor U as Người dùng
    participant FE as Frontend mSMI
    participant API as API mSMI
    %% Chỉ thể hiện tương tác quan sát từ FE để tránh suy diễn cách backend xử lý.
    U->>FE: Mở hóa đơn mua vào hoặc bán ra
    FE->>API: Nạp tài khoản và nhãn
    API-->>FE: Dữ liệu lựa chọn
    U->>FE: Chọn tài khoản, điều kiện rồi Tìm
    FE->>FE: validateSearchForm, xóa chọn dòng và tổng cũ
    alt Bộ lọc hợp lệ
        FE->>API: GET invoices/account/{account}/type/{type}<br/>lazyLoadEvent là JSON string
        API-->>FE: Danh sách và phân trang
        FE-->>U: Bảng hóa đơn
        opt Bấm Xem tổng tiền
            U->>FE: Xem tổng tiền
            FE->>API: GET invoices/account/{account}/type/{type}/aggs
            API-->>FE: Số tổng hợp
            FE-->>U: Tổng tiền theo bộ lọc
        end
    else Bộ lọc lỗi
        FE-->>U: Báo validation và không truy vấn
    end
    Note over FE: type=sold hoặc purchase quyết định ngữ cảnh bên mua/bán
```

**Căn cứ source:** [List](../../../../src/app/hoa-don/List.tsx), [InvoicesService](../../../../src/app/hoa-don/InvoicesService.ts), [lazyLoadEvent](../../../../src/service/lazyLoadEvent.ts).

<a id="inv-02"></a>

## INV-02. Xem, in và cập nhật PDF hóa đơn

**Mapping:** `INV-02` — [Mô tả chức năng](../04-hoa-don.md).

```mermaid
%%{init: {'theme': 'neutral', 'sequence': {'useMaxWidth': true, 'wrap': true, 'actorMargin': 35, 'messageMargin': 25}}}%%
sequenceDiagram
    autonumber
    actor U as Người dùng
    participant FE as Frontend mSMI
    participant API as API mSMI
    participant BR as Trình duyệt
    %% Chỉ thể hiện tương tác quan sát từ FE để tránh suy diễn cách backend xử lý.
    U->>FE: Chọn Xem hóa đơn
    opt Thiếu detail_id hoặc chi tiết hàng hóa
        FE->>API: POST crawl-api/build-request với crawlType=detail
        API-->>FE: Kết quả crawl
        FE->>FE: Chờ theo handler trước khi mở View
    end
    FE->>FE: Kiểm tra metadata PDF bằng helper
    alt PDF được helper coi là sẵn sàng
        FE->>BR: Mở iframe PDF
    else Cần quyết định tiếp
        FE->>API: GET invoices/{id}/search-hint
        API-->>FE: Thông tin tra cứu hoặc lỗi
        FE->>FE: Ghép mã và nhà cung cấp, quyết định điều kiện crawl
        alt Đủ điều kiện lấy PDF
            FE->>API: GET invoices/{id}/pdf
            alt Crawl thành công
                API-->>FE: Metadata kết quả
                FE->>FE: Cập nhật state và làm mới iframe/list
            else NOT_FOUND hoặc request lỗi
                API-->>FE: NOT_FOUND hoặc lỗi
                FE->>FE: Vẫn chọn chế độ PDF theo handler
            end
            FE->>BR: Hiển thị iframe PDF
        else Không đủ điều kiện tự lấy PDF
            FE->>BR: Hiển thị iframe HTML
        end
    end
    opt Cập nhật PDF nhà cung cấp
        U->>FE: Chọn file PDF và lưu
        FE->>FE: Kiểm tra MIME PDF
        FE->>API: POST invoices/{id}/attachments<br/>attachment, account, purpose=pdf
        API-->>FE: Kết quả upload
        FE->>BR: Làm mới iframe
    end
    opt In từ danh sách
        U->>FE: Chọn In
        FE->>FE: Crawl chi tiết trước nếu thiếu, dừng nếu lỗi
        FE->>BR: Mở download/pdf hoặc download/invoice.html theo metadata
    end
```

**Căn cứ source:** [List](../../../../src/app/hoa-don/List.tsx), [View](../../../../src/app/hoa-don/View.tsx), [quyết định PDF](../../../../src/app/hoa-don/view-original-pdf.ts), [InvoicesService](../../../../src/app/hoa-don/InvoicesService.ts).

<a id="inv-03"></a>

## INV-03. Xem và tải XML một hóa đơn

**Mapping:** `INV-03` — [Mô tả chức năng](../04-hoa-don.md).

```mermaid
%%{init: {'theme': 'neutral', 'sequence': {'useMaxWidth': true, 'wrap': true, 'actorMargin': 35, 'messageMargin': 25}}}%%
sequenceDiagram
    autonumber
    actor U as Người dùng
    participant FE as Frontend mSMI
    participant API as API mSMI
    participant BR as Trình duyệt
    %% Chỉ thể hiện tương tác quan sát từ FE để tránh suy diễn cách backend xử lý.
    alt Chọn Xem XML
        U->>FE: Xem XML một hóa đơn
        FE->>API: GET export/xml-single?id={id}
        API-->>FE: Dữ liệu tệp
        FE->>BR: Tạo Blob XML và mở tab
    else Chọn Tải XML
        U->>FE: Tải XML một hóa đơn
        alt Không có ngày ký và hthdon bằng 2
            FE-->>U: Báo hóa đơn không mã gửi theo bảng tổng hợp, dừng
        else Đã có item.xml
            FE->>API: POST export/xml với một id
            alt Có file
                API-->>FE: Blob và tên file
                FE->>BR: saveAs
            else Lỗi blob có status=401 và account
                API-->>FE: Payload yêu cầu kết nối lại CQT
                FE-->>U: Mở form đăng nhập CQT
            else Lỗi khác
                API-->>FE: Lỗi tải
                FE-->>U: Thông báo lỗi
            end
        else Thiếu item.xml
            FE->>API: POST crawl-api/build-request với crawlType=xml
            API-->>FE: Kết quả crawl
            alt Helper nhận diện thành công XML
                loop Thử tải tối đa 10 lần khi còn cần chờ
                    FE->>API: POST export/xml
                    API-->>FE: File và metadata hoặc chưa sẵn sàng
                    FE->>FE: Chờ 1500 ms giữa các lượt cần chờ
                end
                FE->>BR: Lưu kết quả tải được
            else Không nhận diện được XML thành công
                FE-->>U: Báo không nhận được XML
            end
        end
    end
```

**Căn cứ source:** [List](../../../../src/app/hoa-don/List.tsx), [ExportService](../../../../src/app/hoa-don/ExportService.ts), [invoice-xml-crawl](../../../../src/app/hoa-don/invoice-xml-crawl.ts).

<a id="inv-04"></a>

## INV-04. Tải XML/PDF hàng loạt

**Mapping:** `INV-04` — [Mô tả chức năng](../04-hoa-don.md).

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
    U->>FE: Chọn nhiều hóa đơn và tải XML hoặc PDF
    FE->>FE: Chia nhóm đủ dữ liệu, thiếu dữ liệu và XML bảng tổng hợp
    alt Có dữ liệu thiếu
        FE->>DL: Mở danh sách hóa đơn tải XML hoặc PDF
        DL-->>U: Nhóm đã sẵn sàng và nhóm cần bổ sung
        U->>DL: Chọn đồng bộ phần thiếu
        DL->>API: Crawl theo callback của wrapper XML hoặc PDF
        API-->>DL: Kết quả từng dòng
        DL-->>U: Cập nhật trạng thái và lý do
        U->>DL: Bấm tải phần đã sẵn sàng
        opt Vẫn còn dòng chưa đủ
            DL-->>U: Hỏi xác nhận tải một phần
            U->>DL: Đồng ý hoặc hủy
        end
        opt Được phép tải
            DL->>API: export/xml hoặc invoices/batch-download/pdf
            API-->>DL: Blob và metadata nếu có
            DL->>BR: Lưu tệp
        end
    else XML có nhóm bảng tổng hợp bị bỏ qua
        alt Còn XML tải được
            FE-->>U: Xác nhận tiếp tục tải các dòng hợp lệ
            U->>FE: Đồng ý
            FE->>API: POST export/xml với nhóm tải được
            API-->>FE: File
            FE->>BR: Lưu ZIP
        else Không còn dòng tải được
            FE-->>U: Báo số hóa đơn bị bỏ qua
        end
    else Tất cả dòng hợp lệ đã đủ dữ liệu
        FE->>API: Tải XML hoặc PDF theo handler
        API-->>FE: Tệp
        FE->>BR: Lưu trực tiếp, không mở cửa sổ xử lý dữ liệu thiếu
    end
    opt Đóng cửa sổ khi đang đồng bộ
        U->>DL: Đóng
        DL-->>U: Xác nhận ở lại hoặc đóng và dừng
    end
```

**Căn cứ source:** [List](../../../../src/app/hoa-don/List.tsx), [XML wrapper](../../../../src/app/hoa-don/BulkDownloadXmlDialog.tsx), [PDF wrapper](../../../../src/app/hoa-don/BulkDownloadPdfDialog.tsx), [cửa sổ chung](../../../../src/app/shared/components/SharedBulkDownloadDialog.tsx), [helper tải XML](../../../../src/app/hoa-don/invoice-xml-crawl.ts).

<a id="inv-05"></a>

## INV-05. Ghi chú, tệp, nhãn và ngày kê khai

**Mapping:** `INV-05` — [Mô tả chức năng](../04-hoa-don.md).

```mermaid
%%{init: {'theme': 'neutral', 'sequence': {'useMaxWidth': true, 'wrap': true, 'actorMargin': 35, 'messageMargin': 25}}}%%
sequenceDiagram
    autonumber
    actor U as Người dùng
    participant FE as Frontend mSMI
    participant API as API mSMI
    %% Chỉ thể hiện tương tác quan sát từ FE để tránh suy diễn cách backend xử lý.
    U->>FE: Chọn thao tác trên hóa đơn hoặc nhóm dòng
    alt Ghi chú
        FE-->>U: Form ghi chú
        U->>FE: Lưu
        FE->>API: PATCH invoices/{id}/comment
    else Tệp đính kèm
        FE->>API: GET invoices/{id}/attachments
        API-->>FE: Danh sách tệp
        U->>FE: Thêm tệp, sửa mô tả hoặc xóa
        FE->>API: POST, PUT hoặc DELETE endpoint attachments tương ứng
    else Gán nhãn
        FE-->>U: Cửa sổ chọn nhãn
        opt Tạo nhãn mới
            U->>FE: Nhập và lưu nhãn
            FE->>API: POST invoices/tags
            API-->>FE: Nhãn mới
        end
        U->>FE: Lưu gán nhãn
        FE->>API: PATCH invoices/{id}/tags
    else Gán ngày kê khai
        FE-->>U: Cửa sổ chọn ngày và thông tin kê khai
        U->>FE: Lưu
        FE->>API: PATCH invoices/{id}/nkekhai
    else Hủy kê khai hoặc ẩn cảnh báo
        FE-->>U: Xác nhận thao tác nhóm
        U->>FE: Đồng ý
        FE->>API: Các PATCH nkekhai hoặc hide_status, chờ Promise.all
    else Xem hóa đơn liên quan
        FE->>FE: Kiểm tra trạng thái thuộc nhánh cho phép
        FE->>API: Lấy thông tin và hóa đơn liên quan
        API-->>FE: Dữ liệu liên quan
        FE-->>U: Cửa sổ Relative, cho chọn xem hóa đơn
    end
    Note over FE,API: Nhánh lưu chỉ reload sau promise thành công, không suy ra rollback nhóm khi lỗi
```

**Căn cứ source:** [Comment](../../../../src/app/hoa-don/Comment.tsx), [Attachment](../../../../src/app/hoa-don/Attachment.tsx), [Tags](../../../../src/app/hoa-don/Tags.tsx), [ngày kê khai](../../../../src/app/hoa-don/SetDateOfInvoiceDeclaration.tsx), [Relative](../../../../src/app/hoa-don/Relative.tsx), [List](../../../../src/app/hoa-don/List.tsx), [InvoicesService](../../../../src/app/hoa-don/InvoicesService.ts).

<a id="inv-06"></a>

## INV-06. Tra cứu MST và CMND/CCCD

**Mapping:** `INV-06` — [Mô tả chức năng](../04-hoa-don.md).

```mermaid
%%{init: {'theme': 'neutral', 'sequence': {'useMaxWidth': true, 'wrap': true, 'actorMargin': 35, 'messageMargin': 25}}}%%
sequenceDiagram
    autonumber
    actor U as Người dùng
    participant FE as Frontend mSMI
    participant API as API mSMI
    participant EXT as API tra cứu M-Invoice
    participant BR as Trình duyệt
    %% Chỉ thể hiện tương tác quan sát từ FE để tránh suy diễn cách backend xử lý.
    U->>FE: Chọn tab MST hoặc CMND/CCCD
    alt Nhập trực tiếp hoặc nhận danh sách từ hóa đơn
        U->>FE: Cung cấp định danh hoặc mở query điều kiện hóa đơn
        opt Có query lấy MST từ hóa đơn
            FE->>API: InvoicesService.getTaxCodes
            API-->>FE: Danh sách MST
        end
    else Import Excel
        U->>FE: Chọn file và dòng bắt đầu
        FE->>BR: Đọc sheet qua XlsxService
        BR-->>FE: Các giá trị đầu vào
    end
    alt Giá trị đã có trong cache
        FE->>FE: Dùng dữ liệu đã tra tại component
    else Tra MST
        FE->>API: GET category/public/dsdkts/{mst}/manager
        API-->>FE: Thông tin MST hoặc không tìm thấy
        FE->>FE: Chuẩn hóa địa chỉ và trạng thái
    else Tra CMND/CCCD
        FE->>API: searchCMNDv2 qua proxy
        alt Request resolve
            API-->>FE: Có MST hoặc không tìm thấy
            FE->>FE: Ánh xạ kết quả, không fallback khi chỉ thiếu MST
        else Request reject
            API-->>FE: Lỗi proxy
            FE->>EXT: searchCMND
            EXT-->>FE: Kết quả hoặc lỗi
        end
    end
    FE-->>U: Bảng kết quả tra cứu
    opt Chọn xuất Excel
        U->>FE: Xuất kết quả
        FE->>BR: Tạo và lưu workbook khi có dữ liệu
    end
```

**Căn cứ source:** [MST](../../../../src/app/hoa-don/kiem-tra-mst/MST.tsx), [CCCD](../../../../src/app/hoa-don/kiem-tra-mst/CCCD.tsx), [TaxCodeService](../../../../src/service/TaxCodeService.ts), [MstMivService](../../../../src/service/MstMivService.ts).

<a id="inv-07"></a>

## INV-07. Quản lý nhãn và xem thông báo sai sót

**Mapping:** `INV-07` — [Mô tả chức năng](../04-hoa-don.md).

```mermaid
%%{init: {'theme': 'neutral', 'sequence': {'useMaxWidth': true, 'wrap': true, 'actorMargin': 35, 'messageMargin': 25}}}%%
sequenceDiagram
    autonumber
    actor U as Người dùng
    participant FE as Frontend mSMI
    participant API as API mSMI
    participant BR as Trình duyệt
    %% Chỉ thể hiện tương tác quan sát từ FE để tránh suy diễn cách backend xử lý.
    alt Quản lý nhãn hóa đơn
        U->>FE: Mở danh sách nhãn
        FE->>API: GET invoices/tags
        API-->>FE: Danh sách nhãn
        alt Thêm hoặc sửa
            U->>FE: Mở form, nhập tên và lưu
            FE->>API: POST invoices/tags hoặc PUT invoices/tags/{id}
            API-->>FE: Kết quả lưu
        else Xóa
            U->>FE: Chọn xóa
            FE-->>U: Xác nhận xóa nhãn
            opt Đồng ý
                U->>FE: Đồng ý
                FE->>API: DELETE invoices/tags/{id}
                API-->>FE: Kết quả xóa
            end
        end
        FE->>API: Reload danh sách sau thành công
    else Xem thông báo sai sót
        U->>FE: Chọn tài khoản, loại và khoảng ngày
        FE->>API: GET hdtbssrses theo bộ lọc
        API-->>FE: Danh sách thông báo
        U->>FE: Chọn một thông báo
        FE->>BR: Iframe hdtbssrses/{id}/tbss-html
        opt In thông báo
            U->>FE: Bấm In
            FE->>BR: Mở cùng URL HTML trong cửa sổ in
        end
    end
```

**Căn cứ source:** [Nhãn](../../../../src/app/hoa-don/nhan-gan/index.tsx), [TagsService](../../../../src/app/hoa-don/nhan-gan/TagsService.ts), [danh sách thông báo](../../../../src/app/hoa-don/tbss/index.tsx), [ThongBaoSS](../../../../src/app/hoa-don/tbss/ThongBaoSS.tsx).

