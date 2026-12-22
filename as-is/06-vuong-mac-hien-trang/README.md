# [Suy luận] AS-IS — Vướng mắc qua review code FE

Thuộc phần **6. Vướng mắc hiện trạng** trong [tasks.md](../../tasks.md).

<!-- Tổ chức theo vấn đề kỹ thuật có vị trí source để phần review hỗ trợ đọc và sửa code, thay vì lặp lại luồng nghiệp vụ hoặc câu hỏi contract backend. -->

**Nhãn toàn tài liệu: [Suy luận].** Phạm vi là review tĩnh source frontend và cấu hình trong checkout, đối chiếu ngày **05/11/2026**. Mỗi nhận xét tách bằng chứng code, tác động, xử lý đang có và đề xuất. Chưa chạy browser, API, build hoặc đo hiệu năng trong lần sửa tài liệu này. Tôi không thể xác minh tác động runtime chỉ từ việc đọc source.

## Danh mục review

| Nhóm review | Số nhận xét |
|---|---|
| [Công nghệ và kiểu dữ liệu](01-cong-nghe-va-kieu-du-lieu.md) | 4 |
| [Cấu trúc code và phân chia trách nhiệm](02-cau-truc-code-va-phan-chia-trach-nhiem.md) | 3 |
| [Quản lý state](03-quan-ly-state.md) | 5 |
| [Vòng đời component và bất đồng bộ](04-vong-doi-va-bat-dong-bo.md) | 3 |
| [Xử lý lỗi và tệp](05-xu-ly-loi-va-tep.md) | 4 |
| [Cấu hình và tích hợp](06-cau-hinh-va-tich-hop.md) | 3 |

## Đề xuất workaround

[07 — Đề xuất workaround](07-de-xuat-workaround.md) mapping FE-01–22, nêu biện pháp trước mắt, cách kiểm tra và điều kiện áp dụng. Đây là phương án đề xuất, chưa triển khai.

## Cách đọc nhận xét

1. **Bằng chứng code:** mô tả đoạn code/cấu hình đã đọc và dẫn file kèm số dòng đối chiếu tại thời điểm review.
2. **Tác động / giới hạn:** phân biệt kết quả trực tiếp của code với khả năng xảy ra khi chạy. Không coi nhận xét tĩnh là sự cố production đã được tái hiện.
3. **Xử lý đang có:** ghi cơ chế thật sự tồn tại, kể cả khi chỉ giải quyết một phần; không mặc nhiên gọi mọi helper/validation là workaround.
4. **Đề xuất:** hướng cải thiện từ review, chưa triển khai và chưa phải quyết định kiến trúc đã chốt.

Không xếp hạng mức độ sự cố khi chưa có dữ liệu vận hành. Không kết luận React/useState là công nghệ không phù hợp, thiếu Redux là lỗi, package có lỗ hổng hoặc phiên bản hết hỗ trợ chỉ từ manifest. Các nhận xét về công nghệ tập trung vào cách khai báo, tích hợp và sử dụng trong code đang có.

## Các nội dung tập trung

| Nội dung | Nhận xét |
|---|---|
| Công nghệ, dependency và kiểu dữ liệu | FE-01–04 |
| Tách UI, xử lý dữ liệu và nghiệp vụ | FE-05–07 |
| Ownership, refresh dữ liệu, state/ref, loading và state lưu cục bộ | FE-08–12 |
| Cleanup, kết quả đến muộn, retry và timer | FE-13–15 |
| Lỗi bị bỏ qua, tài nguyên file và validation | FE-16–19 |
| Cấu hình plugin, HTTP client và runtime config | FE-20–22 |

## Liên hệ với tài liệu khác

- [Kiến trúc FE hiện tại](../04-kien-truc-fe-hien-tai/README.md): cấu trúc tổng thể và nơi giữ state.
- [Phụ thuộc BE/API](../05-phu-thuoc-be-api/README.md): request/response và nội dung cần đối chiếu backend.
- [Workaround source hiện tại](../../03-11-2026-workaround.md): danh mục cơ chế tham chiếu trước đó; phần review này không thay đổi các kết quả của tài liệu đó.
- [Luồng nghiệp vụ](../02-luong-nghiep-vu/README.md): dùng để hiểu ngữ cảnh code, không dùng làm cách phân nhóm chính của review.

Mã **FE-01–22** là mã nhận xét của bản review này; không kế thừa ý nghĩa mã VM ở bản chia theo luồng trước đó. Phần 7 trong tasks.md tiếp tục dành cho các điểm cần xác minh ngoài bằng chứng review tĩnh.
