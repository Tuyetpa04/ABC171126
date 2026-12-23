# DOC-05 — Ca sử dụng Phân hệ Quản lý Thông báo Sai sót (TBSS)

| Phiên bản | Ngày | Tác giả | Trạng thái |
|-----------|------|---------|------------|
| 2.0 | 2026-11-08 | BA | Baseline Unified v2.0 |

> **Phân hệ:** `TBSS` — Quản lý Thông báo Hóa đơn Sai sót (Mẫu 04/SS-HĐĐT)  
> **Căn cứ tài liệu gốc:** `mSMI - Tài liệu HDSD...` (Mục 6.16), `SMI_Sơ đồ nghiệp vụ.json` (Trang 5), `App hóa đơn vào_ ra SMI.xlsx` (Sheet: Thông báo 04SS).

---

## 1. Danh sách Ca sử dụng (Use Cases)

| Mã Use Case | Tên Ca sử dụng | Tác nhân chính | Mức ưu tiên | Mô tả tóm tắt | Truy xuất BR / FR |
|:---:|---|:---:|:---:|---|---|
| **TBSS-UC-001** | Tra cứu Danh sách 04/SS theo từng hóa đơn | Kế toán viên | Must | Tra cứu thông báo theo tài khoản thuế, chiều, phiên bản, ngày thông báo và thông tin hóa đơn; mỗi dòng kết quả tương ứng một hóa đơn trong `dshdon`. | TBSS-BR-001, TBSS-BR-003, TBSS-BR-004, TBSS-BR-007, TBSS-BR-009, TBSS-BR-010; TBSS-FR-001 |
| **TBSS-UC-002** | Xem Bản thể hiện thông báo 04/SS | Kế toán viên | Must | Xem bản thể hiện theo đúng phiên bản XML; từ số hóa đơn trong bảng chi tiết có thể mở hóa đơn gốc tại INVOIC. | TBSS-BR-008, TBSS-BR-009, TBSS-BR-011, TBSS-BR-012; TBSS-FR-002 |
| **TBSS-UC-003** | Tải bản in/XML thông báo 04/SS | Kế toán viên | Should | Tải bản in được kết xuất theo phiên bản XML hoặc XML gốc do SYNC lưu. | TBSS-BR-011, TBSS-BR-012; TBSS-FR-003 |
| **TBSS-UC-004** | Khởi tạo đồng bộ thủ công thông báo 04/SS | Kế toán viên | Must | Chọn tài khoản thuế và khoảng thời gian, gửi yêu cầu đồng bộ thủ công sang SYNC; TBSS không trực tiếp kết nối/gọi API CQT. | TBSS-FR-004 |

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
- TBSS không trực tiếp gọi API CQT, quản lý phiên/token kết nối hoặc thực hiện retry kết nối CQT.

