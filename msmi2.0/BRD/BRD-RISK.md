# BRD\-RISK

# BRD\-RISK

# BRD

## Module RISK – Kiểm soát và cảnh báo rủi ro hóa đơn \(mSMI 2\.0\)

|XEM XÉT VÀ PHÊ DUYỆT|||
|---|---|---|
||**Tên và chức vụ**|**Ngày**|
|Tạo bởi|BA|25/11/2026|
|Xét duyệt bởi|||

**Nội dung sửa đổi**

M \- Mới, S \- Sửa, X \- Xóa

|Ngày|M, S, X|Nội dung sửa đổi|Người sửa đổi|Phiên bản|
|---|---|---|---|---|
|25/11/2026|M|Tạo BRD module RISK|BA|v0\.1|

---

## 1\. Căn cứ Pháp lý \& Bối cảnh Kinh doanh

### 1\.1 Căn cứ pháp lý

- **Luật Quản lý thuế số 38/2019/QH14** \(đặc biệt các quy định về quản lý rủi ro trong quản lý thuế, đăng ký thuế, sử dụng hóa đơn/chứng từ và trách nhiệm/hành vi bị nghiêm cấm liên quan đến hóa đơn\)\.

- **Nghị định số 123/2020/NĐ\-CP** \(ngày 19/10/2020\) quy định về hóa đơn, chứng từ — áp dụng cho hóa đơn điện tử thông thường và hóa đơn khởi tạo từ máy tính tiền \(MTT\)\.

- **Nghị định số 70/2025/NĐ\-CP** \(ngày 20/3/2025, hiệu lực từ 01/6/2025\) sửa đổi, bổ sung một số điều của Nghị định số 123/2020/NĐ\-CP \(cập nhật các quy định về hóa đơn điện tử, thời điểm lập hóa đơn, thông tin MST/số định danh cá nhân và chế tài/nguyên tắc sử dụng hóa đơn\)\.

- **Thông tư số 78/2021/TT\-BTC** \(ngày 17/9/2021\) hướng dẫn thực hiện một số điều của Luật Quản lý thuế và Nghị định số 123/2020/NĐ\-CP \(bao gồm hóa đơn điện tử khởi tạo từ máy tính tiền\)\.

### 1\.2 Bối cảnh \& Giá trị mang lại

|**Yếu tố**|**Nội dung chi tiết**|
|---|---|
|**Bối cảnh \(Context\)**|Hóa đơn mua vào và bán ra đã đồng bộ về hệ thống\. RISK đối chiếu MST với tình trạng tại cơ quan thuế và với danh sách 1500 doanh nghiệp rủi ro, rồi đối chiếu từng hóa đơn với các vi phạm đã chốt\. Kế toán viên xem cờ trên hóa đơn, tra cứu MST hoặc CCCD, và ẩn cảnh báo khi chấp nhận kết quả\.|
|**Nhu cầu của Doanh nghiệp \(Business Needs\)**|1. Biết hóa đơn nào đang Cảnh báo và vì vi phạm nào\. <br>2. Tra cứu tình trạng MST hoặc CCCD\. <br>3. Ẩn hoặc hiện cảnh báo khi cần thiết\. <br>4. Vẫn gán kê khai được khi người bán hoặc người mua thuộc 1\.500 doanh nghiệp\.|
|**Giá trị mang lại \(Values\)**|1. Kiểm soát rủi ro thống nhất trên hóa đơn thông thường và hóa đơn MTT ở cả chiều mua vào, bán ra\. <br>2. Danh sách 1\.500 không chặn kê khai\. <br>3. Người dùng chủ động quản lý trạng thái hiển thị cảnh báo: ẩn khi cần và hiện lại khi cần\. <br>4. Kết quả được đồng bộ nhất quán trên danh sách, báo cáo và tờ khai\.|

---

## 2\. Phạm vi hệ thống

### 2\.1 Trong phạm vi triển khai \(In Scope\)

|**STT**<br>|**Nhóm chức năng**|**Tên chức năng triển khai**|**Mục đích**|
|---|---|---|---|
|1|**Gắn kết quả kiểm tra**|- Quét hóa đơn mua vào và bán ra bao gồm hóa đơn thông thường và hóa đơn khởi tạo từ máy tính tiền\.<br>- Bật **Cảnh báo** khi có một vi phạm<br>- Giữ **Hợp lệ** khi không có vi phạm|Kế toán viên thấy kết quả trên hóa đơn<br>|
|2|**Vi phạm**|- Tình trạng pháp lý MST<br>- Ngày lập lệch thời gian được hoạt động<br>- MST thuộc 1\.500 doanh nghiệp<br>- Hóa đơn hủy, thay thế hoặc điều chỉnh<br>- XML bị sửa sau khi ký; chứng thư số hết hạn tại thời điểm ký; thông tin người bán không khớp<br>- Ngày ký và ngày lập hóa đơn không khớp\.|Đủ một vi phạm thì kết quả là **Cảnh báo**<br>|
|3|**Lịch kiểm tra**|Kiểm tra tự động theo lịch:<br>- Hóa đơn: lỗi 5 phút/lần, thành công 8 giờ/lần<br>- MST: lỗi 5 phút/lần, thành công 2 ngày/lần\.|Mức độ rủi ro được cập nhật liên tục để khớp với thuc tế\.|
|4|**Quản lý trạng thái cảnh báo**|- Ẩn một hóa đơn hoặc nhiều hóa đơn có xác nhận \(ẩn trên chi tiết hóa đơn không cần xác nhận\)<br>- Hiện lại cảnh báo đã ẩn|Ẩn cảnh báo chỉ thay đổi trạng thái hiển thị; hiện lại thì đánh giá lại theo dữ liệu hiện tại<br>|
|5|**Tra cứu định danh**|- Một MST hoặc nhiều MST<br>- CMND hoặc CCCD<br>- Xuất Excel|Xem tình trạng hoạt động khi cần<br>|

### 2\.2 Ngoài phạm vi triển khai \(Out of Scope\)

- **Màn danh sách hóa đơn, bộ lọc, và màn xem hóa đơn** → module `INVOIC`\. 

- **Gán kê khai, hủy kê khai, lập tờ khai 01/GTGT** → module hóa đơn và báo cáo\. RISK không chặn các việc này, kể cả khi hóa đơn thuộc 1\.500 doanh nghiệp hoặc đang **Cảnh báo**\.

- **Cửa sổ hóa đơn liên quan và báo cáo hóa đơn mua vào bị thay thế hoặc điều chỉnh** → module hóa đơn và báo cáo\. RISK chỉ bật **Cảnh báo** khi hóa đơn thuộc các trạng thái đó\.

---

## 3\. Thuật ngữ / Từ viết tắt

|**Thuật ngữ**|**Giải thích**|
|---|---|
|RISK|Module kiểm soát và cảnh báo rủi ro hóa đơn của mSMI|
|INVOIC|Module quản lý hóa đơn mua vào và bán ra|
|MST|Mã số thuế|
|CQT|Cơ quan thuế|
|NNT|Người nộp thuế|
|`tthai`|Trường trạng thái nghiệp vụ của hóa đơn \(mới, thay thế, điều chỉnh, bị thay thế, bị điều chỉnh, bị hủy\)|
|Đã đồng bộ về hệ thống|Hóa đơn đã được tải về mSMI từ cổng thuế hoặc hộp thư|
|Kết quả kiểm tra|**Cảnh báo** hoặc **Hợp lệ** trên một hóa đơn|
|Nội dung cảnh báo|Dòng chữ nói vi phạm nào làm hóa đơn thành **Cảnh báo**|
|1\.500 doanh nghiệp|Danh sách doanh nghiệp rủi ro cao về hóa đơn, lấy từ cơ quan thuế|
|Ẩn cảnh báo|Chuyển kết quả kiểm tra từ **Cảnh báo** thành **Hợp lệ**, không nhập lý do|

---

## 4\. Luồng nghiệp vụ

### 4\.1 Luồng tổng quan

```mermaid
flowchart TD
    A([Hóa đơn mua vào hoặc bán ra đã đồng bộ về hệ thống]) --> B[Kiểm tra theo lịch]
    B --> C{Có một vi phạm?}
    C -->|Có| D[Kết quả = Cảnh báo]
    C -->|Không| E[Kết quả = Hợp lệ]
    D --> F[Kế toán viên xem trên hóa đơn hoặc Tình trạng doanh nghiệp]
    E --> F
    F --> G{Ẩn cảnh báo?}
    G -->|Có| H[Kết quả = Hợp lệ]
    G -->|Không| F
    F --> I[Tra cứu MST hoặc CCCD khi cần]
```

---

## 5\. Danh sách Use Case \& Yêu cầu chức năng

|**Mã UC**|**Use Case**|**Mã FR**|**Yêu cầu chức năng \(FR\)**|**Mô tả**|**Ưu tiên**|**Ảnh hưởng đến hệ thống**|
|---|---|---|---|---|---|---|
|RISK\-UC\-001|Gắn và xem cảnh báo trên hóa đơn|RISK\-FR\-001|Bật Cảnh báo theo vi phạm|Áp dụng cho hóa đơn thông thường và hóa đơn MTT ở cả chiều mua vào, bán ra\. Đủ một vi phạm thì **Cảnh báo**, kèm nội dung vi phạm\. Không có vi phạm thì **Hợp lệ**|Must|Thêm logic kiểm tra sáu loại vi phạm\. Thêm hai trường Kết quả kiểm tra và Nội dung cảnh báo hiển thị trên danh sách của `INVOIC`|
|RISK\-UC\-001|Gắn và xem cảnh báo trên hóa đơn|RISK\-FR\-002|Kiểm tra rủi ro hóa đơn|Kiểm tra:<br>- MST: tình trạng pháp lý,  thuộc 1\.500 doanh nghiệp<br>- Hóa đơn: Ngày lập lệch thời gian được hoạt động MST; Ngày lập so với ngày ký; Hóa đơn hủy, thay thế hoặc điều chỉnh; XML bị sửa sau khi ký, chữ ký hết hạn lúc ký, hoặc tên người bán lệch Vẫn gán kê khai và lập tờ khai được|Must|Thêm danh sách vi phạm làm nguồn đối chiếu; xác định khả năng áp dụng từng tiêu chí cho MTT\. Không thêm bước chặn ở gán kê khai và tờ khai|
|RISK\-UC\-002|Tra cứu MST hoặc CCCD|RISK\-FR\-003|Tra cứu một mã hoặc nhiều mã|MST, CMND hoặc CCCD\. Nhập tay hoặc từ file Excel\. Có xuất Excel|Must|Màn Kiểm tra tình trạng MST: tra một mã, nhiều mã, xuất Excel|
|RISK\-UC\-003|Quản lý trạng thái cảnh báo|RISK\-FR\-004|Ẩn cảnh báo<br>|Một hóa đơn trên màn xem \(thực hiện ngay\) hoặc nhiều hóa đơn trên danh sách \(sau hộp xác nhận\)\. Kết quả thành **Hợp lệ**|Must|Nút Ẩn cảnh báo trên màn xem và danh sách\. Hộp xác nhận khi ẩn nhiều\. Cập nhật kết quả trên danh sách, báo cáo, tờ khai|
|RISK\-UC\-003|Quản lý trạng thái cảnh báo|RISK\-FR\-005|Hiện cảnh báo đã ẩn<br>|Cho phép hiện lại cảnh báo của một hóa đơn đã ẩn\. Sau thao tác, hệ thống bỏ trạng thái ẩn và hiện lại kết quả theo vi phạm hiện tại\.|Must|Thao tác "Hiện cảnh báo" thay cho "Ẩn cảnh báo" trên màn xem chi tiết của hóa đơn đã ẩn cảnh báo; cập nhật kết quả hiển thị trên danh sách, báo cáo, tờ khai|

---

## 6\. Quy tắc nghiệp vụ \(Business Rules\)

|**Mã BR**|**Quy tắc nghiệp vụ**|
|---|---|
|RISK\-BR\-001|Hóa đơn mua vào và bán ra được kiểm tra\. Mua vào dùng MST người bán\. Bán ra dùng MST người mua\.|
|RISK\-BR\-002|Có một vi phạm thì kết quả kiểm tra là **Cảnh báo** và có nội dung cảnh báo\. Không có vi phạm thì **Hợp lệ**\. Hai giá trị này là toàn bộ kết quả trên hóa đơn\.|
|RISK\-BR\-003|Áp dụng đối với hóa đơn thường và hóa đơn máy tính tiền \(MTT\) thiếu thông tin phục vụ kiểm tra:<br>1. **Không có file XML:** Trả kết quả “Thiếu file XML”\.<br>2. **Hóa đơn MTT:** Nếu thiếu ít nhất một trong các thông tin gồm chữ ký số, ngày ký hoặc thông tin người mua thì:<br>    - Bỏ qua các bước kiểm tra tương ứng với thông tin bị thiếu\.<br>    - Tiếp tục thực hiện các bước kiểm tra khác đối với những thông tin còn đầy đủ\.<br>    - Nếu không phát hiện vi phạm qua các bước kiểm tra có thể thực hiện, hóa đơn được coi là hợp lệ\.<br>3. **Các trường hợp còn lại:** Nếu hóa đơn có file XML nhưng thiếu thông tin cần thiết để thực hiện kiểm chứng thì trả kết quả “Thiếu thông tin kiểm chứng”\.|
|RISK\-BR\-004|Hệ thống đối chiếu tình trạng pháp lý MST với bảng mã tình trạng NNT tại mục 8\.1\. Các mã được đánh dấu bất thường là điều kiện cảnh báo theo bảng đã chốt\.<br>Màn Tra cứu MST/CCCD hiển thị màu theo mã tình trạng NNT tại mục 8\.1\. Đối với cảnh báo hóa đơn phát sinh từ tình trạng NNT, màu cảnh báo sử dụng màu tương ứng theo bảng mã này\.<br>Màu hiển thị là quy ước trực quan, không thay thế kết quả kiểm tra hóa đơn \(Cảnh báo/Hợp lệ\)\.|
|RISK\-BR\-005|Đối chiếu ngày lập hóa đơn với thời gian hoạt động của MST theo đúng vai trò đối tác: **hóa đơn mua vào** kiểm tra MST người bán; **hóa đơn bán ra** kiểm tra MST người mua\. Cảnh báo khi ngày lập trước ngày bắt đầu được hoạt động, nằm trong khoảng thời gian tạm ngừng, hoặc sau ngày chấm dứt/đóng MST\. Không dùng ngày ký thay cho ngày lập ở quy tắc này\.|
|RISK\-BR\-006|MST thuộc danh sách 1\.500 doanh nghiệp do CQT công bố thì hóa đơn phát sinh cảnh báo\. Với hóa đơn mua vào, đối chiếu MST người bán; với hóa đơn bán ra, đối chiếu MST người mua\. Cảnh báo không chặn gán kê khai hoặc lập tờ khai\.|
|RISK\-BR\-007|Hóa đơn có trạng thái nghiệp vụ thuộc nhóm đã bị thay thế, đã bị điều chỉnh hoặc đã bị hủy thì cảnh báo ở cả chiều mua vào và bán ra\. Áp dụng theo bảng mã `tthai` đã chốt tại mục 8\.1\.|
|RISK\-BR\-008|Kiểm tra tính toàn vẹn XML và chữ ký số: <br>\(a\) XML bị thay đổi sau khi ký: kiểm tra cây thẻ XML, So sánh mã băm SHA\-256 trên khối dữ liệu nội dung hóa đơn \(\<DLHDon\>\) với giá trị trong thẻ `<DigestValue>`; <br>\(b\) Chứng thư số đã hết hạn tại thời điểm ký: kiểm tra thời điểm ký số `signingTime` với thời hạn hiệu lực của chứng thư số: `validFrom` và `validTo`; <br>\(c\) thông tin trên hóa đơn không khớp thông tin chủ thể ký số hoặc thông tin tra cứu từ CQT: đánh gíá độ tương đồng giữa các chuỗi văn bản được chuẩn hóa \(bỏ khoảng trắng thừa, đưa về chữ thường và chuẩn hóa các từ viết tắt\)<br>- So khớp tên người bán trên HĐ \(header\.nbten\) với tên pháp nhân trong CSDL Thuế \(taxcodeinfos\.name\)\.<br>- So khớp tên người mua trên HĐ \(header\.nmten\) với tên đăng ký của tài khoản doanh nghiệp \(account\.company\_name\)\.|
|RISK\-BR\-009|Đối chiếu ngày ký với ngày lập :<br>\(a\)  Cảnh báo "Ngày ký hóa đơn bất thường": `Ngày lập > Ngày ký`;<br>\(b\) Cảnh báo "Ngày ký hóa đơn cần xác nhận": `Ngày lập < Ngày ký`\.<br>\(b\) Hợp lệ: `Ngày ký = Ngày lập`\. |
|RISK\-BR\-010|Thực hiện ngay sau khi hóa đơn được đồng bộ thành công vào hệ thống; sau đó tiếp tục kiểm tra theo lịch định kỳ\. <br>- Lịch kiểm tra MST: lỗi thì thử lại sau 5 phút, thành công thì kiểm tra lại sau 2 ngày\. <br>- Lịch kiểm tra dữ liệu hóa đơn: lỗi thì thử lại sau 5 phút, thành công thì kiểm tra lại sau 8 giờ\. <br>Không dùng lịch kiểm tra định kỳ để trì hoãn lần chấm kết quả đầu tiên sau đồng bộ\.|
|RISK\-BR\-011|Người dùng có thể ẩn cảnh báo của một hóa đơn hoặc nhiều hóa đơn\. Thao tác ẩn không yêu cầu nhập lý do; trường hợp ẩn nhiều hóa đơn phải có hộp thoại xác nhận\.<br>Khi ẩn, kết quả hiển thị trên giao diện chuyển thành Hợp lệ\. Đây chỉ là trạng thái quản lý hiển thị, không làm thay đổi kết quả kiểm tra thực tế, không xóa dữ liệu vi phạm và không thay đổi tình trạng pháp lý hoặc trạng thái nghiệp vụ `tthai` của hóa đơn\.|
|RISK\-BR\-012<br>|Khi người dùng yêu cầu hiển thị lại cảnh báo của hóa đơn đã được ẩn, hệ thống thực hiện đánh giá lại tình trạng rủi ro của hóa đơn\.<br>- Nếu đánh giá lại thành công: Hệ thống cập nhật và hiển thị kết quả cảnh báo theo kết quả kiểm tra mới nhất\.<br>- Nếu đánh giá lại thất bại: Hệ thống hiển thị tình trạng cảnh báo của lần kiểm tra gần nhất, không tự động chuyển hóa đơn sang trạng thái Hợp lệ\.|
|RISK\-BR\-013|Mỗi loại vi phạm được gán một màu cảnh báo theo bảng phân loại vi phạm tại mục 8\.3\.<br>Khi một hóa đơn phát sinh nhiều vi phạm, màu cảnh báo đại diện của hóa đơn được xác định theo màu có mức độ nghiêm trọng cao nhất trong các vi phạm hiện tại, theo thứ tự: Đỏ \> Cam \> Vàng\.<br>Màu cảnh báo đại diện không thay thế kết quả kiểm tra của hóa đơn \(Cảnh báo/Hợp lệ\) và không làm mất thông tin chi tiết của từng vi phạm\.|

---

## 7\. Tài liệu liên quan

|**Tài liệu**|**Ghi chú**|
|---|---|
|`FS-RISK`|Đặc tả chức năng của module, viết theo BRD này|
|`assets/archive/docs-minipower/DOC-v2.0/03-modules/risk/DOC-06-srs.md`|Sáu loại vi phạm\. Không lấy đoạn khóa tờ khai, không lấy mã trạng thái trong file này|
|HDSD mSMI, mục Tổng quan, Quản lý hóa đơn, Tình trạng doanh nghiệp|Lịch kiểm tra, ẩn cảnh báo, hai kết quả kiểm tra|
|FE as\-is `assets/archive/as-is-frontend/`|Hai giá trị `warning.status`, ẩn bằng `hide_status`, màn tra cứu MST, màn tình trạng doanh nghiệp, màn admin Trạng thái MST, danh mục trạng thái \(`tthai`, tình trạng NNT\)|

---

## 8\. Phụ lục

### 8\.1 Bảng mã **`tthai`**** của hóa đơn**

|Mã|Nhãn|Bất thường \(BR\-006\)|Màu|
|---|---|---|---|
|1|Hóa đơn mới|Không|Xanh lá|
|2|Hóa đơn thay thế|Không|Xanh lam|
|3|Hóa đơn điều chỉnh|Không|Xanh lam|
|4|Hóa đơn đã bị thay thế|Có|Cam|
|5|Hóa đơn đã bị điều chỉnh|Có|Cam|
|6|Hóa đơn đã bị hủy|Có|Đỏ|

### 8\.2 Bảng mã **tình trạng người nộp thuế**

|Mã|Nhãn|Bất thường \(BR\-003\)|Màu|
|---|---|---|---|
|00|NNT đang hoạt động \(đã được cấp GCN ĐKT\)|Không|Xanh lá|
|01|NNT ngừng hoạt động và đã đóng MST|Có <br>|Đỏ<br>|
|02|NNT đã chuyển cơ quan thuế quản lý|Có|Vàng|
|03|NNT ngừng hoạt động nhưng chưa hoàn thành thủ tục đóng MST|Có |Đỏ<br>|
|04|NNT đang hoạt động \(được cấp thông báo MST\)|Không|Xanh lá|
|05|NNT tạm nghỉ kinh doanh có thời hạn|Có |Cam|
|06|NNT không hoạt động tại địa chỉ đã đăng ký|Có |Cam|
|07|NNT chờ làm thủ tục phá sản|Có|Đỏ|
|09|NNT chờ xác minh tình trạng hoạt động tại địa chỉ đã đăng ký|Có |Vàng|

### 8\.3 Bảng quy định màu sắc và nội dung chi tiết theo loại vi phạm

|**Nhóm / Mã BR**|**Loại vi phạm**|**Nội dung cảnh báo**|**Màu cảnh báo**|
|---|---|---|---|
|RISK\-BR\-003|Thiếu file XML|"Thiếu file XML"|Cam|
|RISK\-BR\-003|Thiếu thông tin kiểm chứng|"Thiếu thông tin kiểm chứng"|Cam|
|RISK\-BR\-004|Tình trạng pháp lý MST bất thường|Nhãn theo bảng 8\.2 mã 01, 02, 03, 05, 06, 07, 09|Màu tương ứng theo bảng 8\.2|
|RISK\-BR\-005|Ngày lập \< ngày cấp mã số thuế lần đầu|"Hóa đơn lập trước ngày doanh nghiệp người bán được cấp phép thành lập"|Đỏ|
|RISK\-BR\-005|Ngày bắt đầu tạm ngừng kinh doanh \<= Ngày lập \<= Ngày kết thúc tạm ngừng kinh doanh|"Hóa đơn lập trong thời gian doanh nghiệp người bán đang đăng ký tạm ngừng kinh doanh"|Đỏ|
|RISK\-BR\-005|Có ngày đóng MST và ngày lập \> Ngày đóng MST\.|"Hóa đơn lập sau ngày người bán đã hoàn tất thủ tục đóng mã số thuế"|Đỏ|
|RISK\-BR\-006|MST thuộc danh sách 1\.500 doanh nghiệp rủi ro|"Doanh nghiệp thuộc danh mục rủi ro cao 1\.500 DN của Tổng cục Thuế"|Đỏ|
|RISK\-BR\-007|Hóa đơn đã bị thay thế, điều chỉnh hoặc hủy|Nhãn tthai theo bảng 8\.1 \(mã 04, 05, 06\)|Màu tương ứng theo bảng 8\.1|
|RISK\-BR\-008|Cây thẻ XML bị thiếu hoặc sai định dạng cú pháp<br>|"Lỗi XML"|Cam|
|RISK\-BR\-008|Tính toán mã băm SHA\-256 trên khối dữ liệu nội dung hóa đơn \(\<DLHDon\>\) và giá trị trong thẻ `<DigestValue>` không khớp|"Dữ liệu hóa đơn đã bị can thiệp, chỉnh sửa trái phép sau khi ký số"|Đỏ|
|RISK\-BR\-008<br>|Trích xuất thời hạn hiệu lực của chứng thư số: `validFrom` và `validTo`: `signingTime > validTo` hoặc `signingTime < validFrom`|"Chữ ký số đã hết hiệu lực tại thời điểm ký"|Đỏ|
|RISK\-BR\-008|Độ tương đồng tên doanh nghiệp, địa chỉ của NNT với CQT từ 70% đến \<95%|"Tên doanh nghiệp trên hóa đơn có sự khác biệt nhỏ so với tên đăng ký thuế, cần kiểm tra lại"|Cam|
|RISK\-BR\-008|Độ tương đồng tên doanh nghiệp, địa chỉ của NNT với CQT từ \<70% |"Sai lệch nghiêm trọng tên pháp nhân, nghi vấn hóa đơn ghi sai tên đơn vị thụ hưởng"|Đỏ|
|RISK\-BR\-009|Ngày lập \> Ngày ký<br>|"Ngày ký hóa đơn bất thường"|Đỏ|
|RISK\-BR\-009|Ngày lập \< Ngày ký<br>|"Ngày ký hóa đơn cần xác nhận"|Cam<br>|



