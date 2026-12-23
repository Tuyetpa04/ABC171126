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
| **TBSS-UC-005** | Quản lý liên kết và truy xuất thông báo 04/SS – hóa đơn | Hệ thống / Kế toán viên | Must | Tự động phân loại chiều, tìm và bổ sung liên kết khi thông báo hoặc hóa đơn được tiếp nhận; cho phép người dùng truy xuất qua lại giữa thông báo và hóa đơn. | TBSS-BR-001, TBSS-BR-002, TBSS-BR-003, TBSS-BR-005, TBSS-BR-006, TBSS-BR-007; TBSS-FR-005, TBSS-FR-006 |

---

## 2. Chi tiết Ca sử dụng

### 2.1. TBSS-UC-001: Tra cứu Danh sách 04/SS theo từng hóa đơn

#### Tác nhân
-  Kế toán viên (ACT-002).
#### Tiền điều kiện
-  Người dùng đã đăng nhập; có quyền truy cập dữ liệu của tài khoản thuế; thông báo đã được SYNC cung cấp và TBSS tiếp nhận.

#### Luồng sự kiện chính (Main Flow):
1. Người dùng chọn menu **Quản lý hóa đơn** → **Thông báo hóa đơn sai sót (04/SS)**.
2. Hệ thống nạp danh sách tài khoản thuế mà người dùng được phép truy cập.
3. Hệ thống hiển thị hai màn hình/tab tra cứu theo phiên bản XML:
   - **04/SS mới – Từ ngày 01/06/2025:** chỉ chứa PBan 2.1.0 và 2.1.1.
   - **04/SS cũ – Trước ngày 01/06/2025:** chỉ chứa PBan trước 2.1.0.
   - Tab 04/SS mới được chọn mặc định.
4. Hệ thống mặc định hiển thị chiều **Bán ra**; người dùng có thể chuyển sang **Mua vào**.
5. Hệ thống hiển thị các bộ lọc và cột danh sách theo màn hình phiên bản đang chọn. Các trường chung giữ cùng logic; trường đặc thù thay đổi theo phiên bản XML:
   - Phiên bản 2.0.0: sử dụng **Tính chất**, lấy từ TCTBao/TChat.
   - Phiên bản 2.1.0/2.1.1: sử dụng **Loại thông báo**, ánh xạ từ XML `Loai` với hai giá trị Thông báo/Giải trình.
6. Người dùng chọn tài khoản thuế, chiều và nhập điều kiện lọc phù hợp, gồm ngày thông báo, kết quả xử lý, thông tin hóa đơn (ký hiệu, số hóa đơn, lý do, MST và tên người bán/mua); có thể nhập trường đặc thù theo phiên bản.
7. Người dùng chọn **[Tìm kiếm]**.
8. Hệ thống truy vấn các hóa đơn được kê khai trong `dshdon` theo tài khoản thuế, chiều, phiên bản và điều kiện lọc. Mỗi hóa đơn phù hợp được hiển thị thành một dòng; nếu một thông báo có nhiều hóa đơn thì hiển thị nhiều dòng, các thông tin cấp thông báo được lặp lại trên từng dòng tương ứng.

#### Luồng ngoại lệ:
- **EX-01:** Chưa có tài khoản thuế → hướng dẫn khai báo tại TAXACC.
- **EX-02:** Từ ngày lớn hơn Đến ngày → báo lỗi, không truy vấn.
- **EX-03:** Không có kết quả → hiển thị “Không có dữ liệu”.
- **EX-04:** Truy vấn lỗi → thông báo lỗi, giữ điều kiện lọc.

#### Luồng thay thế:
- Người dùng đổi tài khoản, tab phiên bản, chiều hoặc trang → hệ thống truy vấn lại theo điều kiện mới.

#### Hậu điều kiện:
- Danh sách hiển thị theo đúng điều kiện; không thay đổi dữ liệu thông báo.

---

### 2.2. TBSS-UC-002: Xem Bản thể hiện thông báo 04/SS

#### Tác nhân
-  Kế toán viên (ACT-002).
#### Tiền điều kiện
-  Thông báo tồn tại trong danh sách TBSS và người dùng có quyền xem thông báo của tài khoản thuế.

#### Luồng sự kiện chính (Main Flow):
1. Người dùng chọn thao tác **[Xem]** tại một dòng thông báo.
2. Hệ thống xác định PBan và mở cửa sổ xem bản thể hiện tương ứng với phiên bản XML.
3. Hệ thống hiển thị bản thể hiện thông báo, gồm thông tin chung, danh sách hóa đơn trong thông báo và các thông tin/chỉ tiêu tương ứng với phiên bản XML.
4. Tại bảng chi tiết, người dùng có thể nhấn vào số hóa đơn để mở màn hình chi tiết hóa đơn gốc tương ứng tại INVOIC.
5. Người dùng đóng màn hình chi tiết hóa đơn để quay lại cửa sổ xem thông báo; chọn **[Đóng]** để quay lại danh sách.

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
1. Người dùng chọn **[Tải bản in]** hoặc **[Tải XML]** tại dòng thông báo.
2. Hệ thống xác định PBan của thông báo.
3. Nếu người dùng chọn tải bản in, hệ thống kết xuất tệp theo đúng phiên bản XML; nếu chọn tải XML, hệ thống lấy XML gốc đã được SYNC lưu.
4. Trình duyệt tải tệp về thiết bị của người dùng.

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
3. TBSS kiểm tra tính hợp lệ của tài khoản, khoảng thời gian và trạng thái kết nối CQT theo thông tin tài khoản thuế được lưu tại TAXACC.
4. Nếu dữ liệu hợp lệ, TBSS gửi yêu cầu cùng tài khoản và khoảng thời gian sang SYNC.
5. TBSS tiếp nhận và hiển thị trạng thái/kết quả phản hồi từ SYNC; nếu SYNC cung cấp số lượng thông báo mới thì hiển thị số lượng đó.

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

---

### 2.5. TBSS-UC-005: Quản lý liên kết và truy xuất thông báo 04/SS – hóa đơn

#### Tác nhân
-  Hệ thống; Kế toán viên (ACT-002) đối với thao tác truy xuất.
#### Tiền điều kiện
-  SYNC đã lưu và chuyển thông báo 04/SS sang TBSS, hoặc hóa đơn mới đã được lưu tại INVOIC; dữ liệu cần thiết để đối chiếu có sẵn.

#### Luồng sự kiện chính (Main Flow):

**A. Khi tiếp nhận thông báo 04/SS mới**
1. TBSS tiếp nhận thông báo do SYNC chuyển sang, theo cơ chế tự động hoặc sau yêu cầu đồng bộ thủ công.
2. TBSS so sánh MST tài khoản với MST gửi/lập 04/SS:
   - Nếu trùng, phân loại thông báo là **Bán ra**.
   - Nếu khác, TBSS kiểm tra có ít nhất một hóa đơn mua vào khớp bộ khóa liên kết hay không. Nếu có, phân loại **Mua vào**; nếu không, giữ trạng thái **Chưa xác định chiều**.
3. Với thông báo đã xác định chiều, TBSS tìm các hóa đơn đã tồn tại theo bộ khóa gồm MST người bán trên hóa đơn, ký hiệu mẫu hóa đơn, ký hiệu hóa đơn và số hóa đơn.
4. TBSS ghi nhận quan hệ liên kết với từng hóa đơn khớp. Hóa đơn chưa khớp được giữ ở trạng thái chưa liên kết để xử lý khi hóa đơn được đồng bộ về sau.

**B. Khi hóa đơn mới được đồng bộ về**
5. TBSS tiếp nhận sự kiện hóa đơn mới được lưu tại INVOIC.
6. TBSS sử dụng bộ khóa của hóa đơn mới để tìm các thông báo 04/SS đã tồn tại có chứa hóa đơn đó, không chỉ giới hạn ở thông báo chưa có liên kết.
7. Với thông báo chưa được phân loại, TBSS thực hiện phân loại theo quy tắc tại phần A; chỉ phân loại Mua vào khi có hóa đơn mua vào khớp.
8. Nếu thông báo đã xác định chiều phù hợp và bộ khóa khớp, TBSS ghi nhận hoặc bổ sung quan hệ liên kết nếu quan hệ đó chưa tồn tại. Thông báo đã liên kết với hóa đơn khác vẫn có thể được bổ sung liên kết phù hợp.

**C. Người dùng truy xuất giữa thông báo và hóa đơn**
9. Tại danh sách hóa đơn mua vào/bán ra, với hóa đơn có liên kết 04/SS, hệ thống hiển thị dấu hiệu nhận biết liên kết. Người dùng chọn dấu hiệu này để mở thông báo 04/SS liên quan.
10. Tại bản thể hiện thông báo 04/SS, người dùng nhấn số hóa đơn trong bảng chi tiết để mở màn hình chi tiết hóa đơn gốc tương ứng tại INVOIC.

#### Luồng ngoại lệ:
- **EX-01:** Thiếu MST tài khoản hoặc MST gửi/lập 04/SS → bảo toàn thông báo ở trạng thái Chưa xác định chiều, chưa liên kết theo chiều.
- **EX-02:** Dữ liệu thông báo/hóa đơn thiếu trường khóa hoặc không đọc được → không phân loại/liên kết dữ liệu đó; ghi nhận lỗi, không ảnh hưởng dữ liệu khác.
- **EX-03:** Không tìm thấy hóa đơn/thông báo khớp bộ khóa → không tạo liên kết; bảo toàn dữ liệu để xử lý khi có đủ điều kiện.
- **EX-04:** Người dùng không có quyền truy cập tài khoản/hóa đơn đích → không mở dữ liệu đích và thông báo phù hợp.

#### Luồng thay thế:
- **AF-01:** Thông báo đã được phân loại → giữ nguyên chiều đã xác định, không phân loại lại; tiếp tục tìm/bổ sung liên kết còn thiếu.
- **AF-02:** Một thông báo có nhiều hóa đơn hoặc một hóa đơn được tham chiếu trong nhiều thông báo → xử lý từng quan hệ phù hợp; lỗi một quan hệ không làm dừng các quan hệ còn lại.
- **AF-03:** Thông báo đã có liên kết với hóa đơn khác → vẫn bổ sung liên kết mới nếu bộ khóa khớp và quan hệ chưa tồn tại.

#### Hậu điều kiện:
- Thông báo được bảo toàn; chiều và các quan hệ liên kết phù hợp được ghi nhận.
- Thông báo chưa xác định chiều không xuất hiện trong danh sách Mua vào/Bán ra.
- Dữ liệu liên kết được cung cấp để INVOIC truy xuất; không tạo quan hệ trùng.

#### Giới hạn trách nhiệm:
- SYNC chịu trách nhiệm kết nối CQT, lưu XML gốc/PBan và chống trùng thông báo.
- TBSS chịu trách nhiệm phân loại chiều, đối chiếu và quản lý quan hệ liên kết thông báo – hóa đơn.
- INVOIC cung cấp dữ liệu hóa đơn và sử dụng thông tin liên kết để hiển thị/điều hướng; không tự thực hiện quy tắc phân loại thông báo của TBSS.
