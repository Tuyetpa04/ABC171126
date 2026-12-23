# DOC-06 — Đặc tả Yêu cầu Phần mềm Phân hệ Kiểm soát Rủi ro Thuế (RISK)

| Phiên bản | Ngày | Tác giả | Trạng thái |
|---|---|---|---|
| 2.0 | 2026-12-23 | BA | Updated theo BRD-RISK, FS-RISK, DOC-04 và DOC-05 |

> **Tiêu chuẩn tham khảo:** ISO/IEC/IEEE 29148:2018 / IEEE 830  
> **Phân hệ:** `RISK` — Kiểm soát và cảnh báo rủi ro hóa đơn  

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

## 1. Yêu cầu Chức năng (Functional Requirements Register)

| FR ID | Tên yêu cầu | Mô tả | Mức ưu tiên | Truy xuất (UC / BR) |
|:---:|---|---|:---:|---|
| **RISK-FR-002** | Kiểm tra tình trạng pháp lý MST người bán | Tra cứu tình trạng MST người bán của hóa đơn mua vào, lưu nội dung và màu sắc tình trạng để hiển thị. Không ghi nhận vi phạm và không tham gia tổng hợp kết quả rủi ro. | Must | RISK-UC-001; RISK-BR-001 |
| **RISK-FR-003** | Kiểm tra ngày lập hóa đơn với thời gian hoạt động của MST người bán | Đối chiếu ngày lập hóa đơn với ngày thành lập, thời gian tạm ngừng kinh doanh và ngày đóng MST của người bán; ghi nhận vi phạm hoặc lý do thiếu dữ liệu. | Must | RISK-UC-001; RISK-BR-004, RISK-BR-010 |
| **RISK-FR-004** | Kiểm tra MST người bán thuộc danh sách doanh nghiệp rủi ro | Đối chiếu MST người bán với danh sách 1.500 doanh nghiệp rủi ro do CQT công bố, căn cứ thời điểm hiệu lực tại ngày lập hóa đơn. | Must | RISK-UC-001; RISK-BR-002 |
| **RISK-FR-005** | Kiểm tra trạng thái nghiệp vụ hóa đơn | Xử lý thay đổi trạng thái nghiệp vụ hóa đơn; mã 4, 5 ghi nhận cảnh báo thông tin, mã 6 ghi nhận một vi phạm. | Must | RISK-UC-001; RISK-BR-003 |
| **RISK-FR-006** | Kiểm tra XML, chữ ký số và thông tin người bán/người mua | Kiểm tra sự hiện diện, cấu trúc XML, tính toàn vẹn dữ liệu sau ký, hiệu lực chứng thư số và độ tương đồng tên/địa chỉ người bán, người mua. | Must | RISK-UC-001; RISK-BR-005, RISK-BR-006, RISK-BR-010 |
| **RISK-FR-007** | Kiểm tra ngày ký so với ngày lập hóa đơn | Đối chiếu ngày ký với ngày lập hóa đơn; ngày khác nhau được ghi nhận là một vi phạm. | Must | RISK-UC-001; RISK-BR-007, RISK-BR-010 |
| **RISK-FR-008** | Tổng hợp và lưu kết quả kiểm tra rủi ro | Tổng hợp kết quả của năm nhóm tiêu chí RISK-FR-003 đến RISK-FR-007, xác định Cảnh báo/Hợp lệ và lưu kết quả chi tiết. | Must | RISK-UC-001; RISK-BR-009, RISK-BR-010, RISK-BR-013 |
| **RISK-FR-009** | Tra cứu một mã hoặc nhiều mã | Cho phép tra cứu một hoặc nhiều MST/CMND/CCCD, hiển thị kết quả và xuất Excel. | Must | RISK-UC-002; RISK-BR-012 |
| **RISK-FR-001** | Tiếp nhận sự kiện và kích hoạt kiểm tra rủi ro | Tiếp nhận sự kiện hóa đơn đồng bộ/cập nhật thành công từ SYNC và kích hoạt các tiêu chí kiểm tra tương ứng. | Must | RISK-UC-001; RISK-BR-008, RISK-BR-011, RISK-BR-013 |

---

## 2. Đặc tả Chi tiết Yêu cầu Chức năng

### 2.1. RISK-FR-001: Tiếp nhận sự kiện và kích hoạt kiểm tra rủi ro

- **Mục tiêu:** Kích hoạt kiểm tra rủi ro phù hợp khi hóa đơn được đồng bộ hoặc cập nhật thành công.
- **Đầu vào:** Sự kiện từ SYNC gồm thông tin nhận diện hóa đơn và loại sự kiện; dữ liệu hóa đơn hiện tại.
- **Xử lý:**
  1. Tiếp nhận sự kiện do SYNC gửi đến khi hóa đơn được đồng bộ thành công hoặc dữ liệu hóa đơn được cập nhật thành công.
  2. Kiểm tra sự kiện đã được tiếp nhận và xử lý trước đó hay chưa. Nếu sự kiện đã xử lý, không kích hoạt lượt kiểm tra mới và không tạo kết quả trùng.
  3. Truy xuất dữ liệu hóa đơn hiện tại; xác định phạm vi xử lý theo loại sự kiện và dữ liệu hóa đơn.
  4. Chỉ kích hoạt kiểm tra rủi ro đối với hóa đơn mua vào; không kích hoạt kiểm tra đối với hóa đơn bán ra.
  5. Với hóa đơn mới, kích hoạt tra cứu tình trạng MST và các nhóm tiêu chí đánh giá rủi ro tương ứng. Với hóa đơn được cập nhật, xác định các tiêu chí chịu ảnh hưởng bởi nội dung thay đổi và kích hoạt lại các tiêu chí tương ứng.
  6. Hóa đơn đang ở trạng thái “Ẩn cảnh báo” vẫn được kiểm tra hoặc kiểm tra lại. Nếu cảnh báo mới phát sinh hoặc nội dung cảnh báo thay đổi, cập nhật nội dung cảnh báo nhưng giữ nguyên trạng thái ẩn.
  7. Chuyển kết quả của RISK-FR-003 đến RISK-FR-007 sang RISK-FR-008 để tổng hợp và lưu kết quả; lưu thông tin tình trạng MST riêng để hiển thị.
  8. Ghi nhận trạng thái xử lý sự kiện.
  9. Nếu dữ liệu hóa đơn cập nhật chưa đầy đủ, ghi nhận lý do thiếu dữ liệu và tiếp tục các tiêu chí độc lập có đủ dữ liệu.
- **Đầu ra:** Trạng thái tiếp nhận/xử lý sự kiện; các kết quả tiêu chí được cập nhật và kết quả tổng thể sau khi tổng hợp (nếu có).

### 2.2. RISK-FR-002: Kiểm tra tình trạng pháp lý MST người bán

- **Mục tiêu:** Cung cấp tình trạng pháp lý mới nhất của người bán để hiển thị.
- **Đầu vào:** MST người bán (`header.nbmst`) của hóa đơn mua vào.
- **Xử lý:**
  1. Lấy MST người bán từ hóa đơn mua vào.
  2. Tra cứu tình trạng người nộp thuế theo MST từ nguồn dữ liệu tình trạng MST.
  3. Khi tra cứu thành công, xác định nội dung tình trạng và màu sắc hiển thị theo mã tình trạng NNT:
     | Mã | Nội dung tình trạng NNT | Màu sắc |
     |---|---|---|
     | 00 | Đang hoạt động (đã được cấp GCN đăng ký thuế) | Xanh lá |
     | 01 | Ngừng hoạt động và đã đóng MST | Đỏ |
     | 02 | Đã chuyển cơ quan thuế quản lý | Vàng |
     | 03 | Ngừng hoạt động nhưng chưa hoàn thành thủ tục đóng MST | Đỏ |
     | 04 | Đang hoạt động (được cấp thông báo MST) | Vàng |
     | 05 | Tạm nghỉ kinh doanh có thời hạn | Cam |
     | 06 | Không hoạt động tại địa chỉ đã đăng ký | Đỏ |
     | 07 | Chờ làm thủ tục phá sản | Đỏ |
     | 09 | Chờ xác minh tình trạng hoạt động tại địa chỉ đã đăng ký | Vàng |
     | 10 | Chờ cập nhật thông tin số định danh cá nhân | Vàng |
  4. Lưu thông tin tình trạng NNT, nội dung và màu sắc tương ứng để hiển thị trên màn Tra cứu MST/CCCD và chi tiết hóa đơn. Không hiển thị mã trạng thái trên giao diện.
  5. Khi tình trạng MST thay đổi, cập nhật nội dung và màu sắc hiển thị theo tình trạng mới nhất.
  6. Nếu không lấy được thông tin tình trạng MST, ghi nhận trạng thái “Không tìm thấy thông tin”.
  7. Không ghi nhận vi phạm, không tạo cảnh báo rủi ro và không đưa kết quả tình trạng MST vào tổng hợp kết quả rủi ro.
- **Đầu ra:** Thông tin tình trạng NNT, nội dung và màu sắc hiển thị; trạng thái “Không tìm thấy thông tin” nếu không tra cứu được.

### 2.3. RISK-FR-003: Kiểm tra ngày lập hóa đơn với thời gian hoạt động của MST người bán

- **Mục tiêu:** Phát hiện hóa đơn có ngày lập nằm ngoài thời gian hoạt động hợp lệ của doanh nghiệp người bán.
- **Đầu vào:** Ngày lập hóa đơn (`invoiceDate`); ngày thành lập (`establishedDate`), thời gian tạm ngừng (`suspendFrom`, `suspendTo`) và ngày đóng MST (`closedDate`) của người bán.
- **Xử lý:**
  1. Lấy ngày lập hóa đơn và các mốc thời gian pháp lý của doanh nghiệp người bán từ dữ liệu MST.
  2. Đối chiếu ngày lập hóa đơn với từng điều kiện:
     - `invoiceDate < establishedDate`: ghi nhận vi phạm “Hóa đơn lập trước ngày doanh nghiệp người bán được cấp phép thành lập”.
     - `suspendFrom <= invoiceDate <= suspendTo`: ghi nhận vi phạm “Hóa đơn lập trong thời gian doanh nghiệp người bán đang đăng ký tạm ngừng kinh doanh”. Hai đầu mút của khoảng thời gian đều được tính.
     - `closedDate` có giá trị và `invoiceDate > closedDate`: ghi nhận vi phạm “Hóa đơn lập sau ngày người bán đã hoàn tất thủ tục đóng mã số thuế”. Ngày lập bằng ngày đóng MST không vi phạm theo điều kiện này.
  3. Mỗi trường hợp thỏa điều kiện được ghi nhận là một vi phạm tương ứng. Nếu không có điều kiện nào thỏa mãn, tiêu chí không phát sinh vi phạm.
  4. Nếu thiếu dữ liệu cần thiết để đối chiếu, ghi nhận lý do thiếu dữ liệu cụ thể; không kết luận tiêu chí hợp lệ chỉ vì thiếu dữ liệu.
- **Đầu ra:** Kết quả tiêu chí; danh sách nội dung vi phạm hoặc lý do thiếu dữ liệu (nếu có).

### 2.4. RISK-FR-004: Kiểm tra MST người bán thuộc danh sách doanh nghiệp rủi ro

- **Mục tiêu:** Xác định người bán có thuộc danh sách doanh nghiệp rủi ro cao do CQT công bố tại thời điểm lập hóa đơn hay không.
- **Đầu vào:** MST người bán; ngày lập hóa đơn; danh sách doanh nghiệp rủi ro và thời điểm hiệu lực của danh sách.
- **Xử lý:**
  1. Lấy MST người bán từ hóa đơn mua vào.
  2. Xác định danh sách doanh nghiệp rủi ro cao do CQT công bố và thời điểm hiệu lực tương ứng.
  3. Đối chiếu MST người bán với danh sách có hiệu lực tại ngày lập hóa đơn.
  4. Nếu MST khớp với danh sách có hiệu lực tại ngày lập hóa đơn, ghi nhận vi phạm và nội dung cảnh báo “Doanh nghiệp thuộc danh mục rủi ro cao 1.500 DN của Tổng cục Thuế”.
  5. Nếu MST không khớp, tiêu chí không phát sinh vi phạm.
  6. Không đánh giá hồi tố hóa đơn có ngày lập trước thời điểm hiệu lực của danh sách mới, kể cả khi hóa đơn được đồng bộ sau thời điểm danh sách có hiệu lực.
  7. Lưu thông tin căn cứ danh sách dùng để đối chiếu nếu dữ liệu nguồn có cung cấp. Cảnh báo không chặn thao tác gán hóa đơn vào kỳ kê khai.
- **Đầu ra:** Kết quả đối chiếu; nội dung vi phạm và thông tin căn cứ danh sách (nếu có).

### 2.5. RISK-FR-005: Kiểm tra trạng thái nghiệp vụ hóa đơn

- **Mục tiêu:** Ghi nhận cảnh báo hoặc vi phạm khi trạng thái nghiệp vụ hóa đơn thay đổi theo quy định.
- **Đầu vào:** Mã trạng thái nghiệp vụ hóa đơn (`tthai`) hiện tại và trạng thái đã lưu trước đó.
- **Xử lý:**
  1. Chỉ xử lý tiêu chí khi trạng thái nghiệp vụ thay đổi. Lần lưu/đồng bộ đầu tiên hoặc trường hợp trạng thái không thay đổi không phát sinh vi phạm theo tiêu chí này.
  2. Xử lý mã trạng thái:
     | Mã | Nhãn | Kết quả |
     |---|---|---|
     | 1 | Hóa đơn mới | Không phát sinh vi phạm |
     | 2 | Hóa đơn thay thế | Không phát sinh vi phạm |
     | 3 | Hóa đơn điều chỉnh | Không phát sinh vi phạm |
     | 4 | Hóa đơn đã bị thay thế | Cảnh báo thông tin, không ghi nhận vi phạm |
     | 5 | Hóa đơn đã bị điều chỉnh | Cảnh báo thông tin, không ghi nhận vi phạm |
     | 6 | Hóa đơn đã bị hủy | Ghi nhận cảnh báo và 01 vi phạm |
  3. Khi trạng thái chuyển sang mã 4 hoặc 5, lưu cảnh báo thông tin tương ứng; riêng cảnh báo này không làm thay đổi kết quả tổng thể.
  4. Khi trạng thái chuyển sang mã 6, ghi nhận một vi phạm để chuyển sang bước tổng hợp kết quả.
  5. Việc nhận diện và lưu liên kết giữa hóa đơn gốc với hóa đơn điều chỉnh/thay thế là xử lý quan hệ hóa đơn riêng; không coi việc có liên kết là vi phạm.
- **Đầu ra:** Kết quả xử lý trạng thái; cảnh báo thông tin hoặc vi phạm tương ứng (nếu có).

### 2.6. RISK-FR-006: Kiểm tra XML, chữ ký số và thông tin người bán/người mua

- **Mục tiêu:** Kiểm tra tính đầy đủ và nhất quán của XML, chữ ký số và thông tin chủ thể trên hóa đơn.
- **Đầu vào:** Loại hóa đơn; file XML; dữ liệu chữ ký số (DigestValue, signingTime, validFrom, validTo); tên và địa chỉ người bán/người mua; dữ liệu đối chiếu tương ứng.
- **Xử lý:**
  1. Xác định hóa đơn gửi bảng tổng hợp (BTH) hay thuộc trường hợp phải có XML, sau đó kiểm tra sự hiện diện của file XML:
     - Hóa đơn BTH không có XML: ghi nhận cảnh báo hiển thị “Hóa đơn gửi bảng tổng hợp không có XML”; không ghi nhận vi phạm hoặc thiếu dữ liệu ảnh hưởng kết quả tổng thể.
     - Hóa đơn thuộc trường hợp phải có XML nhưng không có file: ghi nhận lý do “Thiếu file XML”; không thực hiện các nội dung kiểm tra phụ thuộc vào XML không tồn tại.
  2. Với hóa đơn có XML, kiểm tra cấu trúc cây thẻ và cú pháp XML. Cây thẻ thiếu hoặc XML sai cú pháp là một vi phạm độc lập, ghi nội dung “Lỗi XML”. Các nội dung kiểm tra độc lập khác vẫn được thực hiện nếu đủ dữ liệu.
  3. Khi có XML và dữ liệu chữ ký số cần thiết, tính mã băm SHA-256 trên khối dữ liệu nội dung hóa đơn (`<DLHDon>`) và đối chiếu với giá trị trong thẻ `<DigestValue>`. Nếu không khớp, ghi nhận vi phạm “Dữ liệu hóa đơn đã bị can thiệp, chỉnh sửa trái phép sau khi ký số”.
  4. Khi có thời điểm ký và thông tin hiệu lực chứng thư số, đối chiếu:
     - `validFrom <= signingTime <= validTo`: chứng thư số có hiệu lực tại thời điểm ký, không phát sinh vi phạm.
     - `signingTime < validFrom` hoặc `signingTime > validTo`: ghi nhận vi phạm “Chữ ký số đã hết hiệu lực tại thời điểm ký”.
  5. Đối chiếu riêng từng trường tên và địa chỉ:
     - Người bán: so sánh với tên và địa chỉ doanh nghiệp tra cứu theo MST người bán.
     - Người mua: so sánh với tên và địa chỉ đăng ký của tài khoản doanh nghiệp lưu trong CSDL.
     - Độ tương đồng từ 95% trở lên (bao gồm 95%): hợp lệ; dưới 95%: ghi nhận vi phạm tương ứng.
     - Trường nào không đủ dữ liệu thì bỏ qua đối chiếu trường đó; các trường còn đủ dữ liệu vẫn được kiểm tra.
  6. Với hóa đơn thông thường, nếu một hoặc nhiều nội dung kiểm tra không đủ dữ liệu kiểm chứng, ghi nhận lý do cụ thể cho từng nội dung và chuyển trạng thái thiếu dữ liệu để tổng hợp kết quả. Tiếp tục các nội dung kiểm tra khác có đủ dữ liệu. Nếu vừa có vi phạm vừa thiếu dữ liệu, lưu đầy đủ cả hai loại thông tin.
  7. Với hóa đơn MTT:
     - Thiếu chữ ký số: bỏ qua kiểm tra tính toàn vẹn dữ liệu và hiệu lực chứng thư số.
     - Thiếu ngày ký: bỏ qua kiểm tra signingTime.
     - Thiếu thông tin người mua: bỏ qua đối chiếu tên và địa chỉ người mua.
     - Việc thiếu các thông tin trên không tự động làm kết quả tổng thể thành Cảnh báo; tiếp tục các kiểm tra độc lập còn đủ dữ liệu.
- **Đầu ra:** Kết quả từng nội dung kiểm tra; danh sách vi phạm, cảnh báo thông tin và lý do thiếu dữ liệu (nếu có).

### 2.7. RISK-FR-007: Kiểm tra ngày ký so với ngày lập hóa đơn

- **Mục tiêu:** Phát hiện hóa đơn có ngày ký khác ngày lập.
- **Đầu vào:** Ngày lập hóa đơn và ngày ký hóa đơn.
- **Xử lý:**
  1. Lấy ngày lập và ngày ký từ dữ liệu hóa đơn.
  2. So sánh hai giá trị theo ngày.
  3. Nếu ngày ký trùng ngày lập, tiêu chí hợp lệ và không phát sinh cảnh báo.
  4. Nếu ngày ký khác ngày lập, ghi nhận cảnh báo “Ngày ký hóa đơn không trùng ngày lập” và tính là 01 vi phạm.
  5. Với hóa đơn BTH thiếu ngày ký, bỏ qua bước đối chiếu; riêng việc thiếu ngày ký trong trường hợp này không tự làm kết quả tổng thể thành Cảnh báo.
- **Đầu ra:** Kết quả đối chiếu; cảnh báo và 01 vi phạm nếu ngày ký khác ngày lập.

### 2.8. RISK-FR-008: Tổng hợp và lưu kết quả kiểm tra rủi ro

- **Mục tiêu:** Xác định và lưu kết quả kiểm tra rủi ro tổng thể của hóa đơn.
- **Đầu vào:** Kết quả của năm nhóm tiêu chí RISK-FR-003 đến RISK-FR-007; danh sách vi phạm; lý do thiếu dữ liệu; cảnh báo thông tin.
- **Xử lý:**
  1. Tổng hợp kết quả hiện tại của năm nhóm tiêu chí đánh giá rủi ro RISK-FR-003 đến RISK-FR-007. Không đưa kết quả tra cứu tình trạng MST của RISK-FR-002 vào phép tổng hợp.
  2. Nếu có ít nhất một vi phạm, xác định kết quả tổng thể là **Cảnh báo**.
  3. Nếu có thiếu dữ liệu bắt buộc ảnh hưởng đến khả năng kết luận theo RISK-BR-010, xác định kết quả tổng thể là **Cảnh báo**.
  4. Nếu không có vi phạm và không có thiếu dữ liệu ảnh hưởng đến kết luận, xác định ảnh hưởng của cảnh báo thông tin theo quy tắc nghiệp vụ. Cảnh báo thông tin không được mặc định làm phát sinh vi phạm hoặc chuyển kết quả sang Cảnh báo; cảnh báo mã trạng thái 4, 5 và cảnh báo BTH không có XML không tự làm thay đổi kết quả tổng thể.
  5. Nếu không có yếu tố làm kết quả thành Cảnh báo, xác định kết quả tổng thể là **Hợp lệ**.
  6. Lưu riêng kết quả tổng thể, danh sách vi phạm, lý do thiếu dữ liệu và cảnh báo thông tin; không gộp cảnh báo thông tin thành vi phạm.
  7. Khi kết quả một tiêu chí được cập nhật sau retry, đánh giá lại kết quả tổng thể dựa trên kết quả hiện tại của cả năm nhóm tiêu chí.
  8. Trạng thái “Ẩn cảnh báo” chỉ ảnh hưởng hiển thị; không dừng kiểm tra, không thay đổi kết quả và không tự động bỏ ẩn khi nội dung cảnh báo mới phát sinh hoặc thay đổi.
- **Đầu ra:** Kết quả tổng thể **Cảnh báo** hoặc **Hợp lệ**; danh sách vi phạm, lý do thiếu dữ liệu và cảnh báo thông tin được lưu riêng.

### 2.9. RISK-FR-009: Tra cứu một mã hoặc nhiều mã

- **Mục tiêu:** Cho phép người dùng tra cứu thông tin MST hoặc CMND/CCCD và xuất kết quả.
- **Đầu vào:** Một MST/CMND/CCCD hoặc file Excel; số thứ tự cột chứa mã và dòng bắt đầu.
- **Xử lý:**
  1. Người dùng chọn tra cứu theo Mã số thuế hoặc CMND/CCCD.
  2. Với tra cứu một mã, người dùng nhập mã và chọn **Tìm kiếm**; hệ thống gửi yêu cầu tra cứu và hiển thị kết quả.
  3. Với tra cứu nhiều mã, người dùng chọn file Excel, khai báo số thứ tự cột và dòng bắt đầu, sau đó thực hiện tra cứu.
  4. Hệ thống đọc dữ liệu trong phạm vi đã khai báo, bỏ qua dòng trống và loại bỏ giá trị trùng trước khi gửi yêu cầu tra cứu.
  5. Giá trị có dữ liệu nhưng sai định dạng vẫn được gửi tra cứu; nếu nguồn không tìm thấy thông tin, giữ dòng kết quả và hiển thị “Không tìm thấy thông tin” tại cột “Tình trạng”.
  6. Nếu file hoặc phạm vi dữ liệu không có giá trị để tra cứu, thông báo “Không tìm thấy dữ liệu”, không thực hiện tra cứu; giữ nguyên form, file đã chọn và thông tin người dùng đã nhập.
  7. Nếu một số mã gặp lỗi kỹ thuật trong lượt tra cứu nhiều mã, tiếp tục tra cứu các mã còn lại. Trường hợp dịch vụ tra cứu không phản hồi, hiển thị “Tra cứu thất bại, vui lòng thử lại”.
  8. Khi người dùng chọn xuất Excel, xuất toàn bộ dòng kết quả đang hiển thị, bao gồm dòng không tìm thấy thông tin, giữ nguyên nội dung và thứ tự. Nếu không có dòng kết quả, thông báo “Không tìm thấy dữ liệu” và không tải file.
  9. Từ danh sách hóa đơn, chức năng Kiểm tra tình trạng DN mở màn hình tình trạng của các MST người mua/người bán có trong danh sách đang hiển thị.
- **Đầu ra:** Danh sách kết quả tra cứu trên màn hình; file Excel chứa toàn bộ dòng kết quả đang hiển thị khi xuất thành công.
