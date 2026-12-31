# BRD\-MAILBX

# BRD

## Module MAILBX – Hộp thư nhận hóa đơn \(mSMI 2\.0\)

|XEM XÉT VÀ PHÊ DUYỆT|||
|---|---|---|
||**Tên và chức vụ**|**Ngày**|
|Tạo bởi|BA|25/11/2026|
|Xét duyệt bởi|||

|NỘI DUNG SỬA ĐỔI \(M \- Mới, S \- Sửa, X \- Xóa\)|||||
|---|---|---|---|---|
|**Ngày**|**M, S, X**|**Nội dung sửa đổi**|**Người sửa đổi**|**Phiên bản**|
|25/11/2026|M|Tạo mới BRD|BA|V1\.0|

---

## 1\. Căn cứ \& Bối cảnh Kinh doanh

### 1\.1 Căn cứ pháp lý

- **Nghị định 123/2020/NĐ\-CP và Thông tư 78/2021/TT\-BTC** — XML trong email hoặc trong tệp ZIP phải theo thông điệp hóa đơn điện tử\.

- **Quyết định 1450/QĐ\-TCT** — thẻ gốc XML được chấp nhận khi là `<HDon>`, `<Invoice>`, hoặc đúng định dạng của quyết định này\.

### 1\.2 Bối cảnh \& Giá trị mang lại

|**Yếu tố**|**Nội dung chi tiết**|
|---|---|
|**Bối cảnh \(Context\)**|Nhà cung cấp gửi hóa đơn vào email, kèm XML, PDF hoặc ZIP\. MAILBX kết nối hộp thư và đồng bộ hóa đơn đính kèm email\. Cùng với TAXACC, MAILBX cung cấp thông tin hóa đơn cho các phân hệ INVOIC, RISK,\.\.\.|
|**Nhu cầu của Doanh nghiệp \(Business Needs\)**|**1\. Kết nối hộp thư** bằng mật khẩu ứng dụng hoặc IMAP, rồi kiểm tra kết nối\. <br>**2\. Quét và lọc** thư có hóa đơn thuộc MST quản lý\. <br>**3\. Bóc tách** XML, giải nén ZIP, chống trùng\. <br>**4\. Xem thư** đã nhận\. <br>**5\. Xem lịch sử** từng phiên quét\. <br>**6\. Xem in hóa đơn** theo PDF của nhà cung cấp\.|
|**Giá trị mang lại \(Values\)**|1\. Hóa đơn trong email vào cùng kho với hóa đơn từ cơ quan thuế\. <br>2\. Không nhân đôi hóa đơn, không lẫn thư không liên quan\. <br>3\. Mỗi phiên quét có lịch sử để tra soát\. <br>4\. Xem in đúng mẫu nhà cung cấp\.|

---

## 2\. Phạm vi hệ thống

### 2\.1 Trong phạm vi triển khai \(In Scope\)

|**STT**|**Nhóm chức năng**|**Tên chức năng triển khai**|**Mục đích**|
|---|---|---|---|
|1|**Tài khoản hộp thư**|- Danh sách tài khoản<br>- Thêm, sửa<br>- Mật khẩu ứng dụng \(Gmail\), IMAP<br>- Kiểm tra kết nối<br>- Trạng thái Mất kết nối khi lỗi xác thực<br>- Xóa tài khoản|Gắn hộp thư và gỡ hộp thư khi không dùng|
|2|**Quét và lọc thư**|- Quét hộp thư đến mỗi 5 phút<br>- Chỉ nhận thư có PDF, XML của hóa đơn bán ra hoặc mua vào của MST đang quản lý<br>- Thư không thỏa thì bỏ qua, chỉ đếm nhật ký<br>- Ghi nhật ký phiên quét|Đưa đúng thư có hóa đơn vào bước bóc tách|
|3|**Bóc tách hóa đơn**|- Giải nén ZIP<br>- Kiểm tra XML và MST<br>- Tạo mới hoặc gắn tệp khi đã có hóa đơn<br>- Tính bản quyền hóa đơn mới, dừng khi hết bản quyền<br>- Dùng PDF email làm mẫu in|Có hóa đơn trong kho, không trùng khóa|
|4|**Hộp thư đến**|- Danh sách và chi tiết thư<br>- Trạng thái bóc tách<br>- Xem PDF, mở XML, tải tệp gốc|Kế toán viên đọc thư và lấy tệp|
|5|**Lịch sử đồng bộ**|- Lọc theo tài khoản email<br>- Xem từng phiên đã ghi|Tra soát kết quả quét|

### 2\.2 Ngoài phạm vi triển khai \(Out of Scope\)

- **Đăng nhập Gmail bằng Google \(OAuth2\)\.**

- **Xem, lọc, in, gán nhãn, gán ngày kê khai trên màn hóa đơn** → module `INVOIC`\. 

- **Đồng bộ từ Cổng HĐĐT** → module `TAXACC`\.

- **Nội dung quy tắc rủi ro** → module `RISK`\. MAILBX chỉ kích hoạt `RISK-BR-001` đến `RISK-BR-006` sau khi tạo hóa đơn mới, theo `MAILBX-BR-004`\.

- **Quét thư mục spam\.** Chỉ quét Hộp thư đến hoặc nhãn được chỉ định\.

- **Gửi email thông báo khi hộp thư Mất kết nối\.** Chỉ hiện trạng thái và ghi nhật ký\.

---

## 3\. Thuật ngữ / Từ viết tắt

|**Thuật ngữ**|**Giải thích**|
|---|---|
|MAILBX|Module hộp thư nhận hóa đơn của mSMI|
|Mật khẩu ứng dụng|Mật khẩu 16 ký tự của Gmail sau khi bật xác minh 2 bước|
|IMAP|Host, cổng, SSL, tên đăng nhập, mật khẩu đã mã hóa\. Cổng mặc định 993|
|Kiểm tra kết nối|Bước trước khi lưu\. Thất bại thì không lưu|
|hasMimeXml|Thư có XML hoặc ZIP chứa hóa đơn|
|Tài khoản thuế quản lý|MST của đơn vị mà người dùng đang quản lý trong mSMI|
|Khóa hóa đơn|MST người bán, mẫu số, ký hiệu, số hóa đơn|
|Mẫu in PDF email|File PDF nhà cung cấp gửi kèm email, dùng thay mẫu in của cơ quan thuế|

---

## 4\. Luồng nghiệp vụ

```mermaid
flowchart TD
    A([Kế toán viên mở Danh sách tài khoản]) --> B[Mật khẩu ứng dụng hoặc IMAP]
    B --> C[Kiểm tra kết nối]
    C --> D{Kết nối được?}
    D -->|Không| E[Không lưu]
    D -->|Có| F[Lưu tài khoản]
    F --> G[Mỗi 5 phút quét hộp thư đến]
    G --> H{Có XML hoặc ZIP?}
    H -->|Không| I[Bỏ qua, chỉ đếm nhật ký]
    H -->|Có| J[Giải nén ZIP nếu có và kiểm tra XML]
    J --> K{XML đúng thông điệp hóa đơn?}
    K -->|Không| L[Ghi lỗi bóc tách]
    K -->|Có| M{Hóa đơn bán ra hoặc mua vào của MST quản lý?}
    M -->|Không| I
    M -->|Có| N{Đã có khóa hóa đơn?}
    N -->|Chưa| N2{Còn bản quyền?}
    N2 -->|Không| N3[Dừng đồng bộ, giữ hóa đơn đã có]
    N2 -->|Có| O[Tạo hóa đơn, tính bản quyền, kích hoạt RISK]
    N -->|Rồi| P[Giữ dữ liệu gốc và gắn tệp email]
    O --> Q[Dùng PDF email làm mẫu in]
    P --> Q2{Hóa đơn có sẵn từ cơ quan thuế?}
    Q2 -->|Có| Q
    Q2 -->|Không| Q3[Giữ mẫu in hiện có]
    G --> R[Ghi nhật ký phiên]
    R --> S([Kế toán viên xem lịch sử])
```



---

## 5\. Danh sách Use Case \& Yêu cầu chức năng

|**Mã UC**|**Use Case**|**Mã FR**|**Yêu cầu chức năng \(FR\)**|**Mô tả**|**Ưu tiên**|**Ảnh hưởng đến hệ thống**|
|---|---|---|---|---|---|---|
|MAILBX\-UC\-001|Kết nối và cấu hình hộp thư|MAILBX\-FR\-001|Cấu hình và xác thực hộp thư|Thêm, sửa, xóa kết nối với nhiều tài khoản mail và cấu hình tài khoản để thực hiện đồng bộ tự động\.|Must|Form, mã hóa mật khẩu, danh sách tài khoản, kho hóa đơn|
|MAILBX\-UC\-002|Tự động quét và tiếp nhận email|MAILBX\-FR\-002|Quét nền và lọc thư|Quét Hộp thư đến hoặc nhãn được chỉ định để nhận thư có PDF, XML của hóa đơn có MST người mua hoặc người bán là tài khoản thuế đang quản lý\.|Must|Lịch quét, lưu thư|
|MAILBX\-UC\-002|Tự động quét và tiếp nhận email|MAILBX\-FR\-005|Ghi nhật ký phiên quét<br>|Mỗi phiên ghi thời gian, số email mới, số email có XML hoặc ZIP, số hóa đơn bóc được, số lỗi và danh sách lỗi, gồm lỗi xác thực khi hộp thư mất kết nối\.|Must|Nhật ký phiên|
|MAILBX\-UC\-003|Tra cứu danh sách và xem chi tiết email|MAILBX\-FR\-006|Xem danh sách và nội dung thư|Hiển thị danh sách thư đã tiếp nhận của từng mail\. Cho phép tìm kiếm bằng nhập từ khóa và xem PDF trên màn thư, mở XML sang kiểm tra XML|Should|Màn hộp thư đến|
|MAILBX\-UC\-004|Tự động bóc tách hóa đơn và giải nén ZIP|MAILBX\-FR\-003|Giải nén ZIP và đọc XML|ZIP được bung tự động. Mọi XML bên trong phải đúng thông điệp hóa đơn. ZIP có mật khẩu hoặc tệp hỏng thì ghi lỗi bóc tách vào nhật ký. EU tải tệp gốc để kiểm tra; hóa đơn được bổ sung khi đồng bộ từ CQT.|Must|Giải nén, parser XML|
|MAILBX\-UC\-004|Tự động bóc tách hóa đơn và giải nén ZIP|MAILBX\-FR\-004|Khử trùng hóa đơn và gắn PDF|Xác định hóa đơn bán ra hay mua vào theo MST\. Chưa có khóa thì tạo hóa đơn rồi kích hoạt RISK\. Đã có khóa thì giữ dữ liệu gốc, gắn XML/PDF từ email, ghi nhận thêm kênh Email\. |Must|Kho hóa đơn, bản quyền, module RISK, màn xem in của INVOIC|
|MAILBX\-UC\-005|Tải tệp đính kèm email gốc|MAILBX\-FR\-007|Tải tệp gốc|Tải XML, PDF hoặc ZIP gốc của thư về máy|Could|Tải tệp|
|MAILBX\-UC\-006|Xem lịch sử đồng bộ|MAILBX\-FR\-008|Xem lịch sử theo tài khoản email|Hiển thị lịch sử đồng bộ theo tài khoản email\. Cột: Thời gian, Query, Trạng thái, Ghi chú, Số lượng\.|Must|Màn lịch sử|

---

## 6\. Quy tắc nghiệp vụ \(Business Rules\)

|**Mã BR**|**Quy tắc nghiệp vụ**|
|---|---|
|MAILBX\-BR\-001|Gmail kết nối bằng mật khẩu ứng dụng\. Email server kết nối bằng IMAP/SSL cổng 993\. Có Kiểm tra kết nối trước khi lưu\. Mật khẩu mã hóa khi lưu\.|
|MAILBX\-BR\-002|Chỉ bóc tách thư có `.xml` hoặc `.zip`. Quét Hộp thư đến hoặc nhãn được chỉ định, lấy thư chưa đọc hoặc thư phát sinh sau mốc đồng bộ gần nhất. Ngoài các thư mới, mỗi phiên quét phải lấy lại các thư đã lưu có trạng thái «Chờ xử lý» để tiếp tục xử lý bằng dữ liệu email và tệp đính kèm đã lưu. Việc lấy lại thư «Chờ xử lý» độc lập với mốc đồng bộ email mới. Thư không có XML hoặc ZIP không vào kho hóa đơn và không hiển thị.|
|MAILBX\-BR\-003|ZIP được giải nén tự động. Mọi XML bên trong phải đúng thông điệp hóa đơn điện tử thẻ `<HDon>`, `<Invoice>`. ZIP có mật khẩu hoặc tệp hỏng thì ghi lỗi bóc tách vào nhật ký. EU có thể tải tệp gốc để kiểm tra; hệ thống không hỗ trợ xử lý thủ công hoặc nhập hóa đơn từ ZIP lỗi. Hóa đơn được bổ sung khi đồng bộ từ CQT.|
|MAILBX\-BR\-004|Khóa hóa đơn là MST người bán, mẫu số, ký hiệu, số hóa đơn\. Đã tồn tại thì giữ dữ liệu gốc, gắn tệp XML/PDF, ghi thêm kênh Email\. Chưa tồn tại thì tạo bản ghi và kích hoạt `RISK-BR-001` đến `RISK-BR-006`\.|
|MAILBX\-BR\-005|Mỗi phiên quét ghi thời điểm bắt đầu, trạng thái xử lý, tổng số email mới, số email có XML hoặc ZIP, số hóa đơn bóc được, số email được xử lý lại, số hóa đơn tạo mới, số lỗi và danh sách lỗi. Khi kết thúc phiên, hệ thống cập nhật mốc đồng bộ gần nhất theo kết quả quét email mới, không phụ thuộc vào việc còn email «Chờ xử lý». Các email «Chờ xử lý» được lấy lại ở các phiên tiếp theo theo BR-002, độc lập với mốc đồng bộ.|
|MAILBX\-BR\-006|Xóa tài khoản email thì xóa hóa đơn chỉ có nguồn email và tệp đính kèm từ hộp thư đó\. Hóa đơn đã có từ cơ quan thuế không bị xóa\. Hệ thống cảnh báo trước khi xóa\. Không xác nhận thì không xóa\. Hóa đơn có nguồn cơ quan thuế bị gỡ tệp XML/PDF gắn từ email, mẫu in quay về mẫu cơ quan thuế\.|
|MAILBX\-BR\-007|Sau khi lưu tài khoản, quét 5 phút một lần, từ ngày bắt đầu đồng bộ đã khai\.|
|MAILBX\-BR\-008|Màn lịch sử lọc theo tài khoản email\. Năm cột: Thời gian, Query, Trạng thái, Ghi chú, Số lượng\.|
|MAILBX\-BR\-009|Chỉ hiển thị và đồng bộ về phần mềm những email có tệp PDF, XML của hóa đơn mà MST người mua hoặc MST người bán là tài khoản thuế đơn vị đang quản lý\. <br>- MST người bán là MST quản lý thì là hóa đơn bán ra của MST đó<br>- MST người mua là MST quản lý thì là hóa đơn mua vào của MST đó<br>- Cả MST người bán và MST người mua đều là MST quản lý thì tạo 1 bản ghi\.<br>- Không tương ứng MST quản lý thì bỏ qua\. <br>- Thư không thỏa điều kiện bỏ hẳn, không lưu, chỉ đếm vào nhật ký\. <br>- Thư chỉ có PDF, không có XML thì không đồng bộ\. <br>- Hóa đơn MTT thường không có MST người mua\. Khi MST người mua trống thì chỉ xét MST người bán: trùng MST quản lý thì là hóa đơn bán ra, không có chiều mua vào\.|
|MAILBX\-BR\-010|Hóa đơn đã đồng bộ từ cơ quan thuế, sau đó được đồng bộ từ email có PDF và XML: khi xem in, hệ thống tự động hiển thị mẫu in PDF từ email thay mẫu in của cơ quan thuế\. Hóa đơn có từ email trước rồi mới đồng bộ từ cơ quan thuế thì không áp dụng\.|
|MAILBX\-BR\-011|Hóa đơn tạo mới từ email tính vào số lượng bản quyền như hóa đơn đồng bộ từ cơ quan thuế. Hóa đơn trùng khóa chỉ gắn tệp thì không tính thêm. Khi hết hạn mức sử dụng, hệ thống không tạo hóa đơn mới, chuyển thư tương ứng sang trạng thái «Chờ xử lý» và ghi nhận lý do. Thư «Chờ xử lý» do hết hạn mức được hệ thống tự động lấy lại và thử xử lý ở các phiên quét tiếp theo. Khi hạn mức được bổ sung, hệ thống tiếp tục xử lý thư theo luồng nghiệp vụ thông thường. Nếu vẫn hết hạn mức, thư tiếp tục giữ trạng thái «Chờ xử lý». Hóa đơn đã đồng bộ trước đó vẫn giữ nguyên thông tin.|
|MAILBX\-BR\-012|Hệ thống không gán email cho từng MST\. Mỗi hộp thư mặc định liên kết tới tất cả MST đang quản lý\.|
|MAILBX\-BR\-013|Quét thất bại do lỗi xác thực \(mật khẩu ứng dụng bị thu hồi, IMAP đổi mật khẩu\) thì hộp thư chuyển trạng thái «Mất kết nối» trên danh sách tài khoản, lỗi ghi vào nhật ký phiên, hộp thư được giữ\. Người dùng sửa mật khẩu rồi quét lại\. Không gửi email thông báo\.|

---

## 7\. Tài liệu liên quan

|**Tài liệu**|**Ghi chú**|
|---|---|
|`DOC-04-business-rules.md` \(MAILBX\)|Năm rule gốc; cần đồng bộ theo V1\.1 \(xem mục 9\)|
|`DOC-05-use-cases.md` \(MAILBX\)|UC\-001 đến UC\-005; cần đồng bộ|
|`DOC-06-srs.md`, `DOC-07-acceptance-criteria.md` \(MAILBX\)|Mã FR, AC cần đồng bộ|
|as\-is FE `07-hop-thu.md`, `03-quy-tac-va-trang-thai/09-email-tai-khoan-va-quan-tri.md`|Danh sách tài khoản, hộp thư đến, lịch sử|
|HDSD mSMI v1, mục Hộp thư|Chu kỳ 5 phút, xóa tài khoản xóa hóa đơn, lọc thư theo MST, ưu tiên PDF từ email|



