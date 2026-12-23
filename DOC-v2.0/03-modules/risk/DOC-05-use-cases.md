# DOC-05 — Ca sử dụng Phân hệ Kiểm soát Rủi ro Thuế (RISK)

| Phiên bản | Ngày | Tác giả | Trạng thái |
|-----------|------|---------|------------|
| 2.0 | 2026-12-23 | BA | Updated theo BRD-RISK và FS-RISK |

> **Phân hệ:** `RISK` — Kiểm soát & Cảnh báo Rủi ro Thuế  
> **Tài liệu căn cứ:** `BRD-RISK.md`, `FS-RISK.md`, `DOC-04-business-rules.md`, `DOC-02-stakeholder-analysis.md`.

---

## 1. Danh sách Ca sử dụng (Use Cases Register)

| UC ID | Tên Use Case | Tác nhân chính | Mức ưu tiên | Trace (BR / FR) |
|:---:|---|---|:---:|---|
| **RISK-UC-001** | Kiểm tra và ghi nhận kết quả rủi ro hóa đơn | Hệ thống RISK; ACT-001 (Kế toán viên), ACT-002 (Kế toán trưởng) xem kết quả | Must | RISK-BR-001 đến RISK-BR-010, RISK-BR-013<br>RISK-FR-001 đến RISK-FR-007 |
| **RISK-UC-002** | Tra cứu MST hoặc CCCD | ACT-001 (Kế toán viên) | Must | RISK-BR-012<br>RISK-FR-008 |
| **RISK-UC-003** | Tiếp nhận sự kiện và kích hoạt kiểm tra rủi ro | SYNC (hệ thống phát sự kiện); RISK (hệ thống tiếp nhận và xử lý) | Must | RISK-BR-001, RISK-BR-003, RISK-BR-009, RISK-BR-010, RISK-BR-011, RISK-BR-013<br>RISK-FR-009 |

---

## 2. Đặc tả Chi tiết Ca sử dụng

### 2.1. RISK-UC-001: Kiểm tra và ghi nhận kết quả rủi ro hóa đơn

* **Actor**: Hệ thống RISK thực hiện kiểm tra tự động; ACT-001 (Kế toán viên) và ACT-002 (Kế toán trưởng) là người sử dụng kết quả.
* **Preconditions**:
  - Hóa đơn đã được đồng bộ và ghi nhận trong hệ thống.
  - Hóa đơn thuộc phạm vi kiểm tra: hóa đơn mua vào, loại thông thường hoặc MTT.
  - Dữ liệu hóa đơn và dữ liệu đối chiếu sẵn có được cung cấp cho các tiêu chí tương ứng.
* **Trigger**: Hóa đơn mua vào đồng bộ thành công, dữ liệu hóa đơn được cập nhật thành công hoặc đến lịch kiểm tra định kỳ.
* **Basic Path**:
  1. RISK xác định hóa đơn thuộc phạm vi kiểm tra theo RISK-BR-001.
  2. RISK thực hiện các chức năng kiểm tra tương ứng:
     - RISK-FR-001: Tra cứu tình trạng pháp lý MST người bán và lưu thông tin tình trạng để hiển thị; thông tin này không tạo vi phạm.
     - RISK-FR-002: Đối chiếu ngày lập hóa đơn với ngày thành lập, thời gian tạm ngừng kinh doanh và ngày đóng MST của người bán.
     - RISK-FR-003: Đối chiếu MST người bán với danh sách 1.500 doanh nghiệp rủi ro, căn cứ danh sách có hiệu lực tại ngày lập hóa đơn.
     - RISK-FR-004: Xử lý trạng thái nghiệp vụ hóa đơn khi trạng thái thay đổi.
     - RISK-FR-005: Kiểm tra XML, tính toàn vẹn dữ liệu sau ký, hiệu lực chứng thư số và mức độ tương đồng tên/địa chỉ người bán, người mua.
     - RISK-FR-006: Đối chiếu ngày ký với ngày lập hóa đơn.
  3. Với mỗi tiêu chí, RISK ghi nhận kết quả, vi phạm, lý do thiếu dữ liệu hoặc cảnh báo thông tin tương ứng; tiếp tục các tiêu chí độc lập còn đủ dữ liệu.
  4. RISK-FR-007 tổng hợp kết quả của các tiêu chí, xác định trạng thái tổng thể **Cảnh báo** hoặc **Hợp lệ** theo quy tắc nghiệp vụ.
  5. RISK lưu kết quả tổng thể và các thông tin chi tiết đi kèm để các chức năng liên quan sử dụng.
  6. ACT-001 hoặc ACT-002 xem kết quả kiểm tra và nội dung cảnh báo trên màn hình hóa đơn.
* **Alternate Path**:
  - **AF-01 — Hóa đơn có cảnh báo thông tin nhưng không có vi phạm:** RISK lưu cảnh báo thông tin riêng biệt; cảnh báo thông tin không tự làm thay đổi kết quả tổng thể.
  - **AF-02 — Hóa đơn đang ở trạng thái Ẩn cảnh báo:** RISK vẫn thực hiện kiểm tra hoặc kiểm tra lại và cập nhật nội dung kết quả; trạng thái ẩn được giữ nguyên, không tự động bỏ ẩn.
* **Exception**:
  - **EX-01 — Thiếu XML:** Với hóa đơn thuộc trường hợp phải có XML, RISK ghi nhận lý do “Thiếu file XML”; trường hợp hóa đơn gửi bảng tổng hợp không có XML chỉ ghi nhận cảnh báo thông tin và không tự làm kết quả tổng thể thành Cảnh báo.
  - **EX-02 — Thiếu dữ liệu kiểm chứng:** Với hóa đơn thông thường, RISK ghi nhận lý do thiếu dữ liệu và tiếp tục các tiêu chí khác có đủ dữ liệu.
  - **EX-03 — Hóa đơn MTT thiếu chữ ký số, ngày ký hoặc thông tin người mua:** RISK bỏ qua các bước phụ thuộc trực tiếp vào dữ liệu bị thiếu, tiếp tục các bước độc lập còn đủ dữ liệu.
  - **EX-04 — Hóa đơn gửi bảng tổng hợp thiếu ngày ký:** RISK bỏ qua đối chiếu ngày ký với ngày lập; riêng việc thiếu ngày ký không tự làm kết quả tổng thể thành Cảnh báo.
  - **EX-05 — Truy vấn hoặc kiểm tra thất bại:** RISK ghi nhận lỗi và đưa tác vụ vào cơ chế retry; không kết luận tiêu chí hợp lệ chỉ vì lần xử lý thất bại.
* **Postconditions**:
  - Kết quả tổng thể của hóa đơn được lưu là **Cảnh báo** hoặc **Hợp lệ**.
  - Danh sách vi phạm, lý do thiếu dữ liệu và cảnh báo thông tin được lưu riêng biệt.
  - Thông tin tình trạng MST được lưu để hiển thị, không tham gia tổng hợp vi phạm rủi ro.
* **Business Rules / Functional Requirements**: RISK-BR-001 đến RISK-BR-010, RISK-BR-013; RISK-FR-001 đến RISK-FR-007.

---

### 2.2. RISK-UC-002: Tra cứu MST hoặc CCCD

* **Actor**: ACT-001 (Kế toán viên).
* **Preconditions**: Người dùng đã đăng nhập mSMI và truy cập chức năng tra cứu MST hoặc CMND/CCCD.
* **Trigger**: Người dùng chọn tra cứu một mã hoặc tra cứu nhiều mã bằng file Excel.
* **Basic Path**:
  1. Người dùng chọn phương thức tra cứu theo MST hoặc CMND/CCCD.
  2. Với tra cứu một mã, người dùng nhập mã cần tra cứu và chọn **Tìm kiếm**.
  3. Hệ thống gửi yêu cầu tra cứu và nhận dữ liệu trả về.
  4. Hệ thống hiển thị kết quả tương ứng, gồm thông tin định danh và tình trạng tìm thấy được từ nguồn tra cứu.
  5. Người dùng chọn **Xuất kết quả tra cứu ra Excel**.
  6. Hệ thống xuất toàn bộ các dòng kết quả đang hiển thị, giữ nguyên nội dung và thứ tự.
* **Alternate Path**:
  - **AF-01 — Tra cứu nhiều mã bằng Excel:** Người dùng chọn file Excel, khai báo số thứ tự cột chứa mã và dòng bắt đầu, sau đó thực hiện tra cứu. Hệ thống đọc dữ liệu trong phạm vi đã khai báo, bỏ qua dòng trống, loại bỏ giá trị trùng và tra cứu từng giá trị duy nhất.
  - **AF-02 — Mở tra cứu từ danh sách hóa đơn:** Người dùng chọn chức năng kiểm tra tình trạng doanh nghiệp; hệ thống mở màn hình tình trạng của các MST người mua/người bán có trong danh sách đang hiển thị.
* **Exception**:
  - **EX-01 — Không có dữ liệu đầu vào:** Nếu file Excel hoặc phạm vi được chọn không có giá trị để tra cứu, hệ thống thông báo “Không tìm thấy dữ liệu” và không thực hiện tra cứu.
  - **EX-02 — Không tìm thấy thông tin:** Với giá trị có dữ liệu nhưng nguồn tra cứu không tìm thấy thông tin, hệ thống vẫn hiển thị dòng kết quả tương ứng và trạng thái “Không tìm thấy thông tin”.
  - **EX-03 — Giá trị sai định dạng:** Giá trị có dữ liệu nhưng sai định dạng vẫn được gửi tra cứu; nếu không tìm thấy thông tin thì hiển thị “Không tìm thấy thông tin”.
  - **EX-04 — Lỗi kỹ thuật ở một số mã trong lượt tra cứu nhiều mã:** Hệ thống tiếp tục tra cứu các mã còn lại; lỗi ở một mã không làm dừng toàn bộ lượt tra cứu.
  - **EX-05 — Không có dòng kết quả để xuất:** Hệ thống thông báo “Không tìm thấy dữ liệu” và không tải file.
* **Postconditions**:
  - Kết quả tra cứu được hiển thị trên màn hình.
  - File Excel xuất ra phản ánh toàn bộ các dòng kết quả đang hiển thị.
  - Việc tra cứu và xuất Excel không làm thay đổi kết quả kiểm tra rủi ro của hóa đơn.
* **Business Rules / Functional Requirements**: RISK-BR-012; RISK-FR-008.

---

### 2.3. RISK-UC-003: Tiếp nhận sự kiện và kích hoạt kiểm tra rủi ro

* **Actor**: SYNC (hệ thống phát sự kiện); RISK (hệ thống tiếp nhận và xử lý).
* **Preconditions**:
  - Hóa đơn đã được ghi nhận trong hệ thống.
  - SYNC có sự kiện thông báo hóa đơn được đồng bộ thành công hoặc dữ liệu hóa đơn được cập nhật thành công.
* **Trigger**: SYNC phát sự kiện hóa đơn được đồng bộ hoặc dữ liệu hóa đơn được cập nhật thành công.
* **Basic Path**:
  1. RISK tiếp nhận sự kiện từ SYNC, gồm thông tin nhận diện hóa đơn và loại sự kiện.
  2. RISK kiểm tra sự kiện đã được tiếp nhận và xử lý trước đó hay chưa.
  3. RISK truy xuất dữ liệu hiện tại của hóa đơn.
  4. RISK xác định hóa đơn có thuộc phạm vi kiểm tra hay không; chỉ kích hoạt kiểm tra rủi ro đối với hóa đơn mua vào.
  5. Với hóa đơn mới, RISK kích hoạt các chức năng kiểm tra ban đầu. Với hóa đơn cập nhật, RISK xác định và kích hoạt lại các tiêu chí chịu ảnh hưởng bởi nội dung thay đổi.
  6. RISK chuyển kết quả các tiêu chí sang RISK-FR-007 để tổng hợp và lưu kết quả hiện tại.
  7. RISK ghi nhận trạng thái xử lý sự kiện.
* **Alternate Path**:
  - **AF-01 — Hóa đơn đang ẩn cảnh báo:** RISK vẫn tiếp tục kiểm tra hoặc kiểm tra lại theo sự kiện; nếu phát sinh hoặc thay đổi cảnh báo, cập nhật nội dung cảnh báo nhưng giữ nguyên trạng thái ẩn.
* **Exception**:
  - **EX-01 — Sự kiện gửi lặp:** RISK nhận diện sự kiện đã được xử lý, không kích hoạt lượt kiểm tra mới và không tạo kết quả trùng.
  - **EX-02 — Dữ liệu hóa đơn cập nhật chưa đầy đủ:** RISK ghi nhận lý do thiếu dữ liệu tương ứng, tiếp tục thực hiện các tiêu chí độc lập có đủ dữ liệu và xử lý kết quả theo quy tắc thiếu dữ liệu.
  - **EX-03 — Kiểm tra hoặc truy vấn dữ liệu thất bại:** RISK đưa tác vụ vào cơ chế retry; khi retry thành công, cập nhật kết quả tiêu chí và đánh giá lại kết quả tổng thể dựa trên kết quả hiện tại của sáu nhóm tiêu chí.
* **Postconditions**:
  - Trạng thái xử lý sự kiện được ghi nhận.
  - Các tiêu chí cần kiểm tra hoặc kiểm tra lại được kích hoạt.
  - Kết quả tiêu chí và kết quả tổng thể được cập nhật, lưu theo RISK-FR-007.
* **Business Rules / Functional Requirements**: RISK-BR-001, RISK-BR-003, RISK-BR-009, RISK-BR-010, RISK-BR-011, RISK-BR-013; RISK-FR-009.
