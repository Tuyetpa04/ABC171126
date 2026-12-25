# BRD-TAXACC v0.3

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
|22/11/2026|M|Tạo mới BRD module TAXACC|BA|V0\.1 – Draft|
|11/12/2026|S|- Chuyển đồng bộ tự động/thủ công, lịch sử đồng bộ, quản trị job, throttle, bảng thử lại đồng bộ sang SYNC\. <br>- Thêm UC\-008 Khai báo ngày kê khai<br>- Thêm UC\-009 Tích hợp với SYNC|BA|V0\.2 – Draft|
|25/12/2026|S|- Remap UC-001–007 và BR-001–011 theo DOC-04–07<br>- FR giữ TAXACC-FR-001–010<br>- Tự đăng nhập theo từng tài khoản, Admin/Agent<br>- Sửa ưu tiên FR-006/FR-007 và tham chiếu SYNC|BA|v0.3 – Draft|

---

## 1\. Căn cứ Pháp lý \& Bối cảnh Kinh doanh

### 1\.1 Căn cứ pháp lý \& kỹ thuật

- **Luật Quản lý thuế số 108/2025/QH15, Nghị định 254/2026/NĐ\-CP và Thông tư 91/2026/TT\-BTC** – quy định về quản lý thuế, hóa đơn điện tử và chứng từ điện tử; bao gồm đối tượng sử dụng, nội dung, phương thức lập, quản lý và sử dụng hóa đơn điện tử, trong đó có hóa đơn điện tử khởi tạo từ máy tính tiền\.

- **Quyết định 1233/QĐ\-CT ngày 27/08/2026 của Cục Thuế** – ban hành quy định về thành phần chứa dữ liệu nghiệp vụ hóa đơn, chứng từ điện tử và phương thức truyền nhận với cơ quan thuế\. Đây là căn cứ kỹ thuật về cấu trúc dữ liệu, định dạng XML và phương thức trao đổi dữ liệu hóa đơn điện tử với cơ quan thuế\.

- **Cổng Hóa đơn điện tử của cơ quan thuế** \(`hoadondientu.gdt.gov.vn`\) – nguồn dữ liệu hóa đơn điện tử phục vụ tra cứu và đồng bộ\. Người nộp thuế đăng nhập bằng tài khoản được đăng ký với cơ quan thuế\. 

### 1\.2 Bối cảnh \& Giá trị mang lại

|**Yếu tố**|**Nội dung chi tiết**|
|---|---|
|**Bối cảnh \(Context\)**|Trong mSMI, TAXACC quản lý thông tin tài khoản và phiên xác thực; cung cấp thông tin xác thực cần thiết cho SYNC thực hiện đồng bộ dữ liệu hóa đơn theo quyền của người dùng\.|
|**Nhu cầu của Doanh nghiệp \(Business Needs\)**|**1\. Kết nối tài khoản CQT:** khai báo, kiểm soát và kết nối lại tài khoản Cổng HĐĐT, theo dõi trạng thái kết nối\.<br>**2\. Cấu hình luồng trên từng tài khoản:** 5 luồng bán ra, bán ra MTT, mua vào, mua vào MTT và chứng từ TNCN; mỗi luồng một cờ và một ngày bắt đầu\. <br>**3\. Cảnh báo sớm:** cảnh báo khi mất kết nối hoặc mật khẩu hết hạn\.<br>**4\. Quản lý nhiều tài khoản và phân quyền:** đại lý/kế toán dịch vụ quản lý nhiều MST; kế toán viên chỉ thấy MST được gán\.<br>**5\. Khai báo ngày kê khai:** thiết lập cấu hình ngày kê khai tự động cho hóa đơn đồng bộ về, theo từng tài khoản thuế, để thống kê và báo cáo đúng kỳ kê khai\.<br>**6\. Vận hành kết nối:** Admin/Agent bật/tắt tự đăng nhập riêng cho từng tài khoản CQT\.|
|**Giá trị mang lại \(Values\)**|**1\. Nền tảng cho tự động hóa thu thập hóa đơn:** cung cấp phiên và cấu hình chính xác cho SYNC\.<br>**2\. Giảm bỏ sót dữ liệu:** phát hiện mất kết nối, hết hạn mật khẩu ngay trên màn hình\.<br>**3\. Kê khai đúng kỳ:** hóa đơn đồng bộ về được gán ngày kê khai tự động theo quy tắc đơn vị chọn, không phải gán tay từng hóa đơn\.<br>**4\. Rõ ranh giới trách nhiệm:** TAXACC sở hữu tài khoản/phiên/cấu hình, SYNC sở hữu thực thi đồng bộ\.|

---

## 2\. Phạm vi hệ thống

### 2\.1 Trong phạm vi triển khai \(In Scope\)

|**STT**|**Nhóm chức năng**|**Tên chức năng triển khai**|**Mục đích**|
|---|---|---|---|
|1|**Quản lý tài khoản CQT**|\- Danh sách tài khoản và trạng thái kết nối<br>\- Thêm mới/sửa tài khoản và cấu hình 5 luồng \(cờ, ngày bắt đầu\)<br>\- Đăng nhập lại<br>\- Đăng xuất CQT<br>\- Cấu hình hiển thị tài khoản|Khai báo, kết nối và quản lý tài khoản Cổng HĐĐT theo từng MST|
|2|**Cảnh báo kết nối**|\- Cảnh báo tài khoản mất kết nối<br>\- Cảnh báo mật khẩu hết hạn|Người dùng xử lý kịp thời để không gián đoạn đồng bộ|
|3|**Khai báo ngày kê khai** |\- Danh sách cấu hình ngày kê khai theo tài khoản thuế; tìm kiếm, xem trước<br>\- Khai báo/chỉnh sửa cấu hình cho một hoặc nhiều tài khoản; khôi phục mặc định|Hóa đơn đồng bộ về được tự động gán ngày kê khai theo quy tắc của đơn vị|
|4|**Tích hợp với SYNC** |\- Cung cấp phiên hợp lệ, danh sách tài khoản và cấu hình 5 luồng cho SYNC<br>\- Thông báo SYNC khi cấu hình luồng thay đổi \(để tạo job bù\)|TAXACC là nguồn sự thật về tài khoản/phiên/cấu hình; SYNC thực thi|
|5|**Quản trị kết nối**|\- Bật/tắt tự đăng nhập theo từng tài khoản CQT|Kiểm soát việc tự đăng nhập lại khi phiên hết hạn|

### 2\.2 Ngoài phạm vi triển khai \(Out of Scope\)

- **Đồng bộ tự động và thủ công, hàng đợi, chunk, retry đồng bộ, throttle, giới hạn đồng thời, cửa sổ quét lùi, ****`last_sync_date`****, lịch sử đồng bộ, cấu hình thời gian job, tạm dừng job** → module `SYNC`\. 

- **Kiểm tra điều kiện nghiệp vụ trước khi đồng bộ thủ công, nút "Đồng bộ hóa đơn ngay"** → module nghiệp vụ gọi SYNC \(`INVOIC`, `TBSS`\)\.

- **Xem, lọc, tải, gán nhãn, gán/hủy kê khai thủ công từng hóa đơn** → module `INVOIC`\. TAXACC chỉ sở hữu **cấu hình** ngày kê khai tự động; việc gán vào hóa đơn do SYNC thực hiện\.

- **Bảng kê, tờ khai 01/GTGT** → module `REPORT`\.

- **Đồng bộ hóa đơn qua email** → module `MAILBX`\.

- **Kiểm tra rủi ro MST, blacklist 1\.500 DN** → module `RISK`\.

- **Tài khoản Thuế điện tử \(eTax\) và Dịch vụ công \(DVC\)** → module `MTAX`\.

- **Danh sách, xem và thao tác nghiệp vụ với chứng từ khấu trừ TNCN** → module `TNCN`\. TAXACC chỉ giữ cờ và ngày bắt đầu của luồng TNCN trên tài khoản\. 

- **Thống kê Dashboard**: TAXACC chỉ cung cấp cảnh báo kết nối\.

- **Dịch vụ plugin cục bộ \(SignalR\) và callback Gmail** trên Dashboard\.

- Không thay đổi cơ chế xác thực/hành vi của Cổng HĐĐT phía cơ quan thuế\.

---

## 3\. Thuật ngữ / Từ viết tắt

|**Thuật ngữ**|**Giải thích**|
|---|---|
|TAXACC|Module Kết nối Cơ quan Thuế của mSMI|
|SYNC|Module quản lý và điều phối tập trung hoạt động đồng bộ dữ liệu; lấy phiên và cấu hình luồng từ TAXACC|
|CQT / TCT|Cơ quan thuế / Tổng cục Thuế|
|Cổng HĐĐT|Cổng Hóa đơn điện tử Tổng cục Thuế \(`hoadondientu.gdt.gov.vn`\)|
|Tài khoản CQT|Tài khoản/mật khẩu do cơ quan thuế cấp để đăng nhập Cổng HĐĐT; mSMI lưu để đăng nhập thay mặt người dùng|
|Tài khoản thuế|Cách gọi của HDSD v1 cho tài khoản CQT/MST được quản lý trong mSMI; dùng trong màn Khai báo ngày kê khai|
|MST|Mã số thuế|
|Retry\-After|Thông tin do máy chủ trả về trong HTTP Response, chỉ định khoảng thời gian hoặc thời điểm mà client cần chờ trước khi gửi lại yêu cầu\.|
|Luồng đồng bộ / Nhóm cấu hình|5 luồng: bán ra, bán ra MTT, mua vào, mua vào MTT, TNCN; mỗi luồng một cờ và một ngày bắt đầu trên tài khoản|
|Ngày bắt đầu đồng bộ|Mốc ngày lập sớm nhất cần đồng bộ của một luồng; do TAXACC lưu, SYNC đọc|
|Token|Phiên đăng nhập hợp lệ của tài khoản với Cổng HĐĐT; có token thì coi là đã kết nối|
|MTT / SCO|Hóa đơn khởi tạo từ máy tính tiền|
|Kê khai / Ngày kê khai|Việc chốt hóa đơn vào kỳ tính thuế để đưa vào bảng kê, tờ khai 01/GTGT|
|Khai báo ngày kê khai|Chức năng thiết lập cấu hình để hóa đơn đồng bộ về được tự động gán ngày kê khai|
|Cấu hình ngày kê khai|Bộ quy tắc gồm: cờ Tự động thêm ngày kê khai, Tên cấu hình, và bảng quy tắc "ngày kê khai theo" cho từng tổ hợp loại hóa đơn × có mã/không mã × mua vào/bán ra|
|Ngày kê khai theo|Căn cứ ngày để gán ngày kê khai: Ngày lập, Ngày cấp mã, Ngày ký|
|EU \(End User\)|Người dùng cuối của mSMI|
|Administrator / Admin|Quản trị viên \(Admin đơn vị và Admin hệ thống theo ngữ cảnh\)|
|Agent|Người dùng đại lý/kế toán dịch vụ được quản lý các tài khoản CQT thuộc phạm vi khách hàng được phân công|
|License / Bản quyền|Hạn mức số lượng hóa đơn/thời hạn sử dụng gắn với tài khoản mSMI|

---

## 4\. Luồng nghiệp vụ

### 4\.1 Luồng tổng quan

```mermaid
flowchart TD
    A([Admin/Agent thêm/sửa tài khoản CQT]) --> B[Lưu tài khoản và cấu hình 5 luồng]
    B --> C[Đăng nhập Cổng HĐĐT]
    C --> D{Đăng nhập thành công?}
    D -->|Có| E[Tài khoản có phiên hợp lệ]
    D -->|Không| F[Ghi nhận lỗi và thông báo EU]
    B -->|Cấu hình luồng thay đổi| N[Thông báo SYNC]
    N --> O[SYNC xem xét tạo job bù]
    E --> G[Cung cấp phiên và cấu hình cho SYNC qua API]
    G --> H[SYNC tạo job, thực thi đồng bộ]
    H --> I[Hóa đơn về INVOIC / RISK]
    E -.->|Phiên hết hạn| S{Tài khoản có bật tự đăng nhập?}
    S -->|Có| T[Thực hiện chính sách tự đăng nhập]
    S -->|Không| F
    T --> D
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
|TAXACC-UC-001|Quản lý danh sách tài khoản CQT|TAXACC-FR-001|Quản lý danh sách tài khoản CQT|Hiển thị tài khoản trong phạm vi phân quyền, trạng thái kết nối và cấu hình 5 luồng; thông tin đồng bộ gần đây đọc từ SYNC; tài khoản ẩn không xuất hiện trong danh sách thông thường|Must|Màn hình danh sách, phân quyền, quy tắc trạng thái|
|TAXACC-UC-002|Khai báo và cập nhật tài khoản CQT|TAXACC-FR-002|Khai báo và cập nhật tài khoản CQT|Chỉ Admin/Agent được thêm và sửa tài khoản\. Form có mật khẩu, cờ và ngày bắt đầu riêng cho 5 luồng\. Khi cấu hình luồng mở rộng phạm vi dữ liệu, thông báo SYNC\. TAXACC không tạo job\. Kế toán viên không thêm và không sửa tài khoản|Must|Form, validation, lưu thông tin bảo mật, cấu hình luồng, thông báo SYNC|
|TAXACC-UC-003|Quản lý kết nối tài khoản CQT|TAXACC-FR-003|Đăng nhập lại tài khoản CQT|Cho phép người có quyền yêu cầu đăng nhập lại bằng mật khẩu đã lưu; chỉ Admin/Agent được cập nhật mật khẩu mới; chỉ xác nhận kết nối khi có phiên hợp lệ|Must|Đăng nhập CQT, quản lý phiên, chính sách retry đăng nhập|
|| |TAXACC-FR-004|Ngắt kết nối tài khoản CQT|Chỉ Admin/Agent được đăng xuất CQT\. Hủy phiên CQT; tắt tự đăng nhập và tắt cờ 5 luồng; không ảnh hưởng phiên đăng nhập mSMI; không đổi cấu hình đồng bộ của SYNC|Must|Xác nhận, cập nhật phiên và cờ cấu hình|
|| |TAXACC-FR-007|Bật/tắt tự đăng nhập cho tài khoản CQT|Admin/Agent bật hoặc tắt tự đăng nhập riêng cho từng tài khoản\. Thay đổi một tài khoản không đổi tài khoản khác|Must|Cấu hình tự đăng nhập theo tài khoản|
|TAXACC-UC-004|Cấu hình hiển thị tài khoản CQT|TAXACC-FR-005|Cấu hình hiển thị tài khoản CQT|Chỉ Admin/Agent được sắp xếp, ẩn/hiện tài khoản; ẩn chỉ ảnh hưởng hiển thị, không dừng đồng bộ hoặc tính bản quyền|Should|Cấu hình hiển thị, phân quyền|
|TAXACC-UC-005|Theo dõi cảnh báo kết nối|TAXACC-FR-006|Theo dõi cảnh báo kết nối|Cảnh báo tài khoản chưa có phiên/hết hạn mật khẩu, kể cả tài khoản đang ẩn; hỗ trợ điều hướng xử lý theo quyền|Should|Dashboard, popup/cảnh báo|
|TAXACC-UC-006|Khai báo ngày kê khai|TAXACC-FR-008|Xem danh sách cấu hình ngày kê khai|Danh sách tài khoản thuế kèm tên cấu hình, cờ tự động; tìm kiếm theo MST, tên công ty, tên cấu hình; xem trước; chọn các tài khoản cùng cấu hình|Must|Màn hình danh sách, tìm kiếm, phân quyền|
|| |TAXACC-FR-009|Khai báo và cập nhật cấu hình ngày kê khai|Thiết lập cờ Tự động thêm ngày kê khai, Tên cấu hình, bảng "Ngày kê khai theo" cho một hoặc nhiều tài khoản; khôi phục mặc định\. Cấu hình chỉ áp hóa đơn đồng bộ về sau|Must|Form cấu hình, validation, lưu cấu hình; SYNC gán ngày kê khai cho hóa đơn mới|
|TAXACC-UC-007|Cung cấp thông tin tài khoản và phiên CQT cho SYNC|TAXACC-FR-010|Cung cấp thông tin tài khoản và phiên CQT cho SYNC|API cho SYNC: lấy phiên hợp lệ, danh sách tài khoản kèm cấu hình 5 luồng; không trả mật khẩu\. Thông báo thay đổi cấu hình luồng thuộc FR-002 / BR-009|Must|API nội bộ, sự kiện thay đổi cấu hình|

---

## 6\. Quy tắc nghiệp vụ \(Business Rules\)

|**Mã BR**|**Quy tắc nghiệp vụ**|
|---|---|
|TAXACC-BR-001|**Bảng mã lỗi đăng nhập CQT.** Phân loại phản hồi xác thực theo mã `00` đến `07` để hiển thị thông báo đúng cho người dùng. Chi tiết tại mục 8.4.|
|TAXACC-BR-002|**Mã hóa mật khẩu tài khoản thuế.** Mật khẩu được mã hóa đối xứng AES-256-CBC trước khi lưu; chỉ giải mã trong RAM khi gửi yêu cầu đăng nhập sang CQT. Không ghi mật khẩu dạng rõ vào nhật ký.|
|TAXACC-BR-003|**Điều kiện đăng nhập và kết nối CQT.** Chỉ xác định kết nối thành công khi CQT trả phiên hợp lệ. Lưu tài khoản không đồng nghĩa đã kết nối. Đăng nhập dùng thông tin đã lưu hoặc mật khẩu mới do người có quyền cung cấp. Thử lại theo TAXACC-BR-007.|
|TAXACC-BR-004|**Xác định trạng thái tài khoản CQT.** Thứ tự ưu tiên: Mật khẩu hết hạn, Đã kết nối, Chưa kết nối. Suy từ dữ liệu đã lưu; không kiểm tra phiên CQT thời gian thực khi tải danh sách hoặc cảnh báo.|
|TAXACC-BR-005|**Phạm vi ảnh hưởng của cấu hình ẩn/hiện.** Ẩn/hiện và thứ tự chỉ điều khiển danh sách thông thường. Tài khoản ẩn vẫn thuộc phạm vi đồng bộ, tính bản quyền và cảnh báo kết nối.|
|TAXACC-BR-006|**Ngắt kết nối tài khoản CQT.** Khi Admin/Agent xác nhận đăng xuất CQT, hủy phiên CQT, tắt tự đăng nhập và cả 5 cờ luồng. Dữ liệu đã đồng bộ và cấu hình đồng bộ do SYNC quản lý được giữ nguyên. Job đang chạy xử lý Chờ phiên theo SYNC-BR-010 và SYNC-BR-015.|
|TAXACC-BR-007|**Chính sách tự đăng nhập và thử lại.** Tự đăng nhập phụ thuộc cờ của từng tài khoản. Admin/Agent bật/tắt riêng từng tài khoản. Tôn trọng Retry-After. Không tự động thử lại khi sai thông tin đăng nhập hoặc tài khoản bị khóa. Chi tiết lượt thử tại mục 8.2.A.|
|TAXACC-BR-008|**Quản lý và bảo vệ thông tin xác thực CQT.** Không hiển thị lại, không trả qua API, không ghi nhật ký. Chỉ dùng nội bộ để đăng nhập CQT. Mã hóa khi lưu theo TAXACC-BR-002.|
|TAXACC-BR-009|**Điều kiện thông báo thay đổi cấu hình luồng cho SYNC.** Thông báo khi thêm tài khoản có luồng bật, bật một luồng đang tắt, hoặc lùi ngày bắt đầu của luồng đang bật. Thay đổi không mở rộng phạm vi dữ liệu thì không yêu cầu đồng bộ bù. TAXACC không tạo job. Gửi thông báo lỗi thì không hoàn tác cấu hình đã lưu; ghi nhận và gửi lại.|
|TAXACC-BR-010|**Quản lý cấu hình ngày kê khai.** Mỗi tài khoản tối đa một cấu hình hiện hành. Tên bắt buộc, không trùng trong cùng đơn vị. Một cấu hình dùng được cho nhiều tài khoản. Bảng căn cứ theo tổ hợp loại hóa đơn × có mã/không mã × mua vào/bán ra; mỗi dòng chọn Ngày lập, Ngày cấp mã hoặc Ngày ký. Mặc định: có mã mua vào = Ngày lập; có mã bán ra = Ngày cấp mã; không mã mua vào = Ngày ký; không mã bán ra = Ngày lập. Khôi phục mặc định chỉ đổi form, có hiệu lực sau khi Lưu.|
|TAXACC-BR-011|**Hiệu lực áp dụng cấu hình ngày kê khai.** Cấu hình đã lưu là căn cứ gán ngày kê khai cho hóa đơn mới. Thay đổi không cập nhật hồi tố hóa đơn đã tồn tại, kể cả khi đồng bộ lại. Tắt tự động thêm thì hóa đơn mới không được gán ngày kê khai tự động.|

---

## 7\. Tài liệu liên quan

|**Tài liệu**|**Ghi chú**|
|---|---|
|FS-TAXACC v0.3|Đặc tả chức năng chi tiết của module|
|DOC-04–07 TAXACC|Quy tắc, UC, FR, AC hiện tại|
|BRD-SYNC v0.2, FS-SYNC v0.2|Điều phối đồng bộ, job, lịch sử SYNC-FR-010, Chờ phiên SYNC-BR-010 / SYNC-BR-015|
|BRD-INVOIC v0.3, FS-INVOIC v0.3|Gán/hủy ngày kê khai thủ công; TAXACC chỉ sở hữu cấu hình tự động|
|HDSD "Khai báo ngày kê khai" \(docx\)|Nguồn hiện trạng TAXACC-UC-006|
|HDSD mSMI v1|Mục Kết nối cơ quan thuế, Quản lý tài khoản, Tổng quan|
|DOC-01–DOC-03|Tầm nhìn, stakeholder, BRD tổng thể|

---

## 8\. Phụ lục

### 8\.1 Ma trận phân quyền

|Thao tác|Admin|Agent|Kế toán viên|
|---|---|---|---|
|Xem danh sách tài khoản được gán|✓|✓|✓|
|Đăng nhập lại bằng mật khẩu đã lưu|✓|✓|✓|
|Cấu hình hiển thị tài khoản|✓|✓|✗|
|Thêm tài khoản|✓|✓|✗|
|Sửa cấu hình, gồm cờ và ngày bắt đầu 5 luồng|✓|✓|✗|
|Nhập/cập nhật mật khẩu CQT|✓|✓|✗|
|Đăng xuất CQT|✓|✓|✗|
|Bật/tắt tự đăng nhập theo từng tài khoản|✓|✓|✗|
|Xem danh sách và xem trước cấu hình ngày kê khai|✓<br>|✓|✗|
|Khai báo/sửa cấu hình ngày kê khai|✓|✓|✗|

### 8\.2 Bảng chính sách thử lại

#### A\. Đăng nhập Cổng HĐĐT \(giữ tại TAXACC\)

|Mã|Loại lỗi|Mô tả|Retry tự động|Thời gian chờ|Cách xử lý|Retry thủ công|
|---|---|---|---|---|---|---|
|A1|Sai tên đăng nhập/ mật khẩu|Thông tin tên đăng nhập/ mật khẩu không chính xác<br>|Không|Không áp dụng|Thông báo người dùng kiểm tra lại thông tin|Có\. Sau khi người dùng cập nhật/xác nhận lại tên đăng nhập/ mật khẩu|
|A2|Tài khoản bị khóa|CQT từ chối đăng nhập do tài khoản bị khóa |Không|Đến khi CQT mở khóa<br>|Thông báo người dùng liên hệ CQT<br>|Có|
|A3|Không tải được CAPTCHA|Không lấy được tài nguyên CAPTCHA<br>|Có, tối đa 3 lần tải lại|Theo cấu hình, ví dụ 5 giây|Thử tải lại CAPTCHA; nếu vẫn lỗi thì dừng và ghi log|Có|
|A4|CAPTCHA không hợp lệ|CAPTCHA tải thiếu, lỗi định dạng hoặc không thể sử dụng|Có, tối đa 3 lần tải lại|Theo cấu hình, ví dụ 5 giây|Yêu cầu CAPTCHA mới; nếu tiếp tục lỗi thì dừng|Có|
|A5|CQT yêu cầu xác minh bổ sung|CQT yêu cầu thêm bước xác minh|Không|Không áp dụng|Tạm dừng, thông báo người dùng thực hiện xác minh|Có|
|A6|Timeout kết nối|Không nhận được phản hồi từ CQT trong thời gian quy định|Có, tối đa 3 lần|1 phút, 5 phút, 15 phút|Thử lại theo lịch; hết số lần thì dừng và thông báo|Có, sau thời gian chờ|
|A7|CQT lỗi máy chủ/bảo trì|CQT trả lỗi máy chủ hoặc tạm ngừng dịch vụ|Có, tối đa 3 lần|1 phút, 5 phút, 15 phút hoặc theo `Retry-After`|Thử lại có giới hạn; nếu tiếp tục lỗi thì dừng|Có, sau thời gian chờ|
|A8|CQT giới hạn tần suất|CQT từ chối yêu cầu do gửi quá nhiều |Có, theo `Retry-After`|Theo thời gian CQT trả về|Tạm dừng gửi yêu cầu, không retry liên tục|Có, sau thời gian giới hạn|

### 8\.3 Các loại hóa đơn

|Ký hiệu mẫu số|Loại hóa đơn/chứng từ|
|---|---|
|1|Hóa đơn điện tử giá trị gia tăng|
|2|Hóa đơn điện tử bán hàng|
|3|Hóa đơn điện tử bán tài sản công|
|4|Hóa đơn điện tử bán hàng dự trữ quốc gia|
|5|Hóa đơn điện tử khác \(tem, vé, thẻ, phiếu thu điện tử, chứng từ điện tử có tên gọi khác\)|
|6|Phiếu xuất kho kiêm vận chuyển nội bộ điện tử|
|6|Phiếu xuất kho hàng gửi bán đại lý điện tử|
|7|Hóa đơn thương mại điện tử|
|8|Hóa đơn điện tử giá trị gia tăng tích hợp biên lai thu thuế, phí, lệ phí|
|9|Hóa đơn điện tử bán hàng tích hợp biên lai thu thuế, phí, lệ phí|

### 8.4 Bảng mã lỗi đăng nhập CQT (TAXACC-BR-001)

| Mã lỗi | Thông điệp hiển thị | Hướng xử lý |
|---|---|---|
| `00` | Thành công | Lưu tài khoản; chỉ xác nhận kết nối khi có phiên hợp lệ |
| `01` | Bạn chưa nhập đủ thông tin username/password | Bắt buộc điền đủ tài khoản và mật khẩu |
| `02` | Username không đúng định dạng mã số thuế | Kiểm tra MST 10 chữ số hoặc 13 chữ số có gạch nối |
| `03` | Mật khẩu phải bao gồm chữ hoa, chữ thường, chữ số, ký tự đặc biệt | Kiểm tra lại quy chuẩn mật khẩu CQT |
| `04` | Không lấy được captcha từ CQT | Thử lại có giới hạn hoặc kiểm tra đường truyền CQT |
| `05` | Trang web của CQT gián đoạn, vui lòng thử lại sau | Ghi nhận tạm dừng và thử lại theo chính sách |
| `06` | Không xác thực được Captcha, vui lòng thử lại | Lấy Captcha mới và giải mã lại phía server |
| `07` | Tên đăng nhập hoặc mật khẩu không đúng | Người dùng kiểm tra đăng nhập trên cổng HĐĐT |

### 8.5 Quy tắc form tài khoản (TAXACC-FR-002)

- Username được cắt khoảng trắng đầu/cuối; không được rỗng và không được chứa khoảng trắng.
- Mỗi tài khoản có 5 luồng: bán ra, bán ra MTT, mua vào, mua vào MTT và TNCN. Mỗi luồng một cờ và một ngày bắt đầu.
- Bật luồng nào thì bắt buộc có ngày bắt đầu của luồng đó. Ngày bắt đầu không được lớn hơn ngày hiện tại.
- Khi sửa cấu hình, ngày bắt đầu chỉ được giữ nguyên hoặc lùi về trước ngày đã lưu của chính luồng đó.
- Không cho thêm/sửa ngày bắt đầu của luồng đang tắt.

