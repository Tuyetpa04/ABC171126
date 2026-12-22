# Tổng quan, stack và cấu trúc module

[Mục lục kiến trúc](README.md)

<!-- Tách dependency khai báo, phiên bản đã cài và bằng chứng import vì ba nguồn này không đồng nghĩa phiên bản đang chạy trên production. -->

## 1. Công nghệ trong checkout

| Thành phần | Khai báo tại package.json của ứng dụng | Phiên bản đọc từ node_modules tại workspace | Căn cứ sử dụng |
|---|---|---|---|
| React / React DOM | Không có entry trực tiếp trong dependencies của app. | 18.2.0 / 18.2.0. | createRoot, JSX và hook tại root/App; peer dependencies của package IAM. |
| React Router DOM | Không có entry trực tiếp trong dependencies của app. | 6.16.0. | HashRouter, Routes, Route, Navigate. |
| TypeScript | Không có entry trực tiếp trong dependencies của app. | 4.9.5. | tsconfig.json và source .ts/.tsx. |
| react-scripts | 5.0.1. | 5.0.1. | Các script start/build/test. |
| @iamsoftware/react-hooks | 3.0.9. | 3.0.9. | useDataTable, useForm, useDialogCrup, Toast/Confirm và format. |
| PrimeReact / PrimeFlex / PrimeIcons | Không có entry trực tiếp trong dependencies của app. | 9.6.2 / 3.3.1 / 6.0.1. | Component, stylesheet, utility class và icon. |
| RxJS | Không có entry trực tiếp trong dependencies của app. | 7.8.1. | BehaviorSubject breadcrumb/actions; Subject gửi lệnh lưu danh mục. |
| Axios | 1.5.1. | 1.5.1. | HTTP client và service. |
| Formik | ^2.4.6. | Không ghi nhận phiên bản cài trong bảng này. | Form đồng bộ hóa đơn và thuế điện tử. |
| xlsx / exceljs / file-saver / jszip | 0.18.5 / ^4.4.0 / ^2.0.5 / ^3.10.1. | Không ghi nhận phiên bản cài trong bảng này. | Đọc/xuất Excel, file Blob/ZIP trong các module. |
| Chart.js | 4.3.1. | Không ghi nhận phiên bản cài trong bảng này. | Nền biểu đồ; component biểu đồ được import từ UI tại các trang. |
| signalr-no-jquery / @microsoft/signalr | ^0.2.1 / ^8.0.7. | Không ghi nhận phiên bản cài trong bảng này. | Kết nối đang khai báo ở signalrConnection dùng signalr-no-jquery; khai báo package không đồng nghĩa hai client đều đang dùng ở đó. |
| Sass | 1.64.1 trong devDependencies. | Không ghi nhận phiên bản cài trong bảng này. | .scss layout và style ứng dụng. |


## 2. Cấu trúc source và trách nhiệm

| Vùng source | Trách nhiệm quan sát được | Ví dụ |
|---|---|---|
| src/index.tsx | Nạp style, cấu hình UI mặc định, tạo root React, khai báo route ngoài App và UI phản hồi toàn cục. | [Root](../../../src/index.tsx). |
| src/pages | Trang đăng nhập, thông tin hóa đơn/chứng từ và kiểm tra hóa đơn ngoài shell App. | [Login](../../../src/pages/login/index.tsx), [InvoiceInfo](../../../src/pages/invoice-info/index.tsx). |
| src/app/index.tsx | Nạp `me`, dựng shell và router module. | [App](../../../src/app/index.tsx). |
| src/app/<nghiệp vụ> | Trang, component, service, constants và helper theo nghiệp vụ. | [Hóa đơn](../../../src/app/hoa-don/List.tsx), [TNCN](../../../src/app/chung-tu-tncn/List.tsx). |
| src/app/shared/components | Component dùng chung giữa các nghiệp vụ trong App. | [SharedBulkDownloadDialog](../../../src/app/shared/components/SharedBulkDownloadDialog.tsx). |
| src/shared | Component kiểm tra XML, thông tin MST, validator và từ điển. | [CheckXml](../../../src/shared/components/check-xml/index.tsx), [validate](../../../src/shared/utils/validate.ts). |
| src/service | HTTP client, lớp service nền và tiện ích được nhiều module gọi. | [Service](../../../src/service/Service.ts), [CrawlService](../../../src/service/CrawlService.ts), [XlsxService](../../../src/service/XlsxService.ts). |
| src/hooks | Hook interval và lựa chọn effect theo môi trường window. | [useInterval](../../../src/hooks/useInterval.tsx). |
| src/assets, src/App.scss, public | Style/layout, tài nguyên tĩnh, HTML host và script ngoài React. | [layout.scss](../../../src/assets/layout/layout.scss), [public/index.html](../../../public/index.html). |

Tên thư mục thể hiện cách tổ chức source. Các import chéo dưới đây cho thấy không thể coi đây là các module bị cách ly bằng ranh giới kỹ thuật bắt buộc.

## 3. Sơ đồ thành phần

```mermaid
%%{init: {'theme': 'neutral'}}%%
flowchart TB
    %% Chỉ vẽ thành phần FE và đích gọi, không bổ sung cấu trúc nội bộ backend.
    Host["public/index.html và tài nguyên tĩnh"] --> Root["src/index.tsx - React root, HashRouter"]
    Root --> Pages["pages - các route ngoài App"]
    Root --> Shell["App - nạp me, Topbar, Breadcrumb"]
    Root --> Feedback["Loading, Toast, Confirm toàn cục"]
    Shell --> Modules["Router và màn hình nghiệp vụ"]
    Modules --> Shared["Component và helper dùng chung"]
    Pages --> Shared
    Modules --> Services["Service nghiệp vụ và Service nền"]
    Pages --> Services
    Services --> Client["Axios instance và interceptor"]
    Client --> AppApi["API theo baseURL"]
    Client --> CrawlApi["API theo baseApiCrawlURL"]
    Modules --> Browser["State, timer, iframe, Blob, file, clipboard"]
    Shared --> Browser
```

Căn cứ: [Root](../../../src/index.tsx), [App](../../../src/app/index.tsx), [Service](../../../src/service/Service.ts), [DeclarationService](../../../src/app/to-khai-thue/DeclarationService.tsx), [List hóa đơn](../../../src/app/hoa-don/List.tsx). Sơ đồ là nhóm trách nhiệm để đọc source; không khẳng định mọi component đều chỉ gọi qua một lớp duy nhất.

## 4. Những phụ thuộc chéo có thể truy vết

| Nơi dùng | Import / thành phần được dùng | Hệ quả về cách đọc kiến trúc |
|---|---|---|
| Trang kiểm tra ngoài App | UploadXml đặt trong app/dashboard. | pages vẫn phụ thuộc component dưới app. |
| InvoiceInfo ngoài App | InvoicesService của module hóa đơn. | Service nghiệp vụ được dùng cả ngoài shell. |
| Hóa đơn và TNCN | Login của module tai-khoan-thue. | Form kết nối CQT dùng chung xuyên module. |
| Báo cáo tờ khai/doanh nghiệp | View của module hóa đơn. | Bản xem tài liệu không nằm trong một module viewer độc lập. |
| Dashboard | GmailService ở thư mục hop-thu cũ. | Không suy ra chỉ module hop-thu-email còn được import trong toàn bộ source. |

Căn cứ: [Kiểm tra hóa đơn](../../../src/pages/kiem-tra-hoa-don/index.tsx), [InvoiceInfo](../../../src/pages/invoice-info/index.tsx), [TNCN](../../../src/app/chung-tu-tncn/List.tsx), [tờ khai báo cáo](../../../src/app/bao-cao/to-khai-thue/Crup.tsx), [Dashboard](../../../src/app/dashboard/index.tsx).
