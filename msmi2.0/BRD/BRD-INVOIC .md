# BRD\-INVOIC 

**BUSINESS REQUIREMENT DOCUMENT \(BRD\) –mSMI v2\.0**

**Phân hệ Quản lý Hóa đơn Mua vào Bán ra \(INVOIC\)**

|**XEM XÉT VÀ PHÊ DUYỆT**|||
|---|---|---|
||**Tên và chức vụ**|**Ngày**|
|Tạo bởi|BA|20/11/2026|
|Xét duyệt bởi|||

|**NỘI DUNG SỬA ĐỔI**<br>**M \- Mới  S \- Sửa  X \- Xóa**|||||
|---|---|---|---|---|
|**Ngày**|**M/S/X**|**Nội dung sửa đổi**|**Người sửa đổi**|**Phiên bản**|
|20/11/2026|M|Dựng BRD phân hệ INVOIC|BA|v0\.1|

# 1\. Căn cứ pháp lý \& Bối cảnh kinh doanh

## 1\.1\. Căn cứ pháp lý

- **Nghị định 123/2020/NĐ\-CP** \(Điều 10\): quy định ký hiệu mẫu số, ký hiệu hóa đơn, số hóa đơn – cơ sở của khóa định danh hóa đơn\.

- **Thông tư 78/2021/TT\-BTC** \(Điều 8\): hóa đơn điện tử khởi tạo từ máy tính tiền có mã của cơ quan thuế – cơ sở phân luồng hóa đơn máy tính tiền\.

- **Thông tư 80/2021/TT\-BTC** và **Luật Quản lý thuế 38/2019/QH14**: hướng dẫn lập tờ khai 01/GTGT, kỳ khai thuế – cơ sở của nghiệp vụ gán/hủy ngày kê khai\.

- **QĐ 1450/QĐ\-TCT**: định dạng dữ liệu XML hóa đơn điện tử – cơ sở của chức năng xem/tải XML\.

## 1\.2\. Bối cảnh \& Giá trị mang lại

|Yếu tố|Nội dung chi tiết|
|---|---|
|**Bối cảnh \(Context\)**|Phân hệ INVOIC đóng vai trò trung tâm, đảm nhiệm việc tiếp nhận, xử lý dữ liệu từ các phân hệ: TAXACC \(cổng HĐĐT Tổng cục Thuế\) và MAILBX \(email\); cung cấp dữ liệu cho RISK, TBSS, REPORT\.|
|**Nhu cầu của Doanh nghiệp \(Business Needs\)**|1\. **Tra cứu \& lọc nhanh** hóa đơn mua vào/bán ra theo tài khoản thuế, kỳ, đối tác, trạng thái, nhãn\.<br>2\. **Xem \& in** hóa đơn đúng bản thể hiện \(PDF của nhà cung cấp/CQT hoặc HTML\), kể cả khi chưa có chi tiết dòng hàng\.<br>3\. **Xem \& tải XML/PDF** một hoặc nhiều hóa đơn, xử lý được trường hợp dữ liệu còn thiếu ngay trong luồng tải\.<br>4\. **Phân loại \& ghi nhận nội bộ:** nhãn, ghi chú, tệp đính kèm chứng từ\.<br>5\. **Chốt kỳ kê khai:** gán/hủy ngày kê khai; ẩn cảnh báo đã xác minh\.|
|**Giá trị mang lại \(Values\)**|1\. **Giảm rủi ro hạch toán:** hóa đơn bị hủy/thay thế/điều chỉnh, cảnh báo được thể hiện rõ trên danh sách\.<br>2\. **Tiết kiệm thời gian:** không phải tải/in/nhập tay từng hóa đơn; tải hàng loạt kèm xử lý phần thiếu\.<br>3\. **Số liệu kê khai nhất quán** với bảng kê và tờ khai 01/GTGT\.|

## 1\.3\. Mục tiêu

Xây dựng phân hệ INVOIC v2 kế thừa đầy đủ các chức năng quản lý hóa đơn đang chạy trên v1, chuẩn hóa nghiệp vụ theo bộ tài liệu mới, hoạt động ổn định với dữ liệu lớn và sẵn sàng mở rộng\. 

# 2\. Phạm vi hệ thống

## 2\.1\. Trong phạm vi \(In Scope\)

|STT|Nhóm chức năng|Chức năng triển khai|Mục đích|
|---|---|---|---|
|1|Danh sách hóa đơn<br>|- Tra cứu, lọc, xem tổng tiền, phân trang, cấu hình cột|Tìm nhanh hóa đơn cần xử lý|
|2|Xem \& in|- Xem hóa đơn \(HTML/PDF\), cập nhật PDF nhà cung cấp, tra cứu hóa đơn/gán mã tra cứu<br>- In hóa đơn|Kiểm tra tính hợp lệ, đối soát|
|3|XML \& tải|- Xem XML<br>- Tải XML/PDF đơn lẻ và hàng loạt|Lưu trữ, giải trình thuế<br>|
|4|Phân loại hóa đơn|- Gán nhãn<br>- Quản lý danh mục nhãn|Phân loại chi phí, lọc/báo cáo quản trị|
|5|Nghiệp vụ kế toán|- Gán/hủy ngày kê khai hóa đơn\. <br>- Ẩn cảnh báo|Chốt kỳ kê khai|
|6|Hồ sơ đi kèm|- Đính kèm file chứng từ<br>- Ghi chú nội bộ|Lưu hồ sơ, trao đổi nội bộ|

## 2\.2\. Ngoài phạm vi \(Out of Scope\)

- Kết nối, đồng bộ hóa đơn từ Cổng HĐĐT Tổng cục Thuế, lịch sử đồng bộ \(phân hệ **TAXACC**\)\.

- Kết nối hộp thư, bóc tách hóa đơn từ email \(phân hệ **MAILBX**\)\.

- Logic kiểm tra rủi ro: trạng thái MST, danh sách 1\.500 DN rủi ro cao, kiểm tra chữ ký số \(phân hệ **RISK**\)\. INVOIC chỉ **hiển thị** kết quả\.

- Thông báo sai sót 04/SS \(phân hệ **TBSS**\)\. INVOIC chỉ liên kết/hiển thị\.

- Bảng kê, tờ khai 01/GTGT, xuất Excel sang phần mềm kế toán \(phân hệ **REPORT**\)\. INVOIC chỉ cung cấp dữ liệu hóa đơn và ngày kê khai\.

# 3\. Thuật ngữ / Từ viết tắt

|Thuật ngữ|Giải thích|
|---|---|
|mSMI|Phần mềm quản lý rủi ro hóa đơn của M\-Invoice|
|HĐĐT|Hóa đơn điện tử|
|CQT|Cơ quan thuế|
|MST|Mã số thuế|
|Tài khoản thuế|Tài khoản truy cập cổng hoadondientu\.gdt\.gov\.vn của một MST, được quản lý trong mSMI|
|Hóa đơn mua vào / bán ra|Hóa đơn mà MST đang quản lý là bên mua / bên bán|
|Hóa đơn máy tính tiền \(SCO\)|Hóa đơn khởi tạo từ máy tính tiền có mã của CQT; quản lý thành luồng riêng|
|Kê khai / Ngày kê khai|Việc chốt hóa đơn vào kỳ tính thuế \(tháng/quý\) để đưa vào bảng kê, tờ khai 01/GTGT|
|Nhãn hóa đơn|Nhãn phân loại nội bộ do doanh nghiệp tự định nghĩa|
|Cảnh báo / Hợp lệ|Kết quả kiểm tra tính hợp lệ của hóa đơn do phân hệ RISK tạo ra; INVOIC hiển thị, không ẩn|
|Cào chi tiết \(detail\)|Đồng bộ phần chi tiết dòng hàng hóa của hóa đơn từ CQT|
|EU|Người dùng cuối \(kế toán viên, kế toán trưởng, đại lý\)|
|TCGP|Tổ chức giải pháp|
|BTH|Bảng tổng hợp|

# 4\. Luồng nghiệp vụ tổng quan

## 4\.1\. Luồng tổng quan

```mermaid
flowchart TD
    S([Bắt đầu]) --> A["Đăng nhập"]
    A --> C["Danh sách hóa đơn mua vào / bán ra"]

    C --> D["Tìm kiếm - lọc - xem tổng tiền"]
    C --> E["Xem / In hóa đơn"]
    C --> F["Xem XML / Tải XML - PDF"]
    C --> G["Gán nhãn - Ghi chú - Tệp đính kèm"]
    C --> H["Gán / Hủy kê khai - Ẩn cảnh báo"]
    C --> I["Hóa đơn liên quan"]
    C --> J["Đồng bộ hóa đơn ngay"]

    D --> K([Kết thúc])
    E --> K
    F --> K
    G --> K
    H --> K
    I --> K
    J --> K
```

## 4\.2\. Luồng xem hóa đơn

```mermaid
flowchart TD
    S([Bắt đầu]) --> A["EU nhấn Xem"]
    A --> D{"Có detail_id và hàng hóa chi tiết?"}

    D -- "Không" --> C["Đồng bộ chi tiết trước"] --> V["Mở màn hình Xem hóa đơn"]
    D -- "Có" --> V

    V --> P{"Metadata PDF đủ dùng?"}
    P -- "Có" --> PDF["Hiển thị PDF"]
    P -- "Không" --> H["Lấy gợi ý tra cứu"]

    H --> G{"Có mã tra cứu và MST TCGP / link nhà cung cấp thuộc nhóm hỗ trợ?"}
    G -- "Có" --> A1["Tự lấy PDF"] --> PDF
    G -- "Không" --> HTML["Hiển thị HTML"]

    PDF --> E([Kết thúc])
    HTML --> E
```

## 4\.3\. Luồng tải XML/PDF

```mermaid
flowchart TD
    S([Bắt đầu]) --> A["EU chọn hóa đơn + loại tệp"]
    A --> B["Phân nhóm: đủ dữ liệu / thiếu / BTH bị bỏ qua (chỉ XML)"]
    B --> C{"Có dòng thiếu?"}

    C -- "Có" --> I["Mở cửa sổ Danh sách hóa đơn tải"]
    I --> J["EU đồng bộ dòng thiếu; cập nhật trạng thái từng dòng"]
    J --> K["EU bấm Tải phần đã sẵn sàng"]
    K --> L{"Còn dòng chưa hoàn tất?"}
    L -- "Có" --> M["Xác nhận tải phần đã sẵn sàng"]
    L -- "Không" --> N{"Có dòng BTH bị bỏ qua?"}
    M --> N

    C -- "Không" --> N

    N -- "Không" --> E["Tải ZIP trực tiếp"]
    N -- "Có" --> F{"Còn dòng tải được?"}
    F -- "Không" --> G["Thông báo không có hóa đơn XML để tải"]
    F -- "Có" --> H["Hỏi xác nhận, chỉ tải dòng hợp lệ"]

    H --> T["Tải ZIP các dòng hợp lệ"]
    E --> Z([Kết thúc])
    G --> Z
    T --> Z
```

# 5\. Danh sách Use Case và chức năng \(UC–FR\)

|UC|FR|Tên chức năng|Mô tả ngắn gọn|
|---|---|---|---|
|INVOIC\-UC\-001|INVOIC\-FR\-001|Tra cứu và lọc danh sách hóa đơn|Xem danh sách theo chiều mua vào, bán ra, máy tính tiền, tài khoản thuế; lọc đa tiêu chí, phân trang\.|
|INVOIC\-UC\-002|INVOIC\-FR\-002|Xem chi tiết bản thể hiện hóa đơn|Hiển thị mẫu in, thông tin bán/mua/thanh toán, kết quả kiểm tra, tình trạng MST; tra cứu CQT bằng CAPTCHA; in kết quả kiểm tra\.|
|INVOIC\-UC\-003|INVOIC\-FR\-003|Xem XML gốc|Hiển thị cấu trúc XML gốc ở chế độ chỉ đọc|
|INVOIC\-UC\-004|INVOIC\-FR\-004|Tải hóa đơn đơn lẻ và hàng loạt|Tải XML hoặc PDF của một hóa đơn\. Tải hàng loạt tối đa 100 hóa đơn thành ZIP\. |
|INVOIC\-UC\-005|INVOIC\-FR\-005|Gán nhãn hóa đơn|Gán hoặc gỡ một hoặc nhiều nhãn cho một hoặc nhiều hóa đơn\.|
|INVOIC\-UC\-006|INVOIC\-FR\-006|Gán / Hủy ngày kê khai|Gán/ hủy ngày kê khai để đưa hoặc bỏ hóa đơn ra khỏi kỳ kê khai thuế |
|INVOIC\-UC\-007|INVOIC\-FR\-007|Quản lý File đính kèm chứng từ|Thêm, xem/tải, sửa, xóa tệp chứng từ đính kèm hóa đơn\.|
|INVOIC\-UC\-008|INVOIC\-FR\-008|Ghi chú nội bộ|Thêm, sửa, xóa một ghi chú trên hóa đơn\. Tối đa 500 ký tự|
|INVOIC\-UC\-009|INVOIC\-FR\-009|In một hoặc nhiều hóa đơn|Xem trước bản in và in\. Tối đa 100 hóa đơn/lần|
|INVOIC\-UC\-010|INVOIC\-FR\-010|Quản lý danh mục nhãn|Thêm, sửa, xóa nhãn phục vụ gán nhãn |
|INVOIC\-UC\-011|INVOIC\-FR\-011|Ẩn cảnh báo|Chuyển kết quả hiển thị từ *Cảnh báo* sang *Hợp lệ* sau khi người dùng xác minh\.|

# 6\. Quy tắc nghiệp vụ \(Business Rules\)

|Mã BR|Quy tắc nghiệp vụ|
|---|---|
|INVOIC\-BR\-001|**Khóa định danh hóa đơn:** mỗi hóa đơn duy nhất theo tổ hợp MST người bán \+ ký hiệu mẫu số \+ ký hiệu hóa đơn \+ số hóa đơn \(số hóa đơn chuẩn hóa, bỏ số 0 đầu\)\. Hóa đơn thiếu MST người bán hoặc số hóa đơn bị từ chối tiếp nhận và ghi log lỗi\.|
|INVOIC\-BR\-002|**Bảo toàn dữ liệu kế toán khi đồng bộ lại:** hóa đơn đã tồn tại chỉ cập nhật thông tin từ CQT \(trạng thái, chi tiết, tệp\); phải giữ nguyên ngày kê khai, ghi chú, nhãn\. Hóa đơn mới mặc định “Chưa kê khai”\.|
|INVOIC\-BR\-003|**Phân luồng hóa đơn\. **Danh sách tách theo hai chiều *mua vào* / *bán ra* \(`type = purchase / sold`\), số liệu mua–bán không lẫn nhau\. Hóa đơn có mã khởi tạo từ máy tính tiền có mã `ttxly = 8`\.|
|INVOIC\-BR\-004|**Phạm vi dữ liệu:** người dùng chỉ thấy hóa đơn của các tài khoản thuế mình được quyền quản lý; nhân viên chỉ thấy tài khoản thuế được admin phân quyền\.|
|INVOIC\-BR\-005|**Điều kiện lọc hợp lệ\.** <br>\(a\) Ngày lập: *từ ngày* không được lớn hơn *đến ngày*\. <br>\(b\) Số hóa đơn không quá 8 ký tự\. <br>\(c\) MST người bán/người mua, nếu nhập, phải qua kiểm tra định dạng MST\. <br>\(d\) Điều kiện trống = lấy tất cả\. <br>\(e\) Lọc hợp lệ → làm mới lựa chọn dòng và tổng tiền đã tính trước đó\. <br>\(f\) Lọc "chưa gán nhãn" là điều kiện đặc biệt\. <br>Vi phạm \(a\)–\(c\) thì không truy vấn\.|
|INVOIC\-BR\-006|**Đồng bộ chi tiết theo nhu cầu\.** Khi người dùng xem hoặc in hóa đơn chưa có `detail_id` hoặc chưa có danh sách hàng hóa chi tiết, hệ thống đồng bộ chi tiết **trước** rồi mới mở màn hình xem/tài liệu in\.|
|INVOIC\-BR\-007|**XML\.** Hóa đơn không mã gửi bảng tổng hợp \(`!nky` và `hthdon = 2`\) không có XML riêng: thao tác **Tải XML** bị chặn kèm thông báo\. XML chỉ đọc\. *Xem XML* và *Tải XML* là hai thao tác khác nhau; xem không đồng nghĩa tải về máy\.|
|INVOIC\-BR\-008|**Tải hóa đơn:** mỗi lần tải chỉ một loại tệp — XML hoặc PDF\. Hóa đơn đủ dữ liệu thì tải thẳng; có hóa đơn thiếu dữ liệu thì mở cửa sổ xử lý từng dòng; phần tải được là các dòng đủ và các dòng thiếu đã đồng bộ thành công\. Với XML, nhóm BTH bị bỏ qua và không được tính là tải thành công\. Tải hàng loạt tối đa 100 hóa đơn/lần; tên tệp chuẩn MST\_bán\_MST\_mua\_Ký\_hiệu\_Số\_HĐ; hóa đơn thiếu tệp vẫn nằm trong gói nén phần còn lại và kèm file log `DanhSachHoaDonChuaTaiDuoc.txt`\.|
|INVOIC\-BR\-009|**In hóa đơn:** **In hóa đơn\.** In một hóa đơn mở tài liệu PDF \(nếu có metadata PDF\) hoặc HTML ở tab/cửa sổ mới để EU dùng lệnh in của trình duyệt\. Nếu thiếu chi tiết thì đồng bộ chi tiết trước; đồng bộ lỗi thì dừng\. In tối đa 100 hóa đơn/lần\.<br>|
|INVOIC\-BR\-010|**Kê khai\.** Gán ngày kê khai cho hóa đơn qua hộp thoại cấu hình ngày kê khai \(*Ngày cấp mã* / *Ngày lập* theo HDSD\)\. Gán chốt hóa đơn vào kỳ kê khai và tính vào bảng kê/tờ khai 01/GTGT\. **Hủy kê khai** cần xác nhận, đưa ngày kê khai về rỗng và rút khỏi kỳ\. Hóa đơn không có mã CQT không áp dụng tiêu chí *Ngày cấp mã*\.|
|INVOIC\-BR\-011|**Cảnh báo khi kê khai hóa đơn bị hủy hoặc thay thế:** hệ thống hiện cảnh báo rủi ro loại trừ chi phí và chờ người dùng đang thao tác xác nhận rồi mới gán\.|
|INVOIC\-BR\-012|**Tệp đính kèm:** định dạng PDF, PNG, JPG, DOCX, XLSX; tối đa 5 MB/tệp; tối đa 10 tệp/hóa đơn; chặn tệp thực thi/mã lệnh; lưu trữ mã hóa; chỉ người có quyền mới xem/tải\.|
|INVOIC\-BR\-013|**Ghi chú:** một ghi chú nội bộ trên mỗi hóa đơn; giới hạn tối đa 500 ký tự; xóa trắng và lưu để gỡ ghi chú\.|
|INVOIC\-BR\-014|**Nhãn\.** Danh mục nhãn dùng chung cho các hóa đơn của tài khoản; một hóa đơn gán được nhiều nhãn; có thể tạo nhãn mới ngay trong hộp thoại gán\. Quy tắc tên nhãn \(bắt buộc, không trùng, tối đa 50 ký tự\), màu mặc định\. Một hóa đơn gán được nhiều nhãn; gán hàng loạt phải giữ nguyên nhãn cũ và bổ sung nhãn mới\.|
|INVOIC\-BR\-015|**Xóa nhãn:** nếu nhãn đang được dùng, hệ thống cảnh báo và yêu cầu xác nhận; khi xóa sẽ gỡ nhãn khỏi toàn bộ hóa đơn, không ảnh hưởng dữ liệu gốc hóa đơn\. Đổi tên nhãn tự cập nhật trên các hóa đơn đang gắn\.|
|INVOIC\-BR\-016|**PDF nhà cung cấp:** Người dùng cập nhật một tệp PDF của nhà cung cấp, dung lượng tối đa 5 MB\.|
|INVOIC\-BR\-017<br>|**Quyết định bản hiển thị khi xem\.** <br>\(1\) Metadata PDF đủ dùng \(`pdf_tcgp` có bucket và path; hoặc `pdf` có bucket; hoặc `gmail.pdf.content` không rỗng\) → hiển thị PDF\. <br>\(2\) Chưa có: lấy gợi ý tra cứu; chỉ tự lấy PDF khi có mã tra cứu và MST TCGP thuộc danh sách cố định \(4 MST: `0106026495`, `0101243150`, `0309478306`, `0401486901`\) hoặc link tra cứu thuộc 4 nhóm đã hỗ trợ: <br>- `tracuuhoadon.minvoice.com``.vn`<br>- `meinvoice.vn`<br>- `tracuu.xuathoadon.vn`<br>- `vin-hoadon.com`<br>\(3\) Còn lại → HTML\.|
|INVOIC\-BR\-018|**Ẩn cảnh báo\.** Ẩn cảnh báo chỉ đặt cờ ẩn \(`hide_status = true`\); **không** đổi `tthai` hoặc `ttxly`\. Hóa đơn được ẩn hiển thị kết quả *Hợp lệ*\.|
|INVOIC\-BR\-019|**Cấu hình cột hiển thị\.** EU cấu hình tên cột, độ rộng, ẩn/hiện, thứ tự trên mọi bảng danh sách\. FE lưu cấu hình ở trình duyệt \(`localStorage`\), nên không đồng bộ giữa thiết bị\.|
|INVOIC\-BR\-020|**Phiên \& lỗi\.** <br>Lỗi HTTP 401 chuyển về màn hình đăng nhập mSMI\. Lỗi **phiên CQT** \(cần đăng nhập lại tài khoản thuế\) khác lỗi phiên mSMI: mở form *Đăng nhập tài khoản CQT* ở nhánh tải XML và chặn/đánh dấu các bước đồng bộ\. Hết thời gian/không kết nối: thông báo lỗi chung; không suy ra nguyên nhân phía CQT\.|

# 7\. Tài liệu liên quan

|Tài liệu|Ghi chú|
|---|---|
|HDSD phần mềm quản lý hóa đơn mSMI|Hiện trạng v1 – mục 6 Quản lý hóa đơn|
|||
|||



