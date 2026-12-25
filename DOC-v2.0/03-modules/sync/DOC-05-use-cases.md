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
| **SYNC-UC-002** | Đồng bộ dữ liệu hóa đơn | Worker SYNC; INVOIC là module yêu cầu | Must | SYNC-BR-002, SYNC-BR-003, SYNC-BR-004, SYNC-BR-005, SYNC-BR-006, SYNC-BR-010, SYNC-BR-011, SYNC-BR-012, SYNC-BR-015, SYNC-BR-016; DOC-06 §3.2.3<br>SYNC-FR-003, SYNC-FR-004, SYNC-FR-005 |
| **SYNC-UC-003** | Đồng bộ dữ liệu thông báo 04/SS | Worker SYNC; TBSS là module yêu cầu/nhận dữ liệu | Must | SYNC-BR-009, SYNC-BR-012, SYNC-BR-013<br>SYNC-FR-006 |
| **SYNC-UC-004** | Quản lý cấu hình và lịch đồng bộ | Admin SYNC, Scheduler, TAXACC | Must | SYNC-BR-005, SYNC-BR-007, SYNC-BR-008<br>SYNC-FR-007, SYNC-FR-008, SYNC-FR-009 |
| **SYNC-UC-005** | Theo dõi và xử lý lỗi đồng bộ | Admin SYNC, Agent, Kế toán viên | Must | SYNC-BR-013, SYNC-BR-014, SYNC-BR-015, SYNC-BR-016; DOC-06 §3.2.3<br>SYNC-FR-010 |

---

## 2. Đặc tả Chi tiết Ca sử dụng

### 2.1. SYNC-UC-001 — Tiếp nhận yêu cầu đồng bộ

- **Actor**: Module nghiệp vụ, Scheduler, hệ thống.
- **Preconditions**: Module gọi đã kiểm tra điều kiện nghiệp vụ thuộc phạm vi quản lý; tài khoản, luồng và phiên kết nối đáp ứng điều kiện tương ứng.
- **Main Flow**:
  1. Module hoặc tác nhân khởi tạo yêu cầu theo phương thức phù hợp.
  2. SYNC tiếp nhận, xác định pipeline/flow và kiểm tra cấu trúc tham số.
  3. SYNC kiểm tra trùng lặp, tạo hoặc xếp job theo chính sách ưu tiên.
  4. Worker thực thi pipeline/flow tương ứng, ghi nhận kết quả theo chunk/pha.
  5. SYNC cập nhật trạng thái, tiến độ, log và phát event sau khi dữ liệu commit thành công.
- **Alternative Flow**:
  1. Nếu yêu cầu thủ công hợp lệ nhưng tài khoản + flow đang có job khác chạy hoặc đang chờ, SYNC tạo job mới và đưa vào hàng đợi; không thực thi đồng thời.
  2. Nếu yêu cầu trùng với job đang chạy hoặc đang chờ theo tiêu chí áp dụng cho loại yêu cầu, SYNC không tạo job trùng mà trả thông tin job hiện có.
  3. Nếu yêu cầu tự động đến khi tài khoản + flow đang bận, SYNC bỏ lượt hiện tại, ghi nhận nguyên nhân và chờ Scheduler xem xét ở lượt tiếp theo; không tạo job chờ.
  4. Nếu yêu cầu là job bù do TAXACC thông báo thay đổi cấu hình flow, SYNC tiếp nhận như yêu cầu thủ công và giữ trong hàng đợi khi flow đang bận.
- **Exceptions**:
  1. Nếu thiếu tham số bắt buộc, sai kiểu dữ liệu hoặc pipeline/flow không được hỗ trợ, SYNC từ chối tiếp nhận, trả mã lỗi và nguyên nhân; không tạo job.
  2. Nếu không xác định được tài khoản, flow hoặc khoảng ngày hợp lệ, SYNC từ chối yêu cầu và ghi nhận lỗi tiếp nhận.
  3. Nếu không thể ghi nhận trigger/job hoặc không thể truy cập thành phần lưu trữ phục vụ tiếp nhận, SYNC trả kết quả tiếp nhận thất bại; không phản hồi trạng thái đã tạo job khi chưa lưu thành công.
- **Postconditions**: Job và kết quả xử lý được ghi nhận; module nghiệp vụ có thể truy vấn trạng thái/kết quả qua API.

### 2.2. SYNC-UC-002 — Đồng bộ dữ liệu hóa đơn

- **Actor**: Worker SYNC; INVOIC là module yêu cầu.
- **Preconditions**: Module gọi đã kiểm tra điều kiện nghiệp vụ thuộc phạm vi quản lý; tài khoản, luồng và phiên kết nối đáp ứng điều kiện tương ứng.
- **Main Flow**:
  1. Module hoặc tác nhân khởi tạo yêu cầu theo phương thức phù hợp.
  2. SYNC tiếp nhận, xác định pipeline/flow và kiểm tra cấu trúc tham số.
  3. SYNC kiểm tra trùng lặp, tạo hoặc xếp job theo chính sách ưu tiên.
  4. Worker thực thi pipeline/flow tương ứng, ghi nhận kết quả theo chunk/pha.
  5. SYNC cập nhật trạng thái, tiến độ, log và phát event sau khi dữ liệu commit thành công.
- **Alternative Flow**:
  1. Nếu khoảng ngày vượt quá 31 ngày, SYNC chia thành các chunk liên tiếp, xử lý tuần tự và ghi nhận kết quả riêng cho từng chunk.
  2. Nếu một hóa đơn có dữ liệu định danh không hợp lệ (thiếu MST người bán hoặc số hóa đơn), SYNC từ chối riêng hóa đơn đó, ghi log và tiếp tục xử lý các hóa đơn còn lại.
  3. Nếu hóa đơn đã tồn tại, SYNC chỉ cập nhật trường thuộc phạm vi quản lý của SYNC; giữ nguyên ngày kê khai hiện có và các dữ liệu do module khác/người dùng quản lý.
  4. Nếu chi tiết hoặc XML đã có kết quả độc lập, SYNC vẫn xử lý loại tài nguyên còn thiếu theo phạm vi pipeline; kết quả của loại tài nguyên này không ghi đè kết quả loại còn lại.
  5. Nếu yêu cầu là đồng bộ bổ sung, SYNC chỉ tải loại tài nguyên được yêu cầu cho đúng tập khóa hóa đơn; không chạy lại pha danh sách/tiêu đề và không mở rộng tập hóa đơn.
  6. Nếu CQT không có XML cho một hóa đơn, SYNC ghi nhận trạng thái Không có tài nguyên và tiếp tục hóa đơn tiếp theo.
  7. Nếu một chunk/pha lỗi nhưng không thuộc nhóm buộc dừng job, SYNC ghi nhận lỗi riêng và tiếp tục phần còn lại theo chính sách retry.
- **Exceptions**:
  1. Nếu phiên CQT hết hạn hoặc không hợp lệ, SYNC tạm dừng phần cần truy cập CQT, chuyển job sang Chờ phiên và chỉ tiếp tục khi TAXACC cung cấp phiên hợp lệ.
  2. Nếu CQT trả lỗi LIMIT, SYNC áp dụng thời gian chờ và thử lại theo chính sách lỗi; không coi LIMIT là hết hạn mức.
  3. Nếu CQT trả QUOTA_EXCEEDED, SYNC dừng phần dữ liệu chưa tải, giữ dữ liệu đã commit thành công và không tự động thử lại phần còn lại.
  4. Nếu CQT trả dữ liệu sai định dạng/không đúng loại hoặc phát sinh lỗi xử lý, lưu dữ liệu hay lỗi không được phép tự động thử lại, SYNC ghi nhận lỗi theo chunk/pha/hóa đơn và xử lý theo nhóm lỗi tương ứng.
  5. Nếu khoảng ngày không hợp lệ hoặc ngày bắt đầu lớn hơn ngày kết thúc, SYNC không gửi request và ghi nhận lỗi tham số.
  6. Nếu job bị gián đoạn, SYNC giữ kết quả đã commit và trạng thái phần chưa hoàn tất để có thể tiếp tục mà không tạo trùng dữ liệu.
- **Postconditions**: Job và kết quả xử lý được ghi nhận; module nghiệp vụ có thể truy vấn trạng thái/kết quả qua API.

### 2.3. SYNC-UC-003 — Đồng bộ dữ liệu thông báo 04/SS

- **Actor**: Worker SYNC; TBSS là module yêu cầu/nhận dữ liệu.
- **Preconditions**: Module gọi đã kiểm tra điều kiện nghiệp vụ thuộc phạm vi quản lý; tài khoản, luồng và phiên kết nối đáp ứng điều kiện tương ứng.
- **Main Flow**:
  1. Module hoặc tác nhân khởi tạo yêu cầu theo phương thức phù hợp.
  2. SYNC tiếp nhận, xác định pipeline/flow và kiểm tra cấu trúc tham số.
  3. SYNC kiểm tra trùng lặp, tạo hoặc xếp job theo chính sách ưu tiên.
  4. Worker thực thi pipeline/flow tương ứng, ghi nhận kết quả theo chunk/pha.
  5. SYNC cập nhật trạng thái, tiến độ, log và phát event sau khi dữ liệu commit thành công.
- **Alternative Flow**:
  1. Nếu thông báo đã tồn tại theo khóa MST người bán + mã thông báo, SYNC không tạo bản ghi trùng; chỉ cập nhật trạng thái CQT khi dữ liệu nguồn có thay đổi.
  2. Nếu XML của một thông báo không đọc được hoặc không hợp lệ, SYNC ghi nhận lỗi riêng cho thông báo đó và tiếp tục xử lý các thông báo còn lại.
  3. Nếu danh sách thông báo không có dữ liệu trong khoảng yêu cầu, SYNC kết thúc job với kết quả không có dữ liệu; không tạo bản ghi thông báo.
- **Exceptions**:
  1. Nếu phiên CQT hết hạn hoặc không hợp lệ, SYNC chuyển job sang Chờ phiên và chỉ tiếp tục khi TAXACC cung cấp phiên hợp lệ.
  2. Nếu CQT trả lỗi LIMIT, SYNC chờ theo thời gian được yêu cầu và thử lại theo chính sách retry.
  3. Nếu phát sinh lỗi truy vấn danh sách hoặc lỗi không thể tiếp tục truy cập CQT, SYNC ghi nhận lỗi job/pha và kết thúc hoặc tạm dừng theo nhóm lỗi; không đánh dấu job Hoàn tất.
  4. Nếu lỗi xảy ra khi lưu một thông báo/XML, SYNC ghi nhận lỗi của thông báo tương ứng; không phát event cho dữ liệu chưa commit thành công.
- **Postconditions**: Job và kết quả xử lý được ghi nhận; module nghiệp vụ có thể truy vấn trạng thái/kết quả qua API.

### 2.4. SYNC-UC-004 — Quản lý cấu hình và lịch đồng bộ

- **Actor**: Admin SYNC, Scheduler, TAXACC.
- **Preconditions**: Module gọi đã kiểm tra điều kiện nghiệp vụ thuộc phạm vi quản lý; tài khoản, luồng và phiên kết nối đáp ứng điều kiện tương ứng.
- **Main Flow**:
  1. Module hoặc tác nhân khởi tạo yêu cầu theo phương thức phù hợp.
  2. SYNC tiếp nhận, xác định pipeline/flow và kiểm tra cấu trúc tham số.
  3. SYNC kiểm tra trùng lặp, tạo hoặc xếp job theo chính sách ưu tiên.
  4. Worker thực thi pipeline/flow tương ứng, ghi nhận kết quả theo chunk/pha.
  5. SYNC cập nhật trạng thái, tiến độ, log và phát event sau khi dữ liệu commit thành công.
- **Alternative Flow**:
  1. Khi Admin SYNC mở chức năng, hệ thống hiển thị cấu hình hiện tại theo từng đối tượng; thao tác xem không làm thay đổi cấu hình hoặc tạo job.
  2. Khi Admin SYNC thêm mới hoặc chỉnh sửa cấu hình hợp lệ và lưu thành công, Scheduler áp dụng cấu hình mới từ lần lập lịch kế tiếp.
  3. Khi cấu hình đối tượng đang tắt, Scheduler bỏ qua đối tượng đó và không tạo yêu cầu đồng bộ định kỳ.
  4. Khi cấu hình bật, Scheduler lấy danh sách tài khoản có phiên CQT hợp lệ và flow tương ứng đang bật từ TAXACC; xác định khoảng ngày riêng theo ngày bắt đầu hoặc checkpoint và cửa sổ quét lùi.
  5. Nếu tài khoản/flow đủ điều kiện nhưng đã có job chạy hoặc chờ, yêu cầu tự động được xử lý theo cơ chế bỏ lượt; không tạo thêm job chờ.
  6. Khi job hóa đơn kết thúc ở trạng thái Hoàn tất hoặc Hoàn tất một phần, Scheduler phát sinh yêu cầu đồng bộ 04/SS cho tài khoản đó, không cần chờ chu kỳ 04/SS tiếp theo.
  7. Khi TAXACC thông báo bật flow hoặc lùi ngày bắt đầu làm phát sinh khoảng dữ liệu cần bù, SYNC tạo job bù, phân loại như yêu cầu thủ công và giữ trong hàng đợi nếu flow đang bận.
- **Exceptions**:
  1. Nếu người thao tác không có quyền Admin SYNC, hệ thống từ chối xem hoặc thay đổi cấu hình và không lưu thay đổi.
  2. Nếu thiếu tham số bắt buộc hoặc giá trị cấu hình không hợp lệ, hệ thống thông báo lỗi và không lưu; cấu hình đã lưu trước đó tiếp tục được áp dụng.
  3. Nếu lưu cấu hình thất bại, hệ thống giữ nguyên cấu hình cũ; Scheduler không sử dụng các giá trị chưa được lưu.
  4. Nếu không lấy được danh sách tài khoản, trạng thái phiên hoặc cấu hình flow từ TAXACC, Scheduler ghi nhận lỗi, không tạo job cho phạm vi không xác định được và chờ lượt lập lịch tiếp theo.
  5. Nếu tài khoản không có phiên hợp lệ hoặc flow tương ứng đang tắt, Scheduler không tạo job cho tài khoản/flow đó trong lượt chạy.
  6. Nếu job hóa đơn thất bại hoàn toàn hoặc chưa kết thúc, Scheduler không kích hoạt 04/SS theo kết quả job đó.
  7. Nếu thông báo thay đổi cấu hình từ TAXACC không xác nhận thay đổi đã lưu hoặc thay đổi không làm phát sinh khoảng dữ liệu cần bù, SYNC không tạo job bù.
- **Postconditions**: Job và kết quả xử lý được ghi nhận; module nghiệp vụ có thể truy vấn trạng thái/kết quả qua API.

### 2.5. SYNC-UC-005 — Theo dõi và xử lý lỗi đồng bộ

- **Actor**: Admin SYNC, Agent, Kế toán viên.
- **Preconditions**: Module gọi đã kiểm tra điều kiện nghiệp vụ thuộc phạm vi quản lý; tài khoản, luồng và phiên kết nối đáp ứng điều kiện tương ứng.
- **Main Flow**:
  1. Module hoặc tác nhân khởi tạo yêu cầu theo phương thức phù hợp.
  2. SYNC tiếp nhận, xác định pipeline/flow và kiểm tra cấu trúc tham số.
  3. SYNC kiểm tra trùng lặp, tạo hoặc xếp job theo chính sách ưu tiên.
  4. Worker thực thi pipeline/flow tương ứng, ghi nhận kết quả theo chunk/pha.
  5. SYNC cập nhật trạng thái, tiến độ, log và phát event sau khi dữ liệu commit thành công.
- **Alternative Flow**:
  1. Người dùng nhập một hoặc nhiều điều kiện lọc (tài khoản, đối tượng, phương thức, khoảng thời gian); hệ thống trả danh sách trigger/job phù hợp trong phạm vi được phép xem.
  2. Người dùng thay đổi điều kiện lọc, sắp xếp hoặc chuyển trang; hệ thống truy vấn lại danh sách, không tạo job đồng bộ mới.
  3. Khi người dùng chọn một trigger/job, hệ thống hiển thị chi tiết chunk và pha, gồm khoảng ngày, trạng thái, tiến độ, số lượng/kết quả xử lý và thông tin lỗi.
  4. Nếu người dùng không chọn trigger/job cụ thể, hệ thống chỉ hiển thị danh sách tổng quan; không tự mở chi tiết.
  5. Nếu không có bản ghi phù hợp điều kiện lọc, hệ thống hiển thị danh sách rỗng.
- **Exceptions**:
  1. Nếu người dùng không có quyền hoặc tài khoản nằm ngoài phạm vi được phép tra cứu, hệ thống từ chối truy cập dữ liệu tương ứng.
  2. Nếu điều kiện thời gian không hợp lệ (ví dụ ngày bắt đầu lớn hơn ngày kết thúc), hệ thống thông báo lỗi tham số và không thực hiện truy vấn.
  3. Nếu truy vấn lịch sử hoặc chi tiết trigger/job thất bại, hệ thống thông báo không thể tải dữ liệu; không làm thay đổi trạng thái job hoặc dữ liệu đồng bộ.
  4. Nếu bản ghi trigger/job không còn tồn tại hoặc không thuộc phạm vi truy cập tại thời điểm mở chi tiết, hệ thống không hiển thị dữ liệu và thông báo phù hợp.
  5. Nếu nhật ký có trường nhạy cảm, hệ thống không hiển thị mật khẩu hoặc token; chỉ hiển thị mã lỗi, nhóm lỗi và nguyên nhân được phép.
- **Postconditions**: Job và kết quả xử lý được ghi nhận; module nghiệp vụ có thể truy vấn trạng thái/kết quả qua API.

