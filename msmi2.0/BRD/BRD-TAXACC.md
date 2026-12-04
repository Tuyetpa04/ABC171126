# BRD\-TAXACC

# BRD

## Module TAXACC – Kết nối Cơ quan Thuế \(mSMI 2\.0\)

|**XEM XÉT VÀ PHÊ DUYỆT**|||
|---|---|---|
||**Tên và chức vụ**|**Ngày**|
|Tạo bởi|BA|23/11/2026|
|Xét duyệt bởi|||

|**NỘI DUNG SỬA ĐỔI** \(M \- Mới, S \- Sửa, X \- Xóa\)|||||
|---|---|---|---|---|
|**Ngày**|**M, S, X**|**Nội dung sửa đổi**|**Người sửa đổi**|**Phiên bản**|
|22/11/2026|M|Tạo mới BRD module TAXACC |BA|V0\.1 – Draft|

---

## 1\. Căn cứ Pháp lý \& Bối cảnh Kinh doanh

### 1\.1 Căn cứ pháp lý \& kỹ thuật

- **Nghị định 123/2020/NĐ\-CP và Thông tư 78/2021/TT\-BTC** – quy định hóa đơn điện tử, trong đó có hóa đơn khởi tạo từ máy tính tiền\. Hóa đơn của người nộp thuế được cấp mã/lưu trên Cổng HĐĐT của Tổng cục Thuế\.

- **Quyết định 1450/QĐ\-TCT** – chuẩn cấu trúc dữ liệu XML hóa đơn mà TAXACC tải về\.

- **Cổng Hóa đơn điện tử Tổng cục Thuế** \(`hoadondientu.gdt.gov.vn`\) – nguồn dữ liệu hóa đơn\. Người nộp thuế đăng nhập bằng tài khoản do cơ quan thuế cấp; mSMI đăng nhập thay mặt người dùng để đồng bộ hóa đơn\.

### 1\.2 Bối cảnh \& Giá trị mang lại

|**Yếu tố**|**Nội dung chi tiết**|
|---|---|
|**Bối cảnh \(Context\)**|TAXACC là **nguồn dữ liệu đầu vào** của toàn nền tảng: mọi hóa đơn mua vào/bán ra ở `INVOIC`, cảnh báo ở `RISK` và báo cáo ở `REPORT` đều phụ thuộc việc kết nối và đồng bộ từ Cổng HĐĐT\. Phân hệ xếp mức ưu tiên P0 \(Must\)\.|
|**Nhu cầu của Doanh nghiệp \(Business Needs\)**|**1\. Kết nối tài khoản CQT:** khai báo, kiểm soát và kết nối lại tài khoản Cổng HĐĐT, theo dõi trạng thái kết nối\. <br>**2\. Cấu hình đồng bộ theo từng tài khoản:** 5 luồng bán ra, bán ra MTT, mua vào, mua vào MTT và chứng từ TNCN; mỗi luồng một cờ và một ngày bắt đầu\. Tài khoản không có lịch đồng bộ\. <br>**3\. Chủ động bù dữ liệu:** đồng bộ thủ công theo khoảng ngày khi thiếu hóa đơn hoặc thiếu chi tiết, XML\. <br>**4\. Minh bạch kết quả:** xem lịch sử đồng bộ, nguyên nhân lỗi; được cảnh báo sớm khi mất kết nối hoặc mật khẩu hết hạn\. <br>**5\. Quản lý nhiều tài khoản và phân quyền:** đại lý/kế toán dịch vụ quản lý nhiều MST; kế toán viên chỉ thấy MST được gán\. <br>**6\. Vận hành hệ thống:** Administrator giám sát, đặt thời gian đồng bộ trong cấu hình thời gian job, bật/tắt tự đăng nhập lại\.|
|**Giá trị mang lại \(Values\)**|**1\. Tự động hóa thu thập hóa đơn:** giảm nhập tay, đủ dữ liệu cho kê khai thuế và kiểm soát rủi ro\. <br>**2\. Giảm bỏ sót dữ liệu:** phát hiện mất kết nối, hết hạn mật khẩu và đồng bộ lỗi ngay trên màn hình\. <br>**3\. Kiểm soát bản quyền:** đồng bộ gắn với hạn mức bản quyền hóa đơn\. <br>**4\. Dễ vận hành, mở rộng:** có công cụ quản trị đồng bộ phía Administrator\.|

---

## 2\. Phạm vi hệ thống

### 2\.1 Trong phạm vi triển khai \(In Scope\)

|**STT**|**Nhóm chức năng**|**Tên chức năng triển khai**|**Mục đích**|
|---|---|---|---|
|1|**Quản lý tài khoản CQT**|- Danh sách tài khoản và trạng thái kết nối <br>- Thêm mới/sửa tài khoản và cấu hình đồng bộ <br>- Đăng nhập lại <br>- Đăng xuất CQT <br>- Cấu hình hiển thị tài khoản|Khai báo, kết nối và quản lý tài khoản Cổng HĐĐT theo từng MST|
|2|**Cảnh báo kết nối**|- Cảnh báo tài khoản mất kết nối <br>- Cảnh báo mật khẩu hết hạn|Người dùng xử lý kịp thời để không gián đoạn đồng bộ|
|3|**Đồng bộ hóa đơn**|- Đồng bộ tự động theo thời gian job của Administrator <br>- Đồng bộ thủ công theo khoảng ngày \(danh sách, chi tiết, XML\)|Đưa hóa đơn bán ra và mua vào về hệ thống\. Cờ và ngày bắt đầu của bán ra, mua vào và TNCN nằm trên tài khoản; thời điểm chạy không nằm trên tài khoản|
|4|**Theo dõi đồng bộ**|- Lịch sử đồng bộ theo tài khoản, loại dữ liệu, kiểu kích hoạt <br>- Xem chi tiết từng nhóm đồng bộ, xử lý lỗi|Minh bạch kết quả, hỗ trợ tra soát lỗi|
|5|**Quản trị vận hành** \(Administrator\)|- Giám sát đồng bộ toàn hệ thống <br>- Cấu hình số ngày đồng bộ, tự động đăng nhập, job định kỳ, theo dõi throttle|Vận hành ổn định, kiểm soát tải khi gọi Cổng HĐĐT|

### 2\.2 Ngoài phạm vi triển khai \(Out of Scope\)

- **Xem, lọc, tải, gán nhãn, gán kê khai hóa đơn** → module `INVOIC`\.

- **Đồng bộ hóa đơn qua email** → module `MAILBX`\.

- **Kiểm tra rủi ro MST, blacklist 1\.500 DN** → module `RISK`\.

- **Tài khoản Thuế điện tử \(eTax\) và Dịch vụ công \(DVC\)**: là màn hình và loại tài khoản riêng \(`/qltk/tai-khoan-thue-dien-tu`\) → module `MTAX`\.

- **Danh sách, xem và thao tác nghiệp vụ với chứng từ khấu trừ TNCN** → module `TNCN`\. TAXACC quản lý cấu hình/điều phối đồng bộ và hiển thị lịch sử đồng bộ TNCN; không thay thế chức năng nghiệp vụ của module TNCN\.

- **Thống kê Dashboard** \(số liệu hóa đơn, bản quyền…\) TAXACC chỉ cung cấp cảnh báo kết nối \(nhóm 2 ở mục 2\.1\)\.

- **Dịch vụ plugin cục bộ \(SignalR\) và callback Gmail** trên Dashboard\.

- Không thay đổi cơ chế xác thực/hành vi của Cổng HĐĐT phía cơ quan thuế\.

---

## 3\. Thuật ngữ / Từ viết tắt

|**Thuật ngữ**|**Giải thích**|
|---|---|
|TAXACC|Module Kết nối Cơ quan Thuế của mSMI|
|CQT / TCT|Cơ quan thuế / Tổng cục Thuế|
|Cổng HĐĐT|Cổng Hóa đơn điện tử Tổng cục Thuế \(`hoadondientu.gdt.gov.vn`\)|
|Tài khoản CQT|Tài khoản/mật khẩu do cơ quan thuế cấp để đăng nhập Cổng HĐĐT; mSMI lưu để đồng bộ thay mặt người dùng|
|MST|Mã số thuế|
|Đồng bộ|Quá trình tải hóa đơn từ Cổng HĐĐT về mSMI \(danh sách/tiêu đề, chi tiết dòng hàng, XML\)|
|Ngày bắt đầu đồng bộ|Mốc ngày lập sớm nhất cần đồng bộ\. 5 luồng bán ra, bán ra MTT, mua vào, mua vào MTT và TNCN, mỗi luồng một mốc|
|Trigger|Lần kích hoạt đồng bộ \(tự động hoặc thủ công\); một trigger gom nhiều yêu cầu/chunk|
|Chunk|Một đoạn khoảng ngày con, tối đa 31 ngày lịch, khi khoảng đồng bộ dài hơn giới hạn chunk|
|Token|Phiên đăng nhập hợp lệ của tài khoản với Cổng HĐĐT; có token thì coi là đã kết nối|
|MTT / SCO|Hóa đơn khởi tạo từ máy tính tiền\.|
|EU \(End User\)|Người dùng cuối của mSMI|
|License / Bản quyền|Hạn mức số lượng hóa đơn/thời hạn sử dụng gắn với tài khoản mSMI|
|Administrator|Nhóm chức năng quản trị hệ thống dành cho Admin|
|Agent|Người dùng đại lý/kế toán dịch vụ được quản lý các tài khoản CQT thuộc phạm vi khách hàng được phân công|
|last\_sync\_date|Mốc ngày đồng bộ tự động thành công liên tục gần nhất của giai đoạn tải danh sách, lưu riêng theo từng luồng\. Đồng bộ thủ công không cập nhật mốc này|
|Throttle|Cơ chế giới hạn tốc độ/tần suất gọi Cổng HĐĐT để kiểm soát tải và tuân thủ giới hạn truy cập|
|LIMIT|Nhóm lỗi Cổng HĐĐT giới hạn truy cập; phân biệt với trạng thái hết bản quyền/quota|

---

## 4\. Luồng nghiệp vụ

### 4\.1 Luồng tổng quan

```mermaid
flowchart TD
    A([EU thêm/sửa tài khoản CQT]) --> B[Lưu tài khoản và cấu hình từng luồng]
    B --> C[Đăng nhập Cổng HĐĐT]
    C --> D{Đăng nhập thành công?}
    D -->|Có| E[Tài khoản có phiên hợp lệ]
    D -->|Không| F[Ghi nhận lỗi và thông báo EU]
    E --> G{Nguồn kích hoạt}
    G -->|Tự động| H[Đến thời gian job do Administrator cấu hình]
    G -->|Thủ công| I[EU chọn khoảng ngày tại màn hình nghiệp vụ]
    H --> J[Kiểm tra phiên, bản quyền, chống trùng và điều kiện chạy]
    I --> J
    J --> K[Đưa yêu cầu vào hàng đợi theo mức ưu tiên]
    K --> L[Chia khoảng ngày thành các chunk tối đa 31 ngày]
    L --> M[Tải danh sách hóa đơn]
    M --> N[Tải chi tiết/XML theo nhu cầu và cấu hình]
    N --> O[Chống trùng, lưu dữ liệu và cập nhật trạng thái chunk]
    O --> P[Ghi lịch sử theo trigger, luồng và chunk]
    P --> Q[EU theo dõi kết quả/lỗi]
    O --> R[Chuyển dữ liệu hóa đơn sang INVOIC/RISK]
    E -.->|Phiên hết hạn| S{Có bật tự đăng nhập?}
    S -->|Có| T[Thực hiện chính sách tự đăng nhập]
    S -->|Không| F
    T --> D
```

### 4\.2 Vòng đời trạng thái tài khoản CQT

|Ưu tiên|Điều kiện|Trạng thái hiển thị|
|---|---|---|
|1|Mật khẩu đã hết hạn|**Mật khẩu hết hạn**|
|2|Có phiên/token hợp lệ|**Đã kết nối**|
|3|Không có token|**Chưa kết nối**|

```mermaid
stateDiagram-v2
    [*] --> ChuaKetNoi: Tạo mới
    ChuaKetNoi --> DaKetNoi: Đăng nhập thành công
    DaKetNoi --> MatKhauHetHan: Mật khẩu hết hạn
    MatKhauHetHan --> DaKetNoi: Đăng nhập lại
    DaKetNoi --> ChuaKetNoi: Mất phiên / đăng xuất CQT
    ChuaKetNoi --> DaKetNoi: Đăng nhập lại
```

---

## 5\. Danh sách Use Case \& Yêu cầu chức năng

|**Mã UC**|**Use Case**|**Mã FR**|**Yêu cầu chức năng \(FR\)**|**Mô tả**|**Ưu tiên**|**Ảnh hưởng đến hệ thống**|
|---|---|---|---|---|---|---|
|TAXACC\-UC\-001|Quản lý danh sách tài khoản CQT|TAXACC\-FR\-001|Hiển thị danh sách tài khoản CQT|Hiển thị tài khoản trong phạm vi phân quyền, trạng thái kết nối và cấu hình đồng bộ; tài khoản ẩn không xuất hiện trong danh sách thông thường|Must|Màn hình danh sách, phân quyền, quy tắc trạng thái|
|TAXACC\-UC\-002|Khai báo và cập nhật tài khoản CQT|TAXACC\-FR\-002|Thêm mới/Sửa tài khoản và cấu hình đồng bộ|Chỉ Admin/Agent được thêm và sửa tài khoản\. Form có mật khẩu, cờ và ngày bắt đầu riêng cho 5 luồng: bán ra, bán ra MTT, mua vào, mua vào MTT và TNCN\. Form không có lịch đồng bộ\. Kế toán viên không thêm và không sửa tài khoản|Must|Form, validation, lưu thông tin bảo mật, cấu hình đồng bộ|
|TAXACC\-UC\-003|Kết nối lại tài khoản CQT|TAXACC\-FR\-003<br>|Đăng nhập lại tài khoản CQT|Cho phép người có quyền yêu cầu đăng nhập lại bằng mật khẩu đã lưu; chỉ Admin/Agent được cập nhật mật khẩu mới; áp dụng chính sách thử lại và ghi nhận lỗi|Must|Đăng nhập CQT, quản lý phiên, chính sách retry|
|TAXACC\-UC\-004|Ngắt kết nối tài khoản CQT|TAXACC\-FR\-004<br>|Đăng xuất tài khoản CQT|Chỉ Admin/Agent được đăng xuất CQT\. Ngắt phiên CQT; tắt tự đăng nhập và tắt cờ 5 luồng trên tài khoản; không ảnh hưởng phiên đăng nhập mSMI\. Thời gian job của Administrator không đổi vì thao tác này|Must<br>|Xác nhận, cập nhật phiên và cờ cấu hình|
|TAXACC\-UC\-005|Cấu hình hiển thị tài khoản CQT|TAXACC\-FR\-005|Sắp xếp và ẩn/hiện tài khoản|Chỉ Admin/Agent được sắp xếp, ẩn/hiện tài khoản; ẩn chỉ ảnh hưởng hiển thị, không dừng đồng bộ hoặc tính bản quyền|Should|Cấu hình hiển thị, phân quyền|
|TAXACC\-UC\-006|Theo dõi cảnh báo kết nối|TAXACC\-FR\-006|Hiển thị cảnh báo trạng thái kết nối|Cảnh báo tài khoản mất kết nối/hết hạn mật khẩu, kể cả tài khoản đang ẩn; hỗ trợ điều hướng xử lý theo quyền|Must|Dashboard, popup/cảnh báo|
|TAXACC\-UC\-007|Đồng bộ hóa đơn tự động|TAXACC\-FR\-007|Thực hiện đồng bộ tự động|Đồng bộ khi đến thời gian trong cấu hình job của Administrator\. Tài khoản không có lịch riêng\. Job chỉ lấy luồng đang bật trong 5 luồng bán ra, bán ra MTT, mua vào, mua vào MTT và TNCN\. Luồng đã bật chạy từ ngày bắt đầu của luồng đó, rồi tiếp tục từ last\_sync\_date của chính luồng\. Có cửa sổ quét lùi để cập nhật hóa đơn đến muộn/thay đổi|Must|Scheduler, hàng đợi, chunk, chống trùng, bản quyền|
|TAXACC\-UC\-008|Đồng bộ hóa đơn thủ công|TAXACC\-FR\-008|Thực hiện đồng bộ thủ công \("Đồng bộ hóa đơn ngay"\)|Người có quyền chọn luồng bán ra, bán ra MTT, mua vào, mua vào MTT, TNCN và khoảng ngày\. Khoảng ngày không được bắt đầu trước ngày bắt đầu của luồng đó\. Khoảng dài được tự chia chunk tối đa 31 ngày\. Hệ thống kiểm tra điều kiện, chống trùng, hiển thị tiến độ và cho phép hủy theo khả năng xử lý\.|Must|Dialog đồng bộ, trigger, chunk, hàng đợi|
|TAXACC\-UC\-009|Theo dõi lịch sử đồng bộ|TAXACC\-FR\-009|Tra cứu lịch sử đồng bộ và xử lý lỗi|Tra cứu 5 luồng bán ra, bán ra máy tính tiền, mua vào, mua vào máy tính tiền và TNCN; xem phương thức, trigger, chunk, trạng thái và nguyên nhân lỗi; cho phép thử lại thủ công khi đủ điều kiện|Must|Màn lịch sử, trạng thái, retry|
|TAXACC\-UC\-010|Quản trị vận hành đồng bộ|TAXACC\-FR\-010<br>|Quản trị cấu hình và hoạt động đồng bộ|Administrator giám sát toàn hệ thống và đặt thời gian đồng bộ trong cấu hình thời gian job\. Cùng màn hình có giới hạn đồng thời, throttle và bật/tắt khẩn cấp tự đăng nhập hoặc việc job lấy tài khoản đi đồng bộ|Should|Màn Administrator, cấu hình Job và giám sát|

---

## 6\. Quy tắc nghiệp vụ \(Business Rules\)

|**Mã BR**|**Quy tắc nghiệp vụ**|
|---|---|
|TAXACC\-BR\-001|Username tài khoản CQT được cắt khoảng trắng đầu/cuối; không được rỗng và không được chứa khoảng trắng\.|
|TAXACC\-BR\-002<br>|Mỗi tài khoản có 5 luồng: bán ra, bán ra MTT, mua vào, mua vào MTT và TNCN\. Mỗi luồng một cờ và một ngày bắt đầu\. Bật luồng nào thì bắt buộc có ngày bắt đầu của luồng đó\. Ngày bắt đầu đồng bộ không được lớn hơn ngày hiện tại\. Khi sửa cấu hình, ngày bắt đầu chỉ được giữ nguyên hoặc điều chỉnh về trước ngày đã lưu của chính luồng đó, không được đẩy về sau\. Khi lùi ngày bắt đầu về trước mốc đã xử lý, hệ thống tạo lượt đồng bộ bù; dữ liệu đã có xử lý theo TAXACC\-BR\-010\.|
|TAXACC\-BR\-003|Lưu tài khoản và đăng nhập Cổng HĐĐT là hai bước\. Lưu thành công không đồng nghĩa đã kết nối\. Hệ thống đăng nhập sau khi tạo mới, đổi mật khẩu, hoặc khi tài khoản chưa có token\. Đăng nhập thành công khi có phiên hợp lệ\. Thất bại thì ghi lỗi và cập nhật trạng thái\. Thử lại theo TAXACC\-BR\-011\.|
|TAXACC\-BR\-004|Trạng thái hiển thị theo thứ tự ưu tiên: Mật khẩu hết hạn, rồi Đã kết nối, rồi Chưa kết nối\. Trạng thái được suy từ thông tin tài khoản, không phải kiểm tra phiên CQT theo thời gian thực\.|
|TAXACC\-BR\-005|Cấu hình hiển thị phải có số thứ tự cho mọi dòng và phải còn ít nhất một MST hiển thị\. Ẩn chỉ loại tài khoản khỏi danh sách thông thường, thông báo rõ tài khoản vẫn đồng bộ và vẫn tính bản quyền\. Tài khoản ẩn vẫn đồng bộ nếu đủ điều kiện, vẫn tính bản quyền và vẫn thuộc phạm vi cảnh báo mất kết nối hoặc mật khẩu hết hạn\.|
|TAXACC\-BR\-006|Đăng xuất CQT cần xác nhận\. Người được đăng xuất theo mục 8\.1\. Thao tác chỉ hủy phiên CQT, không ảnh hưởng phiên đăng nhập mSMI\. Hệ thống tắt `auto_login` và tắt cờ 5 luồng trên tài khoản\. Thời gian job của Administrator không đổi\. Khi kết nối lại phải bật lại luồng nếu có nhu cầu\.|
|TAXACC\-BR\-007|Đồng bộ thủ công không cho chọn ngày tương lai, không được bắt đầu trước ngày bắt đầu của đúng luồng và phải thỏa từ ngày nhỏ hơn hoặc bằng đến ngày\. Khoảng ngày tự động hoặc thủ công dài hơn 31 ngày được chia thành các chunk liên tiếp, mỗi chunk tối đa 31 ngày lịch\. Cấu hình chunk không được làm thay đổi khoảng ngày đã yêu cầu\. Không cảnh báo chỉ vì khoảng ngày vượt 30 hoặc 31 ngày\.|
|TAXACC\-BR\-008|Lịch sử có đúng 5 luồng bán ra, bán ra MTT, mua vào, mua vào MTT và TNCN\. Lịch sử ghi phương thức tự động hoặc thủ công\. Một lần yêu cầu là một trigger\. Kết quả ghi ở cấp chunk và giai đoạn\. Không kết luận cả trigger thành công chỉ vì một chunk thành công\.|
|TAXACC\-BR\-009|Đồng bộ gồm ba giai đoạn: tải danh sách/tiêu đề, chi tiết dòng hàng và XML\. |
|TAXACC\-BR\-010|Chống trùng hóa đơn bằng khóa gồm MST người bán, ký hiệu mẫu số, ký hiệu hóa đơn và số hóa đơn\. Đồng bộ lại không ghi đè dữ liệu kế toán người dùng đã nhập\. Mỗi hóa đơn theo khóa này chỉ tính hạn mức một lần tại TAXACC\-BR\-017\.|
|TAXACC\-BR\-011|Tự đăng nhập và đăng nhập lại áp dụng bảng mục 8\.2\.A quy định số lượt, loại lỗi được thử lại, Captcha nhận diện tự động và việc không dùng Proxy để vượt giới hạn truy cập CQT\.|
|TAXACC\-BR\-012|Mật khẩu CQT phải được mã hóa đối xứng khi lưu\. Khóa mã hóa đặt trong kho bí mật riêng\. Không trả mật khẩu qua API và không ghi mật khẩu vào log\. Đăng nhập lại dùng mật khẩu đã lưu\. Người được nhập hoặc cập nhật mật khẩu mới theo mục 8\.1\.|
|TAXACC\-BR\-013|Mỗi tài khoản chỉ có tối đa một phiên đồng bộ đang chạy; khóa phiên phải có thời hạn\. Thủ công gặp phiên đang chạy thì chặn và thông báo\. Tự động gặp phiên đang chạy thì bỏ lượt đó\. Khóa chunk theo tổ hợp tài khoản, luồng, giai đoạn, ngày bắt đầu và ngày kết thúc\. Thứ tự hàng đợi: <br>\(1\) tải chi tiết theo nhu cầu người dùng; <br>\(2\) đồng bộ thủ công; <br>\(3\) đồng bộ tự động theo job; <br>\(4\) quét lại bản ghi lỗi\. <br>Hệ thống chia lượt giữa các tài khoản\. Giới hạn đồng thời do Administrator cấu hình\.|
|TAXACC\-BR\-014|Tài khoản CQT không có lịch đồng bộ\. Thời gian đồng bộ chỉ đặt trong cấu hình thời gian job của Administrator\. Job đến giờ thì lấy tài khoản còn phiên hợp lệ và còn cờ luồng đang bật theo TAXACC\-BR\-002\. Administrator được tắt khẩn cấp việc job lấy tài khoản đi đồng bộ\.|
|TAXACC\-BR\-015|Lần đồng bộ tự động đầu tiên của một luồng lấy từ ngày bắt đầu của luồng đó\. Các lần sau tiếp tục từ `last_sync_date` của giai đoạn tải danh sách của đúng luồng\. Đồng bộ thủ công không cập nhật `last_sync_date`\. Chunk lỗi không làm mốc nhảy qua khoảng lỗi; mốc chỉ tiến đến chunk thành công liên tục cuối cùng\. Trạng thái lưu riêng theo tài khoản, luồng và giai đoạn\. Có cửa sổ quét lùi ngày để bắt hóa đơn cập nhật muộn hoặc bị điều chỉnh, hủy, thay thế\.|
|TAXACC\-BR\-016|TAXACC điều phối đồng bộ và ghi lịch sử TNCN\. Module TNCN tiếp nhận, xử lý và hiển thị chứng từ\. Lịch sử TNCN nằm tại TAXACC và dùng chung bộ trạng thái với hóa đơn\.|
|TAXACC\-BR\-017|Hóa đơn và chứng từ TNCN đồng bộ thành công tính chung vào hạn mức hóa đơn\. Mỗi hóa đơn chỉ tính một lần theo khóa TAXACC\-BR\-010\. Hết quota thì dừng phần chưa tải và giữ phần đã tải\. Sau khi có thêm hạn mức, lượt đồng bộ kế tiếp tự tiếp tục\. |
|TAXACC\-BR\-018|Thử lại đồng bộ áp dụng bảng mục 8\.2\.B\. Bảng phân biệt lỗi giới hạn truy cập CQT \(`LIMIT`\) với hết hạn mức \(`QUOTA_EXCEEDED`\), số lần thử và cách xử lý\.|

---

## 7\. Tài liệu liên quan

|**Tài liệu**|**Ghi chú**|
|---|---|
|`TAXACC-FS.md`|Đặc tả chức năng \(FS\) chi tiết của module|
|FE as\-is: `frontend-mSMI-docs-as-is`|CQT\-01…05, SYNC\-INV\-01…04, R\-ACC, R\-SYNC, state\-09…12|
|HDSD mSMI v1|Mục Kết nối cơ quan thuế, Quản lý tài khoản, Tổng quan|
|GitHub DOC\-01…DOC\-07|Tầm nhìn, Stakeholder, BRD tổng thể, INVOIC \(BR\-001, 002, 007\)|

---

## 8\. Phụ lục 

### 8\.1 Ma trận phân quyền \(phương án A và các quyết định bổ sung\)

|Thao tác|Admin|Agent|Kế toán viên|
|---|---|---|---|
|Xem danh sách và lịch sử tài khoản được gán|✓|✓|✓|
|Đồng bộ ngay|✓|✓|✓|
|Đăng nhập lại bằng mật khẩu đã lưu|✓|✓|✓|
|Cấu hình hiển thị tài khoản|✓|✓|✗|
|Thêm tài khoản|✓|✓|✗|
|Sửa cấu hình, gồm cờ và ngày bắt đầu 5 luồng|✓|✓|✗|
|Nhập/cập nhật mật khẩu CQT|✓|✓|✗|
|Đăng xuất CQT|✓|✓|✗|

### 8\.2 Bảng chính sách thử lại

#### A\. Đăng nhập Cổng HĐĐT

|Mã|Loại lỗi|Tự động thử lại|Cách xử lý|
|---|---|---|---|
|A1|Sai tài khoản/mật khẩu|Không|Dừng tự đăng nhập, thông báo EU; Admin/Agent cập nhật mật khẩu|
|A2|Mật khẩu CQT hết hạn|Không|Hiển thị trạng thái Mật khẩu hết hạn và cảnh báo|
|A3|Tài khoản bị CQT khóa/ngừng|Không|Dừng, thông báo người dùng liên hệ CQT|
|A4|Không tải được Captcha|Có, tối đa 3 lần|Thử lấy Captcha lại; Proxy chỉ cân nhắc cho lỗi mạng/lấy Captcha, không dùng để né giới hạn|
|A5|OCR nhận diện sai Captcha/CQT từ chối Captcha|Có, tối đa 3 lần trong cùng lượt đăng nhập|Lấy Captcha mới và nhận diện lại|
|A6|Lỗi mạng/Cổng CQT bảo trì/timeout|Có, tối đa 3 lần trong lượt đăng nhập|Mỗi lần cách nhau 5 phút|
|A7|CQT giới hạn truy cập|Có điều kiện|Chờ hết thời gian CQT thông báo; nếu không có thời gian thì dùng tham số Administrator; không đổi IP để vượt giới hạn|

#### B\. Đồng bộ dữ liệu/chunk

|Mã|Loại lỗi|Tự động thử lại|Cách xử lý|
|---|---|---|---|
|B1|Lỗi kết nối tạm thời, timeout, lỗi 5xx|Có, tối đa 3 lần|Quét lại sau 5 phút|
|B2|CQT trả sai loại dữ liệu|Có, tối đa 3 lần|Xếp cùng nhóm lỗi tạm thời B1|
|B3|Lỗi phiên/token hết hạn|Chỉ sau khi có phiên hợp lệ|Nếu bật tự đăng nhập, thực hiện đăng nhập; thành công thì quét lại với bộ đếm mới; thất bại thì giữ trạng thái lỗi/chưa kết nối|
|B4|CQT giới hạn truy cập|Có điều kiện|Chờ hết thời gian giới hạn; ưu tiên thời gian CQT trả về, nếu không có thì dùng tham số Administrator|
|B5|Hết bản quyền/quota|Không|Dừng, giữ dữ liệu đã tải; mua thêm bản quyền thì tiếp tục ở lượt kế tiếp|
|B6|Lỗi nội bộ xử lý/lưu dữ liệu|Không tự động|Ghi log, hiển thị lỗi và cho phép người dùng có quyền thử lại thủ công|



