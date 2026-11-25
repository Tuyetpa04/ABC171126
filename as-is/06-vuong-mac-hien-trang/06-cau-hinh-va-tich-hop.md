# [Suy luận] Review code FE — Cấu hình và tích hợp

[Danh mục review](README.md)

<!-- Tách bằng chứng code, tác động suy luận và đề xuất để review không bị hiểu thành sự cố đã xác nhận hoặc thay đổi đã triển khai. -->

Nhãn toàn tài liệu: **[Suy luận]**. Bằng chứng là source đã đọc; đánh giá và đề xuất là nhận định review, chưa kiểm thử runtime.

## FE-20. Địa chỉ plugin cục bộ nằm trực tiếp trong code

| Nội dung | Nhận xét review |
|---|---|
| Bằng chứng code | signalrConnection tạo hub tại http://localhost:16080; dashboard start/stop theo effect. |
| Tác động / giới hạn | [Suy luận] Đổi địa chỉ/port plugin cần sửa code hiện tại; chưa xác nhận tương thích browser hoặc môi trường triển khai. |
| Xử lý đang có | Có stop kết nối khi cleanup dashboard. |
| Đề xuất | Tập trung cấu hình plugin, mô tả trạng thái kết nối/lỗi và vòng đời; giữ localhost nếu đó là contract desktop đã được xác nhận. |

**Vị trí đối chiếu:** [src/service/signalrConnection.ts:12](../../../src/service/signalrConnection.ts), [src/app/dashboard/index.tsx:75](../../../src/app/dashboard/index.tsx).

## FE-21. HTTP client chung chứa xử lý môi trường và điều hướng

| Nội dung | Nhận xét review |
|---|---|
| Bằng chứng code | Axios interceptor kiểm tra ngrok để thêm header, quản lý loading/toast, đồng thời chuyển hash login khi 401. |
| Tác động / giới hạn | [Suy luận] Transport đang liên kết với UI và môi trường; thay navigation hoặc cách báo lỗi phải rà interceptor và caller. |
| Xử lý đang có | Có header x-skip-loading cho caller tự quản lý; helper bóc lỗi riêng. |
| Đề xuất | Tách transport/error normalization khỏi chính sách UI qua handler rõ ràng; cô lập header môi trường bằng cấu hình phù hợp. |

**Vị trí đối chiếu:** [src/service/axios.ts:29](../../../src/service/axios.ts), [src/service/axios.ts:53](../../../src/service/axios.ts).

## FE-22. Bước thay cấu hình runtime cảnh báo biến rỗng nhưng vẫn chạy

| Nội dung | Nhận xét review |
|---|---|
| Bằng chứng code | docker-entrypoint.sh liệt kê biến REACT_APP_*, cảnh báo khi rỗng rồi envsubst JS và exec lệnh chính. |
| Tác động / giới hạn | Build artifact còn bị biến đổi lúc container start; cấu hình rỗng không bị chặn tại nhánh cảnh báo này. Chưa xác nhận server đang cấu hình sai. |
| Xử lý đang có | Whitelist biến envsubst để không thay mọi placeholder trong JS. |
| Đề xuất | Phân biệt biến bắt buộc/tùy chọn và kiểm tra trước khi phục vụ; đối chiếu script với config.ts khi thêm biến. Không đưa giá trị env vào tài liệu. |

**Vị trí đối chiếu:** [docker-entrypoint.sh:13](../../../docker-entrypoint.sh), [docker-entrypoint.sh:17](../../../docker-entrypoint.sh), [src/config.ts:1](../../../src/config.ts).
