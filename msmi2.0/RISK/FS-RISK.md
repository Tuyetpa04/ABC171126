# FS-RISK

# SOFTWARE REQUIREMENTS SPECIFICATION – FUNCTIONAL SPEC (FS)

## Module RISK – Kiểm soát và cảnh báo rủi ro hóa đơn (mSMI 2.0)

|XEM XÉT VÀ PHÊ DUYỆT|||
|---|---|---|
||**Tên và chức vụ**|**Ngày**|
|Tạo bởi|BA|25/11/2026|
|Xét duyệt bởi|||

**Lịch sử thay đổi**

|Phiên bản|Ngày|Mô tả thay đổi|Người thực hiện|Trạng thái|
|---|---|---|---|---|
|v0.1|25/11/2026|Tạo FS module RISK từ BRD-RISK|BA|Draft|
|v0.2|18/12/2026|Cập nhật phạm vi, luồng kiểm tra, quy tắc nghiệp vụ và tiêu chí chấp nhận theo BRD-RISK|BA|Draft|

---

## 1. Giới thiệu

### 1.1. Mục đích

Tài liệu mô tả hành vi hệ thống, luồng xử lý và tiêu chí chấp nhận của các yêu cầu chức năng thuộc module RISK, làm căn cứ phát triển, kiểm thử và nghiệm thu.

### 1.2. Phạm vi chức năng

|Mã UC|Use Case|Mã FR|Chức năng|
|---|---|---|---|
|RISK-UC-001|Kiểm tra và ghi nhận kết quả rủi ro hóa đơn|RISK-FR-001|Kiểm tra tình trạng pháp lý MST người bán|
|RISK-UC-001|Kiểm tra và ghi nhận kết quả rủi ro hóa đơn|RISK-FR-002|Kiểm tra ngày lập hóa đơn với thời gian hoạt động của MST người bán|
|RISK-UC-001|Kiểm tra và ghi nhận kết quả rủi ro hóa đơn|RISK-FR-003|Kiểm tra MST người bán thuộc danh sách doanh nghiệp rủi ro|
|RISK-UC-001|Kiểm tra và ghi nhận kết quả rủi ro hóa đơn|RISK-FR-004|Kiểm tra trạng thái nghiệp vụ hóa đơn|
|RISK-UC-001|Kiểm tra và ghi nhận kết quả rủi ro hóa đơn|RISK-FR-005|Kiểm tra XML, chữ ký số và thông tin người bán/người mua|
|RISK-UC-001|Kiểm tra và ghi nhận kết quả rủi ro hóa đơn|RISK-FR-006|Kiểm tra ngày ký so với ngày lập hóa đơn|
|RISK-UC-001|Kiểm tra và ghi nhận kết quả rủi ro hóa đơn|RISK-FR-007|Tổng hợp và lưu kết quả kiểm tra rủi ro|
|RISK-UC-002|Tra cứu MST hoặc CCCD|RISK-FR-008|Tra cứu một mã hoặc nhiều mã|

### 1.3. Tài liệu tham chiếu

|Tài liệu|Nội dung tham chiếu|
|---|---|
|BRD-RISK|Phạm vi, yêu cầu chức năng, quy tắc nghiệp vụ và phụ lục mã cảnh báo/vi phạm|
|HDSD mSMI|Mục Tổng quan, Quản lý hóa đơn, Tra cứu MST/CCCD, Tình trạng doanh nghiệp|

### 1.4. Thuật ngữ và từ viết tắt

|Thuật ngữ|Giải thích|
|---|---|
|RISK|Module kiểm soát và cảnh báo rủi ro hóa đơn của mSMI|
|Kết quả kiểm tra|Cảnh báo hoặc Hợp lệ trên một hóa đơn|
|Nội dung cảnh báo|Nội dung thể hiện vi phạm hoặc lý do thiếu dữ liệu của hóa đơn|
|1.500 doanh nghiệp|Danh sách doanh nghiệp rủi ro cao về hóa đơn do CQT công bố|
|Hóa đơn MTT|Hóa đơn khởi tạo từ máy tính tiền|
|MST|Mã số thuế|
|CQT|Cơ quan thuế|
|NNT|Người nộp thuế|
|tthai|Trường trạng thái nghiệp vụ của hóa đơn|
|Đã đồng bộ về hệ thống|Hóa đơn đã được tải về mSMI từ cổng thuế hoặc hộp thư|

---

## 2. Đặc tả chức năng chi tiết

### 2.1. RISK-UC-001 – Kiểm tra và ghi nhận kết quả rủi ro hóa đơn

**Mục tiêu:** Kiểm tra hóa đơn mua vào theo sáu nhóm tiêu chí rủi ro, lưu kết quả từng tiêu chí và kết quả tổng thể để các module liên quan sử dụng.

**Vai trò:** Hệ thống.

**Phạm vi dữ liệu:** Chỉ áp dụng cho hóa đơn mua vào, bao gồm hóa đơn điện tử thông thường và hóa đơn MTT. Không kiểm tra hóa đơn bán ra.

**Điều kiện kích hoạt:**
- Hóa đơn mua vào đồng bộ thành công: thực hiện kiểm tra ngay sau khi đồng bộ.
- Đến lịch kiểm tra định kỳ của hệ thống: thực hiện kiểm tra các hóa đơn thuộc phạm vi.
- Khi kiểm tra hoặc truy vấn nguồn dữ liệu thất bại: đưa tiêu chí tương ứng vào cơ chế retry.

**Tiền điều kiện:** Hóa đơn mua vào đã đồng bộ về hệ thống.

**Luồng xử lý tổng quát:**
1. Hệ thống tiếp nhận sự kiện hóa đơn mua vào đồng bộ thành công hoặc lịch kiểm tra định kỳ đến hạn.
2. Hệ thống thực hiện lần lượt sáu nhóm tiêu chí tại RISK-FR-001 đến RISK-FR-006.
3. Nếu thiếu dữ liệu đầu vào của một tiêu chí, hệ thống ghi nhận lý do tương ứng, bỏ qua phần kiểm tra phụ thuộc dữ liệu đó và tiếp tục các tiêu chí khác có đủ dữ liệu.
4. Nếu cần truy vấn nguồn dữ liệu đối chiếu nhưng truy vấn thất bại, hệ thống ghi nhận lỗi truy vấn, đưa tiêu chí vào cơ chế retry và tiếp tục các tiêu chí khác.
5. Sau khi xử lý các tiêu chí, hệ thống tổng hợp kết quả theo RISK-FR-007.
6. Hệ thống lưu kết quả tổng thể cùng kết quả từng tiêu chí, nội dung vi phạm và lý do thiếu dữ liệu vào CSDL.
7. INVOIC sử dụng dữ liệu đã lưu để hiển thị; các module Báo cáo/Tờ khai sử dụng kết quả theo quy trình nghiệp vụ tương ứng.

**Xử lý khi retry thành công:** Hệ thống cập nhật kết quả của tiêu chí được truy vấn lại và đánh giá lại kết quả tổng thể dựa trên kết quả hiện tại của cả sáu nhóm tiêu chí. Số lần và khoảng thời gian retry không được quy định trong BRD.

**Trạng thái kiểm tra:** Sử dụng trạng thái thực hiện kiểm tra **Đã kiểm tra**. Không bổ sung trạng thái riêng như Đang kiểm tra, Chưa kiểm tra hoặc Kiểm tra lỗi.

**Hậu điều kiện:** Kết quả kiểm tra và chi tiết từng tiêu chí được lưu trong CSDL để module liên quan sử dụng.

#### RISK-FR-001: Kiểm tra tình trạng pháp lý MST người bán

|Thuộc tính|Mô tả chi tiết|
|---|---|
|Mã chức năng|RISK-FR-001|
|Mô tả|Tra cứu tình trạng MST người bán trên hóa đơn mua vào và xác định các mã tình trạng NNT bất thường.|
|Đầu vào|MST người bán trên hóa đơn mua vào.|
|Xử lý|Đối chiếu tình trạng pháp lý MST người bán với bảng mã tình trạng NNT tại Phụ lục 4.2. Các mã 01, 02, 03, 05, 06, 07 và 09 là điều kiện cảnh báo.|
|Đầu ra|Kết quả tiêu chí; nội dung vi phạm hoặc lý do truy vấn chưa thành công (nếu có).|
|Quy tắc nghiệp vụ|RISK-BR-001, RISK-BR-003, RISK-BR-004, RISK-BR-010|
|Tiêu chí chấp nhận – AC-01|Hệ thống chỉ kiểm tra MST người bán của hóa đơn mua vào.|
|Tiêu chí chấp nhận – AC-02|MST có mã tình trạng 01, 02, 03, 05, 06, 07 hoặc 09 thì ghi nhận vi phạm theo nhãn tương ứng tại Phụ lục 4.2.|
|Tiêu chí chấp nhận – AC-03|Khi không đủ dữ liệu để kết luận, hệ thống ghi nhận lý do cụ thể và tiếp tục các tiêu chí khác.|
|Tiêu chí chấp nhận – AC-04|Khi truy vấn nguồn dữ liệu thất bại, hệ thống ghi nhận lỗi và áp dụng cơ chế retry; khi retry thành công, cập nhật kết quả tiêu chí và đánh giá lại kết quả tổng thể.|
#### RISK-FR-002: Kiểm tra ngày lập hóa đơn với thời gian hoạt động của MST người bán

|Thuộc tính|Mô tả chi tiết|
|---|---|
|Mã chức năng|RISK-FR-002|
|Mô tả|Đối chiếu ngày lập hóa đơn với thời gian hoạt động của MST người bán.|
|Đầu vào|Ngày lập hóa đơn và thông tin thời gian hoạt động của MST người bán.|
|Xử lý|Phát sinh cảnh báo nếu ngày lập trước ngày bắt đầu được hoạt động, nằm trong khoảng thời gian tạm ngừng hoặc sau ngày chấm dứt/đóng MST. Không sử dụng ngày ký thay cho ngày lập.|
|Đầu ra|Kết quả tiêu chí; nội dung vi phạm hoặc lý do thiếu dữ liệu (nếu có).|
|Quy tắc nghiệp vụ|RISK-BR-001, RISK-BR-003, RISK-BR-005, RISK-BR-010|
|Tiêu chí chấp nhận – AC-01|Hệ thống sử dụng ngày lập hóa đơn để đối chiếu với thời gian hoạt động của MST người bán.|
|Tiêu chí chấp nhận – AC-02|Ngày lập trước ngày bắt đầu hoạt động, nằm trong thời gian tạm ngừng hoặc sau ngày chấm dứt/đóng MST thì ghi nhận vi phạm tương ứng.|
|Tiêu chí chấp nhận – AC-03|Không sử dụng ngày ký hóa đơn để thay thế ngày lập trong tiêu chí này.|
|Tiêu chí chấp nhận – AC-04|Khi thiếu dữ liệu hoặc truy vấn thất bại, xử lý theo nguyên tắc ghi nhận thiếu dữ liệu và retry tại RISK-BR-010.|
#### RISK-FR-003: Kiểm tra MST người bán thuộc danh sách doanh nghiệp rủi ro

|Thuộc tính|Mô tả chi tiết|
|---|---|
|Mã chức năng|RISK-FR-003|
|Mô tả|Đối chiếu MST người bán với danh sách 1.500 doanh nghiệp rủi ro do CQT công bố.|
|Đầu vào|MST người bán và danh sách 1.500 doanh nghiệp rủi ro được hệ thống cập nhật.|
|Xử lý|Nếu MST người bán thuộc danh sách, hóa đơn phát sinh cảnh báo.|
|Đầu ra|Kết quả đối chiếu và thông tin vi phạm (nếu có).|
|Quy tắc nghiệp vụ|RISK-BR-001, RISK-BR-003, RISK-BR-006, RISK-BR-010|
|Tiêu chí chấp nhận – AC-01|MST người bán khớp với danh sách 1.500 doanh nghiệp thì ghi nhận vi phạm và nội dung cảnh báo tương ứng.|
|Tiêu chí chấp nhận – AC-02|Cảnh báo không chặn thao tác gán hóa đơn vào kỳ kê khai.|
|Tiêu chí chấp nhận – AC-03|Hóa đơn chỉ được đưa vào tờ khai và tính thuế sau khi Kế toán trưởng xác nhận; quy định này áp dụng cả với hóa đơn đã được gán vào kỳ kê khai trước thời điểm xác nhận.|
|Tiêu chí chấp nhận – AC-04|Khi truy vấn danh sách thất bại, hệ thống ghi nhận lỗi và áp dụng cơ chế retry theo RISK-BR-010.|
#### RISK-FR-004: Kiểm tra trạng thái nghiệp vụ hóa đơn

|Thuộc tính|Mô tả chi tiết|
|---|---|
|Mã chức năng|RISK-FR-004|
|Mô tả|Theo dõi thay đổi trạng thái nghiệp vụ hóa đơn theo trường tthai.|
|Đầu vào|Trạng thái nghiệp vụ hiện tại và trạng thái thay đổi của hóa đơn.|
|Xử lý|Chỉ xử lý tiêu chí khi trạng thái hóa đơn thay đổi; không phát sinh vi phạm trạng thái ở lần lưu/đồng bộ đầu tiên. Mã 1, 2, 3 không phát sinh vi phạm. Khi chuyển sang mã 4 hoặc 5, chỉ ghi nội dung tương ứng vào ô cảnh báo, không ghi nhận vi phạm và không đánh giá lại kết quả tổng thể. Khi chuyển sang mã 6, ghi nội dung cảnh báo và ghi nhận 01 vi phạm để tham gia đánh giá kết quả tổng thể.|
|Đầu ra|Nội dung cảnh báo và kết quả vi phạm theo trạng thái hóa đơn.|
|Quy tắc nghiệp vụ|RISK-BR-001, RISK-BR-002, RISK-BR-007|
|Tiêu chí chấp nhận – AC-01|Lần lưu/đồng bộ đầu tiên không phát sinh vi phạm theo tiêu chí trạng thái.|
|Tiêu chí chấp nhận – AC-02|Mã 1, 2, 3 không phát sinh vi phạm.|
|Tiêu chí chấp nhận – AC-03|Khi chuyển sang mã 4 hoặc 5, hệ thống chỉ ghi nội dung cảnh báo tương ứng; không ghi nhận vi phạm và không đánh giá lại kết quả tổng thể.|
|Tiêu chí chấp nhận – AC-04|Khi chuyển sang mã 6, hệ thống ghi nội dung cảnh báo và ghi nhận 01 vi phạm để đánh giá kết quả tổng thể.|
|Tiêu chí chấp nhận – AC-05|Tên và mã trạng thái sử dụng theo Phụ lục 4.1.|
#### RISK-FR-005: Kiểm tra XML, chữ ký số và thông tin người bán/người mua

|Thuộc tính|Mô tả chi tiết|
|---|---|
|Mã chức năng|RISK-FR-005|
|Mô tả|Kiểm tra cấu trúc XML, tính toàn vẹn dữ liệu sau ký, hiệu lực chứng thư số và mức độ tương đồng thông tin người bán/người mua trên hóa đơn.|
|Đầu vào|File XML hóa đơn, dữ liệu chữ ký số, thông tin người bán/người mua trên hóa đơn và dữ liệu đối chiếu tương ứng.|
|Xử lý|Thực hiện các kiểm tra theo RISK-BR-008: (a) cây thẻ XML thiếu hoặc XML sai định dạng cú pháp; (b) tính toàn vẹn dữ liệu XML sau khi ký; (c) thời điểm ký signingTime nằm ngoài khoảng hiệu lực validFrom đến validTo; (d) đối chiếu tên và địa chỉ người bán với thông tin doanh nghiệp tra cứu theo MST người bán, đối chiếu tên và địa chỉ người mua với thông tin đăng ký của tài khoản doanh nghiệp lưu trong CSDL.|
|Ngưỡng tương đồng|Từ 95% trở lên: hợp lệ; từ 70% đến dưới 95%: vi phạm mức Cam; dưới 70%: vi phạm mức Đỏ.|
|Đầu ra|Kết quả từng nội dung kiểm tra, vi phạm và lý do thiếu dữ liệu (nếu có).|
|Quy tắc nghiệp vụ|RISK-BR-001, RISK-BR-002, RISK-BR-003, RISK-BR-008, RISK-BR-010|
|Tiêu chí chấp nhận – AC-01|Cây thẻ XML thiếu hoặc XML sai định dạng cú pháp thì ghi nhận một vi phạm độc lập, hiển thị “Lỗi XML”.|
|Tiêu chí chấp nhận – AC-02|Dữ liệu XML sau khi ký không khớp thông tin chữ ký số thì ghi nhận vi phạm.|
|Tiêu chí chấp nhận – AC-03|Chứng thư số vi phạm khi signingTime nằm ngoài khoảng hiệu lực từ validFrom đến validTo.|
|Tiêu chí chấp nhận – AC-04|Thông tin người bán trên hóa đơn được đối chiếu với thông tin doanh nghiệp tra cứu theo MST người bán.|
|Tiêu chí chấp nhận – AC-05|Thông tin người mua trên hóa đơn được đối chiếu với thông tin đăng ký của tài khoản doanh nghiệp lưu trong CSDL.|
|Tiêu chí chấp nhận – AC-06|Kết quả tương đồng từ 95% trở lên là hợp lệ; từ 70% đến dưới 95% là vi phạm mức Cam; dưới 70% là vi phạm mức Đỏ.|
|Tiêu chí chấp nhận – AC-07|Với hóa đơn thuộc trường hợp phải có XML nhưng không có file XML, ghi nhận “Thiếu file XML” và kết luận Cảnh báo. Hóa đơn gửi bảng tổng hợp không có XML vẫn ghi nhận thông tin cảnh báo để hiển thị nhưng không tự động làm kết quả tổng thể thành Cảnh báo.|
|Tiêu chí chấp nhận – AC-08|Với hóa đơn MTT thiếu chữ ký số, ngày ký hoặc thông tin người mua, bỏ qua các bước kiểm tra phụ thuộc trực tiếp vào thông tin bị thiếu; tiếp tục kiểm tra các bước độc lập và các bước còn đủ dữ liệu.|
|Tiêu chí chấp nhận – AC-09|Với hóa đơn thông thường không đủ dữ liệu kiểm chứng, ghi nhận lý do cụ thể tương ứng và kết luận Cảnh báo; tiếp tục kiểm tra các tiêu chí khác có đủ dữ liệu.|
|Tiêu chí chấp nhận – AC-10|Khi vừa có vi phạm vừa có tiêu chí không đủ dữ liệu, lưu và hiển thị tất cả vi phạm cùng lý do thiếu dữ liệu của từng tiêu chí.|
#### RISK-FR-006: Kiểm tra ngày ký so với ngày lập hóa đơn

|Thuộc tính|Mô tả chi tiết|
|---|---|
|Mã chức năng|RISK-FR-006|
|Mô tả|Đối chiếu ngày ký và ngày lập hóa đơn.|
|Đầu vào|Ngày ký và ngày lập hóa đơn.|
|Xử lý|Nếu ngày ký trùng ngày lập thì hợp lệ, không phát sinh cảnh báo. Nếu ngày ký khác ngày lập thì phát sinh cảnh báo.|
|Nội dung cảnh báo|“Ngày ký hóa đơn không trùng ngày lập”.|
|Quy tắc nghiệp vụ|RISK-BR-001, RISK-BR-002, RISK-BR-003, RISK-BR-009, RISK-BR-010|
|Tiêu chí chấp nhận – AC-01|Ngày ký trùng ngày lập thì không phát sinh cảnh báo theo tiêu chí này.|
|Tiêu chí chấp nhận – AC-02|Ngày ký khác ngày lập thì phát sinh cảnh báo với nội dung chính xác “Ngày ký hóa đơn không trùng ngày lập”.|
|Tiêu chí chấp nhận – AC-03|Khi thiếu dữ liệu để đối chiếu, ghi nhận lý do tương ứng và tiếp tục các tiêu chí khác có đủ dữ liệu.|
#### RISK-FR-007: Tổng hợp và lưu kết quả kiểm tra rủi ro

|Thuộc tính|Mô tả chi tiết|
|---|---|
|Mã chức năng|RISK-FR-007|
|Mô tả|Tổng hợp kết quả sáu nhóm tiêu chí để xác định kết quả kiểm tra tổng thể của hóa đơn mua vào.|
|Đầu vào|Kết quả sáu nhóm tiêu chí, danh sách vi phạm và lý do thiếu dữ liệu.|
|Xử lý|Có ít nhất một vi phạm thì kết quả tổng thể là Cảnh báo. Không có vi phạm và đủ điều kiện kết luận thì kết quả là Hợp lệ. Các trường hợp thiếu dữ liệu xử lý theo RISK-BR-003.|
|Lưu trữ|Lưu kết quả tổng thể, kết quả từng tiêu chí, chi tiết vi phạm và lý do thiếu dữ liệu vào CSDL.|
|Quy tắc nghiệp vụ|RISK-BR-002, RISK-BR-003, RISK-BR-007, RISK-BR-010|
|Tiêu chí chấp nhận – AC-01|Có ít nhất một vi phạm thì kết quả tổng thể là Cảnh báo.|
|Tiêu chí chấp nhận – AC-02|Không có vi phạm và đủ điều kiện kết luận thì kết quả tổng thể là Hợp lệ.|
|Tiêu chí chấp nhận – AC-03|Trường hợp hóa đơn gửi bảng tổng hợp không có XML không tự động làm kết quả tổng thể thành Cảnh báo chỉ vì thiếu XML.|
|Tiêu chí chấp nhận – AC-04|Trường hợp hóa đơn MTT thiếu chữ ký số, ngày ký hoặc thông tin người mua, các bước kiểm tra phụ thuộc trực tiếp vào thông tin thiếu được bỏ qua; kết quả tổng thể căn cứ vào các bước còn thực hiện được.|
|Tiêu chí chấp nhận – AC-05|Khi retry thành công, hệ thống cập nhật kết quả tiêu chí và đánh giá lại kết quả tổng thể từ kết quả hiện tại của cả sáu nhóm.|
|Tiêu chí chấp nhận – AC-06|Kết quả tổng thể và toàn bộ nội dung chi tiết cảnh báo/vi phạm hiển thị màu cam tại phần chi tiết hóa đơn.|
#### RISK-FR-008: Tra cứu một mã hoặc nhiều mã

|Thuộc tính|Mô tả chi tiết|
|---|---|
|Mã chức năng|RISK-FR-008|
|Tên chức năng|Tra cứu một mã hoặc nhiều mã|
|Mô tả|Người dùng tra cứu một hoặc nhiều MST hoặc CMND/CCCD và xuất Excel kết quả tra cứu.|
|Trigger|Người dùng mở Quản lý hóa đơn, chọn Kiểm tra tình trạng MST.|
|Vai trò|Người dùng đã đăng nhập mSMI.|
|Tiền điều kiện|Người dùng đã đăng nhập mSMI.|
|Luồng chính|**Bước 1:** Chọn Tra cứu theo Mã số thuế hoặc Tra cứu theo CMND/CCCD.<br>**Bước 2:** Nhập một mã và chọn Tìm kiếm.<br>**Bước 3:** Hệ thống hiển thị kết quả tra cứu của mã đó.<br>**Bước 4:** Chọn Xuất kết quả tra cứu ra Excel.<br>**Bước 5:** Hệ thống tải file chứa các dòng kết quả vừa tra cứu thành công.|
|Luồng thay thế|**AF-01:** Tra cứu nhiều mã bằng file Excel; người dùng chọn file, khai báo số thứ tự cột và dòng bắt đầu, sau đó chọn Lưu. Hệ thống hiển thị kết quả các mã đọc được; các mã trùng được khử trùng.<br>**AF-02:** Từ danh sách hóa đơn, người dùng chọn Kiểm tra tình trạng DN để mở màn tình trạng của các MST người mua/người bán có trong danh sách đang hiển thị.|
|Luồng ngoại lệ|**EX-01:** File Excel không có dữ liệu: thông báo “Dữ liệu không hợp lệ” và không hiển thị kết quả tra cứu mới.<br>**EX-02:** Không có dòng để xuất: thông báo “Không tìm thấy dữ liệu” và không tải file.<br>**EX-03:** Mã không có trên cổng thuế: hiển thị “Không tìm thấy thông tin” tại dòng tương ứng.|
|Hậu điều kiện|Màn hình hiển thị kết quả của lần tra cứu vừa thực hiện. Xuất Excel không làm thay đổi dữ liệu đã lưu. Tra cứu không làm thay đổi kết quả kiểm tra rủi ro trên hóa đơn.|
|Quy tắc nghiệp vụ|RISK-BR-001|
|Tiêu chí chấp nhận – AC-01|Người dùng chọn tra cứu theo MST hoặc CMND/CCCD, nhập một mã hợp lệ và chọn Tìm kiếm thì hệ thống hiển thị kết quả tương ứng.|
|Tiêu chí chấp nhận – AC-02|Người dùng tra cứu nhiều mã bằng file Excel và khai báo đúng cột/dòng chứa dữ liệu thì hệ thống trả kết quả cho các mã đọc được; các mã trùng được khử trùng.|
|Tiêu chí chấp nhận – AC-03|File Excel không có dữ liệu thì hệ thống thông báo “Dữ liệu không hợp lệ”, không thực hiện tra cứu và không hiển thị bảng kết quả mới.|
|Tiêu chí chấp nhận – AC-04|Có ít nhất một dòng kết quả thì thao tác Xuất kết quả tra cứu ra Excel tải về các dòng kết quả vừa tra cứu.|
|Tiêu chí chấp nhận – AC-05|Mã không tìm thấy thông tin trên cổng thuế thì hiển thị “Không tìm thấy thông tin” cho mã đó.|
|Tiêu chí chấp nhận – AC-06|Tra cứu và xuất Excel không làm thay đổi kết quả kiểm tra rủi ro của hóa đơn.|

## 3. Yêu cầu phi chức năng

|Mã|Yêu cầu/ràng buộc|Phạm vi áp dụng|
|---|---|---|
|NFR-01|Tra cứu một MST/CCCD trả kết quả trong ≤ 5 giây, không tính thời gian chờ cổng thuế. Tra cứu nhiều mã xử lý theo từng mã, giãn nhịp giữa các yêu cầu, hiển thị tiến độ.|RISK-FR-008|
|NFR-02|Xuất Excel tối đa 1000 dòng/file; file upload tra cứu tối đa 5 MB (.xlsx/.xls).|RISK-FR-008|
|NFR-03|Hỗ trợ Chrome và Firefox bản ổn định gần nhất. Thông báo lỗi bằng tiếng Việt, nêu rõ nguyên nhân và cách xử lý.|RISK-FR-008|
|NFR-04|Kiểm tra lặp hoặc retry không tạo bản ghi cảnh báo trùng. Job bị gián đoạn có thể tiếp tục xử lý, không bỏ sót hóa đơn chưa kiểm tra.|RISK-FR-001 đến RISK-FR-007|

---

## 4. Phụ lục

### 4.1. Bảng mã tthai của hóa đơn

|Mã|Nhãn|Bất thường (RISK-BR-007)|
|---|---|---|
|1|Hóa đơn mới|Không|
|2|Hóa đơn thay thế|Không|
|3|Hóa đơn điều chỉnh|Không|
|4|Hóa đơn đã bị thay thế|Có|
|5|Hóa đơn đã bị điều chỉnh|Có|
|6|Hóa đơn đã bị hủy|Có|

### 4.2. Bảng mã tình trạng người nộp thuế

|Mã|Nhãn|Bất thường (RISK-BR-004)|
|---|---|---|
|00|NNT đang hoạt động (đã được cấp GCN ĐKT)|Không|
|01|NNT ngừng hoạt động và đã đóng MST|Có|
|02|NNT đã chuyển cơ quan thuế quản lý|Có|
|03|NNT ngừng hoạt động nhưng chưa hoàn thành thủ tục đóng MST|Có|
|04|NNT đang hoạt động (được cấp thông báo MST)|Không|
|05|NNT tạm nghỉ kinh doanh có thời hạn|Có|
|06|NNT không hoạt động tại địa chỉ đã đăng ký|Có|
|07|NNT chờ làm thủ tục phá sản|Có|
|09|NNT chờ xác minh tình trạng hoạt động tại địa chỉ đã đăng ký|Có|

### 4.3. Bảng nội dung chi tiết cảnh báo và vi phạm

|Nhóm / Mã BR|Loại vi phạm|Nội dung cảnh báo|
|---|---|---|
|RISK-BR-003|Thiếu file XML|“Thiếu file XML”|
|RISK-BR-003|Thiếu dữ liệu kiểm chứng|Lý do cụ thể tương ứng với tiêu chí không đủ dữ liệu|
|RISK-BR-004|Tình trạng pháp lý MST bất thường|Nhãn theo bảng 4.2 mã 01, 02, 03, 05, 06, 07, 09|
|RISK-BR-005|Ngày lập trước ngày bắt đầu hoạt động|“Hóa đơn lập trước ngày doanh nghiệp người bán được cấp phép thành lập”|
|RISK-BR-005|Ngày lập trong thời gian tạm ngừng kinh doanh|“Hóa đơn lập trong thời gian doanh nghiệp người bán đang đăng ký tạm ngừng kinh doanh”|
|RISK-BR-005|Ngày lập sau ngày đóng MST|“Hóa đơn lập sau ngày người bán đã hoàn tất thủ tục đóng mã số thuế”|
|RISK-BR-006|MST thuộc danh sách 1.500 doanh nghiệp rủi ro|“Doanh nghiệp thuộc danh mục rủi ro cao 1.500 DN của Tổng cục Thuế”|
|RISK-BR-007|Hóa đơn đã bị thay thế, điều chỉnh hoặc hủy|Mã 4, 5, 6 theo bảng 4.1; mã 4/5 chỉ ghi nội dung cảnh báo, mã 6 ghi nhận 01 vi phạm|
|RISK-BR-008|Cây thẻ XML bị thiếu hoặc sai định dạng cú pháp|“Lỗi XML”|
|RISK-BR-008|Dữ liệu XML sau khi ký không khớp thông tin chữ ký số|“Dữ liệu hóa đơn đã bị can thiệp, chỉnh sửa trái phép sau khi ký số”|
|RISK-BR-008|signingTime nằm ngoài khoảng hiệu lực validFrom và validTo|“Chữ ký số đã hết hiệu lực tại thời điểm ký”|
|RISK-BR-008|Độ tương đồng tên doanh nghiệp, địa chỉ từ 70% đến dưới 95%|“Tên doanh nghiệp trên hóa đơn có sự khác biệt nhỏ so với tên đăng ký thuế, cần kiểm tra lại”|
|RISK-BR-008|Độ tương đồng tên doanh nghiệp, địa chỉ dưới 70%|“Sai lệch nghiêm trọng tên pháp nhân, nghi vấn hóa đơn ghi sai tên đơn vị thụ hưởng”|
|RISK-BR-009|Ngày ký khác ngày lập|“Ngày ký hóa đơn không trùng ngày lập”|
