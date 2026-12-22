# DOC-05 — Đặc tả Ca sử dụng Phân hệ Đồng bộ Dữ liệu (SYNC)

| Phiên bản | Ngày | Tác giả | Trạng thái |
|---|---|---|---|
| 0.1 | 2026-12-08 | BA | Draft — tách từ BRD-SYNC / FS-SYNC |

> **Phân hệ:** `SYNC` — Đồng bộ dữ liệu từ cơ quan thuế  
> **Nguồn:** `BRD-SYNC.md` mục 5 và `FS-SYNC.md` mục 1.2, 1.4.

---

### 1\.2\. Phạm vi chức năng

|**Mã UC**|**Use Case**|**Mã FR**|**Chức năng**|
|---|---|---|---|
|SYNC\-UC\-001|Tiếp nhận yêu cầu đồng bộ|SYNC\-FR\-001|Tiếp nhận yêu cầu đồng bộ thủ công|
|||SYNC\-FR\-002|Tiếp nhận yêu cầu đồng bộ tự động|
|SYNC\-UC\-002|Đồng bộ dữ liệu hóa đơn|SYNC\-FR\-003|Đồng bộ danh sách và chi tiết hóa đơn|
|||SYNC\-FR\-004|Đồng bộ bổ sung dữ liệu hóa đơn|
|SYNC\-UC\-003|Đồng bộ dữ liệu thông báo 04/SS|SYNC\-FR\-005|Đồng bộ dữ liệu thông báo 04/SS|
|SYNC\-UC\-004|Quản lý cấu hình và lịch đồng bộ|SYNC\-FR\-006|Quản lý cấu hình đồng bộ theo đối tượng|
|||SYNC\-FR\-007|Lập lịch và khởi tạo job đồng bộ tự động|
|||SYNC\-FR\-008|Bù đồng bộ khi thay đổi cấu hình|
|SYNC\-UC\-005|Theo dõi và xử lý lỗi đồng bộ|SYNC\-FR\-009|Tra cứu lịch sử và nhật ký đồng bộ|

### 1\.4\. Tác nhân và thuật ngữ

Thuật ngữ dùng chung theo BRD\-SYNC mục 3\. Tác nhân bổ sung:

|**Tác nhân**|**Mô tả**|
|---|---|
|Module nghiệp vụ|INVOIC, TBSS: kiểm tra điều kiện nghiệp vụ rồi gọi API SYNC; hiển thị trạng thái và kết quả|
|Scheduler|Thành phần lập lịch của SYNC|
|TAXACC|Cung cấp phiên hợp lệ, danh sách tài khoản và cấu hình luồng|
|Admin SYNC|Quản trị cấu hình vận hành, giám sát toàn hệ thống|
|Agent, Kế toán viên|Xem lịch sử, tạo job qua module nghiệp vụ, thử lại trong phạm vi tài khoản được gán|

---

---

## 2. Danh mục Use Case

## 5\. Danh sách Use Case \& Yêu cầu chức năng

|**Mã UC**|**Use Case**|**Mã FR**|**Yêu cầu chức năng**|**Mô tả**|**Ưu tiên**|
|---|---|---|---|---|---|
|SYNC\-UC\-001|Tiếp nhận yêu cầu đồng bộ|SYNC\-FR\-001|Tiếp nhận yêu cầu đồng bộ thủ công|Nhận yêu cầu qua API từ module nghiệp vụ\.|Must|
|||SYNC\-FR\-002|Tiếp nhận yêu cầu đồng bộ tự động|Tiếp nhận yêu cầu từ lịch hoặc tác nhân tự động \(lịch, bù đồng bộ, 04/SS sau hóa đơn\)|Must|
|SYNC\-UC\-002|Đồng bộ dữ liệu hóa đơn|SYNC\-FR\-003|Đồng bộ danh sách và chi tiết hóa đơn|Đồng bộ theo luồng bán ra, mua vào, bán ra MTT, mua vào MTT\. |Must|
|||SYNC\-FR\-004|Đồng bộ bổ sung dữ liệu hóa đơn<br>|Tải bổ sung chi tiết/XML theo hóa đơn, ưu tiên cao\. |Must|
|SYNC\-UC\-003|Đồng bộ dữ liệu thông báo 04/SS|SYNC\-FR\-005|Đồng bộ dữ liệu thông báo 04/SS|Đồng bộ thông báo vào vùng nguồn của TBSS\. |Must|
|SYNC\-UC\-004|Quản lý cấu hình và lịch đồng bộ|SYNC\-FR\-006|Quản lý cấu hình đồng bộ theo đối tượng|Admin SYNC cấu hình riêng lịch đồng bộ tự động từng đối tượng \(hóa đơn, 04/SS,\.\.\.\)|Must <br>|
|||SYNC\-FR\-007|Lập lịch và khởi tạo job đồng bộ tự động|Scheduler tạo job theo cấu hình đối tượng; lấy tài khoản đủ điều kiện từ TAXACC;  04/SS chạy sau job hóa đơn hoàn tất hoặc hoàn tất một phần|Must|
|||SYNC\-FR\-008|Bù đồng bộ khi thay đổi cấu hình|Nhận cấu hình ngày thay đổi đã xác nhận từ TAXACC, tạo job bù theo phạm vi xác định|Should|
|SYNC\-UC\-005|Theo dõi và xử lý lỗi đồng bộ|SYNC\-FR\-009|Tra cứu lịch sử và nhật ký đồng bộ|Lọc theo tài khoản, đối tượng, phương thức, thời gian; xem trigger, chunk, pha, trạng thái, tiến độ, nguyên nhân lỗi; Admin xem toàn hệ thống|Must|

---
