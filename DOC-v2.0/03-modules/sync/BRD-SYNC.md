# BRD - SYNC

# BUSINESS REQUIREMENT DOCUMENT (BRD) – mSMI v2.0

## Module SYNC – Đồng bộ dữ liệu từ cơ quan thuế

| **XEM XÉT VÀ PHÊ DUYỆT** | | |
|---|---|---|
| | **Tên và chức vụ** | **Ngày** |
| Tạo bởi | BA | 08/12/2026 |
| Xét duyệt bởi | | |

| **NỘI DUNG SỬA ĐỔI** (M - Mới, S - Sửa, X - Xóa) | | | | |
|---|---|---|---|---|
| **Ngày** | **M/S/X** | **Nội dung sửa đổi** | **Người sửa đổi** | **Phiên bản** |
| 08/12/2026 | M | Dựng BRD module SYNC từ tài liệu Định hướng tách module SYNC (07/12/2026) và BRD/FS của INVOIC, TAXACC, RISK, TBSS | BA | v0.1 – Draft |
| 25/12/2026 | S | Remap UC/FR/BR theo DOC-04–07 hiện tại: 10 FR, BR-001–016. Ngày kê khai theo SYNC-BR-003: chỉ gán khi tạo hóa đơn mới; đồng bộ lại không gán, không bổ sung, không ghi đè `nkekhai`. | BA | v0.2 – Draft |

---

## 1. Căn cứ pháp lý & Bối cảnh kinh doanh

### 1.1 Căn cứ pháp lý & tài liệu

- **DOC-04, DOC-05, DOC-06, DOC-07 của module SYNC** (Draft hiện tại): căn cứ remap mã FR/BR và hành vi đã chốt.
- **Tài liệu Định hướng tách module SYNC – mSMI 2.0** (07/12/2026): căn cứ chính về vai trò, phạm vi POC và ranh giới trách nhiệm.
- **Luật Quản lý thuế số 108/2025/QH15, Nghị định 254/2026/NĐ-CP và Thông tư 91/2026/TT-BTC**: Quy định về hóa đơn điện tử, hóa đơn điện tử khởi tạo từ máy tính tiền, nội dung, định dạng, quản lý và xử lý hóa đơn điện tử.
- **Quyết định 1233/QĐ-CT ngày 27/08/2026**: Quy định về thành phần dữ liệu nghiệp vụ hóa đơn, chứng từ điện tử và phương thức truyền nhận với cơ quan thuế; là căn cứ kỹ thuật để xử lý dữ liệu hóa đơn điện tử XML.
- **Mẫu 04/SS-HĐĐT tại Phụ lục III ban hành kèm Thông tư 91/2026/TT-BTC**: Mẫu thông báo hóa đơn điện tử đã lập sai; là căn cứ đối với dữ liệu thông báo sai sót 04/SS mà SYNC đồng bộ.
- **Cổng Hóa đơn điện tử Tổng cục Thuế** (hoadondientu.gdt.gov.vn): nguồn dữ liệu hóa đơn và 04/SS.

### 1.2 Bối cảnh & Giá trị mang lại

| **Yếu tố** | **Nội dung chi tiết** |
|---|---|
| **Bối cảnh (Context)** | Chức năng đồng bộ đang được mô tả rải rác ở nhiều module: TAXACC, INVOIC, RISK, TBSS. Việc quản lý đồng bộ, theo dõi tiến độ/lịch sử và nghiệp vụ tài khoản kết nối chưa được phân định rõ. SYNC được tách thành module độc lập để làm đầu mối điều phối và quản trị hoạt động đồng bộ. SYNC không gộp mọi nghiệp vụ đồng bộ thành một quy trình duy nhất: mỗi nhóm dữ liệu vẫn có pipeline và quy tắc riêng. |
| **Nhu cầu của Doanh nghiệp (Business Needs)** | **1. Một đầu mối đồng bộ:** tiếp nhận yêu cầu thủ công và tự động, tạo và điều phối job.<br>**2. Đồng bộ đúng và an toàn:** chạy lại không tạo dữ liệu trùng, không ghi đè dữ liệu người dùng.<br>**3. Minh bạch:** xem trạng thái, tiến độ, kết quả, số hóa đơn thiếu chi tiết/XML/không tải được, lịch sử và lỗi.<br>**4. Liên thông:** thông báo cho INVOIC, RISK, TBSS khi có dữ liệu mới.<br>**5. Vận hành và kiểm soát tải:** hàng đợi, ưu tiên, giới hạn đồng thời, throttle, hạn mức hóa đơn. |
| **Giá trị mang lại (Values)** | **1.** Tách rõ trách nhiệm: nghiệp vụ ở module nghiệp vụ, điều phối ở SYNC.<br>**2.** Giảm bỏ sót dữ liệu: chunk lỗi không làm mất kết quả chunk khác, mốc đồng bộ không nhảy qua khoảng lỗi.<br>**3.** Dễ mở rộng: thêm nhóm dữ liệu mới bằng pipeline riêng mà không đổi lớp điều phối. |

---

## 2. Phạm vi hệ thống

Phạm vi hiện tại là **POC**, tập trung vào các luồng phục vụ nghiệp vụ hóa đơn: INVOIC, TAXACC, RISK, TBSS.

### 2.1 Trong phạm vi triển khai (In Scope)

| **STT** | **Nhóm chức năng** | **Tên chức năng triển khai** | **Mục đích** |
|---|---|---|---|
| 1 | **Tiếp nhận yêu cầu** | - Tiếp nhận yêu cầu đồng bộ thủ công qua API<br>- Tiếp nhận yêu cầu tự động từ lịch hoặc tác nhân hệ thống<br>- Kiểm tra kỹ thuật và trùng lặp | Một đầu mối khởi tạo job |
| 2 | **Đồng bộ dữ liệu hóa đơn** | - Danh sách và thông tin hóa đơn<br>- Chi tiết dòng hàng và XML theo pipeline<br>- Bổ sung chi tiết/XML theo hóa đơn | Đưa dữ liệu hóa đơn về hệ thống |
| 3 | **Đồng bộ thông báo 04/SS** | - Lưu dữ liệu thô thông báo 04/SS | Cung cấp dữ liệu cho TBSS |
| 4 | **Quản lý lịch đồng bộ** | - Cấu hình lịch theo đối tượng<br>- Lập lịch, tạo job tự động<br>- Bù đồng bộ khi cấu hình luồng thay đổi | Tự động hóa thu thập |
| 5 | **Theo dõi** | - Trạng thái, tiến độ<br>- Lịch sử, nhật ký | Minh bạch kết quả |
| 6 | **Quản lý lỗi** | - Ghi nhận, phân loại lỗi | Hỗ trợ tra soát và xử lý |

### 2.2 Ngoài phạm vi triển khai (Out of Scope)

- **Phân tích chi tiết và triển khai pipeline TNCN, MTAX** và các luồng khác chưa phục vụ POC hóa đơn. Khi mở rộng, mỗi nhóm phải có phân tích và pipeline riêng, không mặc định dùng lại pipeline hóa đơn.
- **MAILBX** (đồng bộ/bóc tách hóa đơn từ email) và **nguồn dữ liệu tham chiếu của RISK** (danh sách 1.500 DN, tình trạng MST).
- **Quản lý tài khoản, xác thực, phiên CQT, tự đăng nhập, cảnh báo kết nối, cấu hình luồng và ngày bắt đầu** → `TAXACC`.
- **Kiểm tra điều kiện nghiệp vụ trước khi đồng bộ thủ công** (quyền trên MST, khoảng ngày, luồng bật, phiên kết nối, hóa đơn thiếu chi tiết) → module nghiệp vụ gọi SYNC (INVOIC, TBSS).
- **Hiển thị trạng thái, tiến độ, kết quả đồng bộ trên giao diện** → INVOIC, TBSS.
- **Lấy PDF từ nhà cung cấp, tra cứu hóa đơn để xem/in/tải, PDF nhà cung cấp do người dùng cập nhật và dữ liệu người dùng trên hóa đơn** (nhãn, ghi chú, tệp đính kèm) → `INVOIC`. SYNC xử lý thông tin liên kết giữa các hóa đơn và ngày kê khai trong quá trình đồng bộ theo SYNC-BR-003. Trường `hide_status` do INVOIC quyết định và cập nhật; SYNC không tạo, thay đổi hoặc ghi đè trường này.
- Liên kết thông báo 04/SS với hóa đơn: TBSS.
- **Logic chấm và lịch kiểm tra rủi ro** → `RISK`.
- Các điểm khởi tạo đồng bộ ở REPORT (Bảng kê, Tờ khai 01/GTGT) và màn TNCN.

---

## 3. Thuật ngữ / Từ viết tắt

| **Thuật ngữ** | **Giải thích** |
|---|---|
| SYNC | Module quản lý và điều phối tập trung hoạt động đồng bộ dữ liệu của mSMI |
| Pipeline | Quy trình đồng bộ dữ liệu cho một đối tượng hoặc nhóm dữ liệu, bao gồm các bước xử lý được tổ chức theo trình tự hoặc quan hệ phụ thuộc, với quy tắc lấy dữ liệu, chuẩn hóa, kiểm tra, lưu trữ và xử lý lỗi tương ứng. |
| Flow | Luồng xử lý cụ thể thuộc Pipeline, thực hiện một hướng hoặc một nghiệp vụ đồng bộ nhất định, có thể bao gồm nhiều bước xử lý tuần tự và được thực thi độc lập hoặc song song với Flow khác. |
| Job (execution) | Lượt thực thi đồng bộ, có tham số, trạng thái, tiến độ, vòng đời riêng |
| Trigger | Sự kiện khởi tạo job: thao tác người dùng, lịch tự động, event |
| Chunk | Khoảng ngày con tối đa 31 ngày lịch khi khoảng đồng bộ dài hơn |
| Pha | Giai đoạn xử lý trong pipeline hóa đơn: danh sách/tiêu đề, chi tiết dòng hàng, XML |
| Worker | Thành phần thực thi pipeline |
| Checkpoint / `last_sync_date` | Mốc đồng bộ tự động thành công liên tục gần nhất, lưu theo tài khoản, luồng, pha |
| Event | Thông báo bất đồng bộ sau khi dữ liệu được ghi nhận |
| Vùng dữ liệu nguồn | Dữ liệu lấy từ CQT do SYNC ghi; khác vùng dữ liệu người dùng/nghiệp vụ |
| MTT / SCO | Hóa đơn khởi tạo từ máy tính tiền |
| Cổng HĐĐT, CQT, MST | Cổng Hóa đơn điện tử Tổng cục Thuế; Cơ quan thuế; Mã số thuế |
| EU | Người dùng cuối (Admin, Agent, kế toán viên) |
| Throttle | Giới hạn tốc độ/tần suất gọi Cổng HĐĐT |
| `LIMIT` / `QUOTA_EXCEEDED` | Cổng HĐĐT giới hạn truy cập / hết hạn mức hóa đơn |
| Bộ khóa hóa đơn | MST người bán + ký hiệu mẫu số + ký hiệu hóa đơn + số hóa đơn |
| Idempotency | Chạy lại không tạo dữ liệu trùng |
| `nkekhai` | Ngày kê khai của hóa đơn |

---

## 4. Luồng nghiệp vụ

### 4.1 Luồng xử lý tổng quát

| **Bước** | **Nội dung** |
|---|---|
| 1. Phát sinh trigger | Thao tác người dùng qua module nghiệp vụ (API), lịch tự động do SYNC quản lý, hoặc event từ module khác |
| 2. Tiếp nhận và kiểm tra | SYNC xác định pipeline, flow, kiểm tra kỹ thuật, trùng lặp đồng bộ, khóa job. Điều kiện nghiệp vụ đã do module nghiệp vụ kiểm tra trước khi gọi |
| 3. Tạo job | Lưu tham số, trạng thái ban đầu; trả mã tham chiếu cho bên gọi qua API |
| 4. Thực thi flow | Worker chạy flow theo trang/chunk/pha; lấy phiên kết nối từ TAXACC khi cần |
| 5. Ghi nhận kết quả | Cập nhật dữ liệu vùng nguồn theo quy tắc; lưu checkpoint, tiến độ, số lượng, lỗi. Chunk nào xong thì cập nhật kết quả chunk đó ngay |
| 6. Thông báo sau xử lý | Sau commit, phát event cho RISK và TBSS |
| 7. Kết thúc hoặc tiếp tục | Job hoàn tất, hoàn tất một phần, chờ thử lại, chờ phiên hoặc thất bại |

### 4.2 Vòng đời job

| **Trạng thái** | **Ý nghĩa** |
|---|---|
| Đã tiếp nhận | Job đã tạo, chờ hàng đợi |
| Đang chạy | Worker đang thực thi |
| Chờ phiên | Phiên CQT hết hạn; chờ TAXACC có phiên hợp lệ |
| Chờ thử lại | Lỗi tạm thời, chờ lượt retry |
| Hoàn tất | Mọi chunk/pha thành công |
| Hoàn tất một phần | Có chunk thành công và có chunk lỗi hoặc chưa hoàn tất |
| Thất bại | Không có chunk nào thành công hoặc hết lượt thử lại |

### 4.3 Ranh giới trách nhiệm

| **Module** | **Trách nhiệm** |
|---|---|
| **SYNC** | Tiếp nhận trigger; tạo và điều phối job; lịch, hàng đợi, ưu tiên, đồng thời, throttle; trạng thái, tiến độ, retry, checkpoint; lịch sử và log; gọi nguồn lấy dữ liệu; thực thi pipeline; chuẩn hóa và lưu dữ liệu hóa đơn, bao gồm thông tin liên kết hóa đơn và ngày kê khai theo SYNC-BR-003; tính hạn mức theo hóa đơn; phát event sau commit |
| **TAXACC** | Tài khoản, xác thực, phiên, tự đăng nhập, cảnh báo kết nối, cấu hình luồng và ngày bắt đầu; cung cấp phiên hợp lệ và cấu hình cho SYNC |
| **INVOIC** | Kiểm tra điều kiện nghiệp vụ rồi gọi SYNC; hiển thị trạng thái, thống kê thiếu; quản lý dữ liệu người dùng; quyết định và cập nhật trạng thái ẩn/hiện cảnh báo (`hide_status`); PDF nhà cung cấp |
| **TBSS** | Kiểm tra điều kiện rồi gọi SYNC; liên kết 04/SS với hóa đơn; hiển thị, in 04/SS |
| **RISK** | Nhận event; tự quyết kiểm tra ngay hoặc theo lịch riêng; ghi kết quả rủi ro |

---

## 5. Danh sách Use Case & Yêu cầu chức năng

| **Mã UC** | **Use Case** | **Mã FR** | **Yêu cầu chức năng** | **Mô tả** | **Ưu tiên** |
|---|---|---|---|---|---|
| SYNC-UC-001 | Tiếp nhận yêu cầu đồng bộ | SYNC-FR-001 | Tiếp nhận yêu cầu đồng bộ thủ công | Nhận yêu cầu qua API từ module nghiệp vụ. | Must |
| | | SYNC-FR-002 | Tiếp nhận yêu cầu đồng bộ tự động | Tiếp nhận yêu cầu từ lịch hoặc tác nhân tự động (lịch, 04/SS sau hóa đơn). | Must |
| SYNC-UC-002 | Đồng bộ dữ liệu hóa đơn | SYNC-FR-003 | Đồng bộ danh sách và thông tin hóa đơn | Truy vấn danh sách/tiêu đề theo luồng và khoảng ngày; chuẩn hóa, định danh, chống trùng, lưu thông tin hóa đơn. | Must |
| | | SYNC-FR-004 | Đồng bộ chi tiết và XML hóa đơn theo pipeline | Tải và lưu chi tiết dòng hàng, XML cho hóa đơn đã xác định trong pipeline theo khoảng ngày. | Must |
| | | SYNC-FR-005 | Đồng bộ bổ sung dữ liệu hóa đơn | Tải bổ sung chi tiết hoặc XML theo tập bộ khóa, ưu tiên cao. | Must |
| SYNC-UC-003 | Đồng bộ dữ liệu thông báo 04/SS | SYNC-FR-006 | Đồng bộ dữ liệu thông báo 04/SS | Đồng bộ thông báo vào vùng nguồn phục vụ TBSS. | Must |
| SYNC-UC-004 | Quản lý cấu hình và lịch đồng bộ | SYNC-FR-007 | Quản lý cấu hình đồng bộ theo đối tượng | Admin SYNC cấu hình riêng lịch đồng bộ tự động từng đối tượng (hóa đơn, 04/SS, …). | Must |
| | | SYNC-FR-008 | Lập lịch và khởi tạo yêu cầu đồng bộ tự động | Scheduler tạo yêu cầu theo cấu hình đối tượng; lấy tài khoản đủ điều kiện từ TAXACC; 04/SS chạy sau job hóa đơn hoàn tất hoặc hoàn tất một phần. | Must |
| | | SYNC-FR-009 | Bù đồng bộ khi thay đổi cấu hình luồng | Nhận thông báo thay đổi cấu hình luồng đã lưu từ TAXACC, tạo yêu cầu bù theo phạm vi xác định. | Should |
| SYNC-UC-005 | Theo dõi và xử lý lỗi đồng bộ | SYNC-FR-010 | Tra cứu lịch sử và nhật ký đồng bộ | Lọc theo tài khoản, đối tượng, phương thức, thời gian; xem trigger, chunk, pha, trạng thái, tiến độ, nguyên nhân lỗi; Admin xem toàn hệ thống. | Must |

---

## 6. Quy tắc nghiệp vụ (Business Rules)

Mã BR dưới đây theo DOC-04 hiện tại (SYNC-BR-001 đến SYNC-BR-016). Không dùng catalog BR-001–026 của bản BRD v0.1.

| **Mã BR** | **Quy tắc nghiệp vụ** |
|---|---|
| SYNC-BR-001 | **Phân định trách nhiệm kiểm tra điều kiện đồng bộ.** Module nghiệp vụ (INVOIC, TBSS) kiểm tra điều kiện nghiệp vụ trước khi gọi SYNC. Cấu hình luồng và ngày bắt đầu do TAXACC sở hữu. SYNC chỉ kiểm tra điều kiện kỹ thuật, trùng lặp và khóa job; không kiểm tra lại điều kiện nghiệp vụ. |
| SYNC-BR-002 | **Kiểm soát và điều phối job đồng bộ.** Yêu cầu trùng tài khoản + flow + khoảng ngày với job đang chạy hoặc đang chờ thì không tạo job mới, trả mã job hiện có. Job thủ công và tải bổ sung khi luồng bận được xếp hàng. Job tự động khi luồng bận bị bỏ lượt. Mỗi luồng của một tài khoản chỉ chạy một job tại một thời điểm. Ưu tiên: (1) tải chi tiết/bổ sung; (2) thủ công; (3) tự động; (4) quét lại bản ghi lỗi. SYNC phân bổ lượt giữa các tài khoản. |
| SYNC-BR-003 | **Ghi nhận và cập nhật dữ liệu hóa đơn.** Định danh bằng bộ khóa 4 thành phần. Đồng bộ lại không tạo hóa đơn trùng. SYNC ghi vùng nguồn; không ghi đè nhãn, ghi chú, tệp đính kèm, PDF nhà cung cấp, `hide_status`, kết quả RISK hoặc dữ liệu TAXACC. Lưu liên kết hóa đơn khi có căn cứ nguồn. **Ngày kê khai:** chỉ gán khi tạo hóa đơn mới, theo cấu hình Ngày lập, Ngày ký hoặc Ngày cấp mã. Hóa đơn đã tồn tại: đồng bộ lại không gán, không bổ sung, không ghi đè `nkekhai`, kể cả khi đang trống. |
| SYNC-BR-004 | **Phạm vi dữ liệu của pipeline hóa đơn.** Pipeline gồm danh sách/tiêu đề, chi tiết dòng hàng và XML. Job theo khoảng ngày chạy các pha tương ứng. Job bổ sung chỉ tải loại tài nguyên được yêu cầu cho tập khóa chỉ định; không chạy lại pha danh sách. |
| SYNC-BR-005 | **Quản lý tiến trình đồng bộ.** Khoảng dài hơn 31 ngày chia chunk tối đa 31 ngày. Kết quả từng chunk ghi ngay. Checkpoint tự động chỉ tiến qua chunk thành công liên tục, không vượt chunk lỗi. Đồng bộ thủ công không cập nhật `last_sync_date`. Lần tự động đầu lấy ngày bắt đầu luồng từ TAXACC; các lần sau theo checkpoint, có cửa sổ quét lùi. |
| SYNC-BR-006 | **Quản lý hạn mức đồng bộ.** Hạn mức tính theo hóa đơn, không tính 04/SS. Mỗi hóa đơn theo bộ khóa tính một lần. Hết hạn mức (`QUOTA_EXCEEDED`) thì dừng phần chưa tải, giữ phần đã tải, không tự thử lại. |
| SYNC-BR-007 | **Cấu hình và thực thi lịch đồng bộ tự động.** Lịch cấu hình theo đối tượng, không theo từng tài khoản CQT. Scheduler chỉ lấy tài khoản còn phiên hợp lệ và luồng đang bật, kể cả tài khoản ẩn. 04/SS tự động phát sinh sau job hóa đơn Hoàn tất hoặc Hoàn tất một phần. |
| SYNC-BR-008 | **Chạy bù khi thay đổi cấu hình đồng bộ.** Khi TAXACC xác nhận thay đổi làm phát sinh khoảng dữ liệu cần đồng bộ (bật luồng hoặc lùi ngày bắt đầu), SYNC tạo job bù. SYNC không tự đổi cấu hình TAXACC. |
| SYNC-BR-009 | **Đồng bộ dữ liệu thông báo 04/SS.** Tự động sau job hóa đơn hoàn tất hoặc hoàn tất một phần; thủ công qua TBSS. Lưu XML gốc, MST gửi, danh sách hóa đơn, trạng thái CQT. Không liên kết hóa đơn. Chống trùng theo MST + mã thông báo; cập nhật trạng thái CQT nếu đổi. |
| SYNC-BR-010 | **Sử dụng phiên kết nối CQT.** SYNC lấy phiên hợp lệ từ TAXACC, không nhận thông tin xác thực thô. Phiên hết hạn thì job Chờ phiên. Xác thực và tự đăng nhập thuộc TAXACC. |
| SYNC-BR-011 | **Chính sách thử lại theo nhóm lỗi.** Áp dụng bảng mục 8.2. `LIMIT` phân biệt với `QUOTA_EXCEEDED`. |
| SYNC-BR-012 | **Phát sự kiện sau khi ghi nhận dữ liệu thành công.** Chỉ phát event sau commit. Event hóa đơn gửi RISK và TBSS. Module nhận tự quyết định xử lý tiếp. INVOIC không phát sự kiện liên kết 04/SS. |
| SYNC-BR-013 | **Ghi nhận lịch sử và nhật ký đồng bộ.** Mỗi yêu cầu là một trigger. Kết quả ghi ở cấp chunk và pha. Không ghi mật khẩu hoặc token. |
| SYNC-BR-014 | **Phân quyền sử dụng và quản trị SYNC.** Admin SYNC, Agent, kế toán viên xem trạng thái, lịch sử, tạo job qua module nghiệp vụ. Cấu hình theo đối tượng và giám sát toàn hệ thống chỉ Admin SYNC. Ma trận tại mục 8.1. |
| SYNC-BR-015 | **Vòng đời và trạng thái job.** Job, chunk, pha dùng các trạng thái tại mục 4.2. Không kết luận Hoàn tất khi còn chunk hoặc pha lỗi hoặc chưa xong. Job gián đoạn chạy tiếp được. |
| SYNC-BR-016 | **Ghi nhận và phân loại lỗi đồng bộ.** Ghi mã lỗi, nhóm lỗi, nguyên nhân, thời điểm, số lần thử. Lỗi không phân loại được xếp vào lỗi nội bộ. |

---

## 7. Tài liệu liên quan

| **Tài liệu** | **Ghi chú** |
|---|---|
| DOC-04, DOC-05, DOC-06, DOC-07 SYNC | SSOT mã FR/BR/UC/AC và hành vi đã chốt |
| FS-SYNC | Đặc tả chức năng chi tiết của module, viết theo BRD này và DOC-06 |
| Định hướng tách module SYNC – mSMI 2.0 (07/12/2026) | Căn cứ vai trò SYNC, pipeline, tích hợp |
| BRD/FS-TAXACC | Tài khoản, phiên, cấu hình luồng |
| BRD/FS-INVOIC | Đồng bộ chi tiết theo nhu cầu, tải hàng loạt, khóa định danh, bảo toàn dữ liệu kế toán |
| BRD/FS-TBSS | Đồng bộ 04/SS, phân loại chiều, liên kết hóa đơn gốc |
| BRD/FS-RISK | Kiểm tra sau đồng bộ, nhận event |
| HDSD mSMI v1 | Hiện trạng đồng bộ, lịch sử (chưa đối chiếu trong bản này) |

---

## 8. Phụ lục

### 8.1 Ma trận phân quyền

| **Thao tác** | **Admin SYNC** | **Agent** | **Kế toán viên** |
|---|---|---|---|
| Xem trạng thái, tiến độ job (tài khoản được gán) | ✓ | ✓ | ✓ |
| Xem lịch sử, nhật ký (tài khoản được gán) | ✓ | ✓ | ✓ |
| Tạo yêu cầu đồng bộ (qua module nghiệp vụ, module nghiệp vụ kiểm tra quyền) | ✓ | ✓ | ✓ |
| Xem lịch sử toàn hệ thống | ✓ | ✗ | ✗ |
| Cấu hình đồng bộ theo đối tượng | ✓ | ✗ | ✗ |

### 8.2 Bảng chính sách thử lại

| **Mã** | **Loại lỗi** | **Tự động thử lại** | **Cách xử lý** |
|---|---|---|---|
| B1 | Lỗi kết nối tạm thời, timeout, 5xx | Có, tối đa 3 lần | Quét lại sau 5 phút |
| B2 | CQT trả sai loại dữ liệu | Có, tối đa 3 lần | Xếp cùng nhóm B1 |
| B3 | Lỗi phiên/token hết hạn | Chỉ sau khi có phiên hợp lệ | Job Chờ phiên; TAXACC xử lý đăng nhập; có phiên thì quét lại với bộ đếm mới |
| B4 | CQT giới hạn truy cập (`LIMIT`) | Có điều kiện | Chờ theo thời gian CQT trả về |
| B5 | Hết hạn mức (`QUOTA_EXCEEDED`) | Không | Dừng, giữ dữ liệu đã tải; lượt kế tiếp tiếp tục khi có thêm hạn mức |
| B6 | Lỗi nội bộ xử lý/lưu dữ liệu | Không tự động | Ghi log, hiển thị lỗi, thử lại thủ công nếu đủ điều kiện |
| B7 | Dữ liệu hóa đơn không hợp lệ (thiếu MST người bán hoặc số hóa đơn) | Không | Từ chối hóa đơn đó, ghi log, tiếp tục các hóa đơn khác |
