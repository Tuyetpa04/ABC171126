# Quy tắc danh mục và tra cứu định danh

[Danh mục quy tắc và trạng thái](README.md)

<!-- Tách kiểm tra định dạng tại FE khỏi việc API tìm được doanh nghiệp hoặc cá nhân. -->

**Luồng liên quan:** [08-danh-muc](../02-luong-nghiep-vu/08-danh-muc.md), [04-hoa-don](../02-luong-nghiep-vu/04-hoa-don.md).

## Quy tắc theo chức năng

| Mã quy tắc | Chức năng | Điều kiện / quy tắc trong source | FE cho phép, chặn hoặc xử lý | Căn cứ |
|---|---|---|---|---|
| `R-CAT-001` | Validator MST hoặc định danh — rỗng | validateTaxCodeOrId nhận chuỗi rỗng. | Trả true; trường required phải được kiểm tra riêng ở form dùng helper. | [shared/utils/validate.ts](../../../src/shared/utils/validate.ts) |
| `R-CAT-002` | Validator CMND/CCCD | Chuỗi đúng 9 hoặc 12 chữ số. | Trả true theo regex, không kiểm tra định danh có thật. | [shared/utils/validate.ts](../../../src/shared/utils/validate.ts) |
| `R-CAT-003` | Validator MST | Dạng 10 số hoặc 10 số-dấu gạch-3 số. | Kiểm tra checksum ở vị trí thứ 10 bằng dãy trọng số; sai định dạng/checksum trả false. Không gán helper này cho mọi nơi dùng validateTaxCode của thư viện. | [shared/utils/validate.ts](../../../src/shared/utils/validate.ts) |
| `R-CAT-004` | Thêm mã hàng — tập lưu | Lọc items có code. | Chỉ lưu tập validItems khi có dữ liệu; dòng trống không có code bị loại. | [app/danh-muc/hang-hoa/CreateProduct.tsx](../../../src/app/danh-muc/hang-hoa/CreateProduct.tsx) |
| `R-CAT-005` | Thêm mã hàng — tài khoản hàng hóa | Có tkhoanhanghoa nhưng không bắt đầu 15. | Báo không hợp lệ và dừng trước batchStoreCode. | [app/danh-muc/hang-hoa/CreateProduct.tsx](../../../src/app/danh-muc/hang-hoa/CreateProduct.tsx) |
| `R-CAT-006` | Thêm mã hàng — tài khoản giá vốn | Có tkhoangiavon nhưng không bắt đầu 63. | Chặn lưu. | [app/danh-muc/hang-hoa/CreateProduct.tsx](../../../src/app/danh-muc/hang-hoa/CreateProduct.tsx) |
| `R-CAT-007` | Thêm mã hàng — tài khoản doanh thu | Có tkhoandoanhthu nhưng không bắt đầu 51. | Chặn lưu. | [app/danh-muc/hang-hoa/CreateProduct.tsx](../../../src/app/danh-muc/hang-hoa/CreateProduct.tsx) |
| `R-CAT-008` | Thêm mã đối tượng — tài khoản công nợ | Có tkhoan_congno nhưng không bắt đầu 131 hoặc 331. | Báo không hợp lệ và dừng. | [app/danh-muc/doi-tuong/CreateParty.tsx](../../../src/app/danh-muc/doi-tuong/CreateParty.tsx) |
| `R-CAT-009` | Thêm mã đối tượng — MST | Có tax_code và validateTaxCode của thư viện trả false. | Chặn lưu; không tự bỏ qua vì mã đối tượng đã hợp lệ. | [app/danh-muc/doi-tuong/CreateParty.tsx](../../../src/app/danh-muc/doi-tuong/CreateParty.tsx) |
| `R-CAT-010` | Thêm mã đối tượng — mã đã dùng | getParties theo code có dữ liệu; không tìm tên khách/nhà cung cấp khớp nhánh so sánh trong handler. | Báo Mã đối tượng đã được sử dụng và dừng. Đây là kiểm tra FE/query, không chứng minh ràng buộc unique trong DB. | [app/danh-muc/doi-tuong/CreateParty.tsx](../../../src/app/danh-muc/doi-tuong/CreateParty.tsx) |
| `R-CAT-011` | Import đối tượng — nhãn | Tên nhãn trong Excel không map được vào tags hiện có. | Báo Nhãn hóa đơn không hợp lệ theo danh sách invalidTags. | [app/danh-muc/doi-tuong/CreateParty.tsx](../../../src/app/danh-muc/doi-tuong/CreateParty.tsx) |
| `R-CAT-012` | Gán tài khoản hàng hóa nhiều dòng | Handler phát hiện dòng chưa có mã. | Chặn yêu cầu nhập mã hàng trước khi gán tài khoản; không phải thêm mã tự động. | [app/danh-muc/hang-hoa/index.tsx](../../../src/app/danh-muc/hang-hoa/index.tsx) |
| `R-CAT-013` | Gán công nợ/nhãn đối tượng nhiều dòng | Handler phát hiện dòng chưa có mã. | Chặn yêu cầu nhập mã đối tượng trước. | [app/danh-muc/doi-tuong/index.tsx](../../../src/app/danh-muc/doi-tuong/index.tsx) |
| `R-CAT-014` | Không sử dụng tên hàng | Nhóm được chọn có tên đã gán mã. | Chặn; chỉ nhánh đủ điều kiện mới xác nhận và updateName hidden=true. | [app/danh-muc/hang-hoa/index.tsx](../../../src/app/danh-muc/hang-hoa/index.tsx) |
| `R-CAT-015` | Không sử dụng đối tượng | Nhóm được chọn có đối tượng đã gán mã. | Chặn; tên chưa gán mã có nhánh xác nhận rồi hidden=true. | [app/danh-muc/doi-tuong/index.tsx](../../../src/app/danh-muc/doi-tuong/index.tsx) |
| `R-CAT-016` | Gán mã đối tượng hàng loạt | Nút bấm hàng loạt bị comment; thao tác setCode từng dòng còn được gọi. | Không liệt kê nút comment như chức năng người dùng mở được. | [app/danh-muc/doi-tuong/index.tsx](../../../src/app/danh-muc/doi-tuong/index.tsx) |
| `R-CAT-017` | Tra cứu MST nhiều mã | Khử trùng đầu vào, cache kết quả trong component; phát từng yêu cầu cách nhau 300 ms. | Tập kết quả lấy các promise fulfilled; không coi cache là bằng chứng thông tin luôn mới. | [app/hoa-don/kiem-tra-mst/MST.tsx](../../../src/app/hoa-don/kiem-tra-mst/MST.tsx) |
| `R-CAT-018` | Tra cứu CMND/CCCD — fallback | searchCMNDv2 reject. | Mới gọi searchCMND; proxy resolve không có MST trả Không tìm thấy, không đi fallback chỉ vì thiếu MST. | [app/hoa-don/kiem-tra-mst/CCCD.tsx](../../../src/app/hoa-don/kiem-tra-mst/CCCD.tsx) |
| `R-CAT-019` | Màu tình trạng MST | 00, 01/03, 05/06 và mã còn lại. | Lần lượt alert-success, alert-error, alert-danger, fallback alert-warning theo helper. | [service/TaxCodeService.ts](../../../src/service/TaxCodeService.ts) |

## Trạng thái sử dụng danh mục

`hidden=true` được gửi bởi thao tác Không sử dụng; không gán nó thành trạng thái xóa vật lý. Source FE phân biệt tên phát sinh từ hóa đơn và mã danh mục đã gán; các điều kiện chặn ở trên áp dụng trong đúng handler từng nghiệp vụ.

Các mã tình trạng NNT `00`–`09` được liệt kê ở mục 13 của [danh mục trạng thái](10-danh-muc-trang-thai.md); map hiện tại không có mã `08`. Không tự thêm ý nghĩa cho mã vắng mặt hoặc nhãn classification động từ API.
