# BRD-TBSS v0.3

# BRD \- TBSS

# BRD

# BUSINESS REQUIREMENT DOCUMENT \(BRD\)

# Phân hệ Quản lý Thông báo Hóa đơn Sai sót \(TBSS\)

## XEM XÉT VÀ PHÊ DUYỆT

|Vai trò|Họ tên|Chức vụ|Ngày|
|---|---|---|---|
|Tạo bởi||BA||
|Xét duyệt bởi||||

## NỘI DUNG SỬA ĐỔI

|Ngày|M/S/X|Nội dung sửa đổi|Người sửa đổi|Phiên bản|
|---|---|---|---|---|
|28/11/2026|M|Tạo mới tài liệu BRD phân hệ TBSS||v0\.1 – Draft|
|16/12/2026|S|- Chuyển đồng bộ sang module SYNC\.<br>- Cập nhật Căn cứ pháp lý theo luật mới nhất\.<br>- Cập nhật thông báo 04/SS theo 2 phiên bản\.||v0\.2 – Draft|
|25/12/2026|S|- Remap BR-001–013 theo DOC-04–07<br>- UC-001–005 và FR-001–006 giữ mã<br>- FR-002: Xem bản thể hiện<br>- FR-006: sự kiện hóa đơn mới từ SYNC sau commit<br>- Tham chiếu DOC-04–07 hiện tại|BA|v0.3 – Draft|

---

# 1. Căn cứ pháp lý \& Bối cảnh Kinh doanh \(Legal Basis \& Context\)

## 1.1. Căn cứ pháp lý \& tài liệu nghiệp vụ

- **Nghị định số 254/2026/NĐ\-CP**: căn cứ pháp lý về hóa đơn điện tử, chứng từ điện tử theo bộ quy định được nêu trong tài liệu thống nhất nghiệp vụ\.

- **Thông tư số 91/2026/TT\-BTC**: căn cứ về hướng dẫn nghiệp vụ và mẫu 04/SS\-HĐĐT\. Thông tư và mẫu biểu không được xem là đặc tả cấu trúc XML của phiên bản 2\.1\.1\.

- **Quyết định số 1233/QĐ\-CT ngày 27/08/2026**: căn cứ kỹ thuật về thành phần dữ liệu nghiệp vụ và phương thức truyền nhận với CQT; quy định giai đoạn tiếp nhận song song thông điệp 2\.1\.0 và 2\.1\.1\.

- **Quyết định số 1450/QĐ\-TCT** và các văn bản sửa đổi, bổ sung liên quan: căn cứ đối chiếu cấu trúc dữ liệu phiên bản 2\.0\.0, trong đó có các trường TCTBao/TChat, dshdon và dữ liệu trạng thái liên quan\.

## 1.2. Bối cảnh \& Giá trị mang lại

|Yếu tố|Nội dung chi tiết|
|---|---|
|**Bối cảnh \(Context\)**|Doanh nghiệp cần quản lý tập trung các thông báo 04/SS liên quan đến hóa đơn mua vào/bán ra\. Dữ liệu thông báo được đồng bộ với CQT thông qua phân hệ SYNC; TBSS tiếp nhận dữ liệu do SYNC cung cấp để phân loại, liên kết hóa đơn, tra cứu và xem bản thể hiện\.|
|**Nhu cầu của Doanh nghiệp \(Business Needs\)**|1\. **Tra cứu tập trung:** Tra cứu thông báo 04/SS theo tài khoản thuế, chiều Mua vào/Bán ra và điều kiện lọc trên giao diện\.<br>2\. **Đồng bộ dữ liệu:** Đồng bộ dữ liệu thông báo sai sót 04/SS về hệ thống\.<br>3\. **Phân loại và đối chiếu:** Tự động xác định chiều thông báo theo MST và dữ liệu hóa đơn; tìm, liên kết từng hóa đơn được kê khai trong thông báo\.<br>4\. **Xem và tải chứng từ:** Xem bản thể hiện 04/SS trên cửa sổ xem và tải bản in/XML theo chức năng tương ứng\.|
|**Giá trị mang lại \(Values\)**|1\. **Tập trung dữ liệu:** Thông báo 04/SS được quản lý tập trung trong mSMI\.<br>2\. **Phân định trách nhiệm:** SYNC phụ trách kết nối và đồng bộ với CQT; TBSS phụ trách nghiệp vụ quản lý thông báo\.<br>3\. **Hỗ trợ kiểm soát:** Kế toán tra cứu được thông báo theo chiều và nhận biết các hóa đơn đã/chưa liên kết\.<br>4\. **Bảo toàn dữ liệu:** XML gốc và phiên bản thông điệp được bảo toàn để phục vụ tra cứu, xem và tải\.|

# 2. Phạm vi hệ thống

**Phạm vi triển khai:** Phân hệ TBSS thuộc mSMI 2\.0, tiếp nhận dữ liệu thông báo 04/SS do SYNC đồng bộ với CQT cung cấp; thực hiện phân loại chiều Mua vào/Bán ra, tìm và liên kết hóa đơn, tra cứu danh sách, xem bản thể hiện và tải bản in/XML thông báo\.

## 2.1. Trong phạm vi triển khai \(In Scope\)

|STT|Phân hệ \(mSMI 2\.0\)|Tên chức năng triển khai|Mục đích triển khai|
|---|---|---|---|
|1|TBSS – Quản lý thông báo|Tra cứu Danh sách 04/SS theo từng hóa đơn|Tra cứu các hóa đơn được kê khai trong thông báo 04/SS theo tài khoản thuế, chiều Mua vào/Bán ra, nhóm phiên bản và các điều kiện lọc được hỗ trợ\. Mỗi dòng danh sách tương ứng một hóa đơn trong dshdon; một thông báo có nhiều hóa đơn thì hiển thị thành nhiều dòng\. |
|2|TBSS – Quản lý thông báo|Xem bản thể hiện thông báo 04/SS|Cho phép người dùng xem bản thể hiện theo đúng phiên bản XML; tại bảng chi tiết, nhấn vào số hóa đơn để mở màn hình chi tiết hóa đơn gốc tương ứng tại INVOIC\.|
|3|TBSS – Quản lý thông báo|Tải bản in/XML thông báo 04/SS|Cho phép người dùng tải bản in và/hoặc tệp XML gốc của thông báo 04/SS\.|
|4|TBSS – Nghiệp vụ tiếp nhận dữ liệu|Khởi tạo đồng bộ thủ công thông báo 04/SS|Cho phép người dùng khởi tạo đồng bộ thủ công tại màn hình TBSS, chọn khoảng thời gian và gửi yêu cầu sang SYNC\. SYNC thực hiện kết nối CQT, tiếp nhận và cung cấp dữ liệu cho TBSS\.|
|5|TBSS – Phân loại 04/SS và liên kết 04/SS với hóa đơn|Phân loại và liên kết thông báo 04/SS mới|TBSS tiếp nhận thông báo 04/SS từ cơ chế tự động hoặc kết quả đồng bộ thủ công; phân loại chiều và liên kết với hóa đơn đã tồn tại\. Khi SYNC phát sự kiện hóa đơn mới sau commit, TBSS tìm các thông báo 04/SS đã tồn tại để phân loại nếu cần và bổ sung liên kết phù hợp\.|

## 2.2. Ngoài phạm vi triển khai \(Out of Scope\)

- TBSS trực tiếp kết nối CQT, gọi API CQT, quản lý phiên/token hoặc thực hiện truyền nhận dữ liệu với CQT; các trách nhiệm này thuộc SYNC và các phân hệ liên quan\.

- Xây dựng chức năng lập mới và gửi thông báo 04/SS lên CQT\.

- Xây dựng chức năng xác định, tìm kiếm hoặc liên kết hóa đơn mới thay thế cho hóa đơn gốc từ thông báo 04/SS\.

- Xây dựng màn hình chi tiết thông báo 04/SS riêng\. Việc xem chi tiết hóa đơn gốc thuộc INVOIC; từ cửa sổ xem thông báo 04/SS, người dùng được điều hướng sang màn hình chi tiết hóa đơn gốc bằng cách nhấn vào số hóa đơn trong bảng chi tiết\.

- Đặc tả chức năng quản lý tài khoản thuế, token hoặc cấu hình kết nối CQT thuộc phạm vi TAXACC\.

- Thay đổi quy trình nghiệp vụ của CQT\.

# 3. Thuật ngữ / Từ viết tắt

|Thuật ngữ|Giải thích|
|---|---|
|TBSS|Phân hệ quản lý thông báo hóa đơn sai sót \(Mẫu 04/SS\-HĐĐT\) trong mSMI\.|
|SYNC|Phân hệ/dịch vụ chịu trách nhiệm kết nối, gửi yêu cầu, nhận dữ liệu/phản hồi từ CQT và lưu dữ liệu đồng bộ\.|
|04/SS\-HĐĐT|Thông báo hóa đơn điện tử có sai sót\.|
|CQT|Cơ quan Thuế\.|
|EU \(End User\)|Người dùng cuối/khách hàng sử dụng mSMI\.|
|Kế toán viên|Người dùng nghiệp vụ thực hiện tra cứu, xem bản thể hiện và tải thông báo 04/SS\.|
|INVOIC|Phân hệ quản lý hóa đơn\.|
|TAXACC|Phân hệ quản lý tài khoản/kết nối thuế\.|
|Hóa đơn gốc|Hóa đơn được kê khai trong thông báo 04/SS là hóa đơn có sai sót hoặc có nội dung cần xử lý\.|
|Thông báo Mua vào|Thông báo 04/SS được phân loại thuộc chiều hóa đơn mua vào theo quy tắc nghiệp vụ TBSS\.|
|Thông báo Bán ra|Thông báo 04/SS được phân loại thuộc chiều hóa đơn bán ra theo quy tắc nghiệp vụ TBSS\.|
|PBan|Trường trong XML gốc dùng để nhận diện phiên bản thông điệp 04/SS\.|
|Loai|Trường có ý nghĩa phụ thuộc phiên bản XML; không đồng nhất với TCTBao/TChat\.|
|TCTBao/TChat|Chỉ tiêu tính chất thông báo của phiên bản 2\.0\.0, thể hiện Hủy/Điều chỉnh/Thay thế/Giải trình theo danh mục áp dụng\.|
|dshdon|Danh sách hóa đơn được kê khai trong thông báo 04/SS\.|
|Bộ khóa liên kết hóa đơn|MST người bán trên hóa đơn, ký hiệu mẫu hóa đơn, ký hiệu hóa đơn và số hóa đơn\.|
|type|Trường phân loại hóa đơn trong dữ liệu INVOIC; purchase và purchase\_sco được dùng để nhận diện hóa đơn mua vào theo quy tắc phân loại đã chốt\.|

# 4. Luồng nghiệp vụ

## 4.1. Luồng nghiệp vụ tổng quan

```mermaid
flowchart TD
    A["SYNC phát sự kiện hóa đơn mới sau commit"] --> B["Tìm thông báo 04/SS đã tồn tại, có hoặc chưa có dòng hóa đơn liên kết"]
    B --> C["Đối chiếu theo bộ khóa và liên kết bổ sung nếu khớp"]
    D["Thông báo 04/SS mới được chuyển sang TBSS tự động"] --> G["TBSS tiếp nhận thông báo"]
    E["Người dùng yêu cầu đồng bộ thủ công tại TBSS"] --> F["TBSS gửi yêu cầu và khoảng thời gian sang SYNC"]
    F --> H["SYNC kết nối CQT, gửi yêu cầu và nhận dữ liệu/phản hồi"]
    H --> I["SYNC lưu XML gốc, PBan, xử lý trùng và cung cấp dữ liệu cho TBSS"]
    I --> G
    G --> J["TBSS đọc MST gửi 04/SS và phân loại chiều"]
    J --> K{"MST tài khoản = MST gửi 04/SS?"}
    K -->|Có| L["Phân loại Bán ra"]
    K -->|Không| M["Đối chiếu hóa đơn mua vào theo bộ khóa"]
    M --> N{"Có ít nhất một hóa đơn mua vào khớp?"}
    N -->|Có| O["Phân loại Mua vào"]
    N -->|Không| P["Để trống chiều phân loại; không đưa vào danh sách Mua vào/Bán ra"]
    L --> Q["Tìm hóa đơn đã tồn tại theo từng dòng thông báo"]
    O --> Q
    P --> R["Bảo toàn thông báo, chưa gán chiều"]
    Q --> S{"Tìm thấy hóa đơn khớp?"}
    S -->|Có| T["Ghi nhận liên kết dòng hóa đơn"]
    S -->|Không| U["Để trống liên kết dòng; có thể được liên kết bổ sung khi hóa đơn mới về"]
```

## 4.2. Nguyên tắc phân loại chiều

- Nếu MST tài khoản đang được xử lý trùng MST gửi/lập 04/SS thì phân loại thông báo thuộc chiều **Bán ra**\.

- Nếu MST tài khoản khác MST gửi/lập 04/SS, TBSS chỉ phân loại **Mua vào** khi tìm thấy ít nhất một hóa đơn mua vào khớp theo bộ khóa liên kết\.

- Nếu MST tài khoản khác MST gửi/lập 04/SS nhưng không tìm thấy hóa đơn mua vào khớp, để trống trường phân loại; không bỏ qua hoặc loại bỏ thông báo khỏi dữ liệu đã được SYNC tiếp nhận\.

- Thông báo chưa xác định được chiều không tự động xuất hiện trong danh sách Mua vào hoặc Bán ra\.

## 4.3. Nguyên tắc tìm và liên kết hóa đơn

- Bộ khóa liên kết gồm: MST người bán trên hóa đơn \+ ký hiệu mẫu hóa đơn \+ ký hiệu hóa đơn \+ số hóa đơn\.

- Khi thông báo 04/SS mới được tiếp nhận, thực hiện đối chiếu từng dòng hóa đơn trong thông báo với các hóa đơn đã tồn tại trong hệ thống; dòng tìm thấy hóa đơn phù hợp thì ghi nhận liên kết, dòng chưa tìm thấy thì để trống liên kết\.

- Khi SYNC phát sự kiện hóa đơn mới sau commit, dùng bộ khóa của hóa đơn mới để tìm các thông báo 04/SS đã tồn tại, bao gồm thông báo có hoặc chưa có dòng hóa đơn liên kết; nếu thông báo chưa được phân loại thì thực hiện phân loại theo quy tắc nghiệp vụ, sau đó bổ sung liên kết nếu đủ điều kiện\. INVOIC không phát sự kiện liên kết 04/SS\.

- Hai chiều xử lý sử dụng chung bộ khóa liên kết; việc không liên kết được tại thời điểm xử lý không làm mất thông báo hoặc dòng hóa đơn\. Có thể thực hiện liên kết bổ sung khi đối tượng tương ứng được đồng bộ về sau\.

- Thông báo đã phân loại nhưng chưa liên kết được hóa đơn vẫn hiển thị trong danh sách theo chiều đã phân loại\.

- Một thông báo có thể có nhiều dòng hóa đơn; kết quả liên kết được xác định độc lập cho từng dòng\.

# 5. Danh sách Module \& Phân rã chức năng

|UC|FR|Tên chức năng|Mô tả ngắn gọn FR|
|---|---|---|---|
|TBSS-UC-001|TBSS-FR-001|Tra cứu Danh sách 04/SS theo từng hóa đơn|Tra cứu từng hóa đơn được kê khai trong thông báo 04/SS đã tiếp nhận từ SYNC theo tài khoản thuế, chiều Mua vào/Bán ra, nhóm PBan \(tab theo mốc thời gian áp dụng\) và các điều kiện lọc trên giao diện; mỗi dòng tương ứng một hóa đơn\.|
|TBSS-UC-002|TBSS-FR-002|Xem bản thể hiện thông báo 04/SS|Cho phép người dùng xem bản thể hiện 04/SS được kết xuất phù hợp với phiên bản XML; không có màn hình chi tiết thông báo riêng\.|
|TBSS-UC-003|TBSS-FR-003|Tải bản in/XML thông báo 04/SS|Cho phép người dùng tải bản in và/hoặc tệp XML gốc của thông báo 04/SS theo dữ liệu, phiên bản được lưu trong hệ thống\.|
|TBSS-UC-004|TBSS-FR-004|Khởi tạo đồng bộ thủ công thông báo 04/SS|Cho phép người dùng khởi tạo đồng bộ thủ công tại màn hình TBSS, chọn khoảng thời gian và gửi yêu cầu sang SYNC\. SYNC thực hiện kết nối CQT, tiếp nhận, lưu trữ và xử lý trùng thông báo; TBSS tiếp nhận dữ liệu SYNC cung cấp\. Việc phân loại và liên kết được thực hiện theo TBSS-UC-005\.|
|TBSS-UC-005|TBSS-FR-005|Phân loại và liên kết thông báo 04/SS mới|Tiếp nhận thông báo 04/SS từ SYNC; phân loại chiều và tìm/liên kết hóa đơn đã tồn tại trong hệ thống cho cả chiều Mua vào và Bán ra\.|
|TBSS-UC-005|TBSS-FR-006|Liên kết thông báo 04/SS với hóa đơn mới|Khi SYNC phát sự kiện hóa đơn mới sau commit, dùng bộ khóa của hóa đơn mới để tìm các thông báo 04/SS đã tồn tại, có hoặc chưa có dòng hóa đơn liên kết; phân loại nếu cần và bổ sung liên kết phù hợp\.|

# 6. Quy tắc nghiệp vụ \(Business Rules\)

|Mã BR|Quy tắc nghiệp vụ|
|---|---|
|TBSS-BR-001|Thông báo 04/SS được phân loại theo chiều nghiệp vụ của hóa đơn được đề cập: Mua vào hoặc Bán ra\. Nếu MST tài khoản trùng MST gửi/lập 04/SS, thông báo thuộc chiều Bán ra\. Phân loại không đổi nội dung thông báo hoặc trạng thái xử lý do CQT trả về\.|
|TBSS-BR-002|Nếu MST tài khoản khác MST gửi/lập 04/SS, hệ thống chỉ phân loại thông báo thuộc chiều Mua vào khi tìm thấy ít nhất một hóa đơn mua vào khớp theo bộ khóa gồm MST người bán, mẫu số hóa đơn, ký hiệu hóa đơn và số hóa đơn\. Hóa đơn đối chiếu phải có type = purchase hoặc purchase\_sco\. Việc phân loại Mua vào không đồng nghĩa mọi dòng trong dshdon đã được liên kết\.|
|TBSS-BR-003|Thông báo 04/SS chưa đủ căn cứ xác định chiều được bảo toàn, không tự gán chiều và không hiển thị trong danh sách Mua vào/Bán ra\. Dữ liệu thông báo không bị xóa chỉ vì chưa xác định được chiều\. Khi hóa đơn tương ứng được đồng bộ về sau, xử lý theo TBSS-BR-006\.|
|TBSS-BR-004|Danh sách Mua vào và Bán ra chỉ hiển thị thông báo đã được phân loại theo chiều tương ứng\. Thông báo chưa xác định được chiều không xuất hiện trong hai danh sách\. Thông báo đã phân loại nhưng chưa liên kết được hóa đơn vẫn hiển thị theo chiều đã phân loại\.|
|TBSS-BR-005|Khi SYNC chuyển thông báo 04/SS đã tiếp nhận, TBSS đối chiếu độc lập từng dòng hóa đơn trong dshdon với hóa đơn đã có theo bộ khóa 4 thành phần\. Tìm thấy hóa đơn khớp thì ghi nhận liên kết; không tìm thấy thì giữ dòng, không tạo liên kết\. Một dòng không khớp không làm dừng các dòng khác\. Không tạo liên kết trùng\.|
|TBSS-BR-006|Khi SYNC đã commit hóa đơn mới và phát sự kiện cho TBSS, TBSS tìm các dòng thông báo 04/SS đã tồn tại theo bộ khóa, phân loại nếu cần và bổ sung quan hệ liên kết còn thiếu, không tạo liên kết trùng\. INVOIC không phát sự kiện liên kết 04/SS\. Việc xác định Mua vào phải đáp ứng TBSS-BR-002\.|
|TBSS-BR-007|TBSS quản lý liên kết ở cấp dòng hóa đơn trong thông báo; một thông báo có thể liên kết nhiều hóa đơn và một hóa đơn có thể liên kết nhiều thông báo\. Cung cấp cho INVOIC cờ `hasTbss` và danh sách `tbssInfo` gồm định danh thông báo, `tchat`, `lydo`, `ngaytb` khi có trong dữ liệu nguồn\. Chỉ cung cấp `tchat` theo dữ liệu nguồn phiên bản 2\.0\.0\.|
|TBSS-BR-008|TBSS nhận diện phiên bản theo `PBan` và diễn giải trường tính chất/loại thông báo theo cấu trúc 2\.0\.0, 2\.1\.0 và 2\.1\.1\. Tab “04/SS – Từ ngày 01/06/2025” là tab mặc định, chứa PBan 2\.1\.0 hoặc 2\.1\.1\. Tab “04/SS – Trước ngày 01/06/2025” chứa PBan 2\.0\.0\. Phân nhóm theo PBan, không theo ngày lập thông báo hoặc ngày đồng bộ\. Với 2\.0\.0, tính chất đọc từ TCTBao/TChat: 1 Hủy, 2 Điều chỉnh, 3 Thay thế, 4 Giải trình; Loai là trường riêng\. Với 2\.1\.0/2\.1\.1, XML `Loai` được diễn giải thành nhãn Thông báo hoặc Giải trình; không dùng `Loai` để suy diễn tính chất của định dạng 2\.0\.0\.|
|TBSS-BR-009|TBSS hiển thị trạng thái phản hồi CQT theo dữ liệu trạng thái SYNC cung cấp\. Đọc `ttxly` và `kqtnhan`, ánh xạ sang nhãn Tiếp nhận, Không tiếp nhận và Thông tin chung lỗi theo mapping đã được xác nhận\. Tổ hợp chưa có mapping thì không tự suy diễn trạng thái\. TBSS không gọi API CQT để lấy hoặc cập nhật trạng thái\.|
|TBSS-BR-010|Mỗi dòng trong “Danh sách 04/SS theo từng hóa đơn” tương ứng một hóa đơn trong dshdon; thông tin cấp thông báo được lặp lại trên các dòng tương ứng\. Một thông báo có nhiều dòng hóa đơn thì hiển thị thành nhiều dòng\. Dòng chưa liên kết vẫn hiển thị nếu thông báo đã được phân loại\.|
|TBSS-BR-011|TBSS bảo toàn XML gốc cùng `PBan` và kết xuất bản thể hiện theo đúng phiên bản thông điệp\. 2\.0\.0, 2\.1\.0 và 2\.1\.1 dùng cấu trúc/mẫu tương ứng\. Chỉ hiển thị trường có trong dữ liệu thực tế của phiên bản\. Thông báo đã lưu tiếp tục xem/in được sau mốc 01/06/2025\. Khi tải XML, cung cấp tệp XML gốc đã lưu, không tạo lại XML từ dữ liệu đã chuẩn hóa\.|
|TBSS-BR-012|Tại cửa sổ xem thông báo 04/SS, số hóa đơn trong bảng chi tiết là liên kết có thể nhấn; khi người dùng nhấn vào số hóa đơn, hệ thống mở màn hình chi tiết của hóa đơn gốc tương ứng tại INVOIC\. Không điều hướng sang hóa đơn thay thế\. Cửa sổ xem không có thao tác in trực tiếp hoặc tải tệp; việc tải bản in/XML thực hiện theo TBSS-FR-003\.|
|TBSS-BR-013|TBSS chỉ gửi yêu cầu đồng bộ thủ công 04/SS sang SYNC khi người dùng đã chọn tài khoản thuế, khoảng ngày hợp lệ và tài khoản đủ điều kiện kết nối theo dữ liệu TAXACC\. Từ ngày không được lớn hơn Đến ngày\. TBSS không kết nối CQT và không retry\.|

# 7. Tài liệu liên quan

|Tài liệu|Nội dung tham chiếu|
|---|---|
|FS-TBSS v0.3|Đặc tả chức năng của module, viết theo BRD này|
|`DOC-04-business-rules.md`|TBSS-BR-001–013|
|`DOC-05-use-cases.md`|TBSS-UC-001–005|
|`DOC-06-srs.md`|TBSS-FR-001–006|
|`DOC-07-acceptance-criteria.md`|TBSS-AC-001–006|
|mSMI – Tài liệu HDSD phần mềm quản lý rủi ro hóa đơn|Mục Quản lý hóa đơn – Xem nhanh thông tin 04SS; mục Thông báo 04SS|
|FE as\-is – `docs/as-is/02-luong-nghiep-vu/04-hoa-don.md`|INV\-07; màn hình `/hoa-don/tbss`; lọc danh sách, xem HTML và in thông báo\.|
|FE as\-is – `docs/as-is/03-quy-tac-va-trang-thai/03-hoa-don.md`|Quy tắc hiển thị/truy xuất hóa đơn liên quan ở màn hình INVOIC\.|
|FE as\-is – `docs/as-is/03-quy-tac-va-trang-thai/10-danh-muc-trang-thai.md`|Quy tắc trạng thái TBSS liên quan `tbss.ttxly` và `tbss.kqtnhan`\.|

---
