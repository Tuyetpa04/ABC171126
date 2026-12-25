# DOC-04 — Quy tắc Nghiệp vụ Phân hệ Quản lý Thông báo Sai sót (TBSS)

| **Phiên bản** | **Ngày**   | **Tác giả** | **Trạng thái** |
| ------------- | ---------- | ----------- | -------------- |
| 0.1           | 2026-12-25 | BA          | Draft          |

> **Phân hệ:** `TBSS` — Quản lý Thông báo Hóa đơn Sai sót (Mẫu 04/SS-HĐĐT)  
> **Căn cứ tài liệu:** *mSMI - Tài liệu HDSD phần mềm quản lý rủi ro hóa đơn.docx*.  
> **Căn cứ pháp lý:** Nghị định số 254/2026/NĐ-CP; Thông tư số 91/2026/TT-BTC; Quyết định số 1233/QĐ-CT ngày 27/08/2026; Quyết định số 1450/QĐ-TCT và các văn bản sửa đổi, bổ sung liên quan.  

---

## 1. Danh mục Quy tắc Nghiệp vụ (Business Rules Register)

| **ID** | **Tên Quy tắc** | **Mô tả Tóm tắt Rule** | **Loại Rule** | **Mức ưu tiên** | **Trace (UC / FR)** |
|:---:|---|---|:---:|:---:|:---:|
| **TBSS-BR-001** | Phân loại Chiều Thông báo 04/SS | Phân loại thông báo thành Mua vào hoặc Bán ra theo chiều nghiệp vụ của hóa đơn được thông báo, phục vụ tra cứu và hiển thị. | Classification | Must | TBSS-UC-001, TBSS-UC-005<br>TBSS-FR-001, TBSS-FR-005 |
| **TBSS-BR-002** | Xác định Thông báo Mua vào | Chỉ phân loại thông báo thuộc chiều Mua vào khi MST tài khoản khác MST gửi/lập thông báo và tồn tại ít nhất một hóa đơn mua vào khớp bộ khóa định danh. | Classification | Must | TBSS-UC-005<br>TBSS-FR-005, TBSS-FR-006 |
| **TBSS-BR-003** | Bảo toàn Thông báo chưa xác định chiều | Bảo toàn thông báo khi chưa đủ căn cứ phân loại; không tự gán chiều và không đưa vào danh sách Mua vào/Bán ra. | Data Integrity | Must | TBSS-UC-001, TBSS-UC-005<br>TBSS-FR-001, TBSS-FR-005, TBSS-FR-006 |
| **TBSS-BR-004** | Giới hạn hiển thị theo Chiều thông báo | Chỉ hiển thị trong danh sách Mua vào/Bán ra các thông báo đã được phân loại theo chiều tương ứng; thông báo đã phân loại vẫn được hiển thị dù chưa liên kết được hóa đơn. | Presentation | Must | TBSS-UC-001<br>TBSS-FR-001 |
| **TBSS-BR-005** | Liên kết hóa đơn khi tiếp nhận Thông báo 04/SS | Đối chiếu độc lập từng dòng hóa đơn trong thông báo với hóa đơn đã có trong hệ thống theo bộ khóa 4 thành phần và ghi nhận quan hệ khi tìm thấy kết quả phù hợp. | Integrity | Must | TBSS-UC-005<br>TBSS-FR-005 |
| **TBSS-BR-006** | Bổ sung liên kết khi Hóa đơn mới được đồng bộ | Khi hóa đơn mới được đồng bộ, tìm các dòng thông báo 04/SS đã tồn tại theo bộ khóa; phân loại nếu cần và bổ sung quan hệ liên kết còn thiếu, không tạo liên kết trùng. | Integrity | Must | TBSS-UC-005<br>TBSS-FR-006 |
| **TBSS-BR-007** | Quản lý quan hệ liên kết Thông báo – Hóa đơn | Quản lý liên kết ở cấp dòng hóa đơn trong thông báo; một thông báo có thể liên kết nhiều hóa đơn và một hóa đơn có thể liên kết nhiều thông báo. Cung cấp dữ liệu liên quan để INVOIC truy xuất. | Integrity | Must | TBSS-UC-001, TBSS-UC-005<br>TBSS-FR-001, TBSS-FR-005, TBSS-FR-006 |
| **TBSS-BR-008** | Diễn giải dữ liệu theo Phiên bản thông điệp | Nhận diện phiên bản theo PBan và diễn giải các trường tính chất/loại thông báo theo đúng cấu trúc của từng phiên bản 2.0.0, 2.1.0 và 2.1.1. | Data Interpretation | Must | TBSS-UC-002<br>TBSS-FR-002 |
| **TBSS-BR-009** | Hiển thị Trạng thái phản hồi CQT | Hiển thị trạng thái phản hồi CQT theo dữ liệu trạng thái SYNC cung cấp và quy tắc ánh xạ trạng thái đã được xác nhận của hệ thống. | Presentation | Must | TBSS-UC-001, TBSS-UC-002<br>TBSS-FR-001, TBSS-FR-002 |
| **TBSS-BR-010** | Tổ chức Danh sách 04/SS theo từng Hóa đơn | Mỗi dòng danh sách tương ứng một hóa đơn trong dshdon; thông tin cấp thông báo được lặp lại trên các dòng tương ứng để phục vụ tra cứu. | Presentation | Must | TBSS-UC-001<br>TBSS-FR-001 |
| **TBSS-BR-011** | Bảo toàn và kết xuất Bản thể hiện theo Phiên bản | Bảo toàn XML gốc cùng PBan và kết xuất bản thể hiện theo đúng phiên bản thông điệp; thông báo đã lưu tiếp tục xem/in được sau thời điểm chuyển đổi phiên bản. | Presentation / Data Integrity | Must | TBSS-UC-002, TBSS-UC-003<br>TBSS-FR-002, TBSS-FR-003 |
| **TBSS-BR-012** | Điều hướng từ Thông báo đến Hóa đơn gốc | Cho phép mở hóa đơn gốc tại INVOIC từ số hóa đơn trong bảng chi tiết thông báo; thao tác in/tải bản in hoặc XML được thực hiện bằng chức năng tải riêng. | Navigation | Must | TBSS-UC-002, TBSS-UC-003<br>TBSS-FR-002, TBSS-FR-003 |
| **TBSS-BR-013** | Điều kiện gửi yêu cầu đồng bộ thủ công 04/SS | TBSS chỉ gửi yêu cầu sang SYNC khi đã chọn tài khoản, khoảng ngày hợp lệ và tài khoản đủ điều kiện kết nối; TBSS không kết nối CQT và không retry. | Validation / Integration | Must | TBSS-UC-004<br>TBSS-FR-004 |

---

## 2. Chi tiết Quy tắc Nghiệp vụ

### 2.1. TBSS-BR-001: Phân loại Chiều Thông báo 04/SS

* **Statement:** Thông báo 04/SS được phân loại theo chiều nghiệp vụ của hóa đơn được đề cập: Mua vào hoặc Bán ra.

* **Condition:** Thông báo 04/SS được tiếp nhận vào hệ thống.

* **Action:**

  1. Xác định chiều nghiệp vụ của thông báo theo quan hệ giữa MST tài khoản đang xử lý, MST gửi/lập thông báo và hóa đơn được đề cập.
  2. Phân loại **Mua vào** đối với thông báo liên quan đến hóa đơn đầu vào của doanh nghiệp, do bên bán lập và gửi Cơ quan Thuế.
  3. Phân loại **Bán ra** đối với thông báo liên quan đến hóa đơn đầu ra do chính doanh nghiệp lập và gửi Cơ quan Thuế.
  4. Sử dụng kết quả phân loại để tổ chức danh sách, tra cứu và hiển thị thông báo.
  5. Không thay đổi nội dung thông báo hoặc trạng thái xử lý do Cơ quan Thuế trả về khi thực hiện phân loại.

* **Exception:** Chưa đủ căn cứ xác định chiều: xử lý theo BR003.

* **Source:** *mSMI - Tài liệu HDSD phần mềm quản lý rủi ro hóa đơn.docx* (Mục 6.16 – Thông báo 04SS); Nghị định số 254/2026/NĐ-CP; Thông tư số 91/2026/TT-BTC.

### 2.2. TBSS-BR-002: Xác định Thông báo Mua vào

* **Statement:** Thông báo 04/SS được phân loại thuộc chiều Mua vào khi MST tài khoản đang xử lý khác MST gửi/lập thông báo và có ít nhất một hóa đơn mua vào khớp với dòng hóa đơn được kê khai trong thông báo.

* **Condition:** MST tài khoản khác MST gửi/lập thông báo.

* **Action:**

  1. Đọc danh sách hóa đơn trong `dshdon`.
  2. Đối chiếu từng dòng hóa đơn với dữ liệu hóa đơn trong hệ thống theo bộ khóa gồm:
     - MST người bán (`nbmst`);
     - Mẫu số hóa đơn (`khmshdon`);
     - Ký hiệu hóa đơn (`khhdon`);
     - Số hóa đơn (`shdon`).
  3. Kiểm tra hóa đơn khớp có trường `type` bằng `purchase` hoặc `purchase_sco`.
  4. Nếu tìm thấy ít nhất một hóa đơn thỏa mãn cả bộ khóa và điều kiện loại hóa đơn, phân loại thông báo thuộc chiều **Mua vào**.
  5. Việc phân loại Mua vào không đồng nghĩa mọi dòng trong `dshdon` đã được liên kết; trạng thái liên kết được xử lý độc lập theo BR005.

* **Exception:** - Không tìm thấy hóa đơn mua vào khớp: xử lý theo BR003.
- Chỉ một số dòng khớp: các dòng còn lại xử lý theo BR005.

* **Source:** *mSMI - Tài liệu HDSD phần mềm quản lý rủi ro hóa đơn.docx* (Mục 6.16 – Thông báo 04SS); Nghị định số 254/2026/NĐ-CP; Thông tư số 91/2026/TT-BTC.

### 2.3. TBSS-BR-003: Bảo toàn Thông báo chưa xác định chiều

* **Statement:** Thông báo 04/SS chưa đủ căn cứ xác định chiều phải được bảo toàn, không tự gán chiều và không hiển thị trong danh sách Mua vào/Bán ra.

* **Condition:** MST tài khoản khác MST gửi/lập và không tìm thấy hóa đơn mua vào phù hợp.

* **Action:**

  1. Không gán thông báo vào chiều Mua vào hoặc Bán ra.
  2. Giữ nguyên dữ liệu thông báo đã được SYNC tiếp nhận; không xóa hoặc bỏ qua thông báo chỉ vì chưa xác định được chiều.
  3. Không tự tạo quan hệ liên kết cho dòng hóa đơn chưa tìm thấy hóa đơn tương ứng.
  4. Không đưa thông báo vào danh sách Mua vào hoặc Bán ra.
  5. Khi hóa đơn tương ứng được đồng bộ về sau, thực hiện tìm kiếm, xác định chiều nếu đủ điều kiện và bổ sung liên kết theo BR006.

* **Exception:** Khi hóa đơn được đồng bộ bổ sung: xử lý theo BR006.

* **Source:** *mSMI - Tài liệu HDSD phần mềm quản lý rủi ro hóa đơn.docx* (Mục 6.16 – Thông báo 04SS).

### 2.4. TBSS-BR-004: Giới hạn hiển thị theo Chiều thông báo

* **Statement:** Danh sách Mua vào và Bán ra chỉ hiển thị thông báo đã được phân loại theo chiều tương ứng.

* **Condition:** Người dùng truy cập danh sách Mua vào hoặc Bán ra.

* **Action:**

  1. Tại danh sách **Mua vào**, chỉ hiển thị thông báo đã được phân loại thuộc chiều Mua vào.
  2. Tại danh sách **Bán ra**, chỉ hiển thị thông báo đã được phân loại thuộc chiều Bán ra.
  3. Không hiển thị thông báo chưa xác định được chiều trong hai danh sách trên.
  4. Vẫn hiển thị thông báo đã được phân loại dù một hoặc nhiều dòng hóa đơn trong `dshdon` chưa tìm thấy hóa đơn để liên kết.
  5. Không sử dụng tình trạng liên kết hóa đơn làm điều kiện loại bỏ thông báo đã phân loại khỏi danh sách.

* **Exception:** Thông báo chưa xác định chiều: không hiển thị trong hai danh sách.

* **Source:** *mSMI - Tài liệu HDSD phần mềm quản lý rủi ro hóa đơn.docx* (Mục 6.16 – Thông báo 04SS).

### 2.5. TBSS-BR-005: Liên kết hóa đơn khi tiếp nhận Thông báo 04/SS

* **Statement:** TBSS đối chiếu độc lập từng dòng hóa đơn trong thông báo 04/SS với hóa đơn đã có trong hệ thống theo bộ khóa 4 thành phần và ghi nhận quan hệ khi tìm thấy kết quả phù hợp.

* **Condition:** SYNC chuyển thông báo 04/SS đã tiếp nhận cho TBSS xử lý.

* **Action:**

  1. Đọc từng dòng trong danh sách `dshdon` của thông báo.
  2. Với mỗi dòng, sử dụng đầy đủ 4 thành phần sau để tìm hóa đơn tương ứng:
     - MST người bán (`nbmst`);
     - Mẫu số hóa đơn (`khmshdon`);
     - Ký hiệu hóa đơn (`khhdon`);
     - Số hóa đơn (`shdon`).
  3. Khi tìm thấy hóa đơn khớp cả 4 thành phần, ghi nhận quan hệ liên kết giữa dòng hóa đơn trong thông báo và hóa đơn tương ứng.
  4. Khi không tìm thấy hóa đơn, giữ nguyên dòng đó trong dữ liệu thông báo nhưng không tạo quan hệ liên kết.
  5. Tiếp tục xử lý các dòng còn lại độc lập, không để một dòng không khớp làm gián đoạn việc liên kết các dòng khác.
  6. Kiểm tra quan hệ đã tồn tại trước khi ghi nhận để không tạo liên kết trùng cho cùng một cặp dòng thông báo – hóa đơn.

* **Exception:** Không tìm thấy hóa đơn khớp: giữ dòng, không tạo liên kết.

* **Source:** *mSMI - Tài liệu HDSD phần mềm quản lý rủi ro hóa đơn.docx* (Mục 6.16 – Thông báo 04SS); Nghị định số 254/2026/NĐ-CP; Thông tư số 91/2026/TT-BTC; Quyết định số 1233/QĐ-CT ngày 27/08/2026; Quyết định số 1450/QĐ-TCT và các văn bản sửa đổi, bổ sung liên quan.

### 2.6. TBSS-BR-006: Bổ sung liên kết khi Hóa đơn mới được đồng bộ

* **Statement:** Khi TBSS nhận sự kiện hóa đơn mới từ SYNC sau khi dữ liệu đã commit thành công, TBSS tìm các dòng thông báo 04/SS đã tồn tại theo bộ khóa, phân loại nếu cần và bổ sung quan hệ liên kết còn thiếu, không tạo liên kết trùng.

* **Condition:** SYNC đã commit hóa đơn mới và phát sự kiện cho TBSS theo SYNC-BR-012. INVOIC không phát sự kiện liên kết 04/SS.

* **Action:**

  1. Sử dụng bộ khóa 4 thành phần của hóa đơn mới để tìm các dòng hóa đơn trong những thông báo 04/SS đã tồn tại.
  2. Tìm kiếm cả các thông báo đã có liên kết với hóa đơn khác và các thông báo/dòng hóa đơn hiện chưa có liên kết.
  3. Khi tìm thấy dòng thông báo khớp bộ khóa, kiểm tra chiều của thông báo.
  4. Nếu thông báo chưa được phân loại, thực hiện phân loại theo các quy tắc tương ứng; việc xác định Mua vào phải đáp ứng BR002.
  5. Khi đủ điều kiện, bổ sung quan hệ liên kết giữa dòng thông báo và hóa đơn mới.
  6. Kiểm tra quan hệ đã tồn tại trước khi ghi nhận để không tạo liên kết trùng.
  7. Không thay đổi nội dung thông báo nguồn, trạng thái nghiệp vụ của hóa đơn hoặc kết quả đánh giá rủi ro khi bổ sung liên kết.

* **Exception:** Quan hệ đã tồn tại: không tạo liên kết trùng.

* **Source:** *mSMI - Tài liệu HDSD phần mềm quản lý rủi ro hóa đơn.docx* (Mục 6.16 – Thông báo 04SS); Nghị định số 254/2026/NĐ-CP; Thông tư số 91/2026/TT-BTC; Quyết định số 1233/QĐ-CT ngày 27/08/2026; Quyết định số 1450/QĐ-TCT và các văn bản sửa đổi, bổ sung liên quan.

### 2.7. TBSS-BR-007: Quản lý quan hệ liên kết Thông báo – Hóa đơn

* **Statement:** TBSS quản lý quan hệ liên kết ở cấp dòng hóa đơn trong thông báo; một thông báo có thể liên kết nhiều hóa đơn và một hóa đơn có thể liên kết nhiều thông báo.

* **Condition:** Thông báo có dòng hóa đơn được liên kết với hóa đơn trong hệ thống.

* **Action:**

  1. Quản lý quan hệ liên kết ở cấp từng dòng hóa đơn trong `dshdon`, không chỉ ở cấp thông báo tổng thể.
  2. Cho phép một thông báo 04/SS có nhiều dòng hóa đơn và xử lý liên kết độc lập theo từng dòng.
  3. Bảo toàn trường hợp một hóa đơn được đề cập trong nhiều thông báo 04/SS; không giới hạn một hóa đơn chỉ được liên kết với một thông báo.
  4. Cung cấp dữ liệu liên kết để INVOIC truy xuất các thông báo liên quan đến hóa đơn gốc.
  5. Dữ liệu cung cấp cho INVOIC gồm:
     - Cờ `hasTbss`: `true` khi hóa đơn có ít nhất một thông báo 04/SS được liên kết.
     - Danh sách `tbssInfo`: thông tin các thông báo liên quan, gồm định danh thông báo và các trường nghiệp vụ như `tchat`, `lydo`, `ngaytb` khi có trong dữ liệu nguồn.
  6. Chỉ cung cấp `tchat` theo dữ liệu nguồn phiên bản 2.0.0; không suy diễn hoặc tạo giá trị này cho phiên bản không có trường.

* **Exception:** Trường không có trong phiên bản nguồn: không tự tạo hoặc suy diễn giá trị.

* **Source:** *mSMI - Tài liệu HDSD phần mềm quản lý rủi ro hóa đơn.docx* (Mục 6.16 – Thông báo 04SS); Quyết định số 1233/QĐ-CT ngày 27/08/2026; Quyết định số 1450/QĐ-TCT và các văn bản sửa đổi, bổ sung liên quan.

### 2.8. TBSS-BR-008: Diễn giải dữ liệu theo Phiên bản thông điệp

* **Statement:** TBSS nhận diện phiên bản theo `PBan` và diễn giải trường tính chất/loại thông báo theo đúng cấu trúc của từng phiên bản 2.0.0, 2.1.0 và 2.1.1.

* **Condition:** TBSS xử lý hoặc hiển thị thông báo 04/SS có XML nguồn.

* **Action:**

  1. Nhận diện phiên bản thông điệp theo trường `PBan` trong XML gốc; hỗ trợ các phiên bản `2.0.0`, `2.1.0` và `2.1.1`.
  2. Phân nhóm danh sách theo giá trị `PBan`, không căn cứ ngày lập thông báo hoặc ngày đồng bộ:
     - Tab **“04/SS – Từ ngày 01/06/2025”** là tab mặc định, chứa thông báo có `PBan = 2.1.0` hoặc `PBan = 2.1.1`.
     - Tab **“04/SS – Trước ngày 01/06/2025”** chứa thông báo có `PBan = 2.0.0`.
  3. Sử dụng chung module và dữ liệu nghiệp vụ cho hai tab; không tạo hai quy trình đồng bộ hoặc hai kho dữ liệu riêng.
  4. Với `PBan = 2.0.0`, đọc tính chất thông báo từ `TCTBao/TChat` và diễn giải:
     - `1`: Hủy;
     - `2`: Điều chỉnh;
     - `3`: Thay thế;
     - `4`: Giải trình.
  5. Với phiên bản 2.0.0, xử lý `Loai` là trường riêng, không dùng thay thế cho `TCTBao/TChat`.
  6. Với `PBan = 2.1.0` hoặc `2.1.1`, diễn giải trường XML `Loai` theo đặc tả XML/XSD tương ứng để hiển thị nhãn **“Thông báo”** hoặc **“Giải trình”**.
  7. Không sử dụng `Loai` của phiên bản 2.1.0/2.1.1 để suy diễn các tính chất Hủy/Điều chỉnh/Thay thế/Giải trình của định dạng 2.0.0.
  8. Bảo toàn dữ liệu nguồn và không tự suy luận ý nghĩa cho giá trị trường chưa được đặc tả.

* **Exception:** Giá trị trường chưa được đặc tả: không tự suy diễn ý nghĩa.

* **Source:** *mSMI - Tài liệu HDSD phần mềm quản lý rủi ro hóa đơn.docx* (Mục 6.16 – Thông báo 04SS); Nghị định số 254/2026/NĐ-CP; Thông tư số 91/2026/TT-BTC; Quyết định số 1233/QĐ-CT ngày 27/08/2026; Quyết định số 1450/QĐ-TCT và các văn bản sửa đổi, bổ sung liên quan.

### 2.9. TBSS-BR-009: Hiển thị Trạng thái phản hồi CQT

* **Statement:** TBSS hiển thị trạng thái phản hồi CQT theo dữ liệu trạng thái SYNC cung cấp và quy tắc ánh xạ trạng thái đã được xác nhận.

* **Condition:** Thông báo có dữ liệu trạng thái phản hồi do SYNC cung cấp.

* **Action:**

  1. Sử dụng dữ liệu trạng thái phản hồi CQT do SYNC cung cấp; không trực tiếp gọi API CQT để lấy hoặc cập nhật trạng thái.
  2. Đọc các trường trạng thái nguồn gồm `ttxly` và `kqtnhan`.
  3. Ánh xạ giá trị trạng thái sang các nhãn **“Tiếp nhận”**, **“Không tiếp nhận”** và **“Thông tin chung lỗi”** theo mapping trạng thái đã được xác nhận của hệ thống.
  4. Hiển thị kết quả ánh xạ trên thông tin thông báo.

* **Exception:** Tổ hợp trạng thái chưa có mapping: không tự suy diễn trạng thái.

* **Source:** *mSMI - Tài liệu HDSD phần mềm quản lý rủi ro hóa đơn.docx* (Mục 6.16 – Thông báo 04SS); Nghị định số 254/2026/NĐ-CP; Thông tư số 91/2026/TT-BTC.

### 2.10. TBSS-BR-010: Tổ chức Danh sách 04/SS theo từng Hóa đơn

* **Statement:** Mỗi dòng trong “Danh sách 04/SS theo từng hóa đơn” tương ứng một hóa đơn trong `dshdon`; thông tin cấp thông báo được lặp lại trên các dòng tương ứng.

* **Condition:** Người dùng truy cập danh sách 04/SS theo chiều đã phân loại.

* **Action:**

  1. Hiển thị màn hình **“Danh sách 04/SS theo từng hóa đơn”**.
  2. Tạo một dòng danh sách tương ứng với mỗi hóa đơn được kê khai trong `dshdon` của thông báo 04/SS.
  3. Nếu một thông báo có nhiều dòng hóa đơn, hiển thị thành nhiều dòng danh sách tương ứng; không gộp các hóa đơn của cùng thông báo thành một dòng duy nhất.
  4. Lặp lại thông tin cấp thông báo trên các dòng hóa đơn tương ứng để phục vụ tra cứu theo từng hóa đơn.
  5. Cho phép thể hiện dòng hóa đơn chưa liên kết nếu thông báo đã được phân loại; việc hiển thị tuân theo BR004.

* **Exception:** Dòng chưa liên kết: vẫn hiển thị nếu thông báo đã được phân loại.

* **Source:** *mSMI - Tài liệu HDSD phần mềm quản lý rủi ro hóa đơn.docx* (Mục 6.16 – Thông báo 04SS).

### 2.11. TBSS-BR-011: Bảo toàn và kết xuất Bản thể hiện theo Phiên bản

* **Statement:** TBSS bảo toàn XML gốc cùng `PBan` và kết xuất bản thể hiện theo đúng phiên bản thông điệp; thông báo đã lưu tiếp tục xem/in được sau thời điểm chuyển đổi phiên bản.

* **Condition:** Người dùng xem, in hoặc tải thông báo 04/SS đã lưu.

* **Action:**

  1. Bảo toàn XML gốc của thông báo cùng thông tin phiên bản `PBan` do SYNC cung cấp.
  2. Căn cứ phiên bản đã nhận diện để lựa chọn cách dựng bản thể hiện:
     - `2.0.0`: theo cấu trúc/mẫu tương ứng phiên bản 2.0.0;
     - `2.1.0`: theo cấu trúc/mẫu tương ứng phiên bản 2.1.0;
     - `2.1.1`: theo cấu trúc/mẫu tương ứng phiên bản 2.1.1.
  3. Bảo đảm việc chuẩn hóa dữ liệu phục vụ hiển thị không làm mất hoặc thay đổi ý nghĩa XML nguồn.
  4. Thể hiện dữ liệu thông báo đã lưu, gồm thông tin chung và các dòng hóa đơn trong `dshdon`.
  5. Chỉ hiển thị các trường có trong dữ liệu thực tế của phiên bản tương ứng; không tự bổ sung giá trị không có trong nguồn.
  6. Bảo đảm thông báo đã lưu tiếp tục xem và in được sau mốc chuyển đổi ngày **01/06/2025**.
  7. Khi người dùng tải XML, cung cấp tệp XML gốc đã lưu, không tạo lại XML từ dữ liệu đã chuẩn hóa.

* **Exception:** Trường không có trong dữ liệu nguồn: không hiển thị giá trị tự tạo.

* **Source:** *mSMI - Tài liệu HDSD phần mềm quản lý rủi ro hóa đơn.docx* (Mục 6.16 – Thông báo 04SS); Nghị định số 254/2026/NĐ-CP; Thông tư số 91/2026/TT-BTC; Quyết định số 1233/QĐ-CT ngày 27/08/2026; Quyết định số 1450/QĐ-TCT và các văn bản sửa đổi, bổ sung liên quan.

### 2.12. TBSS-BR-012: Điều hướng từ Thông báo đến Hóa đơn gốc

* **Statement:** Người dùng có thể mở hóa đơn gốc tại INVOIC từ số hóa đơn trong bảng chi tiết thông báo; thao tác in/tải được thực hiện bằng chức năng riêng.

* **Condition:** Người dùng xem bản thể hiện thông báo 04/SS có dòng hóa đơn.

* **Action:**

  1. Tại cửa sổ xem thông báo 04/SS, hiển thị số hóa đơn trong bảng chi tiết dưới dạng liên kết có thể nhấn.
  2. Khi người dùng nhấn số hóa đơn, mở màn hình chi tiết của hóa đơn gốc tương ứng tại phân hệ INVOIC.
  3. Điều hướng đến hóa đơn gốc được kê khai trong thông báo; không tự tìm hoặc điều hướng sang hóa đơn thay thế.
  4. Sử dụng cửa sổ xem bản thể hiện làm nơi người dùng xem nội dung thông báo; không xây dựng màn hình chi tiết thông báo riêng.
  5. Không cung cấp thao tác in trực tiếp hoặc tải tệp tại cửa sổ xem. Người dùng thực hiện tải bản in và/hoặc XML gốc bằng chức năng riêng tại TBSS-FR-003.

* **Exception:** Không điều hướng sang hóa đơn thay thế.

* **Source:** *mSMI - Tài liệu HDSD phần mềm quản lý rủi ro hóa đơn.docx* (Mục 6.16 – Thông báo 04SS).

### 2.13. TBSS-BR-013: Điều kiện gửi yêu cầu đồng bộ thủ công 04/SS

* **Statement:** TBSS chỉ gửi yêu cầu đồng bộ thủ công 04/SS sang SYNC khi người dùng đã chọn tài khoản thuế, khoảng ngày hợp lệ và tài khoản đủ điều kiện kết nối theo dữ liệu TAXACC. TBSS không kết nối CQT và không retry.

* **Condition:** Người dùng khởi tạo đồng bộ thủ công thông báo 04/SS tại TBSS.

* **Action:**

  1. Bắt buộc chọn tài khoản thuế và nhập đủ khoảng thời gian.
  2. Từ ngày không được lớn hơn Đến ngày.
  3. Tài khoản phải đủ điều kiện kết nối theo thông tin lưu tại TAXACC.
  4. Khi đủ điều kiện, TBSS gửi yêu cầu gồm tài khoản và khoảng ngày sang SYNC.
  5. Kết nối CQT, quản lý phiên và retry thuộc SYNC.

* **Exception:** Thiếu dữ liệu bắt buộc, khoảng ngày không hợp lệ hoặc tài khoản chưa đủ điều kiện kết nối: không gửi yêu cầu sang SYNC.

* **Source:** *mSMI - Tài liệu HDSD phần mềm quản lý rủi ro hóa đơn.docx* (Mục 6.16 – Thông báo 04SS).
