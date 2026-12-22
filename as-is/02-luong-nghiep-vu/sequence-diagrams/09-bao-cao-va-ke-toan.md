# Sequence diagram — báo cáo, kết xuất và tờ khai 01/GTGT

[Danh mục sơ đồ](README.md) · [Mô tả nghiệp vụ](../09-bao-cao-va-ke-toan.md)

<!-- Giữ mã luồng của tài liệu gốc để kiểm tra ánh xạ; các nhánh chỉ thể hiện hành vi FE và lời gọi API đã mô tả, không suy diễn xử lý nội bộ backend. -->

<a id="report-01"></a>

## REPORT-01. Xem và xuất bảng kê hóa đơn

**Mapping:** `REPORT-01` — [Mô tả chức năng](../09-bao-cao-va-ke-toan.md).

```mermaid
%%{init: {'theme': 'neutral', 'sequence': {'useMaxWidth': true, 'wrap': true, 'actorMargin': 35, 'messageMargin': 25}}}%%
sequenceDiagram
    autonumber
    actor U as Người dùng
    participant FE as Frontend mSMI
    participant API as API mSMI
    participant BR as Trình duyệt
    %% Chỉ thể hiện tương tác quan sát từ FE để tránh suy diễn cách backend xử lý.
    U->>FE: Mở bảng kê bán ra, mua vào hoặc điều chỉnh/thay thế
    FE->>FE: Truyền cấu hình trang vào BangKe chung
    U->>FE: Chọn tài khoản, kỳ/ngày và bộ lọc
    alt Thiếu account hoặc validation lỗi
        FE-->>U: Bảng rỗng hoặc thông báo, chưa truy vấn hợp lệ
    else Bộ lọc hợp lệ
        alt Bảng kê thường
            FE->>API: GET report/bang-ke/{sold hoặc purchase}
        else Hóa đơn mua vào điều chỉnh/thay thế
            FE->>API: GET report/hoa-don-dc-tt/purchase
        end
        API-->>FE: Danh sách, phân trang và aggs nếu có
        FE-->>U: Bảng và tổng hợp theo response
        opt Kết xuất
            U->>FE: Chọn kết xuất
            FE->>API: Truy vấn dữ liệu cho xuất theo handler
            API-->>FE: Dữ liệu xuất
            FE->>BR: XlsxService tạo và lưu Excel
        end
    end
    Note over FE: Bảng kê rỗng không xác nhận doanh nghiệp không có hóa đơn
```

**Căn cứ source:** [BangKe](../../../../src/app/bao-cao/BangKe.tsx), [bán ra](../../../../src/app/bao-cao/bang-ke-ban-ra/index.tsx), [mua vào](../../../../src/app/bao-cao/bang-ke-mua-vao/index.tsx), [điều chỉnh/thay thế](../../../../src/app/bao-cao/hoa-don-mua-dc-tt/index.tsx), [ReportService](../../../../src/app/bao-cao/ReportService.ts).

<a id="report-02"></a>

## REPORT-02. Kết xuất bảng kê theo mẫu kế toán

**Mapping:** `REPORT-02` — [Mô tả chức năng](../09-bao-cao-va-ke-toan.md).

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
    U->>FE: Chọn tài khoản, kỳ, loại, nhãn và cấu hình xuất
    FE->>API: Nạp tài khoản, nhãn và config/export_excel_config
    API-->>FE: Dữ liệu lựa chọn
    U->>FE: Thực hiện xuất bảng kê kế toán
    FE->>FE: Validation form
    FE->>API: ReportService.getBangKe theo điều kiện JSON
    alt Không có items
        API-->>FE: Danh sách rỗng
        FE-->>U: Không tìm thấy hóa đơn
    else Có hóa đơn
        API-->>FE: Các hóa đơn
        FE->>FE: Kiểm tra điều kiện thiếu detail và detail_id
        alt Có hóa đơn thiếu chi tiết
            FE->>DL: Mở Các hóa đơn thiếu chi tiết
            U->>DL: Chọn đồng bộ
            DL->>API: Crawl detail theo handler hoặc mở DialogSyncInvoiceNow
            API-->>DL: Kết quả từng yêu cầu
            DL-->>U: Số thành công, giữ các dòng lỗi nếu có
            Note over DL: Đồng bộ xong không tự đồng nghĩa đã xuất file
            U->>FE: Thực hiện lại xuất khi dữ liệu sẵn sàng
        else Không có dòng thiếu
            FE->>FE: Ánh xạ cột, hàng hóa và thông tin kế toán
            FE->>BR: XlsxService tạo và lưu Excel
        end
    end
```

**Căn cứ source:** [BangKePmkt](../../../../src/app/bao-cao/bang-ke-pmkt/index.tsx), [FailInvoice](../../../../src/app/bao-cao/bang-ke-pmkt/config/FailInvoice.tsx), [ExcelConfigService](../../../../src/app/bao-cao/bang-ke-pmkt/config/ExcelConfigService.ts), [XlsxService](../../../../src/service/XlsxService.ts).

<a id="report-03"></a>

## REPORT-03. Cấu hình mẫu/cột xuất kế toán

**Mapping:** `REPORT-03` — [Mô tả chức năng](../09-bao-cao-va-ke-toan.md).

```mermaid
%%{init: {'theme': 'neutral', 'sequence': {'useMaxWidth': true, 'wrap': true, 'actorMargin': 35, 'messageMargin': 25}}}%%
sequenceDiagram
    autonumber
    actor U as Người dùng
    participant FE as Frontend mSMI
    participant API as API mSMI
    %% Chỉ thể hiện tương tác quan sát từ FE để tránh suy diễn cách backend xử lý.
    U->>FE: Mở cấu hình xuất bảng kê kế toán
    FE->>API: GET config/export_excel_config
    API-->>FE: Danh sách cấu hình
    alt Thêm hoặc sửa cấu hình
        U->>FE: Mở form, chọn trường, tiêu đề và số thập phân
        FE->>API: POST entity hoặc PUT config/export_excel_config/{id}
        API-->>FE: Kết quả lưu
        FE->>API: Nạp lại danh sách
    else Xóa cấu hình
        U->>FE: Chọn xóa
        FE-->>U: Hỏi xác nhận
        opt Đồng ý
            U->>FE: Xác nhận
            FE->>API: DELETE config/export_excel_config/{id}
            API-->>FE: Kết quả
            FE->>API: Nạp lại danh sách
        end
    else Sắp xếp cấu hình
        U->>FE: Kéo sắp xếp dòng
        FE->>FE: Lọc ids theo type và user hiện tại
        FE->>API: POST config/export_excel_config/sort
        API-->>FE: Kết quả
    else Admin sửa Trường dữ liệu
        U->>FE: Mở tab Trường dữ liệu
        FE->>API: GET config/export_excel_config/base
        API-->>FE: Trường cơ sở
        U->>FE: Sửa hoặc sắp xếp ô rồi Lưu
        FE->>API: PUT config/export_excel_config/base
        API-->>FE: Kết quả
    end
```

**Căn cứ source:** [ExportExcelConfig](../../../../src/app/bao-cao/bang-ke-pmkt/config/ExportExcelConfig.tsx), [Config](../../../../src/app/bao-cao/bang-ke-pmkt/config/Config.tsx), [Crup](../../../../src/app/bao-cao/bang-ke-pmkt/config/Crup.tsx), [Base](../../../../src/app/bao-cao/bang-ke-pmkt/config/Base.tsx), [ExcelConfigService](../../../../src/app/bao-cao/bang-ke-pmkt/config/ExcelConfigService.ts).

<a id="report-04"></a>

## REPORT-04. Lập, sửa, xóa và xuất tờ khai 01/GTGT

**Mapping:** `REPORT-04` — [Mô tả chức năng](../09-bao-cao-va-ke-toan.md).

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
    U->>FE: Mở Tờ khai 01/GTGT và chọn tài khoản
    opt Cấu hình hồ sơ kê khai
        U->>FE: Mở cấu hình đơn vị và cơ quan thuế
        FE->>API: GET report/tax-authorities theo tìm kiếm
        API-->>FE: Cơ quan thuế
        U->>FE: Lưu cấu hình
        FE->>API: PATCH external_accounts/{id}/config/to_khai_thue_01
        API-->>FE: Kết quả
    end
    alt Lập mới
        U->>FE: Thêm và chọn kỳ tính thuế
        FE->>API: report/to-khai-thue-01/data/purchase và data/sold
        API-->>FE: Hóa đơn đầu vào
        alt Có hóa đơn thiếu chi tiết
            FE->>DL: Mở danh sách hóa đơn thiếu
            U->>DL: Đồng bộ phần thiếu
            DL->>API: Crawl detail
            API-->>DL: Kết quả từng dòng
            DL-->>U: Dòng lỗi hoặc kết thúc xử lý thiếu
        else Có dữ liệu để mở form
            FE-->>U: Form tờ khai, bảng kê và phụ lục theo nhánh
        end
    else Sửa hồ sơ
        U->>FE: Chọn sửa
        FE-->>U: Form tờ khai từ hồ sơ hiện có
    end
    opt Lưu form
        U->>FE: Kiểm tra chỉ tiêu và Lưu
        FE->>FE: Validation theo form
        FE->>API: POST report/to-khai-thue-01 hoặc PUT .../{id}
        API-->>FE: Hồ sơ lưu được hoặc lỗi
        FE-->>U: Kết quả theo handler
    end
    alt Tải XML
        U->>FE: Chọn tải XML hồ sơ
        FE->>API: GET report/to-khai-thue-01/{id}/download-xml
        API-->>FE: Blob
        FE->>BR: Lưu file theo MST và kỳ
    else Xóa
        U->>FE: Chọn xóa, đồng ý xác nhận
        FE->>API: DELETE report/to-khai-thue-01/{id}
        API-->>FE: Kết quả
        FE->>API: Reload sau thành công
    end
    Note over FE,API: Luồng lập hồ sơ không có bước nộp hồ sơ tới CQT
```

**Căn cứ source:** [Trang tờ khai](../../../../src/app/bao-cao/to-khai-thue/index.tsx), [PreCreate](../../../../src/app/bao-cao/to-khai-thue/PreCreate.tsx), [Crup](../../../../src/app/bao-cao/to-khai-thue/Crup.tsx), [ReportService](../../../../src/app/bao-cao/ReportService.ts).

<a id="report-05"></a>

## REPORT-05. Biểu đồ và tổng hợp thuế suất

**Mapping:** `REPORT-05` — [Mô tả chức năng](../09-bao-cao-va-ke-toan.md).

```mermaid
%%{init: {'theme': 'neutral', 'sequence': {'useMaxWidth': true, 'wrap': true, 'actorMargin': 35, 'messageMargin': 25}}}%%
sequenceDiagram
    autonumber
    actor U as Người dùng
    participant FE as Frontend mSMI
    participant API as API mSMI
    participant BR as Trình duyệt
    %% Chỉ thể hiện tương tác quan sát từ FE để tránh suy diễn cách backend xử lý.
    alt Biểu đồ mua bán
        U->>FE: Chọn tài khoản tại trang biểu đồ
        FE->>API: GET report/line-data theo account
        API-->>FE: Dữ liệu biểu đồ
        FE-->>U: Biểu đồ mua vào và bán ra
    else Tổng hợp thuế suất
        U->>FE: Chọn tài khoản và áp dụng cửa sổ lọc
        FE->>API: GET report/bao-cao-tong-hop-theo-thue-suat/{type}
        API-->>FE: Dữ liệu tổng hợp đầu vào
        FE->>FE: Lập nhóm thuế suất theo logic tại trang
        FE-->>U: Bảng theo thuế suất
        opt Xuất Excel
            U->>FE: Chọn xuất
            FE->>FE: Dựng mảng theo nhóm từ state
            FE->>BR: XlsxService tạo và lưu file
        end
    end
    Note over FE,API: Lỗi request đi qua xử lý HTTP chung, chưa kiểm chứng quy tắc thuế phía BE
```

**Căn cứ source:** [Biểu đồ](../../../../src/app/bao-cao/bieu-do-hoa-don/index.tsx), [tổng hợp thuế suất](../../../../src/app/bao-cao/bao-cao-tong-hop-theo-thue-suat/index.tsx), [DashboardService](../../../../src/app/dashboard/DashboardService.ts), [ReportService](../../../../src/app/bao-cao/ReportService.ts).

<a id="report-06"></a>

## REPORT-06. Tình trạng doanh nghiệp

**Mapping:** `REPORT-06` — [Mô tả chức năng](../09-bao-cao-va-ke-toan.md).

```mermaid
%%{init: {'theme': 'neutral', 'sequence': {'useMaxWidth': true, 'wrap': true, 'actorMargin': 35, 'messageMargin': 25}}}%%
sequenceDiagram
    autonumber
    actor U as Người dùng
    participant FE as Frontend mSMI
    participant API as API mSMI
    participant BR as Trình duyệt
    %% Chỉ thể hiện tương tác quan sát từ FE để tránh suy diễn cách backend xử lý.
    U->>FE: Chọn tài khoản và lọc MST hoặc tình trạng
    FE->>API: GET report/account/{account}/tax-codes<br/>và các API overview theo component
    API-->>FE: Danh sách và thống kê
    FE-->>U: Tình trạng doanh nghiệp
    alt Kiểm tra lại
        U->>FE: Bấm Kiểm tra lại
        FE->>API: POST report/account/{account}/tax-codes/sync
        API-->>FE: Kết quả
        FE->>API: Reload danh sách
    else Xem hóa đơn doanh nghiệp
        U->>FE: Mở hóa đơn của dòng doanh nghiệp
        FE->>API: Lấy danh sách hóa đơn tương ứng
        API-->>FE: Các hóa đơn
        FE-->>U: Cửa sổ Invoices
        U->>FE: Chọn Xem hóa đơn
        FE-->>U: Mở View theo luồng INV-02
    else Export Excel
        U->>FE: Export Excel
        FE->>FE: Bỏ first, rows và page khỏi query hiện tại
        FE->>API: getTaxCodes theo query xuất
        API-->>FE: Dữ liệu
        alt Có dòng
            FE->>BR: Tạo và lưu Excel theo cột
        else Không có dòng
            FE-->>U: Không tìm thấy dữ liệu
        end
    end
```

**Căn cứ source:** [Trang doanh nghiệp](../../../../src/app/bao-cao/tinh-trang-doanh-nghiep/index.tsx), [TaxCodeStatus](../../../../src/app/bao-cao/tinh-trang-doanh-nghiep/TaxCodeStatus.tsx), [Invoices](../../../../src/app/bao-cao/tinh-trang-doanh-nghiep/Invoices.tsx), [TaxCodeInfoService](../../../../src/app/bao-cao/tinh-trang-doanh-nghiep/TaxCodeInfoService.ts).

<a id="report-07"></a>

## REPORT-07. Mức sử dụng và báo cáo chứng từ TNCN

**Mapping:** `REPORT-07` — [Mô tả chức năng](../09-bao-cao-va-ke-toan.md).

```mermaid
%%{init: {'theme': 'neutral', 'sequence': {'useMaxWidth': true, 'wrap': true, 'actorMargin': 35, 'messageMargin': 25}}}%%
sequenceDiagram
    autonumber
    actor U as Người dùng
    participant FE as Frontend mSMI
    participant API as API mSMI
    participant BR as Trình duyệt
    %% Chỉ thể hiện tương tác quan sát từ FE để tránh suy diễn cách backend xử lý.
    alt Xem mức sử dụng
        U->>FE: Mở Tình hình sử dụng
        FE->>API: GET users/license và users/in_use
        API-->>FE: Hạn gói, số lượng cấp và đã dùng
        FE-->>U: Thông tin mức sử dụng
    else Báo cáo chứng từ TNCN
        U->>FE: Chọn tài khoản, mở lọc và áp dụng
        FE->>FE: Validate định danh, dựng query báo cáo
        FE->>API: GET chung-tu-tncn/account/{account}
        API-->>FE: Danh sách và totalRecords
        FE-->>U: Bảng báo cáo
        opt Xuất Excel
            U->>FE: Xuất báo cáo
            FE->>API: getList với rows=CHUNG_TU_REPORT_MAX_ROWS
            API-->>FE: Các dòng và totalRecords
            opt Tổng số vượt giới hạn xuất
                FE-->>U: Cảnh báo chỉ xuất số dòng đầu theo giới hạn
            end
            FE->>BR: generateFileExact với tên theo MST
        end
    end
```

**Căn cứ source:** [Mức sử dụng](../../../../src/app/bao-cao/tinh-hinh-su-dung/index.tsx), [báo cáo TNCN](../../../../src/app/bao-cao/chung-tu-tncn/index.tsx), [Filter](../../../../src/app/bao-cao/chung-tu-tncn/Filter.tsx), [buildFilters](../../../../src/app/bao-cao/chung-tu-tncn/buildFilters.ts).

