# [Suy luận] Review code FE — Công nghệ và kiểu dữ liệu

[Danh mục review](README.md)

<!-- Tách bằng chứng code, tác động suy luận và đề xuất để review không bị hiểu thành sự cố đã xác nhận hoặc thay đổi đã triển khai. -->

Nhãn toàn tài liệu: **[Suy luận]**. Bằng chứng là source đã đọc; đánh giá và đề xuất là nhận định review, chưa kiểm thử runtime.

## FE-01. Kiểm tra kiểu chưa chặt tại biên dữ liệu

| Nội dung | Nhận xét review |
|---|---|
| Bằng chứng code | tsconfig đặt strict:false, allowJs:true. EntityService nhận data:any và trả Promise<any>. |
| Tác động / giới hạn | [Suy luận] Sai khác field/null tại caller có thể không bị kiểm tra kiểu bắt được; chưa chứng minh payload runtime đang sai. |
| Xử lý đang có | Một số module có DTO riêng, như crawl thuế và view TNCN; chưa áp dụng qua CRUD chung. |
| Đề xuất | Định nghĩa request/response theo module, dùng unknown tại biên chưa rõ kiểu và thu hẹp trước khi đọc; đánh giá bật strict theo phạm vi. |

**Vị trí đối chiếu:** [tsconfig.json:9](../../../tsconfig.json), [src/service/EntityService.ts:14](../../../src/service/EntityService.ts).

## FE-02. Package nền được sử dụng nhưng không khai báo trực tiếp trong manifest

| Nội dung | Nhận xét review |
|---|---|
| Bằng chứng code | Source import React/React Router/PrimeReact/RxJS. package.json không liệt kê trực tiếp các package này; thư viện IAM khai báo chúng ở peerDependencies. |
| Tác động / giới hạn | [Suy luận] Việc thay dependency IAM cần đối chiếu cả cây package nền; chưa thử clean install nên không kết luận cài đặt sẽ thất bại. |
| Xử lý đang có | Có lockfile và tài liệu stack ghi phiên bản tại workspace. |
| Đề xuất | Khai báo dependency dùng trực tiếp ở cấp ứng dụng; kiểm tra cài sạch và build khi chỉnh manifest. Không kết luận phiên bản lỗi thời hoặc có lỗ hổng chỉ từ số phiên bản. |

**Vị trí đối chiếu:** [package.json:5](../../../package.json), [src/app/AppBreadCrumb.tsx:6](../../../src/app/AppBreadCrumb.tsx), [node_modules/@iamsoftware/react-hooks/package.json:17](../../../node_modules/@iamsoftware/react-hooks/package.json).

## FE-03. Hook IAM chứa cả state form/bảng và API điều khiển

| Nội dung | Nhận xét review |
|---|---|
| Bằng chứng code | Màn hình dùng useDataTable/useDialogCrup; hook thư viện giữ state và trả render, reload hoặc create/update. |
| Tác động / giới hạn | [Suy luận] Thay đổi hành vi cần xem cả caller và thư viện; phụ thuộc này rộng hơn việc chỉ dùng component hiển thị. |
| Xử lý đang có | Đã ghim @iamsoftware/react-hooks 3.0.9 trong manifest. |
| Đề xuất | Ghi rõ input/output, state ownership và giới hạn của hook; cân nhắc adapter mỏng cho hành vi dùng chung, tránh sao chép toàn bộ thư viện. |

**Vị trí đối chiếu:** [src/app/hoa-don/List.tsx:632](../../../src/app/hoa-don/List.tsx), [package.json:6](../../../package.json), [node_modules/@iamsoftware/react-hooks/lib/hooks/DataTable.js:13](../../../node_modules/@iamsoftware/react-hooks/lib/hooks/DataTable.js).

## FE-04. API service có tham số không tác động đến request

| Nội dung | Nhận xét review |
|---|---|
| Bằng chứng code | downloadXml và downloadSingleXml nhận responseType nhưng request luôn đặt responseType: blob; file còn import QueryString không dùng trong implementation đã đọc. |
| Tác động / giới hạn | Caller không thay được response type qua tham số hiện có; chữ ký method không phản ánh hành vi. |
| Xử lý đang có | Request blob được hardcode nhất quán trong hai method. |
| Đề xuất | Bỏ tham số/import dư nếu chỉ hỗ trợ blob, hoặc định nghĩa kiểu và sử dụng tham số nếu thực sự cần nhiều kiểu. |

**Vị trí đối chiếu:** [src/app/hoa-don/ExportService.ts:7](../../../src/app/hoa-don/ExportService.ts), [src/app/hoa-don/ExportService.ts:31](../../../src/app/hoa-don/ExportService.ts).
