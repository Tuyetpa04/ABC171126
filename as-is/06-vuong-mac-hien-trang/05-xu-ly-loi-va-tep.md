# [Suy luận] Review code FE — Xử lý lỗi và tệp

[Danh mục review](README.md)

<!-- Tách bằng chứng code, tác động suy luận và đề xuất để review không bị hiểu thành sự cố đã xác nhận hoặc thay đổi đã triển khai. -->

Nhãn toàn tài liệu: **[Suy luận]**. Bằng chứng là source đã đọc; đánh giá và đề xuất là nhận định review, chưa kiểm thử runtime.

## FE-16. Một số catch trả rỗng hoặc không phản hồi lỗi

| Nội dung | Nhận xét review |
|---|---|
| Bằng chứng code | Dashboard có catch(e) rỗng; PMKT có nhánh lấy field catch trả chuỗi rỗng và fallback công thức thất bại ghi ô rỗng. |
| Tác động / giới hạn | Lỗi tại các nhánh này không được biểu diễn bằng thông báo/kết quả lỗi riêng; [Suy luận] khó phân biệt dữ liệu rỗng với lỗi xử lý. |
| Xử lý đang có | Có apiError/toast ở các luồng khác; không bao phủ các catch nêu trên. |
| Đề xuất | Phân biệt lỗi có thể bỏ qua với lỗi ảnh hưởng kết quả; trả lỗi có ngữ cảnh và phản hồi phù hợp, tránh log dữ liệu nhạy cảm. |

**Vị trí đối chiếu:** [src/app/dashboard/index.tsx:148](../../../src/app/dashboard/index.tsx), [src/app/bao-cao/bang-ke-pmkt/index.tsx:1478](../../../src/app/bao-cao/bang-ke-pmkt/index.tsx).

## FE-17. Blob URL email không có cleanup trong component

| Nội dung | Nhận xét review |
|---|---|
| Bằng chứng code | Content email createObjectURL cho PDF; component đã đọc không có revoke. Viewer XML TNCN có revoke theo nhánh popup và timeout. |
| Tác động / giới hạn | [Suy luận] Xem nhiều PDF có thể giữ tài nguyên lâu hơn cần thiết; chưa đo bộ nhớ hoặc xác nhận leak production. |
| Xử lý đang có | Có cách cleanup tại viewer TNCN, chưa dùng chung tại email. |
| Đề xuất | Quản lý URL hiện tại qua effect/ref, revoke khi thay file hoặc unmount; xem xét hook dùng chung cho các viewer. |

**Vị trí đối chiếu:** [src/app/hop-thu-email/hop-thu-den/Content.tsx:35](../../../src/app/hop-thu-email/hop-thu-den/Content.tsx), [src/app/chung-tu-tncn/List.tsx:874](../../../src/app/chung-tu-tncn/List.tsx).

## FE-18. Thông báo giới hạn PDF không đi cùng kiểm tra byte tại handler

| Nội dung | Nhận xét review |
|---|---|
| Bằng chứng code | View hóa đơn hiển thị tối đa 5 MB; createItem chỉ kiểm tra MIME rồi tạo FormData, không kiểm tra file.size trong handler. |
| Tác động / giới hạn | Kiểm tra MIME không thực thi giới hạn byte tại nhánh này; chưa xác nhận giới hạn có ở picker hoặc BE. |
| Xử lý đang có | Input accept .pdf và MIME application/pdf. |
| Đề xuất | Đặt cùng hằng số giới hạn cho thông báo và validation byte tại FE; vẫn để BE kiểm tra file. Không suy ra file vượt 5 MB hiện upload được. |

**Vị trí đối chiếu:** [src/app/hoa-don/View.tsx:193](../../../src/app/hoa-don/View.tsx), [src/app/hoa-don/View.tsx:199](../../../src/app/hoa-don/View.tsx).

## FE-19. Điều kiện thành công helper XML không thể hiện tải đủ

| Nội dung | Nhận xét review |
|---|---|
| Bằng chứng code | downloadInvoiceXmlAfterCrawl trả khi successCount > 0 và totalCount > 0; không yêu cầu bằng nhau. Thiếu successCount thì có data cũng trả. |
| Tác động / giới hạn | Helper có thể trả phản hồi một phần theo điều kiện code; chữ nghĩa thành công cần tách ready/partial/complete. Chưa kiểm tra ZIP thực tế. |
| Xử lý đang có | Service trả số đếm và tên file; helper có giới hạn polling. |
| Đề xuất | Trả kết quả có kiểu phân biệt mức hoàn tất; caller hiển thị đúng số lượng. Chỉ đổi điều kiện tải đủ sau khi chốt yêu cầu chức năng. |

**Vị trí đối chiếu:** [src/app/hoa-don/invoice-xml-crawl.ts:49](../../../src/app/hoa-don/invoice-xml-crawl.ts), [src/app/hoa-don/ExportService.ts:19](../../../src/app/hoa-don/ExportService.ts).
