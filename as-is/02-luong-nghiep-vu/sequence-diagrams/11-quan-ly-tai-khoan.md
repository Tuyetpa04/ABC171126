# Sequence diagram — cấu hình tài khoản người dùng

[Danh mục sơ đồ](README.md) · [Mô tả nghiệp vụ](../11-quan-ly-tai-khoan.md)

<!-- Giữ mã luồng của tài liệu gốc để kiểm tra ánh xạ; các nhánh chỉ thể hiện hành vi FE và lời gọi API đã mô tả, không suy diễn xử lý nội bộ backend. -->

<a id="user-01"></a>

## USER-01. Quản lý token

**Mapping:** `USER-01` — [Mô tả chức năng](../11-quan-ly-tai-khoan.md).

```mermaid
%%{init: {'theme': 'neutral', 'sequence': {'useMaxWidth': true, 'wrap': true, 'actorMargin': 35, 'messageMargin': 25}}}%%
sequenceDiagram
    autonumber
    actor U as Người dùng
    participant FE as Frontend mSMI
    participant API as API mSMI
    participant BR as Trình duyệt
    %% Chỉ thể hiện tương tác quan sát từ FE để tránh suy diễn cách backend xử lý.
    U->>FE: Mở Quản lý token
    FE->>API: GET users/api_tokens
    API-->>FE: Danh sách token
    alt Thêm hoặc sửa
        U->>FE: Nhập mô tả, ngày hết hạn và Lưu
        FE->>API: POST users/api_tokens hoặc PUT users/api_tokens/{id}
        API-->>FE: Kết quả
        FE->>API: Reload sau thành công
    else Sao chép
        U->>FE: Bấm sao chép
        FE->>BR: Clipboard API
        BR-->>FE: Thành công hoặc lỗi clipboard
        FE-->>U: Tooltip theo kết quả
    else Xóa
        U->>FE: Chọn xóa token
        FE-->>U: Hỏi xác nhận
        opt Đồng ý
            U->>FE: Đồng ý
            FE->>API: DELETE users/api_tokens/{id}
            API-->>FE: Kết quả
            FE->>API: Reload sau thành công
        end
    end
```

**Căn cứ source:** [Quản lý token](../../../../src/app/tai-khoan/quan-ly-token/index.tsx), [TokensService](../../../../src/app/tai-khoan/quan-ly-token/TokensService.ts), [EntityService](../../../../src/service/EntityService.ts).

<a id="user-02"></a>

## USER-02. Thêm/sửa nhân viên và gán tài khoản thuế

**Mapping:** `USER-02` — [Mô tả chức năng](../11-quan-ly-tai-khoan.md).

```mermaid
%%{init: {'theme': 'neutral', 'sequence': {'useMaxWidth': true, 'wrap': true, 'actorMargin': 35, 'messageMargin': 25}}}%%
sequenceDiagram
    autonumber
    actor U as Người dùng
    participant FE as Frontend mSMI
    participant API as API mSMI
    %% Chỉ thể hiện tương tác quan sát từ FE để tránh suy diễn cách backend xử lý.
    U->>FE: Mở Quản lý nhân viên
    alt me.type bằng employee
        FE-->>U: Router không đăng ký trang này
    else Loại tài khoản không bị loại bởi router
        FE->>API: GET users/employees và tài khoản CQT hiển thị
        API-->>FE: Nhân viên và các lựa chọn relatives
        FE-->>U: Bảng nhân viên
        alt Thêm nhân viên
            U->>FE: Bấm Thêm
            FE->>API: Lấy tổng số nhân viên
            API-->>FE: totalRecords
            FE-->>U: Form với username gợi ý
            U->>FE: Nhập thông tin, gán tài khoản CQT và lưu
            FE->>API: POST users/employees
        else Sửa nhân viên
            U->>FE: Sửa thông tin hoặc tài khoản CQT được gán
            FE->>API: PUT users/employees/{id}
        else Bật hoặc tắt Sử dụng
            U->>FE: Đổi checkbox
            FE->>API: PUT users/employees/{id} với disabled
        else Đặt lại mật khẩu
            U->>FE: Mở form và gửi mật khẩu
            FE->>API: PATCH users/employees/{id}/change_password
        end
        API-->>FE: Kết quả thay đổi
        FE->>API: Reload sau nhánh thành công
    end
    Note over FE,API: Điều kiện router không thay bằng chứng phân quyền API
```

**Căn cứ source:** [Employees](../../../../src/app/tai-khoan/quan-ly-nhan-vien/index.tsx), [EmployeesService](../../../../src/app/tai-khoan/quan-ly-nhan-vien/EmployeesService.ts), [router tài khoản](../../../../src/app/tai-khoan/index.tsx).

<a id="user-03"></a>

## USER-03. Cấu hình ngày kê khai

**Mapping:** `USER-03` — [Mô tả chức năng](../11-quan-ly-tai-khoan.md).

```mermaid
%%{init: {'theme': 'neutral', 'sequence': {'useMaxWidth': true, 'wrap': true, 'actorMargin': 35, 'messageMargin': 25}}}%%
sequenceDiagram
    autonumber
    actor U as Người dùng
    participant FE as Frontend mSMI
    participant API as API mSMI
    %% Chỉ thể hiện tương tác quan sát từ FE để tránh suy diễn cách backend xử lý.
    U->>FE: Chọn tài khoản và mở cấu hình ngày kê khai
    FE-->>U: Tên cấu hình, cờ tự động và bảng trường ngày nguồn
    alt Chỉ xem
        FE-->>U: Không hiện nút Lưu và Khôi phục
    else Sửa cấu hình
        U->>FE: Thay đổi dữ liệu form
        opt Khôi phục mặc định
            U->>FE: Chọn Khôi phục
            FE-->>U: Hỏi xác nhận
            U->>FE: Đồng ý
            FE->>FE: setItems(originalItems), chưa gọi lưu API
        end
        U->>FE: Lưu
        alt Có tài khoản chọn, cấu hình và không đang gửi
            loop Mỗi tài khoản trong tập chọn
                FE->>API: PATCH external_accounts/{id}/date_of_invoice_declaration
            end
            FE->>FE: Chờ Promise.all
            alt Các promise thành công
                API-->>FE: Kết quả
                FE->>API: Tải lại tài khoản
                FE-->>U: Thông báo và đóng cửa sổ
            else Một promise reject
                API-->>FE: Lỗi
                FE-->>U: Xử lý lỗi chung
            end
            FE->>FE: Gỡ submitting trong finally
        else Điều kiện gửi không đạt
            FE->>FE: Không phát yêu cầu
        end
    end
    Note over FE,API: Không có bằng chứng rollback các tài khoản đã cập nhật khi một request lỗi
```

**Căn cứ source:** [Trang cấu hình](../../../../src/app/tai-khoan/khai-bao-ngay-ke-khai/index.tsx), [Config](../../../../src/app/tai-khoan/khai-bao-ngay-ke-khai/Config.tsx), [ExternalAccountsService](../../../../src/app/tai-khoan-thue/ExternalAccountsService.ts).

<a id="user-04"></a>

## USER-04. Bật/tắt tham số của tài khoản

**Mapping:** `USER-04` — [Mô tả chức năng](../11-quan-ly-tai-khoan.md).

```mermaid
%%{init: {'theme': 'neutral', 'sequence': {'useMaxWidth': true, 'wrap': true, 'actorMargin': 35, 'messageMargin': 25}}}%%
sequenceDiagram
    autonumber
    actor U as Người dùng
    participant FE as Frontend mSMI
    participant API as API mSMI
    %% Chỉ thể hiện tương tác quan sát từ FE để tránh suy diễn cách backend xử lý.
    U->>FE: Mở Tham số hệ thống của tài khoản
    FE->>API: GET users/me
    API-->>FE: data.configs
    FE-->>U: Bảng tham số và InputSwitch
    U->>FE: Đổi giá trị một tham số
    FE->>API: PATCH system/config/{configId}/toggle
    alt Promise thành công
        API-->>FE: Response
        FE->>API: GET users/me
        API-->>FE: Cấu hình mới
        FE-->>U: Cập nhật bảng
    else Request reject
        API-->>FE: Lỗi HTTP
        FE-->>U: Xử lý lỗi chung
    end
    Note over FE: Sửa ngay tại bảng, không có form CRUD tham số riêng ở trang này
```

**Căn cứ source:** [Tham số tài khoản](../../../../src/app/tai-khoan/tham-so-he-thong/index.tsx), [ConfigServices](../../../../src/app/administrator/tham-so-he-thong/ConfigServices.ts).

