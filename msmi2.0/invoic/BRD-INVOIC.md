# BRD\-INVOIC v0\.2 

# BRD\-INVOIC 

**BUSINESS REQUIREMENT DOCUMENT \(BRD\) – mSMI v2\.0**

**Phân hệ Quản lý Hóa đơn Mua vào Bán ra \(INVOIC\)**

|XEM XÉT VÀ PHÊ DUYỆT|Tên và chức vụ|Ngày|
|---|---|---|
|Tạo bởi|Phạm Thị Ánh Tuyết, Business Analyst|20/11/2026|
|Xét duyệt bởi|||

|Ngày|M/S/X|Nội dung sửa đổi|Người sửa đổi|Phiên bản|
|---|---|---|---|---|
|20/11/2026|M|Dựng BRD phân hệ INVOIC|BA|v0\.1|
||S|- Cập nhật căn cứ pháp lý; 9 mẫu số ký hiệu theo TT91/2026<br>- Quy định hiển thị màu sắc theo RISK\.<br>- Thêm chức năng xem nhanh 04/SS và hóa đơn liên quan<br>- Đồng bộ dữ liệu gọi qua SYNC|BA|v0\.2<br>|

## 1\. Căn cứ pháp lý \& Bối cảnh kinh doanh

### 1\.1\. Căn cứ pháp lý

- **Luật Quản lý thuế số 108/2025/QH15:** các quy định liên quan đến quản lý, sử dụng hóa đơn điện tử và chứng từ điện tử\.

- **Nghị định số 254/2026/NĐ\-CP:** lập, quản lý, sử dụng hóa đơn điện tử; thời điểm lập; nội dung hóa đơn; xử lý hóa đơn có sai sót; quản lý dữ liệu hóa đơn\.

- **Thông tư số 91/2026/TT\-BTC:** hướng dẫn nghiệp vụ hóa đơn điện tử, gồm đăng ký, sử dụng, xử lý sai sót, truyền nhận và khai thác dữ liệu\.

### 1\.2\. Bối cảnh \& Giá trị mang lại

|Yếu tố|Nội dung chi tiết|
|---|---|
|**Bối cảnh**|INVOIC đảm nhiệm quản lý hóa đơn mua vào, bán ra\. INVOIC còn tiếp nhận dữ liệu từ SYNC, TAXACC, RISK, TBSS và cung cấp dữ liệu cho REPORT\. INVOIC kiểm tra điều kiện nghiệp vụ, gọi SYNC và hiển thị kết quả; INVOIC không tự gọi CQT\.|
|**Nhu cầu của Doanh nghiệp**|1\. **Tra cứu \& lọc nhanh** hóa đơn mua vào/bán ra theo tài khoản thuế, kỳ, đối tác, trạng thái, nhãn\.<br>2\. **Xem \& in** hóa đơn đúng bản thể hiện \(PDF của nhà cung cấp/CQT hoặc HTML\), kể cả khi chưa có chi tiết dòng hàng\.<br>3\. **Xem \& tải XML/PDF** một hoặc nhiều hóa đơn, xử lý được trường hợp dữ liệu còn thiếu ngay trong luồng tải\.<br>4\. **Phân loại \& ghi nhận nội bộ:** nhãn, ghi chú, tệp đính kèm chứng từ\.<br>5\. **Chốt kỳ kê khai:** gán/hủy ngày kê khai; ẩn/hiện cảnh báo đã xác minh\.<br>6\. **Xem thông tin liên quan:** thông báo sai sót 04/SS của hóa đơn và các hóa đơn thay thế/điều chỉnh liên quan\.|
|**Giá trị mang lại**|1\. **Giảm rủi ro hạch toán:** hóa đơn bị hủy/thay thế/điều chỉnh, cảnh báo được thể hiện rõ trên danh sách\.<br>2\. **Tiết kiệm thời gian:** không phải tải/in/nhập tay từng hóa đơn; tải hàng loạt kèm xử lý phần thiếu\.<br>3\. **Số liệu kê khai nhất quán** với bảng kê và tờ khai 01/GTGT\.|

## 2\. Phạm vi hệ thống

### 2\.1\. Trong phạm vi \(In Scope\)

|STT|Nhóm chức năng|Chức năng triển khai|Mục đích|
|---|---|---|---|
|1|Danh sách hóa đơn|Tra cứu, lọc, xem tổng tiền, phân trang, cấu hình cột|Tìm nhanh hóa đơn cần xử lý|
|2|Xem \& in|Xem hóa đơn \(HTML/PDF\), cập nhật PDF nhà cung cấp, tra cứu hóa đơn/gán mã tra cứu; In hóa đơn|Kiểm tra tính hợp lệ, đối soát|
|3|XML \& tải|Xem XML; tải XML/PDF đơn lẻ và hàng loạt|Lưu trữ, giải trình thuế|
|4|Phân loại hóa đơn|Gán nhãn; quản lý danh mục nhãn|Phân loại chi phí, lọc/báo cáo quản trị|
|5|Nghiệp vụ kế toán|Gán/hủy ngày kê khai; ẩn/hiện cảnh báo; xem thông tin liên quan \(04/SS, hóa đơn liên quan\)|Đối chiếu, kiểm soát hóa đơn, chốt kỳ kê khai|
|6|Hồ sơ đi kèm|Đính kèm file chứng từ; ghi chú nội bộ|Lưu hồ sơ, trao đổi nội bộ|

### 2\.2\. Ngoài phạm vi \(Out of Scope\)

- Kết nối tài khoản CQT, phiên, đăng nhập CQT, cấu hình luồng/ngày bắt đầu/cấu hình ngày kê khai → **TAXACC**\.

- Thực thi đồng bộ, hàng đợi, ưu tiên, retry, checkpoint, hạn mức, lịch sử và nhật ký đồng bộ, gán ngày kê khai tự động cho hóa đơn mới → **SYNC**\. INVOIC chỉ kiểm tra điều kiện, gọi API, hiển thị\.

- Kết nối hộp thư, bóc tách hóa đơn từ email → **MAILBX**\.

- Logic kiểm tra rủi ro \(trạng thái MST, 1\.500 DN, chữ ký số\) → **RISK**\. INVOIC chỉ hiển thị kết quả\.

- Thông báo sai sót 04/SS → **TBSS**\. INVOIC chỉ liên kết/hiển thị\.

- Bảng kê, tờ khai 01/GTGT, xuất Excel sang phần mềm kế toán, các điểm khởi tạo đồng bộ ở Bảng kê/Tờ khai → **REPORT**\.

## 3\. Thuật ngữ / Từ viết tắt

|Thuật ngữ|Giải thích|
|---|---|
|mSMI|Phần mềm quản lý rủi ro hóa đơn của M\-invoice|
|HĐĐT|Hóa đơn điện tử|
|CQT|Cơ quan thuế|
|MST|Mã số thuế|
|Tài khoản thuế|Tài khoản truy cập cổng hoadondientu\.gdt\.gov\.vn của một MST, được quản lý trong mSMI \(TAXACC\)|
|Hóa đơn mua vào / bán ra|Hóa đơn mà MST đang quản lý là bên mua / bên bán|
|Hóa đơn máy tính tiền \(MTT/SCO\)|Hóa đơn khởi tạo từ máy tính tiền có mã của CQT; quản lý thành luồng riêng|
|Kê khai / Ngày kê khai|Việc chốt hóa đơn vào kỳ tính thuế \(tháng/quý\) để đưa vào bảng kê, tờ khai 01/GTGT|
|`tthai`|Trạng thái nghiệp vụ của hóa đơn: mới, thay thế, điều chỉnh, bị thay thế, bị điều chỉnh, bị hủy|
|`ttxly`|Kết quả xử lý của Tổng cục Thuế đối với hóa đơn; dùng làm điều kiện lọc và nhận diện luồng MTT|
|Nhãn hóa đơn|Nhãn phân loại nội bộ do doanh nghiệp tự định nghĩa|
|Cảnh báo / Hợp lệ|Kết quả kiểm tra tính hợp lệ của hóa đơn do RISK tạo ra|
|Đồng bộ chi tiết|Đồng bộ phần chi tiết dòng hàng hóa từ CQT, do SYNC thực hiện \(thay cho cách gọi "cào chi tiết"\)|
|SYNC|Module điều phối đồng bộ dữ liệu từ CQT|
|Job|Lượt thực thi đồng bộ trên SYNC, có mã tham chiếu, trạng thái, tiến độ|
|Flow|Luồng đồng bộ cụ thể: hóa đơn bán ra, mua vào, bán ra MTT, mua vào MTT|
|Pha|Giai đoạn đồng bộ hóa đơn: danh sách/tiêu đề, chi tiết dòng hàng, XML|
|Chờ phiên|Trạng thái job khi phiên CQT hết hạn, chờ có phiên hợp lệ|
|Vùng dữ liệu nguồn / người dùng|Nguồn: dữ liệu lấy từ CQT do SYNC ghi\. Người dùng: ngày kê khai, ghi chú, nhãn, tệp đính kèm \(gồm PDF NCC\), `hide_status` do INVOIC quản lý|
|PDF NCC|Tệp PDF của nhà cung cấp do người dùng tải lên từ màn xem hóa đơn|
|04/SS|Thông báo hóa đơn điện tử có sai sót \(Mẫu 04/SS\-HĐĐT\), do TBSS quản lý|
|EU|Người dùng cuối \(Admin, Agent, kế toán viên\)|
|TCGP|Tổ chức giải pháp|
|BTH|Bảng tổng hợp|

## 4\. Luồng nghiệp vụ tổng quan

### 4\.1\. Luồng tổng quan

```mermaid
flowchart TD
    A([Bắt đầu]) --> B["Đăng nhập"]
    B --> C["Chọn loại hóa đơn "]
    C --> D["Tìm kiếm, lọc hóa đơn"]
    D --> E["Hiển thị danh sách"]
    E --> F{"Chọn thao tác"}
    F --> G["Xem / In hóa đơn"]
    F --> H["Xem / Tải XML - PDF"]
    F --> I["Gán nhãn / Ghi chú / Đính kèm"]
    F --> J["Kê khai / Ẩn cảnh báo"]
    F --> K["Đồng bộ hóa đơn"]
    G --> E
    H --> E
    I --> E
    J --> E
    K --> E
    E --> L([Kết thúc])
```

### 4\.2\. Luồng xem hóa đơn

```mermaid
flowchart TD
    A([Bắt đầu]) --> B["EU chọn Xem hóa đơn"]
    B --> C{"Đủ dữ liệu chi tiết?"}
    C -->|Không| D["Yêu cầu SYNC bổ sung"]
    D --> E{"Đồng bộ thành công?"}
    E -->|Không| X["Thông báo lỗi"]
    E -->|Có| F["Mở màn hình hóa đơn"]
    C -->|Có| F
    F --> G{"Có PDF phù hợp BR-017?"}
    G -->|Có| H["Hiển thị PDF"]
    G -->|Không| I["Hiển thị HTML"]
    H --> K([Kết thúc])
    I --> K
    X --> K
```

### 4\.3\. Luồng tải XML/PDF

```mermaid
flowchart TD
    A[EU chọn hóa đơn và loại file] --> B{Có hóa đơn thiếu dữ liệu?}
    B -- Không --> H[Cập nhật trạng thái tải]
    B -- Có --> C{Hóa đơn thiếu dữ liệu có phải BTH?}
    C -- Có --> D[Loại BTH khỏi danh sách SYNC]
    C -- Không --> E[Đưa vào danh sách cần SYNC]
    D --> F{Còn hóa đơn cần SYNC?}
    E --> F
    F -- Có --> G[Gửi SYNC bổ sung]
    F -- Không --> H
    G --> H
    H --> I[EU tải hóa đơn sẵn sàng]
    I --> J[Tạo ZIP / Thông báo không có file tải]
```

### 4\.4\. Luồng khởi tạo đồng bộ qua SYNC

```mermaid
flowchart TD
    A([Bắt đầu]) --> B["INVOIC kiểm tra điều kiện"]
    B --> C{"Hợp lệ?"}
    C -->|Không| X["Thông báo lỗi"]
    C -->|Có| D["Gửi yêu cầu SYNC"]
    D --> E{"SYNC tiếp nhận?"}
    E -->|Không| X
    E -->|Có| F["Trả mã job"]
    F --> G["Theo dõi trạng thái job"]
    G --> H{"Kết quả?"}
    H -->|Đang chạy / Chờ thử lại| G
    H -->|Chờ phiên CQT| I["Yêu cầu đăng nhập lại CQT"]
    I --> G
    H -->|Hoàn tất| J["Cập nhật dữ liệu"]
    H -->|Một phần / Thất bại| K["Hiển thị kết quả và lỗi"]
    J --> L([Kết thúc])
    K --> L
    X --> L
```

## 5\. Danh sách Use Case và chức năng \(UC–FR\)

|UC|FR|Tên chức năng|Mô tả ngắn gọn|
|---|---|---|---|
|INVOIC\-UC\-001|INVOIC\-FR\-001|Tra cứu và lọc danh sách hóa đơn|Xem danh sách theo chiều mua vào, bán ra, máy tính tiền, tài khoản thuế; lọc đa tiêu chí, phân trang\.|
|INVOIC\-UC\-002|INVOIC\-FR\-002|Xem chi tiết bản thể hiện hóa đơn|Hiển thị mẫu in, thông tin bán/mua/thanh toán, kết quả kiểm tra, tình trạng MST; tra cứu CQT bằng CAPTCHA; in kết quả kiểm tra; cập nhật PDF NCC\. Hóa đơn thiếu chi tiết thì yêu cầu SYNC đồng bộ bổ sung trước khi mở\.|
|INVOIC\-UC\-003|INVOIC\-FR\-003|Xem XML gốc|Hiển thị cấu trúc XML gốc ở chế độ chỉ đọc; thiếu XML thì yêu cầu SYNC bổ sung\.|
|INVOIC\-UC\-004|INVOIC\-FR\-004|Tải hóa đơn đơn lẻ và hàng loạt|Tải XML hoặc PDF của một hóa đơn\. Tải hàng loạt tối đa 100 hóa đơn thành ZIP; dòng thiếu dữ liệu được đồng bộ bổ sung qua SYNC\.|
|INVOIC\-UC\-005|INVOIC\-FR\-005|Gán nhãn hóa đơn|Gán hoặc gỡ một hoặc nhiều nhãn cho một hoặc nhiều hóa đơn\.|
|INVOIC\-UC\-006|INVOIC\-FR\-006|Gán / Hủy ngày kê khai|Gán/hủy ngày kê khai để đưa hoặc bỏ hóa đơn ra khỏi kỳ kê khai thuế\.|
|INVOIC\-UC\-007|INVOIC\-FR\-007|Quản lý File đính kèm chứng từ|Thêm, xem/tải, sửa, xóa tệp chứng từ đính kèm hóa đơn \(gồm PDF NCC\)\.|
|INVOIC\-UC\-008|INVOIC\-FR\-008|Ghi chú nội bộ|Thêm, sửa, xóa một ghi chú trên hóa đơn\. Tối đa 500 ký tự\.|
|INVOIC\-UC\-009|INVOIC\-FR\-009|In một hoặc nhiều hóa đơn|Xem trước bản in và in\. Tối đa 100 hóa đơn/lần\.|
|INVOIC\-UC\-010|INVOIC\-FR\-010|Quản lý danh mục nhãn|Thêm, sửa, xóa nhãn phục vụ gán nhãn\.|
|INVOIC\-UC\-011|INVOIC\-FR\-011|Ẩn / Hiện cảnh báo|Ẩn cảnh báo một hoặc nhiều hóa đơn \(kết quả hiển thị từ *Cảnh báo* sang *Hợp lệ*\) sau khi người dùng xác minh; hiện lại cảnh báo đã ẩn theo kết quả đánh giá RISK hiện có, không yêu cầu đánh giá lại\.|
|INVOIC\-UC\-012|INVOIC\-FR\-012|Xem thông tin liên quan của hóa đơn|Xem nhanh thông tin 04/SS của hóa đơn và danh sách các hóa đơn liên quan\.|
|INVOIC\-UC\-013|INVOIC\-FR\-013|Đồng bộ hóa đơn ngay<br>|Chọn tài khoản, chiều, loại hóa đơn, khoảng ngày, phạm vi; INVOIC kiểm tra điều kiện rồi gọi SYNC; theo dõi tiến độ và thống kê thiếu\.|

## 6\. Quy tắc nghiệp vụ \(Business Rules\)

|Mã BR|Quy tắc nghiệp vụ|
|---|---|
|INVOIC\-BR\-001|**Khóa định danh hóa đơn:** MST người bán \+ ký hiệu mẫu số \+ ký hiệu hóa đơn \+ số hóa đơn \(chuẩn hóa, bỏ số 0 đầu\)\.|
|INVOIC\-BR\-002|**Phân luồng hóa đơn theo `type`:** INVOIC sử dụng trường `type` do SYNC cung cấp để phân biệt `purchase`, `purchase_sco`, `sold`, `sold_sco` khi hiển thị, lọc và xử lý nghiệp vụ\. INVOIC không tự nhận diện MTT từ Ký hiệu hóa đơn hoặc `ttxly`; việc nhận diện và gán `type` thuộc trách nhiệm SYNC\.|
|INVOIC\-BR\-003|**Phạm vi dữ liệu:** người dùng chỉ thấy hóa đơn của các tài khoản thuế mình được quyền quản lý; nhân viên chỉ thấy tài khoản thuế được admin phân quyền\.|
|INVOIC\-BR\-004|**Điều kiện lọc hợp lệ\.** <br>\(a\) Ngày lập: *từ ngày* không lớn hơn *đến ngày*\. <br>\(b\) Số hóa đơn không quá 8 ký tự\.<br>\(c\) MST người bán/người mua, nếu nhập, phải qua kiểm tra định dạng MST\. <br>\(d\) Điều kiện trống = lấy tất cả\. <br>\(e\) Lọc hợp lệ → làm mới lựa chọn dòng và tổng tiền đã tính trước đó\. <br>\(f\) Lọc Nhãn hóa đơn: "chưa gán nhãn" là điều kiện đặc biệt\. <br>\(g\) Lọc *Kết quả kiểm tra*: hóa đơn đã ẩn cảnh báo được lọc là "Hợp lệ"\. <br>Vi phạm \(a\)–\(c\) thì không truy vấn\.|
|INVOIC\-BR\-005|**Đồng bộ bổ sung theo nhu cầu\.** Khi EU xem, in hoặc tải hóa đơn chưa có `detail_id`/danh sách hàng hóa chi tiết \(hoặc chưa có XML khi tải/xem XML\), INVOIC xác nhận hóa đơn thực sự thiếu, kiểm tra trạng thái kết nối CQT dựa trên cảnh báo sớm của TAXACC, rồi gửi yêu cầu bổ sung tới SYNC kèm bộ khóa theo quy trình tiếp nhận yêu cầu đồng bộ qua SYNC được mô tả tại INVOIC-FR-013\. INVOIC chỉ mở màn hình xem hoặc tài liệu in khi SYNC báo hóa đơn đó thành công\. INVOIC không tự gọi CQT\. Yêu cầu bổ sung chi tiết/XML không bị chặn bởi hạn mức hóa đơn\.|
|INVOIC\-BR\-006|**XML\.** Hóa đơn không mã gửi bảng tổng hợp \(`!nky` và `hthdon = 2`\) không có XML riêng: thao tác **Tải XML** bị chặn kèm thông báo ngay tại INVOIC, không gửi yêu cầu sang SYNC\. XML chỉ đọc\. *Xem XML* và *Tải XML* là hai thao tác khác nhau\. Khi hóa đơn có nhiều nguồn XML, **ưu tiên XML của CQT** cho cả *Xem XML* và *Tải XML*\. Nếu SYNC trả trạng thái "không có tệp" \(CQT không có XML\) thì hiển thị "không có XML", không thử lại\.|
|INVOIC\-BR\-007|**Tải hóa đơn:** mỗi lần tải chỉ một loại tệp \(XML hoặc PDF\)\. Hóa đơn đủ dữ liệu thì tải thẳng; có hóa đơn thiếu dữ liệu thì mở cửa sổ xử lý từng dòng, trong đó dòng thiếu được đồng bộ bằng một yêu cầu bổ sung tới SYNC \(INVOIC\-BR\-005 và INVOIC\-BR\-019\), trạng thái từng dòng lấy từ API SYNC\. Phần tải được là các dòng đủ và các dòng thiếu đã đồng bộ thành công\. Với XML, nhóm BTH bị bỏ qua và không được tính là tải thành công\. Tối đa 100 hóa đơn/lần; tên tệp chuẩn MST\_bán\_MST\_mua\_Ký\_hiệu\_Số\_HĐ; hóa đơn thiếu tệp vẫn nằm trong gói nén phần còn lại và kèm file log `DanhSachHoaDonChuaTaiDuoc.txt`\.|
|INVOIC\-BR\-008|**In hóa đơn\.** In một hóa đơn mở tài liệu ở tab/cửa sổ mới để EU dùng lệnh in của trình duyệt: quyết định bản thể hiện theo thứ tự ưu tiên BR\-016\. Nếu thiếu chi tiết thì gửi yêu cầu bổ sung tới SYNC trước; SYNC báo lỗi hoặc Chờ phiên thì bỏ qua hóa đơn lỗi và thông báo tổng hợp danh sách hóa đơn lỗi\. In tối đa 100 hóa đơn/lần\.|
|INVOIC\-BR\-009|**Kê khai\.** Gán ngày kê khai cho hóa đơn qua hộp thoại cấu hình ngày kê khai, chỉ có hai tiêu chí: **Ngày cấp mã** hoặc **Ngày lập**\. Hóa đơn không có mã CQT không áp dụng tiêu chí **Ngày cấp mã**\. Hủy kê khai cần xác nhận, đưa ngày kê khai về rỗng\. Gán hoặc hủy kê khai không làm thay đổi tờ khai 01/GTGT đã lưu\. Hóa đơn có ngày kê khai rỗng không xuất hiện trong bảng kê/tờ khai lập mới theo ngày kê khai, nhưng vẫn xuất hiện khi lập theo ngày lập hóa đơn\.|
|INVOIC\-BR\-010|**Cảnh báo khi kê khai hóa đơn bị hủy hoặc thay thế:** hệ thống hiện cảnh báo rủi ro loại trừ chi phí và chờ người dùng đang thao tác xác nhận rồi mới gán\.|
|INVOIC\-BR\-011|**Tệp đính kèm:** định dạng PDF, PNG, JPG, DOCX, XLSX; tối đa 5 MB/tệp; tối đa 10 tệp/hóa đơn; chặn tệp thực thi/mã lệnh; lưu trữ mã hóa; chỉ người có quyền mới xem/tải\. Giới hạn này áp dụng chung cho tệp chứng từ và PDF NCC; tệp chứng từ tách bạch với tệp XML/PDF gắn từ email\.|
|INVOIC\-BR\-012|**Ghi chú:** một ghi chú nội bộ trên mỗi hóa đơn; tối đa 500 ký tự; xóa trắng và lưu để gỡ ghi chú\.|
|INVOIC\-BR\-013|**Nhãn\.** Danh mục nhãn dùng chung cho các hóa đơn của tài khoản; một hóa đơn gán được nhiều nhãn; có thể tạo nhãn mới ngay trong hộp thoại gán\. Tên nhãn bắt buộc, không trùng, tối đa 50 ký tự, có màu mặc định\. Gán hàng loạt phải giữ nguyên nhãn cũ và bổ sung nhãn mới\.|
|INVOIC\-BR\-014|**Xóa nhãn:** nếu nhãn đang được dùng, hệ thống cảnh báo và yêu cầu xác nhận; khi xóa sẽ gỡ nhãn khỏi toàn bộ hóa đơn, không ảnh hưởng dữ liệu gốc hóa đơn\. Đổi tên nhãn tự cập nhật trên các hóa đơn đang gắn\.|
|INVOIC\-BR\-015|**PDF nhà cung cấp:** người dùng được tải lên nhiều lần PDF NCC cho một hóa đơn, mỗi lần một tệp, dung lượng tối đa 5 MB; tệp tính vào giới hạn của BR\-011 \(đủ 10 tệp thì không tải thêm\)\. Bản **tải lên mới nhất** được dùng hiển thị \(ưu tiên 1 của BR\-016\)\. Xóa bản mới nhất thì dùng bản tải lên trước đó\. SYNC không tự lấy hay ghi đè PDF NCC\.|
|INVOIC\-BR\-016|**Quyết định bản hiển thị khi xem\.** Chọn nguồn PDF đầu tiên khả dụng theo thứ tự: <br>\(1\) PDF NCC người dùng tải lên – bản mới nhất; <br>\(2\) PDF từ email; <br>\(3\) PDF trong kho lưu trữ hệ thống \(metadata PDF đủ dùng; gồm PDF CQT đã lấy trước đó\); <br>\(4\) PDF khác trong tệp chứng từ; <br>\(5\) Tự tra cứu PDF: chỉ chạy khi \(1\)–\(4\) không có PDF; thực hiện khi có mã tra cứu và MST TCGP thuộc danh sách cố định \(4 MST: `0106026495`, `0101243150`, `0309478306`, `0401486901`\) hoặc link tra cứu thuộc 4 nhóm đã hỗ trợ: <br>- `tracuuhoadon.minvoice.com.vn`, <br>- `meinvoice.vn`, <br>- `racuu.xuathoadon.vn`, <br>- `in-hoadon.com`; \(<br>6\) Không có PDF → hiển thị HTML hóa đơn \(không sinh PDF\)\. Việc tự tra cứu PDF thuộc INVOIC, không thuộc SYNC\.|
|INVOIC\-BR\-017|**Ẩn / Hiện cảnh báo** \(INVOIC sở hữu `hide_status`; kết quả kiểm tra do RISK tạo\)\. <br>\(a\) Ẩn: đặt `hide_status = true`; **không** đổi `tthai`, `ttxly`, không xóa dữ liệu vi phạm; hóa đơn hiển thị *Hợp lệ*\. Chỉ áp dụng cho hóa đơn đang *Cảnh báo* và chưa ẩn\. <br>\(b\) Ẩn nhiều hóa đơn từ danh sách: tối đa 100 hóa đơn/lần, có hộp xác nhận\. Ẩn một hóa đơn từ màn chi tiết: thực hiện ngay, không xác nhận\. <br>\(c\) Hiện: bỏ cờ ẩn chỉ bỏ cờ ẩn và hiển thị lại theo kết quả đánh giá hiện có \(*Cảnh báo* hoặc *Hợp lệ*\)\. Nếu đánh giá lại lỗi: hiển thị kết quả kiểm tra gần nhất, không tự chuyển sang *Hợp lệ*\. <br>\(d\) `hide_status` được giữ nguyên khi SYNC đồng bộ lại; SYNC không ghi trường này\.|
|INVOIC\-BR\-018|**Cấu hình cột hiển thị\.** EU cấu hình tên cột, độ rộng, ẩn/hiện, thứ tự trên mọi bảng danh sách\. FE lưu cấu hình ở trình duyệt \(`localStorage`\), không đồng bộ giữa thiết bị\.|
|INVOIC\-BR\-019|**Khởi tạo đồng bộ qua SYNC** <br>\(a\) INVOIC lấy thông tin tài khoản thuế, trạng thái kết nối CQT, cấu hình luồng đồng bộ và ngày bắt đầu đồng bộ từ TAXACC để hiển thị trên giao diện\.<br>\(b\) Danh sách loại hóa đơn đồng bộ chỉ hiển thị các luồng đang được bật theo cấu hình tại TAXACC\. Luồng bị tắt không được hiển thị để người dùng lựa chọn\.<br>\(c\) Tại màn hình Đồng bộ ngay, INVOIC thực hiện kiểm tra sơ bộ thông tin người dùng nhập, chỉ gửi yêu cầu cho SYNC khi thỏa mãn:<br>- Từ ngày không lớn hơn Đến ngày\.<br>- Từ ngày và Đến ngày không được nằm trong tương lai\.<br>- Từ ngày không được nhỏ hơn ngày bắt đầu đồng bộ đã cấu hình của luồng tương ứng\.<br>- Tài khoản thuế có trạng thái kết nối CQT hợp lệ theo thông tin TAXACC cung cấp\.<br>\(d\) Tham số yêu cầu đồng bộ gồm: module gọi, người yêu cầu, tài khoản thuế, loại hóa đơn, khoảng ngày hoặc tập bộ khóa hóa đơn, phạm vi dữ liệu cần đồng bộ \(Danh sách/Chi tiết/XML\)\.<br>\(e\) Khi chọn nhiều loại hóa đơn, hệ thống gửi yêu cầu riêng cho từng loại\. |
|INVOIC\-BR\-020|**Hiển thị kết quả đồng bộ\.** INVOIC chỉ hiển thị, không tự suy luận\. SYNC trả mã job ngay, INVOIC theo dõi qua API trạng thái\. Yêu cầu trùng job đang chạy/chờ thì hiển thị tiến độ của job hiện có\. Khi kết thúc, hiển thị thống kê hóa đơn thiếu chi tiết, thiếu XML, không tải được\. CQT giới hạn truy cập \(`LIMIT`\) / Chờ thử lại: thông báo hệ thống đang chờ thử lại\.|
|INVOIC\-BR\-021|**Nhận event từ SYNC\.** Sau khi SYNC commit và phát event, INVOIC làm mới dữ liệu đã hiển thị tương ứng\. INVOIC không giữ bản sao dữ liệu nguồn\.|
|INVOIC\-BR\-022<br>|**Quy tắc hiển thị danh mục và màu sắc:** INVOIC hiển thị nội dung và màu theo các danh mục và quy tắc đã quy định RISK: trạng thái hóa đơn theo bảng 8\.1; màu từng nội dung cảnh báo theo bảng 8\.2; kết quả kiểm tra theo bảng 8\.3\.|
|INVOIC\-BR\-023|**Xem thông tin thông báo 04/SS và danh sách hóa đơn liên quan:** Người dùng có thể nhấn Thông tin liên quan để xem nhanh thông báo 04/SS \(bao gồm cả trạng thái **đã bị hủy**\) của hóa đơn hoặc nhấn vào trạng thái hóa đơn **thay thế, điều chỉnh, bị thay thế hoặc bị điều chỉnh** để xem nhanh danh sách hóa đơn liên quan đã được đồng bộ về hệ thống|

## 7\. Tài liệu liên quan

|Tài liệu|Ghi chú|
|---|---|
|HDSD phần mềm quản lý hóa đơn mSMI|Hiện trạng v1 – mục 6 Quản lý hóa đơn|
|BRD/FS\-SYNC v0\.1|Điều phối đồng bộ, job, chunk, checkpoint, hạn mức, API trạng thái, event|
|BRD/FS\-TAXACC|Phiên CQT, cấu hình luồng, ngày bắt đầu, cấu hình ngày kê khai|
|BRD/FS\-TBSS, BRD/FS\-RISK|04/SS liên kết hóa đơn; kết quả kiểm tra và đánh giá lại|

## 8\. Phụ lục

### 8\.1\. Bảng màu trạng thái hóa đơn

|**Mã**|**Trạng thái hóa đơn**|**Màu**|
|---|---|---|
|1|Hóa đơn mới|Xanh lá|
|2|Hóa đơn thay thế|Xanh lam|
|3|Hóa đơn điều chỉnh|Xanh lam|
|4|Hóa đơn đã bị thay thế|Cam|
|5|Hóa đơn đã bị điều chỉnh|Cam|
|6|Hóa đơn đã bị hủy|Đỏ|

### 8\.2\. Bảng màu nội dung cảnh báo

|**Loại vi phạm**|**Màu**|
|---|---|
|Thiếu file XML|Cam|
|Hóa đơn gửi bảng tổng hợp không có XML|Cam|
|Thiếu thông tin kiểm chứng|Cam|
|Tình trạng pháp lý MST bất thường<br>|Theo màu mã tình trạng NNT|
|Ngày lập hóa đơn ngoài thời gian hoạt động của MST|Đỏ|
|MST thuộc danh sách 1\.500 doanh nghiệp rủi ro|Đỏ|
|Lỗi XML|Cam|
|XML bị sửa sau khi ký|Đỏ|
|Chữ ký số hết hiệu lực tại thời điểm ký|Đỏ|
|Tên doanh nghiệp có độ tương đồng từ 70% đến dưới 95%|Cam|
|Tên doanh nghiệp có độ tương đồng dưới 70%|Đỏ|
|Ngày lập lớn hơn ngày ký|Đỏ|
|Ngày lập nhỏ hơn ngày ký|Cam|

### 8\.3\. Bảng màu kết quả kiểm tra

|**Kết quả**|**Màu**|
|---|---|
|Hợp lệ|Xanh lá|
|Cảnh báo|Cam|



