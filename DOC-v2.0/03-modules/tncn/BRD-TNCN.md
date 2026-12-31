# BRD-TNCN

**BUSINESS REQUIREMENT DOCUMENT (BRD) – mSMI v2.0**

**Phân hệ Quản lý Chứng từ khấu trừ thuế TNCN (TNCN)**

## XEM XÉT VÀ PHÊ DUYỆT

| **XEM XÉT VÀ PHÊ DUYỆT** |  |  |
|---|---|---|
|  | **Tên và chức vụ** | **Ngày** |
| Tạo bởi | BA | 27/11/2026 |
| Xét duyệt bởi |  |  |

## NỘI DUNG SỬA ĐỔI

| **Ngày** | **M/S/X** | **Nội dung sửa đổi** | **Người sửa đổi** | **Phiên bản** |
|---|---|---|---|---|
| 26/11/2026 | M | Dựng BRD phân hệ TNCN | BA | v0.1 |
| 28/12/2026 | S | Cập nhật căn cứ pháp lý; Bỏ tính chất Hủy TNCN; Chuyển đồng bộ TNCN sang SYNC và có cùng logic với hóa đơn. | BA | v0.2 |

## 1. Căn cứ pháp lý & Bối cảnh kinh doanh

### 1\.1\. Căn cứ pháp lý

- **Nghị định 254/2026/NĐ-CP:** Quy định chi tiết về hóa đơn điện tử, chứng từ điện tử; trong đó có quy định về loại chứng từ, nội dung, thời điểm lập, phương thức lập, kết nối, truyền dữ liệu và trách nhiệm quản lý, sử dụng chứng từ khấu trừ thuế thu nhập cá nhân điện tử.

- **Thông tư 91/2026/TT-BTC:** Quy định về đăng ký sử dụng, định dạng, xử lý chứng từ điện tử; ký hiệu mẫu, ký hiệu chứng từ và mẫu chứng từ điện tử tham khảo. Làm căn cứ xác định mẫu số 03/TNCN, quy tắc ký hiệu, đánh số và các nội dung liên quan đến chứng từ khấu trừ thuế TNCN điện tử.

- **Quyết định 1233/QĐ-CT ngày 27/08/2026:** Quy định thành phần chứa dữ liệu nghiệp vụ hóa đơn, chứng từ điện tử và phương thức truyền nhận với cơ quan thuế. Làm căn cứ xác định cấu trúc dữ liệu XML, các trường thông tin nghiệp vụ, kiểu dữ liệu và định dạng thông điệp của chứng từ khấu trừ thuế TNCN điện tử; phục vụ chức năng xem và tải XML.

### 1\.2\. Bối cảnh \& Giá trị mang lại

|Yếu tố|Nội dung chi tiết|
|---|---|
|**Bối cảnh \(Context\)**|Phân hệ **TNCN** đóng vai trò hiển thị, tra cứu và thao tác nghiệp vụ chứng từ khấu trừ thuế TNCN từ **Kho chứng từ**\. Toàn bộ nghiệp vụ quản lý tài khoản CQT, khởi tạo/điều phối phiên đồng bộ và quản lý lịch sử đồng bộ được tập trung tại phân hệ **TAXACC**; TNCN gửi yêu cầu bổ sung dữ liệu sang SYNC khi cần; TAXACC cung cấp thông tin tài khoản CQT và trạng thái kết nối CQT\.|
|**Nhu cầu của Doanh nghiệp \(Business Needs\)**|1\. **Tra cứu \& tổng hợp nhanh** chứng từ khấu trừ thuế TNCN theo tài khoản CQT, MST/CCCD người nộp thuế, trạng thái pháp lý, trạng thái đồng bộ và khoảng thời gian\.<br>2\. **Xem \& in chứng từ** đúng bản thể hiện \(ưu tiên PDF do đơn vị tải lên, sau đó đến PDF hệ thống/CQT hoặc HTML\)\.<br>3\. **Xem \& tải XML/PDF** đơn lẻ hoặc hàng loạt \(tối đa 100 chứng từ\), hỗ trợ yêu cầu bổ sung XML sang TAXACC ngay trong luồng khi thiếu dữ liệu\.<br>4\. **Bổ sung hồ sơ nội bộ:** tải lên PDF đơn vị, cập nhật ghi chú và quản lý tệp đính kèm chứng từ\.|
|**Giá trị mang lại \(Values\)**|1\. **Tập trung dữ liệu:** quản lý thống nhất toàn bộ chứng từ TNCN từ kho chứng từ, giảm thao tác thủ công trên cổng CQT\.<br>2\. **Tối ưu thời gian đối soát \& quyết toán:** hỗ trợ tính tổng nhanh các chỉ tiêu thu nhập và thuế đã khấu trừ, tải/in hàng loạt\.<br>3\. **Tách bạch trách nhiệm \& bảo mật:** phân quyền độc lập giữa TNCN và TAXACC, bảo toàn bản PDF gốc của CQT khi đơn vị bổ sung bản PDF nội bộ\.|

### 1\.3\. Mục tiêu

Xây dựng phân hệ **TNCN** trên nền tảng mSMI v2\.0 kế thừa và chuẩn hóa toàn bộ luồng tra cứu, xem, in, tải XML/PDF và quản lý hồ sơ chứng từ TNCN; đảm bảo ranh giới tích hợp rõ ràng với **TAXACC** và **Kho chứng từ**, vận hành ổn định với dữ liệu lớn\.

---

## 2\. Phạm vi hệ thống

### 2\.1\. Trong phạm vi \(In Scope\)

|STT|Nhóm chức năng|Chức năng triển khai|Mục đích|
|---|---|---|---|
|1|Danh sách chứng từ|\- Tra cứu, lọc đa tiêu chí, phân trang/lazy load<br>\- Xem tổng tiền \(thu nhập chịu thuế, thu nhập tính thuế, thuế đã khấu trừ\)<br>\- Cấu hình cột hiển thị|Tìm nhanh chứng từ và tổng hợp số liệu đối soát|
|2|Xem \& In chứng từ|\- Xem chi tiết chứng từ \(ưu tiên PDF đơn vị → PDF khác → HTML\)<br>\- In một hoặc nhiều chứng từ \(tối đa 100 chứng từ/lần\)|Kiểm tra nội dung, đối soát và lưu trữ bản cứng|
|3|Xem \& Tải XML/PDF|\- Xem XML trực tiếp trên trình duyệt<br>\- Tải XML/PDF đơn lẻ và hàng loạt \(tối đa 100 chứng từ/lần, xuất ZIP\)<br>\- Gửi yêu cầu bổ sung XML sang TAXACC khi dữ liệu chưa sẵn sàng|Lưu trữ điện tử, phục vụ quyết toán và giải trình thuế|
|4|Hồ sơ đi kèm<br>|\- Cập nhật/tải lên PDF của đơn vị<br>\- Thêm, sửa, xóa ghi chú nội bộ<br>\- Thêm, sửa mô tả, xem, xóa tệp đính kèm|Bổ sung bản thể hiện của đơn vị và lưu trữ hồ sơ liên quan|

### 2\.2\. Ngoài phạm vi \(Out of Scope\)

- **Quản lý tài khoản CQT:** Khai báo, cập nhật thông tin đăng nhập và kiểm tra kết nối tài khoản CQT \(thuộc phân hệ **TAXACC**\)\.

- **Điều phối đồng bộ \& Lịch sử phiên:** Thực hiện đồng bộ, chia chunk thời gian, quản lý job và lịch sử đồng bộ \(thuộc phân hệ **TAXACC**\)\.

- **Ghi dữ liệu vào Kho chứng từ:** Tiếp nhận dữ liệu thô từ CQT và ghi/cập nhật vào kho chứng từ \(do **TAXACC** điều phối; **TNCN** chỉ đọc dữ liệu\)\.

- **Phân quyền của TAXACC:** TNCN không dùng chung quyền và không thực hiện kiểm tra quyền của phân hệ TAXACC\.

---

## 3\. Thuật ngữ / Từ viết tắt

|Thuật ngữ|Giải thích|
|---|---|
|**mSMI**|Hệ thống quản lý hóa đơn và chứng từ điện tử của M\-Invoice\.|
|**TNCN**|Thuế Thu nhập Cá nhân / Phân hệ Quản lý Chứng từ khấu trừ thuế TNCN\.|
|**TAXACC**|Phân hệ Quản lý Tài khoản thuế và Điều phối đồng bộ dữ liệu từ Cơ quan thuế\.|
|**Kho chứng từ**|Kho lưu trữ tập trung dữ liệu và tệp tài sản \(XML, PDF, chi tiết\) của chứng từ TNCN\.|
|**CQT**|Cơ quan thuế \(Tổng cục Thuế\)\.|
|**MST / CCCD**|Mã số thuế / Căn cước công dân của người nộp thuế \(cá nhân bị khấu trừ thuế\)\.|
|**Tài khoản CQT**|Tài khoản truy cập cổng thuế điện tử của đơn vị được khai báo tại TAXACC\.|
|**PDF đơn vị**|Tệp PDF bản thể hiện chứng từ do đơn vị tự tải lên hệ thống \(ưu tiên hiển thị cao nhất\)\.|
|**Trạng thái tài sản**|Trạng thái sẵn sàng của tệp kỹ thuật trong kho \(`xml_done`, `xml_pending`, `pdf_done`, `detail_done`\), khác với trạng thái pháp lý của chứng từ\.|
|**EU**|Người dùng cuối \(kế toán viên, nhân sự phụ trách thuế TNCN, kế toán trưởng\)\.|

---

## 4\. Luồng nghiệp vụ tổng quan

### 4\.1\. Luồng tổng quan chức năng trên phân hệ TNCN

```mermaid
flowchart TD
    S([Bắt đầu]) --> A["Đăng nhập & Kiểm tra quyền TNCN"]
    A --> B["Màn hình Danh sách chứng từ TNCN (/chung-tu-tncn)"]

    B --> C["Tra cứu - Lọc - Xem tổng tiền"]
    B --> D["Xem chi tiết chứng từ"]
    B --> E["Xem XML / Tải XML - PDF (Đơn lẻ & Hàng loạt)"]
    B --> F["In chứng từ (Đơn lẻ & hàng loạt)"]
    B --> G["Cập nhật PDF đơn vị - Ghi chú - Tệp đính kèm"]

    C --> Z([Kết thúc])
    D --> Z
    E --> Z
    F --> Z
    G --> Z
```

### 4\.2\. Luồng Xem / Tải XML \& PDF \(Đơn lẻ \& Hàng loạt\)

```mermaid
flowchart TD
    S([Bắt đầu]) --> A["EU chọn 1 hoặc nhiều chứng từ (tối đa 100) + thao tác (Xem XML / Tải XML / Tải PDF)"]
    A --> B{"Thao tác đơn lẻ hay hàng loạt?"}

    B -- "Xem XML (1 chứng từ)" --> C1{"XML đã sẵn sàng trong kho?"}
    C1 -- "Có" --> D1["Lấy XML và mở tab mới để xem"] --> Z([Kết thúc])
    C1 -- "Chưa" --> E1["Gửi yêu cầu bổ sung XML sang TAXACC"]
    E1 --> F1{"TAXACC bổ sung thành công?"}
    F1 -- "Có" --> G1["Làm mới dữ liệu từ kho"] --> D1
    F1 -- "Không / Timeout" --> H1["Thông báo trạng thái xử lý / lỗi"] --> Z

    B -- "Tải XML/PDF (1 hoặc nhiều)" --> C2["Kiểm tra số lượng (1..100) và phân nhóm dữ liệu sẵn sàng / thiếu"]
    C2 --> D2{"Có chứng từ thiếu dữ liệu?"}
    D2 -- "Không" --> E2["Tải tệp đơn lẻ hoặc gói ZIP trực tiếp"] --> Z
    D2 -- "Có" --> F2["Mở cửa sổ xử lý tải hàng loạt"]
    F2 --> G2["Gửi yêu cầu bổ sung dữ liệu thiếu sang TAXACC & theo dõi từng dòng"]
    G2 --> H2{"EU xác nhận tải phần đã sẵn sàng?"}
    H2 -- "Có" --> I2["Tải tệp / ZIP các dòng đủ điều kiện"] --> Z
    H2 -- "Hủy / Không có dòng đạt" --> Z
```

---

## 5\. Danh sách Use Case và chức năng \(UC–FR\)

|UC|FR|Tên chức năng|Mô tả ngắn gọn|
|---|---|---|---|
|**TNCN\-UC\-001**|**TNCN\-FR\-001**|Tra cứu và lọc danh sách chứng từ TNCN|Tra cứu danh sách chứng từ từ kho theo tài khoản CQT, MST/CCCD, trạng thái chứng từ, ngày lập, kết quả đồng bộ, số/ký hiệu; phân trang và tính tổng tiền\.|
|**TNCN\-UC\-002**|**TNCN\-FR\-002**|Xem chi tiết chứng từ TNCN<br>|Hiển thị bản thể hiện chứng từ theo thứ tự ưu tiên \(PDF đơn vị → PDF khác → HTML\), hiển thị cảnh báo \(nếu có\) và các chức năng hồ sơ đi kèm\.|
|**TNCN\-UC\-003**|**TNCN\-FR\-003**|Xem XML chứng từ<br>|Xem XML trên tab mới\.|
|**TNCN\-UC\-004**|**TNCN\-FR\-004**|Tải XML/PDF \(Đơn lẻ \& Hàng loạt\)<br>|tải XML hoặc PDF cho 1 chứng từ hoặc hàng loạt tối đa 100 chứng từ \(xuất ZIP\), kèm luồng gửi yêu cầu bổ sung sang SYNC khi thiếu dữ liệu\.|
|**TNCN\-UC\-005**|**TNCN\-FR\-005**|In chứng từ TNCN \(Đơn lẻ \& Hàng loạt\)|Xem trước bản in và in 1 hoặc nhiều chứng từ \(tối đa 100 chứng từ/lần\) theo bản thể hiện ưu tiên \(PDF/HTML\)\.|
|**TNCN\-UC\-006**|**TNCN\-FR\-006**|Quản lý file đính kèm|Thêm/sửa/xóa file đính kèm chứng từ\.|
|**TNCN\-UC\-007**|**TNCN\-FR\-007**|Quản lý ghi chú nội bộ chứng từ|Tạo, cập nhật và xóa ghi chú nội bộ của từng chứng từ\.|
|**TNCN\-UC\-008**|**TNCN\-FR\-008**|Yêu cầu đồng bộ chứng từ TNCN ngay|Chọn tài khoản CQT và khoảng ngày, kiểm tra điều kiện trước khi gửi yêu cầu sang SYNC và tiếp nhận phản hồi\.|

---

## 6\. Quy tắc nghiệp vụ (Business Rules)

| Mã BR | Quy tắc nghiệp vụ |
|---|---|
| **TNCN-BR-001** | **Phạm vi dữ liệu và phân quyền TNCN**<br>- Người dùng chỉ được xem và thao tác trên các chứng từ khấu trừ thuế TNCN thuộc phạm vi tài khoản CQT được phân quyền tại phân hệ TNCN.<br>- Danh sách chứng từ, kết quả tìm kiếm, dữ liệu chi tiết và các thao tác trên chứng từ phải tuân thủ phạm vi phân quyền của người dùng.<br>- Phân quyền tại TNCN được quản lý độc lập với phân quyền tại TAXACC. Việc người dùng có quyền thao tác trên tài khoản CQT tại TAXACC không mặc nhiên đồng nghĩa với việc người dùng có quyền xem hoặc thao tác trên chứng từ tại TNCN.<br>- TNCN chỉ xử lý dữ liệu trong phạm vi quyền của người dùng, không sử dụng quyền của TAXACC để mở rộng phạm vi dữ liệu được phép truy cập. | |
| **TNCN-BR-002** | **Điều kiện tìm kiếm và lọc chứng từ**<br>- Người dùng có thể tìm kiếm và lọc chứng từ theo các tiêu chí được hỗ trợ trên màn hình danh sách, bao gồm: tài khoản CQT, MST/CCCD người nộp thuế, trạng thái pháp lý, trạng thái đồng bộ, ngày lập, số chứng từ và ký hiệu chứng từ.<br>- Khi người dùng nhập khoảng thời gian tìm kiếm, hệ thống kiểm tra ngày bắt đầu không được lớn hơn ngày kết thúc.<br>- Giá trị MST/CCCD được chuẩn hóa trước khi áp dụng điều kiện tìm kiếm, nhằm bảo đảm việc tìm kiếm không bị ảnh hưởng bởi định dạng nhập liệu không cần thiết.<br>- Các điều kiện tìm kiếm được kết hợp để xác định tập chứng từ thỏa mãn đồng thời các tiêu chí đã chọn.<br>- Khi người dùng thực hiện tìm kiếm mới hoặc thay đổi điều kiện lọc, hệ thống phải cập nhật danh sách chứng từ theo điều kiện mới và tính lại các chỉ tiêu tổng tiền tương ứng.<br>- Kết quả tìm kiếm được hiển thị theo cơ chế phân trang hoặc tải dữ liệu tiếp theo, không yêu cầu tải toàn bộ danh sách chứng từ cùng lúc. | |
| **TNCN-BR-003** | **Quy định trạng thái pháp lý của chứng từ**<br>- Trạng thái pháp lý phản ánh tình trạng pháp lý của chứng từ khấu trừ thuế TNCN theo dữ liệu trạng thái của chứng từ.<br>- Các trạng thái pháp lý được sử dụng gồm:<br>&nbsp;&nbsp;1. **Mới:** Chứng từ mới được lập.<br>&nbsp;&nbsp;2. **Điều chỉnh:** Chứng từ được lập để điều chỉnh thông tin của chứng từ trước đó.<br>&nbsp;&nbsp;3. **Thay thế:** Chứng từ được lập để thay thế chứng từ trước đó.<br>&nbsp;&nbsp;4. **Bị điều chỉnh:** Chứng từ đã được điều chỉnh bởi chứng từ khác.<br>&nbsp;&nbsp;5. **Bị thay thế:** Chứng từ đã được thay thế bởi chứng từ khác.<br>- Hệ thống hiển thị trạng thái pháp lý theo dữ liệu trạng thái của chứng từ, không tự suy diễn hoặc tự chuyển đổi trạng thái dựa trên trạng thái tài sản hay kết quả đồng bộ.<br>- Trạng thái pháp lý được sử dụng để hiển thị và lọc danh sách chứng từ. | |
| **TNCN-BR-004** | **Tổng hợp chỉ tiêu tiền**<br>- Hệ thống tổng hợp các chỉ tiêu tiền trên tập chứng từ thỏa mãn điều kiện tìm kiếm và lọc hiện tại.<br>- Các chỉ tiêu được tổng hợp gồm: tổng thu nhập chịu thuế, tổng thu nhập tính thuế và tổng thuế TNCN đã khấu trừ.<br>- Giá trị tổng hợp được cập nhật khi người dùng thực hiện tìm kiếm mới hoặc thay đổi điều kiện lọc.<br>- Các chỉ tiêu tổng hợp phải tương ứng với cùng tập chứng từ đang được áp dụng trên danh sách, không chỉ giới hạn ở các chứng từ đang hiển thị trên trang hiện tại. | |
| **TNCN-BR-005** | **Ưu tiên nguồn bản thể hiện**<br>- Khi người dùng xem hoặc in chứng từ, hệ thống lựa chọn bản thể hiện theo thứ tự ưu tiên:<br>&nbsp;&nbsp;1. PDF đơn vị do người dùng tải lên.<br>&nbsp;&nbsp;2. PDF khác có sẵn trong Kho chứng từ.<br>&nbsp;&nbsp;3. HTML được hệ thống dựng từ dữ liệu chứng từ.<br>- Nếu nguồn ưu tiên cao hơn không có hoặc không sẵn sàng, hệ thống sử dụng nguồn tiếp theo trong thứ tự ưu tiên.<br>- PDF đơn vị là bản thể hiện do đơn vị bổ sung để phục vụ nghiệp vụ nội bộ. Việc tải lên hoặc cập nhật PDF đơn vị không được xóa, ghi đè hoặc làm thay đổi PDF gốc từ CQT.<br>- Cùng một quy tắc lựa chọn nguồn bản thể hiện được áp dụng cho chức năng xem và in chứng từ. | |
| **TNCN-BR-006** | **Giới hạn tải và in hàng loạt**<br>- Người dùng có thể thực hiện tải hoặc in chứng từ đơn lẻ hoặc hàng loạt.<br>- Mỗi lượt tải hoặc in hàng loạt phải có số lượng chứng từ từ 1 đến 100.<br>- Trường hợp số lượng chứng từ được chọn vượt quá giới hạn, hệ thống không thực hiện yêu cầu hàng loạt và thông báo cho người dùng.<br>- Đối với thao tác tải XML/PDF hàng loạt, hệ thống chỉ đưa các chứng từ có dữ liệu tương ứng sẵn sàng vào kết quả tải.<br>- Trường hợp kết quả tải có nhiều tệp, hệ thống đóng gói các tệp đủ điều kiện thành tệp ZIP.<br>- Đối với thao tác in hàng loạt, hệ thống xử lý các chứng từ đủ điều kiện in theo bản thể hiện được lựa chọn theo BR-005. | |
| **TNCN-BR-007** | **Bổ sung dữ liệu/XML còn thiếu**<br>- Khi người dùng xem hoặc tải XML/PDF mà dữ liệu cần thiết chưa có hoặc chưa sẵn sàng trong Kho chứng từ, TNCN có thể gửi yêu cầu bổ sung dữ liệu sang SYNC.<br>- Yêu cầu bổ sung được gửi kèm thông tin chứng từ cần xử lý để SYNC xác định dữ liệu cần đồng bộ.<br>- SYNC chịu trách nhiệm thực hiện đồng bộ, quản lý quá trình xử lý và kết quả của yêu cầu.<br>- TNCN tiếp nhận kết quả xử lý từ SYNC và cập nhật trạng thái tương ứng trên giao diện.<br>- Khi dữ liệu đã sẵn sàng trong Kho chứng từ, người dùng có thể tiếp tục thực hiện thao tác xem hoặc tải dữ liệu.<br>- Trường hợp xử lý không thành công hoặc không nhận được kết quả, hệ thống thông báo tình trạng xử lý để người dùng biết và không coi dữ liệu là đã được bổ sung thành công.<br>- Việc điều phối đồng bộ, chia khoảng thời gian, quản lý job và lịch sử đồng bộ thuộc phạm vi SYNC/TAXACC, không thuộc trách nhiệm xử lý nghiệp vụ của TNCN. | |
| **TNCN-BR-008** | **Quản lý PDF đơn vị và tệp đính kèm**<br>- Người dùng được phép bổ sung PDF đơn vị cho chứng từ nhằm lưu trữ và sử dụng làm bản thể hiện ưu tiên khi xem hoặc in.<br>- Tệp PDF tải lên phải đáp ứng các điều kiện về định dạng, dung lượng và số lượng tệp được hệ thống quy định.<br>- Việc tải lên PDF đơn vị không được làm thay đổi hoặc xóa PDF gốc từ CQT trong Kho chứng từ.<br>- Người dùng có thể quản lý tệp đính kèm của chứng từ thông qua các thao tác: thêm tệp, cập nhật mô tả tệp, xem tệp và xóa tệp đính kèm.<br>- Các thao tác quản lý tệp phải được thực hiện trong phạm vi chứng từ mà người dùng được phân quyền.<br>- Hệ thống kiểm tra điều kiện của tệp trước khi tiếp nhận hoặc cập nhật tệp. | |
| **TNCN-BR-009** | **Yêu cầu đồng bộ chứng từ TNCN từ TNCN sang SYNC**<br>- Người dùng có thể yêu cầu đồng bộ chứng từ TNCN ngay từ phân hệ TNCN bằng cách lựa chọn tài khoản CQT và khoảng thời gian cần đồng bộ.<br>- Trước khi gửi yêu cầu sang SYNC, TNCN kiểm tra tính hợp lệ của khoảng thời gian: ngày bắt đầu không được lớn hơn ngày kết thúc.<br>- TNCN tiếp nhận thông tin tài khoản CQT và trạng thái kết nối CQT do TAXACC cung cấp.<br>- TNCN kiểm tra trạng thái kết nối của tài khoản được lựa chọn. Chỉ gửi yêu cầu đồng bộ khi tài khoản đáp ứng điều kiện kết nối.<br>- Nếu khoảng thời gian không hợp lệ hoặc tài khoản không đáp ứng điều kiện kết nối, TNCN thông báo cho người dùng và không gửi yêu cầu đồng bộ sang SYNC.<br>- Nếu các điều kiện hợp lệ, TNCN gửi yêu cầu đồng bộ sang SYNC với thông tin tài khoản CQT và khoảng thời gian người dùng đã lựa chọn.<br>- TNCN tiếp nhận phản hồi từ SYNC và thông báo kết quả tiếp nhận yêu cầu cho người dùng.<br>- Việc thực hiện đồng bộ, chia khoảng thời gian thành các chunk, quản lý job và lịch sử xử lý thuộc trách nhiệm của SYNC, không thuộc phạm vi xử lý của TNCN. | |
| **TNCN-BR-010** | **Ghi chú nội bộ chứng từ**<br>- Mỗi chứng từ được phép có tối đa một ghi chú nội bộ.<br>- Ghi chú nội bộ có độ dài tối đa 500 ký tự.<br>- Người dùng có thể tạo mới hoặc cập nhật nội dung ghi chú của chứng từ.<br>- Khi đã có ghi chú, thao tác lưu nội dung mới sẽ cập nhật ghi chú hiện tại, không tạo thêm ghi chú thứ hai cho cùng chứng từ.<br>- Người dùng có thể xóa ghi chú bằng cách xóa trắng nội dung và lưu.<br>- Ghi chú nội bộ phục vụ quản lý và trao đổi nghiệp vụ trong đơn vị, không làm thay đổi dữ liệu gốc của chứng từ từ CQT. | |

---

## 7\. Tài liệu liên quan

|Tài liệu|Ghi chú|
|---|---|
|Đặc tả luồng nghiệp vụ Chứng từ TNCN \(`luong-chi-tiet-cac-UC-TNCN.md`\)|Tài liệu phân định ranh giới TAXACC – TNCN và hành vi FE hiện tại|
|BRD\-INVOIC v0\.1 \(`BRD-INVOIC.md`\)|Tài liệu tham chiếu chuẩn cấu trúc BRD và quy tắc tải/in hàng loạt của mSMI v2\.0|

