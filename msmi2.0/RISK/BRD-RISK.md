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
|25/11/2026|M|Tạo BRD module RISK|BA|v0.1|
|19/12/2026|S|Hợp nhất và cập nhật BRD RISK: phạm vi, quy tắc nghiệp vụ, cảnh báo/vi phạm, tra cứu và xuất Excel, kiểm tra ngày lập hóa đơn, phụ lục 8.3 và NFR-02|BA|v0.2|
|19/12/2026|S|Chi tiết hóa thông báo sai lệch tên/địa chỉ người bán và người mua tại phụ lục 8.3; thuật toán so khớp để mở|BA|v0.3|
|21/12/2026|S|Bổ sung RISK-UC-003 và RISK-FR-009 về tiếp nhận sự kiện từ SYNC và kích hoạt kiểm tra rủi ro|BA|v0.4|

---

## 1\. Căn cứ Pháp lý \& Bối cảnh Kinh doanh

### 1\.1 Căn cứ pháp lý

- **Luật Giao dịch điện tử số 20/2023/QH15** (ban hành ngày 22/6/2023, hiệu lực từ 01/7/2024): căn cứ chung về thông điệp dữ liệu và giao dịch điện tử, liên quan đến việc tiếp nhận, lưu trữ và xử lý dữ liệu hóa đơn điện tử.

- **Luật Dữ liệu số 60/2024/QH15** (ban hành ngày 30/11/2024, hiệu lực từ 01/7/2025): căn cứ về quản trị, xử lý, khai thác và sử dụng dữ liệu trong hoạt động của hệ thống.

- **Luật Bảo vệ dữ liệu cá nhân số 91/2025/QH15** (ban hành ngày 26/6/2025, hiệu lực từ 01/01/2026): áp dụng đối với hoạt động xử lý dữ liệu cá nhân trong phạm vi chức năng sử dụng thông tin định danh cá nhân và thông tin cá nhân trên hóa đơn.

- **Luật Quản lý thuế số 108/2025/QH15** (ban hành ngày 10/12/2025, hiệu lực từ 01/7/2026): căn cứ hiện hành về quản lý thuế, quản lý tuân thủ, quản lý rủi ro trong quản lý thuế và quản lý, sử dụng hóa đơn điện tử/chứng từ điện tử.

- **Nghị định số 252/2026/NĐ-CP** (ban hành ngày 30/6/2026, hiệu lực từ 01/7/2026): quy định chi tiết một số điều và biện pháp thi hành Luật Quản lý thuế; là căn cứ liên quan đến quản lý thuế và quản lý rủi ro trong quản lý thuế.

- **Nghị định số 254/2026/NĐ-CP** (ban hành ngày 30/6/2026, hiệu lực từ 01/7/2026): quy định chi tiết Luật Quản lý thuế về hóa đơn điện tử và chứng từ điện tử; là căn cứ trực tiếp về loại hóa đơn, nội dung, thời điểm lập, quản lý, tra cứu và sử dụng thông tin hóa đơn điện tử.

- **Thông tư số 89/2026/TT-BTC** (ban hành ngày 30/6/2026, hiệu lực từ 01/7/2026): quy định chi tiết một số nội dung của Luật Quản lý thuế và Nghị định số 252/2026/NĐ-CP.

- **Thông tư số 91/2026/TT-BTC** (ban hành ngày 30/6/2026, hiệu lực từ 01/7/2026): quy định một số nội dung của Luật Quản lý thuế và Nghị định số 254/2026/NĐ-CP về hóa đơn điện tử, chứng từ điện tử.

- **Thông tư số 94/2026/TT-BTC** (ban hành ngày 01/7/2026, hiệu lực từ 01/7/2026): quy định về quản lý tuân thủ, quản lý rủi ro trong quản lý thuế; là căn cứ tham chiếu cho bối cảnh quản lý rủi ro thuế.

**Lưu ý về văn bản giai đoạn trước:** Nghị định số 123/2020/NĐ-CP, Nghị định số 70/2025/NĐ-CP và Thông tư số 32/2025/TT-BTC thuộc khung quy định trước ngày 01/7/2026; không liệt kê các văn bản này như căn cứ hiện hành của BRD tại thời điểm cập nhật. Theo điều khoản hiệu lực của Thông tư số 91/2026/TT-BTC, Thông tư số 32/2025/TT-BTC hết hiệu lực kể từ ngày 01/7/2026. Việc xử lý hóa đơn phát sinh trước thời điểm hiệu lực mới thực hiện theo điều khoản chuyển tiếp tương ứng của văn bản hiện hành.

### 1\.2 Bối cảnh \& Giá trị mang lại

|**Yếu tố**|**Nội dung chi tiết**|
|---|---|
|**Bối cảnh (Context)**|Hóa đơn mua vào được RISK kiểm tra theo cơ chế của hệ thống dựa trên năm nhóm tiêu chí đánh giá rủi ro (RISK-FR-002 đến RISK-FR-006); RISK-FR-001 thực hiện tra cứu tình trạng MST để lưu nội dung và màu sắc hiển thị. Kết quả đánh giá rủi ro cùng các vi phạm/lý do thiếu dữ liệu được lưu vào CSDL.|
|**Nhu cầu của Doanh nghiệp (Business Needs)**|1. Biết hóa đơn mua vào nào đang Cảnh báo và nguyên nhân tương ứng.<br>2. Tra cứu tình trạng MST hoặc CCCD.<br>3. Quản lý việc sử dụng hóa đơn thuộc danh sách 1.500 doanh nghiệp theo quy trình kê khai.|
|**Giá trị mang lại (Values)**|1. Kiểm soát rủi ro thống nhất trên hóa đơn mua vào thông thường và hóa đơn MTT.<br>2. Kết quả và danh sách vi phạm được lưu tập trung để các module liên quan sử dụng.|

---

## 2\. Phạm vi hệ thống

### 2.1 Trong phạm vi triển khai (In Scope)

|**STT**|**Nhóm chức năng**|**Tên chức năng triển khai**|**Mục đích**|
|---|---|---|---|
|1|**Gắn kết quả kiểm tra**|Kiểm tra, tổng hợp và lưu kết quả rủi ro của hóa đơn mua vào.|Cung cấp kết quả kiểm tra rủi ro cho các module sử dụng.|
|2|**Năm nhóm tiêu chí đánh giá rủi ro và tra cứu tình trạng MST**|Kiểm tra thông tin người bán, trạng thái hóa đơn, XML, chữ ký số và thông tin các bên trên hóa đơn.|Phát hiện và lưu kết quả, vi phạm và lý do thiếu dữ liệu theo từng tiêu chí.|
|3|**Tra cứu định danh**|Tra cứu thông tin người nộp thuế theo MST, CMND/CCCD; hỗ trợ nhập và xuất dữ liệu Excel.|Tra cứu thông tin người nộp thuế khi cần.|
|4|**Tiếp nhận sự kiện và kích hoạt kiểm tra**|Tiếp nhận sự kiện từ SYNC khi hóa đơn được đồng bộ hoặc dữ liệu hóa đơn được cập nhật thành công.|Kích hoạt kiểm tra rủi ro ban đầu hoặc kiểm tra lại các tiêu chí chịu ảnh hưởng bởi nội dung cập nhật.|


Ngoài phạm vi triển khai \(Out of Scope\)

- **Màn danh sách hóa đơn, bộ lọc, và màn xem hóa đơn** → module `INVOIC`\. 

- **Hiển thị kết quả/cảnh báo trên giao diện hóa đơn** → module `INVOIC`. RISK chỉ thực hiện kiểm tra và lưu kết quả, dữ liệu vi phạm/lý do thiếu dữ liệu.

- **Gán hóa đơn vào kỳ kê khai** → module `INVOIC`; RISK không chặn thao tác này, kể cả khi hóa đơn thuộc 1.500 doanh nghiệp hoặc đang **Cảnh báo**.<br>- **Gom hóa đơn để lập tờ khai 01/GTGT và đưa dữ liệu vào tờ khai/tính thuế** → module `REPORT`; chỉ thực hiện sau khi Kế toán trưởng xác nhận theo RISK-BR-006.

- **Cửa sổ hóa đơn liên quan và báo cáo hóa đơn mua vào bị thay thế hoặc điều chỉnh** → module hóa đơn và báo cáo. RISK chỉ ghi nhận nội dung cảnh báo tương ứng với trạng thái hóa đơn; mã `tthai` 4/5 không được tính là vi phạm và không làm thay đổi kết quả kiểm tra tổng thể. Việc hiển thị nội dung cảnh báo trên giao diện hóa đơn thuộc INVOIC.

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
|Nội dung cảnh báo|Nội dung thể hiện vi phạm, thiếu dữ liệu hoặc điều kiện cảnh báo ảnh hưởng đến kết quả kiểm tra tổng thể.|
|1\.500 doanh nghiệp|Danh sách doanh nghiệp rủi ro cao về hóa đơn, lấy từ cơ quan thuế|

---

## 4. Luồng nghiệp vụ

### 4.1 Luồng tổng quan

```mermaid
flowchart TD
    A([Hóa đơn mua vào đồng bộ thành công hoặc đến lịch kiểm tra định kỳ]) --> B[Thực hiện kiểm tra]
    E0([SYNC phát sự kiện hóa đơn mới hoặc dữ liệu hóa đơn cập nhật thành công]) --> B
    B --> C[Tra cứu tình trạng MST và kiểm tra năm nhóm tiêu chí đánh giá rủi ro]
    C --> D{Hóa đơn có đủ dữ liệu đầu vào cho tiêu chí?}
    D -->|Không| E{Có thuộc trường hợp được miễn xử lý thiếu dữ liệu theo BR-003?}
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
    N{Đã xử lý tra cứu MST và năm nhóm tiêu chí đánh giá rủi ro?}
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
    T --> U[Đánh giá lại kết quả tổng thể từ kết quả hiện tại của năm nhóm tiêu chí đánh giá rủi ro (RISK-FR-002 đến RISK-FR-006)]
    U --> R
```

**Nguyên tắc xử lý dữ liệu và retry:** (1) Nếu hóa đơn thiếu dữ liệu đầu vào, RISK ghi nhận lý do, bỏ qua phần kiểm tra phụ thuộc dữ liệu đó và tiếp tục các tiêu chí khác; không retry. Các trường hợp được miễn xử lý thiếu dữ liệu theo BR-003 không bị tính là thiếu dữ liệu gây Cảnh báo. (2) Nếu hóa đơn có dữ liệu đầu vào nhưng truy vấn nguồn dữ liệu đối chiếu thất bại, RISK ghi nhận lỗi/thiếu dữ liệu, đưa vào cơ chế retry và tiếp tục các tiêu chí khác có đủ dữ liệu. Trong thời gian chưa lấy được dữ liệu, tiêu chí đó được xử lý theo nguyên tắc thiếu dữ liệu và có thể làm kết quả tổng thể là **Cảnh báo**. Khi retry thành công đối với một trong năm nhóm tiêu chí đánh giá rủi ro (RISK-FR-002 đến RISK-FR-006), cập nhật kết quả tiêu chí và đánh giá lại kết quả tổng thể từ kết quả hiện tại của năm nhóm. Retry của RISK-FR-001 chỉ cập nhật thông tin tình trạng MST phục vụ hiển thị, không làm thay đổi kết quả tổng thể. Số lần và khoảng thời gian retry chưa được quy định trong BRD. **Nguyên tắc trạng thái:** Hệ thống chỉ sử dụng trạng thái thực hiện kiểm tra **Đã kiểm tra**; không bổ sung trạng thái riêng như Đang kiểm tra, Chưa kiểm tra hoặc Kiểm tra lỗi.

## 5. Danh sách Use Case & Yêu cầu chức năng

Mục này liệt kê các Use Case và yêu cầu chức năng thuộc RISK. RISK thực hiện kiểm tra và lưu kết quả; INVOIC đọc dữ liệu để hiển thị kết quả.

|**Mã UC**|**Use Case**|**Mã FR**|**Yêu cầu chức năng (FR)**|**Mô tả**|**Ưu tiên**|**Ảnh hưởng đến hệ thống**|
|---|---|---|---|---|---|---|
|RISK-UC-001|Kiểm tra và ghi nhận kết quả rủi ro hóa đơn|RISK-FR-001|Kiểm tra tình trạng MST người bán|Kiểm tra/tra cứu tình trạng MST người bán, xác định trạng thái hiện tại và thông tin tình trạng tương ứng để hiển thị.|Must|Lưu kết quả tra cứu, nội dung và màu sắc hiển thị tình trạng MST; không ghi nhận trạng thái MST là vi phạm và không đưa kết quả FR-001 vào tổng hợp kết quả rủi ro.|
|RISK-UC-001|Kiểm tra và ghi nhận kết quả rủi ro hóa đơn|RISK-FR-002|Kiểm tra ngày lập hóa đơn với thời gian hoạt động của MST người bán|Đối chiếu ngày lập hóa đơn với thời gian hoạt động của người bán để xác định dấu hiệu bất thường.|Must|Lưu kết quả tiêu chí, vi phạm hoặc lý do thiếu dữ liệu.|
|RISK-UC-001|Kiểm tra và ghi nhận kết quả rủi ro hóa đơn|RISK-FR-003|Kiểm tra MST người bán thuộc danh sách doanh nghiệp rủi ro|Đối chiếu MST người bán với danh sách doanh nghiệp rủi ro được hệ thống cập nhật.|Must|Lưu kết quả đối chiếu và thông tin vi phạm.|
|RISK-UC-001|Kiểm tra và ghi nhận kết quả rủi ro hóa đơn|RISK-FR-004|Kiểm tra trạng thái nghiệp vụ hóa đơn|Ghi nhận và xử lý thay đổi trạng thái nghiệp vụ của hóa đơn.|Must|Lưu kết quả tiêu chí và thông tin cảnh báo/vi phạm tương ứng.|
|RISK-UC-001|Kiểm tra và ghi nhận kết quả rủi ro hóa đơn|RISK-FR-005|Kiểm tra XML, chữ ký số và thông tin người bán/người mua|Kiểm tra cấu trúc XML, chữ ký số và mức độ phù hợp của thông tin người bán, người mua trên hóa đơn.|Must|Lưu kết quả kiểm tra, vi phạm và thông tin cảnh báo ngoại lệ.|
|RISK-UC-001|Kiểm tra và ghi nhận kết quả rủi ro hóa đơn|RISK-FR-006|Kiểm tra ngày ký so với ngày lập hóa đơn|Đối chiếu ngày ký với ngày lập hóa đơn và ghi nhận trường hợp không trùng khớp.|Must|Lưu kết quả tiêu chí và cảnh báo nếu có.|
|RISK-UC-001|Kiểm tra và ghi nhận kết quả rủi ro hóa đơn|RISK-FR-007|Tổng hợp và lưu kết quả kiểm tra rủi ro|Tổng hợp kết quả của 05 tiêu chí đánh giá rủi ro (RISK-FR-002 đến RISK-FR-006) để xác định trạng thái rủi ro tổng thể của hóa đơn; kết quả kiểm tra tình trạng MST tại RISK-FR-001 được lưu để hiển thị, không tính là vi phạm và không tham gia tổng hợp.|Must|Lưu kết quả tổng thể và chi tiết kết quả kiểm tra vào CSDL.|
|RISK-UC-002|Tra cứu MST hoặc CCCD|RISK-FR-008|Tra cứu một mã hoặc nhiều mã|Tra cứu thông tin theo một hoặc nhiều MST/CMND/CCCD; hỗ trợ nhập danh sách bằng Excel và xuất toàn bộ kết quả tra cứu đang hiển thị theo RISK-BR-011.|Must|Cung cấp kết quả tra cứu cho người dùng.|
|RISK-UC-003|Tiếp nhận sự kiện và kích hoạt kiểm tra rủi ro|RISK-FR-009|Tiếp nhận sự kiện và kích hoạt kiểm tra rủi ro|Tiếp nhận sự kiện từ SYNC khi hóa đơn được đồng bộ hoặc dữ liệu hóa đơn được cập nhật thành công; kích hoạt các nhóm kiểm tra tương ứng trong 06 nhóm kiểm tra (RISK-FR-001 đến RISK-FR-006).|Must|Điều phối kích hoạt kiểm tra ban đầu hoặc kiểm tra lại các nhóm kiểm tra bị ảnh hưởng; chuyển kết quả của 05 tiêu chí đánh giá rủi ro sang RISK-FR-007 để tổng hợp.|

**Ngoài phạm vi chức năng RISK:** Hiển thị danh sách hóa đơn, danh sách cảnh báo/vi phạm và chi tiết cảnh báo thuộc INVOIC.

## 6. Quy tắc nghiệp vụ (Business Rules)

|**Mã BR**|**Quy tắc nghiệp vụ**|
|---|---|
|RISK-BR-001|Chỉ kiểm tra hóa đơn mua vào, bao gồm hóa đơn điện tử thông thường và hóa đơn MTT. Đối với các tiêu chí sử dụng MST của doanh nghiệp phát hành hóa đơn, sử dụng MST người bán. Không áp dụng kiểm tra RISK cho hóa đơn bán ra.|
|RISK-BR-002|Kết quả kiểm tra tổng thể là **Cảnh báo** khi có ít nhất một trong các điều kiện: (1) có vi phạm; (2) có thiếu dữ liệu bắt buộc ảnh hưởng đến khả năng kết luận theo RISK-BR-003; hoặc (3) phát sinh cảnh báo được quy định rõ là có ảnh hưởng đến kết quả tổng thể, trong đó bao gồm trường hợp ngày ký khác ngày lập hóa đơn theo RISK-BR-009. Kết quả là **Hợp lệ** khi không có vi phạm, không có thiếu dữ liệu ảnh hưởng đến kết luận và không có cảnh báo ảnh hưởng đến kết quả tổng thể. Cần phân biệt: **vi phạm** là kết quả một quy tắc nghiệp vụ không được đáp ứng; **thiếu dữ liệu** là không đủ thông tin để thực hiện/kết luận tiêu chí; **cảnh báo thông tin** chỉ cung cấp thông tin cần lưu ý, không phải vi phạm và không tự làm thay đổi kết quả tổng thể. Các cảnh báo được quy định có ảnh hưởng đến kết quả tổng thể vẫn làm kết quả là **Cảnh báo** nhưng không mặc nhiên được ghi nhận là vi phạm. RISK lưu riêng kết quả tổng thể, danh sách vi phạm, lý do thiếu dữ liệu và nội dung cảnh báo; không quy định màu sắc hoặc cách trình bày trên giao diện. Việc hiển thị thuộc phạm vi module INVOIC.|
|RISK-BR-003|Áp dụng cho hóa đơn thông thường và hóa đơn MTT:<br>1. **Không có file XML:** Đối với hóa đơn thuộc trường hợp phải có XML, ghi nhận lỗi/thiếu dữ liệu với nội dung “Thiếu file XML” và kết luận **Cảnh báo**. **Ngoại lệ:** Hóa đơn gửi bảng tổng hợp (BTH) không có XML vẫn ghi nhận nội dung cảnh báo “Hóa đơn gửi bảng tổng hợp không có XML” để INVOIC hiển thị, nhưng không ghi nhận vi phạm hoặc thiếu dữ liệu ảnh hưởng đến kết quả kiểm tra rủi ro tổng thể. Nếu không có vi phạm khác, kết quả tổng thể vẫn là **Hợp lệ**; không tự động chuyển sang **Cảnh báo** chỉ vì trường hợp này.<br>2. **Không đủ dữ liệu kiểm chứng đối với hóa đơn thông thường:** Ghi nhận lý do cụ thể tương ứng với tiêu chí không đủ dữ liệu và kết luận **Cảnh báo**. Hệ thống vẫn tiếp tục kiểm tra các tiêu chí khác có đủ dữ liệu.<br>3. **Hóa đơn MTT:** Nếu thiếu chữ ký số, ngày ký hoặc thông tin người mua thì bỏ qua các bước kiểm tra phụ thuộc trực tiếp vào thông tin bị thiếu; tiếp tục các bước kiểm tra độc lập và các bước còn đủ dữ liệu. Nếu các bước còn thực hiện được không phát hiện vi phạm thì kết luận **Hợp lệ**. Nếu có vi phạm ở các bước còn thực hiện được thì kết luận **Cảnh báo**.<br>4. **Hóa đơn gửi BTH thiếu ngày ký:** Bỏ qua việc đối chiếu ngày ký với ngày lập. Việc thiếu ngày ký trong trường hợp này không được tính là thiếu dữ liệu ảnh hưởng đến kết quả rủi ro tổng thể và không tự động làm kết quả tổng thể chuyển thành **Cảnh báo**; tiếp tục các tiêu chí khác có đủ dữ liệu.<br>5. Khi vừa phát hiện vi phạm vừa có tiêu chí không đủ dữ liệu, hiển thị tất cả vi phạm và lý do cụ thể của từng tiêu chí không đủ dữ liệu. Lý do thiếu dữ liệu hiển thị cùng danh sách vi phạm, màu cam.|
|RISK-BR-004|RISK tra cứu tình trạng MST người bán và hiển thị nội dung tình trạng NNT (không hiển thị mã trạng thái MST) trên màn Tra cứu MST/CCCD và chi tiết hóa đơn. Màu sắc hiển thị của từng tình trạng được áp dụng theo bảng 8.2. Việc thay đổi trạng thái MST chỉ làm thay đổi nội dung và màu sắc hiển thị tương ứng, không tự ghi nhận vi phạm và không làm thay đổi kết quả kiểm tra rủi ro tổng thể. Quy tắc hiển thị này áp dụng cho cả hóa đơn đã tồn tại trước thời điểm thay đổi trạng thái và hóa đơn được đồng bộ sau thời điểm thay đổi.|
|RISK-BR-005|RISK đối chiếu ngày lập hóa đơn với thời điểm hiệu lực của các mốc thời gian pháp lý của doanh nghiệp người bán theo dữ liệu MST để xác định vi phạm. Ghi nhận vi phạm khi xảy ra một trong ba trường hợp: (1) `invoiceDate < establishedDate` (ngày lập hóa đơn trước ngày thành lập doanh nghiệp); (2) `suspendFrom <= invoiceDate <= suspendTo` (ngày lập hóa đơn nằm trong thời gian tạm ngừng kinh doanh, bao gồm cả ngày bắt đầu và ngày kết thúc); (3) `closedDate` có giá trị và `invoiceDate > closedDate` (ngày lập hóa đơn sau ngày đóng MST). Việc xác định vi phạm căn cứ vào ngày lập hóa đơn so với thời điểm hiệu lực của các mốc thời gian tương ứng, không căn cứ đơn thuần vào trạng thái MST tại thời điểm tra cứu. Quy tắc này áp dụng thống nhất cho mọi hóa đơn, không phụ thuộc thời điểm hóa đơn được đồng bộ vào hệ thống. Ngày lập hóa đơn đúng bằng `closedDate` không thuộc trường hợp (3). Không dùng ngày ký thay cho ngày lập. Các trường hợp vi phạm được ghi nhận theo nội dung tại mục 8.3; BRD không quy định màu hiển thị.|
|RISK-BR-006|Nếu MST người bán thuộc danh sách 1.500 doanh nghiệp rủi ro do CQT công bố và danh sách có hiệu lực tại ngày lập hóa đơn thì RISK ghi nhận cảnh báo/vi phạm tương ứng. Việc xác định danh sách áp dụng căn cứ vào ngày lập hóa đơn và thời điểm hiệu lực của danh sách; không đánh giá hồi tố hóa đơn có ngày lập trước thời điểm hiệu lực chỉ vì hóa đơn được đồng bộ về hệ thống sau thời điểm đó.|
|RISK-BR-007|Tiêu chí trạng thái nghiệp vụ hóa đơn chỉ được xử lý khi trạng thái hóa đơn thay đổi; không phát sinh vi phạm trạng thái ở lần lưu/đồng bộ đầu tiên. Sử dụng sáu mã và nhãn tại mục 8.1:<br>- Mã 1, 2, 3: không phát sinh vi phạm theo tiêu chí trạng thái.<br>- Khi chuyển sang mã 4 (Hóa đơn đã bị thay thế) hoặc mã 5 (Hóa đơn đã bị điều chỉnh): chỉ ghi nội dung tương ứng vào ô cảnh báo để INVOIC hiển thị; không ghi nhận vi phạm và không đánh giá lại kết quả kiểm tra tổng thể. Nếu không có vi phạm khác, kết quả tổng thể vẫn là **Hợp lệ** kèm nội dung cảnh báo tương ứng.<br>- Khi chuyển sang mã 6 (Hóa đơn đã bị hủy): ghi nội dung cảnh báo và ghi nhận 01 vi phạm để tham gia đánh giá kết quả kiểm tra tổng thể.<br>|
|RISK-BR-008|Kiểm tra XML, chữ ký số và thông tin chủ thể:<br>(a) Cây thẻ XML thiếu hoặc XML sai định dạng cú pháp là một vi phạm độc lập; hiển thị nội dung “Lỗi XML”.<br>(b) Kiểm tra tính toàn vẹn dữ liệu XML sau khi ký theo thông tin chữ ký số; nếu dữ liệu không khớp thì ghi nhận vi phạm.<br>(c) Chứng thư số vi phạm khi thời điểm ký signingTime nằm ngoài khoảng hiệu lực từ validFrom đến validTo.<br>(d) Đối chiếu tên và địa chỉ người bán/người mua trên hóa đơn theo các nguồn thông tin sau:<br>1. **Người bán:** Đối chiếu tên và địa chỉ trên hóa đơn với thông tin doanh nghiệp tra cứu theo MST người bán.<br>2. **Người mua:** Đối chiếu tên và địa chỉ trên hóa đơn với thông tin đăng ký của tài khoản doanh nghiệp lưu trong CSDL.<br>3. **Ngưỡng tương đồng áp dụng cho thông tin được đối chiếu:**<br>&nbsp;&nbsp;- Từ 95% trở lên (bao gồm 95%): hợp lệ, không phát sinh vi phạm.<br>&nbsp;&nbsp;- Dưới 95%: ghi nhận vi phạm. BRD không phân loại màu hoặc cấp độ hiển thị riêng giữa các trường hợp vi phạm.|
|RISK-BR-009|Đối chiếu ngày lập và ngày ký hóa đơn: nếu ngày ký trùng ngày lập thì tiêu chí hợp lệ, không phát sinh cảnh báo; nếu ngày ký khác ngày lập thì phát sinh cảnh báo với nội dung chính xác “Ngày ký hóa đơn không trùng ngày lập” và làm kết quả kiểm tra tổng thể chuyển thành **Cảnh báo**. Trường hợp này được phân loại là **cảnh báo có ảnh hưởng đến kết quả tổng thể**, không ghi nhận là vi phạm và không cộng vào số lượng vi phạm. Đối với hóa đơn gửi BTH hoặc hóa đơn MTT không có ngày ký, bỏ qua đối chiếu ngày ký với ngày lập; việc thiếu ngày ký trong các trường hợp này không được tính là thiếu dữ liệu ảnh hưởng đến kết quả rủi ro tổng thể và không tự động làm kết quả tổng thể chuyển thành **Cảnh báo**.|
|RISK-BR-010|Các tiêu chí rủi ro được hệ thống kiểm tra khi hóa đơn mua vào đồng bộ thành công hoặc theo lịch kiểm tra định kỳ của hệ thống; BRD không quy định thời điểm hoặc tần suất cụ thể. Khi một tiêu chí không đủ dữ liệu để kết luận, RISK ghi nhận lý do tương ứng và tiếp tục kiểm tra các tiêu chí khác có đủ dữ liệu. Trường hợp việc kiểm tra hoặc truy vấn nguồn dữ liệu thất bại, hệ thống áp dụng cơ chế retry; số lần và khoảng thời gian retry không được quy định trong BRD. Khi retry thành công, RISK cập nhật kết quả của tiêu chí đó và đánh giá lại kết quả tổng thể dựa trên kết quả hiện tại của năm nhóm tiêu chí đánh giá rủi ro (RISK-FR-002 đến RISK-FR-006). Retry của RISK-FR-001 chỉ cập nhật thông tin hiển thị, không làm thay đổi kết quả tổng thể.|
|RISK-BR-011|Khi tra cứu nhiều MST/CMND/CCCD bằng file Excel, hệ thống bỏ qua dòng trống và loại bỏ giá trị trùng trước khi tra cứu. Nếu file hoặc phạm vi dữ liệu được chọn không có giá trị để tra cứu, hệ thống thông báo “Không tìm thấy dữ liệu” và không thực hiện tra cứu. Giá trị có dữ liệu nhưng sai định dạng vẫn được gửi tra cứu; nếu không tìm thấy thông tin thì hiển thị “Không tìm thấy thông tin” cho giá trị đó. Khi xuất kết quả tra cứu ra Excel, hệ thống xuất toàn bộ các dòng kết quả đang hiển thị trên màn hình, bao gồm cả các dòng không tìm thấy thông tin hoặc mã không hợp lệ (nếu có); giữ nguyên nội dung và thứ tự hiển thị.|
|RISK-BR-012|Trạng thái “Ẩn cảnh báo” chỉ ảnh hưởng đến việc hiển thị cảnh báo, không ảnh hưởng đến việc thực hiện kiểm tra rủi ro. RISK vẫn thực hiện kiểm tra hoặc kiểm tra lại khi hóa đơn được đồng bộ mới hoặc cập nhật dữ liệu theo các quy định tương ứng. Trường hợp phát sinh cảnh báo mới hoặc cảnh báo thay đổi sau kiểm tra, hóa đơn vẫn giữ trạng thái “Ẩn cảnh báo”; hệ thống không tự động bỏ trạng thái ẩn cảnh báo.|


### Yêu cầu phi chức năng

|Mã|Yêu cầu/ràng buộc|Phạm vi áp dụng|
|---|---|---|
|NFR-02|Xuất Excel tối đa 1.000 dòng/file; file Excel tải lên để tra cứu tối đa 5 MB, hỗ trợ định dạng .xlsx và .xls.|RISK-FR-008|

## 7\. Tài liệu liên quan

|**Tài liệu**|**Ghi chú**|
|---|---|
|`FS-RISK`|Đặc tả chức năng của module, viết theo BRD này|
|`assets/archive/docs-minipower/DOC-v2.0/03-modules/risk/DOC-06-srs.md`|Sáu loại vi phạm\. Không lấy đoạn khóa tờ khai, không lấy mã trạng thái trong file này|
|HDSD mSMI, mục Tổng quan, Quản lý hóa đơn, Tình trạng doanh nghiệp|Lịch kiểm tra và hai kết quả kiểm tra|
|FE as\-is `assets/archive/as-is-frontend/`|Hai giá trị `warning.status`, ẩn bằng `hide_status`, màn tra cứu MST, màn tình trạng doanh nghiệp, màn admin Trạng thái MST, danh mục trạng thái \(`tthai`, tình trạng NNT\)|

---

## 8\. Phụ lục

### 8.1 Bảng mã **`tthai`** của hóa đơn

|Mã|Nhãn|Bất thường (BR-007)|
|---|---|---|
|1|Hóa đơn mới|Không|
|2|Hóa đơn thay thế|Không|
|3|Hóa đơn điều chỉnh|Không|
|4|Hóa đơn đã bị thay thế|Có|
|5|Hóa đơn đã bị điều chỉnh|Có|
|6|Hóa đơn đã bị hủy|Có|

### 8.2 Bảng mã, nội dung và màu sắc hiển thị tình trạng người nộp thuế

| Mã | Nội dung tình trạng NNT | Màu sắc hiển thị |
|---|---|---|
| 00 | NNT đang hoạt động (đã được cấp GCN ĐKT) | Xanh lá |
| 01 | NNT ngừng hoạt động và đã đóng MST | Đỏ |
| 02 | NNT đã chuyển cơ quan thuế quản lý | Vàng |
| 03 | NNT ngừng hoạt động nhưng chưa hoàn thành thủ tục đóng MST | Đỏ |
| 04 | NNT đang hoạt động (được cấp thông báo MST) | Vàng |
| 05 | NNT tạm nghỉ kinh doanh có thời hạn | Cam |
| 06 | NNT không hoạt động tại địa chỉ đã đăng ký | Đỏ |
| 07 | NNT chờ làm thủ tục phá sản | Đỏ |
| 09 | NNT chờ xác minh tình trạng hoạt động tại địa chỉ đã đăng ký | Vàng |
| 10 | Mã số thuế chờ cập nhật thông tin số định danh cá nhân | Vàng |

**Nguyên tắc màu sắc:** Áp dụng màu hiển thị theo từng mã trạng thái MST như quy định tại bảng: mã 00 màu xanh lá; mã 02, 04, 09, 10 màu vàng; mã 05 màu cam; mã 01, 03, 06, 07 màu đỏ.

### 8.3 Bảng nội dung chi tiết cảnh báo và vi phạm

|**Nhóm / Mã BR**|**Phân loại kết quả**|**Nội dung cảnh báo**|
|---|---|---|
|RISK\-BR\-003|Thiếu file XML|"Thiếu file XML"|
|RISK-BR-003|Thiếu dữ liệu kiểm chứng|Lý do cụ thể tương ứng với tiêu chí không đủ dữ liệu|
|RISK\-BR\-004|Tình trạng pháp lý MST bất thường|Nhãn theo bảng 8\.2 mã 01, 02, 03, 05, 06, 07, 09|
|RISK-BR-005|`invoiceDate < establishedDate` (Ngày lập hóa đơn trước ngày thành lập doanh nghiệp)|“Hóa đơn lập trước ngày thành lập doanh nghiệp của người bán”|
|RISK\-BR\-005|Ngày bắt đầu tạm ngừng kinh doanh \<= Ngày lập \<= Ngày kết thúc tạm ngừng kinh doanh|"Hóa đơn lập trong thời gian doanh nghiệp người bán đang đăng ký tạm ngừng kinh doanh"|
|RISK\-BR\-005|Có ngày đóng MST và ngày lập \> Ngày đóng MST\.|"Hóa đơn lập sau ngày người bán đã hoàn tất thủ tục đóng mã số thuế"|
|RISK\-BR\-006|MST thuộc danh sách 1\.500 doanh nghiệp rủi ro|"Doanh nghiệp thuộc danh mục rủi ro cao 1\.500 DN của Tổng cục Thuế"|
|RISK-BR-007|Hóa đơn đã bị thay thế|Mã 4: “Hóa đơn đã bị thay thế” (chỉ ghi nội dung cảnh báo, không ghi nhận vi phạm; không làm thay đổi kết quả tổng thể)|\n|RISK-BR-007|Hóa đơn đã bị điều chỉnh|Mã 5: “Hóa đơn đã bị điều chỉnh” (chỉ ghi nội dung cảnh báo, không ghi nhận vi phạm; không làm thay đổi kết quả tổng thể)|\n|RISK-BR-007|Hóa đơn đã bị hủy|Mã 6: “Hóa đơn đã bị hủy” (ghi nhận 01 vi phạm và tham gia đánh giá kết quả tổng thể)|\n|RISK-BR-003|Hóa đơn gửi bảng tổng hợp không có XML|“Hóa đơn gửi bảng tổng hợp không có XML” (chỉ ghi nội dung cảnh báo, không ghi nhận vi phạm hoặc thiếu dữ liệu ảnh hưởng đến kết quả tổng thể)|
|RISK\-BR\-008|Cây thẻ XML bị thiếu hoặc sai định dạng cú pháp<br>|"Lỗi XML"|
|RISK\-BR\-008|Tính toán mã băm SHA\-256 trên khối dữ liệu nội dung hóa đơn \(\<DLHDon\>\) và giá trị trong thẻ `<DigestValue>` không khớp|"Dữ liệu hóa đơn đã bị can thiệp, chỉnh sửa trái phép sau khi ký số"|
|RISK\-BR\-008<br>|Trích xuất thời hạn hiệu lực của chứng thư số: `validFrom` và `validTo`: `signingTime > validTo` hoặc `signingTime < validFrom`|"Chữ ký số đã hết hiệu lực tại thời điểm ký"|
|RISK-BR-008|Độ tương đồng tên người bán trên hóa đơn với tên doanh nghiệp tra cứu theo MST người bán dưới 95% (thuật toán so khớp: /)|“Tên người bán trên hóa đơn không khớp với tên doanh nghiệp đăng ký theo mã số thuế”|
|RISK-BR-008|Độ tương đồng địa chỉ người bán trên hóa đơn với địa chỉ doanh nghiệp tra cứu theo MST người bán dưới 95% (thuật toán so khớp: /)|“Địa chỉ người bán trên hóa đơn không khớp với địa chỉ doanh nghiệp đăng ký theo mã số thuế”|
|RISK-BR-008|Độ tương đồng tên người mua trên hóa đơn với tên đăng ký của tài khoản doanh nghiệp trong CSDL dưới 95% (thuật toán so khớp: /)|“Tên người mua trên hóa đơn không khớp với tên đăng ký của doanh nghiệp trên hệ thống”|
|RISK-BR-008|Độ tương đồng địa chỉ người mua trên hóa đơn với địa chỉ đăng ký của tài khoản doanh nghiệp trong CSDL dưới 95% (thuật toán so khớp: /)|“Địa chỉ người mua trên hóa đơn không khớp với địa chỉ đăng ký của doanh nghiệp trên hệ thống”|
|RISK-BR-009|Cảnh báo có ảnh hưởng đến kết quả tổng thể (không ghi nhận vi phạm)|"Ngày ký hóa đơn không trùng ngày lập"|




