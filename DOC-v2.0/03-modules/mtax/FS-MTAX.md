# FS – MTAX

# FS – Module MTAX \(Thuế điện tử \& Dịch vụ công\) – mSMI 2\.0

**FUNCTIONAL SPECIFICATION \(FS\)** 

|Phiên bản|Ngày|Mô tả thay đổi|Người thực hiện|Trạng thái|
|---|---|---|---|---|
|v0\.1|02/12/2026|Tạo mới FS từ BRD MTAX v0\.1, thông tin chung và Đặc tả giao diện|BA|Draft|

## 1\. Tổng quan

### 1\.1\. Mục đích

FS đặc tả chức năng cho module MTAX của mSMI 2\.0: thu thập tờ khai thuế và giấy nộp tiền \(GNT\) từ Cổng Thuế điện tử \(eTax\) và Cổng Dịch vụ công \(DVC\), cho người dùng tra cứu và khai thác\. FS chi tiết hóa 5 FR trong BRD MTAX v0\.1\.

### 1\.2\. Phạm vi

|UC|FR|Tên chức năng|Màn hình chính|
|---|---|---|---|
|MTAX\-UC\-001|MTAX\-FR\-001|Quản lý tài khoản thuế điện tử|Danh sách tài khoản thuế điện tử \+ popup thêm/sửa|
|MTAX\-UC\-002|MTAX\-FR\-002|Đồng bộ tờ khai thuế|Tờ khai thuế → Đồng bộ tờ khai|
|MTAX\-UC\-003|MTAX\-FR\-003|Tra cứu \& khai thác tờ khai thuế|Tờ khai thuế \(tab DVC, tab eTax\)|
|MTAX\-UC\-004|MTAX\-FR\-004|Đồng bộ giấy nộp tiền|Giấy nộp tiền → Đồng bộ ngay|
|MTAX\-UC\-005|MTAX\-FR\-005|Tra cứu \& khai thác giấy nộp tiền|Giấy nộp tiền|

### 1\.3\. Tài liệu tham chiếu

|Tài liệu|Ghi chú|
|---|---|
|BRD MTAX \(mSMI 2\.0\) v0\.1|Quy tắc nghiệp vụ MTAX\-BR\-001…010, bảng ánh xạ trạng thái \(Phụ lục A\), trường lịch sử đồng bộ \(Phụ lục B\)|
|as\-is/02\-luong\-nghiep\-vu/10\-thue\-dien\-tu\.md|Luồng TAX\-01…07 của mSMI v1|
|as\-is/05\-phu\-thuoc\-be\-api/06\-thue\-dien\-tu\.md|API FE v1 đang gọi|

## 2\. Yêu cầu chức năng

### FR\-001 – Quản lý tài khoản thuế điện tử \(MTAX\-UC\-001\)

|Thuộc tính|Mô tả chi tiết|
|---|---|
|Mã chức năng|MTAX\-FR\-001|
|Tên chức năng|Quản lý tài khoản thuế điện tử|
|Mô tả ngắn|Cho phép EU xem, tìm, thêm, sửa, đăng xuất/ đăng nhập lại tài khoản thuế điện tử; khai báo thông tin đăng nhập; bật/tắt đồng bộ tờ khai và GNT độc lập, mỗi loại có ngày bắt đầu đồng bộ riêng|
|Trigger|EU mở màn hình danh sách tài khoản thuế điện tử và chọn Thêm, Sửa hoặc Đăng xuất/ Đăng nhập lại\.|
|Vai trò / Quyền hạn|EU có tài khoản mSMI và được phân quyền với tài khoản/MST liên quan|
|Pre\-conditions|EU đã đăng nhập mSMI|
|Luồng chính<br>|**Bước 1:** EU chọn **Thêm**\.<br>**Bước 2:** Hệ thống hiển thị popup với các trường trống; hai trường ngày bắt đầu đồng bộ mặc định là ngày hiện tại\.<br>**Bước 3:** EU nhập Tài khoản, Mật khẩu; bật/tắt đồng bộ tờ khai và đồng bộ GNT; chọn ngày bắt đầu tương ứng\.<br>**Bước 4:** EU chọn **Lưu**\.<br>**Bước 5:** Hệ thống kiểm tra dữ liệu bắt buộc và quy tắc ngày bắt đầu\.<br>**Bước 6:** Hệ thống lưu tài khoản và cấu hình đồng bộ\.<br>**Bước 7:** Hệ thống đóng popup, cập nhật danh sách\.|
|Luồng thay thế|**AF\-01 – Sửa tài khoản: **EU chọn **Sửa** tại tài khoản tương ứng → hệ thống hiển thị thông tin hiện tại → EU cập nhật và chọn **Lưu** → hệ thống kiểm tra, lưu thông tin và cập nhật danh sách\.<br>**AF\-02 – Đăng xuất tài khoản: **EU chọn **Đăng xuất** → hệ thống yêu cầu xác nhận → EU xác nhận → hệ thống đăng xuất tài khoản thuế điện tử và cập nhật danh sách\. Tài khoản đã đăng xuất không thể thực hiện đồng bộ\.<br>**AF\-03 – Đăng nhập lại tài khoản: **EU chọn **Đăng nhập** → hệ thống yêu cầu xác nhận → EU xác nhận → hệ thống đăng nhập tài khoản thuế điện tử và cập nhật danh sách\.<br>**AF\-04 – Tìm kiếm danh sách: **EU nhập Tài khoản và/hoặc Tên → hệ thống lọc danh sách theo điều kiện tìm kiếm, hỗ trợ phân trang\.<br>**AF\-05 – Đóng popup: **EU chọn **Đóng** trên popup thêm/sửa → hệ thống đóng popup, không lưu dữ liệu đang nhập\.<br>**AF\-06 – Hủy xác nhận: **EU chọn **Hủy** tại hộp thoại xác nhận → hệ thống đóng hộp thoại, không thay đổi trạng thái tài khoản\.|
|Luồng ngoại lệ<br>|**EX\-01:** Bỏ trống Tài khoản hoặc Mật khẩu → hệ thống thông báo lỗi bắt buộc nhập, không lưu\.<br>**EX\-02:** Ngày bắt đầu đồng bộ bị bỏ trống hoặc lớn hơn ngày hiện tại → hệ thống thông báo lỗi, không lưu\.<br>**EX\-03:** Xảy ra lỗi khi lưu tài khoản hoặc cấu hình → hệ thống hiển thị thông báo lỗi, giữ lại dữ liệu đang nhập\.<br>**EX\-04:** Tài khoản đã tồn tại → hệ thống thông báo tài khoản đã tồn tại, không lưu\.<br>**EX\-05:** Đăng nhập/đăng xuất tài khoản thuế điện tử thất bại → hệ thống thông báo lỗi và giữ nguyên trạng thái tài khoản trước thao tác\.|
|Post\-conditions|Tài khoản và cấu hình đồng bộ được lưu \(thêm/sửa\) hoặc tài khoản chuyển sang trạng thái đăng xuất \(đăng xuất\); danh sách phản ánh thay đổi|
|Phản hồi hệ thống|- **Thành công:** Thông báo thêm/cập nhật tài khoản thành công; đóng popup và cập nhật danh sách theo thông tin mới\. Khi đăng xuất/đăng nhập, cập nhật trạng thái tương ứng trên danh sách\.<br>- **Thất bại:** Hiển thị thông báo lỗi tương ứng với nguyên nhân \(thiếu thông tin, ngày đồng bộ không hợp lệ, tài khoản đã tồn tại hoặc lỗi đăng nhập/lưu\); giữ nguyên dữ liệu và trạng thái trước thao tác\.|
|Quy tắc nghiệp vụ|MTAX\-BR\-001, MTAX\-BR\-002, MTAX\-BR\-003|
|Tiêu chí chấp nhận \(AC\)<br>|**AC\-01:** Thêm tài khoản hợp lệ, bật đồng bộ tờ khai, ngày bắt đầu là hôm nay → lưu thành công; danh sách hiển thị tài khoản, cột Đồng bộ tờ khai thuế thể hiện đã bật\.<br>**AC\-02:** Bật đồng bộ GNT, tắt đồng bộ tờ khai → hai cấu hình lưu độc lập; cột tương ứng hiển thị đúng\.<br>**AC\-03:** Nhập ngày bắt đầu sau ngày hiện tại → hệ thống từ chối lưu, báo lỗi\.<br>**AC\-04:** Mở popup Sửa → hiển thị đúng thông tin và cấu hình hiện tại; không hiển thị mật khẩu\.<br>**AC\-05:** Lọc theo Tài khoản hoặc Tên → danh sách chỉ gồm bản ghi phù hợp\.<br>**AC\-06:** Đăng xuất một tài khoản → tài khoản chuyển sang trạng thái đăng xuất; không khởi tạo đồng bộ được cho tài khoản đó; phiên mSMI không bị ảnh hưởng\.|

**Giao diện – danh sách tài khoản**

|STT|Thành phần|Mô tả|
|---|---|---|
|1|Nút Thêm|Mở popup thêm tài khoản|
|2|Bộ lọc Tài khoản|Nhập thông tin tài khoản để lọc|
|3|Bộ lọc Tên|Nhập tên đơn vị/tên tài khoản để lọc|
|4|Cột STT|Số thứ tự|
|5|Cột Tài khoản|Tên đăng nhập|
|6|Cột Tên|Tên đơn vị tương ứng|
|7|Cột Đồng bộ tờ khai thuế|Trạng thái bật/tắt|
|8|Cột Đồng bộ tờ khai gần đây|Thông tin đồng bộ tờ khai gần đây|
|9|Cột Đồng bộ giấy nộp tiền|Trạng thái bật/tắt|
|10|Cột Ngày đồng bộ giấy nộp tiền gần đây|Ngày đồng bộ GNT gần đây|
|11|Cột Chức năng|Sửa; Đăng xuất|
|12|Phân trang|Tổng số bản ghi, điều hướng trang, số bản ghi mỗi trang|

**Giao diện – popup Thêm/Sửa tài khoản**

|STT|Trường|Loại|Bắt buộc|Quy tắc|
|---|---|---|---|---|
|1|Tài khoản|Ô nhập|Có|Tên đăng nhập|
|2<br>|Mật khẩu|Ô mật khẩu|Có||
|3<br>|Đồng bộ tờ khai thuế|Checkbox|Không|Bật/tắt đồng bộ tờ khai|
|4|Đồng bộ từ ngày \(tờ khai\)|Trường ngày|Có|Mặc định ngày hiện tại; không được sau ngày hiện tại|
|5|Đồng bộ giấy nộp tiền|Checkbox|Không|Bật/tắt đồng bộ GNT|
|6|Đồng bộ từ ngày \(GNT\)|Trường ngày|Có|Mặc định ngày hiện tại; không được sau ngày hiện tại|
|7|Lưu|Nút|–|Kiểm tra và lưu tài khoản, cấu hình|
|8|Đóng|Nút|–|Đóng popup, không lưu|

### FR\-002 – Đồng bộ tờ khai thuế \(MTAX\-UC\-002\)

|Thuộc tính|Mô tả chi tiết|
|---|---|
|Mã chức năng|MTAX\-FR\-002|
|Tên chức năng|Đồng bộ tờ khai thuế|
|Mô tả ngắn|EU chủ động chọn đơn vị và khoảng thời gian để đồng bộ tờ khai từ DVC/eTax về mSMI; hệ thống xử lý, hiển thị trạng thái và kết quả; BE ghi lịch sử|
|Trigger|EU chọn nút **Đồng bộ tờ khai** ở màn hình Tờ khai thuế|
|Vai trò / Quyền hạn|EU có quyền với tài khoản/MST được chọn |
|Pre\-conditions|Tài khoản tồn tại, chưa đăng xuất và đã bật đồng bộ tờ khai |
|Luồng chính<br>|**Bước 1:** EU chọn nguồn đồng bộ \(DVC/eTax\) và đơn vị cần đồng bộ\.<br>**Bước 2:**  EU chọn Đồng bộ tờ khai\. <br>**Bước 3:** Hệ thống hiển thị bộ chọn thời gian\. <br>**Bước 4:** EU chọn thời gian đồng bộ: quý, năm, từ ngày, đến ngày và ấn đồng bộ\. <br>**Bước 5:** Hệ thống kiểm tra: đã chọn đơn vị; tài khoản đủ điều kiện; khoảng ngày hợp lệ theo MTAX\-BR\-004\. <br>**Bước 6:** Hệ thống tạo tác vụ và tiến hành đồng bộ\.  <br>**Bước 7:** Khi tác vụ kết thúc, hệ thống hiển thị kết quả và thông tin lỗi \(nếu có\), ghi lịch sử đồng bộ\. <br>**Bước 8:** EU xem dữ liệu mới tại FR\-003\.|
|Luồng ngoại lệ|**EX\-01:** Từ ngày sau Đến ngày → báo lỗi, không khởi tạo\.  <br>**EX\-02:** tài khoản chưa bật đồng bộ tờ khai hoặc đã đăng xuất → chặn, báo rõ lý do\. <br>**EX\-03:** đã có tác vụ đồng bộ tờ khai đang chạy cho tài khoản → chặn, không tạo tác vụ mới\. <br>**EX\-04:** cổng thuế lỗi, hết phiên hoặc không đăng nhập được → tác vụ kết thúc lỗi, hiển thị thông tin lỗi, ghi lịch sử\. <br>**EX\-05:** một phần dữ liệu thành công, một phần lỗi → lưu dữ liệu thành công, thông báo số lượng thành công, thất bại\.|
|Luồng thay thế|**AF\-01:** EU đóng cửa sổ khi tác vụ đang chạy → tác vụ không bị hủy\.|
|Post\-conditions|Dữ liệu tờ khai trong khoảng thời gian đã chọn được cập nhật; lịch sử đồng bộ được ghi ở BE|
|Phản hồi hệ thống<br>|- **Khi khởi tạo:** Thông báo đã tiếp nhận yêu cầu đồng bộ và hiển thị trạng thái đang xử lý\.<br>- **Khi hoàn tất:** Hiển thị kết quả đồng bộ, bao gồm số lượng dữ liệu thành công/thất bại và thông tin lỗi nếu có\.<br>- **Khi không thể khởi tạo:** Hiển thị lý do từ chối đồng bộ\.|
|Quy tắc nghiệp vụ|MTAX\-BR\-001, MTAX\-BR\-003, MTAX\-BR\-004, MTAX\-BR\-005, MTAX\-BR\-006, MTAX\-BR\-007|
|Tiêu chí chấp nhận \(AC\)|**AC\-01:** Chọn Quý I, Năm 2026 → Từ ngày 01/01/2026, Đến ngày 31/03/2026; EU chỉnh được trong khoảng này\. <br>**AC\-02:** Chọn Quý = Năm nay → Năm là năm hiện tại và không đổi được\. <br>**AC\-03:** Đến ngày trước Từ ngày → không cho đồng bộ, báo lỗi\. <br>**AC\-04:** Tài khoản bật đồng bộ tờ khai, khoảng ngày hợp lệ → tạo tác vụ, hiển thị trạng thái xử lý rồi kết quả\. <br>**AC\-05:** Tài khoản tắt đồng bộ tờ khai hoặc đã đăng xuất → không cho đồng bộ\. <br>**AC\-06:** Khoảng ngày vượt giới hạn của MTAX\-BR\-004 → không cho đồng bộ\. <br>**AC\-07:** Đã có tác vụ đang chạy cùng tài khoản → không tạo tác vụ thứ hai\. <br>**AC\-08:** Mỗi lần đồng bộ \(thành công hoặc lỗi\) → có bản ghi lịch sử đủ các trường; không có màn hình lịch sử\. |

Màn hình Tờ khai thuế có hai tab: **Hồ sơ nộp tại Dịch vụ công** và **Hồ sơ nộp tại Thuế điện tử**\. Cổng đồng bộ được xác định theo tab đang mở\.

**Giao diện – điều khiển đồng bộ**

|Thành phần|Loại|Quy tắc|
|---|---|---|
|Quý|Danh sách chọn|Năm nay, Năm trước, Cả năm, Quý I, II, III, IV, Tháng 1…12|
|Năm|Ô nhập|Quý = Năm nay: mặc định năm hiện tại; Năm trước: năm hiện tại − 1; hai trường hợp này không cho đổi năm|
|Từ ngày<br>|Trường ngày|Tự tính ngày đầu của quý/tháng/năm đã chọn; cho phép chọn ngày khác trong khoảng đó|
|Đến ngày|Trường ngày|Tự tính ngày cuối của khoảng đã chọn; cho phép chọn ngày khác trong khoảng đó và phải sau hoặc bằng Từ ngày|
|Đồng bộ tờ khai|Nút|Kiểm tra và khởi tạo tác vụ đồng bộ|

### FR\-003 – Tra cứu \& khai thác tờ khai thuế \(MTAX\-UC\-003\)

|Thuộc tính|Mô tả chi tiết|
|---|---|
|Mã chức năng|MTAX\-FR\-003|
|Tên chức năng|Tra cứu \& khai thác tờ khai thuế|
|Mô tả ngắn|EU tra cứu hồ sơ nộp tại DVC và eTax đã đồng bộ, lọc theo tiêu chí riêng từng tab, xem chi tiết, xem thông báo CQT, tải XML, kết xuất Excel\.|
|Trigger|EU mở màn hình Tờ khai thuế và chọn tab Hồ sơ nộp tại Dịch vụ công hoặc Hồ sơ nộp tại Thuế điện tử|
|Vai trò / Quyền hạn|EU có quyền với đơn vị/MST được chọn|
|Pre\-conditions|EU đã đăng nhập; có ít nhất một đơn vị đã khai báo \(FR\-001\); dữ liệu đã được đồng bộ \(FR\-002\)|
|Luồng chính<br>|**Bước 1:** EU chọn tab hồ sơ \(Dịch vụ công/Thuế điện tử\)<br>**Bước 2:** EU chọn đơn vị và nhập các tiêu chí tìm kiếm\.<br>**Bước 3:** EU chọn Tìm kiếm\. <br>**Bước 4:** Hệ thống kiểm tra tính hợp lệ, áp dụng đồng thời các tiêu chí   <br>**Bước 5:** Hiển thị danh sách hồ sơ phù hợp, có phân trang và các cột tương ứng với tab đang mở\.|
|Luồng thay thế|**AF\-01 – Bỏ tìm kiếm:** EU chọn Bỏ tìm kiếm → Hệ thống xóa các điều kiện lọc đã nhập\.<br>**AF\-02 – Xem chi tiết tờ khai:** EU chọn tên/mã tờ khai → Hệ thống hiển thị thông tin chi tiết hồ sơ\.<br>**AF\-03 – Xem thông báo CQT:** EU chọn thông báo của hồ sơ → Hệ thống hiển thị danh sách thông báo theo mã giao dịch và cho phép tải XML từng thông báo\. Nếu không có thông báo, hiển thị "Không có thông báo"\.<br>**AF\-04 – Tải XML:** EU chọn một hoặc nhiều hồ sơ và chọn Tải XML → Hệ thống loại hồ sơ không tải được XML, thông báo số hồ sơ bị bỏ qua \(MTAX\-BR\-009\) và cung cấp XML của các hồ sơ hợp lệ\.<br>**AF\-05 – Kết xuất Excel:** EU chọn Kết xuất → Hệ thống tạo file Excel theo danh sách và điều kiện tra cứu hiện tại\. Giới hạn tối đa 10000 dòng với các cột: Mã giao dịch, Tên TTHC, Tờ khai/Phụ lục, Kỳ tính thuế, Loại tờ khai, Lần nộp, Lần bổ sung, Ngày nộp, Nơi nộp, Tiến trình giải quyết hồ sơ\.<br>**AF\-06 – Đồng bộ tờ khai:** EU chọn Đồng bộ tờ khai → Hệ thống chuyển sang chức năng FR\-002\.|
|Luồng ngoại lệ<br>|**EX\-01:** Từ ngày sau Đến ngày → báo lỗi, không tìm kiếm\. <br>**EX\-02:** không có hồ sơ phù hợp → hiển thị danh sách rỗng; không kết luận doanh nghiệp không có hồ sơ\. <br>**EX\-03:** chưa chọn hồ sơ khi chọn Tải XML → thông báo yêu cầu chọn hồ sơ\. <br>**EX\-04:** hồ sơ không tải được XML → loại khỏi tập tải, thông báo số bị bỏ qua; không còn hồ sơ hợp lệ thì không tạo file\. <br>**EX\-05:** tải thông báo hoặc XML gặp lỗi \(cổng chưa sẵn sàng, hết phiên\) → hiển thị lỗi theo nội dung phản hồi; thông báo chưa sẵn sàng được thử lại tự động có giới hạn \(5 lần, cách 5 giây\)\. |
|Post\-conditions|Danh sách hiển thị đúng điều kiện lọc; file XML/Excel được tạo khi EU yêu cầu|
|Phản hồi hệ thống|- **Tra cứu:** Hiển thị danh sách hồ sơ phù hợp với điều kiện tìm kiếm; nếu không có kết quả, hiển thị danh sách rỗng\.<br>- **Xem chi tiết/thông báo:** Hiển thị thông tin chi tiết tờ khai hoặc danh sách thông báo CQT tương ứng; nếu không có thông báo, hiển thị “Không có thông báo”\.<br>- **Tải XML/Kết xuất Excel:** Cung cấp file tải về khi xử lý thành công; thông báo số hồ sơ bị bỏ qua nếu có hồ sơ không tải được XML\.<br>- **Thất bại:** Hiển thị thông báo lỗi khi thao tác không thể thực hiện, kèm thông tin lỗi theo phản hồi của cổng thuế nếu có\.|
|Quy tắc nghiệp vụ|MTAX\-BR\-001, MTAX\-BR\-002, MTAX\-BR\-008, MTAX\-BR\-009, MTAX\-BR\-010, MTAX\-BR\-011|
|Tiêu chí chấp nhận \(AC\)|**AC\-01:** Mở tab DVC → bộ lọc có Thủ tục hành chính; danh sách có cột Tên TTHC, Hồ sơ đính kèm\. <br>**AC\-02:** Mở tab eTax → bộ lọc không có Thủ tục hành chính; danh sách có cột Tiến trình giải quyết hồ sơ; không có Tên TTHC, Hồ sơ đính kèm\. <br>**AC\-03:** Lọc Trạng thái = Đã chấp nhận → chỉ hồ sơ có trạng thái chuẩn hóa là Đã chấp nhận, gồm mọi trạng thái gốc ánh xạ về mức này\.  <br>**AC\-04:** Nhập mã giao dịch → danh sách chỉ gồm hồ sơ có mã giao dịch đó\. <br>**AC\-05:** Chọn một hồ sơ có XML, chọn Tải XML → tải được file XML nguyên vẹn như cổng cung cấp\. <br>**AC\-06:** Chọn nhiều hồ sơ, một số không tải được XML → chỉ tải hồ sơ hợp lệ; thông báo số hồ sơ bị bỏ qua\. <br>**AC\-07:** Chọn Kết xuất sau khi lọc → file Excel chứa danh sách theo điều kiện hiện tại\. <br>**AC\-08:** Mở thông báo của hồ sơ → hiển thị danh sách thông báo theo mã giao dịch; hồ sơ không có thông báo hiển thị "Không có thông báo"\. <br>**AC\-09:** Chọn Bỏ tìm kiếm → điều kiện lọc được xóa\.|

Hai tab dùng chung nhóm thao tác nhưng **khác bộ lọc và cấu trúc cột**; không gộp thành một bộ trường\.

**Giao diện – bộ lọc**

|STT|Thành phần|Loại|Tab DVC|Tab eTax|Quy tắc|
|---|---|---|---|---|---|
|1|Chọn đơn vị|Danh sách chọn|Có|Có|Đơn vị cần tra cứu; có bắt buộc, mặc định là đơn vị đầu tiên trong danh sách\.|
|2|Chọn tờ khai|Danh sách chọn|Có|Có|Lọc theo loại/tên tờ khai|
|3|Loại tờ khai|Danh sách chọn|Có|Có|Chính thức/ Bổ sung|
|4|Thủ tục hành chính|Danh sách chọn|Có|Không|Lọc theo thủ tục hành chính|
|5|Ngày nộp \(quý/tháng\)|Danh sách chọn|Có|Có|Năm nay, Năm trước, Cả năm, Quý I–IV, Tháng 1–12|
|6|Năm|Ô nhập|Có|Có|Quý = Năm nay: mặc định năm hiện tại; Năm trước: năm hiện tại − 1; hai trường hợp này không cho đổi năm|
|7|Từ ngày|Trường ngày|Có|Có|Tự tính theo quý/năm; chọn ngày khác trong khoảng|
|8|Đến ngày|Trường ngày|Có|Có|Tự tính theo quý/năm; chọn ngày khác trong khoảng, sau hoặc bằng Từ ngày|
|9|Kỳ tính thuế|Ô nhập|Có|Có|Nhập 2026 \(năm\), 05/2026 \(tháng/năm\) hoặc Q1/2026 \(quý/năm\)|
|10|Trạng thái|Danh sách chọn|Có|Có|Chờ tiếp nhận, Đã tiếp nhận, Đã chấp nhận, Không chấp nhận\.|
|11|Mã giao dịch|Ô nhập|Có|Có|Nhập mã giao dịch cần tìm|
|12|Tìm kiếm|Nút|Có|Có|Tìm theo điều kiện đã nhập|
|13|Bỏ tìm kiếm|Nút|Có|Có|Xóa các điều kiện tìm kiếm|
|14|Kết xuất|Nút|Có|Có|Kết xuất danh sách ra Excel|
|15|Đồng bộ tờ khai|Nút|Có|Có|Chuyển sang FR\-002|
|16|Tải XML|Nút|Có|Có|Tải XML của hồ sơ được chọn|

**Giao diện – cột danh sách**

|Tab DVC|Tab eTax|Mô tả|
|---|---|---|
|STT|STT|Số thứ tự hồ sơ|
|Mã giao dịch|Mã giao dịch|Mã định danh giao dịch của hồ sơ|
|Tên TTHC|\(không có\)|Tên thủ tục hành chính|
|Tờ khai|Tờ khai/phụ lục|Tên/mã tờ khai, cho phép truy cập thông tin tờ khai|
|Kỳ tính thuế|Kỳ tính thuế|Kỳ tính thuế của hồ sơ|
|Loại tờ khai|Loại tờ khai|Phân loại hồ sơ tờ khai|
|Lần nộp bổ sung|Lần nộp bổ sung|Thông tin lần nộp bổ sung|
|Lần nộp|Lần nộp|Số lần gửi tờ khai|
|Cơ quan thuế tiếp nhận|Nơi nộp|Tên cơ quan thuế trực tiếp nhận và quản lý hồ sơ|
|Ngày nộp|Ngày nộp|Thời điểm \(ngày, giờ\) NNT ký số và gửi thành công lên cổng|
|Trạng thái|Tiến trình giải quyết hồ sơ|Tiến độ xử lý hiện tại|
|Thông báo|Thông báo|Văn bản phản hồi điện tử của CQT sau mỗi bước kiểm tra hồ sơ|
|Hồ sơ đính kèm|\(không có\)|Tệp đính kèm tờ khai chính hoặc thông báo phản hồi \(XML, PDF, Excel, Word\.\.\.\)|



### FR\-004 – Đồng bộ giấy nộp tiền \(MTAX\-UC\-004\)

|Thuộc tính|Mô tả chi tiết|
|---|---|
|Mã chức năng|MTAX\-FR\-004|
|Tên chức năng|Đồng bộ giấy nộp tiền|
|Mô tả ngắn|EU chủ động chọn đơn vị và khoảng thời gian để đồng bộ GNT về mSMI; hệ thống xử lý, hiển thị trạng thái và kết quả; BE ghi lịch sử|
|Trigger|EU chọn nút **Đồng bộ ngay** ở màn hình Giấy nộp tiền|
|Vai trò / Quyền hạn|EU có quyền với tài khoản/MST được chọn |
|Pre\-conditions|Tài khoản tồn tại, chưa đăng xuất và đã bật đồng bộ giấy nộp tiền|
|Luồng chính<br>|**Bước 1:** EU chọn đơn vị cần đồng bộ\.<br>**Bước 2:**  EU chọn Đồng bộ GNT\. <br>**Bước 3:** Hệ thống hiển thị bộ chọn thời gian\. <br>**Bước 4:** EU chọn thời gian đồng bộ: quý, năm, từ ngày, đến ngày và ấn đồng bộ\. <br>**Bước 5:** Hệ thống kiểm tra: đã chọn đơn vị; tài khoản đủ điều kiện; khoảng ngày hợp lệ theo MTAX\-BR\-004\. <br>**Bước 6:** Hệ thống tạo tác vụ và tiến hành đồng bộ\.  <br>**Bước 7:** Khi tác vụ kết thúc, hệ thống hiển thị kết quả và thông tin lỗi \(nếu có\), ghi lịch sử đồng bộ\. <br>**Bước 8:** EU xem dữ liệu mới tại FR\-005\.|
|Luồng ngoại lệ|**EX\-01:** Từ ngày sau Đến ngày → báo lỗi, không khởi tạo\.  <br>**EX\-02:** tài khoản chưa bật đồng bộ GNT hoặc đã đăng xuất → chặn, báo rõ lý do\. <br>**EX\-03:** đã có tác vụ đồng bộ GNT đang chạy cho tài khoản → chặn, không tạo tác vụ mới\. <br>**EX\-04:** cổng thuế lỗi, hết phiên hoặc không đăng nhập được → tác vụ kết thúc lỗi, hiển thị thông tin lỗi, ghi lịch sử\. <br>**EX\-05:** một phần dữ liệu thành công, một phần lỗi → lưu dữ liệu thành công, thông báo số lượng thành công, thất bại\.|
|Luồng thay thế|**AF\-01:** EU đóng cửa sổ khi tác vụ đang chạy → tác vụ không bị hủy\.|
|Post\-conditions|Dữ liệu GNT trong khoảng thời gian đã chọn được cập nhật; lịch sử đồng bộ được ghi ở BE|
|Phản hồi hệ thống|- **Khi khởi tạo:** Thông báo đã tiếp nhận yêu cầu đồng bộ và hiển thị trạng thái đang xử lý\.<br>- **Khi hoàn tất:** Hiển thị kết quả đồng bộ, bao gồm số lượng GNT thành công/thất bại và thông tin lỗi nếu có\.<br>- **Khi không thể khởi tạo:** Hiển thị lý do từ chối đồng bộ\.|
|Quy tắc nghiệp vụ|MTAX\-BR\-001, MTAX\-BR\-003, MTAX\-BR\-004, MTAX\-BR\-005, MTAX\-BR\-006, MTAX\-BR\-007|
|Tiêu chí chấp nhận \(AC\)|**AC\-01:** Chọn Quý I, Năm 2026 → Từ ngày 01/01/2026, Đến ngày 31/03/2026; EU chỉnh được trong khoảng này\. <br>**AC\-02:** Chọn Quý = Năm nay → Năm là năm hiện tại và không đổi được\. <br>**AC\-03:** Đến ngày trước Từ ngày → không cho đồng bộ, báo lỗi\. <br>**AC\-04:** Tài khoản bật đồng bộ GNT, khoảng ngày hợp lệ → tạo tác vụ, hiển thị trạng thái xử lý rồi kết quả\. <br>**AC\-05:** Tài khoản tắt đồng bộ GNT hoặc đã đăng xuất → không cho đồng bộ\. <br>**AC\-06:** Khoảng ngày vượt giới hạn của MTAX\-BR\-004 → không cho đồng bộ\. <br>**AC\-07:** Đã có tác vụ đang chạy cùng tài khoản → không tạo tác vụ thứ hai\. <br>**AC\-08:** Mỗi lần đồng bộ \(thành công hoặc lỗi\) → có bản ghi lịch sử đủ các trường; không có màn hình lịch sử\. |

**Giao diện – điều khiển đồng bộ**

|Thành phần|Loại|Quy tắc|
|---|---|---|
|Quý|Danh sách chọn|Năm nay, Năm trước, Cả năm, Quý I, II, III, IV, Tháng 1…12|
|Năm|Ô nhập|Quý = Năm nay: mặc định năm hiện tại; Năm trước: năm hiện tại − 1; hai trường hợp này không cho đổi năm|
|Từ ngày|Trường ngày|Tự tính ngày đầu của quý/tháng/năm đã chọn; cho phép chọn ngày khác trong khoảng đó|
|Đến ngày|Trường ngày<br>|Tự tính ngày cuối của khoảng đã chọn; cho phép chọn ngày khác trong khoảng đó và phải sau hoặc bằng Từ ngày|
|Đồng bộ GNT|Nút|Kiểm tra và khởi tạo tác vụ đồng bộ|

### FR\-005 – Tra cứu \& khai thác giấy nộp tiền \(MTAX\-UC\-005\)

|Thuộc tính|Mô tả chi tiết|
|---|---|
|Mã chức năng|MTAX\-FR\-005|
|Tên chức năng|Tra cứu \& khai thác giấy nộp tiền|
|Mô tả ngắn|EU tra cứu GNT đã đồng bộ theo chứng từ, giao dịch, ngày lập, ngày nộp thuế, trạng thái, loại tiền; xem chi tiết; tải XML; kết xuất Excel|
|Trigger|EU mở màn hình Giấy nộp tiền|
|Vai trò / Quyền hạn|EU có quyền với đơn vị/MST được chọn \(MTAX\-BR\-002\)|
|Pre\-conditions|EU đã đăng nhập; đơn vị đã khai báo \(FR\-001\); dữ liệu GNT đã đồng bộ \(FR\-004\)|
|**Luồng chính**|**Bước 1:** EU chọn đơn vị và nhập các tiêu chí tìm kiếm\.<br>**Bước 2:** EU chọn Tìm kiếm\. <br>**Bước 3:** Hệ thống kiểm tra tính hợp lệ, áp dụng đồng thời các tiêu chí   <br>**Bước 4:** Hiển thị danh sách hồ sơ phù hợp, có phân trang và các cột tương ứng với tab đang mở\.|
|**Luồng thay thế**|**AF\-01 – Bỏ tìm kiếm:** EU chọn Bỏ tìm kiếm → Hệ thống xóa các điều kiện lọc đã nhập\.<br>**AF\-02 – Xem chi tiết:** EU chọn GNT → Hệ thống hiển thị thông tin chi tiết GNT\.<br>**AF\-03 – Tải XML:** EU chọn một hoặc nhiều GNT và chọn Tải XML → Hệ thống loại GNT không tải được XML, thông báo số GNT bị bỏ qua \(MTAX\-BR\-009\) và cung cấp XML của các GNT hợp lệ\.<br>**AF\-04 – Kết xuất Excel:** EU chọn Kết xuất → Hệ thống tạo file Excel theo danh sách và điều kiện tra cứu hiện tại\. Giới hạn tối đa 10000 dòng với các cột tương ứng các cột đang hiển thị trong danh sách\.<br>**AF\-05 – Đồng bộ tờ khai:** EU chọn Đồng bộ tờ khai → Hệ thống chuyển sang chức năng FR\-004\.|
|Luồng ngoại lệ<br>|**EX\-01:** Từ ngày sau Đến ngày → báo lỗi, không tìm kiếm\. <br>**EX\-02:** không có GNT phù hợp → hiển thị danh sách rỗng; không kết luận doanh nghiệp không có GNT\. <br>**EX\-03:** Chưa chọn GNT khi chọn Tải XML → thông báo yêu cầu chọn GNT\. <br>**EX\-04:** GNT không tải được XML → loại khỏi tập tải, thông báo số bị bỏ qua; không còn GNT hợp lệ thì không tạo file\. |
|Post\-conditions|Danh sách hiển thị đúng điều kiện lọc; file XML/Excel được tạo khi EU yêu cầu|
|Phản hồi hệ thống|- **Tra cứu:** Hiển thị danh sách GNT phù hợp với điều kiện tìm kiếm; nếu không có kết quả, hiển thị danh sách rỗng\.<br>- **Xem chi tiết:** Hiển thị thông tin chi tiết GNT được chọn\.<br>- **Tải XML/Kết xuất Excel:** Cung cấp file tải về khi xử lý thành công; thông báo số GNT bị bỏ qua nếu có bản ghi không tải được XML\.<br>- **Thất bại:** Hiển thị thông báo lỗi khi thao tác không thể thực hiện\.|
|Quy tắc nghiệp vụ|MTAX\-BR\-001, MTAX\-BR\-002, MTAX\-BR\-010, MTAX\-BR\-011, MTAX\-BR\-012|
|Tiêu chí chấp nhận \(AC\)<br>|**AC\-01:** Lọc theo Số giấy nộp tiền hoặc Mã giao dịch → danh sách chỉ gồm GNT khớp\. <br>**AC\-02:** Lọc theo Ngày lập và Ngày nộp tiền thuế cùng lúc → chỉ GNT thỏa cả hai điều kiện\. <br>**AC\-03:** Danh sách kết quả → hiển thị đủ 12 cột ở bảng cột danh sách; trạng thái hiển thị nguyên văn theo cổng\. <br>**AC\-04:** Chọn nhiều GNT, tải XML hàng loạt → cung cấp XML của các bản ghi được chọn\. <br>**AC\-05:** Chọn Kết xuất sau khi lọc → file Excel chứa danh sách GNT theo điều kiện hiện tại\. <br>**AC\-06:** Chọn Bỏ tìm kiếm → điều kiện lọc được xóa\.|

**Giao diện – bộ lọc**

|STT|Thành phần|Loại|Quy tắc|
|---|---|---|---|
|1|Chọn đơn vị|Danh sách chọn|Đơn vị cần tra cứu|
|2|Số chứng từ ngân hàng|Ô nhập|Số chứng từ ngân hàng cần tìm|
|3|Số giấy nộp tiền|Ô nhập|Số giấy nộp tiền cần tìm|
|4|Mã giao dịch|Ô nhập|Mã giao dịch cần tìm|
|5|Loại tiền tệ|Danh sách chọn|Loại tiền tệ cần tra cứu|
|6|Ngày lập giấy nộp tiền|Danh sách chọn|Năm nay, Năm trước, Cả năm, Quý I–IV, Tháng 1–12|
|7|Năm \(ngày lập\)|Ô nhập|Quý = Năm nay: mặc định năm hiện tại; Năm trước: năm hiện tại − 1; hai trường hợp này không cho đổi năm|
|8|Từ ngày \(ngày lập\)|Trường ngày|Tự tính theo quý/năm; chọn ngày khác trong khoảng|
|9|Đến ngày \(ngày lập\)|Trường ngày|Tự tính theo quý/năm; chọn ngày khác trong khoảng, sau hoặc bằng Từ ngày|
|10|Trạng thái|Danh sách chọn|Lọc theo trạng thái GNT; |
|11|Ngày nộp tiền thuế|Danh sách chọn|Năm nay, Năm trước, Cả năm, Quý I–IV, Tháng 1–12|
|12|Năm \(ngày nộp thuế\)|Ô nhập|Quý = Năm nay: mặc định năm hiện tại; Năm trước: năm hiện tại − 1; hai trường hợp này không cho đổi năm|
|13|Từ ngày \(ngày nộp thuế\)|Trường ngày|Tự tính theo quý/năm; chọn ngày khác trong khoảng|
|14|Đến ngày \(ngày nộp thuế\)|Trường ngày|Tự tính theo quý/năm; chọn ngày khác trong khoảng, sau hoặc bằng Từ ngày|
|15|Tìm kiếm|Nút|Tìm theo điều kiện đã nhập|
|16|Bỏ tìm kiếm|Nút|Xóa các điều kiện tìm kiếm|
|17|Kết xuất|Nút|Kết xuất danh sách GNT ra Excel|
|18|Đồng bộ ngay|Nút|Chuyển sang FR\-004|

**Giao diện – cột danh sách**

|STT|Cột|Mô tả|
|---|---|---|
|1|STT|Số thứ tự bản ghi|
|2|Ngày lập Giấy nộp tiền|Ngày lập GNT|
|3|Ngày gửi Giấy nộp tiền|Ngày gửi GNT|
|4|Ngày nộp thuế|Ngày thực tế nộp thuế|
|5|Trạng thái|Trạng thái xử lý GNT, hiển thị nguyên văn theo cổng \(MTAX\-BR\-010\)|
|6|Mã giao dịch|Mã giao dịch của GNT|
|7|Số giấy nộp tiền|Số định danh GNT|
|8|Số tiền|Số tiền trên GNT|
|9|Loại tiền|Loại tiền tệ|
|10|Số chứng từ|Mã số định danh riêng của chứng từ giao dịch|
|11|Số tài khoản|Số tài khoản ngân hàng \(hoặc tài khoản Kho bạc Nhà nước\) của bên nộp tiền|
|12|Tại ngân hàng|Tên ngân hàng \(hoặc Kho bạc Nhà nước/chi nhánh\) nơi thực hiện giao dịch nộp tiền\.|

## 3\. Yêu cầu phi chức năng

|Mã NFR|Nhóm chất lượng|Yêu cầu|FR áp dụng|
|---|---|---|---|
|NFR\-01|Bảo mật|Mật khẩu cổng thuế lưu mã hóa; BE kiểm tra quyền theo tài khoản/MST cho mọi chức năng \(MTAX\-BR\-002\)|FR\-001…005|
|NFR\-02|Cô lập|Phiên và hàng đợi của MTAX độc lập với luồng hóa đơn; sự cố phía cổng thuế không ảnh hưởng đồng bộ hóa đơn \(MTAX\-BR\-001\)|FR\-001…004|
|NFR\-03|Độ tin cậy|Mỗi lần đồng bộ có kết quả rõ \(thành công/lỗi\); không chạy đồng thời hai tác vụ cùng loại cho cùng tài khoản \(MTAX\-BR\-005, MTAX\-BR\-009\)|FR\-002…005|
|NFR\-04|Tính toàn vẹn|XML tải về là bản nguyên vẹn của cổng; trạng thái gốc luôn được lưu cùng trạng thái chuẩn hóa \(MTAX\-BR\-007, MTAX\-BR\-009\)|FR\-003, FR\-005|
|NFR\-05|Giám sát|BE ghi lịch sử mỗi lần đồng bộ để tra soát \(MTAX\-BR\-006\)|FR\-002, FR\-004|



