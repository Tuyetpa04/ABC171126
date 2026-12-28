# BRD – MTAX

# BRD – MTAX \(Thuế điện tử \& Dịch vụ công\) – mSMI 2\.0

||Tên và chức vụ|Ngày|
|---|---|---|
|Tạo bởi|BA|02/12/2026|
|Xét duyệt bởi|||

|Ngày|M/S/X|Nội dung sửa đổi|Người sửa|Phiên bản|
|---|---|---|---|---|
|02/12/2026|M|Tạo mới BRD|BA|v0\.1|

## 1\. Bối cảnh \& căn cứ

### 1\.1\. Căn cứ pháp lý

- **Luật Quản lý thuế số 108/2025/QH15** do Quốc hội ban hành ngày 10/12/2025 \(có hiệu lực thi hành từ ngày 01/07/2026, thay thế Luật Quản lý thuế số 38/2019/QH14 và Luật số 56/2024/QH15\)\.

- **Luật Giao dịch điện tử số 20/2023/QH15** do Quốc hội ban hành ngày 22/06/2023 \(quy định về thông điệp dữ liệu, chữ ký điện tử và giá trị pháp lý của chứng từ điện tử\)\.

- **Nghị định số 252/2026/NĐ\-CP** của Chính phủ quy định chi tiết một số điều và biện pháp để tổ chức, hướng dẫn thi hành Luật Quản lý thuế số 108/2025/QH15 \(có hiệu lực từ ngày 01/07/2026, thay thế Nghị định 126/2020/NĐ\-CP\)\.

- **Nghị định số 254/2026/NĐ\-CP** ngày 30/06/2026 của Chính phủ quy định chi tiết một số điều và biện pháp thi hành Luật Quản lý thuế số 108/2025/QH15 về hóa đơn điện tử, chứng từ điện tử \(có hiệu lực từ ngày 01/07/2026\)\.

- **Thông tư số 89/2026/TT\-BTC** ngày 30/06/2026 của Bộ Tài chính quy định chi tiết một số điều của Luật Quản lý thuế và Nghị định số 252/2026/NĐ\-CP \(có hiệu lực từ ngày 01/07/2026; Chương II quy định chi tiết về giao dịch điện tử trong lĩnh vực thuế, thay thế Thông tư 19/2021/TT\-BTC và Thông tư 80/2021/TT\-BTC\)\.

### 1\.2\. Bối cảnh \& giá trị mang lại

|Yếu tố|Nội dung chi tiết|
|---|---|
|Bối cảnh|MTAX thu thập dữ liệu từ Cổng Thuế điện tử \(eTax\) và Cổng Dịch vụ công \(DVC\) gồm hai nhóm: **tờ khai thuế** \(kèm thông báo CQT, XML\) và **giấy nộp tiền \(GNT\)** \(kèm XML\)\.|
|Nhu cầu doanh nghiệp|1\. Kết nối tài khoản thuế điện tử, không tra cứu thủ công trên cổng\. <br>2\. Chủ động đồng bộ theo khoảng thời gian, xem trạng thái thống nhất giữa eTax và DVC\. <br>3\. Theo dõi GNT để đối soát\. <br>4\. Xem thông báo CQT gắn với từng tờ khai\. <br>5\. Tải XML gốc \(đơn lẻ, hàng loạt\) và xuất Excel\. <br>6\. Đại lý/kế toán dịch vụ theo dõi nhiều MST\. |
|Giá trị|1\. Giảm bỏ sót tờ khai không được chấp nhận\. <br>2\. Dữ liệu tập trung, trạng thái thống nhất nhưng vẫn truy vết được trạng thái gốc\. <br>3\. Sự cố phía cổng thuế không ảnh hưởng luồng hóa đơn\. |

## 2\. Phạm vi

### 2\.1\. Trong phạm vi

|UC|FR|Chức năng|Phạm vi chính|
|---|---|---|---|
|MTAX\-UC\-001|MTAX\-FR\-001|Kết nối \& quản lý tài khoản thuế điện tử|Thêm/sửa, kiểm tra kết nối, đăng xuất/đăng nhập lại, bật/tắt đồng bộ tờ khai \& GNT, ngày bắt đầu đồng bộ; áp dụng cho cả hai nguồn ETAX và DVC|
|MTAX\-UC\-002|MTAX\-FR\-002|Đồng bộ \& tra cứu tờ khai|Scheduler \+ thủ công; hai tab DVC/ETAX; xem chi tiết\.|
|MTAX\-UC\-003|MTAX\-FR\-003|Đồng bộ \& tra cứu GNT|Scheduler \+ thủ công; tra cứu; xem chi tiết\.|
|MTAX\-UC\-004|MTAX\-FR\-004|Đồng bộ \& tra cứu thông báo thuế|Lưu thông liên kết với tờ khai, tra cứu, xem nội dung|
|MTAX\-UC\-005|MTAX\-FR\-005|Đồng bộ \& quản lý danh mục tờ khai đăng ký|Đồng bộ danh mục, xem danh sách, làm dữ liệu cho bộ lọc|
|MTAX\-UC\-006|MTAX\-FR\-006|Tải XML \& xuất báo cáo Excel|Tải XML gốc \(đơn lẻ/ZIP\) cho tờ khai, GNT, thông báo; xuất Excel tờ khai, GNT|

### 2\.2\. Ngoài phạm vi

- Lập, ký, gửi tờ khai tới CQT; thanh toán/khởi tạo giao dịch nộp thuế\.

- Tự động lập tờ khai 01/GTGT từ hóa đơn \(module REPORT\); chứng từ TNCN; hóa đơn điện tử; hộp thư \(MAILBX\)\.

- Tải PDF trong MTAX; xóa tài khoản thuế điện tử\.

- Màn hình lịch sử đồng bộ cho người dùng\.

- Thay đổi nghiệp vụ/dữ liệu của hệ thống ngoài \(eTax, DVC, CQT, ngân hàng, KBNN\)\.

## 3\. Tác nhân \& thuật ngữ

|Tác nhân|Vai trò|
|---|---|
|Kế toán viên / Đại lý|Kết nối tài khoản, đồng bộ thủ công, tra cứu, tải XML, xuất Excel \(EU\)|
|Kế toán trưởng|Tra cứu, kiểm soát, đối soát dữ liệu thuế|
|Quản trị viên|Cấu hình/vận hành Scheduler theo phân quyền|
|Scheduler/Worker|Tác nhân hệ thống đồng bộ tự động|
|Cổng ETAX, Cổng DVC|Hệ thống ngoài cung cấp dữ liệu|

|Thuật ngữ|Giải thích|
|---|---|
|ETAX / DVC|Cổng Thuế điện tử \(thuedientu\.gdt\.gov\.vn\) / Cổng Dịch vụ công|
|CQT, NNT, GNT|Cơ quan thuế, Người nộp thuế, Giấy nộp tiền NSNN|
|Mã giao dịch \(transactionCode\)|Mã do cổng cấp cho hồ sơ; khóa liên kết tờ khai – thông báo|
|Trạng thái gốc|Trạng thái/thông báo nguyên văn do cổng trả về|
|Trạng thái chuẩn hóa|1 trong 4: Chờ tiếp nhận, Đã tiếp nhận, Đã chấp nhận, Không chấp nhận \(chỉ áp dụng tờ khai DVC\)|
|Đồng bộ thủ công / Scheduler|Do người dùng khởi tạo / do hệ thống tự chạy theo lịch|

## 4\. Luồng nghiệp vụ tổng quan

```mermaid

flowchart TD
    A([Bắt đầu]) --> B["Người dùng truy cập module MTAX"]
    B --> C["Quản lý tài khoản Thuế điện tử"]
    C --> D["Thêm / cập nhật thông tin tài khoản"]
    D --> E["Xác thực và kiểm tra kết nối"]
    E --> F{"Kết nối thành công?"}

    F -- "Không" --> G["Thông báo lỗi xác thực"]
    G --> D

    F -- "Có" --> H["Lưu thông tin tài khoản<br/>và duy trì phiên MTAX độc lập"]
    H --> I["Truy cập chức năng dữ liệu thuế"]

    I --> J["Chọn nguồn dữ liệu<br/>ETAX hoặc DVC"]
    J --> K{"Chọn nhóm nghiệp vụ"}

    K --> L["Tờ khai thuế - Declaration"]
    K --> M["Giấy nộp tiền - Payment"]
    K --> N["Danh mục tờ khai đăng ký - Category"]

    L --> O["Thiết lập điều kiện đồng bộ / tra cứu"]
    M --> P["Thiết lập điều kiện đồng bộ / tra cứu"]
    N --> Q["Đồng bộ danh mục"]

    O --> R["Gửi yêu cầu đồng bộ"]
    P --> R
    Q --> R

    R --> S["Dịch vụ MTAX xử lý yêu cầu<br/>và lấy dữ liệu từ cổng nguồn"]
    S --> T["Tiếp nhận, lưu trữ và cập nhật dữ liệu"]
    T --> U{"Loại dữ liệu"}

    U --> V["Lưu thông tin tờ khai"]
    U --> W["Lưu thông tin giấy nộp tiền"]
    U --> X["Lưu danh mục tờ khai đăng ký"]

    V --> Y["Lưu mã/trạng thái nguồn<br/>và hiển thị theo mapping được xác nhận"]
    W --> Z["Hiển thị thông tin chứng từ<br/>và trạng thái nguồn"]
    X --> AA["Cung cấp danh mục cho bộ lọc"]

    Y --> AB["Tra cứu danh sách tờ khai"]
    Z --> AC["Tra cứu danh sách giấy nộp tiền"]
    AA --> AB

    AB --> AD["Chọn tờ khai / mã giao dịch"]
    AD --> AE["Truy vấn thông báo theo transactionCode"]
    AE --> AF["Hiển thị thông báo liên quan<br/>nếu có dữ liệu"]

    AB --> AG["Xem chi tiết / tải XML tờ khai"]
    AB --> AH["Xuất Excel danh sách tờ khai"]
    AC --> AI["Xem chi tiết / tải XML chứng từ"]
    AC --> AJ["Xuất Excel danh sách giấy nộp tiền"]
    AF --> AK["Xem / tải XML thông báo"]

    AG --> AL([Kết thúc])
    AH --> AL
    AI --> AL
    AJ --> AL
    AK --> AL


```

## 5\. Danh sách UC – FR

|UC|FR|Tên|Mô tả|Ưu tiên|
|---|---|---|---|---|
|MTAX\-UC\-001|MTAX\-FR\-001|Kết nối \& quản lý tài khoản thuế điện tử|Khai báo, kiểm tra kết nối, quản lý trạng thái phiên và cấu hình đồng bộ cho 2 nguồn|Must|
|MTAX\-UC\-002|MTAX\-FR\-002|Đồng bộ \& tra cứu tờ khai|Đồng bộ tự động/thủ công; tra cứu theo tab DVC/ETAX|Must|
|MTAX\-UC\-003|MTAX\-FR\-003|Đồng bộ \& tra cứu GNT|Đồng bộ tự động/thủ công; tra cứu GNT|Must|
|MTAX\-UC\-004|MTAX\-FR\-004|Đồng bộ \& tra cứu thông báo thuế|Đồng bộ, lưu, liên kết, tra cứu thông báo|Must|
|MTAX\-UC\-005|MTAX\-FR\-005|Đồng bộ \& quản lý danh mục tờ khai đăng ký|Đồng bộ danh mục; hỗ trợ bộ lọc|Should|
|MTAX\-UC\-006|MTAX\-FR\-006|Tải XML \& xuất báo cáo Excel|Tải XML gốc; xuất Excel danh sách|Must|

## 6\. Quy tắc nghiệp vụ \(Business Rules\)

|Mã|Quy tắc|
|---|---|
|MTAX\-BR\-001|Hỗ trợ hai nguồn: **ETAX** và **DVC**\. Mỗi bản ghi dữ liệu thuế được gắn nguồn\. Tài khoản thuế điện tử độc lập với tài khoản hóa đơn điện tử: không dùng chung phiên/token; sự cố, hết phiên, nghẽn phía cổng thuế không được ảnh hưởng đồng bộ hóa đơn\.|
|MTAX\-BR\-002|Một MST có thể khai báo tài khoản ETAX và tài khoản DVC riêng\. Khóa duy nhất = **MST \+ Nguồn \+ Username**; trùng khóa thì không cho lưu\. Username ETAX bắt buộc có hậu tố `-QL`; username DVC không bắt buộc\. Khi tạo mới ETAX, hệ thống tra tên đơn vị theo MST để điền Tên; tra cứu lỗi không chặn việc lưu\.|
|MTAX\-BR\-003|Mật khẩu cổng thuế lưu dạng mã hóa, không hiển thị lại\. BE kiểm tra quyền theo tài khoản/MST của người dùng ở mọi chức năng; ẩn menu không thay thế kiểm tra quyền\.|
|MTAX\-BR\-004|Khi lưu, hệ thống **kiểm tra kết nối với cổng** \(CAPTCHA xử lý tự động\); chỉ khi kết nối thành công mới lưu tài khoản và phiên\. Khi phiên hết hạn hoặc refresh phiên thất bại, hệ thống thông báo người dùng kiểm tra và đăng nhập lại\. Đăng xuất tài khoản thuế điện tử không đăng xuất mSMI; tài khoản đã đăng xuất không được dùng để đồng bộ \(cả thủ công lẫn Scheduler\)\.|
|MTAX\-BR\-005|Tờ khai và GNT có **cờ bật/tắt và ngày bắt đầu đồng bộ riêng**\. Ngày bắt đầu bắt buộc, mặc định ngày hiện tại, không lớn hơn ngày hiện tại\. Ngày bắt đầu là mốc sớm nhất Scheduler được lấy dữ liệu, **không giới hạn** đồng bộ thủ công\. Thông báo và danh mục đồng bộ theo cờ Tờ khai và theo tài khoản đang hoạt động\.|
|MTAX\-BR\-006|Có hai cách kích hoạt: **Scheduler** \(cả 4 nhóm dữ liệu\) và **thủ công** do người dùng khởi tạo \(tờ khai, GNT, danh mục; thông báo theo mã giao dịch khi xem hồ sơ\)\. Chỉ đồng bộ loại dữ liệu đã bật trong cấu hình tài khoản\.|
|MTAX\-BR\-007|Đồng bộ thủ công tờ khai/GNT: bắt buộc chọn đơn vị, từ ngày, đến ngày; từ ngày ≤ đến ngày; **khoảng không quá 365 ngày mỗi lần** \(giới hạn mỗi lần, không phải thời hạn lưu trữ\)\. Đơn vị chỉ gồm tài khoản người dùng có quyền\.|
|MTAX\-BR\-008|Đồng bộ chạy bất đồng bộ: gửi yêu cầu thành công ≠ hoàn tất\. Hiển thị trạng thái đang xử lý, kết quả, thông tin lỗi, số lượng thành công/thất bại\. Đóng giao diện không hủy tác vụ\. **Không chạy đồng thời hai tác vụ cùng loại trên cùng tài khoản** \(giữa thủ công với thủ công và với Scheduler\)\. Thủ công tờ khai/GNT dừng chờ ở FE sau tối đa 15 lần kiểm tra, cách 5 giây; tác vụ vẫn tiếp tục ở BE\.|
|MTAX\-BR\-009|Scheduler kế thừa cơ chế TAXACC: tổ chức/kích hoạt Job, kiểm tra điều kiện chọn đối tượng, điều phối qua hàng đợi \(hàng đợi MTAX riêng, không dùng chung với hóa đơn\), chống trùng, xử lý lỗi theo loại, ghi lịch sử\. Không mặc định kế thừa đặc thù hóa đơn \(luồng, pha, chia khoảng ngày, tham số\)\. |
|MTAX\-BR\-010|BE ghi lịch sử mỗi lần đồng bộ \(thủ công và Scheduler\); không có màn hình lịch sử cho người dùng\.|
|MTAX\-BR\-011|Tra cứu tờ khai chia hai tab theo nguồn \(DVC, ETAX\); bộ lọc và cột riêng từng tab, không gộp bộ trường\.|
|MTAX\-BR\-012|Thông báo được lưu khi có liên kết tờ khai tương ứng\. Một tờ khai có thể có nhiều thông báo bước 1, bước 2 hoặc thông báo cập nhật\. Không liên kết thông báo với GNT\.|
|MTAX\-BR\-013|Thứ tự đối chiếu thông báo ↔ tờ khai: <br>\(1\) ưu tiên `ho_so_id`/`ma_giao_dich`; <br>\(2\) nếu không có, tổ hợp \{MST, loại tờ khai, kỳ tính thuế, lần nộp\}\. |
|MTAX\-BR\-014|Thông báo bước 2 là căn cứ cập nhật trạng thái cuối của tờ khai\. Khi thông báo chưa sẵn sàng, hệ thống thử lại tối đa 5 lần, cách nhau 5 giây\. Thứ tự áp dụng khi có nhiều thông báo bước 2: lấy kết quả thông báo bước 2 mới nhất\.|
|MTAX\-BR\-015|Danh mục đăng ký là master data cho bộ lọc \(loại tờ khai, thủ tục hành chính\) của tờ khai\. FE yêu cầu danh mục sẵn sàng trước khi đồng bộ tờ khai; chưa sẵn sàng hoặc mất kết nối thì dừng và báo lỗi\.|
|MTAX\-BR\-016|XML tải về là tệp gốc đã lưu, **không chỉnh sửa**; tên tệp theo quy tắc hiện hành do hệ thống/cổng trả\. Tải nhiều tệp đóng gói ZIP\. Hồ sơ không tải được XML bị loại khỏi danh sách tải và thông báo số bị bỏ qua; không còn hồ sơ hợp lệ thì không tạo tệp\. Không gửi thêm yêu cầu tải cùng mã giao dịch khi lần trước chưa hoàn tất\. Đối tượng tải: tờ khai \(đơn/hàng loạt\), GNT \(đơn/hàng loạt\), thông báo \(đơn lẻ\)\.|
|MTAX\-BR\-017|Excel xuất theo **danh sách và điều kiện tra cứu hiện tại**, tối đa **10\.000 dòng**, cột theo cột đang hiển thị của danh sách\. Áp dụng cho Tờ khai và GNT\.|

## Phụ lục A\. Ánh xạ trạng thái tờ khai DVC → trạng thái chuẩn hóa

|Trạng thái chuẩn hóa|Ý nghĩa vận hành chuẩn|Trạng thái/thông báo gốc eTax|Trạng thái/luồng gốc DVC|
|---|---|---|---|
|1 – Chờ tiếp nhận<br>|Đã ký số và gửi đi, đang chờ phản hồi xác nhận đầu tiên từ hệ thống tiếp nhận|Đã gửi; Đang gửi Cơ quan Thuế; Chờ xác nhận tiếp nhận|Chờ tiếp nhận; Đã nộp trực tuyến \(chưa có biên nhận tiếp nhận\)|
|2 – Đã tiếp nhận|Hệ thống đã tiếp nhận hồ sơ; chờ thẩm định nội dung hoặc xử lý nghiệp vụ/phí|Cơ quan Thuế tiếp nhận hồ sơ \(TB 01\-1/TB\-TĐT\); Đang xử lý/Đang thẩm định|Đã tiếp nhận \(đã có mã biên nhận\); Đang xử lý; Chờ thanh toán phí, lệ phí|
|3 – Đã chấp nhận|Hồ sơ được chấp thuận về nghiệp vụ hoặc hoàn tất giải quyết/trả kết quả|Cơ quan Thuế chấp nhận hồ sơ \(TB 01\-2/TB\-TĐT\); Chấp nhận giải quyết|Đã xử lý xong; Chờ trả kết quả; Đã trả kết quả/Hoàn thành|
|4 – Không chấp nhận|Hồ sơ lỗi, bị từ chối hoặc yêu cầu bổ sung/giải trình trước khi đi tiếp|Cơ quan Thuế không chấp nhận; Từ chối giải quyết; Yêu cầu giải trình, bổ sung thông tin|Từ chối tiếp nhận; Từ chối giải quyết; Yêu cầu bổ sung/Hoàn thiện hồ sơ|

