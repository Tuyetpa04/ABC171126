# DOC-05 — Ca sử dụng Phân hệ Kiểm soát Rủi ro Thuế (RISK)

| Phiên bản | Ngày | Tác giả | Trạng thái |
|-----------|------|---------|------------|
| 2.0 | 2026-12-23 | BA | Updated theo BRD-RISK và FS-RISK |

> **Phân hệ:** `RISK` — Kiểm soát & Cảnh báo Rủi ro Thuế  

## Căn cứ

- mSMI - Tài liệu HDSD phần mềm quản lý rủi ro hóa đơn.docx.
- Nghị định số 123/2020/NĐ-CP (ngày 19/10/2020) quy định về hóa đơn, chứng từ; là căn cứ liên quan đến hóa đơn điện tử thông thường và hóa đơn khởi tạo từ máy tính tiền.
- Luật Quản lý thuế số 108/2025/QH15: căn cứ về quản lý thuế, quản lý tuân thủ, quản lý rủi ro trong quản lý thuế và quản lý, sử dụng hóa đơn điện tử, chứng từ điện tử.
- Nghị định số 252/2026/NĐ-CP: quy định chi tiết một số điều và biện pháp thi hành Luật Quản lý thuế; liên quan đến quản lý thuế và quản lý rủi ro trong quản lý thuế.
- Nghị định số 254/2026/NĐ-CP: quy định về hóa đơn điện tử và chứng từ điện tử; là căn cứ về loại hóa đơn, nội dung, thời điểm lập, quản lý, tra cứu và sử dụng thông tin hóa đơn điện tử.
- Thông tư số 89/2026/TT-BTC: quy định chi tiết một số nội dung của Luật Quản lý thuế và Nghị định số 252/2026/NĐ-CP.
- Thông tư số 91/2026/TT-BTC: hướng dẫn một số nội dung của Luật Quản lý thuế và Nghị định số 254/2026/NĐ-CP về hóa đơn điện tử, chứng từ điện tử.
- Thông tư số 94/2026/TT-BTC: quy định về quản lý tuân thủ, quản lý rủi ro trong quản lý thuế.

---

## 1. Danh sách Ca sử dụng (Use Cases Register)

| UC ID | Tên Use Case | Tác nhân chính | Mức ưu tiên | Trace (BR / FR) |
|:---:|---|---|:---:|---|
| **RISK-UC-001** | Kiểm tra và ghi nhận kết quả rủi ro hóa đơn | SYNC (hệ thống phát sự kiện); RISK (hệ thống tiếp nhận, điều phối và kiểm tra) | Must | RISK-BR-001 đến RISK-BR-011, RISK-BR-013<br>RISK-FR-002 đến RISK-FR-008, RISK-FR-001 |
| **RISK-UC-002** | Tra cứu MST hoặc CCCD | ACT-001 (Kế toán viên) | Must | RISK-BR-012<br>RISK-FR-009 |

---

## 2. Đặc tả Chi tiết Ca sử dụng

### 2.1. RISK-UC-001: Kiểm tra và ghi nhận kết quả rủi ro hóa đơn

* **Actor**: SYNC (hệ thống phát sự kiện đồng bộ/cập nhật hóa đơn); RISK (hệ thống tiếp nhận sự kiện, kích hoạt và thực hiện kiểm tra).
* **Preconditions**:
  - Hóa đơn đã được ghi nhận trong hệ thống.
  - Dữ liệu hóa đơn và dữ liệu đối chiếu sẵn có được cung cấp cho các tiêu chí tương ứng.
* **Trigger**:
  - SYNC phát sự kiện khi hóa đơn được đồng bộ thành công hoặc dữ liệu hóa đơn được cập nhật thành công.
  - Đến lịch kiểm tra định kỳ của hệ thống.
* **Basic Path**:
  1. RISK tiếp nhận sự kiện từ SYNC hoặc xác định đến kỳ kiểm tra định kỳ.
  2. RISK xác định hóa đơn thuộc phạm vi kiểm tra theo RISK-BR-008: chỉ kiểm tra hóa đơn mua vào, gồm hóa đơn thông thường và hóa đơn MTT; không kiểm tra hóa đơn bán ra.
  3. RISK kích hoạt các chức năng kiểm tra tương ứng:
     - Tra cứu tình trạng pháp lý MST người bán và lưu thông tin tình trạng để hiển thị. Thông tin này không tạo vi phạm và không tham gia tổng hợp kết quả rủi ro.
     - Đối chiếu ngày lập hóa đơn với ngày thành lập, thời gian tạm ngừng kinh doanh và ngày đóng MST của người bán.
     - Đối chiếu MST người bán với danh sách 1.500 doanh nghiệp rủi ro, căn cứ danh sách có hiệu lực tại ngày lập hóa đơn.
     - Xử lý trạng thái nghiệp vụ hóa đơn khi trạng thái thay đổi.
     - Kiểm tra XML, tính toàn vẹn dữ liệu sau ký, hiệu lực chứng thư số và mức độ tương đồng tên/địa chỉ người bán, người mua.
     - Đối chiếu ngày ký với ngày lập hóa đơn.
  4. Với mỗi tiêu chí, RISK ghi nhận kết quả, vi phạm, lý do thiếu dữ liệu hoặc cảnh báo thông tin tương ứng; tiếp tục các bước kiểm tra độc lập còn đủ dữ liệu.
  5. Hệ thống tổng hợp kết quả của **05 tiêu chí đánh giá rủi ro** gồm đối chiếu mốc thời gian pháp lý, danh sách doanh nghiệp rủi ro cao, trạng thái nghiệp vụ hóa đơn, XML/chữ ký số/thông tin người mua-người bán và ngày ký; xác định trạng thái tổng thể **Cảnh báo** hoặc **Hợp lệ** theo quy tắc nghiệp vụ. Thông tin tình trạng MST chỉ phục vụ hiển thị, không tham gia bước tổng hợp này.
  6. Hệ thống lưu kết quả tổng thể và các thông tin chi tiết đi kèm để các chức năng liên quan sử dụng.
* **Alternate Path**:
  - **AF-01 — Hóa đơn có cảnh báo thông tin nhưng không có vi phạm:** RISK lưu cảnh báo thông tin riêng biệt; cảnh báo thông tin không tự làm thay đổi kết quả tổng thể.
  - **AF-02 — Hóa đơn đang ở trạng thái Ẩn cảnh báo:** RISK vẫn thực hiện kiểm tra hoặc kiểm tra lại và cập nhật nội dung kết quả; trạng thái ẩn được giữ nguyên, không tự động bỏ ẩn.
  - **AF-03 — Hóa đơn không thuộc phạm vi kiểm tra:** Nếu là hóa đơn bán ra hoặc không xác định được chiều/loại hóa đơn, RISK không tự suy diễn hóa đơn vào phạm vi kiểm tra rủi ro.
* **Exception**:
  - **EX-01 — Thiếu XML:** Với hóa đơn thuộc trường hợp phải có XML, RISK ghi nhận lý do “Thiếu file XML”; trường hợp hóa đơn gửi bảng tổng hợp không có XML chỉ ghi nhận cảnh báo thông tin và không tự làm kết quả tổng thể thành Cảnh báo.
  - **EX-02 — Thiếu dữ liệu kiểm chứng:** Với hóa đơn thông thường, RISK ghi nhận lý do thiếu dữ liệu và tiếp tục các tiêu chí khác có đủ dữ liệu.
  - **EX-03 — Hóa đơn MTT thiếu chữ ký số, ngày ký hoặc thông tin người mua:** RISK bỏ qua các bước phụ thuộc trực tiếp vào dữ liệu bị thiếu, tiếp tục các bước độc lập còn đủ dữ liệu.
  - **EX-04 — Hóa đơn gửi bảng tổng hợp thiếu ngày ký:** RISK bỏ qua đối chiếu ngày ký với ngày lập; riêng việc thiếu ngày ký không tự làm kết quả tổng thể thành Cảnh báo.
  - **EX-05 — Truy vấn hoặc kiểm tra thất bại:** RISK ghi nhận lỗi và đưa tác vụ vào cơ chế retry; không kết luận tiêu chí hợp lệ chỉ vì lần xử lý thất bại. Khi retry thành công, RISK cập nhật kết quả tiêu chí và đánh giá lại kết quả tổng thể.
* **Postconditions**:
  - Kết quả tổng thể của hóa đơn được lưu là **Cảnh báo** hoặc **Hợp lệ**.
  - Danh sách vi phạm, lý do thiếu dữ liệu và cảnh báo thông tin được lưu riêng biệt.
  - Thông tin tình trạng MST được lưu để hiển thị, không tham gia tổng hợp vi phạm rủi ro.
  - Kết quả kiểm tra được lưu để các chức năng liên quan sử dụng.
* **Business Rules / Functional Requirements**: RISK-BR-001 đến RISK-BR-011, RISK-BR-013; RISK-FR-002 đến RISK-FR-008, RISK-FR-001.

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
* **Business Rules / Functional Requirements**: RISK-BR-012; RISK-FR-009.
