# Sequence diagram — danh mục hàng hóa và đối tượng

[Danh mục sơ đồ](README.md) · [Mô tả nghiệp vụ](../08-danh-muc.md)

<!-- Giữ mã luồng của tài liệu gốc để kiểm tra ánh xạ; các nhánh chỉ thể hiện hành vi FE và lời gọi API đã mô tả, không suy diễn xử lý nội bộ backend. -->

<a id="cat-01"></a>

## CAT-01. Xem và đồng bộ danh mục

**Mapping:** `CAT-01` — [Mô tả chức năng](../08-danh-muc.md).

```mermaid
%%{init: {'theme': 'neutral', 'sequence': {'useMaxWidth': true, 'wrap': true, 'actorMargin': 35, 'messageMargin': 25}}}%%
sequenceDiagram
    autonumber
    actor U as Người dùng
    participant FE as Frontend mSMI
    participant API as API mSMI
    %% Chỉ thể hiện tương tác quan sát từ FE để tránh suy diễn cách backend xử lý.
    U->>FE: Chọn tài khoản tại Hàng hóa hoặc Đối tượng
    alt Hàng hóa
        FE->>API: GET category/{account}/products
    else Đối tượng
        FE->>API: GET category/{account}/parties
    end
    API-->>FE: Danh sách tên, mã và phân trang
    FE-->>U: Bảng danh mục
    U->>FE: Bấm Đồng bộ
    alt Hàng hóa
        FE->>API: POST category/{account}/products/sync
    else Đối tượng
        FE->>API: POST category/{account}/parties/sync
    end
    alt Promise thành công
        API-->>FE: Response
        FE->>API: Làm mới danh sách theo handler
        API-->>FE: Dữ liệu danh mục
    else Request lỗi
        API-->>FE: Lỗi HTTP
        FE-->>U: Xử lý lỗi chung
    end
    Note over FE,API: Bấm đồng bộ không tự chứng minh công việc phía server đã hoàn tất
```

**Căn cứ source:** [Hàng hóa](../../../../src/app/danh-muc/hang-hoa/index.tsx), [Đối tượng](../../../../src/app/danh-muc/doi-tuong/index.tsx), [ProductService](../../../../src/app/danh-muc/hang-hoa/ProductService.ts), [PartyService](../../../../src/app/danh-muc/doi-tuong/PartyService.ts).

<a id="cat-02"></a>

## CAT-02. Thêm mã hàng hoặc mã đối tượng từ form/Excel

**Mapping:** `CAT-02` — [Mô tả chức năng](../08-danh-muc.md).

```mermaid
%%{init: {'theme': 'neutral', 'sequence': {'useMaxWidth': true, 'wrap': true, 'actorMargin': 35, 'messageMargin': 25}}}%%
sequenceDiagram
    autonumber
    actor U as Người dùng
    participant FE as Frontend mSMI
    participant API as API mSMI
    participant BR as Trình duyệt
    %% Chỉ thể hiện tương tác quan sát từ FE để tránh suy diễn cách backend xử lý.
    U->>FE: Mở Thêm mã hàng hoặc Thêm mã đối tượng
    FE-->>U: Bảng nhập nháp với dòng trống
    alt Nhập trực tiếp
        U->>FE: Sửa các ô
    else Import Excel
        U->>FE: Chọn file và cấu hình import
        FE->>BR: Đọc sheet
        BR-->>FE: Các dòng
        FE->>FE: Ánh xạ cột và nhãn đối tượng nếu có
    end
    U->>FE: Bấm Lưu
    FE->>FE: Lọc dòng có code, kiểm tra tài khoản kế toán và dữ liệu
    opt Danh mục đối tượng cần kiểm tra mã đã dùng
        FE->>API: getParties theo mã đầu vào
        API-->>FE: Dữ liệu đối chiếu
        FE->>FE: Kiểm tra trùng theo logic tên và mã
    end
    alt Dữ liệu hợp lệ
        FE->>API: POST category/{account}/batch-store-product-code<br/>hoặc batch-store-party-code với items
        API-->>FE: Kết quả lưu
        FE-->>U: Đóng cửa sổ và reload sau thành công
    else Validation lỗi
        FE-->>U: Báo lỗi và chưa lưu
    end
    opt Xóa dòng đang nhập
        U->>FE: Xóa dòng nháp
        FE-->>U: Xác nhận
        U->>FE: Đồng ý
        FE->>FE: Bỏ dòng khỏi tập nháp
    end
```

**Căn cứ source:** [CreateProduct](../../../../src/app/danh-muc/hang-hoa/CreateProduct.tsx), [CreateParty](../../../../src/app/danh-muc/doi-tuong/CreateParty.tsx), [ProductService](../../../../src/app/danh-muc/hang-hoa/ProductService.ts), [PartyService](../../../../src/app/danh-muc/doi-tuong/PartyService.ts).

<a id="cat-03"></a>

## CAT-03. Gán mã, sửa mã và gán tài khoản kế toán

**Mapping:** `CAT-03` — [Mô tả chức năng](../08-danh-muc.md).

```mermaid
%%{init: {'theme': 'neutral', 'sequence': {'useMaxWidth': true, 'wrap': true, 'actorMargin': 35, 'messageMargin': 25}}}%%
sequenceDiagram
    autonumber
    actor U as Người dùng
    participant FE as Frontend mSMI
    participant API as API mSMI
    %% Chỉ thể hiện tương tác quan sát từ FE để tránh suy diễn cách backend xử lý.
    U->>FE: Chọn thao tác danh mục
    alt Gán mã cho tên
        FE-->>U: Form gán mã
        U->>FE: Tìm mã
        FE->>API: findProducts hoặc findParties theo tài khoản
        API-->>FE: Gợi ý mã
        U->>FE: Chọn mã và lưu
        FE->>API: POST product-names/{id}/set-code<br/>hoặc party-names/{id}/set-code dưới category
    else Sửa mã đã gán
        FE-->>U: Form sửa mã
        U->>FE: Lưu thay đổi
        FE->>FE: Validation theo nghiệp vụ
        FE->>API: POST category/products/{id}/update-code<br/>hoặc category/parties/{id}/update-code
    else Gán tài khoản kế toán hoặc công nợ và nhãn
        FE->>FE: Kiểm tra các dòng đã có mã
        alt Có dòng chưa gán mã
            FE-->>U: Yêu cầu nhập mã trước
        else Tập dòng có mã hợp lệ
            FE-->>U: Form tài khoản kế toán hoặc công nợ, nhãn
            U->>FE: Lưu
            FE->>API: updateProduct hoặc updateParty
        end
    end
    Note over FE: Các nhánh lưu validation lỗi thì dừng trước API, thành công thì reload
    Note over FE: Nút gán mã đối tượng hàng loạt bị comment, gán từng dòng còn có handler
```

**Căn cứ source:** [Hàng hóa](../../../../src/app/danh-muc/hang-hoa/index.tsx), [Đối tượng](../../../../src/app/danh-muc/doi-tuong/index.tsx), [ProductService](../../../../src/app/danh-muc/hang-hoa/ProductService.ts), [PartyService](../../../../src/app/danh-muc/doi-tuong/PartyService.ts).

<a id="cat-04"></a>

## CAT-04. Đổi trạng thái sử dụng và kết xuất

**Mapping:** `CAT-04` — [Mô tả chức năng](../08-danh-muc.md).

```mermaid
%%{init: {'theme': 'neutral', 'sequence': {'useMaxWidth': true, 'wrap': true, 'actorMargin': 35, 'messageMargin': 25}}}%%
sequenceDiagram
    autonumber
    actor U as Người dùng
    participant FE as Frontend mSMI
    participant API as API mSMI
    participant BR as Trình duyệt
    %% Chỉ thể hiện tương tác quan sát từ FE để tránh suy diễn cách backend xử lý.
    alt Chọn Không sử dụng
        U->>FE: Chọn các tên danh mục
        FE->>FE: Kiểm tra tên chưa gán mã
        alt Có dòng đã gán mã
            FE-->>U: Báo không áp dụng
        else Đủ điều kiện
            FE-->>U: Xác nhận không sử dụng
            U->>FE: Đồng ý
            FE->>API: POST product-names/{id}/update<br/>hoặc party-names/{id}/update với hidden=true
            API-->>FE: Kết quả
            FE->>API: Reload danh sách
        end
    else Export Excel hàng hóa
        U->>FE: Export Excel
        loop Từng trang 500 dòng đến khi hết
            FE->>API: getProducts theo account và trang
            API-->>FE: Dữ liệu hàng hóa
        end
        FE->>BR: Tạo và lưu workbook theo cột
    else Export Excel đối tượng
        U->>FE: Export Excel
        FE->>API: getParties với query rỗng và trạng thái N
        API-->>FE: Dữ liệu đối tượng
        FE->>BR: Tạo và lưu workbook theo cột
    end
    Note over FE: hidden là cập nhật trạng thái, không mặc định xóa vật lý
```

**Căn cứ source:** [Hàng hóa](../../../../src/app/danh-muc/hang-hoa/index.tsx), [Đối tượng](../../../../src/app/danh-muc/doi-tuong/index.tsx), [XlsxService](../../../../src/service/XlsxService.ts).

