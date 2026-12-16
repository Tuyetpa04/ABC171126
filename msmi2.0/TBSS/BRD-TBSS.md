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
|28/11/2026|M|Tạo mới tài liệu BRD phân hệ TBSS||v0.1 – Draft|
|16/12/2026|S|Cập nhật điều hướng từ số hóa đơn sang INVOIC; làm rõ dữ liệu liên kết 04/SS do TBSS quản lý để INVOIC truy xuất||v0.2 – Draft|
|16/12/2026|S|Làm rõ dữ liệu liên kết 04/SS phục vụ INVOIC truy xuất; bỏ thuật ngữ `tbssRefId` khỏi bảng thuật ngữ||v0.3 – Draft|
|16/12/2026|S|Làm rõ BR-010: Loại thông báo trên màn hình định dạng mới được ánh xạ từ trường XML Loai thành Thông báo/Giải trình||v0.4 – Draft|
|16/12/2026|S|Làm rõ màn hình tra cứu là Danh sách 04/SS theo từng hóa đơn; mỗi dòng tương ứng một hóa đơn trong dshdon||v0.5 – Draft|
|16/12/2026|S|Thống nhất căn cứ ánh xạ XML Loai theo BR-010 và xác định mốc chuyển đổi phiên bản tại ngày 01/06/2025 theo Nghị định 70/2025/NĐ-CP||v0.6 – Draft|
|16/12/2026|S|Đổi tên hai tab FR-001 theo mốc thời gian áp dụng; làm rõ phân nhóm dữ liệu vẫn căn cứ PBan||v0.7 – Draft|

---

# 1. Căn cứ pháp lý & Bối cảnh Kinh doanh (Legal Basis & Context)

## 1.1. Căn cứ pháp lý & tài liệu nghiệp vụ

- **Nghị định số 254/2026/NĐ-CP**: căn cứ pháp lý về hóa đơn điện tử, chứng từ điện tử theo bộ quy định được nêu trong tài liệu thống nhất nghiệp vụ.
- **Thông tư số 91/2026/TT-BTC**: căn cứ về hướng dẫn nghiệp vụ và mẫu 04/SS-HĐĐT. Thông tư và mẫu biểu không được xem là đặc tả cấu trúc XML của phiên bản 2.1.1.
- **Quyết định số 1233/QĐ-CT ngày 27/08/2026**: căn cứ kỹ thuật về thành phần dữ liệu nghiệp vụ và phương thức truyền nhận với CQT; quy định giai đoạn tiếp nhận song song thông điệp 2.1.0 và 2.1.1.
- **Quyết định số 1450/QĐ-TCT** và các văn bản sửa đổi, bổ sung liên quan: căn cứ đối chiếu cấu trúc dữ liệu phiên bản 2.0.0, trong đó có các trường TCTBao/TChat, dshdon và dữ liệu trạng thái liên quan.
- Đặc tả XML/XSD chính thức của từng phiên bản 04/SS là căn cứ để đọc và xác định giá trị nguồn. Đối với PBan 2.1.0 và 2.1.1, trường XML `Loai` được ánh xạ thành **Loại thông báo** với hai giá trị hiển thị **Thông báo** và **Giải trình** theo TBSS-BR-010; việc đối chiếu giá trị/mã XML cụ thể được thực hiện theo XML/XSD tương ứng của từng phiên bản.

## 1.2. Bối cảnh & Giá trị mang lại

|Yếu tố|Nội dung chi tiết|
|---|---|
|**Bối cảnh (Context)**|Doanh nghiệp cần quản lý tập trung các thông báo 04/SS liên quan đến hóa đơn mua vào/bán ra. Dữ liệu thông báo được đồng bộ với CQT thông qua phân hệ SYNC; TBSS tiếp nhận dữ liệu do SYNC cung cấp để phân loại, liên kết hóa đơn, tra cứu và xem bản in.|
|**Nhu cầu của Doanh nghiệp (Business Needs)**|1. **Tra cứu tập trung:** Tra cứu thông báo 04/SS theo tài khoản thuế, chiều Mua vào/Bán ra và điều kiện lọc trên giao diện. <br>2. **Đồng bộ dữ liệu:** Hỗ trợ hai cơ chế: đồng bộ tự động sau khi hóa đơn được đồng bộ về hệ thống (TBSS tiếp nhận dữ liệu, không gửi yêu cầu đồng bộ 04/SS) và đồng bộ thủ công do người dùng khởi tạo tại màn hình TBSS (TBSS gửi yêu cầu sang SYNC). <br>3. **Phân loại và đối chiếu:** Tự động xác định chiều thông báo theo MST và dữ liệu hóa đơn; tìm, liên kết từng hóa đơn được kê khai trong thông báo. <br>4. **Xem và tải chứng từ:** Xem bản thể hiện 04/SS trên cửa sổ xem và tải bản in/XML theo chức năng tương ứng; không cung cấp thao tác in trực tiếp tại cửa sổ xem.|
|**Giá trị mang lại (Values)**|1. **Tập trung dữ liệu:** Thông báo 04/SS được quản lý tập trung trong mSMI. <br>2. **Phân định trách nhiệm:** SYNC phụ trách kết nối và đồng bộ với CQT; TBSS phụ trách nghiệp vụ quản lý thông báo. <br>3. **Hỗ trợ kiểm soát:** Kế toán tra cứu được thông báo theo chiều và nhận biết các hóa đơn đã/chưa liên kết. <br>4. **Bảo toàn dữ liệu:** XML gốc và phiên bản thông điệp được bảo toàn để phục vụ tra cứu, xem và tải.|

# 2. Phạm vi hệ thống

**Phạm vi triển khai:** Phân hệ TBSS thuộc mSMI 2.0, tiếp nhận dữ liệu thông báo 04/SS do SYNC đồng bộ với CQT cung cấp; thực hiện phân loại chiều Mua vào/Bán ra, tìm và liên kết hóa đơn, tra cứu danh sách, xem bản thể hiện và tải bản in/XML thông báo.

## 2.1. Trong phạm vi triển khai (In Scope)

|STT|Phân hệ (mSMI 2.0)|Tên chức năng triển khai|Mục đích triển khai|
|---|---|---|---|
|1|TBSS – Quản lý thông báo|Tra cứu Danh sách 04/SS theo từng hóa đơn|Tra cứu các hóa đơn được kê khai trong thông báo 04/SS theo tài khoản thuế, chiều Mua vào/Bán ra, nhóm phiên bản và các điều kiện lọc được hỗ trợ. Mỗi dòng danh sách tương ứng một hóa đơn trong dshdon; một thông báo có nhiều hóa đơn thì hiển thị thành nhiều dòng. Danh sách mặc định hiển thị chiều Bán ra; người dùng có thể chuyển sang Mua vào.|
|2|TBSS – Quản lý thông báo|Xem thông báo 04/SS|Cho phép người dùng xem bản thể hiện theo đúng phiên bản XML; tại bảng chi tiết, nhấn vào số hóa đơn để mở màn hình chi tiết hóa đơn gốc tương ứng tại INVOIC.|
|3|TBSS – Quản lý thông báo|Tải bản in/XML thông báo 04/SS|Cho phép người dùng tải bản in và/hoặc tệp XML gốc của thông báo 04/SS.|
|4|TBSS – Nghiệp vụ tiếp nhận dữ liệu|Đồng bộ thủ công thông báo 04/SS|Cho phép người dùng khởi tạo đồng bộ thủ công tại màn hình TBSS, chọn khoảng thời gian và gửi yêu cầu sang SYNC. SYNC thực hiện kết nối CQT, tiếp nhận và cung cấp dữ liệu cho TBSS.|
|5|TBSS – Phân loại 04/SS và liên kết 04/SS với hóa đơn|Phân loại và liên kết thông báo 04/SS mới|TBSS tiếp nhận thông báo 04/SS từ cơ chế tự động hoặc kết quả đồng bộ thủ công; phân loại chiều và liên kết với hóa đơn đã tồn tại. Khi hóa đơn mới được đồng bộ về, TBSS tìm các thông báo 04/SS đã tồn tại để phân loại nếu cần và bổ sung liên kết phù hợp.|

## 2.2. Ngoài phạm vi triển khai (Out of Scope)

- TBSS trực tiếp kết nối CQT, gọi API CQT, quản lý phiên/token hoặc thực hiện truyền nhận dữ liệu với CQT; các trách nhiệm này thuộc SYNC và các phân hệ liên quan.
- Xây dựng chức năng lập mới và gửi thông báo 04/SS lên CQT.
- Xây dựng chức năng xác định, tìm kiếm hoặc liên kết hóa đơn mới thay thế cho hóa đơn gốc từ thông báo 04/SS.
- Xây dựng màn hình chi tiết thông báo 04/SS riêng. Việc xem chi tiết hóa đơn gốc thuộc INVOIC; từ cửa sổ xem thông báo 04/SS, người dùng được điều hướng sang màn hình chi tiết hóa đơn gốc bằng cách nhấn vào số hóa đơn trong bảng chi tiết.
- Đặc tả chức năng quản lý tài khoản thuế, token hoặc cấu hình kết nối CQT thuộc phạm vi TAXACC.
- Thay đổi quy trình nghiệp vụ của CQT.

# 3. Thuật ngữ / Từ viết tắt

|Thuật ngữ|Giải thích|
|---|---|
|TBSS|Phân hệ quản lý thông báo hóa đơn sai sót (Mẫu 04/SS-HĐĐT) trong mSMI.|
|SYNC|Phân hệ/dịch vụ chịu trách nhiệm kết nối, gửi yêu cầu, nhận dữ liệu/phản hồi từ CQT và lưu dữ liệu đồng bộ.|
|04/SS-HĐĐT|Thông báo hóa đơn điện tử có sai sót.|
|CQT|Cơ quan Thuế.|
|EU (End User)|Người dùng cuối/khách hàng sử dụng mSMI.|
|Kế toán viên|Người dùng nghiệp vụ thực hiện tra cứu, xem bản in và in thông báo 04/SS.|
|INVOIC|Phân hệ quản lý hóa đơn.|
|TAXACC|Phân hệ quản lý tài khoản/kết nối thuế.|
|Hóa đơn gốc|Hóa đơn được kê khai trong thông báo 04/SS là hóa đơn có sai sót hoặc có nội dung cần xử lý.|
|Thông báo Mua vào|Thông báo 04/SS được phân loại thuộc chiều hóa đơn mua vào theo quy tắc nghiệp vụ TBSS.|
|Thông báo Bán ra|Thông báo 04/SS được phân loại thuộc chiều hóa đơn bán ra theo quy tắc nghiệp vụ TBSS.|
|PBan|Trường trong XML gốc dùng để nhận diện phiên bản thông điệp 04/SS.|
|Loai|Trường có ý nghĩa phụ thuộc phiên bản XML; không đồng nhất với TCTBao/TChat.|
|TCTBao/TChat|Chỉ tiêu tính chất thông báo của phiên bản 2.0.0, thể hiện Hủy/Điều chỉnh/Thay thế/Giải trình theo danh mục áp dụng.|
|dshdon|Danh sách hóa đơn được kê khai trong thông báo 04/SS.|
|Bộ khóa liên kết hóa đơn|MST người bán trên hóa đơn, ký hiệu mẫu hóa đơn, ký hiệu hóa đơn và số hóa đơn.|
|type|Trường phân loại hóa đơn trong dữ liệu INVOIC; purchase và purchase_sco được dùng để nhận diện hóa đơn mua vào theo quy tắc phân loại đã chốt.|

# 4. Luồng nghiệp vụ

## 4.1. Luồng nghiệp vụ tổng quan

TBSS không trực tiếp kết nối CQT. Hệ thống hỗ trợ hai cơ chế đồng bộ 04/SS:

1. **Đồng bộ tự động sau khi hóa đơn được đồng bộ về hệ thống:** Dữ liệu/thông báo 04/SS được chuyển sang TBSS theo cơ chế tích hợp của hệ thống, không phát sinh yêu cầu đồng bộ 04/SS từ TBSS. TBSS tiếp nhận thông báo, phân loại chiều và tìm hóa đơn đã tồn tại để liên kết. Ngoài ra, khi hóa đơn mới được đồng bộ về hệ thống, TBSS sử dụng thông tin hóa đơn mới để tìm các thông báo 04/SS đã tồn tại bao gồm thông báo đã có hoặc chưa có dòng hóa đơn liên kết và thực hiện bổ sung liên kết phù hợp.
2. **Đồng bộ thủ công từ màn hình TBSS:** Người dùng khởi tạo chức năng đồng bộ tại màn hình danh sách TBSS và chọn khoảng thời gian cần đồng bộ 04/SS. TBSS gửi yêu cầu sang SYNC; SYNC thực hiện kết nối CQT, gửi yêu cầu, nhận dữ liệu/phản hồi, lưu XML gốc và xử lý thông báo trùng. Sau đó TBSS tiếp nhận thông báo để phân loại chiều và tìm hóa đơn đã tồn tại để liên kết.

Nghiệp vụ được kích hoạt theo hai sự kiện tương ứng hai chức năng: (a) thông báo 04/SS mới được tiếp nhận, TBSS phân loại chiều và tìm/liên kết hóa đơn đã tồn tại; (b) hóa đơn mới được đồng bộ về, TBSS dùng bộ khóa của hóa đơn để tìm các thông báo 04/SS đã tồn tại, bao gồm thông báo đã có hoặc chưa có dòng hóa đơn liên kết, phân loại nếu thông báo chưa được phân loại và bổ sung liên kết phù hợp. Hai chức năng dùng chung bộ khóa và quy tắc nghiệp vụ.

~~~mermaid
flowchart TD
    A["Hóa đơn mới được đồng bộ về hệ thống"] --> B["Tìm thông báo 04/SS đã tồn tại, có hoặc chưa có dòng hóa đơn liên kết"]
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
~~~

## 4.2. Nguyên tắc phân loại chiều

- Nếu MST tài khoản đang được xử lý trùng MST gửi/lập 04/SS thì phân loại thông báo thuộc chiều **Bán ra**.
- Nếu MST tài khoản khác MST gửi/lập 04/SS, TBSS chỉ phân loại **Mua vào** khi tìm thấy ít nhất một hóa đơn mua vào khớp theo bộ khóa liên kết.
- Nếu MST tài khoản khác MST gửi/lập 04/SS nhưng không tìm thấy hóa đơn mua vào khớp, để trống trường phân loại; không bỏ qua hoặc loại bỏ thông báo khỏi dữ liệu đã được SYNC tiếp nhận.
- Thông báo chưa xác định được chiều không tự động xuất hiện trong danh sách Mua vào hoặc Bán ra.

## 4.3. Nguyên tắc tìm và liên kết hóa đơn

- Bộ khóa liên kết gồm: MST người bán trên hóa đơn + ký hiệu mẫu hóa đơn + ký hiệu hóa đơn + số hóa đơn.
- Khi thông báo 04/SS mới được tiếp nhận, thực hiện đối chiếu từng dòng hóa đơn trong thông báo với các hóa đơn đã tồn tại trong hệ thống; dòng tìm thấy hóa đơn phù hợp thì ghi nhận liên kết, dòng chưa tìm thấy thì để trống liên kết.
- Khi hóa đơn mới được đồng bộ về hệ thống, dùng bộ khóa duy nhất của hóa đơn mới để tìm các thông báo 04/SS đã tồn tại, bao gồm thông báo có hoặc chưa có dòng hóa đơn liên kết; nếu thông báo chưa được phân loại thì thực hiện phân loại theo quy tắc nghiệp vụ, sau đó bổ sung liên kết nếu đủ điều kiện.
- Hai chiều xử lý sử dụng chung bộ khóa liên kết; việc không liên kết được tại thời điểm xử lý không làm mất thông báo hoặc dòng hóa đơn. Có thể thực hiện liên kết bổ sung khi đối tượng tương ứng được đồng bộ về sau.
- Thông báo đã phân loại nhưng chưa liên kết được hóa đơn vẫn hiển thị trong danh sách theo chiều đã phân loại.
- Một thông báo có thể có nhiều dòng hóa đơn; kết quả liên kết được xác định độc lập cho từng dòng.

# 5. Danh sách Module & Phân rã chức năng

|UC|FR|Tên chức năng|Mô tả ngắn gọn FR|
|---|---|---|---|
|TBSS-UC-001|TBSS-FR-001|Tra cứu Danh sách 04/SS theo từng hóa đơn|Tra cứu từng hóa đơn được kê khai trong thông báo 04/SS đã tiếp nhận từ SYNC theo tài khoản thuế, chiều Mua vào/Bán ra, nhóm PBan (được đặt tên tab theo mốc thời gian áp dụng) và các điều kiện lọc trên giao diện; mỗi dòng tương ứng một hóa đơn.|
|TBSS-UC-002|TBSS-FR-002|Xem bản in thông báo 04/SS|Cho phép người dùng xem bản in 04/SS được kết xuất phù hợp với phiên bản XML; không có màn hình chi tiết thông báo riêng.|
|TBSS-UC-003|TBSS-FR-003|Tải bản in/XML thông báo 04/SS|Cho phép người dùng tải bản in và/hoặc tệp XML gốc của thông báo 04/SS theo dữ liệu, phiên bản được lưu trong hệ thống.|
|TBSS-UC-004|TBSS-FR-004|Đồng bộ thủ công thông báo 04/SS|Cho phép người dùng khởi tạo đồng bộ thủ công tại màn hình TBSS, chọn khoảng thời gian và gửi yêu cầu sang SYNC. SYNC thực hiện kết nối CQT, tiếp nhận, lưu trữ và xử lý trùng thông báo; TBSS tiếp nhận dữ liệu SYNC cung cấp. Việc phân loại và liên kết được thực hiện theo TBSS-UC-005.|
|TBSS-UC-005|TBSS-FR-005|Phân loại và liên kết thông báo 04/SS mới|Tiếp nhận thông báo 04/SS từ SYNC; phân loại chiều và tìm/liên kết hóa đơn đã tồn tại trong hệ thống cho cả chiều Mua vào và Bán ra.|
|TBSS-UC-005|TBSS-FR-006|Liên kết thông báo 04/SS với hóa đơn mới|Dùng bộ khóa duy nhất của hóa đơn mới để tìm các thông báo 04/SS đã tồn tại, có hoặc chưa có dòng hóa đơn liên kết; phân loại nếu cần và bổ sung liên kết phù hợp.|
# 6. Quy tắc nghiệp vụ (Business Rules)

|Mã BR|Quy tắc nghiệp vụ|
|---|---|
|TBSS-BR-001|Hệ thống xác định chiều thông báo 04/SS theo MST tài khoản và MST gửi/lập 04/SS. Nếu hai MST trùng nhau, thông báo thuộc chiều Bán ra.|
|TBSS-BR-002|Nếu MST tài khoản khác MST gửi/lập 04/SS, hệ thống chỉ phân loại thông báo thuộc chiều Mua vào khi tìm thấy ít nhất một hóa đơn mua vào khớp theo bộ khóa gồm MST người bán trên hóa đơn, ký hiệu mẫu hóa đơn, ký hiệu hóa đơn và số hóa đơn. Hóa đơn đối chiếu phải được nhận diện là hóa đơn mua vào theo type = purchase hoặc purchase_sco.|
|TBSS-BR-003|Không áp dụng quy tắc bỏ qua thông báo khi MST tài khoản khác MST gửi/lập 04/SS nhưng không tìm thấy hóa đơn mua vào khớp. Trường phân loại chiều và liên kết của thông báo/dòng hóa đơn tương ứng được để trống; dữ liệu thông báo không bị loại bỏ chỉ vì không xác định được chiều.|
|TBSS-BR-004|Danh sách Mua vào và Bán ra chỉ hiển thị thông báo đã được phân loại theo chiều tương ứng. Thông báo chưa xác định được chiều được bảo toàn trong dữ liệu tiếp nhận nhưng không tự gán vào một trong hai danh sách. Thông báo đã phân loại nhưng chưa liên kết được hóa đơn vẫn hiển thị theo chiều đã phân loại.|
|TBSS-BR-005|Hệ thống hỗ trợ hai cơ chế đồng bộ 04/SS: (a) đồng bộ tự động sau khi hóa đơn được đồng bộ về hệ thống, trong đó TBSS tiếp nhận dữ liệu 04/SS được chuyển sang, không gửi yêu cầu đồng bộ 04/SS; (b) đồng bộ thủ công do người dùng khởi tạo tại màn hình TBSS, trong đó TBSS gửi yêu cầu và khoảng thời gian cần đồng bộ sang SYNC. Với cơ chế thủ công, SYNC chịu trách nhiệm kết nối CQT, gửi yêu cầu, nhận dữ liệu/phản hồi, lưu XML gốc và xử lý thông báo trùng. Trong cả hai cơ chế, TBSS thực hiện phân loại chiều và liên kết hóa đơn; TBSS không trực tiếp gọi API CQT.|
|TBSS-BR-006|Khi thông báo 04/SS mới được tiếp nhận, TBSS tìm kiếm hóa đơn đã tồn tại theo từng dòng thông báo, sử dụng bộ khóa (MST người bán trên hóa đơn, ký hiệu mẫu hóa đơn, ký hiệu hóa đơn, số hóa đơn).|
|TBSS-BR-007|Khi tìm thấy hóa đơn phù hợp, TBSS ghi nhận và quản lý quan hệ liên kết giữa từng dòng hóa đơn trong thông báo 04/SS và hóa đơn gốc tương ứng. INVOIC truy xuất thông tin 04/SS liên quan đến hóa đơn gốc từ dữ liệu liên kết do TBSS quản lý để phục vụ hiển thị tại màn hình chi tiết hóa đơn. Dữ liệu truy xuất gồm cờ `hasTbss` (true khi hóa đơn có ít nhất một thông báo 04/SS liên kết) và danh sách `tbssInfo` (mỗi phần tử gồm thông tin định danh thông báo, `tchat`, `lydo`, `ngaytb`; `tchat` chỉ có giá trị theo dữ liệu nguồn của phiên bản 2.0.0). Dòng không tìm thấy hóa đơn thì để trống liên kết; việc không liên kết được một dòng không làm mất thông báo hoặc các liên kết của dòng khác.|
|TBSS-BR-008|Hệ thống hỗ trợ ba phiên bản thông điệp 04/SS: 2.0.0, 2.1.0 và 2.1.1. Phân nhóm giao diện theo PBan, không theo ngày lập thông báo hoặc ngày đồng bộ. Danh sách TBSS có hai tab với tên hiển thị cho người dùng: “04/SS – Từ ngày 01/06/2025” (tab mặc định, chứa thông báo có PBan = 2.1.0 hoặc 2.1.1) và “04/SS – Trước ngày 01/06/2025” (chứa thông báo có PBan = 2.0.0). Mốc ngày trong tên tab nhằm giúp người dùng nhận biết giai đoạn áp dụng; hệ thống phân nhóm bản ghi theo PBan, không căn cứ ngày lập thông báo hoặc ngày đồng bộ. Hai tab dùng chung module và dữ liệu nghiệp vụ nền, không tạo hai quy trình đồng bộ hoặc hai kho dữ liệu riêng.|
|TBSS-BR-009|Đối với thông báo có PBan = 2.0.0, tính chất thông báo được đọc từ TCTBao/TChat: 1 – Hủy; 2 – Điều chỉnh; 3 – Thay thế; 4 – Giải trình. Loai là trường riêng, không thay thế cho TCTBao/TChat.|
|TBSS-BR-010|Đối với PBan = 2.1.0 hoặc 2.1.1, không có TCTBao/TChat theo cấu trúc 2.0.0. Trường XML `Loai` được ánh xạ để xác định **Loại thông báo** trên màn hình định dạng mới với hai giá trị hiển thị: **Thông báo** và **Giải trình**. Không sử dụng trường `Loai` để suy diễn tính chất Hủy/Điều chỉnh/Thay thế/Giải trình của định dạng cũ. Quy tắc ánh xạ giá trị XML `Loai` sang hai giá trị hiển thị được áp dụng theo đặc tả XML/XSD tương ứng của từng phiên bản 2.1.0 và 2.1.1.|
|TBSS-BR-011|XML gốc của thông báo phải được bảo toàn cùng thông tin phiên bản PBan. Hệ thống nhận diện phiên bản từ PBan và lựa chọn cách kết xuất bản in phù hợp: 2.0.0 theo cấu trúc/mẫu tương ứng 2.0.0; 2.1.0 và 2.1.1 theo cấu trúc/mẫu tương ứng nhóm 2.1.x. Việc chuẩn hóa dữ liệu không được làm mất hoặc thay đổi ý nghĩa XML nguồn.|
|TBSS-BR-012|Trạng thái phản hồi CQT được tiếp nhận theo dữ liệu trạng thái SYNC cung cấp. Mapping giữa các trường ttxly, kqtnhan và nhãn hiển thị gồm Tiếp nhận, Không tiếp nhận, Thông tin chung lỗi theo mapping trạng thái đã được xác nhận của hệ thống.|
|TBSS-BR-013|Một hóa đơn có thể liên kết với nhiều thông báo 04/SS.|
|TBSS-BR-014|Tại cửa sổ xem thông báo 04/SS, số hóa đơn trong bảng chi tiết là liên kết có thể nhấn; khi người dùng nhấn vào số hóa đơn, hệ thống mở màn hình chi tiết của hóa đơn gốc tương ứng tại phân hệ INVOIC. Hành vi này chỉ điều hướng đến hóa đơn gốc, không tạo màn hình chi tiết thông báo riêng. Cửa sổ xem không có thao tác in trực tiếp hoặc tải tệp; việc tải bản in/XML thực hiện theo FR-003.|
|TBSS-BR-015|Đối với 2.0.0, bản in sử dụng cách kết xuất tương ứng phiên bản 2.0.0. Đối với 2.1.0 và 2.1.1, bản in sử dụng cách kết xuất của phiên bản tương ứng; nếu có khác biệt riêng giữa hai phiên bản thì căn cứ đặc tả và mẫu biểu tương ứng. Thông báo đã lưu phải tiếp tục xem/in được sau mốc chuyển đổi phiên bản ngày **01/06/2025** (ngày Nghị định **70/2025/NĐ-CP** có hiệu lực).|
|TBSS-BR-016|Khi hóa đơn mới được đồng bộ về hệ thống, TBSS sử dụng bộ khóa duy nhất của hóa đơn mới để tìm các thông báo 04/SS đã tồn tại, bao gồm thông báo có hoặc chưa có dòng hóa đơn liên kết. Với thông báo chưa được phân loại, TBSS thực hiện phân loại theo quy tắc nghiệp vụ tương ứng; nếu đủ điều kiện và bộ khóa khớp thì ghi nhận hoặc bổ sung liên kết. Không tạo quan hệ liên kết trùng.|
|TBSS-BR-017|Màn hình tra cứu có tên **Danh sách 04/SS theo từng hóa đơn**. Mỗi dòng danh sách tương ứng với một hóa đơn được kê khai trong `dshdon` của thông báo 04/SS. Một thông báo có nhiều hóa đơn thì hiển thị thành nhiều dòng; các thông tin cấp thông báo được hiển thị lặp lại trên các dòng hóa đơn tương ứng để phục vụ tra cứu. |
# 7\. Tài liệu liên quan

|Tài liệu|Nội dung tham chiếu|
|---|---|
|mSMI – Tài liệu HDSD phần mềm quản lý rủi ro hóa đơn|Mục Quản lý hóa đơn – Xem nhanh thông tin 04SS; mục Thông báo 04SS \(mục 6\.17 trong bản HDSD đã rà soát\)\.|
|FE as\-is – `docs/as-is/02-luong-nghiep-vu/04-hoa-don.md`|INV\-07; màn hình `/hoa-don/tbss`; lọc danh sách, xem HTML và in thông báo\.|
|FE as\-is – `docs/as-is/03-quy-tac-va-trang-thai/03-hoa-don.md`|Quy tắc hiển thị/truy xuất hóa đơn liên quan ở màn hình INVOIC\.|
|FE as\-is – `docs/as-is/03-quy-tac-va-trang-thai/10-danh-muc-trang-thai.md`|Quy tắc trạng thái TBSS liên quan `tbss.ttxly` và `tbss.kqtnhan`\.|
|DOC\-v2\.0 – `03-modules/tbss/DOC-04-business-rules.md`|Quy tắc nghiệp vụ TBSS, bao gồm phân loại và liên kết hóa đơn\.|
|DOC\-v2\.0 – `03-modules/tbss/DOC-05-use-cases.md`|Danh sách UC TBSS và luồng truy xuất liên kết hóa đơn – 04/SS\.|
|DOC\-v2\.0 – `03-modules/tbss/DOC-06-srs.md`|Tài liệu tham chiếu nền về yêu cầu chức năng TBSS; phạm vi hiện tại kế thừa và đặc tả liên kết hai chiều tại TBSS-FR-005 và TBSS-FR-006, trong đó TBSS cung cấp điều hướng từ số hóa đơn trên thông báo 04/SS sang màn hình chi tiết hóa đơn gốc tại INVOIC\.
|DOC\-v2\.0 – `03-modules/tbss/DOC-07-acceptance-criteria.md`|Tiêu chí nghiệm thu TBSS\.|

---

