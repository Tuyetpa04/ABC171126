# DOC-04 — Quy tắc Nghiệp vụ Phân hệ Quản lý Thông báo Sai sót (TBSS)

| Phiên bản | Ngày | Tác giả | Trạng thái |
|-----------|------|---------|------------|
| 2.0 | 2026-12-23 | BA | Revised |

> **Phân hệ:** `TBSS` — Quản lý Thông báo Hóa đơn Sai sót (Mẫu 04/SS-HĐĐT)  
> **Phạm vi:** Quản lý, tra cứu, hiển thị và truy xuất mối liên kết giữa thông báo 04/SS với hóa đơn liên quan đã có trong hệ thống. Việc kết nối CQT, tiếp nhận dữ liệu, phân tích XML và cập nhật dữ liệu đồng bộ thuộc phạm vi phân hệ SYNC.

---

## 1. Danh mục Quy tắc Nghiệp vụ

| ID | Tên Quy tắc | Mô tả Rule | Loại Rule | Mức ưu tiên | Trace (UC / FR) |
|:---:|---|---|:---:|:---:|:---:|
| **TBSS-BR-001** | Phân loại Chiều Thông báo 04/SS | Phân loại thông báo thành Mua vào hoặc Bán ra theo chiều nghiệp vụ của hóa đơn được thông báo, phục vụ tra cứu và hiển thị. | Classification | Must | TBSS-UC-001<br>TBSS-FR-001 |
| **TBSS-BR-002** | Ánh xạ Mã Tính chất Sai sót | Ánh xạ mã tính chất sai sót trong từng dòng thông báo theo danh mục mã chuẩn; giữ nguyên mã nguồn nếu gặp giá trị chưa được định nghĩa, không tự suy diễn ý nghĩa. | Validation | Must | TBSS-UC-002<br>TBSS-FR-002 |
| **TBSS-BR-003** | Liên kết Thông báo 04/SS với Hóa đơn | Xác định hóa đơn được đề cập trong thông báo theo bộ khóa gồm MST người bán, mẫu số hóa đơn, ký hiệu hóa đơn và số hóa đơn; lưu thông tin liên kết để người dùng truy xuất hai chiều. | Integrity | Must | TBSS-UC-005<br>TBSS-FR-005 |
| **TBSS-BR-004** | Hiển thị Bản thể hiện Thông báo 04/SS | Bản thể hiện phải phản ánh đúng nội dung thông báo đã được tiếp nhận và lưu trữ; không tự thay đổi dữ liệu nguồn khi hiển thị, in hoặc tải tệp. | Presentation | Must | TBSS-UC-002, UC-003<br>TBSS-FR-002, FR-003 |

---

## 2. Chi tiết Quy tắc Nghiệp vụ

### 2.1. TBSS-BR-001: Phân loại Chiều Thông báo 04/SS

Thông báo 04/SS được phân loại theo chiều nghiệp vụ của hóa đơn được đề cập:

- **Thông báo 04/SS Mua vào:** Thông báo liên quan đến hóa đơn đầu vào của doanh nghiệp; bên bán lập thông báo và gửi Cơ quan Thuế về hóa đơn đã lập cho doanh nghiệp.
- **Thông báo 04/SS Bán ra:** Thông báo liên quan đến hóa đơn đầu ra do chính doanh nghiệp lập và gửi Cơ quan Thuế.

Việc phân loại này phục vụ tổ chức danh sách, tra cứu và hiển thị thông báo. Phân loại không làm thay đổi nội dung thông báo hoặc trạng thái xử lý do Cơ quan Thuế trả về.

### 2.2. TBSS-BR-002: Ánh xạ Mã Tính chất Sai sót

Mỗi dòng hóa đơn sai sót trong thông báo 04/SS có mã tính chất (`tchat`) được diễn giải theo danh mục sau:

| Mã tính chất (`tchat`) | Tên tính chất | Ý nghĩa nghiệp vụ |
|:---:|---|---|
| `1` | Hủy | Thông báo về việc hóa đơn có sai sót thuộc trường hợp hủy. |
| `2` | Điều chỉnh | Thông báo về việc hóa đơn có sai sót thuộc trường hợp điều chỉnh. |
| `3` | Thay thế | Thông báo về việc hóa đơn có sai sót thuộc trường hợp thay thế. |
| `4` | Giải trình | Thông báo về việc người bán giải trình sai sót theo tính chất tương ứng. |

Quy tắc xử lý mã:

1. Khi mã `tchat` thuộc danh mục trên, hiển thị tên tính chất tương ứng.
2. Khi mã `tchat` không thuộc danh mục, giữ nguyên giá trị mã nhận được và hiển thị là mã chưa được định nghĩa.
3. Không tự gán mã chưa biết vào một tính chất đã có hoặc tự suy luận hành động xử lý hóa đơn từ mã đó.

### 2.3. TBSS-BR-003: Liên kết Thông báo 04/SS với Hóa đơn

**Bộ khóa xác định hóa đơn**

Một dòng hóa đơn trong thông báo 04/SS được đối chiếu với hóa đơn trong hệ thống theo tổ hợp 4 thành phần:

- **MST người bán** (`nbmst`);
- **Mẫu số hóa đơn** (`khmshdon`);
- **Ký hiệu hóa đơn** (`khhdon`);
- **Số hóa đơn** (`shdon`).

**Nguyên tắc liên kết**

1. Với từng dòng hóa đơn trong danh sách `dshdon` của thông báo, hệ thống sử dụng đủ 4 thành phần khóa nêu trên để tìm hóa đơn tương ứng trong dữ liệu hóa đơn.
2. Khi tìm thấy hóa đơn khớp khóa, hệ thống ghi nhận mối liên kết giữa hóa đơn và thông báo 04/SS, bao gồm thông tin định danh thông báo và thông tin cần thiết để hiển thị quan hệ.
3. Tại danh sách hóa đơn, người dùng có thể nhận biết hóa đơn có thông báo 04/SS liên quan và mở thông báo tương ứng.
4. Tại thông báo 04/SS, người dùng có thể truy xuất hóa đơn được đề cập nếu hóa đơn đó tồn tại trong hệ thống.
5. Khi không tìm thấy hóa đơn khớp khóa, thông báo và dòng hóa đơn trong thông báo vẫn được giữ lại; hệ thống không loại bỏ thông báo chỉ vì chưa xác định được hóa đơn tương ứng.

**Giới hạn tác động của liên kết**

- Liên kết chỉ phục vụ tra cứu và truy xuất giữa thông báo với hóa đơn.
- Việc tạo liên kết không tự động thay đổi trạng thái nghiệp vụ của hóa đơn.
- Việc tạo liên kết không tự kích hoạt đánh giá lại rủi ro, không thay đổi kết quả đánh giá rủi ro và không tự đưa ra kết luận rủi ro đối với hóa đơn.

### 2.4. TBSS-BR-004: Hiển thị Bản thể hiện Thông báo 04/SS

**Nguyên tắc hiển thị**

1. Bản thể hiện được xây dựng từ dữ liệu thông báo 04/SS đã được tiếp nhận và lưu trữ trong hệ thống.
2. Nội dung hiển thị phải phản ánh dữ liệu nguồn, bao gồm thông tin chung của thông báo và danh sách các hóa đơn sai sót trong `dshdon`.
3. Các thông tin về số thông báo, ngày thông báo, cơ quan thuế, tính chất sai sót, lý do sai sót và chữ ký (nếu có trong dữ liệu nguồn) phải được thể hiện theo dữ liệu đã lưu.
4. Hệ thống không tự bổ sung hoặc sửa nội dung thông báo nguồn trong quá trình dựng bản thể hiện.
5. Khi người dùng xem, in hoặc tải bản thể hiện, nội dung được xuất ra phải thống nhất với nội dung đang được hiển thị.

**Phân định trách nhiệm dữ liệu**

- Tiếp nhận thông báo từ Cơ quan Thuế hoặc nguồn gửi đi, gọi API, nhận phản hồi, tải XML, phân tích XML và lưu dữ liệu đồng bộ là trách nhiệm của SYNC.
- TBSS sử dụng dữ liệu thông báo đã được SYNC tiếp nhận và lưu trữ để phục vụ tra cứu, hiển thị, in và truy xuất liên kết.
- Việc tải XML gốc từ nơi lưu trữ (nếu chức năng này được cung cấp) là thao tác khai thác dữ liệu đã có, không bao gồm việc kết nối hoặc đồng bộ XML với Cơ quan Thuế.

---

## 3. Các nội dung ngoài phạm vi TBSS

| Nội dung | Phân hệ chịu trách nhiệm | Ghi chú |
|---|---|---|
| Kết nối API với Cơ quan Thuế để lấy thông báo 04/SS | SYNC | Bao gồm tiếp nhận yêu cầu và thực hiện giao tiếp với hệ thống bên ngoài. |
| Đồng bộ thông báo 04/SS theo lịch hoặc theo yêu cầu | SYNC | Quản lý tiến trình và kết quả đồng bộ. |
| Tải, phân tích và bóc tách XML nhận từ Cơ quan Thuế | SYNC | Bao gồm xử lý dữ liệu đầu vào của tiến trình đồng bộ. |
| Lưu dữ liệu thông báo và XML gốc vào kho dữ liệu | SYNC | TBSS khai thác dữ liệu đã được lưu. |
| Tiếp nhận, ánh xạ và cập nhật phản hồi trạng thái xử lý từ Cơ quan Thuế | SYNC | TBSS hiển thị trạng thái đã được cập nhật; không trực tiếp đồng bộ trạng thái với Cơ quan Thuế. |
| Ghi nhận lịch sử, nhật ký và kết quả các lần đồng bộ | SYNC | Thuộc quản lý tiến trình đồng bộ. |
| Tra cứu, lọc và hiển thị danh sách thông báo 04/SS | TBSS | Sử dụng dữ liệu thông báo đã có. |
| Xem, in và tải bản thể hiện thông báo | TBSS | Không bao gồm tiếp nhận hoặc đồng bộ dữ liệu từ Cơ quan Thuế. |
| Truy xuất liên kết giữa thông báo 04/SS và hóa đơn | TBSS | Phục vụ tra cứu hai chiều, không làm thay đổi trạng thái nghiệp vụ hoặc kết quả rủi ro của hóa đơn. |
