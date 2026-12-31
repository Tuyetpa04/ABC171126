# BRD – KTHD 

# BRD – Module KTHD: Cổng Tra cứu \& Kiểm tra Hóa đơn Công khai \(mSMI v2\.0\)

**BUSINESS REQUIREMENT DOCUMENT \(BRD\)**

**Module KTHD – Cổng Tra cứu \& Kiểm tra Hóa đơn điện tử công khai \(kiemtrahoadon\.vn\)**

|XEM XÉT VÀ PHÊ DUYỆT|||
|---|---|---|
||**Tên và chức vụ**|**Ngày**|
|Tạo bởi|BA|30/11/2026|
|Xét duyệt bởi|||

|NỘI DUNG SỬA ĐỔI \(M – Mới, S – Sửa, X – Xoá\)|||||
|---|---|---|---|---|
|**Ngày**|**M, S, X**|**Nội dung sửa đổi**|**Người sửa đổi**|**Phiên bản**|
|30/11/2026|M|Tạo mới BRD|BA|V0.1 (Draft)|
|25/12/2026|S|Cập nhật căn cứ pháp lý mới nhất; sửa lại danh sách mẫu hóa đơn theo chuẩn TT91, Phụ lục I; mô tả lại bảng XmlData tại FR002|BA|V0.2 (Draft)|

---

# 1\. Căn cứ pháp lý \& Bối cảnh kinh doanh

## 1.1. Căn cứ pháp lý

- **Luật Quản lý thuế số 108/2025/QH15:** Quy định khung pháp lý về quản lý thuế, trong đó có các quy định liên quan đến hóa đơn điện tử và trách nhiệm của người nộp thuế.
- **Luật Giao dịch điện tử số 20/2023/QH15:** Quy định về giao dịch điện tử, giá trị pháp lý của thông điệp dữ liệu và chữ ký điện tử.
- **Nghị định số 23/2025/NĐ-CP:** Quy định về chữ ký điện tử và dịch vụ tin cậy, làm căn cứ cho việc kiểm tra chữ ký số và chứng thư số trên hóa đơn điện tử.
- **Nghị định số 254/2026/NĐ-CP:** Quy định chi tiết và hướng dẫn thi hành Luật Quản lý thuế về hóa đơn điện tử, chứng từ điện tử, bao gồm việc xây dựng, tra cứu thông tin hóa đơn và chứng từ.
- **Thông tư số 91/2026/TT-BTC:** Hướng dẫn một số nội dung về hóa đơn điện tử, chứng từ điện tử theo Luật Quản lý thuế và Nghị định số 254/2026/NĐ-CP.
- **Quyết định số 1233/QĐ-CT ngày 27/08/2026:** Ban hành quy định về thành phần dữ liệu nghiệp vụ hóa đơn, chứng từ điện tử và phương thức truyền nhận với cơ quan thuế, làm căn cứ kỹ thuật để kiểm tra cấu trúc và dữ liệu XML.

## 1\.2\. Bối cảnh \& Giá trị mang lại

|Yếu tố|Nội dung chi tiết|
|---|---|
|**Bối cảnh \(Context\)**|Module KTHD là cổng tra cứu công khai cung cấp công cụ tra cứu và kiểm tra hóa đơn điện tử tập trung, hỗ trợ người dùng xác minh thông tin hóa đơn thuận tiện hơn\.|
|**Nhu cầu của Doanh nghiệp \(Business Needs\)**|**1\. Tra cứu nhanh, không cần tài khoản:** người nhận hóa đơn kiểm tra trạng thái pháp lý hóa đơn trên Cổng Thuế mà không phải tự vào cổng TCT\.<br>**2\. Thẩm định file XML:** kiểm tra chữ ký số, tính toàn vẹn, mã CQT và danh tính người bán của file XML nhận từ nhà cung cấp\.<br>**3\. Xem và in bản thể hiện:** xem hóa đơn đồ họa cùng kết quả thẩm định, in ra giấy/PDF\.<br>**4\. Đồng bộ trạng thái cho kế toán:** kế toán đã đăng nhập tra cứu lại CQT và cập nhật trạng thái hóa đơn trong kho nội bộ khi bị hủy/thay thế/điều chỉnh\.|
|**Giá trị mang lại \(Values\)**<br>|**1\. Giảm rủi ro thuế cho bên mua:** phát hiện sớm hóa đơn đã hủy, file XML bị can thiệp, người bán sai danh tính/rủi ro\.<br>**2\. Công cụ tiếp cận cộng đồng:** cổng miễn phí là kênh tiếp cận khách hàng tiềm năng của mSMI\.<br>**3\. Dữ liệu nội bộ chính xác:** trạng thái hóa đơn trong mSMI khớp với CQT\.<br>**4\. Nền tảng dùng chung:** engine kiểm tra XML tái sử dụng cho Hộp thư \(MAILBX\) và Rủi ro \(RISK\)\.|

---

# 2\. Phạm vi hệ thống

## 2\.1\. Trong phạm vi triển khai \(In Scope\)

|STT|Nhóm chức năng|Tên chức năng|Mục đích|
|---|---|---|---|
|1|Tra cứu CQT|Tra cứu trạng thái hóa đơn công khai từ CQT \(có Captcha\)|Cho khách vãng lai và kế toán kiểm tra trạng thái pháp lý, trạng thái cấp mã, thông báo sai sót, hóa đơn liên quan|
|2|Thẩm định XML|Tải lên và kiểm tra tính toàn vẹn/pháp lý file XML|Kiểm tra cấu trúc XSD, chữ ký số, thời hạn chứng thư, mã CQT, định danh người bán, rủi ro người bán|
|3|Hiển thị|Xem bản thể hiện HTML song song kết quả thẩm định; in hóa đơn và in kết quả|Cho người dùng đối soát trực quan và lưu trữ|
|4|Đồng bộ nội bộ|Tra cứu lại CQT từ chi tiết hóa đơn nội bộ và cập nhật trạng thái|Giữ trạng thái hóa đơn trong mSMI khớp CQT|
|5|Định danh|Tra cứu định danh doanh nghiệp theo MST|Cung cấp tên pháp nhân, địa chỉ, tình trạng hoạt động của người bán|
|6|Phân quyền|Giới hạn thao tác của khách vãng lai|Ẩn các thao tác nội bộ \(tải XML gốc, ghi chú, gắn nhãn\)|

## 2\.2\. Ngoài phạm vi triển khai \(Out of Scope\)

- Không thay đổi quy định nghiệp vụ pháp lý của hóa đơn điện tử; module chỉ kiểm tra và hiển thị\.

- Không lưu hóa đơn của khách vãng lai vào kho dữ liệu doanh nghiệp \(KTHD\-BR\-004\)\.

- Không bao gồm luồng thu thập hóa đơn tự động \(module TAXACC, MAILBX\) và quản lý hóa đơn \(INVOIC\); KTHD chỉ **tích hợp** với các module này\.

- Không bao gồm danh sách rủi ro \(Blacklist\) và logic soi rủi ro MST — thuộc module RISK; KTHD chỉ **hiển thị** kết quả\.

- Không bao gồm tra cứu chứng từ khấu trừ TNCN công khai \(`chung-tu-info`\) — thuộc module TNCN\.

- Không bao gồm thay đổi giao diện toàn diện; chỉ làm đẹp, giữ luồng quen thuộc\.

## 2\.3\. Đối tượng sử dụng

|Mã|Tác nhân|Vai trò trong module KTHD|
|---|---|---|
|ACT\-007|Khách vãng lai \(Guest\)|Tra cứu hóa đơn công khai, tải XML để kiểm tra, xem và in kết quả; không cần đăng nhập|
|ACT\-001|Kế toán viên|Tra cứu hóa đơn công khai, tải XML để kiểm tra, xem và in kết quả; tra cứu trạng thái CQT đối với hóa đơn nội bộ|
|ACT\-006|Cổng HĐĐT Tổng cục Thuế|Hệ thống ngoài cung cấp dữ liệu trạng thái và Captcha|
|ACT\-005|Hệ thống phần mềm ngoài|Gửi XML từ hộp thư \(MAILBX\) sang engine kiểm tra|

---

# 3\. Thuật ngữ / Từ viết tắt

|Thuật ngữ|Giải thích|
|---|---|
|KTHD|Module Cổng Tra cứu \& Kiểm tra Hóa đơn công khai|
|CQT|Cơ quan thuế \(Tổng cục Thuế\)|
|HĐĐT|Hóa đơn điện tử|
|MST|Mã số thuế|
|Guest / Khách vãng lai|Người dùng chưa đăng nhập \(`me = null`\)|
|TBSS \(04/SS\)|Thông báo hóa đơn điện tử có sai sót Mẫu 04/SS|
|Captcha|Mã kiểm tra hình ảnh \(SVG\) do Cổng Thuế sinh|
|Ký hiệu hóa đơn \(`khhdon`\)|Chuỗi tối đa 6 ký tự viết hoa, ví dụ `C24TAA`|
|Hóa đơn có mã / không mã|Ký hiệu bắt đầu `C` = có mã của CQT; `K` = không có mã|
|`tthai` / `ttxly`|Trạng thái hóa đơn / trạng thái xử lý của CQT|
|Split view|Giao diện đối soát chia đôi: bản thể hiện \(trái\), kết quả thẩm định \(phải\)|

---

# 4\. Luồng nghiệp vụ

**Luồng 1 – Tra cứu CQT**

```mermaid
flowchart TD
    A([Bắt đầu]) --> B[Người dùng mở cổng tra cứu hóa đơn]
    B --> C[Hệ thống hiển thị Captcha và biểu mẫu tra cứu]
    C --> D[Người dùng nhập thông tin tra cứu]
    D --> D1[MST, Loại HĐ, Ký hiệu, Số HĐ]
    D1 --> D2{Mẫu hóa đơn?}
    D2 -->|Mẫu 6| D3[Nhập ngày lập hóa đơn]
    D2 -->|Mẫu khác| D4[Nhập tổng tiền thanh toán]
    D3 --> E[Nhập Captcha]
    D4 --> E
    E --> F[Hệ thống chuẩn hóa tham số tra cứu]
    F --> G{Thông tin hợp lệ?}
    G -->|Không| H[Thông báo lỗi nhập liệu]
    H --> C
    G -->|Có| I[Gọi API tra cứu Cổng Thuế]
    I --> J{Nhận được kết quả?}
    J -->|Không| K[Thông báo lỗi hoặc không thể tra cứu]
    J -->|Có| L[Hiển thị kết quả tra cứu]
    L --> M[Trạng thái hóa đơn]
    M --> N[Trạng thái xử lý]
    N --> O[Thông tin TBSS]
    O --> P[Thông tin hóa đơn liên quan]
    K --> Q[Hiển thị Captcha mới]
    P --> Q
    Q --> R([Kết thúc])
```

**Luồng 2 – Thẩm định XML **

```mermaid
flowchart TD
    A([Bắt đầu]) --> B[Người dùng chọn tải file XML]
    B --> C[Hệ thống tiếp nhận file XML]
    C --> D{File XML hợp lệ?}
    D -->|Không| E[Thông báo lỗi file]
    E --> B
    D -->|Có| F[Thực hiện thẩm định XML]

    F --> G[Kiểm tra cấu trúc theo XSD]
    G --> H[Kiểm tra chữ ký số]
    H --> I[Kiểm tra chứng thư số]
    I --> J[Kiểm tra mã CQT]
    J --> K[Kiểm tra định danh người bán]
    K --> L[Đánh giá rủi ro]

    L --> M[Lưu kết quả thẩm định]
    M --> N[Hiển thị giao diện Split View]

    N --> O[Bản thể hiện hóa đơn HTML]
    N --> P[Kết quả thẩm định XML]

    O --> Q{Người dùng chọn thao tác?}
    P --> Q

    Q -->|In hóa đơn| R[In bản thể hiện HTML]
    Q -->|In kết quả| S[In kết quả thẩm định]

    R --> T([Kết thúc])
    S --> T
```

**Luồng 3 – Đồng bộ nội bộ**

```mermaid
flowchart TD
    A([Bắt đầu]) --> B[Kế toán mở chi tiết hóa đơn nội bộ]
    B --> C[Chọn chức năng Tra cứu CQT]
    C --> D[Hệ thống mở hộp thoại tra cứu]
    D --> E[Điền sẵn thông tin hóa đơn]
    E --> F[Người dùng nhập Captcha]
    F --> G[Hệ thống chuẩn hóa tham số]
    G --> H[Gọi API tra cứu Cổng Thuế]
    H --> I{Tra cứu thành công?}

    I -->|Không| J[Thông báo không thể tra cứu]
    J --> K([Kết thúc])

    I -->|Có| L[Nhận trạng thái hóa đơn từ CQT]
    L --> M[So sánh trạng thái CQT với trạng thái nội bộ]

    M --> N{Trạng thái có khác biệt?}
    N -->|Không| O[Thông báo trạng thái không thay đổi]
    N -->|Có| P[Cập nhật trạng thái mới vào hóa đơn nội bộ]

    P --> Q[Thông báo cập nhật thành công]
    O --> K
    Q --> K
```



---

# 5\. Danh sách Module \& Phân rã chức năng

|UC|Tên chức năng|FR|Mô tả ngắn gọn|
|---|---|---|---|
|KTHD\-UC\-001|Tra cứu trạng thái HĐ công khai qua CQT|KTHD\-FR\-001<br>|Biểu mẫu tra cứu có Captcha; chuẩn hóa ký hiệu; Mẫu 1–9; tổng tiền bắt buộc; hiển thị kết quả|
|KTHD\-UC\-002|Thẩm định tính toàn vẹn file XML|KTHD\-FR\-002<br>|Kiểm tra XSD, chữ ký số, chứng thư, mã CQT, định danh, rủi ro|
|KTHD\-UC\-003|Xem Bản thể hiện HTML \& In ấn Kết quả|KTHD\-FR\-003|Split view 55/45; in hóa đơn; in kết quả; phân quyền guest|
|KTHD\-UC\-004|Đồng bộ trạng thái CQT cho hóa đơn nội bộ|KTHD\-FR\-004|Tra cứu lại CQT từ chi tiết HĐ; tự cập nhật trạng thái; lưu vết|

---

# 6\. Quy tắc nghiệp vụ \(Business Rules\)

|Mã BR|Quy tắc nghiệp vụ|
|---|---|
|KTHD\-BR\-001|Mọi tổ chức, cá nhân được tra cứu hóa đơn mà không cần đăng nhập\. Mọi lượt tra cứu trực tiếp CQT bắt buộc kèm Captcha SVG do CQT sinh; Captcha được làm mới sau **mỗi** lần gửi, dù thành công hay thất bại\.|
|KTHD\-BR\-002|Chuẩn hóa tham số tra cứu: <br>- MST 10 số \(doanh nghiệp\), 13 số \(chi nhánh phụ thuộc\) hoặc 12 số \(hộ kinh doanh\); <br>- Ký hiệu tối đa 6 ký tự viết hoa, nếu nhập 7 ký tự thì tự cắt ký tự đầu; <br>- Số HĐ 1–8 chữ số; <br>- **Loại hóa đơn \(`type`\):** Gồm các loại hóa đơn từ **Mẫu 1 đến Mẫu 9**: <br>    - Mẫu 1: Hóa đơn giá trị gia tăng\.<br>    - Mẫu 2: Hóa đơn bán hàng\.<br>    - Mẫu 3: Hóa đơn bán tài sản công\.<br>    - Mẫu 4: Hóa đơn bán hàng dự trữ quốc gia\.<br>    - Mẫu 5: Hóa đơn khác \(tem, vé, thẻ\.\.\.\)\.<br>    - Mẫu 6: Chứng từ điện tử / Vé điện tử\.<br>    - Mẫu 6 bao gồm các chứng từ trước đây ghi riêng là 06_01 và 06_02.<br>    - Mẫu 7: Hóa đơn thương mại điện tử.<br>    - Mẫu 8: Hóa đơn giá trị gia tăng tích hợp biên lai thu thuế, phí, lệ phí.<br>    - Mẫu 9: Hóa đơn bán hàng tích hợp biên lai thu thuế, phí, lệ phí.<br>- **Tổng tiền thanh toán** bắt buộc đối với mọi loại hóa đơn, tối đa 14 chữ số nguyên và 7 chữ số thập phân.|
|KTHD\-BR\-003|Thẩm định XML theo các nhóm tiêu chí chi tiết tại DOC-04: <br>\(1\) cấu trúc XSD, không bị can thiệp sau ký;<br>\(2\) chữ ký số người bán và thời hạn chứng thư tại thời điểm lập; <br>\(3\) mã CQT \(`C` bắt buộc có mã, `K` không mã; thiếu mã với HĐ có mã → cảnh báo vi phạm\); <br>\(4\) MST và tên người bán khớp CSDL thuế; <br>\(5\) rủi ro người bán \(rủi ro cao, ngừng hoạt động chưa đóng MST, bỏ trốn\)\.|
|KTHD\-BR\-004|Khách vãng lai chỉ được xem bản thể hiện, xem kết quả, in hóa đơn, in kết quả\. Ẩn hoàn toàn: tải XML gốc, ghi chú, gắn nhãn, lưu vào kho doanh nghiệp\.|
|KTHD\-BR\-005|Khi kế toán đã đăng nhập tra cứu lại CQT và trạng thái khác dữ liệu lưu, hệ thống tự động ghi đè trạng thái mới và lưu vết lịch sử kiểm tra\.|
|KTHD\-BR\-006|Trạng thái hóa đơn `tthai` hiển thị theo bảng: <br>- 1 Mới; <br>- 2 Thay thế; <br>- 3 Điều chỉnh; <br>- 4 Đã bị thay thế; <br>- 5 Đã bị điều chỉnh; <br>- 6 Đã bị hủy\. |
|KTHD\-BR\-007|Trạng thái xử lý `ttxly` có 9 giá trị \(0–8\):<br>- 0 Tổng cục Thuế đã nhận<br>- 1 Đang tiến hành kiểm tra điều kiện cấp mã<br>- 2 CQT từ chối hóa đơn theo từng lần phát sinh<br>- 3 Hóa đơn đủ điều kiện cấp mã<br>- 4 Hóa đơn không đủ điều kiện cấp mã<br>- 5 Đã cấp mã hóa đơn<br>- 6 Tổng cụ thuế đã nhận không mã<br>- 7 Đã kiểm tra định kỳ hóa đơn không mã<br>- 8 Tổng cục thuế đã nhận hóa đơn có mã khởi tạo từ máy tính tiền|
|KTHD\-BR\-008|Tình trạng người nộp thuế hiển thị theo mã 00–07, 09 và 10 (không có mã 08):<br>- 00 NNT đang hoạt động \(đã được cấp GCN ĐKT\)<br>- 01 NNT ngừng hoạt động và đã đóng MST<br>- 02 NNT đã chuyển cơ quan thuế quản lý<br>- 03 NNT ngừng hoạt động nhưng chưa hoàn thành thủ tục đóng MST<br>- 04 NNT đang hoạt động \(được cấp thông báo MST\)<br>- 05 NNT tạm nghỉ kinh doanh có thời hạn<br>- 06 NNT không hoạt động tại địa chỉ đã đăng ký<br>- 07 NNT chờ làm thủ tục phá sản<br>- 09 NNT chờ xác minh tình trạng hoạt động tại địa chỉ đã đăng ký<br>- 10 MST chờ cập nhật thông tin số định danh cá nhân<br>|

---

# 7\. Tài liệu liên quan

|Tài liệu|Ghi chú|
|---|---|
|DOC\-01 Vision \& Business Case|Tầm nhìn sản phẩm|
|DOC\-02 Stakeholder Analysis|Tác nhân ACT\-001, 005, 006, 007|
|DOC\-03 BRD Tổng thể|Module KTHD \(P1\), phụ thuộc RISK, INVOIC|
|DOC\-04 → DOC\-07 \(kiemtrahd\)|Business Rules, Use Cases, SRS, Acceptance Criteria|
|FS – Module KTHD|Đặc tả chức năng chi tiết kèm theo bộ tài liệu này|
|as\-is/02, 03, 05|Luồng PUBLIC\-01→04, MAIL\-02; danh mục trạng thái; API `query/guest-invoices`, `upload_xml_data`|



