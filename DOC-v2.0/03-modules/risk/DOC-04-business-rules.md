# DOC-04 — Quy tắc Nghiệp vụ Phân hệ Kiểm soát Rủi ro Thuế (RISK)

| Phiên bản | Ngày | Tác giả | Trạng thái |
|-----------|------|---------|------------|
| 2.0 | 2026-11-08 | BA | Baseline Unified v2.0 |

> **Phân hệ:** `RISK` — Kiểm soát & Cảnh báo Rủi ro Thuế  
> **Căn cứ tài liệu gốc:** `Tính năng phần mềm quản lý rủi ro hóa đơn mSMI.docx`, `mSMI - Tài liệu HDSD...docx` (Mục 6.13, 6.14), `mSMI - Tài liệu thiết kế CSDL.docx` (`taxcodeclassificationappls`, `taxcodeinfos`, `invoiceraws`), `[mSMI] Document API.docx`.  
> **Căn cứ mã nguồn thực tế:** `backend/service_risk/`, `backend/routes/invoices/`, `backend/models/taxcodeclassificationappl.js`.

---

## 1. Danh mục Quy tắc Nghiệp vụ (Business Rules Register)

| ID | Tên Quy tắc | Mô tả Tóm tắt Rule | Loại Rule | Mức ưu tiên | Trace (UC / FR) |
|:---:|---|---|:---:|:---:|:---:|
| **RISK-BR-001** | Trạng thái pháp lý người bán | Tra cứu và hiển thị tình trạng người nộp thuế của người bán; thay đổi trạng thái chỉ làm thay đổi thông tin hiển thị, không ghi nhận vi phạm và không ảnh hưởng kết quả rủi ro tổng thể. | Lookup / Display | Must | RISK-UC-001<br>RISK-FR-001 |
| **RISK-BR-002** | Đối chiếu danh sách 1.500 doanh nghiệp rủi ro cao | Đối chiếu MST người bán với danh sách doanh nghiệp rủi ro cao của CQT theo thời điểm hiệu lực của danh sách tại ngày lập hóa đơn. | Validation / Match | Must | RISK-UC-001<br>RISK-FR-003 |
| **RISK-BR-003** | Kiểm tra trạng thái nghiệp vụ hóa đơn | Chỉ xử lý khi trạng thái nghiệp vụ hóa đơn thay đổi; mã 4, 5 tạo cảnh báo thông tin, mã 6 tạo cảnh báo và một vi phạm. | Event / State | Must | RISK-UC-001<br>RISK-FR-004 |
| **RISK-BR-004** | Bất thường mốc thời gian lập hóa đơn | Đối chiếu ngày lập hóa đơn với ngày thành lập, thời gian tạm ngừng kinh doanh và ngày đóng MST của người bán để xác định vi phạm. | Temporal / Audit | Must | RISK-UC-001<br>RISK-FR-002 |
| **RISK-BR-005** | Kiểm tra XML và chữ ký số | Kiểm tra cấu trúc XML, tính toàn vẹn dữ liệu sau ký và hiệu lực chứng thư số tại thời điểm ký. | Security / Crypto | Must | RISK-UC-001<br>RISK-FR-005 |
| **RISK-BR-006** | Đối chiếu tên và địa chỉ người bán/người mua | So khớp riêng tên và địa chỉ của từng bên với nguồn dữ liệu đối chiếu tương ứng; độ tương đồng dưới 95% là vi phạm. | Text Match | Must | RISK-UC-001<br>RISK-FR-005 |
| **RISK-BR-007** | Đối chiếu ngày ký với ngày lập hóa đơn | Ngày ký khác ngày lập hóa đơn thì ghi nhận cảnh báo và một vi phạm. | Temporal / Validation | Must | RISK-UC-001<br>RISK-FR-006 |

## 2. Chi tiết Quy tắc Nghiệp vụ (Detailed Business Rules Specification)

### 2.1. RISK-BR-001: Trạng thái pháp lý người bán

* **Statement**: RISK tra cứu tình trạng người nộp thuế của người bán và cung cấp thông tin tình trạng để hiển thị; trạng thái MST không phải là căn cứ ghi nhận vi phạm rủi ro.
* **Condition**: Khi cần tra cứu tình trạng MST người bán để hiển thị trên màn Tra cứu MST/CCCD hoặc chi tiết hóa đơn; áp dụng với cả hóa đơn đã tồn tại và hóa đơn đồng bộ sau thời điểm trạng thái MST thay đổi.
* **Action / Algorithm**:
  1. Lấy MST người bán từ hóa đơn: `sellerMST = invoice.header.nbmst`.
  2. Tra cứu thông tin người nộp thuế theo MST trong nguồn dữ liệu tình trạng MST.
  3. Xác định nội dung tình trạng và màu sắc hiển thị theo mã tình trạng NNT:
     - `00` – Đang hoạt động (đã được cấp GCN đăng ký thuế): màu xanh.
     - `01` – Ngừng hoạt động và đã đóng MST: màu đỏ.
     - `02` – Đã chuyển cơ quan thuế quản lý: màu vàng.
     - `03` – Ngừng hoạt động nhưng chưa hoàn thành thủ tục đóng MST: màu đỏ.
     - `04` – Đang hoạt động (đã có thông báo MST): màu vàng.
     - `05` – Tạm ngừng kinh doanh: màu cam.
     - `06` – Không hoạt động tại địa chỉ đã đăng ký: màu đỏ.
     - `07` – Đang làm thủ tục phá sản: màu đỏ.
     - `09` – Đang xác minh tình trạng hoạt động tại địa chỉ đã đăng ký: màu vàng.
     - `10` – Đang chờ cập nhật thông tin số định danh cá nhân: màu vàng.
  4. Hiển thị nội dung tình trạng và màu sắc tương ứng; không hiển thị mã tình trạng.
  5. Khi tình trạng MST thay đổi, cập nhật nội dung và màu sắc hiển thị tương ứng.
  6. Không ghi nhận vi phạm, không tạo cảnh báo rủi ro và không làm thay đổi kết quả kiểm tra rủi ro tổng thể chỉ do tình trạng MST thay đổi.
* **Schema / Fields**: `taxcodeinfos.{mst, name, status_code, status_name}`.
* **Source**: BRD-RISK, RISK-BR-004.

---

### 2.2. RISK-BR-002: Đối chiếu danh sách 1.500 doanh nghiệp rủi ro cao

* **Statement**: RISK đối chiếu MST người bán trên hóa đơn mua vào với danh sách doanh nghiệp rủi ro cao về hóa đơn do CQT công bố.
* **Condition**: Khi kiểm tra hóa đơn mua vào hoặc khi danh sách doanh nghiệp rủi ro cao được cập nhật.
* **Action / Algorithm**:
  1. Lấy MST người bán: `sellerMST = invoice.header.nbmst`.
  2. Xác định phiên bản danh sách doanh nghiệp rủi ro cao và thời điểm hiệu lực tương ứng.
  3. Đối chiếu MST người bán với danh sách có hiệu lực tại ngày lập hóa đơn (`invoiceDate`).
  4. Nếu MST người bán thuộc danh sách có hiệu lực tại ngày lập hóa đơn, ghi nhận vi phạm và nội dung cảnh báo: "Doanh nghiệp thuộc danh mục rủi ro cao 1.500 DN của Tổng cục Thuế".
  5. Nếu ngày lập hóa đơn trước thời điểm hiệu lực của danh sách, không ghi nhận vi phạm theo danh sách đó, kể cả khi hóa đơn được đồng bộ về hệ thống sau thời điểm danh sách có hiệu lực.
  6. Lưu thông tin căn cứ danh sách dùng để đối chiếu, gồm thông tin văn bản/danh sách và thời điểm hiệu lực nếu dữ liệu nguồn có cung cấp.
  7. Kết quả đối chiếu chỉ được lưu làm dữ liệu rủi ro; RISK không khóa thao tác gán kê khai, không ngăn chặn khấu trừ và không yêu cầu người dùng thực hiện quy trình phê duyệt kê khai.
* **Schema / Fields**: `taxcodeclassificationappls.{mst, name, dispatch_no, dispatch_date, reason}`, ngày lập hóa đơn.
* **Source**: BRD-RISK, RISK-BR-006.

---

### 2.3. RISK-BR-003: Kiểm tra trạng thái nghiệp vụ hóa đơn

* **Statement**: RISK xử lý trạng thái nghiệp vụ hóa đơn khi trạng thái thay đổi; việc ghi nhận/lưu/đồng bộ lần đầu không tự phát sinh vi phạm theo tiêu chí này.
* **Condition**: Khi dữ liệu trạng thái nghiệp vụ của hóa đơn được cập nhật và giá trị trạng thái mới khác giá trị đã lưu trước đó.
* **Action / Algorithm**:
  1. Đọc mã trạng thái nghiệp vụ hóa đơn từ dữ liệu hóa đơn đã được SYNC đồng bộ.
  2. So sánh trạng thái mới với trạng thái đã lưu. Nếu là lần lưu/đồng bộ đầu tiên hoặc trạng thái không thay đổi, không ghi nhận vi phạm trạng thái.
  3. Xử lý mã trạng thái theo bảng:
     - `1` – Hóa đơn mới: không phát sinh vi phạm.
     - `2` – Hóa đơn thay thế: không phát sinh vi phạm.
     - `3` – Hóa đơn điều chỉnh: không phát sinh vi phạm.
     - `4` – Hóa đơn đã bị thay thế: ghi nhận cảnh báo thông tin, không ghi nhận vi phạm.
     - `5` – Hóa đơn đã bị điều chỉnh: ghi nhận cảnh báo thông tin, không ghi nhận vi phạm.
     - `6` – Hóa đơn đã bị hủy: ghi nhận nội dung cảnh báo và 01 vi phạm để tham gia đánh giá kết quả rủi ro tổng thể.
  4. Khi mã trạng thái chuyển sang 4 hoặc 5, chỉ lưu cảnh báo thông tin tương ứng; cảnh báo này không tự làm thay đổi kết quả rủi ro tổng thể.
  5. Khi mã trạng thái chuyển sang 6, lưu một vi phạm cho tiêu chí trạng thái hóa đơn.
  6. Việc nhận diện và lưu liên kết giữa hóa đơn gốc với hóa đơn điều chỉnh/thay thế là xử lý quan hệ hóa đơn riêng; không coi việc có liên kết là vi phạm. Sử dụng thông tin hóa đơn liên quan được đồng bộ/chuẩn hóa từ dữ liệu nguồn; không mặc định phụ thuộc thông báo TBSS.
* **Schema / Fields**: Trạng thái nghiệp vụ hóa đơn đã đồng bộ; thông tin định danh/liên kết hóa đơn liên quan.
* **Source**: BRD-RISK, RISK-BR-007; BRD-SYNC, SYNC-BR-025.

---

### 2.4. RISK-BR-004: Bất thường mốc thời gian lập hóa đơn

* **Statement**: RISK ghi nhận vi phạm khi ngày lập hóa đơn nằm trước ngày thành lập doanh nghiệp, trong thời gian tạm ngừng kinh doanh hoặc sau ngày đóng MST của người bán.
* **Condition**: Khi có ngày lập hóa đơn và dữ liệu mốc thời gian pháp lý của người bán để đối chiếu.
* **Action / Algorithm**:
  1. Lấy ngày lập hóa đơn: `invoiceDate = invoice.header.tdlap`.
  2. Lấy thông tin mốc thời gian của người bán từ dữ liệu MST:
     - `establishedDate`: ngày thành lập doanh nghiệp.
     - `suspendFrom`: ngày bắt đầu tạm ngừng kinh doanh.
     - `suspendTo`: ngày kết thúc tạm ngừng kinh doanh.
     - `closedDate`: ngày đóng MST.
  3. Ghi nhận vi phạm nếu xảy ra một trong các trường hợp:
     - `invoiceDate < establishedDate`: "Hóa đơn lập trước ngày doanh nghiệp người bán được cấp phép thành lập".
     - `suspendFrom <= invoiceDate <= suspendTo`: "Hóa đơn lập trong thời gian doanh nghiệp người bán đang đăng ký tạm ngừng kinh doanh".
     - `closedDate` có giá trị và `invoiceDate > closedDate`: "Hóa đơn lập sau ngày người bán đã hoàn tất thủ tục đóng mã số thuế".
  4. Không dùng ngày ký thay cho ngày lập hóa đơn.
* **Schema / Fields**: `invoice.header.tdlap`, `taxcodeinfos.{open_date, suspend_from, suspend_to, closed_date}`.
* **Source**: BRD-RISK, RISK-BR-005.

---

### 2.5. RISK-BR-005: Kiểm tra XML và chữ ký số

* **Statement**: RISK kiểm tra cấu trúc XML, tính toàn vẹn dữ liệu XML sau khi ký và hiệu lực chứng thư số tại thời điểm ký.
* **Condition**: Khi hóa đơn có dữ liệu XML và đủ thông tin cần thiết để thực hiện từng bước kiểm tra.
* **Action / Algorithm**:
  1. **Kiểm tra cấu trúc XML**: kiểm tra cây thẻ và cú pháp XML. Nếu thiếu cây thẻ hoặc XML sai định dạng cú pháp, ghi nhận 01 vi phạm độc lập với nội dung "Lỗi XML".
  2. **Kiểm tra tính toàn vẹn dữ liệu**: kiểm tra dữ liệu nội dung hóa đơn sau khi ký theo thông tin chữ ký số. Nếu dữ liệu không khớp, ghi nhận vi phạm với nội dung "Dữ liệu hóa đơn đã bị can thiệp, chỉnh sửa trái phép sau khi ký số".
  3. **Kiểm tra hiệu lực chứng thư số**:
     - Trích xuất `validFrom`, `validTo` và thời điểm ký `signingTime` từ dữ liệu chữ ký số.
     - Kiểm tra điều kiện `validFrom <= signingTime <= validTo`.
     - Nếu `signingTime < validFrom` hoặc `signingTime > validTo`, ghi nhận vi phạm với nội dung "Chữ ký số đã hết hiệu lực tại thời điểm ký".
  4. Thực hiện độc lập các bước kiểm tra còn đủ dữ liệu khi một bước không thể thực hiện; ghi nhận lý do thiếu dữ liệu theo quy tắc xử lý thiếu dữ liệu chung.
* **Schema / Fields**: Dữ liệu XML; thông tin chữ ký số gồm `validFrom`, `validTo`, `signingTime`.
* **Source**: BRD-RISK, RISK-BR-008.

---

### 2.6. RISK-BR-006: Đối chiếu tên và địa chỉ người bán/người mua

* **Statement**: RISK đối chiếu tên và địa chỉ của người bán, người mua trên hóa đơn với nguồn thông tin đăng ký tương ứng để xác định sai lệch.
* **Condition**: Khi hóa đơn có thông tin tên, địa chỉ cần đối chiếu và có dữ liệu tham chiếu tương ứng.
* **Action / Algorithm**:
  1. Lấy dữ liệu trên hóa đơn:
     - Người bán: tên và địa chỉ người bán.
     - Người mua: tên và địa chỉ người mua.
  2. Lấy dữ liệu tham chiếu:
     - Người bán: thông tin doanh nghiệp tra cứu theo MST người bán.
     - Người mua: thông tin đăng ký của tài khoản doanh nghiệp lưu trong CSDL.
  3. Chuẩn hóa từng cặp dữ liệu trước khi so sánh: loại bỏ khoảng trắng thừa, chuẩn hóa cách biểu diễn chữ hoa/chữ thường và định dạng văn bản tương đương. Không tự động thay thế nội dung pháp lý hoặc suy diễn hai tên/địa chỉ là tương đương khi không có căn cứ.
  4. Tính độ tương đồng riêng cho từng trường được đối chiếu: tên người bán, địa chỉ người bán, tên người mua và địa chỉ người mua.
  5. Đánh giá từng trường:
     - Độ tương đồng từ 95% trở lên, bao gồm 95%: hợp lệ, không phát sinh vi phạm.
     - Độ tương đồng dưới 95%: ghi nhận vi phạm tương ứng với trường không đạt ngưỡng.
  6. Ghi nhận nội dung vi phạm riêng theo trường:
     - Tên người bán: "Sai tên đơn vị bán hàng".
     - Địa chỉ người bán: "Sai địa chỉ đơn vị bán hàng".
     - Tên người mua: "Sai tên đơn vị mua hàng".
     - Địa chỉ người mua: "Sai địa chỉ đơn vị mua hàng".
* **Schema / Fields**: Thông tin tên/địa chỉ người bán và người mua trên hóa đơn; thông tin doanh nghiệp tra cứu theo MST người bán; thông tin đăng ký của tài khoản doanh nghiệp.
* **Source**: BRD-RISK, RISK-BR-008.

---

### 2.7. RISK-BR-007: Đối chiếu ngày ký với ngày lập hóa đơn

* **Statement**: Ngày ký hóa đơn phải trùng với ngày lập hóa đơn; trường hợp khác nhau là vi phạm theo tiêu chí này.
* **Condition**: Khi hóa đơn có đủ ngày lập và ngày ký để đối chiếu.
* **Action / Algorithm**:
  1. Lấy ngày lập hóa đơn và ngày ký hóa đơn từ dữ liệu hóa đơn.
  2. So sánh hai giá trị theo ngày:
     - Nếu ngày ký trùng ngày lập: tiêu chí hợp lệ, không phát sinh cảnh báo.
     - Nếu ngày ký khác ngày lập: ghi nhận cảnh báo "Ngày ký hóa đơn không trùng ngày lập" và tính là 01 vi phạm.
  3. Nếu thiếu ngày ký thuộc trường hợp được miễn kiểm tra theo quy tắc xử lý thiếu dữ liệu, bỏ qua bước đối chiếu; không tự động ghi nhận vi phạm chỉ vì thiếu dữ liệu.
* **Schema / Fields**: Ngày lập hóa đơn; ngày ký hóa đơn.
* **Source**: BRD-RISK, RISK-BR-009.

