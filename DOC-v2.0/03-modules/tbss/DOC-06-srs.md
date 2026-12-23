# DOC-06 — Đặc tả Yêu cầu Chức năng Phân hệ TBSS

| Phiên bản | Ngày | Tác giả | Trạng thái |
|---|---|---|---|
| 2.1 | 2026-12-23 | BA | Draft |

> **Phân hệ:** `TBSS` — Quản lý Thông báo Hóa đơn Sai sót (Mẫu 04/SS-HĐĐT)
> **Tài liệu đối chiếu:** FS-TBSS v0.2; DOC-04 Business Rules; DOC-05 Use Cases.

---

## 1. Danh sách yêu cầu chức năng

| Mã FR | Tên chức năng | Mô tả | Ưu tiên | Truy xuất UC |
|---|---|---|:---:|---|
| **TBSS-FR-001** | Tra cứu danh sách 04/SS theo từng hóa đơn | Tra cứu theo tài khoản thuế, chiều Mua vào/Bán ra, nhóm phiên bản và điều kiện lọc; mỗi dòng kết quả tương ứng một hóa đơn trong `dshdon`. | Must | TBSS-UC-001 |
| **TBSS-FR-002** | Xem bản thể hiện thông báo 04/SS | Hiển thị bản thể hiện theo phiên bản XML; cho phép mở hóa đơn gốc tại INVOIC từ số hóa đơn trong bảng chi tiết. | Must | TBSS-UC-002 |
| **TBSS-FR-003** | Tải bản in/XML thông báo 04/SS | Tải bản in được kết xuất theo phiên bản XML hoặc XML gốc do SYNC lưu. | Should | TBSS-UC-003 |
| **TBSS-FR-004** | Khởi tạo đồng bộ thủ công thông báo 04/SS | Tiếp nhận tài khoản và khoảng thời gian do người dùng chọn, gửi yêu cầu đồng bộ sang SYNC. | Must | TBSS-UC-004 |
| **TBSS-FR-005** | Phân loại và liên kết thông báo 04/SS mới | Tiếp nhận thông báo từ SYNC, phân loại chiều và liên kết các hóa đơn đã tồn tại khi tìm thấy theo bộ khóa. | Must | Sự kiện từ SYNC |
| **TBSS-FR-006** | Liên kết thông báo 04/SS với hóa đơn mới | Khi hóa đơn mới được đồng bộ về, tìm thông báo đã tồn tại và ghi nhận/bổ sung liên kết phù hợp. | Must | Sự kiện từ INVOIC |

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

**Mô tả:** TBSS tiếp nhận thông báo 04/SS do SYNC chuyển sang theo cơ chế tự động hoặc sau đồng bộ thủ công; phân loại chiều và tìm/liên kết các hóa đơn đã tồn tại trong hệ thống.

**Kích hoạt:** SYNC chuyển thông báo 04/SS mới sang TBSS.

**Đầu vào:**
- Thông báo 04/SS và danh sách hóa đơn trong `dshdon` do SYNC chuyển.
- MST tài khoản thuế.
- MST gửi/lập 04/SS.
- Dữ liệu hóa đơn hiện có trong INVOIC.

**Xử lý:**
1. Tiếp nhận thông báo do SYNC chuyển sang. XML gốc/PBan và việc chống trùng thông báo do SYNC đảm nhiệm.
2. So sánh MST tài khoản với MST gửi/lập 04/SS:
   - Trùng MST: phân loại Bán ra.
   - Khác MST: kiểm tra hóa đơn mua vào khớp bộ khóa; có ít nhất một hóa đơn mua vào khớp thì phân loại Mua vào, nếu không thì để Chưa xác định chiều.
3. Với thông báo đã xác định chiều, tìm hóa đơn đã tồn tại theo bộ khóa: MST người bán trên hóa đơn, ký hiệu mẫu hóa đơn, ký hiệu hóa đơn và số hóa đơn. Việc tìm/liên kết áp dụng cho cả thông báo Bán ra và Mua vào.
4. Ghi nhận liên kết với hóa đơn khớp. Hóa đơn chưa khớp vẫn được giữ trong dữ liệu thông báo để có thể xử lý khi hóa đơn được đồng bộ về sau.

**Đầu ra:**
- Thông báo được phân loại Bán ra, Mua vào hoặc Chưa xác định chiều.
- Quan hệ liên kết với các hóa đơn đã tồn tại và khớp bộ khóa.
- Dữ liệu thông báo/dòng hóa đơn chưa liên kết được bảo toàn.

**Ngoại lệ:**
- Thiếu MST tài khoản hoặc MST gửi/lập: giữ thông báo ở trạng thái Chưa xác định chiều và chưa liên kết theo chiều.
- Dữ liệu thông báo/hóa đơn thiếu trường khóa hoặc không đọc được: không phân loại/liên kết dữ liệu đó; ghi nhận lỗi, không ảnh hưởng thông báo khác.
- Không tìm thấy hóa đơn khớp: giữ thông báo/dòng hóa đơn, không tạo liên kết.

**Luồng thay thế:**
- Thông báo đã được phân loại: giữ nguyên chiều đã xác định và tiếp tục tìm/liên kết hóa đơn còn thiếu, không phân loại lại.
- Thông báo có nhiều hóa đơn: xử lý từng hóa đơn độc lập; lỗi một hóa đơn không làm dừng xử lý các hóa đơn còn lại.

### 2.6. TBSS-FR-006 — Liên kết thông báo 04/SS với hóa đơn mới

**Mô tả:** Khi hóa đơn mới được đồng bộ về, TBSS dùng bộ khóa của hóa đơn để tìm các thông báo 04/SS đã tồn tại, phân loại nếu cần và ghi nhận/bổ sung liên kết phù hợp.

**Kích hoạt:** INVOIC/hệ thống phát sinh sự kiện hóa đơn mới được đồng bộ về và lưu thành công.

**Đầu vào:**
- Dữ liệu hóa đơn mới và bộ khóa liên kết.
- Các thông báo 04/SS đã được TBSS tiếp nhận.
- MST tài khoản, MST gửi/lập 04/SS và loại hóa đơn khi cần phân loại.

**Xử lý:**
1. Tiếp nhận sự kiện hóa đơn mới được đồng bộ về.
2. Dùng bộ khóa của hóa đơn mới để tìm các thông báo 04/SS đã tồn tại có chứa hóa đơn đó; không chỉ tìm thông báo chưa có liên kết.
3. Với thông báo chưa được phân loại, thực hiện phân loại theo cách xử lý tại FR-005. Chỉ phân loại Mua vào khi hóa đơn khớp là hóa đơn mua vào (`type` là `purchase` hoặc `purchase_sco`).
4. Nếu thông báo đã xác định chiều phù hợp, ghi nhận/bổ sung liên kết giữa hóa đơn mới và thông báo; áp dụng cả khi thông báo đã liên kết với hóa đơn khác.
5. Không tạo quan hệ trùng. Nếu không tìm thấy thông báo phù hợp hoặc thông báo chưa đủ điều kiện xác định chiều thì không tạo liên kết; bảo toàn dữ liệu.

**Đầu ra:** Các quan hệ liên kết phù hợp được ghi nhận để TBSS và INVOIC truy xuất.

**Ngoại lệ:**
- Hóa đơn mới thiếu trường khóa hoặc dữ liệu không đọc được: không tìm kiếm/liên kết; ghi nhận lỗi.
- Không tìm thấy thông báo khớp: không phát sinh liên kết.
- Thiếu dữ liệu để phân loại/liên kết hoặc thông báo chưa xác định được chiều: giữ nguyên trạng thái, không tạo liên kết không đủ căn cứ.

**Luồng thay thế:**
- Một hóa đơn mới được tham chiếu trong nhiều thông báo: tìm và xử lý tất cả thông báo phù hợp.
- Thông báo đã được phân loại: giữ nguyên chiều, không phân loại lại.
- Thông báo đã có liên kết với hóa đơn khác: vẫn bổ sung liên kết với hóa đơn mới nếu bộ khóa khớp và quan hệ chưa tồn tại.

---

## 3. Giới hạn phạm vi chức năng

Các nội dung sau không được đặc tả thành FR của TBSS vì thuộc phân hệ hoặc tài liệu khác:
- Kết nối/gọi API CQT, quản lý token/phiên kết nối, nhận dữ liệu CQT, lưu XML/PBan và chống trùng thông báo: SYNC/TAXACC.
- Hiển thị biểu tượng cảnh báo và màn hình xem 04/SS tại chi tiết hóa đơn: FS INVOIC.
- Quy tắc phân loại, điều kiện xác định chiều, bộ khóa và nguyên tắc quản lý quan hệ: DOC-04 Business Rules.
- Các tương tác của người dùng để tra cứu, xem, tải và khởi tạo đồng bộ: DOC-05 Use Cases; DOC-06 chỉ đặc tả hành vi chức năng hệ thống đáp ứng các tương tác/sự kiện đó.
