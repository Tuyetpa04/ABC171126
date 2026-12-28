# DOC-05 — Ca sử dụng Phân hệ Đồng bộ Dữ liệu (SYNC)

| **Phiên bản** | **Ngày**   | **Tác giả** | **Trạng thái** |
| ------------- | ---------- | ----------- | -------------- |
| 0.1           | 2026-12-25 | BA          | Draft          |

> **Phân hệ:** `SYNC` — Đồng bộ dữ liệu từ cơ quan thuế  
> **Căn cứ tài liệu:** *mSMI - Tài liệu HDSD phần mềm quản lý rủi ro hóa đơn.docx*.  
> **Căn cứ pháp lý:** Luật Quản lý thuế số 108/2025/QH15; Nghị định số 254/2026/NĐ-CP; Thông tư số 91/2026/TT-BTC; Quyết định số 1233/QĐ-CT ngày 27/08/2026.

---

## 1. Danh sách Ca sử dụng (Use Cases Register)

| **UC ID** | **Tên** | **Actor chính** | **Priority** | **Trace (BR/FR)** |
| --------- | ------- | --------------- | ------------ | ----------------- |
| **SYNC-UC-001** | Tiếp nhận yêu cầu đồng bộ | Module nghiệp vụ, Scheduler, hệ thống | Must | SYNC-BR-001, SYNC-BR-002, SYNC-BR-013, SYNC-BR-015, SYNC-BR-016<br>SYNC-FR-001, SYNC-FR-002 |
| **SYNC-UC-002** | Đồng bộ dữ liệu hóa đơn | Worker SYNC; INVOIC là module yêu cầu | Must | SYNC-BR-002, SYNC-BR-003, SYNC-BR-004, SYNC-BR-005, SYNC-BR-006, SYNC-BR-010, SYNC-BR-011, SYNC-BR-012, SYNC-BR-013, SYNC-BR-015, SYNC-BR-016<br>SYNC-FR-003, SYNC-FR-004, SYNC-FR-005 |
| **SYNC-UC-003** | Đồng bộ dữ liệu thông báo 04/SS | Worker SYNC; TBSS là module yêu cầu/nhận dữ liệu | Must | SYNC-BR-009, SYNC-BR-010, SYNC-BR-011, SYNC-BR-012, SYNC-BR-013, SYNC-BR-015, SYNC-BR-016<br>SYNC-FR-006 |
| **SYNC-UC-004** | Quản lý cấu hình và lịch đồng bộ | Admin SYNC, Scheduler, TAXACC | Must | SYNC-BR-002, SYNC-BR-005, SYNC-BR-007, SYNC-BR-008, SYNC-BR-010, SYNC-BR-013, SYNC-BR-014, SYNC-BR-015, SYNC-BR-016<br>SYNC-FR-007, SYNC-FR-008, SYNC-FR-009 |
| **SYNC-UC-005** | Theo dõi và xử lý lỗi đồng bộ | Admin SYNC, Agent, Kế toán viên | Must | SYNC-BR-013, SYNC-BR-014, SYNC-BR-015, SYNC-BR-016<br>SYNC-FR-010 |
| **SYNC-UC-006** | Đồng bộ chứng từ TNCN | Worker SYNC; TNCN là module yêu cầu/nhận dữ liệu | Must | SYNC-BR-001, SYNC-BR-002, SYNC-BR-010, SYNC-BR-011, SYNC-BR-012, SYNC-BR-013, SYNC-BR-015, SYNC-BR-016, SYNC-BR-017<br>SYNC-FR-011, SYNC-FR-012, SYNC-FR-013 |

---

## 2. Đặc tả Chi tiết Ca sử dụng

### 2.1. SYNC-UC-001 — Tiếp nhận yêu cầu đồng bộ

- **Actor**: Module nghiệp vụ, Scheduler, TAXACC.
- **Preconditions**: Yêu cầu đồng bộ được gửi đến SYNC qua cơ chế tích hợp; các thông tin cần thiết để xác định pipeline, flow, tài khoản và phạm vi đồng bộ được cung cấp trong yêu cầu.
- **Main Flow**:
  1. SYNC tiếp nhận yêu cầu đồng bộ qua API/tích hợp.
  2. SYNC đọc và xác định pipeline, flow, tài khoản, phương thức kích hoạt và phạm vi đồng bộ từ thông tin yêu cầu.
  3. SYNC kiểm tra pipeline/flow có được hỗ trợ hay không; các tham số bắt buộc có đầy đủ và đúng kiểu dữ liệu hay không.
  4. SYNC kiểm tra yêu cầu có trùng với job đang chạy hoặc đang chờ theo quy tắc chống trùng tương ứng hay không.
  5. Nếu yêu cầu hợp lệ và không trùng, SYNC tạo job, ghi nhận trigger và phương thức kích hoạt; đồng thời xác định mức ưu tiên theo loại yêu cầu.
  6. SYNC đưa job vào hàng đợi theo chính sách tương ứng.
  7. SYNC trả mã job và trạng thái Đã tiếp nhận cho bên gửi; không chờ job thực thi hoàn tất.
- **Alternative Flow**:
  - **AF-01 — Có job khác cùng tài khoản/flow:** Nếu tài khoản/flow đang có job chạy hoặc chờ nhưng yêu cầu hiện tại không trùng, SYNC vẫn tiếp nhận và xếp job vào hàng đợi theo mức ưu tiên; giới hạn một job chạy tại một thời điểm được áp dụng khi thực thi.
- **Exceptions**:
  - **EX-01:** Nếu pipeline/flow không được hỗ trợ, SYNC từ chối yêu cầu và trả mã lỗi.
  - **EX-02:** Nếu thiếu tham số bắt buộc hoặc tham số sai kiểu, SYNC từ chối yêu cầu và nêu tham số lỗi; không tạo job.
  - **EX-03:** Nếu yêu cầu trùng với job đang chạy hoặc đang chờ theo quy tắc chống trùng, SYNC không tạo job mới và trả mã job hiện có hoặc thông tin nhận diện job trùng.
- **Postconditions**: Yêu cầu hợp lệ được ghi nhận thành job, có trigger, phương thức kích hoạt, phạm vi và mức ưu tiên tương ứng; bên gửi nhận được mã job cùng trạng thái tiếp nhận. Yêu cầu không hợp lệ hoặc trùng không tạo job mới. SYNC không thay đổi dữ liệu nghiệp vụ tại bước tiếp nhận.

### 2.2. SYNC-UC-002 — Đồng bộ dữ liệu hóa đơn

- **Actor**: Worker SYNC; INVOIC là module yêu cầu.
- **Preconditions**: Job đồng bộ hóa đơn đã được tiếp nhận; tài khoản có phiên CQT hợp lệ do TAXACC cung cấp và còn hạn mức xử lý.
- **Main Flow**:
  1. Worker SYNC lấy phiên CQT hợp lệ thông qua TAXACC.
  2. SYNC chia khoảng ngày của job thành các chunk liên tiếp, mỗi chunk tối đa 31 ngày.
  3. Với từng chunk, SYNC tải danh sách/tiêu đề hóa đơn theo từng trang từ Cổng HĐĐT.
  4. SYNC đọc, phân tích dữ liệu danh sách/tiêu đề, chuẩn hóa số hóa đơn và xác định bộ khóa; hóa đơn thiếu MST người bán hoặc số hóa đơn bị từ chối riêng và ghi log lỗi.
  5. SYNC đọc thông tin liên kết hóa đơn có trong dữ liệu nguồn, chuẩn hóa định danh hóa đơn liên quan và xác định quan hệ tương ứng.
  6. Với hóa đơn chưa tồn tại theo bộ khóa, SYNC xác định ngày kê khai theo căn cứ/cấu hình nghiệp vụ được cung cấp (Ngày lập, Ngày ký hoặc Ngày cấp mã) và chuẩn hóa giá trị ngày kê khai. Nếu hóa đơn mới không có dữ liệu của trường ngày được chọn làm căn cứ, SYNC không tự thay bằng trường ngày còn lại và không tự suy đoán ngày kê khai.
  7. SYNC chống trùng theo bộ khóa. Hóa đơn mới được thêm và ghi nhận ngày kê khai theo bước 6. Hóa đơn đã tồn tại được cập nhật các trường thuộc phạm vi SYNC quản lý, gồm thông tin liên kết hóa đơn; SYNC không gán, không bổ sung và không ghi đè ngày kê khai, kể cả khi trường này đang trống. SYNC không ghi đè dữ liệu người dùng/nghiệp vụ do module khác quản lý, đặc biệt là `hide_status`.
  8. SYNC tính hạn mức, mỗi hóa đơn mới theo bộ khóa chỉ được tính một lần.
  9. SYNC tải chi tiết dòng hàng và XML cho các hóa đơn thuộc chunk.
  10. Khi chunk hoàn tất, SYNC cập nhật kết quả chunk ngay; với đồng bộ tự động, cập nhật checkpoint theo chunk thành công liên tục.
  11. Khi hết các chunk, SYNC tổng hợp kết quả job và thống kê số hóa đơn thiếu chi tiết, thiếu XML hoặc không tải được.
  12. Sau khi dữ liệu commit thành công, SYNC phát event theo cơ chế tích hợp.
- **Alternative Flow**:
  - **AF-01 — Đồng bộ thủ công:** Nếu job được tạo từ yêu cầu thủ công, SYNC không cập nhật `last_sync_date`.
  - **AF-02 — Hóa đơn liên quan chưa tồn tại:** Nếu hóa đơn liên quan chưa có trong hệ thống, SYNC vẫn lưu thông tin định danh và quan hệ lấy được từ dữ liệu nguồn để đối chiếu khi hóa đơn liên quan được đồng bộ sau.
  - **AF-03 — CQT không có XML:** Nếu CQT không cung cấp XML cho hóa đơn, SYNC ghi nhận trạng thái không có tệp và không tự động thử lại tài nguyên này.
  - **AF-04 — Đồng bộ bổ sung theo tập khóa (SYNC-FR-005):** Nếu job là yêu cầu bổ sung chi tiết hoặc XML cho tập hóa đơn được chỉ định, SYNC đưa job vào hàng đợi với mức ưu tiên cao nhất; khi flow đang bận, giữ job trong hàng đợi và không bỏ lượt như job tự động. SYNC lấy phiên CQT hợp lệ, với từng bộ khóa chỉ tải loại tài nguyên được yêu cầu, không truy vấn lại danh sách/tiêu đề, không mở rộng tập khóa và không tải loại tài nguyên ngoài yêu cầu. Kết quả được ghi riêng theo từng hóa đơn; CQT không có XML thì ghi nhận trạng thái không có XML, không tự động thử lại. Sau khi commit thành công, SYNC phát event theo cơ chế tích hợp.
- **Exceptions**:
  - **EX-01:** Nếu một chunk lỗi, SYNC ghi nhận lỗi chunk và tiếp tục các chunk khác; checkpoint không được vượt qua chunk lỗi.
  - **EX-02:** Nếu phiên CQT hết hạn, job chuyển sang Chờ phiên và chỉ tiếp tục khi có phiên hợp lệ.
  - **EX-03:** Nếu CQT trả `QUOTA_EXCEEDED`, SYNC dừng phần chưa tải, giữ phần đã tải thành công và không tự động thử lại phần bị dừng do hết hạn mức.
  - **EX-04:** Nếu CQT trả `LIMIT`, SYNC chờ theo chính sách tại mục 4.2 và thử lại theo quy định.
  - **EX-05:** Nếu hóa đơn thiếu MST người bán hoặc số hóa đơn, SYNC từ chối riêng hóa đơn đó, ghi log và tiếp tục xử lý các hóa đơn còn lại.
- **Postconditions**: Dữ liệu nguồn hóa đơn được cập nhật; thông tin liên kết hóa đơn được lưu theo quy tắc nghiệp vụ; ngày kê khai chỉ được gán cho hóa đơn mới theo cấu hình, hóa đơn đã tồn tại giữ nguyên ngày kê khai kể cả khi đang trống; dữ liệu người dùng/nghiệp vụ do module khác quản lý được giữ nguyên; kết quả được lưu theo chunk/pha và có thống kê các hóa đơn thiếu chi tiết, thiếu XML hoặc không tải được. Với job bổ sung, chỉ tài nguyên được yêu cầu của tập khóa chỉ định được cập nhật.

### 2.3. SYNC-UC-003 — Đồng bộ dữ liệu thông báo 04/SS

- **Actor**: Worker SYNC; TBSS là module yêu cầu/nhận dữ liệu.
- **Preconditions**: Job đồng bộ 04/SS đã được tiếp nhận; tài khoản có phiên CQT hợp lệ. Với yêu cầu thủ công, TBSS đã kiểm tra điều kiện nghiệp vụ trước khi gọi SYNC.
- **Main Flow**:
  1. Worker SYNC lấy phiên CQT hợp lệ thông qua TAXACC.
  2. SYNC gọi CQT lấy danh sách thông báo 04/SS trong khoảng thời gian của job.
  3. Với từng thông báo, SYNC lấy toàn văn XML và đọc các thông tin gồm MST gửi 04/SS, danh sách hóa đơn (`dshdon`) và trạng thái phản hồi CQT.
  4. SYNC kiểm tra trùng theo khóa MST người bán + mã thông báo.
  5. SYNC lưu thông tin thông báo 04/SS và XML gốc vào vùng dữ liệu nguồn phục vụ TBSS.
  6. SYNC ghi nhận kết quả job, gồm số thông báo nhận được và số lỗi.
  7. Sau khi dữ liệu commit thành công, SYNC phát event cho TBSS.
- **Alternative Flow**:
  - **AF-01 — Thông báo đã tồn tại:** Nếu thông báo đã tồn tại theo khóa MST người bán + mã thông báo, SYNC không tạo bản ghi trùng.
- **Exceptions**:
  - **EX-01:** Nếu XML của một thông báo lỗi hoặc không đọc được, SYNC ghi lỗi cho thông báo đó và tiếp tục xử lý các thông báo còn lại.
  - **EX-02:** Nếu phiên CQT hết hạn, job chuyển sang Chờ phiên.
  - **EX-03:** Nếu CQT phát sinh lỗi hoặc timeout, SYNC retry theo chính sách tại mục 4.2.
- **Postconditions**: Thông báo 04/SS thô và XML gốc được lưu, có thể truy xuất; event được phát sau commit thành công. Số lượng thông báo 04/SS không tính vào hạn mức hóa đơn.

### 2.4. SYNC-UC-004 — Quản lý cấu hình và lịch đồng bộ

- **Actor**: Admin SYNC; Scheduler; TAXACC.
- **Preconditions**: Với cấu hình, Admin SYNC đã đăng nhập và có quyền. Với lập lịch, đã có cấu hình đối tượng đã lưu. Với bù đồng bộ, TAXACC đã lưu thay đổi cấu hình luồng và gửi thông báo sang SYNC.
- **Main Flow — Quản lý cấu hình đồng bộ (SYNC-FR-007)**:
  1. Admin SYNC mở màn hình cấu hình; hệ thống hiển thị danh sách cấu hình đồng bộ hiện tại theo từng đối tượng dữ liệu.
  2. Admin SYNC chọn thêm mới hoặc chọn cấu hình cần chỉnh sửa và nhập các tham số cấu hình.
  3. Admin SYNC yêu cầu lưu; hệ thống kiểm tra các tham số bắt buộc và giá trị hợp lệ.
  4. Nếu hợp lệ, hệ thống lưu cấu hình và thông báo kết quả.
  5. Cấu hình đã lưu được Scheduler sử dụng từ lần lập lịch kế tiếp; việc lưu cấu hình không làm thay đổi cờ bật flow hoặc ngày bắt đầu flow do TAXACC quản lý.
- **Alternative Flow**:
  - **AF-01 — Tắt đồng bộ tự động:** Nếu Admin SYNC tắt đồng bộ tự động của một đối tượng, Scheduler không tạo job tự động cho đối tượng đó.
  - **AF-02 — Hủy thao tác cấu hình:** Nếu Admin SYNC đóng màn hình trước khi lưu, hệ thống không ghi nhận thay đổi.
  - **AF-03 — Lập lịch tự động (SYNC-FR-008):** Khi đến lượt theo cấu hình đối tượng, Scheduler đọc cấu hình đã lưu. Nếu đối tượng đang tắt, Scheduler không tạo yêu cầu. Nếu đang bật, Scheduler lấy từ TAXACC các tài khoản có phiên hợp lệ và luồng đang bật, rồi gửi yêu cầu đồng bộ tự động. Khi job hóa đơn hoàn tất hoặc hoàn tất một phần, Scheduler phát sinh yêu cầu 04/SS tự động cho tài khoản đó. Chi tiết khoảng ngày và điều kiện lập lịch theo SYNC-BR-007 và SYNC-FR-008.
  - **AF-04 — Bù đồng bộ khi đổi cấu hình luồng (SYNC-FR-009):** SYNC nhận thông báo thay đổi cấu hình luồng đã lưu từ TAXACC và không sửa cấu hình thuộc TAXACC. Nếu thay đổi làm phát sinh khoảng dữ liệu cần đồng bộ, SYNC tạo yêu cầu bù; nếu không, SYNC không tạo job bù. Chi tiết khoảng bù và hàng đợi theo SYNC-BR-008 và SYNC-FR-009.
- **Exceptions**:
  - **EX-01:** Nếu người thao tác không có quyền Admin SYNC, hệ thống từ chối xem hoặc thay đổi cấu hình.
  - **EX-02:** Nếu thiếu tham số bắt buộc hoặc giá trị cấu hình không hợp lệ, hệ thống từ chối lưu và nêu nguyên nhân; cấu hình đã lưu trước đó tiếp tục được áp dụng.
  - **EX-03:** Nếu lưu cấu hình thất bại, hệ thống giữ nguyên cấu hình đã lưu trước đó.
  - **EX-04:** Nếu không lấy được danh sách tài khoản hoặc cấu hình flow từ TAXACC, Scheduler ghi lỗi, không tạo job cho phạm vi chưa xác định được và chờ lượt sau.
  - **EX-05:** Nếu tài khoản không có phiên hợp lệ hoặc flow không bật, Scheduler không tạo job cho tài khoản/flow đó.
  - **EX-06:** Nếu job hóa đơn thất bại hoàn toàn hoặc chưa kết thúc, Scheduler không kích hoạt 04/SS theo kết quả job đó.
- **Postconditions**: Cấu hình đồng bộ theo đối tượng được lưu độc lập; Scheduler dùng cấu hình đã lưu để lập lịch và gửi yêu cầu tự động khi đủ điều kiện. Khi TAXACC báo đổi cấu hình luồng làm mở rộng phạm vi dữ liệu, SYNC tạo yêu cầu bù. SYNC không thay đổi cờ bật flow hoặc ngày bắt đầu flow do TAXACC quản lý, và không hủy job đang chạy khi cấu hình lịch thay đổi.

### 2.5. SYNC-UC-005 — Theo dõi và xử lý lỗi đồng bộ

- **Actor**: Admin SYNC, Agent, Kế toán viên.
- **Preconditions**: Người dùng đã đăng nhập và có quyền tra cứu lịch sử trong phạm vi tài khoản được phân quyền; Admin SYNC được xem lịch sử toàn hệ thống.
- **Main Flow**:
  1. Người dùng mở màn hình Lịch sử đồng bộ và chọn các điều kiện lọc.
  2. SYNC truy vấn lịch sử trong phạm vi quyền của người dùng và gom kết quả theo từng trigger.
  3. Hệ thống hiển thị thông tin tổng quan từng trigger, gồm trạng thái, tiến độ và kết quả.
  4. Người dùng chọn một trigger để xem chi tiết chunk và pha, gồm khoảng ngày, trạng thái, số lượng/kết quả xử lý, mã lỗi và nguyên nhân.
- **Alternative Flow**:
  - **AF-01 — Thay đổi bộ lọc hoặc phân trang:** Nếu người dùng đổi bộ lọc, sắp xếp hoặc chuyển trang, hệ thống tải lại dữ liệu; không phát sinh yêu cầu đồng bộ mới.
- **Exceptions**:
  - **EX-01:** Nếu không có bản ghi phù hợp, hệ thống hiển thị danh sách rỗng.
  - **EX-02:** Nếu người dùng không có quyền hoặc tài khoản nằm ngoài phạm vi được phép tra cứu, hệ thống từ chối truy cập dữ liệu tương ứng.
  - **EX-03:** Nếu điều kiện thời gian không hợp lệ, hệ thống thông báo lỗi tham số và không thực hiện truy vấn.
  - **EX-04:** Nếu truy vấn lịch sử hoặc chi tiết trigger/job thất bại, hệ thống thông báo không thể tải dữ liệu; không làm thay đổi trạng thái job hoặc dữ liệu đồng bộ.
  - **EX-05:** Nếu bản ghi trigger/job không còn tồn tại hoặc không thuộc phạm vi truy cập tại thời điểm mở chi tiết, hệ thống không hiển thị dữ liệu và thông báo phù hợp.
  - **EX-06:** Nhật ký không hiển thị mật khẩu hoặc token; chỉ hiển thị mã lỗi, nhóm lỗi và nguyên nhân được phép.
- **Postconditions**: Không thay đổi dữ liệu hoặc trạng thái job; kết quả tra cứu chỉ được hiển thị trong phạm vi quyền của người dùng.


### 2.6. SYNC-UC-006 — Đồng bộ chứng từ TNCN

- **Actor**: Worker SYNC; TNCN là module yêu cầu/nhận dữ liệu.
- **Preconditions**: TNCN đã kiểm tra điều kiện nghiệp vụ và gửi yêu cầu đồng bộ đến SYNC; yêu cầu có tài khoản CQT, loại tác vụ và phạm vi dữ liệu tương ứng. Với yêu cầu bổ sung, TNCN cung cấp tập khóa chứng từ và loại tài nguyên cần tải.
- **Main Flow — Đồng bộ danh sách chứng từ (SYNC-FR-011)**:
  1. SYNC tiếp nhận job đồng bộ danh sách chứng từ TNCN đã được tạo theo quy trình tiếp nhận yêu cầu chung.
  2. Worker lấy phiên CQT hợp lệ thông qua TAXACC.
  3. SYNC truy vấn danh sách chứng từ TNCN theo tài khoản và khoảng thời gian của job; xử lý phân trang theo phản hồi CQT.
  4. SYNC phân tích dữ liệu nhận được, xác định định danh chứng từ và ghi nhận dữ liệu danh sách vào vùng dữ liệu nguồn phục vụ TNCN.
  5. SYNC ghi nhận kết quả xử lý, số lượng chứng từ nhận được và lỗi phát sinh (nếu có).
  6. Sau khi dữ liệu được commit, SYNC phát sự kiện theo cơ chế tích hợp.
- **Alternative Flow**:
  - **AF-01 — Đồng bộ chi tiết/XML (SYNC-FR-012):** Khi nhận job yêu cầu tải chi tiết và/hoặc XML, SYNC lấy phiên CQT hợp lệ; xác định tập chứng từ thuộc phạm vi job; tải từng loại tài nguyên được yêu cầu và lưu kết quả độc lập theo từng chứng từ. SYNC không coi tải thành công chi tiết là XML đã thành công hoặc ngược lại.
  - **AF-02 — Đồng bộ bổ sung theo nhu cầu (SYNC-FR-013):** Khi nhận job bổ sung có tập khóa chứng từ và loại tài nguyên cụ thể, SYNC chỉ tải đúng tài nguyên được yêu cầu cho các khóa đã nhận; không truy vấn lại danh sách, không mở rộng tập khóa và không tải loại tài nguyên khác.
  - **AF-03 — Một phần chứng từ/tài nguyên lỗi:** SYNC ghi nhận trạng thái và nguyên nhân riêng cho chứng từ/tài nguyên lỗi; tiếp tục các phần còn lại nếu lỗi không yêu cầu dừng job.
- **Exceptions**:
  - **EX-01:** Nếu yêu cầu thiếu hoặc sai tham số kỹ thuật, SYNC từ chối tiếp nhận và không tạo job.
  - **EX-02:** Nếu phiên CQT hết hạn trong khi xử lý, job chuyển sang Chờ phiên; chỉ tiếp tục khi TAXACC cung cấp phiên hợp lệ.
  - **EX-03:** Nếu CQT không cung cấp XML cho chứng từ được yêu cầu, SYNC ghi nhận trạng thái không có XML, không ghi nhận tải thành công.
  - **EX-04:** Nếu khóa chứng từ trong yêu cầu bổ sung không xác định được bản ghi tương ứng, SYNC ghi nhận kết quả riêng và không thay bằng chứng từ khác.
- **Postconditions**: Job và trigger được ghi nhận theo loại yêu cầu; dữ liệu chứng từ được lưu trong phạm vi SYNC quản lý; kết quả được ghi nhận theo job/pha và từng chứng từ, tài nguyên tương ứng; lịch sử đồng bộ do SYNC quản lý. TNCN nhận được trạng thái/kết quả thông qua cơ chế tích hợp và không trực tiếp truy cập CQT.
