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

Bao gồm 9 chức năng thuộc ba use case:

**RISK\-UC\-001 – Kiểm tra và ghi nhận kết quả rủi ro hóa đơn**

- RISK\-FR\-001 – Kiểm tra tình trạng pháp lý MST người bán

- RISK\-FR\-002 – Kiểm tra ngày lập hóa đơn với thời gian hoạt động của MST người bán

- RISK\-FR\-003 – Kiểm tra MST người bán thuộc danh sách doanh nghiệp rủi ro

- RISK\-FR\-004 – Kiểm tra trạng thái nghiệp vụ hóa đơn

- RISK\-FR\-005 – Kiểm tra XML, chữ ký số và thông tin người bán/người mua

- RISK\-FR\-006 – Kiểm tra ngày ký so với ngày lập hóa đơn

- RISK\-FR\-007 – Tổng hợp và lưu kết quả kiểm tra rủi ro

**RISK\-UC\-002 – Tra cứu MST hoặc CCCD**

- RISK\-FR\-008 – Tra cứu một mã hoặc nhiều mã

**RISK\-UC\-003 – Tiếp nhận sự kiện và kích hoạt kiểm tra rủi ro**

- RISK\-FR\-009 – Tiếp nhận sự kiện và kích hoạt kiểm tra rủi ro

### 1\.3\. Tài liệu tham chiếu

|Tài liệu|Nội dung tham chiếu|
|---|---|
|`BRD-RISK`|Phạm vi, UC, FR, BR|
|HDSD mSMI|Mục Tổng quan, Quản lý hóa đơn, Tra cứu MST/CCCD, Tình trạng doanh nghiệp|

### 1\.4\. Thuật ngữ và từ viết tắt

|Thuật ngữ|Giải thích|
|---|---|
|RISK|Module kiểm soát và cảnh báo rủi ro hóa đơn của mSMI|
|Kết quả kiểm tra|Cảnh báo hoặc Hợp lệ trên một hóa đơn|
|Nội dung cảnh báo|Nội dung thể hiện vi phạm, lý do thiếu dữ liệu hoặc điều kiện cảnh báo ảnh hưởng đến kết quả kiểm tra tổng thể của hóa đơn|
|1\.500 doanh nghiệp|Danh sách doanh nghiệp rủi ro cao về hóa đơn do CQT công bố|
|Hóa đơn MTT|Hóa đơn khởi tạo từ máy tính tiền|
|MST|Mã số thuế|
|CQT|Cơ quan thuế|
|NNT|Người nộp thuế|
|tthai|Trường trạng thái nghiệp vụ của hóa đơn|
|Đã đồng bộ về hệ thống|Hóa đơn đã được tải về mSMI từ cổng thuế hoặc hộp thư|

---

## 2\. Đặc tả chức năng chi tiết

### 2\.1\. RISK\-UC\-001 – **Kiểm tra và ghi nhận kết quả rủi ro hóa đơn**

#### RISK\-FR\-001: Kiểm tra tình trạng pháp lý MST người bán

##### *Đặc tả chức năng*

|Thuộc tính|Mô tả chi tiết|
|---|---|
|**Mã chức năng**|RISK\-FR\-001 \(RISK\-UC\-001\)|
|**Tên chức năng**|Kiểm tra tình trạng pháp lý MST người bán|
|**Mô tả ngắn**|Tra cứu tình trạng MST người bán trên hóa đơn mua vào; lưu thông tin tình trạng NNT để hiển thị nội dung và màu sắc tương ứng theo RISK\-BR\-004 và Phụ lục 4\.2\. |
|**Trigger**|Hóa đơn mua vào đồng bộ thành công hoặc đến lịch kiểm tra định kỳ của hệ thống\.|
|**Pre\-conditions**|Hóa đơn mua vào đã đồng bộ về hệ thống\.|
|**Luồng chính**|**Bước 1:** Hệ thống lấy MST người bán từ hóa đơn mua vào\.<br>**Bước 2:** Hệ thống tra cứu tình trạng pháp lý của MST người bán từ nguồn dữ liệu tương ứng\.<br>**Bước 3:** Khi tra cứu thành công, hệ thống xác định nội dung tình trạng NNT và màu sắc hiển thị tương ứng theo mã trạng thái tại Phụ lục 4\.2\.<br>**Bước 4:** Hệ thống lưu thông tin tình trạng NNT để hiển thị trên màn Tra cứu MST/CCCD và chi tiết hóa đơn\.<br>**Bước 5:** Nếu không lấy được thông tin tình trạng MST, hệ thống ghi nhận trạng thái "Không tìm thấy thông tin"\.|
|**Luồng thay thế**|Không có luồng thay thế được xác định trong BRD\-RISK\.|
|**Luồng ngoại lệ**|Không có |
|**Post\-conditions**|Thông tin tình trạng MST, nội dung và màu sắc hiển thị tương ứng được lưu để sử dụng tại màn Tra cứu MST/CCCD và chi tiết hóa đơn\. FR\-001 không tạo kết quả vi phạm và không cung cấp kết quả tình trạng MST để FR\-007 tổng hợp kết quả rủi ro\.|
|**Phản hồi hệ thống**|Thông tin tình trạng NNT, nội dung và màu sắc hiển thị tương ứng; trạng thái/lý do tra cứu chưa thành công \(nếu có\)\.|
|**Quy tắc nghiệp vụ**|RISK\-BR\-001, RISK\-BR\-003, RISK\-BR\-004, RISK\-BR\-010|
|**Tiêu chí chấp nhận \(AC\)**|**AC\-01:** Hệ thống chỉ kiểm tra MST người bán của hóa đơn mua vào\.<br>**AC\-02:** Hệ thống hiển thị trạng thái mới nhất của MST\.<br>**AC\-03**: Trạng thái MST thay đổi không ảnh hưởng kết quả kiểm tra rủi ro của hóa đơn\.|

##### Đặc tả giao diện

#### RISK\-FR\-002: Kiểm tra ngày lập hóa đơn với thời gian hoạt động của MST người bán

##### *Đặc tả chức năng*

|Thuộc tính|Mô tả chi tiết|
|---|---|
|**Mã chức năng**|RISK\-FR\-002 \(RISK\-UC\-001\)|
|**Tên chức năng**|Kiểm tra ngày lập hóa đơn với thời gian hoạt động của MST người bán|
|**Mô tả ngắn**|Đối chiếu ngày lập hóa đơn với thời gian hoạt động của MST người bán\.|
|**Trigger**|Hóa đơn mua vào đồng bộ thành công hoặc đến lịch kiểm tra định kỳ của hệ thống\.|
|**Pre\-conditions**|Hóa đơn mua vào đã đồng bộ về hệ thống\.|
|**Luồng chính**|**Bước 1:** Hệ thống lấy ngày lập hóa đơn \(`invoiceDate`\) và thông tin thời gian hoạt động của doanh nghiệp người bán theo dữ liệu MST, gồm ngày thành lập \(`establishedDate`\), thời gian tạm ngừng \(`suspendFrom`, `suspendTo`\) và ngày đóng MST \(`closedDate`\)\.<br>**Bước 2:** Hệ thống đối chiếu ngày lập hóa đơn với các mốc thời gian pháp lý của MST doanh nghiệp: <br>\(a\) `invoiceDate < establishedDate`; <br>\(b\) `suspendFrom <= invoiceDate <= suspendTo`; <br>\(c\) `closedDate` có giá trị và `invoiceDate > closedDate`\.<br>**Bước 3:** Với mỗi điều kiện đúng, hệ thống ghi nhận vi phạm tương ứng theo Phụ lục 4\.3\.Nếu ngày lập hóa đơn thuộc một trong các trường hợp trên, hệ thống ghi nhận 01 vi phạm tương ứng theo Phụ lục 4\.3\. <br>**Bước 4:** Nếu không có điều kiện nào đúng, tiêu chí không phát sinh vi phạm\.|
|**Luồng thay thế**|**AF\-01:** Thiếu dữ liệu kiểm tra: ghi nhận là lỗi thiếu dữ liệu, có ảnh hưởng đến tính kết quả kiểm tra\.|
|**Luồng ngoại lệ**|**Không có**|
|**Post\-conditions**|Kết quả tiêu chí được ghi nhận để RISK\-FR\-007 tổng hợp\.|
|**Phản hồi hệ thống**|Kết quả tiêu chí; nội dung vi phạm hoặc lý do thiếu dữ liệu \(nếu có\)\.|
|**Quy tắc nghiệp vụ**|RISK\-BR\-001, RISK\-BR\-003, RISK\-BR\-005, RISK\-BR\-010|
|**Tiêu chí chấp nhận \(AC\)**|**AC\-01:** Hệ thống sử dụng `invoiceDate` để đối chiếu với các mốc thời gian của doanh nghiệp người bán theo dữ liệu MST\.<br>**AC\-02:** Nếu `invoiceDate < establishedDate`, hệ thống ghi nhận vi phạm “Hóa đơn lập trước ngày thành lập doanh nghiệp của người bán”\.<br>**AC\-03:** Nếu `suspendFrom <= invoiceDate <= suspendTo`, hệ thống ghi nhận vi phạm “Hóa đơn lập trong thời gian doanh nghiệp người bán đang đăng ký tạm ngừng kinh doanh”; hai đầu mút của khoảng thời gian đều được tính\.<br>**AC\-04:** Nếu `closedDate` có giá trị và `invoiceDate > closedDate`, hệ thống ghi nhận vi phạm “Hóa đơn lập sau ngày người bán đã hoàn tất thủ tục đóng mã số thuế”; ngày lập bằng ngày đóng MST không phát sinh vi phạm theo điều kiện này\.<br>**AC\-05:** Hệ thống không sử dụng ngày ký hóa đơn để thay thế ngày lập trong tiêu chí này\.<br>**AC\-06:** Khi thiếu dữ liệu ghi nhận thiếu dữ liệu\.|

#### RISK\-FR\-003: Kiểm tra MST người bán thuộc danh sách doanh nghiệp rủi ro

##### *Đặc tả chức năng*

|Thuộc tính|Mô tả chi tiết|
|---|---|
|**Mã chức năng**|RISK\-FR\-003 \(RISK\-UC\-001\)|
|**Tên chức năng**|Kiểm tra MST người bán thuộc danh sách doanh nghiệp rủi ro|
|**Mô tả ngắn**|Đối chiếu MST người bán với danh sách 1\.500 doanh nghiệp rủi ro do CQT công bố\.|
|**Trigger**|Hóa đơn mua vào đồng bộ thành công hoặc đến lịch kiểm tra định kỳ của hệ thống\.|
|**Pre\-conditions**|Hóa đơn mua vào đã đồng bộ về hệ thống\.|
|**Luồng chính**|**Bước 1:** Hệ thống lấy MST người bán từ hóa đơn mua vào\.<br>**Bước 2:** Hệ thống đối chiếu MST với danh sách 1\.500 doanh nghiệp rủi ro do CQT công bố đã được cập nhật trong hệ thống\.<br>**Bước 3:** Nếu MST khớp với danh sách, hệ thống ghi nhận vi phạm và nội dung cảnh báo tương ứng theo Phụ lục 4\.3; nếu không khớp, tiêu chí không phát sinh vi phạm\.<br>**Bước 4:** Kết quả tiêu chí được chuyển sang FR\-007 để tổng hợp\. Cảnh báo không chặn thao tác gán hóa đơn vào kỳ kê khai; hóa đơn chỉ được đưa vào tờ khai và tính thuế sau khi Kế toán trưởng xác nhận\.|
|**Luồng thay thế**|Không có luồng thay thế được xác định trong BRD\-RISK\.|
|**Luồng ngoại lệ**|Không có luồng ngoại lệ được xác định\.|
|**Post\-conditions**|Kết quả tiêu chí được ghi nhận để RISK\-FR\-007 tổng hợp\.|
|**Phản hồi hệ thống**|Kết quả đối chiếu và thông tin vi phạm \(nếu có\)\.|
|**Quy tắc nghiệp vụ**|RISK\-BR\-001, RISK\-BR\-003, RISK\-BR\-006|
|**Tiêu chí chấp nhận \(AC\)**|**AC\-01:** MST người bán khớp với danh sách 1\.500 doanh nghiệp rủi ro có hiệu lực tại ngày lập hóa đơn thì RISK ghi nhận vi phạm và nội dung cảnh báo tương ứng\.<br>**AC\-02:** Hóa đơn có ngày lập trước thời điểm hiệu lực của danh sách không bị đánh giá theo danh sách mới, kể cả khi hóa đơn được đồng bộ về hệ thống sau thời điểm danh sách có hiệu lực\.|

#### RISK\-FR\-004: Kiểm tra trạng thái nghiệp vụ hóa đơn

##### *Đặc tả chức năng*

|Thuộc tính|Mô tả chi tiết|
|---|---|
|**Mã chức năng**|RISK\-FR\-004 \(RISK\-UC\-001\)|
|**Tên chức năng**|Kiểm tra trạng thái nghiệp vụ hóa đơn|
|**Mô tả ngắn**|Xử lý trạng thái nghiệp vụ hóa đơn theo trường `tthai` khi nhận được sự kiện thông báo trạng thái thay đổi từ SYNC\.|
|**Trigger**|RISK\-FR\-009 tiếp nhận sự kiện do SYNC gửi đến, thông báo trạng thái `tthai` của hóa đơn đã thay đổi\.|
|**Pre\-conditions**|Hóa đơn đã được SYNC cập nhật thành công; RISK có thể xác định hóa đơn liên quan và truy xuất trạng thái `tthai` hiện tại từ INVOIC\.|
|**Luồng chính**|**Bước 1:** Hệ thống lấy trạng thái `tthai` hiện tại của hóa đơn\.<br>**Bước 2:** Căn cứ mã `tthai` mới, RISK xử lý tiêu chí trạng thái theo các trường hợp: mã 1, 2 hoặc 3 không phát sinh vi phạm; mã 4 hoặc 5 ghi nội dung cảnh báo tương ứng theo Phụ lục 4\.1, không ghi nhận vi phạm; mã 6 ghi nội dung cảnh báo tương ứng và ghi nhận 01 vi phạm\.|
|**Luồng thay thế**|Không có luồng thay thế được xác định trong BRD\-RISK\.|
|**Luồng ngoại lệ**|Không có|
|**Post\-conditions**|Kết quả xử lý tiêu chí trạng thái và nội dung cảnh báo/vi phạm tương ứng được ghi nhận; trường hợp mã 6, kết quả được chuyển sang RISK\-FR\-007 để tổng hợp\.|
|**Phản hồi hệ thống**|Kết quả xử lý tiêu chí trạng thái; nội dung cảnh báo hoặc vi phạm \(nếu có\)\.|
|**Quy tắc nghiệp vụ**|RISK\-BR\-001, RISK\-BR\-002, RISK\-BR\-007|
|**Tiêu chí chấp nhận \(AC\)**|**AC\-01:** Mã 1, 2 hoặc 3 không phát sinh vi phạm theo tiêu chí trạng thái\.<br>**AC\-02:** Mã 4 hoặc 5 chỉ làm phát sinh nội dung cảnh báo thông tin tương ứng; không ghi nhận vi phạm và không yêu cầu đánh giá lại kết quả tổng thể chỉ vì cảnh báo này\.<br>**AC\-03:** Mã 6 làm phát sinh nội dung cảnh báo và 01 vi phạm; kết quả được chuyển sang RISK\-FR\-007 để tổng hợp lại kết quả tổng thể\.|

#### RISK\-FR\-005: Kiểm tra XML, chữ ký số và thông tin người bán/người mua

##### *Đặc tả chức năng*

|Thuộc tính|Mô tả chi tiết|
|---|---|
|**Mã chức năng**|RISK\-FR\-005 \(RISK\-UC\-001\)|
|**Tên chức năng**|Kiểm tra XML, chữ ký số và thông tin người bán/người mua|
|**Mô tả ngắn**|Kiểm tra sự hiện diện và cấu trúc XML, tính toàn vẹn dữ liệu sau ký, hiệu lực chứng thư số và mức độ tương đồng của tên/địa chỉ người bán, người mua trên hóa đơn\.|
|**Trigger**|Hóa đơn mua vào đồng bộ thành công hoặc đến lịch kiểm tra định kỳ của hệ thống\.|
|**Pre\-conditions**|Hóa đơn mua vào đã đồng bộ về hệ thống\.|
|**Luồng chính**|**Bước 1:** Hệ thống xác định hóa đơn có thuộc trường hợp gửi bảng tổng hợp hay thuộc trường hợp phải có file XML, sau đó kiểm tra sự hiện diện của file XML\.<br>\- **Hóa đơn gửi bảng tổng hợp nhưng không có file XML:** Ghi nhận cảnh báo hiển thị; việc không có XML trong trường hợp này không được xem là thiếu dữ liệu ảnh hưởng đến kết quả kiểm tra rủi ro tổng thể và không tự động chuyển kết quả tổng thể thành Cảnh báo\.<br>\- **Hóa đơn thuộc trường hợp phải có file XML nhưng không có file:** Ghi nhận lý do “Thiếu file XML”, kết luận tiêu chí ở trạng thái thiếu dữ liệu/Cảnh báo và không thực hiện các nội dung kiểm tra phụ thuộc vào dữ liệu XML không tồn tại\.<br>**Bước 2:** Với hóa đơn có file XML, hệ thống kiểm tra cấu trúc cây thẻ và cú pháp của nội dung XML\.<br>\- **Cây thẻ XML thiếu hoặc XML sai cú pháp:** Ghi nhận một vi phạm độc lập với nội dung “Lỗi XML”\. Các nội dung kiểm tra độc lập khác vẫn được thực hiện khi có đủ dữ liệu đầu vào tương ứng\.<br>\- **Cây thẻ XML đúng chuẩn:** Tiếp tục thực hiện các nội dung kiểm tra tiếp theo\.<br>**Bước 3:** Khi có dữ liệu XML và thông tin chữ ký số cần thiết, hệ thống tính mã băm SHA\-256 trên khối dữ liệu nội dung hóa đơn \(`<DLHDon>`\) và đối chiếu với giá trị trong thẻ `<DigestValue>` của chữ ký số\. Nếu hai giá trị không khớp, hệ thống ghi nhận vi phạm với nội dung “Dữ liệu hóa đơn đã bị can thiệp, chỉnh sửa trái phép sau khi ký số”\.<br>**Bước 4:** Khi có thời điểm ký và thông tin hiệu lực chứng thư số, hệ thống đối chiếu signingTime với khoảng hiệu lực của chứng thư số:<br>\- **validFrom ≤ signingTime ≤ validTo:** Chứng thư số có hiệu lực tại thời điểm ký, không ghi nhận vi phạm\.<br>\- **signingTime \< validFrom hoặc signingTime \> validTo:** Ghi nhận vi phạm với nội dung “Chữ ký số đã hết hiệu lực tại thời điểm ký”\.<br>**Bước 5:** Hệ thống thực hiện đối chiếu riêng từng trường thông tin tên và địa chỉ của người bán, người mua:<br>\- **Người bán:** Đối chiếu tên người bán trên hóa đơn với tên doanh nghiệp tra cứu theo MST người bán; đối chiếu địa chỉ người bán trên hóa đơn với địa chỉ doanh nghiệp tra cứu theo MST người bán\.<br>\- **Người mua:** Đối chiếu tên người mua trên hóa đơn với tên đăng ký của tài khoản doanh nghiệp lưu trong CSDL; đối chiếu địa chỉ người mua trên hóa đơn với địa chỉ đăng ký của tài khoản doanh nghiệp lưu trong CSDL\.<br>Kết quả đối chiếu của từng trường thông tin được phân loại độc lập theo ngưỡng:<br>\- **Độ tương đồng ≥ 95%:** Hợp lệ, không phát sinh vi phạm\.<br>\- **Độ tương đồng \< 95%:** Vi phạm\.<br>Trường thông tin nào không đủ dữ liệu để đối chiếu thì bỏ qua đối chiếu trường đó; các trường còn đủ dữ liệu vẫn tiếp tục được kiểm tra\.<br>**Bước 6:** Đối với hóa đơn thông thường, nếu một hoặc nhiều nội dung kiểm tra không đủ dữ liệu kiểm chứng, hệ thống ghi nhận lý do cụ thể tương ứng với từng nội dung không thể kiểm tra và kết luận Cảnh báo theo nguyên tắc thiếu dữ liệu\. Hệ thống vẫn tiếp tục thực hiện các nội dung kiểm tra khác có đủ dữ liệu\. Nếu hóa đơn đồng thời có vi phạm và có nội dung thiếu dữ liệu, hệ thống lưu đầy đủ tất cả vi phạm đã phát hiện cùng từng lý do thiếu dữ liệu tương ứng; không loại bỏ vi phạm chỉ vì hóa đơn có thêm nội dung chưa đủ dữ liệu\.|
|**Luồng thay thế**|**AF\-01:** Xử lý hóa đơn MTT thiếu dữ liệu kiểm tra\. Khi hóa đơn được xác định là hóa đơn MTT, nếu thiếu chữ ký số thì hệ thống bỏ qua kiểm tra tính toàn vẹn dữ liệu và hiệu lực chứng thư số; nếu thiếu ngày ký thì bỏ qua kiểm tra signingTime; nếu thiếu thông tin người mua thì bỏ qua đối chiếu tên và địa chỉ người mua\. Việc thiếu các thông tin nêu trên không tự động làm kết quả tổng thể chuyển thành Cảnh báo\. Hệ thống tiếp tục thực hiện các kiểm tra độc lập còn đủ dữ liệu; nếu không phát hiện vi phạm thì hóa đơn được kết luận Hợp lệ, nếu phát hiện ít nhất một vi phạm thì kết quả tổng thể là Cảnh báo\.|
|**Luồng ngoại lệ**|Không có luồng ngoại lệ riêng được xác định trong BRD\-RISK\.|
|**Post\-conditions**|Kết quả từng nội dung kiểm tra, các vi phạm và lý do thiếu dữ liệu \(nếu có\) được ghi nhận để RISK\-FR\-007 tổng hợp\.|
|**Phản hồi hệ thống**|Kết quả từng nội dung kiểm tra; nội dung vi phạm; thông tin cảnh báo của hóa đơn gửi bảng tổng hợp không có XML; và lý do thiếu dữ liệu \(nếu có\)\.|
|**Quy tắc nghiệp vụ**|RISK\-BR\-001, RISK\-BR\-002, RISK\-BR\-003, RISK\-BR\-008, RISK\-BR\-010|
|**Tiêu chí chấp nhận \(AC\)**|**AC\-01:** Hóa đơn thuộc trường hợp phải có XML nhưng không có file thì ghi nhận “Thiếu file XML” và kết luận Cảnh báo; hóa đơn gửi bảng tổng hợp không có XML chỉ ghi nhận thông tin cảnh báo để hiển thị, không tự động làm kết quả tổng thể thành Cảnh báo chỉ vì thiếu XML\.<br>**AC\-02:** Khi có file XML, cây thẻ XML thiếu hoặc XML sai cú pháp thì ghi nhận một vi phạm độc lập, hiển thị “Lỗi XML”; cây thẻ XML đúng chuẩn thì tiếp tục các nội dung kiểm tra tiếp theo\.<br>**AC\-03:** Hệ thống tính mã băm SHA\-256 trên khối dữ liệu nội dung hóa đơn \(`<DLHDon>`\) và đối chiếu với giá trị trong thẻ `<DigestValue>`; nếu hai giá trị không khớp thì ghi nhận vi phạm với nội dung “Dữ liệu hóa đơn đã bị can thiệp, chỉnh sửa trái phép sau khi ký số”\.<br>**AC\-04:** Nếu validFrom ≤ signingTime ≤ validTo thì không ghi nhận vi phạm; nếu signingTime \< validFrom hoặc signingTime \> validTo thì ghi nhận vi phạm “Chữ ký số đã hết hiệu lực tại thời điểm ký”\.<br>**AC\-05:** Tên và địa chỉ người bán trên hóa đơn được đối chiếu với thông tin doanh nghiệp tra cứu theo MST người bán\.<br>**AC\-06:** Tên và địa chỉ người mua trên hóa đơn được đối chiếu với thông tin đăng ký của tài khoản doanh nghiệp lưu trong CSDL\.<br>**AC\-07:** Từng trường tên/địa chỉ được đánh giá độc lập: độ tương đồng ≥ 95% là hợp lệ; độ tương đồng \< 95% là vi phạm\.<br>**AC\-08:** Với hóa đơn MTT, thiếu chữ ký số, ngày ký, thông tin người mua thì bỏ qua các mục kiểm tra liên quan và không tính là thiếu dữ liệu \- thay đổi kết quả kiểm tra\.<br>**AC\-09:** Với hóa đơn thông thường không đủ dữ liệu kiểm chứng, ghi nhận lý do cụ thể cho từng nội dung thiếu dữ liệu, kết luận Cảnh báo và tiếp tục kiểm tra các nội dung khác có đủ dữ liệu\.|

#### RISK\-FR\-006: Kiểm tra ngày ký so với ngày lập hóa đơn

##### *Đặc tả chức năng*

|Thuộc tính|Mô tả chi tiết|
|---|---|
|**Mã chức năng**|RISK\-FR\-006 \(RISK\-UC\-001\)|
|**Tên chức năng**|Kiểm tra ngày ký so với ngày lập hóa đơn|
|**Mô tả ngắn**|Đối chiếu ngày ký và ngày lập hóa đơn; nếu không trùng khớp thì ghi nhận 01 vi phạm\.|
|**Trigger**|Hóa đơn mua vào đồng bộ thành công hoặc đến lịch kiểm tra định kỳ của hệ thống\.|
|**Pre\-conditions**|Hóa đơn mua vào đã đồng bộ về hệ thống\.|
|**Luồng chính**|**Bước 1:** Hệ thống lấy ngày ký và ngày lập hóa đơn\.<br>**Bước 2:** Nếu ngày ký trùng ngày lập, tiêu chí hợp lệ và không phát sinh cảnh báo\.<br>**Bước 3:** Nếu ngày ký khác ngày lập, hệ thống ghi nhận 01 vi phạm với nội dung chính xác “Ngày ký hóa đơn không trùng ngày lập”\.|
|**Luồng thay thế**|**AF\-01:** Hóa đơn MTT hoặc hóa đơn gửi BTH thiếu ngày ký: hệ thống bỏ qua việc đối chiếu ngày ký với ngày lập; không được ghi nhận là thiếu dữ liệu ảnh hưởng đến kết quả rủi ro tổng thể\.|
|**Luồng ngoại lệ**|**EX\-01:** Hóa đơn \(trừ MTT và gửi BTH\) thiếu dữ liệu ngày ký: ghi nhận là thiếu dữ liệu và kết luận cảnh báo\.|
|**Post\-conditions**|Kết quả đối chiếu ngày ký và ngày lập; vi phạm \(nếu có\) được ghi nhận để RISK\-FR\-007 tổng hợp\.|
|**Phản hồi hệ thống**|Kết quả đối chiếu; nội dung vi phạm “Ngày ký hóa đơn không trùng ngày lập” khi ngày ký khác ngày lập\.|
|**Quy tắc nghiệp vụ**|RISK\-BR\-001, RISK\-BR\-002, RISK\-BR\-003, RISK\-BR\-009, RISK\-BR\-010|
|**Tiêu chí chấp nhận \(AC\)**|**AC\-01:** Ngày ký trùng ngày lập thì không phát sinh cảnh báo theo tiêu chí này\.<br>**AC\-02:** Ngày ký khác ngày lập thì ghi nhận vi phạm với nội dung “Ngày ký hóa đơn không trùng ngày lập” và chuyển sang RISK\-FR\-007 để tổng hợp\.<br>**AC\-03:** Đối với hóa đơn thông thường \(không phải hóa đơn MTT và không gửi BTH\), khi thiếu ngày ký hoặc ngày lập để đối chiếu, hệ thống ghi nhận lý do thiếu dữ liệu tương ứng và tiếp tục các tiêu chí khác có đủ dữ liệu\.<br>**AC\-04:** Đối với hóa đơn MTT hoặc hóa đơn gửi BTH thiếu ngày ký, hệ thống bỏ qua đối chiếu ngày ký với ngày lập; việc thiếu ngày ký không tự động làm kết quả tổng thể chuyển thành Cảnh báo\.|

#### RISK\-FR\-007: Tổng hợp và lưu kết quả kiểm tra rủi ro

##### *Đặc tả chức năng*

|Thuộc tính|Mô tả chi tiết|
|---|---|
|**Mã chức năng**|RISK\-FR\-007 \(RISK\-UC\-001\)|
|**Tên chức năng**|Tổng hợp và lưu kết quả kiểm tra rủi ro|
|**Mô tả ngắn**|Tổng hợp vi phạm, thiếu dữ liệu và cảnh báo thông tin để xác định kết quả kiểm tra tổng thể của hóa đơn mua vào\.|
|**Trigger**|Hóa đơn mua vào đồng bộ thành công hoặc đến lịch kiểm tra định kỳ của hệ thống\.|
|**Pre\-conditions**|Hóa đơn mua vào đã đồng bộ về hệ thống\.|
|**Luồng chính**|**Bước 1:** Hệ thống tiếp nhận kết quả của năm nhóm tiêu chí đánh giá rủi ro RISK\-FR\-002 đến RISK\-FR\-006, gồm kết quả tiêu chí, danh sách vi phạm, lý do thiếu dữ liệu và nội dung cảnh báo\. Thông tin tra cứu từ RISK\-FR\-001 không thuộc dữ liệu đầu vào để tổng hợp kết quả rủi ro\.<br>**Bước 2:** Hệ thống tổng hợp toàn bộ vi phạm, lý do thiếu dữ liệu và cảnh báo của từng tiêu chí; không loại bỏ nội dung chi tiết khi một hóa đơn có đồng thời nhiều loại kết quả\.<br>**Bước 3:** Nếu có ít nhất một vi phạm, kết quả kiểm tra tổng thể là **Cảnh báo**\.<br>**Bước 4:** Nếu có thiếu dữ liệu bắt buộc ảnh hưởng đến khả năng kết luận theo RISK\-BR\-003, kết quả kiểm tra tổng thể là **Cảnh báo**\.<br>**Bước 5:** Chỉ khi không có vi phạm và không có thiếu dữ liệu ảnh hưởng đến kết luận theo RISK\-BR\-003, kết quả kiểm tra tổng thể là **Hợp lệ**\. Các cảnh báo thông tin không ảnh hưởng kết quả tổng thể không làm thay đổi kết quả này\.<br>**Bước 6:** Hệ thống lưu kết quả tổng thể, kết quả từng tiêu chí, danh sách vi phạm, lý do thiếu dữ liệu và nội dung cảnh báo thông tin vào CSDL\.|
|**Luồng thay thế**|**Không có**|
|**Luồng ngoại lệ**|**EX\-01:** Khi retry của một tiêu chí thất bại trước đó lấy được dữ liệu thành công, hệ thống cập nhật kết quả tiêu chí đó và thực hiện lại việc tổng hợp từ kết quả hiện tại của năm nhóm tiêu chí đánh giá rủi ro RISK\-FR\-002 đến RISK\-FR\-006; cập nhật kết quả tổng thể cùng chi tiết lưu trữ tương ứng\. |
|**Post\-conditions**|Kết quả tổng thể, kết quả từng tiêu chí, nội dung vi phạm và lý do thiếu dữ liệu được lưu trong CSDL\.|
|**Phản hồi hệ thống**|Kết quả kiểm tra tổng thể, kết quả từng tiêu chí, nội dung vi phạm và lý do thiếu dữ liệu \(nếu có\)\.|
|**Quy tắc nghiệp vụ**|RISK\-BR\-002, RISK\-BR\-003, RISK\-BR\-007, RISK\-BR\-009, RISK\-BR\-010|
|**Tiêu chí chấp nhận \(AC\)**|**AC\-01:** Có ít nhất một vi phạm thì kết quả tổng thể là Cảnh báo\.<br>**AC\-02:** Có thiếu dữ liệu bắt buộc ảnh hưởng đến khả năng kết luận theo RISK\-BR\-003 thì kết quả tổng thể là Cảnh báo\.<br>**AC\-04:** Không có vi phạm và không có thiếu dữ liệu ảnh hưởng đến kết luận thì kết quả tổng thể là Hợp lệ\.<br>**AC\-05:** Trường hợp hóa đơn gửi bảng tổng hợp không có XML không tự động làm kết quả tổng thể thành Cảnh báo chỉ vì thiếu XML\.<br>**AC\-08:** Khi retry thành công đối với một trong năm nhóm tiêu chí đánh giá rủi ro RISK\-FR\-002 đến RISK\-FR\-006, hệ thống cập nhật kết quả tiêu chí và đánh giá lại kết quả tổng thể từ kết quả hiện tại của năm nhóm\.<br>**AC\-09:** Đối với hóa đơn bán ra, RISK không thực hiện kiểm tra và không tạo kết quả kiểm tra rủi ro; tại cột “KQ kiểm tra”, INVOIC tiếp tục hiển thị giá trị “Hợp lệ”\.|



![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=ZjY3NDRkMWI4YjE4NDQ4NTQwZjgxNWUxMjQ1YjlkN2NfNGI2NDA2ZmMxYjY4YzlmYTM0YmUzNTgzYWZhNjkxZDdfSUQ6NzcyMTY1NzQ3Nzc2MjE5MTExOV8xNzk3ODkxOTc5OjE3OTc5NzgzNzlfVjM)

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=MzRjMDkwZGIyNjRmYjU0ZTA5ZDFkMDMwN2RlNzM5MGVfMTYxMDViYWJjZDkyNTZhNTU2MTg3MTZiNWVlNTdlNDZfSUQ6NzcyMTY2ODgxNTMzOTE3OTc4MF8xNzk3ODkxOTc5OjE3OTc5NzgzNzlfVjM)



|Trường/cột|Mô tả|Kiểu dữ liệu|Ghi chú|
|---|---|---|---|
|Kết quả kiểm tra|Kết quả trên một hóa đơn|Nhãn|Chỉ gồm **Cảnh báo** hoặc **Hợp lệ**|
|Cảnh báo<br>|Nội dung cảnh báo chi tiết của hóa đơn<br>|Văn bản/danh sách|Hiển thị tất cả nội dung cảnh báo đang có\.|

### 2\.2\. RISK\-UC\-002 – Tra cứu MST hoặc CCCD

#### RISK\-FR\-008: Tra cứu một mã hoặc nhiều mã

##### *Đặc tả chức năng*

|Thuộc tính|Mô tả chi tiết|
|---|---|
|**Mã chức năng**|RISK\-FR\-008 \(RISK\-UC\-002\)|
|**Tên chức năng**|Tra cứu một mã hoặc nhiều mã|
|**Mô tả ngắn**|Người dùng tra cứu một hoặc nhiều MST hoặc CMND/CCCD và xuất Excel kết quả tra cứu\.|
|**Trigger**|Người dùng mở Quản lý hóa đơn, chọn Kiểm tra tình trạng MST\.|
|**Pre\-conditions**|Người dùng đã đăng nhập mSMI\.|
|**Luồng chính**|**Bước 1:** Chọn Tra cứu theo Mã số thuế hoặc Tra cứu theo CMND/CCCD\.<br>**Bước 2:** Nhập một mã và chọn Tìm kiếm\.<br>**Bước 3:** Hệ thống hiển thị kết quả tra cứu của mã đó\.<br>**Bước 4:** Chọn Xuất kết quả tra cứu ra Excel\.<br>**Bước 5:** Hệ thống tải file Excel chứa toàn bộ các dòng kết quả đang hiển thị trên màn hình, giữ nguyên nội dung và thứ tự\.|
|**Luồng thay thế**|**AF\-01:** Tra cứu nhiều mã: người dùng Tra cứu nhiều MST hoặc Tra cứu nhiều XND/CCCD, chọn file tải lên, khai báo số thứ tự cột và dòng bắt đầu, sau đó chọn Lưu\. Hệ thống đọc dữ liệu trong phạm vi đã khai báo, bỏ qua dòng trống và loại bỏ mã trùng trước khi thực hiện tra cứu; sau đó hiển thị kết quả cho từng giá trị duy nhất còn lại\.<br>**AF\-02:** Từ danh sách hóa đơn, người dùng chọn Kiểm tra tình trạng DN để mở màn tình trạng của các MST người mua/người bán có trong danh sách đang hiển thị\.|
|**Luồng ngoại lệ**|**EX\-01:** File Excel tải lên không có dữ liệu hoặc phạm vi được chọn theo cột và dòng bắt đầu không có dữ liệu để tra cứu: hệ thống thông báo “Không tìm thấy dữ liệu”, không thực hiện tra cứu, không đóng form tải Excel lên và không xóa file đã chọn hoặc thông tin người dùng đã nhập\. Trường hợp file không có cột chứa mã MST/CMND/CCCD hoặc hệ thống không đọc được file, hiển thị thông báo lỗi tương ứng\.<br>**EX\-02:** Không có dòng kết quả để xuất: hệ thống thông báo “Không tìm thấy dữ liệu” và không tải file\.<br>**EX\-03:** Khi tra cứu một mã mà không tìm thấy thông tin trên nguồn tra cứu, hệ thống vẫn hiển thị dòng kết quả tương ứng và hiển thị “Không tìm thấy thông tin” tại cột “Tình trạng”\.<br>**EX\-04:** Khi tra cứu nhiều mã bằng Excel, lỗi kỹ thuật ở một số mã không làm dừng toàn bộ lượt tra cứu; hệ thống tiếp tục tra cứu các mã còn lại\. Với giá trị có dữ liệu nhưng không tìm thấy thông tin, kể cả giá trị không đúng định dạng MST/CCCD/CMND, hệ thống vẫn giữ dòng kết quả tương ứng và hiển thị “Không tìm thấy thông tin” tại cột “Tình trạng”\.|
|**Post\-conditions**<br>|Màn hình hiển thị kết quả của lần tra cứu vừa thực hiện\. Xuất Excel không làm thay đổi dữ liệu đã lưu\. Tra cứu không làm thay đổi kết quả kiểm tra rủi ro trên hóa đơn\.|
|**Phản hồi hệ thống**|Kết quả tra cứu được hiển thị trên màn hình\. Trường hợp mã không tìm thấy thông tin, hệ thống hiển thị “Không tìm thấy thông tin” tại cột “Tình trạng”\. Trường hợp lỗi kỹ thuật hoặc dịch vụ tra cứu không phản hồi, hệ thống hiển thị thông báo “Tra cứu thất bại, vui lòng thử lại”\.|
|**Quy tắc nghiệp vụ**|RISK\-BR\-011|
|**Tiêu chí chấp nhận \(AC\)**|**AC\-01:** Người dùng chọn tra cứu theo MST hoặc CMND/CCCD, nhập một mã hợp lệ và chọn Tìm kiếm thì hệ thống hiển thị kết quả tương ứng\.<br>**AC\-02:** Người dùng tra cứu nhiều mã bằng file Excel và khai báo đúng cột/dòng chứa dữ liệu thì hệ thống bỏ qua dòng trống, loại bỏ mã trùng trước khi tra cứu và trả kết quả cho từng giá trị duy nhất còn lại\.<br>**AC\-03:** File Excel tải lên không có dữ liệu hoặc phạm vi được chọn không có dữ liệu thì hệ thống thông báo “Không tìm thấy dữ liệu”, không thực hiện tra cứu, không đóng form tải Excel lên và không xóa file/thông tin người dùng đã nhập\.<br>**AC\-04:** Có ít nhất một dòng kết quả thì hệ thống xuất toàn bộ các dòng đang hiển thị, bao gồm cả dòng không tìm thấy thông tin, và giữ nguyên thứ tự\.<br>**AC\-05:** Khi tra cứu một hoặc nhiều mã, giá trị có dữ liệu nhưng không tìm thấy thông tin trên nguồn tra cứu, kể cả giá trị không đúng định dạng MST/CCCD/CMND, vẫn được giữ lại thành dòng kết quả và hiển thị “Không tìm thấy thông tin” tại cột “Tình trạng”\.<br>**AC\-06:** Tra cứu và xuất Excel không làm thay đổi kết quả kiểm tra rủi ro của hóa đơn\.|

##### Đặc tả giao diện

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=MWIxZTI1MzU1NDJiNzZkNTY2MWU1ZTU0ZDhlNDU3YWJfNTI5NTUwYTExYzk1OGI3ODUzODE1ZmVhNWUyZWMwMjVfSUQ6NzcxMjM4NjQ4NjkzNDYyMTk2Nl8xNzk3ODkxOTc5OjE3OTc5NzgzNzlfVjM)

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=YTNiNzk3ZGUyM2U2M2I2NmI1NzViYzJiNDY1MzhjYWRfOWI2NWZhNjhiNzczYTc2NjhmMGRlZWQ2YmRiMGNkZDFfSUQ6NzcxMjM4NjU0OTYwMTYxOTcxN18xNzk3ODkxOTc5OjE3OTc5NzgzNzlfVjM)

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=YTJhYWE0NTJhYTk3OTEyNjQ2YmE2YTFhZGI3MDQyYTJfN2U4OGQ1ZGNmNzBjODI4MjgxYTdhMGFhOWM1MmFmNjNfSUQ6NzcxMjM4NjU4OTc3NDU4MTUyMF8xNzk3ODkxOTc5OjE3OTc5NzgzNzlfVjM)

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=ZjQ4ODViNjc4ZGVhNDY1YWZiODdhOTA0MjNkMmY0ZDNfN2QwMDUyMmRhMDQxOWM1YmZjYmQ1Y2MyMjVhNmI2ZmVfSUQ6NzcxMjM4NjY4OTg4NDI3ODU0MF8xNzk3ODkxOTc5OjE3OTc5NzgzNzlfVjM)



![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=ODQ0ZDAyZTk4NzdiYzIxZTE4NmJlMTY2YWU4MDdiMjVfNzE5YWExNzAxNTcyZTJlYTIxYThkYjBlZDYxYjg2ZDhfSUQ6NzcxMjM4NjM1Mjg4ODY5NjU4Ml8xNzk3ODkxOTc5OjE3OTc5NzgzNzlfVjM)

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=NWY4MmNjMWQ2NjNmYTY1MDA5MWJiODZiZThkNWQzMjFfYTJhNmE0YThmZDYyYzM5NDE4MDlmMjYwZjg4ZTY3MTlfSUQ6NzcyMTY3NjI4NzY5MzE0NzkxMl8xNzk3ODkxOTc5OjE3OTc5NzgzNzlfVjM)

|Tên trường|Mô tả|Kiểu dữ liệu|Bắt buộc|Quy tắc/giá trị hợp lệ|
|---|---|---|---|---|
|Cách tra cứu|Hai cách, dùng một cách tại một thời điểm|Tab|Có<br>|Tra cứu theo Mã số thuế\. Tra cứu theo CMND/CCCD|
|Mã tra cứu|Một MST hoặc một CMND/CCCD|Textbox|Khi tra một mã||
|File Excel|File chứa nhiều mã|File|Khi tra nhiều mã|Excel có dữ liệu|
|Số thứ tự cột|Cột chứa mã trong file|Số|Khi tra nhiều mã|Cột có trong file|
|Bắt đầu từ dòng|Dòng đầu tiên chứa dữ liệu|Số|Khi tra nhiều mã|Dòng có trong file|
|Kết quả tra cứu|Dòng trả về sau Tìm kiếm hoặc sau Lưu|Bảng|Không|Có mã thì hiện tình trạng, MST, Cột tên, địa chỉ, CQT quản lý\.|

**Bảng kết quả trả về**

|Tên cột|Mô tả|
|---|---|
|Tình trạng|Tình trạng hoạt động của MST|
|Mã số thuế|MST|
|Tên tổ chức cá nhân|Tên tương ứng với MST|
|Địa chỉ|Địa chỉ đăng ký kinh doanh|
|CQT quản lý|CQT quản lý của MST|
|Chức năng|Xem các hóa đơn liên quan|

---

### 2\.3\. RISK\-UC\-003 – **Tiếp nhận sự kiện và kích hoạt kiểm tra rủi ro**

#### RISK\-FR\-009: Tiếp nhận sự kiện và kích hoạt kiểm tra rủi ro

##### *Đặc tả chức năng*

|Thuộc tính|Mô tả chi tiết|
|---|---|
|**Mã chức năng**|RISK\-FR\-009 \(RISK\-UC\-003\)|
|**Tên chức năng**|Tiếp nhận sự kiện và kích hoạt kiểm tra rủi ro|
|**Mô tả ngắn**|Tiếp nhận sự kiện thông báo hóa đơn được đồng bộ hoặc dữ liệu hóa đơn được cập nhật thành công, từ đó kích hoạt các tiêu chí kiểm tra rủi ro tương ứng\.|
|**Trigger**|SYNC phát sinh sự kiện thông báo hóa đơn được đồng bộ thành công hoặc dữ liệu hóa đơn được cập nhật thành công\.|
|**Pre\-conditions**|Hóa đơn đã được ghi nhận trong hệ thống và có thông tin để RISK xác định, truy xuất hóa đơn liên quan\.|
|**Luồng chính**<br>|**Bước 1:** RISK tiếp nhận sự kiện do SYNC gửi đến, bao gồm thông tin nhận diện hóa đơn và loại sự kiện\.<br>**Bước 2:** RISK kiểm tra sự kiện đã được tiếp nhận và xử lý trước đó hay chưa\. Nếu sự kiện đã được xử lý thì áp dụng Luồng ngoại lệ EX\-01\.<br>**Bước 3:** RISK truy xuất dữ liệu hóa đơn hiện tại\.<br>**Bước 4:** RISK xác định phạm vi xử lý căn cứ vào loại sự kiện và dữ liệu hóa đơn hiện tại\. Chỉ kích hoạt các tiêu chí kiểm tra rủi ro đối với hóa đơn mua vào\.<br>**Bước 5:** RISK kích hoạt RISK\-FR\-001 để tra cứu/cập nhật thông tin tình trạng MST phục vụ hiển thị và kích hoạt các nhóm tiêu chí đánh giá rủi ro RISK\-FR\-002 đến RISK\-FR\-006 tương ứng\. Đối với hóa đơn mới, thực hiện xử lý ban đầu; đối với hóa đơn được cập nhật, chỉ kích hoạt lại các chức năng/tiêu chí chịu ảnh hưởng bởi nội dung thay đổi\. Hóa đơn đang ở trạng thái “Ẩn cảnh báo” vẫn thuộc phạm vi kiểm tra hoặc kiểm tra lại theo các tiêu chí tương ứng\.<br>**Bước 6:** RISK ghi nhận thông tin tra cứu từ RISK\-FR\-001 để hiển thị; kết quả của các nhóm tiêu chí đánh giá rủi ro RISK\-FR\-002 đến RISK\-FR\-006 được chuyển sang RISK\-FR\-007 để tổng hợp, lưu kết quả kiểm tra rủi ro\. Trường hợp phát sinh cảnh báo mới hoặc cảnh báo thay đổi sau kiểm tra, trạng thái “Ẩn cảnh báo” của hóa đơn vẫn được giữ nguyên; kết quả kiểm tra không tự động làm bỏ trạng thái này\.<br>**Bước 7:** RISK ghi nhận trạng thái xử lý sự kiện\.|
|**Luồng thay thế**|Không có luồng thay thế\.|
|**Luồng ngoại lệ**|**EX\-01:** Sự kiện được gửi lặp: RISK nhận diện sự kiện đã được tiếp nhận và xử lý trước đó, không kích hoạt lượt kiểm tra mới và không tạo kết quả trùng\.<br>**EX\-02:** Dữ liệu hóa đơn cập nhật chưa đầy đủ: RISK ghi nhận lý do thiếu dữ liệu tương ứng, tiếp tục thực hiện các tiêu chí độc lập có đủ dữ liệu và xử lý kết quả theo RISK\-BR\-003\.|
|**Post\-conditions**|Trạng thái xử lý sự kiện được ghi nhận\. Kết quả các tiêu chí được cập nhật và kết quả tổng thể được tổng hợp, lưu theo RISK\-FR\-007\.|
|**Phản hồi hệ thống**|Trạng thái tiếp nhận và xử lý sự kiện; kết quả kiểm tra rủi ro của hóa đơn sau khi xử lý \(nếu có\)\.|
|**Quy tắc nghiệp vụ**|RISK\-BR\-001, RISK\-BR\-003, RISK\-BR\-010, RISK\-BR\-012\.|
|**Tiêu chí chấp nhận \(AC\)**|**AC\-01:** Khi SYNC thông báo hóa đơn mua vào được đồng bộ thành công, RISK tiếp nhận sự kiện và kích hoạt kiểm tra rủi ro cho hóa đơn tương ứng\. Đối với hóa đơn bán ra, RISK không kích hoạt kiểm tra rủi ro\.<br>**AC\-02:** Khi SYNC thông báo dữ liệu hóa đơn được cập nhật thành công, RISK xác định các tiêu chí chịu ảnh hưởng và chỉ kích hoạt lại các tiêu chí tương ứng\.<br>**AC\-03:** Kết quả kiểm tra hoặc kiểm tra lại được chuyển sang RISK\-FR\-007 để tổng hợp và lưu kết quả hiện tại\.<br>**AC\-04:** Sự kiện gửi lặp không tạo lượt kiểm tra hoặc kết quả trùng\.<br>**AC\-05:** Khi dữ liệu hóa đơn cập nhật chưa đầy đủ, RISK ghi nhận lý do thiếu dữ liệu và vẫn thực hiện các tiêu chí độc lập có đủ dữ liệu\.<br>**AC\-06:** Hóa đơn đang ở trạng thái “Ẩn cảnh báo” vẫn được RISK kiểm tra hoặc kiểm tra lại khi có sự kiện đồng bộ/cập nhật phù hợp\. Nếu phát sinh cảnh báo mới hoặc cảnh báo thay đổi, hóa đơn vẫn giữ trạng thái “Ẩn cảnh báo”; hệ thống không tự động bỏ trạng thái này\.|



---

## 3\. Yêu cầu phi chức năng

|Mã|Yêu cầu/ràng buộc|Phạm vi áp dụng|
|---|---|---|
|NFR\-01|Tra cứu 1 MST/CCCD trả kết quả trong ≤ 5 giây, không tính thời gian chờ cổng thuế\. Tra cứu nhiều mã xử lý theo từng mã, giãn nhịp giữa các yêu cầu, hiển thị tiến độ\.|RISK\-FR\-003|
|NFR\-02|Giới hạn xử lý hàng loạt: ẩn tối đa 100 hóa đơn/lần, xuất Excel tối đa 1000 dòng/file, file upload tra cứu tối đa 5 MB \(\.xlsx/\.xls\)\.|RISK\-FR\-003, RISK\-FR\-004|
|NFR\-03|Hỗ trợ Chrome và Firefox bản ổn định gần nhất\. Thông báo lỗi bằng tiếng Việt, nêu rõ nguyên nhân và cách xử lý\.|RISK\-FR\-003 đến RISK\-FR\-005|
|NFR\-04|Kiểm tra lặp hoặc retry không tạo bản ghi cảnh báo trùng\. Job bị gián đoạn chạy tiếp được, không bỏ sót hóa đơn chưa kiểm tra\.|RISK\-FR\-001, RISK\-FR\-002, RISK\-FR\-003, RISK\-FR\-005|

---

## 4\. Phụ lục

### 4\.1\. Bảng mã tthai của hóa đơn

|Mã|Nhãn|Bất thường \(RISK\-BR\-007\)|
|---|---|---|
|1|Hóa đơn mới|Không|
|2|Hóa đơn thay thế|Không|
|3|Hóa đơn điều chỉnh|Không|
|4|Hóa đơn đã bị thay thế|Có|
|5|Hóa đơn đã bị điều chỉnh|Có|
|6|Hóa đơn đã bị hủy|Có|

### 4\.2\. Bảng mã, nội dung và màu sắc hiển thị tình trạng người nộp thuế

|Mã|Nội dung tình trạng NNT|Màu sắc hiển thị|
|---|---|---|
|00|NNT đang hoạt động \(đã được cấp GCN ĐKT\)|Xanh lá|
|01|NNT ngừng hoạt động và đã đóng MST|Đỏ|
|02|NNT đã chuyển cơ quan thuế quản lý|Vàng|
|03|NNT ngừng hoạt động nhưng chưa hoàn thành thủ tục đóng MST|Đỏ|
|04|NNT đang hoạt động \(được cấp thông báo MST\)|Vàng|
|05|NNT tạm nghỉ kinh doanh có thời hạn|Cam|
|06|NNT không hoạt động tại địa chỉ đã đăng ký|Đỏ|
|07|NNT chờ làm thủ tục phá sản|Đỏ|
|09|NNT chờ xác minh tình trạng hoạt động tại địa chỉ đã đăng ký|Vàng|
|10|Mã số thuế chờ cập nhật thông tin số định danh cá nhân|Vàng|

Mã trạng thái MST chỉ dùng để xác định nội dung và màu sắc tương ứng; không hiển thị mã trên giao diện\.

### 4\.3\. Bảng nội dung chi tiết cảnh báo và vi phạm

|**Nhóm / Mã BR**|**Loại vi phạm**|**Nội dung cảnh báo**|
|---|---|---|
|RISK\-BR\-003|Thiếu file XML|"Thiếu file XML"|
|RISK\-BR\-003|Thiếu thông tin kiểm chứng|Lý do cụ thể tương ứng với tiêu chí không đủ dữ liệu|
|RISK\-BR\-005|`invoiceDate < establishedDate` \(Ngày lập hóa đơn trước ngày thành lập doanh nghiệp\)|"Hóa đơn lập trước ngày doanh nghiệp người bán được cấp phép thành lập"|
|RISK\-BR\-005|Ngày bắt đầu tạm ngừng kinh doanh \<= Ngày lập \<= Ngày kết thúc tạm ngừng kinh doanh|"Hóa đơn lập trong thời gian doanh nghiệp người bán đang đăng ký tạm ngừng kinh doanh"|
|RISK\-BR\-005|Có ngày đóng MST và ngày lập \> Ngày đóng MST\.|"Hóa đơn lập sau ngày người bán đã hoàn tất thủ tục đóng mã số thuế"|
|RISK\-BR\-006|MST thuộc danh sách 1\.500 doanh nghiệp rủi ro|"Doanh nghiệp thuộc danh mục rủi ro cao 1\.500 DN của Tổng cục Thuế"|
|RISK\-BR\-007|Hóa đơn đã bị thay thế, điều chỉnh hoặc hủy|Nhãn tthai theo bảng 8\.1 \(mã 04, 05, 06\)|
|RISK\-BR\-008|Cây thẻ XML bị thiếu hoặc sai định dạng cú pháp<br>|"Lỗi XML"|
|RISK\-BR\-008|Tính toán mã băm SHA\-256 trên khối dữ liệu nội dung hóa đơn \(\<DLHDon\>\) và giá trị trong thẻ `<DigestValue>` không khớp|"Dữ liệu hóa đơn đã bị can thiệp, chỉnh sửa trái phép sau khi ký số"|
|RISK\-BR\-008<br>|Trích xuất thời hạn hiệu lực của chứng thư số: `validFrom` và `validTo`: `signingTime > validTo` hoặc `signingTime < validFrom`|"Chữ ký số đã hết hiệu lực tại thời điểm ký"|
|RISK\-BR\-008|Độ tương đồng tên người bán trên hóa đơn với tên doanh nghiệp tra cứu theo MST người bán dưới 95%|“Sai tên đơn vị bán hàng”|
|RISK\-BR\-008|Độ tương đồng địa chỉ người bán trên hóa đơn với địa chỉ doanh nghiệp tra cứu theo MST người bán dưới 95% |“Sai địa chỉ đơn vị bán hàng”|
|RISK\-BR\-008|Độ tương đồng tên người mua trên hóa đơn với tên đăng ký của tài khoản doanh nghiệp trong CSDL dưới 95% |“Sai tên đơn vị mua hàng”|
|RISK\-BR\-008|Độ tương đồng địa chỉ người mua trên hóa đơn với địa chỉ đăng ký của tài khoản doanh nghiệp trong CSDL dưới 95% |“Sai địa chỉ đơn vị mua hàng”|
|RISK\-BR\-009|Ngày ký khác ngày lập hóa đơn|"Ngày ký hóa đơn không trùng ngày lập"|



