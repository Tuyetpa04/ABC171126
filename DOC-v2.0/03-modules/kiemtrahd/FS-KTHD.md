# FS –  KTHD

**FUNCTIONAL SPECIFICATION \(FS / SRS\)**

**Module KTHD – Cổng Tra cứu \& Kiểm tra Hóa đơn điện tử công khai \(kiemtrahoadon\.vn\)**

|XEM XÉT VÀ PHÊ DUYỆT|||
|---|---|---|
||**Tên và chức vụ**|**Ngày**|
|Tạo bởi|BA|30/11/2026|
|Xét duyệt bởi|||

**Lịch sử thay đổi**

|Phiên bản|Ngày|Mô tả thay đổi|Người thực hiện|Trạng thái|
|---|---|---|---|---|
|v1\.0|30/11/2026|Tạo mới FS dựa trên BRD|BA|Draft|

---

# 1\. Tổng quan

## 1\.1\. Mục đích

Đặc tả chi tiết các chức năng của module **KTHD** trên mSMI v2\.0 để đội phát triển BE/FE và QA có căn cứ xây dựng, kiểm thử\.

## 1\.2\. Đối tượng thay đổi

- Tra cứu trạng thái hóa đơn công khai qua Cổng Thuế \(Captcha\)\.

- Thẩm định file XML hóa đơn \(chữ ký số, toàn vẹn, mã CQT, định danh người bán, rủi ro\)\.

- Xem bản thể hiện song song kết quả thẩm định; in ấn; phân quyền khách vãng lai\.

- Đồng bộ trạng thái CQT cho hóa đơn nội bộ\.

## 1\.3\. Tài liệu tham chiếu

|Tài liệu|Ghi chú|
|---|---|
|BRD – Module KTHD \(v1\.0\)|Phạm vi, BR, rủi ro|
|DOC\-04 Business Rules, DOC\-05 Use Cases, DOC\-06 SRS, DOC\-07 Acceptance Criteria \(kiemtrahd\)|Nguồn gốc cho FR/UC/AC|
|AS\-IS: luồng PUBLIC\-03, PUBLIC\-04, INV\-02, MAIL\-02; danh mục trạng thái; phụ thuộc BE/API nhóm 03, 07|Endpoint, trạng thái `tthai`/`ttxly`, quy tắc MST|
|Luật Quản lý thuế 108/2025/QH15; Luật Giao dịch điện tử 20/2023/QH15; NĐ 23/2025/NĐ-CP; NĐ 254/2026/NĐ-CP; TT 91/2026/TT-BTC; QĐ 1233/QĐ-CT|Cấu trúc XML, quy định hóa đơn|

## 1\.4\. Từ viết tắt và thuật ngữ

|Từ viết tắt|Giải thích|
|---|---|
|FR / BR / UC / AC|Yêu cầu chức năng / Quy tắc nghiệp vụ / Ca sử dụng / Tiêu chí nghiệm thu|
|CQT, MST, HĐĐT|Cơ quan thuế, Mã số thuế, Hóa đơn điện tử|
|Guest|Người dùng chưa đăng nhập \(`me = null`\)|
|TBSS|Thông báo sai sót Mẫu 04/SS|
|`tthai` / `ttxly`|Trạng thái hóa đơn / trạng thái xử lý tại CQT|
|Split view|Giao diện đối soát chia đôi|

---

# 2\. Yêu cầu chức năng \(Functional Requirements\)

## 2\.1\. KTHD\-UC\-001

### KTHD\-FR\-001 — Tra cứu trạng thái hóa đơn công khai qua CQT

|Thuộc tính|Mô tả chi tiết|
|---|---|
|**Mã chức năng**|KTHD\-FR\-001 \(KTHD\-UC\-001\)|
|**Mô tả ngắn**|Cho phép tra cứu trạng thái pháp lý, trạng thái xử lý, TBSS 04/SS và hóa đơn liên quan của một hóa đơn trên Cổng Thuế, không cần đăng nhập\.|
|**Trigger**|Người dùng mở trang tra cứu \(`#/kiem-tra-hoa-don`\) và bấm **\[Tìm kiếm\]**\.|
|**Vai trò / Quyền hạn**|Khách vãng lai \(ACT\-007\), Kế toán viên \(ACT\-001\)\. Không yêu cầu đăng nhập\.|
|**Pre\-conditions**|Người dùng biết tối thiểu MST người bán, ký hiệu, số hóa đơn\. Cổng Thuế khả dụng\.|
|**Luồng chính \(Main Flow\)**|**Bước 1:** Người dùng mở trang tra cứu\.<br>**Bước 2:** Hệ thống tải và hiển thị Captcha SVG từ Cổng Thuế \(khóa `ckey`\)\.<br>**Bước 3:** Người dùng nhập MST, loại HĐ, ký hiệu, số HĐ, tổng tiền thanh toán, Captcha\.<br>**Bước 4:** Người dùng bấm **\[Tìm kiếm\]**\.<br>**Bước 5:** Hệ thống validate và chuẩn hóa tham số \(BR\-002\), rồi gọi tra cứu sang Cổng Thuế qua proxy\.<br>**Bước 6:** Hệ thống hiển thị kết quả: trạng thái hóa đơn \(`tthai`\), trạng thái xử lý \(`ttxly`\), danh sách TBSS \(`tbssList`\), hóa đơn liên quan \(`relatedInvoices`\)\.<br>**Bước 7:** Hệ thống làm mới Captcha cho lần tra cứu tiếp theo\.|
|**Luồng ngoại lệ**|**EX\-01 – Bước 5:** Sai Captcha → thông báo “Mã xác thực không chính xác”, đổi Captcha mới, **giữ nguyên** dữ liệu form\.<br>**EX\-02 – Bước 5:** Không tìm thấy → “Không tìm thấy hóa đơn khớp với thông tin đã nhập trên Cổng Thuế”\.<br>**EX\-03 – Bước 5:** Thiếu/sai định dạng trường bắt buộc → báo lỗi validation tại trường, không gọi CQT\.<br>**EX\-04 – Bước 2/5:** Cổng Thuế không phản hồi/timeout → thông báo lỗi kết nối, cho phép thử lại và làm mới Captcha\.|
|**Luồng thay thế**|**AF\-01:** Người dùng bấm đổi Captcha → tải Captcha mới, giữ dữ liệu đã nhập\.<br>**AF\-02:** Người dùng chọn loại HĐ = Mẫu 6 vẫn bắt buộc tổng tiền thanh toán; không có nhánh xử lý riêng\.|
|**Post\-conditions**|Kết quả được hiển thị; Captcha mới sẵn sàng\. Không lưu hóa đơn vào dữ liệu doanh nghiệp\.|
|**Phản hồi hệ thống**|Thành công: hiển thị kết quả\. Thất bại: thông báo tương ứng EX\-01→4\.|
|**Quy tắc nghiệp vụ**|**KTHD\-****BR\-001:** Tra cứu không cần định danh; Captcha bắt buộc và làm mới sau mỗi lần gửi \(cả thành công lẫn thất bại\)\.<br>**KTHD\-BR\-002:** Chuẩn hóa \& rẽ nhánh tham số \(xem bảng trường\)\.<br>**KTHD\-BR\-006/007/008:** Hiển thị nhãn `tthai`, `ttxly` và tình trạng người nộp thuế theo Phụ lục A\.|
|**Tiêu chí chấp nhận \(AC\)**|**AC\-01****:** Tra cứu HĐ GTGT hợp lệ → hiển thị “Mới” \(tthai = 1\), “Đã cấp mã hóa đơn” \(ttxly = 5\) và Captcha mới\.<br>**AC\-02:** Nhập `1C24TUU` → tự thành `C24TUU`; chọn Mẫu 6 → ẩn tổng tiền, hiện ngày lập bắt buộc; các chứng từ trước đây ghi 06_01/06_02 được gộp vào Mẫu 6\.<br>**AC\-03:** Sai Captcha → báo lỗi, Captcha đổi, dữ liệu form còn nguyên\.<br>**AC\-04:** Trường bắt buộc trống/sai định dạng → không gửi request sang CQT\.|

**Mô tả giao diện:** 

|Trường \(key\)|Kiểu|Bắt buộc|Ràng buộc / Ghi chú|
|---|---|---|---|
|MST bên bán \(`mst`\)|Text|Có|10 số \(doanh nghiệp\), 13 số \(chi nhánh phụ thuộc, dạng 10 số\-3 số\) hoặc 12 số \(hộ kinh doanh\)\. Checksum vị trí thứ 10 như helper v1 chỉ áp cho MST 10/13 số|
|Loại hóa đơn \(`type` / `khmshdon`\)|Dropdown|Có|8 giá trị: <br>Mẫu 1 Hóa đơn GTGT; <br>Mẫu 2 Hóa đơn bán hàng; <br>Mẫu 3 Hóa đơn bán tài sản công; <br>Mẫu 4 Hóa đơn bán hàng dự trữ quốc gia; <br>Mẫu 5 Hóa đơn khác \(tem, vé, thẻ\.\.\.\); <br>Mẫu 6 Chứng từ điện tử / Vé điện tử; <br>06\_01 Phiếu xuất kho kiêm vận chuyển nội bộ; <br>06\_02 Phiếu xuất kho gửi bán hàng đại lý|
|Ký hiệu \(`khhdon`\)|Text|Có|Tối đa 6 ký tự, tự viết hoa; nhập 7 ký tự → cắt ký tự đầu \(`1C24TUU` → `C24TUU`\)|
|Số hóa đơn \(`shdon`\)|Text số|Có|1–8 chữ số|
|Tổng tiền thanh toán \(`tgtttbso`\)|Số|Có với mọi loại hóa đơn|Tối đa 14 chữ số nguyên \+ 7 thập phân; ẩn khi chọn Mẫu 6|
|Ngày lập \(`tdlap`\)|Date|Có nếu Mẫu 6|ISO 8601, hiển thị dd/MM/yyyy; ẩn khi loại khác Mẫu 6|
|Captcha \(`cvalue`\)|Text|Có|Ảnh SVG từ CQT; khóa `ckey` do hệ thống giữ; có nút đổi Captcha|

---

## 2\.2\. KTHD\-UC\-002

### KTHD\-FR\-002 — Thẩm định tính toàn vẹn file XML hóa đơn

|Thuộc tính|Mô tả chi tiết|
|---|---|
|**Mã chức năng**|KTHD\-FR\-002|
|**Mô tả ngắn**|Tiếp nhận file `.xml` hóa đơn, phân tích cấu trúc XSD, chữ ký số người bán, thời hạn chứng thư, mã CQT, định danh người bán và rủi ro; lưu kết quả để hiển thị\.|
|**Trigger**|Người dùng kéo\-thả hoặc chọn file tại khu vực **Kiểm tra hóa đơn bằng tệp XML**\. |
|**Vai trò / Quyền hạn**|Khách vãng lai, Kế toán viên\.|
|**Pre\-conditions**|Người dùng có file `.xml` hóa đơn\.|
|**Luồng chính \(Main Flow\)**|**Bước 1:** Người dùng chọn file `.xml`\.<br>**Bước 2:** Hệ thống gửi lên API phân tích\.<br>**Bước 3:** Hệ thống kiểm tra theo BR\-003: <br>\(1\) XSD, `xmlnven`, `ignone_nbcks`; <br>\(2\) chữ ký số `nbcks`, `nkhdhle`, `nkhdtnlap`; <br>\(3\) mã CQT `dcma`, `cqtcma`, `cqtcmatnky`, `is_sco`; <br>\(4\) `owner_match`, `owner_name` \(tra cứu định danh người bán theo MST\); <br>\(5\) rủi ro người bán \(RISK\)\.<br>**Bước 4:** Hệ thống báo phân tích xong và mở Split view \(FR\-003\)\.|
|**Luồng ngoại lệ**|**EX\-01 – Bước 3:** File không phải XML hoặc cấu trúc lỗi nặng → “Tệp không đúng định dạng XML hóa đơn điện tử chuẩn theo quy định của Tổng cục Thuế”\.<br>**EX\-02:** File vượt dung lượng tối đa → từ chối và thông báo\. |
|**Luồng thay thế**|**AF\-01:** Chữ ký/chứng thư không hợp lệ → vẫn mở Split view, thẻ chữ ký hiển thị cảnh báo đỏ\.<br>**AF\-02:** Người dùng tải file khác → kết quả trước đó được thay bằng kết quả mới\.|
|**Post\-conditions**|Bản ghi thẩm định được lưu và truy xuất bằng ID \(thuộc `XmlData`\)\.|
|**Phản hồi hệ thống**|Thành công: thông báo phân tích xong \+ Split view\. Thất bại: thông báo EX\-01/02/04\.|
|**Quy tắc nghiệp vụ**|**KTHD\-****BR\-003:** các nhóm tiêu chí kiểm tra theo DOC-04\.<br>**KTHD\-BR\-008:** Hiển thị tình trạng người nộp thuế của bên bán theo mã 00–07, 09 và 10 (không có mã 08; Phụ lục A)\. Tiêu chí \(3\) của BR\-003 dựa trên ký hiệu: bắt đầu `C` = có mã, `K` = không mã\.|
|**Tiêu chí chấp nhận \(AC\)**|**AC\-01:** File hợp lệ → chữ ký “Hợp lệ” \(tích xanh\), hiển thị đúng `SigningBy` và `Issuer`, `xmlnven` đạt, mã CQT kèm “Đã cấp mã”\.<br>**AC\-02:** File sai định dạng → thông báo EX\-01, không mở Split view\.<br>**AC\-03:** Hóa đơn `C` thiếu mã CQT → có cảnh báo vi phạm\.<br>**AC\-04:** Chứng thư hết hạn tại thời điểm lập → thẻ chữ ký cảnh báo đỏ\.|

**Cấu trúc dữ liệu thẩm định \(****`XmlData`****\):**

|Nhóm|Khóa|Kiểu|Ý nghĩa / Điều kiện đạt|
|---|---|---|---|
|Cấu trúc XML|`xmlnven`|Boolean|`true`: nguyên vẹn, tuân thủ XSD QĐ 1233/QĐ-CT|
||`ignone_nbcks`|Boolean|`false`: không bị can thiệp sau khi ký|
|Chữ ký số|`nbcks`|Object|Thông tin chữ ký người bán|
||`nbcks.SigningBy` / `nbcks.Issuer`|String|Pháp nhân sở hữu chứng thư / CA|
||`nkhdhle`|Boolean|`true`: chứng thư hợp lệ tại thời điểm ký|
||`nkhdtnlap`|Boolean|`true`: ngày ký trong hiệu lực chứng thư|
|Mã CQT|`dcma`|Boolean|`true`: đã được CQT cấp mã|
||`cqtcma`, `cqtcmatnky`|String|Mã CQT / mã tiếp nhận theo kỳ|
||`is_sco`|Boolean|Hóa đơn khởi tạo từ máy tính tiền|
|Định danh|`owner_match` / `owner_name`|Boolean / String|MST \+ tên khớp CSDL Thuế / tên chính thức|

---

## 2\.3\. KTHD\-UC\-003

### KTHD\-FR\-003 — Trực quan hóa bản thể hiện \& in ấn công khai

|Thuộc tính|Mô tả chi tiết|
|---|---|
|**Mã chức năng**|KTHD\-FR\-003 \(UC: KTHD\-UC\-003\)|
|**Mô tả ngắn**|Render bản in HTML từ XML trong giao diện chia đôi kèm bảng thẩm định; hỗ trợ in hóa đơn và in kết quả kiểm tra\.|
|**Trigger**|Sau FR\-002 thành công \(tự động\)\.|
|**Vai trò / Quyền hạn**|Khách vãng lai, Kế toán viên\.|
|**Pre\-conditions**|Đã có bản ghi thẩm định XML \(ID\) hoặc tra cứu thành công\.|
|**Luồng chính \(Main Flow\)**|**Bước 1:** Hệ thống mở hộp thoại toàn màn hình chia 55% – 45%\.<br>**Bước 2:** Cột trái hiển thị bản in đồ họa \(bên bán, bên mua, dòng hàng, thuế suất, tổng tiền, mẫu\)\.<br>**Bước 3:** Cột phải hiển thị 3 thẻ: Trạng thái chữ ký số; Thông tin bên bán \& đối soát CSDL Thuế; Tình trạng cấp mã CQT; kèm cảnh báo rủi ro nếu có\.<br>**Bước 4:** Người dùng bấm **\[In hóa đơn\]** → mở hộp thoại in của trình duyệt cho bản thể hiện\.<br>**Bước 5:** Người dùng bấm **\[In kết quả kiểm tra\]** → in phiếu thẩm định\.<br>**Bước 6:** **\[Đóng\]** để thoát\.|
|**Luồng ngoại lệ**|**EX\-01:** Không render được bản thể hiện → thông báo lỗi, vẫn hiển thị cột kết quả thẩm định\.|
|**Luồng thay thế**|**AF\-01 \(Guest, ****`me = null`****\):** chỉ hiển thị 2 nút **\[In hóa đơn\]**, **\[In kết quả kiểm tra\]**; ẩn **\[Tải XML gốc\]**, **\[Thêm ghi chú\]**, **\[Gắn nhãn\]**\.<br>**AF\-02 \(đã đăng nhập\):** các nút nội bộ chỉ hiển thị khi hóa đơn thuộc kho doanh nghiệp\. **\[Cần xác nhận\]**|
|**Post\-conditions**|Người dùng xem và in được; không thay đổi dữ liệu\.|
|**Phản hồi hệ thống**|Split view hiển thị; hộp thoại in mở đúng định dạng\.|
|**Quy tắc nghiệp vụ**|**KTHD\-****BR\-004:** phân quyền khách vãng lai\.|
|**Tiêu chí chấp nhận \(AC\)**|**AC\-01:** Guest thấy đúng 2 nút; các nút nội bộ đều ẩn\.<br>**AC\-02:** Bấm **\[In hóa đơn\]** → hộp thoại in mở, bản in không vỡ khung\.<br>**AC\-03:** Cột trái/phải đúng tỉ lệ 55/45 và hiển thị đủ 3 thẻ thẩm định\.|

**Mô tả giao diện:** 

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=MTUwNGIzYWQwNjIyMTVlMGM0OTcyYmFlOTY5M2IzYTRfMDI2YzUzYjdhMDA1NTVjZWFiNTcwYzg0YjNjNGM3YmJfSUQ6NzcxMzg5MTQ0MjM0MjU3OTk4Ml8xNzk2MzU3NTczOjE3OTY0NDM5NzNfVjM)



---

## 2\.4\. KTHD\-UC\-004

### KTHD\-FR\-004 — Đồng bộ trạng thái CQT cho hóa đơn nội bộ

|Thuộc tính|Mô tả chi tiết|
|---|---|
|**Mã chức năng**|KTHD\-FR\-004 \(UC: KTHD\-UC\-004\)\)|
|**Mô tả ngắn**|Kế toán tra cứu lại trạng thái CQT ngay từ chi tiết hóa đơn nội bộ; nếu lệch thì hệ thống tự cập nhật trạng thái mới\.|
|**Trigger**|Kế toán bấm **\[Tra cứu trạng thái CQT\]** tại màn chi tiết hóa đơn\.|
|**Vai trò / Quyền hạn**|Kế toán viên đã đăng nhập, có quyền trên hóa đơn\.|
|**Pre\-conditions**|Hóa đơn đã tồn tại trong kho hóa đơn; phiên đăng nhập hợp lệ\.|
|**Luồng chính \(Main Flow\)**|**Bước 1:** Kế toán mở chi tiết hóa đơn và chọn thao tác Tra cứu trạng thái CQT\.<br>**Bước 2:** Hệ thống mở hộp thoại tra cứu nhanh, điền sẵn tham số \(MST, loại, ký hiệu, số, tổng tiền/ngày lập\) và yêu cầu Captcha\.<br>**Bước 3:** Kế toán nhập Captcha, xác nhận\.<br>**Bước 4:** Hệ thống tra cứu CQT \(như FR\-001\)\.<br>**Bước 5:** So sánh `result.tthai` với `tthai` đang lưu\.<br>**Bước 6:** Nếu khác \(ví dụ lưu 1 “Mới”, CQT trả 6 “Đã bị hủy”\) → gọi cập nhật `tthai` của hóa đơn\.<br>**Bước 7:** Cập nhật giao diện \(đổi màu trạng thái, thời gian đối soát\) và thông báo đã đồng bộ; ghi nhật ký kiểm tra\.|
|**Luồng ngoại lệ**|**EX\-01:** Sai Captcha → thông báo, đổi Captcha, không ghi đè\.<br>**EX\-02:** CQT không phản hồi/không tìm thấy → thông báo, **không** thay đổi trạng thái lưu\.<br>**EX\-03:** Ghi đè trạng thái thất bại → thông báo lỗi, giữ nguyên trạng thái cũ\.|
|**Luồng thay thế**|**AF\-01:** Trạng thái CQT trùng dữ liệu lưu → thông báo “Trạng thái đã khớp”, không ghi\. |
|**Post\-conditions**|`tthai` của hóa đơn nội bộ bằng trạng thái CQT mới nhất; có nhật ký\.|
|**Phản hồi hệ thống**|Thành công: trạng thái mới \+ thời gian đối soát\. Thất bại: thông báo EX\.|
|**Quy tắc nghiệp vụ**|**KTHD\-****BR\-005:** tự động cập nhật khi CQT khác; lưu vết\.<br>**KTHD\-BR\-006:** bảng ánh xạ `tthai` 1–6\.|
|**Tiêu chí chấp nhận \(AC\)**|**AC\-01 \(KTHD\-AC\-005\):** Hóa đơn “Gốc” bị hủy trên Cổng Thuế → sau tra cứu, hệ thống tự cập nhật và giao diện đổi đỏ “Đã hủy” kèm thời gian đối soát\.<br>**AC\-02:** Trạng thái không lệch → không ghi đè\.<br>**AC\-03:** Sai Captcha/CQT lỗi → trạng thái lưu không đổi\.<br>**AC\-04:** Mỗi lần ghi đè có dòng nhật ký \(khi nào, từ → sang\)\.|

**Mô tả giao diện:**

![Image](https://internal-api-drive-stream-sg.larksuite.com/space/api/box/stream/download/authcode/?code=OGM0Y2Q4Nzg0NTEwMGNjYzA3NjBjZTI0ZDQ3OTJlOWNfNjRiNzM5ZjE2MGJkMGQ1ZGU0N2RlNzZlODg5Y2I4ZWVfSUQ6NzcxMzg5MjQxMDg0MDg2MjQ3OF8xNzk2MzU3NTczOjE3OTY0NDM5NzNfVjM)



---

# 3\. Yêu cầu phi chức năng

|Mã NFR|Nhóm|Yêu cầu|FR áp dụng|
|---|---|---|---|
|NFR\-01|Hiệu năng|Thời gian tải Captcha, phản hồi tra cứu và phân tích XML đủ nhanh cho thao tác tương tác; ngưỡng cụ thể **\[Cần xác nhận\]**\.|FR\-001, 002, 004|
|NFR\-02|Bảo mật|Không yêu cầu đăng nhập nhưng chống lạm dụng \(Captcha, giới hạn tần suất theo IP **\[Cần xác nhận\]**\)\. Iframe bản thể hiện sandbox, chống thực thi script từ nội dung XML\.|FR\-001, 002, 003|
|NFR\-03|Quyền riêng tư|Dữ liệu XML guest tải lên chỉ truy cập được bởi người tải \(hoặc ID khó đoán\) và có thời hạn lưu\. **\[Cần xác nhận\]**|FR\-002, 003|
|NFR\-04|Độ tin cậy|Lỗi Cổng Thuế/dịch vụ định danh không làm sập toàn trang; thông báo lỗi rõ và cho phép thử lại\.|FR\-001, 002, 004|
|NFR\-05|Tính nhất quán dữ liệu|Trạng thái hóa đơn nội bộ sau đồng bộ phải bằng trạng thái CQT; ghi đè không mất dữ liệu khác\.|FR\-004|
|NFR\-06|Khả năng giám sát|Log tra cứu CQT, phân tích XML, đồng bộ trạng thái; không log nội dung XML/thông tin nhạy cảm\.|FR\-001→004|
|NFR\-07|Khả năng sử dụng|Giữ bố cục và route v1; responsive; in ấn không vỡ khung; thông báo lỗi dễ hiểu\.|FR\-001, 003|
|NFR\-08|Khả năng mở rộng|Quy tắc chuẩn hóa ký hiệu, danh mục loại HĐ, XSD và ánh xạ trạng thái cấu hình được, không hard\-code\.|FR\-001, 002|
|NFR\-09|Tái sử dụng|Engine thẩm định XML \(FR\-002\) cung cấp qua API nội bộ cho MAILBX và RISK\.|FR\-002|

---

# Phụ lục A\. Danh mục trạng thái hiển thị

## A\.1\. Trạng thái hóa đơn `tthai` \(KTHD\-BR\-006\)

|Mã|Nhãn hiển thị|
|---|---|
|1|Mới|
|2|Thay thế|
|3|Điều chỉnh|
|4|Đã bị thay thế|
|5|Đã bị điều chỉnh|
|6|Đã bị hủy|

## A\.2\. Trạng thái xử lý `ttxly` \(KTHD\-BR\-007\)

|Mã|Nhãn hiển thị|
|---|---|
|0|Tổng cục Thuế đã nhận|
|1|Đang tiến hành kiểm tra điều kiện cấp mã|
|2|CQT từ chối hóa đơn theo từng lần phát sinh|
|3|Hóa đơn đủ điều kiện cấp mã|
|4|Hóa đơn không đủ điều kiện cấp mã|
|5|Đã cấp mã hóa đơn|
|6|Tổng cục Thuế đã nhận không mã|
|7|Đã kiểm tra định kỳ hóa đơn không mã|
|8|Tổng cục Thuế đã nhận hóa đơn có mã khởi tạo từ máy tính tiền|

## A\.3\. Tình trạng người nộp thuế \(KTHD\-BR\-008\)

|Mã|Nhãn hiển thị|
|---|---|
|00|NNT đang hoạt động \(đã được cấp GCN ĐKT\)|
|01|NNT ngừng hoạt động và đã đóng MST|
|02|NNT đã chuyển cơ quan thuế quản lý|
|03|NNT ngừng hoạt động nhưng chưa hoàn thành thủ tục đóng MST|
|04|NNT đang hoạt động \(được cấp thông báo MST\)|
|05|NNT tạm nghỉ kinh doanh có thời hạn|
|06|NNT không hoạt động tại địa chỉ đã đăng ký|
|07|NNT chờ làm thủ tục phá sản|
|09|NNT chờ xác minh tình trạng hoạt động tại địa chỉ đã đăng ký|
|10|MST chờ cập nhật thông tin số định danh cá nhân|

---

 



