# FS\-INVOIC

**FUNCTIONAL SPEC \(FS\)**

**Phân hệ Quản lý Hóa đơn \(INVOIC\) – mSMI v2\.0**

|**XEM XÉT VÀ PHÊ DUYỆT**||
|---|---|
||**Tên và chức vụ**|
|Tạo bởi|BA|
|Xét duyệt bởi||

## Lịch sử thay đổi

|Phiên bản|Ngày|Mô tả thay đổi|Người thực hiện|Trạng thái|
|---|---|---|---|---|
|v0\.1|20/11/2026|Dựng FS INVOIC từ BRD INVOIC|BA|Draft|

# 1\. Tổng quan

## 1\.1\. Mục đích

Tài liệu đặc tả cách phân hệ INVOIC của mSMI v2 hành xử đáp ứng các yêu cầu trong BRD INVOIC\. Dùng cho phát triển và kiểm thử\.

## 1\.2\. Phạm vi

Bao gồm 11 chức năng theo danh sách UC–FR tại BRD:

- INVOIC\-FR\-001 Tra cứu và lọc danh sách hóa đơn

- INVOIC\-FR\-002 Xem chi tiết bản thể hiện hóa đơn

- INVOIC\-FR\-003 Xem XML gốc

- INVOIC\-FR\-004 Tải hóa đơn đơn lẻ và hàng loạt

- INVOIC\-FR\-005 Gán nhãn hóa đơn

- INVOIC\-FR\-006 Gán/Hủy ngày kê khai

- INVOIC\-FR\-007 Quản lý File đính kèm chứng từ

- INVOIC\-FR\-008 Ghi chú nội bộ

- INVOIC\-FR\-009 In một hoặc nhiều hóa đơn

- INVOIC\-FR\-010 Quản lý danh mục nhãn

- INVOIC\-FR\-011 Ẩn cảnh báo

## 1\.3\. Tài liệu tham chiếu

|Tài liệu|Ghi chú|
|---|---|
|BRD – Phân hệ INVOIC v0\.1|Yêu cầu nghiệp vụ\.|
|HDSD mSMI v1, mục 6|Hiện trạng giao diện/thao tác v1|
|DOC\-v2\.0 INVOIC \(DOC\-04 → DOC\-07\)|Quy tắc, AC sơ bộ\.|

## 1\.4\. Các từ viết tắt và thuật ngữ

|STT|Từ viết tắt|Tên đầy đủ|Ý nghĩa|
|---|---|---|---|
|1|FS|Functional Specification|Tài liệu đặc tả chức năng|
|2|BRD|Business Requirements Document|Tài liệu yêu cầu nghiệp vụ<br>|
|3|UC|Use Case|Trường hợp sử dụng|
|4|FR|Functional Requirement|Yêu cầu chức năng|
|5|NFR|Non\-Functional Requirement|Yêu cầu phi chức năng|
|6|AC|Acceptance Criteria|Tiêu chí chấp nhận|
|7|EU|End User|Người dùng cuối|
|8|MST|Mã số thuế|Mã số thuế của tổ chức, cá nhân|
|9|CQT|Cơ quan Thuế|Cơ quan quản lý thuế|
|10|XML|eXtensible Markup Language|Ngôn ngữ đánh dấu mở rộng|
|11|PDF|Portable Document Format|Định dạng tài liệu di động|
|12|ZIP|ZIP Archive|Định dạng tệp nén|
|13|HTML|HyperText Markup Language|Ngôn ngữ đánh dấu siêu văn bản|
|14|CAPTCHA|Completely Automated Public Turing test to tell Computers and Humans Apart|Phép thử phân biệt người dùng và máy tính|

# 2\. Yêu cầu chức năng

**Vai trò chung:** EU \(kế toán viên, kế toán trưởng, đại lý\) đã đăng nhập\. Người dùng chỉ được xem và thao tác trên hóa đơn thuộc các tài khoản thuế được quyền quản lý; nhân viên chỉ được truy cập các tài khoản thuế do admin phân quyền \(INVOIC\-BR\-004\)\.

**Xử lý lỗi chung \(INVOIC\-BR\-020\), áp dụng cho mọi FR:**

- Lỗi HTTP 401 \(phiên mSMI hết hạn\) → chuyển về màn hình đăng nhập mSMI\.

- Lỗi **phiên CQT** \(cần đăng nhập lại tài khoản thuế\) khác lỗi phiên mSMI → mở form *Đăng nhập tài khoản CQT* ở nhánh tải XML \(xem FR\-004\), chặn/đánh dấu các bước đồng bộ\.

- Hết thời gian/không kết nối → thông báo lỗi chung; không suy ra nguyên nhân phía CQT\.

## INVOIC\-FR\-001: Tra cứu \& lọc danh sách hóa đơn

#### *Đặc tả chức năng*

|Thuộc tính|Mô tả chi tiết|
|---|---|
|**Mã chức năng**|INVOIC\-FR\-001 \(UC\-001\)|
|**Tên chức năng**|Tra cứu \& lọc danh sách hóa đơn|
|**Mô tả ngắn**|Hiển thị danh sách hóa đơn đã đồng bộ theo chiều \(bán ra/mua vào\), tài khoản thuế; cho phép lọc kết hợp nhiều tiêu chí; phân trang, cấu hình cột hiển thị danh sách hóa đơn\.|
|**Trigger**|EU chọn Quản lý hóa đơn → Hóa đơn bán ra hoặc Hóa đơn mua vào\.|
|**Pre\-conditions**|1\. EU đã đăng nhập và có quyền truy cập phân hệ hóa đơn\.<br>2\. EU có ít nhất một tài khoản thuế để chọn\.|
|**Luồng chính **<br>|- **Bước 1: **EU truy cập Quản lý hóa đơn\.<br>- **Bước 2: **EU chọn Hóa đơn bán ra hoặc Hóa đơn mua vào\.<br>- **Bước 3: **EU chọn tài khoản thuế đang quản lý\.<br>- **Bước 4: **Hệ thống hiển thị danh sách hóa đơn thường đã đồng bộ của tài khoản thuế đó \(mặc định\)\.<br>- **Bước 5: **EU chọn loại Máy tính tiền để chuyển sang luồng hóa đơn máy tính tiền cùng chiều\.<br>- **Bước 6: **EU nhấn **Thêm điều kiện** để hiển thêm các điều kiện tìm kiếm\.<br>- **Bước 7: **EU chọn/kết hợp các điều kiện \(xem “Đặc tả giao diện”\)\.<br>- **Bước 8: **EU nhấn **Tìm kiếm**\.<br>- **Bước 9: **Hệ thống kiểm tra điều kiện, hiển thị bảng kết quả phân trang kèm tổng số bản ghi\.|
|||
|||
|||
|||
|||
|||
|||
|||
|**Luồng thay thế**|**A****F\-0****1:** EU nhấn Bỏ tìm kiếm → xóa toàn bộ điều kiện, quay về danh sách mặc định\.<br>**AF\-02:** EU sắp xếp theo cột và đổi số dòng mỗi trang\.<br>**AF\-03 – Lọc "Chưa gán nhãn":** EU chọn điều kiện đặc biệt *Chưa gán nhãn* tại trường Nhãn hóa đơn → hệ thống chỉ trả về hóa đơn chưa có nhãn nào\.<br>**AF\-04 – Cấu hình cột hiển thị:** EU nhấn nút cấu hình tại danh sách → chỉnh tên cột, độ rộng, ẩn/hiện, thứ tự \(kéo thả\) → Lưu hoặc Đặt lại về mặc định\. Cấu hình lưu ở trình duyệt, không đồng bộ giữa thiết bị\.|
|**Luồng ngoại lệ**|**E****X\-0****1– Không có dữ liệu:** hiển thị danh sách trống kèm thông báo không tìm thấy dữ liệu phù hợp\.<br>**EX\-02 – Khoảng thời gian sai:** Từ ngày \> Đến ngày → cảnh báo lỗi nhập liệu, không truy vấn\.<br>**EX\-03 – Số hóa đơn quá dài:** nhập quá 8 ký tự → cảnh báo, không truy vấn\.<br>**EX\-04 – MST sai định dạng:** MST người bán/người mua nhập vào không qua được kiểm tra định dạng MST → cảnh báo, không truy vấn\.|
|**Post\-conditions**|Danh sách theo bộ lọc được hiển thị; trạng thái bộ lọc được giữ nguyên khi EU thực hiện các chức năng khác rồi quay lại\.|
|**Phản hồi hệ thống**|Bảng danh sách \+ phân trang \+ tổng số bản ghi, hoặc thông báo không có dữ liệu / lỗi nhập liệu\.|
|**Quy tắc nghiệp vụ**<br>|**INVOIC\-BR\-003 – Phân luồng hóa đơn:** danh sách tách theo hai chiều *mua vào* / *bán ra* \(`type = purchase / sold`\), số liệu mua–bán không lẫn nhau\. Hóa đơn có mã khởi tạo từ máy tính tiền có mã \(`ttxly = 8`\) thuộc luồng Máy tính tiền<br>**INVOIC\-BR\-004 – Phạm vi dữ liệu:** người dùng chỉ thấy hóa đơn của các tài khoản thuế mình được quyền quản lý; nhân viên chỉ thấy tài khoản thuế được admin phân quyền\.<br>**INVOIC\-BR\-005 – Điều kiện lọc hợp lệ:** \(a\) Từ ngày không lớn hơn Đến ngày; \(b\) Số hóa đơn không quá 8 ký tự; \(c\) MST người bán/người mua, nếu nhập, phải qua kiểm tra định dạng MST; \(d\) điều kiện trống = lấy tất cả; \(e\) lọc hợp lệ → làm mới lựa chọn dòng và tổng tiền đã tính trước đó; \(f\) lọc "chưa gán nhãn" là điều kiện đặc biệt\. Vi phạm \(a\)–\(c\) thì không truy vấn\.<br>**INVOIC\-BR\-019 – Cấu hình cột hiển thị:** EU cấu hình tên cột, độ rộng, ẩn/hiện, thứ tự trên mọi bảng danh sách; FE lưu cấu hình ở `localStorage`, không đồng bộ giữa thiết bị\.|
|**Tiêu chí chấp nhận \(AC\)**|**AC\-01:** Chọn chiều \+ MST → chỉ hiển thị hóa đơn thường của đúng chiều và MST\.<br>**AC\-02:** Chọn Máy tính tiền → chỉ hiển thị hóa đơn máy tính tiền cùng chiều\.<br>**AC\-03:** Kết hợp nhiều điều kiện → mọi dòng trả về đều thỏa tất cả điều kiện\.<br>**AC\-04:** Từ ngày \> Đến ngày, hoặc Số hóa đơn \> 8 ký tự, hoặc MST sai định dạng → báo lỗi, không truy vấn\.<br>**AC\-05:** Không có kết quả → danh sách trống \+ thông báo\.<br>**AC\-06:** Lọc hợp lệ → các dòng đã chọn và tổng tiền trước đó bị làm mới\.<br>**AC\-07:** Chọn lọc *Chưa gán nhãn* → chỉ trả về hóa đơn không có nhãn\.<br>**AC\-08:** Nhân viên chỉ chọn được tài khoản thuế được phân quyền\.<br>**AC\-09:** Đổi tên/độ rộng/ẩn cột/thứ tự cột → bảng hiển thị đúng sau khi Lưu; Đặt lại → về mặc định; tải lại trên thiết bị khác thì không giữ cấu hình\.<br>**AC\-10:** Quay lại danh sách từ màn chi tiết/thao tác → bộ lọc và trang hiện tại được giữ nguyên\.|

#### *Đặc tả giao diện – Bộ lọc*

|Tên trường|Mô tả|Kiểu dữ liệu|Độ dài|Bắt buộc|Giá trị hợp lệ|
|---|---|---|---|---|---|
|Tài khoản thuế|MST đang quản lý|Dropdown|–<br>|X|Chỉ các MST được phân quyền|
|Loại hóa đơn|Thường / Máy tính tiền|Dropdown|–|X|- Mặc định <br>- Máy tính tiền|
|MST người mua/bán<br>|Lọc theo MST người mua/bán|string|14||- 10 số: MST doanh nghiệp<br>- 10 số \- 3 số: MSTchi nhánh doanh nghiệp<br>- 9 hoặc 12 số: CCCD của hộ kinh doanh\.|
|Tên người mua/bán<br>|Lọc theo tên người mua/người bán|string|100||Theo dữ liệu hóa đơn|
|Trạng thái hóa đơn|Chọn nhiều|Dropdown|–||- Tất cả<br>- Hóa đơn mới<br>- Hóa đơn thay thế<br>- Hóa đơn điều chỉnh<br>- Hóa đơn đã bị thay thế<br>- Hóa đơn đã bị điều chỉnh<br>- Hóa đơnđã bị hủy\.|
|Ngày lập hóa đơn|Chọn nhanh thời gian hoặc Từ ngày – Đến ngày|Date|–||- Từ ngày ≤ Đến ngày<br>- Mốc có sẵn để hệ thống tự tính hai mốc này: Hôm nay; Tuần này; Tuần trước; Tháng này; Tháng trước; Quý này; Quý trước; Năm này; Năm trước; 6 tháng đầu năm; 6 tháng cuối năm; Tháng 1 đến Tháng 12; Quý I; Quý II; Quý III; Quý IV\.|
|Ngày ký hóa đơn|Lọc theo ngày ký|Date|–||- Từ ngày ≤ Đến ngày<br>- Mốc có sẵn để hệ thống tự tính hai mốc này: Hôm nay; Tuần này; Tuần trước; Tháng này; Tháng trước; Quý này; Quý trước; Năm này; Năm trước; 6 tháng đầu năm; 6 tháng cuối năm; Tháng 1 đến Tháng 12; Quý I; Quý II; Quý III; Quý IV\.|
|Trạng thái kê khai|Lọc trạng thái kê khai|Dropdown|–||- Tất cả<br>- Đã kê khai<br>- Chưa kê khai|
|Kết quả Tổng cục Thuế|Chọn nhiều|Dropdown|–||- Tất cả<br>- Tổng cục Thuế đã nhận<br>- Đang tiến hành kiểm tra điều kiện cấp mã<br>- CQT từ chối hóa đơn theo từng lần phát sinh<br>- Hóa đơn đủ điều kiện cấp mã<br>- Hóa đơn không đủ điều kiện cấp mã<br>- Đã cấp mã hóa đơn<br>- Tổng cụ thuế đã nhận không mã<br>- Đã kiểm tra định kỳ hóa đơn không mã<br>- Tổng cục thuế đã nhận hóa đơn có mã khởi tạo từ máy tính tiền|
|Ký hiệu mẫu số hóa đơn|Chọn nhiều|Dropdown|–||- 1 hóa đơn điện tử giá trị gia tăng<br>- 2 hóa đơn bán hàng<br>- 3 hóa đơn bán tài sản công<br>- 4 hóa đơn bán hàng dự trữ quốc gia<br>- 5 hóa đơn khác<br>- 6 phiếu xuất kho kiêm vận chuyển nội bộ<br>- 6 phiếu xuất kho gửi bán hàng đại lý\. <br>- Hai lựa chọn mã 6 là hai mục riêng, phân biệt bằng tên\. Mã 6 không đủ để làm định danh duy nhất\.|
|Số hóa đơn|Số hóa đơn|string|8||Số|
|Ký hiệu hóa đơn|Ký hiệu hóa đơn|string|6||Chữ và số|
|Kết quả kiểm tra|Cảnh báo / Hợp lệ|Dropdown|–||- Tất cả<br>- Cảnh báo<br>- Hợp lệ|
|Nhãn hóa đơn|Tất cả nhãn đã tạo|Multi\-select|–||- Theo danh mục nhãn<br>- Chưa gán nhãn|

**Cột hiển thị**** mặc định****:** Ngày kê khai, Ký hiệu, Số hóa đơn, Ngày lập, Ngày ký, Thông tin người bán/mua, Tổng tiền chưa thuế, Tổng tiền thuế, Tổng tiền thanh toán, Tiền tệ, Kết quả kiểm tra, Cảnh báo, Kết quả đồng bộ, Ghi chú, Nhãn, Chức năng\.

**Đặc tả giao diện \-Danh sách**

|**STT**|**Cột**|**Nội dung**|
|---|---|---|
|1|STT|Số thứ tự dòng|
|2|Ngày kê khai|Ngày kê khai của hóa đơn|
|3|Ký hiệu|Ký hiệu hóa đơn|
|4|Số hóa đơn|Số hóa đơn\. Dưới số là một nhãn trạng thái CQT của hóa đơn đó, lấy trong chín tình trạng của ô Kết quả Tổng cục Thuế\.|
|5|Ngày lập|Ngày lập|
|6|Ngày ký|Ngày ký|
|7|Thông tin người bán hoặc người mua|Mua vào: MST và tên người bán\. Bán ra: MST và tên người mua\.|
|8|Tổng tiền chưa thuế|Tổng tiền chưa thuế|
|9|Tổng tiền thuế|Tổng tiền thuế|
|10|Tổng tiền thanh toán|Tổng tiền thanh toán|
|11|Tiền tệ|Tiền tệ|
|12|KQ kiểm tra|Hợp lệ hoặc Cảnh báo|
|13|Cảnh báo|Nội dung cảnh báo chi tieest của hóa đơn|
|14|KQ đồng bộ|Chỉ hiển thị những mục đã có dữ liệu sau đồng bộ ở use case khác: PDF gốc, chi tiết hóa đơn, XML\. Không điều hướng\.|
|15|Ghi chú|Ghi chú trên hóa đơn|
|16|Nhãn|Nhãn đã gán|
|17|Chức năng|Ba icon: Xem, In, Khác\. Khác gồm tải XML, xem XML, ghi chú, gán nhãn, gán kê khai, hủy kê khai, file đính kèm\.|

## INVOIC\-FR\-002: Xem chi tiết bản thể hiện hóa đơn

#### *Đặc tả chức năng*

|Thuộc tính|Mô tả chi tiết|
|---|---|
|**Mã chức năng**|INVOIC\-FR\-002 \(UC\-002\)|
|**Tên chức năng**|Xem chi tiết bản thể hiện hóa đơn \(HTML/PDF\)|
|**Mô tả ngắn**|Hiển thị bản thể hiện hóa đơn cùng thông tin kiểm tra, tình trạng hoạt động của MST; hỗ trợ tra cứu trạng thái trên CQT\.|
|**Trigger**|EU chọn một hóa đơn trên danh sách \(INVOIC\-FR\-001\) và nhấn **Xem**\.|
|**Pre\-conditions**|EU đang ở danh sách hóa đơn và có hóa đơn cần xem\.|
|**Luồng chính **|**Bước 1: **EU chọn hóa đơn trên danh sách, nhấn **Xem**\.<br>**Bước 2: **Hệ thống kiểm tra hóa đơn đã có `detail_id` và danh sách hàng hóa chi tiết chưa\. Nếu chưa có, hệ thống đồng bộ chi tiết trước, xong mới mở màn hình xem<br>**Bước 3:** Hệ thống mở màn hình Xem hóa đơn\.<br>**Bước 4:** Hệ thống quyết định bản hiển thị theo:<br>\(1\) Metadata PDF đủ dùng → hiển thị **PDF**\.<br>\(2\) Chưa có → lấy gợi ý tra cứu\.<br>\(3\) Còn lại → hiển thị **HTML**\.<br>**Bước 3: **Hệ thống hiển thị màn hình chi tiết gồm: mẫu in bản thể hiện; thông tin đơn vị bán, đơn vị mua, thanh toán; kết quả kiểm tra hóa đơn; tình trạng hoạt động của MST\.<br>**Bước 4: **EU xem nội dung hóa đơn và các thông tin kiểm tra\.|
|||
|||
|||
|**Luồng thay thế**|**AF\-01**** – Tra cứu trạng thái trên CQT:** EU chọn chức năng tra cứu → nhập mã CAPTCHA → xác nhận → hệ thống kết nối CQT và cập nhật kết quả trạng thái hóa đơn\.<br>**AF\-02 – In kết quả kiểm tra:** EU chọn In kết quả kiểm tra → hệ thống xuất bản in kết quả kiểm tra để in\.<br>**AF\-03 – Gọi nhanh chức năng mở rộng:** Xem XML \(INVOIC\-FR\-003\), Tải xuống \(INVOIC\-FR\-004\), Gán nhãn \(INVOIC\-FR\-005\), File đính kèm \(INVOIC\-FR\-007\), Ghi chú \(INVOIC\-FR\-008\), In hóa đơn \(INVOIC\-FR\-009\), Ẩn cảnh báo \(INVOIC\-FR\-011\)\.<br>**AF\-04 – Cập nhật PDF của nhà cung cấp:** EU chọn tệp PDF hóa đơn từ thiết bị → Lưu → khi thành công, hệ thống hiển thị PDF nhà cung cấp thay cho mẫu in của thuế\.|
|**Luồng ngoại lệ**|**EX\-01 – Chưa có chi tiết hóa đơn:** hệ thống đồng bộ chi tiết trước khi mở màn hình xem\. Nếu đồng bộ lỗi → không mở màn hình, thông báo lỗi cho EU\.<br>**EX\-02 – Đồng bộ/kết nối lỗi:** hiển thị thông báo lỗi chung; không suy ra nguyên nhân phía CQT\.<br>**EX\-03 – Sai CAPTCHA \(AF\-01\):** thông báo mã xác thực không chính xác, làm mới CAPTCHA để nhập lại\.<br>**EX\-04 – PDF không hợp lệ \(AF\-04\):** sai định dạng \.pdf hoặc dung lượng vượt 5 MB → từ chối lưu và báo lỗi\.|
|**Post\-conditions**|Chi tiết hóa đơn hiển thị đầy đủ; nếu tra cứu CQT hoặc cập nhật PDF thành công, dữ liệu mới được lưu và gắn với hóa đơn\.|
|**Phản hồi hệ thống**|Giao diện chi tiết \+ bảng kết quả kiểm tra \+ trạng thái MST; thông báo thành công/lỗi cho từng thao tác\.|
|**Quy tắc nghiệp vụ**|**INVOIC\-BR\-006 – Đồng bộ chi tiết theo nhu cầu:** khi EU xem hoặc in hóa đơn chưa có `detail_id` hoặc chưa có danh sách hàng hóa chi tiết, hệ thống đồng bộ chi tiết **trước** rồi mới mở màn hình xem/tài liệu in\.<br>**INVOIC\-BR\-016 – PDF nhà cung cấp:** EU cập nhật một tệp PDF của nhà cung cấp, dung lượng tối đa **5 MB**\.<br>**INVOIC\-BR\-017 – Quyết định bản hiển thị khi xem:** <br>\(1\) Metadata PDF đủ dùng \(`pdf_tcgp` có bucket và path; hoặc `pdf` có bucket; hoặc `gmail.pdf.content` không rỗng\) → PDF\. <br>\(2\) Chưa có: lấy gợi ý tra cứu; chỉ tự lấy PDF khi có mã tra cứu và MST TCGP thuộc danh sách hỗ trợ\.<br>\(3\) Còn lại → HTML\.<br>**INVOIC\-BR\-020 – Phiên \& lỗi:** xem mục "Xử lý lỗi chung"\.|
|**Tiêu chí chấp nhận \(AC\)**|**AC\-01:** Hiển thị bản thể hiện, thông tin đơn vị bán/mua/thanh toán, kết quả kiểm tra hóa đơn và tình trạng hoạt động MST theo phạm vi BRD\.<br>**AC\-02:** Hóa đơn chưa có chi tiết → hệ thống đồng bộ chi tiết **trước**, sau đó mới mở màn hình xem; đồng bộ lỗi → không mở màn hình và có thông báo\.<br>**AC\-03:** Hóa đơn có metadata PDF đủ dùng → hiển thị PDF\.<br>**AC\-04:** Không có metadata PDF, có mã tra cứu và MST TCGP/link thuộc nhóm hỗ trợ → tự lấy và hiển thị PDF\.<br>**AC\-05:** Không thuộc hai trường hợp trên → hiển thị HTML\.<br>**AC\-06:** Nhập đúng CAPTCHA → trạng thái trên CQT được cập nhật; sai → báo lỗi và làm mới mã\.<br>**AC\-07:** Cập nhật PDF nhà cung cấp hợp lệ \(≤ 5 MB, \.pdf\) → xem hóa đơn hiển thị PDF đó; PDF \> 5 MB hoặc sai định dạng → bị từ chối\.|

#### *Đặc tả giao diện*

|Tên trường|Mô tả|Kiểu dữ liệu|Độ dài|Bắt buộc|Giá trị hợp lệ|
|---|---|---|---|---|---|
|Mã CAPTCHA|Mã xác thực tra cứu CQT|string<br>|6|X|Theo ảnh CAPTCHA hiển thị|
|Tệp PDF nhà cung cấp |PDF hóa đơn gốc do nhà cung cấp|File|Tối đa 5 MB|X|Đuôi \.pdf|

## INVOIC\-FR\-003: Xem XML gốc

#### *Đặc tả chức năng*

|Thuộc tính|Mô tả chi tiết|
|---|---|
|**Mã chức năng**|INVOIC\-FR\-003 \(UC\-003\)|
|**Tên chức năng**|Xem cấu trúc XML gốc|
|**Mô tả ngắn**|Hiển thị nội dung XML gốc của hóa đơn ở chế độ chỉ đọc\.|
|**Trigger**|EU nhấn **Xem XML** từ chức năng mở rộng trên danh sách hoặc từ màn hình chi tiết\.|
|**Pre\-conditions**|EU đang ở INVOIC\-FR\-001 hoặc INVOIC\-FR\-002; hóa đơn có dữ liệu XML\.|
|**Luồng chính **<br>|**Bước 1: **EU nhấn Xem XML\.<br>**Bước 2: **Hệ thống truy xuất tệp XML gốc\.<br>**Bước 3: **Hệ thống hiển thị toàn bộ cấu trúc XML \(dạng cây hoặc văn bản có cấu trúc\) trên cửa sổ xem\.|
|||
|||
|**Luồng thay thế**|Không có\.|
|**Luồng ngoại lệ**|**EX\-01 **** – Không có XML:** hóa đơn không mã gửi bảng tổng hợp \(`!nky` và `hthdon = 2`\) → thông báo hóa đơn không có dữ liệu XML\.<br>**EX\-02 – Lỗi đọc XML:** tệp hỏng hoặc lỗi truy xuất → thông báo không thể hiển thị nội dung XML\.|
|**Post\-conditions**|Nội dung XML hiển thị chỉ đọc; dữ liệu gốc không đổi, không có tệp nào được tải về máy\.|
|**Phản hồi hệ thống**|Cửa sổ hiển thị XML hoặc thông báo lỗi\.|
|**Quy tắc nghiệp vụ**|INVOIC\-BR\-007: **XML:** hóa đơn không mã gửi bảng tổng hợp \(`!nky` và `hthdon = 2`\) không có XML riêng; thao tác **Tải XML** bị chặn kèm thông báo\. XML chỉ đọc\. *Xem XML* và *Tải XML* là hai thao tác khác nhau; xem không đồng nghĩa tải về máy\.|
|**Tiêu chí chấp nhận \(AC\)**|**AC\-01:** Hóa đơn có XML → hiển thị đầy đủ nội dung, không sửa được\.<br>**AC\-02:** Hóa đơn không mã bảng tổng hợp → không mở được XML, có thông báo rõ\.<br>**AC\-03:** Tệp lỗi → thông báo lỗi, không treo màn hình\.<br>**AC\-04:** Xem XML không phát sinh việc tải tệp về thiết bị\.|

## INVOIC\-FR\-004: Tải hóa đơn đơn lẻ \& hàng loạt \(ZIP\)

#### *Đặc tả chức năng*

|Thuộc tính|Mô tả chi tiết|
|---|---|
|**Mã chức năng**|INVOIC\-FR\-004 \(UC\-004\)|
|**Tên chức năng**|Tải hóa đơn đơn lẻ \& hàng loạt|
|**Mô tả ngắn**|Tải XML hoặc PDF của một hóa đơn; tải hàng loạt một loại tệp \(XML hoặc PDF\) cho tối đa 100 hóa đơn thành một gói ZIP\. Xử lý được hóa đơn còn thiếu dữ liệu ngay trong luồng tải\.|
|**Trigger**|EU chọn Tải nhiều XML / Tải nhiều PDF tại danh sách, hoặc Tải xuống/Tải XML/Tải PDF cho một hóa đơn\.|
|**Pre\-conditions**|EU đang ở INVOIC\-FR\-001 hoặc INVOIC\-FR\-002\.|
|**Luồng chính \(hàng loạt\)**<br>|**Bước 1: **EU chọn Tải nhiều XML hoặc Tải nhiều PDF\.<br>**Bước 2: **EU tích chọn các hóa đơn cần tải \(tối đa 100/lần\)\.<br>**Bước 3: **EU nhấn **Tải hàng loạt**\.<br>**Bước 4:** Hệ thống phân các hóa đơn đã chọn thành nhóm: **đủ dữ liệu** / **thiếu dữ liệu** / **BTH bị bỏ qua** \(chỉ áp dụng khi tải XML\)\.<br>**Bước 5:** Nếu **không có dòng thiếu** và **không có dòng BTH bị bỏ qua** → hệ thống nén ZIP và tải về thiết bị ngay\. Tên tệp: MST\_bán\_MST\_mua\_Ký\_hiệu\_Số\_HĐ\.<br>**Bước 6:** Nếu có dòng thiếu → AF\-03\. Nếu không có dòng thiếu nhưng có dòng BTH bị bỏ qua → AF\-04\.|
|||
|||
|||
|||
|**Luồng thay thế**|**AF\-01**** – Hủy:** EU nhấn Hủy bỏ → thoát, không tải\.<br>**AF\-02 – Tải đơn lẻ: **EU nhấn Tải xuống/Tải XML/Tải PDF \(danh sách hoặc chi tiết\) → hệ thống tải tệp của hóa đơn đó \(chỉ chọn một trong hai định dạng XML hoặc PDF\)\. Hóa đơn BTH bị chặn Tải XML kèm thông báo \(INVOIC\-BR\-007\)\. Hóa đơn đơn lẻ thiếu dữ liệu xử lý theo cùng quy tắc phân nhóm<br>**AF\-03 – Có dòng thiếu dữ liệu:** hệ thống mở cửa sổ **Danh sách hóa đơn tải** liệt kê từng dòng và trạng thái\. EU đồng bộ các dòng thiếu; trạng thái từng dòng được cập nhật\. EU nhấn **Tải phần đã sẵn sàng**; nếu còn dòng chưa xong, hệ thống hỏi xác nhận\. Phần tải được gồm các dòng đủ dữ liệu và các dòng thiếu đã đồng bộ thành công\. Với XML, nhóm BTH bị bỏ qua và không tính là tải thành công<br>**AF\-04 – Chỉ có dòng BTH bị bỏ qua \(tải XML\):**<br>• Còn dòng tải được → hệ thống hỏi xác nhận, chỉ tải các dòng hợp lệ\.<br>• Không còn dòng nào tải được → thông báo không có hóa đơn XML để tải\.<br>**AF\-05 – Dòng không tải được:** hóa đơn không có tệp để nén vẫn được liệt kê trong file log `DanhSachHoaDonChuaTaiDuoc.txt` đặt kèm trong gói ZIP chứa phần còn lại\.|
|**Luồng ngoại lệ**|**EX\-01 **** – Vượt 100 hóa đơn:** chặn và thông báo chỉ được tải tối đa 100 hóa đơn/lần\.<br>**EX\-02 – Chưa chọn hóa đơn:** cảnh báo yêu cầu chọn ít nhất 1 hóa đơn\.<br>**EX\-03 – Không còn dòng sẵn sàng:** nếu sau xử lý không có dòng nào tải được, hệ thống không tạo ZIP dữ liệu; thông báo cho EU\.<br>**EX\-04 – Lỗi phiên CQT \(nhánh tải XML\):** hệ thống mở form *Đăng nhập tài khoản CQT* và chặn/đánh dấu các bước đồng bộ; sau khi đăng nhập lại, EU thực hiện lại bước đồng bộ \(INVOIC\-BR\-020\)\.<br>**EX\-05 – Hết thời gian/không kết nối:** thông báo lỗi chung; không suy ra nguyên nhân phía CQT\.|
|**Post\-conditions**|Tệp đơn lẻ hoặc \.zip được lưu vào thư mục tải về của thiết bị\.|
|**Phản hồi hệ thống**|Trình duyệt bắt đầu tải tệp; ZIP chứa tệp XML/PDF theo định dạng chọn và file log nếu thiếu\.|
|**Quy tắc nghiệp vụ**|**INVOIC\-BR\-006 – Đồng bộ chi tiết theo nhu cầu:** hóa đơn chưa có chi tiết được đồng bộ chi tiết trước khi tải \(thực hiện tại cửa sổ Danh sách hóa đơn tải\)\.<br>**INVOIC\-BR\-007 – XML:** hóa đơn không mã gửi bảng tổng hợp \(`!nky` và `hthdon = 2`\) không có XML riêng; thao tác Tải XML bị chặn kèm thông báo\.<br>**INVOIC\-BR\-008 – Tải hóa đơn:** mỗi lần tải chỉ một loại tệp \(XML hoặc PDF\)\. Hóa đơn đủ dữ liệu thì tải thẳng; có hóa đơn thiếu dữ liệu thì mở cửa sổ xử lý từng dòng; phần tải được là các dòng đủ và các dòng thiếu đã đồng bộ thành công\. Với XML, nhóm BTH bị bỏ qua và không tính là tải thành công\. Tối đa 100 hóa đơn/lần; tên tệp chuẩn MST\_bán\_MST\_mua\_Ký\_hiệu\_Số\_HĐ; hóa đơn thiếu tệp vẫn nằm trong gói nén phần còn lại và kèm file log `DanhSachHoaDonChuaTaiDuoc.txt`\.<br>**INVOIC\-BR\-020 – Phiên \& lỗi:** lỗi phiên CQT mở form đăng nhập tài khoản CQT ở nhánh tải XML\.|
|**Tiêu chí chấp nhận \(AC\)**|**AC\-01:** Chọn 50 hóa đơn đủ dữ liệu → tải ZIP trực tiếp, đúng 50 tệp cùng một loại \(XML hoặc PDF\), đặt tên đúng quy chuẩn\.<br>**AC\-02:** Chọn 101 hóa đơn → bị chặn kèm thông báo\.<br>**AC\-03:** Có hóa đơn thiếu dữ liệu → mở cửa sổ Danh sách hóa đơn tải; sau khi đồng bộ, bấm Tải phần đã sẵn sàng thì ZIP chứa các dòng đủ và các dòng đã đồng bộ thành công; còn dòng chưa xong thì có hộp thoại xác nhận\.<br>**AC\-04:** Tải XML có dòng BTH và còn dòng hợp lệ → hỏi xác nhận, ZIP chỉ gồm dòng hợp lệ, BTH không được tính là thành công\.<br>**AC\-05:** Tải XML mà tất cả đều là BTH → thông báo không có hóa đơn XML để tải\.<br>**AC\-06:** Hóa đơn không tải được vẫn có tên trong `DanhSachHoaDonChuaTaiDuoc.txt` trong gói ZIP\.<br>**AC\-07:** Chưa chọn hóa đơn → cảnh báo\.<br>**AC\-08:** Tải đơn lẻ → đúng tệp của hóa đơn đó; Tải XML hóa đơn BTH → bị chặn kèm thông báo\.<br>**AC\-09:** Lỗi phiên CQT khi tải XML → hiện form đăng nhập tài khoản CQT; lỗi 401 → về màn hình đăng nhập mSMI\.|

## INVOIC\-FR\-005: Gán nhãn hóa đơn

#### *Đặc tả chức năng*

|Thuộc tính|Mô tả chi tiết|
|---|---|
|**Mã chức năng**|INVOIC\-FR\-005 \(UC\-005\)|
|**Tên chức năng**|Gán nhãn phân loại hóa đơn|
|**Mô tả ngắn**|Gán hoặc gỡ một/nhiều nhãn cho một/nhiều hóa đơn để phân loại chi phí, phục vụ lọc và báo cáo\.|
|**Trigger**|EU chọn Gán nhãn tại danh sách \(một hóa đơn qua chức năng bổ sung, nhiều hóa đơn qua nút Gán nhãn\) hoặc tại màn hình chi tiết\.|
|**Pre\-conditions**|EU đang ở INVOIC\-FR\-001 hoặc INVOIC\-FR\-002\.|
|**Luồng chính **|**Bước 1: **EU chọn chức năng Gán nhãn tại danh sách\.<br>**Bước 2: **EU chọn một hoặc nhiều hóa đơn cần gán\.<br>**Bước 3: **EU chọn gán nhãn\.<br>**Bước 4: **Hệ thống hiển thị danh sách nhãn có sẵn, checkbox thể hiện nhãn đang được gán \(nhãn chung của các hóa đơn trong trường hợp chọn nhiều hóa đơn\)\.<br>**Bước 5: **EU tích chọn một hoặc nhiều nhãn\.<br>**Bước 6: **EU nhấn **Lưu**\.<br>**Bước 7: **Hệ thống lưu liên kết nhãn – hóa đơn, đóng hộp thoại\. Với gán hàng loạt, nhãn mới được bổ sung và nhãn cũ của từng hóa đơn được giữ nguyên\.|
|||
|||
|||
|||
|||
|||
|**Luồng thay thế**|**AF\-01 – Gán từ chi tiết:** EU mở chi tiết hóa đơn \(INVOIC\-FR\-002\), nhấn Gán nhãn, chọn nhãn, Lưu\.<br>**AF\-02 – Gỡ nhãn:** EU bỏ tích nhãn đã gán, Lưu → nhãn được gỡ khỏi hóa đơn được chọn\. Gỡ hàng loạt: hiển thị các nhãn có chung của danh sách hóa đơn → Bỏ tích nhãn → Lưu → Nhãn được gỡ khỏi các hóa đơn trong danh sách\.<br>**AF\-03 – Tạo nhãn mới ngay trong hộp thoại gán:** EU nhập tên nhãn mới \(và chọn màu nếu có\) → hệ thống kiểm tra theo quy tắc tên nhãn của INVOIC\-FR\-010, thêm vào danh mục và cho EU tích chọn để gán ngay\.|
|**Luồng ngoại lệ**|**EX\-01 – Chưa có nhãn trong danh mục:** hộp thoại hiển thị danh sách trống; EU có thể tạo nhãn mới ngay \(AF\-03\)\.<br>**EX\-02 – Hủy/Đóng:** đóng hộp thoại, giữ nguyên nhãn cũ\.<br>**EX\-03 – Chưa chọn hóa đơn:** thông báo chưa chọn hóa đơn\.<br>**EX\-04 – Gán nhãn đã được gán:** bỏ qua hóa đơn đó, chuyển sang hóa đơn tiếp theo nếu có\.<br>**EX\-05 – Tên nhãn mới không hợp lệ \(AF\-03\):** trống, trùng hoặc quá 50 ký tự → báo lỗi, không tạo\.|
|**Post\-conditions**|Nhãn được lưu gắn từng hóa đơn; dùng được làm tiêu chí lọc ở INVOIC\-FR\-001\.|
|**Phản hồi hệ thống**|Thông báo gán nhãn thành công; hiển thị thẻ nhãn trên dòng hóa đơn\.|
|**Quy tắc nghiệp vụ**|**INVOIC\-BR\-014 – Nhãn:** danh mục nhãn dùng chung cho các hóa đơn của tài khoản; một hóa đơn gán được nhiều nhãn; có thể tạo nhãn mới ngay trong hộp thoại gán\. Tên nhãn bắt buộc, không trùng, tối đa 50 ký tự; màu mặc định khi không chọn\. Gán hàng loạt phải giữ nguyên nhãn cũ và bổ sung nhãn mới\.|
|**Tiêu chí chấp nhận \(AC\)**|**AC\-01:** Gán nhãn cho 10 hóa đơn → cả 10 hiển thị huy hiệu nhãn đúng\.<br>**AC\-02:** Gán hàng loạt không làm mất nhãn hiện có của hóa đơn\.<br>**AC\-03:** Gỡ nhãn → hóa đơn không còn nhãn đó và không lọc ra theo nhãn đó\.<br>**AC\-04:** Chưa chọn hóa đơn → thông báo đúng\.<br>**AC\-05:** Hủy trước khi Lưu → không thay đổi dữ liệu\.<br>**AC\-06:** Tạo nhãn mới trong hộp thoại gán → nhãn xuất hiện trong danh mục \(INVOIC\-FR\-010\) và gán được ngay\.<br>**AC\-07:** Chưa có nhãn nào → hộp thoại vẫn mở được và cho tạo nhãn mới\.|

## INVOIC\-FR\-006: Gán / Hủy ngày kê khai

#### *Đặc tả chức năng*

|Thuộc tính|Mô tả chi tiết|
|---|---|
|**Mã chức năng**|INVOIC\-FR\-006 \(UC\-006\)|
|**Tên chức năng**|Gán ngày kê khai thuế / Hủy kê khai|
|**Mô tả ngắn**|Gán ngày kê khai cho một/nhiều hóa đơn để chốt vào kỳ tính thuế; hủy kê khai khi gán nhầm\.|
|**Trigger**|EU chọn Gán kê khai / Hủy kê khai tại danh sách\.|
|**Pre\-conditions**|EU đang ở INVOIC\-FR\-001 và có hóa đơn cần gán/hủy\.|
|**Luồng chính **|**Bước 1:** EU chọn chức năng Gán kê khai\.<br>**Bước 2:** EU chọn một hóa đơn \(chức năng bổ sung\) hoặc tích chọn nhiều hóa đơn, nhấn **Gán kê khai**\.<br>**Bước 3:** Hệ thống hiển thị hộp thoại cấu hình ngày kê khai\.<br>**Bước 4:** EU chọn tiêu chí: **Ngày cấp mã** hoặc **Ngày lập**\.<br>**Bước 5:** EU nhấn **Lưu**\.<br>**Bước 6:** Hệ thống cập nhật ngày kê khai cho các hóa đơn đã chọn; trạng thái chuyển "Đã kê khai"\. Hóa đơn được chốt vào kỳ kê khai và tính vào bảng kê/tờ khai 01/GTGT\.|
|||
|||
|||
|||
|||
|**Luồng thay thế**|**AF\-01 – Hủy kê khai:** EU chọn hóa đơn đã có ngày kê khai, nhấn Hủy kê khai → hộp thoại xác nhận → Đồng ý → ngày kê khai về rỗng, trạng thái về "Chưa kê khai", hóa đơn rút khỏi kỳ\.|
|**Luồng ngoại lệ**|**EX\-01 **** – Hóa đơn chưa có ngày cấp mã:** hóa đơn không mã của CQT mà chọn tiêu chí Ngày cấp mã → cảnh báo, bỏ qua hóa đơn không hợp lệ và báo kết quả từng hóa đơn\.<br>**EX\-02 – Từ chối xác nhận hủy:** đóng hộp thoại, giữ nguyên ngày kê khai\.<br>**EX\-03 – Chưa chọn hóa đơn:** thông báo chưa chọn hóa đơn\.<br>**EX\-04 – Hóa đơn đã hủy/bị thay thế:** hiển thị cảnh báo rủi ro loại trừ chi phí và yêu cầu xác nhận trước khi gán\.|
|**Post\-conditions**|Ngày kê khai được cập nhật hoặc xóa trống; số liệu hóa đơn được tính vào/rút khỏi bảng kê và tờ khai 01/GTGT của kỳ tương ứng \(do REPORT xử lý\)\.|
|**Phản hồi hệ thống**|Thông báo gán/hủy thành công; làm mới cột Ngày kê khai trên danh sách\.|
|**Quy tắc nghiệp vụ**|**INVOIC\-BR\-002 – Bảo toàn dữ liệu kế toán khi đồng bộ lại:** hóa đơn đã tồn tại chỉ cập nhật thông tin từ CQT \(trạng thái, chi tiết, tệp\); giữ nguyên ngày kê khai, ghi chú, nhãn\. Hóa đơn mới mặc định "Chưa kê khai"\.<br>**INVOIC\-BR\-010 – Kê khai:** gán ngày kê khai qua hộp thoại cấu hình ngày kê khai \(*Ngày cấp mã* / *Ngày lập* theo HDSD\)\. Gán chốt hóa đơn vào kỳ kê khai và tính vào bảng kê/tờ khai 01/GTGT\. **Hủy kê khai** cần xác nhận, đưa ngày kê khai về rỗng và rút khỏi kỳ\. Hóa đơn không có mã CQT không áp dụng tiêu chí *Ngày cấp mã*\.<br>**INVOIC\-BR\-011 – Cảnh báo khi kê khai hóa đơn bị hủy hoặc thay thế:** hệ thống hiện cảnh báo rủi ro loại trừ chi phí và chờ người dùng đang thao tác xác nhận rồi mới gán\.|
|**Tiêu chí chấp nhận \(AC\)**|**AC\-01:** Gán theo Ngày lập → ngày kê khai bằng ngày lập của từng hóa đơn\.<br>**AC\-02:** Gán theo Ngày cấp mã → ngày kê khai bằng ngày cấp mã; hóa đơn không có mã bị bỏ qua và có cảnh báo\.<br>**AC\-03:** Hủy kê khai \(sau khi xác nhận\) → hóa đơn "Chưa kê khai" và không còn trong bảng kê/tờ khai kỳ cũ\.<br>**AC\-04:** Đồng bộ lại từ CQT không làm mất hoặc đổi ngày kê khai đã gán\.<br>**AC\-05:** Chưa chọn hóa đơn → thông báo; không thay đổi dữ liệu\.<br>**AC\-06:** Gán ngày cấp mã cho danh sách có hóa đơn không có ngày cấp mã → chỉ cập nhật các hóa đơn hợp lệ và thông báo kết quả từng hóa đơn\.<br>**AC\-07:** Gán kê khai hóa đơn đã hủy/bị thay thế → cảnh báo và chỉ thực hiện sau khi người dùng xác nhận\.<br>**AC\-08:** Từ chối xác nhận hủy → giữ nguyên ngày kê khai\.|

#### *Đặc tả giao diện*

|Tên trường|Mô tả|Kiểu dữ liệu|Độ dài|Bắt buộc|Giá trị hợp lệ|
|---|---|---|---|---|---|
|Tiêu chí ngày kê khai|Cách xác định ngày kê khai|Dropdown|–|X|Ngày cấp mã / Ngày lập / Nhập thủ công|

## INVOIC\-FR\-007: File đính kèm chứng từ

#### *Đặc tả chức năng*

|Thuộc tính|Mô tả chi tiết|
|---|---|
|**Mã chức năng**|INVOIC\-FR\-007 \(UC\-007\)|
|**Tên chức năng**|Đính kèm tài liệu chứng từ|
|**Mô tả ngắn**|Thêm, xem/tải, sửa, xóa tệp đính kèm của hóa đơn \(hợp đồng, biên bản, thông báo sai sót…\)\.|
|**Trigger**|EU chọn File đính kèm tại danh sách \(chức năng bổ sung\) hoặc màn hình chi tiết\.|
|**Pre\-conditions**|EU đang ở INVOIC\-FR\-001 hoặc INVOIC\-FR\-002\.|
|**Luồng chính **|**Bước 1: **EU chọn **File đính kèm**\.<br>**Bước 2: **Hệ thống hiển thị danh sách tệp đính kèm hiện có của hóa đơn\.<br>**Bước 3: **EU nhấn **Thêm file**\.<br>**Bước 4: **Hệ thống mở form chọn tệp; EU chọn tệp từ thiết bị\.<br>**Bước 5: **Hệ thống kiểm tra dung lượng \(≤ 5 MB\) và định dạng \(PDF, PNG, JPG, DOCX, XLSX\)\.<br>**Bước 6: **EU nhấn **Lưu**\.<br>**Bước 7: **Hệ thống mã hóa tệp khi lưu trữ \(chuẩn tham chiếu tài liệu kỹ thuật\) và liên kết với hóa đơn\.|
|||
|||
|||
|||
|||
|||
|**Luồng thay thế**|**AF\-01**** – Xem/Tải về:** hệ thống giải mã và hiển thị hoặc tải tệp\.<br>**AF\-02 – Chỉnh sửa/Thay thế:** EU nhấn Chỉnh sửa, đổi thông tin hoặc chọn tệp thay thế, Lưu\.<br>**AF\-03 – Xóa:** EU nhấn Xóa → Đồng ý → tệp bị gỡ khỏi hóa đơn\.|
|**Luồng ngoại lệ**|**EX\-01 **** – Vượt ****5 MB****:** từ chối, thông báo vượt dung lượng tối đa\.<br>**EX\-02 – Sai định dạng:** từ chối, thông báo sai định dạng quy định \(chặn tệp thực thi/mã lệnh\)\.<br>**EX\-03 – Vượt 10 tệp/hóa đơn:** từ chối, thông báo đã đạt giới hạn\.|
|**Post\-conditions**|Tệp được lưu an toàn và gắn với hóa đơn \(hoặc bị gỡ nếu xóa\)\.|
|**Phản hồi hệ thống**|Thông báo thao tác thành công; cập nhật danh sách \(tên tệp, dung lượng, ngày tải lên, thao tác\)\.|
|**Quy tắc nghiệp vụ**|**INVOIC\-BR\-012 – Tệp đính kèm:** định dạng PDF, PNG, JPG, DOCX, XLSX; tối đa 5 MB/tệp; tối đa 10 tệp/hóa đơn; chặn tệp thực thi/mã lệnh; lưu trữ mã hóa; chỉ người có quyền mới xem/tải\.|
|**Tiêu chí chấp nhận \(AC\)**|**AC\-01:** Tải lên tệp hợp lệ → xuất hiện trong danh sách\.<br>**AC\-02:** Tệp \> 5 MB hoặc sai định dạng → bị từ chối với thông báo đúng\.<br>**AC\-03:** Chỉ người có quyền trên MST mới xem/tải được; tệp tải về là bản đã giải mã đúng nội dung\.<br>**AC\-04:** Xóa/sửa tệp → danh sách cập nhật ngay\.<br>**AC\-05:** Hóa đơn đã có 10 tệp → không thêm được tệp thứ 11\.|

#### *Đặc tả giao diện*

|Tên trường|Mô tả|Kiểu dữ liệu|Độ dài|Bắt buộc|Giá trị hợp lệ|
|---|---|---|---|---|---|
|Tệp đính kèm|Tệp chứng từ|File|≤ 5 MB|X|\.pdf, \.png, \.jpg/\.jpeg, \.docx, \.xlsx|
|Tên tệp|Tên tệp chứng từ|string|Theo tên tệp gốc||Hiển thị tên tệp đã tải lên|

## INVOIC\-FR\-008: Ghi chú nội bộ

#### *Đặc tả chức năng*

|Thuộc tính|Mô tả chi tiết|
|---|---|
|**Mã chức năng**|INVOIC\-FR\-008 \(UC\-008\)|
|**Tên chức năng**|Ghi chú nội bộ hóa đơn|
|**Mô tả ngắn**|Thêm, sửa, xóa ghi chú diễn giải hạch toán/trao đổi nội bộ trên từng hóa đơn\.|
|**Trigger**|EU nhấn Ghi chú tại danh sách \(chức năng bổ sung\) hoặc chi tiết\.|
|**Pre\-conditions**|EU đang ở INVOIC\-FR\-001 hoặc INVOIC\-FR\-002\.|
|**Luồng chính **<br>|**Bước 1: **EU nhấn **Ghi chú**\.<br>**Bước 2: **Hệ thống hiển thị form ghi chú \(kèm nội dung cũ nếu có\)\.<br>**Bước 3: **EU nhập hoặc chỉnh sửa nội dung\.<br>**Bước 4: **EU nhấn **Lưu**\.<br>**Bước 5: **Hệ thống lưu ghi chú gắn hóa đơn, đóng form\.|
|||
|||
|||
|||
|**Luồng thay thế**|**AF\-01**** – Xóa ghi chú:** EU xóa trắng nội dung và Lưu → ghi chú bị gỡ\.|
|**Luồng ngoại lệ**|**EX\-01 **** – Hủy nhập:** EU nhấn Đóng/Hủy → không lưu, giữ nội dung cũ\.<br>**EX\-02 – Quá độ dài:** cảnh báo giới hạn ký tự, yêu cầu rút gọn trước khi lưu\.|
|**Post\-conditions**|Ghi chú mới nhất được lưu cho hóa đơn\.|
|**Phản hồi hệ thống**|Thông báo lưu thành công; hiển thị nội dung ghi chú trên cột Ghi chú\.|
|**Quy tắc nghiệp vụ**|**INVOIC\-BR\-002:** đồng bộ lại từ CQT không làm mất ghi chú\.<br>**INVOIC\-BR\-013 – Ghi chú:** một ghi chú nội bộ trên mỗi hóa đơn; tối đa 500 ký tự; xóa trắng và lưu để gỡ ghi chú\.|
|**Tiêu chí chấp nhận \(AC\)**|**AC\-01:** Lưu ghi chú → biểu tượng đổi màu, nội dung xem lại đúng\.<br>**AC\-02:** Nội dung vượt quá 500 ký tự → hệ thống không cho lưu và thông báo giới hạn\.<br>**AC\-03:** Xóa trắng và Lưu → ghi chú bị gỡ, biểu tượng về trạng thái mặc định\.<br>**AC\-04:** Đồng bộ lại hóa đơn không làm mất ghi chú\.|

#### *Đặc tả giao diện*

|Tên trường|Mô tả|Kiểu dữ liệu|Độ dài|Bắt buộc|Giá trị hợp lệ|
|---|---|---|---|---|---|
|Nội dung ghi chú|Ghi chú nội bộ|Textarea|500|\-|Văn bản tự do|

## INVOIC\-FR\-009: In một / nhiều hóa đơn

#### *Đặc tả chức năng*

|Thuộc tính|Mô tả chi tiết|
|---|---|
|**Mã chức năng**|INVOIC\-FR\-009 \(UC\-009\)|
|**Tên chức năng**|In một / nhiều hóa đơn|
|**Mô tả ngắn**|Hiển thị bản xem trước khi in của một hoặc nhiều hóa đơn để in ra máy in hoặc lưu PDF\.|
|**Trigger**|EU nhấn **In** \(danh sách\) / **In hóa đơn** \(chi tiết\) / **In nhiều** \(danh sách\)\.|
|**Pre\-conditions**|EU đang ở INVOIC\-FR\-001 hoặc INVOIC\-FR\-002\.|
|**Luồng chính **|**Bước 1:** EU nhấn In hóa đơn\.<br>**Bước 2:** Hệ thống kiểm tra hóa đơn đã có chi tiết chưa\. Nếu thiếu → đồng bộ chi tiết trước \(INVOIC\-BR\-006\); đồng bộ lỗi → dừng, thông báo lỗi \(EX\-03\)\.<br>**Bước 3:** Hệ thống mở ở **tab/cửa sổ mới**: tài liệu **PDF** nếu có metadata PDF; nếu không thì tài liệu **HTML** \(INVOIC\-BR\-009\)\.<br>**Bước 4:** EU dùng lệnh in của trình duyệt \(Ctrl \+ P hoặc nút In\) để in hoặc lưu PDF\.|
|||
|||
|**Luồng thay thế**|**AF\-01 – In nhiều: **EU nhấn In nhiều → tích chọn hóa đơn \(tối đa 100\) → xác nhận In nhiều → hệ thống ghép các bản thể hiện nối tiếp theo từng trang, mở xem trước → EU in hoặc lưu một PDF gộp|
|**Luồng ngoại lệ**|**EX\-01  – Chưa chọn hóa đơn:** cảnh báo yêu cầu chọn ít nhất 1 hóa đơn\.<br>**EX\-02 – Vượt 100 hóa đơn:** cảnh báo giới hạn số lượng mỗi lần in\.<br>**EX\-03 – Đồng bộ chi tiết lỗi:** dừng, không mở tài liệu in; thông báo lỗi chung|
|**Post\-conditions**|Bản thể hiện được kết xuất ra máy in/PDF; dữ liệu trên hệ thống không đổi\.|
|**Phản hồi hệ thống**|Tab/cửa sổ mới chứa tài liệu in \+ hộp thoại in của trình duyệt; hoặc thông báo lỗi/cảnh báo\.|
|**Quy tắc nghiệp vụ**|**INVOIC\-BR\-006 – Đồng bộ chi tiết theo nhu cầu:** hóa đơn chưa có chi tiết được đồng bộ trước khi mở tài liệu in\.<br>**INVOIC\-BR\-009 – In hóa đơn:** In một hóa đơn mở tài liệu PDF \(nếu có metadata PDF\) hoặc HTML ở tab/cửa sổ mới để EU dùng lệnh in của trình duyệt\. Thiếu chi tiết thì đồng bộ chi tiết trước; đồng bộ lỗi thì dừng\. In tối đa 100 hóa đơn/lần\.|
|**Tiêu chí chấp nhận \(AC\)**|**AC\-01:** In một hóa đơn có metadata PDF → mở PDF ở tab/cửa sổ mới; không có → mở HTML; in/lưu PDF được\.<br>**AC\-02:** In nhiều → bản xem trước liên tục đúng số hóa đơn đã chọn\.<br>**AC\-03:** Chưa chọn hóa đơn hoặc chọn quá 100 hóa đơn → hệ thống cảnh báo và không thực hiện in\.<br>**AC\-04:** Hóa đơn thiếu chi tiết → đồng bộ chi tiết trước khi mở; đồng bộ lỗi → dừng, không mở tài liệu in\.|

## INVOIC\-FR\-010: Quản lý danh mục nhãn hóa đơn

#### *Đặc tả chức năng*

|Thuộc tính|Mô tả chi tiết|
|---|---|
|**Mã chức năng**|INVOIC\-FR\-010 \(UC\-010\)|
|**Tên chức năng**|Quản lý danh mục nhãn hóa đơn|
|**Mô tả ngắn**|Xem, thêm, sửa, xóa nhãn hóa đơn của tài khoản doanh nghiệp\.|
|**Trigger**|EU chọn Quản lý hóa đơn → Nhãn hóa đơn\.|
|**Pre\-conditions**|EU đã đăng nhập và có quyền quản trị danh mục nhãn\.|
|**Luồng chính **|**Bước 1: **EU vào Quản lý hóa đơn → Nhãn hóa đơn\.<br>**Bước 2: **Hệ thống hiển thị danh sách nhãn hiện có\.<br>**Bước 3: **EU nhấn **Thêm**, nhập tên nhãn \(và chọn màu nếu có\)\.<br>**Bước 4: **EU nhấn **Lưu**\.<br>**Bước 5: **Hệ thống kiểm tra hợp lệ, lưu nhãn, cập nhật danh sách\.|
|||
|||
|||
|||
|**Luồng thay thế**|**AF\-01 – Sửa:** EU nhấn Chỉnh sửa → đổi tên → Lưu → hệ thống cập nhật nhãn và tên nhãn mới hiển thị trên các hóa đơn đang gắn\.<br>**AF\-02 – Xóa:** EU nhấn Xóa → hộp thoại xác nhận → Đồng ý → nhãn bị xóa khỏi danh mục và được gỡ khỏi các hóa đơn đã gán\.|
|**Luồng ngoại lệ**|**EX\-01  – Trùng tên:** báo lỗi trùng tên nhãn, không lưu\.<br>**EX\-02 – Để trống tên:** cảnh báo trường bắt buộc\.<br>**EX\-03 – Nhãn đang được dùng khi xóa:** cảnh báo nhãn đang được sử dụng và yêu cầu xác nhận trước khi xóa\.<br>**EX\-04 – Tên quá 50 ký tự:** cảnh báo, không lưu\.|
|**Post\-conditions**|Danh mục nhãn ở trạng thái mới nhất, sẵn sàng cho INVOIC\-FR\-005 và INVOIC\-FR\-001\.|
|**Phản hồi hệ thống**|Thông báo thêm/sửa/xóa thành công; làm mới danh sách\.|
|**Quy tắc nghiệp vụ**|**INVOIC\-BR\-014 – Nhãn:** danh mục nhãn dùng chung cho các hóa đơn của tài khoản; tên nhãn bắt buộc, không trùng, tối đa 50 ký tự; màu mặc định khi không chọn; một hóa đơn gán được nhiều nhãn; gán hàng loạt giữ nhãn cũ và bổ sung nhãn mới\.<br>**INVOIC\-BR\-015 – Xóa nhãn:** nếu nhãn đang được dùng, hệ thống cảnh báo và yêu cầu xác nhận; khi xóa gỡ nhãn khỏi toàn bộ hóa đơn, không ảnh hưởng dữ liệu gốc hóa đơn\. Đổi tên nhãn tự cập nhật trên các hóa đơn đang gắn\.|
|**Tiêu chí chấp nhận \(AC\)**|**AC\-01:** Thêm nhãn hợp lệ → xuất hiện trong danh sách và trong INVOIC\-FR\-005\.<br>**AC\-02:** Tên trùng \(so sánh sau khi cắt khoảng trắng đầu/cuối\) → bị từ chối\.<br>**AC\-03:** Đổi tên → các hóa đơn đang gắn hiển thị tên mới\.<br>**AC\-04:** Xóa nhãn đang dùng → có cảnh báo; sau khi đồng ý, không còn hóa đơn nào gắn nhãn và dữ liệu hóa đơn không đổi\.<br>**AC\-05:** Tên trống hoặc \> 50 ký tự → bị từ chối\.|

#### *Đặc tả giao diện*

|Tên trường|Mô tả|Kiểu dữ liệu|Độ dài|Bắt buộc|Giá trị hợp lệ|
|---|---|---|---|---|---|
|Tên nhãn|Tên nhãn hóa đơn|string|50|X|Thuộc riêng từng tài khoản doanh nghiệp; không trùng; tối đa 50 ký tự|
|Màu nhãn|Màu hiển thị của nhãn|Color picker|–||Tùy chọn; nếu không chọn, hệ thống gán màu mặc định|

## INVOIC\-FR\-011: Ẩn cảnh báo

#### *Đặc tả chức năng*

|Thuộc tính|Mô tả chi tiết|
|---|---|
|**Mã chức năng**|INVOIC\-FR\-011 \(UC\-011\)|
|**Tên chức năng**|Ẩn cảnh báo<br>|
|**Mô tả ngắn**|Chuyển kết quả hiển thị của hóa đơn từ *Cảnh báo* sang *Hợp lệ* sau khi EU đã xác minh\.|
|**Trigger**|EU nhấn **Ẩn cảnh báo** tại danh sách \(một hóa đơn qua chức năng bổ sung, nhiều hóa đơn qua nút Ẩn cảnh báo\) hoặc tại màn hình chi tiết\.|
|**Pre\-conditions**|1\. EU đang ở INVOIC\-FR\-001 hoặc INVOIC\-FR\-002\.<br>2\. Hóa đơn có kết quả kiểm tra là *Cảnh báo*\.|
|**Luồng chính \(nhiều hóa đơn\)**|**Bước 1:** EU nhấn **Ẩn cảnh báo** tại danh sách\.<br>**Bước 2:** EU tích chọn các hóa đơn đang có kết quả kiểm tra là *Cảnh báo*\.<br>**Bước 3:** EU nhấn **Ẩn cảnh báo**\.<br>**Bước 4:** Hệ thống hiển thị hộp thoại xác nhận ẩn cảnh báo cho các hóa đơn đã chọn\.<br>**Bước 5:** EU nhấn **Đồng ý**\.<br>**Bước 6:** Hệ thống đặt cờ ẩn \(`hide_status = true`\) cho các hóa đơn; kết quả kiểm tra hiển thị **Hợp lệ**\.|
|**Luồng thay thế**|**AF\-01 – Ẩn một hóa đơn từ chi tiết:** tại màn hình chi tiết hóa đơn đang có kết quả *Cảnh báo*, EU nhấn Ẩn cảnh báo → xác nhận → hóa đơn hiển thị *Hợp lệ*\.<br>**AF\-02 – Từ chối xác nhận:** EU nhấn Hủy/Đóng → không thay đổi\.|
|**Luồng ngoại lệ**|**EX\-01 – Chưa chọn hóa đơn:** thông báo chưa chọn hóa đơn\.<br>**EX\-02 – Hóa đơn không ở trạng thái Cảnh báo:** không cho chọn/bỏ qua, thông báo kết quả\.|
|**Post\-conditions**|Hóa đơn được ẩn cảnh báo hiển thị kết quả *Hợp lệ*; các trường `tthai` và `ttxly` không đổi\.|
|**Phản hồi hệ thống**|Thông báo ẩn cảnh báo thành công; làm mới cột Kết quả kiểm tra trên danh sách\.|
|**Quy tắc nghiệp vụ**|**INVOIC\-BR\-018 – Ẩn cảnh báo:** chỉ đặt cờ ẩn \(`hide_status = true`\); **không** đổi `tthai` hoặc `ttxly`\. Hóa đơn được ẩn hiển thị kết quả *Hợp lệ*\.<br>**INVOIC\-BR\-004:** chỉ thao tác trên hóa đơn của tài khoản thuế được phân quyền\.|
|**Tiêu chí chấp nhận \(AC\)**|**AC\-01:** Chọn hóa đơn *Cảnh báo* → Ẩn cảnh báo → Đồng ý → hóa đơn hiển thị *Hợp lệ*\.<br>**AC\-02:** Sau khi ẩn, `tthai` và `ttxly` của hóa đơn không thay đổi\.<br>**AC\-03:** Từ chối xác nhận → hóa đơn vẫn hiển thị *Cảnh báo*\.<br>**AC\-04:** Chưa chọn hóa đơn → thông báo; không thay đổi dữ liệu\.<br>**AC\-05:** Chỉ người có quyền trên tài khoản thuế mới thao tác được\.|

# 3\. Yêu cầu phi chức năng

|Mã NFR|Nhóm chất lượng|Yêu cầu|FR áp dụng|
|---|---|---|---|
|NFR\-01|Hiệu năng|Tìm kiếm/lọc phản hồi nhanh trên tập hóa đơn số lượng lớn; tải ZIP hàng loạt ổn định với 100 hóa đơn\. Mục tiêu ưu tiên đồng bộ chi tiết ≤ 5 giây\.<br>|INVOIC\-FR\-001, INVOIC\-FR\-002, INVOIC\-FR\-004,<br>INVOIC\-FR\-009|
|NFR\-02|Độ tin cậy|Không mất hoặc ghi đè dữ liệu kế toán \(kê khai, nhãn, ghi chú\) khi đồng bộ lại hoặc khi lỗi giữa chừng; thao tác hàng loạt \(gán nhãn, kê khai, tải\) báo rõ kết quả từng hóa đơn\.|INVOIC\-FR\-004 → INVOIC\-FR\-011|
|NFR\-03|Nhất quán|Chiều/loại hóa đơn và số liệu kê khai nhất quán giữa INVOIC và REPORT; ngày kê khai đổi thì bảng kê/tờ khai phản ánh ngay\.|INVOIC\-FR\-001, INVOIC\-FR\-006|
|NFR\-04|Bảo mật|Phân quyền theo MST \(admin, nhân viên\); tệp đính kèm mã hóa khi lưu, chặn tệp thực thi/mã lệnh; chỉ người có quyền mới xem/tải tệp và XML/PDF hóa đơn\.|INVOIC\-FR\-001, INVOIC\-FR\-002, INVOIC\-FR\-004, INVOIC\-FR\-007, INVOIC\-FR\-011|
|NFR\-05|Giám sát|Ghi log thao tác kê khai, đính kèm, tải hàng loạt, đồng bộ chi tiết theo nhu cầu,ẩn cảnh báo phục vụ tra soát\.|INVOIC\-FR\-002, INVOIC\-FR\-004, INVOIC\-FR\-006, INVOIC\-FR\-007, INVOIC\-FR\-011|
|NFR\-06|Khả năng sử dụng|Giữ tên nút và vị trí thao tác chính như v1; thông báo lỗi/cảnh báo rõ nguyên nhân và cách khắc phục\.|INVOIC\-FR\-001 → INVOIC\-FR\-011|
|NFR\-07|Tương thích|Hỗ trợ trình duyệt Chrome, Firefox; in/xem trước dùng lệnh in của trình duyệt\.|INVOIC\-FR\-001 → INVOIC\-FR\-011|

