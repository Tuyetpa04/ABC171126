# DOC-04 — Quy tắc Nghiệp vụ Phân hệ Kiểm soát Rủi ro Thuế (RISK)

| Phiên bản | Ngày | Tác giả | Trạng thái |
|-----------|------|---------|------------|
| 2.0 | 2026-11-08 | BA | Baseline Unified v2.0 |

> **Phân hệ:** `RISK` — Kiểm soát & Cảnh báo Rủi ro Thuế  
> **Căn cứ tài liệu:** *mSMI - Tài liệu HDSD phần mềm quản lý rủi ro hóa đơn.docx*.  
> **Căn cứ pháp lý:** Luật Quản lý thuế số 108/2025/QH15; Nghị định số 123/2020/NĐ-CP; Nghị định số 252/2026/NĐ-CP; Nghị định số 254/2026/NĐ-CP; Thông tư số 89/2026/TT-BTC; Thông tư số 91/2026/TT-BTC; Thông tư số 94/2026/TT-BTC.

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
| **RISK-BR-008** | Phạm vi kiểm tra rủi ro | Chỉ kiểm tra hóa đơn mua vào, gồm hóa đơn thông thường và hóa đơn MTT; không kiểm tra hóa đơn bán ra. | Scope | Must | RISK-UC-001<br>RISK-FR-002 đến RISK-FR-007 |
| **RISK-BR-009** | Tổng hợp kết quả kiểm tra rủi ro | Xác định kết quả tổng thể Cảnh báo/Hợp lệ dựa trên vi phạm, thiếu dữ liệu ảnh hưởng kết luận và cảnh báo thông tin ảnh hưởng kết quả. | Aggregation | Must | RISK-UC-001<br>RISK-FR-007 |
| **RISK-BR-010** | Xử lý thiếu dữ liệu và ngoại lệ kiểm tra | Phân biệt trường hợp thiếu XML, thiếu dữ liệu kiểm chứng, hóa đơn MTT thiếu thông tin và hóa đơn BTH thiếu ngày ký để xác định bước kiểm tra được bỏ qua và kết quả tương ứng. | Exception / Data | Must | RISK-UC-001<br>RISK-FR-002 đến RISK-FR-007 |
| **RISK-BR-011** | Kích hoạt và kiểm tra lại rủi ro | Thực hiện kiểm tra khi hóa đơn mua vào đồng bộ thành công hoặc đến lịch định kỳ; retry khi kiểm tra/truy vấn thất bại và đánh giá lại kết quả sau khi retry thành công. | Event / Retry | Must | RISK-UC-003<br>RISK-FR-009 |
| **RISK-BR-012** | Tra cứu hàng loạt bằng Excel | Quy định xử lý dòng trống, giá trị trùng, dữ liệu tra cứu không có hoặc không tìm thấy và xuất kết quả tra cứu. | Lookup / Data | Must | RISK-UC-002<br>RISK-FR-008 |
| **RISK-BR-013** | Trạng thái ẩn cảnh báo | Trạng thái ẩn chỉ ảnh hưởng hiển thị; không dừng kiểm tra và không tự động bỏ ẩn khi cảnh báo thay đổi. | Display / State | Must | RISK-UC-001<br>RISK-FR-007 |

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

* **Source:** *mSMI - Tài liệu HDSD phần mềm quản lý rủi ro hóa đơn.docx*; Luật Quản lý thuế số 108/2025/QH15; Nghị định số 123/2020/NĐ-CP; Nghị định số 252/2026/NĐ-CP; Nghị định số 254/2026/NĐ-CP; Thông tư số 89/2026/TT-BTC; Thông tư số 91/2026/TT-BTC; Thông tư số 94/2026/TT-BTC.


* **Source:** *mSMI - Tài liệu HDSD phần mềm quản lý rủi ro hóa đơn.docx*; Luật Quản lý thuế số 108/2025/QH15; Nghị định số 252/2026/NĐ-CP; Thông tư số 89/2026/TT-BTC; Thông tư số 94/2026/TT-BTC.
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

* **Source:** *mSMI - Tài liệu HDSD phần mềm quản lý rủi ro hóa đơn.docx*; Luật Quản lý thuế số 108/2025/QH15; Nghị định số 123/2020/NĐ-CP; Nghị định số 252/2026/NĐ-CP; Nghị định số 254/2026/NĐ-CP; Thông tư số 89/2026/TT-BTC; Thông tư số 91/2026/TT-BTC; Thông tư số 94/2026/TT-BTC.


* **Source:** *mSMI - Tài liệu HDSD phần mềm quản lý rủi ro hóa đơn.docx*; Luật Quản lý thuế số 108/2025/QH15; Nghị định số 252/2026/NĐ-CP; Thông tư số 94/2026/TT-BTC.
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

* **Source:** *mSMI - Tài liệu HDSD phần mềm quản lý rủi ro hóa đơn.docx*; Luật Quản lý thuế số 108/2025/QH15; Nghị định số 123/2020/NĐ-CP; Nghị định số 252/2026/NĐ-CP; Nghị định số 254/2026/NĐ-CP; Thông tư số 89/2026/TT-BTC; Thông tư số 91/2026/TT-BTC; Thông tư số 94/2026/TT-BTC.


* **Source:** *mSMI - Tài liệu HDSD phần mềm quản lý rủi ro hóa đơn.docx*; Luật Quản lý thuế số 108/2025/QH15; Nghị định số 254/2026/NĐ-CP; Thông tư số 91/2026/TT-BTC.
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

* **Source:** *mSMI - Tài liệu HDSD phần mềm quản lý rủi ro hóa đơn.docx*; Luật Quản lý thuế số 108/2025/QH15; Nghị định số 123/2020/NĐ-CP; Nghị định số 252/2026/NĐ-CP; Nghị định số 254/2026/NĐ-CP; Thông tư số 89/2026/TT-BTC; Thông tư số 91/2026/TT-BTC; Thông tư số 94/2026/TT-BTC.


* **Source:** *mSMI - Tài liệu HDSD phần mềm quản lý rủi ro hóa đơn.docx*; Luật Quản lý thuế số 108/2025/QH15; Nghị định số 252/2026/NĐ-CP; Thông tư số 89/2026/TT-BTC; Thông tư số 94/2026/TT-BTC.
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

* **Source:** *mSMI - Tài liệu HDSD phần mềm quản lý rủi ro hóa đơn.docx*; Luật Quản lý thuế số 108/2025/QH15; Nghị định số 123/2020/NĐ-CP; Nghị định số 252/2026/NĐ-CP; Nghị định số 254/2026/NĐ-CP; Thông tư số 89/2026/TT-BTC; Thông tư số 91/2026/TT-BTC; Thông tư số 94/2026/TT-BTC.


* **Source:** *mSMI - Tài liệu HDSD phần mềm quản lý rủi ro hóa đơn.docx*; Nghị định số 254/2026/NĐ-CP; Thông tư số 91/2026/TT-BTC; Quyết định số 1233/QĐ-CT ngày 27/08/2026; Quyết định số 1450/QĐ-TCT và các văn bản sửa đổi, bổ sung liên quan.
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

* **Source:** *mSMI - Tài liệu HDSD phần mềm quản lý rủi ro hóa đơn.docx*; Luật Quản lý thuế số 108/2025/QH15; Nghị định số 123/2020/NĐ-CP; Nghị định số 252/2026/NĐ-CP; Nghị định số 254/2026/NĐ-CP; Thông tư số 89/2026/TT-BTC; Thông tư số 91/2026/TT-BTC; Thông tư số 94/2026/TT-BTC.


* **Source:** *mSMI - Tài liệu HDSD phần mềm quản lý rủi ro hóa đơn.docx*; Luật Quản lý thuế số 108/2025/QH15; Nghị định số 252/2026/NĐ-CP; Thông tư số 89/2026/TT-BTC; Thông tư số 94/2026/TT-BTC.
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

* **Source:** *mSMI - Tài liệu HDSD phần mềm quản lý rủi ro hóa đơn.docx*; Luật Quản lý thuế số 108/2025/QH15; Nghị định số 123/2020/NĐ-CP; Nghị định số 252/2026/NĐ-CP; Nghị định số 254/2026/NĐ-CP; Thông tư số 89/2026/TT-BTC; Thông tư số 91/2026/TT-BTC; Thông tư số 94/2026/TT-BTC.


* **Source:** *mSMI - Tài liệu HDSD phần mềm quản lý rủi ro hóa đơn.docx*; Nghị định số 254/2026/NĐ-CP; Thông tư số 91/2026/TT-BTC.
### 2.8. RISK-BR-008: Phạm vi kiểm tra rủi ro

* **Statement**: RISK chỉ kiểm tra rủi ro đối với hóa đơn mua vào, bao gồm hóa đơn điện tử thông thường và hóa đơn khởi tạo từ máy tính tiền (MTT); không kiểm tra hóa đơn bán ra.
* **Condition**: Khi tiếp nhận hóa đơn để kiểm tra rủi ro.
* **Action / Algorithm**:
  1. Xác định chiều hóa đơn và loại hóa đơn từ dữ liệu hóa đơn.
  2. Chỉ đưa hóa đơn mua vào thuộc loại thông thường hoặc MTT vào phạm vi kiểm tra RISK.
  3. Không thực hiện các tiêu chí kiểm tra rủi ro đối với hóa đơn bán ra.
  4. Với các tiêu chí kiểm tra thông tin doanh nghiệp phát hành hóa đơn, sử dụng MST người bán.
* **Exception**: Hóa đơn không xác định được chiều hoặc loại thì không tự suy diễn vào phạm vi kiểm tra.

* **Source:** *mSMI - Tài liệu HDSD phần mềm quản lý rủi ro hóa đơn.docx*; Luật Quản lý thuế số 108/2025/QH15; Nghị định số 123/2020/NĐ-CP; Nghị định số 252/2026/NĐ-CP; Nghị định số 254/2026/NĐ-CP; Thông tư số 89/2026/TT-BTC; Thông tư số 91/2026/TT-BTC; Thông tư số 94/2026/TT-BTC.


* **Source:** *mSMI - Tài liệu HDSD phần mềm quản lý rủi ro hóa đơn.docx*; Luật Quản lý thuế số 108/2025/QH15; Nghị định số 252/2026/NĐ-CP; Nghị định số 254/2026/NĐ-CP; Thông tư số 89/2026/TT-BTC; Thông tư số 91/2026/TT-BTC; Thông tư số 94/2026/TT-BTC.
### 2.9. RISK-BR-009: Tổng hợp kết quả kiểm tra rủi ro

* **Statement**: Kết quả tổng thể là **Cảnh báo** khi có vi phạm hoặc thiếu dữ liệu bắt buộc ảnh hưởng đến khả năng kết luận; là **Hợp lệ** khi không có các yếu tố này và không có cảnh báo thông tin ảnh hưởng đến kết quả tổng thể.
* **Condition**: Sau khi hoàn tất các tiêu chí có thể thực hiện hoặc khi kết quả của một tiêu chí được cập nhật sau retry.
* **Action / Algorithm**:
  1. Tổng hợp kết quả hiện tại của sáu nhóm tiêu chí rủi ro.
  2. Nếu có ít nhất một vi phạm, kết quả tổng thể là **Cảnh báo**.
  3. Nếu có thiếu dữ liệu bắt buộc ảnh hưởng đến khả năng kết luận theo RISK-BR-010, kết quả tổng thể là **Cảnh báo**.
  4. Nếu không có vi phạm và không có thiếu dữ liệu ảnh hưởng đến kết luận, xác định có cảnh báo thông tin nào được quy định là ảnh hưởng đến kết quả tổng thể hay không. Nếu có, kết quả là **Cảnh báo**; nếu không, kết quả là **Hợp lệ**.
  5. Lưu riêng kết quả tổng thể, danh sách vi phạm, lý do thiếu dữ liệu và nội dung cảnh báo thông tin. Không gộp cảnh báo thông tin thành vi phạm.
  6. Khi kết quả tiêu chí thay đổi, đánh giá lại kết quả tổng thể dựa trên kết quả hiện tại của cả sáu nhóm.
* **Exception**: Cảnh báo thông tin không được mặc định làm phát sinh vi phạm hoặc chuyển kết quả sang Cảnh báo; chỉ áp dụng nếu có quy định rõ ảnh hưởng đến kết quả tổng thể.

* **Source:** *mSMI - Tài liệu HDSD phần mềm quản lý rủi ro hóa đơn.docx*; Luật Quản lý thuế số 108/2025/QH15; Nghị định số 123/2020/NĐ-CP; Nghị định số 252/2026/NĐ-CP; Nghị định số 254/2026/NĐ-CP; Thông tư số 89/2026/TT-BTC; Thông tư số 91/2026/TT-BTC; Thông tư số 94/2026/TT-BTC.


* **Source:** *mSMI - Tài liệu HDSD phần mềm quản lý rủi ro hóa đơn.docx*; Luật Quản lý thuế số 108/2025/QH15; Nghị định số 252/2026/NĐ-CP; Thông tư số 89/2026/TT-BTC; Thông tư số 94/2026/TT-BTC.
### 2.10. RISK-BR-010: Xử lý thiếu dữ liệu và ngoại lệ kiểm tra

* **Statement**: RISK xử lý thiếu dữ liệu theo loại hóa đơn và loại thông tin bị thiếu; chỉ bỏ qua bước kiểm tra phụ thuộc trực tiếp vào dữ liệu thiếu và tiếp tục các bước độc lập còn đủ dữ liệu.
* **Condition**: Khi một tiêu chí không có đủ dữ liệu đầu vào hoặc dữ liệu đối chiếu để thực hiện.
* **Action / Algorithm**:
  1. **Thiếu file XML**:
     - Với hóa đơn thuộc trường hợp phải có XML, ghi nhận lý do thiếu dữ liệu “Thiếu file XML” và kết quả tổng thể **Cảnh báo**.
     - Với hóa đơn gửi bảng tổng hợp (BTH), ghi nhận cảnh báo thông tin “Hóa đơn gửi bảng tổng hợp không có XML”; không ghi nhận vi phạm hoặc thiếu dữ liệu và không tự chuyển kết quả tổng thể sang **Cảnh báo** chỉ vì trường hợp này.
  2. **Hóa đơn thông thường thiếu dữ liệu kiểm chứng**: ghi nhận lý do cụ thể tương ứng với tiêu chí không đủ dữ liệu; tiếp tục kiểm tra các tiêu chí khác có đủ dữ liệu.
  3. **Hóa đơn MTT thiếu chữ ký số, ngày ký hoặc thông tin người mua**: bỏ qua các bước kiểm tra phụ thuộc trực tiếp vào thông tin bị thiếu; tiếp tục các bước kiểm tra độc lập và các bước còn đủ dữ liệu. Nếu các bước thực hiện được không phát hiện vi phạm thì kết quả tổng thể là **Hợp lệ**; nếu có vi phạm thì là **Cảnh báo**.
  4. **Hóa đơn BTH thiếu ngày ký**: bỏ qua đối chiếu ngày ký với ngày lập; không tự chuyển kết quả tổng thể sang **Cảnh báo** chỉ vì thiếu ngày ký.
  5. Chuyển các vi phạm, lý do thiếu dữ liệu và cảnh báo thông tin riêng biệt sang bước tổng hợp theo RISK-BR-009.
* **Exception**: Không coi trường hợp thiếu dữ liệu được miễn xử lý nêu trên là vi phạm.

* **Source:** *mSMI - Tài liệu HDSD phần mềm quản lý rủi ro hóa đơn.docx*; Luật Quản lý thuế số 108/2025/QH15; Nghị định số 123/2020/NĐ-CP; Nghị định số 252/2026/NĐ-CP; Nghị định số 254/2026/NĐ-CP; Thông tư số 89/2026/TT-BTC; Thông tư số 91/2026/TT-BTC; Thông tư số 94/2026/TT-BTC.


* **Source:** *mSMI - Tài liệu HDSD phần mềm quản lý rủi ro hóa đơn.docx*; Luật Quản lý thuế số 108/2025/QH15; Nghị định số 252/2026/NĐ-CP; Nghị định số 254/2026/NĐ-CP; Thông tư số 89/2026/TT-BTC; Thông tư số 91/2026/TT-BTC; Thông tư số 94/2026/TT-BTC.
### 2.11. RISK-BR-011: Kích hoạt và kiểm tra lại rủi ro

* **Statement**: RISK thực hiện kiểm tra khi hóa đơn mua vào đồng bộ thành công hoặc theo lịch kiểm tra định kỳ; thực hiện retry khi kiểm tra hoặc truy vấn nguồn dữ liệu thất bại.
* **Condition**: Khi nhận sự kiện hóa đơn mua vào đồng bộ thành công hoặc đến lịch kiểm tra định kỳ.
* **Action / Algorithm**:
  1. Tiếp nhận sự kiện từ SYNC khi hóa đơn được đồng bộ hoặc dữ liệu hóa đơn được cập nhật thành công; đồng thời thực hiện kiểm tra theo lịch định kỳ của hệ thống.
  2. Xác định các tiêu chí cần kiểm tra theo dữ liệu hóa đơn hiện có.
  3. Nếu tiêu chí thiếu dữ liệu, ghi nhận lý do tương ứng và tiếp tục kiểm tra các tiêu chí khác có đủ dữ liệu theo RISK-BR-010.
  4. Nếu việc thực hiện kiểm tra hoặc truy vấn nguồn dữ liệu thất bại, đưa tác vụ vào cơ chế retry.
  5. Khi retry thành công, cập nhật kết quả tiêu chí tương ứng.
  6. Đánh giá lại kết quả tổng thể dựa trên kết quả hiện tại của cả sáu nhóm tiêu chí theo RISK-BR-009.
* **Exception**: Không kết luận tiêu chí là hợp lệ chỉ vì lần kiểm tra hoặc truy vấn dữ liệu thất bại.

* **Source:** *mSMI - Tài liệu HDSD phần mềm quản lý rủi ro hóa đơn.docx*; Luật Quản lý thuế số 108/2025/QH15; Nghị định số 123/2020/NĐ-CP; Nghị định số 252/2026/NĐ-CP; Nghị định số 254/2026/NĐ-CP; Thông tư số 89/2026/TT-BTC; Thông tư số 91/2026/TT-BTC; Thông tư số 94/2026/TT-BTC.


* **Source:** *mSMI - Tài liệu HDSD phần mềm quản lý rủi ro hóa đơn.docx*.
### 2.12. RISK-BR-012: Tra cứu hàng loạt bằng Excel

* **Statement**: Khi tra cứu nhiều MST/CMND/CCCD bằng Excel, hệ thống chuẩn hóa danh sách giá trị đầu vào theo quy tắc bỏ dòng trống và loại giá trị trùng; kết quả xuất ra phải phản ánh đầy đủ danh sách kết quả đang hiển thị.
* **Condition**: Khi người dùng thực hiện tra cứu nhiều MST/CMND/CCCD bằng file Excel.
* **Action / Algorithm**:
  1. Đọc các giá trị trong phạm vi cột và dòng dữ liệu được chọn trong file Excel.
  2. Bỏ qua các dòng trống và loại bỏ giá trị trùng trước khi gửi yêu cầu tra cứu.
  3. Nếu file hoặc phạm vi dữ liệu được chọn không có giá trị để tra cứu, thông báo “Không tìm thấy dữ liệu” và không thực hiện tra cứu.
  4. Giá trị có dữ liệu nhưng sai định dạng vẫn được gửi đi tra cứu; không tự loại bỏ chỉ vì sai định dạng.
  5. Với giá trị không tìm thấy thông tin, hiển thị tình trạng “Không tìm thấy thông tin” cho giá trị đó.
  6. Khi xuất Excel, xuất toàn bộ các dòng kết quả đang hiển thị trên màn hình, bao gồm cả dòng không tìm thấy thông tin; giữ nguyên nội dung và thứ tự hiển thị.
* **Exception**: Không thay thế giá trị đầu vào sai định dạng bằng giá trị suy đoán.

* **Source:** *mSMI - Tài liệu HDSD phần mềm quản lý rủi ro hóa đơn.docx*; Luật Quản lý thuế số 108/2025/QH15; Nghị định số 123/2020/NĐ-CP; Nghị định số 252/2026/NĐ-CP; Nghị định số 254/2026/NĐ-CP; Thông tư số 89/2026/TT-BTC; Thông tư số 91/2026/TT-BTC; Thông tư số 94/2026/TT-BTC.


* **Source:** *mSMI - Tài liệu HDSD phần mềm quản lý rủi ro hóa đơn.docx*.
### 2.13. RISK-BR-013: Trạng thái ẩn cảnh báo

* **Statement**: Trạng thái “Ẩn cảnh báo” chỉ ảnh hưởng đến hiển thị cảnh báo, không ảnh hưởng đến việc thực hiện kiểm tra rủi ro hoặc kết quả kiểm tra.
* **Condition**: Khi người dùng ẩn cảnh báo của hóa đơn hoặc khi hóa đơn đang ở trạng thái ẩn được kiểm tra/cập nhật lại.
* **Action / Algorithm**:
  1. Khi người dùng ẩn cảnh báo, lưu trạng thái ẩn của hóa đơn.
  2. Tiếp tục thực hiện kiểm tra rủi ro khi hóa đơn được đồng bộ mới hoặc cập nhật dữ liệu theo các quy định tương ứng.
  3. Khi phát sinh cảnh báo mới hoặc nội dung cảnh báo thay đổi, cập nhật nội dung cảnh báo lưu trong hệ thống theo kết quả mới nhất.
  4. Giữ nguyên trạng thái “Ẩn cảnh báo”; không tự động bỏ ẩn chỉ vì có cảnh báo mới hoặc cảnh báo thay đổi.
  5. Không dùng trạng thái ẩn để thay đổi kết quả rủi ro tổng thể.
* **Exception**: Không áp dụng trạng thái ẩn như một điều kiện loại trừ hóa đơn khỏi quá trình kiểm tra.

* **Source:** *mSMI - Tài liệu HDSD phần mềm quản lý rủi ro hóa đơn.docx*; Luật Quản lý thuế số 108/2025/QH15; Nghị định số 123/2020/NĐ-CP; Nghị định số 252/2026/NĐ-CP; Nghị định số 254/2026/NĐ-CP; Thông tư số 89/2026/TT-BTC; Thông tư số 91/2026/TT-BTC; Thông tư số 94/2026/TT-BTC.


* **Source:** *mSMI - Tài liệu HDSD phần mềm quản lý rủi ro hóa đơn.docx*.