# FS\-TAXACC

# SOFTWARE REQUIREMENTS SPECIFICATION – FUNCTIONAL SPEC \(FS\)

## Module TAXACC – Kết nối Cơ quan Thuế \(mSMI 2\.0\)

|**XEM XÉT VÀ PHÊ DUYỆT**|||
|---|---|---|
||**Tên và chức vụ**|**Ngày**|
|Tạo bởi|BA|23/11/2026|
|Xét duyệt bởi|||

**Lịch sử thay đổi**

|Phiên bản|Ngày|Mô tả thay đổi|Người thực hiện|Trạng thái|
|---|---|---|---|---|
|v0\.1|22/11/2026|Tạo mới FS module TAXACC từ BRD v0\.1|BA|Draft|

---

## 1\. Giới thiệu

### 1\.1\. Mục đích

Tài liệu mô tả chi tiết hành vi hệ thống, luồng xử lý, dữ liệu giao diện và tiêu chí chấp nhận của các yêu cầu chức năng thuộc module TAXACC – Kết nối Cơ quan Thuế\. Tài liệu được sử dụng làm căn cứ phát triển, kiểm thử và nghiệm thu\.

### 1\.2\. Phạm vi chức năng

|Mã UC|Use Case|Mã FR|Chức năng|
|---|---|---|---|
|TAXACC\-UC\-001|Quản lý danh sách tài khoản CQT|TAXACC\-FR\-001|Hiển thị danh sách tài khoản CQT|
|TAXACC\-UC\-002|Khai báo và cập nhật tài khoản CQT|TAXACC\-FR\-002|Thêm mới/Sửa tài khoản và cấu hình đồng bộ|
|TAXACC\-UC\-003|Kết nối lại tài khoản CQT|TAXACC\-FR\-003|Đăng nhập lại tài khoản CQT|
|TAXACC\-UC\-004|Ngắt kết nối tài khoản CQT|TAXACC\-FR\-004|Đăng xuất tài khoản CQT|
|TAXACC\-UC\-005|Cấu hình hiển thị tài khoản CQT|TAXACC\-FR\-005|Sắp xếp và ẩn/hiện tài khoản|
|TAXACC\-UC\-006|Theo dõi cảnh báo kết nối|TAXACC\-FR\-006|Hiển thị cảnh báo trạng thái kết nối và thông báo in\-app |
|TAXACC\-UC\-007|Đồng bộ hóa đơn tự động|TAXACC\-FR\-007|Thực hiện đồng bộ tự động|
|TAXACC\-UC\-008|Đồng bộ hóa đơn thủ công|TAXACC\-FR\-008|Thực hiện đồng bộ thủ công|
|TAXACC\-UC\-009|Theo dõi lịch sử đồng bộ|TAXACC\-FR\-009|Tra cứu lịch sử đồng bộ và xử lý lỗi|
|TAXACC\-UC\-010|Quản trị vận hành đồng bộ|TAXACC\-FR\-010|Quản trị cấu hình và hoạt động đồng bộ|

### 1\.3\. Tài liệu tham chiếu

|Tài liệu|Nội dung tham chiếu|
|---|---|
|`BRD`\-TAXACC|BRD module TAXACC: phạm vi, UC–FR, BR, phân quyền và các điểm mở|
|FE as\-is `frontend-mSMI-docs-as-is`|Các màn hình và hành vi hiện tại của tài khoản, đồng bộ, lịch sử và Administrator|
|HDSD mSMI v1|Hướng dẫn kết nối Cơ quan Thuế, đồng bộ và theo dõi lịch sử|
|GitHub DOC\-01…DOC\-07|Tài liệu tổng thể và các quy tắc liên quan của INVOIC|

### 1\.4\. Thuật ngữ và từ viết tắt

|Thuật ngữ|Giải thích|
|---|---|
|EU|Người dùng cuối của mSMI|
|CQT / TCT|Cơ quan Thuế / Tổng cục Thuế|
|Cổng HĐĐT|Cổng Hóa đơn điện tử Tổng cục Thuế|
|MST|Mã số thuế|
|TNCN|Thuế thu nhập cá nhân\. Chứng từ khấu trừ TNCN do TAXACC đồng bộ từ Cổng thuế điện tử `thuedientu.gdt.gov.vn`; module TNCN chỉ quản lý chứng từ |
|MTT / SCO|Hóa đơn khởi tạo từ máy tính tiền\. Là luồng đồng bộ và luồng lịch sử riêng \(Bán ra MTT, Mua vào MTT\), nhưng không có cờ/ngày bắt đầu riêng trên form tài khoản |
|Token|Phiên đăng nhập của tài khoản với Cổng HĐĐT\. Phiên với Cổng thuế điện tử cho luồng TNCN: xem OPEN\-14|
|Trigger|Một lần kích hoạt đồng bộ; có thể bao gồm nhiều chunk|
|Chunk|Khoảng ngày con được chia từ khoảng ngày đồng bộ tổng thể, tối đa 31 ngày lịch|
|`last_sync_date`|Mốc ngày đồng bộ tự động thành công liên tục gần nhất của giai đoạn tải danh sách, lưu riêng theo tài khoản và từng luồng đồng bộ \(bốn luồng hóa đơn và TNCN\) |
|Throttle|Cơ chế giới hạn tốc độ/tần suất gọi Cổng HĐĐT|
|Administrator|Nhóm chức năng quản trị hệ thống|
|Agent|Người dùng đại lý/kế toán dịch vụ, quản lý tài khoản thuộc phạm vi khách hàng được giao|
|Luồng đồng bộ|Năm luồng dùng cho đồng bộ, lịch sử và `last_sync_date`: Bán ra, Bán ra MTT, Mua vào, Mua vào MTT, TNCN |
|Nhóm cấu hình|5 nhóm: bán ra, bán ra MTT, mua vào, mua vào MTT và TNCN; mỗi nhóm một cờ và một ngày bắt đầu\. |

---

## 2\. Đặc tả chức năng chi tiết

### 2\.1\. TAXACC\-UC\-001 – Quản lý danh sách tài khoản CQT

#### TAXACC\-FR\-001: Hiển thị danh sách tài khoản CQT

##### Đặc tả chức năng

|Thuộc tính|Mô tả chi tiết|
|---|---|
|**Mã chức năng**|TAXACC\-FR\-001|
|**Tên chức năng**|Hiển thị danh sách tài khoản CQT|
|**Mô tả**|Hiển thị danh sách tài khoản Cổng HĐĐT thuộc phạm vi phân quyền của người dùng, trạng thái kết nối và cấu hình đồng bộ\. Tài khoản đã ẩn không xuất hiện trong danh sách thông thường\.|
|**Trigger**|Người dùng truy cập chức năng Kết nối cơ quan thuế → Danh sách tài khoản\.|
|**Vai trò**|Admin, Agent, Kế toán viên\.|
|**Tiền điều kiện**|Người dùng đã đăng nhập mSMI\.|
|**Luồng chính**|**Bước 1:** Người dùng mở màn hình Danh sách tài khoản CQT\.<br>**Bước 2:** Hệ thống lấy các tài khoản thuộc phạm vi người dùng được phép xem\.<br>**Bước 3:** Hệ thống loại khỏi danh sách thông thường các tài khoản có cấu hình ẩn\.<br>**Bước 4:** Hệ thống sắp xếp tài khoản theo thứ tự đã cấu hình\.<br>**Bước 5:** Hệ thống xác định trạng thái tài khoản theo TAXACC\-BR\-004\.<br>**Bước 6:** Hệ thống hiển thị danh sách và các thao tác người dùng được phép thực hiện\.|
|**Luồng thay thế**|**AF\-0****1****:** Admin/Agent chọn Cấu hình hiển thị → mở TAXACC\-UC\-005\.|
|**Luồng ngoại lệ**|**EX\-01:** Không tải được danh sách → hiển thị thông báo lỗi và cho phép tải lại\.<br>**EX\-02:** Không có tài khoản phù hợp → hiển thị trạng thái danh sách rỗng\.|
|**Hậu điều kiện**|Danh sách được hiển thị theo phạm vi phân quyền, cấu hình ẩn/hiện và thứ tự đã lưu\.|
|**Quy tắc nghiệp vụ**|TAXACC\-BR\-004<br>TAXACC\-BR\-005\.|
|**Tiêu chí chấp nhận**|**AC\-01:** Admin/Agent chỉ xem tài khoản trong phạm vi được quản lý; kế toán viên chỉ xem tài khoản được gán\.<br>**AC\-02:** Tài khoản ẩn không xuất hiện trong danh sách thông thường\.<br>**AC\-03:** Trạng thái được xác định theo thứ tự ưu tiên: Mật khẩu hết hạn → Đã kết nối → Chưa kết nối\.<br>**AC\-04:** Hệ thống không thực hiện kiểm tra phiên CQT theo thời gian thực chỉ để tải danh sách\.<br>**AC\-05:** Tài khoản ẩn vẫn thuộc phạm vi đồng bộ, tính bản quyền và cảnh báo kết nối\.|

##### Đặc tả giao diện

|Trường/cột|Mô tả|Kiểu dữ liệu|Ghi chú|
|---|---|---|---|
|Tài khoản \(MST\)|MST của tài khoản|String|Hiển thị MST tài khoản CQT|
|Tên|Tên tài khoản CQT|String|Hiển thị tên tài khoản CQT|
|Trạng thái|Trạng thái kết nối|Enum|Mật khẩu hết hạn / Đã kết nối / Chưa kết nối|
|Cảnh báo|Cảnh báo về trạng thái hệ thống|String||
|Thời gian cảnh báo|Thời gian xuất hiện cảnh báo|Datetime|`dd/MM/yyyy HH:mm:ss`|
|Đồng bộ bán ra|Trạng thái bật/tắt nhóm Bán ra |Boolean|Theo cấu hình tài khoản|
|Gần đây \- BR|Thời gian lần đồng bộ bán ra gần đây nhất|Datetime|`dd/MM/yyyy HH:mm:ss`|
|Tiếp theo \- BR|Thời gian lần đồng bộ bán ra tiếp theo|Datetime|`dd/MM/yyyy HH:mm:ss`|
|Đồng bộ bán ra MTT|Trạng thái bật/tắt nhóm Bán ra MTT|Boolean|Theo cấu hình tài khoản|
|Gần đây \- BR MTT|Thời gian lần đồng bộ bán ra MTT gần đây nhất|Datetime|`dd/MM/yyyy HH:mm:ss`|
|Tiếp theo \- BR MTT|Thời gian lần đồng bộ bán ra MTT tiếp theo|Datetime|`dd/MM/yyyy HH:mm:ss`|
|Đồng bộ mua vào|Trạng thái bật/tắt nhóm Mua vào |Boolean|Theo cấu hình tài khoản|
|Gần đây \- MV|Thời gian lần đồng bộ mua vào gần đây nhất|Datetime|`dd/MM/yyyy HH:mm:ss`|
|Tiếp theo \- MV|Thời gian lần đồng bộ mua vào tiếp theo|Datetime|`dd/MM/yyyy HH:mm:ss`|
|Đồng bộ mua vào MTT|Trạng thái bật/tắt nhóm Mua vào |Boolean|Theo cấu hình tài khoản|
|Gần đây \- MV MTT|Thời gian lần đồng bộ mua vào MTT gần đây nhất|Datetime|`dd/MM/yyyy HH:mm:ss`|
|Tiếp theo \- MV MTT|Thời gian lần đồng bộ mua vào MTT tiếp theo|Datetime|`dd/MM/yyyy HH:mm:ss`|
|Đồng bộ TNCN|Trạng thái bật/tắt luồng TNCN|Boolean|Theo cấu hình tài khoản|
|Thao tác|Các thao tác trên tài khoản|Action|Hiển thị theo quyền: Sửa, Đăng nhập lại, Đăng xuất CQT, Lịch sử|

---

### 2\.2\. TAXACC\-UC\-002 – Khai báo và cập nhật tài khoản CQT

#### TAXACC\-FR\-002: Thêm mới/Sửa tài khoản và cấu hình đồng bộ

##### Đặc tả chức năng

|Thuộc tính|Mô tả chi tiết|
|---|---|
|**Mã chức năng**|TAXACC\-FR\-002|
|**Tên chức năng**|Thêm mới/Sửa tài khoản và cấu hình đồng bộ|
|**Mô tả**|Cho phép Admin/Agent khai báo hoặc cập nhật thông tin tài khoản CQT và cấu hình 5 nhóm: bán ra, bán ra MTT, mua vào, mua vào MTT và TNCN\. Tài khoản không có cấu hình lịch đồng bộ\.|
|**Trigger**|Admin/Agent chọn Thêm hoặc Sửa tại màn hình Danh sách tài khoản\.|
|**Vai trò**|Admin, Agent thêm hoặc sửa tài khoản\.|
|**Tiền điều kiện**|Người dùng đã đăng nhập mSMI; có thông tin tài khoản Cổng HĐĐT\.|
|**Luồng chính**|**Bước 1:** Người dùng chọn Thêm hoặc Sửa\.<br>**Bước 2:** Hệ thống hiển thị form tương ứng\. Với thao tác Sửa, hệ thống nạp thông tin tài khoản và 5 nhóm cấu hình hiện tại\.<br>**Bước 3:** Người dùng nhập username, mật khẩu \(khi tạo mới hoặc cần đổi mật khẩu\), cấu hình cờ bật/tắt và ngày bắt đầu cho từng nhóm\.<br>**Bước 4:** Người dùng chọn Lưu\.<br>**Bước 5:** Hệ thống kiểm tra dữ liệu theo TAXACC\-BR\-001 và TAXACC\-BR\-002\. Nếu không hợp lệ, hệ thống hiển thị lỗi và không lưu\.<br>**Bước 6:** Hệ thống lưu thông tin tài khoản và cấu hình\.<br>**Bước 7:** Nếu tạo mới, đổi mật khẩu hoặc tài khoản chưa có token, hệ thống thực hiện đăng nhập Cổng HĐĐT theo TAXACC\-BR\-003 và chính sách TAXACC\-BR\-011\.<br>**Bước 8:** Hệ thống thông báo kết quả lưu/đăng nhập và cập nhật danh sách\.|
|**Luồng thay thế**|**AF\-01:** Người dùng đóng/hủy form trước khi lưu → hệ thống đóng form, không ghi nhận thay đổi\.<br>**AF\-02:** Người dùng sửa cấu hình nhưng không đổi mật khẩu và tài khoản đã có token → hệ thống chỉ cập nhật cấu hình, không thực hiện đăng nhập lại\.<br>**AF\-03:** Người dùng lùi ngày bắt đầu của một nhóm về trước ngày đã lưu → hệ thống ghi nhận cấu hình mới và tạo lượt đồng bộ bù cho phần dữ liệu thuộc khoảng ngày được bổ sung\.|
|**Luồng ngoại lệ**|**EX\-01:** Username rỗng hoặc chứa khoảng trắng → từ chối lưu\.<br>**EX\-02:** Bật một nhóm nhưng không nhập ngày bắt đầu tương ứng → từ chối lưu\.<br>**EX\-03:** Ngày bắt đầu TNCN lớn hơn ngày hiện tại → từ chối lưu\.<br>**EX\-04:** Khi sửa, ngày bắt đầu bán ra/mua vào/TNCN được chọn sau ngày đã lưu của chính nhóm đó → từ chối lưu\.<br>**EX\-05:** Hệ thống không xác nhận lưu thành công → hiển thị lỗi lưu tài khoản\.<br>**EX\-06:** Lưu tài khoản thành công nhưng đăng nhập Cổng HĐĐT thất bại → giữ tài khoản và cấu hình đã lưu; trạng thái Chưa kết nối; hiển thị lỗi và cho phép đăng nhập lại\.|
|**Hậu điều kiện**|Thông tin tài khoản và 5 nhóm cấu hình được lưu\. Việc lưu tài khoản không đồng nghĩa tài khoản đã kết nối thành công\.|
|**Quy tắc nghiệp vụ**|TAXACC\-BR\-001, TAXACC\-BR\-002, TAXACC\-BR\-003, TAXACC\-BR\-011, TAXACC\-BR\-012, TAXACC\-BR\-014\.|
|**Tiêu chí chấp nhận**|**AC\-01:** Username được cắt khoảng trắng đầu/cuối; username rỗng hoặc chứa khoảng trắng bị từ chối\.<br>**AC\-02:** Form có 5 nhóm: bán ra, bán ra MTT, mua vào, mua vào MTT và TNCN; mỗi nhóm một cờ và một ngày bắt đầu\.<br>**AC\-03:** Khi bật nhóm, ngày bắt đầu tương ứng là bắt buộc\.<br>**AC\-04:** Ngày bắt đầu không được lớn hơn ngày hiện tại\.<br>**AC\-05:** Khi sửa, ngày bắt đầu của từng nhóm chỉ được giữ nguyên hoặc lùi về trước ngày đã lưu; không được đẩy về sau\.<br>**AC\-06:** Form không có trường cấu hình lịch hoặc thời gian chạy đồng bộ\.<br>**AC\-07:** Tạo mới, đổi mật khẩu hoặc tài khoản chưa có token thì hệ thống thực hiện đăng nhập Cổng HĐĐT\.<br>**AC\-08:** Sửa cấu hình không đổi mật khẩu và tài khoản đã có token thì không phát sinh đăng nhập lại\.<br>**AC\-09:** Đăng nhập thất bại sau khi lưu không làm mất tài khoản/cấu hình đã lưu\.<br>**AC\-10:** Mật khẩu được mã hóa khi lưu, không trả về qua API và không ghi vào log\.|

##### Đặc tả giao diện

|Tên trường|Mô tả|Kiểu dữ liệu|Bắt buộc|Quy tắc/giá trị hợp lệ|
|---|---|---|---|---|
|Tài khoản|Username đăng nhập Cổng HĐĐT|String|Có|Cắt khoảng trắng đầu/cuối; không rỗng; không chứa khoảng trắng|
|Mật khẩu|Mật khẩu Cổng HĐĐT|Password|Khi tạo mới|Khi sửa chỉ nhập nếu cần cập nhật mật khẩu\.|
|Đồng bộ bán ra|Bật/tắt đồng bộ hóa đơn bán ra|Boolean|Không|Một cờ độc lập|
|Ngày bắt đầu bán ra|Ngày lập hóa đơn sớm nhất được đồng bộ|Date|Khi bật bán ra|Không lớn hơn ngày hiện tại; khi sửa chỉ giữ nguyên hoặc lùi ngày|
|Đồng bộ bán ra MTT|Bật/tắt đồng bộ hóa đơn bán ra MTT|Boolean|Không|Một cờ độc lập|
|Ngày bắt đầu bán ra MTT|Ngày lập hóa đơn sớm nhất được đồng bộ|Date|Khi bật bán ra|Không lớn hơn ngày hiện tại; khi sửa chỉ giữ nguyên hoặc lùi ngày|
|Đồng bộ mua vào|Bật/tắt đồng bộ hóa đơn mua vào|Boolean|Không|Một cờ độc lập|
|Ngày bắt đầu mua vào|Ngày lập hóa đơn sớm nhất được đồng bộ|Date|Khi bật mua vào|Không lớn hơn ngày hiện tại; khi sửa chỉ giữ nguyên hoặc lùi ngày|
|Đồng bộ mua vào MTT|Bật/tắt đồng bộ hóa đơn và mua vào MTT|Boolean|Không|Một cờ độc lập|
|Ngày bắt đầu mua vào MTT|Ngày lập hóa đơn sớm nhất được đồng bộ|Date|Khi bật mua vào|Không lớn hơn ngày hiện tại; khi sửa chỉ giữ nguyên hoặc lùi ngày|
|Đồng bộ TNCN|Bật/tắt đồng bộ chứng từ TNCN từ Cổng thuế điện tử|Boolean|Không|Một cờ độc lập|
|Ngày bắt đầu TNCN|Ngày chứng từ sớm nhất được đồng bộ|Date|Khi bật TNCN|Không lớn hơn ngày hiện tại; khi sửa chỉ giữ nguyên hoặc lùi ngày|

---

### 2\.3\. TAXACC\-UC\-003 – Kết nối lại tài khoản CQT

#### TAXACC\-FR\-003: Đăng nhập lại tài khoản CQT

##### Đặc tả chức năng

|Thuộc tính|Mô tả chi tiết|
|---|---|
|**Mã chức năng**|TAXACC\-FR\-003|
|**Tên chức năng**|Đăng nhập lại tài khoản CQT|
|**Mô tả**|Cho phép người dùng kết nối lại tài khoản CQT bằng mật khẩu đã lưu\. Admin/Agent có quyền nhập hoặc cập nhật mật khẩu mới\.|
|**Trigger**|Người dùng chọn Đăng nhập lại từ danh sách tài khoản hoặc từ cảnh báo kết nối\.|
|**Vai trò**|Admin, Agent, Kế toán viên\.|
|**Tiền điều kiện**|Tài khoản thuộc phạm vi người dùng được phép truy cập\.|
|**Luồng chính**|**Bước 1:** Người dùng chọn Đăng nhập lại\.<br>**Bước 2:** Hệ thống mở form đăng nhập, hiển thị username và không trả mật khẩu đã lưu về giao diện\.<br>**Bước 3:** Hệ thống sử dụng mật khẩu đã lưu để đăng nhập\. Admin/Agent có thể nhập mật khẩu mới nếu cần cập nhật; Kế toán viên không được cập nhật mật khẩu\.<br>**Bước 4:** Hệ thống thực hiện đăng nhập Cổng HĐĐT, bao gồm xử lý Captcha tự động ở phía server theo TAXACC\-BR\-011\.<br>**Bước 5:** Nếu đăng nhập thành công và có phiên hợp lệ, hệ thống cập nhật trạng thái tài khoản và làm mới danh sách/cảnh báo\.<br>**Bước 6:** Nếu đăng nhập thất bại, hệ thống ghi nhận lỗi đăng nhập và hiển thị thông báo phù hợp\.|
|**Luồng thay thế**|**AF\-01:** Người dùng đóng form trước khi xác nhận đăng nhập → không phát sinh yêu cầu đăng nhập\.<br>**AF\-02:** Tài khoản bật tự đăng nhập và phát sinh điều kiện cần kết nối lại → hệ thống áp dụng chính sách tự đăng nhập tại TAXACC\-BR\-011\.|
|**Luồng ngoại lệ**|**EX\-01:** Sai username/mật khẩu, mật khẩu hết hạn hoặc tài khoản bị CQT khóa → không tự động thử lại; hiển thị hướng xử lý tương ứng\.<br>**EX\-02:** Lỗi mạng, timeout, lỗi Cổng HĐĐT hoặc Captcha → xử lý thử lại theo bảng chính sách tại BRD mục 8\.2\.A\.<br>**EX\-03:** Đăng nhập thất bại → ghi nhận lỗi; danh sách và cảnh báo được làm mới\.|
|**Hậu điều kiện**|Thành công: tài khoản có phiên hợp lệ\. Thất bại: tài khoản chưa được kết nối; lỗi đăng nhập được ghi nhận\.|
|**Quy tắc nghiệp vụ**|TAXACC\-BR\-003, TAXACC\-BR\-004, TAXACC\-BR\-011, TAXACC\-BR\-012\.|
|**Tiêu chí chấp nhận**|**AC\-01:** Người dùng có quyền có thể yêu cầu đăng nhập lại bằng mật khẩu đã lưu\.<br>**AC\-02:** Kế toán viên không thể nhập/cập nhật mật khẩu mới\.<br>**AC\-0****3****:** Đăng nhập thành công chỉ được xác định khi có phiên hợp lệ\.<br>**AC\-0****4****:** Sai mật khẩu, mật khẩu hết hạn và tài khoản bị khóa không tự động thử lại\.<br>**AC\-0****5****:** Tự đăng nhập tối đa một lượt/ngày; mỗi lượt tối đa ba lần thử theo chính sách tại BRD mục 8\.2\.A\.<br>**AC\-0****6****:** EU không phải nhập Captcha; hệ thống tự xử lý Captcha phía server\.<br>**AC\-0****7****:** Đăng nhập thất bại phải được ghi nhận lỗi và cập nhật thông tin trạng thái liên quan\.|

##### Đặc tả giao diện

|Tên trường|Mô tả|Kiểu dữ liệu|Quy tắc|
|---|---|---|---|
|Tài khoản|Username đang kết nối|String|Chỉ đọc|
|Mật khẩu mới|Mật khẩu thay thế \(nếu cần\)|Password|Chỉ Admin/Agent được nhập; không hiển thị mật khẩu đã lưu|
|Thông báo lỗi|Nội dung lỗi đăng nhập|String|Hiển thị thông báo phù hợp với loại lỗi|

---

### 2\.4\. TAXACC\-UC\-004 – Ngắt kết nối tài khoản CQT

#### TAXACC\-FR\-004: Đăng xuất tài khoản CQT

##### Đặc tả chức năng

|Thuộc tính|Mô tả chi tiết|
|---|---|
|**Mã chức năng**|TAXACC\-FR\-004|
|**Tên chức năng**|Đăng xuất tài khoản CQT|
|**Mô tả**|Ngắt phiên kết nối giữa tài khoản với Cổng HĐĐT\. Thao tác không làm người dùng đăng xuất khỏi mSMI\.|
|**Trigger**|Admin/Agent chọn Đăng xuất CQT tại một tài khoản\.|
|**Vai trò**|Admin, Agent có quyền đăng xuất CQT\.|
|**Tiền điều kiện**|Tài khoản thuộc phạm vi quản lý của Admin/Agent\.|
|**Luồng chính**|**Bước 1:** Người dùng chọn Đăng xuất CQT\.<br>**Bước 2:** Hệ thống hiển thị hộp thoại xác nhận, nêu rõ thao tác sẽ ngắt phiên CQT và tắt tự đăng nhập cùng 5 cờ đồng bộ \(Bán ra, Bán ra MTT, Mua vào, Mua vào MTT, TNCN\) của tài khoản\.<br>**Bước 3:** Người dùng chọn Đồng ý\.<br>**Bước 4:** Hệ thống hủy phiên/token CQT, tắt `auto_login` và tắt các cờ đồng bộ bán ra, mua vào, TNCN\.<br>**Bước 5:** Hệ thống giữ nguyên dữ liệu đã đồng bộ và cấu hình thời gian Job của Administrator\.<br>**Bước 6:** Hệ thống thông báo kết quả và làm mới danh sách\.|
|**Luồng thay thế**|**AF\-01:** Người dùng chọn Hủy → đóng hộp thoại, không thay đổi tài khoản\.|
|**Luồng ngoại lệ**|**EX\-01:** Hệ thống không thể hủy phiên CQT → hiển thị lỗi; không thông báo đăng xuất thành công\.|
|**Hậu điều kiện**|Phiên CQT bị hủy; `auto_login` và 5 cờ đồng bộ của tài khoản bị tắt; dữ liệu đã đồng bộ được giữ nguyên\.|
|**Quy tắc nghiệp vụ**|TAXACC\-BR\-006\.|
|**Tiêu chí chấp nhận**|**AC\-01:** Chỉ Admin/Agent được thực hiện đăng xuất CQT\.<br>**AC\-02:** Phải xác nhận trước khi đăng xuất\.<br>**AC\-03:** Chọn Hủy không làm thay đổi dữ liệu\.<br>**AC\-04:** Đăng xuất CQT không làm mất phiên đăng nhập mSMI\.<br>**AC\-05:** Sau khi đăng xuất, `auto_login` và 5 cờ đồng bộ đều ở trạng thái tắt\.<br>**AC\-06:** Dữ liệu đã đồng bộ không bị xóa và bản quyền đã sử dụng không được hoàn lại\.<br>**AC\-07:** Cấu hình thời gian Job của Administrator không bị thay đổi\.<br>**AC\-08:** Muốn đồng bộ lại, Admin/Agent phải kết nối lại và bật các luồng có nhu cầu\.|

---

### 2\.5\. TAXACC\-UC\-005 – Cấu hình hiển thị tài khoản CQT

#### TAXACC\-FR\-005: Sắp xếp và ẩn/hiện tài khoản

##### Đặc tả chức năng

|Thuộc tính|Mô tả chi tiết|
|---|---|
|**Mã chức năng**|TAXACC\-FR\-005|
|**Tên chức năng**|Sắp xếp và ẩn/hiện tài khoản|
|**Mô tả**|Cho phép Admin/Agent thay đổi thứ tự hiển thị và trạng thái ẩn/hiện của các tài khoản CQT\. Ẩn tài khoản chỉ ảnh hưởng danh sách thông thường\.|
|**Trigger**|Admin/Agent chọn Cấu hình hiển thị tại màn hình Danh sách tài khoản\.|
|**Vai trò**|Admin, Agent có quyền cấu hình hiển thị\.|
|**Tiền điều kiện**|Có ít nhất một tài khoản trong phạm vi quản lý\.|
|**Luồng chính**|**Bước 1:** Hệ thống hiển thị danh sách tài khoản kèm số thứ tự và trạng thái hiển thị\.<br>**Bước 2:** Người dùng thay đổi số thứ tự và chọn ẩn/hiện từng tài khoản\.<br>**Bước 3:** Người dùng chọn Lưu\.<br>**Bước 4:** Hệ thống kiểm tra tất cả dòng đã có số thứ tự và còn ít nhất một tài khoản được hiển thị\.<br>**Bước 5:** Nếu có tài khoản được chọn ẩn, hệ thống hiển thị thông báo xác nhận, nêu rõ tài khoản vẫn có thể được đồng bộ, vẫn tính bản quyền và vẫn thuộc phạm vi cảnh báo\.<br>**Bước 6:** Người dùng xác nhận; hệ thống lưu cấu hình hiển thị\.<br>**Bước 7:** Hệ thống đóng cửa sổ cấu hình và làm mới danh sách\.|
|**Luồng thay thế**|**AF\-01:** Người dùng không xác nhận thao tác ẩn → quay lại màn hình cấu hình, không lưu thay đổi\.<br>**AF\-02:** Người dùng đóng cửa sổ trước khi lưu → không ghi nhận thay đổi\.|
|**Luồng ngoại lệ**|**EX\-01:** Có dòng chưa nhập số thứ tự → thông báo lỗi, không lưu\.<br>**EX\-02:** Người dùng ẩn toàn bộ tài khoản → thông báo lỗi, không lưu\.<br>**EX\-03:** Lưu cấu hình thất bại → thông báo lỗi; dữ liệu đã lưu trước đó được giữ nguyên\.|
|**Hậu điều kiện**|Thứ tự và trạng thái hiển thị tài khoản được cập nhật\. Việc ẩn không làm dừng đồng bộ, không loại tài khoản khỏi tính bản quyền hoặc cảnh báo\.|
|**Quy tắc nghiệp vụ**|TAXACC\-BR\-005\.|
|**Tiêu chí chấp nhận**|**AC\-01:** Chỉ Admin/Agent được cấu hình hiển thị\.<br>**AC\-02:** Không lưu nếu còn dòng thiếu số thứ tự\.<br>**AC\-03:** Không lưu nếu tất cả tài khoản đều bị ẩn\.<br>**AC\-04:** Thông báo xác nhận khi ẩn phải nêu rõ tài khoản vẫn đồng bộ, vẫn tính bản quyền và vẫn thuộc phạm vi cảnh báo\.<br>**AC\-05:** Sau khi lưu, danh sách thông thường phản ánh đúng thứ tự và trạng thái ẩn/hiện\.<br>**AC\-06:** Tài khoản ẩn vẫn được Job xem xét đồng bộ nếu đủ điều kiện\.<br>**AC\-07:** Tài khoản ẩn vẫn xuất hiện trong phạm vi cảnh báo kết nối\.|

##### Đặc tả giao diện

|Tên trường|Mô tả|Kiểu dữ liệu|Bắt buộc|Quy tắc|
|---|---|---|---|---|
|Tài khoản|Username/MST|String|Có|Chỉ đọc|
|Số thứ tự|Thứ tự hiển thị|Integer|Có|Phải có giá trị cho mọi dòng|
|Hiển thị|Trạng thái ẩn/hiện|Boolean|Có|Phải còn ít nhất một tài khoản hiển thị|

---

### 2\.6\. TAXACC\-UC\-006 – Theo dõi cảnh báo kết nối

#### TAXACC\-FR\-006: Hiển thị cảnh báo trạng thái kết nối

##### Đặc tả chức năng

|Thuộc tính|Mô tả chi tiết|
|---|---|
|**Mã chức năng**|TAXACC\-FR\-006|
|**Tên chức năng**|Hiển thị cảnh báo trạng thái kết nối|
|**Mô tả**|Hiển thị cảnh báo các tài khoản CQT không có token hoặc mật khẩu hết hạn\. Cảnh báo bao gồm cả tài khoản đang ẩn\.|
|**Trigger**|Người dùng truy cập Dashboard hoặc khu vực hiển thị cảnh báo kết nối\.|
|**Vai trò**|Admin, Agent, Kế toán viên theo phạm vi tài khoản được phép xem\.|
|**Tiền điều kiện**|Người dùng đã đăng nhập mSMI\.|
|**Luồng chính**|**Bước 1:** Hệ thống lấy thông tin tài khoản thuộc phạm vi cảnh báo của người dùng, bao gồm cả tài khoản ẩn\.<br>**Bước 2:** Hệ thống xác định trạng thái tài khoản theo TAXACC\-BR\-004\.<br>**Bước 3:** Hệ thống thống kê số tài khoản không có token và hiển thị cảnh báo\.<br>**Bước 4:** Nếu có tài khoản mật khẩu hết hạn, hệ thống hiển thị danh sách tài khoản cần xử lý và hướng dẫn\.<br>**Bước 5:** Người dùng thực hiện theo hướng dẫn và đăng nhập lại\.<br>**Bước 6:** Sau khi xử lý, hệ thống cập nhật lại danh sách cảnh báo\.|
|**Luồng thay thế**|**AF\-01:** Người dùng đóng danh sách tài khoản hết hạn → quay lại Dashboard; trạng thái cảnh báo vẫn được duy trì nếu điều kiện chưa được xử lý\.|
|**Luồng ngoại lệ**|**EX\-01:** Không có tài khoản CQT trong phạm vi → không hiển thị cảnh báo kết nối\.<br>**EX\-02:** Không tải được dữ liệu tài khoản → hiển thị thông báo lỗi\.|
|**Hậu điều kiện**|Người dùng nhận biết được tài khoản cần kết nối lại hoặc cập nhật mật khẩu\.|
|**Quy tắc nghiệp vụ**|TAXACC\-BR\-004, TAXACC\-BR\-005\.|
|**Tiêu chí chấp nhận**|**AC\-01:** Số lượng tài khoản mất kết nối bằng số tài khoản không có token trong phạm vi người dùng\.<br>**AC\-02:** Tài khoản mật khẩu hết hạn được hiển thị trong danh sách cảnh báo\.<br>**AC\-03:** Tài khoản ẩn vẫn thuộc phạm vi cảnh báo\.<br>**AC\-0****4****:** Đăng nhập thành công thì trạng thái cảnh báo được cập nhật theo thông tin tài khoản\.<br>**AC\-06:** Trạng thái cảnh báo được suy từ dữ liệu tài khoản, không phải kết quả kiểm tra phiên CQT thời gian thực\.|

---

### 2\.7\. TAXACC\-UC\-007 – Đồng bộ hóa đơn tự động

#### TAXACC\-FR\-007: Thực hiện đồng bộ tự động

##### Đặc tả chức năng

|Thuộc tính|Mô tả chi tiết|
|---|---|
|**Mã chức năng**|TAXACC\-FR\-007|
|**Tên chức năng**|Thực hiện đồng bộ tự động|
|**Mô tả**|Hệ thống tự động đồng bộ hóa đơn từ Cổng HĐĐT và chứng từ TNCN từ Cổng thuế điện tử theo cấu hình thời gian Job của Administrator và 5 nhóm cấu hình trên từng tài khoản \.|
|**Trigger**|Đến thời điểm chạy Job được cấu hình bởi Administrator\.|
|**Vai trò**|Hệ thống \(Job/Scheduler\)\.|
|**Tiền điều kiện**|Job không bị tắt khẩn cấp; tài khoản có phiên hợp lệ \(Cổng HĐĐT cho luồng hóa đơn; Cổng thuế điện tử cho luồng TNCN\); nhóm cấu hình tương ứng đang bật; tài khoản còn điều kiện bản quyền\.|
|**Luồng chính**|**Bước 1:** Đến thời gian Job, hệ thống khởi chạy tiến trình đồng bộ tự động\.<br>**Bước 2:** Hệ thống lấy các tài khoản đủ điều kiện, bao gồm cả tài khoản đang ẩn\.<br>**Bước 3:** Với từng tài khoản, hệ thống xác định các nhóm đang bật trong 5 nhóm Bán ra, Bán ra MTT, Mua vào, Mua vào MTT, TNCN và mở rộng thành luồng đồng bộ\.<br>**Bước 4:** Hệ thống xác định khoảng ngày đồng bộ của từng luồng\. Lần đầu lấy từ ngày bắt đầu đã cấu hình; các lần sau tiếp tục từ `last_sync_date` của giai đoạn tải danh sách thuộc đúng tài khoản/luồng, kết hợp cửa sổ quét lùi ngày\.<br>**Bước 5:** Hệ thống chia khoảng ngày thành các chunk liên tiếp, mỗi chunk tối đa 31 ngày lịch\.<br>**Bước 6:** Hệ thống đưa yêu cầu vào hàng đợi và điều phối theo thứ tự ưu tiên, khóa phiên và giới hạn đồng thời\.<br>**Bước 7:** Hệ thống thực hiện ba giai đoạn đồng bộ: tải danh sách/tiêu đề, tải chi tiết dòng hàng và tải XML\.<br>**Bước 8:** Hệ thống chống trùng, lưu dữ liệu, cập nhật trạng thái theo từng chunk/giai đoạn\.<br>**Bước 9:** Hệ thống cập nhật `last_sync_date` theo nguyên tắc chunk thành công liên tục; không nhảy qua chunk lỗi\.<br>**Bước 10:** Hệ thống ghi lịch sử theo trigger, luồng, chunk và giai đoạn tại TAXACC\-UC\-009\.|
|**Luồng thay thế**|**AF\-01:** Job gặp tài khoản đang có phiên đồng bộ khác → bỏ lượt tự động của tài khoản đó\.<br>**AF\-0****2****:** Tài khoản có bật tự đăng nhập nhưng phiên hết hạn → áp dụng chính sách đăng nhập lại; chỉ tiếp tục đồng bộ khi có phiên hợp lệ\.|
|**Luồng ngoại lệ**|**EX\-01:** Job bị Administrator tắt khẩn cấp → không lấy tài khoản vào lượt đồng bộ tự động\.<br>**EX\-02:** Tài khoản không có phiên hợp lệ và không thể đăng nhập lại → không tiếp tục đồng bộ; ghi nhận lỗi\.<br>**EX\-03:** Hết quota → dừng phần chưa tải, giữ dữ liệu đã tải và ghi nhận trạng thái tương ứng\.<br>**EX\-04:** CQT giới hạn truy cập \(`LIMIT`\) → áp dụng thời gian chờ theo phản hồi CQT hoặc cấu hình Administrator; không coi là hết quota\.<br>**EX\-05:** Lỗi kết nối/timeout/lỗi dữ liệu → thử lại theo TAXACC\-BR\-018 và bảng chính sách tại BRD mục 8\.2\.B\.<br>**EX\-06:** Một chunk lỗi → không làm hỏng hoặc xóa kết quả của các chunk khác; mốc `last_sync_date` không vượt qua khoảng lỗi\.<br>**EX\-07:** Nhóm TNCN không có phiên Cổng thuế điện tử hợp lệ → không đồng bộ luồng TNCN, ghi nhận lỗi, không ảnh hưởng các luồng hóa đơn\.|
|**Hậu điều kiện**|Dữ liệu được đồng bộ theo từng luồng và giai đoạn; lịch sử được ghi nhận; mốc đồng bộ tự động được cập nhật theo nguyên tắc thành công liên tục\.|
|**Quy tắc nghiệp vụ**|TAXACC\-BR\-002, TAXACC\-BR\-007, TAXACC\-BR\-008, TAXACC\-BR\-009, TAXACC\-BR\-010, TAXACC\-BR\-011, TAXACC\-BR\-013, TAXACC\-BR\-014, TAXACC\-BR\-015, TAXACC\-BR\-016, TAXACC\-BR\-017, TAXACC\-BR\-018\.|
|**Tiêu chí chấp nhận**|**AC\-01:** Thời gian chạy tự động lấy từ cấu hình Job của Administrator; không lấy lịch từ tài khoản CQT\.<br>**AC\-02:** Chỉ xử lý các luồng thuộc nhóm đang bật\.<br>**AC\-0****3****:** Tài khoản ẩn vẫn được đồng bộ nếu đủ điều kiện\.<br>**AC\-0****4****:** Lần tự động đầu tiên lấy từ ngày bắt đầu của đúng luồng; lần sau tiếp tục theo `last_sync_date` của đúng tài khoản/luồng/giai đoạn\.<br>**AC\-0****5****:** Đồng bộ tự động có cửa sổ quét lùi ngày\.<br>**AC\-0****6****:** Khoảng ngày dài hơn 31 ngày được chia thành các chunk liên tiếp, mỗi chunk tối đa 31 ngày lịch\.<br>**AC\-0****7****:** Mỗi tài khoản chỉ có tối đa một phiên đồng bộ đang chạy\.<br>**AC\-0****8****:** Thứ tự hàng đợi tuân thủ TAXACC\-BR\-013\.<br>**AC\-****09****:** Đồng bộ lặp lại không tạo hóa đơn trùng và không ghi đè dữ liệu kế toán người dùng đã nhập\.<br>**AC\-1****0****:** Hóa đơn và chứng từ TNCN tính vào hạn mức theo TAXACC\-BR\-017; mỗi hóa đơn chỉ tính một lần\.<br>**AC\-1****1****:** Lịch sử ghi nhận theo trigger, luồng, chunk và giai đoạn; không kết luận toàn trigger thành công chỉ vì một chunk thành công\.<br>**AC\-1****2****:** Đồng bộ thủ công không cập nhật `last_sync_date`\.|

---

### 2\.8\. TAXACC\-UC\-008 – Đồng bộ hóa đơn thủ công

#### TAXACC\-FR\-008: Thực hiện đồng bộ thủ công \("Đồng bộ hóa đơn ngay"\)

##### Đặc tả chức năng

|Thuộc tính|Mô tả chi tiết|
|---|---|
|**Mã chức năng**|TAXACC\-FR\-008|
|**Tên chức năng**|Thực hiện đồng bộ thủ công|
|**Mô tả**|Cho phép người dùng chủ động yêu cầu đồng bộ theo khoảng ngày một trong năm luồng: Bán ra, Bán ra MTT, Mua vào, Mua vào MTT hoặc TNCN\. Hệ thống chia khoảng ngày thành các chunk tối đa 31 ngày lịch, hiển thị tiến độ và kết quả xử lý\.|
|**Trigger**|Người dùng chọn Đồng bộ hóa đơn ngay tại danh sách hóa đơn, Bảng kê PMKT hoặc Tờ khai 01/GTGT theo vị trí nghiệp vụ đã thống nhất trong BRD\. Với TNCN, người dùng chọn đồng bộ tại màn hình Chứng từ TNCN\.|
|**Vai trò**|Admin, Agent, Kế toán viên trong phạm vi tài khoản được gán\.|
|**Tiền điều kiện**|Tài khoản thuộc phạm vi người dùng; tài khoản có phiên hợp lệ; nhóm cấu hình tương ứng đang bật\.|
|**Luồng chính**|**Bước 1:** Người dùng mở chức năng Đồng bộ hóa đơn ngay từ màn hình nghiệp vụ\.<br>**Bước 2:** Hệ thống hiển thị cửa sổ đồng bộ\. Người dùng chọn tài khoản, luồng đồng bộ \(Bán ra / Bán ra MTT / Mua vào / Mua vào MTT / TNCN\), khoảng ngày Từ ngày – Đến ngày và phạm vi xử lý \(Đồng bộ danh sách hóa đơn, chi tiết hóa đơn bị thiếu, XML bị thiếu\) \.<br>**Bước 3:** Người dùng xác nhận yêu cầu đồng bộ\.<br>**Bước 4:** Hệ thống kiểm tra tài khoản, quyền truy cập, trạng thái kết nối, cờ luồng và khoảng ngày theo TAXACC\-BR\-007\.<br>**Bước 5:** Hệ thống kiểm tra xung đột phiên đồng bộ\. Nếu tài khoản đang có phiên khác, hệ thống chặn yêu cầu và thông báo\.<br>**Bước 6:** Hệ thống tạo một trigger cho yêu cầu, chia khoảng ngày thành các chunk liên tiếp tối đa 31 ngày lịch\.<br>**Bước 7:** Hệ thống đưa yêu cầu vào hàng đợi theo thứ tự ưu tiên tại TAXACC\-BR\-013\.<br>**Bước 8:** Hệ thống thực hiện các giai đoạn đồng bộ danh sách/tiêu đề, chi tiết dòng hàng và XML theo yêu cầu\.<br>**Bước 9:** Hệ thống hiển thị tiến độ, trạng thái và kết quả theo từng chunk/giai đoạn\.<br>**Bước 10:** Khi kết thúc, hệ thống tổng hợp kết quả trigger, cập nhật dữ liệu liên quan và ghi lịch sử tại TAXACC\-UC\-009\.|
|**Luồng thay thế**|**AF\-0****1****:** Người dùng chọn đồng bộ chứng từ TNCN \(từ màn hình Chứng từ TNCN hoặc dialog đồng bộ\) → TAXACC xử lý như các luồng khác: kiểm tra, tạo trigger, chia chunk, xếp hàng, tải từ Cổng thuế điện tử, chuyển dữ liệu cho module TNCN và ghi lịch sử theo TAXACC\-BR\-016\.|
|**Luồng ngoại lệ**|**EX\-01:** Từ ngày lớn hơn Đến ngày → từ chối yêu cầu\.<br>**EX\-02:** Từ ngày nhỏ hơn ngày bắt đầu đã cấu hình của nhóm tương ứng → từ chối yêu cầu\.<br>**EX\-03:** Từ ngày hoặc Đến ngày là ngày tương lai → từ chối yêu cầu\.<br>**EX\-04:** Nhóm cấu hình tương ứng chưa được bật → từ chối yêu cầu và hướng dẫn bật cấu hình\.<br>**EX\-05:** Tài khoản chưa có phiên hợp lệ → từ chối yêu cầu và hướng dẫn đăng nhập lại\.<br>**EX\-06:** Tài khoản đang có phiên đồng bộ khác → chặn yêu cầu và thông báo\.<br>**EX\-07:** Khoảng ngày dài hơn 31 ngày → không từ chối; hệ thống tự chia thành nhiều chunk\.<br>**EX\-08:** CQT hết phiên giữa quá trình đồng bộ → dừng các bước phụ thuộc phiên, ghi nhận lỗi và áp dụng chính sách đăng nhập/thử lại tương ứng\.<br>**EX\-09:** Hết quota → dừng phần chưa tải, giữ phần đã tải và ghi nhận lỗi\.|
|**Hậu điều kiện**|Yêu cầu đồng bộ được ghi nhận thành một trigger; kết quả được lưu theo chunk/giai đoạn; dữ liệu hóa đơn được cập nhật theo quy tắc chống trùng\. Đồng bộ thủ công không cập nhật `last_sync_date`\.|
|**Quy tắc nghiệp vụ**|TAXACC\-BR\-002, TAXACC\-BR\-007, TAXACC\-BR\-008, TAXACC\-BR\-009, TAXACC\-BR\-010, TAXACC\-BR\-013, TAXACC\-BR\-016, TAXACC\-BR\-017, TAXACC\-BR\-018\.|
|**Tiêu chí chấp nhận**|**AC\-01:** Chức năng đồng bộ thủ công cho chọn nhiều trong năm luồng: Bán ra, Bán ra MTT, Mua vào, Mua vào MTT, TNCN\.<br>**AC\-02:** Đồng bộ TNCN do TAXACC thực hiện và ghi lịch sử; module TNCN không tự đồng bộ chứng từ\.<br>**AC\-03:** Không cho chọn ngày tương lai\.<br>**AC\-04:** Từ ngày không được trước ngày bắt đầu của đúng nhóm cấu hình \(MTT dùng ngày bắt đầu của nhóm Bán ra/Mua vào tương ứng\)\.<br>**AC\-05:** Từ ngày phải nhỏ hơn hoặc bằng Đến ngày\.<br>**AC\-06:** Khoảng ngày dài hơn 31 ngày vẫn được chấp nhận và tự chia chunk tối đa 31 ngày lịch; không cảnh báo chỉ vì vượt 30/31 ngày\.<br>**AC\-07:** Một yêu cầu đồng bộ thủ công tạo một trigger, dù trigger có nhiều chunk\.<br>**AC\-08:** Tài khoản đang có phiên đồng bộ khác thì yêu cầu thủ công bị chặn và thông báo\.<br>**AC\-09:** Tiến độ và kết quả được theo dõi ở cấp chunk/giai đoạn\.<br>**AC\-10:** Không hiển thị toàn trigger là thành công nếu vẫn có chunk/giai đoạn lỗi hoặc chưa hoàn tất\.<br>**AC\-11:** Đồng bộ thủ công không cập nhật `last_sync_date`\.<br>**AC\-12:** Đồng bộ lại không tạo hóa đơn trùng và không ghi đè dữ liệu kế toán người dùng đã nhập\.|

##### Đặc tả giao diện

|Tên trường|Mô tả|Kiểu dữ liệu|Bắt buộc|Quy tắc/giá trị hợp lệ|
|---|---|---|---|---|
|Tài khoản|Tài khoản CQT cần đồng bộ|Select|Có|Chỉ tài khoản trong phạm vi người dùng và có phiên hợp lệ|
|Luồng đồng bộ|Bán ra / Bán ra MTT / Mua vào / Mua vào MTT / TNCN|Multi\-select<br>|Có|Chọn nhiều luồng thuộc nhóm đang bật trên tài khoản|
|Từ ngày|Ngày bắt đầu khoảng đồng bộ|Date<br>|Có|Không trước ngày bắt đầu của nhóm cấu hình; không lớn hơn Đến ngày; không tương lai|
|Đến ngày|Ngày kết thúc khoảng đồng bộ|Date<br>|Có|Không trước Từ ngày; không tương lai|
|Phạm vi|Phạm vi thực hện đồng bộ hóa đơn|Select|Có|Chọn 1 trong 3 phạm vi: Danh sách hóa đơn, Chi tiết hóa đơn, XML\.|
|Kết quả|Kết quả xử lý|Status/Text|Có|Thành công, đang xử lý hoặc lỗi theo trạng thái thực tế|
|Lý do|Lý do xử lý nếu có lõi|Text|Không||

---

### 2\.9\. TAXACC\-UC\-009 – Theo dõi lịch sử đồng bộ

#### TAXACC\-FR\-009: Tra cứu lịch sử đồng bộ và xử lý lỗi

##### Đặc tả chức năng

|Thuộc tính|Mô tả chi tiết|
|---|---|
|**Mã chức năng**|TAXACC\-FR\-009|
|**Tên chức năng**|Tra cứu lịch sử đồng bộ và xử lý lỗi|
|**Mô tả**|Cho phép người dùng tra cứu lịch sử đồng bộ theo tài khoản, luồng dữ liệu, phương thức kích hoạt và khoảng thời gian; xem chi tiết trigger, chunk, giai đoạn và nguyên nhân lỗi\. Cho phép thử lại thủ công khi đủ điều kiện\.|
|**Trigger**|Người dùng truy cập Lịch sử đồng bộ\.|
|**Vai trò**|Admin, Agent, Kế toán viên trong phạm vi tài khoản được phép xem\.|
|**Tiền điều kiện**|Người dùng đã đăng nhập mSMI\.|
|**Luồng chính**|**Bước 1:** Người dùng mở màn hình Lịch sử đồng bộ\.<br>**Bước 2:** Người dùng chọn các bộ lọc: tài khoản, luồng dữ liệu \(Bán ra/Bán ra MTT/Mua vào/Mua vào MTT/TNCN\), phương thức \(tự động/thủ công\) và khoảng thời gian, chu kỳ\.<br>**Bước 3:** Hệ thống lấy và hiển thị danh sách lịch sử, gom theo trigger\.<br>**Bước 4:** Hệ thống hiển thị thông tin tổng quan của từng trigger, bao gồm thời điểm, luồng, phương thức, khoảng ngày và trạng thái tổng hợp\.<br>**Bước 5:** Người dùng chọn một trigger để xem chi tiết\.<br>**Bước 6:** Hệ thống hiển thị các chunk và giai đoạn xử lý, trạng thái, số lượng và nguyên nhân lỗi tương ứng\.<br>**Bước 7:** Nếu bản ghi lỗi đủ điều kiện thử lại, người dùng chọn Thử lại\.<br>**Bước 8:** Hệ thống tạo trigger mới cho yêu cầu thử lại và ghi nhận liên kết với lần xử lý trước\.|
|**Luồng thay thế**|**AF\-0****1****:** Người dùng thay đổi bộ lọc hoặc phân trang → hệ thống tải lại dữ liệu lịch sử, không phát sinh yêu cầu đồng bộ mới\.|
|**Luồng ngoại lệ**|**EX\-01:** Không có bản ghi phù hợp → hiển thị danh sách rỗng\.<br>**EX\-02:** Không tải được lịch sử → hiển thị lỗi và cho phép tải lại\.<br>**EX\-0****3****:** Lỗi không thuộc nhóm được phép thử lại hoặc đã hết quota → không cho phép thử lại; hiển thị nguyên nhân\.|
|**Hậu điều kiện**|Lịch sử được tra cứu; nếu người dùng thử lại, hệ thống tạo trigger mới và giữ lại lịch sử của trigger trước\.|
|**Quy tắc nghiệp vụ**|TAXACC\-BR\-008, TAXACC\-BR\-009, TAXACC\-BR\-013, TAXACC\-BR\-015, TAXACC\-BR\-016, TAXACC\-BR\-017, TAXACC\-BR\-018\.|
|**Tiêu chí chấp nhận**|**AC\-01:** Lịch sử có năm luồng: Bán ra, Bán ra MTT, Mua vào, Mua vào MTT, TNCN\.<br>**AC\-02:** Lịch sử phân biệt phương thức tự động và thủ công\.<br>**AC\-03:** Mỗi lần yêu cầu được ghi nhận thành một trigger; kết quả được thể hiện ở cấp chunk và giai đoạn\.<br>**AC\-04:** Không kết luận trigger thành công chỉ vì một chunk thành công\.<br>**AC\-05:** Bộ lọc gồm tài khoản, luồng dữ liệu, phương thức kích hoạt, khoảng thời gian và chu kỳ\.<br>**AC\-06:** Xem chi tiết trigger phải thể hiện các chunk/giai đoạn và nguyên nhân lỗi tương ứng\.<br>**AC\-07:** Đổi bộ lọc/phân trang không tạo yêu cầu đồng bộ mới\.<br>**AC\-08:** Sau tối đa ba lần thử tự động mà vẫn lỗi, người dùng có quyền phù hợp có thể Thử lại nếu loại lỗi cho phép; thao tác tạo trigger mới\.<br>**AC\-09:** `LIMIT` phải được phân biệt với `QUOTA_EXCEEDED`\.|

##### Đặc tả giao diện – Bộ lọc

|Tên trường|Mô tả|Kiểu dữ liệu|Bắt buộc|Giá trị hợp lệ|
|---|---|---|---|---|
|Tài khoản|Tài khoản CQT|Select|Có|Theo phạm vi phân quyền|
|Luồng dữ liệu|Loại dữ liệu đồng bộ|Select|Có|Bán ra / Bán ra MTT / Mua vào / Mua vào MTT / TNCN|
|Phương thức|Kiểu kích hoạt|Select|Không|Tự động / Thủ công|
|Từ ngày|Ngày bắt đầu tra cứu|Date|Không|Không lớn hơn Đến ngày|
|Đến ngày|Ngày kết thúc tra cứu|Date|Không|Không nhỏ hơn Từ ngày|
|Chu kỳ|Chu kỳ đồng bộ tự động được cài đặt|Select|Không|Ngày/ Tháng/ Năm|

##### Thông tin lịch sử và chi tiết

|Nhóm thông tin|Trường dữ liệu|Mô tả|
|---|---|---|
|Trigger|Thời điểm|Thời điểm yêu cầu đồng bộ được tạo|
|Trigger|Phương thức|Tự động / Thủ công|
|Trigger|Chu kỳ|Ngày/ Tháng/ Năm/\- \(với đồng bộ thủ công\)|
|Trigger|Khoảng ngày yêu cầu|Từ ngày – Đến ngày của yêu cầu tổng thể|
|Trigger|Trạng thái tổng hợp|Số lượng thành công, có lỗi, đang tải\.|
|Trigger|Tổng kết|Tổng số hóa đơn, tổng hóa đơn tải thành công, hóa đơn mới\.|
|Chunk|Khoảng ngày chunk|Khoảng ngày con, tối đa 31 ngày lịch|
|Chunk/giai đoạn|Giai đoạn|Danh sách/tiêu đề, chi tiết dòng hàng, XML|
|Chunk/giai đoạn|Trạng thái|Trạng thái xử lý thực tế|
|Chunk/giai đoạn|Nguyên nhân lỗi|Mã lỗi và thông tin lỗi có thể hiển thị cho người dùng|
|Chunk/giai đoạn|Kết quả/số lượng|Số lượng xử lý theo dữ liệu hệ thống cung cấp|

##### Xử lý lỗi và thử lại

|Nhóm lỗi|Hành vi hệ thống|Khả năng thử lại|
|---|---|---|
|Lỗi tạm thời, timeout, 5xx|Ghi nhận lỗi; tự động quét lại tối đa 3 lần, mỗi lần cách 5 phút|Có; sau khi hết lượt tự động có thể thử lại thủ công nếu đủ quyền|
|CQT trả sai loại dữ liệu|Xử lý như lỗi tạm thời theo chính sách retry|Có điều kiện|
|Token hết hạn|Chỉ tiếp tục sau khi có phiên hợp lệ; nếu bật tự đăng nhập thì thực hiện đăng nhập theo chính sách|Sau khi có phiên hợp lệ|
|CQT giới hạn truy cập \(`LIMIT`\)|Chờ theo thời gian CQT trả về; nếu không có thì dùng tham số Administrator|Có điều kiện|
|Hết quota \(`QUOTA_EXCEEDED`\)|Dừng phần chưa tải, giữ dữ liệu đã tải|Không thử lại tự động; tiếp tục ở lượt kế tiếp sau khi có thêm hạn mức|
|Lỗi nội bộ xử lý/lưu dữ liệu|Ghi log và hiển thị lỗi|Không tự động; cho phép thử lại thủ công nếu đủ điều kiện|

---

### 2\.10\. TAXACC\-UC\-010 – Quản trị vận hành đồng bộ

#### TAXACC\-FR\-010: Quản trị cấu hình và hoạt động đồng bộ

##### Đặc tả chức năng

|Thuộc tính|Mô tả chi tiết|
|---|---|
|**Mã chức năng**|TAXACC\-FR\-010|
|**Tên chức năng**|Quản trị cấu hình và hoạt động đồng bộ|
|**Mô tả**|Cho phép Admin giám sát hoạt động đồng bộ toàn hệ thống, quản lý cấu hình thời gian Job và các tham số vận hành liên quan\.|
|**Trigger**|Admin truy cập khu vực quản trị đồng bộ\.|
|**Vai trò**|Admin\.|
|**Tiền điều kiện**|Người dùng đăng nhập bằng tài khoản có quyền Admin\.|
|**Luồng chính**|**Bước 1:** Admin mở khu vực quản trị đồng bộ\.<br>**Bước 2:** Hệ thống hiển thị các chức năng giám sát và cấu hình được phân quyền\.<br>**Bước 3:** Admin xem lịch sử đồng bộ toàn hệ thống\.<br>**Bước 4:** Admin xem/cập nhật cấu hình thời gian Job; cấu hình này là căn cứ xác định thời điểm chạy đồng bộ tự động cho các tài khoản\.<br>**Bước 5:** Admin cấu hình giới hạn đồng thời và các tham số throttle theo phạm vi được hỗ trợ\.<br>**Bước 6:** Admin bật/tắt việc Job lấy tài khoản đi đồng bộ hoặc tự đăng nhập\.<br>**Bước 7:** Hệ thống kiểm tra, lưu cấu hình và thông báo kết quả\.|
|**Luồng thay thế**|**AF\-01:** Admin chỉ xem trạng thái throttle → hệ thống hiển thị thông tin, không thay đổi cấu hình nếu chức năng chỉ được cấp quyền xem\.|
|**Luồng ngoại lệ**|**EX\-02:** Lỗi tải dữ liệu/cập nhật cấu hình → hiển thị thông báo lỗi; không thông báo lưu thành công\.|
|**Hậu điều kiện**|Cấu hình được lưu và được áp dụng cho các lượt xử lý sau theo cơ chế vận hành phía server\.|
|**Quy tắc nghiệp vụ**|TAXACC\-BR\-011, TAXACC\-BR\-013, TAXACC\-BR\-014, TAXACC\-BR\-018\.|
|**Tiêu chí chấp nhận**|**AC\-01:** Chỉ Admin được truy cập chức năng quản trị\.<br>**AC\-02:** Admin xem được lịch sử đồng bộ toàn hệ thống\.<br>**AC\-03:** Admin cấu hình thời gian Job; tài khoản CQT không có lịch đồng bộ riêng\.<br>**AC\-04:** Khi tắt tự động Job, hệ thống không lấy tài khoản vào lượt đồng bộ tự động\.<br>**AC\-05:** Administrator có thể bật/tắt chính sách tự đăng nhập theo phạm vi chức năng được cung cấp\.<br>**AC\-06:** Giới hạn đồng thời và tham số throttle được quản lý theo cấu hình vận hành\.<br>**AC\-07:** Trạng thái throttle được hiển thị để giám sát\.<br>**AC\-08:** Cấu hình thời gian Job không bị thay đổi khi một tài khoản CQT thực hiện đăng xuất\.|

##### Danh sách khu vực quản trị

|Khu vực|Chức năng|Ghi chú|
|---|---|---|
|Giám sát lịch sử đồng bộ|Xem lịch sử đồng bộ toàn hệ thống|Theo trigger, luồng, chunk và giai đoạn|
|Cấu hình thời gian Job|Thiết lập thời điểm chạy đồng bộ tự động|Không cấu hình theo từng tài khoản|
|Cấu hình giới hạn đồng thời|Thiết lập số lượng xử lý đồng thời|Giá trị cụ thể theo OPEN\-05|
|Cấu hình throttle|Theo dõi/điều chỉnh tham số giới hạn truy cập|Quyền điều chỉnh cần xác nhận theo thiết kế|
|Quản lý tự đăng nhập|Bật/tắt tự đăng nhập|Tuân thủ TAXACC\-BR\-011|
|Tạm dừng Job khẩn cấp|Bật/tắt việc Job lấy tài khoản đi đồng bộ|Không làm thay đổi 5 nhóm cấu hình trên từng tài khoản|

---

## 3\. Yêu cầu phi chức năng

|Mã|Yêu cầu/ràng buộc|Phạm vi áp dụng|
|---|---|---|
|NFR\-01|Mật khẩu CQT phải được mã hóa đối xứng khi lưu; khóa mã hóa đặt trong kho bí mật riêng; không trả mật khẩu qua API và không ghi mật khẩu vào log|TAXACC\-UC\-002; TAXACC\-UC\-003<br>|
|NFR\-02|Quyền truy cập phải được kiểm tra theo vai trò và phạm vi tài khoản; không chỉ ẩn thao tác trên giao diện|TAXACC\-UC\-001 đến TAXACC\-UC\-010|
|NFR\-03|Đồng bộ lặp lại không tạo hóa đơn trùng và không ghi đè dữ liệu kế toán người dùng đã nhập|TAXACC\-UC\-007; TAXACC\-UC\-008|
|NFR\-04|Lỗi một chunk không làm mất kết quả các chunk khác; mốc đồng bộ tự động không nhảy qua chunk lỗi|TAXACC\-UC\-007; TAXACC\-UC\-009|
|NFR\-05|Hệ thống phải có cơ chế giới hạn đồng thời, khóa phiên/chunk và throttle khi gọi Cổng HĐĐT|TAXACC\-UC\-007; TAXACC\-UC\-008; TAXACC\-UC\-010|
|NFR\-06|Có lịch sử để tra cứu hoạt động đồng bộ theo trigger, luồng, chunk và giai đoạn|TAXACC\-UC\-009; TAXACC\-UC\-010|

---

## 4\. Ghi chú trạng thái và mã lỗi

### 4\.1\. Trạng thái tài khoản

Thứ tự ưu tiên xác định trạng thái hiển thị:

|Ưu tiên|Điều kiện|Trạng thái|
|---|---|---|
|1|Mật khẩu đã hết hạn|Mật khẩu hết hạn|
|2|Có phiên/token hợp lệ|Đã kết nối|
|3|Không có token|Chưa kết nối|

Trạng thái được suy ra từ thông tin tài khoản; không phải kết quả kiểm tra phiên CQT theo thời gian thực\.

### 4\.2\. Phân biệt lỗi giới hạn truy cập và hết hạn mức

|Mã/nhóm|Ý nghĩa|Hành vi|
|---|---|---|
|`LIMIT`|Cổng HĐĐT giới hạn truy cập|Chờ theo thời gian CQT trả về; nếu không có thì dùng tham số Administrator|
|`QUOTA_EXCEEDED`|Hết hạn mức bản quyền|Dừng phần chưa tải; giữ dữ liệu đã tải; tiếp tục ở lượt kế tiếp sau khi có thêm hạn mức|
|Lỗi tạm thời|Timeout, lỗi mạng, lỗi 5xx hoặc CQT trả sai loại dữ liệu|Tự động thử lại tối đa 3 lần theo chính sách BRD|
|Lỗi phiên|Token hết hạn|Chỉ đồng bộ tiếp sau khi có phiên hợp lệ|
|Lỗi nội bộ|Lỗi xử lý/lưu dữ liệu|Ghi log; không tự động thử lại; cho phép thử lại thủ công nếu đủ điều kiện|

