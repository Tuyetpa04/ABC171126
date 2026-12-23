# DOC-06 — Đặc tả Yêu cầu Chức năng Phân hệ TBSS

| Phiên bản | Ngày | Tác giả | Trạng thái |
|---|---|---|---|
| 2.1 | 2026-12-23 | BA | Draft |

> **Phân hệ:** `TBSS` — Quản lý Thông báo Hóa đơn Sai sót (Mẫu 04/SS-HĐĐT)
> **Tài liệu đối chiếu:** FS-TBSS v0.2; DOC-04 Business Rules; DOC-05 Use Cases.

---

## 1. Danh sách yêu cầu chức năng

| Mã FR | Tên chức năng | Mô tả | Ưu tiên | Truy xuất UC / BR |
|---|---|---|:---:|---|
| **TBSS-FR-001** | Tra cứu danh sách 04/SS theo từng hóa đơn | Tra cứu theo tài khoản thuế, chiều Mua vào/Bán ra, nhóm phiên bản và điều kiện lọc; mỗi dòng kết quả tương ứng một hóa đơn trong `dshdon`. | Must | TBSS-UC-001; TBSS-BR-001, TBSS-BR-003, TBSS-BR-004, TBSS-BR-007, TBSS-BR-009, TBSS-BR-010 |
| **TBSS-FR-002** | Xem bản thể hiện thông báo 04/SS | Hiển thị bản thể hiện theo phiên bản XML; cho phép mở hóa đơn gốc tại INVOIC từ số hóa đơn trong bảng chi tiết. | Must | TBSS-UC-002; TBSS-BR-008, TBSS-BR-009, TBSS-BR-011, TBSS-BR-012 |
| **TBSS-FR-003** | Tải bản in/XML thông báo 04/SS | Tải bản in được kết xuất theo phiên bản XML hoặc XML gốc do SYNC lưu. | Should | TBSS-UC-003; TBSS-BR-011, TBSS-BR-012 |
| **TBSS-FR-004** | Khởi tạo đồng bộ thủ công thông báo 04/SS | Tiếp nhận tài khoản và khoảng thời gian do người dùng chọn, gửi yêu cầu đồng bộ sang SYNC. | Must | TBSS-UC-004 |
| **TBSS-FR-005** | Phân loại và liên kết thông báo 04/SS mới | Tiếp nhận thông báo từ SYNC, phân loại chiều và liên kết các hóa đơn đã tồn tại khi tìm thấy theo bộ khóa. | Must | Sự kiện từ SYNC; TBSS-BR-001, TBSS-BR-002, TBSS-BR-003, TBSS-BR-005, TBSS-BR-007 |
| **TBSS-FR-006** | Liên kết thông báo 04/SS với hóa đơn mới | Khi hóa đơn mới được đồng bộ về, tìm thông báo đã tồn tại và ghi nhận/bổ sung liên kết phù hợp. | Must | Sự kiện từ INVOIC; TBSS-BR-002, TBSS-BR-003, TBSS-BR-006, TBSS-BR-007 |

---

## 2. Đặc tả chi tiết yêu cầu chức năng

### 2.1. TBSS-FR-001 — Tra cứu danh sách 04/SS theo từng hóa đơn

**Mô tả:** Tra cứu danh sách 04/SS theo tài khoản thuế, chiều Mua vào/Bán ra, ngày thông báo và nhóm phiên bản. Mỗi dòng kết quả tương ứng một hóa đơn trong `dshdon`; một thông báo có nhiều hóa đơn được hiển thị thành nhiều dòng.

**Kích hoạt:** Người dùng mở màn hình Quản lý hóa đơn → Thông báo hóa đơn sai sót (04/SS).

**Đầu vào:**
- Tài khoản thuế.
- Chiều hóa đơn: Mua vào/Bán ra.
- Nhóm phiên bản XML.
- Ngày thông báo.
- Các điều kiện lọc theo dữ liệu hóa đơn và thông báo được thể hiện trên màn hình.

**Xử lý:**
1. Nạp các tài khoản thuế mà người dùng được phép truy cập.
2. Hiển thị hai tab tra cứu:
   - **04/SS mới – Từ ngày 01/06/2025:** chỉ gồm PBan 2.1.0 và 2.1.1; mặc định chọn tab này.
   - **04/SS cũ – Trước ngày 01/06/2025:** gồm PBan 2.0.0.
3. Mặc định chọn chiều Bán ra; cho phép người dùng chuyển sang Mua vào.
4. Hiển thị bộ lọc và cột danh sách theo tab phiên bản đang chọn:
   - Các bộ lọc/cột chung: tài khoản thuế, loại hóa đơn, ngày thông báo, kết quả, ký hiệu, số hóa đơn, ngày hóa đơn, lý do, MST và tên người bán/mua.
   - Với PBan 2.0.0: hiển thị bộ lọc/cột Tính chất theo TCTBao/TChat.
   - Với PBan 2.1.0/2.1.1: hiển thị bộ lọc/cột Loại thông báo theo XML `Loai`, gồm Thông báo/Giải trình.
5. Khi người dùng nhập điều kiện và chọn **[Tìm kiếm]**, truy vấn các hóa đơn trong `dshdon` theo điều kiện, chiều và phiên bản đang chọn.
6. Trả mỗi hóa đơn phù hợp thành một dòng; thông tin cấp thông báo được hiển thị trên các dòng hóa đơn tương ứng.

**Đầu ra:** Danh sách kết quả theo điều kiện tra cứu, hiển thị theo từng hóa đơn và có phân trang.

**Ngoại lệ:**
- Chưa có tài khoản thuế: hướng dẫn khai báo tại TAXACC.
- Từ ngày lớn hơn Đến ngày: báo lỗi, không truy vấn.
- Không có kết quả: hiển thị “Không có dữ liệu”.
- Truy vấn lỗi: thông báo lỗi và giữ điều kiện lọc.

### 2.2. TBSS-FR-002 — Xem bản thể hiện thông báo 04/SS

**Mô tả:** Cho phép người dùng mở và xem bản thể hiện thông báo theo đúng phiên bản XML. Số hóa đơn trong bảng chi tiết là liên kết mở hóa đơn gốc tương ứng tại INVOIC. Cửa sổ xem không thực hiện in trực tiếp hoặc tải tệp.

**Kích hoạt:** Người dùng chọn **[Xem]** tại một dòng thông báo trên danh sách.

**Đầu vào:** Thông báo 04/SS được chọn.

**Xử lý:**
1. Mở cửa sổ xem thông báo.
2. Hiển thị bản thể hiện theo PBan của XML nguồn.
3. Hiển thị số hóa đơn trong bảng chi tiết dưới dạng liên kết.
4. Khi người dùng nhấn số hóa đơn, mở màn hình chi tiết hóa đơn gốc tương ứng tại INVOIC.
5. Cho phép người dùng đóng màn hình chi tiết hóa đơn để quay lại cửa sổ xem thông báo hoặc đóng cửa sổ xem để quay lại danh sách.

**Đầu ra:** Bản thể hiện thông báo theo phiên bản XML và khả năng điều hướng đến hóa đơn gốc tương ứng.

**Ngoại lệ:** Không tải/kết xuất được bản thể hiện: thông báo “Không thể tải bản in thông báo”.

**Giới hạn:** Cửa sổ xem chỉ phục vụ xem; thao tác tải bản in/XML thuộc TBSS-FR-003.

### 2.3. TBSS-FR-003 — Tải bản in/XML thông báo 04/SS

**Mô tả:** Cho phép người dùng tải bản in hoặc XML gốc của thông báo 04/SS từ danh sách.

**Kích hoạt:** Người dùng chọn **[Tải bản in]** hoặc **[Tải XML]** tại dòng thông báo.

**Đầu vào:** Thông báo được chọn và loại tệp cần tải.

**Xử lý:**
1. Xác định PBan của thông báo.
2. Nếu chọn tải bản in, kết xuất tệp theo đúng phiên bản XML.
3. Nếu chọn tải XML, cung cấp XML gốc đã được SYNC lưu.
4. Trả tệp để trình duyệt tải về thiết bị người dùng.

**Đầu ra:** Tệp bản in hoặc XML gốc của thông báo được chọn.

**Ngoại lệ:**
- Không tìm thấy XML gốc hoặc PBan không hợp lệ: thông báo không thể tải dữ liệu.
- Kết xuất/tải tệp thất bại: thông báo lỗi và cho phép người dùng thao tác lại.

### 2.4. TBSS-FR-004 — Khởi tạo đồng bộ thủ công thông báo 04/SS

**Mô tả:** Người dùng khởi tạo yêu cầu đồng bộ thủ công tại TBSS. TBSS gửi yêu cầu gồm tài khoản thuế và khoảng thời gian sang SYNC; SYNC thực hiện kết nối CQT.

**Kích hoạt:** Người dùng chọn **[Đồng bộ 04/SS]** tại màn hình danh sách TBSS.

**Đầu vào:**
- Tài khoản thuế.
- Từ ngày – Đến ngày.

**Xử lý:**
1. Người dùng chọn tài khoản thuế và khoảng thời gian.
2. Kiểm tra dữ liệu nhập: tài khoản và khoảng thời gian phải được cung cấp; Từ ngày không lớn hơn Đến ngày.
3. Kiểm tra điều kiện tài khoản theo thông tin tài khoản thuế được lưu tại TAXACC.
4. Nếu hợp lệ, gửi yêu cầu cùng tài khoản và khoảng thời gian sang SYNC.
5. Tiếp nhận và hiển thị trạng thái/kết quả do SYNC phản hồi; hiển thị số lượng thông báo mới nếu SYNC cung cấp.

**Đầu ra:** Trạng thái gửi yêu cầu, trạng thái/kết quả xử lý hoặc lỗi do SYNC phản hồi.

**Ngoại lệ:**
- Thiếu tài khoản/khoảng thời gian: yêu cầu bổ sung.
- Từ ngày lớn hơn Đến ngày: báo lỗi, không gửi yêu cầu.
- Tài khoản chưa đủ điều kiện kết nối: báo lỗi, không gửi yêu cầu.
- SYNC/CQT lỗi hoặc timeout: hiển thị trạng thái/lỗi do SYNC phản hồi.

**Luồng thay thế:** SYNC phản hồi không có thông báo mới: hiển thị kết quả không có dữ liệu mới.

**Giới hạn trách nhiệm:** TBSS không trực tiếp gọi API CQT, quản lý phiên/token hoặc thực hiện retry kết nối. Việc kết nối CQT, tiếp nhận dữ liệu, lưu XML/PBan và xử lý trùng thuộc SYNC.

### 2.5. TBSS-FR-005 — Phân loại và liên kết thông báo 04/SS mới

**Mô tả:** TBSS tiếp nhận thông báo 04/SS do SYNC chuyển sang và thực hiện phân loại chiều, tìm kiếm/liên kết với các hóa đơn đã tồn tại.

**Kích hoạt:** SYNC chuyển thông báo 04/SS mới sang TBSS theo cơ chế tự động hoặc sau đồng bộ thủ công.

**Đầu vào:** Thông báo 04/SS do SYNC chuyển; dữ liệu tài khoản thuế và dữ liệu hóa đơn hiện có tại INVOIC.

**Xử lý:**
1. Tiếp nhận thông báo 04/SS do SYNC chuyển sang.
2. Thực hiện phân loại chiều thông báo theo quy tắc tại DOC-04.
3. Với thông báo đủ điều kiện phân loại, tìm và ghi nhận quan hệ liên kết với các hóa đơn đã tồn tại theo quy tắc và bộ khóa tại DOC-04.
4. Giữ dữ liệu thông báo/dòng hóa đơn chưa liên kết để có thể xử lý khi dữ liệu hóa đơn tương ứng được đồng bộ về sau.

**Đầu ra:** Thông báo được phân loại theo kết quả xử lý; các quan hệ liên kết tìm được được ghi nhận để TBSS và INVOIC truy xuất.

**Ngoại lệ:**
- Dữ liệu đầu vào không đủ để phân loại hoặc đối chiếu: không tạo kết quả phân loại/liên kết khi chưa đủ căn cứ.
- Không tìm thấy hóa đơn tương ứng: không tạo liên kết; giữ dữ liệu thông báo/dòng hóa đơn.

### 2.6. TBSS-FR-006 — Liên kết thông báo 04/SS với hóa đơn mới

**Mô tả:** Khi hóa đơn mới được đồng bộ về, TBSS tìm các thông báo 04/SS đã tiếp nhận có chứa hóa đơn đó và ghi nhận/bổ sung quan hệ liên kết phù hợp.

**Kích hoạt:** INVOIC phát sinh sự kiện hóa đơn mới được đồng bộ và lưu thành công.

**Đầu vào:** Dữ liệu hóa đơn mới; các thông báo 04/SS đã được TBSS tiếp nhận.

**Xử lý:**
1. Tiếp nhận sự kiện hóa đơn mới từ INVOIC.
2. Tìm các thông báo 04/SS đã tồn tại có dòng hóa đơn tương ứng với hóa đơn mới.
3. Với thông báo chưa được phân loại, thực hiện phân loại theo DOC-04 khi dữ liệu đầu vào đã đủ căn cứ.
4. Ghi nhận/bổ sung quan hệ liên kết khi thông báo và hóa đơn đáp ứng điều kiện liên kết tại DOC-04.
5. Không tạo quan hệ liên kết trùng; giữ nguyên dữ liệu nếu chưa đủ điều kiện liên kết.

**Đầu ra:** Các quan hệ liên kết phù hợp được ghi nhận để TBSS và INVOIC truy xuất.

**Ngoại lệ:**
- Dữ liệu hóa đơn mới không đủ để đối chiếu: không tạo liên kết.
- Không tìm thấy thông báo tương ứng: không phát sinh liên kết.
- Thông báo chưa đủ điều kiện phân loại/liên kết: giữ nguyên dữ liệu, không tạo quan hệ khi chưa đủ căn cứ.


