# BRD-RISK v0.2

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
|25/12/2026|S|- Remap 2 UC, 9 FR và BR-001–013 theo DOC-04–07<br>- Bỏ UC-003; sự kiện thuộc UC-001 / FR-001<br>- 05 nhóm tiêu chí rủi ro; MST chỉ hiển thị<br>- Mã tthai 4/5 là cảnh báo thông tin; mã 6 là 01 vi phạm<br>- Ẩn cảnh báo theo RISK-BR-013<br>- RISK không chặn Gán kê khai (Gán ngày kê khai)|BA|v0.2|

---

## 1\. Căn cứ Pháp lý \& Bối cảnh Kinh doanh

### 1\.1 Căn cứ pháp lý

- **Nghị định số 123/2020/NĐ\-CP** \(ngày 19/10/2020\) quy định về hóa đơn, chứng từ — áp dụng cho hóa đơn điện tử thông thường và hóa đơn khởi tạo từ máy tính tiền \(MTT\)\.

- **Luật Quản lý thuế số 108/2025/QH15** \(ban hành ngày 10/12/2025, hiệu lực từ 01/7/2026\): căn cứ hiện hành về quản lý thuế, quản lý tuân thủ, quản lý rủi ro trong quản lý thuế và quản lý, sử dụng hóa đơn điện tử/chứng từ điện tử\.

- **Nghị định số 252/2026/NĐ\-CP** \(ban hành ngày 30/6/2026, hiệu lực từ 01/7/2026\): quy định chi tiết một số điều và biện pháp thi hành Luật Quản lý thuế; là căn cứ liên quan đến quản lý thuế và quản lý rủi ro trong quản lý thuế\.

- **Nghị định số 254/2026/NĐ\-CP** \(ban hành ngày 30/6/2026, hiệu lực từ 01/7/2026\): quy định chi tiết Luật Quản lý thuế về hóa đơn điện tử và chứng từ điện tử; là căn cứ trực tiếp về loại hóa đơn, nội dung, thời điểm lập, quản lý, tra cứu và sử dụng thông tin hóa đơn điện tử\.

- **Thông tư số 89/2026/TT\-BTC** \(ban hành ngày 30/6/2026, hiệu lực từ 01/7/2026\): quy định chi tiết một số nội dung của Luật Quản lý thuế và Nghị định số 252/2026/NĐ\-CP\.

- **Thông tư số 91/2026/TT\-BTC** \(ban hành ngày 30/6/2026, hiệu lực từ 01/7/2026\): quy định một số nội dung của Luật Quản lý thuế và Nghị định số 254/2026/NĐ\-CP về hóa đơn điện tử, chứng từ điện tử\.

- **Thông tư số 94/2026/TT\-BTC** \(ban hành ngày 01/7/2026, hiệu lực từ 01/7/2026\): quy định về quản lý tuân thủ, quản lý rủi ro trong quản lý thuế; là căn cứ tham chiếu cho bối cảnh quản lý rủi ro thuế\.

### 1\.2 Bối cảnh \& Giá trị mang lại

|**Yếu tố**|**Nội dung chi tiết**|
|---|---|
|**Bối cảnh \(Context\)**|Hóa đơn mua vào được RISK kiểm tra khi đồng bộ thành công hoặc theo lịch định kỳ, đối chiếu với năm nhóm tiêu chí rủi ro và lưu kết quả cùng các vi phạm/lý do thiếu dữ liệu vào CSDL\. Tình trạng MST người bán chỉ phục vụ hiển thị, không tham gia tổng hợp kết quả rủi ro\.|
|**Nhu cầu của Doanh nghiệp \(Business Needs\)**|1\. Biết hóa đơn mua vào nào đang Cảnh báo và nguyên nhân tương ứng\.<br>2\. Tra cứu tình trạng MST hoặc CCCD\.<br>3\. Nhận cảnh báo khi hóa đơn thuộc danh sách 1\.500 doanh nghiệp; RISK không chặn Gán kê khai (Gán ngày kê khai)\.|
|**Giá trị mang lại \(Values\)**|1\. Kiểm soát rủi ro thống nhất trên hóa đơn mua vào thông thường và hóa đơn MTT\.<br>2\. Kết quả và danh sách vi phạm được lưu tập trung để các module liên quan sử dụng\.|

---

## 2\. Phạm vi hệ thống

### 2\.1 Trong phạm vi triển khai \(In Scope\)

|**STT**|**Nhóm chức năng**|**Tên chức năng triển khai**|**Mục đích**|
|---|---|---|---|
|1|**Gắn kết quả kiểm tra**<br>|Kiểm tra, tổng hợp và lưu kết quả rủi ro của hóa đơn mua vào\.|Cung cấp kết quả kiểm tra rủi ro cho các module sử dụng\.|
|2|**Năm nhóm kiểm tra**|Kiểm tra mốc thời gian lập hóa đơn, danh sách 1\.500 DN, trạng thái nghiệp vụ hóa đơn, XML/chữ ký số/thông tin các bên, và ngày ký so với ngày lập\. Tình trạng MST người bán chỉ hiển thị\.|Phát hiện và lưu kết quả, vi phạm và lý do thiếu dữ liệu theo từng tiêu chí\.|
|3|**Tra cứu định danh**|Tra cứu thông tin người nộp thuế theo MST, CMND/CCCD; hỗ trợ nhập và xuất dữ liệu Excel\.|Tra cứu thông tin người nộp thuế khi cần\.|
|4|**Tiếp nhận sự kiện và kích hoạt kiểm tra**|Tiếp nhận sự kiện từ SYNC khi hóa đơn được đồng bộ hoặc dữ liệu hóa đơn được cập nhật thành công\.|Kích hoạt kiểm tra rủi ro ban đầu hoặc kiểm tra lại các tiêu chí chịu ảnh hưởng bởi nội dung cập nhật\.|

### 2\.2 Ngoài phạm vi triển khai \(Out of Scope\)

- **Màn danh sách hóa đơn, bộ lọc, và màn xem hóa đơn** → module `INVOIC`\. 

- **Gán kê khai, hủy kê khai, lập tờ khai 01/GTGT** → module hóa đơn và báo cáo\. RISK không chặn Gán kê khai (Gán ngày kê khai), kể cả khi hóa đơn thuộc 1\.500 doanh nghiệp hoặc đang **Cảnh báo**\.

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
|Ẩn cảnh báo|Trạng thái chỉ ảnh hưởng hiển thị cảnh báo. RISK vẫn kiểm tra hoặc kiểm tra lại; không tự bỏ ẩn khi cảnh báo mới phát sinh hoặc thay đổi; không dùng trạng thái ẩn để đổi kết quả rủi ro tổng thể \(RISK-BR-013\)\.|

---

## 4\. Luồng nghiệp vụ

### 4\.1 Luồng tổng quan

```mermaid
flowchart TD
    A([Hóa đơn mua vào đồng bộ thành công hoặc đến lịch kiểm tra định kỳ]) --> B[Thực hiện kiểm tra]
    E0([SYNC phát sự kiện hóa đơn mới hoặc dữ liệu hóa đơn cập nhật thành công]) --> B
    B --> C[Kiểm tra lần lượt năm nhóm tiêu chí rủi ro]
    C --> D{Hóa đơn có đủ dữ liệu đầu vào cho tiêu chí?}
    D -->|Không| E{Có thuộc trường hợp được miễn xử lý thiếu dữ liệu theo RISK-BR-010?}
    E -->|Có| N
    E -->|Không| E1[Ghi nhận lý do thiếu dữ liệu đầu vào; bỏ qua phần kiểm tra phụ thuộc]
    D -->|Có| F{Có cần truy vấn dữ liệu đối chiếu?}
    F -->|Không| H[Thực hiện kiểm tra tiêu chí]
    F -->|Có| G[Truy vấn nguồn dữ liệu đối chiếu]
    G --> I{Truy vấn thành công?}
    I -->|Có| H
    I -->|Không| J[Ghi nhận lỗi truy vấn; đưa vào cơ chế retry]
    H --> K{Phát hiện vi phạm?}
    K -->|Có| L[Ghi nhận vi phạm]
    K -->|Không| M[Không ghi nhận vi phạm]
    E1 --> N
    N{Đã xử lý hết năm nhóm tiêu chí?}
    J --> N
    L --> N
    M --> N
    N -->|Chưa| C
    N -->|Rồi| O{Có vi phạm hoặc thiếu dữ liệu chưa lấy được?}
    O -->|Có| P[Tổng hợp kết quả Cảnh báo]
    O -->|Không| Q[Tổng hợp kết quả Hợp lệ]
    P --> R[Lưu kết quả và chi tiết vi phạm/lý do thiếu dữ liệu vào CSDL]
    Q --> R
    R --> S[INVOIC hiển thị; Báo cáo/Tờ khai sử dụng kết quả]
    J -. Retry thành công sau đó .-> T[Cập nhật kết quả tiêu chí]
    T --> U[Đánh giá lại kết quả tổng thể từ kết quả hiện tại của năm nhóm]
    U --> R
```

---

## 5\. Danh sách Use Case \& Yêu cầu chức năng

|**Mã UC**|**Use Case**|**Mã FR**|**Yêu cầu chức năng \(FR\)**|**Mô tả**|**Ưu tiên**|**Ảnh hưởng đến hệ thống**|
|---|---|---|---|---|---|---|
|RISK-UC-001|Kiểm tra và ghi nhận kết quả rủi ro hóa đơn|RISK-FR-001|Tiếp nhận sự kiện và kích hoạt kiểm tra rủi ro|Tiếp nhận sự kiện từ SYNC khi hóa đơn được đồng bộ hoặc dữ liệu hóa đơn được cập nhật thành công; kích hoạt các tiêu chí kiểm tra tương ứng\.|Must|Điều phối kích hoạt kiểm tra ban đầu hoặc kiểm tra lại các tiêu chí bị ảnh hưởng; chuyển kết quả sang RISK-FR-008 để tổng hợp\.|
|RISK-UC-001|Kiểm tra và ghi nhận kết quả rủi ro hóa đơn|RISK-FR-002|Kiểm tra tình trạng MST người bán|Tra cứu tình trạng MST người bán, lưu nội dung và màu sắc để hiển thị\. Không ghi nhận vi phạm và không tham gia tổng hợp kết quả rủi ro\.|Must|Lưu kết quả tra cứu, không ảnh hưởng việc đánh giá vi phạm rủi ro của hóa đơn\.|
|RISK-UC-001|Kiểm tra và ghi nhận kết quả rủi ro hóa đơn|RISK-FR-003|Kiểm tra ngày lập hóa đơn với thời gian hoạt động của MST người bán|Đối chiếu ngày lập hóa đơn với thời gian hoạt động của người bán để xác định dấu hiệu bất thường\.|Must|Lưu kết quả tiêu chí, vi phạm hoặc lý do thiếu dữ liệu\.|
|RISK-UC-001|Kiểm tra và ghi nhận kết quả rủi ro hóa đơn|RISK-FR-004|Kiểm tra MST người bán thuộc danh sách doanh nghiệp rủi ro|Đối chiếu MST người bán với danh sách doanh nghiệp rủi ro được hệ thống cập nhật, căn cứ thời điểm hiệu lực tại ngày lập hóa đơn\.|Must|Lưu kết quả đối chiếu và thông tin vi phạm\. RISK không chặn Gán kê khai (Gán ngày kê khai)\.|
|RISK-UC-001|Kiểm tra và ghi nhận kết quả rủi ro hóa đơn|RISK-FR-005|Kiểm tra trạng thái nghiệp vụ hóa đơn|Ghi nhận và xử lý thay đổi trạng thái nghiệp vụ của hóa đơn\. Mã 4, 5 ghi cảnh báo thông tin; mã 6 ghi 01 vi phạm\.|Must|Lưu kết quả tiêu chí và thông tin cảnh báo/vi phạm tương ứng\.|
|RISK-UC-001|Kiểm tra và ghi nhận kết quả rủi ro hóa đơn|RISK-FR-006|Kiểm tra XML, chữ ký số và thông tin người bán/người mua|Kiểm tra cấu trúc XML, chữ ký số và mức độ phù hợp của thông tin người bán, người mua trên hóa đơn\.|Must|Lưu kết quả kiểm tra, vi phạm và thông tin cảnh báo ngoại lệ\.|
|RISK-UC-001|Kiểm tra và ghi nhận kết quả rủi ro hóa đơn|RISK-FR-007|Kiểm tra ngày ký so với ngày lập hóa đơn|Đối chiếu ngày ký với ngày lập hóa đơn và ghi nhận trường hợp không trùng khớp\.|Must|Lưu kết quả tiêu chí và cảnh báo nếu có\.|
|RISK-UC-001|Kiểm tra và ghi nhận kết quả rủi ro hóa đơn|RISK-FR-008|Tổng hợp và lưu kết quả kiểm tra rủi ro|Tổng hợp kết quả của 05 tiêu chí đánh giá rủi ro \(RISK-FR-003 đến RISK-FR-007\) để xác định trạng thái rủi ro tổng thể của hóa đơn\.|Must|Lưu kết quả tổng thể và chi tiết kết quả kiểm tra vào CSDL\.|
|RISK-UC-002|Tra cứu MST hoặc CCCD|RISK-FR-009|Tra cứu một mã hoặc nhiều mã|Tra cứu thông tin theo một hoặc nhiều MST/CMND/CCCD; hỗ trợ nhập danh sách bằng Excel và xuất toàn bộ kết quả tra cứu\.|Must|Cung cấp kết quả tra cứu cho người dùng\.|

---

## 6\. Quy tắc nghiệp vụ \(Business Rules\)

|**Mã BR**|**Quy tắc nghiệp vụ**|
|---|---|
|RISK-BR-001|RISK tra cứu tình trạng MST người bán và hiển thị nội dung tình trạng NNT trên màn Tra cứu MST/CCCD và chi tiết hóa đơn\. Màu sắc hiển thị của từng tình trạng được áp dụng theo bảng 8\.2\. Việc thay đổi trạng thái MST chỉ làm thay đổi nội dung và màu sắc hiển thị tương ứng, không tự ghi nhận vi phạm và không làm thay đổi kết quả kiểm tra rủi ro tổng thể\. Quy tắc hiển thị này áp dụng cho cả hóa đơn đã tồn tại trước thời điểm thay đổi trạng thái và hóa đơn được đồng bộ sau thời điểm thay đổi\.|
|RISK-BR-002|Nếu MST người bán thuộc danh sách 1\.500 doanh nghiệp rủi ro do CQT công bố và danh sách có hiệu lực tại ngày lập hóa đơn thì RISK ghi nhận cảnh báo/vi phạm tương ứng\. Việc xác định danh sách áp dụng căn cứ vào ngày lập hóa đơn và thời điểm hiệu lực của danh sách; không đánh giá hồi tố hóa đơn có ngày lập trước thời điểm hiệu lực chỉ vì hóa đơn được đồng bộ về hệ thống sau thời điểm đó\. Kết quả đối chiếu chỉ được lưu làm dữ liệu rủi ro; RISK không chặn Gán kê khai (Gán ngày kê khai)\. Việc đưa hóa đơn vào tờ khai không thuộc phạm vi RISK\.|
|RISK-BR-003|Tiêu chí trạng thái nghiệp vụ hóa đơn chỉ được xử lý khi trạng thái hóa đơn thay đổi; không phát sinh vi phạm trạng thái ở lần lưu/đồng bộ đầu tiên\. Sử dụng sáu mã và nhãn tại mục 8\.1:<br>\- Mã 1, 2, 3: không phát sinh vi phạm theo tiêu chí trạng thái\.<br>\- Khi chuyển sang mã 4 \(Hóa đơn đã bị thay thế\) hoặc mã 5 \(Hóa đơn đã bị điều chỉnh\): phát sinh cảnh báo thông tin, không ghi nhận vi phạm\.<br>\- Khi chuyển sang mã 6 \(Hóa đơn đã bị hủy\): ghi nội dung cảnh báo và ghi nhận 01 vi phạm để tham gia đánh giá kết quả kiểm tra tổng thể\.|
|RISK-BR-004|RISK đối chiếu ngày lập hóa đơn với thời điểm hiệu lực của các mốc thời gian pháp lý của doanh nghiệp người bán theo dữ liệu MST để xác định vi phạm\. Ghi nhận vi phạm khi xảy ra một trong ba trường hợp: <br>\(1\) `invoiceDate < establishedDate` \(ngày lập hóa đơn trước ngày thành lập doanh nghiệp\); <br>\(2\) `suspendFrom <= invoiceDate <= suspendTo` \(ngày lập hóa đơn nằm trong thời gian tạm ngừng kinh doanh, bao gồm cả ngày bắt đầu và ngày kết thúc\); <br>\(3\) `closedDate` có giá trị và `invoiceDate > closedDate` \(ngày lập hóa đơn sau ngày đóng MST\)\. <br>Không dùng ngày ký thay cho ngày lập\. Các trường hợp vi phạm được ghi nhận theo nội dung tại mục 8\.3\.|
|RISK-BR-005|Kiểm tra XML và chữ ký số:<br>\(a\) Cây thẻ XML thiếu hoặc XML sai định dạng cú pháp là một vi phạm độc lập; hiển thị nội dung “Lỗi XML”\.<br>\(b\) Kiểm tra tính toàn vẹn dữ liệu XML sau khi ký theo thông tin chữ ký số; nếu dữ liệu không khớp thì ghi nhận vi phạm\.<br>\(c\) Chứng thư số vi phạm khi thời điểm ký signingTime nằm ngoài khoảng hiệu lực từ validFrom đến validTo\.|
|RISK-BR-006|Đối chiếu tên và địa chỉ người bán/người mua trên hóa đơn theo các nguồn thông tin sau:<br>1\. **Người bán:** Đối chiếu tên và địa chỉ trên hóa đơn với thông tin doanh nghiệp tra cứu theo MST người bán\.<br>2\. **Người mua:** Đối chiếu tên và địa chỉ trên hóa đơn với thông tin đăng ký của tài khoản doanh nghiệp lưu trong CSDL\.<br>3\. **Ngưỡng tương đồng áp dụng cho thông tin được đối chiếu:**<br>  \- Từ 95% trở lên \(bao gồm 95%\): hợp lệ, không phát sinh vi phạm\.<br>  \- Dưới 95%: ghi nhận vi phạm\.|
|RISK-BR-007|Đối chiếu ngày lập và ngày ký hóa đơn: <br>- Ngày ký trùng ngày lập thì tiêu chí hợp lệ, không phát sinh cảnh báo<br>- Ngày ký khác ngày lập thì phát sinh cảnh báo “Ngày ký hóa đơn không trùng ngày lập” và tính là 1 vi phạm\.|
|RISK-BR-008|Chỉ kiểm tra hóa đơn mua vào, bao gồm hóa đơn điện tử thông thường và hóa đơn MTT\. Đối với các tiêu chí sử dụng MST của doanh nghiệp phát hành hóa đơn, sử dụng MST người bán\. Không áp dụng kiểm tra RISK cho hóa đơn bán ra\.|
|RISK-BR-009|Kết quả kiểm tra tổng thể là **Cảnh báo** khi có ít nhất một trong các điều kiện: <br>\(1\) có vi phạm; <br>\(2\) có thiếu dữ liệu bắt buộc ảnh hưởng đến khả năng kết luận theo RISK-BR-010\. <br>Kết quả là **Hợp lệ** khi không có vi phạm, không có thiếu dữ liệu ảnh hưởng đến kết luận và không có cảnh báo thông tin ảnh hưởng đến kết quả tổng thể\. <br>Cần phân biệt: <br>- **vi phạm** là kết quả một quy tắc nghiệp vụ không được đáp ứng; <br>- **thiếu dữ liệu** là không đủ thông tin để thực hiện/kết luận tiêu chí; <br>- **cảnh báo thông tin** chỉ cung cấp thông tin cần lưu ý, không phải vi phạm và không tự làm thay đổi kết quả tổng thể\.  <br>Tổng hợp năm nhóm tiêu chí RISK-FR-003 đến RISK-FR-007\. Tình trạng MST người bán không tham gia tổng hợp\. RISK lưu kết quả tổng thể, danh sách vi phạm, lý do thiếu dữ liệu và nội dung cảnh báo; không quy định màu sắc hoặc cách trình bày trên giao diện\.|
|RISK-BR-010|Áp dụng cho hóa đơn thông thường và hóa đơn MTT:<br>1\. **Không có file XML:** <br>- Đối với hóa đơn thuộc trường hợp phải có XML, ghi nhận lỗi/thiếu dữ liệu với nội dung “Thiếu file XML” và kết luận **Cảnh báo**\. <br>- Hóa đơn gửi bảng tổng hợp \(BTH\) không có XML vẫn ghi nhận nội dung cảnh báo “Hóa đơn gửi bảng tổng hợp không có XML” nhưng không ghi nhận vi phạm hoặc thiếu dữ liệu; không tự động chuyển sang **Cảnh báo** chỉ vì trường hợp này\.<br>2\. **Không đủ dữ liệu kiểm chứng đối với hóa đơn thông thường:** Ghi nhận lý do cụ thể tương ứng với tiêu chí không đủ dữ liệu và kết luận **Cảnh báo**\. Hệ thống vẫn tiếp tục kiểm tra các tiêu chí khác có đủ dữ liệu\.<br>3\. **Hóa đơn MTT:** Nếu thiếu chữ ký số, ngày ký hoặc thông tin người mua thì bỏ qua các bước kiểm tra phụ thuộc trực tiếp vào thông tin bị thiếu; tiếp tục các bước kiểm tra độc lập và các bước còn đủ dữ liệu\. Nếu các bước còn thực hiện được không phát hiện vi phạm thì kết luận **Hợp lệ**\. Nếu có vi phạm ở các bước còn thực hiện được thì kết luận **Cảnh báo**\.<br>4\. **Hóa đơn gửi BTH thiếu ngày ký:** Bỏ qua việc đối chiếu ngày ký với ngày lập; không tự động chuyển sang **Cảnh báo** chỉ vì trường hợp này\.|
|RISK-BR-011|Các tiêu chí rủi ro được hệ thống kiểm tra khi hóa đơn mua vào đồng bộ thành công hoặc theo lịch kiểm tra định kỳ của hệ thống\. Khi một tiêu chí không đủ dữ liệu để kết luận, RISK ghi nhận lý do tương ứng và tiếp tục kiểm tra các tiêu chí khác có đủ dữ liệu\. Trường hợp việc kiểm tra hoặc truy vấn nguồn dữ liệu thất bại, hệ thống áp dụng cơ chế retry\. Khi retry thành công, RISK cập nhật kết quả của tiêu chí đó và đánh giá lại kết quả tổng thể dựa trên kết quả hiện tại của cả năm nhóm\.|
|RISK-BR-012|Khi tra cứu nhiều MST/CMND/CCCD bằng file Excel, hệ thống bỏ qua dòng trống và loại bỏ giá trị trùng trước khi tra cứu\. Nếu file hoặc phạm vi dữ liệu được chọn không có giá trị để tra cứu, hệ thống thông báo “Không tìm thấy dữ liệu” và không thực hiện tra cứu\. Giá trị có dữ liệu nhưng sai định dạng vẫn được gửi tra cứu; nếu không tìm thấy thông tin thì hiển thị Tình trạng “Không tìm thấy thông tin” cho giá trị đó\. Khi xuất kết quả tra cứu ra Excel, hệ thống xuất toàn bộ các dòng kết quả đang hiển thị trên màn hình, bao gồm cả các dòng không tìm thấy thông tin; giữ nguyên nội dung và thứ tự hiển thị\.|
|RISK-BR-013|Trạng thái “Ẩn cảnh báo” chỉ ảnh hưởng đến việc hiển thị cảnh báo, không ảnh hưởng đến việc thực hiện kiểm tra rủi ro hoặc kết quả kiểm tra\. RISK vẫn thực hiện kiểm tra hoặc kiểm tra lại khi hóa đơn được đồng bộ mới hoặc cập nhật dữ liệu theo các quy định tương ứng\. Trường hợp phát sinh cảnh báo mới hoặc cảnh báo thay đổi sau kiểm tra, hóa đơn vẫn giữ trạng thái “Ẩn cảnh báo”; hệ thống không tự động bỏ trạng thái ẩn cảnh báo nhưng vẫn cập nhật nội dung cảnh báo lưu trong hệ thống theo kết quả mới nhất\. Không dùng trạng thái ẩn để thay đổi kết quả rủi ro tổng thể\.|

---

## 7\. Tài liệu liên quan

|**Tài liệu**|**Ghi chú**|
|---|---|
|`FS-RISK` v0.2|Đặc tả chức năng của module, viết theo BRD này|
|`DOC-04-business-rules.md`|RISK-BR-001–013|
|`DOC-05-use-cases.md`|RISK-UC-001, RISK-UC-002|
|`DOC-06-srs.md`|RISK-FR-001–009|
|`DOC-07-acceptance-criteria.md`|RISK-AC-001–010|
|HDSD mSMI, mục Tổng quan, Quản lý hóa đơn, Tình trạng doanh nghiệp|Lịch kiểm tra, ẩn cảnh báo, hai kết quả kiểm tra|
|FE as\-is `assets/archive/as-is-frontend/`|Hai giá trị `warning.status`, ẩn bằng `hide_status`, màn tra cứu MST, màn tình trạng doanh nghiệp, màn admin Trạng thái MST, danh mục trạng thái \(`tthai`, tình trạng NNT\)|

---

## 8\. Phụ lục

### 8\.1 Bảng mã **`tthai`**** của hóa đơn**

|Mã|Nhãn|Kết quả theo RISK-BR-003|
|---|---|---|
|1|Hóa đơn mới|Không phát sinh vi phạm|
|2|Hóa đơn thay thế|Không phát sinh vi phạm|
|3|Hóa đơn điều chỉnh|Không phát sinh vi phạm|
|4|Hóa đơn đã bị thay thế|Cảnh báo thông tin, không ghi nhận vi phạm|
|5|Hóa đơn đã bị điều chỉnh|Cảnh báo thông tin, không ghi nhận vi phạm|
|6|Hóa đơn đã bị hủy|Ghi cảnh báo và 01 vi phạm|

### 8\.2 Bảng mã **tình trạng người nộp thuế**

|Mã|Nội dung tình trạng NNT|Màu sắc hiển thị|
|---|---|---|
|00|NNT đang hoạt động \(đã được cấp GCN ĐKT\)|Xanh lá|
|01|NNT ngừng hoạt động và đã đóng MST|Đỏ|
|02|NNT đã chuyển cơ quan thuế quản lý|Vàng|
|03|NNT ngừng hoạt động nhưng chưa hoàn thành thủ tục đóng MST|Đỏ|
|04|NNT đang hoạt động \(được cấp thông báo MST\)|Vàng|
|05|NNT tạm nghỉ kinh doanh có thời hạn|Cam|
|06|NNT không hoạt động tại địa chỉ đã đăng ký|Đỏ|
|07|NNT chờ làm thủ tục phá sản|Đỏ|
|09|NNT chờ xác minh tình trạng hoạt động tại địa chỉ đã đăng ký|Vàng|
|10|Mã số thuế chờ cập nhật thông tin số định danh cá nhân|Vàng|

### 8\.3 Bảng nội dung chi tiết cảnh báo và vi phạm

|**Nhóm / Mã BR**|**Loại vi phạm**|**Nội dung cảnh báo**|
|---|---|---|
|RISK-BR-010|Thiếu file XML|"Thiếu file XML"|
|RISK-BR-010|Thiếu thông tin kiểm chứng|Lý do cụ thể tương ứng với tiêu chí không đủ dữ liệu|
|RISK-BR-004|`invoiceDate < establishedDate` \(Ngày lập hóa đơn trước ngày thành lập doanh nghiệp\)|"Hóa đơn lập trước ngày doanh nghiệp người bán được cấp phép thành lập"|
|RISK-BR-004|Ngày bắt đầu tạm ngừng kinh doanh \<= Ngày lập \<= Ngày kết thúc tạm ngừng kinh doanh|"Hóa đơn lập trong thời gian doanh nghiệp người bán đang đăng ký tạm ngừng kinh doanh"|
|RISK-BR-004|Có ngày đóng MST và ngày lập \> Ngày đóng MST\.|"Hóa đơn lập sau ngày người bán đã hoàn tất thủ tục đóng mã số thuế"|
|RISK-BR-002|MST thuộc danh sách 1\.500 doanh nghiệp rủi ro|"Doanh nghiệp thuộc danh mục rủi ro cao 1\.500 DN của Tổng cục Thuế"|
|RISK-BR-003|Hóa đơn đã bị thay thế hoặc điều chỉnh|Cảnh báo thông tin theo nhãn tthai mã 4, 5; không ghi nhận vi phạm|
|RISK-BR-003|Hóa đơn đã bị hủy|Nhãn tthai mã 6; ghi cảnh báo và 01 vi phạm|
|RISK-BR-005|Cây thẻ XML bị thiếu hoặc sai định dạng cú pháp<br>|"Lỗi XML"|
|RISK-BR-005|Tính toán mã băm SHA\-256 trên khối dữ liệu nội dung hóa đơn \(\<DLHDon\>\) và giá trị trong thẻ `<DigestValue>` không khớp|"Dữ liệu hóa đơn đã bị can thiệp, chỉnh sửa trái phép sau khi ký số"|
|RISK-BR-005<br>|Trích xuất thời hạn hiệu lực của chứng thư số: `validFrom` và `validTo`: `signingTime > validTo` hoặc `signingTime < validFrom`|"Chữ ký số đã hết hiệu lực tại thời điểm ký"|
|RISK-BR-006|Độ tương đồng tên người bán trên hóa đơn với tên doanh nghiệp tra cứu theo MST người bán dưới 95%|“Sai tên đơn vị bán hàng”|
|RISK-BR-006|Độ tương đồng địa chỉ người bán trên hóa đơn với địa chỉ doanh nghiệp tra cứu theo MST người bán dưới 95% |“Sai địa chỉ đơn vị bán hàng”|
|RISK-BR-006|Độ tương đồng tên người mua trên hóa đơn với tên đăng ký của tài khoản doanh nghiệp trong CSDL dưới 95% |“Sai tên đơn vị mua hàng”|
|RISK-BR-006|Độ tương đồng địa chỉ người mua trên hóa đơn với địa chỉ đăng ký của tài khoản doanh nghiệp trong CSDL dưới 95% |“Sai địa chỉ đơn vị mua hàng”|
|RISK-BR-007|Ngày ký khác ngày lập hóa đơn|"Ngày ký hóa đơn không trùng ngày lập"|
