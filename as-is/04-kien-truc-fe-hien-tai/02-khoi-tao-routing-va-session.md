# Khởi tạo, routing và session

[Mục lục kiến trúc](README.md)

<!-- Phân biệt root route, shell và route module vì bước kiểm tra me không được đặt trực tiếp ở mọi Route. -->

## 1. Khởi tạo ứng dụng

| Thứ tự trong source | Thành phần | Xử lý |
|---|---|---|
| 1 | public/index.html | Cung cấp div root, theme stylesheet, meta và các script analytics/hỗ trợ. |
| 2 | src/index.tsx | Import PrimeReact/PrimeFlex/PrimeIcons, style IAM và style app. |
| 3 | DefaultConf | Đặt nhãn cột hành động và hàm chuyển giá trị lịch sang timestamp. |
| 4 | Root | createRoot tại phần tử root, bọc HashRouter và ScrollToTop. |
| 5 | Routes | Đăng ký login, invoice-info, xml-info, chung-tu-info, kiem-tra-hoa-don; route * vào App. |
| 6 | UI toàn cục | AppLoading, AppToast, AppConfirmDialog đặt bên ngoài Routes, dùng cho cả trang ngoài App. |

Căn cứ: [public/index.html](../../../public/index.html), [src/index.tsx](../../../src/index.tsx).

Root đã đọc không bọc thêm StrictMode, Suspense hoặc ErrorBoundary. Đây là ghi nhận tại entry point, không phải kiểm chứng mọi hành vi nội bộ của thư viện.

## 2. Các tầng router

| Tầng | Khai báo | Hành vi |
|---|---|---|
| Root | HashRouter / Routes tại src/index.tsx. | URL nghiệp vụ nằm trong hash; các trang tra cứu thông tin được đăng ký trước nhánh App. |
| App | Routes trong src/app/index.tsx. | Chọn module nghiệp vụ; route * render Dashboard. |
| Module | Route/Routes trong index.tsx từng nghiệp vụ. | Chọn trang trong hóa đơn, báo cáo, tài khoản, hệ thống, Administrator... |
| Form/tab/dialog | State tại trang hoặc component con. | Đổi nội dung trong trang, không tự tạo route mới. |

Căn cứ: [Root](../../../src/index.tsx), [App](../../../src/app/index.tsx), [router hóa đơn](../../../src/app/hoa-don/index.tsx), [router báo cáo](../../../src/app/bao-cao/index.tsx), [router tài khoản](../../../src/app/tai-khoan/index.tsx).

Các module ở Root/App được import trực tiếp trong source. Tìm trong source ứng dụng đã đọc chưa ghi nhận lời gọi React.lazy hoặc Suspense; không kết luận bundle thực tế được tách thế nào nếu chưa xem artifact build.

## 3. Bản đồ module từ App

| Prefix | Module được mount |
|---|---|
| hoa-don/* | HoaDon; các trang dùng List cho mua vào/bán ra và các trang tra cứu/nhãn/thông báo. |
| chung-tu-tncn/* | ChungTuTncn. |
| hop-thu/* | HopThu import từ hop-thu-email, không phải router module hop-thu cũ. |
| danh-muc/* | Category. |
| bao-cao/* | BaoCao, nhận me qua prop. |
| tai-khoan-thue/* | TaiKhoanThue, nhận me. |
| he-thong/* | HeThong, nhận me. |
| tai-khoan/* | TaiKhoan, nhận me; loại một số route với employee. |
| administrator/* | Administrator; tại App, route này không có điều kiện me.type=admin. |
| qltk/tai-khoan-thue-dien-tu/* | TaiKhoanThueDienTu. |
| qltk/to-khai-thue/* | ToKhaiThue, nhận me. |
| qltk/giay-nop-tien/* | GiayNopTien, nhận me. |
| qltk/dong-bo-to-khai/* | DongBoToKhai; component List giữ chỗ. |
| qltk/danh-sach-to-khai-dang-ki/* | Navigate sang /qltk/to-khai-thue với replace. |
| * | Dashboard. |

Căn cứ: [App](../../../src/app/index.tsx), [module tài khoản](../../../src/app/tai-khoan/index.tsx), [component giữ chỗ](../../../src/app/dong-bo-to-khai/List.tsx).

## 4. Session và quyền ở FE

App dùng `useEffect` một lần khi mount để gọi UsersService.getMe. Có data._id mới setMe; shell được bọc bởi điều kiện me. Response resolve không có người dùng hợp lệ chuyển hash về login. Không có catch cục bộ tại effect này; lỗi đi qua interceptor và promise vẫn reject.

```mermaid
%%{init: {'theme': 'neutral'}}%%
sequenceDiagram
    autonumber
    participant Router as HashRouter
    participant App as App
    participant Users as UsersService và Axios
    participant API as API mSMI
    %% Tách response thiếu dữ liệu với lỗi HTTP vì source xử lý chúng ở hai vị trí khác nhau.
    Router->>App: Match route vào App
    App->>Users: getMe khi mount
    Users->>API: GET users/me với credentials mặc định
    alt Response có data._id
        API-->>Users: Dữ liệu người dùng
        Users-->>App: data
        App->>App: setMe và render shell, module
    else Response resolve thiếu data._id
        API-->>Users: Response không có người dùng hợp lệ
        Users-->>App: data
        App->>Router: Đổi hash về /login
    else HTTP 401
        API-->>Users: HTTP 401
        Users->>Router: Interceptor chuyển /login
        Users-->>App: Reject promise
    else Lỗi khác
        API-->>Users: Request lỗi
        Users-->>App: Reject qua xử lý HTTP chung
        Note over App: Không có catch riêng để tạo màn hình lỗi ở effect đã đọc
    end
```

Căn cứ: [App](../../../src/app/index.tsx), [UsersService](../../../src/service/UsersService.ts), [axios](../../../src/service/axios.ts).

Axios mặc định `withCredentials:true`; source nêu việc gửi credentials, không xác định cấu trúc cookie/session hay nơi lưu phiên ở server. App không dùng một Provider auth toàn cục tại entry point đã đọc; me được truyền trực tiếp qua prop cho một số module. Các màn hình khác còn gọi UsersService hoặc service tài khoản khi cần dữ liệu riêng.

## 5. Menu, điều hướng và breadcrumb

| Thành phần | Cách xử lý |
|---|---|
| AppTopbar | Tạo appMenus và accountMenus; thêm nhóm Hệ thống/Administrator theo me.type; một số menu có visible=false. |
| Điều hướng | Có handler gán window.location.hash; các liên kết khác có url hoặc Link theo nơi dùng. |
| Menu mobile | Sidebar và PanelMenu model được dựng từ appMenus; lọc visible=false, bấm mục đổi hash và đóng sidebar. |
| Breadcrumb | Topbar ghép description theo cây menu và tìm target khớp location.pathname; gửi qua BreadcrumbsService. |
| Thanh action | Module dùng ActionsService.setActions; AppBreadCrumb subscribe và render MegaMenu. |

Căn cứ: [AppTopbar](../../../src/app/AppTopbar.tsx), [AppBreadCrumb](../../../src/app/AppBreadCrumb.tsx), [ví dụ action SystemLogs](../../../src/app/administrator/system-logs/index.tsx).

Menu và router là hai vị trí khai báo riêng. Không lấy điều kiện ẩn menu làm bằng chứng route hoặc API đã bị chặn; các điều kiện cụ thể được ghi ở [quy tắc phân quyền](../03-quy-tac-va-trang-thai/01-phan-quyen-va-phien.md).
