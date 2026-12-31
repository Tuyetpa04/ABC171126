# BRD\_REPORT

# BRD \- REPORT

# BUSINESS REQUIREMENT DOCUMENT \(BRD\)

**Module REPORT – Báo cáo Thuế, Tờ khai 01/GTGT \& Kết xuất Kế toán \(mSMI v2\.0\)**

|XEM XÉT VÀ PHÊ DUYỆT|Tên và chức vụ|Ngày|
|---|---|---|
|Tạo bởi|BA|01/12/2026|
|Xét duyệt bởi|||

|Ngày|M/S/X|Nội dung sửa đổi|Người sửa đổi|Phiên bản|
|---|---|---|---|---|
|01/12/2026|M|Tạo mới BRD module REPORT|BA|V0\.1 \(Draft\)|

# 1\. Căn cứ pháp lý \& Bối cảnh kinh doanh

## 1\.1\. Căn cứ pháp lý

- **Thông tư 80/2021/TT\-BTC** – căn cứ mẫu 01/GTGT cũ, tiếp tục được sử dụng cho các kỳ tính thuế đến hết tháng 10/2026 và các quý trước quý IV/2026 theo phạm vi áp dụng của module REPORT\.

- **Thông tư 89/2026/TT\-BTC** – căn cứ mẫu 01/GTGT mới và các phụ lục tương ứng, áp dụng trong module REPORT từ kỳ tháng 11/2026 và kỳ quý IV/2026 trở đi\.

- **Nghị quyết 43/2022/QH15** – chính sách giảm thuế GTGT; cơ sở của phụ lục giảm thuế đính kèm tờ khai \(nguồn: tài liệu xác nhận REPORT\)\.

- **Định dạng thông điệp dữ liệu kê khai thuế điện tử / cấu trúc XML HTKK của Tổng cục Thuế** – cơ sở xuất tệp XML tờ khai\.

## 1\.2\. Bối cảnh \& giá trị mang lại

|Yếu tố|Nội dung chi tiết|
|---|---|
|**Bối cảnh**|Module REPORT là nơi hội tụ dữ liệu hóa đơn \(INVOIC\), kết quả kiểm tra \(RISK\) và thông tin tài khoản/bản quyền để tạo ra báo cáo, tờ khai và tệp kết xuất phục vụ kế toán\.|
|**Nhu cầu doanh nghiệp**|1\. Tra cứu nhanh bảng kê hóa đơn mua vào/bán ra theo kỳ và bộ lọc, xuất Excel\.<br>2\. Lập tờ khai 01/GTGT tự động từ dữ liệu hóa đơn, cho phép chỉnh sửa và xuất XML\.<br>3\. Kết xuất bảng kê theo mẫu nhập của phần mềm kế toán \(PMKT\) mà không phải gõ lại\.<br>4\. Theo dõi hóa đơn mua vào bị thay thế/điều chỉnh để chủ động xử lý kê khai\.<br>5\. Theo dõi xu hướng hóa đơn, tình trạng doanh nghiệp đối tác và mức sử dụng bản quyền/dung lượng\.|
|**Giá trị**|Giảm thời gian lập báo cáo/tờ khai; tăng độ chính xác nhờ dữ liệu tự động; hỗ trợ đại lý thuế quản lý nhiều MST; nhìn thấy sớm rủi ro đối tác\.|

## 1\.3\. Nguồn tài liệu sử dụng và mức tin cậy

|Nguồn|Vai trò|
|---|---|
|HDSD mSMI v1 \(mục 9\)|Nguồn hiện trạng v1|
|Bộ AS\-IS FE \(luồng REPORT\-01…07, quy tắc R\-RPT, phụ thuộc BE\)|Hiện trạng thực tế của source FE v1|
|DOC\-v2\.0 \(DOC\-04/05/06/07 REPORT\)|Tài liệu định hướng của dev|

# 2\. Phạm vi

## 2\.1\. Mục tiêu

Module **REPORT \(Báo cáo\)** được xây dựng nhằm cung cấp các chức năng tổng hợp, thống kê và lập báo cáo dữ liệu hóa đơn, phục vụ công tác quản lý, theo dõi tình hình sử dụng hóa đơn và hỗ trợ doanh nghiệp thực hiện các nghiệp vụ kế toán, kê khai thuế\.

## 2\.2\. Trong phạm vi \(In Scope\)

|STT|UC|Tên chức năng|Phạm vi chính|
|---|---|---|---|
|1|REPORT\-UC\-001|Tra cứu và kết xuất bảng kê hóa đơn mua vào/bán ra|Hai màn hình riêng \(mua vào, bán ra\), đặc tả chung một UC; bao gồm hóa đơn MTT|
|2|REPORT\-UC\-002|Quản lý tờ khai thuế 01/GTGT<br>|1 tài khoản thuế – 1 hồ sơ kê khai – N tờ khai; lập, sửa, lưu, tải XML, xóa|
|3|REPORT\-UC\-003|Bảng kê nhận vào phần mềm kế toán|Lọc, chọn cấu hình, kết xuất Excel; quản lý cấu hình; bao gồm MTT|
|4|REPORT\-UC\-004|Hóa đơn mua vào bị thay thế/điều chỉnh gần đây|Tra cứu theo ngày lập hóa đơn gốc, xuất Excel|
|5|REPORT\-UC\-005|Biểu đồ hóa đơn mua – bán|Biểu đồ đường số lượng hóa đơn theo ngày lập|
|6|REPORT\-UC\-006|Báo cáo tình trạng doanh nghiệp|Hiển thị kết quả kiểm tra do RISK cung cấp|
|7|REPORT\-UC\-007|Báo cáo tình hình sử dụng|Hóa đơn đã đồng bộ so với bản quyền; dung lượng file đính kèm \(cấp 100 MB\)|

## 2\.3\. Ngoài phạm vi \(Out of Scope\)

- Gửi/nộp trực tiếp tờ khai lên cơ quan thuế \(mSMI chỉ xuất XML để nộp bằng phần mềm kế toán/phương thức ngoài mSMI\)\.

- Nghiệp vụ kiểm tra, phân loại và lưu tình trạng doanh nghiệp \(thuộc **RISK**\); REPORT chỉ hiển thị\.

- Đồng bộ, lưu trữ, gán nhãn, gán kỳ kê khai hóa đơn \(thuộc **INVOIC**\)\.

- Tờ khai/giấy nộp tiền được đồng bộ từ eTax/DVC \(thuộc **MTAX**\)\.

# 3\. Tác nhân

|Tác nhân|Vai trò với REPORT|
|---|---|
|Kế toán viên|Thực hiện hàng ngày: tra cứu bảng kê, lập tờ khai, kết xuất PMKT, xem báo cáo|
|Đại lý / Kế toán dịch vụ|Làm việc trên nhiều tài khoản thuế \(MST\) của khách hàng|
|Quản trị viên \(Admin\)|Quản lý cấu hình mẫu hệ thống \(do M\-Invoice cung cấp\)|
|Hệ thống RISK / INVOIC / TAXACC|Cung cấp dữ liệu nguồn cho REPORT|

# 4\. Thuật ngữ / Từ viết tắt

|Thuật ngữ|Giải thích|
|---|---|
|HĐ MTT|Hóa đơn khởi tạo từ máy tính tiền|
|PMKT|Phần mềm kế toán \(MISA, FAST, Bravo…\)|
|Tài khoản thuế|Tài khoản kết nối cổng HĐĐT của CQT, định danh theo MST|
|Hồ sơ kê khai|Thông tin đơn vị/cơ quan thuế/đại lý thuế dùng chung cho các tờ khai của một tài khoản thuế|
|Ngày kê khai|Ngày/kỳ kê khai đã gán cho hóa đơn tại INVOIC|
|KCT|Không chịu thuế|
|KKKNT|Không kê khai, tính nộp thuế GTGT|
|HTKK|Phần mềm Hỗ trợ kê khai của Tổng cục Thuế|
|CQT|Cơ quan thuế|
|RISK / INVOIC / TAXACC|Các module khác của mSMI v2 \(Kiểm soát rủi ro / Quản lý hóa đơn / Kết nối CQT\)|

# 5\. Luồng nghiệp vụ tổng quan

1. **Nguồn dữ liệu:** TAXACC/MAILBX đồng bộ hóa đơn → INVOIC lưu, gán nhãn, gán ngày kê khai → RISK kiểm tra, gán trạng thái Hợp lệ/Cảnh báo và tình trạng doanh nghiệp\.

2. **REPORT tiêu thụ dữ liệu** theo tài khoản thuế đang chọn:

    - Tra cứu/xuất bảng kê mua vào, bán ra \(UC\-001\) và hóa đơn mua vào bị thay thế/điều chỉnh \(UC\-004\)\.

    - Kết xuất theo mẫu PMKT \(UC\-003\)\.

    - Lập tờ khai 01/GTGT từ hóa đơn theo kỳ → chỉnh sửa → lưu → tải XML → nộp ngoài mSMI \(UC\-002\)\.

    - Theo dõi: biểu đồ \(UC\-005\), tình trạng doanh nghiệp \(UC\-006\), tình hình sử dụng \(UC\-007\)\.

3. **Điểm chung của các màn hình tra cứu:** chọn tài khoản thuế → chọn kỳ \(tự điền Từ/Đến ngày\) → lọc → Nhận → xem danh sách → Export Excel\.

```mermaid

flowchart TD
    A([Bắt đầu]) --> B[Người dùng truy cập module REPORT]
    
    B --> D{Chọn chức năng báo cáo}

    D --> UC1[UC-001: Tra cứu bảng kê mua vào/bán ra]
    D --> UC2[UC-002: Quản lý tờ khai thuế 01/GTGT]
    D --> UC3[UC-003: Bảng kê nhận vào PMKT]
    D --> UC4[UC-004: Hóa đơn mua vào bị thay thế/điều chỉnh]
    D --> UC5[UC-005: Biểu đồ hóa đơn mua - bán]
    D --> UC6[UC-006: Báo cáo tình trạng doanh nghiệp]
    D --> UC7[UC-007: Báo cáo tình hình sử dụng]

    UC1 --> F1[Lọc theo kỳ, khoảng ngày và điều kiện]
    F1 --> F2[Hiển thị danh sách hóa đơn]
    F2 --> F3[Xuất Excel]

    UC2 --> G1[Quản lý hồ sơ kê khai]
    G1 --> G2[Lập tờ khai theo kỳ]

    G2 --> G4[Kiểm tra và chỉnh sửa tờ khai]
    G4 --> G5[Lưu tờ khai]
    G5 --> G6[Tải tệp XML]

    UC3 --> H1[Lọc hóa đơn theo điều kiện]
    H1 --> H2[Chọn cấu hình bảng kê PMKT]
    H2 --> H3[Kết xuất Excel theo cấu hình]

    UC4 --> I1[Tra cứu hóa đơn mua vào]
    I1 --> I2[Lọc theo ngày lập hóa đơn gốc]
    I2 --> I3[Hiển thị hóa đơn bị thay thế/điều chỉnh]
    I3 --> I4[Xuất Excel]

    UC5 --> J1[Lấy dữ liệu hóa đơn mua vào/bán ra]
    J1 --> J2[Thống kê số lượng hóa đơn theo ngày lập]
    J2 --> J3[Hiển thị biểu đồ]

    UC6 --> K1[Lấy kết quả kiểm tra từ RISK]
    K1 --> K2[Hiển thị báo cáo tổng hợp tình trạng doanh nghiệp]
    K2 --> K3[Hiển thị danh sách chi tiết]
    K3 --> K4[Xem hóa đơn liên quan đến doanh nghiệp cảnh báo]

    UC7 --> L1[Lấy thông tin hóa đơn đã đồng bộ và bản quyền]
    L1 --> L2[Thống kê tỷ lệ sử dụng hóa đơn]
    L2 --> L3[Lấy dung lượng tệp đính kèm đã sử dụng]
    L3 --> L4[Hiển thị báo cáo tình hình sử dụng]

    F3 --> Z([Kết thúc])
    G6 --> Z
    H3 --> Z
    I4 --> Z
    J3 --> Z
    K4 --> Z
    L4 --> Z
```

# 6\. Danh sách phân rã chức năng

|UC|Mã FR|Tên chức năng|Mô tả ngắn|Ưu tiên|Ghi chú|
|---|---|---|---|---|---|
|REPORT\-UC\-001|REPORT\-FR\-001|Tra cứu bảng kê mua vào/bán ra|Lọc theo tài khoản thuế, kỳ/khoảng ngày và điều kiện; hiển thị danh sách và thông tin quản lý|Must|Gồm HĐ MTT|
|REPORT\-UC\-001|REPORT\-FR\-002|Xuất Excel bảng kê|Xuất theo cột đang hiển thị và điều kiện lọc hiện tại|Must|Tối đa 10\.000 dòng/file \(BR\-004\)|
|REPORT\-UC\-002|REPORT\-FR\-003|Quản lý hồ sơ kê khai|Tạo/cập nhật hồ sơ kê khai, tự điền thông tin từ tài khoản thuế|Must|1 tài khoản – 1 hồ sơ|
|REPORT\-UC\-002|REPORT\-FR\-004|Lập tờ khai 01/GTGT|Chọn kỳ tháng/quý và năm; hệ thống tự xác định mẫu theo kỳ; chọn căn cứ ngày và phụ lục thuộc mẫu tương ứng; tự tổng hợp chỉ tiêu|Must|Không cho chọn mẫu; không kiểm tra trùng kỳ; một kỳ có thể có nhiều tờ khai|
|REPORT\-UC\-002|REPORT\-FR\-005|Chỉnh sửa, tính lại chỉ tiêu và cảnh báo sai lệch|Sửa chỉ tiêu, tính lại chỉ tiêu phụ thuộc; chỉ cảnh báo đối chiếu tại \[27\] và \[28\]|Must|Không truy vết danh sách hóa đơn; cảnh báo không chặn lưu/xuất XML|
|REPORT\-UC\-002|REPORT\-FR\-006|Lưu tờ khai và tải XML|Lưu tờ khai; tải XML từ danh sách hoặc từ màn hình tờ khai|Must|Không gửi CQT; không có trạng thái, không khóa kỳ|
|REPORT\-UC\-002|REPORT\-FR\-007|Xóa tờ khai|Xóa có xác nhận|Must|Không ảnh hưởng tờ khai kỳ khác|
|REPORT\-UC\-003|REPORT\-FR\-008|Kết xuất bảng kê PMKT|Lọc, chọn cấu hình, tạo Excel theo cấu trúc cấu hình|Must|Gồm HĐ MTT|
|REPORT\-UC\-003|REPORT\-FR\-009|Quản lý cấu hình bảng kê|Thêm, sửa, sao chép, xóa, sắp xếp; chọn trường, đặt tên cột|Should|Phân quyền theo nguồn cấu hình|
|REPORT\-UC\-004|REPORT\-FR\-010|Hóa đơn mua vào bị thay thế/điều chỉnh|Tra cứu theo ngày lập hóa đơn gốc; xuất Excel|Should|Chỉ thông tin hóa đơn gốc|
|REPORT\-UC\-005|REPORT\-FR\-011|Biểu đồ hóa đơn mua – bán|Biểu đồ đường số lượng hóa đơn theo ngày lập|Could|Không lọc thời gian, không drill\-down|
|REPORT\-UC\-006|REPORT\-FR\-012|Báo cáo tổng hợp tình trạng doanh nghiệp|Số lượng doanh nghiệp và tổng tiền mua vào theo kết quả kiểm tra|Should|Dữ liệu từ RISK|
|REPORT\-UC\-006|REPORT\-FR\-013|Danh sách chi tiết doanh nghiệp|Lọc theo tình trạng, MST, CQT quản lý, chỉ tiêu số lượng/tổng tiền; xem hóa đơn liên quan khi cảnh báo vàng/đỏ|Should||
|REPORT\-UC\-007|REPORT\-FR\-014|Báo cáo tình hình sử dụng|Hai biểu đồ tròn: số hóa đơn so với bản quyền; dung lượng so với 100 MB|Should||

# 7\. Quy tắc nghiệp vụ \(Business Rules\)

|Mã BR|Quy tắc|
|---|---|
|BR\-001|Tất cả chức năng REPORT hoạt động theo tài khoản thuế được chọn\. Chiều mua vào/bán ra được xác định theo tài khoản thuế đó\.|
|BR\-002|Phạm vi dữ liệu báo cáo bao gồm cả hóa đơn thông thường và hóa đơn máy tính tiền \(MTT\)\.|
|BR\-003|REPORT sử dụng dữ liệu và kết quả xử lý từ các module liên quan; không tự thực hiện lại việc kiểm tra, phân loại trạng thái hóa đơn\.|
|BR\-004|Kết quả xuất Excel phải tương ứng với điều kiện lọc và phạm vi dữ liệu đang được áp dụng trên màn hình\. Mỗi file Excel tối đa 10\.000 dòng dữ liệu \(áp dụng cho mọi chức năng xuất Excel của REPORT\); nếu kết quả vượt giới hạn, hệ thống chỉ xuất 10\.000 dòng đầu và thông báo cho người dùng\.|
|BR\-005|Danh sách hóa đơn mua vào và bán ra được hiển thị theo từng chiều tương ứng với tài khoản thuế được chọn\.|
|BR\-006|Người dùng có thể tra cứu hóa đơn theo kỳ hoặc khoảng thời gian và các điều kiện lọc được hỗ trợ\. Điều kiện lọc áp dụng thống nhất cho danh sách và dữ liệu xuất Excel\.|
|BR\-007|Trạng thái hóa đơn và kết quả kiểm tra được lấy từ INVOIC/RISK\. Hóa đơn có cảnh báo đã được ẩn cảnh báo được hiển thị theo trạng thái tương ứng do INVOIC cung cấp\.|
|BR\-008|Mỗi tài khoản thuế có một hồ sơ kê khai và có thể lập nhiều tờ khai theo kỳ tháng hoặc quý\. Hồ sơ kê khai gồm thông tin người nộp thuế, địa chỉ trụ sở và các thông tin liên quan phục vụ lập tờ khai\. Địa chỉ trụ sở và Tỉnh/Thành phố là thông tin bắt buộc; Xã/Phường/Đặc khu là thông tin không bắt buộc\. Hồ sơ kê khai không sử dụng trường Quận/Huyện\. Hệ thống không kiểm tra trùng kỳ: một kỳ có thể có nhiều tờ khai\. Mỗi lần lập tờ khai, hệ thống tự xác định mẫu theo kỳ được chọn: mẫu theo Thông tư 80/2021/TT\-BTC áp dụng đến hết kỳ tháng 10/2026 và các quý trước quý IV/2026; mẫu theo Thông tư 89/2026/TT\-BTC áp dụng từ kỳ tháng 11/2026 và kỳ quý IV/2026 trở đi\. Việc xác định mẫu độc lập với các tờ khai đã tồn tại của kỳ đó; tờ khai đã tạo/lưu giữ nguyên mẫu và dữ liệu đã lưu\.|
|BR\-009|Dữ liệu hóa đơn đưa vào tờ khai được xác định theo kỳ kê khai và tiêu chí ngày được lựa chọn: ngày lập hóa đơn hoặc ngày kê khai được gán\.|
|BR\-010|Các chỉ tiêu trên tờ khai và phụ lục được hệ thống tự động tổng hợp theo cấu trúc biểu mẫu tương ứng với mẫu đã xác định cho kỳ tính thuế; không tự bổ sung nhóm tổng hợp ngoài cấu trúc biểu mẫu đó\. Hóa đơn có nhiều mức thuế suất được tổng hợp theo từng dòng hàng hóa, dịch vụ theo quy tắc của mẫu tương ứng\. Sửa hoặc xóa một tờ khai không làm thay đổi các tờ khai khác\.|
|BR\-011|Người dùng được phép nhập/chỉnh sửa thủ công mọi chỉ tiêu\. Khi một chỉ tiêu thay đổi, hệ thống tính lại các chỉ tiêu phụ thuộc theo mục 8\.2 và ghi đè giá trị hiện có của các chỉ tiêu này, kể cả giá trị người dùng đã sửa tay\.|
|BR\-012|Khi lưu tờ khai, hệ thống lưu lại giá trị các chỉ tiêu tại thời điểm lưu\. Tờ khai không có trạng thái \(bản nháp/đã chốt\) và không bị khóa; có thể mở lại, sửa và lưu lại không giới hạn số lần\. Khi mở lại, hệ thống hiển thị số đã lưu; số liệu chỉ được tính lại từ hóa đơn khi người dùng chủ động thực hiện tính lại\.|
|BR\-013|Hóa đơn được đưa vào tờ khai khi thuộc tài khoản thuế, đúng chiều, thuộc kỳ theo căn cứ ngày đã chọn và có trạng thái hợp lệ\. Không đưa vào: hóa đơn đã gán hủy kê khai, hóa đơn bị hủy, hóa đơn bị thay thế\. Hóa đơn điều chỉnh có hiệu lực và thuộc kỳ được đưa vào tính toán, số âm được cộng vào chỉ tiêu; hóa đơn gốc bị điều chỉnh không bị cộng chồng với hóa đơn điều chỉnh \(tính theo biến động ròng\)\. Riêng chỉ tiêu \[25\], hóa đơn mua vào bị RISK loại \(không đủ điều kiện khấu trừ\) không được tính\. Hệ thống kiểm tra dữ liệu hóa đơn trước khi tổng hợp tờ khai. Hóa đơn có đủ dữ liệu cần thiết để tổng hợp được đưa vào tờ khai. Hóa đơn thiếu dữ liệu thực sự cần thiết cho việc xác định một chỉ tiêu hoặc nội dung kê khai cụ thể được cảnh báo để người dùng kiểm tra; phần dữ liệu không đủ căn cứ không được tự suy đoán hoặc tự tạo giá trị. Việc thiếu tệp XML không mặc định được xem là thiếu dữ liệu hóa đơn. Hóa đơn lập bằng bảng tổng hợp (BTH) không có dữ liệu chi tiết vẫn được xử lý theo dữ liệu hiện có trong hệ thống; riêng việc không có chi tiết không được xem là thiếu dữ liệu và không làm chặn việc mở/lập tờ khai. Hệ thống vẫn mở tờ khai dù có hóa đơn bị cảnh báo; các hóa đơn có đủ dữ liệu cần thiết vẫn được tổng hợp\. |
|BR\-014|Hệ thống hỗ trợ kết xuất tờ khai XML để người dùng thực hiện kê khai trên hệ thống bên ngoài; mSMI không trực tiếp gửi tờ khai đến cơ quan thuế\.|
|BR\-015|Công thức tính chỉ tiêu, chỉ tiêu kê khai, phụ lục và cấu trúc XML phải tương ứng với mẫu tờ khai được hệ thống xác định cho kỳ tính thuế\. Ma trận chỉ tiêu/công thức và ma trận quan hệ phụ thuộc/tính toán lại của mẫu theo Thông tư 80/2021/TT\-BTC được quản lý độc lập với hai ma trận tương ứng của mẫu theo Thông tư 89/2026/TT\-BTC; không trộn lẫn chỉ tiêu, công thức, phụ lục hoặc cấu trúc XML giữa hai mẫu\.|
|BR\-016|Dữ liệu xuất PMKT được xác định theo chiều mua vào/bán ra, khoảng thời gian và tiêu chí ngày theo cấu hình được lựa chọn\.|
|BR\-017|Cấu hình PMKT được quản lý theo phạm vi dùng chung của doanh nghiệp\. Quyền tạo, sửa, xóa và sử dụng cấu hình phụ thuộc vào loại cấu hình và quyền người dùng\.|
|BR\-018|Cấu hình PMKT hỗ trợ thiết lập trường dữ liệu, thứ tự trường, tên trường và công thức tùy chỉnh trong phạm vi hệ thống hỗ trợ\.|
|BR\-019|Khi hóa đơn thiếu thông tin chi tiết, hệ thống vẫn xuất các dữ liệu hợp lệ, bỏ qua phần dữ liệu không đủ điều kiện và thông báo cho người dùng về các hóa đơn bị ảnh hưởng\.|
|BR\-020|Chức năng tra cứu tập trung vào hóa đơn mua vào\. Khoảng thời gian tra cứu được xác định theo ngày lập của hóa đơn gốc\. Việc xử lý hóa đơn thay thế, điều chỉnh tuân theo quy tắc riêng của chức năng\.|
|BR\-021|Biểu đồ thống kê số lượng hóa đơn mua vào và bán ra theo ngày lập hóa đơn, bao gồm các loại và trạng thái hóa đơn thuộc phạm vi thống kê đã xác định\.|
|BR\-022|RISK chịu trách nhiệm kiểm tra, phân loại và lưu kết quả trạng thái doanh nghiệp\. REPORT sử dụng kết quả đã lưu để hiển thị báo cáo; khi người dùng chọn **Kiểm tra lại**, REPORT gửi yêu cầu kiểm tra lại toàn bộ doanh nghiệp liên quan sang RISK, nhận kết quả mới nhất và cập nhật lại số liệu báo cáo\.|
|BR\-023|Báo cáo bao gồm doanh nghiệp mua và bán có liên quan đến hóa đơn của tài khoản thuế được chọn\. Người dùng có thể xem các hóa đơn liên quan đến doanh nghiệp có cảnh báo\.|
|BR\-024|Tỷ lệ sử dụng hóa đơn được tính bằng số lượng hóa đơn đã đồng bộ chia cho tổng số lượng hóa đơn theo bản quyền được cấp, nhân 100%\.|
|BR\-025|Dung lượng đã sử dụng được tính bằng tổng dung lượng tệp đính kèm hóa đơn đã tải lên và đối chiếu với giới hạn dung lượng được cấp cho tài khoản\.|
|BR\-026|Hệ thống chỉ cảnh báo sai lệch tại \[27\] và \[28\]: <br>\[27\] khi tổng giá trị hàng hóa, dịch vụ bán ra trước thuế trên hóa đơn khác tổng giá trị tính theo từng thuế suất; <br>\[28\] khi tổng thuế GTGT trên hóa đơn khác tổng thuế GTGT tính theo từng thuế suất\.<br>Chỉ tiêu có cảnh báo được đánh màu cam và hiển thị thông báo đối chiếu tổng hợp\. Cảnh báo chỉ mang tính thông tin, không chặn lưu và không chặn tải XML\.|

# 8\. Chỉ tiêu tự động tổng hợp

## 8\.1\. **Ma trận chỉ tiêu và công thức tính 01/GTGT theo Thông tư 80/2021/TT\-BTC (mẫu cũ)**

|Chỉ tiêu|Tên chỉ tiêu|Nguồn dữ liệu|Công thức / Quy tắc tính|Loại chỉ tiêu|
|---|---|---|---|---|
|\[21\]|Không phát sinh hoạt động mua, bán trong kỳ|Người dùng|Người dùng tích chọn khi không phát sinh hoạt động mua, bán trong kỳ|Nhập chọn|
|\[22\]|Thuế GTGT còn được khấu trừ kỳ trước chuyển sang|Người dùng|Người dùng tự nhập giá trị theo hồ sơ kê khai kỳ trước; hệ thống không tự động lấy từ tờ khai kỳ liền trước|Nhập liệu|
|\[23\]|Giá trị hàng hóa, dịch vụ mua vào|Hóa đơn mua vào|Tổng giá trị hàng hóa, dịch vụ mua vào trong kỳ|Tự động/ Có thể nhập liệu|
|\[24\]|Thuế GTGT của hàng hóa, dịch vụ mua vào|Hóa đơn mua vào|Tổng thuế GTGT của hàng hóa, dịch vụ mua vào trong kỳ|Tự động / Có thể nhập liệu|
|\[23a\]|Giá trị hàng hóa, dịch vụ nhập khẩu|Người dùng|Người dùng nhập thủ công; hệ thống không tự động lấy hoặc tổng hợp từ nguồn dữ liệu khác|Nhập liệu|
|\[24a\]|Thuế GTGT của hàng hóa, dịch vụ nhập khẩu|Người dùng|Người dùng nhập thủ công; hệ thống không tự động lấy hoặc tổng hợp từ nguồn dữ liệu khác|Nhập liệu|
|\[25\]|Thuế GTGT của hàng hóa, dịch vụ mua vào được khấu trừ kỳ này|Hóa đơn mua vào|Tổng thuế GTGT đầu vào được khấu trừ trong kỳ; loại hóa đơn mua vào bị RISK loại \(BR\-013\)|Tự động / Có thể nhập liệu|
|\[26\]|Hàng hóa, dịch vụ bán ra không chịu thuế GTGT|Hóa đơn bán ra|Tổng giá trị hàng hóa, dịch vụ bán ra thuộc nhóm không chịu thuế GTGT|Tự động/ Có thể nhập liệu|
|\[27\]|Tổng giá trị hàng hóa, dịch vụ bán ra chịu thuế GTGT|\[29\], \[30\], \[32\], \[32a\]|\[27\] = \[29\] \+ \[30\] \+ \[32\] \+ \[32a\]|Tự động /Có thể nhập liệu|
|\[28\]|Tổng thuế GTGT của hàng hóa, dịch vụ bán ra chịu thuế GTGT|\[31\], \[33\]|\[28\] = \[31\] \+ \[33\]|Tự động / Có thể nhập liệu|
|\[29\]|Hàng hóa, dịch vụ bán ra chịu thuế suất 0%|Hóa đơn bán ra|Tổng giá trị hàng hóa, dịch vụ bán ra chịu thuế suất 0%|Tự động / Có thể nhập liệu|
|\[30\]|Hàng hóa, dịch vụ bán ra chịu thuế suất 5%|Hóa đơn bán ra|Tổng giá trị hàng hóa, dịch vụ bán ra chịu thuế suất 5%|Tự động / Có thể nhập liệu|
|\[31\]|Thuế GTGT của hàng hóa, dịch vụ bán ra chịu thuế suất 5%|Hóa đơn bán ra|Tổng thuế GTGT của hàng hóa, dịch vụ bán ra chịu thuế suất 5%|Tự động / Có thể nhập liệu|
|\[32\]|Hàng hóa, dịch vụ bán ra chịu thuế suất 10%|Hóa đơn bán ra|Tổng giá trị hàng hóa, dịch vụ bán ra chịu thuế suất 10%|Tự động / Có thể nhập liệu|
|\[33\]|Thuế GTGT của hàng hóa, dịch vụ bán ra chịu thuế suất 10%|Hóa đơn bán ra|Tổng thuế GTGT của hàng hóa, dịch vụ bán ra chịu thuế suất 10%|Tự động / Có thể nhập liệu|
|\[32a\]|Hàng hóa, dịch vụ bán ra không tính thuế|Hóa đơn bán ra|Tổng giá trị hàng hóa, dịch vụ bán ra không tính thuế|Tự động / Có thể nhập liệu|
|\[34\]|Tổng doanh thu hàng hóa, dịch vụ bán ra|\[26\], \[27\]|\[34\] = \[26\] \+ \[27\]|Tự động / Có thể nhập liệu|
|\[35\]|Tổng thuế GTGT của hàng hóa, dịch vụ bán ra|\[28\]|\[35\] = \[28\]|Tự động / Có thể nhập liệu|
|\[36\]|Thuế GTGT phát sinh trong kỳ|\[35\], \[25\]|\[36\] = \[35\] \- \[25\]|Tự động / Có thể nhập liệu|
|\[37\]|Điều chỉnh giảm thuế GTGT còn được khấu trừ của các kỳ trước|Người dùng / Dữ liệu điều chỉnh|Theo số liệu điều chỉnh giảm|Nhập liệu|
|\[38\]|Điều chỉnh tăng thuế GTGT còn được khấu trừ của các kỳ trước|Người dùng / Dữ liệu điều chỉnh|Theo số liệu điều chỉnh tăng|Nhập liệu|
|\[39a\]|Thuế GTGT nhận bàn giao được khấu trừ trong kỳ|Dữ liệu bàn giao|Theo số thuế GTGT nhận bàn giao được khấu trừ trong kỳ|Nhập liệu|
|\[40a\]|Thuế GTGT phải nộp của hoạt động sản xuất kinh doanh trong kỳ|\[36\], \[22\], \[37\], \[38\], \[39a\]|Nếu `X >= 0` thì \[40a\] = X, với `X = [36] - [22] + [37] - [38] - [39a]`|Tự động / Có thể nhập liệu|
|\[40b\]|Thuế GTGT mua vào của dự án đầu tư được bù trừ với thuế GTGT còn phải nộp của hoạt động sản xuất kinh doanh cùng kỳ tính thuế|Người dùng / Dữ liệu dự án đầu tư|Người dùng nhập giá trị; không kiểm tra điều kiện \[40b\] ≤ \[40a\]|Nhập liệu|
|\[40\]|Thuế GTGT còn phải nộp trong kỳ|\[40a\], \[40b\]|\[40\] = \[40a\] \- \[40b\]|Tự động / Có thể nhập liệu|
|\[41\]|Thuế GTGT chưa khấu trừ hết kỳ này|\[36\], \[22\], \[37\], \[38\], \[39a\]|Nếu `X ≤ 0` thì tính theo biểu thức X, với `X = [36] - [22] + [37] - [38] - [39a]`|Tự động / Có thể nhập liệu|
|\[42\]|Thuế GTGT đề nghị hoàn|Người dùng|Người dùng nhập giá trị; không kiểm tra điều kiện \[42\] ≤ \[41\]|Nhập liệu|
|\[43\]|Thuế GTGT còn được khấu trừ chuyển kỳ sau|\[41\], \[42\]|\[43\] = \[41\] \- \[42\]|Tự động / Có thể nhập liệu|

## 8\.2\. **Ma trận quan hệ phụ thuộc và tính toán lại theo Thông tư 80/2021/TT\-BTC (mẫu cũ)**

|Chỉ tiêu đầu vào thay đổi|Chỉ tiêu cần tính lại|Công thức / Quy tắc liên quan|Ghi chú|
|---|---|---|---|
|\[23\], \[29\], \[30\], \[32\], \[32a\]|\[27\]<br>|\[27\] = \[29\] \+ \[30\] \+ \[32\] \+ \[32a\]|\[23\] là tổng mua vào, không trực tiếp tham gia công thức \[27\]|
|\[31\], \[33\]|\[28\]|\[28\] = \[31\] \+ \[33\]||
|\[26\], \[27\]|\[34\]|\[34\] = \[26\] \+ \[27\]||
|\[28\]|\[35\]|\[35\] = \[28\]||
|\[25\], \[35\]|\[36\]|\[36\] = \[35\] \- \[25\]||
|\[36\], \[22\], \[37\], \[38\], \[39a\]|\[40a\], \[41\]|Tính X = \[36\] \- \[22\] \+ \[37\] \- \[38\] \- \[39a\], sau đó xét dấu X|Hai chỉ tiêu có điều kiện loại trừ nhau|
|\[40a\], \[40b\]|\[40\]|\[40\] = \[40a\] \- \[40b\]|Không kiểm tra ràng buộc giữa \[40b\] và \[40a\]|
|\[41\], \[42\]|\[43\]|\[43\] = \[41\] \- \[42\]|Không kiểm tra ràng buộc giữa \[42\] và \[41\]|

**Quy tắc ghi đè:** Khi người dùng sửa một chỉ tiêu, các chỉ tiêu phụ thuộc trong bảng trên được tính lại và ghi đè giá trị hiện có, kể cả giá trị đã sửa tay\. Chỉ tiêu được sửa trực tiếp giữ nguyên giá trị người dùng nhập\. Hệ thống không đánh dấu chỉ tiêu sửa tay\.


## 8\.3\. **Ma trận chỉ tiêu và công thức tính 01/GTGT theo Thông tư 89/2026/TT-BTC (mẫu mới)**

|Chỉ tiêu|Tên chỉ tiêu|Nguồn dữ liệu|Công thức / Quy tắc tính|Loại chỉ tiêu|
|---|---|---|---|---|
|[21]|Không phát sinh hoạt động mua, bán trong kỳ|Người dùng|Người dùng tích chọn khi không phát sinh hoạt động mua, bán trong kỳ|Nhập chọn|
|[22]|Thuế GTGT còn được khấu trừ kỳ trước chuyển sang|Người dùng/Kỳ trước|Nhập theo hồ sơ kỳ trước (hoặc đối chiếu [43] kỳ liền trước nếu hỗ trợ)|Nhập liệu|
|[23]|Giá trị hàng hóa, dịch vụ mua vào|Hóa đơn mua vào|Tổng giá trị hàng hóa, dịch vụ mua vào trong kỳ (bao gồm phần nhập khẩu [23a])|Tự động/Có thể nhập liệu|
|[24]|Thuế GTGT của hàng hóa, dịch vụ mua vào|Hóa đơn mua vào|Tổng thuế GTGT đầu vào (bao gồm [24a])|Tự động/Có thể nhập liệu|
|[23a]|Giá trị hàng hóa, dịch vụ nhập khẩu|Người dùng nhập thủ công|Người dùng nhập thủ công; chứng từ nhập khẩu chỉ là căn cứ để người dùng đối chiếu, không phải nguồn dữ liệu tích hợp; tách riêng phần nhập khẩu nằm trong [23], không cộng chồng|Nhập liệu|
|[24a]|Thuế GTGT của hàng hóa, dịch vụ nhập khẩu|Người dùng nhập thủ công|Người dùng nhập thủ công; chứng từ nhập khẩu chỉ là căn cứ để người dùng đối chiếu, không phải nguồn dữ liệu tích hợp; tách riêng phần nhập khẩu nằm trong [24], không cộng chồng|Nhập liệu|
|[25]|Thuế GTGT của hàng hóa, dịch vụ mua vào được khấu trừ kỳ này|Hóa đơn mua vào/RISK|Tổng thuế GTGT đầu vào được khấu trừ; loại hóa đơn bị RISK loại (BR-013)|Tự động/Có thể nhập liệu|
|[26]|Hàng hóa, dịch vụ bán ra không chịu thuế GTGT|Hóa đơn bán ra|Tổng giá trị nhóm không chịu thuế|Tự động/Có thể nhập liệu|
|[29]|Hàng hóa, dịch vụ bán ra chịu thuế suất 0%|Hóa đơn bán ra|Tổng giá trị nhóm 0%|Tự động/Có thể nhập liệu|
|[30]|Hàng hóa, dịch vụ bán ra chịu thuế suất 5%|Hóa đơn bán ra|Tổng giá trị nhóm 5%|Tự động/Có thể nhập liệu|
|[31]|Thuế GTGT của hàng hóa, dịch vụ bán ra chịu thuế suất 5%|Hóa đơn bán ra|Tổng thuế nhóm 5%|Tự động/Có thể nhập liệu|
|[32]|Hàng hóa, dịch vụ bán ra chịu thuế suất 10%|Hóa đơn bán ra|Tổng giá trị nhóm 10%|Tự động/Có thể nhập liệu|
|[33]|Thuế GTGT của hàng hóa, dịch vụ bán ra chịu thuế suất 10%|Hóa đơn bán ra|Tổng thuế nhóm 10%|Tự động/Có thể nhập liệu|
|[32a]|Hàng hóa, dịch vụ bán ra không kê khai, tính nộp thuế GTGT|Hóa đơn bán ra|Đổi tên từ “không tính thuế” (TT80); tham gia [27]|Tự động/Có thể nhập liệu|
|[32b]|Hàng hóa, dịch vụ bán ra không tính vào giá tính thuế GTGT|Hóa đơn/Chứng từ/Người dùng|Chỉ tiêu mới TT89: giá trị loại trừ khỏi giá tính thuế (thu hộ/chi hộ, phần đất trừ...); bị trừ khi tính [27]|Tự động/Có thể nhập liệu|
|[27]|Tổng giá trị hàng hóa, dịch vụ bán ra chịu thuế GTGT|[29], [30], [32], [32a], [32b]|[27] = [29] + [30] + [32] + [32a] - [32b]|Tự động/Có thể nhập liệu|
|[28]|Tổng thuế GTGT của hàng hóa, dịch vụ bán ra chịu thuế GTGT|[31], [33]|[28] = [31] + [33]|Tự động/Có thể nhập liệu|
|[34a]|Hàng hóa, dịch vụ bán ra không thuộc phạm vi điều chỉnh|Hóa đơn/Chứng từ/Người dùng|Chỉ tiêu mới TT89: ngoài phạm vi điều chỉnh thuế GTGT; không vào [27], cộng thẳng vào [34]|Tự động/Có thể nhập liệu|
|[34]|Tổng doanh thu hàng hóa, dịch vụ bán ra|[26], [27], [34a]|[34] = [26] + [27] + [34a]|Tự động/Có thể nhập liệu|
|[35]|Tổng thuế GTGT của hàng hóa, dịch vụ bán ra|[28]|[35] = [28]|Tự động/Có thể nhập liệu|
|[36]|Thuế GTGT phát sinh trong kỳ|[35], [25]|[36] = [35] - [25]|Tự động/Có thể nhập liệu|
|[37]|Điều chỉnh giảm thuế GTGT còn được khấu trừ của các kỳ trước|Người dùng/Điều chỉnh/TT91|Số điều chỉnh giảm (khai bổ sung, quyết định, điều chỉnh trực tiếp kỳ này)|Nhập liệu|
|[38]|Điều chỉnh tăng thuế GTGT còn được khấu trừ của các kỳ trước|Người dùng/Điều chỉnh/TT91|Số điều chỉnh tăng|Nhập liệu|
|[39a]|Thuế GTGT nhận bàn giao được khấu trừ trong kỳ|Dữ liệu bàn giao|Theo số thuế GTGT nhận bàn giao được khấu trừ (tổ chức lại, dự án, đơn vị)|Nhập liệu|
|[40a]|Thuế GTGT phải nộp của hoạt động sản xuất kinh doanh trong kỳ|[36], [22], [37], [38], [39a]|Nếu X >= 0 thì [40a] = X; X = [36] - [22] + [37] - [38] - [39a]|Tự động/Có thể nhập liệu|
|[40b]|Thuế GTGT mua vào của dự án đầu tư được bù trừ với thuế GTGT còn phải nộp của hoạt động sản xuất kinh doanh cùng kỳ tính thuế|Người dùng/02/GTGT|Nhập/đối chiếu; kiểm tra/cảnh báo [40b] <= [40a] theo cấu hình nghiệp vụ|Nhập liệu|
|[40]|Thuế GTGT còn phải nộp trong kỳ|[40a], [40b]|[40] = [40a] - [40b]|Tự động/Có thể nhập liệu|
|[41]|Thuế GTGT chưa khấu trừ hết kỳ này|[36], [22], [37], [38], [39a]|Nếu X <= 0 thì tính theo biểu thức X, với X = [36] - [22] + [37] - [38] - [39a]|Tự động/Có thể nhập liệu|
|[42]|Thuế GTGT đề nghị hoàn|Người dùng|Người dùng nhập giá trị; kiểm tra/cảnh báo [42] <= [41] theo cấu hình nghiệp vụ|Nhập liệu|
|[43]|Thuế GTGT còn được khấu trừ chuyển kỳ sau|[41], [42]|[43] = [41] - [42]|Tự động/Có thể nhập liệu|

**Ghi chú thông tin chung:** Bỏ chỉ tiêu [11b] Quận/Huyện; [11a] cập nhật theo mô hình Xã/Phường/Đặc khu.

## 8\.4\. **Ma trận quan hệ phụ thuộc và tính toán lại theo Thông tư 89/2026/TT-BTC (mẫu mới)**

|Chỉ tiêu đầu vào thay đổi|Chỉ tiêu cần tính lại|Công thức / Quy tắc liên quan|Ghi chú|
|---|---|---|---|
|[29], [30], [32], [32a], [32b]|[27], [34]|[27] = [29] + [30] + [32] + [32a] - [32b]; sau đó lan truyền [34]|[23] không nằm trong công thức [27]|
|[31], [33]|[28], [35], [36]|[28] = [31] + [33]; [35] = [28]; [36] = [35] - [25]|Lan truyền xuống nhóm xác định nghĩa vụ|
|[26], [27], [34a]|[34]|[34] = [26] + [27] + [34a]|Bổ sung [34a] vào chuỗi phụ thuộc [34]|
|[25], [35]|[36]|[36] = [35] - [25]|Loại trừ hóa đơn RISK (BR-013) trước khi chốt [25]|
|[36], [22], [37], [38], [39a]|[40a], [41]|X = [36] - [22] + [37] - [38] - [39a], xét dấu X|Hai chỉ tiêu loại trừ nhau; nếu đổi [41] thì tính lại [43]|
|[40a], [40b]|[40]|[40] = [40a] - [40b]|Bổ sung quy tắc cảnh báo/chặn nếu [40b] > [40a] (hoặc giữ warning tùy BR)|
|[41], [42]|[43]|[43] = [41] - [42]|Bổ sung quy tắc cảnh báo/chặn nếu [42] > [41]|

**Quy tắc ghi đè:** Khi người dùng sửa một chỉ tiêu, các chỉ tiêu phụ thuộc trong bảng trên được tính lại và ghi đè giá trị hiện có, kể cả giá trị đã sửa tay. Chỉ tiêu được sửa trực tiếp giữ nguyên giá trị người dùng nhập. Hệ thống không đánh dấu chỉ tiêu sửa tay.

# 9\. Tài liệu liên quan

|Tài liệu|Ghi chú|
|---|---|
|HDSD mSMI v1, mục 9 \(`HDSD_báo_cáo.docx`\)|Hiện trạng v1|
|as\-is/02\-luong\-nghiep\-vu/09\-bao\-cao\-va\-ke\-toan\.md và sequence\-diagrams|Luồng REPORT\-01…07|
|as\-is/03\-quy\-tac\-va\-trang\-thai/08\-bao\-cao\-va\-ke\-toan\.md|Quy tắc R\-RPT\-001…018|
|as\-is/05\-phu\-thuoc\-be\-api/08\-bao\-cao\-va\-ke\-toan\.md|Phụ thuộc BE/API|
|DOC\-v2\.0/03\-modules/report \(DOC\-04/05/06/07\), DOC\-01/02/03|Định hướng dev – cần căn chỉnh theo BRD/FS này|

