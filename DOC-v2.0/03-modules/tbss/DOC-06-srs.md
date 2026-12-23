# DOC-06 — Đặc tả Yêu cầu Phần mềm Phân hệ Quản lý Thông báo Sai sót (TBSS)

| Phiên bản | Ngày | Tác giả | Trạng thái |
|-----------|------|---------|------------|
| 2.1 | 2026-12-23 | BA | Draft |

> **Phân hệ:** `TBSS` — Quản lý Thông báo Hóa đơn Sai sót (Mẫu 04/SS-HĐĐT)

---

## 1. Danh sách Yêu cầu chức năng

| Mã FR | Tên chức năng | Mô tả tóm tắt | Ưu tiên | Truy xuất UC / BR |
|:---:|---|---|:---:|---|
| **TBSS-FR-001** | Tra cứu danh sách 04/SS theo từng hóa đơn | Cung cấp màn hình tra cứu theo tài khoản thuế, chiều, nhóm phiên bản và điều kiện lọc; mỗi dòng kết quả tương ứng một hóa đơn trong `dshdon`. | Must | TBSS-UC-001; TBSS-BR-001, 003, 004, 008, 009, 010 |
| **TBSS-FR-002** | Hiển thị bản thể hiện thông báo 04/SS | Hiển thị bản thể hiện theo đúng cấu trúc và phiên bản XML; hỗ trợ mở hóa đơn gốc từ số hóa đơn trong bảng chi tiết. | Must | TBSS-UC-002; TBSS-BR-008, 009, 011, 012 |
| **TBSS-FR-003** | Tải bản in/XML thông báo 04/SS | Cung cấp bản in được kết xuất theo phiên bản XML hoặc XML gốc đã lưu. | Should | TBSS-UC-003; TBSS-BR-011 |
| **TBSS-FR-004** | Khởi tạo đồng bộ thủ công thông báo 04/SS | Tiếp nhận lựa chọn tài khoản/khoảng thời gian và gửi yêu cầu đồng bộ sang SYNC; TBSS không trực tiếp kết nối CQT. | Must | TBSS-UC-004 |
| **TBSS-FR-005** | Tiếp nhận, phân loại và liên kết thông báo 04/SS | Khi nhận thông báo từ SYNC, phân loại chiều và tìm/liên kết các hóa đơn đã tồn tại theo bộ khóa. | Must | TBSS-BR-001, 002, 003, 005, 006, 007 |
| **TBSS-FR-006** | Bổ sung liên kết khi hóa đơn mới được đồng bộ | Khi INVOIC có hóa đơn mới, tìm các thông báo đã tồn tại, phân loại nếu đủ điều kiện và tạo/bổ sung quan hệ liên kết phù hợp. | Must | TBSS-BR-002, 003, 006, 007 |

---

## 2. Đặc tả chi tiết yêu cầu chức năng

### 2.1. TBSS-FR-001 — Tra cứu danh sách 04/SS theo từng hóa đơn

**Mô tả:** Cung cấp danh sách thông báo 04/SS theo tài khoản thuế, chiều Mua vào/Bán ra, nhóm phiên bản và điều kiện tra cứu. Mỗi dòng kết quả đại diện cho một hóa đơn được kê khai trong `dshdon`; một thông báo có nhiều hóa đơn tạo nhiều dòng.

**Kích hoạt:** Người dùng mở màn hình Thông báo hóa đơn sai sót (04/SS) hoặc thay đổi điều kiện tra cứu.

**Đầu vào:**
- Tài khoản thuế.
- Chiều thông báo: Bán ra/Mua vào.
- Nhóm phiên bản XML.
- Khoảng ngày thông báo, kết quả xử lý và các điều kiện hóa đơn: ký hiệu, số hóa đơn, lý do, MST/tên người bán hoặc người mua.
- Trường đặc thù theo phiên bản: Tính chất đối với PBan 2.0.0; Loại thông báo đối với PBan 2.1.0/2.1.1.

**Xử lý:**
1. Chỉ truy xuất dữ liệu thuộc tài khoản thuế người dùng được phép truy cập.
2. Phân nhóm theo PBan XML, không dựa vào ngày lập hoặc ngày đồng bộ:
   - Tab **04/SS mới – Từ ngày 01/06/2025**: PBan 2.1.0 và 2.1.1.
   - Tab **04/SS cũ – Trước ngày 01/06/2025**: PBan trước 2.1.0.
   - Mặc định chọn tab mới và chiều Bán ra.
3. Áp dụng điều kiện lọc trên dữ liệu thông báo hoặc từng dòng hóa đơn tương ứng.
4. Trả về mỗi hóa đơn trong `dshdon` thành một dòng; thông tin cấp thông báo được lặp lại trên các dòng hóa đơn thuộc cùng thông báo.
5. Chỉ hiển thị thông báo đã xác định chiều trong danh sách Mua vào/Bán ra. Thông báo chưa xác định chiều được bảo toàn nhưng không xuất hiện trong hai danh sách.

**Đầu ra:**
- Danh sách kết quả theo điều kiện, có phân trang.
- Trường dữ liệu cấp thông báo và cấp hóa đơn tương ứng.
- Thông báo không có dữ liệu hoặc lỗi truy vấn khi phát sinh.

**Ngoại lệ/kiểm soát:**
- Chưa có tài khoản thuế: hướng dẫn người dùng khai báo tại TAXACC.
- Từ ngày lớn hơn Đến ngày: báo lỗi và không truy vấn.
- Không có kết quả: hiển thị “Không có dữ liệu”.
- Lỗi truy vấn: thông báo lỗi và giữ điều kiện lọc.

### 2.2. TBSS-FR-002 — Hiển thị bản thể hiện thông báo 04/SS

**Mô tả:** Hiển thị bản thể hiện của thông báo theo đúng phiên bản XML nguồn; số hóa đơn trong bảng chi tiết cho phép điều hướng đến hóa đơn gốc tương ứng tại INVOIC.

**Kích hoạt:** Người dùng chọn **[Xem]** tại một thông báo trong danh sách.

**Đầu vào:** Định danh thông báo và quyền truy cập của người dùng.

**Xử lý:**
1. Truy xuất XML/PBan đã được SYNC lưu.
2. Xác định phiên bản thông điệp và diễn giải các chỉ tiêu theo cấu trúc tương ứng.
3. Kết xuất và hiển thị bản thể hiện gồm thông tin chung, danh sách hóa đơn và các chỉ tiêu thuộc phiên bản.
4. Hiển thị số hóa đơn trong bảng chi tiết dưới dạng liên kết đến hóa đơn gốc tương ứng tại INVOIC.
5. Kiểm tra quyền truy cập đối với thông báo và hóa đơn đích.

**Đầu ra:** Bản thể hiện thông báo; thao tác điều hướng mở đúng hóa đơn gốc tại INVOIC.

**Ngoại lệ:** Không tìm thấy XML/PBan hoặc không thể kết xuất: thông báo lỗi, không hiển thị bản thể hiện sai lệch.

**Giới hạn:** Chức năng chỉ phục vụ xem; không in trực tiếp hoặc tải tệp. Tải tệp thuộc FR-003.

### 2.3. TBSS-FR-003 — Tải bản in/XML thông báo 04/SS

**Mô tả:** Cho phép tải bản in được kết xuất theo phiên bản XML hoặc tải XML gốc do SYNC lưu.

**Kích hoạt:** Người dùng chọn **[Tải bản in]** hoặc **[Tải XML]** tại thông báo.

**Đầu vào:** Định danh thông báo, loại tệp cần tải và quyền truy cập.

**Xử lý:**
1. Kiểm tra quyền truy cập thông báo.
2. Xác định PBan của thông báo.
3. Nếu chọn bản in, kết xuất tệp theo đúng phiên bản XML; nếu chọn XML, cung cấp nguyên bản XML do SYNC lưu.
4. Trả tệp cho trình duyệt tải xuống.

**Đầu ra:** Tệp bản in hoặc XML gốc thuộc đúng thông báo/tài khoản thuế.

**Ngoại lệ:** Không tìm thấy XML/PBan không hợp lệ hoặc kết xuất/tải tệp thất bại: thông báo lỗi; cho phép người dùng thao tác lại.

### 2.4. TBSS-FR-004 — Khởi tạo đồng bộ thủ công thông báo 04/SS

**Mô tả:** Tiếp nhận yêu cầu đồng bộ thủ công do người dùng khởi tạo tại TBSS và chuyển yêu cầu sang SYNC.

**Kích hoạt:** Người dùng chọn **[Đồng bộ 04/SS]**.

**Đầu vào:** Tài khoản thuế, ngày bắt đầu, ngày kết thúc và thông tin người dùng thực hiện.

**Xử lý:**
1. Kiểm tra người dùng có quyền thao tác với tài khoản thuế được chọn.
2. Kiểm tra tài khoản và khoảng thời gian; ngày bắt đầu không được lớn hơn ngày kết thúc.
3. Gửi yêu cầu gồm tài khoản thuế và khoảng thời gian sang SYNC.
4. Tiếp nhận trạng thái/kết quả phản hồi từ SYNC và hiển thị cho người dùng.
5. Nếu SYNC cung cấp số lượng thông báo mới, hiển thị số lượng đó.

**Đầu ra:** Trạng thái tiếp nhận/gửi yêu cầu, kết quả hoặc lỗi do SYNC phản hồi.

**Ngoại lệ:**
- Thiếu tài khoản hoặc khoảng thời gian: yêu cầu bổ sung.
- Khoảng thời gian không hợp lệ: báo lỗi, không gửi yêu cầu.
- Tài khoản không đủ điều kiện: thông báo và không gửi yêu cầu.
- SYNC/CQT lỗi hoặc timeout: hiển thị trạng thái/lỗi do SYNC phản hồi.

**Giới hạn trách nhiệm:** TBSS không trực tiếp gọi API CQT, quản lý phiên/token, tiếp nhận dữ liệu CQT, xử lý trùng hoặc retry kết nối. Các xử lý này thuộc SYNC.

### 2.5. TBSS-FR-005 — Tiếp nhận, phân loại và liên kết thông báo 04/SS

**Mô tả:** Khi SYNC chuyển thông báo 04/SS mới sang TBSS, hệ thống tự động xác định chiều thông báo và tìm/liên kết các hóa đơn đã tồn tại.

**Kích hoạt:** SYNC chuyển thông báo 04/SS mới sang TBSS, theo cơ chế tự động hoặc sau yêu cầu đồng bộ thủ công.

**Đầu vào:**
- Dữ liệu thông báo 04/SS và danh sách hóa đơn trong `dshdon`.
- MST tài khoản thuế.
- MST gửi/lập 04/SS.
- Dữ liệu hóa đơn hiện có tại INVOIC.

**Xử lý:**
1. Tiếp nhận dữ liệu thông báo do SYNC chuyển sang; việc lưu XML gốc/PBan và chống trùng thông báo thuộc SYNC.
2. So sánh MST tài khoản thuế với MST gửi/lập 04/SS:
   - Trùng MST: phân loại **Bán ra**.
   - Khác MST: chỉ phân loại **Mua vào** khi tìm thấy ít nhất một hóa đơn mua vào khớp bộ khóa.
   - Không tìm thấy hóa đơn mua vào khớp hoặc thiếu dữ liệu định danh: giữ trạng thái **Chưa xác định chiều**.
3. Với thông báo đã xác định chiều, tìm các hóa đơn đã tồn tại theo bộ khóa gồm MST người bán trên hóa đơn, ký hiệu mẫu hóa đơn, ký hiệu hóa đơn và số hóa đơn.
4. Ghi nhận quan hệ liên kết cho từng hóa đơn khớp. Hóa đơn chưa khớp được giữ ở trạng thái chưa liên kết để xử lý khi hóa đơn được đồng bộ về sau.
5. Xử lý từng dòng hóa đơn độc lập; lỗi một dòng không làm dừng xử lý các dòng còn lại.

**Đầu ra:**
- Chiều thông báo: Bán ra, Mua vào hoặc Chưa xác định chiều.
- Các quan hệ liên kết thông báo–hóa đơn được ghi nhận.
- Dữ liệu thông báo chưa liên kết được bảo toàn để xử lý tiếp khi có dữ liệu phù hợp.

**Ngoại lệ/kiểm soát:**
- Thiếu MST tài khoản hoặc MST gửi/lập: giữ Chưa xác định chiều, không liên kết theo chiều.
- Thiếu trường khóa hoặc dữ liệu không đọc được: không phân loại/liên kết dữ liệu đó; ghi nhận lỗi.
- Không tìm thấy hóa đơn khớp: không tạo liên kết, không xóa thông báo/dòng hóa đơn.
- Thông báo đã xác định chiều: giữ nguyên chiều, không phân loại lại khi tiếp nhận xử lý tiếp.

### 2.6. TBSS-FR-006 — Bổ sung liên kết khi hóa đơn mới được đồng bộ

**Mô tả:** Khi hóa đơn mới được lưu tại INVOIC, TBSS tìm các thông báo 04/SS đã tiếp nhận có chứa hóa đơn đó; phân loại thông báo chưa xác định chiều nếu đủ căn cứ và tạo/bổ sung quan hệ liên kết phù hợp.

**Kích hoạt:** INVOIC phát sinh sự kiện hóa đơn mới được đồng bộ và lưu thành công.

**Đầu vào:**
- Dữ liệu hóa đơn mới, gồm bộ khóa liên kết.
- Danh sách thông báo 04/SS đã được TBSS tiếp nhận.
- MST tài khoản thuế, MST gửi/lập 04/SS và loại hóa đơn khi cần phân loại.

**Xử lý:**
1. Tiếp nhận sự kiện hóa đơn mới từ INVOIC.
2. Dùng bộ khóa gồm MST người bán trên hóa đơn, ký hiệu mẫu hóa đơn, ký hiệu hóa đơn và số hóa đơn để tìm các thông báo 04/SS đã tồn tại có chứa hóa đơn đó; không chỉ tìm thông báo chưa có liên kết.
3. Với thông báo chưa xác định chiều, thực hiện phân loại theo FR-005. Chỉ phân loại Mua vào khi hóa đơn khớp là hóa đơn mua vào (type là `purchase` hoặc `purchase_sco`).
4. Nếu thông báo đã xác định chiều phù hợp và bộ khóa khớp, ghi nhận/bổ sung quan hệ liên kết nếu quan hệ đó chưa tồn tại.
5. Thông báo đã có liên kết với hóa đơn khác vẫn được bổ sung liên kết mới nếu có căn cứ khớp.
6. Xử lý từng thông báo/quan hệ độc lập; không tạo quan hệ trùng.

**Đầu ra:** Các quan hệ liên kết phù hợp được ghi nhận và cung cấp cho INVOIC truy xuất.

**Ngoại lệ/kiểm soát:**
- Hóa đơn thiếu trường khóa hoặc dữ liệu không đọc được: không tìm kiếm/liên kết; ghi nhận lỗi.
- Không tìm thấy thông báo khớp: không phát sinh liên kết.
- Thông báo chưa đủ căn cứ xác định chiều: bảo toàn trạng thái, không tạo liên kết.
- Thông báo đã xác định chiều: giữ nguyên chiều, không phân loại lại.
- Một hóa đơn khớp nhiều thông báo: xử lý tất cả thông báo phù hợp.

---

## 3. Yêu cầu phi chức năng

| Mã NFR | Nhóm | Yêu cầu | FR áp dụng |
|---|---|---|---|
| NFR-01 | Hiệu năng | Truy vấn danh sách có phân trang, không tải toàn bộ dữ liệu; chỉ tiêu thời gian đáp ứng cần được xác định khi thiết kế/kiểm thử. | FR-001 |
| NFR-02 | Hiệu năng | Đối chiếu bộ khóa có chỉ mục; xử lý liên kết không làm chậm tiến trình đồng bộ hóa đơn. | FR-005, FR-006 |
| NFR-03 | Độ tin cậy | Không tạo quan hệ liên kết trùng; lỗi một thông báo/dòng hóa đơn không làm mất hoặc dừng xử lý dữ liệu khác. | FR-005, FR-006 |
| NFR-04 | Toàn vẹn dữ liệu | XML gốc/PBan được SYNC bảo toàn; bản thể hiện nhất quán với phiên bản XML nguồn; thông báo chưa xác định chiều/chưa liên kết không bị loại bỏ. | FR-002, FR-003, FR-005, FR-006 |
| NFR-05 | Bảo mật | Người dùng chỉ truy cập thông báo và hóa đơn thuộc tài khoản được phân quyền, kể cả khi truy cập trực tiếp URL. | FR-001, FR-002, FR-003 |
| NFR-06 | Giám sát | Ghi nhận kết quả yêu cầu đồng bộ và log tiếp nhận/liên kết, gồm tài khoản, số lượng xử lý, lỗi và lý do lỗi; không ghi token/mật khẩu. | FR-004, FR-005, FR-006 |
| NFR-07 | Khả dụng | SYNC chịu trách nhiệm kết nối CQT và retry; TBSS tiếp nhận trạng thái/kết quả từ SYNC. | FR-004 |
| NFR-08 | Khả năng sử dụng | Thông báo lỗi/validation rõ nguyên nhân; giao diện nhất quán với quy ước chung của hệ thống. | FR-001…FR-004 |
