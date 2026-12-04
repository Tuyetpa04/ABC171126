# FS \- TBSS

# FS – TBSS

# SOFTWARE REQUIREMENT SPECIFICATION \(SRS/FS\)

# Phân hệ Quản lý Thông báo Hóa đơn Sai sót \(TBSS\) – mSMI 2\.0

## XEM XÉT VÀ PHÊ DUYỆT

|Vai trò|Họ tên|Chức vụ|Ngày|
|---|---|---|---|
|Tạo bởi||Business Analyst|28/11/2026|
|Xét duyệt bởi||||

## Lịch sử thay đổi

|Phiên bản|Ngày|Mô tả thay đổi|Người thực hiện|Trạng thái|
|---|---|---|---|---|
|v1\.0|28/11/2026|Tạo mới FS phân hệ TBSS dựa trên BRD TBSS|BA|Draft|

---

# 1\. Tổng quan

## 1\.1\. Mục đích

Đặc tả chức năng phân hệ TBSS của mSMI 2\.0, gồm: tra cứu, xem, in thông báo hóa đơn có sai sót \(Mẫu 04/SS\-HĐĐT\); đồng bộ thông báo từ Cơ quan Thuế \(CQT\) kèm phân loại chiều Mua vào/Bán ra và liên kết với hóa đơn gốc; cung cấp dữ liệu liên kết cho phân hệ INVOIC\. FS này cụ thể hóa các yêu cầu tại BRD TBSS\.

## 1\.2\. Phạm vi

|Trong phạm vi|Ngoài phạm vi|
|---|---|
|Tra cứu danh sách 04/SS \(TBSS\-FR\-001\)|Lập mới và gửi 04/SS lên CQT|
|Xem bản thể hiện HTML \(TBSS\-FR\-002\)|Xác định/liên kết hóa đơn mới thay thế hóa đơn gốc|
|In bản thể hiện \(TBSS\-FR\-003\)|Xem thông tin hóa đơn hoặc điều hướng sang INVOIC từ bản thể hiện 04/SS|
|Đồng bộ thủ công/tự động; phân loại chiều; liên kết hóa đơn gốc \(TBSS\-FR\-004\)|Hiển thị icon và xem 04/SS tại chi tiết hóa đơn \(thuộc FS INVOIC\)|
||Quản lý tài khoản thuế/token/kết nối CQT \(thuộc TAXACC\)|

## 1\.3\. Tài liệu tham chiếu

|Tài liệu|Nội dung tham chiếu|
|---|---|
|BRD TBSS v1\.0|Phạm vi, FR, BR TBSS\-BR\-001…13|
|DOC\-v2\.0 `tbss/DOC-04-business-rules`|Mã tính chất `tchat`, dữ liệu XML/bản thể hiện|
|DOC\-v2\.0 `tbss/DOC-05-use-cases`, `DOC-06-srs`, `DOC-07-acceptance-criteria`|Luồng tham khảo, cột danh sách, mẫu bản thể hiện|
|FE as\-is `02-luong-nghiep-vu/04-hoa-don.md` \(INV\-07\)|Màn hình `/hoa-don/tbss`, xem HTML, in|
|FE as\-is `03-quy-tac-va-trang-thai/10-danh-muc-trang-thai.md` \(mục 21\)|Trạng thái `tbss.ttxly`, `tbss.kqtnhan`|
|FE as\-is `02-luong-nghiep-vu/05-dong-bo-hoa-don.md`, `03-quy-tac-va-trang-thai/04-dong-bo-va-tai-hang-loat.md`|Mẫu validation đồng bộ \(tham khảo cho FR\-04\)|
|HDSD mSMI 1\.0 – mục Thông báo 04SS|Chức năng hiện hành v1|
|FS mẫu: `srs-thay-doi-ky-hieu-ct`|Cấu trúc trình bày FS|

## 1\.4\. Thuật ngữ

|Thuật ngữ|Giải thích|
|---|---|
|TBSS|Phân hệ Thông báo hóa đơn sai sót|
|04/SS|Thông báo hóa đơn điện tử có sai sót, Mẫu 04/SS\-HĐĐT|
|CQT|Cơ quan thuế|
|EU|Người dùng cuối \(kế toán viên\)|
|MST gửi 04/SS|MST của người nộp thuế gửi thông báo 04/SS|
|MST tài khoản|MST của tài khoản thuế đang được đồng bộ/chọn trong mSMI|
|Bộ khóa đối chiếu|\(MST bán, mẫu số hóa đơn, ký hiệu hóa đơn, số hóa đơn\)|
|`tchat`|Tính chất sai sót của dòng hóa đơn: 1 Hủy; 2 Điều chỉnh; 3 Thay thế; 4 Giải trình|
|`type`|Loại hóa đơn trong INVOIC; `purchase`, `purchase_sco` = mua vào|
|Hóa đơn gốc|Hóa đơn được kê khai sai sót trong 04/SS|
|INVOIC / TAXACC|Phân hệ Quản lý hóa đơn / Kết nối CQT|

---

# 2\. Yêu cầu chức năng \(Functional Requirements\)

## 2\.1\. TBSS\-UC\-001

### TBSS\-FR\-001 – Tra cứu danh sách thông báo 04/SS

|Thuộc tính|Mô tả chi tiết|
|---|---|
|**Mã chức năng**|TBSS\-FR\-001|
|**Tên chức năng**|Tra cứu danh sách thông báo 04/SS|
|**Mô tả ngắn**|Cho phép EU tra cứu thông báo 04/SS đã đồng bộ theo tài khoản thuế, chiều Mua vào/Bán ra và ngày thông báo\.|
|**Trigger**|EU mở menu **Quản lý hóa đơn → Thông báo hóa đơn sai sót \(04/SS\)** \(route `/hoa-don/tbss`\)\.|
|**Vai trò / Quyền hạn**|EU đã đăng nhập mSMI, có quyền truy cập phân hệ Quản lý hóa đơn\.|
|**Pre\-conditions**|EU có ít nhất một tài khoản thuế\.|
|**Luồng chính**|**Bước 1:** EU truy cập màn hình\.<br>**Bước 2:** Hệ thống nạp danh sách tài khoản thuế của EU và chọn tài khoản mặc định \(tài khoản đầu tiên\)\.<br>**Bước 3:** EU chọn chiều **Mua vào** hoặc **Bán ra** \(mặc định: Bán ra\)\.<br>**Bước 4:** EU nhập thông tin tìm kiếm\.<br>**Bước 5:** EU chọn **\[Tìm kiếm\]**\.<br>**Bước 6:** Hệ thống kiểm tra điều kiện lọc, truy vấn và hiển thị bảng kết quả phân trang, sắp xếp theo ngày thông báo giảm dần\.|
|**Luồng ngoại lệ**|**EX\-01 – Bước 2:** EU chưa có tài khoản thuế → hiển thị thông báo yêu cầu khai báo tài khoản tại TAXACC, không truy vấn\.<br>**EX\-02 – Bước 5:** Từ ngày \> Đến ngày → báo lỗi “Từ ngày phải nhỏ hơn hoặc bằng Đến ngày”, không truy vấn\.<br>**EX\-03 – Bước 6:** Không có kết quả → bảng hiển thị “Không có dữ liệu”\.<br>**EX\-04 – Bước 6:** Truy vấn lỗi → hiển thị thông báo lỗi chung của hệ thống, giữ nguyên điều kiện lọc\.|
|**Luồng thay thế**|**AF\-01:** EU đổi chiều/tài khoản/trang → hệ thống truy vấn lại theo điều kiện mới\.<br>**AF\-02:** EU xóa điều kiện lọc → hiển thị toàn bộ thông báo của tài khoản theo chiều đang chọn\.|
|**Post\-conditions**|Danh sách hiển thị đúng theo điều kiện lọc; không thay đổi dữ liệu\.|
|**Phản hồi hệ thống**|Thành công: bảng kết quả \+ tổng số bản ghi\. Thất bại: thông báo lỗi tương ứng\.|
|**Quy tắc nghiệp vụ**|**TBSS\-BR****\-00****4:** Chỉ hiển thị thông báo đã được đồng bộ thành công và đã được phân loại chiều\.<br>**TBSS\-BR****\-00****1\.\.0****0****3:** Chiều của thông báo do hệ thống xác định khi đồng bộ \(xem TBSS\-FR\-004\)\.<br>**TBSS\-BR****\-00****9:** Hiển thị `tchat` bằng chữ khi cần \(Hủy/Điều chỉnh/Thay thế/Giải trình\)\.<br>**TBSS\-BR\-011: ** Mapping từ các trường `ttxly`, `kqtnhan` sang 3 nhãn hiển thị: Tiếp nhận, Không tiếp nhận, Thông tin chung lỗi\.|
|**Tiêu chí chấp nhận \(AC\)**|**AC\-01:** Chọn tab Mua vào \+ khoảng ngày → chỉ trả thông báo chiều Mua vào của tài khoản trong khoảng ngày\.<br>**AC\-02:** Chọn tab Bán ra → chỉ trả thông báo chiều Bán ra\.<br>**AC\-03:** Từ ngày \> Đến ngày → không truy vấn và báo lỗi\.<br>**AC\-04:** Không xuất hiện thông báo không liên quan đến tài khoản trong danh sách\.<br>**AC\-05:** Không có dữ liệu → hiển thị “Không có dữ liệu”\.|

**Mô tả giao diện:** 

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=MGUzNTczNjM5YmI4MzgwNjJlMjM1ZWE5MzY2Mzg5N2JfNjdlYWIxZmIyOWIzNjY3MjkyN2I4ZTQzYWViZDFlYTFfSUQ6NzcxMzc4MTM3OTA0MDgyNTEwNV8xNzk2MzU3Mzk2OjE3OTY0NDM3OTZfVjM)

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=MDM5ZjUzNDRjOTY2NjJhOWYwYzU1OTkzMTRlN2FkYTNfNDUyOWY1OTc5MWE2Njg3YzE3NWE1MTcxNTY4Yjg0NzdfSUQ6NzcxMzc4MTYwMDQxNjIwNjYwMV8xNzk2MzU3Mzk2OjE3OTY0NDM3OTZfVjM)

|Mục / Component|Kiểu|Chi tiết|
|---|---|---|
|Tài khoản thuế|Dropdown, bắt buộc|Danh sách tài khoản thuế của EU|
|Chiều|Tab/Dropdown, bắt buộc|Mua vào / Bán ra|
|Từ ngày – Đến ngày|Date picker|Lọc theo ngày thông báo|
|Số thông báo, Ký hiệu, số hóa đơn, Lý do, Người mua<br>|Text ||
|Kết quả|Dropdown|Tiếp nhận / Không tiếp nhận / Thông tin chung lỗi|
|Tính chất|Dropdown|Hủy / Điều chỉnh / Thay thế/ Giải trình|
|Nút \[Tìm kiếm\], \[Đồng bộ 04/SS\]|Button|\[Đồng bộ\] xem FR\-004|
|Bảng kết quả|Table phân trang<br>|Cột hiển thị: STT; Số thông báo; Ngày thông báo; Kết quả; Ký hiệu; Số hóa đơn; Ngày hóa đơn; Tính chất; Lý do; MST người mua/bán; Chức năng\. |

---

## 2\.2\. TBSS\-UC\-002

### TBSS\-FR\-002 – Xem bản thể hiện thông báo 04/SS

|Thuộc tính|Mô tả chi tiết|
|---|---|
|**Mã chức năng**|TBSS\-FR\-002|
|**Tên chức năng**|Xem bản thể hiện thông báo 04/SS|
|**Mô tả ngắn**|Cho phép EU xem bản thể hiện HTML của thông báo theo mẫu 04/SS\-HĐĐT\.|
|**Trigger**|EU chọn thao tác **Xem** tại một dòng thông báo trên danh sách\.|
|**Vai trò / Quyền hạn**|EU đã đăng nhập, có quyền xem thông báo của tài khoản\.|
|**Pre\-conditions**|Thông báo tồn tại trong danh sách TBSS\.|
|**Luồng chính**|**Bước 1:** EU chọn **\[Xem\]** tại dòng thông báo\.<br>**Bước 2:** Hệ thống mở cửa sổ xem và tải bản thể hiện HTML của thông báo\.<br>**Bước ****3****:** EU xem, có thể chọn **\[In\]** \(FR\-003\) hoặc **\[Đóng\]**\.|
|**Luồng ngoại lệ**|**EX\-01 – Bước 2:** Không tải được bản thể hiện → báo “Không thể tải bản thể hiện thông báo”, đóng cửa sổ\.|
|**Luồng thay thế**|**AF\-01:** EU chọn **\[Đóng\]** → đóng cửa sổ, quay lại danh sách giữ nguyên điều kiện lọc\.|
|**Post\-conditions**|Không thay đổi dữ liệu\.|
|**Phản hồi hệ thống**|Hiển thị bản thể hiện hoặc thông báo lỗi\.|
|**Quy tắc nghiệp vụ**|**TBSS\-BR****\-00****9:** Cột “Tính chất” hiển thị bằng chữ theo `tchat` \(1 Hủy, 2 Điều chỉnh, 3 Thay thế, 4 Giải trình\)\.<br>**TBSS\-BR\-****0****10:** Bản thể hiện dựng từ dữ liệu thông báo; XML gốc được bảo toàn\.<br>**TBSS\-BR\-****0****12:** Bản thể hiện chỉ để xem nội dung; không có thao tác mở/xem thông tin hóa đơn hoặc điều hướng sang INVOIC\.|
|**Tiêu chí chấp nhận \(AC\)**|**AC\-01:** Mở được bản thể hiện đúng tiêu đề mẫu 04/SS\.<br>**AC\-02:** Bảng liệt kê đủ các hóa đơn trong thông báo với các cột: STT, Mã CQT cấp \(nếu có\), Ký hiệu mẫu số \& ký hiệu hóa đơn, Số hóa đơn, Ngày lập, Loại áp dụng, Tính chất \(chữ\), Lý do\.<br>**AC\-0****3****:** Lỗi tải → có thông báo, không treo màn hình\.|

---

## 2\.3\. TBSS\-UC\-003

### TBSS\-FR\-003 – In thông báo 04/SS

|Thuộc tính|Mô tả chi tiết|
|---|---|
|**Mã chức năng**|TBSS\-FR\-003|
|**Tên chức năng**|In thông báo 04/SS|
|**Mô tả ngắn**|Cho phép EU in bản thể hiện thông báo thông qua chức năng in của trình duyệt\.|
|**Trigger**|EU chọn **\[In\]** trong cửa sổ xem bản thể hiện \(hoặc tại dòng danh sách\)\.|
|**Vai trò / Quyền hạn**|Như TBSS\-FR\-002\.|
|**Pre\-conditions**|Bản thể hiện đã tải thành công\.|
|**Luồng chính**|**Bước 1:** EU chọn **\[In\]**\.<br>**Bước 2:** Hệ thống gọi hộp thoại in với nội dung bản thể hiện\.<br>**Bước 3:** EU thực hiện in/hủy tại hộp thoại in\.|
|**Luồng ngoại lệ**|**EX\-01:** Không in được bản thể hiện → báo “Không thể in bản thể hiện thông báo”, đóng cửa sổ\.|
|**Luồng thay thế**|**AF\-01:** EU hủy tại hộp thoại in → quay lại cửa sổ xem\.|
|**Post\-conditions**|Không thay đổi dữ liệu\.|
|**Phản hồi hệ thống**|Mở hộp thoại in hoặc thông báo lỗi\.|
|**Quy tắc nghiệp vụ**|**TBSS\-BR\-****0****10:** Nội dung in trùng bản thể hiện đang xem\.|
|**Tiêu chí chấp nhận \(AC\)**|**AC\-01:** Bấm \[In\] mở được hộp thoại in với nội dung bản thể hiện\.<br>**AC****\-0****2:** Nội dung in đầy đủ, đúng khổ giấy A4\.|

---

## 2\.4\. TBSS\-UC\-004

### TBSS\-FR\-004 – Đồng bộ thông báo 04/SS \(gồm phân loại chiều và liên kết hóa đơn gốc\)

|Thuộc tính|Mô tả chi tiết|
|---|---|
|**Mã chức năng**|TBSS\-FR\-004|
|**Tên chức năng**|Đồng bộ thông báo 04/SS|
|**Mô tả ngắn**|Lấy thông báo 04/SS từ CQT về mSMI; với mỗi thông báo, xác định chiều Mua vào/Bán ra, bỏ qua thông báo không đủ điều kiện, lưu thông báo đủ điều kiện và liên kết với hóa đơn gốc\. Phân loại chiều và liên kết là các bước trong quy trình đồng bộ, không phải chức năng riêng\.|
|**Trigger**|1\. **Thủ công:** EU chọn **\[Đồng bộ 04/SS\]** tại màn hình danh sách TBSS\.<br>2\. **Tự động:** hệ thống kích hoạt đồng bộ 04/SS theo lịch cấu hình, có retry\.|
|**Vai trò / Quyền hạn**|Thủ công: EU có quyền với tài khoản thuế\. Tự động: hệ thống\.|
|**Pre\-conditions**|1\. Tài khoản thuế đã kết nối CQT thành công \(có phiên/token hợp lệ – TAXACC\)\.<br>2\. Dữ liệu hóa đơn của tài khoản đã được đồng bộ về INVOIC \(là cơ sở đối chiếu\)\.|
|**Luồng chính – Đồng bộ**|**Bước 1:** \(Thủ công\) EU chọn tài khoản, khoảng ngày và **\[Đồng bộ 04/SS\]**\. Hệ thống kiểm tra điều kiện đầu vào \(EX\-01…03\)\. \(Tự động\) hệ thống xác định tài khoản và khoảng thời gian cần đồng bộ\.<br>**Bước 2:** Hệ thống gọi CQT lấy danh sách thông báo 04/SS trong khoảng thời gian\.<br>**Bước 3:** Với từng thông báo, hệ thống lấy toàn văn XML: MST gửi 04/SS và danh sách hóa đơn \(`dshdon`\)\.<br>**Bước 4:** Thực hiện phân loại chiều\.<br>**Bước 5:** Thông báo đủ điều kiện → hệ thống lưu thông báo \(dữ liệu, XML gốc, trạng thái CQT\)\.<br>**Bước 6:** Thực hiện liên kết hóa đơn gốc\.<br>**Bước 7:** Kết thúc, hệ thống ghi nhận kết quả phiên đồng bộ và thông báo số lượng thông báo mới \(thủ công: hiển thị cho EU; sau đó làm mới danh sách\)\.|
|**Luồng con – Phân loại chiều \(Bước 4\)**|**4\.1:** Nếu **MST tài khoản = MST gửi 04/SS** → thông báo thuộc chiều **Bán ra**\.<br>**4\.2:** Nếu **MST tài khoản ≠ MST gửi 04/SS**:<br>• Với từng hóa đơn trong `dshdon`, tìm trong danh sách hóa đơn của tài khoản theo bộ khóa \(MST bán = MST gửi 04/SS, mẫu số, ký hiệu, số hóa đơn\)\.<br>• Nếu có **ít nhất 1** hóa đơn khớp **và** `type` = `purchase` hoặc `purchase_sco` → chiều **Mua vào**\.<br>• Nếu **không có** hóa đơn nào thỏa → **bỏ qua**, không lưu thông báo\.|
|**Luồng con – Liên kết hóa đơn gốc \(Bước 6\)**|**6\.1:** Với từng dòng hóa đơn trong `dshdon`, tìm hóa đơn của tài khoản theo bộ khóa\.<br>**6\.2:** Tìm thấy → ghi nhận quan hệ liên kết giữa thông báo và hóa đơn\.<br>**6\.3:** Không tìm thấy → không ghi nhận liên kết cho dòng đó; thông báo vẫn được lưu\.|
|**Luồng ngoại lệ**|**EX\-01 – Bước 1 \(thủ công\):** Tài khoản chưa kết nối/không có token → báo “Vui lòng đăng nhập tài khoản thuế trước khi đồng bộ”, không gọi CQT\.<br>**EX\-02 – Bước 1:** Thiếu/sai khoảng ngày \(từ \> đến, ngày tương lai\) → báo lỗi, không đồng bộ\.<br>**EX\-03 – Bước 1:** Đang có phiên đồng bộ 04/SS của tài khoản chạy → báo “Đang có tiến trình đồng bộ”, không tạo phiên mới\.<br>**EX\-04 – Bước 2:** CQT lỗi/timeout/phiên hết hạn → ghi nhận lỗi phiên; \(tự động\) retry theo cấu hình; hết lượt retry → dừng và ghi lỗi; \(thủ công\) báo lỗi cho EU\.<br>**EX\-05 – Bước 3:** XML một thông báo lỗi/không đọc được → ghi lỗi thông báo đó, tiếp tục các thông báo còn lại\.\.|
|**Luồng thay thế**|**AF\-01:** Thông báo đã tồn tại do đồng bộ trước → không tạo trùng; cập nhật trạng thái CQT nếu thay đổi\.<br>**AF\-02:** Nhiều thông báo cùng liên quan một hóa đơn → ghi nhận đủ các liên kết\.|
|**Post\-conditions**|Thông báo đủ điều kiện được lưu; liên kết với hóa đơn gốc \(nếu tìm thấy\) được ghi nhận và INVOIC đọc được; có log phiên đồng bộ\.|
|**Phản hồi hệ thống**|Thủ công: thông báo thành công kèm số thông báo mới / lỗi\. Tự động: ghi log, không hiển thị popup\.|
|**Quy tắc nghiệp vụ**|**TBSS\-BR****\-00****1:** MST tài khoản = MST gửi 04/SS → Bán ra\.<br>**TBSS\-BR****\-00****2:** Khác MST \+ ≥1 hóa đơn khớp bộ khóa và `type` ∈ \{`purchase`,`purchase_sco`\} → Mua vào\.<br>**TBSS\-BR****\-00****3:** Khác MST \+ không có hóa đơn thỏa → bỏ qua\.<br>**TBSS\-BR****\-00****5:** Thủ công tại màn hình danh sách TBSS; tự động chạy sau đồng bộ hóa đơn tự động, theo lịch, có retry\.<br>**TBSS\-BR****\-00****6,**** 0****07****:** Liên kết trong chính quy trình đồng bộ theo bộ khóa; chỉ liên kết các dòng khớp hóa đơn của tài khoản\.<br>**TBSS\-BR****\-00****8:** Không xác định hóa đơn thay thế\.<br>**TBSS\-BR\-****0****10, ****0****11:** Bảo toàn XML gốc; lưu trạng thái CQT theo dữ liệu thực tế\.<br>**TBSS\-BR\-012: **Một hóa đơn có thể liên kết với nhiều thông báo 04/SS|
|**Tiêu chí chấp nhận \(AC\)**|**AC\-01:** MST tài khoản = MST gửi → thông báo lưu với chiều Bán ra, hiển thị ở tab Bán ra\.<br>**AC\-02:** MST khác, có hóa đơn khớp bộ khóa với `type=purchase` \(hoặc `purchase_sco`\) → lưu chiều Mua vào\.<br>**AC\-0****3****:** MST khác, không hóa đơn nào khớp → không lưu\.<br>**AC\-0****4****:** Thông báo có 3 hóa đơn, tài khoản có 2 → liên kết 2 hóa đơn, dòng còn lại không có liên kết, thông báo vẫn lưu\.<br>**AC\-0****5****:** Đồng bộ lại cùng khoảng thời gian → không phát sinh thông báo/liên kết trùng\.<br>**AC\-0****6****:** Hệ thống tự kích hoạt đồng bộ 04/SS; lỗi CQT → retry đúng cấu hình rồi dừng và có log\.<br>**AC\-0****7****:** XML gốc của mỗi thông báo lưu được và truy xuất được\.|

**Mô tả giao diện:** 

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=Zjc0NjEzOTAxYWMzNDY4ZTE3ZDM0MTJhNDIzNWUzMTdfOWE2NTU3YzRjNTBmM2RjOTUzN2YxYTYyZDkzNjEzZTdfSUQ6NzcxMzc4MTg0MjM1MjA4MjY5MV8xNzk2MzU3Mzk2OjE3OTY0NDM3OTZfVjM)



|Mục|Kiểu|Chi tiết|
|---|---|---|
|Tài khoản thuế|Dropdown \(mặc định tài khoản đang chọn\)|Bắt buộc|
|Từ ngày – Đến ngày|Date picker|Bắt buộc; ràng buộc theo EX\-02|
|\[Đồng bộ\]|Button|Đồng bộ chạy, hiển thị tiến độ/kết quả\.|
|Kết quả|Text|“Đã đồng bộ: x thông báo mới” hoặc lý do lỗi|

---

# 3\. Yêu cầu phi chức năng

|Mã NFR|Nhóm|Yêu cầu|FR áp dụng|
|---|---|---|---|
|NFR\-01|Hiệu năng|Truy vấn danh sách phân trang, không tải toàn bộ dữ liệu; chỉ tiêu thời gian đáp ứng chưa xác định|FR\-001|
|NFR\-02|Hiệu năng|Đồng bộ tự động không làm chậm tiến trình đồng bộ hóa đơn; đối chiếu bộ khóa phải dùng truy vấn có chỉ mục\.|FR\-004|
|NFR\-03|Độ tin cậy|Không tạo thông báo hoặc liên kết trùng khi đồng bộ lại/retry; lỗi một thông báo không làm mất các thông báo khác\.|FR\-004|
|NFR\-04|Toàn vẹn dữ liệu|XML gốc được lưu nguyên vẹn; bản thể hiện nhất quán với XML\.|FR\-002, FR\-004|
|NFR\-05|Bảo mật|Người dùng chỉ truy cập thông báo của tài khoản thuế được phân quyền \(kể cả khi gọi trực tiếp URL bản thể hiện\)\.|FR\-001, FR\-002, FR\-003|
|NFR\-06|Khả năng giám sát|Ghi log phiên đồng bộ: thời điểm, tài khoản, số thông báo nhận/bỏ qua/lỗi, số liên kết, lý do lỗi; không ghi token/mật khẩu\.|FR\-004|
|NFR\-07|Khả dụng|Lỗi kết nối CQT được ghi nhận và có cơ chế retry; không ảnh hưởng các phân hệ khác\.|FR\-004|
|NFR\-08|Khả năng sử dụng|Thông báo lỗi/validation rõ nguyên nhân; giao diện giữ thao tác tương tự v1 để người dùng cũ không phải học lại\.|FR\-001…FR\-004|

---

