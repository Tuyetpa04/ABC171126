# DOC-05 — Ca sử dụng Phân hệ Đồng bộ Dữ liệu (SYNC)

| **Phiên bản** | **Ngày**   | **Tác giả** | **Trạng thái** |
| ------------- | ---------- | ----------- | -------------- |
| 0.1           | 2026-12-22 | BA          | Draft          |

> **Phân hệ:** `SYNC` — Đồng bộ dữ liệu từ cơ quan thuế  
> **Căn cứ tài liệu:** *mSMI - Tài liệu HDSD phần mềm quản lý rủi ro hóa đơn.docx*.  
> **Căn cứ pháp lý:** Luật Quản lý thuế số 108/2025/QH15; Nghị định số 254/2026/NĐ-CP; Thông tư số 91/2026/TT-BTC; Quyết định số 1233/QĐ-CT ngày 27/08/2026.

---

## 1. Danh sách Ca sử dụng (Use Cases Register)

| **UC ID** | **Tên** | **Actor chính** | **Priority** | **Trace (BR/FR)** |
| --------- | ------- | --------------- | ------------ | ----------------- |
| **SYNC-UC-001** | Tiếp nhận yêu cầu đồng bộ | Module nghiệp vụ, Scheduler, hệ thống | Must | SYNC-BR-001, SYNC-BR-002, SYNC-BR-013, SYNC-BR-015<br>SYNC-FR-001, SYNC-FR-002 |
| **SYNC-UC-002** | Đồng bộ dữ liệu hóa đơn | Worker SYNC; INVOIC là module yêu cầu | Must | SYNC-BR-002, SYNC-BR-003, SYNC-BR-004, SYNC-BR-005, SYNC-BR-006, SYNC-BR-010, SYNC-BR-011, SYNC-BR-012, SYNC-BR-015, SYNC-BR-016; DOC-06 §3.2.3<br>SYNC-FR-003, SYNC-FR-004 |
| **SYNC-UC-003** | Đồng bộ dữ liệu thông báo 04/SS | Worker SYNC; TBSS là module yêu cầu/nhận dữ liệu | Must | SYNC-BR-009, SYNC-BR-012, SYNC-BR-013<br>SYNC-FR-005 |
| **SYNC-UC-004** | Quản lý cấu hình và lịch đồng bộ | Admin SYNC, Scheduler, TAXACC | Must | SYNC-BR-005, SYNC-BR-007, SYNC-BR-008<br>SYNC-FR-006, SYNC-FR-007, SYNC-FR-008 |
| **SYNC-UC-005** | Theo dõi và xử lý lỗi đồng bộ | Admin SYNC, Agent, Kế toán viên | Must | SYNC-BR-013, SYNC-BR-014, SYNC-BR-015, SYNC-BR-016; DOC-06 §3.2.3<br>SYNC-FR-009 |

---

## 2. Đặc tả Chi tiết Ca sử dụng

### 2.1. SYNC-UC-001 — Tiếp nhận yêu cầu đồng bộ

- **Actor**: Module nghiệp vụ.
- **Preconditions**: Với yêu cầu thủ công, module nghiệp vụ đã kiểm tra các điều kiện nghiệp vụ trước khi gọi SYNC, gồm quyền trên MST, khoảng ngày hợp lệ, luồng đang bật, phiên kết nối và tình trạng thiếu dữ liệu hóa đơn nếu yêu cầu theo tập khóa. Với yêu cầu tự động, Scheduler đã xác định đối tượng và phạm vi cần đồng bộ theo cấu hình, trạng thái tài khoản và flow.
- **Main Flow — Tiếp nhận yêu cầu thủ công**:
  1. Sau thao tác của người dùng, module nghiệp vụ gửi yêu cầu đồng bộ thủ công qua API.
  2. SYNC xác định pipeline và flow tương ứng với yêu cầu.
  3. SYNC kiểm tra pipeline/flow có được hỗ trợ hay không; các tham số bắt buộc có đầy đủ và đúng kiểu dữ liệu hay không.
  4. SYNC kiểm tra yêu cầu trùng theo tài khoản + flow + khoảng ngày với job đang chạy hoặc đang chờ.
  5. Nếu yêu cầu hợp lệ và không trùng, SYNC tạo job, ghi nhận trigger với phương thức Thủ công và gắn mức ưu tiên theo loại yêu cầu.
  6. SYNC trả mã job cùng trạng thái Đã tiếp nhận ngay; job được đưa vào hàng đợi, không chờ batch hoàn tất.
- **Các kịch bản tiếp nhận độc lập**:
  - **Yêu cầu đồng bộ tự động**:
    1. Đến lượt chạy, Scheduler gửi yêu cầu đồng bộ tự động cho tài khoản/flow đủ điều kiện.
    2. SYNC xác định pipeline và flow; kiểm tra kỹ thuật và kiểm tra trùng lặp như đối với yêu cầu tiếp nhận.
    3. Nếu yêu cầu hợp lệ và không trùng, SYNC tạo job, ghi nhận trigger với phương thức Tự động.
    4. Nếu tài khoản/flow đang có job chạy hoặc chờ, yêu cầu tự động được xử lý theo chính sách bỏ lượt; không đưa vào hàng đợi thủ công.
  - **Yêu cầu đồng bộ bổ sung theo tập khóa**:
    1. Module nghiệp vụ gửi yêu cầu gồm tài khoản, flow, tập khóa hóa đơn và loại tài nguyên cần tải bổ sung.
    2. SYNC kiểm tra tính hợp lệ của yêu cầu và tập khóa; không yêu cầu khoảng ngày nếu yêu cầu được xác định theo tập khóa.
    3. Nếu hợp lệ, SYNC tạo job bổ sung, ghi nhận phương thức Thủ công và áp dụng mức ưu tiên cao trong hàng đợi.
  - **Yêu cầu bù do TAXACC**:
    1. Sau khi lưu thay đổi cấu hình flow, TAXACC gửi thông báo cho SYNC về tài khoản, flow và phạm vi thay đổi.
    2. SYNC xác định khoảng dữ liệu cần bù.
    3. Nếu có dữ liệu cần bù, SYNC tạo yêu cầu bù, ghi nhận phương thức Thủ công và áp dụng chính sách hàng đợi của yêu cầu thủ công; yêu cầu không bị bỏ lượt theo chính sách dành cho yêu cầu tự động.
    4. Nếu thay đổi không làm phát sinh khoảng dữ liệu cần bù, SYNC không tạo job.
- **Alternative Flow**:
  - **AF-01 — Flow đang có job khác nhưng không trùng:** Nếu tài khoản + flow đang có job khác nhưng yêu cầu thủ công hiện tại không trùng, SYNC vẫn tiếp nhận và xếp job vào hàng đợi theo mức ưu tiên; giới hạn một job chạy tại một thời điểm được áp dụng khi thực thi.
- **Exceptions**:
  - **EX-01:** Nếu pipeline/flow không được hỗ trợ, SYNC từ chối yêu cầu và trả mã lỗi.
  - **EX-02:** Nếu thiếu tham số bắt buộc hoặc tham số sai kiểu, SYNC từ chối yêu cầu và nêu tham số lỗi; không tạo job.
  - **EX-03:** Nếu yêu cầu trùng tài khoản + flow + khoảng ngày với job đang chạy hoặc đang chờ, SYNC chặn tạo job mới và trả mã job hiện có.
- **Postconditions**: Yêu cầu hợp lệ được ghi nhận thành job với đúng phương thức kích hoạt và chính sách hàng đợi tương ứng; yêu cầu không hợp lệ hoặc trùng bị từ chối/không tạo job với nguyên nhân rõ ràng. SYNC không thay đổi dữ liệu hóa đơn tại bước tiếp nhận.

### 2.2. SYNC-UC-002 — Đồng bộ dữ liệu hóa đơn

- **Actor**: Worker SYNC; INVOIC là module yêu cầu.
- **Preconditions**: Job đồng bộ hóa đơn đã được tiếp nhận; tài khoản có phiên CQT hợp lệ do TAXACC cung cấp và còn hạn mức xử lý.
- **Main Flow**:
  1. Worker SYNC lấy phiên CQT hợp lệ thông qua TAXACC.
  2. SYNC chia khoảng ngày của job thành các chunk liên tiếp, mỗi chunk tối đa 31 ngày.
  3. Với từng chunk, SYNC tải danh sách/tiêu đề hóa đơn theo từng trang từ Cổng HĐĐT.
  4. SYNC đọc, phân tích dữ liệu danh sách/tiêu đề, chuẩn hóa số hóa đơn và xác định bộ khóa; hóa đơn thiếu MST người bán hoặc số hóa đơn bị từ chối riêng và ghi log lỗi.
  5. SYNC đọc thông tin liên kết hóa đơn có trong dữ liệu nguồn, chuẩn hóa định danh hóa đơn liên quan và xác định quan hệ tương ứng.
  6. SYNC xác định ngày kê khai theo căn cứ/cấu hình nghiệp vụ được cung cấp và chuẩn hóa giá trị ngày kê khai.
  7. SYNC chống trùng theo bộ khóa; hóa đơn mới được thêm, hóa đơn đã có được cập nhật các trường thuộc phạm vi SYNC quản lý, bao gồm thông tin liên kết hóa đơn và ngày kê khai. SYNC không ghi đè dữ liệu người dùng/nghiệp vụ do module khác quản lý, đặc biệt là `hide_status`.
  8. SYNC tính hạn mức, mỗi hóa đơn mới theo bộ khóa chỉ được tính một lần.
  9. SYNC tải chi tiết dòng hàng và XML cho các hóa đơn thuộc chunk.
  10. Khi chunk hoàn tất, SYNC cập nhật kết quả chunk ngay; với đồng bộ tự động, cập nhật checkpoint theo chunk thành công liên tục.
  11. Khi hết các chunk, SYNC tổng hợp kết quả job và thống kê số hóa đơn thiếu chi tiết, thiếu XML hoặc không tải được.
  12. Sau khi dữ liệu commit thành công, SYNC phát event theo cơ chế tích hợp.
- **Kịch bản đồng bộ bổ sung theo tập khóa**:
  1. Worker SYNC nhận job bổ sung đã được tiếp nhận với tập khóa hóa đơn và loại tài nguyên cần tải.
  2. Với từng hóa đơn trong tập khóa, SYNC chỉ tải loại tài nguyên được yêu cầu (chi tiết hoặc XML); không truy vấn lại danh sách/tiêu đề và không mở rộng tập khóa.
  3. Nếu yêu cầu gồm nhiều hóa đơn, SYNC xử lý từng hóa đơn và ghi nhận trạng thái riêng cho từng dòng.
- **Alternative Flow**:
  - **AF-01 — Đồng bộ thủ công:** Nếu job được tạo từ yêu cầu thủ công, SYNC không cập nhật `last_sync_date`.
  - **AF-02 — Hóa đơn liên quan chưa tồn tại:** Nếu hóa đơn liên quan chưa có trong hệ thống, SYNC vẫn lưu thông tin định danh và quan hệ lấy được từ dữ liệu nguồn để đối chiếu khi hóa đơn liên quan được đồng bộ sau.
  - **AF-03 — CQT không có XML:** Nếu CQT không cung cấp XML cho hóa đơn, SYNC ghi nhận trạng thái không có tệp và không tự động thử lại tài nguyên này.
- **Exceptions**:
  - **EX-01:** Nếu một chunk lỗi, SYNC ghi nhận lỗi chunk và tiếp tục các chunk khác; checkpoint không được vượt qua chunk lỗi.
  - **EX-02:** Nếu phiên CQT hết hạn, job chuyển sang Chờ phiên và chỉ tiếp tục khi có phiên hợp lệ.
  - **EX-03:** Nếu CQT trả `QUOTA_EXCEEDED`, SYNC dừng phần chưa tải, giữ phần đã tải thành công và không tự động thử lại phần bị dừng do hết hạn mức.
  - **EX-04:** Nếu CQT trả `LIMIT`, SYNC chờ theo chính sách tại mục 4.2 và thử lại theo quy định.
  - **EX-05:** Nếu hóa đơn thiếu MST người bán hoặc số hóa đơn, SYNC từ chối riêng hóa đơn đó, ghi log và tiếp tục xử lý các hóa đơn còn lại.
- **Postconditions**: Dữ liệu nguồn hóa đơn được cập nhật; thông tin liên kết hóa đơn và ngày kê khai được lưu theo quy tắc nghiệp vụ; dữ liệu người dùng/nghiệp vụ do module khác quản lý được giữ nguyên; kết quả được lưu theo chunk/pha và có thống kê các hóa đơn thiếu chi tiết, thiếu XML hoặc không tải được.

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

- **Actor**: Admin SYNC.
- **Preconditions**: Người dùng đã đăng nhập và có quyền Admin SYNC.
- **Main Flow — Quản lý cấu hình đồng bộ**:
  1. Admin SYNC mở màn hình cấu hình; hệ thống hiển thị danh sách cấu hình đồng bộ hiện tại theo từng đối tượng dữ liệu.
  2. Admin SYNC chọn thêm mới hoặc chọn cấu hình cần chỉnh sửa và nhập các tham số cấu hình.
  3. Admin SYNC yêu cầu lưu; hệ thống kiểm tra các tham số bắt buộc và giá trị hợp lệ.
  4. Nếu hợp lệ, hệ thống lưu cấu hình và thông báo kết quả.
  5. Cấu hình đã lưu được Scheduler sử dụng từ lần lập lịch kế tiếp; việc lưu cấu hình không làm thay đổi cờ bật flow hoặc ngày bắt đầu flow do TAXACC quản lý.
- **Các kịch bản hệ thống độc lập**:
  - **Lập lịch và khởi tạo job đồng bộ tự động**:
    1. Đến thời điểm chạy theo cấu hình của đối tượng, Scheduler đọc cấu hình và xác định đối tượng có bật đồng bộ tự động hay không.
    2. Nếu được bật, Scheduler lấy từ TAXACC danh sách tài khoản còn phiên hợp lệ và flow đang bật, bao gồm cả tài khoản đang ẩn.
    3. Với từng tài khoản/flow, Scheduler xác định khoảng ngày: lần đầu từ ngày bắt đầu flow; các lần sau theo `last_sync_date` của đúng tài khoản/flow/pha và lùi theo cửa sổ quét lùi.
    4. Scheduler gửi yêu cầu đồng bộ tự động cho từng tài khoản/flow đủ điều kiện.
    5. Khi job hóa đơn của tài khoản hoàn tất hoặc hoàn tất một phần, Scheduler gửi yêu cầu đồng bộ 04/SS.
    6. Nếu tài khoản/flow đã có job chạy hoặc chờ, lượt tự động tương ứng bị bỏ qua và được ghi log; lượt sau được xem xét theo checkpoint.
  - **Bù đồng bộ khi TAXACC thay đổi cấu hình flow**:
    1. TAXACC thông báo cho SYNC sau khi thay đổi cấu hình flow đã được lưu thành công, kèm tài khoản, flow, ngày bắt đầu cũ và mới.
    2. SYNC xác định khoảng ngày cần bù: khi bật flow, tính từ `last_sync_date` đến ngày hiện tại; khi lùi ngày bắt đầu, tính từ ngày bắt đầu mới đến ngày ngay trước ngày bắt đầu cũ.
    3. Nếu có khoảng dữ liệu cần bù, SYNC gửi yêu cầu bù qua cơ chế tiếp nhận và áp dụng chính sách hàng đợi của yêu cầu thủ công; job bù được giữ trong hàng đợi khi flow đang bận.
    4. Nếu thay đổi không mở rộng khoảng dữ liệu cần đồng bộ, SYNC không tạo job bù.
- **Alternative Flow**:
  - **AF-01 — Tắt đồng bộ tự động:** Nếu Admin SYNC tắt đồng bộ tự động của một đối tượng, Scheduler không tạo job tự động cho đối tượng đó.
  - **AF-02 — Hủy thao tác cấu hình:** Nếu Admin SYNC đóng màn hình trước khi lưu, hệ thống không ghi nhận thay đổi.
- **Exceptions**:
  - **EX-01:** Nếu người thao tác không có quyền Admin SYNC, hệ thống từ chối xem hoặc thay đổi cấu hình.
  - **EX-02:** Nếu thiếu tham số bắt buộc hoặc giá trị cấu hình không hợp lệ, hệ thống từ chối lưu và nêu nguyên nhân; cấu hình đã lưu trước đó tiếp tục được áp dụng.
  - **EX-03:** Nếu lưu cấu hình thất bại, hệ thống giữ nguyên cấu hình đã lưu trước đó.
  - **EX-04:** Nếu không lấy được danh sách tài khoản hoặc cấu hình flow từ TAXACC, Scheduler ghi lỗi, không tạo job cho phạm vi chưa xác định được và chờ lượt sau.
  - **EX-05:** Nếu tài khoản không có phiên hợp lệ hoặc flow không bật, Scheduler không tạo job cho tài khoản/flow đó.
  - **EX-06:** Nếu job hóa đơn thất bại hoàn toàn hoặc chưa kết thúc, Scheduler không kích hoạt 04/SS theo kết quả job đó.
- **Postconditions**: Cấu hình đồng bộ theo đối tượng được lưu độc lập; Scheduler sử dụng cấu hình đã lưu để lập lịch. Các job tự động hoặc job bù được tạo theo điều kiện tương ứng; SYNC không thay đổi cờ bật flow hoặc ngày bắt đầu flow do TAXACC quản lý, và không hủy job đang chạy khi cấu hình lịch thay đổi.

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
