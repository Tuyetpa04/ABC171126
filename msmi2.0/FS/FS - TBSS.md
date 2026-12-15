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
|v1.1|15/12/2026|Cập nhật theo BRD: tách đồng bộ thủ công và tiếp nhận/phân loại/liên kết; bổ sung liên kết hai chiều, phiên bản 04/SS|BA|Draft|

---

# 1\. Tổng quan

## 1\.1\. Mục đích

Đặc tả chức năng phân hệ TBSS của mSMI 2.0, gồm tra cứu danh sách; xem và in bản in theo phiên bản XML; khởi tạo đồng bộ thủ công qua SYNC; tiếp nhận thông báo từ cơ chế tự động hoặc kết quả đồng bộ thủ công; phân loại chiều, liên kết hóa đơn theo từng dòng và bổ sung liên kết khi hóa đơn được đồng bộ về sau. TBSS không trực tiếp kết nối hoặc gọi API CQT.

## 1.2. Phạm vi

|Trong phạm vi|Ngoài phạm vi|
|---|---|
|Tra cứu danh sách 04/SS theo tài khoản thuế, chiều và nhóm phiên bản (TBSS-FR-001)|Lập mới và gửi 04/SS lên CQT|
|Xem bản in theo phiên bản XML (TBSS-FR-002)|Xây dựng màn hình chi tiết thông báo riêng|
|In bản in 04/SS (TBSS-FR-003)|Xem thông tin hóa đơn hoặc điều hướng sang INVOIC từ bản in|
|Đồng bộ thủ công tại TBSS, gửi yêu cầu sang SYNC (TBSS-FR-004)|TBSS trực tiếp kết nối/gọi API CQT hoặc quản lý phiên/token|
|Tiếp nhận, phân loại và liên kết hai chiều (TBSS-FR-005)|Xác định/liên kết hóa đơn mới thay thế hóa đơn gốc|
|Cung cấp dữ liệu liên kết để INVOIC truy xuất|Hiển thị icon và xem 04/SS tại chi tiết hóa đơn (FS INVOIC)|
||Quản lý tài khoản thuế/token/kết nối CQT (TAXACC)|

## 1\.3\. Tài liệu tham chiếu

|Tài liệu|Nội dung tham chiếu|
|---|---|
|BRD TBSS v1.2 – Draft|Phạm vi, UC/FR và các quy tắc TBSS-BR-001…018|
|DOC\-v2\.0 `tbss/DOC-04-business-rules`|Mã tính chất `tchat`, dữ liệu XML/bản thể hiện|
|DOC\-v2\.0 `tbss/DOC-05-use-cases`, `DOC-06-srs`, `DOC-07-acceptance-criteria`|Luồng tham khảo, cột danh sách, mẫu bản thể hiện|
|FE as\-is `02-luong-nghiep-vu/04-hoa-don.md` \(INV\-07\)|Màn hình `/hoa-don/tbss`, xem HTML, in|
|FE as\-is `03-quy-tac-va-trang-thai/10-danh-muc-trang-thai.md` \(mục 21\)|Trạng thái `tbss.ttxly`, `tbss.kqtnhan`|
|FE as\-is `02-luong-nghiep-vu/05-dong-bo-hoa-don.md`, `03-quy-tac-va-trang-thai/04-dong-bo-va-tai-hang-loat.md`|Mẫu validation đồng bộ \(tham khảo cho FR\-04\)|
|HDSD mSMI 1\.0 – mục Thông báo 04SS|Chức năng hiện hành v1|
|FS mẫu: `srs-thay-doi-ky-hieu-ct`|Cấu trúc trình bày FS|

## 1.4. Thuật ngữ

|Thuật ngữ|Giải thích|
|---|---|
|TBSS|Phân hệ quản lý thông báo hóa đơn sai sót|
|04/SS|Thông báo hóa đơn điện tử có sai sót, Mẫu 04/SS-HĐĐT|
|CQT|Cơ quan Thuế|
|EU|Người dùng cuối (kế toán viên)|
|MST gửi/lập 04/SS|MST của người nộp thuế lập/gửi thông báo; dùng để phân loại chiều|
|MST tài khoản|MST tài khoản thuế đang được chọn/xử lý trong mSMI|
|Bộ khóa liên kết hóa đơn|MST người bán trên hóa đơn, ký hiệu mẫu hóa đơn, ký hiệu hóa đơn và số hóa đơn|
|PBan|Trường XML nhận diện phiên bản thông điệp 04/SS|
|Loai|Trường có ý nghĩa phụ thuộc phiên bản XML; không đồng nhất với TCTBao/TChat|
|TCTBao/TChat|Chỉ tiêu tính chất thông báo của phiên bản 2.0.0|
|dshdon|Danh sách hóa đơn kê khai trong thông báo 04/SS|
|type|Trường phân loại hóa đơn trong INVOIC; purchase và purchase_sco nhận diện hóa đơn mua vào|
|SYNC|Dịch vụ kết nối, gửi yêu cầu, nhận dữ liệu/phản hồi từ CQT và lưu dữ liệu đồng bộ|
|INVOIC / TAXACC|Phân hệ Quản lý hóa đơn / Quản lý tài khoản và kết nối thuế|

---

# 2\. Yêu cầu chức năng \(Functional Requirements\)

## 2.1. TBSS-UC-001

### TBSS-FR-001 – Tra cứu danh sách thông báo 04/SS

|Thuộc tính|Mô tả chi tiết|
|---|---|
|**Mã chức năng**|TBSS-FR-001|
|**Tên chức năng**|Tra cứu danh sách thông báo 04/SS|
|**Mô tả ngắn**|Tra cứu thông báo 04/SS đã tiếp nhận theo tài khoản thuế, chiều Mua vào/Bán ra, nhóm phiên bản và điều kiện lọc.|
|**Trigger**|EU mở menu Quản lý hóa đơn → Thông báo hóa đơn sai sót (04/SS).|
|**Vai trò / Quyền hạn**|EU đã đăng nhập và có quyền truy cập dữ liệu tài khoản thuế.|
|**Pre-conditions**|EU có tài khoản thuế; thông báo đã được SYNC cung cấp và TBSS tiếp nhận.|
|**Luồng chính**|**Bước 1:** EU truy cập màn hình. <br>**Bước 2:** Hệ thống nạp tài khoản thuế. <br>**Bước 3:** Hiển thị hai tab “04/SS – Định dạng mới (2.1.0, 2.1.1)” và “04/SS – Định dạng cũ (2.0.0)”; tab định dạng mới mặc định. <br>**Bước 4:** Mặc định hiển thị chiều Bán ra; EU có thể chuyển sang Mua vào. <br>**Bước 5:** EU nhập điều kiện lọc và chọn [Tìm kiếm]. <br>**Bước 6:** Hệ thống truy vấn theo tài khoản, tab phiên bản, chiều và điều kiện lọc.|
|**Luồng ngoại lệ**|**EX-01:** Chưa có tài khoản thuế → hướng dẫn khai báo tại TAXACC. **EX-02:** Từ ngày lớn hơn Đến ngày → báo lỗi, không truy vấn. **EX-03:** Không có kết quả → hiển thị “Không có dữ liệu”. **EX-04:** Truy vấn lỗi → thông báo lỗi, giữ điều kiện lọc.|
|**Luồng thay thế**|EU đổi tài khoản, tab, chiều hoặc trang → truy vấn lại theo điều kiện mới.|
|**Post-conditions**|Danh sách hiển thị đúng điều kiện; không thay đổi dữ liệu.|
|**Phản hồi hệ thống**|Hiển thị bảng kết quả và tổng số bản ghi hoặc thông báo lỗi.|
|**Quy tắc nghiệp vụ**|BR-004: chỉ thông báo đã xác định chiều xuất hiện trong danh sách Mua vào/Bán ra; thông báo chưa xác định chiều vẫn được bảo toàn. BR-014: phân nhóm theo PBan, hai tab dùng chung dữ liệu nền. BR-009: tính chất 2.0.0 đọc từ TCTBao/TChat. BR-016: không suy diễn tính chất 2.1.x từ Loai. BR-011: trạng thái theo dữ liệu SYNC và mapping đã xác nhận.|
|**Tiêu chí chấp nhận (AC)**|**AC-01:** Tab 2.1.0/2.1.1 mặc định và chỉ chứa hai PBan này. **AC-02:** Tab 2.0.0 chỉ chứa PBan 2.0.0. **AC-03:** Phân nhóm theo PBan, không theo ngày lập/ngày đồng bộ. **AC-04:** Mặc định Bán ra; Mua vào chỉ hiển thị thông báo đã phân loại Mua vào. **AC-05:** Thông báo chưa xác định chiều không xuất hiện trong hai danh sách nhưng không bị xóa. **AC-06:** Từ ngày lớn hơn Đến ngày → báo lỗi. **AC-07:** Không có dữ liệu → hiển thị “Không có dữ liệu”.|

**Mô tả giao diện:**

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=MGUzNTczNjM5YmI4MzgwNjJlMjM1ZWE5MzY2Mzg5N2JfNjdlYWIxZmIyOWIzNjY3MjkyN2I4ZTQzYWViZDFlYTFfSUQ6NzcxMzc4MTM3OTA0MDgyNTEwNV8xNzk2MzU3Mzk2OjE3OTY0NDM3OTZfVjM)
![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=MDM5ZjUzNDRjOTY2NjJhOWYwYzU1OTkzMTRlN2FkYTNfNDUyOWY1OTc5MWE2Njg3YzE3NWE1MTcxNTY4Yjg0NzdfSUQ6NzcxMzc4MTYwMDQxNjIwNjYwMV8xNzk2MzU3Mzk2OjE3OTY0NDM3OTZfVjM)

|Mục / Component|Kiểu|Chi tiết|
|---|---|---|
|Tài khoản thuế|Dropdown|Danh sách tài khoản thuế được phép truy cập.|
|Nhóm phiên bản|Hai tab|Định dạng mới (2.1.0, 2.1.1) và định dạng cũ (2.0.0); tab mới mặc định.|
|Chiều|Tab/Dropdown|Mua vào / Bán ra; mặc định Bán ra.|
|Điều kiện lọc|Các trường tìm kiếm hiện có|Lọc theo trường được hỗ trợ.|
|Tính chất|Chỉ áp dụng cho 2.0.0|Đọc từ TCTBao/TChat. Với 2.1.x không dùng Loai thay thế Tính chất; cách ẩn cột hay để trống chưa được BRD chốt.|
|Bảng kết quả|Table phân trang|Hiển thị thông tin theo tab/chiều đang chọn.|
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
|**Quy tắc nghiệp vụ**|BR-009: PBan 2.0.0 đọc tính chất từ TCTBao/TChat. BR-016: PBan 2.1.x không suy diễn tính chất từ Loai. BR-010, BR-017: bảo toàn XML và kết xuất theo đúng phiên bản. BR-013: bản in không điều hướng sang INVOIC.|
|**Tiêu chí chấp nhận (AC)**|**AC-01:** Mở đúng bản in thông báo. **AC-02:** Kết xuất theo PBan XML gốc. **AC-03:** 2.0.0 thể hiện TCTBao/TChat; 2.1.x không dùng Loai thay thế Tính chất. **AC-04:** Không điều hướng sang INVOIC từ bản in. **AC-05:** Lỗi tải bản in được thông báo.|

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

## 2.4. TBSS-UC-004

### TBSS-FR-004 – Đồng bộ thủ công thông báo 04/SS

|Thuộc tính|Mô tả chi tiết|
|---|---|
|**Mã chức năng**|TBSS-FR-004|
|**Tên chức năng**|Đồng bộ thủ công thông báo 04/SS|
|**Mô tả ngắn**|EU khởi tạo đồng bộ thủ công tại TBSS, chọn khoảng thời gian và gửi yêu cầu sang SYNC. SYNC kết nối CQT, nhận dữ liệu/phản hồi, lưu XML gốc/PBan và xử lý trùng. TBSS không trực tiếp gọi API CQT.|
|**Trigger**|EU chọn [Đồng bộ 04/SS] tại màn hình danh sách TBSS.|
|**Vai trò / Quyền hạn**|EU có quyền thao tác với tài khoản thuế được chọn.|
|**Pre-conditions**|Tài khoản thuế được cấu hình kết nối tại TAXACC; EU có quyền truy cập.|
|**Luồng chính**|**Bước 1:** EU chọn tài khoản và khoảng thời gian. **Bước 2:** Chọn [Đồng bộ 04/SS]. **Bước 3:** TBSS kiểm tra đầu vào/trạng thái phiên. **Bước 4:** TBSS gửi yêu cầu cùng tài khoản/khoảng thời gian sang SYNC. **Bước 5:** SYNC kết nối CQT, nhận dữ liệu/phản hồi, lưu XML/PBan và xử lý trùng. **Bước 6:** SYNC cung cấp dữ liệu cho TBSS xử lý theo FR-005. **Bước 7:** TBSS hiển thị trạng thái/kết quả theo phản hồi SYNC.|
|**Luồng ngoại lệ**|**EX-01:** Thiếu tài khoản/khoảng thời gian → yêu cầu bổ sung. **EX-02:** Từ ngày lớn hơn Đến ngày → báo lỗi, không gửi. **EX-03:** Tài khoản chưa đủ điều kiện kết nối → báo lỗi, TBSS không gọi CQT. **EX-04:** Đang có yêu cầu cùng tài khoản → không tạo yêu cầu trùng. **EX-05:** CQT/SYNC lỗi hoặc timeout → hiển thị lỗi do SYNC trả về; retry thuộc SYNC.|
|**Luồng thay thế**|SYNC nhận thông báo đã tồn tại → xử lý trùng, không tạo bản ghi trùng. Không có dữ liệu mới → thông báo không có thông báo mới.|
|**Post-conditions**|Yêu cầu được gửi sang SYNC; dữ liệu SYNC cung cấp được TBSS xử lý theo FR-005.|
|**Phản hồi hệ thống**|Hiển thị trạng thái gửi yêu cầu/hoàn tất/lỗi và số lượng thông báo mới nếu SYNC cung cấp.|
|**Quy tắc nghiệp vụ**|BR-005: với đồng bộ thủ công TBSS gửi yêu cầu sang SYNC, SYNC kết nối CQT. Phân loại/liên kết thuộc FR-005.|
|**Tiêu chí chấp nhận (AC)**|**AC-01:** Gửi yêu cầu hợp lệ sang SYNC. **AC-02:** TBSS không gọi API CQT. **AC-03:** Khoảng thời gian không hợp lệ → không gửi. **AC-04:** Không tạo yêu cầu trùng cùng tài khoản. **AC-05:** Dữ liệu SYNC cung cấp chuyển sang FR-005. **AC-06:** Retry kết nối CQT do SYNC xử lý.|

|Mục|Kiểu|Chi tiết|
|---|---|---|
|Tài khoản thuế|Dropdown|Chọn tài khoản cần đồng bộ.|
|Từ ngày – Đến ngày|Date picker|Bắt buộc; Từ ngày không lớn hơn Đến ngày.|
|[Đồng bộ 04/SS]|Button|Gửi yêu cầu thủ công sang SYNC.|
|Kết quả|Text/Status|Trạng thái/kết quả do SYNC trả về.|
---

## 2.5. TBSS-UC-005

### TBSS-FR-005 – Tiếp nhận, phân loại và liên kết thông báo 04/SS với hóa đơn

|Thuộc tính|Mô tả chi tiết|
|---|---|
|**Mã chức năng**|TBSS-FR-005|
|**Tên chức năng**|Tiếp nhận, phân loại và liên kết thông báo 04/SS với hóa đơn|
|**Mô tả ngắn**|TBSS tiếp nhận thông báo từ SYNC theo cơ chế tự động hoặc sau đồng bộ thủ công; bảo toàn thông báo chưa xác định chiều/chưa liên kết; phân loại chiều khi tiếp nhận; liên kết từng dòng và bổ sung liên kết khi hóa đơn mới được đồng bộ về.|
|**Trigger**|SYNC chuyển thông báo mới tự động; SYNC cung cấp thông báo sau đồng bộ thủ công; hoặc hóa đơn mới được đồng bộ về INVOIC.|
|**Vai trò / Quyền hạn**|Xử lý tự động bởi TBSS; EU không thao tác phân loại/liên kết thủ công.|
|**Pre-conditions**|SYNC cung cấp thông báo cùng XML gốc/PBan; có MST tài khoản để phân loại; dữ liệu INVOIC có thể tra cứu nếu đã tồn tại.|
|**Luồng chính A – Tiếp nhận thông báo mới**|**Bước 1:** TBSS nhận thông báo từ SYNC. **Bước 2:** Bảo toàn thông báo, XML gốc/PBan và xử lý chống trùng. **Bước 3:** So sánh MST tài khoản với MST gửi/lập 04/SS. **Bước 4:** Nếu trùng, phân loại Bán ra. **Bước 5:** Nếu khác, tìm hóa đơn mua vào theo từng dòng bằng bộ khóa liên kết; nếu có ít nhất một hóa đơn khớp và `type` là `purchase` hoặc `purchase_sco`, phân loại Mua vào. **Bước 6:** Nếu khác MST nhưng không tìm thấy hóa đơn mua vào phù hợp, vẫn lưu thông báo trạng thái Chưa xác định chiều; không xóa và không tự đưa vào danh sách Mua vào/Bán ra. **Bước 7:** Với thông báo đã xác định chiều, đối chiếu từng dòng `dshdon` với hóa đơn đã tồn tại; dòng khớp thì liên kết, dòng không khớp để trống liên kết; vẫn lưu thông báo.|
|**Luồng chính B – Hóa đơn mới được đồng bộ về**|**Bước 1:** INVOIC/hệ thống phát sinh sự kiện hóa đơn mới được đồng bộ. **Bước 2:** TBSS tìm thông báo đã tồn tại có dòng chưa liên kết. **Bước 3:** Đối chiếu theo MST người bán trên hóa đơn + ký hiệu mẫu hóa đơn + ký hiệu hóa đơn + số hóa đơn. **Bước 4:** Nếu khớp, ghi nhận liên kết bổ sung; nếu không, giữ nguyên chưa liên kết. **Bước 5:** Không phân loại lại chiều trong luồng này.|
|**Luồng ngoại lệ**|XML/dữ liệu không đọc được → ghi nhận lỗi thông báo, không dừng các thông báo khác. Thiếu MST tài khoản/MST gửi → bảo toàn thông báo, chưa xác định chiều. Không tìm thấy hóa đơn → để trống liên kết dòng, không xóa thông báo/dòng. Không tìm thấy dòng chưa liên kết phù hợp với hóa đơn mới → không tạo liên kết.|
|**Luồng thay thế**|Thông báo đã tiếp nhận → không tạo bản ghi trùng. Nhiều dòng → đối chiếu độc lập. Một hóa đơn được tham chiếu bởi nhiều thông báo → ghi nhận đủ quan hệ.|
|**Post-conditions**|Thông báo được bảo toàn; thông báo đã xác định chiều hiển thị trong danh sách tương ứng; thông báo chưa xác định chiều không tự xuất hiện trong hai danh sách; dòng chưa liên kết có thể được liên kết bổ sung khi hóa đơn mới về.|
|**Phản hồi hệ thống**|Xử lý nền; kết quả phản ánh trong danh sách TBSS và dữ liệu liên kết để INVOIC truy xuất.|
|**Quy tắc nghiệp vụ**|BR-001…004: phân loại chiều và bảo toàn thông báo. BR-006: khi thông báo mới đến, tìm hóa đơn đã tồn tại theo từng dòng. BR-007: ghi nhận liên kết từng dòng. BR-018: khi hóa đơn mới về, tìm thông báo/dòng chưa liên kết và bổ sung liên kết. BR-012: một hóa đơn có thể liên kết nhiều thông báo. BR-005: dữ liệu đến từ hai cơ chế tự động/thủ công.|
|**Tiêu chí chấp nhận (AC)**|**AC-01:** MST tài khoản trùng MST gửi/lập → Bán ra. **AC-02:** MST khác và có hóa đơn mua vào khớp, `type` là `purchase`/`purchase_sco` → Mua vào. **AC-03:** MST khác nhưng không tìm thấy hóa đơn mua vào → thông báo vẫn lưu trạng thái Chưa xác định chiều, không xuất hiện trong hai danh sách. **AC-04:** Thông báo mới đến và hóa đơn đã tồn tại → dòng khớp được liên kết. **AC-05:** Dòng không khớp vẫn lưu, để trống liên kết. **AC-06:** Hóa đơn mới về → tìm thông báo cũ còn dòng chưa liên kết và bổ sung liên kết nếu khớp. **AC-07:** Luồng hóa đơn mới về không phân loại lại chiều. **AC-08:** Một hóa đơn có thể liên kết nhiều thông báo. **AC-09:** Bộ khóa chỉ gồm MST người bán trên hóa đơn, ký hiệu mẫu hóa đơn, ký hiệu hóa đơn, số hóa đơn; không thêm MST gửi/lập 04/SS. **AC-10:** XML/PBan được bảo toàn, không tạo thông báo/liên kết trùng.|
---

# 3\. Yêu cầu phi chức năng

|Mã NFR|Nhóm|Yêu cầu|FR áp dụng|
|---|---|---|---|
|NFR\-01|Hiệu năng|Truy vấn danh sách phân trang, không tải toàn bộ dữ liệu; chỉ tiêu thời gian đáp ứng chưa xác định|FR\-001|
|NFR\-02|Hiệu năng|Tiếp nhận thông báo và xử lý liên kết hai chiều không làm chậm tiến trình đồng bộ hóa đơn; đối chiếu bộ khóa phải dùng truy vấn có chỉ mục\.|FR\-005|
|NFR\-03|Độ tin cậy|Không tạo thông báo hoặc liên kết trùng khi SYNC đồng bộ lại/retry; lỗi một thông báo không làm mất các thông báo khác\.|FR\-004, FR\-005|
|NFR\-04|Toàn vẹn dữ liệu|XML gốc và PBan được bảo toàn; bản in nhất quán với phiên bản XML nguồn; thông báo chưa xác định chiều/chưa liên kết không bị loại bỏ\.|FR\-002, FR\-005|
|NFR\-05|Bảo mật|Người dùng chỉ truy cập thông báo của tài khoản thuế được phân quyền \(kể cả khi gọi trực tiếp URL bản thể hiện\)\.|FR\-001, FR\-002, FR\-003|
|NFR\-06|Khả năng giám sát|Ghi nhận kết quả yêu cầu đồng bộ thủ công và log tiếp nhận/liên kết: tài khoản, số thông báo nhận/lỗi, số dòng đã/chưa liên kết, lý do lỗi; không ghi token/mật khẩu\.|FR\-004, FR\-005|
|NFR\-07|Khả dụng|Lỗi kết nối CQT do SYNC ghi nhận và retry; TBSS tiếp nhận trạng thái/kết quả SYNC, không trực tiếp retry kết nối CQT\.|FR\-004|
|NFR\-08|Khả năng sử dụng|Thông báo lỗi/validation rõ nguyên nhân; giao diện giữ thao tác tương tự v1 để người dùng cũ không phải học lại\.|FR\-001…FR\-005|

---

