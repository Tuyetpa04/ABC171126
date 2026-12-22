# Luồng danh mục hàng hóa và đối tượng

Màn hình: `/danh-muc/hang-hoa`, `/danh-muc/doi-tuong`. Tác nhân: tài khoản đã đăng nhập App; chọn tài khoản thuế để làm việc.

<!-- Giữ riêng mã danh mục và tên lấy từ dữ liệu hóa đơn vì gán mã, sửa mã và ẩn tên chưa gán có điều kiện khác nhau. -->

## CAT-01. Xem và đồng bộ danh mục

| Bước | Thao tác người dùng | Xử lý FE / gọi API | Kết quả |
|---|---|---|---|
| 1 | Chọn tài khoản thuế. | Nạp tài khoản, gọi `getProducts` hoặc `getParties`, truyền bộ lọc/phân trang. | Danh sách tên và mã theo tài khoản. |
| 2 | Bấm Đồng bộ. | Hàng hóa: `POST category/{account}/products/sync`; đối tượng: `POST category/{account}/parties/sync`. | Promise thành công cập nhật/làm mới theo handler. |
| 3 | Tìm kiếm hoặc lọc bảng. | Gửi query vào API danh mục tương ứng. | Hiển thị kết quả nhận được. |
| 4 | Không có tài khoản hoặc API lỗi. | Các điều kiện tải trong component quyết định request; lỗi qua HTTP chung. | Không khẳng định đồng bộ nền đã hoàn tất chỉ từ nút được bấm. |

Căn cứ: [Hàng hóa](../../../src/app/danh-muc/hang-hoa/index.tsx), [Đối tượng](../../../src/app/danh-muc/doi-tuong/index.tsx), [ProductService](../../../src/app/danh-muc/hang-hoa/ProductService.ts), [PartyService](../../../src/app/danh-muc/doi-tuong/PartyService.ts).

## CAT-02. Thêm mã hàng hoặc mã đối tượng từ form/Excel

Điểm bắt đầu: bấm Thêm mã hàng hoặc Thêm mã đối tượng.

| Bước | Thao tác người dùng | Xử lý FE / gọi API | Kết quả |
|---|---|---|---|
| 1 | Mở cửa sổ thêm mã. | Tạo dòng trống; cho sửa ô trong bảng nhập. | Danh sách mã chờ lưu. |
| 2 | Nhập trực tiếp hoặc Import Excel. | Đọc sheet/dòng theo cấu hình import; ánh xạ cột thành mã, tên, thông tin kế toán. Đối tượng còn ánh xạ nhãn theo danh mục nhãn. | Bảng dữ liệu nháp; nhãn không hợp lệ được báo trong nhánh import đối tượng. |
| 3 | Bấm Lưu. | Lọc dòng có `code`, validation tài khoản kế toán; hàng hóa kiểm tra tiền tố 15/63/51 nếu có. Đối tượng kiểm tra công nợ, MST và nhánh kiểm tra mã theo dữ liệu hiện có. | Không đạt thì dừng và báo tại FE. |
| 4 | — | Hàng hóa: `POST category/{account}/batch-store-product-code`; đối tượng: `POST category/{account}/batch-store-party-code`, body `items`. | Nhánh thành công đóng cửa sổ và reload bảng; `finally` gỡ cờ gửi. |
| 5 | Xóa một dòng đang nhập. | Có xác nhận xóa dòng trong cửa sổ nhập. | Thay đổi tập dữ liệu nháp; không đồng nhất với DELETE danh mục đã lưu ở backend. |

Căn cứ: [CreateProduct](../../../src/app/danh-muc/hang-hoa/CreateProduct.tsx), [CreateParty](../../../src/app/danh-muc/doi-tuong/CreateParty.tsx), [ProductService](../../../src/app/danh-muc/hang-hoa/ProductService.ts), [PartyService](../../../src/app/danh-muc/doi-tuong/PartyService.ts).

## CAT-03. Gán mã, sửa mã và gán tài khoản kế toán

| Thao tác / điểm bắt đầu | Thứ tự xử lý FE / API | Kết quả và nhánh bị chặn |
|---|---|---|
| Gán mã hàng | Chọn tên hàng → mở form gán mã → tìm mã qua `findProducts` → lưu `product-names/{id}/set-code`. | Ánh xạ tên vào mã; validation không đạt thì dừng. |
| Gán mã đối tượng | Chọn dòng tên → `setCode` → tìm mã qua `findParties` → lưu `party-names/{id}/set-code`. | Nút gán mã hàng loạt bị comment; không mô tả nút đó là đang hiển thị. |
| Sửa mã | Mở form sửa mã đã gán → validation → `products/{id}/update-code` hoặc `parties/{id}/update-code`. | Reload sau lưu; API của hai nghiệp vụ tách riêng. |
| Gán tài khoản hàng hóa hàng loạt | Chọn các dòng đã có mã → dựng danh sách ID/mã → mở form tài khoản → gọi `updateProduct`. | Nhánh có dòng chưa gán mã báo yêu cầu nhập mã trước. |
| Gán công nợ/nhãn đối tượng | Chọn dòng đã có mã → mở form gán tài khoản/nhãn → `updateParty`. | Ghi cấu hình theo tập dòng; không có mã thì bị chặn theo handler. |

Các API gán/sửa nêu trên dùng POST dưới entity `category`; xem service để phân biệt tham số ID và body từng phương thức.

Căn cứ: [Hàng hóa](../../../src/app/danh-muc/hang-hoa/index.tsx), [Đối tượng](../../../src/app/danh-muc/doi-tuong/index.tsx), [ProductService](../../../src/app/danh-muc/hang-hoa/ProductService.ts), [PartyService](../../../src/app/danh-muc/doi-tuong/PartyService.ts).

## CAT-04. Đổi trạng thái sử dụng và kết xuất

| Bước | Thao tác người dùng | Xử lý FE / gọi API | Kết quả |
|---|---|---|---|
| 1 | Chọn Không sử dụng cho tên chưa gán mã. | Kiểm tra các dòng đã gán mã; có mã thì báo không áp dụng; hợp lệ thì yêu cầu xác nhận. | Không đổi dữ liệu nếu bị chặn hoặc hủy xác nhận. |
| 2 | Đồng ý xác nhận. | Gọi `updateName` với `hidden=true` theo dòng; endpoint `product-names/{id}/update` hoặc `party-names/{id}/update`. | Reload danh sách theo handler; đây là cập nhật trạng thái, không tự suy ra xóa vật lý. |
| 3 | Bấm Export Excel hàng hóa. | Lấy danh sách theo các trang 500 dòng đến khi hết, tạo mảng dữ liệu theo cột, gọi `XlsxService.generateFile`. | Lưu workbook hàng hóa. |
| 4 | Bấm Export Excel đối tượng. | `getParties(account, '{}', 'N')`, dựng dữ liệu theo cột và tạo file ở FE. | Không mặc định dùng cùng cơ chế lấy hết trang 500 dòng như hàng hóa. |

Căn cứ: [Hàng hóa](../../../src/app/danh-muc/hang-hoa/index.tsx), [Đối tượng](../../../src/app/danh-muc/doi-tuong/index.tsx), [XlsxService](../../../src/service/XlsxService.ts).
