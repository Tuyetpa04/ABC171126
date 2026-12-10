# BRD\-INVOIC 

**BUSINESS REQUIREMENT DOCUMENT \(BRD\) –mSMI v2\.0**

**Phân hệ Quản lý Hóa đơn Mua vào Bán ra \(INVOIC\)**

|**XEM XÉT VÀ PHÊ DUYỆT**|||
|---|---|---|
||**Tên và chức vụ**|**Ngày**|
|Tạo bởi|Phạm Thị Ánh Tuyết<br>Business Analyst|20/11/2026|
|Xét duyệt bởi|||



|**NỘI DUNG SỬA ĐỔI**<br>**M \- Mới  S \- Sửa  X \- Xóa**|||||
|---|---|---|---|---|
|**Ngày**|**M/S/X**|**Nội dung sửa đổi**|**Người sửa đổi**|**Phiên bản**|
|20/11/2026|M|Dựng BRD phân hệ INVOIC|BA|v0\.1|
||S|- Cập nhật căn cứ pháp lý<br>- 9 mẫu số ký hiệu theo TT91/2026/NĐ\-CP<br>- thêm chức nang xem nhanh 04ss và hóa đơn liên quan\.|||

# 1\. Căn cứ pháp lý \& Bối cảnh kinh doanh

## 1\.1\. Căn cứ pháp lý

- **Luật Quản lý thuế số 108/2025/QH15:** Các quy định liên quan đến quản lý, sử dụng hóa đơn điện tử và chứng từ điện tử\.

- **Nghị định số 254/2026/NĐ\-CP:** Các quy định về lập, quản lý, sử dụng hóa đơn điện tử; thời điểm lập hóa đơn; nội dung hóa đơn; xử lý hóa đơn điện tử có sai sót và quản lý dữ liệu hóa đơn\.

- **Thông tư số 91/2026/TT\-BTC:** Các quy định hướng dẫn nghiệp vụ hóa đơn điện tử, bao gồm đăng ký, sử dụng, xử lý sai sót, truyền nhận và khai thác dữ liệu hóa đơn điện tử\.

## 1\.2\. Bối cảnh \& Giá trị mang lại

|Yếu tố|Nội dung chi tiết|
|---|---|
|**Bối cảnh \(Context\)**|Phân hệ INVOIC đóng vai trò trung tâm, đảm nhiệm việc tiếp nhận, xử lý dữ liệu từ các phân hệ: TAXACC \(cổng HĐĐT Tổng cục Thuế\), MAILBX \(email\), RISK, TBSS; cung cấp dữ liệu cho REPORT\.|
|**Nhu cầu của Doanh nghiệp \(Business Needs\)**|1\. **Tra cứu \& lọc nhanh** hóa đơn mua vào/bán ra theo tài khoản thuế, kỳ, đối tác, trạng thái, nhãn\.<br>2\. **Xem \& in** hóa đơn đúng bản thể hiện \(PDF của nhà cung cấp/CQT hoặc HTML\), kể cả khi chưa có chi tiết dòng hàng\.<br>3\. **Xem \& tải XML/PDF** một hoặc nhiều hóa đơn, xử lý được trường hợp dữ liệu còn thiếu ngay trong luồng tải\.<br>4\. **Phân loại \& ghi nhận nội bộ:** nhãn, ghi chú, tệp đính kèm chứng từ\.<br>5\. **Chốt kỳ kê khai:** gán/hủy ngày kê khai; ẩn cảnh báo đã xác minh\.<br>6\. **Xem thông tin liên quan**: thông báo sai sót 04/SS của hóa đơn và các hóa đơn thay thế/điều chỉnh liên quan\.|
|**Giá trị mang lại \(Values\)**|1\. **Giảm rủi ro hạch toán:** hóa đơn bị hủy/thay thế/điều chỉnh, cảnh báo được thể hiện rõ trên danh sách\.<br>2\. **Tiết kiệm thời gian:** không phải tải/in/nhập tay từng hóa đơn; tải hàng loạt kèm xử lý phần thiếu\.<br>3\. **Số liệu kê khai nhất quán** với bảng kê và tờ khai 01/GTGT\.|

# 2\. Phạm vi hệ thống

## 2\.1\. Trong phạm vi \(In Scope\)

|STT|Nhóm chức năng|Chức năng triển khai|Mục đích|
|---|---|---|---|
|1|Danh sách hóa đơn<br>|- Tra cứu, lọc, xem tổng tiền, phân trang, cấu hình cột|Tìm nhanh hóa đơn cần xử lý|
|2|Xem \& in|- Xem hóa đơn \(HTML/PDF\), cập nhật PDF nhà cung cấp, tra cứu hóa đơn/gán mã tra cứu<br>- In hóa đơn|Kiểm tra tính hợp lệ, đối soát|
|3|XML \& tải|- Xem XML<br>- Tải XML/PDF đơn lẻ và hàng loạt|Lưu trữ, giải trình thuế<br>|
|4|Phân loại hóa đơn|- Gán nhãn<br>- Quản lý danh mục nhãn|Phân loại chi phí, lọc/báo cáo quản trị|
|5|Nghiệp vụ kế toán|- Gán/hủy ngày kê khai hóa đơn\. <br>- Ẩn cảnh báo<br>- Xem thông tin liên quan \(04/SS hoặc hóa đơn liên quan\)|Đối chiếu, kiểm soát hóa đơn, chốt kỳ kê khai|
|6|Hồ sơ đi kèm|- Đính kèm file chứng từ<br>- Ghi chú nội bộ|Lưu hồ sơ, trao đổi nội bộ|

## 2\.2\. Ngoài phạm vi \(Out of Scope\)

- Kết nối tài khoản CQT \(\(phân hệ **TAXACC**\) 

- Đồng bộ dữ liệu hệ thống, lịch sử đồng bộ \(phân hệ **SYNC**\)\.

- Kết nối hộp thư, bóc tách hóa đơn từ email \(phân hệ **MAILBX**\)\.

- Logic kiểm tra rủi ro: trạng thái MST, danh sách 1\.500 DN rủi ro cao, kiểm tra chữ ký số \(phân hệ **RISK**\)\. INVOIC chỉ **hiển thị** kết quả\.

- Thông báo sai sót 04/SS \(phân hệ **TBSS**\)\. INVOIC chỉ liên kết/hiển thị\.

- Bảng kê, tờ khai 01/GTGT, xuất Excel sang phần mềm kế toán \(phân hệ **REPORT**\)\. INVOIC chỉ cung cấp dữ liệu hóa đơn và ngày kê khai\.

# 3\. Thuật ngữ / Từ viết tắt

|Thuật ngữ|Giải thích|
|---|---|
|mSMI|Phần mềm quản lý rủi ro hóa đơn của M\-invoice|
|HĐĐT|Hóa đơn điện tử|
|CQT|Cơ quan thuế|
|MST|Mã số thuế|
|Tài khoản thuế|Tài khoản truy cập cổng hoadondientu\.gdt\.gov\.vn của một MST, được quản lý trong mSMI|
|Hóa đơn mua vào / bán ra|Hóa đơn mà MST đang quản lý là bên mua / bên bán|
|Hóa đơn máy tính tiền \(SCO\)|Hóa đơn khởi tạo từ máy tính tiền có mã của CQT; quản lý thành luồng riêng|
|Kê khai / Ngày kê khai|Việc chốt hóa đơn vào kỳ tính thuế \(tháng/quý\) để đưa vào bảng kê, tờ khai 01/GTGT|
|`tthai`|Trạng thái nghiệp vụ của hóa đơn: mới, thay thế, điều chỉnh, bị thay thế, bị điều chỉnh, bị hủy|
|`ttxly`|Kết quả xử lý của Tổng cục Thuế đối với hóa đơn; chỉ dùng làm điều kiện lọc|
|Nhãn hóa đơn|Nhãn phân loại nội bộ do doanh nghiệp tự định nghĩa|
|Cảnh báo / Hợp lệ|Kết quả kiểm tra tính hợp lệ của hóa đơn do phân hệ RISK tạo ra; INVOIC hiển thị, không ẩn|
|Cào chi tiết \(detail\)<br>|Đồng bộ phần chi tiết dòng hàng hóa của hóa đơn từ CQT|
|PDF NCC|Tệp PDF của nhà cung cấp do người dùng tải lên từ màn xem hóa đơn|
|04/SS|Thông báo hóa đơn điện tử có sai sót \(Mẫu 04/SS\-HĐĐT\), do TBSS quản lý|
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
|INVOIC\-UC\-002|INVOIC\-FR\-002|Xem chi tiết bản thể hiện hóa đơn|Hiển thị mẫu in, thông tin bán/mua/thanh toán, kết quả kiểm tra, tình trạng MST; tra cứu CQT bằng CAPTCHA; in kết quả kiểm tra; cập nhật PDF NCC\.|
|INVOIC\-UC\-003|INVOIC\-FR\-003|Xem XML gốc|Hiển thị cấu trúc XML gốc ở chế độ chỉ đọc|
|INVOIC\-UC\-004|INVOIC\-FR\-004|Tải hóa đơn đơn lẻ và hàng loạt|Tải XML hoặc PDF của một hóa đơn\. Tải hàng loạt tối đa 100 hóa đơn thành ZIP\. |
|INVOIC\-UC\-005|INVOIC\-FR\-005|Gán nhãn hóa đơn|Gán hoặc gỡ một hoặc nhiều nhãn cho một hoặc nhiều hóa đơn\.|
|INVOIC\-UC\-006|INVOIC\-FR\-006|Gán / Hủy ngày kê khai|Gán/ hủy ngày kê khai để đưa hoặc bỏ hóa đơn ra khỏi kỳ kê khai thuế |
|INVOIC\-UC\-007|INVOIC\-FR\-007|Quản lý File đính kèm chứng từ|Thêm, xem/tải, sửa, xóa tệp chứng từ đính kèm hóa đơn \(gồm PDF NCC\)\.|
|INVOIC\-UC\-008|INVOIC\-FR\-008|Ghi chú nội bộ|Thêm, sửa, xóa một ghi chú trên hóa đơn\. Tối đa 500 ký tự|
|INVOIC\-UC\-009|INVOIC\-FR\-009|In một hoặc nhiều hóa đơn|Xem trước bản in và in\. Tối đa 100 hóa đơn/lần|
|INVOIC\-UC\-010|INVOIC\-FR\-010|Quản lý danh mục nhãn|Thêm, sửa, xóa nhãn phục vụ gán nhãn |
|INVOIC\-UC\-011<br>|INVOIC\-FR\-011|Ẩn / Hiện cảnh báo|Chuyển kết quả hiển thị từ *Cảnh báo* sang *Hợp lệ* sau khi người dùng xác minh\.<br>Ẩn cảnh báo một hoặc nhiều hóa đơn \(Chuyển kết quả hiển thị từ *Cảnh báo* sang *Hợp lệ*\) sau khi người dùng xác minh; hiện lại cảnh báo đã ẩn và yêu cầu RISK đánh giá lại\.|
|INVOIC\-UC\-012|INVOIC\-FR\-012|Xem thông tin liên quan của hóa đơn|Xem nhanh thông tin 04/SS của hóa đơn và xem danh sách các hóa đơn liên quan\.|

# 6\. Quy tắc nghiệp vụ \(Business Rules\)

|Mã BR|Quy tắc nghiệp vụ|
|---|---|
|INVOIC\-BR\-001|**Khóa định danh hóa đơn:** mỗi hóa đơn duy nhất theo tổ hợp MST người bán \+ ký hiệu mẫu số \+ ký hiệu hóa đơn \+ số hóa đơn \(số hóa đơn chuẩn hóa, bỏ số 0 đầu\)\. Hóa đơn thiếu MST người bán hoặc số hóa đơn bị từ chối tiếp nhận và ghi log lỗi\.|
|INVOIC\-BR\-002|**Bảo toàn dữ liệu kế toán khi đồng bộ lại:** hóa đơn đã tồn tại chỉ cập nhật thông tin từ CQT \(trạng thái, chi tiết, tệp\); phải giữ nguyên ngày kê khai, ghi chú, nhãn, trạng thái ẩn cảnh báo\. Hóa đơn mới tự động gán ngày kê khai phụ thuộc vào cấu hình của tài khoản thuế\.|
|INVOIC\-BR\-003|**Phân luồng hóa đơn\. **Danh sách tách theo hai chiều *mua vào* / *bán ra* \(`type = purchase / sold`\), số liệu mua–bán không lẫn nhau\. Hóa đơn có mã khởi tạo từ máy tính tiền có mã `ttxly = 9`\.|
|INVOIC\-BR\-004|**Phạm vi dữ liệu:** người dùng chỉ thấy hóa đơn của các tài khoản thuế mình được quyền quản lý; nhân viên chỉ thấy tài khoản thuế được admin phân quyền\.|
|INVOIC\-BR\-005|**Điều kiện lọc hợp lệ\.** <br>\(a\) Ngày lập: *từ ngày* không được lớn hơn *đến ngày*\. <br>\(b\) Số hóa đơn không quá 8 ký tự\. <br>\(c\) MST người bán/người mua, nếu nhập, phải qua kiểm tra định dạng MST\. <br>\(d\) Điều kiện trống = lấy tất cả\. <br>\(e\) Lọc hợp lệ → làm mới lựa chọn dòng và tổng tiền đã tính trước đó\. <br>\(f\) Lọc Nhãn hóa đơn: "chưa gán nhãn" là điều kiện đặc biệt\. <br>\(g\) Lọc *Kết quả kiểm tra*: hóa đơn đã ẩn cảnh báo được lọc là “Hợp lệ”\.<br>Vi phạm \(a\)–\(c\) thì không truy vấn\.|
|INVOIC\-BR\-006|**Đồng bộ chi tiết theo nhu cầu\.** Khi người dùng xem hoặc in hóa đơn chưa có `detail_id` hoặc chưa có danh sách hàng hóa chi tiết, hệ thống đồng bộ chi tiết **trước** rồi mới mở màn hình xem/tài liệu in\.|
|INVOIC\-BR\-007|**XML\.** Hóa đơn không mã gửi bảng tổng hợp \(`!nky` và `hthdon = 2`\) không có XML riêng: thao tác **Tải XML** bị chặn kèm thông báo\. XML chỉ đọc\. *Xem XML* và *Tải XML* là hai thao tác khác nhau; xem không đồng nghĩa tải về máy\. Khi hóa đơn có nhiều nguồn XML, **ưu tiên XML của CQT** cho cả *Xem XML* và *Tải XML*\.|
|INVOIC\-BR\-008|**Tải hóa đơn:** mỗi lần tải chỉ một loại tệp — XML hoặc PDF\. Hóa đơn đủ dữ liệu thì tải thẳng; có hóa đơn thiếu dữ liệu thì mở cửa sổ xử lý từng dòng; phần tải được là các dòng đủ và các dòng thiếu đã đồng bộ thành công\. Với XML, nhóm BTH bị bỏ qua và không được tính là tải thành công\. Tải hàng loạt tối đa 100 hóa đơn/lần; tên tệp chuẩn MST\_bán\_MST\_mua\_Ký\_hiệu\_Số\_HĐ; hóa đơn thiếu tệp vẫn nằm trong gói nén phần còn lại và kèm file log `DanhSachHoaDonChuaTaiDuoc.txt`\.|
|INVOIC\-BR\-009|**In hóa đơn\.** In một hóa đơn mở tài liệu ở tab/cửa sổ mới để EU dùng lệnh in của trình duyệt: PDF theo thứ tự ưu tiên BR\-017, không có PDF thì HTML\. Nếu thiếu chi tiết thì đồng bộ chi tiết trước; đồng bộ lỗi thì dừng\. In tối đa 100 hóa đơn/lần\.|
|INVOIC\-BR\-010|**Kê khai\. **Gán ngày kê khai cho hóa đơn qua hộp thoại cấu hình ngày kê khai, chỉ có hai tiêu chí: **Ngày cấp mã **hoặc** Ngày lập**\. Hóa đơn không có mã CQT không áp dụng tiêu chí **Ngày cấp mã**\. Hủy kê khai cần xác nhận, đưa ngày kê khai về rỗng\.<br>Gán hoặc hủy kê khai không làm thay đổi tờ khai 01/GTGT đã lưu\. Hóa đơn có ngày kê khai rỗng không xuất hiện trong bảng kê/tờ khai lập mới theo ngày kê khai, nhưng vẫn xuất hiện khi lập theo ngày lập hóa đơn\.|
|INVOIC\-BR\-011|**Cảnh báo khi kê khai hóa đơn bị hủy hoặc thay thế:** hệ thống hiện cảnh báo rủi ro loại trừ chi phí và chờ người dùng đang thao tác xác nhận rồi mới gán\.|
|INVOIC\-BR\-012|**Tệp đính kèm:** định dạng PDF, PNG, JPG, DOCX, XLSX; tối đa 5 MB/tệp; tối đa 10 tệp/hóa đơn; chặn tệp thực thi/mã lệnh; lưu trữ mã hóa; chỉ người có quyền mới xem/tải\. Giới hạn này áp dụng chung cho tệp chứng từ và PDF NCC; tệp chứng từ tách bạch với tệp XML/PDF gắn từ email\.|
|INVOIC\-BR\-013|**Ghi chú:** một ghi chú nội bộ trên mỗi hóa đơn; giới hạn tối đa 500 ký tự; xóa trắng và lưu để gỡ ghi chú\.|
|INVOIC\-BR\-014|**Nhãn\.** Danh mục nhãn dùng chung cho các hóa đơn của tài khoản; một hóa đơn gán được nhiều nhãn; có thể tạo nhãn mới ngay trong hộp thoại gán\. Quy tắc tên nhãn \(bắt buộc, không trùng, tối đa 50 ký tự\), màu mặc định\. Một hóa đơn gán được nhiều nhãn; gán hàng loạt phải giữ nguyên nhãn cũ và bổ sung nhãn mới\.|
|INVOIC\-BR\-015|**Xóa nhãn:** nếu nhãn đang được dùng, hệ thống cảnh báo và yêu cầu xác nhận; khi xóa sẽ gỡ nhãn khỏi toàn bộ hóa đơn, không ảnh hưởng dữ liệu gốc hóa đơn\. Đổi tên nhãn tự cập nhật trên các hóa đơn đang gắn\.|
|INVOIC\-BR\-016|**PDF nhà cung cấp:** Người dùng cập nhật một tệp PDF của nhà cung cấp, dung lượng tối đa 5 MB\.<br>**PDF NCC:** người dùng được tải lên nhiều lần PDF NCC cho một hóa đơn, mỗi lần tải lên 1 tệp; tệp tính vào giới hạn của BR\-012 \(đủ 10 tệp thì không tải thêm\)\. Bản **tải lên mới nhất** là bản được dùng hiển thị \(ưu tiên 1 của BR\-017\)\. Xóa bản mới nhất thì dùng bản tải lên trước đó\. |
|INVOIC\-BR\-017<br>|**Quyết định bản hiển thị khi xem\.** <br>Chọn nguồn PDF đầu tiên khả dụng theo thứ tự:<br>\(1\) PDF NCC người dùng tải lên – bản mới nhất\.<br>\(2\) PDF từ email\.<br>\(3\) PDF trong kho lưu trữ hệ thống \(metadata PDF đủ dùng; gồm PDF CQT đã lấy trước đó\)\.<br>\(4\) PDF khác trong tệp chứng từ\.<br>\(5\) Tự tra cứu PDF: chỉ chạy khi \(1\)–\(4\) không có PDF; thực hiện khi có mã tra cứu và MST TCGP thuộc danh sách cố định  \(4 MST: `0106026495`, `0101243150`, `0309478306`, `0401486901`\) hoặc link tra cứu thuộc 4 nhóm đã hỗ trợ: <br>- `tracuuhoadon.minvoice.com``.vn`<br>- `meinvoice.vn`<br>- `tracuu.xuathoadon.vn`<br>- `vin-hoadon.com`<br>\(6\)  Không có PDF → hiển thị HTML hóa đơn \(không sinh PDF\)\.|
|INVOIC\-BR\-018|**Ẩn cảnh báo\.** Ẩn cảnh báo chỉ đặt cờ ẩn \(`hide_status = true`\); **không** đổi `tthai` hoặc `ttxly`\. Hóa đơn được ẩn hiển thị kết quả *Hợp lệ*\.<br>**Ẩn / Hiện cảnh báo** \(INVOIC sở hữu; kết quả kiểm tra do RISK tạo\)\.<br>\(a\) Ẩn: đặt cờ `hide_status = true`; **không** đổi `tthai`, `ttxly`, không xóa dữ liệu vi phạm; hóa đơn hiển thị *Hợp lệ*\. Chỉ áp dụng cho hóa đơn đang *Cảnh báo* và chưa ẩn\.<br>\(b\) Ẩn nhiều hóa đơn từ danh sách: tối đa 100 hóa đơn/lần, có hộp xác nhận\. Ẩn một hóa đơn từ màn chi tiết: thực hiện ngay, không xác nhận\. <br>\(c\) Hiện: bỏ cờ ẩn rồi yêu cầu RISK đánh giá lại; hiển thị kết quả mới \(*Cảnh báo* hoặc *Hợp lệ*\)\. Nếu đánh giá lại lỗi: hiển thị kết quả kiểm tra gần nhất, không tự chuyển sang *Hợp lệ*\. <br>\(d\) `hide_status` được giữ nguyên khi đồng bộ lại \(BR\-002\)\.|
|INVOIC\-BR\-019|**Cấu hình cột hiển thị\.** EU cấu hình tên cột, độ rộng, ẩn/hiện, thứ tự trên mọi bảng danh sách\. FE lưu cấu hình ở trình duyệt \(`localStorage`\), nên không đồng bộ giữa thiết bị\.|
|INVOIC\-BR\-020|**Phiên \& lỗi\.** <br>Lỗi HTTP 401 chuyển về màn hình đăng nhập mSMI\. Lỗi **phiên CQT** \(cần đăng nhập lại tài khoản thuế\) khác lỗi phiên mSMI: mở form *Đăng nhập tài khoản CQT* ở nhánh tải XML và chặn/đánh dấu các bước đồng bộ\. Hết thời gian/không kết nối: thông báo lỗi chung; không suy ra nguyên nhân phía CQT\.|

# 7\. Tài liệu liên quan

|Tài liệu|Ghi chú|
|---|---|
|HDSD phần mềm quản lý hóa đơn mSMI|Hiện trạng v1 – mục 6 Quản lý hóa đơn|
|||
|||



