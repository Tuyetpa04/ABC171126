# FS\-INVOIC v0\.2

# FS\-INVOIC 

**FUNCTIONAL SPEC \(FS\) – Phân hệ Quản lý Hóa đơn \(INVOIC\) – mSMI v2\.0**

|XEM XÉT VÀ PHÊ DUYỆT|Tên và chức vụ|
|---|---|
|Tạo bởi|BA|
|Xét duyệt bởi||

## Lịch sử thay đổi

|Phiên bản|Ngày|Mô tả thay đổi|Người thực hiện|Trạng thái|
|---|---|---|---|---|
|v0\.1|20/11/2026|Dựng FS INVOIC từ BRD INVOIC|BA|Draft|
|v0\.2|10/12/2026|- Cập nhật 9 mẫu số ký hiệu theo TT91/2026<br>- Quy định hiển thị màu sắc theo RISK\.<br>- Thêm chức năng xem nhanh 04/SS và hóa đơn liên quan\.<br>- Đồng bộ dữ liệu gọi qua SYNC|BA|Draft|

# 1\. Tổng quan

## 1\.1\. Mục đích

Tài liệu đặc tả cách phân hệ INVOIC của mSMI v2 hành xử đáp ứng các yêu cầu trong BRD INVOIC\. Dùng cho phát triển và kiểm thử\.

## 1\.2\. Phạm vi

Bao gồm 13 chức năng:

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

- INVOIC\-FR\-012 Xem thông tin liên quan của hóa đơn

- INVOIC\-FR\-013 Đồng bộ hóa đơn ngay

## 1\.3\. Tài liệu tham chiếu

|Tài liệu|Ghi chú|
|---|---|
|BRD – Phân hệ INVOIC v0\.2|Yêu cầu nghiệp vụ|
|BRD/FS\-SYNC v0\.1|Điều phối đồng bộ, job, API trạng thái, event|
|BRD/FS\-TAXACC|Phiên CQT, cấu hình luồng, ngày bắt đầu|
|HDSD mSMI v1, mục 6|Hiện trạng giao diện/thao tác v1|
|DOC\-v2\.0 INVOIC \(DOC\-04 → DOC\-07\)|Quy tắc, AC sơ bộ|

## 1\.4\. Các từ viết tắt và thuật ngữ

|Viết tắt|Ý nghĩa|
|---|---|
|FS / BRD / UC / FR / NFR / AC|Tài liệu đặc tả chức năng / yêu cầu nghiệp vụ / Use Case / yêu cầu chức năng / yêu cầu phi chức năng / tiêu chí chấp nhận|
|EU|Người dùng cuối|
|MST / CQT|Mã số thuế / Cơ quan Thuế|
|XML / PDF / ZIP / HTML|Định dạng tệp|
|CAPTCHA|Phép thử phân biệt người dùng và máy tính|
|SYNC|Module điều phối đồng bộ dữ liệu từ CQT|
|Job|Lượt thực thi đồng bộ trên SYNC, có mã tham chiếu|
|Flow<br>|Luồng đồng bộ: bán ra, mua vào, bán ra MTT, mua vào MTT|
|Pha|Danh sách/tiêu đề, chi tiết dòng hàng, XML|
|Chờ phiên|Trạng thái job khi phiên CQT hết hạn|

# 2\. Yêu cầu chức năng

**Vai trò chung:** EU \(kế toán viên, kế toán trưởng, đại lý\) đã đăng nhập\. Người dùng chỉ được xem và thao tác trên hóa đơn thuộc các tài khoản thuế được quyền quản lý; nhân viên chỉ truy cập tài khoản thuế do admin phân quyền \(INVOIC\-BR\-004\)\.

**Xử lý lỗi chung \(INVOIC\-BR\-020\), áp dụng cho mọi FR:**

- Lỗi HTTP 401 \(phiên mSMI hết hạn\) → chuyển về màn hình đăng nhập mSMI\.

- Job SYNC ở trạng thái **Chờ phiên** \(phiên CQT hết hạn\) → hiển thị hướng dẫn và mở form *Đăng nhập tài khoản CQT* của TAXACC; áp dụng cho mọi thao tác cần đồng bộ \(xem, in, tải, đồng bộ ngay\), không chỉ tải XML\. Sau khi đăng nhập lại, EU thực hiện lại thao tác\.

- Không gọi được API SYNC \(mất kết nối, timeout phía mSMI\) → thông báo lỗi chung\.

- Lỗi phát sinh trong job → hiển thị nhóm lỗi và nguyên nhân do SYNC trả về \(SYNC\-BR\-024\); INVOIC không tự suy ra nguyên nhân phía CQT\.

## INVOIC\-FR\-001: Tra cứu \& lọc danh sách hóa đơn

|Thuộc tính|Mô tả chi tiết|
|---|---|
|**Mã chức năng**|INVOIC\-FR\-001 \(UC\-001\)|
|**Tên chức năng**|Tra cứu \& lọc danh sách hóa đơn|
|**Mô tả ngắn**|Hiển thị danh sách hóa đơn đã đồng bộ theo chiều \(bán ra/mua vào\), tài khoản thuế; lọc kết hợp nhiều tiêu chí; phân trang, cấu hình cột hiển thị\.|
|**Trigger**|EU chọn Quản lý hóa đơn → Hóa đơn bán ra hoặc Hóa đơn mua vào\.|
|**Pre\-conditions**|1\. EU đã đăng nhập và có quyền truy cập phân hệ hóa đơn\.<br>2\. EU có ít nhất một tài khoản thuế để chọn\.|
|**Luồng chính**|**B1:** EU truy cập Quản lý hóa đơn\.<br>**B2:** EU chọn Hóa đơn bán ra hoặc Hóa đơn mua vào\.<br>**B3:** EU chọn tài khoản thuế đang quản lý\.<br>**B4:** Hệ thống hiển thị danh sách hóa đơn thường đã đồng bộ của tài khoản đó \(mặc định\)\.<br>**B5:** EU chọn loại Máy tính tiền để chuyển sang luồng hóa đơn máy tính tiền cùng chiều\.<br>**B6:** EU nhấn **Thêm điều kiện** để hiển thêm các điều kiện tìm kiếm\.<br>**B7:** EU chọn/kết hợp các điều kiện \(xem Đặc tả giao diện\)\.<br>**B8:** EU nhấn **Tìm kiếm**\.<br>**B9:** Hệ thống kiểm tra điều kiện, hiển thị bảng kết quả phân trang kèm tổng số bản ghi\.|
|**Luồng thay thế**|**AF\-01:** EU nhấn Bỏ tìm kiếm → xóa toàn bộ điều kiện, quay về danh sách mặc định\.<br>**AF\-02:** EU sắp xếp theo cột và đổi số dòng mỗi trang\.<br>**AF\-03 – Lọc "Chưa gán nhãn":** EU chọn điều kiện đặc biệt *Chưa gán nhãn* tại trường Nhãn hóa đơn → chỉ trả về hóa đơn chưa có nhãn nào\.<br>**AF\-04 – Cấu hình cột hiển thị:** EU nhấn nút cấu hình → chỉnh tên cột, độ rộng, ẩn/hiện, thứ tự \(kéo thả\) → Lưu hoặc Đặt lại về mặc định\. Cấu hình lưu ở trình duyệt, không đồng bộ giữa thiết bị\.<br>**AF\-05 – Đồng bộ hóa đơn ngay:** EU nhấn Đồng bộ hóa đơn ngay → FR\-013\.|
|**Luồng ngoại lệ**|**EX\-01 – Không có dữ liệu:** danh sách trống kèm thông báo không tìm thấy dữ liệu phù hợp\.<br>**EX\-02 – Khoảng thời gian sai:** Từ ngày \> Đến ngày → cảnh báo, không truy vấn\.<br>**EX\-03 – Số hóa đơn quá dài:** nhập quá 8 ký tự → cảnh báo, không truy vấn\.<br>**EX\-04 – MST sai định dạng:** MST người bán/người mua không qua kiểm tra định dạng → cảnh báo, không truy vấn\.|
|**Post\-conditions**|Danh sách theo bộ lọc được hiển thị; trạng thái bộ lọc được giữ nguyên khi EU thực hiện các chức năng khác rồi quay lại\.|
|**Phản hồi hệ thống**|Bảng danh sách \+ phân trang \+ tổng số bản ghi, hoặc thông báo không có dữ liệu / lỗi nhập liệu\.|
|**Quy tắc nghiệp vụ**|**INVOIC\-BR\-002:** Phân luồng hóa đơn theo trường `type` do SYNC cung cấp; INVOIC không tự nhận diện MTT hoặc gán `type`\.<br>**INVOIC\-BR\-003:** Phạm vi dữ liệu theo quyền truy cập tài khoản thuế\.<br>**INVOIC\-BR\-004:** Điều kiện lọc hợp lệ:<br>- \(a\) Từ ngày không lớn hơn Đến ngày\.<br>- \(b\) Số hóa đơn không quá 8 ký tự\.<br>- \(c\) MST người bán/người mua, nếu nhập, phải đúng định dạng\.<br>- \(d\) Điều kiện trống = lấy tất cả\.<br>- \(e\) Lọc hợp lệ làm mới lựa chọn dòng và tổng tiền đã tính trước đó\.<br>- \(f\) "Chưa gán nhãn" là điều kiện lọc đặc biệt\.<br>- \(g\) Hóa đơn đã ẩn cảnh báo được lọc theo kết quả "Hợp lệ"\.<br>- Vi phạm \(a\)–\(c\) thì không truy vấn\.<br>**Yêu cầu chức năng cấu hình cột:** Cho phép đổi tên, thay đổi độ rộng, ẩn/hiện và sắp xếp thứ tự cột; lưu cấu hình trên trình duyệt và không đồng bộ giữa các thiết bị.<br>**Yêu cầu hiển thị:** Hiển thị trạng thái hóa đơn, nội dung cảnh báo và kết quả kiểm tra theo danh mục, nội dung và quy ước màu được quy định trong BRD và do module sở hữu kết quả cung cấp.<br>**AC\-02:** Chọn Máy tính tiền → chỉ hiển thị hóa đơn máy tính tiền cùng chiều\.<br>**AC\-03:** Kết hợp nhiều điều kiện → mọi dòng trả về thỏa tất cả điều kiện\.<br>**AC\-04:** Từ ngày \> Đến ngày, hoặc Số hóa đơn \> 8 ký tự, hoặc MST sai định dạng → báo lỗi, không truy vấn\.<br>**AC\-05:** Không có kết quả → danh sách trống \+ thông báo\.<br>**AC\-06:** Lọc hợp lệ → các dòng đã chọn và tổng tiền trước đó bị làm mới\.<br>**AC\-07:** Lọc *Chưa gán nhãn* → chỉ trả về hóa đơn không có nhãn\.<br>**AC\-08:** Nhân viên chỉ chọn được tài khoản thuế được phân quyền\.<br>**AC\-09:** Đổi tên/độ rộng/ẩn cột/thứ tự cột → bảng hiển thị đúng sau khi Lưu; Đặt lại → về mặc định; tải lại trên thiết bị khác thì không giữ cấu hình\.<br>**AC\-10:** Quay lại danh sách từ màn chi tiết/thao tác → bộ lọc và trang hiện tại được giữ nguyên\.<br>**AC\-11:** Nút Đồng bộ hóa đơn ngay hiển thị trên danh sách và mở hộp thoại FR\-013\.|

#### Đặc tả giao diện – Bộ lọc

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=NzQzNmQxZTAzODk4NzJiYzM3NDYwMzkzMGJlMzZmYjRfNzVkZDA4MzRiMTAwZTBlMjljYTUyODc1ZTYyMDA2YzhfSUQ6NzcxNzkwNzA2NTQ5ODI0MjgyMF8xNzk3ODkyNzQ1OjE3OTc5NzkxNDVfVjM)



|Tên trường|Mô tả|Kiểu dữ liệu|Độ dài|Bắt buộc|Giá trị hợp lệ|
|---|---|---|---|---|---|
|Tài khoản thuế|MST đang quản lý|Dropdown|–|X|Chỉ các MST được phân quyền|
|Loại hóa đơn<br>|Thường / Máy tính tiền\. Mặc định là Thường\.|Dropdown|–|X|Thường; Máy tính tiền|
|MST người mua/bán|Nhập MST<br>|Textbox<br>|14||10 số: MST doanh nghiệp; 10 số \- 3 số: MST chi nhánh; 9 hoặc 12 số: CCCD của hộ kinh doanh|
|Tên người mua/bán|Nhập tên<br>|Textbox|100||Theo dữ liệu hóa đơn|
|Trạng thái hóa đơn|Chọn một|Dropdown|–||Tất cả; Hóa đơn mới; thay thế; điều chỉnh; đã bị thay thế; đã bị điều chỉnh; đã bị hủy|
|Ngày lập hóa đơn|Chọn nhanh hoặc Từ ngày – Đến ngày<br>|Mốc có sẵn: Dropdown\.<br>Từ ngày/ Đến ngày: Datepicker <br>|–||Từ ≤ Đến; mốc có sẵn: Hôm nay; Tuần này/trước; Tháng này/trước; Quý này/trước; Năm này/trước; 6 tháng đầu/cuối năm; Tháng 1 đến Tháng 12; Quý I đến IV|
|Ngày ký hóa đơn|Chọn nhanh hoặc Từ ngày – Đến ngày|Mốc có sẵn: Dropdown\.<br>Từ ngày/ Đến ngày: Datepicker |–<br>||Như Ngày lập<br>|
|Trạng thái kê khai|Chọn một|Dropdown|–||Tất cả; Đã kê khai; Chưa kê khai|
|Kết quả Tổng cục Thuế|Chọn một|Dropdown|–||Tất cả; TCT đã nhận; Đang kiểm tra điều kiện cấp mã; CQT từ chối theo từng lần phát sinh; Đủ điều kiện cấp mã; Không đủ điều kiện cấp mã; Đã cấp mã; TCT đã nhận không mã; Đã kiểm tra định kỳ hóa đơn không mã; TCT đã nhận hóa đơn có mã khởi tạo từ máy tính tiền|
|Ký hiệu mẫu số hóa đơn|Chọn một|Dropdown|–||1 HĐĐT GTGT; 2 hóa đơn bán hàng; 3 hóa đơn bán tài sản công; 4 hóa đơn bán hàng dự trữ quốc gia; 5 Các loại hóa đơn điện tử khác \(tem, vé, thẻ, phiếu thu điện tử\.\.\.\); 6 phiếu xuất kho kiêm vận chuyển nội bộ; 6 phiếu xuất kho gửi bán hàng đại lý \(hai mục riêng, phân biệt bằng tên\); 7 Hóa đơn thương mại điện tử; 8 Hóa đơn giá trị gia tăng tích hợp biên lai thu thuế, phí, lệ phí; 9 Hóa đơn bán hàng tích hợp biên lai thu thuế, phí, lệ phí|
|Số hóa đơn||Textbox|8||Số|
|Ký hiệu hóa đơn||Textbox|6||Chữ và số|
|Kết quả kiểm tra|Chọn một|Dropdown|–||Tất cả; Cảnh báo; Hợp lệ|
|Nhãn hóa đơn|Chọn nhiều<br>|Multi\-select|–||Theo danh mục nhãn; Chưa gán nhãn|

**Cột hiển thị mặc định:** Ngày kê khai, Ký hiệu, Số hóa đơn, Ngày lập, Ngày ký, Thông tin người bán/mua, Tổng tiền chưa thuế, Tổng tiền thuế, Tổng tiền thanh toán, Tiền tệ, Kết quả kiểm tra, Cảnh báo, Kết quả đồng bộ, Ghi chú, Nhãn, Chức năng\.

#### Đặc tả giao diện – Danh sách

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=ZDc5YTJlNjEyMTlmMTg2MWFkNWU2NzZmMmY0ZThiZmJfYWZmYzEyMjViMTgwNDFjNzFhM2RhYzdkYmYwZDUxNGZfSUQ6NzcxNzkwNzk4MTM1ODEwODQyNl8xNzk3ODkyNzQ1OjE3OTc5NzkxNDVfVjM)

|STT|Cột|Nội dung|
|---|---|---|
|1|STT|Số thứ tự dòng|
|2|Ngày kê khai|Ngày kê khai của hóa đơn\. |
|3|Ký hiệu|Ký hiệu hóa đơn|
|4|Số hóa đơn|Số hóa đơn\. Dưới số là một nhãn trạng thái CQT, lấy trong 6 trạng thái của Trạng thái hóa đơn|
|5|Ngày lập|Ngày lập|
|6|Ngày ký|Ngày ký|
|7|Thông tin người bán hoặc người mua|Mua vào: MST và tên người bán\. Bán ra: MST và tên người mua|
|8–11|Tổng tiền chưa thuế; Tổng tiền thuế; Tổng tiền thanh toán; Tiền tệ|Giá trị tương ứng|
|12|KQ kiểm tra|Hợp lệ hoặc Cảnh báo \(do RISK tạo\)|
|13|Cảnh báo|Nội dung cảnh báo chi tiết của hóa đơn|
|14|KQ đồng bộ|Chỉ hiển thị những mục đã có dữ liệu sau đồng bộ do SYNC ghi: PDF gốc, chi tiết hóa đơn, XML\. Không điều hướng|
|15|Ghi chú|Ghi chú trên hóa đơn|
|16|Nhãn|Nhãn đã gán|
|17|Thông tin liên quan|Thông tin ngắn gọn nếu có thông báo sai sót liên kết: ngày thông báo, tính chất, lý do, tình trạng tiếp nhận CQT\.|
|18|Chức năng|Ba icon: Xem, In, Khác\. Khác gồm tải XML, xem XML, ghi chú, gán nhãn, gán kê khai, hủy kê khai, file đính kèm|

## INVOIC\-FR\-002: Xem chi tiết bản thể hiện hóa đơn

|Thuộc tính|Mô tả chi tiết|
|---|---|
|**Mã / Tên**|INVOIC\-FR\-002 \(UC\-002\) – Xem chi tiết bản thể hiện hóa đơn \(HTML/PDF\)|
|**Mô tả ngắn**|Hiển thị bản thể hiện hóa đơn cùng thông tin kiểm tra, tình trạng hoạt động của MST; hỗ trợ tra cứu trạng thái trên CQT\.|
|**Trigger**|EU chọn một hóa đơn trên danh sách \(FR\-001\) và nhấn **Xem**\.|
|**Pre\-conditions**|EU đang ở danh sách hóa đơn và có hóa đơn cần xem\.|
|**Luồng chính**|**B1:** EU chọn hóa đơn trên danh sách, nhấn **Xem**\.<br>**B2:** INVOIC kiểm tra hóa đơn đã có `detail_id` và danh sách hàng hóa chi tiết chưa\. Nếu chưa, INVOIC kiểm tra điều kiện \(BR\-021\) và gửi yêu cầu bổ sung tới SYNC\. SYNC trả mã job ngay; INVOIC hiển thị trạng thái chờ và theo dõi qua API trạng thái\. Hóa đơn đã có `detail_id` và danh sách hàng hóa chi tiết thì chuyển sang B3\.<br>**B3:** Hệ thống hiển thị màn hình chi tiết gồm: mẫu in bản thể hiện \(chọn bản thể hiện theo thứ tự ưu tiên BR\-016\); thông tin đơn vị bán, đơn vị mua, thanh toán; kết quả kiểm tra hóa đơn; tình trạng hoạt động của MST\.<br>**B6:** EU xem nội dung hóa đơn và các thông tin kiểm tra\.|
|**Luồng thay thế**|**AF\-01 – Tra cứu trạng thái trên CQT:** EU chọn chức năng tra cứu → nhập mã CAPTCHA → xác nhận → hệ thống kết nối CQT và cập nhật kết quả trạng thái hóa đơn\.<br>**AF\-02 – In kết quả kiểm tra:** EU chọn In kết quả kiểm tra → hệ thống xuất bản in kết quả kiểm tra\.<br>**AF\-03 – Gọi nhanh chức năng mở rộng:** Xem XML \(FR\-003\), Tải xuống \(FR\-004\), Gán nhãn \(FR\-005\), File đính kèm \(FR\-007\), Ghi chú \(FR\-008\), In hóa đơn \(FR\-009\), Ẩn cảnh báo \(FR\-011\)\.|
|**Luồng ngoại lệ**|**EX\-01 – Chưa có chi tiết, SYNC báo thất bại:** không mở màn hình, thông báo nhóm lỗi và nguyên nhân do SYNC trả về\.<br>**EX\-02 – Không gọi được SYNC / kết nối lỗi:** thông báo lỗi chung; không suy ra nguyên nhân phía CQT\.<br>**EX\-03 – Sai CAPTCHA \(AF\-01\):** thông báo mã xác thực không chính xác, làm mới CAPTCHA để nhập lại\.|
|**Post\-conditions**|Chi tiết hóa đơn hiển thị đầy đủ; nếu tra cứu CQT thành công, dữ liệu mới được lưu và gắn với hóa đơn\. Dữ liệu người dùng không bị ghi đè\.|
|**Phản hồi hệ thống**|Giao diện chi tiết \+ bảng kết quả kiểm tra \+ trạng thái MST; thông báo thành công/lỗi cho từng thao tác\.|
|**Quy tắc nghiệp vụ**|**INVOIC\-BR\-005:** Đồng bộ bổ sung theo nhu cầu qua SYNC khi hóa đơn thiếu chi tiết\. INVOIC kiểm tra điều kiện trước khi gửi yêu cầu; chỉ mở màn hình xem khi SYNC báo hóa đơn đồng bộ thành công\. INVOIC không tự gọi CQT\.<br>**INVOIC\-BR\-015:** Quy định việc tải lên, lưu trữ, sử dụng và xóa PDF nhà cung cấp; PDF NCC mới nhất được ưu tiên hiển thị\.<br>**INVOIC\-BR\-016:** Quyết định bản hiển thị khi xem theo thứ tự ưu tiên các nguồn PDF; nếu không có PDF phù hợp thì hiển thị HTML\.<br>**Yêu cầu tích hợp theo dõi job:** Hiển thị mã job, trạng thái, tiến độ và thống kê theo dữ liệu SYNC trả về; nếu trùng job đang chạy/chờ thì hiển thị job hiện có; không tự suy luận kết quả đồng bộ.<br>**Yêu cầu cập nhật dữ liệu:** Sau khi nhận thông báo dữ liệu đã được SYNC ghi nhận, làm mới dữ liệu tương ứng đang hiển thị; INVOIC không duy trì bản sao độc lập của dữ liệu nguồn.<br>**Yêu cầu hiển thị:** Hiển thị trạng thái hóa đơn, nội dung cảnh báo và kết quả kiểm tra theo danh mục, nội dung và quy ước màu được quy định trong BRD và do module sở hữu kết quả cung cấp.<br>**AC\-02:** Hóa đơn chưa có chi tiết → INVOIC gửi yêu cầu tới SYNC; chỉ mở màn hình khi SYNC báo thành công; lỗi hoặc Chờ phiên → không mở, có thông báo tương ứng\.<br>**AC\-03:** Hóa đơn có metadata PDF đủ dùng → hiển thị PDF\.<br>**AC\-04:** Không có metadata PDF, có mã tra cứu và MST TCGP/link thuộc nhóm hỗ trợ → tự lấy và hiển thị PDF\.<br>**AC\-05:** Không thuộc hai trường hợp trên → hiển thị HTML\.<br>**AC\-06:** Nhập đúng CAPTCHA → trạng thái trên CQT được cập nhật; sai → báo lỗi và làm mới mã\.|

#### Đặc tả giao diện

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=OWJjNzRhNDY4ZDY0Y2U1NTI4MjVmZWJjNWU2YzJlOGZfMTkxNmNiNDllN2IyYzMyNzc5YzZhNGZiMGNmNmNiNTBfSUQ6NzcxNzkwODMzNDE3NDU4ODY3OV8xNzk3ODkyNzQ1OjE3OTc5NzkxNDVfVjM)



![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=ODY0MzIyMDIyMWNmNTY4NzJkZjE3MmY5MWZlOGQyMmFfNWU4MmIwNTkxOTY1MTM2OTliOGY3ZmUyYWIxODcxNGFfSUQ6NzcxNzkwODI0OTQ0MTIyNjUxNF8xNzk3ODkyNzQ1OjE3OTc5NzkxNDVfVjM)

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=ZWJkMmVlMDFiZTE1ZjAxZmI0ZThiYzhiYWY2NzkwYjhfNzMyNTljZDdkMTAyNzMyZTBhYzFjOWQ3ZTIwNDdhMThfSUQ6NzcxNzkwODQ5MzQ4NjgwNDc0Ml8xNzk3ODkyNzQ1OjE3OTc5NzkxNDVfVjM)

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=ZmQ0MzlmODkyNmEzM2JiMDNjOWU2MjEyYzgyYzhiOGNfZWZhMmExZDUyZjExMDZmOGZmZDNiYTQ4ZjQ1NzMwNWJfSUQ6NzcxNzkwODUwNjM3NTk1MDA5N18xNzk3ODkyNzQ1OjE3OTc5NzkxNDVfVjM)

|Tên trường|Mô tả|Kiểu|Độ dài|Bắt buộc|Giá trị hợp lệ|
|---|---|---|---|---|---|
|Mã CAPTCHA|Mã xác thực tra cứu CQT|Textbox|6|X|Theo ảnh CAPTCHA hiển thị|
|Tệp PDF nhà cung cấp|PDF hóa đơn gốc do nhà cung cấp|File|Tối đa 5 MB|X|Đuôi \.pdf|

## INVOIC\-FR\-003: Xem XML gốc

|Thuộc tính|Mô tả chi tiết|
|---|---|
|**Mã / Tên**|INVOIC\-FR\-003 \(UC\-003\) – Xem cấu trúc XML gốc|
|**Mô tả ngắn**|Hiển thị nội dung XML gốc của hóa đơn ở chế độ chỉ đọc\.|
|**Trigger**|EU nhấn **Xem XML** từ chức năng mở rộng trên danh sách hoặc từ màn hình chi tiết\.|
|**Pre\-conditions**|EU đang ở FR\-001 hoặc FR\-002\.|
|**Luồng chính**|**B1:** EU nhấn Xem XML\.<br>**B2:** Hệ thống truy xuất tệp XML gốc \(ưu tiên XML của CQT khi có nhiều nguồn\)\. Hóa đơn chưa có dữ liệu XML → INVOIC gửi yêu cầu bổ sung XML tới SYNC \(phạm vi XML\)\. Hóa đơn có XML chuyển sang bước 3\.<br>**B3:** Hệ thống hiển thị toàn bộ cấu trúc XML \(dạng cây hoặc văn bản có cấu trúc\) trên cửa sổ xem\.|
|**Luồng thay thế**|**AF\-01– Hóa đơn gửi BTH không có XML:** thông báo Hóa đơn gửi BTH không có XML, không gửi yêu cầu bổ sung tới SYNC\.|
|**Luồng ngoại lệ**|**EX\-01 – Lỗi đọc XML:** tệp hỏng, không có XML hoặc lỗi truy xuất → thông báo không thể hiển thị nội dung XML\.|
|**Post\-conditions**|Nội dung XML hiển thị chỉ đọc; dữ liệu gốc không đổi, không có tệp nào được tải về máy\.|
|**Phản hồi hệ thống**|Cửa sổ hiển thị XML hoặc thông báo lỗi\.|
|**Quy tắc nghiệp vụ**|**INVOIC\-BR\-005:** Đồng bộ bổ sung theo nhu cầu khi hóa đơn chưa có XML; INVOIC kiểm tra điều kiện và gửi yêu cầu tới SYNC\.<br>**INVOIC\-BR\-006:** Quy định XML:<br>- Hóa đơn không mã gửi bảng tổng hợp \(`!nky` và `hthdon = 2`\) không có XML riêng\.<br>- Thao tác Tải XML bị chặn ngay tại INVOIC đối với trường hợp trên, không gửi yêu cầu sang SYNC\.<br>- XML chỉ đọc\.<br>- Xem XML và Tải XML là hai thao tác khác nhau\.<br>- Ưu tiên XML của CQT khi có nhiều nguồn XML\.<br>- Nếu SYNC trả trạng thái không có tệp thì hiển thị thông báo không có XML, không thử lại\.<br>**Yêu cầu tích hợp theo dõi job:** Hiển thị mã job, trạng thái, tiến độ và thống kê theo dữ liệu SYNC trả về; nếu trùng job đang chạy/chờ thì hiển thị job hiện có; không tự suy luận kết quả đồng bộ.<br>**Yêu cầu cập nhật dữ liệu:** Sau khi nhận thông báo dữ liệu đã được SYNC ghi nhận, làm mới dữ liệu tương ứng đang hiển thị; INVOIC không duy trì bản sao độc lập của dữ liệu nguồn.<br>**AC\-02:** Tệp lỗi → thông báo lỗi, không treo màn hình\.<br>**AC\-03:** Xem XML không phát sinh việc tải tệp về thiết bị\.<br>**AC\-04:** Chưa có XML → gửi yêu cầu SYNC, chỉ hiển thị sau khi SYNC báo thành công\.<br>**AC\-05:** SYNC trả "không có tệp" → thông báo không có XML, không tự gửi lại\.<br>**AC\-06: **Hóa đơn gửi BTH: chỉ thông báo, không gửi yêu cầu sang SYNC\.|

#### Đặc tả giao diện

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=ZWQ4Yzc5YmIwZjM3N2ZhODZlYmVjYTE3NWJlZDdmZjVfMDRmODBiM2VmYzIxMzAzMzM3OTU5ODU2NWRhZDlmODJfSUQ6NzcxNzkwOTAyODkzMTcxODkyM18xNzk3ODkyNzQ1OjE3OTc5NzkxNDVfVjM)

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=ZTQ2NjI2YjVmN2JlOTU4ZjA0NjZkZGY2ODBhMGI3NWVfYmI3NWI1ZmJiZTNjYzlkNTRjMmU0ZWVmZjY5OThlN2RfSUQ6NzcxNzkwOTA2ODMxMjAwNjQwOV8xNzk3ODkyNzQ1OjE3OTc5NzkxNDVfVjM)

## INVOIC\-FR\-004: Tải hóa đơn đơn lẻ \& hàng loạt \(ZIP\)

|Thuộc tính|Mô tả chi tiết|
|---|---|
|**Mã / Tên**|INVOIC\-FR\-004 \(UC\-004\) – Tải hóa đơn đơn lẻ \& hàng loạt|
|**Mô tả ngắn**|Tải XML hoặc PDF của một hóa đơn; tải hàng loạt một loại tệp \(XML hoặc PDF\) cho tối đa 100 hóa đơn thành một gói ZIP\. Xử lý được hóa đơn còn thiếu dữ liệu ngay trong luồng tải bằng yêu cầu đồng bộ bổ sung qua SYNC\.|
|**Trigger**|EU chọn Tải nhiều XML / Tải nhiều PDF tại danh sách, hoặc Tải xuống/Tải XML/Tải PDF cho một hóa đơn\.|
|**Pre\-conditions**|EU đang ở FR\-001 hoặc FR\-002\.|
|**Luồng chính \(hàng loạt\)**|**B1:** EU chọn Tải nhiều XML hoặc Tải nhiều PDF\.<br>**B2:** EU tích chọn các hóa đơn cần tải \(tối đa 100/lần\)\.<br>**B3:** EU nhấn **Tải hàng loạt**\.<br>**B4:** INVOIC phân các hóa đơn đã chọn thành nhóm: **đủ dữ liệu** / **thiếu dữ liệu** \(thiếu thật theo dữ liệu hiện có\)\.<br>**B5:** **Nếu không có dòng thiếu** → hệ thống nén ZIP và tải về thiết bị ngay\. Tên tệp: MST\_bán\_MST\_mua\_Ký\_hiệu\_Số\_HĐ\.<br>**Nếu có dòng thiếu dữ liệu:** hệ thống gửi** **yêu cầu bổ sung tới SYNC kèm tập bộ khóa các dòng thiếu, SYNC trả lại trạng thái từng dòng\. Hệ thống nén zip và tải về thiết bị, Tên tệp: MST\_bán\_MST\_mua\_Ký\_hiệu\_Số\_HĐ\. Phần tải được gồm các dòng đủ dữ liệu và các dòng thiếu đã đồng bộ thành công\.|
|**Luồng thay thế**|**AF\-01– Hóa đơn gửi BTH không có XML:** thông báo Hóa đơn gửi BTH không có XML, không gửi yêu cầu bổ sung tới SYNC, hóa đơn được liệt kê trong file log `DanhSachHoaDonChuaTaiDuoc.txt`\.<br>**AF\-02 – Tải đơn lẻ:** EU nhấn Tải xuống \(giao diện xem chi tiết\), Tải XML/Tải PDF \( giao diện danh sách hóa đơn\) → tải tệp của hóa đơn đó \(chỉ một trong hai định dạng\)\. Hóa đơn đơn lẻ thiếu dữ liệu xử lý cùng quy tắc phân nhóm\.<br>**AF\-03 – Dòng không tải được sau khi đã đồng bộ:** hóa đơn không có tệp để nén vẫn được liệt kê trong file log `DanhSachHoaDonChuaTaiDuoc.txt` đặt kèm trong gói ZIP chứa phần còn lại\.|
|**Luồng ngoại lệ**|**EX\-01 – Vượt 100 hóa đơn:** chặn và thông báo chỉ được tải tối đa 100 hóa đơn/lần\.<br>**EX\-02 – Chưa chọn hóa đơn:** cảnh báo yêu cầu chọn ít nhất 1 hóa đơn\.<br>**EX\-03 – Không còn dòng sẵn sàng:** nếu sau xử lý không có dòng nào tải được, không tạo ZIP dữ liệu; thông báo cho EU\.|
|**Post\-conditions**|Tệp đơn lẻ hoặc \.zip được lưu vào thư mục tải về của thiết bị\.|
|**Phản hồi hệ thống**|Trình duyệt bắt đầu tải tệp; ZIP chứa tệp XML/PDF theo định dạng chọn và file log nếu thiếu\.|
|**Quy tắc nghiệp vụ**|**INVOIC\-BR\-005:** Đồng bộ bổ sung theo nhu cầu đối với các hóa đơn thiếu dữ liệu trước khi tải\.<br>**INVOIC\-BR\-006:** Quy định XML; hóa đơn BTH không có XML riêng và bị chặn thao tác Tải XML ngay tại INVOIC\.<br>**INVOIC\-BR\-007:** Quy định tải hóa đơn:<br>- Mỗi lần tải chỉ một loại tệp XML hoặc PDF\.<br>- Hóa đơn đủ dữ liệu được tải trực tiếp\.<br>- Hóa đơn thiếu dữ liệu được xử lý tại cửa sổ Danh sách hóa đơn tải và gửi một yêu cầu bổ sung tới SYNC\.<br>- Trạng thái từng dòng lấy từ API SYNC\.<br>- Chỉ tải các dòng đủ dữ liệu hoặc đã đồng bộ thành công\.<br>- Bỏ qua nhóm BTH khi tải XML\.<br>- Tối đa 100 hóa đơn/lần\.<br>- Tên tệp theo cấu trúc quy định tại BRD\.<br>- Hóa đơn thiếu tệp được ghi nhận trong file log `DanhSachHoaDonChuaTaiDuoc.txt`\.<br>**Yêu cầu tích hợp theo dõi job:** Hiển thị mã job, trạng thái, tiến độ và thống kê theo dữ liệu SYNC trả về; nếu trùng job đang chạy/chờ thì hiển thị job hiện có; không tự suy luận kết quả đồng bộ.<br>**Yêu cầu cập nhật dữ liệu:** Sau khi nhận thông báo dữ liệu đã được SYNC ghi nhận, làm mới dữ liệu tương ứng đang hiển thị; INVOIC không duy trì bản sao độc lập của dữ liệu nguồn.<br>**AC\-02:** Chọn 101 hóa đơn → bị chặn kèm thông báo\.<br>**AC\-03:** Có hóa đơn thiếu dữ liệu → hệ thống yêu cầu SYNC đồng bộ, dữ liệu đồng bộ không thiếu, ZIP tải về chứa thông tin tất cả các hóa đơn đã chọn đúng loại\.<br>**AC\-04:** Hóa đơn không tải được \(thất bại hoặc SYNC báo "không có tệp"\) vẫn có tên trong `DanhSachHoaDonChuaTaiDuoc.txt` trong gói ZIP, kèm nguyên nhân\.<br>**AC\-05:** Chưa chọn hóa đơn → cảnh báo\.<br>**AC\-06:** Tải đơn lẻ → đúng tệp của hóa đơn đó\.<br>**AC\-07:** Yêu cầu bổ sung gửi/gửi lại trùng cho cùng tập hóa đơn → không tạo job trùng, hiển thị tiến độ job hiện có\.<br>**AC\-08:** Hóa đơn gửi BTH: không gửi yêu cầu đồng bộ cho SYNC, hóa đơn được liệt kê trong file log `DanhSachHoaDonChuaTaiDuoc.txt`\.|

## INVOIC\-FR\-005: Gán nhãn hóa đơn

|Thuộc tính|Mô tả chi tiết|
|---|---|
|**Mã / Tên**|INVOIC\-FR\-005 \(UC\-005\) – Gán nhãn phân loại hóa đơn|
|**Mô tả ngắn**|Gán hoặc gỡ một/nhiều nhãn cho một/nhiều hóa đơn để phân loại chi phí, phục vụ lọc và báo cáo\.|
|**Trigger**|EU chọn Gán nhãn tại danh sách \(một hóa đơn qua chức năng bổ sung, nhiều hóa đơn qua nút Gán nhãn\) hoặc tại màn hình chi tiết\.|
|**Pre\-conditions**|EU đang ở FR\-001 hoặc FR\-002\.|
|**Luồng chính**|**B1:** EU chọn chức năng Gán nhãn tại danh sách\.<br>**B2:** EU chọn một hoặc nhiều hóa đơn cần gán\.<br>**B3:** EU chọn gán nhãn\.<br>**B4:** Hệ thống hiển thị danh sách nhãn có sẵn, checkbox thể hiện nhãn đang được gán \(nhãn chung của các hóa đơn nếu chọn nhiều\)\.<br>**B5:** EU tích chọn một hoặc nhiều nhãn\.<br>**B6:** EU nhấn **Lưu**\.<br>**B7:** Hệ thống lưu liên kết nhãn – hóa đơn, đóng hộp thoại\. Gán hàng loạt: nhãn mới được bổ sung, nhãn cũ của từng hóa đơn giữ nguyên\.|
|**Luồng thay thế**|**AF\-01 – Gán từ chi tiết:** EU mở chi tiết hóa đơn \(FR\-002\), nhấn Gán nhãn, chọn nhãn, Lưu\.<br>**AF\-02 – Gỡ nhãn:** EU bỏ tích nhãn đã gán, Lưu → nhãn được gỡ\. Gỡ hàng loạt: hiển thị các nhãn có chung → bỏ tích → Lưu → nhãn được gỡ khỏi các hóa đơn trong danh sách\.<br>**AF\-03 – Tạo nhãn mới ngay trong hộp thoại gán:** EU nhập tên nhãn mới \(và chọn màu nếu có\) → hệ thống kiểm tra theo quy tắc tên nhãn của FR\-010, thêm vào danh mục và cho EU tích chọn để gán ngay\.|
|**Luồng ngoại lệ**|**EX\-01:** Chưa có nhãn trong danh mục → hộp thoại trống; EU có thể tạo nhãn mới \(AF\-03\)\.<br>**EX\-02:** Hủy/Đóng → đóng hộp thoại, giữ nguyên nhãn cũ\.<br>**EX\-03:** Chưa chọn hóa đơn → thông báo\.<br>**EX\-04:** Gán nhãn đã được gán → bỏ qua hóa đơn đó, chuyển sang hóa đơn tiếp theo\.<br>**EX\-05:** Tên nhãn mới không hợp lệ \(trống, trùng hoặc quá 50 ký tự\) → báo lỗi, không tạo\.|
|**Post\-conditions**|Nhãn được lưu gắn từng hóa đơn \(vùng dữ liệu người dùng, SYNC không ghi đè\); dùng làm tiêu chí lọc ở FR\-001\.|
|**Phản hồi hệ thống**|Thông báo gán nhãn thành công; hiển thị thẻ nhãn trên dòng hóa đơn\.|
|**Quy tắc nghiệp vụ**|**INVOIC\-BR\-013:** Danh mục nhãn dùng chung cho các hóa đơn của tài khoản; một hóa đơn có thể gán nhiều nhãn; có thể tạo nhãn mới ngay trong hộp thoại gán\. Tên nhãn bắt buộc, không trùng, tối đa 50 ký tự, có màu mặc định\. Gán nhãn hàng loạt phải giữ nguyên nhãn cũ và bổ sung nhãn mới\.|
|**Tiêu chí chấp nhận**|**AC\-01:** Gán nhãn cho 10 hóa đơn → cả 10 hiển thị huy hiệu nhãn đúng\.<br>**AC\-02:** Gán hàng loạt không làm mất nhãn hiện có\.<br>**AC\-03:** Gỡ nhãn → hóa đơn không còn nhãn đó và không lọc ra theo nhãn đó\.<br>**AC\-04:** Chưa chọn hóa đơn → thông báo đúng\.<br>**AC\-05:** Hủy trước khi Lưu → không thay đổi dữ liệu\.<br>**AC\-06:** Tạo nhãn mới trong hộp thoại gán → xuất hiện trong danh mục \(FR\-010\) và gán được ngay\.<br>**AC\-07:** Chưa có nhãn nào → hộp thoại vẫn mở được và cho tạo nhãn mới\.|

#### Đặc tả giao diện

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=NmNhOGU0NGZkMDFjZDE3ZDg1ZjA2NzM3MzI4OTQzMTBfZGRiMWFjMWFlODFkMWQzNzc4ZjFiZTFlOGZiYjlkZmVfSUQ6NzcxNzkxMzc2NDQ2NDQ2MzU5Nl8xNzk3ODkyNzQ1OjE3OTc5NzkxNDVfVjM)

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=OGYwNTNlODdmNGJiNzZhMzUxYTcyYjMwYjdmMmRhZjBfMTNjM2E1MGIzYTg4YzVhZTQ2ZGFhNmQxNTlhNTQ2NWNfSUQ6NzcxNzkxMzgzMjk4Njc5MTY5OF8xNzk3ODkyNzQ1OjE3OTc5NzkxNDVfVjM)

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=MjFlNTQyNzkzNzU1NDViNWE2ZTZmNTI2ZmJkZmE5NjdfNmJhNTc4OTBjYzBjYzc3MTBlMjQzZjE3NjM1MmNkNDFfSUQ6NzcxNzkxMzg3NDM2NzgxMTMzN18xNzk3ODkyNzQ1OjE3OTc5NzkxNDVfVjM)

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=YjJlZmU1YzNhODU0NzU2MTY3MjhhNzJlYTEyMWQyNTdfMzAxZjI3NDc0ZjBjY2UwMTEwZjA3YzAwN2VmMDRlNmJfSUQ6NzcxNzkxMzkwOTE3NjM0MDIyOV8xNzk3ODkyNzQ1OjE3OTc5NzkxNDVfVjM)

## INVOIC\-FR\-006: Gán / Hủy ngày kê khai

|Thuộc tính|Mô tả chi tiết|
|---|---|
|**Mã / Tên**|INVOIC\-FR\-006 \(UC\-006\) – Gán ngày kê khai thuế / Hủy kê khai|
|**Mô tả ngắn**|Gán ngày kê khai cho một/nhiều hóa đơn để chốt vào kỳ tính thuế; hủy kê khai khi gán nhầm\.|
|**Trigger**|EU chọn Gán kê khai / Hủy kê khai tại danh sách\.|
|**Pre\-conditions**|EU đang ở FR\-001 và có hóa đơn cần gán/hủy\.|
|**Luồng chính**|**B1:** EU chọn chức năng Gán kê khai\.<br>**B2:** EU chọn một hóa đơn \(chức năng bổ sung\) hoặc tích chọn nhiều hóa đơn, nhấn **Gán kê khai**\.<br>**B3:** Hệ thống hiển thị hộp thoại cấu hình ngày kê khai\.<br>**B4:** EU chọn tiêu chí: **Ngày cấp mã** hoặc **Ngày lập**\.<br>**B5:** EU nhấn **Lưu**\.<br>**B6:** Hệ thống cập nhật ngày kê khai cho các hóa đơn đã chọn; trạng thái chuyển "Đã kê khai"\. Hóa đơn được chốt vào kỳ kê khai và tính vào bảng kê/tờ khai 01/GTGT\.|
|**Luồng thay thế**|**AF\-01 – Hủy kê khai:** EU chọn hóa đơn đã có ngày kê khai, nhấn Hủy kê khai → hộp thoại xác nhận → Đồng ý → ngày kê khai về rỗng, trạng thái "Chưa kê khai"\.<br>**AF\-02  – Hóa đơn mới đã có ngày kê khai do SYNC gán:** hóa đơn hiển thị ngày kê khai đã gán theo cấu hình tài khoản; EU vẫn có thể hủy hoặc gán lại bằng luồng chính\.|
|**Luồng ngoại lệ**|**EX\-01:** Hóa đơn không mã của CQT mà chọn tiêu chí Ngày cấp mã → cảnh báo, bỏ qua hóa đơn không hợp lệ và báo kết quả từng hóa đơn\.<br>**EX\-02:** Từ chối xác nhận hủy → đóng hộp thoại, giữ nguyên ngày kê khai\.<br>**EX\-03:** Chưa chọn hóa đơn → thông báo\.<br>**EX\-04:** Hóa đơn đã hủy/bị thay thế → cảnh báo rủi ro loại trừ chi phí và yêu cầu xác nhận trước khi gán\.|
|**Post\-conditions**|Ngày kê khai được cập nhật hoặc xóa trống\.|
|**Phản hồi hệ thống**|Thông báo gán/hủy thành công; làm mới cột Ngày kê khai trên danh sách\.|
|**Quy tắc nghiệp vụ**|**INVOIC\-BR\-009:** Gán ngày kê khai cho hóa đơn qua hộp thoại cấu hình ngày kê khai, chỉ có hai tiêu chí: Ngày cấp mã hoặc Ngày lập\. Hóa đơn không có mã CQT không áp dụng tiêu chí Ngày cấp mã\. Hủy kê khai cần xác nhận và đưa ngày kê khai về rỗng\. Gán hoặc hủy kê khai không làm thay đổi tờ khai 01/GTGT đã lưu\. Hóa đơn có ngày kê khai rỗng không xuất hiện trong bảng kê/tờ khai lập mới theo ngày kê khai, nhưng vẫn xuất hiện khi lập theo ngày lập hóa đơn\.<br>**INVOIC\-BR\-010:** Khi kê khai hóa đơn bị hủy hoặc thay thế, hệ thống hiển thị cảnh báo rủi ro loại trừ chi phí và chờ người dùng xác nhận trước khi gán kê khai\.|
|**Tiêu chí chấp nhận**|**AC\-01:** Gán theo Ngày lập → ngày kê khai bằng ngày lập của từng hóa đơn\.<br>**AC\-02:** Gán theo Ngày cấp mã → bằng ngày cấp mã; hóa đơn không có mã bị bỏ qua và có cảnh báo\.<br>**AC\-03:** Hủy kê khai \(sau xác nhận\) → "Chưa kê khai", không còn trong bảng kê/tờ khai kỳ cũ\.<br>**AC\-04:** Đồng bộ lại từ SYNC không làm mất hoặc đổi ngày kê khai đã gán\.<br>**AC\-05:** Chưa chọn hóa đơn → thông báo; không thay đổi dữ liệu\.<br>**AC\-06:** Gán ngày cấp mã cho danh sách có hóa đơn không có ngày cấp mã → chỉ cập nhật hóa đơn hợp lệ và thông báo kết quả từng hóa đơn\.<br>**AC\-07:** Gán kê khai hóa đơn đã hủy/bị thay thế → cảnh báo, chỉ thực hiện sau khi xác nhận\.<br>**AC\-08:** Từ chối xác nhận hủy → giữ nguyên ngày kê khai\.<br>**AC\-09:** Hóa đơn mới có ngày kê khai do SYNC gán thì hiển thị đúng ngày đó\.|

#### Đặc tả giao diện

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=NmQxZmUwMmZkZWI3MzQ3MmU3MGNmMDk3MjdiMDNhMGFfYWRkM2NjMDA3ZGE4YjBkZDY1NzUwOTMwNGFhYzBiY2ZfSUQ6NzcxNzkyNzE4NzkwNjU4MDIzOF8xNzk3ODkyNzQ1OjE3OTc5NzkxNDVfVjM)

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=OTAzZjg2NzU4Y2JkNTk3MTJmNGMxOGY3OTU2YzQ4ZDBfMDU2MWIwZjBmZmNjODQ5MjU0NmE5NDgyMmYzYzkxNjFfSUQ6NzcxNzkyNzI3NDc1MzkwNDM5MV8xNzk3ODkyNzQ1OjE3OTc5NzkxNDVfVjM)

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=MGM0YWJiZThmMzI5YzAxZGFmYWVhMjJjNTc3ZjEwYTdfM2FiNjM2Yjk2MmU1YjBiNTg0NWMyYmYwZDRmZmFmZTBfSUQ6NzcxNzkyNzc5OTM1NjQ0NDQzMl8xNzk3ODkyNzQ1OjE3OTc5NzkxNDVfVjM)

|Tên trường|Mô tả|Kiểu|Độ dài|Bắt buộc|Giá trị hợp lệ|
|---|---|---|---|---|---|
|Tiêu chí ngày kê khai|Cách xác định ngày kê khai|Dropdown|–|X|Ngày cấp mã / Ngày lập |

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=NTA1N2MzYzJkMDJjNjQzYTAzOTU2MTQ0MGExODJkZWNfNDVlOGMzYjAxMTlmNjU0Y2JhZmRhOTA1NDdlZWU4ZmZfSUQ6NzcxNzkyODE1NjI5NzU0NzUzOF8xNzk3ODkyNzQ1OjE3OTc5NzkxNDVfVjM)

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=YzZkZWI3NmRjM2JhYWU5OGU5Njk1OTRjNGQ5N2M0MTdfMzEyYTczMDE5NzJhODk4YjM3YjZhNzkwNjdkM2YxMTZfSUQ6NzcxNzkyODM5NzkwMDQ2Nzk3M18xNzk3ODkyNzQ1OjE3OTc5NzkxNDVfVjM)



![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=NmZiNDA0ZGYxY2NmZjUwZjcxMGM5YzRmMzgzNThkYmJfMmY2NmIwMGExOWM0MzFmMWIyNmQ1YTQ0ZjRiMTI1Y2VfSUQ6NzcxNzkyODIwMzA0MTM3ODA1OF8xNzk3ODkyNzQ1OjE3OTc5NzkxNDVfVjM)

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=MjU2M2RiNGM3OTc5Yzg0NzJjZDI0ZmVkNDliNTZiNGRfYTAzZTBmYjI2ZTNhNDZlZjFhOWNjM2JmMTNkOTgyMjBfSUQ6NzcxNzkyODI1MDYwNDkxNjQ5MV8xNzk3ODkyNzQ1OjE3OTc5NzkxNDVfVjM)

## INVOIC\-FR\-007: File đính kèm chứng từ

|Thuộc tính|Mô tả chi tiết|
|---|---|
|**Mã / Tên**|INVOIC\-FR\-007 \(UC\-007\) – Đính kèm tài liệu chứng từ|
|**Mô tả ngắn**|Thêm, xem/tải, sửa, xóa tệp đính kèm của hóa đơn \(hợp đồng, biên bản, thông báo sai sót…\)\.|
|**Trigger**|EU chọn File đính kèm tại danh sách \(chức năng bổ sung\) hoặc màn hình chi tiết\.|
|**Pre\-conditions**|EU đang ở FR\-001 hoặc FR\-002\.|
|**Luồng chính**|**B1:** EU chọn **File đính kèm**\.<br>**B2:** Hệ thống hiển thị danh sách tệp đính kèm hiện có\.<br>**B3:** EU nhấn **Thêm file**\.<br>**B4:** Hệ thống mở form chọn tệp; EU chọn tệp từ thiết bị\.<br>**B5:** Hệ thống kiểm tra dung lượng \(≤ 5 MB\) và định dạng \(PDF, PNG, JPG, DOCX, XLSX\)\.<br>**B6:** EU nhấn **Lưu**\.<br>**B7:** Hệ thống mã hóa tệp khi lưu trữ và liên kết với hóa đơn\.|
|**Luồng thay thế**|**AF\-01 – Xem/Tải về:** hệ thống giải mã và hiển thị hoặc tải tệp\.<br>**AF\-02 – Chỉnh sửa/Thay thế:** EU nhấn Chỉnh sửa, đổi thông tin hoặc chọn tệp thay thế, Lưu\.<br>**AF\-03 – Xóa:** EU nhấn Xóa → Đồng ý → tệp bị gỡ khỏi hóa đơn\.<br>**AF\-04 – Cập nhật PDF của nhà cung cấp:** EU chọn tệp PDF từ thiết bị → Lưu → khi thành công, hệ thống hiển thị PDF nhà cung cấp thay cho mẫu in của thuế\.|
|**Luồng ngoại lệ**|**EX\-01:** Vượt 5 MB → từ chối, thông báo\.<br>**EX\-02:** Sai định dạng → từ chối \(chặn tệp thực thi/mã lệnh\)\.<br>**EX\-03:** Vượt 10 tệp/hóa đơn → từ chối, thông báo đã đạt giới hạn\.|
|**Post\-conditions**|Tệp được lưu an toàn và gắn với hóa đơn \(hoặc bị gỡ nếu xóa\); SYNC không ghi đè\.|
|**Phản hồi hệ thống**|Thông báo thao tác thành công; cập nhật danh sách \(tên tệp, dung lượng, ngày tải lên, thao tác\)\.|
|**Quy tắc nghiệp vụ**|**INVOIC\-BR\-011:** Tệp đính kèm có định dạng PDF, PNG, JPG, DOCX, XLSX; tối đa 5 MB/tệp; tối đa 10 tệp/hóa đơn; chặn tệp thực thi/mã lệnh; lưu trữ mã hóa; chỉ người có quyền mới được xem/tải\. Giới hạn này áp dụng chung cho tệp chứng từ và PDF NCC\. Tệp chứng từ tách bạch với tệp XML/PDF gắn từ email\.<br>**INVOIC\-BR\-015:** PDF NCC được tải lên nhiều lần cho một hóa đơn, mỗi lần một tệp; bản tải lên mới nhất được ưu tiên hiển thị\. Xóa bản mới nhất thì sử dụng bản tải lên trước đó\. SYNC không tự lấy hoặc ghi đè PDF NCC\.|
|**Tiêu chí chấp nhận**|**AC\-01:** Tải lên tệp hợp lệ → xuất hiện trong danh sách\.<br>**AC\-02:** Tệp \> 5 MB hoặc sai định dạng → từ chối với thông báo đúng\.<br>**AC\-03:** Chỉ người có quyền trên MST mới xem/tải; tệp tải về là bản đã giải mã đúng nội dung\.<br>**AC\-04:** Xóa/sửa tệp → danh sách cập nhật ngay\.<br>**AC\-05:** Hóa đơn đã có 10 tệp → không thêm được tệp thứ 11\.|

#### Đặc tả giao diện

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=N2M5MmQ3YzU1YTJjYzlkNmNjYmY2MzVmNDA0MWQxOWJfZDI0NzNlOTgyYjI5MTYyYzdmNzRmMTc2MDc5MWU4ODJfSUQ6NzcxNzkyODkyNjI1MjY4MzAxNF8xNzk3ODkyNzQ1OjE3OTc5NzkxNDVfVjM)

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=YjZhNzA0NTg1MGFjMThhZjhiODgwYjE1NTQyNjgyYzdfNzRhN2QwYWU3YWM5OTBlZmYyZmUyYWU0MDVkNmRjY2NfSUQ6NzcxNzkyODk2NTY5MTc1NjI5N18xNzk3ODkyNzQ1OjE3OTc5NzkxNDVfVjM)

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=Mjk1MTY1ZDUwMzhiMGUzYzBiNGM2NDQ3MTZiZTRkMjRfMGMyYTZhZTQ3MWNhZjI3MjQ1ZDU0YTc0OGI5N2Y0MWJfSUQ6NzcxNzkyOTA2MDMxMTA3NjYxMV8xNzk3ODkyNzQ1OjE3OTc5NzkxNDVfVjM)



|Tên trường|Mô tả|Kiểu|Độ dài|Bắt buộc|Giá trị hợp lệ|
|---|---|---|---|---|---|
|Tệp đính kèm|Tệp chứng từ|File|≤ 5 MB|X|\.pdf, \.png, \.jpg/\.jpeg, \.docx, \.xlsx|
|Tên tệp|Tên tệp chứng từ|string|Theo tên gốc||Hiển thị tên tệp đã tải lên|

## INVOIC\-FR\-008: Ghi chú nội bộ

|Thuộc tính|Mô tả chi tiết|
|---|---|
|**Mã / Tên**|INVOIC\-FR\-008 \(UC\-008\) – Ghi chú nội bộ hóa đơn|
|**Mô tả ngắn**|Thêm, sửa, xóa ghi chú diễn giải hạch toán/trao đổi nội bộ trên từng hóa đơn\.|
|**Trigger**|EU nhấn Ghi chú tại danh sách \(chức năng bổ sung\) hoặc chi tiết\.|
|**Pre\-conditions**|EU đang ở FR\-001 hoặc FR\-002\.|
|**Luồng chính**|**B1:** EU nhấn **Ghi chú**\.<br>**B2:** Hệ thống hiển thị form ghi chú \(kèm nội dung cũ nếu có\)\.<br>**B3:** EU nhập hoặc chỉnh sửa nội dung\.<br>**B4:** EU nhấn **Lưu**\.<br>**B5:** Hệ thống lưu ghi chú gắn hóa đơn, đóng form\.|
|**Luồng thay thế**|**AF\-01 – Xóa ghi chú:** EU xóa trắng nội dung và Lưu → ghi chú bị gỡ\.|
|**Luồng ngoại lệ**|**EX\-01:** Hủy nhập → không lưu, giữ nội dung cũ\.<br>**EX\-02:** Quá độ dài → cảnh báo giới hạn ký tự, yêu cầu rút gọn trước khi lưu\.|
|**Post\-conditions**|Ghi chú mới nhất được lưu cho hóa đơn\.|
|**Phản hồi hệ thống**|Thông báo lưu thành công; hiển thị nội dung trên cột Ghi chú\.|
|**Quy tắc nghiệp vụ**|**INVOIC\-BR\-012:** Mỗi hóa đơn có một ghi chú nội bộ; tối đa 500 ký tự\. Người dùng có thể xóa nội dung ghi chú và lưu để gỡ ghi chú\.|
|**Tiêu chí chấp nhận**|**AC\-01:** Lưu ghi chú → biểu tượng đổi màu, nội dung xem lại đúng\.<br>**AC\-02:** Vượt 500 ký tự → không cho lưu và thông báo giới hạn\.<br>**AC\-03:** Xóa trắng và Lưu → ghi chú bị gỡ, biểu tượng về mặc định\.|

#### Đặc tả giao diện

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=ZGFlMzQ4MTg3NmE4MmVkYzA0YmY0OTYzMGFjNGI4NjlfOTgzMDY0MWYyNDMxZTgyODU3MTMzMmEwZWM5YmRmMzlfSUQ6NzcxNzkyOTQwMTQ3MTU2OTY3NF8xNzk3ODkyNzQ1OjE3OTc5NzkxNDVfVjM)

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=YmFkYzg4ZjQ4MDE1ZTQ4NWRkYmNjYTQ4YjQxZjcyODhfNDM2MWViY2IyZTA1NmFlNzUxODUxOGFhNjA3NDZmMjFfSUQ6NzcxNzkyOTQ1MTI4MzAyNTY4MV8xNzk3ODkyNzQ1OjE3OTc5NzkxNDVfVjM)



|Tên trường|Mô tả|Kiểu|Độ dài|Bắt buộc|Giá trị hợp lệ|
|---|---|---|---|---|---|
|Nội dung ghi chú|Ghi chú nội bộ|Textarea|500|\-|Văn bản tự do|

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=YmM3NWJlZjM4NDNjZTA1MjkzMjExYjZlZjliZWFiOGJfOGRmZTUxZjc2ZWJjNzAzNDU0NzQxMzQwNDBmYTlkN2NfSUQ6NzcxNzkyOTUyNjAwMDQwNjI4Ml8xNzk3ODkyNzQ1OjE3OTc5NzkxNDVfVjM)

## INVOIC\-FR\-009: In một / nhiều hóa đơn

|Thuộc tính|Mô tả chi tiết|
|---|---|
|**Mã / Tên**|INVOIC\-FR\-009 \(UC\-009\) – In một / nhiều hóa đơn|
|**Mô tả ngắn**|Hiển thị bản xem trước khi in của một hoặc nhiều hóa đơn để in ra máy in hoặc lưu PDF\.|
|**Trigger**|EU nhấn **In** \(danh sách\) / **In hóa đơn** \(chi tiết\) / **In nhiều** \(danh sách\)\.|
|**Pre\-conditions**|EU đang ở FR\-001 hoặc FR\-002\.|
|**Luồng chính**|**B1:** EU nhấn In hóa đơn\.<br>**B2:** INVOIC kiểm tra hóa đơn đã có chi tiết chưa\. Nếu thiếu → gửi yêu cầu bổ sung tới SYNC và chờ kết quả\.<br>**B3:** Hệ thống mở ở **tab/cửa sổ mới**: tài liệu **PDF** nếu có PDF theo thứ tự ưu tiên BR\-016; nếu không thì **HTML**\.<br>**B4:** EU dùng lệnh in của trình duyệt \(Ctrl \+ P hoặc nút In\) để in hoặc lưu PDF\.|
|**Luồng thay thế**|**AF\-01 – In nhiều:** EU nhấn In nhiều → tích chọn hóa đơn \(tối đa 100\) → xác nhận → hệ thống ghép các bản thể hiện nối tiếp theo từng trang, mở xem trước → EU in hoặc lưu một PDF gộp\. Hóa đơn thiếu chi tiết được gửi yêu cầu bổ sung tới SYNC theo tập bộ khóa\.|
|**Luồng ngoại lệ**|**EX\-01:** Chưa chọn hóa đơn → cảnh báo\.<br>**EX\-02:** Vượt 100 hóa đơn → cảnh báo giới hạn\.<br>**EX\-03:** Yêu cầu bổ sung chi tiết lỗi → chỉ mở màn hình in nếu có hóa đơn không thiếu, bỏ qua hóa đơn thiếu, hiển thị thông báo lỗi tương ứng\.|
|**Post\-conditions**|Bản thể hiện được kết xuất ra máy in/PDF; dữ liệu trên hệ thống không đổi\.|
|**Phản hồi hệ thống**|Tab/cửa sổ mới chứa tài liệu in \+ hộp thoại in của trình duyệt; hoặc thông báo lỗi/cảnh báo\.|
|**Quy tắc nghiệp vụ**|**INVOIC\-BR\-005:** Đồng bộ bổ sung theo nhu cầu khi hóa đơn thiếu chi tiết trước khi in\.<br>**INVOIC\-BR\-008:** In hóa đơn\. In một hóa đơn mở tài liệu ở tab/cửa sổ mới để người dùng sử dụng lệnh in của trình duyệt\. Bản thể hiện được quyết định theo thứ tự ưu tiên tại INVOIC\-BR\-016\. Nếu thiếu chi tiết thì gửi yêu cầu bổ sung tới SYNC trước khi in\. Nếu SYNC báo lỗi hoặc Chờ phiên thì bỏ qua hóa đơn lỗi và thông báo tổng hợp danh sách hóa đơn lỗi\. Tối đa 100 hóa đơn/lần\.<br>**INVOIC\-BR\-016:** Quyết định bản hiển thị khi xem theo thứ tự ưu tiên nguồn PDF; nếu không có PDF thì hiển thị HTML\.<br>**Yêu cầu tích hợp theo dõi job:** Hiển thị mã job, trạng thái, tiến độ và thống kê theo dữ liệu SYNC trả về; nếu trùng job đang chạy/chờ thì hiển thị job hiện có; không tự suy luận kết quả đồng bộ.<br>**Yêu cầu cập nhật dữ liệu:** Sau khi nhận thông báo dữ liệu đã được SYNC ghi nhận, làm mới dữ liệu tương ứng đang hiển thị; INVOIC không duy trì bản sao độc lập của dữ liệu nguồn.<br>**AC\-02: **In hóa đơn có chi tiết nhưng không có PDF→ mở HTML; in/lưu PDF được\.<br>**AC\-03:** In nhiều → bản xem trước liên tục đúng số hóa đơn đã chọn\.<br>**AC\-04:** Chưa chọn hoặc chọn quá 100 hóa đơn → cảnh báo và không thực hiện in\.<br>**AC\-05:** In hóa đơn thiếu chi tiết → gửi yêu cầu tới SYNC trước khi mở\.<br>**AC\-06: **Mở tab/cửa sổ mới → chỉ mở khi có ít nhất 1 bản thể hiện \(PDF/HTML\)|

## INVOIC\-FR\-010: Quản lý danh mục nhãn hóa đơn

|Thuộc tính|Mô tả chi tiết|
|---|---|
|**Mã / Tên**|INVOIC\-FR\-010 \(UC\-010\) – Quản lý danh mục nhãn hóa đơn|
|**Mô tả ngắn**|Xem, thêm, sửa, xóa nhãn hóa đơn của tài khoản doanh nghiệp\.|
|**Trigger**|EU chọn Quản lý hóa đơn → Nhãn hóa đơn\.|
|**Pre\-conditions**|EU đã đăng nhập và có quyền quản trị danh mục nhãn\.|
|**Luồng chính**|**B1:** EU vào Quản lý hóa đơn → Nhãn hóa đơn\.<br>**B2:** Hệ thống hiển thị danh sách nhãn hiện có\.<br>**B3:** EU nhấn **Thêm**, nhập tên nhãn\.<br>**B4:** EU nhấn **Lưu**\.<br>**B5:** Hệ thống kiểm tra hợp lệ, lưu nhãn, cập nhật danh sách\.|
|**Luồng thay thế**|**AF\-01 – Sửa:** Chỉnh sửa → đổi tên → Lưu → nhãn cập nhật và tên mới hiển thị trên các hóa đơn đang gắn\.<br>**AF\-02 – Xóa:** Xóa → hộp thoại xác nhận → Đồng ý → nhãn bị xóa khỏi danh mục và gỡ khỏi các hóa đơn đã gán\.|
|**Luồng ngoại lệ**|**EX\-01:** Trùng tên → báo lỗi, không lưu\.<br>**EX\-02:** Để trống tên → cảnh báo trường bắt buộc\.<br>**EX\-03:** Nhãn đang được dùng khi xóa → cảnh báo và yêu cầu xác nhận\.<br>**EX\-04:** Tên quá 50 ký tự → cảnh báo, không lưu\.|
|**Post\-conditions**|Danh mục nhãn ở trạng thái mới nhất, sẵn sàng cho FR\-005 và FR\-001\.|
|**Phản hồi hệ thống**|Thông báo thêm/sửa/xóa thành công; làm mới danh sách\.|
|**Quy tắc nghiệp vụ**|**INVOIC\-BR\-013 – Nhãn:** Danh mục nhãn dùng chung cho các hóa đơn của tài khoản; một hóa đơn có thể gán nhiều nhãn; tên nhãn bắt buộc, không trùng, tối đa 50 ký tự\.<br>**INVOIC\-BR\-014 – Xóa nhãn:** Nếu nhãn đang được sử dụng, hệ thống cảnh báo và yêu cầu xác nhận\. Khi xóa, hệ thống gỡ nhãn khỏi toàn bộ hóa đơn, không ảnh hưởng dữ liệu gốc hóa đơn\. Đổi tên nhãn tự cập nhật trên các hóa đơn đang gắn nhãn\.|
|**Tiêu chí chấp nhận**|**AC\-01:** Thêm nhãn hợp lệ → xuất hiện trong danh sách và trong FR\-005\.<br>**AC\-02:** Tên trùng \(so sánh sau khi cắt khoảng trắng đầu/cuối\) → từ chối\.<br>**AC\-03:** Đổi tên → các hóa đơn đang gắn hiển thị tên mới\.<br>**AC\-04:** Xóa nhãn đang dùng → cảnh báo; sau khi đồng ý không còn hóa đơn nào gắn nhãn và dữ liệu hóa đơn không đổi\.<br>**AC\-05:** Tên trống hoặc \> 50 ký tự → từ chối\.|

#### Đặc tả giao diện

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=NjI0NGZmZmZjOWQxMmY3MTc3NzJkYzcxZGZjY2Y0NzRfODY0NjVmOGQwOWY0MzYzNmY1ZjU3NmNkOWNiNmM3MDZfSUQ6NzcxNzkzMDQwMzY1MDA5Njg3Nl8xNzk3ODkyNzQ1OjE3OTc5NzkxNDVfVjM)

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=NTZkNWE3NjM0YzljZDI2NDBhNjhkNTAzZTcwNjQxZDVfM2M5NTYyMGJlMjIwYjJhNGMwNzk3MzI4YzIzMzk3NTlfSUQ6NzcxNzkzMDQwMzc4NDMzMTAyMl8xNzk3ODkyNzQ1OjE3OTc5NzkxNDVfVjM)

|Tên trường|Mô tả|Kiểu|Độ dài|Bắt buộc|Giá trị hợp lệ|
|---|---|---|---|---|---|
|Tên nhãn|Tên nhãn hóa đơn|string|50|X|Thuộc riêng từng tài khoản doanh nghiệp; không trùng; tối đa 50 ký tự|

## INVOIC\-FR\-011: Ẩn cảnh báo

|Thuộc tính|Mô tả chi tiết|
|---|---|
|**Mã / Tên**|INVOIC\-FR\-011 \(UC\-011\) – Ẩn cảnh báo|
|**Mô tả ngắn**|Chuyển kết quả hiển thị của hóa đơn từ *Cảnh báo* sang *Hợp lệ* theo thao tác ẩn/hiện của người dùng, không làm thay đổi kết quả đánh giá RISK\.|
|**Trigger**|EU nhấn **Ẩn cảnh báo** tại danh sách \(một hóa đơn qua chức năng bổ sung, nhiều hóa đơn qua nút Ẩn cảnh báo\) hoặc tại màn hình chi tiết\.|
|**Pre\-conditions**|1\. EU đang ở FR\-001 hoặc FR\-002\.<br>2\. Hóa đơn có kết quả kiểm tra là *Cảnh báo*\.|
|**Luồng chính \(nhiều hóa đơn\)**|**B1:** EU chọn chức năng **Ẩn cảnh báo** tại danh sách\.<br>**B2:** EU tích chọn các hóa đơn đang *Cảnh báo*\.<br>**B3:** EU nhấn **Ẩn cảnh báo**\.<br>**B4:** Hệ thống hiển thị hộp thoại xác nhận\.<br>**B5:** EU nhấn **Đồng ý**\.<br>**B6:** INVOIC đặt cờ ẩn \(`hide_status = true`\) cho các hóa đơn; kết quả kiểm tra hiển thị **Hợp lệ; **nút chức năng Ẩn cảnh báo trong giao diện xem chi tiết đổi thành Hiện cảnh báo\.|
|**Luồng thay thế**|**AF\-01 – Ẩn một hóa đơn từ chi tiết:** tại màn hình chi tiết hóa đơn đang *Cảnh báo*, EU nhấn Ẩn cảnh báo → hóa đơn hiển thị *Hợp lệ* \(thực hiện ngay, không xác nhận\)\.<br>**AF\-02 – Từ chối xác nhận:** EU nhấn Hủy/Đóng → không thay đổi\.<br>**AF\-03 – Hiện cảnh báo đã ẩn:** EU nhấn Hiện cảnh báo trong giao diện xem chi tiết hóa đơn đã ẩn cảnh báo → INVOIC đặt lại cờ ẩn \(`hide_status = false`\) → INVOIC chỉ bỏ cờ ẩn và hiển thị lại theo kết quả đánh giá RISK hiện có → INVOIC hiển thị kết quả kiểm tra\.|
|**Luồng ngoại lệ**|**EX\-01:** Chưa chọn hóa đơn → thông báo\.<br>**EX\-02:** Hóa đơn không ở trạng thái Cảnh báo → không cho chọn/bỏ qua, thông báo kết quả\.|
|**Post\-conditions**|Hóa đơn được ẩn hiển thị *Hợp lệ*; `tthai` và `ttxly` không đổi; Hóa đơn được hiện cảnh báo hiển thị lại kết quả kiếm tra hóa đơn\.|
|**Phản hồi hệ thống**|Thông báo ẩn/hiện cảnh báo thành công; làm mới cột Kết quả kiểm tra trên danh sách\.|
|**Quy tắc nghiệp vụ**|**INVOIC\-BR\-017:** Ẩn/Hiện cảnh báo \(`hide_status` do INVOIC quản lý, kết quả kiểm tra do RISK tạo\)\.<br>\(a\) Ẩn: đặt `hide_status = true`; không thay đổi `tthai`, `ttxly`, không xóa dữ liệu vi phạm; hóa đơn hiển thị kết quả Hợp lệ\. Chỉ áp dụng cho hóa đơn đang ở trạng thái Cảnh báo và chưa bị ẩn\.<br>\(b\) Ẩn nhiều hóa đơn từ danh sách: tối đa 100 hóa đơn/lần, có hộp xác nhận\. Ẩn một hóa đơn từ màn hình chi tiết: thực hiện ngay, không xác nhận\.<br>\(c\) Hiện: bỏ cờ ẩn rồi không yêu cầu RISK đánh giá lại; hiển thị kết quả mới \(Cảnh báo hoặc Hợp lệ\)\. Nếu đánh giá lại lỗi, hiển thị kết quả kiểm tra gần nhất, không tự chuyển sang Hợp lệ\.<br>\(d\) `hide_status` được giữ nguyên khi SYNC đồng bộ lại; SYNC không ghi trường này\.<br>**INVOIC\-BR\-003:** Chỉ được thao tác trên hóa đơn thuộc tài khoản thuế mà người dùng có quyền quản lý\.<br>**Yêu cầu hiển thị:** Hiển thị trạng thái hóa đơn, nội dung cảnh báo và kết quả kiểm tra theo danh mục, nội dung và quy ước màu được quy định trong BRD và do module sở hữu kết quả cung cấp.<br>**AC\-02:** Sau khi ẩn, `tthai` và `ttxly` không thay đổi\.<br>**AC\-03:** Từ chối xác nhận → vẫn hiển thị *Cảnh báo*\.<br>**AC\-04:** Chưa chọn hóa đơn → thông báo; không thay đổi dữ liệu\.<br>**AC\-05: **Chọn Hiện cảnh báo → Hiển thị lại kết quả kiểm tra của hóa đơn\.<br>**AC\-06:** Đồng bộ lại hóa đơn \(SYNC\) không làm mất `hide_status`\.|

#### Đặc tả giao diện

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=ZDgyZjE2NjdiZDA2NjMwOWM0YTRlZGM0MjY5NjJlMWRfOGRhZjk2NjlmOTQ0MGE0NDkxMzRjMTBjZGNlOGViZjhfSUQ6NzcxNzkzMTU3NDM4MTA3MjEzNF8xNzk3ODkyNzQ1OjE3OTc5NzkxNDVfVjM)

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=OTMxNTViYjY5ZTJhY2FhNGYwODk4OGI0N2ViODBmNTVfNTgxNTQ3YmM1YjM5NmQzOTVjY2RjNDQ2YzQ5OTAyOTdfSUQ6NzcxNzkzMTYzMjM1ODg3MDc4OF8xNzk3ODkyNzQ1OjE3OTc5NzkxNDVfVjM)

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=YmE1OWU1MGMwMDk1ZTQ0OWE1NjNkZWZjNGUwYTIxMGVfZDRhODg0MmNmMmE1NTc5NDRjMWE2YTcxMjU0ZmJjMTdfSUQ6NzcxNzkzMTc3MDYzNjcxNzg0MV8xNzk3ODkyNzQ1OjE3OTc5NzkxNDVfVjM)

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=MGYxMjBkY2RhOTRlNTUxMDZiZjQzNjE1MmVlMzIwMzVfNjkxZDNhY2FlMTVlZGY4ZGFkNGJiYTRmYWNlN2NiZjhfSUQ6NzcxNzkzNDM4NjczNzM1MjQ1N18xNzk3ODkyNzQ1OjE3OTc5NzkxNDVfVjM)

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=Yjc2ZjUyYjUyYjM3ODE1OGM2ZWVjOTlkMTY0MWNiYzZfMDFkMDkwZDZkMzc4MzhlYzZjMTE1YzI3OGYzZTUxYjRfSUQ6NzcxNzkzNDM4ODcwMDI3MDM1MF8xNzk3ODkyNzQ1OjE3OTc5NzkxNDVfVjM)

## INVOIC\-FR\-012: Xem thông tin liên quan của hóa đơn

|Thuộc tính|Mô tả chi tiết|
|---|---|
|**Mã chức năng**|INVOIC\-FR\-012|
|**Tên chức năng**|Xem thông tin liên quan của hóa đơn|
|**Mô tả ngắn**|Cho phép người dùng xem nhanh danh sách hóa đơn liên quan và xem nhanh thông tin thông báo 04/SS của hóa đơn đang xem\.|
|**Trigger**|EU truy cập màn hình danh sách hóa đơn và nhấn vào trạng thái hóa đơn\.|
|**Pre\-conditions**|1\. EU đã đăng nhập và có quyền xem hóa đơn\. <br>2\. Thông tin hóa đơn liên quan đã được đồng bộ vào hệ thống \(nếu có\)\.|
|**Luồng chính**|**Bước 1:** EU truy cập màn hình danh sách hóa đơn\. <br>**Bước 2:** EU xem thông tin 04/SS nếu có trong cột Thông tin liên quan hoặc chọn vào Thông tin liên quan để xem nhanh 04/SS\. <br>**Bước 3:** Hệ thống hiển thị thông tin ngắn gọn 04/SS nếu có: ngày thông báo, tính chất, lý do, tình trạng tiếp nhận CQT\.<br>**Bước 4:** Tại hóa đơn có trạng thái thay thế, điều chỉnh, bị thay thế hoặc bị điều chỉnh, EU nhấn vào trạng thái tương ứng để xem danh sách hóa đơn liên quan\. <br>**Bước 5:** Hệ thống hiển thị danh sách hóa đơn liên quan đã được đồng bộ vào hệ thống\. |
|**Luồng thay thế**|**AF\-01 – Xem thông báo 04/SS từ thông tin liên quan: **Người dùng nhấn **Thông tin liên quan** tại hóa đơn → hệ thống hiển thị nhanh thông tin thông báo 04/SS liên quan đến hóa đơn, bao gồm cả hóa đơn có trạng thái **Đã bị hủy**\.<br>**AF\-02 – Đóng thông tin xem nhanh hoặc danh sách hóa đơn liên quan: **Người dùng đóng cửa sổ/popup xem nhanh → hệ thống đóng phần thông tin đang hiển thị và quay lại màn hình trước đó; dữ liệu hóa đơn không thay đổi\.|
|**Luồng ngoại lệ**|**EX\-01 – Không có hóa đơn liên quan: **Khi người dùng nhấn vào trạng thái hóa đơn liên quan nhưng hệ thống không có hóa đơn liên quan đã được đồng bộ → hiển thị thông báo không có dữ liệu hóa đơn liên quan\.<br>**EX\-02 – Không tải được thông tin liên quan: **Hệ thống không thể truy xuất thông tin 04/SS hoặc danh sách hóa đơn liên quan do lỗi kết nối hoặc hết thời gian xử lý → hiển thị thông báo lỗi chung, cho phép người dùng đóng cửa sổ xem nhanh\.|
|**Post\-conditions**|Thông tin hóa đơn liên quan hoặc thông tin 04/SS được hiển thị để EU xem\.|
|**Phản hồi hệ thống**|Hệ thống hiển thị danh sách hóa đơn liên quan đã đồng bộ và thông tin 04/SS tương ứng khi người dùng thực hiện xem nhanh\.|
|**Quy tắc nghiệp vụ**|**Yêu cầu xem thông tin liên quan:** Cho phép xem nhanh thông tin 04/SS, kể cả thông báo liên quan hóa đơn đã bị hủy, và danh sách hóa đơn thay thế/điều chỉnh/bị thay thế/bị điều chỉnh đã có dữ liệu liên kết trong hệ thống.<br>**Yêu cầu hiển thị:** Hiển thị trạng thái hóa đơn, nội dung cảnh báo và kết quả kiểm tra theo danh mục, nội dung và quy ước màu được quy định trong BRD và do module sở hữu kết quả cung cấp.<br>|**AC\-01: **Khi EU nhấn **Thông tin liên quan** tại hóa đơn, hệ thống hiển thị nhanh thông tin thông báo 04/SS liên quan đến hóa đơn đó\.<br>**AC\-02: **Thông tin 04/SS hiển thị bao gồm các nội dung: **Ngày thông báo, Tính chất, Lý do, Tình trạng tiếp nhận CQT**\.<br>**AC\-03: **Hệ thống vẫn hiển thị thông báo 04/SS liên quan hóa đơn có trạng thái **Đã bị hủy** khi EU thực hiện xem nhanh thông tin liên quan\.<br>**AC\-04: **Khi EU nhấn vào trạng thái hóa đơn **Thay thế, Điều chỉnh, Bị thay thế hoặc Bị điều chỉnh**, hệ thống hiển thị nhanh danh sách hóa đơn liên quan tương ứng\.<br>**AC\-05: **Khi không có hóa đơn liên quan đã được đồng bộ, hệ thống hiển thị thông báo cho EU biết không có dữ liệu hóa đơn liên quan\.<br>**AC\-06: **EU có thể đóng phần thông tin xem nhanh hoặc danh sách hóa đơn liên quan và quay lại màn hình trước đó; thao tác này không làm thay đổi dữ liệu hóa đơn\.|

#### Đặc tả giao diện

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=OTlmNTgxMmExMTY0ZjE2Y2E0OGI1ODUyMDE2MzcyYzVfNWFmNTgwMGYyNzY4Mzc5ZTMxN2FkZTE4MmQ4OWNmZGRfSUQ6NzcxNzkzNTAzOTYyNjg3NDYyOF8xNzk3ODkyNzQ1OjE3OTc5NzkxNDVfVjM)

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=MDM1NTQyMjUzZTFjZTIzZTk4ODg4MDI3YmU4NGFiMTFfNzA4YmIwMWU3MTQ5YjlhODgxM2JjZTdiNzc5M2RlYTVfSUQ6NzcxNzkzNTA5NzY2NzcxODkxOF8xNzk3ODkyNzQ1OjE3OTc5NzkxNDVfVjM)

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=ZjQ3MmMwNGM1MWFhNWM2MzNiYjhhNTlmZDliMjA3ZTFfODYxZTMzNmM3MzNkNzkyNGQwOWNjMGE1Mzg3NWRkMTlfSUQ6NzcxNzkzNTIxNjUwOTE5Mzk4OV8xNzk3ODkyNzQ1OjE3OTc5NzkxNDVfVjM)

## INVOIC\-FR\-013: Đồng bộ hóa đơn ngay

|Thuộc tính|Mô tả chi tiết|
|---|---|
|**Mã / Tên**|INVOIC\-FR\-013 \(UC\-013\) – Đồng bộ hóa đơn ngay|
|**Mô tả ngắn**|EU chủ động yêu cầu đồng bộ theo khoảng ngày cho một luồng hóa đơn\. INVOIC kiểm tra điều kiện nghiệp vụ, gọi SYNC và hiển thị tiến độ, kết quả\.|
|**Trigger**|EU nhấn **Đồng bộ ngay** tại danh sách hóa đơn\.|
|**Vai trò**|Admin, Agent, Kế toán viên trong phạm vi MST được gán\.|
|**Pre\-conditions**|Tài khoản thuế có phiên CQT hợp lệ; luồng tương ứng đang bật trên TAXACC\.|
|**Luồng chính**<br>|**B1:** EU mở hộp thoại; mặc định lấy tài khoản, chiều và loại hóa đơn đang chọn trên danh sách\.<br>**B2:** EU chọn Tài khoản, Khoảng thời gian \(Tự động tính Từ ngày – Đến ngày tương ứng\)/Từ ngày – Đến ngày, Loại hóa đơn \(luồng\) đồng bộ và Phạm vi \(Danh sách / Chi tiết / XML\)\.<br>**B3:** EU xác nhận\.<br>**B4:** INVOIC kiểm tra theo BR\-019\.<br>**B5:** INVOIC gửi thông tin và yêu cầu đồng bộ cho SYNC\.<br>**B6:** Nhận mã job ngay; hiển thị tiến độ theo chunk/pha qua API trạng thái\.<br>**B7:** Khi kết thúc, hiển thị kết quả, thống kê thiếu chi tiết/XML/không tải được và làm mới danh sách\.|
|**Luồng thay thế**|**AF\-01:** Đóng hộp thoại khi job đang chạy → job vẫn chạy, theo dõi ở Lịch sử đồng bộ\.<br>**AF\-02:** Chọn nhiều loại hóa đơn → gửi mỗi loại một yêu cầu riêng\.|
|**Luồng ngoại lệ**|**EX\-01:** Từ ngày \> Đến ngày, hoặc có ngày tương lai → từ chối\.<br>**EX\-02:** Từ ngày trước ngày bắt đầu của luồng → từ chối\.<br>**EX\-04:** Chưa có phiên CQT → từ chối, hướng dẫn đăng nhập lại\.<br>**EX\-05:** SYNC báo trùng job → hiển thị job hiện có\.<br>**EX\-06:** SYNC từ chối kỹ thuật → hiển thị tham số lỗi\.<br>**EX\-07:** Chờ phiên giữa chừng → hướng dẫn đăng nhập lại\.<br>**EX\-08:** Hết hạn mức \(`QUOTA_EXCEEDED`\) → chỉ áp dụng khi Phạm vi = Danh sách \(hóa đơn mới\); thông báo, giữ phần đã tải\.|
|**Post\-conditions**|Có job; `last_sync_date` không đổi; dữ liệu người dùng không bị ghi đè\.|
|**Quy tắc nghiệp vụ**|**INVOIC\-BR\-003:** Người dùng chỉ được chọn và đồng bộ hóa đơn thuộc các tài khoản thuế mình có quyền quản lý\.<br>**INVOIC\-BR\-019:** Khởi tạo đồng bộ qua SYNC:<br>- \(a\) INVOIC lấy thông tin tài khoản thuế, trạng thái kết nối CQT, cấu hình luồng đồng bộ và ngày bắt đầu đồng bộ từ TAXACC\.<br>- \(b\) Chỉ hiển thị các loại hóa đơn có luồng đồng bộ đang được bật tại TAXACC\.<br>- \(c\) Kiểm tra điều kiện trước khi gửi yêu cầu: Từ ngày không lớn hơn Đến ngày; hai ngày không nằm trong tương lai; Từ ngày không nhỏ hơn ngày bắt đầu đồng bộ đã cấu hình; tài khoản thuế có trạng thái kết nối CQT hợp lệ\.<br>- \(d\) Tham số yêu cầu gồm module gọi, người yêu cầu, tài khoản thuế, loại hóa đơn, khoảng ngày hoặc tập bộ khóa hóa đơn và phạm vi dữ liệu cần đồng bộ\.<br>- \(e\) Khi chọn nhiều loại hóa đơn, gửi yêu cầu riêng cho từng loại\.<br>**Yêu cầu tích hợp theo dõi job:** Hiển thị mã job, trạng thái, tiến độ và thống kê theo dữ liệu SYNC trả về; nếu trùng job đang chạy/chờ thì hiển thị job hiện có; không tự suy luận kết quả đồng bộ.<br>**Yêu cầu cập nhật dữ liệu:** Sau khi nhận thông báo dữ liệu đã được SYNC ghi nhận, làm mới dữ liệu tương ứng đang hiển thị; INVOIC không duy trì bản sao độc lập của dữ liệu nguồn.<br>**AC\-02:** Vi phạm bất kỳ điều kiện BR\-019 → không gọi SYNC\.<br>**AC\-03:** Chỉ chọn được loại hóa đơn \(luồng\) mà tài khoản đang bật đồng bộ\.<br>**AC\-04:** Khoảng ngày \> 31 ngày vẫn gửi được, không cảnh báo\.<br>**AC\-05:** Yêu cầu trùng → không tạo job thứ hai, hiển thị job cũ\.<br>**AC\-06:** Hoàn tất một phần → không hiển thị thành công toàn phần\.<br>**AC\-07:** Đồng bộ thủ công không đổi `last_sync_date`\.<br>**AC\-08:** Chỉ chọn được tài khoản trong phạm vi quyền\.<br>**AC\-09:** Chọn Khoảng thời gian: tự động tính Từ ngày, Đến ngày tương ứng\.|

#### Đặc tả giao diện

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=ZWFiYjUzMzRjZjdlZGRhMjRhODg4MmQzNWM2ZDU3M2NfOWY2M2M0YTRiZDcwODJmNjUyOTZiMDM0Y2NhYmNmNDBfSUQ6NzcxNzkzNzA3MTIxMzU0NzI4MV8xNzk3ODkyNzQ1OjE3OTc5NzkxNDVfVjM)

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=MDdkMzU2MjVlZTljODhmYzg4MjMxMTU4YjQzZDUyMzFfNWZiMTUyZjM5NmExODYwMDk5ZTQyNzFlMmNjMTYyOTlfSUQ6NzcxNzkzNzA3MDQyOTIxMjQyN18xNzk3ODkyNzQ1OjE3OTc5NzkxNDVfVjM)

**Nhập yêu cầu đồng bộ**

|Trường|Kiểu|Bắt buộc|Quy tắc|
|---|---|---|---|
|Tài khoản thuế|Dropdown|Có|Chỉ MST được phân quyền và có phiên hợp lệ|
|Chiều / Loại hóa đơn|Dropdown|Có|Mua vào/Bán ra/Mua vào MTT/Bán ra MTT|
|Khoảng thời gian|Dropdown|\-|Hôm nay; Tuần này/trước; Tháng này/trước; Quý này/trước; Năm này/trước; 6 tháng đầu/cuối năm; Tháng 1 đến Tháng 12; Quý I đến IV|
|Từ ngày / Đến ngày|Date|Có|Từ ≤ Đến; không tương lai; không trước ngày bắt đầu luồng|
|Phạm vi|Select|Có|Danh sách / Chi tiết / XML|

**Kết quả đồng bộ**

|Cột|Mô tả|
|---|---|
|STT|Số thứ tự |
|Loại hóa đơn|Loại hóa đơn \(luồng\) đồng bộ|
|Từ ngày |Ngày bắt đầu đồng bộ|
|Đến ngày|Ngày kết thúc đồng bộ|
|Số lượng hóa đơn|Số lượng hóa đơn đồng bộ được|
|Kết quả đồng bộ|Trạng thái xử lý và kết quả đồng bộ \(cập nhật liên tục theo kết quả SYNC trả về\)|
|Lý do|Lý do chi tiết nếu đồng bộ không thành công|

# 3\. Yêu cầu phi chức năng

|Mã NFR|Nhóm|Yêu cầu|FR áp dụng|
|---|---|---|---|
|NFR\-01|Hiệu năng|Tìm kiếm/lọc phản hồi nhanh trên tập hóa đơn lớn; tải ZIP hàng loạt ổn định với 100 hóa đơn\. Mục tiêu ưu tiên đồng bộ chi tiết ≤ 5 giây\.|FR\-001, 002, 004, 009|
|NFR\-02|Độ tin cậy|Không mất hoặc ghi đè dữ liệu kế toán \(kê khai, nhãn, ghi chú, `hide_status`\) khi đồng bộ lại hoặc khi lỗi giữa chừng; thao tác hàng loạt báo rõ kết quả từng hóa đơn\.|FR\-004 → FR\-011|
|NFR\-03|Nhất quán|Chiều/loại hóa đơn và số liệu kê khai nhất quán giữa INVOIC và REPORT\.|FR\-001, 006|
|NFR\-04|Bảo mật|Phân quyền theo MST; tệp đính kèm mã hóa khi lưu, chặn tệp thực thi; chỉ người có quyền mới xem/tải tệp và XML/PDF hóa đơn\.|FR\-001, 002, 004, 007, 011, 013|
|NFR\-05|Khả năng sử dụng|Giữ tên nút và vị trí thao tác chính như v1; thông báo lỗi/cảnh báo rõ nguyên nhân và cách khắc phục\.|FR\-001 → FR\-013|
|NFR\-06|Tương thích|Hỗ trợ Chrome, Firefox; in/xem trước dùng lệnh in của trình duyệt\.|FR\-001 → FR\-013|

