# FS\-RISK

# FS\-RISK

# SOFTWARE REQUIREMENTS SPECIFICATION – FUNCTIONAL SPEC \(FS\)

## Module RISK – Kiểm soát và cảnh báo rủi ro hóa đơn \(mSMI 2\.0\)

|XEM XÉT VÀ PHÊ DUYỆT|||
|---|---|---|
||**Tên và chức vụ**|**Ngày**|
|Tạo bởi|BA|25/11/2026|
|Xét duyệt bởi|||

**Lịch sử thay đổi**

|Phiên bản|Ngày|Mô tả thay đổi|Người thực hiện|Trạng thái|
|---|---|---|---|---|
|v0\.1|25/11/2026|Tạo FS module RISK từ BRD\-RISK|BA|Draft|

---

## 1\. Giới thiệu

### 1\.1\. Mục đích

Tài liệu mô tả hành vi hệ thống, luồng xử lý, dữ liệu giao diện và tiêu chí chấp nhận của các yêu cầu chức năng thuộc module RISK – Kiểm soát và cảnh báo rủi ro hóa đơn\. Tài liệu được sử dụng làm căn cứ phát triển, kiểm thử và nghiệm thu\.

### 1\.2\. Phạm vi chức năng

|Mã UC|Use Case|Mã FR|Chức năng|
|---|---|---|---|
|RISK\-UC\-001|Gắn và xem cảnh báo trên hóa đơn|RISK\-FR\-001|Gắn kết quả kiểm tra và nội dung cảnh báo|
|RISK\-UC\-001|Gắn và xem cảnh báo trên hóa đơn|RISK\-FR\-002|Kiểm tra các tiêu chí rủi ro\.|
|RISK\-UC\-002|Tra cứu MST hoặc CCCD|RISK\-FR\-003|Tra cứu một mã hoặc nhiều mã|
|RISK\-UC\-003|Quản lý trạng thái cảnh báo|RISK\-FR\-004|Ẩn cảnh báo|
|RISK\-UC\-003|Quản lý trạng thái cảnh báo|RISK\-FR\-005|Hiện lại cảnh báo đã ẩn|

### 1\.3\. Tài liệu tham chiếu

|Tài liệu|Nội dung tham chiếu|
|---|---|
|`BRD-RISK`|Phạm vi, UC, FR, BR|
|HDSD mSMI|Mục Tổng quan, Quản lý hóa đơn, Tra cứu MST/CCCD, Tình trạng doanh nghiệp|

### 1\.4\. Thuật ngữ và từ viết tắt

|Thuật ngữ|Giải thích|
|---|---|
|RISK|Module kiểm soát và cảnh báo rủi ro hóa đơn của mSMI|
|ACT\-001|Kế toán viên đã đăng nhập|
|Kết quả kiểm tra|**Cảnh báo** hoặc **Hợp lệ** trên một hóa đơn|
|Nội dung cảnh báo|Dòng chữ nói vi phạm nào làm hóa đơn thành **Cảnh báo**|
|1\.500 doanh nghiệp|Danh sách doanh nghiệp rủi ro cao về hóa đơn, lấy từ cơ quan thuế|
|Ẩn cảnh báo|Trạng thái quản lý hiển thị; kết quả hiển thị thành **Hợp lệ**, không nhập lý do; không xóa dữ liệu vi phạm|
|Hiện cảnh báo|Bỏ trạng thái ẩn và đánh giá lại theo toàn bộ vi phạm hiện tại|
|Hóa đơn MTT|Hóa đơn khởi tạo từ máy tính tiền|
|Ngày làm việc|Ngày được tính là ngày làm việc theo lịch áp dụng; lịch nghỉ/lễ cần thống nhất|
|MST|Mã số thuế|
|CQT|Cơ quan thuế|
|NNT|Người nộp thuế|
|`tthai`|Trường trạng thái nghiệp vụ của hóa đơn|
|Đã đồng bộ về hệ thống|Hóa đơn đã được tải về mSMI từ cổng thuế hoặc hộp thư|

---

## 2\. Đặc tả chức năng chi tiết

### 2\.1\. RISK\-UC\-001 – Gắn và xem cảnh báo trên hóa đơn

#### RISK\-FR\-001: Gắn kết quả kiểm tra và nội dung cảnh báo

##### Đặc tả chức năng

|Thuộc tính|Mô tả chi tiết|
|---|---|
|**Mã chức năng**|RISK\-FR\-001|
|**Tên chức năng**|Gắn kết quả kiểm tra và nội dung cảnh báo|
|**Mô tả**|Hệ thống gắn một trong hai kết quả **Cảnh báo** hoặc **Hợp lệ** cho hóa đơn mua vào/bán ra, bao gồm hóa đơn thông thường và hóa đơn MTT\. Nếu có ít nhất một vi phạm thuộc mức phải cảnh báo và hóa đơn chưa bị ẩn thì kết quả là **Cảnh báo**, kèm nội dung vi phạm\. Nếu không có vi phạm thuộc mức phải cảnh báo thì kết quả là **Hợp lệ**\.|
|**Trigger**|\(1\) Hóa đơn đồng bộ thành công vào hệ thống: kiểm tra ngay sau đồng bộ<br>\(2\) Đến lịch kiểm tra định kỳ<br>\(3\) người dùng chủ động hiện lại cảnh báo|
|**Vai trò**|Hệ thống thực hiện kiểm tra và gắn kết quả; ACT\-001 xem kết quả qua màn hình hóa đơn của `INVOIC`\.|
|**Tiền điều kiện**|Hóa đơn đã đồng bộ thành công; có dữ liệu tối thiểu để xác định chiều mua/bán và đối tượng MST cần kiểm tra\.|
|**Luồng chính**|**Bước 1:** Nhận sự kiện đồng bộ thành công hoặc đến lịch kiểm tra\.<br>**Bước 2:** Xác định loại hóa đơn \(thông thường/MTT\), chiều hóa đơn \(mua vào/bán ra\), tài khoản thuế và định danh hóa đơn\.<br>**Bước 3:** Thực hiện các kiểm tra theo RISK\-FR\-002 và các BR tương ứng\.<br>**Bước 4:** Nếu có ít nhất một vi phạm thuộc mức phải cảnh báo và hóa đơn chưa bị ẩn, ghi kết quả **Cảnh báo** và danh sách nội dung vi phạm\.<br>**Bước 5:** Nếu không có vi phạm thuộc mức phải cảnh báo và hóa đơn chưa bị ẩn, ghi kết quả **Hợp lệ**; nội dung cảnh báo để trống\.<br>**Bước 6:** Cung cấp kết quả mới nhất cho các màn hình/dữ liệu tích hợp thuộc phạm vi hiển thị của INVOIC\.|
|**Luồng thay thế**|**AF\-01:** Hóa đơn đang bị ẩn→ giữ trạng thái ẩn, kết quả hiển thị **Hợp lệ**\.<br>**AF\-0****2****:** Người dùng chủ động hiện lại cảnh báo → bỏ ẩn và đánh giá lại toàn bộ vi phạm hiện tại theo RISK\-FR\-005\.|
|**Luồng ngoại lệ**|**EX\-01:** Kiểm tra lỗi → thử lại sau 5 phút; không tự suy diễn kết quả mới khi chưa kiểm tra thành công\.|
|**Hậu điều kiện**|Hóa đơn có một kết quả hiển thị **Cảnh báo** hoặc **Hợp lệ**\. Trạng thái ẩn và dữ liệu vi phạm được quản lý riêng; ẩn không xóa vi phạm hoặc thay đổi trạng thái pháp lý/`tthai` của hóa đơn\.|
|**Quy tắc nghiệp vụ**|RISK\-BR\-002, RISK\-BR\-010, RISK\-BR\-011, RISK\-BR\-012, RISK\-BR\-013|
|**Tiêu chí chấp nhận**|**AC\-01:** Hóa đơn thông thường hoặc MTT, mua vào hoặc bán ra, đồng bộ thành công thì được đưa vào kiểm tra ngay, không chờ lịch định kỳ\.<br>**AC\-02:** Có ít nhất một vi phạm thuộc mức phải cảnh báo, hóa đơn chưa bị ẩn, thì kết quả là **Cảnh báo** và có nội dung vi phạm tương ứng\.<br>**AC\-03:** Không có vi phạm thuộc mức phải cảnh báo, hóa đơn chưa bị ẩn, thì kết quả là **Hợp lệ**\.<br>**AC\-04:** Khi lần kiểm tra lỗi, hệ thống lên lịch thử lại sau 5 phút\.<br>**AC\-05:** Kết quả được cung cấp thống nhất cho các điểm hiển thị đã tích hợp; RISK không chặn gán kê khai hoặc lập tờ khai\.|

##### Đặc tả giao diện

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=MTZmNDBkODZlNDE0YmUxMmU4MTRkNTEzMjc5NTA0OTBfYzU1MDNlMTcyOTg5YmM3NDNkY2FhMmI0OGZiZTBkNjJfSUQ6NzcxMjM4NTc5OTg0NDU2NDc0N18xNzk2MzU3MzM0OjE3OTY0NDM3MzRfVjM)

|Trường/cột|Mô tả|Kiểu dữ liệu|Ghi chú|
|---|---|---|---|
|Kết quả kiểm tra|Kết quả trên một hóa đơn|Nhãn|Chỉ gồm **Cảnh báo** hoặc **Hợp lệ**|
|Cảnh báo<br>|Các vi phạm làm hóa đơn thành **Cảnh báo**<br>|Văn bản/danh sách|Trống khi không có vi phạm thuộc mức phải cảnh báo; hiển thị các nội dung vi phạm đang có|

#### RISK\-FR\-002: Kiểm tra các tiêu chí rủi ro hóa đơn

##### Đặc tả chức năng

|Thuộc tính|Mô tả chi tiết|
|---|---|
|**Mã chức năng**|RISK\-FR\-002|
|**Tên chức năng**|Kiểm tra các tiêu chí rủi ro hóa đơn|
|**Mô tả**|Hệ thống đối chiếu hóa đơn với tình trạng MST, danh sách 1\.500 doanh nghiệp và dữ liệu nghiệp vụ/chữ ký/XML của hóa đơn\.|
|**Trigger**|Được gọi trong quy trình kiểm tra của RISK\-FR\-001\.|
|**Vai trò**|Hệ thống\.|
|**Tiền điều kiện**|Hóa đơn đã đồng bộ; có thông tin chiều mua/bán và dữ liệu cần thiết cho từng tiêu chí\.|
|**Luồng chính**|**Bước 1 – Xác định MST đối chiếu:** hóa đơn mua vào dùng MST người bán; hóa đơn bán ra dùng MST người mua đối với các tiêu chí tình trạng pháp lý, thời gian hoạt động và danh sách 1\.500\.<br>**Bước 2 – Tình trạng pháp lý MST:** đối chiếu mã tình trạng NNT theo bảng mã BRD\-RISK mục 8\.1; các mã được đánh dấu bất thường là vi phạm\.<br>**Bước 3 – Thời gian hoạt động MST:** so sánh ngày lập hóa đơn với thời gian hoạt động của đúng MST đối tác; cảnh báo nếu ngày lập trước ngày bắt đầu hoạt động, nằm trong thời gian tạm ngừng hoặc sau ngày chấm dứt/đóng MST\.<br>**Bước 4 – Danh sách 1\.500:** đối chiếu MST đối tác với danh sách do CQT công bố; khớp thì phát sinh vi phạm \.<br>**Bước 5 – Trạng thái nghiệp vụ hóa đơn:** nếu `tthai` thuộc nhóm đã bị thay thế, đã bị điều chỉnh hoặc đã bị hủy thì phát sinh vi phạm\.<br>**Bước 6 – XML/chữ ký số/người bán:** kiểm tra XML bị thay đổi sau ký, chứng thư số hết hạn tại thời điểm ký, và thông tin người bán không khớp chủ thể ký số hoặc thông tin CQT\. Người bán là nhà cung cấp ở hóa đơn mua vào và là NNT kê khai ở hóa đơn bán ra\.<br>**Bước 7 – Ngày ký và ngày lập:** so sánh ngày lập và ngày ký hóa đơn\.|
|**Luồng thay thế**|**AF\-01:** MST không thuộc danh sách 1\.500 → tiêu chí BR\-006 không phát sinh vi phạm\.<br>**AF\-02:** Hóa đơn có `tthai` không thuộc nhóm đã bị thay thế/điều chỉnh/hủy → tiêu chí BR\-007 không phát sinh vi phạm\.|
|**Luồng ngoại lệ**|**EX\-01:** Không truy xuất được dữ liệu MST/danh sách 1\.500 → xử lý theo cơ chế lỗi và thử lại của BR\-010\.<br>**EX\-02: **Hóa đơn \(cả loại thường và MTT\) không có XML → gắn cảnh báo mức Cam “Thiếu XML”; không thực hiện các bước kiểm tra XML không thể thực hiện\.**<br>****EX\-03: **Thiếu chữ ký số, ngày ký hoặc thông tin người mua trên hóa đơn MTT → Bỏ qua các bước kiểm tra tương ứng với các thông tin bị thiếu này trên hóa đơn MTT và không phát sinh cảnh báo do thiếu các trường đó; tiếp tục kiểm tra các tiêu chí còn lại\.**<br>****EX\-04: **Các trường hợp thiếu thông tin còn lại: Nếu hóa đơn có XML nhưng thiếu các dữ liệu/thông tin cần thiết khác để kiểm chứng \(ngoài các trường hợp MTT được miễn/bỏ qua nêu trên\), trả kết quả “Thiếu thông tin kiểm chứng”\.|
|**Hậu điều kiện**|Trả về tập vi phạm phát hiện được, gồm mã/loại vi phạm, nội dung hiển thị và mức độ; RISK\-FR\-001 sử dụng kết quả này để xác định trạng thái hóa đơn và hiển thị chi tiết cảnh báo\.|
|**Quy tắc nghiệp vụ**|RISK\-BR\-001, RISK\-BR\-003, RISK\-BR\-004, RISK\-BR\-005, RISK\-BR\-006, RISK\-BR\-007, RISK\-BR\-008, RISK\-BR\-009, RISK\-BR\-010|
|**Tiêu chí chấp nhận**|**AC\-01:** Hóa đơn mua vào đối chiếu MST người bán; hóa đơn bán ra đối chiếu MST người mua đối với BR\-004, BR\-005 và BR\-006\.<br>**AC\-02:** Ngày lập nằm ngoài thời gian hoạt động hợp lệ của MST đối tác theo BR\-005 thì phát sinh vi phạm\.<br>**AC\-03:** MST đối tác thuộc danh sách 1\.500 thì phát sinh vi phạm; không khóa gán kê khai/lập tờ khai\.<br>**AC\-04:** Hóa đơn có `tthai` thuộc nhóm đã bị thay thế, đã bị điều chỉnh hoặc đã bị hủy thì phát sinh vi phạm ở cả mua vào và bán ra\.<br>**AC\-05:** Thực hiện đối chiếu thông tin người bán theo `header.nbten` với `taxcodeinfos.name`, đồng thời đối chiếu thông tin người mua theo `header.nmten` với `account.company_name` như RISK\-BR\-008\.<br>**AC\-06:** Ngày lập \> ngày ký thì phát sinh cảnh báo Đỏ; ngày lập = ngày ký thì hợp lệ theo tiêu chí này; ngày lập \< ngày ký thì phát sinh cảnh báo Cam\.<br>**AC\-07: **Hóa đơn MTT/thường không có XML thì có cảnh báo mức Cam “Thiếu XML”\.**<br>****AC\-08: **Hóa đơn MTT thiếu chữ ký số người bán, ngày ký hoặc thông tin người mua thuộc trường được phép không có theo quy định pháp luật thì Bỏ qua các bước kiểm tra tương ứng với các thông tin bị thiếu này trên hóa đơn MTT và không phát sinh cảnh báo do thiếu các trường đó; tiếp tục kiểm tra các tiêu chí còn lại\.**<br>****AC\-09: **Nếu hóa đơn có XML nhưng thiếu các dữ liệu/thông tin cần thiết khác để kiểm chứng \(ngoài các trường hợp MTT được miễn/bỏ qua nêu trên\), trả kết quả “Thiếu thông tin kiểm chứng”\.|

### 2\.2\. RISK\-UC\-002 – Tra cứu MST hoặc CCCD

#### RISK\-FR\-003: Tra cứu một mã hoặc nhiều mã

##### Đặc tả chức năng

|Thuộc tính|Mô tả chi tiết|
|---|---|
|**Mã chức năng**|RISK\-FR\-003|
|**Tên chức năng**|Tra cứu một mã hoặc nhiều mã|
|**Mô tả**|ACT\-001 tra cứu một hoặc nhiều MST, hoặc một hoặc nhiều CMND/CCCD, rồi xuất Excel kết quả vừa tra được\.|
|**Trigger**|ACT\-001 mở Quản lý hóa đơn, rồi Kiểm tra tình trạng MST\. Màn as\-is `/hoa-don/kiem-tra-mst`\.|
|**Vai trò**|ACT\-001\.|
|**Tiền điều kiện**|Người dùng đã đăng nhập mSMI\.|
|**Luồng chính**|**Bước 1:** Chọn Tra cứu theo Mã số thuế hoặc Tra cứu theo CMND/CCCD\.<br>**Bước 2:** Nhập một mã rồi bấm Tìm kiếm\.<br>**Bước 3:** Hệ thống hiện kết quả tra cứu của mã đó\.<br>**Bước 4:** Bấm Xuất kết quả tra cứu ra excel\.<br>**Bước 5:** Thiết bị nhận file chứa các dòng vừa tra cứu thành công\.|
|**Luồng thay thế**|**AF\-01:** Tra cứu nhiều mã → bấm Tra cứu nhiều MST hoặc Tra cứu nhiều CMND/CCCD, tải file Excel, nhập số thứ tự cột và dòng bắt đầu, bấm Lưu\. Màn hình hiện kết quả của các mã trong file\. Các mã trùng được khử trùng\.<br>**AF\-02:** Từ danh sách hóa đơn, bấm Kiểm tra tình trạng DN → mở màn tình trạng của tất cả mã số thuế người mua/người bán có trong danh sách đang hiển thị\.|
|**Luồng ngoại lệ**|**EX\-01:** File Excel không có dữ liệu → báo lỗi "Dữ liệu không hợp lệ" và không hiện kết quả tra cứu\.<br>**EX\-02:** Không có dòng để xuất → báo «Không tìm thấy dữ liệu» và không tải file\.<br>**EX\-03:** Mã không có trên cổng thuế → dòng kết quả "Không tìm thấy thông tin"\.|
|**Hậu điều kiện**|Màn hình đang hiện kết quả của lần tra cứu vừa chạy\. Xuất Excel không đổi dữ liệu đã lưu\. Tra cứu không đổi kết quả kiểm tra trên hóa đơn\.|
|**Quy tắc nghiệp vụ**|RISK\-BR\-001|
|**Tiêu chí chấp nhận**|**AC\-01:** Người dùng chọn tra cứu theo MST hoặc CMND/CCCD, nhập một mã hợp lệ và bấm Tìm kiếm thì hệ thống hiển thị kết quả tra cứu tương ứng\.<br>**AC\-02:** Người dùng tra cứu nhiều mã bằng file Excel và khai báo đúng cột/dòng chứa dữ liệu thì hệ thống trả kết quả cho các mã đọc được; các mã trùng được khử trùng theo luồng hiện có\.<br>**AC\-03:** File Excel không có dữ liệu thì hệ thống thông báo “Dữ liệu không hợp lệ”, không thực hiện tra cứu và không hiển thị bảng kết quả mới\.<br>**AC\-04:** Có ít nhất một dòng kết quả thì thao tác Xuất kết quả tra cứu ra Excel tải về các dòng kết quả vừa tra cứu\.<br>**AC\-05:** Mã không tìm thấy thông tin trên cổng thuế thì hiển thị trạng thái “Không tìm thấy thông tin” cho mã đó\.<br>**AC\-06:** Tra cứu và xuất Excel không làm thay đổi kết quả kiểm tra rủi ro của hóa đơn\.|

##### Đặc tả giao diện

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=YTcyMWRlZmRhZDE0YjVjNmUxMzA2YjJiNjEyOTEzZTNfZTgzNDU5Y2E5ZTA4NDFiMDcwOTE3Yjk2ZDEwMDM2NzFfSUQ6NzcxMjM4NjQ4NjkzNDYyMTk2Nl8xNzk2MzU3MzM0OjE3OTY0NDM3MzRfVjM)

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=Yzc5NjI2ZGYzYjNmY2Q4MmJlMmY3NjYwZjQzMWM3MThfNzI2OTZjYjgzNGYxOTEyZGEzMjE2ODVhNGNkNDBmOTlfSUQ6NzcxMjM4NjU0OTYwMTYxOTcxN18xNzk2MzU3MzM0OjE3OTY0NDM3MzRfVjM)

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=NjhiNDc3MzkyMjgyNWRjZDhjMzIyYzdkZjI4OGE5NDZfNDIwNDYyOGFiODlkMjlkM2ZiMDdiYWNiZDg3Mjc4YzBfSUQ6NzcxMjM4NjU4OTc3NDU4MTUyMF8xNzk2MzU3MzM0OjE3OTY0NDM3MzRfVjM)

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=MDFmYmU0MDYwNmU0YTEzY2QxZjgwNDQ1Y2U3NTg0ZmVfY2QwZjM1MTA2OGRlNTAxYmM4NjEyYzQxZTY2Y2JhMmRfSUQ6NzcxMjM4NjY4OTg4NDI3ODU0MF8xNzk2MzU3MzM0OjE3OTY0NDM3MzRfVjM)

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=OGYxMTAxNTIyYTQwNDQwYWI5MDE3MGYyM2E3MWQ0NmFfYmQ3ZjY1OTcwZmY0NDViMDRiMzZkZjAxM2IzYmQ3NzlfSUQ6NzcxMjM4Njc4MDAyODIxMDk2MV8xNzk2MzU3MzM0OjE3OTY0NDM3MzRfVjM)



![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=NDZkOTI5YzJjYzJkYWYyY2E2YjFiZGViMzUzNzlhYjRfNzVhM2ZiMDZmMzE4Y2FmNWQwZGJkZGJjYTU0OTMyMzBfSUQ6NzcxMjM4NjM1Mjg4ODY5NjU4Ml8xNzk2MzU3MzM0OjE3OTY0NDM3MzRfVjM)

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=YTNkNWZlZjhkOGEwMDgwY2UzNjkxN2FjYWYwMzAyMDFfNWJiNjUwMzMxOTM0ZDliODljNDJiZTMyZGJlM2JjODRfSUQ6NzcxMjM4NjM4NTM3Nzg1NzI4N18xNzk2MzU3MzM0OjE3OTY0NDM3MzRfVjM)



|Tên trường|Mô tả|Kiểu dữ liệu|Bắt buộc|Quy tắc/giá trị hợp lệ|
|---|---|---|---|---|
|Cách tra cứu|Hai cách, dùng một cách tại một thời điểm|Tab|Có<br>|Tra cứu theo Mã số thuế\. Tra cứu theo CMND/CCCD|
|Mã tra cứu|Một MST hoặc một CMND/CCCD|Textbox|Khi tra một mã||
|File Excel|File chứa nhiều mã|File|Khi tra nhiều mã|Excel có dữ liệu|
|Số thứ tự cột|Cột chứa mã trong file|Số|Khi tra nhiều mã|Cột có trong file|
|Bắt đầu từ dòng|Dòng đầu tiên chứa dữ liệu|Số|Khi tra nhiều mã|Dòng có trong file|
|Kết quả tra cứu|Dòng trả về sau Tìm kiếm hoặc sau Lưu|Bảng|Không|Có mã thì hiện tình trạng, MST, Cột tên, địa chỉ, CQT quản lý\.|

---

### 2\.3\. RISK\-UC\-003 – Quản lý trạng thái cảnh báo

#### RISK\-FR\-004: Ẩn cảnh báo

##### Đặc tả chức năng

|Thuộc tính|Mô tả chi tiết|
|---|---|
|**Mã chức năng**|RISK\-FR\-004|
|**Tên chức năng**|Ẩn cảnh báo|
|**Mô tả**|ACT\-001 ẩn cảnh báo của một hóa đơn trên màn xem \(thực hiện ngay\), hoặc nhiều hóa đơn trên danh sách \(sau hộp xác nhận\)\. Không có ô nhập lý do\. Kết quả thành **Hợp lệ** trên danh sách, báo cáo và tờ khai\.|
|**Trigger**|ACT\-001 bấm Ẩn cảnh báo trên hóa đơn đang **Cảnh báo**\.|
|**Vai trò**|ACT\-001\.|
|**Tiền điều kiện**|Hóa đơn đang có kết quả **Cảnh báo** và chưa ẩn\.|
|**Luồng chính**|**Bước 1: **Người dùng chọn chức năng ẩn cảnh báo trên màn danh sách hóa đơn\.<br>**Bước 2:** Chọn 1 hoặc nhiều hóa đơn không ẩn cảnh báo\.<br>**Bước 3:** Chọn nút ẩn cảnh báo\.<br>**Bước 4:** Hệ thống hỏi xác nhận ẩn cho các hóa đơn vừa chọn\.<br>**Bước 5:** ACT\-001 bấm Đồng ý\.<br>**Bước 6:** Kết quả các hóa đơn đó thành **Hợp lệ**\. Trạng thái pháp lý hóa đơn giữ nguyên\.|
|**Luồng thay thế**|**AF\-01:** ACT\-001 không bấm Đồng ý → không hóa đơn nào trong lần chọn bị đổi kết quả\.<br>**AF\-02:** Ẩn một hóa đơn trên màn xem chi tiết không có hộp xác nhận\. |
|**Luồng ngoại lệ**|**EX\-01:** Chọn hóa đơn không phải **Cảnh báo** → bỏ qua hóa đơn đó\.<br>**EX\-02: **Không chọn hóa đơn và ẩn canh báo → Thông báo "Chưa chọn hóa đơn nào"|
|**Hậu điều kiện**|Hóa đơn đã Đồng ý có kết quả **Hợp lệ** trên danh sách, báo cáo và tờ khai\. Không lưu lý do\. Trạng thái ẩn không xóa vi phạm; dữ liệu vi phạm vẫn được lưu để đánh giá lại\.|
|**Quy tắc nghiệp vụ**|RISK\-BR\-011\.|
|**Tiêu chí chấp nhận**|**AC\-01:** Một hóa đơn đang **Cảnh báo**, bấm Ẩn cảnh báo trên màn xem, thì kết quả hiển thị thành **Hợp lệ**, không có hộp xác nhận và không có ô lý do\.<br>**AC\-02:** Nhiều hóa đơn đang **Cảnh báo**, chọn trên danh sách, bấm Ẩn cảnh báo và bấm Đồng ý, thì mọi hóa đơn đã chọn thành **Hợp lệ** trên danh sách, báo cáo và tờ khai\.<br>**AC\-03:** Đang ở hộp xác nhận của lần ẩn nhiều hóa đơn mà không bấm Đồng ý, thì kết quả các hóa đơn đã chọn vẫn **Cảnh báo**\.|

##### Đặc tả giao diện

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=NmRhYWFkYWFiZWIyYmE4YjlmY2NmMjk3NzFmMmMwN2RfNDVmODYxMzM2MzQ5ZTJlZWQwMTBmZTU5ZDdlOTU4NzlfSUQ6NzcxMjM4ODk0NjIzNTIzMjAxMF8xNzk2MzU3MzM0OjE3OTY0NDM3MzRfVjM)

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=ZjY5YzViOGRhZTAwMTIzODU0NzkxNWNhMDcxMzJlYmRfMDIwODJiNWNhN2EzM2E5NzViZDJiN2ViMGIxYWIwYjNfSUQ6NzcxMjM4OTAyNDAzMTIzMTc1MF8xNzk2MzU3MzM0OjE3OTY0NDM3MzRfVjM)

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=NzFiODk4N2QzZDkxZDNiM2I1MGRiYjUyNDcwNDI2Y2JfYWEwMjIyYWM2ZjJjY2M1NzExNWRhOWMxZmJjZjk0NmFfSUQ6NzcxMjM4OTA3MDYzNDE0MzUwNl8xNzk2MzU3MzM0OjE3OTY0NDM3MzRfVjM)

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=NjlkYmNlMWFjZDdmNzMwMmRiNzgwMzM0NjIzODYxZmFfMzIzZTMyMjYxODc4YzBiNWVjNzRjMGE0NDNjNjQzYWZfSUQ6NzcxMjM5MDMyNjM4NzgwNTk2M18xNzk2MzU3MzM0OjE3OTY0NDM3MzRfVjM)

|Tên trường|Mô tả|Kiểu dữ liệu|Bắt buộc|Quy tắc/giá trị hợp lệ|
|---|---|---|---|---|
|Ẩn cảnh báo|Nút trên màn xem một hóa đơn, và nút trên danh sách|Nút|Không|Chỉ đưa vào lần ẩn những hóa đơn đang **Cảnh báo**|
|Xác nhận|Hỏi trước khi đổi kết quả|Hộp thoại|Có, khi ẩn nhiều hóa đơn|Chỉ hiện khi ẩn nhiều hóa đơn trên danh sách\. Đồng ý thì ẩn\. Không Đồng ý thì giữ nguyên\. Ẩn một hóa đơn trên màn xem không có hộp này|

---

### 2\.4\. RISK\-UC\-003 – Quản lý trạng thái cảnh báo \(tiếp\)

#### RISK\-FR\-005: Hiện lại cảnh báo đã ẩn

##### Đặc tả chức năng

|Thuộc tính|Mô tả chi tiết|
|---|---|
|**Mã chức năng**|RISK\-FR\-005|
|**Tên chức năng**|Hiện lại cảnh báo đã ẩn|
|**Mô tả**|ACT\-001 chủ động bỏ trạng thái ẩn của một hóa đơn đã ẩn\. Hệ thống đánh giá lại toàn bộ dữ liệu/vi phạm hiện tại và hiển thị kết quả tương ứng\.|
|**Trigger**|ACT\-001 chọn thao tác **Hiện cảnh báo** trên hóa đơn đang bị ẩn\.|
|**Vai trò**|ACT\-001; hệ thống thực hiện bỏ ẩn và đánh giá lại\.|
|**Tiền điều kiện**|Hóa đơn đang có trạng thái ẩn cảnh báo\.|
|**Luồng chính**|**Bước 1:** ACT\-001 mở màn xem chi tiết hóa đơn đang bị ẩn\.<br>**Bước 2:** Hệ thống hiển thị thao tác **Hiện cảnh báo** thay cho **Ẩn cảnh báo**\.<br>**Bước 3:** ACT\-001 bấm **Hiện cảnh báo**\.<br>**Bước 4:** Hệ thống bỏ trạng thái ẩn và chạy đánh giá theo toàn bộ dữ liệu/vi phạm hiện tại\.<br>**Bước 5:** Nếu còn ít nhất một vi phạm thuộc mức phải cảnh báo, kết quả là **Cảnh báo**; nếu không còn, kết quả là **Hợp lệ**\.|
|**Luồng thay thế**|**AF\-01:** Không còn vi phạm thuộc mức phải cảnh báo → kết quả vẫn là **Hợp lệ**, nhưng trạng thái ẩn đã được bỏ\.|
|**Luồng ngoại lệ**|**EX\-01:** Đánh gia lại lỗi: hiển thị kết quả lần đánh giá gần nhất\.|
|**Hậu điều kiện**|Trạng thái ẩn được bỏ; kết quả phản ánh dữ liệu/vi phạm hiện tại\.|
|**Quy tắc nghiệp vụ**|RISK\-BR\-012|
|**Tiêu chí chấp nhận**|**AC\-01:** Hóa đơn đã ẩn có thao tác **Hiện cảnh báo**\.<br>**AC\-02:** Sau khi hiện lại, còn vi phạm thuộc mức phải cảnh báo thì kết quả **Cảnh báo**\.<br>**AC\-03:** Sau khi hiện lại, không còn vi phạm thuộc mức phải cảnh báo thì kết quả **Hợp lệ**\.<br>**AC\-04:** Việc hiện lại không thay đổi trạng thái pháp lý hoặc `tthai` của hóa đơn\.<br>**AC\-05**: Đánh giá lại sau khi thao tác Hiện cảnh báo bị lỗi: Hiển thị kết quả lần đánh giá gần nhất\.|

##### Đặc tả giao diện

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=Njc4MzE3OWU3MGRhYmY0YzMzNDcyYzIzYmM1MDViMGZfYzllYmU0OWY5MzcyMjUyODRmOTI3NmFjNGU1NTU5YjJfSUQ6NzcxMjM5MTAzNjUxNzAxMTIxNl8xNzk2MzU3MzM0OjE3OTY0NDM3MzRfVjM)

|Tên trường|Mô tả|Kiểu dữ liệu|Bắt buộc|Quy tắc/giá trị hợp lệ|
|---|---|---|---|---|
|Hiện cảnh báo|Thao tác trên màn xem hóa đơn đã ẩn|Nút|Không|Chỉ hiển thị khi hóa đơn đang bị ẩn|

## 3\. Yêu cầu phi chức năng

|Mã|Yêu cầu/ràng buộc|Phạm vi áp dụng|
|---|---|---|
|NFR\-01|Tra cứu 1 MST/CCCD trả kết quả trong ≤ 5 giây, không tính thời gian chờ cổng thuế\. Tra cứu nhiều mã xử lý theo từng mã, giãn nhịp giữa các yêu cầu, hiển thị tiến độ\.|RISK\-FR\-003|
|NFR\-02|Giới hạn xử lý hàng loạt: ẩn tối đa 100 hóa đơn/lần, xuất Excel tối đa 1000 dòng/file, file upload tra cứu tối đa 5 MB \(\.xlsx/\.xls\)\.|RISK\-FR\-003, RISK\-FR\-004|
|NFR\-03|Hỗ trợ Chrome và Firefox bản ổn định gần nhất\. Thông báo lỗi bằng tiếng Việt, nêu rõ nguyên nhân và cách xử lý\.|RISK\-FR\-003 đến RISK\-FR\-005|
|NFR\-04|Kiểm tra lặp hoặc retry không tạo bản ghi cảnh báo trùng\. Job bị gián đoạn chạy tiếp được, không bỏ sót hóa đơn chưa kiểm tra\.|RISK\-FR\-001, RISK\-FR\-002, RISK\-FR\-003, RISK\-FR\-005|

---

