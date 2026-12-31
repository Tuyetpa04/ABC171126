# FS\_REPORT

# FS – REPORT

# SOFTWARE REQUIREMENT SPECIFICATION \(SRS/FS\)

**Module REPORT – Báo cáo Thuế, Tờ khai 01/GTGT \& Kết xuất Kế toán \(mSMI v2\.0\)**

|XEM XÉT VÀ PHÊ DUYỆT|Tên và chức vụ|Ngày|
|---|---|---|
|Tạo bởi|**BA**|01/12/2026|
|Xét duyệt bởi|||

**Lịch sử thay đổi**

|Phiên bản|Ngày|Mô tả thay đổi|Người thực hiện|Trạng thái|
|---|---|---|---|---|
|v0\.1|01/12/2026|Tạo mới FS module REPORT từ BRD – REPORT \(V0\.1\)|BA|Draft|
|v0\.2|31/12/2026|Cập nhật mẫu tờ khai 01/GTGT theo kỳ; bổ sung ma trận chỉ tiêu và quan hệ phụ thuộc theo TT89/2026/TT-BTC; cập nhật công thức [41] = -X|BA|Draft|

---

# 1\. Tổng quan

## 1\.1\. Mục đích

Đặc tả chi tiết chức năng module REPORT của mSMI v2\.0 để đội phát triển \(BE/FE\) và kiểm thử có thể triển khai và nghiệm thu\. Tài liệu cụ thể hóa 14 chức năng \(REPORT\-FR\-001 … REPORT\-FR\-014\) trong BRD\.

## 1\.2\. Phạm vi

|UC ID|Use Case|Chức năng nghiệp vụ \(FR\)|
|---|---|---|
|REPORT\-UC\-001|Tra cứu bảng kê mua vào/bán ra|REPORT\-FR\-001: Tra cứu bảng kê hóa đơn mua vào/ bán ra\.<br>REPORT\-FR\-002: Xuất Excel bảng kê\.|
|REPORT\-UC\-002|Quản lý tờ khai 01/GTGT<br>|REPORT\-FR\-003: Quản lý hồ sơ kê khai\. <br>REPORT\-FR\-004: Lập tờ khai 01/GTGT <br>REPORT\-FR\-005: Chỉnh sửa và tính lại chỉ tiêu <br>REPORT\-FR\-006: Lưu tờ khai và tải XML <br>REPORT\-FR\-007: Xóa tờ khai\.|
|REPORT\-UC\-003|Kết xuất bảng kê theo phần mềm kế toán|REPORT\-FR\-008: Kết xuất bảng kê PMKT <br>REPORT\-FR\-009: Quản lý cấu hình bảng kê|
|REPORT\-UC\-004|Tra cứu hóa đơn mua vào bị thay thế/điều chỉnh|REPORT\-FR\-010: Hóa đơn mua vào bị thay thế/điều chỉnh|
|REPORT\-UC\-005|Theo dõi biểu đồ mua – bán|REPORT\-FR\-011: Biểu đồ hóa đơn mua – bán|
|REPORT\-UC\-006|Theo dõi tình trạng doanh nghiệp|REPORT\-FR\-012: Báo cáo tổng hợp tình trạng doanh nghiệp<br>REPORT\-FR\-013: Danh sách chi tiết doanh nghiệp|
|REPORT\-UC\-007|Theo dõi tình hình sử dụng|REPORT\-FR\-014: Báo cáo tình hình sử dụng|

## 1\.3\. Tài liệu tham chiếu

|Tài liệu|Ghi chú|
|---|---|
|BRD – REPORT \(V0\.1\)|Căn cứ chính của FS này|
|HDSD mSMI v1 – mục "Báo cáo" \(`HDSD_báo_cáo.docx`\)|Đối chiếu hiện trạng v1 \(bộ lọc, giá trị tình trạng doanh nghiệp, "Kiểm tra lại"\)|
|AS\-IS: luồng REPORT\-01…07, quy tắc R\-RPT\-001…018, phụ thuộc BE/API|Hiện trạng FE |

## 1\.4\. Thuật ngữ

|Thuật ngữ|Giải thích|
|---|---|
|EU|Người dùng cuối \(kế toán viên, đại lý thuế…\)|
|HĐ MTT|Hóa đơn khởi tạo từ máy tính tiền|
|PMKT|Phần mềm kế toán|
|Tài khoản thuế|Tài khoản kết nối cổng HĐĐT của CQT, định danh theo MST \(module TAXACC\)|
|Hồ sơ kê khai|Thông tin đơn vị, cơ quan thuế, đại lý thuế dùng chung cho các tờ khai 01/GTGT của một tài khoản thuế|
|Ngày kê khai|Ngày/kỳ kê khai gán cho hóa đơn tại INVOIC|
|KCT / KKKNT|Không chịu thuế / Không kê khai, tính nộp thuế GTGT|
|NNT|Người nộp thuế|
|CQT|Cơ quan thuế|

## 1\.5\. Quy ước chung của màn hình tra cứu \(áp dụng REPORT\-FR\-001, REPORT\-FR\-008, REPORT\-FR\-010\)

Các màn hình tra cứu/kết xuất dùng chung các quy tắc sau; từng FR chỉ nêu phần khác biệt\.

**Bộ lọc dùng chung**

|Trường|Kiểu|Giá trị / hành vi|Ghi chú|
|---|---|---|---|
|Tài khoản thuế|Dropdown, chọn 1, bắt buộc|Danh sách tài khoản thuế EU được phép \(theo phân quyền MST\)|Chiều mua vào/bán ra xác định theo tài khoản \(BR\-001\)|
|Báo cáo theo ngày|Dropdown|REPORT\-FR\-001, REPORT\-FR\-010: cố định "Ngày lập hóa đơn"\. REPORT\-FR\-008: chọn "Ngày lập hóa đơn" hoặc "Ngày kê khai hóa đơn"||
|Chọn kỳ|Dropdown|Chọn kỳ → tự điền Từ ngày/Đến ngày\.|Hôm nay, Tuần này, Tuần trước, Tháng này, Tháng trước, Quý này, Quý trước, Năm nay, Năm trước, 6 tháng đầu năm, 6 tháng cuối năm, Tháng 1, Tháng 2, Tháng 3, Tháng 4, Tháng 5, Tháng 6, Tháng 7, Tháng 8, Tháng 9, Tháng 10, Tháng 11, Tháng 12, Quý I, Quý II, Quý III, Quý IV\.|
|Từ ngày / Đến ngày|Date|Đến ngày mặc định = ngày hiện tại; Từ ngày tính lùi từ Đến ngày theo kỳ; sửa tay → xóa giá trị "Chọn kỳ"||
|Ký hiệu mẫu số hóa đơn|Multi\-select|Để trống = tất cả||
|Ký hiệu hóa đơn|Textbox|Để trống = tất cả\.||
|Trạng thái hóa đơn|Multi\-select|Hóa đơn mới, thay thế, điều chỉnh, bị thay thế, bị điều chỉnh, bị hủy \(theo trạng thái nghiệp vụ `tthai` của INVOIC\)\. Để trống = tất cả|Danh mục trạng thái do INVOIC sở hữu|
|Kết quả kiểm tra|Dropdown|Hợp lệ, Cảnh báo\. Để trống = tất cả|Giá trị do RISK/INVOIC cung cấp|
|Nhãn hóa đơn|Multi\-select|Danh mục nhãn của INVOIC\. Để trống = tất cả||
|Nút **Nhận**|Button|Thực hiện tra cứu theo điều kiện hiện tại||
|Nút **Export Excel / Kết xuất**|Button|Xuất file theo FR tương ứng||

**Quy ước chung**

- Chưa chọn tài khoản thuế → không tra cứu; hiển thị danh sách rỗng, không gọi lấy dữ liệu \(đối chiếu AS\-IS R\-RPT\-001\)\.

- Từ ngày \> Đến ngày → chặn tra cứu, thông báo **"Từ ngày không được lớn hơn Đến ngày"\.**

- Thay đổi điều kiện lọc → chưa tra cứu lại cho đến khi EU nhấn **Nhận**; danh sách luôn ứng với lần Nhận gần nhất\.

- Điều kiện lọc áp dụng thống nhất cho danh sách và file Excel \(BR\-004, BR\-006\); Excel dựa trên lần Nhận gần nhất, tối đa 10\.000 dòng \(BR\-004\)\.

- Không có dữ liệu → hiển thị "Không có dữ liệu"; không được hiểu là doanh nghiệp không có hóa đơn\.

- Danh sách phân trang\. mặc định 20 dòng/trang; hiển thị tổng số bản ghi, cho dổi số lượng bản ghi tối đa 1 trang \(20,50,100\) tương tự INVOIC\.

- Trạng thái hóa đơn và kết quả kiểm tra hiển thị theo INVOIC/RISK; hóa đơn đã ẩn cảnh báo hiển thị là **Hợp lệ** \(BR\-007\)\. REPORT không tự tính lại\.

---

# 2\. Yêu cầu chức năng

## 2\.1\. REPORT\-UC\-001: Tra cứu bảng kê mua vào/bán ra

### REPORT\-FR\-001 – Tra cứu bảng kê hóa đơn mua vào/bán ra

|Thuộc tính|Mô tả chi tiết|
|---|---|
|**Mã chức năng**|REPORT\-FR\-001 \(REPORT\-UC\-001\)|
|**Tên chức năng**|Tra cứu bảng kê hóa đơn mua vào / bán ra|
|**Mô tả ngắn**|Tra cứu danh sách hóa đơn mua vào hoặc bán ra \(gồm HĐ MTT\) của tài khoản thuế theo kỳ/khoảng ngày và điều kiện lọc; hiển thị thông tin hóa đơn, kết quả kiểm tra và thông tin quản lý\.|
|**Trigger**|EU vào **Báo cáo → Bảng kê hóa đơn mua vào** hoặc **Báo cáo → Bảng kê hóa đơn bán ra**\.|
|**Vai trò / Quyền hạn**|Kế toán viên, Đại lý \(có quyền xem tài khoản thuế\)\.|
|**Pre\-conditions**|EU đã đăng nhập; có ít nhất một tài khoản thuế được phân quyền; INVOIC đã đồng bộ hóa đơn\.|
|**Luồng chính**|**B1:** EU mở màn hình mua vào hoặc bán ra\.<br>**B2:** Hệ thống hiển thị danh sách tài khoản thuế\.<br>**B3:** EU chọn tài khoản thuế\.<br>**B4:** EU chọn Lọc dữ liệu và thêm các điều kiện lọc\.<br>**B5:** EU nhấn **Nhận**\.<br>**B6:** Hệ thống lấy hóa đơn của đúng chiều \(mua vào/bán ra\), thuộc tài khoản thuế, ngày lập hóa đơn trong khoảng và thỏa bộ lọc; gồm HĐ thường và HĐ MTT\.<br>**B7:** Hệ thống hiển thị danh sách \(bảng cột bên dưới\)\.|
|**Luồng ngoại lệ**|**EX\-01 \(B5\):** Từ ngày \> Đến ngày → quy ước chung mục 1\.5\.<br>**EX\-02 \(B6\):** không có hóa đơn → quy ước chung mục 1\.5\.<br>**EX\-03 \(B6\):** lỗi hệ thống/API → thông báo lỗi chung, giữ nguyên điều kiện lọc\.|
|**Luồng thay thế**|**AF\-01:** EU sửa Từ/Đến ngày → xóa giá trị "Chọn kỳ"\.<br>**AF\-02:** EU để trống bộ lọc đa giá trị → lấy tất cả\.|
|**Post\-conditions**|Danh sách hóa đơn hiển thị đúng điều kiện lọc\.|
|**Phản hồi hệ thống**|Thành công: bảng dữ liệu \+ tổng số bản ghi\. Thất bại: thông báo lỗi\.|
|**Quy tắc nghiệp vụ**|BR\-001, 002, 003, 005, 006, 007; quy ước chung mục 1\.5\.|
|**Tiêu chí chấp nhận**|**AC\-01:** Màn hình mua vào chỉ trả hóa đơn mua vào; màn hình bán ra chỉ trả hóa đơn bán ra\.<br>**AC\-02:** Kết quả gồm cả HĐ thường và HĐ MTT\.<br>**AC\-03:** Chọn kỳ tự điền Từ/Đến ngày; sửa ngày thì "Chọn kỳ" bị xóa\.<br>**AC\-04:** Bộ lọc đa giá trị để trống trả tất cả\.<br>**AC\-05:** Hóa đơn đã ẩn cảnh báo hiển thị "Hợp lệ"; hóa đơn "Cảnh báo" hiển thị chi tiết vi phạm ở cột Kết quả kiểm tra\.|

**Cột danh sách**

|Nhóm|Cột|Ghi chú|
|---|---|---|
|Hóa đơn|STT, Ngày kê khai, Ký hiệu, Ngày hóa đơn, Số hóa đơn||
|Đối tác|Tên khách hàng \(bán ra\) / Tên người bán \(mua vào\), Địa chỉ, MST|Cột đổi tên theo chiều|
|Giá trị|Tổng tiền hàng, Tổng tiền chiết khấu, Tổng tiền trước thuế, Tổng tiền thuế, Tổng tiền phí, Tổng tiền thanh toán|Định dạng số, phân tách hàng nghìn|
|Thanh toán|Tiền tệ, Tỷ giá, Hình thức thanh toán||
|Phát hành|Trạng thái, Ngày ký, Mã tra cứu||
|Kiểm tra \& quản lý|Kết quả kiểm tra, Cảnh báo, Nhãn, Diễn giải, Ghi chú, Thông tin liên quan|"Thông tin liên quan" lấy từ INVOIC \(ví dụ hóa đơn thay thế/điều chỉnh, thông báo sai sót\)|

#### **Mô tả giao diện:**

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=ZWJiNzNjNTJlZmQzODRlOWNkYmJjMzdkZTdjMGUxM2FfMjQzNjc2NmFiMTNlOTg1ZjZjZDI2MzlkMzdiNjI5Y2RfSUQ6NzcxNDI0NTU0MTAzMDI2ODY5MF8xNzk2MzU3NTE5OjE3OTY0NDM5MTlfVjM)

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=YjgwOWRlZGI4Y2Q0NWM4ZjI2ZTQ0OGIwNzUxNzdlNzJfOWZlNjU1YTYyN2ViMjgyYTM4N2Y0Nzc5YzY4ZjMxYjdfSUQ6NzcxNDI0NTU0MDcwMzEyOTM1NV8xNzk2MzU3NTE5OjE3OTY0NDM5MTlfVjM)

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=MTQ0YjZjYzNhODc4MjQyOTY4MzlkZjE0YWZmNjk0MjZfMWE4YzQwMTAyYTdhMzI5ZTc5MzlkNzI0ODBjZjg2ZTdfSUQ6NzcxNDI0NTUzOTQxOTY3MjMzNF8xNzk2MzU3NTE5OjE3OTY0NDM5MTlfVjM)

---

### REPORT\-FR\-002 – Xuất Excel bảng kê

|Thuộc tính|Mô tả chi tiết|
|---|---|
|**Mã chức năng**|REPORT\-FR\-002 \(REPORT\-UC\-001\)|
|**Tên chức năng**|Xuất Excel bảng kê mua vào/bán ra|
|**Mô tả ngắn**|Kết xuất danh sách hóa đơn đang hiển thị ra file Excel theo các cột đang hiển thị và điều kiện lọc hiện tại\.|
|**Trigger**|EU nhấn **Kết xuất Excel** tại màn hình REPORT\-FR\-001\.|
|**Vai trò / Quyền hạn**|Như REPORT\-FR\-001\.|
|**Pre\-conditions**|Đã thực hiện tra cứu \(REPORT\-FR\-001\) và có tài khoản thuế được chọn\.|
|**Luồng chính**|**B1:** EU nhấn Export Excel\.<br>**B2:** Hệ thống lấy **toàn bộ** hóa đơn thỏa điều kiện của lần Nhận gần nhất \(không chỉ trang hiện tại\)\.<br>**B3:** Hệ thống tạo file Excel với các cột đang hiển thị, đúng thứ tự\.<br>**B4:** Trình duyệt tải file về thiết bị\.|
|**Luồng ngoại lệ**|**EX\-01 \(B2\):** không có dữ liệu → thông báo **"Không có dữ liệu để xuất"**, không tạo file\.<br>**EX\-02 \(B3\):** vượt giới hạn số dòng → chỉ xuất 10\.000 dòng đầu và thông báo cho EU \(BR\-004\)<br>**EX\-03:** lỗi tạo file → thông báo lỗi\.|
|**Post\-conditions**|File Excel khớp với danh sách theo điều kiện lọc\.|
|**Quy tắc nghiệp vụ**|BR\-004, BR\-006\.|
|**Tiêu chí chấp nhận**|**AC\-01:** Số dòng và giá trị file Excel khớp với danh sách sau lọc \(kể cả các trang không hiển thị\)\.<br>**AC\-02:** Tên cột và thứ tự cột trong file giống danh sách trên màn hình\.<br>**AC\-03:** Kết quả vượt 10\.000 dòng thì file chỉ có 10\.000 dòng đầu và EU được thông báo\.|

#### **Mô tả giao diện:**

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=NDNkNDhmYjZjODI4Y2E1OTFhOWU5MmE2NzI0NWQ1OWVfZDQ5ODE5ZDRmYTViNDgzOGQwZDQ3NmNhMWM2ZWExNjFfSUQ6NzcxNDI0NTUzOTM2NTIxMTkwN18xNzk2MzU3NTE5OjE3OTY0NDM5MTlfVjM)

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=ZTEyZTlhYjBlZTVkNzBkZGJmNDI1NjUyZTk2YjMyMzhfOTYzMGM4MjVhMjdlM2FjZmYxMDNmNTY4ZjkzM2E2MTdfSUQ6NzcxNDI0NTUzOTM0MDAyOTcxMF8xNzk2MzU3NTE5OjE3OTY0NDM5MTlfVjM)

---

## 2\.2\. REPORT\-UC\-002: Quản lý tờ khai 01/GTGT

### REPORT\-FR\-003 – Quản lý hồ sơ kê khai

|Thuộc tính|Mô tả chi tiết|
|---|---|
|**Mã chức năng**|REPORT\-FR\-003 \(REPORT\-UC\-002\)|
|**Tên chức năng**|Tạo / cập nhật hồ sơ kê khai|
|**Mô tả ngắn**|EU khai báo thông tin NNT/đại lý thuế để hệ thống tự điền vào tờ khai 01/GTGT\.|
|**Trigger**|EU vào **Báo cáo → Tờ khai thuế 01/GTGT**\.|
|**Vai trò / Quyền hạn**|Kế toán viên, Đại lý\.|
|**Pre\-conditions**|Có tài khoản thuế được chọn\.|
|**Luồng chính**|**B1:** EU chọn tài khoản thuế tại màn hình tờ khai\.<br>**B2:** EU chọn **Hồ sơ kê khai thuế**\.<br>**B3:** Hệ thống kiểm tra hồ sơ kê khai của tài khoản\.<br>**B4:** Có hồ sơ → hiển thị để cập nhật; chưa có → hiển thị form tạo mới\.<br>**B5:** Hệ thống tự điền MST \(chỉ đọc\), Người nộp thuế, Địa chỉ trụ sở từ tài khoản thuế \.<br>**B6:** EU nhập/chọn các trường còn lại, gồm Xã/Phường/Đặc khu và Tỉnh/Thành phố; Xã/Phường/Đặc khu không bắt buộc, Tỉnh/Thành phố bắt buộc; nhấn **Lưu**\.<br>**B7:** Hệ thống kiểm tra trường bắt buộc và lưu hồ sơ\.|
|**Luồng ngoại lệ**|**EX\-01 \(B6\):** thiếu trường bắt buộc → báo lỗi tại trường, không lưu\.<br>**EX\-02 \(B4\):** thông tin tài khoản thuế chưa có địa chỉ/tên → cho phép EU nhập tay\.|
|**Post\-conditions**|Hồ sơ kê khai được lưu và dùng cho mọi tờ khai của tài khoản thuế\.|
|**Quy tắc nghiệp vụ**|BR\-001, BR\-008\.|
|**Tiêu chí chấp nhận**|**AC\-01:** Mỗi tài khoản thuế chỉ có một hồ sơ\.<br>**AC\-02:** MST, Người nộp thuế, Địa chỉ trụ sở tự điền\.<br>**AC\-03:** Địa chỉ trụ sở và Tỉnh/Thành phố là trường bắt buộc; Xã/Phường/Đặc khu không bắt buộc\.<br>**AC\-04:** Hồ sơ không có trường Quận/Huyện\.<br>**AC\-05:** Không lưu được khi thiếu trường bắt buộc\.|

#### **Mô tả giao diện:**

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=NjNhMmFkMmE2YzU5ZTliZTY1YTM5YjMwZWRkY2Y4ZTRfZmEwMWYzNDY2NmEzZTA5YzhlMzE2ZTg2NzE5MTZmZjNfSUQ6NzcxNDI0NTUzOTE3MjI1NzU1NF8xNzk2MzU3NTE5OjE3OTY0NDM5MTlfVjM)

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=MDk0MDRiMTZiM2MyNWMwZGI5YTU2YzAyNzUwZDUzNjhfY2Q4Y2RhY2Y5Y2U5ZjdlZjE5ODhhZDIzN2YwOGNlYjNfSUQ6NzcxNDI0NTUzOTcwNDkxNzc3OF8xNzk2MzU3NTE5OjE3OTY0NDM5MTlfVjM)

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=MjM3NzQ4NWUwMDQ1YjA5ZDg0YzMxNTg3MTU2NzFhMzFfNGQ5YjIwMzE2ZThkNjA5YWIyZTcyNTNiMGU0NzAyMjVfSUQ6NzcxNDI0NTU0MDcwMzE0NTczOV8xNzk2MzU3NTE5OjE3OTY0NDM5MTlfVjM)

**Trường hồ sơ kê khai**

|Trường|Bắt buộc|Cách lấy|Ghi chú|
|---|---|---|---|
|MST|Có|Tự động|Chỉ đọc|
|Người nộp thuế|Có|Tự động||
|Địa chỉ trụ sở|Có|Tự động||
|Xã/Phường/Đặc khu|Không|EU nhập/chọn||
|Tỉnh/Thành phố|Có|EU nhập/chọn||
|Điện thoại, Fax, Email|Không|EU nhập|Email: kiểm tra định dạng|
|Ngành nghề kinh doanh chính|Có|EU nhập/chọn||
|Người ký tờ khai|Không|EU nhập||
|Cơ quan thuế cấp cục|Có|EU chọn/nhập|Danh mục CQT \(AS\-IS: `report/tax-authorities`\)|
|Cơ quan thuế quản lý|Có|EU chọn/nhập||
|Số hợp đồng, Ngày hợp đồng đại lý thuế|Không|EU nhập||
|Tên đại lý thuế, MST đại lý thuế, Nhân viên đại lý thuế, Chứng chỉ hành nghề số|Không|EU nhập||

---

### REPORT\-FR\-004 – Lập tờ khai 01/GTGT

|Thuộc tính|Mô tả chi tiết|
|---|---|
|**Mã chức năng**|REPORT\-FR\-004 \(REPORT\-UC\-002\)|
|**Tên chức năng**|Lập tờ khai 01/GTGT|
|**Mô tả ngắn**|EU chọn kỳ tính thuế và căn cứ ngày; hệ thống tự xác định mẫu 01/GTGT theo kỳ, sau đó tổng hợp hóa đơn mua vào/bán ra theo ma trận chỉ tiêu tương ứng. Phụ lục đi kèm được xác định theo mẫu tờ khai đã chọn\.|
|**Trigger**|EU nhấn **Thêm tờ khai** tại danh sách tờ khai\.|
|**Vai trò / Quyền hạn**|Kế toán viên, Đại lý\.|
|**Pre\-conditions**|Đã chọn tài khoản thuế; đã có hồ sơ kê khai \(nếu chưa, yêu cầu tạo trước\)\.|
|**Luồng chính**|**B1:** EU nhấn Thêm tờ khai\.<br>**B2:** Hệ thống hiển thị form chọn kỳ\.<br>**B3:** EU chọn loại kỳ tính thuế \(tháng/quý\), tháng hoặc quý và năm; hệ thống tự xác định mẫu tờ khai theo kỳ, EU không chọn mẫu tờ khai\.<br>**B4:** EU chọn có/không đính kèm phụ lục theo mẫu tờ khai đã được xác định. Với mẫu theo TT80/2021/TT-BTC, phụ lục là PL 43/2022/QH15; với mẫu theo TT89/2026/TT-BTC, phụ lục áp dụng theo quy định của mẫu mới\.<br>**B5:** EU chọn căn cứ ngày: Ngày lập hóa đơn hoặc Ngày kê khai hóa đơn\.<br>**B6:** EU nhấn **Đồng ý**\.<br>**B7:** Hệ thống lấy hóa đơn mua vào và bán ra của tài khoản thuế trong kỳ theo căn cứ ngày đã chọn, áp dụng điều kiện BR\-013\.<br>**B8:** Hệ thống kiểm tra dữ liệu hóa đơn trong kỳ, xác định hóa đơn có đủ dữ liệu cần thiết để tổng hợp tờ khai hay không \(xem EX\-02\)\.<br>**B9:** Hệ thống tự tổng hợp chỉ tiêu theo ma trận tương ứng với mẫu tờ khai đã xác định tại mục 3\.<br>**B10:** Hệ thống hiển thị màn hình tờ khai theo mẫu đã xác định; hiển thị tab phụ lục tương ứng nếu EU có chọn\.<br>|
|**Luồng ngoại lệ**|**EX\-01 \(B7\):** không có hóa đơn trong kỳ → vẫn mở tờ khai với các chỉ tiêu bằng 0; EU có thể tích \[21\]\.<br>**EX\-02 \(B8\):** có hóa đơn thiếu dữ liệu thực sự cần thiết để xác định một chỉ tiêu hoặc nội dung kê khai cụ thể → hệ thống cảnh báo, hiển thị danh sách hóa đơn thiếu (số hóa đơn, ký hiệu, lý do) để EU kiểm tra. Hệ thống vẫn mở tờ khai; hóa đơn có đủ dữ liệu cần thiết vẫn được tổng hợp, phần dữ liệu không đủ căn cứ không được tự suy đoán hoặc tự tạo giá trị. Hóa đơn lập bằng bảng tổng hợp (BTH) không có dữ liệu chi tiết vẫn được xử lý theo dữ liệu hiện có; riêng việc không có chi tiết không được xem là thiếu dữ liệu và không làm chặn mở/lập tờ khai. Việc chưa có tệp XML không tự động làm hóa đơn bị xem là thiếu dữ liệu.|
|**Luồng thay thế**|**AF\-01:** EU đóng form → không tạo tờ khai\.<br>**AF\-02:** EU không chọn phụ lục → chỉ có tab Tờ khai\.<br>**AF\-03:** Mẫu tờ khai được xác định theo kỳ: TT80/2021/TT-BTC áp dụng đến hết kỳ tháng 10/2026 và các kỳ quý trước quý IV/2026; TT89/2026/TT-BTC áp dụng từ kỳ tháng 11/2026 và kỳ quý IV/2026 trở đi\.|
|**Post\-conditions**|Tờ khai hiển thị với các chỉ tiêu đã tổng hợp theo mẫu được xác định, **chưa lưu** cho đến khi EU nhấn Lưu\.|
|**Quy tắc nghiệp vụ**|BR\-008, 009, 010, 013, 015\.|
|**Tiêu chí chấp nhận**|**AC\-01:** Chọn "Ngày lập hóa đơn" thì chỉ hóa đơn có ngày lập trong kỳ được tổng hợp; chọn "Ngày kê khai" thì dùng ngày kê khai đã gán tại INVOIC\.<br>**AC\-02:** Kỳ quý lấy đủ 3 tháng của quý\.<br>**AC\-03:** Hệ thống tự xác định mẫu theo kỳ; EU không được chọn mẫu tờ khai\.<br>**AC\-04:** Kỳ tháng đến hết tháng 10/2026 và kỳ quý trước quý IV/2026 dùng mẫu TT80/2021/TT-BTC; kỳ tháng từ tháng 11/2026 và kỳ quý IV/2026 trở đi dùng mẫu TT89/2026/TT-BTC\.<br>**AC\-05:** Các chỉ tiêu được tổng hợp theo đúng ma trận của mẫu tờ khai đã xác định tại mục 3\.<br>**AC\-06:** Lập được nhiều tờ khai cùng kỳ, không báo trùng kỳ\.<br>**AC\-07:** Hóa đơn đã gán hủy kê khai, bị hủy, bị thay thế không được tổng hợp; hóa đơn điều chỉnh số âm được cộng vào chỉ tiêu\.<br>**AC\-08:** Hóa đơn có đủ dữ liệu cần thiết vẫn được tổng hợp vào tờ khai, kể cả khi không có tệp XML. Hóa đơn thiếu dữ liệu thực sự cần thiết cho một chỉ tiêu hoặc nội dung kê khai cụ thể được cảnh báo; việc thiếu XML không tự động là điều kiện chặn mở tờ khai. Hóa đơn BTH không có dữ liệu chi tiết vẫn được xử lý theo dữ liệu hiện có và không bị xem là thiếu dữ liệu chỉ vì không có chi tiết; hệ thống vẫn mở tờ khai.|

#### **Mô tả giao diện:**

**Form chọn kỳ**

|Trường|Kiểu|Quy tắc|
|---|---|---|
|Loại kỳ tính thuế|Radio: Tháng, Quý|Bắt buộc; người dùng chọn kỳ tháng hoặc quý, không chọn mẫu tờ khai|
|Tháng/Quý|Dropdown \\(1–12 hoặc 1–4\\)|Bắt buộc; thay đổi theo loại kỳ tính thuế|
|Năm|Dropdown/Number|Bắt buộc|
|Mẫu tờ khai|Hệ thống tự xác định|Không cho người dùng chọn; TT80/2021/TT-BTC áp dụng đến hết kỳ tháng 10/2026 và các kỳ quý trước quý IV/2026; TT89/2026/TT-BTC áp dụng từ kỳ tháng 11/2026 và kỳ quý IV/2026 trở đi|
|Phụ lục|Checkbox|Phụ lục hiển thị theo mẫu đã xác định; mẫu TT80 sử dụng PL 43/2022/QH15; phụ lục mẫu TT89 theo quy định của mẫu mới|
|Báo cáo theo ngày|Dropdown: Ngày lập hóa đơn / Ngày kê khai hóa đơn|Bắt buộc\\. Mặc định là Ngày lập hóa đơn\\.|

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=NjFkZTlhZjFhYWI4YWNmM2EwZmI0NzE4NTEwNWQ5MDRfNmU4YjYxNTUyOTk5NzYwZDZiMWQxZTI0OTIyZDdlODFfSUQ6NzcxNDI0NTUzOTQ0MDYyNzQ2Ml8xNzk2MzU3NTE5OjE3OTY0NDM5MTlfVjM)

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=YzEwMTQ0OWQ3NDBkNmZkZjAyZDc4ZDIwMTBmNGE3ZDhfMDkwZWI4ODM0M2ExMWI3NWQ4YzAyOTkyOWYyYzE2MTNfSUQ6NzcxNDI0NTUzOTI3NzA0OTYwM18xNzk2MzU3NTE5OjE3OTY0NDM5MTlfVjM)

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=YzY2ZDU2NjlmNzVhZDAzMzRmNmUwMTBkODAwMmVkMDFfZjQ5ZDg0ODVkNzJjNGRkZWVjNzYwYzljOWExMWFlZWNfSUQ6NzcxNDI0NTUzNzY4NzQ1NzU0N18xNzk2MzU3NTE5OjE3OTY0NDM5MTlfVjM)

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=OTFhM2MzNzAyZTYwMTFiMzY2ZjMwNmM4YmJlNDQxNmNfY2I4NzNiN2QxYWE1NGMwMDhmOGVhZDhkNTQ4NDdjYWJfSUQ6NzcxNDI0NTU0MTQxNzgxNTgxM18xNzk2MzU3NTE5OjE3OTY0NDM5MTlfVjM)

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=ZDlmZThkOWI2ZGVhZGQxNTY3OWNiNThiZjMxNjQyMGVfZWY4Mzk2Y2UzMWVhODFiY2Y4MGVlZjA3OTA4NDFhYTdfSUQ6NzcxNDI0NTUzNzg1OTQ1Njc3OF8xNzk2MzU3NTE5OjE3OTY0NDM5MTlfVjM)

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=NWQ2N2U3YzkzZTIzNjU2OGRjOWZiZDI5ZjVlOTgwMmFfNjE1MGRiOTc3Mzc0Yjg4YjVlM2ZiZTM0MTFlY2IzMjhfSUQ6NzcxNDI0NTUzODUwNTMzMDQzNl8xNzk2MzU3NTE5OjE3OTY0NDM5MTlfVjM)

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=NzVjNjA1YjE2YmZkOTFmZmY1NTUwN2NkMTRmYjliZGRfZWViZmQzMTE3NDUwMzU5YmY4ZDEzNDk3MDgzOTJiNzZfSUQ6NzcxNDI0NTUzOTgxOTgzNTE0N18xNzk2MzU3NTE5OjE3OTY0NDM5MTlfVjM)

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=OTA2MjNjZDRmNzJkNjY0ZTQ5Y2MzMThkMWZhZmQ2NjlfZTc4Y2JiN2U4MDI5MzNkNGNkNmFmNDQ3M2YyNzhmZmRfSUQ6NzcxNDI0NTU0MDQ4OTI1MjYxOF8xNzk2MzU3NTE5OjE3OTY0NDM5MTlfVjM)

---

### REPORT\-FR\-005 – Chỉnh sửa và tính lại chỉ tiêu

|Thuộc tính|Mô tả chi tiết|
|---|---|
|**Mã chức năng**|REPORT\-FR\-005 \(REPORT\-UC\-002\)|
|**Tên chức năng**|Chỉnh sửa chỉ tiêu, tính lại và kiểm tra cảnh báo sai lệch\.|
|**Mô tả ngắn**|EU xem các chỉ tiêu đã tổng hợp, sửa các chỉ tiêu cho phép nhập; hệ thống tính lại chỉ tiêu phụ thuộc; cảnh báo sai lệch nếu có\.|
|**Trigger**|EU ở màn hình tờ khai \(sau lập mới hoặc nhấn Sửa trên danh sách\)\.|
|**Pre\-conditions**|Tờ khai đang mở\.|
|**Luồng chính**|**B1:** EU xem các chỉ tiêu đã được tổng hợp theo mẫu tờ khai của kỳ\.<br>**B2:** EU sửa giá trị một chỉ tiêu được phép nhập theo ma trận của mẫu tương ứng\.<br>**B3:** Hệ thống kiểm tra ràng buộc nhập và tính lại các chỉ tiêu phụ thuộc theo ma trận tương ứng tại mục 3, ghi đè giá trị hiện có của các chỉ tiêu này\.<br>**B4:** Hệ thống hiển thị giá trị mới ngay trên màn hình và thực hiện đối chiếu cảnh báo đối với \[27\] và \[28\]\.<br>**B5:** EU tiếp tục sửa hoặc Lưu \(REPORT\-FR\-006\)\.|
|**Luồng ngoại lệ**|**EX\-01 \(B3\):** Giá trị nhập không đúng định dạng số hoặc không hợp lệ theo kiểu dữ liệu của trường → hiển thị lỗi tại ô và yêu cầu nhập lại\.|
|**Luồng thay thế**|**AF\-0****1**** – Xem cảnh báo sai lệch:** EU nhấn vào chỉ tiêu đang đánh màu cam → hệ thống hiển thị chi tiết cảnh báo\.|
|**Post\-conditions**|Giá trị chỉ tiêu trên màn hình nhất quán theo công thức\.|
|**Quy tắc nghiệp vụ**|BR\-010, 011, 012, 015, 026\.|
|**Tiêu chí chấp nhận**|**AC\-01:** Sửa \[31\]/\[33\] làm \[28\], \[35\], \[36\] và \[40a\]/\[41\] thay đổi tương ứng\.<br>**AC\-02:** Không giới hạn số lần chỉnh sửa\.<br>**AC\-0****3****:** Tờ khai đã lưu không tự thay đổi khi hóa đơn nguồn thay đổi; chỉ đổi khi EU thực hiện Tính lại\.<br>**AC\-0****4****:** Mọi chỉ tiêu đều nhập được\.<br>**AC\-0****5****:** Sửa \[25\] thì \[36\], \[40a\]/\[41\], \[40\], \[43\] được tính lại; chỉ tiêu đã sửa tay trước đó nằm trong nhóm phụ thuộc bị ghi đè; không có dấu hiệu đánh dấu sửa tay\.<br>**AC\-06: **Chỉ \[27\] và \[28\] được cảnh báo sai lệch; chỉ tiêu có cảnh báo được đánh màu cam và hiển thị thông tin đối chiếu tổng hợp\.<br>**AC\-0****7****:** Còn chỉ tiêu cảnh báo vẫn Lưu và tải XML được\.|

**Nội dung chi tiết cảnh báo** \(hiển thị khi nhấn vào chỉ tiêu màu cam\):

|Thành phần|Nội dung|
|---|---|
|Tổng tiền theo hóa đơn|Tổng tiền trước thuế \[27\]/ tiền thuế \[28\] theo hóa đơn|
|Tổng tiền theo loại thuế suất|Tổng tiền trước thuế \[27\]/ tiền thuế \[28\] theo loại thuế suất|
|Chênh lệch|Chênh lệch giữa Tổng tiền theo hóa đơn và Tổng tiền theo loại thuế suất|
|Các hóa đơn sai lệch|Danh sách các hóa đơn có sai lệch\.|
|Liên kết|Xem chi tiết thông tin theo từng hóa đơn\.|

#### **Mô tả giao diện:**

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=ZTJiY2M0NDlhM2YzNzFlY2RlOGRkMDRiZjMyMGZiM2FfMGRmNGIwZGI2NzA4MWM1ZjRiYTFmNzgxZTU2ZGEzNzNfSUQ6NzcxNDUzMzQxOTMxNjc0Mzk1Ml8xNzk2MzU3NTE5OjE3OTY0NDM5MTlfVjM)

---

### REPORT\-FR\-006 – Lưu tờ khai và tải XML

|Thuộc tính|Mô tả chi tiết|
|---|---|
|**Mã chức năng**|REPORT\-FR\-006 \(REPORT\-UC\-002\)|
|**Tên chức năng**|Lưu tờ khai, tải XML|
|**Mô tả ngắn**|Lưu tờ khai; tải file XML để kê khai ngoài mSMI\.|
|**Trigger**|EU nhấn **Lưu** / **Lưu và tải XML** tại màn hình tờ khai; hoặc **Tải XML** tại danh sách\.|
|**Luồng chính**|**B1:** EU nhấn **Lưu**\.<br>**B2:** Hệ thống lưu tờ khai cùng giá trị các chỉ tiêu, kỳ tính thuế, mẫu tờ khai đã xác định, căn cứ ngày và phụ lục tại thời điểm lưu \(BR\-012\)\. Khi mở lại, hệ thống giữ nguyên mẫu tờ khai đã lưu, không xác định lại theo thời điểm mở. Tờ khai không có trạng thái và không bị khóa\.<br>**B3:** EU tiếp tục chỉnh sửa hoặc tải XML\.<br>**B4 – Tải XML từ danh sách:** EU chọn tờ khai, nhấn **Tải XML** → hệ thống sinh XML từ dữ liệu đã lưu của tờ khai và tải về\.|
|**Luồng ngoại lệ**|**EX\-0****1**** \(B4/B5\):** lỗi sinh XML \(thiếu dữ liệu bắt buộc theo cấu trúc XML\) → thông báo trường lỗi, không tải file\.|
|**Luồng thay thế**|**AF\-01:** EU nhấn Lưu và tải XML trên màn hình tờ khai: hệ thống lưu thông tin tờ khai đồng thời sinh XML từ dữ liệu tờ khai và tải về\.|
|**Post\-conditions**|Tờ khai được lưu; file XML được tải về\. mSMI **không** gửi tờ khai lên CQT\.|
|**Quy tắc nghiệp vụ**|BR\-012, BR\-014, BR\-015\.|
|**Tiêu chí chấp nhận**|**AC\-01:** Lưu tạo bản ghi tờ khai; mở lại hiển thị đúng giá trị đã lưu \(không tự tính lại\)\.<br>**AC\-02:** Tải XML ở danh sách và "Lưu và tải XML" cho kết quả tương đương với cùng dữ liệu\.<br>**AC\-03:** Còn chỉ tiêu cảnh báo vẫn lưu và tải XML được\.<br>**AC\-04:** File XML có cấu trúc đúng khung bên dưới và mở được trên HTKK không báo lỗi cú pháp\.|

**Cấu trúc XML \(khung theo file HTKK chuẩn\):** thẻ gốc `<HSoThueDTu>` chứa `<HSoKhaiThue id="ID_1">`; trong đó `<TTinChung>` gồm `<TTinDVu>` và `<TTinTKhaiThue>`\. 

```XML
<HSoThueDTu xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns="http://kekhaithue.gdt.gov.vn/TKhaiThue">
  <HSoKhaiThue id="ID_1">
    <TTinChung>
      <TTinDVu>
        <maDVu>HTKK</maDVu>
        <tenDVu>HỖ TRỢ KÊ KHAI THUẾ</tenDVu>
        <pbanDVu>5.3.9</pbanDVu>
        <ttinNhaCCapDVu>699D0455D285228C635E</ttinNhaCCapDVu>
      </TTinDVu>
      <TTinTKhaiThue> ... </TTinTKhaiThue>
    </TTinChung>
    ...
  </HSoKhaiThue>
</HSoThueDTu>
```

---

### REPORT\-FR\-007 – Xóa tờ khai

|Thuộc tính|Mô tả chi tiết|
|---|---|
|**Mã chức năng**|REPORT\-FR\-007 \(REPORT\-UC\-002\)|
|**Luồng chính**|**B1:** EU chọn tờ khai trong danh sách, nhấn **Xóa**\.<br>**B2:** Hệ thống hiển thị hộp thoại xác nhận \(**"Xác nhận xóa tờ khai này?"**\.<br>**B3:** EU xác nhận → hệ thống xóa và tải lại danh sách\.|
|**Luồng ngoại lệ**|**EX\-01:** EU hủy xác nhận → không xóa\.|
|**Post\-conditions**|Tờ khai không còn trong danh sách\. Xóa không làm thay đổi tờ khai khác\.|
|**Quy tắc nghiệp vụ**|BR\-008\.|
|**Tiêu chí chấp nhận**|**AC\-01:** Chỉ xóa sau khi xác nhận\.<br>**AC\-02:** Danh sách cập nhật sau khi xóa\.|

---

## 2\.3\. REPORT\-UC\-003: Kết xuất bảng kê theo phần mềm kế toán

### REPORT\-FR\-008 – Kết xuất bảng kê PMKT

|Thuộc tính|Mô tả chi tiết|
|---|---|
|**Mã chức năng**|REPORT\-FR\-008 \(REPORT\-UC\-003\)|
|**Tên chức năng**|Kết xuất bảng kê nhận vào PMKT|
|**Mô tả ngắn**|Kết xuất hóa đơn mua vào/bán ra \(gồm HĐ MTT\) ra file Excel theo cấu hình phần mềm kế toán đã chọn\.|
|**Trigger**|EU vào **Báo cáo → Bảng kê nhận vào PMKT**\.|
|**Pre\-conditions**|Có tài khoản thuế; có ít nhất một cấu hình \(do M\-Invoice cung cấp hoặc do EU tạo\) đang kích hoạt\.|
|**Luồng chính**|**B1:** EU chọn tài khoản thuế\.<br>**B2:** EU chọn **Loại hóa đơn**: Mua vào / Bán ra\.<br>**B3:** EU chọn **Báo cáo theo ngày**: Ngày lập hóa đơn / Ngày kê khai hóa đơn\.<br>**B4:** EU chọn kỳ → tự điền Từ/Đến ngày; có thể sửa\.<br>**B5:** EU chọn bộ lọc \(ký hiệu mẫu số, ký hiệu, trạng thái, kết quả kiểm tra, nhãn\)\.<br>**B6:** EU chọn **Phần mềm kế toán** \(cấu hình\)\.<br>**B7:** EU nhấn **Kết xuất**\.<br>**B8:** Hệ thống lấy hóa đơn thỏa điều kiện, dựng file Excel theo cấu hình \(cột theo thứ tự, tên cột, giá trị trường\)\.<br>**B9:** Hệ thống tải file Excel về thiết bị\.|
|**Luồng ngoại lệ**|**EX\-01 \(B8\):** không có hóa đơn → thông báo **"Không tìm thấy hóa đơn"** , không tạo file\.<br>**EX\-02 \(B8\):** có hóa đơn thiếu chi tiết hàng hóa → theo BR\-019\.<br>**EX\-03:** từ ngày \> đến ngày → quy ước chung mục 1\.5\.|
|**Post\-conditions**|File Excel khớp cấu trúc cấu hình đã chọn\.|
|**Quy tắc nghiệp vụ**|BR\-002, 004, 006, 016, 017, 018, 019\.|
|**Tiêu chí chấp nhận**|**AC\-01:** Thứ tự và tên cột trong file đúng cấu hình\.<br>**AC\-02:** Trường để trống trong cấu hình tạo cột trống\.<br>**AC\-03:** Dữ liệu theo đúng chiều và tiêu chí ngày đã chọn\.<br>**AC\-04:** Có hóa đơn MTT trong kết quả khi thỏa điều kiện lọc\.<br>**AC\-05:** Hóa đơn thiếu chi tiết bị bỏ qua và nằm trong thông báo, các hóa đơn hợp lệ vẫn được xuất\.<br>**AC\-06:** File tối đa 10\.000 dòng theo BR\-004\.|

#### **Mô tả giao diện:**

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=OGNkMDg2YTkyNWZlNmY3ZjgyZTM5ZTA4YzU1Nzk2YjlfMTdjY2EwNzBmOGQ4MWYwYmNhMjYxNmJlMjcxYjExYjBfSUQ6NzcxNDI0NTUzOTc0MjczMjAxMl8xNzk2MzU3NTE5OjE3OTY0NDM5MTlfVjM)

---

### REPORT\-FR\-009 – Quản lý cấu hình bảng kê PMKT

|Thuộc tính|Mô tả chi tiết|
|---|---|
|**Mã chức năng**|REPORT\-FR\-009 \(REPORT\-UC\-003 – Luồng B, C\)|
|**Tên chức năng**|Thêm, sửa, sao chép, xóa, sắp xếp cấu hình bảng kê|
|**Trigger**|EU nhấn **Cấu hình** tại màn hình Bảng kê nhận vào PMKT\.|
|**Vai trò / Quyền hạn**|EU \(cấu hình của EU\); Admin \(cấu hình hệ thống do M\-Invoice cung cấp\)\.|
|**Luồng chính – Thêm**|**B1:** EU chọn **Cấu hình → Thêm cấu hình**\.<br>**B2:** Hệ thống hiển thị form: Tên cấu hình, Kích hoạt, danh sách trường dữ liệu có sẵn\.<br>**B3:** EU tích chọn các trường cần xuất; sắp xếp thứ tự \(vị trí trong danh sách = vị trí cột Excel\)\.<br>**B4:** EU có thể sửa tên cột Excel; để trống giá trị trường để tạo cột trống\.<br>**B5:** EU nhấn **Lưu**; hệ thống lưu và hiển thị cấu hình trong danh sách phần mềm kế toán \(nếu đã Kích hoạt\)\.|
|**Luồng chính – Sửa / Xóa / Sao chép / Sắp xếp**|**Sửa:** chỉ cấu hình do EU tạo\.<br>**Xóa:** chỉ cấu hình do EU tạo, có xác nhận\.<br>**Sao chép:** mọi cấu hình; bản sao là cấu hình của EU, mở form để đặt tên mới \.<br>**Sắp xếp:** kéo thả các cấu hình do EU tạo để đổi vị trí hiển thị\.|
|**Luồng ngoại lệ**|**EX\-01:** thiếu Tên cấu hình hoặc chưa chọn trường nào → báo lỗi, không lưu\.<br>**EX\-02:** trùng tên cấu hình: thông báo "Tên cấu hình dã tồn tại"\.<br>**EX\-03:** sửa/xóa cấu hình hệ thống → Không hiển thị nút sửa/xóa cho các cấu hình hệ thống\.<br>**EX\-04:** xóa cấu hình → hủy xác nhận thì không xóa\.|
|**Quy tắc nghiệp vụ**|BR\-017, BR\-018\.|
|**Tiêu chí chấp nhận**|**AC\-01:** Cấu hình do M\-Invoice cung cấp không sửa/xóa/kéo thả được; sao chép được\.<br>**AC\-02:** Cấu hình EU tạo sửa, xóa, kéo thả được\.<br>**AC\-03:** Thứ tự trường trong cấu hình = thứ tự cột Excel\.<br>**AC\-04:** Chỉ cấu hình **Kích hoạt** xuất hiện trong danh sách chọn phần mềm kế toán\.<br>**AC\-05:** Chỉ gửi/lưu thứ tự của các cấu hình EU được phép sắp xếp\.|

#### **Mô tả giao diện:**

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=ZDg4ZjEwNjNlNWMzZjZhYjkzNTk3OGFhMmQxZWQ3MTRfNTY1NWIwMDFkYjcyYjNlMDVhMzU1NjQzZjA2ZTE4MTRfSUQ6NzcxNDI0NTUzNzY0NTU4MDAzOV8xNzk2MzU3NTE5OjE3OTY0NDM5MTlfVjM)

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=NzQ2ODJmZWJhODI2NGRjMmQxZWZhOWY2Y2UxMjlmMGJfNGZkM2MyNjVkY2U4MmU3MzllYmIyNDM5ZDQ1MDY5OTFfSUQ6NzcxNDI0NTU0MTU1NDU4OTQ1N18xNzk2MzU3NTE5OjE3OTY0NDM5MTlfVjM)

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=OWZhMTJkNWEwMTljMmYxZjNkNDNlYjhjOTA4ZmJhYjVfNDlmNGM2NmZmNmY4NTI0ZjRkZmE0N2E2MzNiNTFmNDBfSUQ6NzcxNDI0NTUzODU5MzQxMDgyMF8xNzk2MzU3NTE5OjE3OTY0NDM5MTlfVjM)

---

## 2\.4\. REPORT\-UC\-004: Tra cứu hóa đơn mua vào bị thay thế/điều chỉnh

### REPORT\-FR\-010 – Hóa đơn mua vào bị thay thế/điều chỉnh

|Thuộc tính|Mô tả chi tiết|
|---|---|
|**Mã chức năng**|REPORT\-FR\-010 \(REPORT\-UC\-004\)|
|**Mô tả ngắn**|Tra cứu hóa đơn mua vào đã bị thay thế hoặc điều chỉnh, theo ngày lập của hóa đơn gốc; xuất Excel\.|
|**Trigger**|EU vào **Báo cáo → Hóa đơn mua vào bị thay thế/điều chỉnh gần đây**\.|
|**Luồng chính**|**B1:** EU chọn tài khoản thuế\.<br>**B2:** Hệ thóng hiển thị danh sách hóa đơn mua vào bị thay thế/ điều chỉnh của tài khoản\.<br>**B3:** EU chọn Lọc dữ liệu\.<br>**B****4****:** Hệ thống hiển thị bộ lọc \(mục 1\.5\) với "Báo cáo theo ngày" = Ngày lập hóa đơn\.<br>**B****5****:** EU chọn điều kiện lọc\.<br>**B****6****:** EU nhấn **Nhận**\.<br>**B****7****:** Hệ thống lấy hóa đơn **mua vào** bị thay thế/điều chỉnh có ngày lập \(hóa đơn gốc\) trong khoảng và thỏa bộ lọc\.<br>**B****8****:** Hiển thị danh sách chỉ gồm thông tin hóa đơn gốc\.<br>**B****9****:** EU nhấn **Kết xuất Excel** để tải file thông tin hóa đơn gốc theo điều kiện hiện tại \(xử lý như REPORT\-FR\-002\)\.|
|**Luồng ngoại lệ**|Như REPORT\-FR\-001 \(EX\-01…EX\-03\)\.|
|**Quy tắc nghiệp vụ**|BR\-020\.|
|**Tiêu chí chấp nhận**|**AC\-01:** Chỉ hóa đơn mua vào\.<br>**AC\-02:** Lọc theo ngày lập hóa đơn gốc\.<br>**AC\-03:** Danh sách và Excel không có cột/liên kết hóa đơn thay thế/điều chỉnh\.<br>**AC\-04:** Bộ lọc trạng thái mặc định gợi ý "Hóa đơn đã bị thay thế", "Hóa đơn đã bị điều chỉnh"\.|

#### **Mô tả giao diện:**

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=ZjdiMmNiNDhiNjMwNDhhZmNhM2ZlN2E0MjgxNzY2ZTRfNzljZWI2MjM1NGRkYzY1Y2FkNDEyZGU0Nzk1NTVlZGRfSUQ6NzcxNDUzNTIyOTgyMzM4OTQ0Nl8xNzk2MzU3NTE5OjE3OTY0NDM5MTlfVjM)



---

## 2\.5\. REPORT\-UC\-005: Theo dõi biểu đồ mua – bán

### REPORT\-FR\-011 – Biểu đồ hóa đơn mua – bán

|Thuộc tính|Mô tả chi tiết|
|---|---|
|**Mã chức năng**|REPORT\-FR\-011 \(REPORT\-UC\-005\)|
|**Trigger**|EU vào **Báo cáo → Biểu đồ hóa đơn Mua – Bán**\.|
|**Luồng chính**|**B1:** EU chọn một tài khoản thuế\.<br>**B2:** Hệ thống lấy dữ liệu hóa đơn mua vào và bán ra của tài khoản \(gồm HĐ MTT\)\.<br>**B3:** Hệ thống đếm số lượng hóa đơn theo **ngày lập hóa đơn**, **không loại trừ** hóa đơn bị thay thế, điều chỉnh, hủy, không hợp lệ\.<br>**B4:** Hiển thị biểu đồ đường: hai đường \(mua vào, bán ra\) trên cùng một biểu đồ\.|
|**Luồng ngoại lệ**|**EX\-01:** không có dữ liệu → Biểu đồ ở dạng đường ngang vạch 0\.<br>**EX\-02:** lỗi tải → thông báo lỗi\.|
|**Quy tắc nghiệp vụ**|BR\-021\.|
|**Tiêu chí chấp nhận**|**AC\-01:** Số lượng theo ngày lập, không lọc theo trạng thái\.<br>**AC\-02:** Có HĐ MTT\.<br>**AC\-03:** Không có bộ lọc thời gian; nhấn vào biểu đồ không mở danh sách hóa đơn\.|
|**Ghi chú trục thời gian**|**Trục dọc: **Tổng số hóa đơn<br>**Trục ngang:** Thời gian \(chia theo tháng\)|

#### **Mô tả giao diện:**

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=MmVlMDkxMDJhZmM4MWQwY2JhYzUyMzc3OTJmNjc4ODlfYTg1ZDJhYzRkMTdlMGUwNTcyYjI2ODc0MGNmOThkN2RfSUQ6NzcxNDI0NTU0MDg4NzY5NTEwN18xNzk2MzU3NTE5OjE3OTY0NDM5MTlfVjM)

---

## 2\.6\. REPORT\-UC\-006: Theo dõi tình trạng doanh nghiệp

### REPORT\-FR\-012 – Báo cáo tổng hợp tình trạng doanh nghiệp

|Thuộc tính|Mô tả chi tiết|
|---|---|
|**Mã chức năng**|REPORT\-FR\-012 \(REPORT\-UC\-006\)|
|**Trigger**|EU vào **Báo cáo → Tình trạng doanh nghiệp**\.|
|**Luồng chính**|**B1:** EU chọn tài khoản thuế\.<br>**B2:** Hệ thống lấy kết quả kiểm tra tình trạng doanh nghiệp do RISK lưu\.<br>**B3:** Hệ thống thống kê, **theo từng kết quả kiểm tra**: số lượng doanh nghiệp và tổng tiền mua vào\.<br>**B4:** Hiển thị báo cáo trạng thái\.<br>**B5:** EU chọn một kết quả → chuyển sang danh sách chi tiết \(REPORT\-FR\-013\) với bộ lọc tình trạng tương ứng\.|
|**Luồng ngoại lệ**|**EX\-01:** Tài khoản không có hóa đơn: hiển thị "Không có thông tin liên quan"|
|**Luồng thay thế**|**AF\-01:** Kết xuất Excel: EU chọn kết xuất Excel: hệ thống tạo file excel chứa thông tin tổng quan trạng thái doanh nghiệp\.<br>**AF\-02:** EU kiểm tra lại: Hệ thống chạy kiểm tra lại tình trạng tất cả NNT và thống kê lại, cập nhật kết quả nếu có thay đổi\.|
|**Quy tắc nghiệp vụ**|BR\-022, BR\-023\.|
|**Tiêu chí chấp nhận**|**AC\-01:** Gồm doanh nghiệp bên mua và bên bán liên quan hóa đơn của tài khoản\.<br>**AC\-02:** Số liệu lấy từ kết quả RISK, REPORT không tự phân loại\.<br>**AC\-03:** Chọn một kết quả mở danh sách tương ứng\.<br>**AC\-04:** File excel tải về đủ thông tin tổng quan trạng thái doanh nghiệp\.<br>**AC\-05:** Trạng thái doanh nghiệp thay đổi khi chạy kiểm tra lại có doanh nghiệp thay đổi tình trạng NNT\.|

**Giá trị tình trạng**:

|Mã|Nhãn|Bất thường|Màu|
|---|---|---|---|
|00|NNT đang hoạt động \(đã được cấp GCN ĐKT\)|Không|Xanh lá|
|01|NNT ngừng hoạt động và đã đóng MST|Có|Đỏ|
|02|NNT đã chuyển cơ quan thuế quản lý|Có|Vàng|
|03|NNT ngừng hoạt động nhưng chưa hoàn thành thủ tục đóng MST|Có|Đỏ|
|04|NNT đang hoạt động \(được cấp thông báo MST\)|Không|Xanh lá|
|05|NNT tạm nghỉ kinh doanh có thời hạn|Có|Cam|
|06|NNT không hoạt động tại địa chỉ đã đăng ký|Có|Cam|
|07|NNT chờ làm thủ tục phá sản|Có|Đỏ|
|09|NNT chờ xác minh tình trạng hoạt động tại địa chỉ đã đăng ký|Có|Vàng|

#### **Mô tả giao diện:**

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=NTM1ODliM2Q4MDJhM2JhOWE5MGUyMThlMjRiZmRlMjVfY2M1YTE0NGU2NThhODUzNGEwZjhlYzYxOWFiZDExZWJfSUQ6NzcxNDI0NTUzNzcxNjg1MDQ0OV8xNzk2MzU3NTE5OjE3OTY0NDM5MTlfVjM)

---

### REPORT\-FR\-013 – Danh sách chi tiết doanh nghiệp

|Thuộc tính|Mô tả chi tiết|
|---|---|
|**Mã chức năng**|REPORT\-FR\-013 \(REPORT\-UC\-006 – Luồng B\)|
|**Luồng chính**|**B1:** EU mở danh sách chi tiết \(từ REPORT\-FR\-012 hoặc tab Danh sách\)\.<br>**B2:** Hệ thống hiển thị từng doanh nghiệp: MST, tên, tình trạng, CQT quản lý; số lượng và tổng tiền hóa đơn **mua vào**; số lượng và tổng tiền hóa đơn **bán ra**\.<br>**B3:** EU lọc theo: Tình trạng, MST, CQT quản lý, Số lượng/Tổng tiền hóa đơn mua vào, Số lượng/Tổng tiền hóa đơn bán ra\.<br>**B4:** EU chọn **Chức năng → Hiển thị tất cả hóa đơn mua vào, bán ra** → hệ thống hiển thị cửa sổ hóa đơn liên quan \(dữ liệu INVOIC\); EU có thể mở xem chi tiết một hóa đơn\.|
|**Luồng thay thế**|**AF\-01:** Kết xuất Excel: EU chọn kết xuất Excel của 1 doanh nghiệp: hệ thống tạo file excel chứa thông tin các hóa đơn liên quan doanh nghiệp đó và tải về\.|
|**Quy tắc nghiệp vụ**|BR\-022, BR\-023\.|
|**Tiêu chí chấp nhận**|**AC\-01:** Lọc theo từng trường cho kết quả đúng\.<br>**AC\-02:** Các doanh nghiệp chức năng xem hóa đơn liên quan\.<br>**AC\-03:** Danh sách hóa đơn liên quan đúng tài khoản thuế và doanh nghiệp\.<br>**AC\-04:** File excel kết xuất đủ danh sách hóa đơn lien quan đúng tài khoản thuế và doanh nghiệp\.|

#### **Mô tả giao diện:**

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=M2QzN2I2MGRjNjk3MzcxNGFiMmE4ZjU2OWVhMDlkMzBfMTgyYzdiMTBjZWViMWE3MTRlMThlMTkzNmZkN2MzZjdfSUQ6NzcxNDI0NTU0MDI3MTI0NzEwOV8xNzk2MzU3NTE5OjE3OTY0NDM5MTlfVjM)

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=ODlkZjhmZjJiMjBlNDUxMjUyNjcyM2I1MzA5YWU4ZjhfOGNiOTJhMDU0NmI0M2U1OTFkMmQ3ZTIyNzZhOGVhMWZfSUQ6NzcxNDI0NTUzOTY1NDU2OTc0Nl8xNzk2MzU3NTE5OjE3OTY0NDM5MTlfVjM)

---

## 2\.7\. REPORT\-UC\-007: Theo dõi tình hình sử dụng

### REPORT\-FR\-014 – Báo cáo tình hình sử dụng

|Thuộc tính|Mô tả chi tiết|
|---|---|
|**Mã chức năng**|REPORT\-FR\-014 \(REPORT\-UC\-007\)|
|**Trigger**|EU vào **Báo cáo → Tình hình sử dụng**\.|
|**Luồng chính**|**B1:** Hệ thống xác định tài khoản đang sử dụng\.<br>**B2:** Lấy tổng số lượng bản quyền \(hóa đơn\) và ngày hết hạn gói\.<br>**B3:** Đếm số hóa đơn đã đồng bộ về hệ thống; tính tỷ lệ\.<br>**B4:** Tính tổng dung lượng file đính kèm hóa đơn EU đã tải lên; dung lượng cấp ban đầu 100 MB; tính tỷ lệ\.<br>**B5:** Hiển thị 2 biểu đồ tròn: **Số lượng hóa đơn** và **Dung lượng**\.|
|**Công thức**|Tỷ lệ sử dụng hóa đơn \(%\) = Số hóa đơn đã đồng bộ ÷ Tổng số lượng bản quyền × 100\.<br>Tỷ lệ dung lượng \(%\) = Dung lượng đã sử dụng ÷ Dung lượng được cấp × 100\.|
|**Luồng ngoại lệ**|**EX\-01**: Vượt hạn mức \(số lượng hoặc dung lượng\) → biểu đồ ở trạng thái **đã đầy** \(100%\)\.<br>**EX\-02:** Tổng bản quyền = 0 → hiển thị "Chưa có bản quyền"\.|
|**Quy tắc nghiệp vụ**|BR\-024, BR\-025\.|
|**Tiêu chí chấp nhận**|**AC\-01:** Tỷ lệ tính đúng công thức; hiển thị số tuyệt đối \(đã dùng/được cấp\) bên cạnh tỷ lệ\.<br>**AC\-02:** Dung lượng cấp mặc định 100 MB\.<br>**AC\-03:** Vượt hạn mức → biểu đồ đầy\.|

#### **Mô tả giao diện:**

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=MTlmYTE3M2I5N2E4YWQzZWI3NTI1YjI3NWQzNTY1ODZfYzMzZjg0OWU5ZGMyMjFhNWIxMzI1ODFiYjIwOWEyNjZfSUQ6NzcxNDI0NTU0MDczNjcwMDE2Nl8xNzk2MzU3NTE5OjE3OTY0NDM5MTlfVjM)

---

# 3\. Ma trận chỉ tiêu tờ khai 01/GTGT

## 3\.1\. Chỉ tiêu, nguồn và công thức – mẫu theo Thông tư 80/2021/TT-BTC

|Chỉ tiêu|Tên|Công thức / nguồn|Loại|Cho nhập tay|
|---|---|---|---|---|
|[21]|Không phát sinh hoạt động mua, bán trong kỳ|Người dùng tích chọn|Nhập chọn|Có|
|[22]|Thuế GTGT còn được khấu trừ kỳ trước chuyển sang|Người dùng nhập liệu|Nhập liệu|Có|
|[23]|Giá trị HHDV mua vào|Tổng giá trị chưa thuế HĐ mua vào trong kỳ|Tự động|Có|
|[24]|Thuế GTGT của HHDV mua vào|Tổng thuế GTGT HĐ mua vào trong kỳ|Tự động|Có|
|[23a]|Giá trị HHDV nhập khẩu|Người dùng nhập thủ công; không tự động lấy/tổng hợp từ nguồn dữ liệu khác|Nhập liệu|Có|
|[24a]|Thuế GTGT HHDV nhập khẩu|Người dùng nhập thủ công; không tự động lấy/tổng hợp từ nguồn dữ liệu khác|Nhập liệu|Có|
|[25]|Thuế GTGT HHDV mua vào được khấu trừ kỳ này|Tổng thuế GTGT đầu vào được khấu trừ; loại hóa đơn mua vào bị RISK loại (BR-013)|Tự động / có thể nhập|Có|
|[26]|HHDV bán ra không chịu thuế|HĐ bán ra KCT|Tự động|Có|
|[27]|Tổng giá trị HHDV bán ra chịu thuế|[27] = [29] + [30] + [32]|Tự động|Có|
|[28]|Tổng thuế GTGT HHDV bán ra chịu thuế|[28] = [31] + [33]|Tự động|Có|
|[29]|HHDV bán ra chịu thuế suất 0%|HĐ bán ra 0%|Tự động|Có|
|[30]|HHDV bán ra chịu thuế suất 5%|HĐ bán ra 5%|Tự động|Có|
|[31]|Thuế GTGT HHDV bán ra thuế suất 5%|HĐ bán ra 5%|Tự động|Có|
|[32]|HHDV bán ra chịu thuế suất 10%|HĐ bán ra 10%|Tự động|Có|
|[33]|Thuế GTGT HHDV bán ra thuế suất 10%|HĐ bán ra 10%|Tự động|Có|
|[32a]|HHDV bán ra không tính thuế|HĐ bán ra không tính thuế|Tự động|Có|
|[34]|Tổng doanh thu HHDV bán ra|[34] = [26] + [27]|Tự động|Có|
|[35]|Tổng thuế GTGT HHDV bán ra|[35] = [28]|Tự động|Có|
|[36]|Thuế GTGT phát sinh trong kỳ|[36] = [35] − [25]|Tự động|Có|
|[37]|Điều chỉnh giảm thuế GTGT còn được khấu trừ các kỳ trước|Nhập / dữ liệu điều chỉnh|Nhập liệu|Có|
|[38]|Điều chỉnh tăng thuế GTGT còn được khấu trừ các kỳ trước|Nhập / dữ liệu điều chỉnh|Nhập liệu|Có|
|[39a]|Thuế GTGT nhận bàn giao được khấu trừ trong kỳ|Dữ liệu bàn giao|Nhập liệu|Có|
|[40a]|Thuế GTGT phải nộp của hoạt động SXKD trong kỳ|X = [36] − [22] + [37] − [38] − [39a]; nếu X >= 0 thì [40a] = X, ngược lại [40a] = 0|Tự động|Có|
|[40b]|Thuế GTGT mua vào của dự án đầu tư được bù trừ|Người dùng nhập liệu|Nhập liệu|Có|
|[40]|Thuế GTGT còn phải nộp trong kỳ|[40] = [40a] − [40b]|Tự động|Có|
|[41]|Thuế GTGT chưa khấu trừ hết kỳ này|Nếu X <= 0 thì [41] tính theo biểu thức X (xem lưu ý)|Tự động|Có|
|[42]|Thuế GTGT đề nghị hoàn|Người dùng nhập liệu|Nhập liệu|Có|
|[43]|Thuế GTGT còn được khấu trừ chuyển kỳ sau|[43] = [41] − [42]|Tự động|Có|

## 3\.2\. Quan hệ phụ thuộc – tính lại khi chỉ tiêu thay đổi theo mẫu Thông tư 80/2021/TT-BTC

|Chỉ tiêu thay đổi|Tính lại|Ghi chú|
|---|---|---|
|[29], [30], [32], [32a]|[27] → [34]|[23] không tham gia công thức [27]|
|[31], [33]|[28] → [35] → [36] → [40a]/[41] → [40] / [43]||
|[26], [27]|[34]||
|[25], [35]|[36]||
|[36], [22], [37], [38], [39a]|[40a] hoặc [41] (loại trừ nhau theo dấu X)|Sau đó [40], [43]|

## 3\.3\. Chỉ tiêu, nguồn và công thức – mẫu theo Thông tư 89/2026/TT-BTC

|Chỉ tiêu|Tên|Công thức / nguồn|Loại|Cho nhập tay|
|---|---|---|---|---|
|[21]|Không phát sinh hoạt động mua, bán trong kỳ|Người dùng tích chọn khi không phát sinh hoạt động mua, bán trong kỳ|Nhập chọn|Có|
|[22]|Thuế GTGT còn được khấu trừ kỳ trước chuyển sang|Nhập theo hồ sơ kỳ trước hoặc đối chiếu [43] kỳ liền trước nếu hỗ trợ|Nhập liệu|Có|
|[23]|Giá trị hàng hóa, dịch vụ mua vào|Tổng giá trị hàng hóa, dịch vụ mua vào trong kỳ; bao gồm phần nhập khẩu [23a] theo ma trận BRD|Tự động / có thể nhập|Có|
|[24]|Thuế GTGT của hàng hóa, dịch vụ mua vào|Tổng thuế GTGT đầu vào; bao gồm [24a] theo ma trận BRD|Tự động / có thể nhập|Có|
|[23a]|Giá trị hàng hóa, dịch vụ nhập khẩu|Người dùng nhập thủ công; chứng từ nhập khẩu chỉ là căn cứ để người dùng đối chiếu, không phải nguồn dữ liệu tích hợp; tách riêng phần nhập khẩu nằm trong [23], không cộng chồng|Nhập liệu|Có|
|[24a]|Thuế GTGT của hàng hóa, dịch vụ nhập khẩu|Người dùng nhập thủ công; chứng từ nhập khẩu chỉ là căn cứ để người dùng đối chiếu, không phải nguồn dữ liệu tích hợp; tách riêng phần nhập khẩu nằm trong [24], không cộng chồng|Nhập liệu|Có|
|[25]|Thuế GTGT của hàng hóa, dịch vụ mua vào được khấu trừ kỳ này|Tổng thuế GTGT đầu vào được khấu trừ; loại hóa đơn bị RISK loại theo BR-013|Tự động / có thể nhập|Có|
|[26]|Hàng hóa, dịch vụ bán ra không chịu thuế GTGT|Tổng giá trị nhóm không chịu thuế|Tự động / có thể nhập|Có|
|[29]|Hàng hóa, dịch vụ bán ra chịu thuế suất 0%|Tổng giá trị nhóm 0%|Tự động / có thể nhập|Có|
|[30]|Hàng hóa, dịch vụ bán ra chịu thuế suất 5%|Tổng giá trị nhóm 5%|Tự động / có thể nhập|Có|
|[31]|Thuế GTGT của hàng hóa, dịch vụ bán ra chịu thuế suất 5%|Tổng thuế nhóm 5%|Tự động / có thể nhập|Có|
|[32]|Hàng hóa, dịch vụ bán ra chịu thuế suất 10%|Tổng giá trị nhóm 10%|Tự động / có thể nhập|Có|
|[33]|Thuế GTGT của hàng hóa, dịch vụ bán ra chịu thuế suất 10%|Tổng thuế nhóm 10%|Tự động / có thể nhập|Có|
|[32a]|Hàng hóa, dịch vụ bán ra không kê khai, tính nộp thuế GTGT|Tổng giá trị nhóm không kê khai, tính nộp thuế GTGT; tham gia [27]|Tự động / có thể nhập|Có|
|[32b]|Hàng hóa, dịch vụ bán ra không tính vào giá tính thuế GTGT|Giá trị loại trừ khỏi giá tính thuế; bị trừ khi tính [27]|Tự động / có thể nhập|Có|
|[27]|Tổng giá trị hàng hóa, dịch vụ bán ra chịu thuế GTGT|[27] = [29] + [30] + [32] + [32a] - [32b]|Tự động / có thể nhập|Có|
|[28]|Tổng thuế GTGT của hàng hóa, dịch vụ bán ra chịu thuế GTGT|[28] = [31] + [33]|Tự động / có thể nhập|Có|
|[34a]|Hàng hóa, dịch vụ bán ra không thuộc phạm vi điều chỉnh|Giá trị hàng hóa, dịch vụ ngoài phạm vi điều chỉnh; không vào [27], cộng trực tiếp vào [34]|Tự động / có thể nhập|Có|
|[34]|Tổng doanh thu hàng hóa, dịch vụ bán ra|[34] = [26] + [27] + [34a]|Tự động / có thể nhập|Có|
|[35]|Tổng thuế GTGT của hàng hóa, dịch vụ bán ra|[35] = [28]|Tự động / có thể nhập|Có|
|[36]|Thuế GTGT phát sinh trong kỳ|[36] = [35] - [25]|Tự động / có thể nhập|Có|
|[37]|Điều chỉnh giảm thuế GTGT còn được khấu trừ của các kỳ trước|Số điều chỉnh giảm|Nhập liệu|Có|
|[38]|Điều chỉnh tăng thuế GTGT còn được khấu trừ của các kỳ trước|Số điều chỉnh tăng|Nhập liệu|Có|
|[39a]|Thuế GTGT nhận bàn giao được khấu trừ trong kỳ|Theo số thuế GTGT nhận bàn giao được khấu trừ|Nhập liệu|Có|
|[40a]|Thuế GTGT phải nộp của hoạt động sản xuất kinh doanh trong kỳ|X = [36] - [22] + [37] - [38] - [39a]; nếu X >= 0 thì [40a] = X, ngược lại [40a] = 0|Tự động / có thể nhập|Có|
|[40b]|Thuế GTGT mua vào của dự án đầu tư được bù trừ với thuế GTGT còn phải nộp của hoạt động sản xuất kinh doanh cùng kỳ tính thuế|Người dùng nhập/đối chiếu theo dữ liệu 02/GTGT|Nhập liệu|Có|
|[40]|Thuế GTGT còn phải nộp trong kỳ|[40] = [40a] - [40b]|Tự động / có thể nhập|Có|
|[41]|Thuế GTGT chưa khấu trừ hết kỳ này|X = [36] - [22] + [37] - [38] - [39a]; nếu X <= 0 thì [41] = -X|Tự động / có thể nhập|Có|
|[42]|Thuế GTGT đề nghị hoàn|Người dùng nhập giá trị|Nhập liệu|Có|
|[43]|Thuế GTGT còn được khấu trừ chuyển kỳ sau|[43] = [41] - [42]|Tự động / có thể nhập|Có|

## 3\.4\. Quan hệ phụ thuộc – tính lại khi chỉ tiêu thay đổi theo mẫu Thông tư 89/2026/TT-BTC

|Chỉ tiêu thay đổi|Tính lại|Công thức / quy tắc liên quan|Ghi chú|
|---|---|---|---|
|[29], [30], [32], [32a], [32b]|[27], [34]|[27] = [29] + [30] + [32] + [32a] - [32b]; sau đó tính lại [34]|[23] không tham gia công thức [27]|
|[31], [33]|[28], [35], [36]|[28] = [31] + [33]; [35] = [28]; [36] = [35] - [25]|Lan truyền xuống nhóm xác định nghĩa vụ thuế|
|[26], [27], [34a]|[34]|[34] = [26] + [27] + [34a]|[34a] không tham gia [27]|
|[25], [35]|[36]|[36] = [35] - [25]|Loại trừ hóa đơn RISK theo BR-013 trước khi xác định [25]|
|[36], [22], [37], [38], [39a]|[40a], [41]|X = [36] - [22] + [37] - [38] - [39a]; nếu X >= 0 thì [40a] = X và [41] = 0; nếu X <= 0 thì [40a] = 0 và [41] = -X|[40a] và [41] loại trừ nhau theo dấu của X|
|[40a], [40b]|[40]|[40] = [40a] - [40b]||
|[41], [42]|[43]|[43] = [41] - [42]||

**Quy tắc ghi đè:** Khi người dùng sửa một chỉ tiêu, các chỉ tiêu phụ thuộc trong ma trận của mẫu tờ khai tương ứng được tính lại và ghi đè giá trị hiện có, kể cả giá trị đã sửa tay. Chỉ tiêu được sửa trực tiếp giữ nguyên giá trị người dùng nhập. Hệ thống không đánh dấu chỉ tiêu sửa tay.

---

# 4\. Yêu cầu phi chức năng

|Mã|Nhóm|Yêu cầu|FR áp dụng|
|---|---|---|---|
|NFR\-01|Hiệu năng|Tra cứu bảng kê trong thời gian chấp nhận được với khoảng ngày thường dùng; xuất Excel \(tối đa 10\.000 dòng/file\) không gây tràn bộ nhớ/timeout\.|REPORT\-FR\-001, 002, 008, 010, 013, 014|
|NFR\-02|Nhất quán|Số liệu giữa danh sách, Excel, màn hình tờ khai và XML phải nhất quán\.|REPORT\-FR\-001…REPORT\-FR\-008|
|NFR\-03|Tính toán|Phép tính chỉ tiêu dùng số thập phân chính xác \(không dùng số thực dấu phẩy động\)\.|REPORT\-FR\-004, 005, 006|
|NFR\-04|Khả dụng|Thông báo lỗi/validation rõ ràng, nêu nguyên nhân và dữ liệu cần xử lý\.|Tất cả|
|NFR\-05|Tương thích giao diện|Giữ bố cục và thao tác quen thuộc của v1; tên menu như HDSD v1\.|Tất cả|
|NFR\-06|Phụ thuộc module|Khi INVOIC/RISK/TAXACC lỗi hoặc chưa sẵn sàng, REPORT báo lỗi rõ ràng, không hiển thị số liệu rỗng như số liệu hợp lệ\.|Tất cả|

---





