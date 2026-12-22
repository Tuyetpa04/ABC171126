# BRD \- SYNC 

# BUSINESS REQUIREMENT DOCUMENT \(BRD\) – mSMI v2\.0

## Module SYNC – Đồng bộ dữ liệu từ cơ quan thuế

|**XEM XÉT VÀ PHÊ DUYỆT**|||
|---|---|---|
||**Tên và chức vụ**|**Ngày**|
|Tạo bởi|BA|08/12/2026|
|Xét duyệt bởi|||

|**NỘI DUNG SỬA ĐỔI** \(M \- Mới, S \- Sửa, X \- Xóa\)|||||
|---|---|---|---|---|
|**Ngày**|**M/S/X**|**Nội dung sửa đổi**|**Người sửa đổi**|**Phiên bản**|
|08/12/2026|M|Dựng BRD module SYNC từ tài liệu Định hướng tách module SYNC \(07/12/2026\) và BRD/FS của INVOIC, TAXACC, RISK, TBSS|BA|v0\.1 – Draft|

---

## 1\. Căn cứ pháp lý \& Bối cảnh kinh doanh

### 1\.1 Căn cứ pháp lý \& tài liệu

- **Tài liệu Định hướng tách module SYNC – mSMI 2\.0** \(07/12/2026\): căn cứ chính về vai trò, phạm vi POC và ranh giới trách nhiệm\.

- **Luật Quản lý thuế số 108/2025/QH15, Nghị định 254/2026/NĐ\-CP và Thông tư 91/2026/TT\-BTC**: Quy định về hóa đơn điện tử, hóa đơn điện tử khởi tạo từ máy tính tiền, nội dung, định dạng, quản lý và xử lý hóa đơn điện tử\.

- **Quyết định 1233/QĐ\-CT ngày 27/08/2026**: Quy định về thành phần dữ liệu nghiệp vụ hóa đơn, chứng từ điện tử và phương thức truyền nhận với cơ quan thuế; là căn cứ kỹ thuật để xử lý dữ liệu hóa đơn điện tử XML\.

- **Mẫu 04/SS\-HĐĐT tại Phụ lục III ban hành kèm Thông tư 91/2026/TT\-BTC**: Mẫu thông báo hóa đơn điện tử đã lập sai; là căn cứ đối với dữ liệu thông báo sai sót 04/SS mà SYNC đồng bộ\.

- **Cổng Hóa đơn điện tử Tổng cục Thuế** \(hoadondientu\.gdt\.gov\.vn\): nguồn dữ liệu hóa đơn và 04/SS\.

### 1\.2 Bối cảnh \& Giá trị mang lại

|**Yếu tố**|**Nội dung chi tiết**|
|---|---|
|**Bối cảnh \(Context\)**|Chức năng đồng bộ đang được mô tả rải rác ở nhiều module: TAXACC, INVOIC, RISK, TBSS\. Việc quản lý đồng bộ, theo dõi tiến độ/lịch sử và nghiệp vụ tài khoản kết nối chưa được phân định rõ\. SYNC được tách thành module độc lập để làm đầu mối điều phối và quản trị hoạt động đồng bộ\. SYNC không gộp mọi nghiệp vụ đồng bộ thành một quy trình duy nhất: mỗi nhóm dữ liệu vẫn có pipeline và quy tắc riêng\.|
|**Nhu cầu của Doanh nghiệp \(Business Needs\)**|**1\. Một đầu mối đồng bộ:** tiếp nhận yêu cầu thủ công và tự động, tạo và điều phối job\.<br>**2\. Đồng bộ đúng và an toàn:** chạy lại không tạo dữ liệu trùng, không ghi đè dữ liệu người dùng\.<br>**3\. Minh bạch:** xem trạng thái, tiến độ, kết quả, số hóa đơn thiếu chi tiết/XML/không tải được, lịch sử và lỗi\.<br>**4\. Liên thông:** thông báo cho INVOIC, RISK, TBSS khi có dữ liệu mới\.<br>**5\. Vận hành và kiểm soát tải:** hàng đợi, ưu tiên, giới hạn đồng thời, throttle, hạn mức hóa đơn\.|
|**Giá trị mang lại \(Values\)**|**1\.** Tách rõ trách nhiệm: nghiệp vụ ở module nghiệp vụ, điều phối ở SYNC\.<br>**2\.** Giảm bỏ sót dữ liệu: chunk lỗi không làm mất kết quả chunk khác, mốc đồng bộ không nhảy qua khoảng lỗi\.<br>**3\.** Dễ mở rộng: thêm nhóm dữ liệu mới bằng pipeline riêng mà không đổi lớp điều phối\.|

---

## 2\. Phạm vi hệ thống

Phạm vi hiện tại là **POC**, tập trung vào các luồng phục vụ nghiệp vụ hóa đơn: INVOIC, TAXACC, RISK, TBSS\.

### 2\.1 Trong phạm vi triển khai \(In Scope\)

|**STT**|**Nhóm chức năng**|**Tên chức năng triển khai**|**Mục đích**|
|---|---|---|---|
|1|**Tiếp nhận yêu cầu**|\- Tiếp nhận yêu cầu đồng bộ thủ công qua API<br>\- Tiếp nhận yêu cầu tự động từ lịch hoặc tác nhân hệ thống<br>\- Kiểm tra kỹ thuật và trùng lặp|Một đầu mối khởi tạo job|
|2|**Đồng bộ dữ liệu hóa đơn**|\- Danh sách và chi tiết hóa đơn<br>\- Bổ sung chi tiết/XML theo hóa đơn|Đưa dữ liệu hóa đơn về hệ thống|
|3|**Đồng bộ thông báo 04/SS**|\- Lưu dữ liệu thô thông báo 04/SS|Cung cấp dữ liệu cho TBSS|
|4|**Quản lý lịch đồng bộ**|\- Lập lịch, tạo job tự động<br>\- Bù đồng bộ khi cấu hình thay đổi|Tự động hóa thu thập|
|5|**Theo dõi**|\- Trạng thái, tiến độ<br>\- Lịch sử, nhật ký|Minh bạch kết quả|
|6|**Quản lý lỗi**|\- Ghi nhận, phân loại lỗi|Hỗ trợ tra soát và xử lý|

### 2\.2 Ngoài phạm vi triển khai \(Out of Scope\)

- **Phân tích chi tiết và triển khai pipeline TNCN, MTAX** và các luồng khác chưa phục vụ POC hóa đơn\. Khi mở rộng, mỗi nhóm phải có phân tích và pipeline riêng, không mặc định dùng lại pipeline hóa đơn\.

- **MAILBX** \(đồng bộ/bóc tách hóa đơn từ email\) và **nguồn dữ liệu tham chiếu của RISK** \(danh sách 1\.500 DN, tình trạng MST\)\.

- **Quản lý tài khoản, xác thực, phiên CQT, tự đăng nhập, cảnh báo kết nối, cấu hình luồng và ngày bắt đầu** → `TAXACC`\.

- **Kiểm tra điều kiện nghiệp vụ trước khi đồng bộ thủ công** \(quyền trên MST, khoảng ngày, luồng bật, phiên kết nối, hóa đơn thiếu chi tiết\) → module nghiệp vụ gọi SYNC \(INVOIC, TBSS\)\.

- **Hiển thị trạng thái, tiến độ, kết quả đồng bộ trên giao diện** → INVOIC, TBSS\.

 - **Lấy PDF từ nhà cung cấp, tra cứu hóa đơn để xem/in/tải, PDF nhà cung cấp do người dùng cập nhật và dữ liệu người dùng trên hóa đơn** (nhãn, ghi chú, tệp đính kèm) → `INVOIC`. SYNC xử lý thông tin liên kết giữa các hóa đơn và ngày kê khai trong quá trình đồng bộ theo SYNC-BR-025 và SYNC-BR-026. Trường `hide_status` do INVOIC quyết định và cập nhật; SYNC không tạo, thay đổi hoặc ghi đè trường này.

- Liên kết thông báo 04/SS với hóa đơn: TBSS\.

- **Logic chấm và lịch kiểm tra rủi ro** → `RISK`\.

- Các điểm khởi tạo đồng bộ ở REPORT \(Bảng kê, Tờ khai 01/GTGT\) và màn TNCN\.

---

## 3\. Thuật ngữ / Từ viết tắt

|**Thuật ngữ**|**Giải thích**|
|---|---|
|SYNC|Module quản lý và điều phối tập trung hoạt động đồng bộ dữ liệu của mSMI|
|Pipeline|Quy trình đồng bộ dữ liệu cho một đối tượng hoặc nhóm dữ liệu, bao gồm các bước xử lý được tổ chức theo trình tự hoặc quan hệ phụ thuộc, với quy tắc lấy dữ liệu, chuẩn hóa, kiểm tra, lưu trữ và xử lý lỗi tương ứng\.|
|Flow<br>|Luồng xử lý cụ thể thuộc Pipeline, thực hiện một hướng hoặc một nghiệp vụ đồng bộ nhất định, có thể bao gồm nhiều bước xử lý tuần tự và được thực thi độc lập hoặc song song với Flow khác\.|
|Job \(execution\)|Lượt thực thi đồng bộ, có tham số, trạng thái, tiến độ, vòng đời riêng|
|Trigger|Sự kiện khởi tạo job: thao tác người dùng, lịch tự động, event|
|Chunk|Khoảng ngày con tối đa 31 ngày lịch khi khoảng đồng bộ dài hơn|
|Pha|Giai đoạn xử lý trong pipeline hóa đơn: danh sách/tiêu đề, chi tiết dòng hàng, XML|
|Worker|Thành phần thực thi pipeline|
|Checkpoint / `last_sync_date`|Mốc đồng bộ tự động thành công liên tục gần nhất, lưu theo tài khoản, luồng, pha|
|Event|Thông báo bất đồng bộ sau khi dữ liệu được ghi nhận|
|Vùng dữ liệu nguồn|Dữ liệu lấy từ CQT do SYNC ghi; khác vùng dữ liệu người dùng/nghiệp vụ|
|MTT / SCO|Hóa đơn khởi tạo từ máy tính tiền;|
|Cổng HĐĐT, CQT, MST|Cổng Hóa đơn điện tử Tổng cục Thuế; Cơ quan thuế; Mã số thuế|
|EU|Người dùng cuối \(Admin, Agent, kế toán viên\)|
|Throttle|Giới hạn tốc độ/tần suất gọi Cổng HĐĐT|
|`LIMIT` / `QUOTA_EXCEEDED`|Cổng HĐĐT giới hạn truy cập / hết hạn mức hóa đơn|
|Bộ khóa hóa đơn|MST người bán \+ ký hiệu mẫu số \+ ký hiệu hóa đơn \+ số hóa đơn|
|Idempotency|Chạy lại không tạo dữ liệu trùng|

---

## 4\. Luồng nghiệp vụ

### 4\.1 Luồng xử lý tổng quát

|**Bước**|**Nội dung**|
|---|---|
|1\. Phát sinh trigger|Thao tác người dùng qua module nghiệp vụ \(API\), lịch tự động do SYNC quản lý, hoặc event từ module khác|
|2\. Tiếp nhận và kiểm tra|SYNC xác định pipeline, flow, kiểm tra kỹ thuật, trùng lặp đồng bộ, khóa job\. Điều kiện nghiệp vụ đã do module nghiệp vụ kiểm tra trước khi gọi|
|3\. Tạo job|Lưu tham số, trạng thái ban đầu; trả mã tham chiếu cho bên gọi qua API|
|4\. Thực thi flow|Worker chạy flow theo trang/chunk/pha; lấy phiên kết nối từ TAXACC khi cần|
|5\. Ghi nhận kết quả|Cập nhật dữ liệu vùng nguồn theo quy tắc; lưu checkpoint, tiến độ, số lượng, lỗi\. Chunk nào xong thì cập nhật kết quả chunk đó ngay|
|6\. Thông báo sau xử lý|Sau commit, phát event cho INVOIC/RISK/TBSS|
|7\. Kết thúc hoặc tiếp tục|Job hoàn tất, hoàn tất một phần, chờ thử lại, chờ phiên hoặc thất bại|

### 4\.2 Vòng đời job

|**Trạng thái**|**Ý nghĩa**|
|---|---|
|Đã tiếp nhận|Job đã tạo, chờ hàng đợi|
|Đang chạy|Worker đang thực thi|
|Chờ phiên|Phiên CQT hết hạn; chờ TAXACC có phiên hợp lệ|
|Chờ thử lại|Lỗi tạm thời, chờ lượt retry|
|Hoàn tất|Mọi chunk/pha thành công|
|Hoàn tất một phần|Có chunk thành công và có chunk lỗi hoặc chưa hoàn tất|
|Thất bại|Không có chunk nào thành công hoặc hết lượt thử lại|

### 4\.3 Ranh giới trách nhiệm

|**Module**|**Trách nhiệm**|
|---|---|
|**SYNC**|Tiếp nhận trigger; tạo và điều phối job; lịch, hàng đợi, ưu tiên, đồng thời, throttle; trạng thái, tiến độ, retry, checkpoint; lịch sử và log; gọi nguồn lấy dữ liệu; thực thi pipeline; chuẩn hóa và lưu dữ liệu hóa đơn, bao gồm thông tin liên kết hóa đơn và ngày kê khai; tính hạn mức theo hóa đơn; phát event sau commit|
|**TAXACC**|Tài khoản, xác thực, phiên, tự đăng nhập, cảnh báo kết nối, cấu hình luồng và ngày bắt đầu; cung cấp phiên hợp lệ và cấu hình cho SYNC|
|**INVOIC**|Kiểm tra điều kiện nghiệp vụ rồi gọi SYNC; hiển thị trạng thái, thống kê thiếu; quản lý dữ liệu người dùng; quyết định và cập nhật trạng thái ẩn/hiện cảnh báo (`hide_status`); PDF nhà cung cấp|
|**TBSS**|Kiểm tra điều kiện rồi gọi SYNC; liên kết 04/SS vói hoa đơn, hiển thị, in 04/SS|
|**RISK**|Nhận event; tự quyết kiểm tra ngay hoặc theo lịch riêng; ghi kết quả rủi ro|

---

## 5\. Danh sách Use Case \& Yêu cầu chức năng

|**Mã UC**|**Use Case**|**Mã FR**|**Yêu cầu chức năng**|**Mô tả**|**Ưu tiên**|
|---|---|---|---|---|---|
|SYNC\-UC\-001|Tiếp nhận yêu cầu đồng bộ|SYNC\-FR\-001|Tiếp nhận yêu cầu đồng bộ thủ công|Nhận yêu cầu qua API từ module nghiệp vụ\.|Must|
|||SYNC\-FR\-002|Tiếp nhận yêu cầu đồng bộ tự động|Tiếp nhận yêu cầu từ lịch hoặc tác nhân tự động \(lịch, bù đồng bộ, 04/SS sau hóa đơn\)|Must|
|SYNC\-UC\-002|Đồng bộ dữ liệu hóa đơn|SYNC\-FR\-003|Đồng bộ danh sách và chi tiết hóa đơn|Đồng bộ theo luồng bán ra, mua vào, bán ra MTT, mua vào MTT\. |Must|
|||SYNC\-FR\-004|Đồng bộ bổ sung dữ liệu hóa đơn<br>|Tải bổ sung chi tiết/XML theo hóa đơn, ưu tiên cao\. |Must|
|SYNC\-UC\-003|Đồng bộ dữ liệu thông báo 04/SS|SYNC\-FR\-005|Đồng bộ dữ liệu thông báo 04/SS|Đồng bộ thông báo vào vùng nguồn của TBSS\. |Must|
|SYNC\-UC\-004|Quản lý cấu hình và lịch đồng bộ|SYNC\-FR\-006|Quản lý cấu hình đồng bộ theo đối tượng|Admin SYNC cấu hình riêng lịch đồng bộ tự động từng đối tượng \(hóa đơn, 04/SS,\.\.\.\)|Must <br>|
|||SYNC\-FR\-007|Lập lịch và khởi tạo job đồng bộ tự động|Scheduler tạo job theo cấu hình đối tượng; lấy tài khoản đủ điều kiện từ TAXACC;  04/SS chạy sau job hóa đơn hoàn tất hoặc hoàn tất một phần|Must|
|||SYNC\-FR\-008|Bù đồng bộ khi thay đổi cấu hình|Nhận cấu hình ngày thay đổi đã xác nhận từ TAXACC, tạo job bù theo phạm vi xác định|Should|
|SYNC\-UC\-005|Theo dõi và xử lý lỗi đồng bộ|SYNC\-FR\-009|Tra cứu lịch sử và nhật ký đồng bộ|Lọc theo tài khoản, đối tượng, phương thức, thời gian; xem trigger, chunk, pha, trạng thái, tiến độ, nguyên nhân lỗi; Admin xem toàn hệ thống|Must|

---

## 6\. Quy tắc nghiệp vụ \(Business Rules\)

|**Mã BR**|**Quy tắc nghiệp vụ**|
|---|---|
|SYNC\-BR\-001|**Vai trò SYNC\.** SYNC là đầu mối tiếp nhận yêu cầu, tạo và điều phối job, quản lý lịch, hàng đợi, ưu tiên, trạng thái, tiến độ, retry, checkpoint, lịch sử và log\. SYNC không gộp mọi nghiệp vụ đồng bộ thành một quy trình: mỗi loại dữ liệu có pipeline riêng về nguồn, xác thực, phân trang, thứ tự pha, chuẩn hóa, khóa định danh, merge, lưu trữ, lỗi nghiệp vụ và điều kiện hoàn tất\.|
|SYNC\-BR\-002|**Phạm vi dữ liệu POC\.** <br>- Pipeline hóa đơn \(4 flow độc lập: bán ra, mua vào, bán ra MTT, mua vào MTT\) bổ sung chi tiết/XML theo hóa đơn <br>- Pipeline 04/SS: 1 flow đồng bộ thông báo sai sót\.<br>- TNCN, MTAX và nhóm khác ngoài POC; khi mở rộng phải có pipeline/flow riêng, không mặc định tái sử dụng pipeline/flow hóa đơn\.|
|SYNC\-BR\-003|**Ranh giới kiểm tra điều kiện\.** Module nghiệp vụ \(INVOIC, TBSS\) kiểm tra điều kiện nghiệp vụ rồi mới gọi SYNC: quyền trên MST, khoảng ngày \(không tương lai, từ ngày ≤ đến ngày, không trước ngày bắt đầu của luồng\), luồng đang bật, phiên kết nối, hóa đơn thực sự thiếu chi tiết\. Cấu hình luồng và ngày bắt đầu do TAXACC sở hữu; module nghiệp vụ đọc qua TAXACC\. SYNC chỉ kiểm tra kỹ thuật \(pipeline được hỗ trợ, tham số đúng cấu trúc\), trùng lặp và khóa job; SYNC không kiểm tra lại điều kiện nghiệp vụ\.|
|SYNC\-BR\-004|**Trùng lặp đồng bộ\.** Yêu cầu cùng tài khoản \+ flow \+ khoảng ngày với job đang chạy hoặc đang chờ bị chặn, SYNC trả mã job hiện có\. Giới hạn mỗi queue chỉ có một job chạy tại một thời điểm áp dụng ở bước thực thi, không áp dụng ở bước tiếp nhận; khóa phiên có thời hạn\. Yêu cầu thủ công và tải bổ sung khi luồng đang có job khác được xếp hàng theo mức ưu tiên \(SYNC\-BR\-013\); tải bổ sung ưu tiên cao chỉ được xếp đầu hàng đợi, không chạy xen khi luồng đang có job khác\. Yêu cầu tự động gặp luồng đang có job thì bỏ lượt; lượt sau chạy lại theo checkpoint\. Khóa chunk theo tổ hợp tài khoản, luồng, pha, ngày bắt đầu, ngày kết thúc\.|
|SYNC\-BR\-005|**Trùng lặp hóa đơn\.** Mỗi hóa đơn duy nhất theo bộ khóa: MST người bán \+ ký hiệu mẫu số \+ ký hiệu hóa đơn \+ số hóa đơn \(chuẩn hóa, bỏ số 0 đầu\)\. Hóa đơn thiếu MST người bán hoặc số hóa đơn bị từ chối và ghi log lỗi\. Đồng bộ lại cập nhật theo bộ khóa, không tạo bản ghi trùng\.|
|SYNC\-BR\-006|**Phân vùng dữ liệu và quyền ghi\.** SYNC được ghi vùng dữ liệu nguồn của hóa đơn (header, chi tiết, trạng thái, tài nguyên nguồn như XML) và các thông tin được xác định trong quá trình xử lý dữ liệu nguồn, gồm thông tin liên kết giữa các hóa đơn và ngày kê khai theo căn cứ/cấu hình nghiệp vụ được cung cấp\. Khi đồng bộ lại, SYNC cập nhật các trường thuộc phạm vi SYNC quản lý theo dữ liệu nguồn và quy tắc tương ứng\. SYNC không ghi đè dữ liệu người dùng/nghiệp vụ do module khác quản lý, gồm nhãn, ghi chú, tệp đính kèm, PDF nhà cung cấp do người dùng cập nhật và trạng thái ẩn/hiện cảnh báo `hide_status`\. `hide_status` do INVOIC quyết định và cập nhật; SYNC không tạo, thay đổi hoặc ghi đè trường này\. SYNC không ghi kết quả RISK hoặc dữ liệu quản lý tài khoản TAXACC\.|
|SYNC\-BR\-007|**Đồng bộ**** hóa đơn\.** Gồm tải danh sách/tiêu đề, tải chi tiết dòng hàng và tải XML\. |
|SYNC\-BR\-008|**Chunk\.** Khoảng ngày dài hơn 31 ngày được chia thành các chunk liên tiếp, mỗi chunk tối đa 31 ngày lịch\. Cấu hình chunk không làm đổi khoảng ngày đã yêu cầu; không cảnh báo chỉ vì khoảng ngày vượt 30 hoặc 31 ngày\.|
|SYNC\-BR\-009|**Cập nhật kết quả theo chunk\.** Chunk nào hoàn tất thì cập nhật kết quả chunk đó ngay, không chờ các chunk còn lại\. Không kết luận cả job thành công chỉ vì một chunk thành công; lỗi một chunk không làm mất kết quả chunk khác\. Khi job kết thúc, SYNC thông báo kết quả và thống kê số hóa đơn thiếu chi tiết, thiếu XML, không tải được; module nghiệp vụ hiển thị\.|
|SYNC\-BR\-010|**Checkpoint\.** Lần tự động đầu tiên của một luồng lấy từ ngày bắt đầu của luồng \(do TAXACC cấu hình\); các lần sau tiếp tục từ `last_sync_date` của đúng tài khoản, luồng, pha\. Đồng bộ thủ công không cập nhật `last_sync_date`\. Mốc chỉ tiến đến chunk thành công liên tục cuối cùng, không nhảy qua khoảng lỗi\. Có cửa sổ quét lùi ngày để bắt hóa đơn cập nhật muộn, bị điều chỉnh, hủy, thay thế \(số ngày do Admin SYNC cấu hình theo đối tượng\)\.|
|SYNC\-BR\-011|**Hạn mức bản quyền\.** Hạn mức chỉ tính theo hóa đơn \(không tính 04/SS\), do SYNC kiểm tra và tính\. Mỗi hóa đơn theo bộ khóa chỉ tính một lần\. Hết hạn mức \(`QUOTA_EXCEEDED`\) thì dừng phần chưa tải, giữ phần đã tải, không tự thử lại; lượt kế tiếp tự tiếp tục sau khi có thêm hạn mức\. |
|SYNC\-BR\-012|**Hàng đợi\.** Thứ tự ưu tiên: <br>\(1\) tải chi tiết theo nhu cầu người dùng; <br>\(2\) đồng bộ thủ công; <br>\(3\) đồng bộ tự động theo job; <br>\(4\) quét lại bản ghi lỗi\. <br>Tải bổ sung được xếp đầu hàng đợi nhưng không chạy xen khi luồng đang có job khác\. SYNC chia lượt giữa các tài khoản\. |
|SYNC\-BR\-013|**Lịch tự động\.** Admin SYNC cấu hình đồng bộ tự động riêng cho từng đối tượng \(hóa đơn, 04/SS,\.\.\.\); tài khoản CQT không có lịch riêng\. Job chỉ lấy tài khoản còn phiên hợp lệ và có luồng đang bật theo cấu hình TAXACC, kể cả tài khoản đang ẩn\. Tắt bật đồng bộ tự động của một đối tượng thì Scheduler không tạo job cho đối tượng đó\.|
|SYNC\-BR\-014|**Chạy bù\.** Khi TAXACC xác nhận cấu hình đồng bộ thay đổi \(bật đồng bộ, lùi ngày bắt đầu về trước mốc đã xử lý\), SYNC tạo job bù theo phạm vi và điều kiện được xác định\. TAXACC sở hữu cấu hình; SYNC không tự thay đổi cấu hình\.|
|SYNC\-BR\-015|**04/SS\.** Đồng bộ tự động sau khi job hóa đơn hoàn tất hoặc hoàn tất một phần; đồng bộ thủ công theo người yêu cầu qua TBSS\. SYNC lưu toàn bộ thông báo \(XML gốc, MST gửi, danh sách hóa đơn, trạng thái CQT\), không thực hiện liên kết hóa đơn dựa trên khóa \(MST bán, Mẫu số HĐ,Ký hiệu HĐ, Số HĐ\)\. Đồng bộ lại không tạo thông báo trùng dựa trên khóa \(MST \+ Mã thông báo\); cập nhật trạng thái CQT nếu thay đổi\.|
|SYNC\-BR\-016|**Phiên CQT\.** SYNC lấy phiên hợp lệ từ TAXACC qua API, không nhận thông tin xác thực thô\. Phiên hết hạn trong lúc chạy thì job chuyển sang chờ phiên; chỉ tiếp tục khi có phiên hợp lệ\. Xác thực, tự đăng nhập, chính sách thử lại đăng nhập thuộc TAXACC\. INVOIC chỉ hiển thị hướng dẫn dựa trên trạng thái job, không tự xử lý phiên\.|
|SYNC\-BR\-017|**Thử lại\.** Áp dụng bảng chính sách tại mục 8\.2\. `LIMIT` \(CQT giới hạn truy cập\) được phân biệt với `QUOTA_EXCEEDED`\.|
|SYNC\-BR\-018|**Event\.** Chỉ phát sau khi dữ liệu commit thành công\. Event mang định danh và metadata cần thiết, không nhất thiết mang toàn bộ payload; module nhận tự quyết định đọc lại dữ liệu và tự tổ chức xử lý \(RISK tự quyết kiểm tra ngay hoặc theo lịch riêng\)\. |
|SYNC\-BR\-019|**Idempotency\.** Mỗi flow xác định khóa định danh, quy tắc chống trùng, checkpoint và xử lý lỗi riêng; retry và chạy lại không tạo bản ghi trùng; job bị gián đoạn chạy tiếp được\.|
|SYNC\-BR\-020|**Lịch sử và log\.** Mỗi yêu cầu là một trigger; kết quả ghi ở cấp chunk và pha\. Ghi phương thức tự động hoặc thủ công\. Không ghi mật khẩu hoặc token vào log\.|
|SYNC\-BR\-021|**Phân quyền\.** Admin SYNC, Agent, kế toán viên đều xem trạng thái, lịch sử, tạo job \(qua module nghiệp vụ\)\. Cấu hình đồng bộ theo đối tượng và giám sát toàn hệ thống chỉ Admin SYNC\. Ma trận tại mục 8\.1\.|
|SYNC\-BR\-022|**Vòng đời job**\. Mỗi job, chunk, pha có trạng thái: Đã tiếp nhận, Đang chạy, Chờ phiên, Chờ thử lại, Hoàn tất, Hoàn tất một phần, Thất bại\. Không kết luận Hoàn tất khi còn chunk hoặc pha lỗi hoặc chưa xong\. Job gián đoạn chạy tiếp được, không bỏ sót phần chưa xử lý\. |
|SYNC\-BR\-023|**Trạng thái và tiến độ cho module nghiệp vụ\.** SYNC cung cấp qua API: trạng thái và tiến độ theo job, chunk; trạng thái từng hóa đơn của job tải bổ sung; khi job kết thúc, thống kê số hóa đơn thiếu chi tiết, thiếu XML, không tải được; nguyên nhân lỗi\. Module nghiệp vụ chịu trách nhiệm hiển thị; SYNC không hiển thị trên giao diện nghiệp vụ\.|
|SYNC\-BR\-024|**Ghi nhận và phân loại lỗi\.** Lỗi được ghi theo chunk kèm mã lỗi, nhóm lỗi, nguyên nhân hiển thị được, thời điểm, số lần thử\. Nhóm lỗi: tạm thời \(kết nối, timeout, 5xx\); CQT trả sai loại dữ liệu; phiên; giới hạn truy cập \(LIMIT\); hết hạn mức \(QUOTA\_EXCEEDED\); nội bộ xử lý hoặc lưu; dữ liệu hóa đơn không hợp lệ \(thiếu MST người bán hoặc số hóa đơn\)\. Lỗi không phân loại được xếp vào lỗi nội bộ\.|
|SYNC\-BR\-025|**Nhận diện và lưu liên kết hóa đơn\.** Trong quá trình đọc, phân tích và chuẩn hóa dữ liệu hóa đơn từ CQT, SYNC nhận diện thông tin về hóa đơn liên quan có trong dữ liệu nguồn, chuẩn hóa thông tin định danh và lưu quan hệ tương ứng với hóa đơn hiện tại\. SYNC không suy đoán quan hệ khi thiếu căn cứ\. Nếu hóa đơn liên quan chưa tồn tại, SYNC vẫn lưu thông tin định danh/quan hệ lấy được để đối chiếu khi hóa đơn liên quan được đồng bộ sau\.|
|SYNC\-BR\-026|**Xác định và lưu ngày kê khai\.** Trong quá trình xử lý dữ liệu hóa đơn, SYNC xác định ngày kê khai theo căn cứ/cấu hình nghiệp vụ được cung cấp, chuẩn hóa và lưu cùng dữ liệu hóa đơn\. Khi đồng bộ lại, SYNC không ghi đè giá trị ngày kê khai do người dùng hoặc module nghiệp vụ chủ động chỉnh sửa/xác nhận, nếu hệ thống cho phép chỉnh sửa/xác nhận trường này\.|

---

## 7\. Tài liệu liên quan

|**Tài liệu**|**Ghi chú**|
|---|---|
|FS\-SYNC v0\.1|Đặc tả chức năng chi tiết của module, viết theo BRD này|
|Định hướng tách module SYNC – mSMI 2\.0 \(07/12/2026\)|Căn cứ vai trò SYNC, pipeline, tích hợp \(T1–T6, I1–I7, B1–B5, R1–R2\)|
|BRD/FS\-TAXACC|Nguồn của FR\-007 đến FR\-010, BR\-007 đến BR\-018 được chuyển sang SYNC; bảng chính sách thử lại 8\.2\.B|
|BRD/FS\-INVOIC|Đồng bộ chi tiết theo nhu cầu, tải hàng loạt, khóa định danh, bảo toàn dữ liệu kế toán|
|BRD/FS\-TBSS|Đồng bộ 04/SS, phân loại chiều, liên kết hóa đơn gốc|
|BRD/FS\-RISK|Kiểm tra sau đồng bộ, nhận event|
|HDSD mSMI v1|Hiện trạng đồng bộ, lịch sử \(chưa đối chiếu trong bản này\)|

---

## 8\. Phụ lục

### 8\.1 Ma trận phân quyền 

|**Thao tác**|**Admin SYNC**|**Agent**|**Kế toán viên**|
|---|---|---|---|
|Xem trạng thái, tiến độ job \(tài khoản được gán\)|✓|✓|✓|
|Xem lịch sử, nhật ký \(tài khoản được gán\)|✓|✓|✓|
|Tạo yêu cầu đồng bộ \(qua module nghiệp vụ, module nghiệp vụ kiểm tra quyền\)|✓|✓|✓|
|Xem lịch sử toàn hệ thống|✓|✗|✗|
|Cấu hình đồng bộ theo đối tượng|✓|✗|✗|

### 8\.2 Bảng chính sách thử lại

|**Mã**|**Loại lỗi**|**Tự động thử lại**|**Cách xử lý**|
|---|---|---|---|
|B1|Lỗi kết nối tạm thời, timeout, 5xx|Có, tối đa 3 lần|Quét lại sau 5 phút|
|B2|CQT trả sai loại dữ liệu|Có, tối đa 3 lần|Xếp cùng nhóm B1|
|B3|Lỗi phiên/token hết hạn|Chỉ sau khi có phiên hợp lệ|Job Chờ phiên; TAXACC xử lý đăng nhập; có phiên thì quét lại với bộ đếm mới|
|B4|CQT giới hạn truy cập \(`LIMIT`\)|Có điều kiện|Chờ theo thời gian CQT trả về|
|B5|Hết hạn mức \(`QUOTA_EXCEEDED`\)|Không|Dừng, giữ dữ liệu đã tải; lượt kế tiếp tiếp tục khi có thêm hạn mức|
|B6|Lỗi nội bộ xử lý/lưu dữ liệu|Không tự động|Ghi log, hiển thị lỗi, thử lại thủ công nếu đủ điều kiện|



