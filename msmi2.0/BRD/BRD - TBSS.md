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
|28/11/2026|M|Tạo mới tài liệu BRD phân hệ TBSS||V1\.0 – Draft|

---

# 1\. Căn cứ pháp lý \& Bối cảnh Kinh doanh \(Legal Basis \& Context\)

## 1\.1\. Căn cứ pháp lý \& Bối cảnh Kinh doanh \(Legal Basis \& Context\)

### Căn cứ nghiệp vụ/tài liệu

- **Nghị định số 123/2020/NĐ\-CP** ngày 19/10/2020 của Chính phủ quy định về hóa đơn, chứng từ, và **Nghị định số 70/2025/NĐ\-CP** ngày 20/03/2025 sửa đổi, bổ sung một số điều của Nghị định 123/2020/NĐ\-CP \(quy định cụ thể về xử lý hóa đơn điện tử có sai sót và **Mẫu số 04/SS\-HĐĐT** – Thông báo hóa đơn điện tử có sai sót\)\.

- **Thông tư số 91/2026/TT\-BTC** \(thay thế Thông tư 78/2021/TT\-BTC\) của Bộ Tài chính hướng dẫn thực hiện một số điều của Luật Quản lý thuế và Nghị định 123/2020/NĐ\-CP \(được sửa đổi, bổ sung bởi Nghị định 70/2025/NĐ\-CP\) về hóa đơn, chứng từ điện tử, quy định mẫu biểu và các trường hợp thông báo sai sót theo Mẫu 04/SS\-HĐĐT\.

- **Quyết định số 1450/QĐ\-TCT** ngày 07/10/2021 của Tổng cục Thuế \(và các quyết định sửa đổi, bổ sung chuẩn định dạng dữ liệu hóa đơn điện tử hiện hành\) quy định về thành phần chứa dữ liệu nghiệp vụ hóa đơn điện tử và phương thức truyền nhận với Cơ quan Thuế \(cấu trúc XML của thông báo 04/SS\-HĐĐT, các thẻ `tchat`, `dshdon`, mã trạng thái phản hồi `ttxly`, `kqtnhan` của thông báo tiếp nhận Mẫu 01/TB\-SSĐT\)\.

## 1\.2\. Bối cảnh \& Giá trị mang lại

|Yếu tố|Nội dung chi tiết|
|---|---|
|**Bối cảnh \(Context\)**|Trong quá trình quản lý hóa đơn điện tử, doanh nghiệp có thể phát sinh hoặc tiếp nhận thông báo 04/SS liên quan đến hóa đơn mua vào/bán ra\. Kế toán cần tra cứu được các thông báo đã đồng bộ, xem nội dung và đối chiếu với hóa đơn liên quan\. HDSD hiện có mô tả màn hình quản lý Thông báo 04SS trong nhóm Quản lý hóa đơn\.|
|**Nhu cầu của Doanh nghiệp \(Business Needs\)**|1\. **Tra cứu tập trung:** Tra cứu thông báo 04/SS theo tài khoản thuế, loại hóa đơn và ngày thông báo\. <br>2\. **Theo dõi dữ liệu đồng bộ:** Nhận thông báo tự động sau tiến trình đồng bộ hóa đơn hoặc chủ động đồng bộ tại màn hình danh sách TBSS\. <br>3\. **Đối chiếu nội dung:** Xem bản thể hiện thông báo để kiểm tra nội dung và các hóa đơn được kê khai trong thông báo\. <br>4\. **Lưu/in chứng từ:** In bản thể hiện phục vụ đối chiếu, lưu trữ nghiệp vụ\. <br>5\. **Nhận diện trên hóa đơn:** Nhận biết nhanh hóa đơn có thông báo 04/SS liên quan và truy xuất được thông báo đó từ màn hình hóa đơn\.|
|**Giá trị mang lại \(Values\)**|1\. **Tập trung dữ liệu:** Các thông báo đã đồng bộ được quản lý tại một phân hệ\. <br>2\. **Hỗ trợ kiểm soát:** Kế toán dễ nhận biết và tra cứu thông báo liên quan đến hóa đơn\. <br>3\. **Tăng khả năng đối chiếu:** Có thể xem/in bản thể hiện thông báo để kiểm tra thông tin\. <br>4\. **Liên thông chức năng:** Dữ liệu liên kết được ghi nhận ngay khi đồng bộ để INVOIC sử dụng, không cần màn hình quản lý liên kết độc lập trong TBSS\.|

# 2\. Phạm vi hệ thống

**Phạm vi triển khai:** Phân hệ TBSS thuộc mSMI 2\.0, tập trung vào quản lý các thông báo 04/SS đã được đồng bộ về hệ thống và cung cấp dữ liệu liên quan cho phân hệ INVOIC\.

## 2\.1\. Trong phạm vi triển khai \(In Scope\)

|STT|Phân hệ \(mSMI 2\.0\)|Tên chức năng triển khai|Mục đích triển khai|
|---|---|---|---|
|1|TBSS – Quản lý thông báo<br>|Tra cứu danh sách thông báo 04/SS|Cho phép kế toán tra cứu thông báo đã đồng bộ theo tài khoản thuế, chiều Mua vào/Bán ra và các điều kiện lọc được hỗ trợ trên giao diện\.|
|2|TBSS – Quản lý thông báo|Xem bản thể hiện thông báo 04/SS|Cho phép kế toán mở và xem bản thể hiện HTML của thông báo 04/SS\.|
|3|TBSS – Quản lý thông báo|In thông báo 04/SS|Cho phép kế toán in bản thể hiện thông báo thông qua chức năng in\.|
|4|TBSS – Đồng bộ dữ liệu|Đồng bộ thông báo 04/SS \(gồm phân loại chiều và liên kết hóa đơn gốc\)|Đồng bộ thủ công tại màn hình danh sách TBSS và đồng bộ tự động sau khi hoàn tất đồng bộ hóa đơn \(có lịch chạy, retry\)\. Trong quá trình đồng bộ: xác định chiều Mua vào/Bán ra theo MST và dữ liệu hóa đơn; thông báo đủ điều kiện thì lưu, tìm hóa đơn gốc theo bộ khóa và ghi nhận liên kết\.|

## 2\.2\. Ngoài phạm vi triển khai \(Out of Scope\)

- Xây dựng chức năng xác định, tìm kiếm hoặc liên kết hóa đơn mới thay thế cho hóa đơn gốc từ thông báo 04/SS\.

- Xây dựng chức năng xem thông tin hóa đơn trực tiếp từ bản thể hiện 04/SS, điều hướng từ bản thể hiện 04/SS sang hóa đơn tại INVOIC\.

- Chức năng lập mới và gửi thông báo 04/SS lên CQT trong phạm vi hiện tại\.

- Đặc tả chức năng quản lý tài khoản thuế, token hoặc cấu hình kết nối CQT thuộc phạm vi TAXACC\.

- Thay đổi quy trình nghiệp vụ của CQT\.

# 3\. Thuật ngữ / Từ viết tắt

|Thuật ngữ|Giải thích|
|---|---|
|TBSS|Phân hệ quản lý Thông báo hóa đơn sai sót \(Mẫu 04/SS\-HĐĐT\) trong mSMI\.|
|04/SS\-HĐĐT|Mẫu thông báo hóa đơn điện tử có sai sót\.|
|CQT|Cơ quan Thuế\.|
|EU \(End User\)|Người dùng cuối/khách hàng sử dụng mSMI\.|
|Kế toán viên|Người dùng nghiệp vụ thực hiện tra cứu, xem và in thông báo 04/SS\.|
|INVOIC|Phân hệ quản lý hóa đơn\.|
|TAXACC|Phân hệ quản lý tài khoản/kết nối thuế\.|
|Hóa đơn gốc|Hóa đơn được kê khai trong thông báo 04/SS là hóa đơn có sai sót hoặc có nội dung cần xử lý\.|
|Thông báo Mua vào|Thông báo 04/SS thuộc chiều hóa đơn mua vào theo cách phân loại của hệ thống\.|
|Thông báo Bán ra|Thông báo 04/SS thuộc chiều hóa đơn bán ra theo cách phân loại của hệ thống\.|
|`dshdon`|Danh sách hóa đơn được kê khai trong thông báo 04/SS;|
|`tchat`|Mã tính chất sai sót của dòng hóa đơn trong thông báo 04/SS: 1 – Hủy; 2 – Điều chỉnh; 3 – Thay thế; 4 – Giải trình|
|Bộ khóa đối chiếu|Gồm MST bán, mẫu số hóa đơn, ký hiệu hóa đơn và số hóa đơn\.|
|`type`|Trường phân loại hóa đơn trong dữ liệu INVOIC; các giá trị `purchase` và `purchase_sco` được dùng để nhận diện hóa đơn mua vào theo quy tắc phân loại chiều đã chốt\.|
|`tbssRefId`|Tên trường tham chiếu thông báo 04/SS |

# 4\. Luồng nghiệp vụ

## 4\.1\. Luồng nghiệp vụ tổng quan

```mermaid
flowchart TD
    A["Bắt đầu đồng bộ hóa đơn / đồng bộ thủ công TBSS"] --> B["Lấy thông báo 04/SS từ CQT"]
    B --> C["Đọc MST gửi 04/SS và danh sách hóa đơn trong thông báo"]
    C --> D{"MST tài khoản = MST gửi 04/SS?"}
    D -->|Có| E["Xác định chiều Bán ra"]
    D -->|Không| F["Đối chiếu danh sách hóa đơn tài khoản theo bộ khóa"]
    F --> G{"Có ít nhất 1 hóa đơn khớp và type = purchase hoặc purchase_sco?"}
    G -->|Có| H["Xác định chiều Mua vào"]
    G -->|Không| I["Bỏ qua, không đồng bộ thông báo"]
    E --> J["Lưu thông báo 04/SS"]
    H --> J
    J --> K["Tìm hóa đơn gốc liên quan theo bộ khóa"]
    K --> L{"Tìm thấy hóa đơn liên quan?"}
    L -->|Có| M["Ghi nhận liên kết ngay trong quá trình đồng bộ"]
    L -->|Không| N["Không ghi nhận liên kết"]
    M --> O["Cung cấp dữ liệu liên kết cho INVOIC"]
    N --> P["Kết thúc xử lý thông báo"]
    O --> P
    P --> Q["Hiển thị thông báo trong danh sách TBSS"]
```

# 5\. Danh sách Module \& Phân rã chức năng

|UC|FR|Tên chức năng|Mô tả ngắn gọn FR|
|---|---|---|---|
|TBSS\-UC\-001<br>|TBSS\-FR\-001|Tra cứu danh sách thông báo 04/SS|Cho phép kế toán tra cứu danh sách thông báo đã đồng bộ theo tài khoản thuế, chiều Mua vào/Bán ra và các điều kiện lọc trên giao diện\.|
|TBSS\-UC\-002|TBSS\-FR\-002|Xem bản thể hiện thông báo 04/SS|Cho phép kế toán chọn một thông báo và xem bản thể hiện HTML\.|
|TBSS\-UC\-003|TBSS\-FR\-003|In thông báo 04/SS|Cho phép kế toán in bản thể hiện thông báo đang xem\.|
|TBSS\-UC\-004|TBSS\-FR\-004|Đồng bộ thông báo 04/SS \(gồm phân loại chiều và liên kết hóa đơn gốc\)|Đồng bộ thủ công \(nút tại màn hình danh sách TBSS\) và tự động \(sau đồng bộ hóa đơn, có lịch, retry\)\. Trong quá trình đồng bộ: xác định chiều Mua vào/Bán ra theo MST và bộ khóa; bỏ qua thông báo không đủ điều kiện; lưu thông báo đủ điều kiện, tìm hóa đơn gốc và ghi nhận liên kết nếu tìm thấy\.|

# 6\. Quy tắc nghiệp vụ \(Business Rules\)

|Mã BR|Quy tắc nghiệp vụ|
|---|---|
|TBSS\-BR\-001|Hệ thống xác định chiều thông báo 04/SS theo MST tài khoản và MST gửi 04/SS\. Nếu hai MST trùng nhau, thông báo thuộc chiều Bán ra\.|
|TBSS\-BR\-002|Nếu MST tài khoản khác MST gửi 04/SS, hệ thống đối chiếu danh sách hóa đơn của tài khoản với danh sách hóa đơn trong 04/SS theo bộ khóa gồm MST bán, mẫu số hóa đơn, ký hiệu hóa đơn và số hóa đơn\. Nếu có ít nhất một hóa đơn khớp và `type` là `purchase` hoặc `purchase_sco`, thông báo thuộc chiều Mua vào\.|
|TBSS\-BR\-003|Nếu MST tài khoản khác MST gửi 04/SS nhưng không tồn tại hóa đơn nào khớp theo bộ khóa và điều kiện `type = purchase` hoặc `purchase_sco`, hệ thống bỏ qua và không đồng bộ thông báo 04/SS đó\.|
|TBSS\-BR\-004|Danh sách TBSS quản lý các thông báo 04/SS đã được hệ thống đồng bộ thành công; thông báo không đủ điều kiện phân loại chiều theo TBSS\-BR\-01 đến TBSS\-BR\-03 không được tiếp nhận vào danh sách\.|
|TBSS\-BR\-005|Thông báo 04/SS được đồng bộ thủ công từ giao diện danh sách TBSS\. Đồng bộ tự động được đề xuất thực hiện sau khi đồng bộ hóa đơn tự động hoàn tất, theo lịch cấu hình và có cơ chế retry\.|
|TBSS\-BR\-006|Khi đồng bộ một thông báo đủ điều kiện, hệ thống thực hiện tìm kiếm hóa đơn gốc liên quan ngay trong quy trình đồng bộ, theo bộ khóa `(MST bán, mẫu số hóa đơn, ký hiệu hóa đơn, số hóa đơn)`\.|
|TBSS\-BR\-007|Khi tìm thấy hóa đơn gốc phù hợp, hệ thống ghi nhận quan hệ liên kết giữa thông báo 04/SS và hóa đơn gốc để INVOIC có thể truy xuất thông báo liên quan\. Chỉ các dòng hóa đơn trong thông báo khớp với hóa đơn của tài khoản mới được liên kết; dòng không khớp không ghi nhận liên kết\. |
|TBSS\-BR\-008|Hệ thống không xây dựng chức năng xác định hoặc liên kết hóa đơn mới thay thế cho hóa đơn gốc từ dữ liệu thông báo 04/SS\.|
|TBSS\-BR\-009|Mỗi dòng hóa đơn sai sót trong thông báo có mã tính chất `tchat`: `1` – Hủy; `2` – Điều chỉnh; `3` – Thay thế; `4` – Giải trình\.|
|TBSS\-BR\-010|Dữ liệu thông báo 04/SS phải được lưu trữ nguyên vẹn dưới định dạng XML gốc của CQT; hệ thống hỗ trợ sinh bản thể hiện trực quan \(HTML/PDF\) mô phỏng đúng mẫu in chuẩn Nghị định 123\.|
|TBSS\-BR\-011|Trạng thái phản hồi CQT của thông báo được quản lý theo dữ liệu trạng thái thực tế\. Mapping giữa các trường `ttxly`, `kqtnhan` và nhãn hiển thị: Tiếp nhận, Không tiếp nhận, Thông tin chung lỗi\.|
|TBSS\-BR\-013|Bản thể hiện chỉ để xem nội dung; không có thao tác mở/xem thông tin hóa đơn hoặc điều hướng sang INVOIC\.|
|TBSS\-BR\-012|Một hóa đơn có thể liên kết với nhiều thông báo 04/SS\. |

# 7\. Tài liệu liên quan

|Tài liệu|Nội dung tham chiếu|
|---|---|
|mSMI – Tài liệu HDSD phần mềm quản lý rủi ro hóa đơn|Mục Quản lý hóa đơn – Xem nhanh thông tin 04SS; mục Thông báo 04SS \(mục 6\.17 trong bản HDSD đã rà soát\)\.|
|FE as\-is – `docs/as-is/02-luong-nghiep-vu/04-hoa-don.md`|INV\-07; màn hình `/hoa-don/tbss`; lọc danh sách, xem HTML và in thông báo\.|
|FE as\-is – `docs/as-is/03-quy-tac-va-trang-thai/03-hoa-don.md`|Quy tắc hiển thị/truy xuất hóa đơn liên quan ở màn hình INVOIC\.|
|FE as\-is – `docs/as-is/03-quy-tac-va-trang-thai/10-danh-muc-trang-thai.md`|Quy tắc trạng thái TBSS liên quan `tbss.ttxly` và `tbss.kqtnhan`\.|
|DOC\-v2\.0 – `03-modules/tbss/DOC-04-business-rules.md`|Quy tắc nghiệp vụ TBSS, bao gồm phân loại và liên kết hóa đơn\.|
|DOC\-v2\.0 – `03-modules/tbss/DOC-05-use-cases.md`|Danh sách UC TBSS và luồng truy xuất liên kết hóa đơn – 04/SS\.|
|DOC\-v2\.0 – `03-modules/tbss/DOC-06-srs.md`|Đặc tả yêu cầu chức năng TBSS \(FR\-05 "Liên kết hai chiều" của DOC\-06 không kế thừa: liên kết nằm trong quá trình đồng bộ, chiều INVOIC → TBSS thuộc INVOIC, chiều ngược lại ngoài phạm vi\)\.|
|DOC\-v2\.0 – `03-modules/tbss/DOC-07-acceptance-criteria.md`|Tiêu chí nghiệm thu TBSS\.|

---

