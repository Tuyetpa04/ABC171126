# FS\-TAXACC v0\.2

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
|v0\.2|11/12/2026|- Chuyển đồng bộ tự động/thủ công, lịch sử đồng bộ, quản trị job, throttle, bảng thử lại đồng bộ sang SYNC\. <br>- Thêm UC\-008 Khai báo ngày kê khai<br>- Thêm UC\-009 Tích hợp với SYNC|BA|Draft|

---

## 1\. Giới thiệu

### 1\.1\. Mục đích

Tài liệu mô tả chi tiết hành vi hệ thống, luồng xử lý, dữ liệu giao diện và tiêu chí chấp nhận của các yêu cầu chức năng thuộc module TAXACC – Kết nối Cơ quan Thuế\. Dùng làm căn cứ phát triển, kiểm thử và nghiệm thu\.

### 1\.2\. Phạm vi chức năng

|Mã UC|Use Case|Mã FR|Chức năng|
|---|---|---|---|
|TAXACC\-UC\-001|Quản lý danh sách tài khoản CQT|TAXACC\-FR\-001|Hiển thị danh sách tài khoản CQT|
|TAXACC\-UC\-002|Khai báo và cập nhật tài khoản CQT|TAXACC\-FR\-002|Thêm mới/Sửa tài khoản và cấu hình 5 luồng|
|TAXACC\-UC\-003|Kết nối lại tài khoản CQT|TAXACC\-FR\-003|Đăng nhập lại tài khoản CQT|
|TAXACC\-UC\-004|Ngắt kết nối tài khoản CQT|TAXACC\-FR\-004|Đăng xuất tài khoản CQT|
|TAXACC\-UC\-005|Cấu hình hiển thị tài khoản CQT|TAXACC\-FR\-005|Sắp xếp và ẩn/hiện tài khoản|
|TAXACC\-UC\-006|Theo dõi cảnh báo kết nối|TAXACC\-FR\-006|Hiển thị cảnh báo trạng thái kết nối|
|TAXACC\-UC\-007|Quản trị tự đăng nhập|TAXACC\-FR\-007|Bật/tắt chính sách tự đăng nhập|
|TAXACC\-UC\-008|Khai báo ngày kê khai|TAXACC\-FR\-008|Hiển thị danh sách cấu hình ngày kê khai|
|||TAXACC\-FR\-009|Khai báo/Chỉnh sửa cấu hình ngày kê khai|
|TAXACC\-UC\-009|Tích hợp với SYNC|TAXACC\-FR\-010|Cung cấp phiên, cấu hình luồng; thông báo thay đổi cấu hình|

### 1\.3\. Tài liệu tham chiếu

|Tài liệu|Nội dung tham chiếu|
|---|---|
|BRD\-TAXACC v0\.2|Phạm vi, UC–FR, BR \(BR\-001…006, 011, 012, 019…027\), phân quyền, điểm cần xác nhận|
|BRD\-SYNC, FS\-SYNC|Nơi tiếp nhận phần đồng bộ; API và event tích hợp \(FS\-SYNC mục 4\.3\)|
|BRD/FS\-INVOIC|Kê khai \(BR\-002, BR\-010, BR\-011, FR\-006\), điểm tiêu thụ cấu hình ngày kê khai|
|HDSD "Khai báo ngày kê khai" \(docx\)|Nguồn FR\-008, FR\-009 \(hiện trạng v1\)|
|FE as\-is `frontend-mSMI-docs-as-is`|Màn hình tài khoản\. Màn khai báo ngày kê khai chưa có tài liệu as\-is \(Q\-20\)|
|HDSD mSMI v1|Kết nối cơ quan thuế|

### 1\.4\. Thuật ngữ và từ viết tắt

|Thuật ngữ|Giải thích|
|---|---|
|EU|Người dùng cuối của mSMI|
|CQT / TCT|Cơ quan Thuế / Tổng cục Thuế|
|Cổng HĐĐT|Cổng Hóa đơn điện tử Tổng cục Thuế|
|MST|Mã số thuế|
|TNCN|Thuế thu nhập cá nhân\. |
|MTT / SCO|Hóa đơn khởi tạo từ máy tính tiền; có luồng cấu hình riêng \(Bán ra MTT, Mua vào MTT\)|
|Token|Phiên đăng nhập của tài khoản với Cổng HĐĐT|
|Nhóm cấu hình / Luồng|5 nhóm: bán ra, bán ra MTT, mua vào, mua vào MTT, TNCN; mỗi nhóm một cờ và một ngày bắt đầu|
|SYNC|Module điều phối và thực thi đồng bộ; đọc phiên và cấu hình luồng từ TAXACC|
|Tài khoản thuế|Cách gọi của HDSD v1 cho tài khoản CQT/MST trong màn khai báo ngày kê khai|
|Cấu hình ngày kê khai|Cờ Tự động thêm ngày kê khai \+ Tên cấu hình \+ bảng "Ngày kê khai theo"|
|Ngày kê khai theo|Căn cứ gán ngày kê khai: Ngày lập / Ngày cấp mã / Ngày ký |
|Administrator / Admin|Quản trị viên|
|Agent|Người dùng đại lý/kế toán dịch vụ, quản lý tài khoản thuộc phạm vi khách hàng được giao|

---

## 2\. Đặc tả chức năng chi tiết

### 2\.1\. TAXACC\-UC\-001 – Quản lý danh sách tài khoản CQT

#### TAXACC\-FR\-001: Hiển thị danh sách tài khoản CQT

##### Đặc tả chức năng

|Thuộc tính|Mô tả chi tiết|
|---|---|
|**Mã chức năng**|TAXACC\-FR\-001|
|**Tên chức năng**|Hiển thị danh sách tài khoản CQT|
|**Mô tả**|Hiển thị danh sách tài khoản Cổng HĐĐT thuộc phạm vi phân quyền, trạng thái kết nối và cấu hình 5 luồng\. Thông tin đồng bộ gần đây của từng luồng lấy từ SYNC\. Tài khoản đã ẩn không xuất hiện trong danh sách thông thường\.|
|**Trigger**|Người dùng truy cập Kết nối cơ quan thuế → Danh sách tài khoản\.|
|**Vai trò**|Admin, Agent, Kế toán viên\.|
|**Tiền điều kiện**|Người dùng đã đăng nhập mSMI\.|
|**Luồng chính**|**Bước 1:** Người dùng mở màn hình Danh sách tài khoản CQT\.<br>**Bước 2:** Hệ thống lấy các tài khoản thuộc phạm vi người dùng được phép xem\.<br>**Bước 3:** Hệ thống loại khỏi danh sách thông thường các tài khoản có cấu hình ẩn\.<br>**Bước 4:** Hệ thống sắp xếp tài khoản theo thứ tự đã cấu hình\.<br>**Bước 5:** Hệ thống xác định trạng thái tài khoản theo TAXACC\-BR\-004\.<br>**Bước 6:** Hệ thống lấy từ SYNC thời điểm đồng bộ gần đây của từng luồng\.<br>**Bước 7:** Hệ thống hiển thị danh sách và các thao tác người dùng được phép thực hiện\.|
|**Luồng thay thế**|**AF\-01:** Admin/Agent chọn Cấu hình hiển thị → mở TAXACC\-UC\-005\.<br>**AF\-02:** Người dùng chọn Lịch sử tại một tài khoản → mở màn Lịch sử đồng bộ của SYNC \(SYNC\-FR\-009\), lọc sẵn theo tài khoản đó\.|
|**Luồng ngoại lệ**<br>|**EX\-01:** Không tải được danh sách → hiển thị thông báo lỗi và cho phép tải lại\.<br>**EX\-02:** Không có tài khoản phù hợp → hiển thị trạng thái danh sách rỗng\.<br>**EX\-03:** Không lấy được dữ liệu "Gần đây" từ SYNC → vẫn hiển thị danh sách, các ô đồng bộ gần đây để trống kèm chú thích; không chặn màn hình\.|
|**Hậu điều kiện**|Danh sách được hiển thị theo phạm vi phân quyền, cấu hình ẩn/hiện và thứ tự đã lưu\.|
|**Quy tắc nghiệp vụ**|TAXACC\-BR\-004, TAXACC\-BR\-005\.|
|**Tiêu chí chấp nhận**|**AC\-01:** Admin/Agent chỉ xem tài khoản trong phạm vi được quản lý; kế toán viên chỉ xem tài khoản được gán\.<br>**AC\-02:** Tài khoản ẩn không xuất hiện trong danh sách thông thường\.<br>**AC\-03:** Trạng thái theo thứ tự ưu tiên: Mật khẩu hết hạn → Đã kết nối → Chưa kết nối\.<br>**AC\-04:** Hệ thống không kiểm tra phiên CQT theo thời gian thực chỉ để tải danh sách\.<br>**AC\-05:** Tài khoản ẩn vẫn thuộc phạm vi đồng bộ, tính bản quyền và cảnh báo kết nối\.<br>**AC\-06:** Lỗi lấy dữ liệu từ SYNC không làm hỏng việc hiển thị danh sách\.|

##### Đặc tả giao diện

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=MTU0MGFhZGZhY2Y2YjE0YzA5ZmJlMjg5M2UyNmJmNzhfNjExY2FkM2YwYzIwNmZjZTgzY2ViYWVkZTVkZDZkYjlfSUQ6NzcxOTA1NTQ2ODg5NDcwMzM3MV8xNzk3ODkzMDY2OjE3OTc5Nzk0NjZfVjM)

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=MjBjNjNhMzRmYmZkYjMzOTMzZWVmZThmZWY4OWQ5NTlfNjA0YjdmOGRhYjc2MWYxMDk0YjczZjQ3OTJiMzAyYjlfSUQ6NzcxOTA1NTQ3NDk2ODAzOTE3NV8xNzk3ODkzMDY2OjE3OTc5Nzk0NjZfVjM)



|Trường/cột|Mô tả|Kiểu dữ liệu|Ghi chú|
|---|---|---|---|
|Tài khoản \(MST\)|MST của tài khoản|String|Hiển thị MST tài khoản CQT|
|Tên|Tên tài khoản CQT|String||
|Tự động đồng bộ|Cờ bật/tắt tự động đồng bộ tài khoản|Boolean||
|Trạng thái|Trạng thái kết nối|Enum|Mật khẩu hết hạn / Đã kết nối / Chưa kết nối|
|Cảnh báo|Cảnh báo về trạng thái kết nối|String||
|Thời gian cảnh báo|Thời gian xuất hiện cảnh báo|Datetime|`dd/MM/yyyy HH:mm:ss`|
|Đồng bộ bán ra / bán ra MTT / mua vào / mua vào MTT / TNCN|Cờ bật/tắt từng luồng \(5 cột\)|Boolean|Theo cấu hình tài khoản \(TAXACC\)|
|Gần đây – BR / BR MTT / MV / MV MTT|Thời gian lần đồng bộ gần nhất của luồng|Datetime|`dd/MM/yyyy HH:mm:ss`; **nguồn: SYNC**\. |
|Tiếp theo – BR / BR MTT / MV / MV MTT<br>|Thời gian lần đồng bộ tiếp theo||**`dd/MM/yyyy HH:mm:ss`****; nguồn: SYNC\. **|
|Thao tác|Các thao tác trên tài khoản|Action|Theo quyền: Sửa, Đăng nhập lại, Đăng xuất CQT, Lịch sử \(mở SYNC\)|

---

### 2\.2\. TAXACC\-UC\-002 – Khai báo và cập nhật tài khoản CQT

#### TAXACC\-FR\-002: Thêm mới/Sửa tài khoản và cấu hình luồng

##### Đặc tả chức năng

|Thuộc tính|Mô tả chi tiết|
|---|---|
|**Mã chức năng**|TAXACC\-FR\-002|
|**Tên chức năng**|Thêm mới/Sửa tài khoản và cấu hình luồng|
|**Mô tả**|Cho phép Admin/Agent khai báo hoặc cập nhật thông tin tài khoản CQT và cấu hình 5 nhóm: bán ra, bán ra MTT, mua vào, mua vào MTT và TNCN\. Khi cấu hình luồng thay đổi, TAXACC thông báo SYNC\.|
|**Trigger**|Admin/Agent chọn Thêm hoặc Sửa tại màn hình Danh sách tài khoản\.|
|**Vai trò**|Admin, Agent\.|
|**Tiền điều kiện**|Người dùng đã đăng nhập mSMI; có thông tin tài khoản Cổng HĐĐT\.|
|**Luồng chính**|**Bước 1:** Người dùng chọn Thêm hoặc Sửa\.<br>**Bước 2:** Hệ thống hiển thị form\. Với Sửa, nạp thông tin tài khoản và 5 nhóm cấu hình hiện tại\.<br>**Bước 3:** Người dùng nhập username, mật khẩu \(khi tạo mới hoặc cần đổi\), cờ bật/tắt và ngày bắt đầu từng nhóm\.<br>**Bước 4:** Người dùng chọn Lưu\.<br>**Bước 5:** Hệ thống kiểm tra dữ liệu theo TAXACC\-BR\-001 và TAXACC\-BR\-002\. Không hợp lệ thì báo lỗi và không lưu\.<br>**Bước 6:** Hệ thống lưu thông tin tài khoản và cấu hình\.<br>**Bước ****7****:** Nếu tạo mới, đổi mật khẩu hoặc tài khoản chưa có token, hệ thống đăng nhập Cổng HĐĐT theo TAXACC\-BR\-003 và TAXACC\-BR\-007\.<br>**Bước 8:** Nếu có thêm mới/thay đổi cấu hình luồng thuộc diện thông báo, hệ thống thông báo SYNC theo TAXACC\-FR\-010 với các trường hợp:<br>- Thay đổi bật 1 luồng đang tắt<br>- Thay đổi lùi ngày bắt đầu của 1 luồng đang bật<br>- Thêm mới tài khoản có luồng bật\.<br>**Bước 9:** Hệ thống thông báo kết quả lưu/đăng nhập và cập nhật danh sách\.|
|**Luồng thay thế**|**AF\-01:** Đóng/hủy form trước khi lưu → không ghi nhận thay đổi\.<br>**AF\-02:** Sửa cấu hình không đổi mật khẩu và tài khoản đã có token → chỉ cập nhật cấu hình, không đăng nhập lại\.<br>**AF\-03: **Thêm/Sửa ngày bắt đầu của 1 luồng đang tắt → không cho thêm/sửa|
|**Luồng ngoại lệ**|**EX\-01:** Username rỗng hoặc chứa khoảng trắng → từ chối lưu\.<br>**EX\-02:** Bật một nhóm mà không nhập ngày bắt đầu tương ứng → từ chối lưu\.<br>**EX\-03:** Ngày bắt đầu của bất kỳ nhóm nào \(bán ra, bán ra MTT, mua vào, mua vào MTT, TNCN\) lớn hơn ngày hiện tại → từ chối lưu\.<br>**EX\-04:** Khi sửa, ngày bắt đầu của bất kỳ nhóm nào lớn hơn ngày bắt đầu đã lưu của chính nhóm đó → từ chối lưu\.<br>**EX\-05:** Hệ thống không xác nhận lưu thành công → hiển thị lỗi lưu tài khoản\.<br>**EX\-06:** Lưu thành công nhưng đăng nhập Cổng HĐĐT thất bại → giữ tài khoản và cấu hình đã lưu; trạng thái Chưa kết nối; hiển thị lỗi và cho phép đăng nhập lại\.<br>**EX\-07:** Lưu thành công nhưng thông báo SYNC lỗi → không hoàn tác cấu hình; ghi log; gửi lại\.|
|**Hậu điều kiện**|Thông tin tài khoản và 5 nhóm cấu hình được lưu\. Lưu tài khoản không đồng nghĩa đã kết nối\. SYNC được thông báo nếu cấu hình luồng mở rộng khoảng dữ liệu\.|
|**Quy tắc nghiệp vụ**|TAXACC\-BR\-001, 002, 003, 007, 008, 009|
|**Tiêu chí chấp nhận**|**AC\-01:** Username được cắt khoảng trắng đầu/cuối; rỗng hoặc chứa khoảng trắng bị từ chối\.<br>**AC\-02:** Form có 5 nhóm; mỗi nhóm một cờ và một ngày bắt đầu\.<br>**AC\-03:** Bật nhóm thì ngày bắt đầu tương ứng bắt buộc \(áp dụng đủ cả 5 nhóm\)\.<br>**AC\-04:** Ngày bắt đầu không lớn hơn ngày hiện tại\.<br>**AC\-05:** Khi sửa, ngày bắt đầu từng nhóm chỉ giữ nguyên hoặc lùi về trước; không đẩy về sau\.<br>**AC\-06:** Không thêm/sửa được ngày bắt đầu của luồng đang tắt\.<br>**AC\-07:** Tạo mới, đổi mật khẩu hoặc chưa có token thì đăng nhập Cổng HĐĐT\.<br>**AC\-08:** Sửa cấu hình không đổi mật khẩu và đã có token thì không đăng nhập lại\.<br>**AC\-09:** Đăng nhập thất bại không làm mất tài khoản/cấu hình đã lưu\.<br>**AC\-10:** Mật khẩu được mã hóa khi lưu, không trả về qua API, không ghi log\.<br>**AC\-11:** Bật luồng đang tắt hoặc lùi ngày bắt đầu hoặc thêm mới tài khoản có luồng bật → SYNC nhận yêu cầu đồng bộ kèm thông tin\.<br>**AC\-12:** Thay đổi không mở rộng khoảng dữ liệu \(ví dụ chỉ đổi mật khẩu\) → không yêu cầu SYNC\.|

##### Đặc tả giao diện

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=YWJkMDZkM2MwNWI0Zjc3ZjIxMDJlNTUyNjFmNDdiYjBfNzgxYjFjNzk3NTQ3ZTcyNDJhN2Q0MWM0ZTFjOWZjMmNfSUQ6NzcxOTA1NTgzMzYzMTMzMDA2NV8xNzk3ODkzMDY2OjE3OTc5Nzk0NjZfVjM)

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=ZmQ1NjljZjUyY2VhMjE5NDdiYzk2OGFjZTI0YjQ3MDFfNzE4YjVmNGU4MzQzZDMwZmIyMTkwMjVhZTU1NTNiODZfSUQ6NzcxOTA1NTg3MDcxMzIzNzI1OV8xNzk3ODkzMDY2OjE3OTc5Nzk0NjZfVjM)

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=MDdmYzQ5OWY0OTk2MTk1N2FmYWM4ZjYzOWVlMWEyODlfOGUzNjAxZGI1OGRkOWMyMjM1N2I2MDZjYWRkMDBkZTlfSUQ6NzcxOTA1ODQ1MzY5MTM3MTI3M18xNzk3ODkzMDY2OjE3OTc5Nzk0NjZfVjM)

|Tên trường|Mô tả|Kiểu dữ liệu|Bắt buộc|Quy tắc/giá trị hợp lệ|
|---|---|---|---|---|
|Tài khoản|Username đăng nhập Cổng HĐĐT<br>|String|Có|Cắt khoảng trắng đầu/cuối; không rỗng; không chứa khoảng trắng|
|Mật khẩu|Mật khẩu Cổng HĐĐT|Password|Khi tạo mới|Khi sửa chỉ nhập nếu cần cập nhật|
|Đồng bộ bán ra|Bật/tắt luồng bán ra|Boolean|Không|Cờ độc lập|
|Ngày bắt đầu bán ra|Ngày lập hóa đơn sớm nhất được đồng bộ|Date|Khi bật bán ra|Không lớn hơn ngày hiện tại; khi sửa chỉ giữ nguyên hoặc lùi ngày|
|Đồng bộ bán ra MTT|Bật/tắt luồng bán ra MTT|Boolean|Không|Cờ độc lập|
|Ngày bắt đầu bán ra MTT|Ngày lập hóa đơn sớm nhất được đồng bộ|Date<br>|Khi bật bán ra MTT|Không lớn hơn ngày hiện tại; khi sửa chỉ giữ nguyên hoặc lùi ngày|
|Đồng bộ mua vào|Bật/tắt luồng mua vào|Boolean|Không|Cờ độc lập|
|Ngày bắt đầu mua vào|Ngày lập hóa đơn sớm nhất được đồng bộ|Date|Khi bật mua vào|Không lớn hơn ngày hiện tại; khi sửa chỉ giữ nguyên hoặc lùi ngày|
|Đồng bộ mua vào MTT|Bật/tắt luồng mua vào MTT|Boolean|Không|Cờ độc lập|
|Ngày bắt đầu mua vào MTT|Ngày lập hóa đơn sớm nhất được đồng bộ|Date<br>|Khi bật mua vào MTT|Không lớn hơn ngày hiện tại; khi sửa chỉ giữ nguyên hoặc lùi ngày|
|Đồng bộ TNCN|Bật/tắt luồng chứng từ TNCN|Boolean|Không|Cờ độc lập |
|Ngày bắt đầu TNCN|Ngày chứng từ sớm nhất được đồng bộ|Date|Khi bật TNCN|Không lớn hơn ngày hiện tại; khi sửa chỉ giữ nguyên hoặc lùi ngày|

---

### 2\.3\. TAXACC\-UC\-003 – Kết nối lại tài khoản CQT

#### TAXACC\-FR\-003: Đăng nhập lại tài khoản CQT

##### Đặc tả chức năng

|Thuộc tính|Mô tả chi tiết|
|---|---|
|**Mã chức năng**|TAXACC\-FR\-003|
|**Tên chức năng**|Đăng nhập lại tài khoản CQT|
|**Mô tả**|Cho phép người dùng chủ động yêu cầu hệ thống đăng nhập lại tài khoản CQT bằng mật khẩu đã lưu\. Admin/Agent có quyền nhập hoặc cập nhật mật khẩu mới trước khi thực hiện đăng nhập\.|
|**Trigger**|Người dùng chọn Đăng nhập lại từ danh sách tài khoản hoặc từ cảnh báo kết nối\.|
|**Vai trò**|Admin, Agent, Kế toán viên\.|
|**Tiền điều kiện**|Tài khoản thuộc phạm vi người dùng được phép truy cập\. Tài khoản đã được khai báo trong hệ thống\.|
|**Luồng chính**|**Bước 1:** Người dùng nhấn nút Đăng nhập lại tại tài khoản CQT cần kết nối\.<br>**Bước 2:** Hệ thống hiển thị form đăng nhập lại, bao gồm username và trường Mật khẩu mới \(nếu người dùng có quyền cập nhật mật khẩu\)\. Mật khẩu đã lưu không được hiển thị\.<br>**Bước 3:** Người dùng xác nhận yêu cầu đăng nhập lại\. Nếu Admin/Agent nhập mật khẩu mới, hệ thống sử dụng mật khẩu mới và cập nhật thông tin mật khẩu được lưu theo TAXACC\-BR\-008\. Nếu không nhập mật khẩu mới, hệ thống sử dụng mật khẩu đã lưu\.<br>**Bước 4: **Hệ thống kiểm tra kết quả đăng nhập thất bại gần nhất và điều kiện thử lại tương ứng nếu có\.<br>**Bước 5:** Nếu không đủ điều kiện, hệ thống thông báo cho người dùng và không gửi yêu cầu đến CQT\. Nếu đủ điều kiện, hệ thống thực hiện đăng nhập Cổng HĐĐT, xử lý CAPTCHA tự động phía server và áp dụng chính sách thử lại theo TAXACC\-BR\-007\.<br>**Bước 6:** Nếu đăng nhập thành công và nhận được phiên hợp lệ, hệ thống cập nhật thông tin phiên, trạng thái tài khoản theo TAXACC\-BR\-004 và làm mới danh sách/cảnh báo liên quan\.<br>**Bước 7:** Nếu đăng nhập thất bại, hệ thống ghi nhận lỗi, cập nhật trạng thái liên quan và hiển thị thông báo phù hợp\.|
|**Luồng thay thế**|**AF\-01:** Người dùng đóng form hoặc chọn Hủy trước khi xác nhận → đóng form, không thực hiện yêu cầu đăng nhập\.<br>**AF\-02:** Admin/Agent nhập mật khẩu mới → hệ thống sử dụng mật khẩu mới để thực hiện đăng nhập thay cho mật khẩu đã lưu\.<br>**AF\-03:** Đăng nhập thành công, có phiên hợp lệ → TAXACC cung cấp phiên cho SYNC thông qua API theo TAXACC\-FR\-010; SYNC tiếp tục xử lý job đang ở trạng thái Chờ phiên theo SYNC\-BR\-016\.|
|**Luồng ngoại lệ**|**EX\-01:** Đăng nhập không thành công → hệ thống xử lý theo chính sách thử lại tương ứng với từng loại lỗi tại TAXACC\-BR\-007, mục 8\.2\.A của BRD; ghi nhận lỗi, cập nhật trạng thái và lam mới danh sách cảnh báo\.|
|**Hậu điều kiện**|Thành công: có phiên hợp lệ\. Thất bại: chưa kết nối; lỗi được ghi nhận\.|
|**Quy tắc nghiệp vụ**|TAXACC\-BR\-003, 004, 007, 008|
|**Tiêu chí chấp nhận**|**AC\-01:** Admin, Agent và Kế toán viên có quyền yêu cầu đăng nhập lại tài khoản thuộc phạm vi được phép truy cập\.<br>**AC\-02:** Hệ thống mặc định sử dụng mật khẩu đã lưu để đăng nhập lại\.<br>**AC\-03:** Chỉ Admin/Agent được nhập hoặc cập nhật mật khẩu mới; Kế toán viên không được cập nhật mật khẩu\.<br>**AC\-04:** Mật khẩu đã lưu không được hiển thị hoặc trả về qua API\.<br>**AC\-05: **Hệ thống không thực hiện đăng nhập CQT nếu lần thất bại gần nhất là sai mật khẩu và chưa thực hiện đổi\.<br>**AC\-06: **Hệ thống không thực hiện đăng nhập nếu vẫn còn trong thời gian Retry\-After của lần thất bại gần nhất <br>**AC\-07:** Hệ thống chỉ xác định đăng nhập thành công khi nhận được phiên CQT hợp lệ\.<br>**AC\-08:** CAPTCHA được xử lý tự động phía server; người dùng không phải nhập CAPTCHA trên form đăng nhập lại\.<br>**AC\-09:** Chính sách thử lại được áp dụng theo từng loại lỗi tại mục 8\.2\.A của BRD; không tự động thử lại đối với lỗi sai username/mật khẩu hoặc tài khoản bị khóa\.<br>**AC\-10:** Khi đăng nhập thành công, phiên hợp lệ được cung cấp cho SYNC theo TAXACC\-FR\-010\.<br>**AC\-11:** Khi đăng nhập thất bại, hệ thống ghi nhận lỗi và cập nhật trạng thái tài khoản theo TAXACC\-BR\-004\.|

##### Đặc tả giao diện

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=Zjk5YjZhNmIyZjIzNzA5ODY0MTBiODA0NmZjZmVhNmZfOTE2MTkzN2JmYmRmMjI1N2YxNzRjODc2MzYyNDhmMzhfSUQ6NzcxOTA1ODkzMzc4NTY0NDc4MF8xNzk3ODkzMDY2OjE3OTc5Nzk0NjZfVjM)

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=OGRkMDk5NTUyMWExMDBlMzhjOTgyMTZiOTNhMzY3MmJfYmQ4Y2MxZjQxZDU5ODU1MjVmZmE5Y2RlMDEyOGU0NmFfSUQ6NzcxOTA1ODk0MzU2OTM2Njc5M18xNzk3ODkzMDY2OjE3OTc5Nzk0NjZfVjM)



|Tên trường|Mô tả|Kiểu dữ liệu|Quy tắc|
|---|---|---|---|
|Tài khoản|Username đang kết nối|String|Chỉ đọc|
|Mật khẩu mới|Mật khẩu thay thế \(nếu cần\)|Password|Chỉ Admin/Agent nhập; không hiển thị mật khẩu đã lưu|
|Thông báo lỗi|Nội dung lỗi đăng nhập|String|Phù hợp loại lỗi|

---

### 2\.4\. TAXACC\-UC\-004 – Ngắt kết nối tài khoản CQT

#### TAXACC\-FR\-004: Đăng xuất tài khoản CQT

##### Đặc tả chức năng

|Thuộc tính|Mô tả chi tiết|
|---|---|
|**Mã chức năng**|TAXACC\-FR\-004|
|**Tên chức năng**|Đăng xuất tài khoản CQT|
|**Mô tả**|Ngắt phiên kết nối giữa tài khoản với Cổng HĐĐT\. Không làm người dùng đăng xuất khỏi mSMI\.|
|**Trigger**|Admin/Agent chọn Đăng xuất CQT tại một tài khoản\.|
|**Vai trò**|Admin, Agent\.|
|**Tiền điều kiện**|Tài khoản thuộc phạm vi quản lý của Admin/Agent\.|
|**Luồng chính**|**Bước 1:** Người dùng chọn Đăng xuất CQT\.<br>**Bước 2:** Hệ thống hiển thị hộp thoại xác nhận, nêu rõ sẽ ngắt phiên CQT, tắt tự đăng nhập và dừng toàn bộ tác vụ đồng bộ hóa đơn liên quan\.<br>**Bước 3:** Người dùng chọn Đồng ý\.<br>**Bước 4:** Hệ thống hủy phiên/token CQT, tắt `auto_login` và tắt **cả 5 cờ** đồng bộ của tài khoản\.<br>**Bước 5:** Hệ thống giữ nguyên dữ liệu đã đồng bộ và cấu hình đồng bộ của SYNC\.<br>**Bước 6:** Hệ thống thông báo kết quả và làm mới danh sách\.|
|**Luồng thay thế**|**AF\-01:** Người dùng chọn Hủy → đóng hộp thoại, không thay đổi\.<br>**AF\-02:** Tài khoản đang có job SYNC chạy → job chuyển Chờ phiên theo SYNC\-BR\-016; việc tắt cờ làm các lượt tự động sau không lấy tài khoản này\.|
|**Luồng ngoại lệ**|**EX\-01:** Không hủy được phiên CQT → hiển thị lỗi; không thông báo thành công\.|
|**Hậu điều kiện**|Phiên CQT bị hủy; `auto_login` và 5 cờ đồng bộ tắt; dữ liệu đã đồng bộ giữ nguyên\.|
|**Quy tắc nghiệp vụ**|TAXACC\-BR\-006\.|
|**Tiêu chí chấp nhận**|**AC\-01:** Chỉ Admin/Agent được đăng xuất CQT\.<br>**AC\-02:** Phải xác nhận trước khi đăng xuất\.<br>**AC\-03:** Chọn Hủy không làm thay đổi dữ liệu\.<br>**AC\-04:** Không làm mất phiên đăng nhập mSMI\.<br>**AC\-05:** Sau đăng xuất, `auto_login` và **5 cờ đồng bộ** đều tắt\.<br>**AC\-06:** Dữ liệu đã đồng bộ không bị xóa; bản quyền đã dùng không hoàn lại\.<br>**AC\-07:** Cấu hình đồng bộ theo đối tượng của SYNC không bị thay đổi\.<br>**AC\-08:** Muốn đồng bộ lại, Admin/Agent kết nối lại và bật các luồng có nhu cầu \(việc bật lại có thể phát sinh job bù theo FR\-010\)\.|

##### Đặc tả giao diện

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=ZDExNGVjZjlkZWVhMDYwNTZiOGViNjI5M2RlMGNjZGJfNzkzYjkxOGJlNzNiYTVmYmRhMzE5MWNlNTk3YzllMDRfSUQ6NzcxOTA1OTU1NTIwNzk3NDY3NF8xNzk3ODkzMDY2OjE3OTc5Nzk0NjZfVjM)

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=Y2E1NGEyYTdkY2U3NjQzYWQzYjhjZDc1MjdjZTNhNjFfMzU5ZjAyZmI2YmFhM2U0OWU0ZTE5MGJlOGI1YjYwYzRfSUQ6NzcxOTA1OTU5MDcwMDEwOTU3M18xNzk3ODkzMDY2OjE3OTc5Nzk0NjZfVjM)

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=NDEyYTMwOTRmNWFlMGI1ZjFhMThiNGNhNzBiYjEwMWZfMjhmNmQ1ODY2ZGNjNzI0OTQ4OTJjMGY0YWE2NmU4M2FfSUQ6NzcxOTA1OTYwNDY2MjkxNDgyMV8xNzk3ODkzMDY2OjE3OTc5Nzk0NjZfVjM)



---

### 2\.5\. TAXACC\-UC\-005 – Cấu hình hiển thị tài khoản CQT

#### TAXACC\-FR\-005: Sắp xếp và ẩn/hiện tài khoản

##### Đặc tả chức năng

|Thuộc tính|Mô tả chi tiết|
|---|---|
|**Mã chức năng**|TAXACC\-FR\-005|
|**Tên chức năng**|Sắp xếp và ẩn/hiện tài khoản|
|**Mô tả**|Cho phép Admin/Agent thay đổi thứ tự hiển thị và trạng thái ẩn/hiện của các tài khoản CQT\. Ẩn chỉ ảnh hưởng danh sách thông thường\.|
|**Trigger**|Admin/Agent chọn Cấu hình hiển thị tại màn hình Danh sách tài khoản\.|
|**Vai trò**|Admin, Agent\.|
|**Tiền điều kiện**|Có ít nhất một tài khoản trong phạm vi quản lý\.|
|**Luồng chính**|**Bước 1:** Hệ thống hiển thị danh sách tài khoản kèm số thứ tự và trạng thái hiển thị\.<br>**Bước 2:** Người dùng đổi số thứ tự và chọn ẩn/hiện\.<br>**Bước 3:** Người dùng chọn Lưu\.<br>**Bước 4:** Hệ thống kiểm tra mọi dòng có số thứ tự và còn ít nhất một tài khoản hiển thị\.<br>**Bước 5:** Nếu có tài khoản bị ẩn, hiển thị xác nhận nêu rõ tài khoản vẫn được đồng bộ, vẫn tính bản quyền và vẫn thuộc phạm vi cảnh báo\.<br>**Bước 6:** Người dùng xác nhận; hệ thống lưu\.<br>**Bước 7:** Đóng cửa sổ và làm mới danh sách\.|
|**Luồng thay thế**|**AF\-01:** Không xác nhận ẩn → quay lại màn cấu hình, không lưu\.<br>**AF\-02:** Đóng trước khi lưu → không ghi nhận\.|
|**Luồng ngoại lệ**|**EX\-01:** Dòng chưa có số thứ tự → báo lỗi, không lưu\.<br>**EX\-02:** Ẩn toàn bộ tài khoản → báo lỗi, không lưu\.<br>**EX\-03:** Lưu thất bại → báo lỗi; giữ dữ liệu đã lưu trước đó\.|
|**Hậu điều kiện**|Thứ tự và trạng thái hiển thị được cập nhật\. Ẩn không dừng đồng bộ, không loại khỏi bản quyền hoặc cảnh báo\.|
|**Quy tắc nghiệp vụ**|TAXACC\-BR\-005\.|
|**Tiêu chí chấp nhận**|**AC\-01:** Chỉ Admin/Agent cấu hình hiển thị\.<br>**AC\-02:** Không lưu nếu thiếu số thứ tự\.<br>**AC\-03:** Không lưu nếu tất cả đều bị ẩn\.<br>**AC\-04:** Thông báo xác nhận nêu rõ vẫn đồng bộ, vẫn tính bản quyền, vẫn cảnh báo\.<br>**AC\-05:** Danh sách thông thường phản ánh đúng thứ tự và ẩn/hiện\.<br>**AC\-06:** Tài khoản ẩn vẫn nằm trong danh sách mà SYNC lấy để đồng bộ nếu đủ điều kiện \(SYNC\-BR\-013, TAXACC\-BR\-005\)\.<br>**AC\-07:** Tài khoản ẩn vẫn thuộc phạm vi cảnh báo kết nối\.|

##### Đặc tả giao diện

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=NzlkODMxYWUzZjc4NmUyMWU3ZDdlZWE3YWU2YTVhM2RfODUxNmI2M2Q0NDg5OGE3ZjQxOGUwYzFkMGJmN2ZjYjhfSUQ6NzcxOTA2MDY3MTg5MTAwMTEwNV8xNzk3ODkzMDY2OjE3OTc5Nzk0NjZfVjM)

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=NmFiY2Y4NjY5NTMyZmU5MzI3NTFlNGU0YjEyODk2MzNfNjc5N2JkYzE2ZTFiOTY3YjFjYmIyNzMyZjU5YzY4OTRfSUQ6NzcxOTA2MDY2OTY2MTMxODkxNV8xNzk3ODkzMDY2OjE3OTc5Nzk0NjZfVjM)

|Tên trường|Mô tả|Kiểu dữ liệu|Bắt buộc|Quy tắc|
|---|---|---|---|---|
|Tài khoản|Username/MST|String|Có|Chỉ đọc|
|Số thứ tự|Thứ tự hiển thị|Integer|Có|Mọi dòng phải có giá trị|
|Hiển thị|Ẩn/hiện|Boolean|Có|Còn ít nhất một tài khoản hiển thị|

---

### 2\.6\. TAXACC\-UC\-006 – Theo dõi cảnh báo kết nối

#### TAXACC\-FR\-006: Hiển thị cảnh báo trạng thái kết nối

##### Đặc tả chức năng

|Thuộc tính|Mô tả chi tiết|
|---|---|
|**Mã chức năng**|TAXACC\-FR\-006|
|**Tên chức năng**|Hiển thị cảnh báo trạng thái kết nối|
|**Mô tả**|Hiển thị cảnh báo các tài khoản CQT không có token hoặc mật khẩu hết hạn, kể cả tài khoản đang ẩn\.|
|**Trigger**|Người dùng truy cập Dashboard hoặc khu vực cảnh báo kết nối\.|
|**Vai trò**|Admin, Agent, Kế toán viên theo phạm vi tài khoản được xem\.|
|**Tiền điều kiện**|Người dùng đã đăng nhập mSMI\.|
|**Luồng chính**|**Bước 1:** Hệ thống lấy tài khoản thuộc phạm vi cảnh báo của người dùng, gồm cả tài khoản ẩn\.<br>**Bước 2:** Xác định trạng thái theo TAXACC\-BR\-004\.<br>**Bước 3:** Thống kê số tài khoản không có token và hiển thị cảnh báo\.<br>**Bước 4:** Nếu có tài khoản mật khẩu hết hạn, hiển thị danh sách cần xử lý và hướng dẫn\.<br>**Bước 5:** Người dùng làm theo hướng dẫn và đăng nhập lại\.<br>**Bước 6:** Hệ thống cập nhật lại danh sách cảnh báo\.|
|**Luồng thay thế**|**AF\-01:** Đóng danh sách tài khoản hết hạn → quay lại Dashboard; cảnh báo vẫn duy trì nếu chưa xử lý\.|
|**Luồng ngoại lệ**|**EX\-01:** Không có tài khoản CQT trong phạm vi → không hiển thị cảnh báo\.<br>**EX\-02:** Không tải được dữ liệu tài khoản → báo lỗi\.|
|**Hậu điều kiện**|Người dùng biết tài khoản nào cần kết nối lại hoặc cập nhật mật khẩu\.|
|**Quy tắc nghiệp vụ**|TAXACC\-BR\-004, 005\.|
|**Tiêu chí chấp nhận**|**AC\-01:** Số tài khoản mất kết nối bằng số tài khoản không có token trong phạm vi người dùng\.<br>**AC\-02:** Tài khoản mật khẩu hết hạn nằm trong danh sách cảnh báo\.<br>**AC\-03:** Tài khoản ẩn vẫn thuộc phạm vi cảnh báo\.<br>**AC\-04:** Đăng nhập thành công thì cảnh báo được cập nhật theo thông tin tài khoản\.<br>**AC\-05:** Cảnh báo suy từ dữ liệu tài khoản, không phải kiểm tra phiên CQT thời gian thực\.|

##### Đặc tả giao diện

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=YjgwY2Y1NjAzMDE2NmMyM2FkYjhhMzY2NzlmMzliZDdfOTU2OTk0OWI5YTJhYzk0NTZiNTg2NGMyZmE0MzY3ZDZfSUQ6NzcxOTA2MzUyODY2OTMzNTMxNF8xNzk3ODkzMDY2OjE3OTc5Nzk0NjZfVjM)



![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=Zjc5MzE0Y2NjNzRiZjVjZGVlOTFmM2MyNmM0YTI0NzJfN2ZmNzRmMzVjZDM0YWUxY2Y1ZmZjOGJkMzkwNGJiOTFfSUQ6NzcxOTA2MjMyMzI3NjY0ODE5N18xNzk3ODkzMDY2OjE3OTc5Nzk0NjZfVjM)

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=N2FlYWRhMjdjMjlhMGUzNTdjMDUxNjgzMDZiZjM0YjhfZjQzZTM2OWY3ZTU2MzJhZWIyNDYxZDAzOThkOGY3YTBfSUQ6NzcxOTA2MjMyNDEyODA3NTUzNl8xNzk3ODkzMDY2OjE3OTc5Nzk0NjZfVjM)



---

### 2\.8\. TAXACC\-UC\-007 – Quản trị tự đăng nhập

#### TAXACC\-FR\-007: Bật/tắt chính sách tự đăng nhập

##### Đặc tả chức năng

|Thuộc tính|Mô tả chi tiết|
|---|---|
|**Mã chức năng**|TAXACC\-FR\-007|
|**Tên chức năng**|Bật/tắt chính sách tự đăng nhập|
|**Mô tả**|Cho phép Admin bật/tắt chính sách tự đăng nhập lại khi phiên CQT hết hạn, áp dụng toàn hệ thống\.|
|**Trigger**|Admin truy cập khu vực quản trị kết nối trên danh sách tài khoản\.|
|**Vai trò**|Admin\.|
|**Tiền điều kiện**|Đăng nhập bằng tài khoản có quyền Admin\.|
|**Luồng chính**|**Bước 1:** Admin mở danh sách tài khoản\.<br>**Bước 2:** Hệ thống hiển thị trạng thái hiện tại của chính sách tự đăng nhập\.<br>**Bước 3:** Admin bật hoặc tắt\.<br>**Bước 4:** Hệ thống lưu và thông báo kết quả\.|
|**Luồng ngoại lệ**|**EX\-01:** Lỗi tải hoặc lưu → báo lỗi; không thông báo lưu thành công\.|
|**Hậu điều kiện**|Chính sách được áp dụng cho các lượt tự đăng nhập sau\. Không thay đổi cờ cấu hình trên từng tài khoản\.|
|**Quy tắc nghiệp vụ**|TAXACC\-BR\-007|
|**Tiêu chí chấp nhận**|**AC\-01:** Chỉ Admin truy cập được\.<br>**AC\-02:** Tắt chính sách thì hệ thống không tự đăng nhập lại; tài khoản hết phiên chuyển Chưa kết nối và job SYNC ở Chờ phiên cho đến khi người dùng đăng nhập lại\.<br>**AC\-03:** Thay đổi chính sách không đổi 5 cờ luồng của tài khoản và không đổi cấu hình của SYNC\.|

##### Đặc tả giao diện

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=ZWZmOWE1NDNiMDgxMTU0MDljY2MyMGI3MzhhZGQwYWFfMjQwZjZiOTcyYTVhNzhiNTMxZDZhNDE0YjU3ZTJmMjFfSUQ6NzcxOTA2MzgyMzM2NTMxMjI1OV8xNzk3ODkzMDY2OjE3OTc5Nzk0NjZfVjM)



---

### 2\.9\. TAXACC\-UC\-008 – Khai báo ngày kê khai

#### TAXACC\-FR\-008: Hiển thị danh sách cấu hình ngày kê khai

##### Đặc tả chức năng

|Thuộc tính|Mô tả chi tiết|
|---|---|
|**Mã chức năng**|TAXACC\-FR\-008|
|**Tên chức năng**|Hiển thị danh sách cấu hình ngày kê khai|
|**Mô tả**|Hiển thị cấu hình khai báo ngày kê khai mà từng tài khoản thuế đang áp dụng; tìm kiếm; xem trước cấu hình; chọn nhanh các tài khoản cùng cấu hình\.|
|**Trigger**|Người dùng chọn Người dùng → Khai báo ngày kê khai\.|
|**Vai trò**|Admin đơn vị/ Agent\.|
|**Tiền điều kiện**|Đã đăng nhập mSMI\.|
|**Luồng chính**|**Bước 1:** Người dùng mở menu người dùng và chọn Khai báo ngày kê khai\.<br>**Bước 2:** Hệ thống lấy các tài khoản thuế trong phạm vi quản lý\.<br>**Bước 3:** Hệ thống hiển thị bảng "Tài khoản thuế" gồm STT, MST, Tên công ty, Tên cấu hình, Tự động update, Chức năng; mỗi dòng có ô tích chọn\.<br>**Bước 4:** Người dùng thao tác: tìm kiếm, sắp xếp, xem trước, tích chọn, hoặc chuyển sang FR\-009\.|
|**Luồng thay thế**|**AF\-01 – Tìm kiếm:** nhập vào ô lọc ở đầu cột Mã số thuế, Tên công ty hoặc Tên cấu hình → danh sách lọc theo giá trị nhập\. Cột Tự động update có ô lọc dạng tích chọn\.<br>**AF\-02 – Sắp xếp:** nhấn biểu tượng sắp xếp ở tiêu đề cột MST, Tên công ty, Tên cấu hình, Tự động update\.<br>**AF\-03 – Xem trước:** nhấn biểu tượng mắt ở một dòng → mở form chỉ đọc hiển thị cấu hình của tài khoản đó \(cờ tự động, tên cấu hình, bảng ngày kê khai theo loại hóa đơn\); chỉ có nút Đóng, các lựa chọn bị khóa\. Tài khoản chưa có cấu hình: xem trước hiển thị cấu hình mặc định\.<br>**AF\-04 – Chọn các tài khoản cùng cấu hình:** tích chọn vào tên một cấu hình → hệ thống tự tích chọn mọi tài khoản khác có cùng cấu hình\.<br>**AF\-05 – Sửa một tài khoản:** nhấn biểu tượng sửa ở tài khoản→ FR\-009 cho tài khoản đó\.<br>**AF\-06 – Khai báo nhiều tài khoản:** tích chọn nhiều tài khoản rồi nhấn Khai báo ngày kê khai → FR\-009\.|
|**Luồng ngoại lệ**|**EX\-01:** Không có quyền → không hiển thị menu/không cho truy cập\.<br>**EX\-02:** Không tải được dữ liệu → báo lỗi và cho tải lại\.<br>**EX\-03:** Không có kết quả tìm kiếm → danh sách rỗng\.<br>**EX\-04:** Nhấn Khai báo ngày kê khai khi chưa tích chọn tài khoản → thông báo yêu cầu chọn ít nhất một tài khoản\.|
|**Hậu điều kiện**|Chỉ hiển thị danh sách, không thay đổi dữ liệu\.|
|**Quy tắc nghiệp vụ**|TAXACC\-BR\-010|
|**Tiêu chí chấp nhận**|**AC\-01:** Danh sách chỉ gồm tài khoản thuế trong phạm vi quản lý của người dùng\.<br>**AC\-02:** Tài khoản chưa khai báo hiển thị Tên cấu hình trống\.<br>**AC\-03:** Tìm kiếm được theo MST, tên công ty, tên cấu hình\.<br>**AC\-04:** Xem trước hiển thị đúng cấu hình đã lưu và không cho sửa\.<br>**AC\-05:** Tích chọn một tên cấu hình thì mọi tài khoản cùng cấu hình được tích chọn\.<br>**AC\-06:** Người dùng không có quyền không truy cập được, kể cả khi gọi trực tiếp API\.|

##### Đặc tả giao diện – Danh sách

|Cột|Mô tả|Kiểu|Ghi chú|
|---|---|---|---|
|\(ô tích chọn\)|Chọn tài khoản; ô đầu cột chọn tất cả|Checkbox|Ô chọn tất cả: chọn theo kết quả đang lọc|
|STT|Số thứ tự|Integer||
|Mã số thuế|MST tài khoản thuế|String|Có ô lọc và sắp xếp|
|Tên công ty|Tên công ty|String|Có ô lọc và sắp xếp|
|Tên cấu hình|Tên cấu hình đang áp dụng|String \(link\)|Có ô lọc và sắp xếp; trống nếu chưa khai báo; nhấn để chọn nhóm cùng cấu hình|
|Tự động update|Cờ Tự động thêm ngày kê khai|Checkbox \(chỉ đọc\)|Có ô lọc và sắp xếp|
|Chức năng|Xem trước, Chỉnh sửa|Icon|Biểu tượng mắt và bút|
|Nút Khai báo ngày kê khai|Mở form cho các tài khoản đã tích chọn|Button|Góc trên bên phải bảng|

---

#### TAXACC\-FR\-009: Khai báo/Chỉnh sửa cấu hình ngày kê khai

##### Đặc tả chức năng

|Thuộc tính|Mô tả chi tiết|
|---|---|
|**Mã chức năng**|TAXACC\-FR\-009|
|**Tên chức năng**|Khai báo/Chỉnh sửa cấu hình ngày kê khai|
|**Mô tả**|Thiết lập cấu hình ngày kê khai cho một hoặc nhiều tài khoản thuế cùng lúc\. Mục đích: hóa đơn đồng bộ về được gán ngày kê khai tự động, báo cáo đúng kỳ\.|
|**Trigger**|Từ FR\-008: tích chọn một hoặc nhiều tài khoản rồi nhấn Khai báo ngày kê khai, hoặc nhấn biểu tượng bút trên một dòng\.|
|**Vai trò**|Admin đơn vị/ Agent\.|
|**Tiền điều kiện**|Có ít nhất một tài khoản được chọn; người dùng có quyền\.|
|**Luồng chính**<br>|**Bước 1:** Người dùng tích chọn tài khoản và nhấn Khai báo ngày kê khai\.<br>**Bước 2:** Hệ thống mở form "Khai báo ngày kê khai":<br>- Chọn 1 tài khoản hoặc nhiều tài khoản cùng 1 cấu hình: hiển thị cấu hình đã lưu<br>- Chọn nhiều tài khoản khác cấu hình: hiển thị cấu hình tài khoản được chọn đầu tiên\.<br>- Tài khoản được chọn chưa có cấu hình được lưu: sử dụng cấu hình mặc định của hệ thống\.<br>**Bước 3:** Người dùng tích/bỏ tích Tự động thêm ngày kê khai\. Hệ thống hiển thị dòng chú thích theo trạng thái\.<br>**Bước 4:** Người dùng nhập Tên cấu hình\.<br>**Bước 5:** Với từng dòng trong bảng Cấu hình, người dùng chọn "Ngày kê khai theo", giá trị ban đầu lấy theo mặc định của hệ thống\.<br>**Bước 6:** Người dùng nhấn Lưu\.<br>**Bước 7:** Hệ thống kiểm tra hợp lệ và hiển thị xác nhận ghi đè nội dung cấu hình cũ\.<br>**Bước 8: **Người dùng nhấn xác nhận\.<br>**Bước 9:** Hệ thống lưu cùng một cấu hình cho **tất cả** tài khoản đã tích chọn\.<br>**Bước 10:** Hệ thống thông báo thành công, đóng form, làm mới danh sách FR\-008\.|
|**Luồng thay thế**|**AF\-01 – Khôi phục mặc định:** nhấn Khôi phục mặc định → xóa mọi tùy chọn đã chọn trên form, đưa về cấu hình mặc định hệ thống cung cấp\. Chỉ có hiệu lực khi nhấn Lưu\.<br>**AF\-02 – Đóng:** nhấn Đóng → đóng form, không lưu\.<br>**AF\-03 – Bỏ tích Tự động thêm ngày kê khai:** vẫn lưu cấu hình; từ thời điểm lưu, hóa đơn về vẫn đồng bộ nhưng không được gán ngày kê khai\.<br>**AF\-04 – Sửa nhiều tài khoản cùng cấu hình:** tại FR\-008 tích chọn tên cấu hình \(tự chọn các tài khoản chung cấu hình\) → nhấn Khai báo ngày kê khai → sửa → Lưu; áp cho toàn bộ nhóm được chọn\.<br>**AF\-05 – Sửa một tài khoản trong nhóm cùng cấu hình:** chỉ tài khoản đó đổi cấu hình, các tài khoản còn lại giữ nguyên\.<br>**AF\-06 – Hủy Xác nhận khi lưu:** nhấn Hủy khi có Xác nhận ghi lưu đè cấu hình cũ →Đóng cửa sổ xác nhận, thông tin sửa cấu hình vẫn còn, không lưu cấu hình\.|
|**Luồng ngoại lệ**|**EX\-01:** Tên cấu hình khi lưu không hợp lệ \(trống/trùng\) → báo lỗi, không lưu\.<br>**EX\-0****2****:** Không có quyền → từ chối, báo lỗi\.|
|**Hậu điều kiện**|Cấu hình được lưu cho mọi tài khoản đã chọn\. Không thay đổi ngày kê khai của hóa đơn đã có \(cấu hình chỉ tác động hóa đơn đồng bộ về sau\)\. Không thay đổi cờ/ngày bắt đầu 5 luồng\.|
|**Quy tắc nghiệp vụ**|TAXACC\-BR\-010, 011|
|**Tiêu chí chấp nhận**|**AC\-01:** Chỉ người dùng có quyền mở được form\.<br>**AC\-02:** Xác nhận khi Lưu cho nhiều tài khoản → mọi tài khoản đã tích chọn có cùng Tên cấu hình, cờ và bảng căn cứ\.<br>**AC\-03:** Tích Tự động thêm ngày kê khai → hóa đơn đồng bộ về sau thời điểm lưu được gán ngày kê khai theo căn cứ của đúng tổ hợp loại hóa đơn/có mã/chiều\.<br>**AC\-04:** Bỏ tích → hóa đơn vẫn đồng bộ về, ngày kê khai để trống\.<br>**AC\-05:** Lưu cấu hình không làm đổi ngày kê khai của hóa đơn đã đồng bộ trước đó\.<br>**AC\-06:** Khôi phục mặc định đưa form về giá trị mặc định; không lưu nếu người dùng nhấn Đóng\.<br>**AC\-07:** Sau khi lưu, danh sách FR\-008 hiển thị Tên cấu hình và cờ mới của các tài khoản vừa lưu\.<br>**AC\-08:** Đồng bộ lại hóa đơn không đổi ngày kê khai đã gán\.<br>**AC\-09:** Lưu cấu hình ngày kê khai không phát sinh thông báo SYNC và không tạo job đồng bộ\.<br>Không xác nhận khi Lưu cho nhiều tài khoản Không lưu cấu hình, quay lại giao diện sửa thông tin cấu hình, các thông tin sửa cấu hình trước khi Xác nhận lưu vẫn còn\.|

##### Đặc tả giao diện 

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=NDMzZTk3MmM2NzQxY2MzM2VhNzJjOTM5YWIyMzVkNWRfMGQwMmU0MzY5YjAzOWJmN2U5ZDYwZWU1OWQ1ZjM1MWZfSUQ6NzcxOTA2NDgwMzYxMTg1NjY0Nl8xNzk3ODkzMDY2OjE3OTc5Nzk0NjZfVjM)

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=YzY4ODMxODZkZWI1N2FlNDVkODRmMjVmYzMyMWJhMTdfYjFmNjYxZjM0ZTljN2Q1NmNhYWYzODNlMDBmNjc5MTFfSUQ6NzcxOTA2NDQwNTM4NzgyNDkwNV8xNzk3ODkzMDY2OjE3OTc5Nzk0NjZfVjM)

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=OWZlMGZiZmNiZTdlOWRjYWM3ODI2NTg1M2MxMjEzZmFfY2FlODRkMTlkNmM4YmQxNjUyODNjZDk2NGMzYTk3NDdfSUQ6NzcxOTA2NTAzNDU0MTgxMzUyMl8xNzk3ODkzMDY2OjE3OTc5Nzk0NjZfVjM)

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=NjBjYTViNjQ0NzhhN2E3YzAyM2QxNzBhODhhNDgyZWNfYTQwYmY4OWJkNzljYmEwYWYwNjY2NWVmYjgzZjc2OWFfSUQ6NzcxOTA2NTE2MjU1MTk1NTIwOV8xNzk3ODkzMDY2OjE3OTc5Nzk0NjZfVjM)

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=MjhlMjJjZDc2MDAwODQ3MzA0N2IzYWUxYjI0Nzc1MWJfNzU3NzEwN2JiMjc5MTc3OTQ1N2MzMmUzYmI3ZGExMzJfSUQ6NzcxOTA2NTI0MzkwODg4NjI5MF8xNzk3ODkzMDY2OjE3OTc5Nzk0NjZfVjM)



![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=ZjFiZTc0MThlYWY5NWI3NTUyZGNmOGZhMzY5MGU3MmVfYThjYTc0YTVjM2Q4YTM2ZDYzM2MwYWNlMzFjNzk5NThfSUQ6NzcxOTA2NDQwOTkzNDU2NTEyNV8xNzk3ODkzMDY2OjE3OTc5Nzk0NjZfVjM)

|Tên trường|Mô tả|Kiểu dữ liệu|Bắt buộc|Quy tắc/giá trị hợp lệ|
|---|---|---|---|---|
|Tài khoản thuế|Tên công ty/MST của tài khoản \(các tài khoản\) được chọn|Text, chỉ đọc|–|Hiển thị danh sách tài khoản được chọn ở FR\-008 |
|Tự động thêm ngày kê khai|Bật gán ngày kê khai tự động cho hóa đơn đồng bộ về|Checkbox|Không<br>|Khi tích hiển thị chú thích \(xanh\): *"Khi tích chọn, từ giờ trở đi hóa đơn đồng bộ về sẽ tự động được gán ngày kê khai"*\. Khi bỏ tích hiển thị chú thích \(vàng\): *"Khi bỏ tích chọn, từ giờ trở đi hóa đơn sẽ không được tự động gán ngày kê khai"*|
|Tên cấu hình|Tên để theo dõi, quản lý|String|Có|Không trùng tên|
|Bảng Cấu hình|Mỗi dòng là một tổ hợp|Bảng|Có|Xem bên dưới|
|Nút Lưu|Lưu cho mọi tài khoản đã chọn|Button|–||
|Nút Khôi phục mặc định|Đưa form về mặc định|Button|–||
|Nút Đóng|Đóng form, không lưu|Button|–||

**Bảng Cấu hình** \(mỗi dòng\):

|Cột|Mô tả|Kiểu|Ghi chú|
|---|---|---|---|
|STT|Số thứ tự|Integer|Chỉ đọc|
|Loại hóa đơn|Mã loại hóa đơn \(1, 2, 3, …\)|String|Chỉ đọc|
|Tên loại hóa đơn|Tên loại hóa đơn tương ứng mã|String|Chỉ đọc|
|Có mã hay không|C = có mã; K = không mã|Enum|Chỉ đọc; hóa đơn có mã hoặc không có mã của CQT|
|Hóa đơn mua vào/Hóa đơn bán ra|Chiều hóa đơn|Enum|Chỉ đọc; mỗi loại hóa đơn × C/K có 2 dòng: mua vào, bán ra|
|Ngày kê khai theo|Căn cứ gán ngày kê khai|Dropdown|Ngày lập / Ngày cấp mã / Ngày ký |

Giá trị mặc định:

|Có mã|Chiều|Ngày kê khai theo mặc định|
|---|---|---|
|C|Mua vào|Ngày lập|
|C|Bán ra|Ngày cấp mã|
|K|Mua vào|Ngày ký|
|K|Bán ra|Ngày lập|

---

### 2\.10\. TAXACC\-UC\-009 – Tích hợp với SYNC

#### TAXACC\-FR\-010: Cung cấp phiên, cấu hình luồng và thông báo thay đổi cấu hình

##### Đặc tả chức năng

|Thuộc tính|Mô tả chi tiết|
|---|---|
|**Mã chức năng**|TAXACC\-FR\-010|
|**Tên chức năng**|Cung cấp phiên, cấu hình luồng và thông báo thay đổi cấu hình|
|**Mô tả**|API nội bộ để SYNC và các module nghiệp vụ đọc dữ liệu kết nối/cấu hình do TAXACC sở hữu; TAXACC chủ động thông báo SYNC khi cấu hình luồng thay đổi\. Không có giao diện người dùng\.|
|**Trigger**|\(1\) SYNC hoặc module nghiệp vụ gọi API\. <br>\(2\) TAXACC lưu thành công thay đổi cấu hình luồng \(FR\-002\)\.|
|**Vai trò**|Hệ thống\.|
|**Tiền điều kiện**|Bên gọi là thành phần nội bộ được cấp quyền kỹ thuật\. Tài khoản được yêu cầu tồn tại và thuộc phạm vi quản lý của TAXACC\. Thông tin xác thực CQT của tài khoản được lưu trữ theo TAXACC\-BR\-008\.|
|**Luồng chính**<br>|**Bước 1 – Nhận yêu cầu lấy cấu hình tài khoản:** TAXACC tiếp nhận yêu cầu từ module và xác định phạm vi tài khoản cần cung cấp thông tin\.<br>**Bước 2 – Trả cấu hình tài khoản:** TAXACC trả danh sách tài khoản theo phạm vi yêu cầu, bao gồm cả tài khoản ẩn nếu đáp ứng điều kiện lấy danh sách; kèm trạng thái kết nối, trạng thái phiên CQT, cờ và ngày bắt đầu của 5 luồng đồng bộ\.<br>**Bước 3 – Tiếp nhận yêu cầu lấy phiên CQT:** Khi nhận yêu cầu lấy phiên CQT cho một tài khoản, TAXACC kiểm tra tài khoản có phiên hợp lệ hay không\.<br>**Bước 4 – Trả phiên hiện có:** Nếu tài khoản có phiên hợp lệ, TAXACC trả phiên cho SYNC\. Không trả mật khẩu hoặc thông tin xác thực thô\.<br>**Bước 5 – Kiểm tra điều kiện tự động đăng nhập:** Nếu tài khoản chưa có phiên hợp lệ, TAXACC kiểm tra chính sách tự đăng nhập và điều kiện đăng nhập lại theo TAXACC\-BR\-007, mục 8\.2\.A của BRD\.<br>**Bước 6 – Thực hiện đăng nhập CQT:** Nếu đáp ứng điều kiện, TAXACC sử dụng thông tin xác thực đã lưu để đăng nhập CQT\. Việc xử lý CAPTCHA, số lượt thử lại và thời gian chờ tuân thủ TAXACC\-BR\-007\.<br>**Bước 7 – Trả kết quả phiên:**<br>- Nếu đăng nhập thành công, TAXACC lưu phiên hợp lệ và trả phiên cho SYNC\.<br>- Nếu đăng nhập không thành công hoặc không đủ điều kiện thực hiện, TAXACC trả kết quả không có phiên kèm trạng thái phù hợp\.|
|**Luồng thay thế**|**AF\-01:** Chính sách tự đăng nhập tắt hoặc không đáp ứng điều kiện đăng nhập lại: TAXACC không thực hiện đăng nhập CQT, trả kết quả không có phiên kèm trạng thái phù hợp\.<br>**AF\-02: **Sau khi FR\-002 lưu thành công thay đổi cấu hình thuộc trường hợp quy định tại TAXACC\-BR\-009, TAXACC gửi thông báo cho SYNC kèm dữ liệu thay đổi\.|
|**Luồng ngoại lệ**|**EX\-01:** Bên gọi không có quyền → từ chối\.<br>**EX\-03:** Thông báo thay đổi cấu hình gửi lỗi → ghi log, gửi lại; không hoàn tác cấu hình đã lưu\.|
|**Hậu điều kiện**|SYNC có đủ phiên và cấu hình để tạo job; TAXACC không tạo job\.|
|**Quy tắc nghiệp vụ**|TAXACC\-BR\-002, 005, 008, 009, 010, 011;<br>SYNC\-BR\-003, 013, 014, 016|
|**Tiêu chí chấp nhận**|**AC\-01:** API không bao giờ trả mật khẩu hoặc thông tin xác thực thô\.<br>**AC\-02:** Danh sách trả tài khoản theo phạm vi được cấp quyền gồm cả tài kho nếu tài khoản đáp ứng điều kiện lấy danh sách\.<br>**AC\-03:** Dữ liệu trả phải bao gồm trạng thái kết nối, trạng thái phiên CQT, cờ bật/tắt và ngày bắt đầu của 5 luồng đồng bộ theo cấu hình mới nhất đã được lưu thành công tại FR\-002\.<br>**AC\-04: **Việc lấy danh sách tài khoản/cấu hình 5 luồng không phụ thuộc vào việc tài khoản có phiên CQT hợp lệ hay không\. TAXACC vẫn trả cấu hình khi tài khoản chưa có phiên hoặc đăng nhập CQT thất bại\.<br>**AC\-05: **Nếu tài khoản có phiên CQT hợp lệ, TAXACC trả phiên hiện tại cho SYNC và không thực hiện đăng nhập CQT lại\.<br>**AC\-06: **Nếu tài khoản chưa có phiên hợp lệ, TAXACC chỉ thực hiện tự động đăng nhập khi chính sách tự đăng nhập được bật và tài khoản đáp ứng điều kiện đăng nhập lại<br>**AC\-07:** Khi FR\-002 lưu thành công thay đổi cấu hình luồng, TAXACC gửi thông báo cho SYNC, bao gồm định danh tài khoản và các trường cấu hình cần thiết để SYNC nhận biết thay đổi\.<br>**AC\-08:** Tắt cờ do đăng xuất CQT \(FR\-004\) không phát sinh job bù\.<br>**AC\-09:** Ngày kê khai tự động chỉ có thể đọc qua API, không module nào khác sửa cấu hình ngày kê khai\.|

##### Đặc tả dữ liệu vào/ra

|API|Bên gọi|Đầu vào|Đầu ra|
|---|---|---|---|
|Lấy phiên hợp lệ|SYNC|Mã tài khoản|Phiên hợp lệ hoặc "không có phiên"; trạng thái tài khoản|
|Lấy tài khoản và cấu hình luồng|SYNC|Mã tài khoản, luồng|Danh sách tài khoản \(gồm cả ẩn\), cờ và ngày bắt đầu của luồng|
|Đọc điều kiện tài khoản|INVOIC, TBSS<br>|Mã tài khoản|Trạng thái kết nối, cờ và ngày bắt đầu từng luồng|
|Đọc cấu hình ngày kê khai|SYNC<br>|Mã tài khoản|Cờ Tự động thêm ngày kê khai, bảng căn cứ |
|Thông báo thay đổi cấu hình|TAXACC → SYNC|Tài khoản, luồng, cờ và ngày cũ/mới|Xác nhận đã nhận|

---

## 3\. Yêu cầu phi chức năng

|Mã|Yêu cầu/ràng buộc|Phạm vi áp dụng|
|---|---|---|
|NFR\-01|Mật khẩu CQT mã hóa đối xứng khi lưu; khóa mã hóa đặt trong kho bí mật riêng; không trả mật khẩu qua API, không ghi log|FR\-002, FR\-003, FR\-010<br>|
|NFR\-02|Quyền truy cập kiểm tra theo vai trò và phạm vi tài khoản ở phía server, không chỉ ẩn thao tác trên giao diện|FR\-001…FR\-010|
|NFR\-03|Không để trạng thái lưu một phần khi lưu cấu hình cho nhiều tài khoản \(FR\-009\): lưu tất cả hoặc không lưu|FR\-009<br>|
|NFR\-04|Thông báo thay đổi cấu hình sang SYNC không được mất; có cơ chế ghi nhận và gửi lại \(Q\-19\)|FR\-002, FR\-010|
|NFR\-05|Có log thao tác: đăng nhập/đăng xuất CQT, đổi cấu hình 5 luồng, đổi cấu hình ngày kê khai \(ai, khi nào, giá trị cũ/mới\); không ghi mật khẩu/token\. Đề xuất BA, chưa có trong v0\.1|FR\-002…FR\-004, FR\-009|
|NFR\-06|Danh sách phân trang, tìm kiếm theo cột ở phía server; chỉ tiêu thời gian chưa xác định|FR\-001, FR\-010|

---

## 4\. Ghi chú trạng thái và mã lỗi

### 4\.1\. Trạng thái tài khoản

|Ưu tiên|Điều kiện|Trạng thái|
|---|---|---|
|1|Mật khẩu đã hết hạn|Mật khẩu hết hạn|
|2|Có phiên/token hợp lệ|Đã kết nối|
|3|Không có token|Chưa kết nối|

Trạng thái suy ra từ thông tin tài khoản; không phải kết quả kiểm tra phiên CQT theo thời gian thực\.

### 4\.2\. Loại hóa đơn

|Ký hiệu mẫu số|Loại hóa đơn/chứng từ|
|---|---|
|1|Hóa đơn điện tử giá trị gia tăng|
|2|Hóa đơn điện tử bán hàng|
|3|Hóa đơn điện tử bán tài sản công|
|4|Hóa đơn điện tử bán hàng dự trữ quốc gia|
|5|Hóa đơn điện tử khác \(tem, vé, thẻ, phiếu thu điện tử, chứng từ điện tử có tên gọi khác\)|
|6|Phiếu xuất kho kiêm vận chuyển nội bộ điện tử|
|6|Phiếu xuất kho hàng gửi bán đại lý điện tử|
|7|Hóa đơn thương mại điện tử|
|8|Hóa đơn điện tử giá trị gia tăng tích hợp biên lai thu thuế, phí, lệ phí|
|9|Hóa đơn điện tử bán hàng tích hợp biên lai thu thuế, phí, lệ phí|



