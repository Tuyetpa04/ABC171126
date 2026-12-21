# FS\-TBSS v0\.2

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
|v0\.1|28/11/2026|Tạo mới FS phân hệ TBSS dựa trên BRD TBSS|BA|Draft|
|v0\.2|16/12/2026|- Chuyển đồng bộ sang module SYNC\.<br>- Cập nhật Căn cứ pháp lý theo luật mới nhất\.<br>- Cập nhật thông báo 04/SS theo 2 phiên bản\.|BA|Draft|

---

# 1\. Tổng quan

## 1\.1\. Mục đích

Đặc tả chức năng phân hệ TBSS của mSMI 2\.0, gồm tra cứu danh sách; xem bản in và tải bản in/XML theo phiên bản XML; khởi tạo đồng bộ thủ công qua SYNC; tiếp nhận thông báo từ cơ chế tự động hoặc kết quả đồng bộ thủ công; phân loại chiều, liên kết hóa đơn đã tồn tại khi tiếp nhận 04/SS và tự động tìm/bổ sung liên kết khi hóa đơn mới được đồng bộ về\. TBSS không trực tiếp kết nối hoặc gọi API CQT\.

## 1\.2\. Phạm vi

|Trong phạm vi|Ngoài phạm vi|
|---|---|
|Tra cứu danh sách 04/SS theo tài khoản thuế, chiều và nhóm phiên bản \(TBSS\-FR\-001\)|Lập mới và gửi 04/SS lên CQT|
|Xem bản thể hiện theo phiên bản XML; nhấn số hóa đơn để mở chi tiết hóa đơn gốc tại INVOIC \(TBSS\-FR\-002\)|Xây dựng màn hình chi tiết thông báo riêng|
|Tải bản in/XML 04/SS \(TBSS\-FR\-003\)|Điều hướng sang INVOIC từ bản in hoặc xây dựng màn hình chi tiết thông báo riêng|
|Đồng bộ thủ công tại TBSS, gửi yêu cầu sang SYNC \(TBSS\-FR\-004\)|TBSS trực tiếp kết nối/gọi API CQT hoặc quản lý phiên/token|
|Tiếp nhận, phân loại và liên kết khi tiếp nhận 04/SS \(TBSS\-FR\-005\); tự động tìm và bổ sung liên kết khi hóa đơn mới được đồng bộ về \(TBSS\-FR\-006\)|Xác định/liên kết hóa đơn mới thay thế hóa đơn gốc|
|Quản lý quan hệ liên kết 04/SS – hóa đơn gốc và cung cấp dữ liệu liên kết để INVOIC truy xuất \(`hasTbss`, `tbssInfo`\)|Hiển thị icon và xem 04/SS tại chi tiết hóa đơn \(FS INVOIC\)|
||Quản lý tài khoản thuế/token/kết nối CQT \(TAXACC\)|

## 1\.3\. Tài liệu tham chiếu

|Tài liệu|Nội dung tham chiếu|
|---|---|
|BRD TBSS v0\.2 – Draft|Phạm vi, UC/FR và các quy tắc TBSS\-BR\-001…018|
|DOC\-v2\.0 `tbss/DOC-04-business-rules`|Mã tính chất `tchat`, dữ liệu XML/bản thể hiện|
|DOC\-v2\.0 `tbss/DOC-05-use-cases`, `DOC-06-srs`, `DOC-07-acceptance-criteria`|Luồng tham khảo, cột danh sách, mẫu bản thể hiện|
|FE as\-is `02-luong-nghiep-vu/04-hoa-don.md` \(INV\-07\)|Màn hình `/hoa-don/tbss`, xem HTML, in|
|FE as\-is `03-quy-tac-va-trang-thai/10-danh-muc-trang-thai.md` \(mục 21\)|Trạng thái `tbss.ttxly`, `tbss.kqtnhan`|
|FE as\-is `02-luong-nghiep-vu/05-dong-bo-hoa-don.md`, `03-quy-tac-va-trang-thai/04-dong-bo-va-tai-hang-loat.md`|Mẫu validation đồng bộ \(tham khảo cho FR\-04\)|
|HDSD mSMI 1\.0 – mục Thông báo 04SS|Chức năng hiện hành v1|

## 1\.4\. Thuật ngữ

|Thuật ngữ|Giải thích|
|---|---|
|TBSS|Phân hệ quản lý thông báo hóa đơn sai sót|
|04/SS|Thông báo hóa đơn điện tử có sai sót, Mẫu 04/SS\-HĐĐT|
|CQT|Cơ quan Thuế|
|EU|Người dùng cuối \(kế toán viên\)|
|MST gửi/lập 04/SS|MST của người nộp thuế lập/gửi thông báo; dùng để phân loại chiều|
|MST tài khoản|MST tài khoản thuế đang được chọn/xử lý trong mSMI|
|Bộ khóa liên kết hóa đơn|MST người bán trên hóa đơn, ký hiệu mẫu hóa đơn, ký hiệu hóa đơn và số hóa đơn|
|PBan|Trường XML nhận diện phiên bản thông điệp 04/SS|
|Loai|Trường có ý nghĩa phụ thuộc phiên bản XML; không đồng nhất với TCTBao/TChat|
|TCTBao/TChat|Chỉ tiêu tính chất thông báo của phiên bản 2\.0\.0|
|dshdon|Danh sách hóa đơn kê khai trong thông báo 04/SS|
|type|Trường phân loại hóa đơn trong INVOIC; purchase và purchase\_sco nhận diện hóa đơn mua vào|
|SYNC|Dịch vụ kết nối, gửi yêu cầu, nhận dữ liệu/phản hồi từ CQT và lưu dữ liệu đồng bộ|
|INVOIC / TAXACC|Phân hệ Quản lý hóa đơn / Quản lý tài khoản và kết nối thuế|

---

# 2\. Yêu cầu chức năng \(Functional Requirements\)

## 2\.1\. TBSS\-UC\-001

### TBSS\-FR\-001 – Tra cứu Danh sách 04/SS theo từng hóa đơn

|Thuộc tính|Mô tả chi tiết|
|---|---|
|**Mã chức năng**|TBSS\-FR\-001|
|**Tên chức năng**|Tra cứu Danh sách 04/SS theo từng hóa đơn|
|**Mô tả ngắn**|Tra cứu danh sách 04/SS theo tài khoản thuế, loại hóa đơn \(Mua vào/Bán ra\), ngày thông báo và nhóm phiên bản\. Mỗi dòng kết quả tương ứng một hóa đơn trong `dshdon`; một thông báo có nhiều hóa đơn thì hiển thị thành nhiều dòng\.|
|**Trigger**|EU mở menu Quản lý hóa đơn → Thông báo hóa đơn sai sót \(04/SS\)\.|
|**Vai trò / Quyền hạn**|EU đã đăng nhập và có quyền truy cập dữ liệu tài khoản thuế\.|
|**Pre\-conditions**|EU có tài khoản thuế; thông báo đã được SYNC cung cấp và TBSS tiếp nhận\.|
|**Luồng chính**|**Bước 1:** EU truy cập màn hình\.<br>**Bước 2:** Hệ thống nạp tài khoản thuế\.<br>**Bước 3:** Hiển thị hai màn hình/tab tra cứu theo phiên bản: “04/SS mới – Từ ngày 01/06/2025” và “04/SS cũ – Trước ngày 01/06/2025”; tab “Từ ngày 01/06/2025” mặc định\. Tab thứ nhất chỉ chứa PBan 2\.1\.0/2\.1\.1, tab thứ hai chỉ chứa PBan trước 2\.1\.0\.<br>**Bước 4:** Mặc định hiển thị chiều Bán ra; EU có thể chuyển sang Mua vào\.<br>**Bước 5:** Hệ thống hiển thị bộ lọc và cột danh sách theo màn hình phiên bản đang chọn\. Các điều kiện và cột chung giữ cùng logic; trường đặc thù được thay đổi theo phiên bản XML\.<br>**Bước 6:** EU nhập điều kiện lọc và chọn \[Tìm kiếm\]\.<br>**Bước 7:** Hệ thống truy vấn các hóa đơn được kê khai trong `dshdon` theo điều kiện lọc, chiều và phiên bản của màn hình đang chọn; mỗi hóa đơn phù hợp được trả về thành một dòng kết quả\.|
|**Luồng ngoại lệ**|**EX\-01:** Chưa có tài khoản thuế → hướng dẫn khai báo tại TAXACC\.<br>**EX\-02:** Từ ngày lớn hơn Đến ngày → báo lỗi, không truy vấn\.<br>**EX\-03:** Không có kết quả → hiển thị “Không có dữ liệu”\.<br>**EX\-04:** Truy vấn lỗi → thông báo lỗi, giữ điều kiện lọc\.|
|**Luồng thay thế**|EU đổi tài khoản, tab, chiều hoặc trang → truy vấn lại theo điều kiện mới\.|
|**Post\-conditions**|Danh sách hiển thị đúng điều kiện; không thay đổi dữ liệu\.|
|**Phản hồi hệ thống**|Hiển thị bảng kết quả và tổng số bản ghi hoặc thông báo lỗi\.|
|**Quy tắc nghiệp vụ**|**BR\-004**: chỉ thông báo đã xác định chiều xuất hiện trong danh sách Mua vào/Bán ra; thông báo chưa xác định chiều vẫn được bảo toàn\.<br>**BR\-008**: phân nhóm theo PBan, hai tab dùng chung dữ liệu nền\.<br>**BR\-009**: tính chất 2\.0\.0 đọc từ TCTBao/TChat\.<br>**BR\-010**: với PBan 2\.1\.0/2\.1\.1, ánh xạ XML `Loai` thành **Loại thông báo** gồm **Thông báo/Giải trình**; không dùng `Loai` để suy diễn Tính chất của định dạng 2\.0\.0\.<br>**BR\-012**: trạng thái theo dữ liệu SYNC và mapping đã xác nhận\.|
|**Tiêu chí chấp nhận \(AC\)**|**AC\-01:** Tab “04/SS mới – Từ ngày 01/06/2025” mặc định và chỉ chứa PBan 2\.1\.0/2\.1\.1; tab “04/SS cũ – Trước ngày 01/06/2025” chỉ chứa PBan 2\.0\.0\. Hệ thống phân nhóm dữ liệu theo PBan, không theo ngày lập thông báo hoặc ngày đồng bộ\.<br>**AC\-02:** Phân nhóm theo PBan, không theo ngày lập/ngày đồng bộ\.<br>**AC\-03:** Hai màn hình dùng chung logic cho các bộ lọc/cột chung; chỉ trường đặc thù thay đổi theo phiên bản\.<br>**AC\-04:** Màn hình định dạng cũ có bộ lọc và cột Tính chất, lấy từ TCTBao/TChat\.<br>**AC\-05:** Màn hình định dạng mới có bộ lọc và cột Loại thông báo với hai giá trị Thông báo/Giải trình\.<br>**AC\-06:** Mặc định Bán ra; Mua vào chỉ hiển thị thông báo đã phân loại Mua vào\.<br>**AC\-07:** Thông báo chưa xác định chiều không xuất hiện trong hai danh sách nhưng không bị xóa\.<br>**AC\-08:** Từ ngày lớn hơn Đến ngày → báo lỗi\.<br>**AC\-09:** Không có dữ liệu → hiển thị “Không có dữ liệu”\.<br>**AC\-10:** Mỗi dòng kết quả tương ứng đúng một hóa đơn trong `dshdon`; thông báo có nhiều hóa đơn tạo nhiều dòng và thông tin cấp thông báo được lặp lại trên từng dòng tương ứng\.|

**Mô tả giao diện:**

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=NDVlMWUzMjNmMDZlYzQ5NDg1MjQ3ZmY3ZjJlZGY3ZTRfNzQ2NjM4M2FmYjYyZDYzYmExZDBiNTA4ZmRkNWE1ZTdfSUQ6NzcxOTc2MDUwNzE5NTg4NzM3N18xNzk3ODkyOTg2OjE3OTc5NzkzODZfVjM)

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=MjhkNGUzMmE3MmVkNDkyMzVlNmU1YTllNWJmODMzZDdfNDViYzMyNzFhZmExYjY4NzI4NTUyZWVkY2VhNTgyZTlfSUQ6NzcxOTc2MTI3NTg0ODI5ODI0Nl8xNzk3ODkyOTg2OjE3OTc5NzkzODZfVjM)

- Giao diện phục vụ 04SS phiên bản mới sẽ thay cột Tính chất bằng cột Loại thông báo

**Danh sách 04/SS theo từng hóa đơn – nguyên tắc hiển thị**

- Mỗi dòng kết quả tương ứng với một hóa đơn được kê khai trong `dshdon` của thông báo 04/SS; không phải mỗi dòng tương ứng một thông báo\.

- Nếu một thông báo 04/SS có nhiều hóa đơn trong `dshdon`, hệ thống hiển thị nhiều dòng, mỗi dòng cho một hóa đơn\.

- Các thông tin cấp thông báo \(ví dụ: Ngày thông báo, Kết quả, Loại thông báo/Tính chất theo phiên bản\) được hiển thị lặp lại trên từng dòng hóa đơn thuộc thông báo đó\.

- Các thông tin như Ký hiệu, Số hóa đơn, Ngày hóa đơn, Lý do, MST người bán và Tên người bán được lấy theo từng hóa đơn tương ứng trong `dshdon`\.

**Bộ lọc và cột danh sách dùng chung cho hai màn hình**

Các trường dưới đây có cùng ý nghĩa, cách nhập/lọc và cách hiển thị trên cả màn hình định dạng cũ và định dạng mới\. Với các trường thuộc hóa đơn, điều kiện lọc được áp dụng trên từng dòng hóa đơn\.

|BỘ LỌC CHUNG|Kiểu|Chi tiết|
|---|---|---|
|Tài khoản thuế|Dropdown|Chọn tài khoản thuế cần tra cứu\.|
|Loại hóa đơn|Dropdown|Chọn Mua vào/Bán ra; mặc định Bán ra\.|
|Ngày thông báo|Date range|Chọn khoảng ngày thông báo\.|
|Kết quả|Dropdown tại dòng lọc đầu tiên của danh sách|Lọc theo kết quả xử lý thông báo\.|
|Ký hiệu|Text input tại dòng lọc đầu tiên của danh sách|Nhập ký hiệu hóa đơn cần tìm\.|
|Số hóa đơn|Text input tại dòng lọc đầu tiên của danh sách|Nhập số hóa đơn cần tìm\.|
|Lý do|Text input tại dòng lọc đầu tiên của danh sách|Nhập nội dung lý do cần tìm\.|
|MST người bán/ mua|Text input tại dòng lọc đầu tiên của danh sách|Nhập MST người bán/mua trên hóa đơn\. Chiều bán ra nhập thông tin người mua, chiều mua vào nhập thông tin người bán\.|
|Tên người bán/ mua|Text input tại dòng lọc đầu tiên của danh sách|Nhập tên người bán/ mua trên hóa đơn\. Chiều bán ra nhập thông tin người mua, chiều mua vào nhập thông tin người bán\.|

|CỘT HIỂN THỊ CHUNG|Kiểu|Chi tiết|
|---|---|---|
|STT|Column|Số thứ tự dòng\.|
|Ngày thông báo|Column|Ngày thông báo 04/SS\.|
|Kết quả|Column|Kết quả xử lý thông báo; có bộ lọc tại dòng đầu tiên của danh sách\.|
|Ký hiệu|Column|Ký hiệu hóa đơn được thông báo; có bộ lọc tại dòng đầu tiên của danh sách\.|
|Số hóa đơn|Column|Số hóa đơn được thông báo; có bộ lọc tại dòng đầu tiên của danh sách\.|
|Ngày hóa đơn|Column|Ngày lập hóa đơn\.|
|Lý do|Column|Lý do thông báo sai sót; có bộ lọc tại dòng đầu tiên của danh sách\.|
|MST người bán/ mua|Column|MST người bán/ mua trên hóa đơn; có bộ lọc tại dòng đầu tiên của danh sách\. Chiều bán ra nhập thông tin người mua, chiều mua vào nhập thông tin người bán\.|
|Tên người bán/ mua|Column|Tên người bán/ mua trên hóa đơn; có bộ lọc tại dòng đầu tiên của danh sách\. Chiều bán ra nhập thông tin người mua, chiều mua vào nhập thông tin người bán\.|

**Tab “04/SS**** cũ**** – Trước ngày 01/06/2025” \(PBan 2\.0\.0\)**

|BỘ LỌC ĐẶC THÙ|Kiểu|Chi tiết|
|---|---|---|
|Tính chất|Dropdown tại dòng lọc đầu tiên của danh sách|Lọc theo TCTBao/TChat của thông báo 2\.0\.0: Hủy, Điều chỉnh, Thay thế, Giải trình\.|

|CỘT HIỂN THỊ ĐẶC THÙ|Kiểu|Chi tiết|
|---|---|---|
|Tính chất|Column|Hiển thị tính chất đọc từ TCTBao/TChat của thông báo 2\.0\.0; có bộ lọc tại dòng đầu tiên của danh sách\.|

**Tab “04/SS**** mới**** – Từ ngày 01/06/2025” \(PBan 2\.1\.0, 2\.1\.1\)**

|BỘ LỌC ĐẶC THÙ|Kiểu|Chi tiết|
|---|---|---|
|Loại thông báo|Dropdown tại dòng lọc đầu tiên của danh sách|Lọc theo loại thông báo: Thông báo/Giải trình\.|

|CỘT HIỂN THỊ ĐẶC THÙ|Kiểu|Chi tiết|
|---|---|---|
|Loại thông báo|Column|Hiển thị loại thông báo: Thông báo/Giải trình; có bộ lọc tại dòng đầu tiên của danh sách\. Đây là trường phân loại hiển thị của màn hình định dạng mới, được ánh xạ từ trường XML `Loai` theo TBSS\-BR\-010\.|

---

## 2\.2\. TBSS\-UC\-002

### TBSS\-FR\-002 – Xem bản in thông báo 04/SS

|Thuộc tính|Mô tả chi tiết|
|---|---|
|**Mã chức năng**|TBSS\-FR\-002|
|**Tên chức năng**|Xem bản in thông báo 04/SS|
|**Mô tả ngắn**|Cho phép EU mở và xem bản thể hiện của thông báo theo đúng phiên bản XML; tại bảng chi tiết, số hóa đơn được hiển thị dưới dạng liên kết để mở màn hình chi tiết hóa đơn gốc tương ứng tại INVOIC\. Cửa sổ xem chỉ phục vụ xem, không thực hiện in trực tiếp hoặc tải tệp\.|
|**Trigger**|EU chọn thao tác **Xem** tại một dòng thông báo trên danh sách\.|
|**Vai trò / Quyền hạn**|EU đã đăng nhập, có quyền xem thông báo của tài khoản\.|
|**Pre\-conditions**|Thông báo tồn tại trong danh sách TBSS\.|
|**Luồng chính**|**Bước 1:** EU chọn **\[Xem\]** tại dòng thông báo\.<br>**Bước 2:** Hệ thống mở cửa sổ và hiển thị bản thể hiện của thông báo theo PBan\.<br>**Bước 3:** EU nhấn vào số hóa đơn trong bảng chi tiết để mở màn hình chi tiết của hóa đơn gốc tương ứng tại INVOIC\.<br>**Bước 4:** EU đóng màn hình/cửa sổ chi tiết hóa đơn để quay lại cửa sổ xem thông báo 04/SS; EU có thể chọn **\[Đóng\]** để quay lại danh sách\.|
|**Luồng ngoại lệ**|**EX\-01 – Bước 2:** Không tải được bản in → báo “Không thể tải bản in thông báo”, đóng cửa sổ\.|
|**Luồng thay thế**|Không có\.|
|**Post\-conditions**|Không thay đổi dữ liệu\.|
|**Phản hồi hệ thống**|Hiển thị bản in trên cửa sổ xem hoặc thông báo lỗi\.|
|**Quy tắc nghiệp vụ**|**BR\-009**: PBan 2\.0\.0 đọc tính chất từ TCTBao/TChat\.<br>**BR\-010**: PBan 2\.1\.0/2\.1\.1 ánh xạ XML `Loai` thành Loại thông báo **Thông báo/Giải trình**; không dùng `Loai` để suy diễn Tính chất theo cấu trúc 2\.0\.0\.<br>**BR\-011**,<br>**BR\-015**: bảo toàn XML và kết xuất theo đúng phiên bản\.<br>**BR\-014**: số hóa đơn trong bảng chi tiết của cửa sổ xem là liên kết điều hướng đến hóa đơn gốc tương ứng tại INVOIC\.|
|**Tiêu chí chấp nhận \(AC\)**<br>|**AC\-01:** Mở đúng bản in thông báo\.<br>**AC\-02:** Hiển thị theo PBan XML gốc\.<br>**AC\-0****3****:** Cửa sổ xem không có thao tác in trực tiếp hoặc tải tệp; khi nhấn vào số hóa đơn trong bảng chi tiết, hệ thống mở đúng màn hình chi tiết hóa đơn gốc tương ứng tại INVOIC\.<br>**AC\-0****4****:** Lỗi tải/hiển thị bản in được thông báo\.|

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=ODUzZGI1MDUyMmI2MTZiYjQ1MWEwNDg0NGM0ZDc4MGJfNmY2NGQyNWRlMTE3NGNkN2E0OTQxYTI4YTE2NTc1ODRfSUQ6NzcyMDA3Mjc1NzQ4ODIwOTY3M18xNzk3ODkyOTg2OjE3OTc5NzkzODZfVjM)

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=ZmE5OTNjNjA3NDQ1N2JjZGQxZTFiYzdhNTM0M2U2MDNfMmJjZWI4ZWEzMjI5MjI5NGNjOTU3YWFhMjE3ZjdkNjVfSUQ6NzcyMDA3Mjc1NjQ2NDcxNzU4MV8xNzk3ODkyOTg2OjE3OTc5NzkzODZfVjM)

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=OWEwMTFiYzA1NTIwODhkODYxMzcyZTFlOGMyZDJmMGRfYWJmOTE2NGY5M2VkNWVhNjViNjlmOWE1YmFhZWFlMjdfSUQ6NzcyMDA3Mjc1NTg0ODE4NzY3MV8xNzk3ODkyOTg2OjE3OTc5NzkzODZfVjM)



---

## 2\.3\. TBSS\-UC\-003

### TBSS\-FR\-003 – Tải bản in/XML của thông báo 04/SS

|Thuộc tính|Mô tả chi tiết|
|---|---|
|**Mã chức năng**|TBSS\-FR\-003|
|**Tên chức năng**|Tải bản in/XML của thông báo 04/SS|
|**Mô tả ngắn**|Cho phép EU tải bản in hoặc XML gốc của thông báo 04/SS từ danh sách\.|
|**Trigger**|EU chọn thao tác tải tại dòng thông báo\.|
|**Vai trò / Quyền hạn**|EU đã đăng nhập và có quyền truy cập thông báo của tài khoản thuế\.|
|**Pre\-conditions**|Thông báo tồn tại trong danh sách TBSS; XML gốc/PBan đã được SYNC lưu và cung cấp\.|
|**Luồng chính**|**Bước 1:** EU chọn \[Tải bản in\] hoặc \[Tải XML\] tại dòng thông báo\.<br>**Bước 2:** Hệ thống xác định PBan\.<br>**Bước 3:** Nếu tải bản in, hệ thống kết xuất tệp theo đúng phiên bản XML; nếu tải XML, hệ thống tải XML gốc đã lưu\.<br>**Bước 4:** Trình duyệt tải tệp về thiết bị của EU\.|
|**Luồng ngoại lệ**|**EX\-01:** Không tìm thấy XML gốc hoặc PBan không hợp lệ → thông báo không thể tải dữ liệu\.<br>**EX\-02:** Kết xuất/tải tệp thất bại → thông báo lỗi và cho phép EU thao tác lại\.|
|**Luồng thay thế**|Không có\. Các lựa chọn tải bản in hoặc tải XML đã được mô tả trong Luồng chính\.|
|**Post\-conditions**|Tệp được tải về; dữ liệu thông báo không thay đổi\.|
|**Phản hồi hệ thống**|Tải tệp bản in hoặc XML gốc; hiển thị thông báo lỗi nếu không thành công\.|
|**Quy tắc nghiệp vụ**|**BR\-011**,<br>**BR\-015**: bảo toàn XML và kết xuất theo đúng phiên bản; không làm thay đổi ý nghĩa dữ liệu nguồn\.|
|**Tiêu chí chấp nhận \(AC\)**|**AC\-01:** Có thể tải bản in theo PBan\.<br>**AC\-02:** Có thể tải XML gốc đúng với dữ liệu SYNC đã lưu\.<br>**AC\-03:** Không thay đổi nội dung XML khi tải XML\.<br>**AC\-04:** Tệp tải xuống thuộc đúng thông báo/tài khoản thuế được phân quyền\.|

---

## 2\.4\. TBSS\-UC\-004

### TBSS\-FR\-004 – Đồng bộ thủ công thông báo 04/SS

|Thuộc tính|Mô tả chi tiết|
|---|---|
|**Mã chức năng**|TBSS\-FR\-004|
|**Tên chức năng**|Đồng bộ thủ công thông báo 04/SS|
|**Mô tả ngắn**|EU khởi tạo đồng bộ thủ công tại TBSS, chọn khoảng thời gian và gửi yêu cầu sang SYNC\. SYNC kết nối CQT, nhận dữ liệu/phản hồi, lưu XML gốc/PBan và xử lý trùng\. TBSS không trực tiếp gọi API CQT\.|
|**Trigger**|EU chọn \[Đồng bộ 04/SS\] tại màn hình danh sách TBSS\.|
|**Vai trò / Quyền hạn**|EU có quyền thao tác với tài khoản thuế được chọn\.|
|**Pre\-conditions**|Tài khoản thuế được cấu hình kết nối tại TAXACC; EU có quyền truy cập\.|
|**Luồng chính**|**Bước 1:** EU chọn tài khoản và khoảng thời gian\.<br>**Bước 2:** Chọn \[Đồng bộ 04/SS\]\.<br>**Bước 3:** TBSS kiểm tra tính hợp lệ của dữ liệu nhập và trạng thái kết nối CQT theo thông tin tài khoản thuế đang được lưu tại TAXACC\.<br>**Bước 4:** Nếu hợp lệ, TBSS gửi yêu cầu cùng tài khoản/khoảng thời gian sang SYNC\.|
|**Luồng ngoại lệ**|**EX\-01:** Thiếu tài khoản/khoảng thời gian → yêu cầu bổ sung\.<br>**EX\-02:** Từ ngày lớn hơn Đến ngày → báo lỗi, không gửi\.<br>**EX\-03:** Tài khoản chưa đủ điều kiện kết nối → báo lỗi, TBSS không gọi CQT\.<br>**EX\-04:** SYNC/CQT lỗi hoặc timeout → TBSS hiển thị trạng thái/lỗi do SYNC phản hồi; việc kết nối và retry thuộc SYNC\.|
|**Luồng thay thế**|**AF\-01:** SYNC phản hồi không có thông báo mới → TBSS hiển thị kết quả không có dữ liệu mới\. Xử lý trùng lặp thông báo và kết nối thuộc phạm vi SYNC\.|
|**Post\-conditions**|Yêu cầu được gửi sang SYNC; dữ liệu SYNC cung cấp được TBSS xử lý theo FR\-005\.|
|**Phản hồi hệ thống**|Hiển thị trạng thái gửi yêu cầu/hoàn tất/lỗi và số lượng thông báo mới nếu SYNC cung cấp\.|
|**Quy tắc nghiệp vụ**|**BR\-005**: với đồng bộ thủ công TBSS gửi yêu cầu sang SYNC, SYNC kết nối CQT\. Phân loại/liên kết thuộc FR\-005\.|
|**Tiêu chí chấp nhận \(AC\)**|**AC\-01:** Gửi yêu cầu hợp lệ sang SYNC\.<br>**AC\-02:** TBSS không gọi API CQT\.<br>**AC\-03:** Khoảng thời gian không hợp lệ → không gửi\.<br>**AC\-04:** TBSS tiếp nhận và hiển thị trạng thái/kết quả phản hồi từ SYNC\.<br>**AC\-05:** TBSS không thực hiện kết nối hoặc retry API CQT\.|

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=ZjM4OWQzNzk3ZGRjMjYxYzQxODg3OWUwY2IzYjAwM2JfOWVmNTdjNGYwZDFiMzNhZTNkYWE2ZWM2ZGVjOWY5NzVfSUQ6NzcxOTc1OTk4MDMxMTY2MjM1Ml8xNzk3ODkyOTg2OjE3OTc5NzkzODZfVjM)

|Mục|Kiểu|Chi tiết|
|---|---|---|
|Tài khoản thuế|Dropdown|Chọn tài khoản cần đồng bộ\.|
|Từ ngày – Đến ngày|Date picker|Bắt buộc; Từ ngày không lớn hơn Đến ngày\.|
|\[Đồng bộ 04/SS\]|Button|Gửi yêu cầu thủ công sang SYNC\.|
|Kết quả|Text/Status|Trạng thái/kết quả do SYNC trả về\.|

---

## 2\.5\. TBSS\-UC\-005

### TBSS\-FR\-005 – Phân loại và liên kết thông báo 04/SS mới

|Thuộc tính|Mô tả chi tiết|
|---|---|
|**Mã chức năng**|TBSS\-FR\-005|
|**Tên chức năng**|Phân loại và liên kết thông báo 04/SS mới|
|**Mô tả ngắn**|TBSS tiếp nhận thông báo 04/SS từ SYNC theo cơ chế tự động hoặc sau đồng bộ thủ công; phân loại chiều và tìm/liên kết các hóa đơn đã tồn tại trong hệ thống\.|
|**Trigger**|SYNC chuyển thông báo 04/SS mới sang TBSS theo cơ chế tự động hoặc sau yêu cầu đồng bộ thủ công\.|
|**Vai trò / Quyền hạn**|Xử lý tự động bởi TBSS; EU không thao tác phân loại/liên kết thủ công\.|
|**Pre\-conditions**|SYNC đã lưu thông báo, XML gốc/PBan và chuyển dữ liệu sang TBSS; có thông tin MST tài khoản phục vụ phân loại\.|
|**Luồng chính**|**Bước 1:** TBSS tiếp nhận thông báo 04/SS do SYNC chuyển sang\.<br>**Bước 2:** TBSS so sánh MST tài khoản với MST gửi/lập 04/SS\. Nếu trùng, phân loại Bán ra\. Nếu khác, kiểm tra hóa đơn mua vào khớp bộ khóa; nếu có ít nhất một hóa đơn mua vào khớp thì phân loại Mua vào, nếu không thì để Chưa xác định chiều\.<br>**Bước 3:** Với thông báo đã xác định chiều, TBSS tìm và liên kết hóa đơn đã tồn tại theo bộ khóa duy nhất: MST người bán trên hóa đơn \+ ký hiệu mẫu hóa đơn \+ ký hiệu hóa đơn \+ số hóa đơn\. Việc tìm/liên kết áp dụng cho cả thông báo Bán ra và Mua vào\.<br>**Bước 4:** Hóa đơn khớp được ghi nhận liên kết; hóa đơn chưa khớp vẫn được giữ ở trạng thái chưa liên kết để xử lý khi hóa đơn được đồng bộ về sau\.|
|**Luồng ngoại lệ**|**EX\-01 – Bước 2:** Thiếu MST tài khoản hoặc MST gửi/lập 04/SS → bảo toàn thông báo, để Chưa xác định chiều và chưa thực hiện liên kết theo chiều\.<br>**EX\-02 – Bước 2, 3:** Dữ liệu thông báo hoặc hóa đơn thiếu trường khóa/không đọc được → không thực hiện phân loại hoặc liên kết đối với dữ liệu đó; ghi nhận lỗi, không ảnh hưởng thông báo khác\.<br>**EX\-03 – Bước 3, 4:** Không tìm thấy hóa đơn khớp bộ khóa → giữ thông báo ở trạng thái chưa liên kết, không xóa thông báo hoặc dòng hóa đơn\.|
|**Luồng thay thế**|**AF\-01 – Bước 2:** Thông báo đã được phân loại trước đó → giữ nguyên chiều đã xác định và tiếp tục tìm/liên kết hóa đơn còn thiếu, không phân loại lại\.<br>**AF\-02 – Bước 3:** Thông báo có nhiều hóa đơn → xử lý từng hóa đơn theo bộ khóa; lỗi một hóa đơn không làm dừng xử lý các hóa đơn còn lại\.|
|**Post\-conditions**|Thông báo được bảo toàn; thông báo đã xác định chiều hiển thị trong danh sách tương ứng; thông báo chưa xác định chiều không tự xuất hiện trong hai danh sách; hóa đơn chưa khớp được giữ để có thể liên kết khi hóa đơn mới được đồng bộ về\.|
|**Phản hồi hệ thống**|Xử lý nền; kết quả phân loại và liên kết phản ánh trong danh sách TBSS và dữ liệu liên kết để INVOIC truy xuất\.|
|**Quy tắc nghiệp vụ**|**BR\-001:** MST tài khoản trùng MST gửi/lập 04/SS thì phân loại Bán ra\.<br>**BR\-002:** MST tài khoản khác MST gửi/lập 04/SS chỉ phân loại Mua vào khi tìm thấy ít nhất một hóa đơn mua vào khớp\.<br>**BR\-003:** Không tìm thấy hóa đơn mua vào khớp thì bảo toàn thông báo ở trạng thái Chưa xác định chiều\.<br>**BR\-004:** Thông báo chưa xác định chiều không xuất hiện trong danh sách Mua vào/Bán ra\.<br>**BR\-005:** Thông báo được tiếp nhận từ cơ chế tự động hoặc sau đồng bộ thủ công qua SYNC\.<br>**BR\-006:** Khi thông báo mới được tiếp nhận, tìm hóa đơn đã tồn tại theo bộ khóa liên kết\.<br>**BR\-007:** Ghi nhận liên kết hóa đơn tương ứng khi bộ khóa khớp\.<br>**BR\-009:** Bộ khóa gồm MST người bán trên hóa đơn, ký hiệu mẫu hóa đơn, ký hiệu hóa đơn và số hóa đơn\.<br>**BR\-013:** Một hóa đơn có thể liên kết với nhiều thông báo 04/SS\.|
|**Tiêu chí chấp nhận \(AC\)**|**AC\-01:** MST tài khoản trùng MST gửi/lập 04/SS → phân loại Bán ra\.<br>**AC\-02:** MST khác và có hóa đơn mua vào khớp, type là purchase/purchase\_sco → phân loại Mua vào\.<br>**AC\-03:** MST khác nhưng không tìm thấy hóa đơn mua vào → thông báo vẫn được lưu ở trạng thái Chưa xác định chiều và không xuất hiện trong hai danh sách\.<br>**AC\-04:** Thông báo mới đến → TBSS tìm/liên kết hóa đơn đã tồn tại cho cả chiều Bán ra và Mua vào\.<br>**AC\-05:** Hóa đơn không khớp vẫn được bảo toàn ở trạng thái chưa liên kết\.<br>**AC\-06:** Bộ khóa liên kết chỉ gồm MST người bán trên hóa đơn, ký hiệu mẫu hóa đơn, ký hiệu hóa đơn và số hóa đơn; không thêm MST gửi/lập 04/SS\.<br>**AC\-07:** XML gốc/PBan và chống trùng thông báo do SYNC bảo đảm; TBSS không xử lý trùng thông báo\.|

### TBSS\-FR\-006 – Liên kết thông báo 04/SS với hóa đơn mới

|Thuộc tính|Mô tả chi tiết|
|---|---|
|**Mã chức năng**|TBSS\-FR\-006|
|**Tên chức năng**|Liên kết thông báo 04/SS với hóa đơn mới|
|**Mô tả ngắn**|Khi hóa đơn mới được đồng bộ về, TBSS dùng bộ khóa duy nhất của hóa đơn để tìm các thông báo 04/SS đã tồn tại, phân loại nếu thông báo chưa được phân loại và ghi nhận/bổ sung liên kết phù hợp\.|
|**Trigger**|INVOIC/hệ thống phát sinh sự kiện hóa đơn mới được đồng bộ về\.|
|**Vai trò / Quyền hạn**|Xử lý tự động bởi TBSS; EU không thao tác phân loại/liên kết thủ công\.|
|**Pre\-conditions**|Hóa đơn mới đã được lưu trong INVOIC và có đủ thông tin bộ khóa; TBSS có thể truy vấn thông báo 04/SS đã tiếp nhận\.|
|**Luồng chính**|**Bước 1:** TBSS tiếp nhận sự kiện hóa đơn mới được đồng bộ về\.<br>**Bước 2:** TBSS sử dụng bộ khóa duy nhất của hóa đơn mới để tìm các thông báo 04/SS đã tồn tại có chứa hóa đơn đó; không chỉ giới hạn ở thông báo chưa có liên kết\.<br>**Bước 3:** Với mỗi thông báo tìm được, TBSS kiểm tra trạng thái phân loại\. Nếu thông báo chưa được phân loại, TBSS thực hiện phân loại theo quy tắc tại FR\-005, căn cứ MST tài khoản, MST gửi/lập 04/SS và loại hóa đơn\. Chỉ phân loại Mua vào khi hóa đơn khớp là hóa đơn mua vào \(type là purchase hoặc purchase\_sco\); không mặc định mọi thông báo chưa phân loại là Mua vào\.<br>**Bước 4:** Nếu thông báo đã xác định chiều phù hợp, TBSS ghi nhận hoặc bổ sung liên kết giữa hóa đơn mới và thông báo tìm được; áp dụng cả khi thông báo đã có liên kết với hóa đơn khác, không tạo quan hệ trùng\.<br>**Bước 5:** Nếu không tìm thấy thông báo phù hợp hoặc thông báo vẫn chưa xác định được chiều, không tạo liên kết; bảo toàn dữ liệu để xử lý khi có đủ điều kiện\.|
|**Luồng ngoại lệ**|**EX\-01 – Bước 1, 2:** Hóa đơn mới thiếu trường khóa hoặc dữ liệu không đọc được → không thực hiện tìm kiếm/liên kết; ghi nhận lỗi xử lý\.<br>**EX\-02 – Bước 2:** Không tìm thấy thông báo 04/SS khớp bộ khóa → không phát sinh liên kết, không ảnh hưởng hóa đơn\.<br>**EX\-03 – Bước 3, 4:** Thiếu dữ liệu cần thiết để phân loại hoặc liên kết → giữ nguyên trạng thái thông báo và không tạo quan hệ liên kết không đủ căn cứ\.|
|**Luồng thay thế**|**AF\-01 – Bước 2:** Một hóa đơn mới được tham chiếu trong nhiều thông báo 04/SS → tìm và xử lý tất cả thông báo phù hợp\.<br>**AF\-02 – Bước 3:** Thông báo đã được phân loại → giữ nguyên chiều đã xác định, không phân loại lại\.<br>**AF\-03 – Bước 4:** Thông báo đã có liên kết với hóa đơn khác → vẫn bổ sung liên kết với hóa đơn mới nếu bộ khóa khớp và quan hệ chưa tồn tại\.|
|**Post\-conditions**|Các quan hệ liên kết phù hợp được ghi nhận; thông báo chưa xác định chiều hoặc chưa đủ điều kiện liên kết được bảo toàn; không tạo liên kết trùng\.|
|**Phản hồi hệ thống**|Xử lý nền; kết quả liên kết được cập nhật trong dữ liệu TBSS để danh sách và INVOIC truy xuất\.|
|**Quy tắc nghiệp vụ**|**BR\-002:** Chỉ phân loại Mua vào khi có hóa đơn mua vào khớp\.<br>**BR\-003:** Không tìm thấy hóa đơn mua vào khớp thì giữ trạng thái Chưa xác định chiều\.<br>**BR\-006:** Đối chiếu theo bộ khóa liên kết\.<br>**BR\-007:** Ghi nhận liên kết khi bộ khóa khớp\.<br>**BR\-009:** Bộ khóa gồm MST người bán trên hóa đơn, ký hiệu mẫu hóa đơn, ký hiệu hóa đơn và số hóa đơn\.<br>**BR\-013:** Một hóa đơn có thể liên kết với nhiều thông báo\.<br>**BR\-016:** Khi hóa đơn mới được đồng bộ về, tìm thông báo đã tồn tại để bổ sung liên kết\.|
|**Tiêu chí chấp nhận \(AC\)**|**AC\-01:** Hóa đơn mới được dùng làm đầu vào tìm thông báo theo bộ khóa duy nhất\.<br>**AC\-02:** Việc tìm kiếm không chỉ giới hạn ở thông báo chưa có liên kết\.<br>**AC\-03:** Thông báo chưa phân loại chỉ được phân loại theo quy tắc FR\-005; không mặc định là Mua vào\.<br>**AC\-04:** Chỉ liên kết khi thông báo đã xác định chiều phù hợp và bộ khóa khớp\.<br>**AC\-05:** Một hóa đơn có thể liên kết với nhiều thông báo; thông báo đã có liên kết vẫn có thể được bổ sung liên kết khác nếu khớp\.<br>**AC\-06:** Không tạo quan hệ liên kết trùng; dữ liệu không đủ điều kiện vẫn được bảo toàn\.|

---

# 3\. Yêu cầu phi chức năng

|Mã NFR|Nhóm|Yêu cầu|FR áp dụng|
|---|---|---|---|
|NFR\-01|Hiệu năng|Truy vấn danh sách phân trang, không tải toàn bộ dữ liệu; chỉ tiêu thời gian đáp ứng chưa xác định|FR\-001|
|NFR\-02|Hiệu năng|Tiếp nhận thông báo và xử lý liên kết hai chiều không làm chậm tiến trình đồng bộ hóa đơn; đối chiếu bộ khóa phải dùng truy vấn có chỉ mục\.|FR\-005, FR\-006|
|NFR\-03|Độ tin cậy|Không tạo thông báo hoặc liên kết trùng khi SYNC đồng bộ lại/retry; lỗi một thông báo không làm mất các thông báo khác\.|FR\-004, FR\-005, FR\-006|
|NFR\-04|Toàn vẹn dữ liệu|XML gốc và PBan do SYNC bảo toàn; bản in nhất quán với phiên bản XML nguồn; thông báo chưa xác định chiều/chưa liên kết không bị loại bỏ\.|FR\-002, FR\-003, FR\-005, FR\-006|
|NFR\-05|Bảo mật|Người dùng chỉ truy cập thông báo của tài khoản thuế được phân quyền \(kể cả khi gọi trực tiếp URL bản thể hiện\)\.|FR\-001, FR\-002, FR\-003|
|NFR\-06|Khả năng giám sát|Ghi nhận kết quả yêu cầu đồng bộ thủ công và log tiếp nhận/liên kết: tài khoản, số thông báo nhận/lỗi, số dòng đã/chưa liên kết, lý do lỗi; không ghi token/mật khẩu\.|FR\-004, FR\-005, FR\-006|
|NFR\-07|Khả dụng|Lỗi kết nối CQT do SYNC ghi nhận và retry; TBSS tiếp nhận trạng thái/kết quả SYNC, không trực tiếp retry kết nối CQT\.|FR\-004|
|NFR\-08|Khả năng sử dụng|Thông báo lỗi/validation rõ nguyên nhân; giao diện giữ thao tác tương tự v1 để người dùng cũ không phải học lại\.|FR\-001…FR\-006|

---

