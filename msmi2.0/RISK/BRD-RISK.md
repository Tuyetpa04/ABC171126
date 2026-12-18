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
|**Bối cảnh (Context)**|Hóa đơn mua vào đã đồng bộ về hệ thống. RISK thực hiện kiểm tra ngay sau khi đồng bộ thành công, đối chiếu hóa đơn với sáu nhóm tiêu chí rủi ro đã chốt và lưu kết quả cùng các vi phạm/lý do thiếu dữ liệu vào CSDL. Người dùng xem kết quả, nội dung cảnh báo và có thể ẩn/hiện nội dung cảnh báo theo quyền được cấp.|
|**Nhu cầu của Doanh nghiệp (Business Needs)**|1. Biết hóa đơn mua vào nào đang Cảnh báo và nguyên nhân tương ứng.<br>2. Tra cứu tình trạng MST hoặc CCCD.<br>3. Chủ động ẩn hoặc hiện nội dung cảnh báo khi cần.<br>4. Quản lý việc sử dụng hóa đơn thuộc danh sách 1.500 doanh nghiệp theo quy trình kê khai đã thống nhất.|
|**Giá trị mang lại (Values)**|1. Kiểm soát rủi ro thống nhất trên hóa đơn mua vào thông thường và hóa đơn MTT.<br>2. Kết quả và danh sách vi phạm được lưu tập trung để các module liên quan sử dụng.<br>3. Người dùng chủ động quản lý việc hiển thị nội dung cảnh báo mà không làm thay đổi kết quả kiểm tra thực tế.|

---

## 2\. Phạm vi hệ thống

### 2.1 Trong phạm vi triển khai (In Scope)

|**STT**|**Nhóm chức năng**|**Tên chức năng triển khai**|**Mục đích**|
|---|---|---|---|
|1|**Gắn kết quả kiểm tra**|- Kiểm tra hóa đơn mua vào thông thường và hóa đơn MTT ngay sau khi đồng bộ thành công.<br>- Kết luận **Cảnh báo** khi có ít nhất một vi phạm hoặc có tiêu chí không đủ dữ liệu theo nguyên tắc chung.<br>- Kết luận **Hợp lệ** khi không có vi phạm và đủ điều kiện kết luận theo quy tắc nghiệp vụ.<br>- Lưu kết quả kiểm tra và chi tiết vi phạm/lý do thiếu dữ liệu vào CSDL để module liên quan sử dụng.|Cung cấp kết quả kiểm tra rủi ro hóa đơn mua vào cho các module sử dụng.|
|2|**Sáu nhóm tiêu chí rủi ro**|- **Tình trạng pháp lý MST người bán:** tra cứu tình trạng MST người bán từ Cơ sở dữ liệu quốc gia về người nộp thuế; thực hiện tra cứu lần đầu ngay sau khi hóa đơn đồng bộ thành công và tra cứu định kỳ 2 ngày/lần sau khi tra cứu thành công. Có cơ chế retry khi tra cứu thất bại, không quy định số lần và khoảng thời gian retry cụ thể.<br>- Ngày lập hóa đơn so với thời gian hoạt động của MST người bán.<br>- MST người bán thuộc danh sách 1.500 doanh nghiệp rủi ro.<br>- Trạng thái nghiệp vụ hóa đơn (tthai).<br>- Cấu trúc/cú pháp XML, tính toàn vẹn và hiệu lực chữ ký số, đối chiếu tên và địa chỉ người bán/người mua.<br>- Ngày ký hóa đơn so với ngày lập hóa đơn.<br>- Phân biệt hai trường hợp: (a) hóa đơn thiếu dữ liệu đầu vào cần cho tiêu chí kiểm tra: ghi nhận lý do, bỏ qua phần kiểm tra phụ thuộc dữ liệu đó và tiếp tục các tiêu chí khác; không retry vì dữ liệu không có trên hóa đơn; (b) hóa đơn có dữ liệu đầu vào nhưng truy vấn nguồn dữ liệu đối chiếu thất bại: ghi nhận lỗi/thiếu dữ liệu, đưa vào cơ chế retry và vẫn tiếp tục các tiêu chí khác có đủ dữ liệu. Trường hợp MTT được miễn kiểm tra theo BR-003 không bị tính là thiếu dữ liệu gây Cảnh báo.|Phát hiện và lưu đầy đủ kết quả từng tiêu chí, vi phạm và lý do thiếu dữ liệu.|
|3|**Tra cứu định danh**|- Tra cứu một MST hoặc nhiều MST.<br>- Tra cứu CMND/CCCD.<br>- Nhập dữ liệu từ Excel và xuất kết quả Excel.|Tra cứu thông tin tình trạng người nộp thuế khi cần.|



Ngoài phạm vi triển khai \(Out of Scope\)

- **Màn danh sách hóa đơn, bộ lọc, và màn xem hóa đơn** → module `INVOIC`\. 

- **Hiển thị kết quả/cảnh báo trên giao diện hóa đơn và thao tác ẩn/hiện cảnh báo** → module `INVOIC`. RISK chỉ thực hiện kiểm tra, lưu kết quả và dữ liệu vi phạm/lý do thiếu dữ liệu; thao tác ẩn/hiện không phát sinh lượt kiểm tra trong RISK.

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
|Ẩn cảnh báo|Ẩn nội dung cảnh báo trên giao diện; không thay đổi kết quả kiểm tra thực tế và không yêu cầu nhập lý do|

---

## 4. Luồng nghiệp vụ

### 4.1 Luồng tổng quan

```mermaid
flowchart TD
    A([Hóa đơn mua vào đồng bộ thành công]) --> B[Thực hiện kiểm tra ngay]
    B --> C[Kiểm tra lần lượt sáu nhóm tiêu chí]
    C --> D{Hóa đơn có đủ dữ liệu đầu vào cho tiêu chí?}
    D -->|Không| E{Có thuộc trường hợp MTT được miễn kiểm tra?}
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
    N{Đã xử lý hết sáu nhóm tiêu chí?}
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
    T --> U[Đánh giá lại kết quả tổng thể từ kết quả hiện tại của sáu nhóm]
    U --> R
```

**Nguyên tắc xử lý dữ liệu và retry:** (1) Nếu hóa đơn thiếu dữ liệu đầu vào, RISK ghi nhận lý do, bỏ qua phần kiểm tra phụ thuộc dữ liệu đó và tiếp tục các tiêu chí khác; không retry. Trường hợp MTT được miễn kiểm tra theo BR-003 không bị tính là thiếu dữ liệu gây Cảnh báo. (2) Nếu hóa đơn có dữ liệu đầu vào nhưng truy vấn nguồn dữ liệu đối chiếu thất bại, RISK ghi nhận lỗi/thiếu dữ liệu, đưa vào cơ chế retry và tiếp tục các tiêu chí khác có đủ dữ liệu. Trong thời gian chưa lấy được dữ liệu, tiêu chí đó được xử lý theo nguyên tắc thiếu dữ liệu và có thể làm kết quả tổng thể là **Cảnh báo**. Khi retry thành công, cập nhật kết quả tiêu chí và đánh giá lại kết quả tổng thể từ kết quả hiện tại của sáu nhóm. Số lần và khoảng thời gian retry chưa được quy định trong BRD. **Nguyên tắc trạng thái:** Hệ thống chỉ sử dụng trạng thái thực hiện kiểm tra **Đã kiểm tra**; không bổ sung trạng thái riêng như Đang kiểm tra, Chưa kiểm tra hoặc Kiểm tra lỗi.

## 5. Danh sách Use Case & Yêu cầu chức năng

Mục này chỉ liệt kê các Use Case và yêu cầu chức năng thuộc phạm vi module RISK. RISK chịu trách nhiệm thực hiện kiểm tra, xác định và lưu kết quả rủi ro; việc đọc dữ liệu để hiển thị danh sách hóa đơn/cảnh báo, hiển thị chi tiết cảnh báo và thao tác ẩn/hiện cảnh báo thuộc module INVOIC, không thuộc phạm vi chức năng của RISK.

|**Mã UC**|**Use Case**|**Mã FR**|**Yêu cầu chức năng (FR)**|**Mô tả**|**Ưu tiên**|**Ảnh hưởng đến hệ thống**|
|---|---|---|---|---|---|---|
|RISK-UC-001|Kiểm tra và ghi nhận kết quả rủi ro hóa đơn|RISK-FR-001|Kiểm tra tình trạng pháp lý MST người bán|Tra cứu tình trạng MST người bán từ Cơ sở dữ liệu quốc gia về người nộp thuế; thực hiện tra cứu lần đầu ngay sau khi hóa đơn đồng bộ thành công và tra cứu định kỳ 2 ngày/lần sau khi tra cứu thành công. Đối chiếu mã tình trạng với bảng mã NNT tại mục 8.2 để xác định bất thường. Nếu truy vấn thất bại, ghi nhận lỗi/thiếu dữ liệu và đưa vào cơ chế retry; không quy định số lần và khoảng thời gian retry cụ thể.|Must|Lưu kết quả tiêu chí, mã tình trạng NNT, vi phạm hoặc lý do chưa lấy được dữ liệu đối chiếu.|
|RISK-UC-001|Kiểm tra và ghi nhận kết quả rủi ro hóa đơn|RISK-FR-002|Kiểm tra ngày lập hóa đơn với thời gian hoạt động của MST người bán|Đối chiếu ngày lập hóa đơn với thời gian hoạt động của MST người bán; xác định trường hợp ngày lập trước ngày bắt đầu hoạt động, trong thời gian tạm ngừng hoặc sau ngày chấm dứt/đóng MST theo RISK-BR-005. Nếu thiếu dữ liệu đầu vào thì ghi nhận lý do và bỏ qua phần kiểm tra phụ thuộc; nếu có dữ liệu đầu vào nhưng truy vấn dữ liệu đối chiếu thất bại thì ghi nhận lỗi và đưa vào cơ chế retry.|Must|Lưu kết quả tiêu chí, nội dung vi phạm hoặc lý do thiếu dữ liệu.|
|RISK-UC-001|Kiểm tra và ghi nhận kết quả rủi ro hóa đơn|RISK-FR-003|Kiểm tra MST người bán thuộc danh sách doanh nghiệp rủi ro|Đối chiếu MST người bán với danh sách 1.500 doanh nghiệp rủi ro do CQT công bố và được hệ thống lưu trữ, cập nhật. Nếu MST thuộc danh sách thì ghi nhận vi phạm theo RISK-BR-006.|Must|Lưu kết quả đối chiếu và thông tin vi phạm tương ứng.|
|RISK-UC-001|Kiểm tra và ghi nhận kết quả rủi ro hóa đơn|RISK-FR-004|Kiểm tra trạng thái nghiệp vụ hóa đơn|Theo dõi thay đổi trạng thái nghiệp vụ hóa đơn theo trường `tthai` và xử lý theo RISK-BR-007. Không ghi nhận vi phạm trạng thái ở lần lưu/đồng bộ đầu tiên; chỉ xử lý khi trạng thái thay đổi. Mã 4/5 chỉ ghi nội dung cảnh báo, không ghi nhận vi phạm và không đánh giá lại kết quả tổng thể; mã 6 ghi nhận một vi phạm và đánh giá lại kết quả tổng thể.|Must|Lưu trạng thái đã xử lý và kết quả tiêu chí; trường hợp mã 6 cập nhật kết quả tổng thể theo quy tắc nghiệp vụ.|
|RISK-UC-001|Kiểm tra và ghi nhận kết quả rủi ro hóa đơn|RISK-FR-005|Kiểm tra XML, chữ ký số và thông tin người bán/người mua|Kiểm tra cây thẻ và cú pháp XML; tính toàn vẹn dữ liệu sau ký; hiệu lực chứng thư số tại thời điểm ký; đối chiếu tên và địa chỉ người bán/người mua với nguồn thông tin tương ứng theo RISK-BR-008. Với hóa đơn MTT thiếu chữ ký số hoặc thông tin người mua, bỏ qua các bước kiểm tra phụ thuộc trực tiếp vào dữ liệu thiếu theo RISK-BR-003; tiếp tục các bước độc lập và các bước còn đủ dữ liệu. Với hóa đơn gửi bảng tổng hợp không có XML, ghi nhận thông tin cảnh báo theo ngoại lệ tại RISK-BR-003 nhưng không xem là thiếu dữ liệu làm ảnh hưởng kết quả tổng thể. Nếu thiếu dữ liệu đầu vào thuộc trường hợp phải kiểm tra thì không retry; nếu truy vấn nguồn đối chiếu thất bại thì đưa vào cơ chế retry.|Must|Lưu kết quả từng nội dung kiểm tra, vi phạm và lý do thiếu dữ liệu hoặc lỗi truy vấn.|
|RISK-UC-001|Kiểm tra và ghi nhận kết quả rủi ro hóa đơn|RISK-FR-006|Kiểm tra ngày ký so với ngày lập hóa đơn|So sánh ngày ký và ngày lập hóa đơn. Nếu hai ngày trùng nhau thì không phát sinh vi phạm; nếu khác nhau thì ghi nhận cảnh báo với nội dung “Ngày ký hóa đơn không trùng ngày lập” theo RISK-BR-009. Với hóa đơn MTT không có ngày ký, bỏ qua bước kiểm tra phụ thuộc vào ngày ký theo RISK-BR-003.|Must|Lưu kết quả tiêu chí và nội dung vi phạm nếu ngày ký khác ngày lập.|
|RISK-UC-001|Kiểm tra và ghi nhận kết quả rủi ro hóa đơn|RISK-FR-007|Tổng hợp và lưu kết quả kiểm tra rủi ro|Tổng hợp kết quả hiện tại của sáu nhóm tiêu chí. Kết quả tổng thể là **Cảnh báo** khi có ít nhất một vi phạm hoặc có tiêu chí thiếu dữ liệu thuộc trường hợp phải cảnh báo. Không tính các thông tin cảnh báo thuộc ngoại lệ không ảnh hưởng kết quả tổng thể quy định tại RISK-BR-003 (ví dụ: hóa đơn gửi bảng tổng hợp không có XML) làm điều kiện chuyển kết quả sang **Cảnh báo**. Kết quả là **Hợp lệ** khi không có vi phạm và đủ điều kiện kết luận. Khi một tiêu chí được cập nhật sau retry hoặc thay đổi trạng thái theo quy tắc nghiệp vụ, đánh giá lại kết quả tổng thể dựa trên kết quả hiện tại của cả sáu nhóm, không chạy lại các tiêu chí không liên quan. Lưu kết quả tổng thể cùng danh sách vi phạm và lý do thiếu dữ liệu vào CSDL để các module liên quan khai thác.|Must|Lưu kết quả tổng thể Cảnh báo/Hợp lệ và chi tiết kết quả của sáu nhóm tiêu chí vào CSDL.|
|RISK-UC-002|Tra cứu MST hoặc CCCD|RISK-FR-008|Tra cứu một mã hoặc nhiều mã|Cho phép người dùng tra cứu MST, CMND hoặc CCCD; hỗ trợ nhập trực tiếp hoặc nhập dữ liệu từ file Excel và xuất kết quả ra Excel.|Must|Cung cấp chức năng tra cứu tình trạng MST/định danh và xuất kết quả Excel.|

**Ngoài phạm vi chức năng RISK:** Hiển thị danh sách hóa đơn, danh sách cảnh báo/vi phạm trên giao diện hóa đơn, màn hình xem chi tiết cảnh báo và thao tác ẩn/hiện cảnh báo thuộc module INVOIC. INVOIC khai thác kết quả và dữ liệu chi tiết do RISK lưu trong CSDL. Các thao tác hiển thị, ẩn hoặc hiện cảnh báo không kích hoạt kiểm tra hay đánh giá lại tại RISK.

## 6. Quy tắc nghiệp vụ (Business Rules)

|**Mã BR**|**Quy tắc nghiệp vụ**|
|---|---|
|RISK-BR-001|Chỉ kiểm tra hóa đơn mua vào, bao gồm hóa đơn điện tử thông thường và hóa đơn MTT. Đối với các tiêu chí sử dụng MST của doanh nghiệp phát hành hóa đơn, sử dụng MST người bán. Không áp dụng kiểm tra RISK cho hóa đơn bán ra.|
|RISK-BR-002|Có ít nhất một vi phạm thì kết quả kiểm tra tổng thể là **Cảnh báo**; không có vi phạm và đủ điều kiện kết luận thì **Hợp lệ**. Kết quả tổng thể **Cảnh báo** luôn hiển thị màu cam. Màu của từng vi phạm hiển thị theo quy định riêng tại mục 8.3; không xác định màu đại diện theo thứ tự ưu tiên giữa các vi phạm.|
|RISK-BR-003|Áp dụng cho hóa đơn thông thường và hóa đơn MTT:<br>1. **Không có file XML:** Đối với hóa đơn thuộc trường hợp phải có XML, ghi nhận lỗi/thiếu dữ liệu với nội dung “Thiếu file XML” và kết luận **Cảnh báo**. **Ngoại lệ:** Hóa đơn gửi bảng tổng hợp không có XML được ghi nhận thông tin cảnh báo để hiển thị nhưng không xem là thiếu dữ liệu làm ảnh hưởng đến kết quả kiểm tra rủi ro tổng thể; không tự động chuyển kết quả tổng thể sang **Cảnh báo** chỉ vì trường hợp này.<br>2. **Không đủ dữ liệu kiểm chứng đối với hóa đơn thông thường:** Ghi nhận lý do cụ thể tương ứng với tiêu chí không đủ dữ liệu và kết luận **Cảnh báo**. Hệ thống vẫn tiếp tục kiểm tra các tiêu chí khác có đủ dữ liệu.<br>3. **Hóa đơn MTT:** Nếu thiếu chữ ký số, ngày ký hoặc thông tin người mua thì bỏ qua các bước kiểm tra phụ thuộc trực tiếp vào thông tin bị thiếu; tiếp tục các bước kiểm tra độc lập và các bước còn đủ dữ liệu. Nếu các bước còn thực hiện được không phát hiện vi phạm thì kết luận **Hợp lệ**. Nếu có vi phạm ở các bước còn thực hiện được thì kết luận **Cảnh báo**.<br>4. Khi vừa phát hiện vi phạm vừa có tiêu chí không đủ dữ liệu, hiển thị tất cả vi phạm và lý do cụ thể của từng tiêu chí không đủ dữ liệu. Lý do thiếu dữ liệu hiển thị cùng danh sách vi phạm, màu cam.|
|RISK-BR-004|Đối chiếu tình trạng pháp lý MST người bán với bảng mã tình trạng NNT tại mục 8.2. Các mã được đánh dấu bất thường là điều kiện cảnh báo theo bảng đã chốt. Màn Tra cứu MST/CCCD hiển thị màu theo mã tình trạng NNT tại mục 8.2. Màu của từng vi phạm tình trạng NNT theo bảng 8.2; kết quả tổng thể của hóa đơn khi Cảnh báo vẫn hiển thị màu cam.|
|RISK-BR-005|Đối chiếu ngày lập hóa đơn với thời gian hoạt động của MST người bán. Cảnh báo khi ngày lập trước ngày bắt đầu được hoạt động, nằm trong khoảng thời gian tạm ngừng, hoặc sau ngày chấm dứt/đóng MST. Không dùng ngày ký thay cho ngày lập ở quy tắc này.|
|RISK-BR-006|Nếu MST người bán thuộc danh sách 1.500 doanh nghiệp rủi ro do CQT công bố thì hóa đơn phát sinh cảnh báo. Việc cảnh báo không tự động chặn thao tác gán hóa đơn vào kỳ kê khai; quy tắc đưa hóa đơn vào tờ khai thực hiện theo nghiệp vụ kê khai đã thống nhất.|
|RISK-BR-007|Tiêu chí trạng thái nghiệp vụ hóa đơn chỉ được xử lý khi trạng thái hóa đơn thay đổi; không phát sinh vi phạm trạng thái ở lần lưu/đồng bộ đầu tiên. Sử dụng sáu mã và nhãn tại mục 8.1:<br>- Mã 1, 2, 3: không phát sinh vi phạm theo tiêu chí trạng thái.<br>- Khi chuyển sang mã 4 (Hóa đơn đã bị thay thế) hoặc mã 5 (Hóa đơn đã bị điều chỉnh): chỉ ghi nội dung tương ứng vào ô cảnh báo; không ghi nhận vi phạm và không đánh giá lại kết quả kiểm tra tổng thể.<br>- Khi chuyển sang mã 6 (Hóa đơn đã bị hủy): ghi nội dung cảnh báo và ghi nhận 01 vi phạm để tham gia đánh giá kết quả kiểm tra tổng thể.<br>- Hóa đơn đã bị hủy không chuyển sang trạng thái khác.|
|RISK-BR-008|Kiểm tra XML, chữ ký số và thông tin chủ thể:<br>(a) Cây thẻ XML thiếu hoặc XML sai định dạng cú pháp là một vi phạm độc lập; hiển thị nội dung “Lỗi XML”.<br>(b) Kiểm tra tính toàn vẹn dữ liệu XML sau khi ký theo thông tin chữ ký số; nếu dữ liệu không khớp thì ghi nhận vi phạm.<br>(c) Chứng thư số vi phạm khi thời điểm ký signingTime nằm ngoài khoảng hiệu lực từ validFrom đến validTo.<br>(d) Đối chiếu tên và địa chỉ người bán/người mua trên hóa đơn với nguồn thông tin tương ứng. Tên và địa chỉ người bán đối chiếu với thông tin doanh nghiệp tra cứu theo MST người bán. Tên và địa chỉ người mua đối chiếu với tên và địa chỉ đăng ký của tài khoản doanh nghiệp lưu trong CSDL; riêng tên người mua sử dụng account.company_name.<br>(e) Ngưỡng tương đồng: từ 95% trở lên (bao gồm 95%) là hợp lệ, không phát sinh vi phạm; từ 70% đến dưới 95% (bao gồm 70%) là vi phạm mức Cam; dưới 70% là vi phạm mức Đỏ. Không quy định chi tiết thuật toán chuẩn hóa/tính tương đồng trong BRD.|
|RISK-BR-009|Đối chiếu ngày lập và ngày ký hóa đơn: nếu ngày ký trùng ngày lập thì hợp lệ, không phát sinh cảnh báo; nếu ngày ký khác ngày lập thì phát sinh cảnh báo với nội dung chính xác “Ngày ký hóa đơn không trùng ngày lập”. Không phân biệt trường hợp ngày lập lớn hơn hay nhỏ hơn ngày ký.|
|RISK-BR-010|Hệ thống thực hiện kiểm tra ngay sau khi hóa đơn mua vào đồng bộ thành công. Các tiêu chí dữ liệu hóa đơn được kiểm tra khi đồng bộ thành công hoặc khi thông tin hóa đơn thay đổi; không thực hiện kiểm tra định kỳ khi dữ liệu không thay đổi. RISK thực hiện tra cứu MST người bán lần đầu ngay sau khi đồng bộ thành công; khi tra cứu thành công, tiếp tục tra cứu định kỳ 2 ngày/lần. Hệ thống có cơ chế retry khi kiểm tra/tra cứu thất bại nhưng không quy định số lần và khoảng thời gian retry cụ thể trong BRD. Phân biệt hai trường hợp: (a) hóa đơn thiếu dữ liệu đầu vào cần cho tiêu chí: ghi nhận lý do thiếu dữ liệu, bỏ qua phần kiểm tra phụ thuộc và không retry; (b) hóa đơn có dữ liệu đầu vào nhưng truy vấn nguồn dữ liệu đối chiếu thất bại: ghi nhận lỗi/thiếu dữ liệu, đưa vào cơ chế retry. Cả hai trường hợp đều không làm dừng việc kiểm tra các tiêu chí khác có đủ dữ liệu. Trong thời gian truy vấn chưa thành công, tiêu chí đó được xử lý theo nguyên tắc thiếu dữ liệu; nếu retry thành công, cập nhật kết quả tiêu chí và đánh giá lại kết quả tổng thể dựa trên kết quả hiện tại của cả sáu nhóm.|
|RISK-BR-011|Người dùng có thể ẩn cảnh báo của một hóa đơn hoặc nhiều hóa đơn. Thao tác ẩn không yêu cầu nhập lý do; trường hợp ẩn nhiều hóa đơn phải có hộp thoại xác nhận và chỉ áp dụng với hóa đơn đang có kết quả Cảnh báo. Khi ẩn, hệ thống chỉ ẩn nội dung cảnh báo trên giao diện; không chuyển kết quả kiểm tra thực tế từ Cảnh báo thành Hợp lệ, không xóa dữ liệu vi phạm, không thay đổi tình trạng pháp lý hoặc trạng thái nghiệp vụ tthai. Việc kiểm tra tự động vẫn tiếp tục trong thời gian cảnh báo bị ẩn; trạng thái ẩn được giữ cho đến khi người dùng chủ động hiện lại.|
|RISK-BR-012|Khi người dùng yêu cầu hiện lại cảnh báo của một hóa đơn đã ẩn, hệ thống chỉ bỏ trạng thái ẩn và hiển thị nội dung cảnh báo theo kết quả kiểm tra đã lưu hiện tại. Thao tác này không kích hoạt kiểm tra hoặc đánh giá lại hóa đơn. Chức năng hiện lại thực hiện theo từng hóa đơn tại màn hình chi tiết; không hỗ trợ hiện lại hàng loạt.|
## 7\. Tài liệu liên quan

|**Tài liệu**|**Ghi chú**|
|---|---|
|`FS-RISK`|Đặc tả chức năng của module, viết theo BRD này|
|`assets/archive/docs-minipower/DOC-v2.0/03-modules/risk/DOC-06-srs.md`|Sáu loại vi phạm\. Không lấy đoạn khóa tờ khai, không lấy mã trạng thái trong file này|
|HDSD mSMI, mục Tổng quan, Quản lý hóa đơn, Tình trạng doanh nghiệp|Lịch kiểm tra, ẩn cảnh báo, hai kết quả kiểm tra|
|FE as\-is `assets/archive/as-is-frontend/`|Hai giá trị `warning.status`, ẩn bằng `hide_status`, màn tra cứu MST, màn tình trạng doanh nghiệp, màn admin Trạng thái MST, danh mục trạng thái \(`tthai`, tình trạng NNT\)|

---

## 8\. Phụ lục

### 8.1 Bảng mã **`tthai`** của hóa đơn

|Mã|Nhãn|Bất thường (BR-007)|Màu|
|---|---|---|---|
|1|Hóa đơn mới|Không|Xanh lá|
|2|Hóa đơn thay thế|Không|Xanh lam|
|3|Hóa đơn điều chỉnh|Không|Xanh lam|
|4|Hóa đơn đã bị thay thế|Có|Cam|
|5|Hóa đơn đã bị điều chỉnh|Có|Cam|
|6|Hóa đơn đã bị hủy|Có|Đỏ|

### 8\.2 Bảng mã **tình trạng người nộp thuế**

|Mã|Nhãn|Bất thường (BR-004)|Màu|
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

### 8.3 Bảng quy định màu sắc và nội dung chi tiết theo loại vi phạm

|**Nhóm / Mã BR**|**Loại vi phạm**|**Nội dung cảnh báo**|**Màu cảnh báo**|
|---|---|---|---|
|RISK\-BR\-003|Thiếu file XML|"Thiếu file XML"|Cam|
|RISK-BR-003|Thiếu dữ liệu kiểm chứng|Lý do cụ thể tương ứng với tiêu chí không đủ dữ liệu|Cam|
|RISK\-BR\-004|Tình trạng pháp lý MST bất thường|Nhãn theo bảng 8\.2 mã 01, 02, 03, 05, 06, 07, 09|Màu tương ứng theo bảng 8\.2|
|RISK\-BR\-005|Ngày lập \< ngày cấp mã số thuế lần đầu|"Hóa đơn lập trước ngày doanh nghiệp người bán được cấp phép thành lập"|Đỏ|
|RISK\-BR\-005|Ngày bắt đầu tạm ngừng kinh doanh \<= Ngày lập \<= Ngày kết thúc tạm ngừng kinh doanh|"Hóa đơn lập trong thời gian doanh nghiệp người bán đang đăng ký tạm ngừng kinh doanh"|Đỏ|
|RISK\-BR\-005|Có ngày đóng MST và ngày lập \> Ngày đóng MST\.|"Hóa đơn lập sau ngày người bán đã hoàn tất thủ tục đóng mã số thuế"|Đỏ|
|RISK\-BR\-006|MST thuộc danh sách 1\.500 doanh nghiệp rủi ro|"Doanh nghiệp thuộc danh mục rủi ro cao 1\.500 DN của Tổng cục Thuế"|Đỏ|
|RISK-BR-007|Hóa đơn đã bị thay thế, điều chỉnh hoặc hủy|Mã 4, 5, 6 theo bảng 8.1; mã 4/5 chỉ ghi nội dung cảnh báo, mã 6 ghi nhận 01 vi phạm|Màu theo bảng 8.1|
|RISK\-BR\-008|Cây thẻ XML bị thiếu hoặc sai định dạng cú pháp<br>|"Lỗi XML"|Cam|
|RISK\-BR\-008|Tính toán mã băm SHA\-256 trên khối dữ liệu nội dung hóa đơn \(\<DLHDon\>\) và giá trị trong thẻ `<DigestValue>` không khớp|"Dữ liệu hóa đơn đã bị can thiệp, chỉnh sửa trái phép sau khi ký số"|Đỏ|
|RISK\-BR\-008<br>|Trích xuất thời hạn hiệu lực của chứng thư số: `validFrom` và `validTo`: `signingTime > validTo` hoặc `signingTime < validFrom`|"Chữ ký số đã hết hiệu lực tại thời điểm ký"|Đỏ|
|RISK\-BR\-008|Độ tương đồng tên doanh nghiệp, địa chỉ của NNT với CQT từ 70% đến \<95%|"Tên doanh nghiệp trên hóa đơn có sự khác biệt nhỏ so với tên đăng ký thuế, cần kiểm tra lại"|Cam|
|RISK\-BR\-008|Độ tương đồng tên doanh nghiệp, địa chỉ của NNT với CQT từ \<70% |"Sai lệch nghiêm trọng tên pháp nhân, nghi vấn hóa đơn ghi sai tên đơn vị thụ hưởng"|Đỏ|
|RISK-BR-009|Ngày ký khác ngày lập|"Ngày ký hóa đơn không trùng ngày lập"|Màu theo quy định hiển thị của tiêu chí|




