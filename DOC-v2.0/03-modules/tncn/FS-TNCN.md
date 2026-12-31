# FS \- TNCN

# FS\-TNCN

**FUNCTIONAL SPECIFICATION \(FS\)**

**Phân hệ Quản lý Chứng từ Khấu trừ Thuế Thu nhập Cá nhân \(TNCN\) – mSMI v2\.0**

|**XEM XÉT VÀ PHÊ DUYỆT**||
|---|---|
||**Tên và chức vụ**|
|Tạo bởi|BA|
|Xét duyệt bởi||

## Lịch sử thay đổi

|Phiên bản|Ngày|Mô tả thay đổi|Người thực hiện|Trạng thái|
|---|---|---|---|---|
|v0\.1|27/11/2026|Dựng FS phân hệ TNCN từ BRD\-TNCN|BA|Draft|\n|v0\.2|31/12/2026|Cập nhật đặc tả theo DOC\-04 đến DOC\-07; cập nhật căn cứ pháp lý mới nhất|BA|Draft|



---

## 1\. Tổng quan

### 1\.1\. Mục đích

Tài liệu đặc tả chi tiết hành vi chức năng, giao diện, luồng xử lý, quy tắc nghiệp vụ và tiêu chí chấp nhận \(AC\) của phân hệ **TNCN** trên hệ thống **mSMI v2\.0**, đáp ứng đầy đủ các yêu cầu trong **BRD\-TNCN**\. Tài liệu dùng làm cơ sở cho đội ngũ phát triển \(FE/BE\) và kiểm thử \(QA/QC\)\.

### 1\.2\. Phạm vi

Bao gồm 8 nhóm chức năng \(UC–FR\) theo BRD\-TNCN:

- **TNCN\-FR\-001:** Tra cứu và lọc danh sách chứng từ TNCN 

- **TNCN\-FR\-002:** Xem chi tiết chứng từ TNCN

- **TNCN\-FR\-003:** Xem XML chứng từ TNCN

- **TNCN\-FR\-004:** Tải XML/PDF chứng từ TNCN \(Đơn lẻ \& Hàng loạt\)

- **TNCN\-FR\-005:** In chứng từ TNCN \(Đơn lẻ \& Hàng loạt\)

- **TNCN\-FR\-006:** Quản lý file đính kèm

- **TNCN\-FR\-007:** Ghi chú nội bộ

- **TNCN\-FR\-008:** Yêu cầu đồng bộ chứng từ TNCN ngay

### 1\.3\. Tài liệu tham chiếu

|Tài liệu|Ghi chú|
|---|---|
|`BRD-TNCN.md` \(v0\.2\)|Tài liệu yêu cầu nghiệp vụ phân hệ TNCN|
|`DOC-04-business-rules.md`|Quy tắc nghiệp vụ phân hệ TNCN|
|`DOC-05-use-cases.md`|Đặc tả trường hợp sử dụng phân hệ TNCN|
|`DOC-06-srs.md`|Đặc tả yêu cầu phần mềm phân hệ TNCN|
|`DOC-07-acceptance-criteria.md`|Tiêu chí nghiệm thu phân hệ TNCN|
|`FS-INVOIC.md` \(v0\.1\)|Tài liệu tham chiếu chuẩn cấu trúc FS và quy tắc giao diện mSMI v2\.0|

### 1\.4\. Các từ viết tắt và thuật ngữ

|STT|Từ viết tắt|Tên đầy đủ|Ý nghĩa|
|---|---|---|---|
|1|FS|Functional Specification|Tài liệu đặc tả chức năng|
|2|BRD|Business Requirements Document|Tài liệu yêu cầu nghiệp vụ|
|3|UC|Use Case|Trường hợp sử dụng|
|4|FR|Functional Requirement|Yêu cầu chức năng|
|5|NFR|Non\-Functional Requirement|Yêu cầu phi chức năng|
|6|AC|Acceptance Criteria|Tiêu chí chấp nhận|
|7|EU|End User|Người dùng cuối \(kế toán, nhân sự thuế TNCN\)|
|8|TNCN|Thuế Thu nhập Cá nhân|Phân hệ Quản lý Chứng từ khấu trừ thuế TNCN|
|9|TAXACC|Tax Account Module|Phân hệ cung cấp thông tin tài khoản CQT và trạng thái kết nối CQT|\n|10|SYNC|Synchronization Module|Phân hệ thực hiện đồng bộ dữ liệu chứng từ và quản lý xử lý đồng bộ|
|11|CQT|Cơ quan Thuế|Cơ quan quản lý thuế \(Tổng cục Thuế\)|
|12|MST / CCCD|Mã số thuế / Căn cước công dân|Định danh người nộp thuế \(cá nhân bị khấu trừ\)|
|13|PDF đơn vị|PDF do đơn vị tải lên|Bản thể hiện chứng từ do đơn vị tự tải lên, ưu tiên hiển thị cao nhất|

---

## 2\. Yêu cầu chức năng

### TNCN\-FR\-001: Tra cứu và lọc danh sách chứng từ TNCN

#### *Đặc tả chức năng*

|Thuộc tính|Mô tả chi tiết|
|---|---|
|**Mã chức năng**|TNCN\-FR\-001 \(TNCN\-UC\-001\)|
|**Tên chức năng**|Tra cứu và lọc danh sách chứng từ TNCN|
|**Mô tả ngắn**|Cho phép EU tra cứu, lọc đa tiêu chí danh sách chứng từ khấu trừ thuế TNCN từ Kho chứng từ; hỗ trợ phân trang/lazy load, cấu hình cột, xem tổng tiền\.|
|**Trigger**|EU truy cập Quản lý hóa đơn → Chứng từ khấu trừ thuế TNCN\.|
|**Pre\-conditions**|1\. EU đã đăng nhập hệ thống và có quyền truy cập TNCN\.<br>2\. EU có ít nhất một tài khoản CQT được phân quyền\.|
|**Luồng chính**|- **Bước 1:** EU truy cập màn hình Chứng từ khấu trừ thuế TNCN\.<br>- **Bước 2:** Hệ thống hiển thị khu vực bộ lọc và danh sách chứng từ theo trạng thái khởi tạo của tài khoản mặc định\.<br>- **Bước 3:** EU chọn **Tài khoản thuế đang quản lý** và nhập/chọn các điều kiện tìm kiếm\.<br>- **Bước 4:** EU nhấn **Tìm kiếm**\.<br>- **Bước 5:** Hệ thống kiểm tra hợp lệ đầu vào \(Từ ngày $\le$ Đến ngày; tự động `trim` khoảng trắng đầu/cuối của MST/CCCD\)\.<br>- **Bước 6:** Hệ thống xóa trạng thái lựa chọn dòng cũ và tổng tiền đã tính trước đó\.<br>- **Bước 7:** Hệ thống truy vấn dữ liệu từ Kho chứng từ theo phân trang/lazy load và hiển thị bảng kết quả\.<br>- **Bước 8:** EU có thể nhấn **Xem tổng tiền** ở cuối danh sách để hệ thống tính và hiển thị tổng cộng 3 chỉ tiêu tiền theo bộ lọc hiện tại\.|
|**Luồng thay thế**|- **AF\-01 – Bỏ tìm kiếm:** EU nhấn **Bỏ tìm kiếm** $\rightarrow$ xóa toàn bộ điều kiện lọc về mặc định, làm mới lựa chọn dòng/tổng tiền và tải lại danh sách khởi tạo\.<br>- **AF\-02 – Tìm theo MST/CCCD:** Hệ thống thực hiện điều kiện tìm kiếm chứa \(`OR contains`\) đồng thời trên cả hai trường `mst_nnt` và `cccd`\.<br>- **AF\-03 – Cấu hình cột hiển thị:** EU chỉnh sửa ẩn/hiện, độ rộng, thứ tự cột; cấu hình lưu tại `localStorage` của trình duyệt\.
|**Luồng ngoại lệ**|- **EX\\-01 – Từ ngày \\> Đến ngày:** Hiển thị thông báo khoảng ngày không hợp lệ; không gọi API truy vấn\\.<br>- **EX\\-02 – Không có kết quả:** Hiển thị bảng trống kèm thông báo không tìm thấy dữ liệu phù hợp\\.<br>- **EX\\-03 – Lỗi truy vấn danh sách hoặc tổng tiền:** Hiển thị thông báo lỗi chung; giữ nguyên trạng thái an toàn, không cập nhật tổng tiền sai\\.|
|**Post\\-conditions**|Danh sách chứng từ được hiển thị theo điều kiện tìm kiếm/lọc hiện tại và quyền truy cập của EU; lựa chọn dòng và kết quả tổng tiền phản ánh lần tìm kiếm hiện tại. Khi EU yêu cầu xem tổng tiền, hệ thống hiển thị tổng của 3 chỉ tiêu tiền trên toàn bộ tập chứng từ thỏa điều kiện lọc, không chỉ dữ liệu ở trang hiện tại.|
|**Phản hồi hệ thống**|Bảng danh sách chứng từ theo điều kiện tìm kiếm/lọc, trạng thái rỗng hoặc thông báo lỗi tương ứng; khi yêu cầu xem tổng tiền, hiển thị tổng 3 chỉ tiêu tiền theo bộ lọc hiện tại.|
|**Quy tắc nghiệp vụ**|- **TNCN\\-BR\\-003:** Từ ngày không lớn hơn Đến ngày; tự động `trim` khoảng trắng đầu/cuối của MST/CCCD và tìm kiếm `OR contains` đồng thời trên `mst_nnt`, `cccd`; mỗi lần tìm kiếm mới phải đặt lại lựa chọn dòng và kết quả tổng tiền.<br>- **TNCN\\-BR\\-004:** Bộ lọc kết quả đồng bộ (`xml_done`, `xml_pending`, `pdf_done`, `detail_done`) chỉ phản ánh trạng thái tài sản kỹ thuật, không phải trạng thái pháp lý chứng từ. Trạng thái pháp lý hiển thị theo dữ liệu trạng thái của chứng từ, gồm Mới, Điều chỉnh, Thay thế, Bị điều chỉnh và Bị thay thế; không suy diễn từ trạng thái tài sản/kết quả đồng bộ.|
|**Tiêu chí chấp nhận \\(AC\\)**|- **AC\\-02:** Nhập MST/CCCD có khoảng trắng đầu/cuối $\\rightarrow$ tự động trim và tìm kiếm khớp cả trường `mst_nnt` lẫn `cccd`\\.<br>- **AC\\-03:** Từ ngày \\> Đến ngày $\\rightarrow$ báo lỗi, không gọi API\\.<br>- **AC\\-04:** Bấm Bỏ tìm kiếm $\\rightarrow$ bỏ chọn các dòng đã tích và ẩn/xóa kết quả tổng tiền cũ\\.<br>- **AC\\-05:** Bấm **Xem tổng tiền** $\\rightarrow$ hiển thị đúng tổng từng cột: Tổng thu nhập chịu thuế phải khấu trừ, Tổng thu nhập tính thuế, Số thuế thu nhập đã khấu trừ theo điều kiện lọc hiện tại\\.|

#### *Đặc tả giao diện – Bộ lọc*

|Tên trường|Mô tả|Kiểu dữ liệu|Độ dài|Bắt buộc|Giá trị hợp lệ|
|---|---|---|---|---|---|
|Tài khoản thuế đang quản lý|MST tài khoản CQT của đơn vị|Dropdown|–|X|Các tài khoản CQT được phân quyền|
|MST người nộp thuế|MST hoặc CCCD của cá nhân|string|14||Chuỗi số \(trim khoảng trắng, tìm contains trên `mst_nnt` và `cccd`\)|
|Tên người nộp thuế|Họ tên cá nhân bị khấu trừ|string|100<br>||Văn bản tự do|
|Trạng thái chứng từ|Trạng thái pháp lý chứng từ|Dropdown|–||\- Tất cả<br>\- Chứng từ mới<br>\- Chứng từ điều chỉnh<br>\- Chứng từ thay thế<br>\- Chứng từ bị điều chỉnh<br>\- Chứng từ bị thay thế|
|Ngày lập chứng từ|Khoảng ngày lập \(tương tự ngày lập hóa đơn\)|Date range|–||- Từ ngày $\le$ Đến ngày <br>- Hỗ trợ chọn nhanh mốc thời gian: Hôm nay; Tuần này; Tuần trước; Tháng này; Tháng trước; Quý này; Quý trước; Năm này; Năm trước; 6 tháng đầu năm; 6 tháng cuối năm; Tháng 1 đến Tháng 12; Quý I; Quý II; Quý III; Quý IV\.|
|Kết quả đồng bộ|Trạng thái tài sản kỹ thuật trong kho|Dropdown|–||\- Tất cả<br>\- Đã có XML \(`xml_done`\)<br>\- Chưa có XML \(`xml_pending`\)<br>\- Đã có PDF \(`pdf_done`\)<br>\- Đã có chi tiết \(`detail_done`\)|
|Số chứng từ|Số chứng từ khấu trừ|string|8||Ký tự số|
|Ký hiệu chứng từ|Ký hiệu mẫu/ký hiệu chứng từ|string|10||Chữ và số|

#### *Đặc tả giao diện – Cột danh sách \& Thanh tổng tiền*

|STT|Cột / Khu vực|Nội dung hiển thị|
|---|---|---|
|1|Checkbox chọn dòng|Cho phép chọn 1 hoặc nhiều chứng từ \(tối đa 100 dòng cho thao tác hàng loạt\)|
|2|MST người nộp thuế|MST hoặc CCCD của cá nhân|
|3|Mẫu số chứng từ|Ký hiệu mẫu số chứng từ khấu trừ|
|4|Ký hiệu|Ký hiệu chứng từ|
|5|Số chứng từ|Số chứng từ \+ nhãn trạng thái chứng từ \(hiển thị theo dữ liệu trạng thái pháp lý của chứng từ\)|
|6|Ngày lập|Ngày lập chứng từ \(`DD/MM/YYYY`\)|
|7|Ngày ký|Ngày ký số chứng từ \(`DD/MM/YYYY`\)|
|8|Thông tin người nộp thuế|Họ và tên cá nhân người nộp thuế|
|9|Tổng tiền thu nhập chịu thuế phải khấu trừ|Số tiền định dạng phân cách hàng nghìn|
|10|Tổng thu nhập tính thuế|Số tiền định dạng phân cách hàng nghìn|
|11|Số thuế thu nhập đã khấu trừ|Số tiền định dạng phân cách hàng nghìn|
|12|Tiền tệ|Đơn vị tiền tệ \(VD: VND\)|
|13|Kết quả đồng bộ|Biểu tượng/nhãn trạng thái dữ liệu đã có \(XML, PDF, Chi tiết\)|
|14|Ghi chú|Nội dung ghi chú nội bộ của chứng từ|
|15|Chức năng|Các nút thao tác nhanh trên dòng: **Xem**, **In**, **Khác** \(*Tải XML, Xem XML, Ghi chú*\)|
|–|**Dòng Xem tổng tiền \(Cuối bảng\)**|Hiển thị khi bấm nút **Xem tổng tiền**: tổng cộng 3 cột tiền \(9, 10, 11\) khớp đúng điều kiện lọc hiện tại|

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=Mzc1OWJhZTI4ZmI4MThmNjk1MjQ3YTVhMTUwYTA0YmJfNzcxMGUxNWM3NjdkYThiMGMxZDNhYWI3YWEzMjllNDhfSUQ6NzcxMjY5MTg3Njk4MTI0Nzc1MV8xNzk2MzU3NDY3OjE3OTY0NDM4NjdfVjM)

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=NzYzYmNhZjAxMGM5MGM5ZWU0MWZhZWEwODI0MGNlZGRfZjZjZWNiMzE3OWUwYTJkMmY4NTY2NzA3MGI4ZTcwYmFfSUQ6NzcxMjY5MTk0MDYyOTY3OTg4OV8xNzk2MzU3NDY3OjE3OTY0NDM4NjdfVjM)

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=YTFkYzE0YzdiN2EzNWFjNDI4ZGU5OTQ1OGE0YjU2OTFfNTU1NDRmMTVjYzlhYjRmODVmZmI0OTYwYWJiNzhkZmZfSUQ6NzcxMjY5MjgyODY2ODY5NDI3OF8xNzk2MzU3NDY3OjE3OTY0NDM4NjdfVjM)

---

### TNCN\-FR\-002: Xem chi tiết chứng từ TNCN

#### *Đặc tả chức năng*

|Thuộc tính|Mô tả chi tiết|
|---|---|
|**Mã chức năng**|TNCN\-FR\-002 \(TNCN\-UC\-002\)|
|**Tên chức năng**|Xem chi tiết chứng từ TNCN|
|**Mô tả ngắn**|Hiển thị nội dung bản thể hiện chứng từ theo thứ tự ưu tiên nguồn dữ liệu \(PDF đơn vị $\rightarrow$ PDF khác $\rightarrow$ HTML\), kèm cảnh báo \(nếu có\) và thanh công cụ thao tác hồ sơ chứng từ\.|
|**Trigger**|EU nhấn nút **Xem** tại một dòng trên danh sách chứng từ \(`TNCN-FR-001`\)\.|
|**Pre\-conditions**|Chứng từ tồn tại trong Kho chứng từ và EU có quyền truy cập\.|
|**Luồng chính**|- **Bước 1:** EU nhấn **Xem** tại một dòng chứng từ\.<br>- **Bước 2:** Hệ thống kiểm tra thông tin chi tiết của chứng từ; nếu chưa có đủ dữ liệu chi tiết thì TNCN gửi yêu cầu bổ sung dữ liệu sang SYNC; chỉ hiển thị đầy đủ chi tiết khi dữ liệu đã sẵn sàng\.<br>- **Bước 3:** Hệ thống mở cửa sổ xem chi tiết và hiển thị bản thể hiện chứng từ theo thứ tự ưu tiên \(PDF đơn vị $\rightarrow$ PDF khác $\rightarrow$ HTML\) kèm Thông tin đơn vị trả thu nhập, Thông tin người nộp thuế, Thông tin thuế TNCN\.<br>- **Bước 4:** EU xem nội dung và có thể sử dụng các nút chức năng trên màn chi tiết: Tải xuống, In, Update PDF của đơn vị, File đính kèm, Ghi chú\.|
|**Luồng thay thế**|- **AF\-01 – **Chuyển đổi chế độ xem / thao tác mở rộng: Từ cửa sổ chi tiết, EU gọi trực tiếp các chức năng Tải xuống \(`TNCN-FR-00`4\), In \(`TNCN-FR-00`5\), File đính kèm \(`TNCN-FR-00`6\), Ghi chú \(`TNCN-FR-00`7\)\.<br>- **AF\-02 – **Update PDF của đơn vị: EU chọn tệp PDF chứng từ từ thiết bị → Lưu → khi thành công, hệ thống hiển thị PDF nhà cung cấp thay cho mẫu in của thuế\.|
|**Luồng ngoại lệ**|- **EX\-01 – **Chưa có chi tiết chứng từ: hệ thống đồng bộ chi tiết trước khi mở màn hình xem\. Nếu đồng bộ lỗi → không mở màn hình, thông báo lỗi cho EU\.|
|**Post\-conditions**|Nội dung chứng từ hiển thị chính xác theo quy tắc ưu tiên; dữ liệu gốc trong kho không bị thay đổi khi chỉ xem\.|
|**Phản hồi hệ thống**|Cửa sổ xem chi tiết chứng từ \(iframe PDF hoặc khung HTML\), Thông tin chứng từ và thanh nút thao tác\.|
|**Quy tắc nghiệp vụ**|**TNCN\-BR\-005:** Thứ tự ưu tiên bản thể hiện: PDF đơn vị \(`has_pdf_don_vi`\) $\rightarrow$ PDF khác $\rightarrow$ HTML\. Việc ưu tiên hiển thị PDF đơn vị không xóa hay ghi đè tệp PDF gốc của CQT\.|
|**Tiêu chí chấp nhận \(AC\)**|- **AC\-01:** Hiển thị bản thể hiện chứng từ kèm Thông tin đơn vị trả thu nhập, Thông tin người nộp thuế, Thông tin thuế TNCN\.<br>- **AC\-02:** Chứng từ chưa có chi tiết → hệ thống đồng bộ chi tiết **trước**, sau đó mới mở màn hình xem; đồng bộ lỗi → không mở màn hình và có thông báo\.<br>- **AC\-0****3****:** Chứng từ có PDF đơn vị $\rightarrow$ mở chi tiết hiển thị ngay bản PDF đơn vị\.<br>- **AC\-04:** Chứng từ không có PDF đơn vị nhưng có PDF CQT/hệ thống $\rightarrow$ hiển thị bản PDF đó\.<br>- **AC\-05:** Chứng từ không có bất kỳ tệp PDF nào $\rightarrow$ hiển thị bản thể hiện HTML\.|

#### *Đặc tả giao diện *

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=MzFjNDdkYTgxYWQ0ZTM2YzE5ZWMxN2RkZTk4ZmU1NjZfNzljZjU0Mzk2ZWEyMWYzOWViZWE0N2E0MzUwNDJiMjNfSUQ6NzcxMjY5ODI4NzAxODU5NDA1M18xNzk2MzU3NDY3OjE3OTY0NDM4NjdfVjM)



---

### TNCN\-FR\-003: Xem XML chứng từ TNCN

#### *Đặc tả chức năng*

|Thuộc tính|Mô tả chi tiết|
|---|---|
|**Mã chức năng**|TNCN\-FR\-003|
|**Tên chức năng**|Xem XML chứng từ TNCN|
|**Mô tả ngắn**|Hiển thị nội dung tệp XML gốc của một chứng từ TNCN ở chế độ chỉ đọc trên tab trình duyệt mới; hỗ trợ gửi yêu cầu bổ sung XML sang SYNC khi kho chưa có sẵn\.|
|**Trigger**|EU chọn **Xem XML** tại menu chức năng của một chứng từ trên danh sách \(TNCN\-FR\-001\)\.|
|**Pre\-conditions**|Chứng từ tồn tại trong Kho chứng từ; EU có quyền thao tác\.|
|**Luồng chính**|- **Bước 1:** EU chọn **Xem XML** tại một dòng chứng từ\.<br>- **Bước 2:** TNCN kiểm tra và truy xuất tệp XML của chứng từ từ kho chứng từ\.<br>- **Bước 3:** Hệ thống nhận dữ liệu XML \(Blob\), tạo Object URL tạm và mở tab mới trên trình duyệt để hiển thị nội dung XML ở chế độ chỉ đọc\.|
|**Luồng thay thế**|**AF\-01 – **XML chưa có trong kho: gửi yêu cầu đồng bộ sang SYNC; Hiển thị thông báo đang xử lý yêu cầu; Hiển thị nội dung XML sau khi SYNC hoàn tất và dữ liệu đã sẵn sàng\.|
|**Luồng ngoại lệ**|**EX\-01 – XML không thể bổ sung **$\rightarrow$** **hiển thị thông báo và không mở màn hình XML\.<br>|
|**Post\-conditions**|Nội dung XML được hiển thị trên tab mới nếu sẵn sàng; không tự động tải tệp về ổ cứng nếu EU chỉ thao tác Xem\.|
|**Phản hồi hệ thống**|Tab trình duyệt mới hiển thị cấu trúc XML, hoặc thông báo lỗi\.|
|**Quy tắc nghiệp vụ**|- **TNCN\-BR\-001:** Bổ sung XML thiếu do SYNC xử lý\.<br>- **TNCN\-BR\-007:** Không tạo tệp giả định; tải từng phần chỉ xuất các dòng đã sẵn sàng\.|
|**Tiêu chí chấp nhận \(AC\)**|- **AC\-01:** Chứng từ đã có XML $\rightarrow$ bấm Xem XML mở tab mới hiển thị đúng nội dung XML, không tự động lưu tệp về máy\.<br>- **AC\-02:** Chứng từ chưa có XML $\rightarrow$ hệ thống gửi yêu cầu bổ sung sang SYNC và thông báo trạng thái xử lý; khi có XML thì xem được\.<br>- **AC\-03:** SYNC bổ sung thất bại hoặc timeout $\rightarrow$ báo lỗi rõ ràng, không tạo file giả\.|

#### *Đặc tả giao diện *

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=MWEzOGViNTc5YjY0Y2JiMjVjMmQwNjRmOWJlMjg4MmJfYTJkYjllOTEzMTUzMDAxMTcxZDYzNTkwNTEyYmYzMWVfSUQ6NzcxMjc0NTM2NjQ1Nzc0OTI1NF8xNzk2MzU3NDY3OjE3OTY0NDM4NjdfVjM)

### TNCN\-FR\-004: Tải XML/PDF \(Đơn lẻ \& Hàng loạt\)

#### *Đặc tả chức năng*

|Thuộc tính|Mô tả chi tiết|
|---|---|
|**Mã chức năng**|TNCN\-FR\-004|
|**Tên chức năng**|Tải XML/PDF \(Đơn lẻ \& Hàng loạt\)|
|**Mô tả ngắn**|Cho phép tải tệp XML hoặc PDF của 1 chứng từ \(tệp đơn lẻ\) hoặc nhiều chứng từ từ 2 đến 100 chứng từ \(tệp nén `.zip`\), kèm cửa sổ xử lý bổ sung dữ liệu thiếu qua SYNC\.|
|**Trigger**|EU chọn **Tải XML** / **Tải xuống** trên 1 chứng từ, hoặc tích chọn **Tải nhiều XML** / **Tải nhiều PDF **trên danh sách chứng từ\.|
|**Pre\-conditions**|EU đang ở màn hình danh sách \(TNCN\-FR\-001\) hoặc màn hình xem chi tiết \(TNCN\-FR\-002\)\.|
|**Luồng chính **<br>\(Tải hàng loạt\)|- **Bước 1:** EU chọn Tải nhiều XML hoặc Tải nhiều PDF\.<br>- **Bước 2:** EU tích chọn các chứng từ cần tải tối đa 100 chứng từ/lần<br>- **Bước 3:** EU nhấn **Tải hàng loạt**\.<br>- **Bước 4:** Hệ thống kiểm tra số lượng hợp lệ \($1 \le N \le 100$\) và phân nhóm các chứng từ theo trạng thái sẵn sàng \(nhánh XML kiểm tra trạng thái XML; nhánh PDF phân nhóm theo `assets.detail.done` / metadata PDF hiện có\)\.<br>- **Bước 5:** Hệ thống nén ZIP và tải về thiết bị ngay\. Tên tệp: TaiKhoanCQT\_TNCN\.|
|**Luồng thay thế**|- **AF\-01 – ****Tải đơn lẻ: **EU nhấn Tải xuống tại xem chi tiết chứng từ hoặc Tải XML/Tải PDF tại chứng từ cụ thể trong danh sách → hệ thống tải tệp của chứng từ đó dưới file zip có tên  TaiKhoanCQT\_KyHieuSoChungTu\.<br>- **AF\-02 – Có chứng từ thiếu dữ liệu \(XML/PDF\):** Hệ thống mở cửa sổ Danh sách chứng từ tải liệt kê từng dòng và trạng thái\. EU đồng bộ các dòng thiếu; trạng thái từng dòng được cập nhật\. EU nhấn Tải phần đã sẵn sàng; nếu còn dòng chưa xong, hệ thống hỏi xác nhận\. Phần tải được gồm các dòng đủ dữ liệu và các dòng thiếu đã đồng bộ thành công\.<br>- **AF\-03 – Dòng không tải được:** chứng từ không có tệp để nén vẫn được liệt kê trong file log `DanhSachChungTuChuaTaiDuoc.txt` đặt kèm trong gói ZIP chứa phần còn lại\.|
|**Luồng ngoại lệ**|- **EX\-01 – **Vượt 100 chứng từ: chặn và thông báo chỉ được tải tối đa 100 chứng từ/lần\.<br>- **EX\-02 – **Chưa chọn chứng từ: cảnh báo yêu cầu chọn ít nhất 1 chứng từ\.<br>- **EX\-03 – **Không còn dòng sẵn sàng: nếu sau xử lý không có dòng nào tải được, hệ thống không tạo ZIP dữ liệu; thông báo cho EU\.|
|**Post\-conditions**|Gói `.zip` được lưu về thiết bị người dùng \(khi Tải\)\.|
|**Phản hồi hệ thống**|Trình duyệt tải ZIP chứa tệp XML/PDF theo định dạng chọn và file log nếu thiếu\.|
|**Quy tắc nghiệp vụ**|- **TNCN\-BR\-001:** Bổ sung XML thiếu do SYNC xử lý\.<br>- **TNCN\-BR\-006:** Giới hạn chọn từ 1 đến 100 chứng từ/lần; nhánh PDF hàng loạt phân nhóm theo `assets.detail.done`\.<br>- **TNCN\-BR\-007:** Không tạo tệp giả định; tải từng phần chỉ xuất các dòng đã sẵn sàng\.|
|**Tiêu chí chấp nhận \(AC\)**|- **AC\-01:** Chọn 50 chứng từ đủ dữ liệu → tải ZIP trực tiếp, đúng 50 tệp cùng một loại xml hoặc pdf, đặt tên đúng quy chuẩn\.<br>- **AC\-02:** Chọn 101 chứng từ → bị chặn kèm thông báo\.<br>- **AC\-03:** Có chứng từ thiếu dữ liệu → mở cửa sổ Danh sách chứng từ tải; sau khi đồng bộ, bấm Tải phần đã sẵn sàng thì ZIP chứa các dòng đủ và các dòng đã đồng bộ thành công; còn dòng chưa xong thì có hộp thoại xác nhận\.<br>- **AC\-04:** Chứng từ không tải được vẫn có tên trong `DanhSachChungTuChuaTaiDuoc.txt` trong gói ZIP\.<br>- **AC\-05:** Chưa chọn chứng từ → cảnh báo\.<br>- **AC\-06:** Tải đơn lẻ → đúng tệp của chứng từ đó\.|

---

#### *Đặc tả giao diện *

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=MTMyMzI5MTgxNzY4MGE3MjAzYjhjZTNmNzdiNTI0MThfNTRjYjMzYWY5OTYyNDE0M2IwMTczMGNmMTIxNzcwOTJfSUQ6NzcxMjc0NjczNzA1NTY0OTU0NV8xNzk2MzU3NDY3OjE3OTY0NDM4NjdfVjM)

### TNCN\-FR\-005: In chứng từ TNCN \(Đơn lẻ \& Hàng loạt\)

#### *Đặc tả chức năng*

|Thuộc tính|Mô tả chi tiết|
|---|---|
|**Mã chức năng**|TNCN\-FR\-005 |
|**Tên chức năng**|In chứng từ TNCN \(Đơn lẻ \& Hàng loạt\)|
|**Mô tả ngắn**|Cho phép EU xem trước bản in và in 1 chứng từ hoặc in hàng loạt tối đa 100 chứng từ cùng lúc theo đúng thứ tự ưu tiên bản thể hiện \(PDF đơn vị $\rightarrow$ PDF khác $\rightarrow$ HTML\)\.|
|**Trigger**|EU nhấn nút **In** trên dòng danh sách, nút **In** trong cửa sổ xem chi tiết \(`TNCN-FR-002`\), hoặc chọn nhiều dòng trên danh sách và nhấn **In nhiều**\.|
|**Pre\-conditions**|EU đang ở màn hình danh sách hoặc chi tiết chứng từ và có quyền truy cập\.|
|**Luồng chính A – In 1 chứng từ**<br>|- **Bước 1:** EU nhấn **In** tại một chứng từ\.<br>- **Bước 2:** Hệ thống kiểm tra nguồn bản thể hiện theo thứ tự ưu tiên: **PDF đơn vị** \(`has_pdf_don_vi`\) $\rightarrow$ **PDF khác** $\rightarrow$ **HTML**\.<br>- **Bước 3:** Nếu thiếu dữ liệu chi tiết/bản thể hiện, hệ thống yêu cầu bổ sung dữ liệu trước\.<br>- **Bước 4:** Hệ thống mở tài liệu PDF hoặc trang HTML định dạng chuẩn in tại tab/cửa sổ mới \(hoặc khung xem trước bản in\) và kích hoạt hộp thoại in của trình duyệt \(`window.print()`\)\.<br>- **Bước 5:** EU thực hiện in ra máy in hoặc lưu thành tệp PDF\.|
|**Luồng chính B – In nhiều chứng từ \(1–100 chứng từ\)**<br>|- **Bước 1:** EU tích chọn chức năng In nhiều\.<br>- **Bước 2:** EU tích chọn các chứng từ trên danh sách và nhấn **In nhiều**\.<br>- **Bước 3:** Hệ thống kiểm tra số lượng chọn: tối thiểu **1** và tối đa **100 chứng từ/lần**\.<br>- **Bước 4:** Hệ thống kiểm tra tính sẵn sàng dữ liệu của từng chứng từ\. Nếu có chứng từ thiếu dữ liệu, chuyển sang nhánh **AF\-01**\.<br>- **Bước 5:** Hệ thống tổng hợp các bản thể hiện hợp lệ; ghép các bản thể hiện nối tiếp theo từng trang và mở tab xem trước bản in kèm hộp thoại in của trình duyệt\.|
|**Luồng thay thế**|**AF\-01 – Có chứng từ thiếu dữ liệu khi In nhiều:** Hệ thống thông báo danh sách chứng từ chưa đủ dữ liệu và cho phép EU chọn: \(1\) Gửi yêu cầu bổ sung dữ liệu qua SYNC hoặc \(2\) Xác nhận chỉ in các chứng từ đã sẵn sàng\.|
|**Luồng ngoại lệ**|- **EX\-01  – **Chưa chọn chứng từ: cảnh báo yêu cầu chọn ít nhất 1 chứng từ\.<br>- **EX\-02 – **Vượt 100 chứng từ: cảnh báo giới hạn số lượng mỗi lần in\.<br>- **EX\-03 – **Không có chứng từ nào đủ điều kiện in: Thông báo không có dữ liệu hợp lệ để in và dừng thao tác\.|
|**Post\-conditions**|Tài liệu in được kết xuất ra máy in/PDF; dữ liệu gốc trên hệ thống không thay đổi\.|
|**Phản hồi hệ thống**|Tab/cửa sổ xem trước bản in và hộp thoại in của trình duyệt, hoặc thông báo cảnh báo/lỗi\.|
|**Quy tắc nghiệp vụ**|- **TNCN\-BR\-005:** Áp dụng đúng thứ tự ưu tiên bản thể hiện \(PDF đơn vị $\rightarrow$ PDF khác $\rightarrow$ HTML\) cho cả in đơn lẻ và in nhiều\.<br>- **TNCN\-BR\-006:** Giới hạn chọn từ 1 đến 100 chứng từ/lần khi In nhiều\.<br>- **TNCN\-BR\-007:** Không in bản thể hiện giả định khi thiếu dữ liệu\.|
|**Tiêu chí chấp nhận \(AC\)**|- **AC\-01:** In 1 chứng từ có PDF đơn vị $\rightarrow$ mở bản in đúng là PDF đơn vị; không có PDF đơn vị thì dùng PDF khác hoặc HTML\.<br>- **AC\-02:** Chọn 20 chứng từ hợp lệ và nhấn **In nhiều** $\rightarrow$ mở bản xem trước gộp đủ 20 chứng từ, mỗi chứng từ bắt đầu trên một trang mới, không bị cắt ngang nội dung\.<br>- **AC\-03:** Chọn 0 chứng từ hoặc 101 chứng từ và nhấn **In nhiều** $\rightarrow$ báo lỗi giới hạn, không mở tab in\.<br>- **AC\-04:** In nhiều có dòng thiếu dữ liệu $\rightarrow$ hiển thị cảnh báo và cho phép EU chọn chỉ in phần đã sẵn sàng\.|

---

### TNCN\-FR\-006: Quản lý file đính kèm

#### *Đặc tả chức năng*

|Thuộc tính|Mô tả chi tiết|
|---|---|
|**Mã chức năng**|TNCN\-FR\-006 \(TNCN\-UC\-006\)|
|**Tên chức năng**|Đính kèm tài liệu chứng từ\.|
|**Mô tả ngắn**|Thêm, xem/tải, sửa, xóa tệp đính kèm của chứng từ\.|
|**Trigger**|EU chọn File đính kèm tại màn hình chi tiết\.|
|**Pre\-conditions**|EU đang ở TNCN\-FR\-002\.|
|**Luồng chính C **|- **Bước 1:** EU mở khu vực **File đính kèm** trong chi tiết chứng từ\.<br>- **Bước 2:** Hệ thống tải và hiển thị danh sách tệp đính kèm hiện có\.<br>- **Bước 3:** EU thực hiện một trong các thao tác:<br>\- **Thêm tệp:** Chọn tệp \($\le 5\text{ MB}$, định dạng hợp lệ, chặn tệp thực thi\), nhập mô tả \(tùy chọn\) và tải lên\.<br>\- **Sửa mô tả tệp:** Cập nhật nội dung mô tả của tệp đã tải lên\.<br>\- **Xem tệp:** Mở URL xem tệp từ dịch vụ hiển thị\.<br>\- **Xóa tệp:** Xác nhận xóa tệp khỏi chứng từ\.<br>- **Bước 4:** Sau khi thêm/sửa/xóa thành công, hệ thống nạp lại danh sách tệp đính kèm mới nhất\.|
|**Luồng thay thế**||
|**Luồng ngoại lệ**|- **EX\-01 – **Dung lượng file vượt 5 MB: từ chối, thông báo vượt dung lượng tối đa\.<br>- **EX\-02 – **File sai định dạng: từ chối, thông báo sai định dạng quy định\.<br>- **EX\-03 – **Vượt 10 tệp/hóa đơn: từ chối, thông báo đã đạt giới hạn\.|
|**Post\-conditions**|Tệp được lưu gắn với chứng từ khi thêm hoặc gỡ ra nếu xóa\.|
|**Phản hồi hệ thống**|Thông báo thao tác thành công, cập nhật danh sách chứng từ\.|
|**Quy tắc nghiệp vụ**|**TNCN\-BR\-008:** PDF đơn vị bắt buộc `.pdf` và $\le 5\text{ MB}$; tệp đính kèm hỗ trợ `PDF, PNG, JPG, DOCX, XLSX`, $\le 5\text{ MB}$/tệp, chặn mã độc/tệp thực thi\.|
|**Tiêu chí chấp nhận \(AC\)**|- **AC\-01:** Tải lên tệp `.pdf` dung lượng $3\text{ MB}$ làm PDF đơn vị $\rightarrow$ thành công, khung xem chi tiết chuyển sang hiển thị ngay tệp vừa tải lên\.<br>- **AC\-02:** Tải lên tệp `.docx` hoặc tệp `.pdf` dung lượng $6\text{ MB}$ làm PDF đơn vị $\rightarrow$ bị từ chối trước khi gửi lên server\.<br>- **AC\-03:** Thêm/sửa mô tả/xóa tệp đính kèm hợp lệ $\rightarrow$ danh sách tệp đính kèm cập nhật chính xác ngay sau thao tác\.<br>- **AC\-04:** Tải lên tệp `.exe` hoặc `.js` vào mục tệp đính kèm $\rightarrow$ bị hệ thống chặn và báo lỗi định dạng\.|

#### *Đặc tả giao diện – Hồ sơ đi kèm*

|Tên trường|Mô tả|Kiểu dữ liệu|Độ dài / Giới hạn|Bắt buộc|Giá trị hợp lệ|
|---|---|---|---|---|---|
|Tệp đính kèm|Hồ sơ liên quan đính kèm chứng từ|File|$\le 5\text{ MB}$/tệp|X|`.pdf, .png, .jpg.jpeg, .docx, .xlsx` \(chặn tệp thực thi\)|
|Mô tả tệp đính kèm|Diễn giải nội dung tệp đính kèm|string|Tối đa 255 ký tự|–|Văn bản tự do|

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=NGIwODMyMjI0ZDkzNmM2MWQ0NzJjMjFkMzc1ZDRmZDFfMzRiNTJmNDg3YmExZDRlNDRkMWZiZDY4ZTE0OTVhZWVfSUQ6NzcxMjczODEyNzM0OTE0MTI1NF8xNzk2MzU3NDY3OjE3OTY0NDM4NjdfVjM)

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=ZTk1ZmJhNDYzZDM2ZDY4MWM2YmFkMDRkMWM1Y2YzOGVfZGY2ZWFmMTI0ZmFjOTFjZGMxNWZmNmVhZDVkNDZlN2FfSUQ6NzcxMjczODE3OTg5MTA3Mjc4Nl8xNzk2MzU3NDY3OjE3OTY0NDM4NjdfVjM)



---

### TNCN\-FR\-007: Ghi chú nội bộ

#### *Đặc tả chức năng*

|Thuộc tính|Mô tả chi tiết|
|---|---|
|**Mã chức năng**|TNCN\-FR\-007 \(TNCN\-UC\-007\)|
|**Tên chức năng**|Ghi chú nội bộ chứng từ\.|
|**Mô tả ngắn**|Thêm, sửa, xóa ghi chú trên từng chứng từ\.|
|**Trigger**|EU nhấn Ghi chú tại danh sách chức năng bổ sung hoặc chi tiết chứng từ\.|
|**Pre\-conditions**|EU đang ở TNCN\-FR\-001 hoặc TNCN\-FR\-002\.|
|**Luồng chính **|- **Bước 1:** EU nhấn **Ghi chú** trên danh sách hoặc chi tiết chứng từ\.<br>- **Bước 2:** Hệ thống mở hộp thoại hiển thị nội dung ghi chú hiện tại \(nếu có\)\.<br>- **Bước 3:** EU nhập hoặc chỉnh sửa nội dung \(tối đa 500 ký tự\) và nhấn **Lưu**\.<br>- **Bước 4:** Hệ thống lưu ghi chú và cập nhật hiển thị tại cột Ghi chú trên danh sách\.|
|**Luồng thay thế**|- **AF\-01 – Xóa ghi chú:** EU xóa trắng nội dung trong ô ghi chú và nhấn **Lưu** $\rightarrow$ hệ thống gỡ bỏ ghi chú của chứng từ\.<br>- **AF\-02 – Hủy nhập:** EU nhấn Đóng/Hủy → không lưu, giữ nội dung cũ\.|
|**Luồng ngoại lệ**|**EX\-01 – Quá độ dài:** cảnh báo giới hạn ký tự, yêu cầu rút gọn trước khi lưu\.|
|**Post\-conditions**|Ghi chú mới nhất được lưu cho chứng từ\.|
|**Phản hồi hệ thống**|Thông báo lưu thành công; hiển thị nội dung ghi chú trên cột Ghi chú\.|
|**Quy tắc nghiệp vụ**|**TNCN\-BR\-010: **một ghi chú nội bộ trên mỗi hóa đơn; giới hạn tối đa 500 ký tự; xóa trắng và lưu để gỡ ghi chú\.|
|**Tiêu chí chấp nhận \(AC\)**|- **AC\-01:** Lưu ghi chú → biểu tượng đổi màu, nội dung xem lại đúng\.<br>- **AC\-02:** Nội dung vượt quá 500 ký tự → hệ thống không cho lưu và thông báo giới hạn\.<br>- **AC\-03:** Xóa trắng và Lưu → ghi chú bị gỡ, biểu tượng về trạng thái mặc định\.<br>- **AC\-04:** Đồng bộ lại hóa đơn không làm mất ghi chú\.|

#### *Đặc tả giao diện *

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=ZjIwZjViN2NkOWI4MTg3NWJmZjUzNjhjY2NkNDNlNWRfYjIzZTRmMzllNmYzZmQxM2I3YTIzZmMwNjI0ODBjZjZfSUQ6NzcxMjc0OTE4NDg3ODI2ODE3NF8xNzk2MzU3NDY3OjE3OTY0NDM4NjdfVjM)

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=MGQ4Nzg1YTRhZDhmYzFhMjAzN2UyYjE3MzQyZTEyOWJfMmNlN2Q2NzkzYTg5MjdlMmQ0MWE3Mzk3OGIxM2YwZTFfSUQ6NzcxMjc0OTE4NjIxODcyNTEyOV8xNzk2MzU3NDY3OjE3OTY0NDM4NjdfVjM)


---

### TNCN\-FR\-008: Yêu cầu đồng bộ chứng từ TNCN ngay

#### *Đặc tả chức năng*

|Thuộc tính|Mô tả chi tiết|
|---|---|
|**Mã chức năng**|TNCN\-FR\-008 \(TNCN\-UC\-008\)|
|**Tên chức năng**|Yêu cầu đồng bộ chứng từ TNCN ngay|
|**Mô tả ngắn**|Cho phép EU chọn tài khoản CQT và khoảng ngày để yêu cầu đồng bộ chứng từ TNCN ngay; TNCN kiểm tra điều kiện đầu vào và trạng thái kết nối tài khoản do TAXACC cung cấp trước khi gửi yêu cầu sang SYNC.|
|**Trigger**|EU chọn chức năng **Đồng bộ ngay** tại phân hệ TNCN.|
|**Pre\-conditions**|1. EU đã đăng nhập và có quyền truy cập phân hệ TNCN.<br>2. EU có ít nhất một tài khoản CQT được phân quyền và hiển thị trong danh sách lựa chọn.|
|**Luồng chính**|- **Bước 1:** EU mở chức năng **Đồng bộ ngay**.<br>- **Bước 2:** EU chọn tài khoản CQT và nhập Từ ngày, Đến ngày.<br>- **Bước 3:** TNCN kiểm tra Từ ngày không lớn hơn Đến ngày.<br>- **Bước 4:** TNCN kiểm tra trạng thái kết nối tài khoản dựa trên thông tin TAXACC cung cấp; chỉ tiếp tục khi tài khoản đáp ứng điều kiện kết nối.<br>- **Bước 5:** TNCN gửi yêu cầu sang SYNC, gồm tài khoản CQT và khoảng ngày đã chọn.<br>- **Bước 6:** TNCN tiếp nhận phản hồi từ SYNC và thông báo trạng thái tiếp nhận yêu cầu cho EU.|
|**Luồng thay thế**|Không có luồng thay thế do người dùng khởi tạo.|
|**Luồng ngoại lệ**|- **EX-01 – Khoảng ngày không hợp lệ:** Từ ngày lớn hơn Đến ngày; TNCN thông báo yêu cầu điều chỉnh và không gửi yêu cầu sang SYNC.<br>- **EX-02 – Tài khoản không đáp ứng điều kiện kết nối:** TNCN thông báo trạng thái kết nối không đáp ứng điều kiện và không gửi yêu cầu sang SYNC.<br>- **EX-03 – Không gửi/không tiếp nhận được phản hồi từ SYNC:** TNCN thông báo lỗi hoặc trạng thái không tiếp nhận; không thông báo yêu cầu đã tiếp nhận thành công khi chưa có phản hồi xác nhận.|
|**Post\-conditions**|Yêu cầu được gửi sang SYNC và trạng thái tiếp nhận được thông báo theo phản hồi thực tế; hoặc yêu cầu không được gửi khi điều kiện không hợp lệ.|
|**Phản hồi hệ thống**|Thông báo lỗi điều kiện hoặc trạng thái tiếp nhận yêu cầu theo phản hồi của SYNC.|
|**Quy tắc nghiệp vụ**|**TNCN-BR-009:** TNCN kiểm tra Từ ngày không lớn hơn Đến ngày và trạng thái kết nối tài khoản do TAXACC cung cấp; khi hợp lệ, gửi tài khoản CQT và khoảng ngày sang SYNC. Việc chia chunk, quản lý job và lịch sử đồng bộ thuộc SYNC.|
|**Tiêu chí chấp nhận (AC)**|- **AC-01:** Từ ngày lớn hơn Đến ngày → hiển thị thông báo khoảng ngày không hợp lệ và không gửi yêu cầu sang SYNC.<br>- **AC-02:** Tài khoản có trạng thái kết nối không đáp ứng điều kiện → hiển thị thông báo và không gửi yêu cầu sang SYNC.<br>- **AC-03:** Tài khoản và khoảng ngày hợp lệ → gửi đúng tài khoản và khoảng ngày sang SYNC, tiếp nhận phản hồi và thông báo trạng thái.<br>- **AC-04:** SYNC không phản hồi hoặc phản hồi lỗi → thông báo trạng thái lỗi/không tiếp nhận; không hiển thị thành công giả định.|


---

## 3\. Yêu cầu phi chức năng \(NFR\)

|Mã NFR|Nhóm chất lượng|Yêu cầu chi tiết|FR áp dụng|
|---|---|---|---|
|**NFR\-01**|**Hiệu năng**|Truy vấn tìm kiếm/lọc phản hồi nhanh trên tập dữ liệu chứng từ lớn thông qua phân trang/lazy load; đóng gói ZIP tải hàng loạt và kết xuất bản in nhiều ổn định với tối đa 100 chứng từ/lần\.|TNCN\-FR\-001, TNCN\-FR\-002, TNCN\-FR\-004, TNCN\-FR\-005|
|**NFR\-02**|**Tính toàn vẹn dữ liệu**|PDF đơn vị không được xóa hoặc ghi đè PDF gốc CQT; không tạo XML/PDF/bản thể hiện giả định khi dữ liệu chưa sẵn sàng; trạng thái từng dòng phản ánh kết quả xử lý thực tế\.|TNCN\-FR\-002, TNCN\-FR\-003, TNCN\-FR\-004, TNCN\-FR\-005|
|**NFR\-03**|**Tích hợp \\& Ranh giới**|TNCN gửi yêu cầu đồng bộ/bổ sung dữ liệu sang SYNC; TAXACC cung cấp thông tin tài khoản CQT và trạng thái kết nối. Việc chia chunk, quản lý job và lịch sử đồng bộ thuộc SYNC, không thuộc TNCN\.|TNCN\-FR\-002, TNCN\-FR\-003, TNCN\-FR\-004, TNCN\-FR\-005, TNCN\-FR\-008|
|**NFR\-04**|**Bảo mật \\& Phân quyền**|Người dùng chỉ truy cập chứng từ và tệp đính kèm thuộc phạm vi tài khoản CQT được phân quyền tại TNCN; phân quyền TNCN độc lập với TAXACC; kiểm soát định dạng, dung lượng và tệp thực thi khi tải lên\.|TNCN\-FR\-001 $\\rightarrow$ TNCN\-FR\-008|
|**NFR\-05**|**Tính khả dụng \\& Tương thích**|Hoạt động ổn định trên các trình duyệt phổ biến; thông báo rõ lỗi điều kiện tìm kiếm, lỗi truy xuất, lỗi tải/in, điều kiện kết nối tài khoản và trạng thái xử lý/tiếp nhận từ SYNC\.|TNCN\-FR\-001 $\\rightarrow$ TNCN\-FR\-008|
