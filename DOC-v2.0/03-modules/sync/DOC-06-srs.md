# DOC-06 — Đặc tả Yêu cầu Phần mềm Phân hệ Đồng bộ Dữ liệu (SYNC)

| Phiên bản | Ngày | Tác giả | Trạng thái |
|:---:|:---:|:---:|:---:|
| 0.1 | 2026-12-08 | BA | Draft — chuẩn hóa cấu trúc từ BRD-SYNC / FS-SYNC |

> **Tiêu chuẩn tham khảo:** ISO/IEC/IEEE 29148:2018 / IEEE 830  
> **Phân hệ:** `SYNC` — Đồng bộ dữ liệu từ cơ quan thuế  
> **Căn cứ tài liệu gốc:** `FS-SYNC.md`, `BRD-SYNC.md`.

---

## 1. Yêu cầu Chức năng (Functional Requirements Register)

| FR ID | Tên Yêu cầu | Mô tả Chi tiết | Mức ưu tiên | Source (UC / BR) |
|:---:|---|---|:---:|---|
| **SYNC-FR-001** | Tiếp nhận yêu cầu đồng bộ thủ công | Nhận yêu cầu đồng bộ do module nghiệp vụ gửi qua API sau khi người dùng thao tác (ví dụ Đồng bộ hóa đơn ngay, Đồng bộ 04/SS). Kiểm tra kỹ thuật và trùng lặp, tạo job, trả mã tham chiếu. | Must | SYNC-UC-001; SYNC-BR-001, SYNC-BR-002, SYNC-BR-016, SYNC-BR-017 |
| **SYNC-FR-002** | Tiếp nhận yêu cầu đồng bộ tự động | Tiếp nhận trigger tự động từ lịch, trigger 04/SS sau job hóa đơn và tác nhân tự động khác. Job bù được phân loại phương thức Thủ công và áp dụng chính sách hàng đợi tương ứng, không áp dụng quy tắc bỏ lượt dành cho job tự động. | Must | SYNC-UC-001; SYNC-BR-001, SYNC-BR-002, SYNC-BR-008, SYNC-BR-016, SYNC-BR-017 |
| **SYNC-FR-003** | Đồng bộ danh sách và chi tiết hóa đơn | Lấy danh sách/tiêu đề, chi tiết dòng hàng và XML hóa đơn theo từng luồng bán ra, mua vào, bán ra MTT, mua vào MTT; định danh, chống trùng, lưu dữ liệu thuộc phạm vi SYNC quản lý và ghi nhận kết quả theo chunk/pha. | Must | SYNC-UC-002; SYNC-BR-003, SYNC-BR-004, SYNC-BR-005, SYNC-BR-006, SYNC-BR-011, SYNC-BR-012, SYNC-BR-013, SYNC-BR-014, SYNC-BR-016, SYNC-BR-017 |
| **SYNC-FR-004** | Đồng bộ bổ sung dữ liệu hóa đơn | Tải bổ sung chi tiết hoặc XML cho một hay nhiều hóa đơn theo tập bộ khóa, ưu tiên cao nhất trong hàng đợi, phục vụ xem, in và tải hóa đơn tại INVOIC. PDF nhà cung cấp thuộc phạm vi INVOIC. | Must | SYNC-UC-002; SYNC-BR-002, SYNC-BR-003, SYNC-BR-004, SYNC-BR-006, SYNC-BR-011, SYNC-BR-012, SYNC-BR-013, SYNC-BR-014, SYNC-BR-016, SYNC-BR-017 |
| **SYNC-FR-005** | Đồng bộ dữ liệu thông báo 04/SS | Lấy thông báo 04/SS từ CQT, lưu dữ liệu nguồn và XML gốc, chống trùng, ghi nhận kết quả và phát sự kiện sau khi dữ liệu được commit thành công. | Must | SYNC-UC-003; SYNC-BR-010, SYNC-BR-011, SYNC-BR-012, SYNC-BR-013, SYNC-BR-014, SYNC-BR-016, SYNC-BR-017 |
| **SYNC-FR-006** | Quản lý cấu hình đồng bộ theo đối tượng | Admin SYNC quản lý cấu hình lịch tự động độc lập theo từng đối tượng dữ liệu; cấu hình không bao gồm tài khoản, cờ bật luồng hoặc ngày bắt đầu do TAXACC quản lý. | Must | SYNC-UC-004; SYNC-BR-008, SYNC-BR-014, SYNC-BR-015 |
| **SYNC-FR-007** | Lập lịch và khởi tạo job đồng bộ tự động | Scheduler sử dụng cấu hình của từng đối tượng để xác định thời điểm chạy, tài khoản/luồng đủ điều kiện, khoảng dữ liệu theo ngày bắt đầu hoặc checkpoint và tạo yêu cầu đồng bộ tự động. | Must | SYNC-UC-004; SYNC-BR-002, SYNC-BR-005, SYNC-BR-008, SYNC-BR-011, SYNC-BR-014, SYNC-BR-016, SYNC-BR-017 |
| **SYNC-FR-008** | Bù đồng bộ khi thay đổi cấu hình | Khi TAXACC thông báo thay đổi cấu hình luồng làm phát sinh khoảng dữ liệu cần bổ sung, SYNC xác định phạm vi và tạo job bù; job bù được xếp hàng như yêu cầu thủ công. | Should | SYNC-UC-004; SYNC-BR-002, SYNC-BR-005, SYNC-BR-009, SYNC-BR-014, SYNC-BR-016, SYNC-BR-017 |
| **SYNC-FR-009** | Tra cứu lịch sử và nhật ký đồng bộ | Tra cứu lịch sử theo tài khoản, đối tượng, phương thức và thời gian; xem trigger, chunk, pha, trạng thái, tiến độ và nguyên nhân lỗi theo phạm vi phân quyền. | Must | SYNC-UC-005; SYNC-BR-014, SYNC-BR-015, SYNC-BR-016, SYNC-BR-017 |
---

## 2. Đặc tả Chi tiết Yêu cầu Chức năng



### 2\.1\. SYNC\-UC\-001 – Tiếp nhận yêu cầu đồng bộ

#### SYNC\-FR\-001: Tiếp nhận yêu cầu đồng bộ thủ công

|**Thuộc tính**|**Mô tả chi tiết**|
|---|---|
|**Mã chức năng**|SYNC\-FR\-001|
|**Tên chức năng**|Tiếp nhận yêu cầu đồng bộ thủ công|
|**Mô tả**|Nhận yêu cầu đồng bộ do module nghiệp vụ gửi qua API sau khi người dùng thao tác \(ví dụ Đồng bộ hóa đơn ngay, Đồng bộ 04/SS\)\. Kiểm tra kỹ thuật và trùng lặp, tạo job, trả mã tham chiếu\.|
|**Trigger**|Module nghiệp vụ gọi API tạo yêu cầu đồng bộ sau khi đã kiểm tra điều kiện nghiệp vụ\.|
|**Vai trò**|Module nghiệp vụ \(thay mặt Admin, Agent, kế toán viên\)\.|
|**Tiền điều kiện**|Module nghiệp vụ đã kiểm tra: quyền trên MST, khoảng ngày hợp lệ, luồng đang bật, phiên kết nối, hóa đơn thực sự thiếu dữ liệu \(nếu yêu cầu theo tập khóa\)\.|
|**Luồng chính**|**Bước 1:** Module nghiệp vụ gửi yêu cầu\.<br>**Bước 2:** SYNC xác định piepline, flow tương ứng\.<br>**Bước 3:** SYNC kiểm tra kỹ thuật: pipeline, flow được hỗ trợ, tham số bắt buộc đủ và đúng kiểu\.<br>**Bước 4:** SYNC kiểm tra trùng lặp đồng bộ \(tài khoản \+ flow \+ khoảng ngày\) với job đang chạy hoặc đang chờ\.<br>**Bước 5:** SYNC tạo job, ghi trigger ở phương thức Thủ công, gắn mức ưu tiên theo loại yêu cầu\.<br>**Bước 6:** SYNC trả mã job và trạng thái Đã tiếp nhận ngay, không chờ batch hoàn tất; job được đưa vào hàng đợi\.|
|**Luồng thay thế**|**AF\-01:** Yêu cầu tải bổ sung theo tập khóa hóa đơn \(không có khoảng ngày\) → xử lý theo FR\-004, ưu tiên cao\. <br>**AF\-02**: Flow đang có job khác \(không trùng\) → job được xếp hàng theo mức ưu tiên; giới hạn một job chạy tại một thời điểm áp dụng khi thực thi\.|
|**Luồng ngoại lệ**|**EX\-01:** Pipeline/Flow không được hỗ trợ → từ chối, trả mã lỗi\.<br>**EX\-02:** Thiếu tham số bắt buộc hoặc sai kiểu → từ chối, nêu tham số lỗi\.<br>**EX\-03:** Yêu cầu trùng tài khoản \+ flow \+ khoảng ngày với job đang chạy hoặc đang chờ → chặn, trả mã job hiện có\.|
|**Hậu điều kiện**|Có job mới ở trạng thái Đã tiếp nhận hoặc yêu cầu bị từ chối với nguyên nhân rõ\. SYNC không thay đổi dữ liệu hóa đơn ở bước này\.|
|**Quy tắc nghiệp vụ**|SYNC\-BR\-003, SYNC\-BR\-004, SYNC\-BR\-012, SYNC\-BR\-020, SYNC\-BR\-021, SYNC\-BR\-022|
|**Tiêu chí chấp nhận**|**AC\-01:** Yêu cầu hợp lệ → tạo job và trả mã tham chiếu mà không chờ đồng bộ xong\.<br>**AC\-0****2****:** Yêu cầu trùng job đang chạy hoặc đang chờ → bị chặn kèm mã job hiện có\. Luồng đang có job khác \(không trùng\) → job được xếp hàng\.<br>**AC\-0****3****:** Tham số thiếu hoặc sai kiểu → bị từ chối, không tạo job\.<br>**AC\-0****4****:** Mỗi yêu cầu được ghi thành một trigger\.|

##### Đặc tả dữ liệu vào/ra \(API\)

|**Tham số**|**Mô tả**|**Bắt buộc**|**Ghi chú**|
|---|---|---|---|
|Module gọi|INVOIC / TBSS|Có|Dùng cho log và phân quyền kỹ thuật|
|Người yêu cầu|Người dùng thao tác và vai trò<br>|Có|SYNC chỉ ghi nhận, không kiểm tra quyền nghiệp vụ|
|Tài khoản|MST/tài khoản CQT cần đồng bộ|Có||
|Flow|Hóa đơn bán ra, Hóa đơn mua vào, Hóa đơn bán ra MTT, Hóa đơn mua vào MTT, 04/SS|Có||
|Loại hóa đơn|Thường / Máy tính tiền|Khi flow hóa đơn||
|Khoảng ngày|Từ ngày, Đến ngày|Khi đồng bộ theo khoảng|Kiểu ngày hợp lệ|
|Tập khóa hóa đơn|Danh sách bộ khóa hóa đơn|Khi bổ sung||
|Phạm vi|Danh sách / Chi tiết / XML|Theo flow||
|**Kết quả trả về**|Mã job, trạng thái, hoặc mã lỗi và nguyên nhân|||

#### SYNC\-FR\-002: Tiếp nhận yêu cầu đồng bộ tự động

|**Thuộc tính**|**Mô tả chi tiết**|
|---|---|
|**Mã chức năng**|SYNC\-FR\-002|
|**Tên chức năng**|Tiếp nhận yêu cầu đồng bộ tự động|
|**Mô tả**|Cổng tiếp nhận trigger tự động như lịch \(FR\-007\), 04/SS sau job hóa đơn và tác nhân tự động khác\. Riêng job bù từ FR\-008 được phân loại phương thức Thủ công và áp dụng chính sách hàng đợi của FR\-001, không áp dụng quy tắc bỏ lượt tự động tại chức năng này\. Áp dụng cùng kiểm tra kỹ thuật và trùng lặp như FR\-001\.|
|**Trigger**|Scheduler hoặc tác nhân tự động của hệ thống gửi yêu cầu\.|
|**Vai trò**|Hệ thống\.|
|**Tiền điều kiện**|Điều kiện chạy \(job không bị tạm dừng khẩn cấp, tài khoản đủ điều kiện\) do bên phát sinh trigger xác định theo FR\-007 và FR\-008\.|
|**Luồng chính**|**Bước 1:** Nhận yêu cầu tự động kèm loại trigger\.<br>**Bước 2:** Kiểm tra kỹ thuật và trùng lặp như FR\-001\.<br>**Bước 3:** Tạo job, ghi trigger ở phương thức Tự động, gắn mức ưu tiên tự động\.<br>**Bước 4:** Đưa job vào hàng đợi\.|
|**Luồng thay thế**|**AF\-01:** Luồng \(tài khoản \+ flow\) đang có job chạy hoặc đang chờ → bỏ lượt tự động đó, ghi nhận lượt bị bỏ trong log; lượt sau chạy lại theo checkpoint\.|
|**Luồng ngoại lệ**|**EX\-01:** Tham số kỹ thuật sai → từ chối, ghi log\.<br>**EX\-02:** Yêu cầu trùng tài khoản \+ flow \+ khoảng ngày → bỏ qua, ghi log\.|
|**Hậu điều kiện**|Job tự động được tạo hoặc lượt bị bỏ có ghi nhận\.|
|**Quy tắc nghiệp vụ**|SYNC\-BR\-004, SYNC\-BR\-013, SYNC\-BR\-016, SYNC\-BR\-020, SYNC\-BR\-022|
|**Tiêu chí chấp nhận**|**AC\-01:** Yêu cầu tự động được ghi với phương thức Tự động\.<br>**AC\-02:** Luồng đang có job chạy hoặc đang chờ thì lượt tự động bị bỏ, không tạo job\.<br>**AC\-03:** Yêu cầu trùng không tạo job thứ hai\.|

### 2\.2\. SYNC\-UC\-002 – Đồng bộ dữ liệu hóa đơn

#### SYNC\-FR\-003: Đồng bộ danh sách và chi tiết hóa đơn

|**Thuộc tính**|**Mô tả chi tiết**|
|---|---|
|**Mã chức năng**|SYNC\-FR\-003|
|**Tên chức năng**|Đồng bộ danh sách và chi tiết hóa đơn|
|**Mô tả**|Pipeline hóa đơn lấy danh sách/tiêu đề và chi tiết dòng hàng từ Cổng HĐĐT theo từng luồng bán ra, mua vào, bán ra MTT, mua vào MTT. Trong quá trình đọc, phân tích và chuẩn hóa dữ liệu hóa đơn, SYNC nhận diện thông tin liên kết hóa đơn, xác định ngày kê khai theo căn cứ/cấu hình nghiệp vụ được cung cấp và lưu các thông tin này cùng dữ liệu hóa đơn. SYNC chống trùng theo bộ khóa, chỉ ghi các trường thuộc phạm vi SYNC quản lý và bảo toàn dữ liệu người dùng/nghiệp vụ do module khác quản lý\.|
|**Trigger**|Job flow hóa đơn đến lượt thực thi theo hàng đợi\.|
|**Vai trò**|Hệ thống \(Worker\)\.|
|**Tiền điều kiện**|Job đã tiếp nhận; tài khoản có phiên hợp lệ do TAXACC cung cấp; còn hạn mức\.|
|**Luồng chính**|**Bước 1:** Lấy phiên hợp lệ qua TAXACC\.<br>**Bước 2:** Chia khoảng ngày thành các chunk tối đa 31 ngày\.<br>**Bước 3:** Với từng chunk: tải danh sách/tiêu đề hóa đơn theo trang\.<br>**Bước 4:** Đọc và phân tích dữ liệu danh sách/tiêu đề; chuẩn hóa số hóa đơn và xác định bộ khóa. Hóa đơn thiếu MST người bán hoặc số hóa đơn bị từ chối và ghi log lỗi\.<br>**Bước 5:** Đọc thông tin liên kết hóa đơn có trong dữ liệu nguồn; chuẩn hóa thông tin định danh hóa đơn liên quan và xác định quan hệ tương ứng\.<br>**Bước 6:** Xác định ngày kê khai theo căn cứ/cấu hình nghiệp vụ được cung cấp; chuẩn hóa giá trị ngày kê khai\.<br>**Bước 7:** Chống trùng theo bộ khóa; hóa đơn mới thì thêm, hóa đơn đã có thì cập nhật các trường thuộc phạm vi SYNC quản lý, bao gồm thông tin liên kết hóa đơn và ngày kê khai. Không ghi đè dữ liệu người dùng/nghiệp vụ do module khác quản lý, đặc biệt là `hide_status`\.<br>**Bước 8:** Tính hạn mức: mỗi hóa đơn mới theo bộ khóa tính một lần\.<br>**Bước 9:** Tải chi tiết dòng hàng, XML cho hóa đơn thuộc chunk\.<br>**Bước 10:** Chunk hoàn tất thì cập nhật kết quả chunk ngay; tự động thì cập nhật checkpoint theo chunk thành công liên tục\.<br>**Bước 11:** Hết chunk thì tổng hợp kết quả job, thống kê số hóa đơn thiếu chi tiết, thiếu XML, không tải được\.<br>**Bước 12:** Sau commit, phát event\.|
|**Luồng thay thế**|**AF\-01:** Đồng bộ thủ công → không cập nhật `last_sync_date`\.|<br>**AF-02:** Hóa đơn liên quan chưa tồn tại trong hệ thống → SYNC vẫn lưu thông tin định danh và quan hệ lấy được từ dữ liệu nguồn để đối chiếu khi hóa đơn liên quan được đồng bộ sau\.
|**Luồng ngoại lệ**|**EX\-01:** Một chunk lỗi → ghi lỗi chunk, các chunk khác tiếp tục; checkpoint không vượt qua chunk lỗi\.<br>**EX\-02:** Phiên hết hạn → job Chờ phiên \(mục 4\.1\)\.<br>**EX\-03:** Hết hạn mức \(`QUOTA_EXCEEDED`\) → dừng phần chưa tải, giữ phần đã tải, không tự thử lại\.<br>**EX\-04:** CQT giới hạn truy cập \(`LIMIT`\) → chờ theo bảng 4\.2 \(B4\)\.<br>**EX\-05:** Hóa đơn thiếu MST người bán hoặc số hóa đơn → từ chối riêng hóa đơn đó, ghi log, không dừng chunk\.|
|**Hậu điều kiện**|Dữ liệu nguồn hóa đơn được cập nhật; thông tin liên kết hóa đơn và ngày kê khai được lưu theo quy tắc nghiệp vụ; dữ liệu người dùng/nghiệp vụ do module khác quản lý được giữ nguyên; kết quả lưu theo chunk/pha và có thống kê thiếu\.|
|**Quy tắc nghiệp vụ**|SYNC\-BR\-001, SYNC\-BR\-002, SYNC\-BR\-005, SYNC\-BR\-006, SYNC\-BR\-007, SYNC\-BR\-008, SYNC\-BR\-009, SYNC\-BR\-010, SYNC\-BR\-011, SYNC\-BR\-012, SYNC\-BR\-016, SYNC\-BR\-017, SYNC\-BR\-018, SYNC\-BR\-019, SYNC\-BR\-020, SYNC\-BR\-022, SYNC\-BR\-023, SYNC\-BR\-024, SYNC\-BR\-025, SYNC\-BR\-026|
|**Tiêu chí chấp nhận**|**AC-01:** Đồng bộ lại cùng khoảng ngày không tạo hóa đơn trùng\.<br>**AC-02:** Đồng bộ lại không làm mất hoặc thay đổi nhãn, ghi chú, tệp đính kèm và dữ liệu người dùng/nghiệp vụ khác do INVOIC quản lý; ngày kê khai xử lý theo SYNC-BR-026; `hide_status` không bị SYNC thay đổi\.<br>**AC-03:** Chunk xong là kết quả chunk đó hiển thị cho bên đọc ngay, không chờ chunk khác\.<br>**AC-04:** Lỗi một chunk không làm mất kết quả chunk khác; `last_sync_date` không nhảy qua chunk lỗi\.<br>**AC-05:** Đồng bộ thủ công không cập nhật `last_sync_date`\.<br>**AC-06:** Kết thúc job có số hóa đơn thiếu chi tiết, thiếu XML, không tải được\.<br>**AC-07:** Mỗi hóa đơn chỉ tính hạn mức một lần; hết hạn mức thì dừng phần chưa tải, giữ phần đã tải\.<br>**AC-08:** Hóa đơn thường và MTT cùng pipeline, phân biệt bằng tham số loại hóa đơn\.<br>**AC-09:** Khi dữ liệu nguồn có thông tin hóa đơn liên quan, SYNC lưu thông tin định danh và quan hệ tương ứng\.<br>**AC-10:** Khi hóa đơn liên quan chưa tồn tại, SYNC vẫn lưu thông tin quan hệ để đối chiếu sau khi hóa đơn liên quan được đồng bộ\.<br>**AC-11:** SYNC xác định và lưu ngày kê khai theo căn cứ/cấu hình được cung cấp\.<br>**AC-12:** Đồng bộ lại không làm thay đổi `hide_status`; trường này do INVOIC quản lý\.|

#### SYNC\-FR\-004: Đồng bộ bổ sung dữ liệu hóa đơn

|**Thuộc tính**|**Mô tả chi tiết**|
|---|---|
|**Mã chức năng**|SYNC\-FR\-004|
|**Tên chức năng**|Đồng bộ bổ sung dữ liệu hóa đơn|
|**Mô tả**|Tải bổ sung chi tiết hoặc XML cho một hoặc nhiều hóa đơn cụ thể theo tập bộ khóa, ưu tiên cao nhất, phục vụ xem, in, tải hóa đơn tại INVOIC. Khi dữ liệu bổ sung có thông tin phục vụ nhận diện liên kết hóa đơn hoặc xác định ngày kê khai, SYNC xử lý và cập nhật theo SYNC-BR-025, SYNC-BR-026. PDF nhà cung cấp thuộc INVOIC\.|
|**Trigger**|INVOIC gửi yêu cầu bổ sung \(qua FR\-001\) sau khi xác định hóa đơn thiếu chi tiết hoặc XML\.|
|**Vai trò**|Hệ thống \(Worker\)\.|
|**Tiền điều kiện**|INVOIC đã xác định hóa đơn thiếu và đã kiểm tra quyền; tài khoản có phiên hợp lệ\.|
|**Luồng chính**|**Bước 1:** Nhận job bổ sung ưu tiên cao kèm tập bộ khóa và loại tài nguyên\.<br>**Bước 2:** Lấy phiên hợp lệ qua TAXACC\.<br>**Bước 3:** Với từng hóa đơn, tải chi tiết hoặc XML từ CQT\.<br>**Bước 4:** Lưu dữ liệu bổ sung vào vùng nguồn của hóa đơn; nếu dữ liệu bổ sung có thông tin liên kết hóa đơn hoặc ngày kê khai thì xử lý, cập nhật theo SYNC-BR-025 và SYNC-BR-026. Không ghi đè dữ liệu người dùng/nghiệp vụ do module khác quản lý, đặc biệt là `hide_status`\.<br>**Bước 5:** Cập nhật trạng thái theo từng hóa đơn \(thành công, thất bại kèm nguyên nhân, không có tệp\)\.<br>**Bước 6: **Ghi lịch sử đồng bộ\.<br>**Bước 7:** Sau commit, phát event\.|
|**Luồng thay thế**|**AF\-01:** Yêu cầu nhiều hóa đơn \(tải hàng loạt tại INVOIC\) → xử lý từng hóa đơn, trạng thái riêng từng dòng\.|
|**Luồng ngoại lệ**|**EX\-01:** Phiên CQT hết hạn → job Chờ phiên; INVOIC chỉ hiển thị hướng dẫn\.<br>**EX\-02:** Đồng bộ lỗi → trạng thái thất bại cho hóa đơn đó; INVOIC không mở màn hình xem \(INVOIC EX\-01\)\.<br>**EX\-03:** CQT không có XML cho hóa đơn \(ví dụ hóa đơn không mã gửi bảng tổng hợp\) → ghi nhận trạng thái không có tệp, không thử lại \.<br>**EX\-04:** Hết hạn mức → theo FR\-003 EX\-03\.|
|**Hậu điều kiện**|Dữ liệu bổ sung được lưu; trạng thái từng hóa đơn truy vấn được\.|
|**Quy tắc nghiệp vụ**|SYNC\-BR\-001, SYNC\-BR\-002, SYNC\-BR\-005, SYNC\-BR\-006, SYNC\-BR\-011, SYNC\-BR\-012, SYNC\-BR\-016, SYNC\-BR\-017, SYNC\-BR\-018, SYNC\-BR\-019, SYNC\-BR\-020, SYNC\-BR\-022, SYNC\-BR\-023, SYNC\-BR\-024, SYNC\-BR\-025, SYNC\-BR\-026|
|**Tiêu chí chấp nhận**|**AC\-01:** Job bổ sung có ưu tiên cao hơn job thủ công và tự động trong hàng đợi\.<br>**AC\-02:** Trạng thái tra cứu được theo từng hóa đơn trong tập yêu cầu\.<br>**AC\-03:** Không ghi đè dữ liệu người dùng và tệp đính kèm, gồm PDF nhà cung cấp người dùng cập nhật\.<br>**AC\-04:** SYNC không tự lấy PDF từ nhà cung cấp\.<br>**AC\-05:** Lỗi phiên CQT thể hiện bằng trạng thái Chờ phiên để INVOIC hiển thị hướng dẫn\.|

### 2\.3\. SYNC\-UC\-003 – Đồng bộ dữ liệu thông báo 04/SS

#### SYNC\-FR\-005: Đồng bộ dữ liệu thông báo 04/SS

|**Thuộc tính**|**Mô tả chi tiết**|
|---|---|
|**Mã chức năng**|SYNC\-FR\-005|
|**Tên chức năng**|Đồng bộ dữ liệu thông báo 04/SS|
|**Mô tả**|Pipeline 04/SS lấy toàn bộ thông báo từ CQT, lưu vào vùng nguồn của bảng thuộc TBSS\. |
|**Trigger**|\(1\) Thủ công: TBSS gọi SYNC theo yêu cầu người dùng \(FR\-001\)\. <br>\(2\) Tự động: sau khi job hóa đơn của tài khoản hoàn tất hoặc hoàn tất một phần \(FR\-007, FR\-002\)\.|
|**Vai trò**|Hệ thống \(Worker\)\.|
|**Tiền điều kiện**|Job 04/SS đã tiếp nhận; tài khoản có phiên hợp lệ\. Thủ công: TBSS đã kiểm tra điều kiện nghiệp vụ trước khi gọi\.|
|**Luồng chính**|**Bước 1:** Lấy phiên hợp lệ qua TAXACC\.<br>**Bước 2:** Gọi CQT lấy danh sách thông báo 04/SS trong khoảng thời gian của job\.<br>**Bước 3:** Với từng thông báo, lấy toàn văn XML: MST gửi 04/SS, danh sách hóa đơn \(`dshdon`\), trạng thái phản hồi CQT\.<br>**Bước 4:** Kiểm tra chống trùng theo khóa \(MST người bán \+ mã thông báo\)\.<br>**Bước 5:** Lưu thông tin 04/SS đã đồng bộ\.<br>**Bước 6:** Ghi kết quả job, số thông báo nhận, số lỗi\.<br>**Bước 7:** Sau commit, phát event cho TBSS \(FR\-012\)\.|
|**Luồng thay thế**|**AF\-01:** Thông báo đã tồn tại do lần đồng bộ trước → không tạo trùng\.|
|**Luồng ngoại lệ**|**EX\-01:** XML của một thông báo lỗi hoặc không đọc được → ghi lỗi thông báo đó, tiếp tục các thông báo còn lại\.<br>**EX\-02:** Phiên hết hạn → job Chờ phiên\.<br>**EX\-03:** CQT lỗi, timeout → retry theo bảng 4\.2\.|
|**Hậu điều kiện**|Thông báo thô được lưu, truy xuất được XML gốc; event đã phát\. Số lượng 04/SS không tính vào hạn mức hóa đơn\.|
|**Quy tắc nghiệp vụ**|SYNC\-BR\-001, SYNC\-BR\-002, SYNC\-BR\-006, SYNC\-BR\-015, SYNC\-BR\-016, SYNC\-BR\-018, SYNC\-BR\-019, SYNC\-BR\-020, SYNC\-BR\-022, SYNC\-BR\-024|
|**Tiêu chí chấp nhận**|**AC\-01:** SYNC lưu mọi thông báo lấy về\.<br>**AC\-02:** Đồng bộ lại cùng khoảng thời gian không tạo thông báo trùng\.<br>**AC\-03:** XML gốc của mỗi thông báo lưu nguyên vẹn và truy xuất được\.<br>**AC\-04:** Lỗi một thông báo không làm mất các thông báo khác\.<br>**AC\-05:** Sau lưu, event 04/SS được phát cho TBSS\.<br>**AC\-06:** 04/SS tự động chỉ chạy sau khi job hóa đơn hoàn tất hoặc hoàn tất một phần\.|

### 2\.4\. SYNC\-UC\-004 – Quản lý cấu hình và lịch đồng bộ

#### SYNC\-FR\-006: Quản lý cấu hình đồng bộ theo đối tượng

|**Thuộc tính**|**Mô tả chi tiết**|
|---|---|
|**Mã chức năng**|SYNC\-FR\-006|
|**Tên chức năng**|Quản lý cấu hình đồng bộ theo đối tượng|
|**Mô tả**|Admin SYNC cấu hình đồng bộ tự động riêng cho từng đối tượng đồng bộ \(hóa đơn, 04/SS,\.\.\.\)\. Cấu hình là căn cứ để Scheduler tạo job\. Đối tượng là loại dữ liệu \(pipeline\), không gồm tài khoản; cờ bật luồng và ngày bắt đầu theo tài khoản do TAXACC quản lý\.|
|**Trigger**|Admin SYNC mở màn hình Cấu hình đồng bộ\.|
|**Vai trò**|Admin SYNC\.|
|**Tiền điều kiện**|Người dùng có quyền Admin SYNC\.|
|**Luồng chính**|**Bước 1:** Admin mở màn hình; hệ thống hiển thị danh sách cấu hình hiện tại\.<br>**Bước 2:** Admin chọn Thêm và nhập các tham số\.<br>**Bước 3:** Admin chọn Lưu\.<br>**Bước 4:** Hệ thống kiểm tra các tham số bắt buộc và giá trị hợp lệ\.<br>**Bước 5:** Hệ thống lưu cấu hình; Scheduler dùng cấu hình mới từ lần lập lịch kế tiếp \.<br>**Bước 6:** Hệ thống thông báo kết quả\.|
|**Luồng thay thế**|**AF\-01:** Admin tắt Bật đồng bộ tự động → Scheduler không tạo job tự động cho đối tượng đó\.<br>**AF\-02: **Sửa cấu hình: Chọn cấu hình cần sửa → Nhập tham số → Lưu<br>**AF\-02:** Admin đóng màn hình trước khi lưu → không ghi nhận thay đổi\.|
|**Luồng ngoại lệ**|**EX\-01:** Thiếu tham số bắt buộc → từ chối lưu, nêu tham số thiếu\.<br>**EX\-03:** Lưu thất bại → báo lỗi, giữ cấu hình đã lưu trước đó\.|
|**Hậu điều kiện**|Cấu hình từng đối tượng được lưu độc lập\. Cấu hình không thay đổi cờ bật luồng và ngày bắt đầu trên tài khoản \(TAXACC\); job đang chạy không bị hủy\.|
|**Quy tắc nghiệp vụ**|SYNC\-BR\-013, SYNC\-BR\-021|
|**Tiêu chí chấp nhận**|**AC\-01:** Mỗi đối tượng có cấu hình độc lập\.<br>**AC\-02:** Chỉ Admin SYNC xem và sửa cấu hình\.<br>**AC\-03:** Đủ tham số bắt buộc mới lưu được\.<br>**AC\-04:** Tắt Bật đồng bộ tự động thì không phát sinh job tự động cho đối tượng đó\.<br>**AC\-05:** Sửa cấu hình không làm thay đổi cấu hình luồng của tài khoản trên TAXACC\.<br>**AC\-06:** Sửa cấu hình không hủy job đang chạy\.|

##### Đặc tả giao diện

|**Tham số**|**Kiểu dữ liệu**|**Bắt buộc**|**Ý nghĩa**|
|---|---|---|---|
|Đối tượng đồng bộ|Select|Có|Chọn loại dữ liệu: hóa đơn, 04/SS,\.\.\.|
|Bật đồng bộ tự động|Boolean|Có|Cho phép Scheduler tạo job cho đối tượng|
|Chu kỳ đồng bộ|Select/Number|Có|Khoảng thời gian giữa các lần chạy|
|Đơn vị|Select|Có|Đơn vị tính chu kỳ: Ngày / Giờ / Phút|
|Thời gian bắt đầu chạy|Time|Có|Thời điểm trong ngày bắt đầu lịch chạy tự động|
|Cửa sổ quét lùi|Number \(ngày\)|Có|Số ngày quét lại trước checkpoint|

#### SYNC\-FR\-007: Lập lịch và khởi tạo job đồng bộ tự động

|**Thuộc tính**|**Mô tả chi tiết**|
|---|---|
|**Mã chức năng**|SYNC\-FR\-007|
|**Tên chức năng**|Lập lịch và khởi tạo job đồng bộ tự động|
|**Mô tả**|Scheduler tạo job tự động theo cấu hình của từng đối tượng \(FR\-006\)\. Chỉ lấy tài khoản còn phiên hợp lệ và có luồng đang bật\.|
|**Trigger**|Đến thời điểm chạy theo Thời gian bắt đầu chạy và Chu kỳ của đối tượng; hoặc job hóa đơn của tài khoản hoàn tất, hoàn tất một phần \(để kích hoạt 04/SS\)\.|
|**Vai trò**|Hệ thống\.|
|**Tiền điều kiện**|Đối tượng có Bật đồng bộ tự động\.|
|**Luồng chính**|**Bước 1:** Đến thời điểm chạy, Scheduler đọc cấu hình đối tượng\.<br>**Bước 2:** Lấy từ TAXACC các tài khoản còn phiên hợp lệ và luồng đang bật, gồm cả tài khoản đang ẩn\.<br>**Bước 3:** Xác định khoảng ngày từng luồng: lần đầu từ ngày bắt đầu của luồng; các lần sau từ `last_sync_date` của đúng tài khoản/luồng/pha, lùi theo Cửa sổ quét lùi\.<br>**Bước 4:** Gửi từng yêu cầu qua FR\-002\.<br>**Bước 5:** Khi job hóa đơn của tài khoản hoàn tất hoặc hoàn tất một phần, gửi yêu cầu 04/SS qua FR\-002\.|
|**Luồng thay thế**|**AF\-01:** Tài khoản đang có phiên chạy → bỏ lượt\.|
|**Luồng ngoại lệ**|**EX\-01:** Đối tượng tắt Bật đồng bộ tự động → không tạo job\.<br>**EX\-02:** Không lấy được tài khoản hoặc cấu hình luồng từ TAXACC → ghi lỗi, không tạo job, chờ lượt sau\.<br>**EX\-03:** Tài khoản không có phiên hợp lệ → không tạo job cho tài khoản đó, ghi nhận\.|
|**Hậu điều kiện**|Các job tự động được tạo; lịch sử ghi theo trigger\.|
|**Quy tắc nghiệp vụ**|SYNC\-BR\-010, SYNC\-BR\-013, SYNC\-BR\-016, SYNC\-BR\-017, SYNC\-BR\-018, SYNC\-BR\-020, SYNC\-BR\-022|
|**Tiêu chí chấp nhận**|**AC\-01:** Thời gian chạy và chu kỳ lấy từ cấu hình của đối tượng, không lấy từ tài khoản CQT\.<br>**AC\-02:** Chỉ xử lý luồng đang bật; tài khoản ẩn vẫn được đồng bộ nếu đủ điều kiện\.<br>**AC\-03:** Lần tự động đầu tiên lấy từ ngày bắt đầu của luồng; lần sau theo `last_sync_date` trừ cửa sổ quét lùi\.<br>**AC\-04:** 04/SS tự động chỉ phát sinh sau khi job hóa đơn hoàn tất hoặc hoàn tất một phần\.<br>**AC\-05:** Tài khoản đang có phiên chạy thì bỏ lượt\.|

#### SYNC\-FR\-008: Bù đồng bộ khi thay đổi cấu hình

|**Thuộc tính**|**Mô tả chi tiết**|
|---|---|
|**Mã chức năng**|SYNC\-FR\-008 |
|**Tên chức năng**|Bù đồng bộ khi thay đổi cấu hình|
|**Mô tả**|Khi TAXACC xác nhận cấu hình luồng của tài khoản thay đổi, SYNC xem xét và tạo job bù theo phạm vi và điều kiện xác định\. TAXACC sở hữu cấu hình, SYNC không thay đổi cấu hình đó\.|
|**Trigger**|TAXACC thông báo thay đổi cấu hình đã lưu \(bật luồng, lùi ngày bắt đầu về trước mốc đã xử lý\)\.|
|**Vai trò**|Hệ thống\.|
|**Tiền điều kiện**|Cấu hình mới đã được TAXACC lưu thành công\.|
|**Luồng chính**|**Bước 1:** Nhận thông báo thay đổi \(tài khoản, luồng, ngày bắt đầu cũ và mới\)\.<br>**Bước 2:** Xác định khoảng ngày cần bù \(phần được bổ sung\):<br>- Bật luồng: từ `last_sync_date` đến ngày hiện tại<br>- Thay đổi ngày: từ Ngày bắt đầu mới đến ngày ngay trước Ngày bắt đầu cũ\.<br>**Bước 3:** Gửi yêu cầu bù qua cơ chế tiếp nhận job, phân loại phương thức Thủ công và áp dụng chính sách hàng đợi của FR\-001\. Job bù phải được giữ trong hàng đợi khi luồng đang bận, không bị bỏ lượt theo quy tắc dành cho job tự động tại FR\-002; khi luồng khả dụng, job được lấy ra xử lý theo thứ tự ưu tiên của hàng đợi thủ công\.|**Luồng thay thế**|**AF\-01:** Thay đổi không mở rộng khoảng dữ liệu → không tạo job bù\.|
|**Hậu điều kiện**|Job bù được tạo nếu có khoảng cần bù\.|
|**Quy tắc nghiệp vụ**|SYNC\-BR\-004, SYNC\-BR\-010, SYNC\-BR\-014, SYNC\-BR\-016, SYNC\-BR\-017, SYNC\-BR\-018, SYNC\-BR\-019, SYNC\-BR\-020, SYNC\-BR\-022|
|**Tiêu chí chấp nhận**|**AC\-01:** Lùi ngày bắt đầu về trước mốc đã xử lý thì phát sinh job bù cho khoảng được bổ sung\.<br>**AC\-0****2****:** SYNC không sửa cấu hình của TAXACC\.<br>**AC\-03:** Job bù được ghi nhận với phương thức Thủ công và được đưa vào hàng đợi theo chính sách của FR\-001\.<br>**AC\-04:** Khi luồng đang có job chạy hoặc đang chờ, job bù vẫn được giữ trong hàng đợi, không bị bỏ lượt như job tự động\.<br>**AC\-05:** Khi luồng khả dụng, job bù được lấy ra xử lý theo thứ tự ưu tiên của hàng đợi thủ công; khoảng ngày cần bù được giữ nguyên\.

#### SYNC\-FR\-009: Tra cứu lịch sử và nhật ký đồng bộ

|**Thuộc tính**|**Mô tả chi tiết**|
|---|---|
|**Mã chức năng**|SYNC\-FR\-009|
|**Tên chức năng**|Tra cứu lịch sử và nhật ký đồng bộ|
|**Mô tả**|Màn hình Lịch sử đồng bộ: tra cứu theo tài khoản, đối tượng, phương thức, thời gian; xem trigger, chunk, pha, trạng thái, tiến độ, nguyên nhân lỗi\. Admin SYNC xem toàn hệ thống\.|
|**Trigger**|Người dùng mở màn hình Lịch sử đồng bộ\.|
|**Vai trò**|Admin SYNC, Agent, kế toán viên \(theo phạm vi tài khoản được gán\)\.|
|**Luồng chính**|**Bước 1:** Người dùng mở màn hình, chọn bộ lọc\.<br>**Bước 2:** SYNC lấy lịch sử trong phạm vi quyền, gom theo trigger\.<br>**Bước 3:** Hiển thị tổng quan từng trigger: trạng thái, tiến độ, kết quả\.<br>**Bước 4:** Người dùng chọn trigger để xem chunk, pha, trạng thái, số lượng, mã lỗi và nguyên nhân\.|
|**Luồng thay thế**|**AF\-01:** Đổi bộ lọc hoặc phân trang → tải lại dữ liệu, không phát sinh yêu cầu đồng bộ\.|
|**Luồng ngoại lệ**|**EX\-01:** Không có bản ghi → danh sách rỗng\.<br>**EX\-02:** Không tải được → báo lỗi, cho phép tải lại\.|
|**Hậu điều kiện**|Không thay đổi dữ liệu\.|
|**Quy tắc nghiệp vụ**|SYNC\-BR\-020, SYNC\-BR\-021, SYNC\-BR\-022, SYNC\-BR\-023, SYNC\-BR\-024|
|**Tiêu chí chấp nhận**|**AC\-01:** Lọc theo tài khoản, đối tượng, phương thức \(tự động/thủ công\), từ ngày, đến ngày\.<br>**AC\-02:** Mỗi yêu cầu là một trigger; kết quả ở cấp chunk và pha\.<br>**AC\-03:** Không kết luận trigger thành công chỉ vì một chunk thành công\.<br>**AC\-04:** Admin SYNC xem toàn hệ thống; Agent, kế toán viên chỉ xem tài khoản được gán\.<br>**AC\-05:** Mỗi lỗi hiển thị mã, nhóm, nguyên nhân, chunk/pha\.<br>**AC\-06:** Nhật ký không chứa mật khẩu, token\.<br>**AC\-07:** Đổi bộ lọc hoặc phân trang không tạo job mới\.|

##### Đặc tả giao diện – Bộ lọc

|**Tên trường**|**Mô tả**|**Kiểu dữ liệu**|**Bắt buộc**|**Giá trị hợp lệ**|
|---|---|---|---|---|
|Tài khoản|Tài khoản CQT|Select|Có|Theo phạm vi phân quyền|
|Đối tượng|Loại dữ liệu đồng bộ|Select|Có|Hóa đơn bán ra, mua vào \(thường/MTT\), bổ sung chi tiết/XML, 04/SS|
|Phương thức|Kiểu kích hoạt|Select|Không|Tự động / Thủ công|
|Từ ngày|Ngày bắt đầu tra cứu|Date|Không|Không lớn hơn Đến ngày|
|Đến ngày|Ngày kết thúc tra cứu|Date|Không|Không nhỏ hơn Từ ngày|

##### Thông tin lịch sử và chi tiết

|**Nhóm**|**Trường**|**Mô tả**|
|---|---|---|
|Trigger|Thời điểm, phương thức, người yêu cầu, khoảng ngày yêu cầu|Thông tin yêu cầu tổng thể|
|Trigger|Trạng thái tổng hợp, tổng kết|Số chunk thành công/lỗi/đang chạy; số hóa đơn tổng, tải thành công, mới; thống kê thiếu chi tiết/XML/không tải được|
|Chunk|Khoảng ngày chunk|Tối đa 31 ngày lịch|
|Chunk/pha|Pha, trạng thái, kết quả/số lượng, nguyên nhân lỗi|Mã lỗi và thông tin hiển thị được cho người dùng|

#### 

---

---

## 3. Yêu cầu Phi chức năng và Chính sách xử lý

## 3\. Yêu cầu phi chức năng

|**Mã**|**Yêu cầu / ràng buộc**|**Phạm vi áp dụng**|
|---|---|---|
|NFR\-01|Tiếp nhận yêu cầu trả mã job ngay, không chờ batch hoàn tất\. Mục tiêu ưu tiên đồng bộ chi tiết một hóa đơn ≤ 5 giây \(theo INVOIC NFR\-01\); chỉ tiêu cho các tác vụ khác chưa xác định\.|FR\-001, FR\-004|
|NFR\-02|Chạy lại, retry, event lặp không tạo bản ghi trùng; job gián đoạn chạy tiếp được, không bỏ sót phần chưa xử lý\.|FR\-003 đến FR\-005, FR\-008|
|NFR\-03|Lỗi một chunk không làm mất kết quả chunk khác; checkpoint không nhảy qua chunk lỗi\.|FR\-003|
|NFR\-04|Có cơ chế giới hạn đồng thời, khóa phiên, khóa chunk, throttle khi gọi Cổng HĐĐT|FR\-003 đến FR\-005|
|NFR\-05|Quyền truy cập kiểm tra phía server theo vai trò và phạm vi tài khoản, không chỉ ẩn thao tác trên giao diện\.|FR\-001, FR\-006, FR\-009|
|NFR\-06|Không ghi mật khẩu, token vào log; có log theo trigger, đối tượng, chunk, pha\.|Toàn module|
|NFR\-07|Truy vấn lịch sử phân trang, đối chiếu bộ khóa dùng truy vấn có chỉ mục\.|FR\-003, FR\-005, FR\-009|
|NFR\-08|Thông báo lỗi rõ nguyên nhân bằng tiếng Việt; hỗ trợ Chrome, Firefox bản ổn định gần nhất \(màn Cấu hình, Lịch sử\)\.|FR\-006, FR\-009|

---

## 4\. Ghi chú trạng thái và chính sách lỗi

### 4\.1\. Trạng thái job 

|**Trạng thái**|**Ý nghĩa**|**Chuyển tới**|
|---|---|---|
|Đã tiếp nhận|Đã tạo, chờ hàng đợi|Đang chạy|
|Đang chạy|Worker đang thực thi|Chờ phiên, Chờ thử lại, Hoàn tất, Hoàn tất một phần, Thất bại|
|Chờ phiên|Phiên CQT hết hạn, chờ TAXACC có phiên hợp lệ|Đang chạy, Thất bại|
|Chờ thử lại|Lỗi tạm thời, chờ lượt retry|Đang chạy, Thất bại|
|Hoàn tất|Mọi chunk/pha thành công|\(kết thúc\)|
|Hoàn tất một phần|Có chunk thành công và có chunk lỗi hoặc chưa xong|\(kết thúc\)|
|Thất bại|Không có chunk thành công hoặc hết lượt thử lại|\(kết thúc\)|

### 4\.2\. Chính sách thử lại

|**Mã**|**Loại lỗi**|**Tự động thử lại**|**Cách xử lý**|
|---|---|---|---|
|B1|Lỗi kết nối tạm thời, timeout, 5xx|Có, tối đa 3 lần|Quét lại sau 5 phút|
|B2|CQT trả sai loại dữ liệu|Có, tối đa 3 lần|Xếp cùng nhóm B1|
|B3|Lỗi phiên/token hết hạn|Chỉ sau khi có phiên hợp lệ|Job Chờ phiên; TAXACC xử lý đăng nhập; có phiên thì quét lại với bộ đếm mới; thất bại giữ trạng thái lỗi|
|B4|CQT giới hạn truy cập \(`LIMIT`\)|Có điều kiện|Chờ theo thời gian CQT trả về; không có thì dùng tham số Admin SYNC|
|B5|Hết hạn mức \(`QUOTA_EXCEEDED`\)|Không|Dừng, giữ dữ liệu đã tải; lượt kế tiếp tiếp tục khi có thêm hạn mức|
|B6|Lỗi nội bộ xử lý/lưu dữ liệu|Không tự động|Ghi log, hiển thị lỗi, thử lại thủ công nếu đủ điều kiện|
|B7|Dữ liệu hóa đơn không hợp lệ \(thiếu MST người bán hoặc số hóa đơn\) |Không|Từ chối hóa đơn đó, ghi log, tiếp tục các hóa đơn khác|

### 4\.3\. Quy ước tích hợp 

- **API tạo yêu cầu \(module nghiệp vụ → SYNC\):** FR\-001\. Trả mã job hoặc lỗi\.

- **API trạng thái \(SYNC → module nghiệp vụ\):** SYNC\-BR\-023\. Trả trạng thái job, tiến độ chunk/pha, trạng thái từng hóa đơn \(job bổ sung\), thống kê thiếu chi tiết, thiếu XML, không tải được, nguyên nhân lỗi\.

- **Event \(SYNC → RISK, TBSS, INVOIC\):** SYNC\-BR\-018\. Phát sau commit, mang định danh và metadata\.

- **API TAXACC \(SYNC → TAXACC\):** lấy phiên hợp lệ, danh sách tài khoản và cấu hình luồng; nhận thông báo thay đổi cấu hình \(FR\-008\)\.

---
