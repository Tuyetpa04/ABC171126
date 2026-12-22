# AS-IS — Kiến trúc FE hiện tại

Thuộc phần **4. Kiến trúc FE hiện tại** trong [tasks.md](../../tasks.md).

<!-- Mô tả cấu trúc và đường gọi đang có trong source để không biến phân tích AS-IS thành đề xuất kiến trúc FE 2.0. -->

**Phạm vi bằng chứng:** source frontend, manifest/lockfile, dependency đã cài tại workspace và cấu hình build/deploy trong checkout, đối chiếu ngày **05/11/2026**. Chưa chạy build, browser, API hay kiểm tra hạ tầng triển khai trong lần lập tài liệu này. Các sơ đồ chỉ thể hiện thành phần và lời gọi có căn cứ tại FE.

## Danh mục tài liệu

| Tài liệu | Nội dung |
|---|---|
| [01 — Tổng quan, stack và cấu trúc module](01-tong-quan-stack-va-module.md) | Công nghệ quan sát được, cấu trúc source, trách nhiệm và sơ đồ thành phần. |
| [02 — Khởi tạo, routing và session](02-khoi-tao-routing-va-session.md) | Root, App, các tầng router, menu, breadcrumb và nạp người dùng. |
| [03 — Service, HTTP và cấu hình](03-service-http-va-cau-hinh.md) | Service/EntityService, Axios, hai đích API, serialization và biến môi trường. |
| [04 — State, loading và lỗi](04-state-loading-va-xu-ly-loi.md) | State component, RxJS, lưu cục bộ, loading toàn cục/cục bộ và xử lý lỗi. |
| [05 — Component, hook và util dùng chung](05-component-hook-va-util.md) | Thư viện UI/hook, component nghiệp vụ, helper và các phụ thuộc chéo module. |
| [06 — Bất đồng bộ, tệp và browser](06-bat-dong-bo-tep-va-browser.md) | Crawl, polling, hủy, PDF/XML/Excel, iframe, tab và tích hợp script/SignalR. |
| [07 — Build và cấu hình phục vụ ứng dụng](07-build-va-trien-khai.md) | react-scripts, TypeScript, Docker hai stage, envsubst, Nginx và cấu hình CI. |

## Các kết luận có căn cứ source

| Nội dung | Bằng chứng chính |
|---|---|
| Một root React dùng HashRouter, tách các trang ngoài App và các module bên trong App. | [src/index.tsx](../../../src/index.tsx), [src/app/index.tsx](../../../src/app/index.tsx). |
| App giữ dữ liệu `me` trong state; chỉ render shell sau khi nhận `users/me` có `_id`. | [App](../../../src/app/index.tsx). |
| Nhiều màn hình vừa quản lý UI/state, vừa dựng query, điều phối service và thao tác file. | [List hóa đơn](../../../src/app/hoa-don/List.tsx), [List TNCN](../../../src/app/chung-tu-tncn/List.tsx), [bảng kê kế toán](../../../src/app/bao-cao/bang-ke-pmkt/index.tsx). |
| Service HTTP dùng một Axios instance chung, nhưng request có thể đổi URL đầy đủ và ghi đè credentials/loading. | [Service](../../../src/service/Service.ts), [axios](../../../src/service/axios.ts), [DeclarationService](../../../src/app/to-khai-thue/DeclarationService.tsx). |
| Cấu hình URL đi qua `src/config.ts`; Docker còn thay placeholder trong JS bằng entrypoint trước khi chạy Nginx. | [config](../../../src/config.ts), [Dockerfile](../../../Dockerfile), [entrypoint](../../../docker-entrypoint.sh). |

Đây là mô tả cách các file đang kết nối, không phải xác nhận có cơ chế cưỡng chế phân lớp. Không bổ sung các tầng repository, store tập trung hoặc API gateway frontend nếu source đã đọc không thể hiện chúng.

## Liên hệ với các phần AS-IS khác

| Phần | Nơi tra cứu |
|---|---|
| Màn hình, đối tượng sử dụng và hệ thống kết nối. | [01 — Phạm vi hệ thống](../01-pham-vi-he-thong.md). |
| Các bước thao tác nghiệp vụ và sequence diagram. | [02 — Luồng nghiệp vụ](../02-luong-nghiep-vu/README.md). |
| Validation, điều kiện cho phép/chặn và bảng trạng thái. | [03 — Quy tắc và trạng thái](../03-quy-tac-va-trang-thai/README.md). |
| Chi tiết contract BE/API và tác động khi thiết kế core mới. | [Tài liệu phụ thuộc BE/API hiện có](../../03-11-2026-logic-phu-thuoc-be-api-va-core-moi.md); mục 5 trong tasks.md vẫn là phần riêng. |

## Nội dung chưa được xác nhận bằng kiểm tra vận hành

| Nội dung | Cần kiểm tra bổ sung |
|---|---|
| URL, cookie/session và quyền API thực tế. | Cấu hình môi trường cùng kiểm thử API/browser. |
| Phiên bản bundle đã phát hành, hiệu quả chia bundle và thời gian tải. | Artifact build, thống kê bundle và trình duyệt thực tế. |
| Image/container, cache và thay biến môi trường trên server. | Image build, JS sau entrypoint và cấu hình deployment đang chạy. |
| Hiệu lực thao tác hủy và trạng thái job phía server. | Log/tác vụ backend và kết quả dữ liệu/file sau hủy. |
| Tích hợp analytics, hỗ trợ, plugin cục bộ. | Network/browser và môi trường người dùng. |
