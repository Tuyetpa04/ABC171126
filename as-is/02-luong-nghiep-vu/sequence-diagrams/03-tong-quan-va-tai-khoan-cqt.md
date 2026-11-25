# Sequence diagram — tổng quan và tài khoản CQT

[Danh mục sơ đồ](README.md) · [Mô tả nghiệp vụ](../03-tong-quan-va-tai-khoan-cqt.md)

<!-- Giữ mã luồng của tài liệu gốc để kiểm tra ánh xạ; các nhánh chỉ thể hiện hành vi FE và lời gọi API đã mô tả, không suy diễn xử lý nội bộ backend. -->

<a id="cqt-01"></a>

## CQT-01. Xem tổng quan

**Mapping:** `CQT-01` — [Mô tả chức năng](../03-tong-quan-va-tai-khoan-cqt.md).

```mermaid
%%{init: {'theme': 'neutral', 'sequence': {'useMaxWidth': true, 'wrap': true, 'actorMargin': 35, 'messageMargin': 25}}}%%
sequenceDiagram
    autonumber
    actor U as Người dùng
    participant FE as Frontend mSMI
    participant API as API mSMI
    %% Chỉ thể hiện tương tác quan sát từ FE để tránh suy diễn cách backend xử lý.
    U->>FE: Mở Dashboard
    FE->>API: Lấy tài khoản hiển thị loại hoadondientu-gov
    API-->>FE: Danh sách tài khoản
    FE->>API: GET users/license và users/in_use
    API-->>FE: Gói và mức sử dụng
    FE->>FE: Đếm thiếu token, kiểm tra metadata mật khẩu hết hạn
    opt Có tài khoản quá hạn theo điều kiện FE
        FE-->>U: Mở danh sách mật khẩu hết hạn
    end
    alt Có tài khoản được chọn
        U->>FE: Chọn tài khoản hoặc dùng tài khoản đầu tiên
        FE->>API: GET report/stats và report/recent-adjust
        API-->>FE: Số liệu theo account
        FE-->>U: Thống kê và hóa đơn điều chỉnh
    else Chưa có tài khoản
        FE-->>U: Không gọi thống kê theo account
    end
    opt Chọn Đăng nhập lại
        U->>FE: Bấm tài khoản mất kết nối
        FE-->>U: Form đăng nhập CQT, theo CQT-03
    end
    Note over FE,API: Metadata token không thay cho kiểm tra phiên CQT runtime
```

**Căn cứ source:** [Dashboard](../../../../src/app/dashboard/index.tsx), [DashboardService](../../../../src/app/dashboard/DashboardService.ts), [UsersService](../../../../src/service/UsersService.ts), [DialogExpiredAccounts](../../../../src/app/dashboard/DialogExpiredAccounts.tsx).

<a id="cqt-02"></a>

## CQT-02. Thêm/sửa tài khoản hóa đơn điện tử

**Mapping:** `CQT-02` — [Mô tả chức năng](../03-tong-quan-va-tai-khoan-cqt.md).

```mermaid
%%{init: {'theme': 'neutral', 'sequence': {'useMaxWidth': true, 'wrap': true, 'actorMargin': 35, 'messageMargin': 25}}}%%
sequenceDiagram
    autonumber
    actor U as Người dùng
    participant FE as Frontend mSMI
    participant API as API mSMI
    %% Chỉ thể hiện tương tác quan sát từ FE để tránh suy diễn cách backend xử lý.
    U->>FE: Mở form thêm hoặc sửa tài khoản CQT
    FE-->>U: Tài khoản và cấu hình đồng bộ
    U->>FE: Nhập thông tin và Lưu
    FE->>FE: Kiểm tra tài khoản, ngày đồng bộ và giới hạn TNCN
    alt Validation lỗi
        FE-->>U: Báo lỗi, chưa lưu
    else Hợp lệ
        alt Tạo mới
            FE->>API: POST external_accounts
        else Sửa
            FE->>API: PUT external_accounts/{id}
        end
        alt Response có username
            API-->>FE: Dữ liệu tài khoản đã lưu
            opt Tạo mới, đổi mật khẩu hoặc thiếu token
                FE->>API: POST external_accounts/{id}/login với useProxyLogin=true
                alt Đăng nhập resolve
                    API-->>FE: Response proxy login
                else Đăng nhập reject
                    API-->>FE: Lỗi đăng nhập
                    FE-->>U: Message lỗi nếu có
                end
            end
            FE->>API: Reload danh sách tài khoản
            FE-->>U: Đóng form, cập nhật kết quả theo nhánh
        else Response thiếu username hoặc request lỗi
            API-->>FE: Response thiếu dữ liệu hoặc lỗi
            FE-->>U: Báo không lưu được hoặc message API
        end
    end
    Note over FE,API: Lưu metadata và đăng nhập là hai bước riêng
```

**Căn cứ source:** [List](../../../../src/app/tai-khoan-thue/List.tsx), [Crup](../../../../src/app/tai-khoan-thue/Crup.tsx), [ExternalAccountsService](../../../../src/app/tai-khoan-thue/ExternalAccountsService.ts), [EntityService](../../../../src/service/EntityService.ts).

<a id="cqt-03"></a>

## CQT-03. Đăng nhập lại tài khoản CQT

**Mapping:** `CQT-03` — [Mô tả chức năng](../03-tong-quan-va-tai-khoan-cqt.md).

```mermaid
%%{init: {'theme': 'neutral', 'sequence': {'useMaxWidth': true, 'wrap': true, 'actorMargin': 35, 'messageMargin': 25}}}%%
sequenceDiagram
    autonumber
    actor U as Người dùng
    participant FE as Frontend mSMI
    participant API as API mSMI
    %% Chỉ thể hiện tương tác quan sát từ FE để tránh suy diễn cách backend xử lý.
    U->>FE: Mở Đăng nhập tài khoản CQT
    FE->>FE: Nạp mật khẩu, cờ tự động và xóa lỗi cũ
    FE-->>U: Form mật khẩu, không render captcha cũ
    U->>FE: Gửi đăng nhập
    FE->>API: POST external_accounts/{id}/login<br/>password, auto, useProxyLogin=true
    alt Có username hoặc _id
        API-->>FE: Dữ liệu tài khoản
        FE-->>U: Thành công và đóng form
    else Response không đạt hoặc request reject
        API-->>FE: Response hoặc payload lỗi
        FE->>FE: Chuẩn hóa message
        FE-->>U: Lỗi trên form và toast
        FE->>API: recordManualLoginFailed
        API-->>FE: Thành công hoặc lỗi ghi nhận
    end
    FE->>API: Reload danh sách cả khi ghi lỗi không thành công
    API-->>FE: Trạng thái mới theo API
    FE->>FE: Gỡ submitting
```

**Căn cứ source:** [Login](../../../../src/app/tai-khoan-thue/Login.tsx), [ExternalAccountsService](../../../../src/app/tai-khoan-thue/ExternalAccountsService.ts), [warning-message](../../../../src/app/tai-khoan-thue/warning-message.ts).

<a id="cqt-04"></a>

## CQT-04. Cấu hình hiển thị và đăng xuất tài khoản

**Mapping:** `CQT-04` — [Mô tả chức năng](../03-tong-quan-va-tai-khoan-cqt.md).

```mermaid
%%{init: {'theme': 'neutral', 'sequence': {'useMaxWidth': true, 'wrap': true, 'actorMargin': 35, 'messageMargin': 25}}}%%
sequenceDiagram
    autonumber
    actor U as Người dùng
    participant FE as Frontend mSMI
    participant API as API mSMI
    %% Chỉ thể hiện tương tác quan sát từ FE để tránh suy diễn cách backend xử lý.
    alt Cấu hình hiển thị
        U->>FE: Mở cấu hình, chỉnh thứ tự và ẩn/hiện
        FE->>FE: Chặn thiếu thứ tự hoặc ẩn toàn bộ MST
        alt Có MST có token bị ẩn
            FE-->>U: Hỏi xác nhận ẩn và thoát đồng bộ
            U->>FE: Đồng ý hoặc hủy
        else Không cần xác nhận ẩn
            FE->>FE: Tiếp tục nhánh lưu
        end
        opt Hợp lệ và được tiếp tục
            loop Mỗi tài khoản theo thứ tự
                FE->>API: PATCH external_accounts/{id}/display-config
                API-->>FE: Kết quả cập nhật
            end
            FE->>API: Reload danh sách
            FE-->>U: Đóng cửa sổ sau nhánh thành công
        end
    else Đăng xuất tài khoản CQT
        U->>FE: Chọn Đăng xuất tài khoản
        FE-->>U: Hỏi xác nhận
        opt Đồng ý
            U->>FE: Xác nhận
            FE->>API: PATCH external_accounts/{id}/sign-out
            API-->>FE: Promise thành công
            FE->>API: Reload danh sách
        end
    end
    Note over FE: Không phải đăng xuất phiên ứng dụng mSMI
```

**Căn cứ source:** [Config](../../../../src/app/tai-khoan-thue/Config.tsx), [List](../../../../src/app/tai-khoan-thue/List.tsx), [ExternalAccountsService](../../../../src/app/tai-khoan-thue/ExternalAccountsService.ts).

<a id="cqt-05"></a>

## CQT-05. Xem lịch sử và chi tiết đồng bộ

**Mapping:** `CQT-05` — [Mô tả chức năng](../03-tong-quan-va-tai-khoan-cqt.md).

```mermaid
%%{init: {'theme': 'neutral', 'sequence': {'useMaxWidth': true, 'wrap': true, 'actorMargin': 35, 'messageMargin': 25}}}%%
sequenceDiagram
    autonumber
    actor U as Người dùng
    participant FE as Frontend mSMI
    participant API as API mSMI
    %% Chỉ thể hiện tương tác quan sát từ FE để tránh suy diễn cách backend xử lý.
    U->>FE: Chọn tài khoản, loại dữ liệu, kỳ và tự động/thủ công
    FE->>API: GET external_accounts/sync-by-trigger với bộ lọc
    alt Có response lịch sử
        API-->>FE: Nhóm lịch sử theo trigger
        FE-->>U: Bảng trạng thái và số lượng
        U->>FE: Bấm Chi tiết nhóm
        FE->>API: GET external_accounts/sync theo nhóm được chọn
        API-->>FE: Bản ghi chi tiết
        FE-->>U: Dialog chi tiết và tổng hợp kết quả
    else Request lỗi
        API-->>FE: Lỗi HTTP
        FE-->>U: Xử lý lỗi chung
    end
    opt Đổi bộ lọc hoặc phân trang
        U->>FE: Thay điều kiện
        FE->>API: Lấy lại lịch sử theo điều kiện mới
        API-->>FE: Kết quả mới
    end
    Note over FE: Xem lịch sử không phát đồng bộ mới
```

**Căn cứ source:** [Sync](../../../../src/app/tai-khoan-thue/Sync.tsx), [DialogSyncTriggerDetail](../../../../src/app/tai-khoan-thue/DialogSyncTriggerDetail.tsx), [ExternalAccountsService](../../../../src/app/tai-khoan-thue/ExternalAccountsService.ts).

