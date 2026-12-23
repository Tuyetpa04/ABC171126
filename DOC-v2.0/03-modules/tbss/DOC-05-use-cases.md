# DOC-05 — Ca sử dụng Phân hệ Quản lý Thông báo Sai sót (TBSS)

| Phiên bản | Ngày | Tác giả | Trạng thái |
|-----------|------|---------|------------|
| 2.0 | 2026-11-08 | BA | Baseline Unified v2.0 |

> **Phân hệ:** `TBSS` — Quản lý Thông báo Hóa đơn Sai sót (Mẫu 04/SS-HĐĐT)  

## Căn cứ

- mSMI - Tài liệu HDSD phần mềm quản lý rủi ro hóa đơn.docx (Mục 6.16 – Thông báo 04SS).
- Nghị định số 254/2026/NĐ-CP về hóa đơn điện tử và chứng từ điện tử.
- Thông tư số 91/2026/TT-BTC: hướng dẫn nghiệp vụ và Mẫu 04/SS-HĐĐT tại Phụ lục III.
- Quyết định số 1233/QĐ-CT ngày 27/08/2026: căn cứ kỹ thuật về thành phần dữ liệu nghiệp vụ và phương thức truyền nhận với cơ quan thuế, bao gồm các phiên bản thông điệp được áp dụng.
- Quyết định số 1450/QĐ-TCT và các văn bản sửa đổi, bổ sung liên quan: căn cứ đối chiếu cấu trúc dữ liệu phiên bản 2.0.0.

---

## 1. Danh sách Ca sử dụng (Use Cases)

| Mã Use Case | Tên Ca sử dụng | Tác nhân chính | Mức ưu tiên | Mô tả tóm tắt | Truy xuất BR / FR |
|:---:|---|:---:|:---:|---|---|
| **TBSS-UC-001** | Tra cứu Danh sách 04/SS theo từng hóa đơn | Kế toán viên | Must | Tra cứu thông báo theo tài khoản thuế, chiều, phiên bản, ngày thông báo và thông tin hóa đơn; mỗi dòng kết quả tương ứng một hóa đơn trong `dshdon`. | TBSS-BR-001, TBSS-BR-003, TBSS-BR-004, TBSS-BR-007, TBSS-BR-009, TBSS-BR-010; TBSS-FR-001 |
| **TBSS-UC-002** | Xem Bản thể hiện thông báo 04/SS | Kế toán viên | Must | Xem bản thể hiện theo đúng phiên bản XML; từ số hóa đơn trong bảng chi tiết có thể mở hóa đơn gốc tại INVOIC. | TBSS-BR-008, TBSS-BR-009, TBSS-BR-011, TBSS-BR-012; TBSS-FR-002 |
| **TBSS-UC-003** | Tải bản in/XML thông báo 04/SS | Kế toán viên | Should | Tải bản in được kết xuất theo phiên bản XML hoặc XML gốc do SYNC lưu. | TBSS-BR-011, TBSS-BR-012; TBSS-FR-003 |
| **TBSS-UC-004** | Khởi tạo đồng bộ thủ công thông báo 04/SS | Kế toán viên | Must | Chọn tài khoản thuế và khoảng thời gian, gửi yêu cầu đồng bộ thủ công sang SYNC; TBSS không trực tiếp kết nối/gọi API CQT. | TBSS-FR-004 |
| **TBSS-UC-005** | Tự động tiếp nhận, phân loại và liên kết thông báo 04/SS | SYNC, INVOIC | Must | Tiếp nhận thông báo từ SYNC để phân loại chiều và liên kết hóa đơn đã tồn tại; khi INVOIC đồng bộ hóa đơn mới, tìm thông báo đã tiếp nhận và bổ sung liên kết phù hợp. | TBSS-BR-001, TBSS-BR-002, TBSS-BR-003, TBSS-BR-005, TBSS-BR-006, TBSS-BR-007; TBSS-FR-005, TBSS-FR-006 |

---

## 2. Chi tiết Ca sử dụng

### 2.1. TBSS-UC-001: Tra cứu Danh sách 04/SS theo từng hóa đơn

#### Tác nhân
-  Kế toán viên (ACT-002).
#### Tiền điều kiện
-  Người dùng đã đăng nhập; có quyền truy cập dữ liệu của tài khoản thuế; thông báo đã được SYNC cung cấp và TBSS tiếp nhận.

#### Luồng sự kiện chính (Main Flow):
1. Người dùng chọn menu **Quản lý hóa đơn** → **Thông báo hóa đơn sai sót (04/SS)**.
2. Người dùng chọn tài khoản thuế và các điều kiện tra cứu cần thiết.
3. Người dùng chọn **[Tìm kiếm]**.
4. Hệ thống hiển thị danh sách thông báo 04/SS phù hợp với điều kiện tra cứu.
5. Người dùng chọn thông báo cần xem.


#### Luồng ngoại lệ:
- **EX-01:** Chưa có tài khoản thuế → hướng dẫn khai báo tại TAXACC.
- **EX-02:** Từ ngày lớn hơn Đến ngày → báo lỗi, không truy vấn.
- **EX-03:** Không có kết quả → hiển thị “Không có dữ liệu”.
- **EX-04:** Truy vấn lỗi → thông báo lỗi, giữ điều kiện lọc.

#### Luồng thay thế:
- Người dùng thay đổi điều kiện tra cứu và thực hiện tìm kiếm lại.

#### Hậu điều kiện:
- Danh sách hiển thị theo đúng điều kiện; không thay đổi dữ liệu thông báo.

---

### 2.2. TBSS-UC-002: Xem Bản thể hiện thông báo 04/SS

#### Tác nhân
-  Kế toán viên (ACT-002).
#### Tiền điều kiện
-  Thông báo tồn tại trong danh sách TBSS và người dùng có quyền xem thông báo của tài khoản thuế.

#### Luồng sự kiện chính (Main Flow):
1. Người dùng chọn **[Xem]** tại thông báo cần xem.
2. Hệ thống hiển thị bản thể hiện thông báo.
3. Người dùng chọn số hóa đơn trong bảng chi tiết để xem hóa đơn gốc tương ứng.
4. Hệ thống mở màn hình chi tiết hóa đơn tại INVOIC.
5. Người dùng đóng màn hình chi tiết hóa đơn hoặc cửa sổ xem thông báo để quay lại màn hình trước đó.


#### Luồng ngoại lệ:
- **EX-01:** Không tải/kết xuất được bản thể hiện → thông báo “Không thể tải bản in thông báo”.

#### Hậu điều kiện:
- Không thay đổi dữ liệu thông báo hoặc hóa đơn.

#### Giới hạn chức năng:
- Cửa sổ xem chỉ phục vụ xem bản thể hiện; không thực hiện in trực tiếp hoặc tải tệp. Chức năng tải được mô tả tại UC-003.

---

### 2.3. TBSS-UC-003: Tải bản in/XML thông báo 04/SS

#### Tác nhân
-  Kế toán viên (ACT-002).
#### Tiền điều kiện
-  Thông báo tồn tại trong danh sách TBSS; XML gốc/PBan đã được SYNC lưu và cung cấp; người dùng có quyền truy cập thông báo của tài khoản thuế.

#### Luồng sự kiện chính (Main Flow):
1. Người dùng chọn **[Tải bản in]** hoặc **[Tải XML]** tại thông báo cần tải.
2. Hệ thống cung cấp tệp theo lựa chọn của người dùng.
3. Trình duyệt tải tệp về thiết bị của người dùng.


#### Luồng ngoại lệ:
- **EX-01:** Không tìm thấy XML gốc hoặc PBan không hợp lệ → thông báo không thể tải dữ liệu.
- **EX-02:** Kết xuất/tải tệp thất bại → thông báo lỗi và cho phép người dùng thao tác lại.

#### Hậu điều kiện:
- Tệp được tải về; dữ liệu thông báo không thay đổi.

---

### 2.4. TBSS-UC-004: Khởi tạo đồng bộ thủ công thông báo 04/SS

#### Tác nhân
-  Kế toán viên (ACT-002).
#### Tiền điều kiện
-  Tài khoản thuế đã được cấu hình kết nối tại TAXACC; người dùng có quyền thao tác với tài khoản được chọn.

#### Luồng sự kiện chính (Main Flow):
1. Người dùng chọn tài khoản thuế và khoảng thời gian cần đồng bộ.
2. Người dùng chọn **[Đồng bộ 04/SS]**.
3. Hệ thống tiếp nhận yêu cầu và thông báo trạng thái xử lý/yêu cầu đã được gửi sang SYNC.


#### Luồng ngoại lệ:
- **EX-01:** Thiếu tài khoản hoặc khoảng thời gian → yêu cầu người dùng bổ sung.
- **EX-02:** Từ ngày lớn hơn Đến ngày → báo lỗi, không gửi yêu cầu.
- **EX-03:** Tài khoản chưa đủ điều kiện kết nối → báo lỗi, không gửi yêu cầu sang CQT.
- **EX-04:** SYNC/CQT lỗi hoặc timeout → hiển thị trạng thái/lỗi do SYNC phản hồi.

#### Luồng thay thế:
- **AF-01:** SYNC phản hồi không có thông báo mới → hiển thị kết quả không có dữ liệu mới.

#### Hậu điều kiện:
- Yêu cầu đồng bộ thủ công được gửi sang SYNC. Việc kết nối CQT, tiếp nhận dữ liệu, xử lý trùng và retry thuộc SYNC; TBSS xử lý thông báo được SYNC chuyển sang theo UC-005.

#### Giới hạn trách nhiệm:
- TBSS không trực tiếp gọi API CQT, quản lý phiên/token kết nối hoặc thực hiện retry kết nối CQT.\n
---

### 2.5. TBSS-UC-005: Tự động tiếp nhận, phân loại và liên kết thông báo 04/SS

#### Tác nhân
- SYNC: chuyển thông báo 04/SS mới và dữ liệu liên quan sang TBSS.
- INVOIC: phát sinh sự kiện hóa đơn mới được đồng bộ về.

#### Tiền điều kiện
- SYNC đã lưu thông báo 04/SS, XML gốc và PBan trước khi chuyển dữ liệu sang TBSS.
- Hoặc INVOIC đã lưu hóa đơn mới và phát sinh sự kiện đồng bộ hóa đơn.
- TBSS có thể truy vấn dữ liệu thông báo và hóa đơn cần đối chiếu.

#### Luồng sự kiện chính (Main Flow)

**Luồng A – Tiếp nhận thông báo mới từ SYNC**

1. SYNC chuyển thông báo 04/SS mới cùng thông tin tài khoản thuế và dữ liệu liên quan sang TBSS.
2. TBSS tiếp nhận thông báo và xác định chiều theo các quy tắc tại DOC-04.
3. Với thông báo đã xác định chiều, TBSS đối chiếu từng dòng hóa đơn trong `dshdon` với hóa đơn đã tồn tại tại INVOIC theo bộ khóa liên kết.
4. TBSS ghi nhận quan hệ liên kết cho từng dòng tìm thấy hóa đơn phù hợp.
5. Với dòng chưa tìm thấy hóa đơn, TBSS bảo toàn dữ liệu ở trạng thái chưa liên kết để xử lý khi hóa đơn tương ứng được đồng bộ về sau.

**Luồng B – Bổ sung liên kết khi INVOIC có hóa đơn mới**

1. INVOIC phát sinh sự kiện hóa đơn mới được đồng bộ về và cung cấp thông tin hóa đơn cho TBSS.
2. TBSS sử dụng bộ khóa liên kết của hóa đơn mới để tìm các thông báo 04/SS đã tiếp nhận có chứa hóa đơn đó; phạm vi tìm kiếm bao gồm cả thông báo đã liên kết với hóa đơn khác.
3. Với thông báo chưa xác định chiều, TBSS kiểm tra điều kiện phân loại theo DOC-04; không tự gán chiều khi chưa đủ căn cứ.
4. Với thông báo đã xác định chiều phù hợp, TBSS ghi nhận quan hệ liên kết còn thiếu giữa thông báo và hóa đơn mới.
5. TBSS giữ nguyên các quan hệ liên kết đã tồn tại và không tạo quan hệ trùng.

#### Luồng ngoại lệ
- **EX-01:** Thiếu MST tài khoản hoặc MST gửi/lập 04/SS → bảo toàn thông báo ở trạng thái Chưa xác định chiều; không liên kết khi chưa đủ căn cứ.
- **EX-02:** Dữ liệu hóa đơn thiếu thành phần bộ khóa hoặc không đọc được → không tạo liên kết cho dữ liệu đó; ghi nhận lỗi xử lý.
- **EX-03:** Không tìm thấy hóa đơn hoặc thông báo phù hợp → bảo toàn dữ liệu, không tạo quan hệ liên kết.
- **EX-04:** Một dòng hóa đơn không khớp hoặc phát sinh lỗi → tiếp tục xử lý các dòng độc lập còn lại.

#### Luồng thay thế
- **AF-01:** Thông báo đã được phân loại → giữ nguyên chiều đã xác định, chỉ tìm và bổ sung các liên kết còn thiếu.
- **AF-02:** Một hóa đơn mới khớp với nhiều thông báo → xử lý tất cả thông báo phù hợp.
- **AF-03:** Thông báo đã liên kết với hóa đơn khác → vẫn tiếp tục đối chiếu và bổ sung liên kết nếu bộ khóa khớp.

#### Hậu điều kiện
- Thông báo được bảo toàn và phân loại theo đủ căn cứ.
- Các quan hệ liên kết phù hợp được ghi nhận; dòng chưa đủ điều kiện liên kết được giữ lại để xử lý sau.
- Không tạo quan hệ liên kết trùng.

#### Giới hạn trách nhiệm
- Đây là luồng xử lý tự động giữa các hệ thống; kế toán viên không thực hiện thao tác phân loại hoặc liên kết thủ công tại TBSS.
- Chống trùng thông báo, kết nối CQT, lưu XML gốc và PBan thuộc SYNC.
- TBSS không thay đổi nội dung thông báo nguồn hoặc dữ liệu hóa đơn gốc tại INVOIC.

