# Sequence diagram — đăng nhập và phiên sử dụng

[Danh mục sơ đồ](README.md) · [Mô tả nghiệp vụ](../01-dang-nhap-va-phien.md)

<!-- Giữ mã luồng của tài liệu gốc để kiểm tra ánh xạ; các nhánh chỉ thể hiện hành vi FE và lời gọi API đã mô tả, không suy diễn xử lý nội bộ backend. -->

<a id="auth-01"></a>

## AUTH-01. Đăng nhập ứng dụng

**Mapping:** `AUTH-01` — [Mô tả chức năng](../01-dang-nhap-va-phien.md).

```mermaid
%%{init: {'theme': 'neutral', 'sequence': {'useMaxWidth': true, 'wrap': true, 'actorMargin': 35, 'messageMargin': 25}}}%%
sequenceDiagram
    autonumber
    actor U as Người dùng
    participant FE as Frontend mSMI
    participant API as API mSMI
    participant BR as Trình duyệt
    %% Chỉ thể hiện tương tác quan sát từ FE để tránh suy diễn cách backend xử lý.
    U->>FE: Nhập tài khoản, mật khẩu và bấm Đăng nhập
    FE->>FE: Kiểm tra required và cờ submitting
    alt Form được phép gửi
        FE->>API: POST users/login
        alt Promise đăng nhập thành công
            API-->>FE: Response đăng nhập
            FE->>BR: Đổi hash về /
            FE->>API: GET users/me
            alt Có data._id
                API-->>FE: Dữ liệu người dùng
                FE-->>U: Khung App và menu
            else Không có data._id
                API-->>FE: Response thiếu người dùng hợp lệ
                FE->>BR: Đổi hash về /login
            end
        else Request reject
            API-->>FE: Lỗi HTTP
            FE-->>U: Xử lý lỗi chung
        end
        FE->>FE: Gỡ submitting trong finally
    else Thiếu dữ liệu hoặc đang gửi
        FE-->>U: Không gửi thêm request
    end
    Note over FE: Checkbox Nhớ tài khoản chỉ đổi state trong handler đã đọc
```

**Căn cứ source:** [Login](../../../../src/pages/login/index.tsx), [UsersService](../../../../src/service/UsersService.ts), [App](../../../../src/app/index.tsx).

<a id="auth-02"></a>

## AUTH-02. Quên mật khẩu

**Mapping:** `AUTH-02` — [Mô tả chức năng](../01-dang-nhap-va-phien.md).

```mermaid
%%{init: {'theme': 'neutral', 'sequence': {'useMaxWidth': true, 'wrap': true, 'actorMargin': 35, 'messageMargin': 25}}}%%
sequenceDiagram
    autonumber
    actor U as Người dùng
    participant FE as Frontend mSMI
    participant API as API mSMI
    %% Chỉ thể hiện tương tác quan sát từ FE để tránh suy diễn cách backend xử lý.
    U->>FE: Chọn Quên mật khẩu tại trang đăng nhập
    FE-->>U: Thay form trong trang bằng tài khoản và email
    U->>FE: Nhập dữ liệu và gửi
    FE->>FE: Kiểm tra required và submitting
    alt Được phép gửi
        FE->>API: POST users/reset-password
        alt Promise thành công
            API-->>FE: Response
            FE-->>U: Thông báo yêu cầu hoàn tất, chuyển lại form đăng nhập
        else Request reject
            API-->>FE: Lỗi HTTP
            FE-->>U: Xử lý lỗi chung
        end
        FE->>FE: Gỡ submitting
    else Đang gửi hoặc thiếu dữ liệu
        FE-->>U: Không gửi yêu cầu mới
    end
    opt Người dùng chọn Quay lại
        U->>FE: Quay lại đăng nhập
        FE-->>U: Form đăng nhập
    end
    Note over FE,API: Thông báo FE chưa chứng minh email đã được gửi hoặc nhận
```

**Căn cứ source:** [Login](../../../../src/pages/login/index.tsx), [UsersService](../../../../src/service/UsersService.ts).

<a id="auth-03"></a>

## AUTH-03. Đổi mật khẩu và đăng xuất

**Mapping:** `AUTH-03` — [Mô tả chức năng](../01-dang-nhap-va-phien.md).

```mermaid
%%{init: {'theme': 'neutral', 'sequence': {'useMaxWidth': true, 'wrap': true, 'actorMargin': 35, 'messageMargin': 25}}}%%
sequenceDiagram
    autonumber
    actor U as Người dùng
    participant FE as Frontend mSMI
    participant API as API mSMI
    participant BR as Trình duyệt
    %% Chỉ thể hiện tương tác quan sát từ FE để tránh suy diễn cách backend xử lý.
    alt Chọn Đổi mật khẩu
        U->>FE: Mở dialog và gửi mật khẩu mới cùng ô nhập lại
        FE->>FE: Đặt submitting và so sánh hai giá trị
        alt Hai giá trị khớp
            FE->>API: POST users/set-password
            alt Promise thành công
                API-->>FE: Response
                FE-->>U: Đóng dialog và thông báo thành công
            else Request reject
                API-->>FE: Lỗi HTTP
                FE-->>U: Xử lý lỗi chung
            end
            FE->>FE: Gỡ submitting trong finally
        else Hai giá trị không khớp
            FE-->>U: Mật khẩu nhập lại không chính xác
            Note over FE: Nhánh này không gỡ submitting trong source
        end
    else Chọn Đăng xuất
        U->>FE: Đăng xuất trên topbar
        FE->>API: GET users/logout
        API-->>FE: Promise thành công
        FE->>BR: Đổi hash về /login
    else Request khác nhận HTTP 401
        API-->>FE: HTTP 401
        FE->>BR: Interceptor đổi hash về /login
    end
```

**Căn cứ source:** [AppTopbar](../../../../src/app/AppTopbar.tsx), [UsersService](../../../../src/service/UsersService.ts), [HTTP client](../../../../src/service/axios.ts).

