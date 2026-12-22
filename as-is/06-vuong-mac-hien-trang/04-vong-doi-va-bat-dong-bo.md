# [Suy luận] Review code FE — Vòng đời component và bất đồng bộ

[Danh mục review](README.md)

<!-- Tách bằng chứng code, tác động suy luận và đề xuất để review không bị hiểu thành sự cố đã xác nhận hoặc thay đổi đã triển khai. -->

Nhãn toàn tài liệu: **[Suy luận]**. Bằng chứng là source đã đọc; đánh giá và đề xuất là nhận định review, chưa kiểm thử runtime.

## FE-13. Effect breadcrumb subscribe nhưng không unsubscribe

| Nội dung | Nhận xét review |
|---|---|
| Bằng chứng code | AppBreadCrumb tạo hai subscription trong useEffect([]), không giữ subscription và không trả cleanup. |
| Tác động / giới hạn | [Suy luận] Khi component unmount rồi mount lại, subscription cũ có thể còn tồn tại. Chưa đo số subscription hoặc ảnh hưởng runtime. |
| Xử lý đang có | Screen nhập hàng hóa có cleanup unsubscribe, cho thấy cách xử lý khác nhau trong cùng source. |
| Đề xuất | Giữ subscription và unsubscribe trong cleanup; kiểm tra mount/unmount shell. |

**Vị trí đối chiếu:** [src/app/AppBreadCrumb.tsx:25](../../../src/app/AppBreadCrumb.tsx), [src/app/danh-muc/hang-hoa/CreateProduct.tsx:90](../../../src/app/danh-muc/hang-hoa/CreateProduct.tsx).

## FE-14. Chi tiết email không có guard cho kết quả đến muộn

| Nội dung | Nhận xét review |
|---|---|
| Bằng chứng code | Effect theo message._id reset chi tiết rồi getMessage().then(setMessageDetail); không có sequence/abort trong effect đã đọc. |
| Tác động / giới hạn | [Suy luận] Khi đổi thư nhanh, request cũ có thể ghi detail sau request mới; chưa tái hiện trên browser. |
| Xử lý đang có | Dialog thông báo tờ khai có requestSeqRef để bỏ response cũ; email chưa có cơ chế tương tự tại effect này. |
| Đề xuất | Thêm cleanup/sequence hoặc abort phù hợp; chỉ commit kết quả thuộc message hiện tại. |

**Vị trí đối chiếu:** [src/app/hop-thu-email/hop-thu-den/Content.tsx:23](../../../src/app/hop-thu-email/hop-thu-den/Content.tsx), [src/app/to-khai-thue/List.tsx:426](../../../src/app/to-khai-thue/List.tsx).

## FE-15. Chính sách retry và điều phối nằm rải trong module

| Nội dung | Nhận xét review |
|---|---|
| Bằng chứng code | XML hóa đơn có polling riêng; XML tờ khai có một retry hết phiên; thông báo có bộ đếm/timer riêng; dialog crawl điều phối controller và tiến độ. |
| Tác động / giới hạn | [Suy luận] Khi sửa timeout/retry cần rà từng policy; không kết luận mọi luồng phải có cùng số lần hoặc cùng nhịp. |
| Xử lý đang có | Có helper và giới hạn cụ thể tại từng luồng; một số có guard/cleanup. |
| Đề xuất | Tách policy theo nghiệp vụ khỏi phần render; dùng chung tiện ích timer/cancel nhưng giữ điều kiện retry riêng và tránh tự retry mutation chưa rõ tính lặp. |

**Vị trí đối chiếu:** [src/app/hoa-don/invoice-xml-crawl.ts:5](../../../src/app/hoa-don/invoice-xml-crawl.ts), [src/app/to-khai-thue/List.tsx:417](../../../src/app/to-khai-thue/List.tsx), [src/app/tai-khoan-thue/DialogSyncInvoiceNow.tsx:456](../../../src/app/tai-khoan-thue/DialogSyncInvoiceNow.tsx).
