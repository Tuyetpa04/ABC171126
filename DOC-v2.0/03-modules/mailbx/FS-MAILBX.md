# FS\-MAILBX

# FUNCTIONAL SPECIFICATION \(FS\)

## Module MAILBX – Hộp thư nhận hóa đơn \(mSMI 2\.0\)

|XEM XÉT VÀ PHÊ DUYỆT|||
|---|---|---|
||**Tên và chức vụ**|**Ngày**|
|Tạo bởi|BA|25/11/2026|
|Xét duyệt bởi|||

**Lịch sử thay đổi**

|**Phiên bản**|**Ngày**|**Mô tả thay đổi**|**Người thực hiện**|**Trạng thái**|
|---|---|---|---|---|
|v1\.0|25/11/2026|Tạo mới, dựa trên BRD\-MAILBX v1\.0|BA|Draft|

---

## 1\. Tổng quan

### 1\.1\. Mục đích

Đặc tả chức năng module MAILBX của mSMI 2\.0: kết nối hộp thư, quét thư, bóc tách hóa đơn từ XML hoặc ZIP, chống trùng, xem thư và xem lịch sử đồng bộ\. Mỗi FR bám một FR trong BRD\-MAILBX v1\.0\.

### 1\.2\. Phạm vi

|**Trong phạm vi**|**Ngoài phạm vi**|
|---|---|
|Tài khoản hộp thư \(Gmail mật khẩu ứng dụng, IMAP/SSL\)|Đăng nhập Gmail bằng Google \(OAuth2\)|
|Quét 5 phút một lần, lọc thư theo tệp và theo MST|Quét thư mục spam|
|Bóc tách XML, giải nén ZIP, chống trùng, tính bản quyền|Nút chạy một lần quét|
|Hộp thư đến, xem PDF, mở XML, tải tệp gốc|Bộ lọc khoảng ngày ở hộp thư đến|
|Lịch sử đồng bộ|Gửi email thông báo khi Mất kết nối|
|Cung cấp PDF từ email làm mẫu in cho INVOIC|Xem, lọc, in, gán nhãn, gán ngày kê khai \(module INVOIC\)|
||Đồng bộ từ Cổng HĐĐT \(module TAXACC\)|
||Nội dung quy tắc rủi ro \(module RISK\)|

### 1\.3\. Tài liệu tham chiếu

|**Tài liệu**|**Ghi chú**|
|---|---|
|BRD\-MAILBX v1\.0|Use case, FR, BR gốc \(MAILBX\-BR\-001 đến BR\-013\)|
|DOC\-04, 05, 06, 07 của MAILBX |Rule, use case, SRS, tiêu chí nghiệm thu cũ\. Cần đồng bộ theo BRD v1\.4|
|as\-is FE `07-hop-thu.md`, `03-quy-tac-va-trang-thai/09-email-tai-khoan-va-quan-tri.md`|Màn hình và validation hiện hành|
|HDSD mSMI v1, mục Hộp thư|Chu kỳ 5 phút, xóa tài khoản, lọc thư theo MST, ưu tiên PDF từ email|

### 1\.4\. Các từ viết tắt và thuật ngữ

|**Từ viết tắt / Thuật ngữ**|**Giải thích**|
|---|---|
|EU|Người dùng cuối \(kế toán viên, quản trị viên đơn vị\)|
|Hộp thư|Tài khoản email dùng để nhận hóa đơn|
|Mật khẩu ứng dụng|Mật khẩu 16 ký tự của Gmail sau khi bật xác minh 2 bước|
|IMAP|Giao thức đọc thư\. Cổng mặc định 993, SSL|
|MST quản lý|MST của các tài khoản thuế đơn vị đang quản lý trong mSMI|
|Khóa hóa đơn|MST người bán, mẫu số, ký hiệu, số hóa đơn|
|hệ thống quét|Tiến trình nền quét hộp thư mỗi 5 phút|
|Mất kết nối|Trạng thái hộp thư khi quét lỗi xác thực|
|CQT|Cơ quan thuế|

---

## 2\. Yêu cầu chức năng \(Functional Requirements\)

### 2\.1\. Nhóm Tài khoản hộp thư

#### MAILBX\-FR\-001 — Cấu hình và xác thực hộp thư

|**Thuộc tính**|**Mô tả chi tiết**|
|---|---|
|**Mã chức năng**|MAILBX\-FR\-001|
|**Tên chức năng**|Cấu hình và xác thực hộp thư|
|**Mô tả ngắn**|EU xem danh sách, thêm, sửa, xóa hộp thư\. Kiểm tra kết nối trước khi lưu\. Hộp thư mặc định liên kết tới tất cả MST quản lý|
|**Trigger**|EU mở menu **Hộp thư → Danh sách tài khoản**|
|**Vai trò / Quyền hạn**|EU có tài khoản, bản quyền và được phân quyền sử dụng hệ thống|
|**Pre\-conditions**|EU đã đăng nhập mSMI\. Với Gmail: đã bật xác minh 2 bước và tạo mật khẩu ứng dụng|
|**Luồng chính — Thêm hộp thư**|**Bước 1:** EU mở danh sách tài khoản, chọn **\[Thêm\]**\.<br>**Bước 2:** Hệ thống hiển thị form, EU chọn loại hộp thư: Gmail hoặc Email Server\.<br>**Bước 3:** Gmail: hệ thống gợi ý host `imap.gmail.com`, cổng 993, SSL bật\. EU nhập tên tài khoản, địa chỉ Gmail, mật khẩu ứng dụng 16 ký tự, ngày bắt đầu đồng bộ\. Email Server: EU nhập thêm host, cổng \(mặc định 993\), SSL, tên đăng nhập, mật khẩu\.<br>**Bước 4:** EU chọn **\[Kiểm tra kết nối\]**\. Hệ thống thử đăng nhập tới máy chủ thư\.<br>**Bước 5:** Thành công: hệ thống hiển thị «Kết nối thành công»\.<br>**Bước 6:** EU chọn **\[Lưu\]**\. Hệ thống mã hóa mật khẩu, lưu hộp thư, đưa vào lịch quét 5 phút một lần và liên kết với tất cả MST quản lý\.<br>**Bước 7:** Hệ thống cập nhật danh sách tài khoản|
|**Luồng chính — Sửa**|**Bước 1: **EU chọn một hộp thư, **\[Chỉnh sửa\]**<br>**Bước 2: **Hệ thống hiển thị form chứa thông tin cấu hình của email\.<br>**Bước 3:** EU đổi thông tin\.<br>**Bước 4:** EU chọn **\[Kiểm tra kết nối\]**\. Hệ thống thử đăng nhập tới máy chủ thư\.<br>**Bước 5:** Thành công: hệ thống hiển thị «Kết nối thành công»\.<br>**Bước 6:** EU chọn **\[Lưu\]**\. Hệ thống lưu thông tin thay đổi\.<br>**Bước 7:** Hệ thống cập nhật danh sách tài khoản|
|**Luồng chính — Xóa**|**Bước 1:** EU chọn hộp thư, **\[Xóa\]**\.<br>**Bước 2:** Hệ thống cảnh báo: xóa hộp thư sẽ xóa hóa đơn chỉ có nguồn email và tệp đính kèm từ hộp thư\. Hóa đơn đã có từ CQT được giữ lại\.<br>**Bước 3:** EU xác nhận\. Hệ thống xóa hộp thư, hóa đơn chỉ có nguồn email và tệp đính kèm từ hộp thư\.<br>**Bước 4:** Với hóa đơn có nguồn CQT, hệ thống gỡ tệp XML/PDF gắn từ email, mẫu in quay về mẫu của CQT|
|**Luồng ngoại lệ**|**EX\-01 – Bước 4:** Kiểm tra kết nối thất bại → hiển thị «Không thể kết nối tới máy chủ thư điện tử\. Vui lòng kiểm tra lại tài khoản, mật khẩu ứng dụng hoặc cài đặt IMAP», không cho lưu\.<br>**EX\-02 – Bước 6:** Địa chỉ email sai định dạng → báo «Email không hợp lệ», không lưu\.<br>**EX\-03 – Bước 6:** Thiếu trường bắt buộc → báo lỗi, không lưu|
|**Luồng thay thế**|**AF\-01:** EU chọn **\[Đóng\]/\[Hủy\]** → đóng form, không lưu\.<br>**AF\-02:** EU không xác nhận khi xóa → không xóa gì|
|**Post\-conditions**|Hộp thư hợp lệ được lưu, mật khẩu đã mã hóa, đang trong lịch quét\. Sau xóa: hộp thư và dữ liệu theo MAILBX\-BR\-006 không còn|
|**Phản hồi hệ thống**|Thành công: thông báo và cập nhật danh sách\. Thất bại: lỗi tương ứng, giữ nguyên dữ liệu đang nhập|
|**Hiển thị trạng thái**|Danh sách hiển thị trạng thái «Mất kết nối» khi quét lỗi xác thực\. EU sửa mật khẩu rồi quét lại \(BR\-013\)|
|**Quy tắc nghiệp vụ**|**BR\-001:** Gmail dùng mật khẩu ứng dụng, Email Server dùng IMAP/SSL cổng 993, không hỗ trợ OAuth2\. Có Kiểm tra kết nối trước khi lưu\. Mật khẩu mã hóa khi lưu\.<br>**BR\-006:** Xóa hộp thư xóa hóa đơn chỉ có nguồn email và tệp đính kèm\. Hóa đơn có nguồn CQT không bị xóa\. Có cảnh báo và xác nhận\.<br>**BR\-012:** Không gán email cho từng MST, hộp thư liên kết tất cả MST quản lý\.<br>**BR\-013:** Lỗi xác thực khi quét → trạng thái Mất kết nối, ghi nhật ký, giữ hộp thư, không gửi email|
|**Tiêu chí chấp nhận \(AC\)**|**AC\-01:** Kiểm tra kết nối thành công mới cho lưu\.<br>**AC\-02:** Kiểm tra kết nối thất bại thì không lưu\.<br>**AC\-03:** Mật khẩu lưu dạng mã hóa, không hiển thị lại nguyên văn\.<br>**AC\-0****4****:** Form không có trường chọn MST\. Hộp thư áp dụng cho mọi MST quản lý\.<br>**AC\-0****5****:** Xóa có cảnh báo\. Không xác nhận thì không xóa\.<br>**AC\-0****6****:** Sau xóa, hóa đơn chỉ có nguồn email và tệp từ hộp thư không còn\. Hóa đơn có nguồn CQT còn, mẫu in là mẫu CQT\.<br>**AC\-0****7****:** Lỗi xác thực khi quét → danh sách hiện «Mất kết nối»|

**Mô tả giao diện**

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=NWMxMzFjZGE1MmQ4ZjhkZWYzMjlhNzkzZjFmNjNmM2JfYTIzNmI5ZGJjM2Y4YTFiZWRkMjFjNTc5ZGIzMGMwYWNfSUQ6NzcxMjI5ODI4MTg4MzIwOTQ3OF8xNzk2MzU3Mjg0OjE3OTY0NDM2ODRfVjM)

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=Zjc3YTI5YzNiNjc4OTUzMDhkMWZkNGYxMjU5YmVkMTVfZjAxOWNlZWU1YWM4NmEzNzZhZTVlZThiOWNiMTc2Y2NfSUQ6NzcxMjI5ODY2MjEwMTAyODYxOV8xNzk2MzU3Mjg0OjE3OTY0NDM2ODRfVjM)

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=OTM4ZGQ4NDE4NDk5MDNkNWM5N2JlOWI3M2I3MzgzOGNfMGE2OWM0NzFlODE3MTE2MWEzNmRkNTJiZDU0OTYzYmNfSUQ6NzcxMjI5ODczNDgwMTAxNDUzM18xNzk2MzU3Mjg0OjE3OTY0NDM2ODRfVjM)

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=NzI2YzNlMzMxNjIwOTE2M2YzODhlYmM4ZWUwNGM4MTdfZTJlMWZkOTJiMDEzODBlMDIzNTM2YzQ5MWFkY2Y3YjBfSUQ6NzcxMjI5ODczNDM1MjE1ODQ4MF8xNzk2MzU3Mjg0OjE3OTY0NDM2ODRfVjM)

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=YjgxZDM0NWNlZWM3YjhkMmI4MGMwOWY4YmIyNGEzMmZfZDJhYjBkMWM0YzU1MGFiYzU0ZDM1MDExNzE5ZWRlMjJfSUQ6NzcxMjI5ODczMzc0Mzk2ODAxNl8xNzk2MzU3Mjg0OjE3OTY0NDM2ODRfVjM)



|**Mục / Component**|**Kiểu trường**|**Bắt buộc**|**Chi tiết**|
|---|---|---|---|
|Loại hộp thư|Tab hoặc dropdown||Gmail / Email Server|
|Tên tài khoản|Text|Có||
|Địa chỉ email|Text|Có|Kiểm tra định dạng email|
|Mật khẩu|Password|Có|Gmail: mật khẩu ứng dụng 16 ký tự|
|Host IMAP|Text||Gmail: mặc định `imap.gmail.com`\. Email Server: EU nhập|
|Cổng|Number||Mặc định 993|
|SSL|Checkbox||Mặc định bật|
|Ngày bắt đầu đồng bộ|Date||hệ thống quét thư từ ngày này\. |
|Nút Kiểm tra kết nối|Button|||
|Nút Lưu / Hủy|Button|||
|Cột trạng thái trong danh sách|Badge||Đang hoạt động / Mất kết nối\. |

---

### 2\.2\. Nhóm Quét và bóc tách

#### MAILBX\-FR\-002 — Quét nền và lọc thư

|**Thuộc tính**|**Mô tả chi tiết**|
|---|---|
|**Mã chức năng**|MAILBX\-FR\-002|
|**Tên chức năng**|Quét nền và lọc thư|
|**Mô tả ngắn**|Hệ thống quét Hộp thư đến hoặc nhãn được chỉ định mỗi 5 phút, chỉ giữ thư có hóa đơn thuộc MST quản lý; đồng thời lấy lại email đã lưu có trạng thái «Chờ xử lý» để tiếp tục xử lý|
|**Trigger**|Đến chu kỳ 5 phút của một hộp thư đang hoạt động|
|**Vai trò**|Hệ thống|
|**Pre\-conditions**|Có ít nhất một hộp thư đang hoạt động|
|**Luồng chính**|**Bước 1:** Hệ thống kết nối hộp thư\. Ghi nhật ký bắt đầu phiên\.<br>**Bước 2:** Lấy email mới chưa đọc hoặc phát sinh sau mốc đồng bộ gần nhất, tính từ ngày bắt đầu đồng bộ đã khai. **Bước 3:** Lấy lại các email đã lưu có trạng thái «Chờ xử lý» để tiếp tục xử lý bằng dữ liệu email và tệp đính kèm đã lưu; việc lấy lại độc lập với mốc đồng bộ email mới. **Bước 4:** Với email mới và email được lấy lại: đọc người gửi, người nhận, tiêu đề, ngày nhận và danh sách tệp đính kèm\.<br>**Bước 5:** Thư có tệp `.xml` \(hoặc MIME `application/xml`, `text/xml`\) hoặc `.zip` \(hoặc MIME `application/zip`, `application/x-zip-compressed`\) → chuyển FR\-003\.<br>**Bước 6:** FR-003 và FR-004 trả kết quả. Thư thuộc MST quản lý thì lưu thư \(người gửi, người nhận, tiêu đề, ngày nhận, tệp\) và gắn trạng thái bóc tách\. Thư không thuộc MST quản lý thì không lưu\.<br>**Bước 7:** Kết thúc phiên: cập nhật mốc đồng bộ gần nhất theo kết quả quét email mới, không phụ thuộc vào email còn «Chờ xử lý»; ghi số liệu vào nhật ký.|
|**Luồng ngoại lệ**|**EX\-01 – Bước 1:** Lỗi xác thực → hộp thư chuyển «Mất kết nối», ghi lỗi vào nhật ký, bỏ qua hộp thư này trong phiên\. Hộp thư vẫn được giữ\.<br>**EX\-02 – Bước 4:** Thư không có `.xml`/`.zip` \(chỉ có PDF, ảnh\) → bỏ qua, chỉ đếm nhật ký\.<br>**EX\-03 – Bước 5:** Thư thuộc MST quản lý nhưng XML lỗi → ghi lỗi bóc tách|
|**Luồng thay thế**|**AF\-01:** Hộp thư vừa sửa mật khẩu thành công → trở lại «Đang hoạt động», quét tiếp ở chu kỳ sau|
|**Post\-conditions**|Thư thuộc MST quản lý có trong Hộp thư đến\. Hóa đơn bóc được ở kho hóa đơn\. Phiên có nhật ký|
|**Quy tắc nghiệp vụ**|**BR\-002:** Chỉ bóc tách thư có `.xml` hoặc `.zip`\.<br>**BR\-007:** Quét 5 phút một lần, từ ngày bắt đầu đồng bộ\.<br>**BR\-009:** Chỉ hiển thị và đồng bộ thư có hóa đơn bán ra hoặc mua vào của MST quản lý\. Thư không thỏa bỏ hẳn, chỉ đếm nhật ký\. Thư chỉ có PDF không đồng bộ|
|**Tiêu chí chấp nhận \(AC\)**|**AC\-01:** Thư có XML hợp lệ của MST quản lý xuất hiện ở Hộp thư đến và có hóa đơn trong kho\.<br>**AC\-02:** Thư chỉ có PDF hoặc ảnh không xuất hiện ở Hộp thư đến, không tạo hóa đơn\.<br>**AC\-03:** Thư có XML nhưng MST người bán và người mua đều không phải MST quản lý không xuất hiện, được đếm vào nhật ký\.<br>**AC\-04:** Chu kỳ quét 5 phút\.<br>**AC-05:** Thư mới cũ hơn ngày bắt đầu đồng bộ không được lấy.<br>**AC-06:** Email đã lưu có trạng thái «Chờ xử lý» được lấy lại ở phiên quét tiếp theo, kể cả khi email không mới hơn mốc đồng bộ gần nhất.|

---

#### MAILBX\-FR\-003 — Giải nén ZIP và đọc XML

|**Thuộc tính**|**Mô tả chi tiết**|
|---|---|
|**Mã chức năng**|MAILBX\-FR\-003|
|**Tên chức năng**|Giải nén ZIP và đọc XML|
|**Mô tả ngắn**|Giải nén ZIP, kiểm tra XML đúng thông điệp hóa đơn, trích dữ liệu hóa đơn, xác định MST có thuộc MST quản lý hay không|
|**Trigger**|FR\-002 chuyển thư có `.xml` hoặc `.zip`|
|**Vai trò**|Hệ thống|
|**Luồng chính**|**Bước 1:** Tệp `.zip`: giải nén tự động \(bộ nhớ đệm hoặc thư mục tạm\), duyệt mọi thư mục, lấy mọi `.xml`\. Tệp `.xml`: xử lý trực tiếp\.<br>**Bước 2:** Với mỗi XML, kiểm tra thẻ gốc là `<HDon>`, `<Invoice>`\.<br>**Bước 3:** Đọc MST người bán, tên và địa chỉ người bán; mẫu số \(`khmshdon`\), ký hiệu \(`khhdon`\), số hóa đơn \(`shdon`\), ngày lập \(`tdlap`\); MST và thông tin người mua; mã tra cứu; chữ ký số \(Certificate Subject, Serial, Signing Time\); dòng hàng \(tên, ĐVT, số lượng, đơn giá, thành tiền, thuế suất\); tổng tiền chưa thuế, tiền thuế, tổng thanh toán\.<br>**Bước 4:** So MST người bán và MST người mua với MST quản lý\.<br>**Bước 5:** Chuyển hóa đơn thỏa sang FR\-004\. Gắn PDF cùng thư, nếu có, vào hóa đơn tương ứng\.|
|**Luồng ngoại lệ**|**EX-01 – Bước 1:** ZIP có mật khẩu hoặc tệp hỏng → ghi lỗi bóc tách vào nhật ký. EU có thể tải tệp gốc để kiểm tra; hệ thống không hỗ trợ xử lý thủ công hoặc nhập hóa đơn từ ZIP lỗi. Hóa đơn được bổ sung khi đồng bộ từ CQT.<br>**EX\-02 – Bước 2:** XML sai thông điệp hóa đơn → ghi lỗi «File XML sai cấu trúc hóa đơn điện tử», giữ tệp\.<br>**EX\-03:** Một ZIP có nhiều XML, một số hỏng → hóa đơn hợp lệ vẫn được xử lý, XML hỏng ghi lỗi riêng\. |
|**Post\-conditions**|Mỗi XML hợp lệ thuộc MST quản lý đã sẵn sàng cho FR\-004\. Lỗi được ghi vào nhật ký|
|**Quy tắc nghiệp vụ**|**BR\-003:** ZIP giải nén tự động\. XML theo NĐ 123, TT 78, thẻ gốc `<HDon>`, `<Invoice>` hoặc QĐ 1450\.<br>**BR\-009:** như FR\-002|
|**Tiêu chí chấp nhận \(AC\)**|**AC\-01:** ZIP chứa 3 XML và 3 PDF → nhận diện 3 hóa đơn, mỗi hóa đơn gắn XML và PDF tương ứng\.<br>**AC-02:** ZIP có mật khẩu → ghi lỗi bóc tách, không tạo hóa đơn; EU tải được tệp ZIP gốc để kiểm tra.<br>**AC\-03:** XML sai thông điệp → ghi lỗi, không tạo hóa đơn\.<br>**AC\-04:** Hóa đơn có người bán là MST quản lý được gắn chiều bán ra; có người mua là MST quản lý được gắn chiều mua vào|

---

#### MAILBX\-FR\-004 — Khử trùng hóa đơn, tính bản quyền, gắn PDF

|**Thuộc tính**|**Mô tả chi tiết**|
|---|---|
|**Mã chức năng**|MAILBX\-FR\-004|
|**Tên chức năng**|Khử trùng hóa đơn, tính bản quyền, gắn PDF|
|**Mô tả ngắn**|Tạo hóa đơn mới hoặc gắn tệp vào hóa đơn đã có, tính bản quyền, kích hoạt RISK, đặt mẫu in PDF từ email|
|**Trigger**|FR\-003 chuyển hóa đơn thuộc MST quản lý|
|**Vai trò**|Hệ thống|
|**Luồng chính**|**Bước 1:** Tìm hóa đơn theo khóa: MST người bán, mẫu số, ký hiệu, số hóa đơn\.<br>**Bước 2 – Chưa có:** kiểm tra hạn mức sử dụng. Còn hạn mức: tạo hóa đơn với nguồn «Email», lưu XML và PDF vào tệp đính kèm, tính vào hạn mức, kích hoạt `RISK-BR-001` đến `RISK-BR-006`. Hết hạn mức: không tạo hóa đơn mới, chuyển email tương ứng sang trạng thái «Chờ xử lý» và ghi nhận lý do hết hạn mức.<br>**Bước 3 – Đã có:** giữ nguyên dữ liệu hóa đơn gốc\. Bổ sung XML, PDF từ email vào tệp đính kèm\. Ghi nhận hóa đơn có thêm kênh Email\. Không ghi đè nhãn, ghi chú, trạng thái và ngày kê khai\. Không tính bản quyền thêm\.<br>**Bước ****4**** – Mẫu in:** hóa đơn đã đồng bộ từ CQT trước, sau đó nhận PDF và XML từ email → khi xem in, màn hóa đơn \(INVOIC\) hiển thị mẫu in PDF từ email thay mẫu in CQT\.<br>**Bước ****5****:** Trả kết quả cho FR\-002: «Đã tạo hóa đơn» hoặc «Đã gắn tệp»|
|**Luồng ngoại lệ**|**EX-01 – Bước 2:** Hết hạn mức sử dụng → không tạo hóa đơn mới; chuyển email tương ứng sang trạng thái «Chờ xử lý», ghi lý do hết hạn mức. Hóa đơn đã đồng bộ trước đó vẫn giữ nguyên thông tin. Email được lấy lại ở phiên quét tiếp theo theo FR-002; nếu hạn mức đã được bổ sung thì tiếp tục xử lý, nếu chưa thì tiếp tục giữ trạng thái «Chờ xử lý».<br>**EX\-02 – Bước 2:** Lỗi ghi dữ liệu → ghi lỗi vào nhật ký, không tạo hóa đơn dở dang|
|**Luồng thay thế**|**AF\-01:** Hóa đơn đã có từ email trước, CQT đồng bộ sau → không đổi mẫu in |
|**Post\-conditions**|Không có hai bản ghi trùng khóa trong cùng chiều\. Hóa đơn mới được tính bản quyền một lần|
|**Quy tắc nghiệp vụ**|**BR\-004:** khóa hóa đơn, đã có thì giữ dữ liệu gốc và gắn tệp, chưa có thì tạo và kích hoạt RISK\.<br>**BR\-009:** hai chiều tạo hai bản ghi\.<br>**BR\-010:** mẫu in PDF từ email thay mẫu CQT khi CQT đến trước\.<br>**BR-011:** trùng khóa không tính thêm hạn mức; hết hạn mức thì không tạo hóa đơn mới, chuyển email sang «Chờ xử lý» và tự động thử lại ở các phiên quét tiếp theo; hóa đơn trước đó vẫn lưu|
|**Tiêu chí chấp nhận \(AC\)**|**AC\-01:** Hóa đơn chưa có → tạo 1 bản ghi, nguồn Email, đủ XML/PDF, RISK được kích hoạt\.<br>**AC\-02:** Hóa đơn đã có từ CQT → không tạo bản ghi mới, có thêm tệp từ email, ghi nhận kênh CQT và Email\.<br>**AC\-03:** Nhãn, ghi chú, ngày kê khai của hóa đơn đã có không đổi\.<br>**AC\-04:** Hóa đơn đồng bộ từ CQT trước rồi có PDF/XML từ email → xem in hiển thị PDF từ email\.<br>**AC\-05:** Hóa đơn có từ email trước rồi CQT đồng bộ sau → xem in đổi sang mẫu CQT\. <br>**AC\-0****6****:** Hóa đơn trùng khóa không tăng số lượng bản quyền đã dùng\.<br>**AC-07:** Hết hạn mức sử dụng → không tạo hóa đơn mới, email chuyển «Chờ xử lý», hóa đơn cũ không mất.<br>**AC-08:** Khi hạn mức được bổ sung, email «Chờ xử lý» được lấy lại và xử lý thành công ở phiên quét tiếp theo.<br>**AC-09:** Khi hạn mức chưa được bổ sung, email tiếp tục giữ trạng thái «Chờ xử lý»; không tạo hóa đơn trùng hoặc tính hạn mức hai lần.|

---

#### MAILBX\-FR\-005 — Ghi nhật ký phiên quét

|**Thuộc tính**|**Mô tả chi tiết**|
|---|---|
|**Mã chức năng**|MAILBX\-FR\-005|
|**Tên chức năng**|Ghi nhật ký phiên quét|
|**Mô tả ngắn**|Mỗi phiên quét ghi một bản ghi nhật ký phục vụ tra soát|
|**Trigger**|hệ thống bắt đầu và kết thúc phiên quét của một hộp thư|
|**Luồng chính**|**Bước 1:** Khi bắt đầu, ghi thời điểm bắt đầu, trạng thái «đang xử lý»\.<br>**Bước 2:** Khi kết thúc, ghi: tổng email mới được tải về, số email có XML hoặc ZIP, số email «Chờ xử lý» được lấy lại, số hóa đơn bóc được, số hóa đơn tạo mới và số lỗi.<br>**Bước 3:** Ghi danh sách lỗi: tiêu đề thư, người gửi, thời gian nhận, lý do \(ví dụ «File ZIP có mật khẩu bảo vệ», «File XML sai cấu trúc hóa đơn điện tử», lỗi xác thực, hết bản quyền\)\.<br>**Bước 4:** Cập nhật mốc đồng bộ gần nhất theo kết quả quét email mới. Việc cập nhật mốc không phụ thuộc vào email còn «Chờ xử lý»; các email này được lấy lại ở phiên tiếp theo theo FR-002, độc lập với mốc đồng bộ.|
|**Luồng ngoại lệ**|**EX\-01:** Phiên bị lỗi xác thực → ghi lỗi, trạng thái lỗi, vẫn ghi nhật ký \(BR\-013\)|
|**Post\-conditions**|Có một bản ghi nhật ký cho mỗi phiên|
|**Quy tắc nghiệp vụ**|**BR\-005:** nội dung nhật ký như trên\.<br>**BR\-009:** thư bị bỏ do không thỏa MST được đếm vào nhật ký|
|**Tiêu chí chấp nhận \(AC\)**|**AC-01:** Mỗi phiên có đủ số liệu và mốc thời gian, bao gồm số email được lấy lại và số hóa đơn tạo mới.<br>**AC\-02:** Thư bị bỏ do không thỏa MST nằm trong số email mới được đếm\.<br>**AC\-03:** Phiên lỗi xác thực có ghi lỗi|

---

### 2\.3\. Nhóm Hộp thư đến

#### MAILBX\-FR\-006 — Xem danh sách và nội dung thư

|**Thuộc tính**|**Mô tả chi tiết**|
|---|---|
|**Mã chức năng**|MAILBX\-FR\-006|
|**Tên chức năng**|Xem danh sách và nội dung thư|
|**Mô tả ngắn**|EU xem thư đã nhận theo hộp thư, đọc nội dung, xem PDF, mở XML để kiểm tra|
|**Trigger**|EU mở **Hộp thư → Hộp thư đến**|
|**Vai trò**|EU có tài khoản, bản quyền và được phân quyền|
|**Pre\-conditions**|EU đã đăng nhập, có ít nhất một hộp thư|
|**Luồng chính**|**Bước 1:** Hệ thống lấy danh sách hộp thư, chọn hộp thư đầu tiên\.<br>**Bước 2:** Hiển thị danh sách thư của hộp thư đã chọn, sắp theo ngày nhận giảm dần, phân trang\. Chỉ gồm thư đã nhận theo BR\-009\.<br>**Bước 3:** EU tìm kiếm theo từ khóa chung hoặc đổi hộp thư\.<br>**Bước 4:** EU chọn một thư\. Nội dung hiển thị ngay trong cột bên phải: người gửi, tiêu đề, ngày nhận, nội dung \(text hoặc HTML\), danh sách tệp kèm dung lượng\.<br>**Bước 5:** EU bấm tệp PDF → mở cửa sổ xem PDF\.<br>**Bước 6:** EU bấm tệp XML → hệ thống mở chức năng kiểm tra XML và hiển thị kết quả|
|**Luồng ngoại lệ**|**EX\-01:** Chưa có hộp thư → không gọi danh sách, hiển thị trạng thái trống\.<br>**EX\-02:** Tải danh sách hoặc chi tiết lỗi → thông báo lỗi chung|
|**Luồng thay thế**|**AF\-01:** EU đổi thư nhanh khi chi tiết thư trước chưa tải xong → chỉ hiển thị chi tiết của thư đang chọn\. |
|**Post\-conditions**|EU xem được nội dung và tệp của thư|
|**Quy tắc nghiệp vụ**|**BR\-009:** chỉ thư đã nhận theo điều kiện MST|
|**Tiêu chí chấp nhận \(AC\)**|**AC\-01:** Danh sách chỉ có thư thuộc MST quản lý\.<br>**AC\-02:** Sắp theo ngày nhận giảm dần\.<br>**AC\-03:** Chọn thư hiển thị chi tiết ngay trên màn, không mở cửa sổ\.<br>**AC\-04:** Bấm PDF mở được cửa sổ xem PDF\.<br>**AC\-05:** Bấm XML mở được kiểm tra XML\.<br>**AC\-06:** Không có bộ lọc khoảng ngày|

**Mô tả giao diện**

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=MjZlZmJiYjVkMzkyOTY5ZGQyMjk5MjBiMDhhOWViMzNfNjBlYTVmYzgwZDhiYjBlZGNmNDMzZWQzNDIzMjFkYzJfSUQ6NzcxMjMwMzUzNTg5MDczMDc2OF8xNzk2MzU3Mjg0OjE3OTY0NDM2ODRfVjM)



![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=NGRjYjhmNGVjNjg3YTFmNDY5NDU4OTA1MmNlMzM3M2NfY2VmZjA0N2Q5NjNlM2IyZDkzODFjN2YzNGNhZjdkMDlfSUQ6NzcxMjMwMjY2NTI3NDg3MTU1OV8xNzk2MzU3Mjg0OjE3OTY0NDM2ODRfVjM)

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=ODg3ZDQ0ZjIyNGQ3ZDBhNWMzYTBmNjRiMmViMTkzYTJfMmNjZDBjY2NhYmNlZDhlNWVjZTgxMmI5M2Y4ZjFjOGVfSUQ6NzcxMjMwMzk0OTYwNDIyODg4Ml8xNzk2MzU3Mjg0OjE3OTY0NDM2ODRfVjM)

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=M2QxZDVkZWNhZDM0NDNjYTBjMWRlMzhkMDE2MDNlMmZfYzEyOGI2OTg0Mjg3NGQzNjM2MTA3YWY2MGNiOTZiODRfSUQ6NzcxMjMwNTIyMDUzNDU1NDM4MF8xNzk2MzU3Mjg0OjE3OTY0NDM2ODRfVjM)

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=YzI0ODk2OWJhZmJjMGVhNmRiMjJiODA4NWZlMjllZjFfZDM1YmFkZDUxMDI0ODBlNDBmYmM3MTczYThhZGM4NzZfSUQ6NzcxMjMwNTIyMjI1Njc0MjE2Ml8xNzk2MzU3Mjg0OjE3OTY0NDM2ODRfVjM)

|**Mục / Component**|**Kiểu trường**|**Chi tiết**|
|---|---|---|
|Chọn hộp thư|Dropdown|Danh sách hộp thư của EU|
|Ô tìm kiếm|Text|Tìm theo từ khóa chung|
|Danh sách thư|Bảng|Người gửi, Tiêu đề, Ngày nhận, Trạng thái bóc tách \(Đã tạo hóa đơn / Chờ xử lý / Lỗi\)\. Phân trang 10, 20, 50 dòng \(DOC\-06\)\. Badge màu: Đã tạo hóa đơn màu xanh dương \(DOC\-06\)|
|Vùng chi tiết thư|Panel|Nội dung thư và danh sách tệp|
|Cửa sổ xem PDF|Dialog|Hiển thị PDF|
|Kiểm tra XML|Dialog|Kết quả kiểm tra XML|

---

#### MAILBX\-FR\-007 — Tải tệp gốc

|**Thuộc tính**|**Mô tả chi tiết**|
|---|---|
|**Mã chức năng**|MAILBX\-FR\-007|
|**Tên chức năng**|Tải tệp gốc|
|**Mô tả ngắn**|EU tải XML, PDF hoặc ZIP gốc của thư về máy|
|**Trigger**|EU bấm tải tệp trong chi tiết thư|
|**Luồng chính**|**Bước 1:** EU chọn tải một tệp\.<br>**Bước 2:** Hệ thống kiểm tra quyền truy cập của EU với hộp thư\.<br>**Bước 3:** Hệ thống trả tệp gốc nguyên bản|
|**Luồng ngoại lệ**|**EX\-01:** Không có quyền → từ chối, báo lỗi\.<br>**EX\-02:** Tệp không còn \(đã xóa cùng hộp thư\) → báo lỗi|
|**Quy tắc nghiệp vụ**|Không có BR riêng\. |
|**Tiêu chí chấp nhận \(AC\)**|**AC\-01:** Tải đúng tệp, nội dung không đổi\.<br>**AC\-02:** EU không có quyền với hộp thư không tải được|

---

### 2\.4\. Nhóm Lịch sử đồng bộ

#### MAILBX\-FR\-008 — Xem lịch sử theo tài khoản email

|**Thuộc tính**|**Mô tả chi tiết**|
|---|---|
|**Mã chức năng**|MAILBX\-FR\-008|
|**Tên chức năng**|Xem lịch sử theo tài khoản email|
|**Mô tả ngắn**|EU xem nhật ký từng phiên quét của hộp thư\. Chỉ xem, không phát một lần quét|
|**Trigger**|EU mở **Hộp thư → Lịch sử đồng bộ**|
|**Vai trò**|EU có tài khoản, bản quyền và được phân quyền|
|**Pre\-conditions**|Có ít nhất một hộp thư|
|**Luồng chính**|**Bước 1:** Hệ thống lấy danh sách hộp thư cho ô chọn\.<br>**Bước 2:** EU chọn hộp thư, có thể lọc hoặc chuyển trang\.<br>**Bước 3:** Hệ thống hiển thị danh sách phiên quét theo hộp thư: Thời gian, Query, Trạng thái, Ghi chú, Số lượng|
|**Luồng ngoại lệ**|**EX\-01:** Không có dữ liệu → bảng trống\.<br>**EX\-02:** Lỗi tải → thông báo lỗi chung|
|**Quy tắc nghiệp vụ**|**BR\-008:** lọc theo tài khoản email, năm cột như trên|
|**Tiêu chí chấp nhận \(AC\)**|**AC\-01:** Lọc theo hộp thư chỉ ra phiên của hộp thư đó\.<br>**AC\-02:** Đủ năm cột\.<br>**AC\-03:** Không có nút phát quét\.<br>**AC\-04:** Phiên lỗi xác thực hiển thị lỗi ở Ghi chú|

**Mô tả giao diện**

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=NTRhM2NiNzMzZWVjZjg1NTIyZDZjNTExNWEyNmMzYzVfZGNiOGMyMTZlMjUwMjRiMzI3YzU2M2VhODBkNWRkY2JfSUQ6NzcxMjMwNTU3NjgwNTQzNzE5Nl8xNzk2MzU3Mjg0OjE3OTY0NDM2ODRfVjM)

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=Nzg1MWY3NmNjYmQ0YTQ3MjQzMjdjODEyODQzOGYxNzlfZGI4M2QwOWQxNTI4Nzg1YjJlYWUyZmNjYjZkMzU4MjlfSUQ6NzcxMjMwNTgzMTg1Njg1Mjc1Ml8xNzk2MzU3Mjg0OjE3OTY0NDM2ODRfVjM)



|**Cột**|**Nội dung \(đối chiếu BR\-005\)**|
|---|---|
|Thời gian|Thời điểm bắt đầu phiên|
|Query|Điều kiện truy vấn thư của phiên\. |
|Trạng thái|Đang xử lý / Thành công / Lỗi\. |
|Ghi chú|Lỗi hoặc ghi chú của phiên|
|Số lượng|Số thư, số hóa đơn bóc được, Số hóa đơn mới\.|

---

## 4\. Yêu cầu phi chức năng

|**Mã NFR**|**Nhóm**|**Yêu cầu**|**FR áp dụng**|
|---|---|---|---|
|NFR\-01|Bảo mật|Mật khẩu hộp thư mã hóa khi lưu, không hiển thị lại, không ghi vào nhật ký|FR\-001, FR\-005|
|NFR\-02|Bảo mật|Chỉ EU được phân quyền mới xem thư, tải tệp, xem lịch sử|FR\-006, FR\-007, FR\-008|
|NFR\-03|Độ tin cậy|Một thư hoặc một XML lỗi không làm dừng cả phiên quét|FR\-002, FR\-003|
|NFR\-04|Độ tin cậy|Quét lặp lại cùng thư không tạo hóa đơn trùng và không tính bản quyền hai lần|FR\-004|
|NFR\-05|Tính nhất quán|Dữ liệu hóa đơn từ email và từ CQT nằm cùng kho, cùng khóa|FR\-004|
|NFR\-06|Giám sát|Mỗi phiên quét có nhật ký đủ để tra soát nguyên nhân lỗi|FR\-005, FR\-008|
|NFR\-07|Khả năng sử dụng|Thông báo lỗi nêu rõ nguyên nhân và việc EU cần làm|FR\-001, FR\-006|
|NFR\-08|Hiệu năng|Phiên quét một hộp thư kết thúc trước chu kỳ quét tiếp theo\. |FR\-002, FR\-003|



