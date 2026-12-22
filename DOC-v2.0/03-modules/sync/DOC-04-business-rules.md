# DOC-04 — Quy tắc Nghiệp vụ Phân hệ Đồng bộ Dữ liệu (SYNC)

| Phiên bản | Ngày | Tác giả | Trạng thái |
|:---:|:---:|:---:|:---:|
| 0.1 | 2026-12-08 | BA | Draft — chuẩn hóa cấu trúc từ BRD-SYNC / FS-SYNC |

> **Phân hệ:** `SYNC` — Đồng bộ dữ liệu từ cơ quan thuế  
> **Căn cứ tài liệu gốc:** `BRD-SYNC.md`, mục 6; `FS-SYNC.md`, mục 2 và 4.

---

## 1. Danh mục Quy tắc Nghiệp vụ (Business Rules Register)

| ID | Tên Quy tắc | Mô tả Tóm tắt Rule | Loại Rule | Mức ưu tiên | Trace (UC / FR) |
|:---:|---|---|:---:|:---:|---|
| **SYNC-BR-001** | Vai trò SYNC | SYNC là đầu mối tiếp nhận yêu cầu, tạo và điều phối job, quản lý lịch, hàng đợi, ưu tiên, trạng thái, tiến độ, retry, checkpoint, lịch sử và log. SYNC không gộp mọi nghiệp vụ đồng bộ thành một quy trình: mỗi loại dữ liệu có pipeline riêng về nguồn, xác thực, phân trang, thứ tự pha, chuẩn hóa, khóa đ | Process / Validation | Must | SYNC-FR-001–009 |
| **SYNC-BR-002** | Phạm vi dữ liệu POC | - Pipeline hóa đơn (4 flow độc lập: bán ra, mua vào, bán ra MTT, mua vào MTT) bổ sung chi tiết/XML theo hóa đơn - Pipeline 04/SS: 1 flow đồng bộ thông báo sai sót. - TNCN, MTAX và nhóm khác ngoài POC; khi mở rộng phải có pipeline/flow riêng, không mặc định tái sử dụng pipeline/flow hóa đơn. | Process / Validation | Must | SYNC-FR-001–009 |
| **SYNC-BR-003** | Ranh giới kiểm tra điều kiện | Module nghiệp vụ (INVOIC, TBSS) kiểm tra điều kiện nghiệp vụ rồi mới gọi SYNC: quyền trên MST, khoảng ngày (không tương lai, từ ngày ≤ đến ngày, không trước ngày bắt đầu của luồng), luồng đang bật, phiên kết nối, hóa đơn thực sự thiếu chi tiết. Cấu hình luồng và ngày bắt đầu do TAXACC sở hữu; module | Process / Validation | Must | SYNC-FR-001–009 |
| **SYNC-BR-004** | Trùng lặp đồng bộ | Yêu cầu cùng tài khoản + flow + khoảng ngày với job đang chạy hoặc đang chờ bị chặn, SYNC trả mã job hiện có. Giới hạn mỗi queue chỉ có một job chạy tại một thời điểm áp dụng ở bước thực thi, không áp dụng ở bước tiếp nhận; khóa phiên có thời hạn. Yêu cầu thủ công và tải bổ sung khi luồng đang có jo | Process / Validation | Must | SYNC-FR-001–009 |
| **SYNC-BR-005** | Trùng lặp hóa đơn | Mỗi hóa đơn duy nhất theo bộ khóa: MST người bán + ký hiệu mẫu số + ký hiệu hóa đơn + số hóa đơn (chuẩn hóa, bỏ số 0 đầu). Hóa đơn thiếu MST người bán hoặc số hóa đơn bị từ chối và ghi log lỗi. Đồng bộ lại cập nhật theo bộ khóa, không tạo bản ghi trùng. | Process / Validation | Must | SYNC-FR-001–009 |
| **SYNC-BR-006** | Phân vùng dữ liệu và quyền ghi | SYNC được ghi vùng dữ liệu nguồn của hóa đơn (header, chi tiết, trạng thái, tài nguyên nguồn như XML) và các thông tin được xác định trong quá trình xử lý dữ liệu nguồn, gồm thông tin liên kết giữa các hóa đơn và ngày kê khai theo căn cứ/cấu hình nghiệp vụ được cung cấp. Khi đồng bộ lại, SYNC cập nh | Process / Validation | Must | SYNC-FR-001–009 |
| **SYNC-BR-007** | Đồng bộ**** hóa đơn | Gồm tải danh sách/tiêu đề, tải chi tiết dòng hàng và tải XML. | Process / Validation | Must | SYNC-FR-001–009 |
| **SYNC-BR-008** | Chunk | Khoảng ngày dài hơn 31 ngày được chia thành các chunk liên tiếp, mỗi chunk tối đa 31 ngày lịch. Cấu hình chunk không làm đổi khoảng ngày đã yêu cầu; không cảnh báo chỉ vì khoảng ngày vượt 30 hoặc 31 ngày. | Process / Validation | Must | SYNC-FR-001–009 |
| **SYNC-BR-009** | Cập nhật kết quả theo chunk | Chunk nào hoàn tất thì cập nhật kết quả chunk đó ngay, không chờ các chunk còn lại. Không kết luận cả job thành công chỉ vì một chunk thành công; lỗi một chunk không làm mất kết quả chunk khác. Khi job kết thúc, SYNC thông báo kết quả và thống kê số hóa đơn thiếu chi tiết, thiếu XML, không tải được; | Process / Validation | Must | SYNC-FR-001–009 |
| **SYNC-BR-010** | Checkpoint | Lần tự động đầu tiên của một luồng lấy từ ngày bắt đầu của luồng (do TAXACC cấu hình); các lần sau tiếp tục từ `last_sync_date` của đúng tài khoản, luồng, pha. Đồng bộ thủ công không cập nhật `last_sync_date`. Mốc chỉ tiến đến chunk thành công liên tục cuối cùng, không nhảy qua khoảng lỗi. Có cửa sổ | Process / Validation | Must | SYNC-FR-001–009 |
| **SYNC-BR-011** | Hạn mức bản quyền | Hạn mức chỉ tính theo hóa đơn (không tính 04/SS), do SYNC kiểm tra và tính. Mỗi hóa đơn theo bộ khóa chỉ tính một lần. Hết hạn mức (`QUOTA_EXCEEDED`) thì dừng phần chưa tải, giữ phần đã tải, không tự thử lại; lượt kế tiếp tự tiếp tục sau khi có thêm hạn mức. | Process / Validation | Must | SYNC-FR-001–009 |
| **SYNC-BR-012** | Hàng đợi | Thứ tự ưu tiên: (1) tải chi tiết theo nhu cầu người dùng; (2) đồng bộ thủ công; (3) đồng bộ tự động theo job; (4) quét lại bản ghi lỗi. Tải bổ sung được xếp đầu hàng đợi nhưng không chạy xen khi luồng đang có job khác. SYNC chia lượt giữa các tài khoản. | Process / Validation | Must | SYNC-FR-001–009 |
| **SYNC-BR-013** | Lịch tự động | Admin SYNC cấu hình đồng bộ tự động riêng cho từng đối tượng (hóa đơn, 04/SS,...); tài khoản CQT không có lịch riêng. Job chỉ lấy tài khoản còn phiên hợp lệ và có luồng đang bật theo cấu hình TAXACC, kể cả tài khoản đang ẩn. Tắt bật đồng bộ tự động của một đối tượng thì Scheduler không tạo job cho đ | Process / Validation | Must | SYNC-FR-001–009 |
| **SYNC-BR-014** | Chạy bù | Khi TAXACC xác nhận cấu hình đồng bộ thay đổi (bật đồng bộ, lùi ngày bắt đầu về trước mốc đã xử lý), SYNC tạo job bù theo phạm vi và điều kiện được xác định. TAXACC sở hữu cấu hình; SYNC không tự thay đổi cấu hình. | Process / Validation | Must | SYNC-FR-001–009 |
| **SYNC-BR-015** | 04/SS | Đồng bộ tự động sau khi job hóa đơn hoàn tất hoặc hoàn tất một phần; đồng bộ thủ công theo người yêu cầu qua TBSS. SYNC lưu toàn bộ thông báo (XML gốc, MST gửi, danh sách hóa đơn, trạng thái CQT), không thực hiện liên kết hóa đơn dựa trên khóa (MST bán, Mẫu số HĐ,Ký hiệu HĐ, Số HĐ). Đồng bộ lại khôn | Process / Validation | Must | SYNC-FR-001–009 |
| **SYNC-BR-016** | Phiên CQT | SYNC lấy phiên hợp lệ từ TAXACC qua API, không nhận thông tin xác thực thô. Phiên hết hạn trong lúc chạy thì job chuyển sang chờ phiên; chỉ tiếp tục khi có phiên hợp lệ. Xác thực, tự đăng nhập, chính sách thử lại đăng nhập thuộc TAXACC. INVOIC chỉ hiển thị hướng dẫn dựa trên trạng thái job, không tự | Process / Validation | Must | SYNC-FR-001–009 |
| **SYNC-BR-017** | Thử lại | Áp dụng bảng chính sách tại mục 8.2. `LIMIT` (CQT giới hạn truy cập) được phân biệt với `QUOTA_EXCEEDED`. | Process / Validation | Must | SYNC-FR-001–009 |
| **SYNC-BR-018** | Event | Chỉ phát sau khi dữ liệu commit thành công. Event mang định danh và metadata cần thiết, không nhất thiết mang toàn bộ payload; module nhận tự quyết định đọc lại dữ liệu và tự tổ chức xử lý (RISK tự quyết kiểm tra ngay hoặc theo lịch riêng). | Process / Validation | Must | SYNC-FR-001–009 |
| **SYNC-BR-019** | Idempotency | Mỗi flow xác định khóa định danh, quy tắc chống trùng, checkpoint và xử lý lỗi riêng; retry và chạy lại không tạo bản ghi trùng; job bị gián đoạn chạy tiếp được. | Process / Validation | Must | SYNC-FR-001–009 |
| **SYNC-BR-020** | Lịch sử và log | Mỗi yêu cầu là một trigger; kết quả ghi ở cấp chunk và pha. Ghi phương thức tự động hoặc thủ công. Không ghi mật khẩu hoặc token vào log. | Process / Validation | Must | SYNC-FR-001–009 |
| **SYNC-BR-021** | Phân quyền | Admin SYNC, Agent, kế toán viên đều xem trạng thái, lịch sử, tạo job (qua module nghiệp vụ). Cấu hình đồng bộ theo đối tượng và giám sát toàn hệ thống chỉ Admin SYNC. Ma trận tại mục 8.1. | Process / Validation | Must | SYNC-FR-001–009 |
| **SYNC-BR-022** | **Vòng đời job**. Mỗi job, chunk, pha có trạng thái: Đã tiếp | **Vòng đời job**. Mỗi job, chunk, pha có trạng thái: Đã tiếp nhận, Đang chạy, Chờ phiên, Chờ thử lại, Hoàn tất, Hoàn tất một phần, Thất bại. Không kết luận Hoàn tất khi còn chunk hoặc pha lỗi hoặc chưa xong. Job gián đoạn chạy tiếp được, không bỏ sót phần chưa xử lý. | Process / Validation | Must | SYNC-FR-001–009 |
| **SYNC-BR-023** | Trạng thái và tiến độ cho module nghiệp vụ | SYNC cung cấp qua API: trạng thái và tiến độ theo job, chunk; trạng thái từng hóa đơn của job tải bổ sung; khi job kết thúc, thống kê số hóa đơn thiếu chi tiết, thiếu XML, không tải được; nguyên nhân lỗi. Module nghiệp vụ chịu trách nhiệm hiển thị; SYNC không hiển thị trên giao diện nghiệp vụ. | Process / Validation | Must | SYNC-FR-001–009 |
| **SYNC-BR-024** | Ghi nhận và phân loại lỗi | Lỗi được ghi theo chunk kèm mã lỗi, nhóm lỗi, nguyên nhân hiển thị được, thời điểm, số lần thử. Nhóm lỗi: tạm thời (kết nối, timeout, 5xx); CQT trả sai loại dữ liệu; phiên; giới hạn truy cập (LIMIT); hết hạn mức (QUOTA_EXCEEDED); nội bộ xử lý hoặc lưu; dữ liệu hóa đơn không hợp lệ (thiếu MST người b | Process / Validation | Must | SYNC-FR-001–009 |
| **SYNC-BR-025** | Nhận diện và lưu liên kết hóa đơn | Trong quá trình đọc, phân tích và chuẩn hóa dữ liệu hóa đơn từ CQT, SYNC nhận diện thông tin về hóa đơn liên quan có trong dữ liệu nguồn, chuẩn hóa thông tin định danh và lưu quan hệ tương ứng với hóa đơn hiện tại. SYNC không suy đoán quan hệ khi thiếu căn cứ. Nếu hóa đơn liên quan chưa tồn tại, SYN | Process / Validation | Must | SYNC-FR-001–009 |
| **SYNC-BR-026** | Xác định và lưu ngày kê khai | Trong quá trình xử lý dữ liệu hóa đơn, SYNC xác định ngày kê khai theo căn cứ/cấu hình nghiệp vụ được cung cấp, chuẩn hóa và lưu cùng dữ liệu hóa đơn. Khi đồng bộ lại, SYNC không ghi đè giá trị ngày kê khai do người dùng hoặc module nghiệp vụ chủ động chỉnh sửa/xác nhận, nếu hệ thống cho phép chỉnh  | Process / Validation | Must | SYNC-FR-001–009 |

---

## 2. Chi tiết Quy tắc Nghiệp vụ (Detailed Business Rules Specification)

### 2.1. SYNC-BR-001 — Vai trò SYNC

* **Phát biểu quy tắc (Statement):** SYNC là đầu mối tiếp nhận yêu cầu, tạo và điều phối job, quản lý lịch, hàng đợi, ưu tiên, trạng thái, tiến độ, retry, checkpoint, lịch sử và log. SYNC không gộp mọi nghiệp vụ đồng bộ thành một quy trình: mỗi loại dữ liệu có pipeline riêng về nguồn, xác thực, phân trang, thứ tự pha, chuẩn hóa, khóa định danh, merge, lưu trữ, lỗi nghiệp vụ và điều kiện hoàn tất.

**Phạm vi áp dụng:** Module SYNC.

**Truy vết:** DOC-06 — các FR liên quan.
* **Điều kiện áp dụng (Condition):** Áp dụng khi phát sinh yêu cầu hoặc xử lý dữ liệu thuộc phạm vi nghiệp vụ được quy định tại quy tắc này. Điều kiện kích hoạt chi tiết được xác định theo luồng tương ứng trong BRD-SYNC và FS-SYNC.
* **Hành động & Quy trình xử lý nghiệp vụ (Business Workflow):**
  1. SYNC thực hiện xử lý theo nội dung quy tắc nêu tại phần Phát biểu quy tắc.
  2. Việc phối hợp với module nghiệp vụ hoặc module sở hữu cấu hình được thực hiện theo ranh giới trách nhiệm đã nêu trong BRD-SYNC / FS-SYNC.
* **Xử lý ngoại lệ (Exception Handling):** DOC-04 hiện không quy định thêm nhánh ngoại lệ riêng ngoài nội dung của quy tắc; trường hợp lỗi được xử lý theo quy tắc ghi nhận, phân loại lỗi và thử lại tương ứng.
* **Căn cứ & Nguồn:** `BRD-SYNC.md`; `FS-SYNC.md`.

---

### 2.2. SYNC-BR-002 — Phạm vi dữ liệu POC

* **Phát biểu quy tắc (Statement):** - Pipeline hóa đơn (4 flow độc lập: bán ra, mua vào, bán ra MTT, mua vào MTT) bổ sung chi tiết/XML theo hóa đơn - Pipeline 04/SS: 1 flow đồng bộ thông báo sai sót. - TNCN, MTAX và nhóm khác ngoài POC; khi mở rộng phải có pipeline/flow riêng, không mặc định tái sử dụng pipeline/flow hóa đơn.

**Phạm vi áp dụng:** Module SYNC.

**Truy vết:** DOC-06 — các FR liên quan.
* **Điều kiện áp dụng (Condition):** Áp dụng khi phát sinh yêu cầu hoặc xử lý dữ liệu thuộc phạm vi nghiệp vụ được quy định tại quy tắc này. Điều kiện kích hoạt chi tiết được xác định theo luồng tương ứng trong BRD-SYNC và FS-SYNC.
* **Hành động & Quy trình xử lý nghiệp vụ (Business Workflow):**
  1. SYNC thực hiện xử lý theo nội dung quy tắc nêu tại phần Phát biểu quy tắc.
  2. Việc phối hợp với module nghiệp vụ hoặc module sở hữu cấu hình được thực hiện theo ranh giới trách nhiệm đã nêu trong BRD-SYNC / FS-SYNC.
* **Xử lý ngoại lệ (Exception Handling):** DOC-04 hiện không quy định thêm nhánh ngoại lệ riêng ngoài nội dung của quy tắc; trường hợp lỗi được xử lý theo quy tắc ghi nhận, phân loại lỗi và thử lại tương ứng.
* **Căn cứ & Nguồn:** `BRD-SYNC.md`; `FS-SYNC.md`.

---

### 2.3. SYNC-BR-003 — Ranh giới kiểm tra điều kiện

* **Phát biểu quy tắc (Statement):** Module nghiệp vụ (INVOIC, TBSS) kiểm tra điều kiện nghiệp vụ rồi mới gọi SYNC: quyền trên MST, khoảng ngày (không tương lai, từ ngày ≤ đến ngày, không trước ngày bắt đầu của luồng), luồng đang bật, phiên kết nối, hóa đơn thực sự thiếu chi tiết. Cấu hình luồng và ngày bắt đầu do TAXACC sở hữu; module nghiệp vụ đọc qua TAXACC. SYNC chỉ kiểm tra kỹ thuật (pipeline được hỗ trợ, tham số đúng cấu trúc), trùng lặp và khóa job; SYNC không kiểm tra lại điều kiện nghiệp vụ.

**Phạm vi áp dụng:** Module SYNC.

**Truy vết:** DOC-06 — các FR liên quan.
* **Điều kiện áp dụng (Condition):** Áp dụng khi phát sinh yêu cầu hoặc xử lý dữ liệu thuộc phạm vi nghiệp vụ được quy định tại quy tắc này. Điều kiện kích hoạt chi tiết được xác định theo luồng tương ứng trong BRD-SYNC và FS-SYNC.
* **Hành động & Quy trình xử lý nghiệp vụ (Business Workflow):**
  1. SYNC thực hiện xử lý theo nội dung quy tắc nêu tại phần Phát biểu quy tắc.
  2. Việc phối hợp với module nghiệp vụ hoặc module sở hữu cấu hình được thực hiện theo ranh giới trách nhiệm đã nêu trong BRD-SYNC / FS-SYNC.
* **Xử lý ngoại lệ (Exception Handling):** DOC-04 hiện không quy định thêm nhánh ngoại lệ riêng ngoài nội dung của quy tắc; trường hợp lỗi được xử lý theo quy tắc ghi nhận, phân loại lỗi và thử lại tương ứng.
* **Căn cứ & Nguồn:** `BRD-SYNC.md`; `FS-SYNC.md`.

---

### 2.4. SYNC-BR-004 — Trùng lặp đồng bộ

* **Phát biểu quy tắc (Statement):** Yêu cầu cùng tài khoản + flow + khoảng ngày với job đang chạy hoặc đang chờ bị chặn, SYNC trả mã job hiện có. Giới hạn mỗi queue chỉ có một job chạy tại một thời điểm áp dụng ở bước thực thi, không áp dụng ở bước tiếp nhận; khóa phiên có thời hạn. Yêu cầu thủ công và tải bổ sung khi luồng đang có job khác được xếp hàng theo mức ưu tiên (SYNC-BR-013); tải bổ sung ưu tiên cao chỉ được xếp đầu hàng đợi, không chạy xen khi luồng đang có job khác. Yêu cầu tự động gặp luồng đang có job thì bỏ lượt; lượt sau chạy lại theo checkpoint. Khóa chunk theo tổ hợp tài khoản, luồng, pha, ngày bắt đầu, ngày kết thúc.

**Phạm vi áp dụng:** Module SYNC.

**Truy vết:** DOC-06 — các FR liên quan.
* **Điều kiện áp dụng (Condition):** Áp dụng khi phát sinh yêu cầu hoặc xử lý dữ liệu thuộc phạm vi nghiệp vụ được quy định tại quy tắc này. Điều kiện kích hoạt chi tiết được xác định theo luồng tương ứng trong BRD-SYNC và FS-SYNC.
* **Hành động & Quy trình xử lý nghiệp vụ (Business Workflow):**
  1. SYNC thực hiện xử lý theo nội dung quy tắc nêu tại phần Phát biểu quy tắc.
  2. Việc phối hợp với module nghiệp vụ hoặc module sở hữu cấu hình được thực hiện theo ranh giới trách nhiệm đã nêu trong BRD-SYNC / FS-SYNC.
* **Xử lý ngoại lệ (Exception Handling):** DOC-04 hiện không quy định thêm nhánh ngoại lệ riêng ngoài nội dung của quy tắc; trường hợp lỗi được xử lý theo quy tắc ghi nhận, phân loại lỗi và thử lại tương ứng.
* **Căn cứ & Nguồn:** `BRD-SYNC.md`; `FS-SYNC.md`.

---

### 2.5. SYNC-BR-005 — Trùng lặp hóa đơn

* **Phát biểu quy tắc (Statement):** Mỗi hóa đơn duy nhất theo bộ khóa: MST người bán + ký hiệu mẫu số + ký hiệu hóa đơn + số hóa đơn (chuẩn hóa, bỏ số 0 đầu). Hóa đơn thiếu MST người bán hoặc số hóa đơn bị từ chối và ghi log lỗi. Đồng bộ lại cập nhật theo bộ khóa, không tạo bản ghi trùng.

**Phạm vi áp dụng:** Module SYNC.

**Truy vết:** DOC-06 — các FR liên quan.
* **Điều kiện áp dụng (Condition):** Áp dụng khi phát sinh yêu cầu hoặc xử lý dữ liệu thuộc phạm vi nghiệp vụ được quy định tại quy tắc này. Điều kiện kích hoạt chi tiết được xác định theo luồng tương ứng trong BRD-SYNC và FS-SYNC.
* **Hành động & Quy trình xử lý nghiệp vụ (Business Workflow):**
  1. SYNC thực hiện xử lý theo nội dung quy tắc nêu tại phần Phát biểu quy tắc.
  2. Việc phối hợp với module nghiệp vụ hoặc module sở hữu cấu hình được thực hiện theo ranh giới trách nhiệm đã nêu trong BRD-SYNC / FS-SYNC.
* **Xử lý ngoại lệ (Exception Handling):** DOC-04 hiện không quy định thêm nhánh ngoại lệ riêng ngoài nội dung của quy tắc; trường hợp lỗi được xử lý theo quy tắc ghi nhận, phân loại lỗi và thử lại tương ứng.
* **Căn cứ & Nguồn:** `BRD-SYNC.md`; `FS-SYNC.md`.

---

### 2.6. SYNC-BR-006 — Phân vùng dữ liệu và quyền ghi

* **Phát biểu quy tắc (Statement):** SYNC được ghi vùng dữ liệu nguồn của hóa đơn (header, chi tiết, trạng thái, tài nguyên nguồn như XML) và các thông tin được xác định trong quá trình xử lý dữ liệu nguồn, gồm thông tin liên kết giữa các hóa đơn và ngày kê khai theo căn cứ/cấu hình nghiệp vụ được cung cấp. Khi đồng bộ lại, SYNC cập nhật các trường thuộc phạm vi SYNC quản lý theo dữ liệu nguồn và quy tắc tương ứng. SYNC không ghi đè dữ liệu người dùng/nghiệp vụ do module khác quản lý, gồm nhãn, ghi chú, tệp đính kèm, PDF nhà cung cấp do người dùng cập nhật và trạng thái ẩn/hiện cảnh báo `hide_status`. `hide_status` do INVOIC quyết định và cập nhật; SYNC không tạo, thay đổi hoặc ghi đè trường này. SYNC không ghi kết quả RISK hoặc dữ liệu quản lý tài khoản TAXACC.

**Phạm vi áp dụng:** Module SYNC.

**Truy vết:** DOC-06 — các FR liên quan.
* **Điều kiện áp dụng (Condition):** Áp dụng khi phát sinh yêu cầu hoặc xử lý dữ liệu thuộc phạm vi nghiệp vụ được quy định tại quy tắc này. Điều kiện kích hoạt chi tiết được xác định theo luồng tương ứng trong BRD-SYNC và FS-SYNC.
* **Hành động & Quy trình xử lý nghiệp vụ (Business Workflow):**
  1. SYNC thực hiện xử lý theo nội dung quy tắc nêu tại phần Phát biểu quy tắc.
  2. Việc phối hợp với module nghiệp vụ hoặc module sở hữu cấu hình được thực hiện theo ranh giới trách nhiệm đã nêu trong BRD-SYNC / FS-SYNC.
* **Xử lý ngoại lệ (Exception Handling):** DOC-04 hiện không quy định thêm nhánh ngoại lệ riêng ngoài nội dung của quy tắc; trường hợp lỗi được xử lý theo quy tắc ghi nhận, phân loại lỗi và thử lại tương ứng.
* **Căn cứ & Nguồn:** `BRD-SYNC.md`; `FS-SYNC.md`.

---

### 2.7. SYNC-BR-007 — Đồng bộ hóa đơn

* **Phát biểu quy tắc (Statement):** Gồm tải danh sách/tiêu đề, tải chi tiết dòng hàng và tải XML.

**Phạm vi áp dụng:** Module SYNC.

**Truy vết:** DOC-06 — các FR liên quan.
* **Điều kiện áp dụng (Condition):** Áp dụng khi phát sinh yêu cầu hoặc xử lý dữ liệu thuộc phạm vi nghiệp vụ được quy định tại quy tắc này. Điều kiện kích hoạt chi tiết được xác định theo luồng tương ứng trong BRD-SYNC và FS-SYNC.
* **Hành động & Quy trình xử lý nghiệp vụ (Business Workflow):**
  1. SYNC thực hiện xử lý theo nội dung quy tắc nêu tại phần Phát biểu quy tắc.
  2. Việc phối hợp với module nghiệp vụ hoặc module sở hữu cấu hình được thực hiện theo ranh giới trách nhiệm đã nêu trong BRD-SYNC / FS-SYNC.
* **Xử lý ngoại lệ (Exception Handling):** DOC-04 hiện không quy định thêm nhánh ngoại lệ riêng ngoài nội dung của quy tắc; trường hợp lỗi được xử lý theo quy tắc ghi nhận, phân loại lỗi và thử lại tương ứng.
* **Căn cứ & Nguồn:** `BRD-SYNC.md`; `FS-SYNC.md`.

---

### 2.8. SYNC-BR-008 — Chunk

* **Phát biểu quy tắc (Statement):** Khoảng ngày dài hơn 31 ngày được chia thành các chunk liên tiếp, mỗi chunk tối đa 31 ngày lịch. Cấu hình chunk không làm đổi khoảng ngày đã yêu cầu; không cảnh báo chỉ vì khoảng ngày vượt 30 hoặc 31 ngày.

**Phạm vi áp dụng:** Module SYNC.

**Truy vết:** DOC-06 — các FR liên quan.
* **Điều kiện áp dụng (Condition):** Áp dụng khi phát sinh yêu cầu hoặc xử lý dữ liệu thuộc phạm vi nghiệp vụ được quy định tại quy tắc này. Điều kiện kích hoạt chi tiết được xác định theo luồng tương ứng trong BRD-SYNC và FS-SYNC.
* **Hành động & Quy trình xử lý nghiệp vụ (Business Workflow):**
  1. SYNC thực hiện xử lý theo nội dung quy tắc nêu tại phần Phát biểu quy tắc.
  2. Việc phối hợp với module nghiệp vụ hoặc module sở hữu cấu hình được thực hiện theo ranh giới trách nhiệm đã nêu trong BRD-SYNC / FS-SYNC.
* **Xử lý ngoại lệ (Exception Handling):** DOC-04 hiện không quy định thêm nhánh ngoại lệ riêng ngoài nội dung của quy tắc; trường hợp lỗi được xử lý theo quy tắc ghi nhận, phân loại lỗi và thử lại tương ứng.
* **Căn cứ & Nguồn:** `BRD-SYNC.md`; `FS-SYNC.md`.

---

### 2.9. SYNC-BR-009 — Cập nhật kết quả theo chunk

* **Phát biểu quy tắc (Statement):** Chunk nào hoàn tất thì cập nhật kết quả chunk đó ngay, không chờ các chunk còn lại. Không kết luận cả job thành công chỉ vì một chunk thành công; lỗi một chunk không làm mất kết quả chunk khác. Khi job kết thúc, SYNC thông báo kết quả và thống kê số hóa đơn thiếu chi tiết, thiếu XML, không tải được; module nghiệp vụ hiển thị.

**Phạm vi áp dụng:** Module SYNC.

**Truy vết:** DOC-06 — các FR liên quan.
* **Điều kiện áp dụng (Condition):** Áp dụng khi phát sinh yêu cầu hoặc xử lý dữ liệu thuộc phạm vi nghiệp vụ được quy định tại quy tắc này. Điều kiện kích hoạt chi tiết được xác định theo luồng tương ứng trong BRD-SYNC và FS-SYNC.
* **Hành động & Quy trình xử lý nghiệp vụ (Business Workflow):**
  1. SYNC thực hiện xử lý theo nội dung quy tắc nêu tại phần Phát biểu quy tắc.
  2. Việc phối hợp với module nghiệp vụ hoặc module sở hữu cấu hình được thực hiện theo ranh giới trách nhiệm đã nêu trong BRD-SYNC / FS-SYNC.
* **Xử lý ngoại lệ (Exception Handling):** DOC-04 hiện không quy định thêm nhánh ngoại lệ riêng ngoài nội dung của quy tắc; trường hợp lỗi được xử lý theo quy tắc ghi nhận, phân loại lỗi và thử lại tương ứng.
* **Căn cứ & Nguồn:** `BRD-SYNC.md`; `FS-SYNC.md`.

---

### 2.10. SYNC-BR-010 — Checkpoint

* **Phát biểu quy tắc (Statement):** Lần tự động đầu tiên của một luồng lấy từ ngày bắt đầu của luồng (do TAXACC cấu hình); các lần sau tiếp tục từ `last_sync_date` của đúng tài khoản, luồng, pha. Đồng bộ thủ công không cập nhật `last_sync_date`. Mốc chỉ tiến đến chunk thành công liên tục cuối cùng, không nhảy qua khoảng lỗi. Có cửa sổ quét lùi ngày để bắt hóa đơn cập nhật muộn, bị điều chỉnh, hủy, thay thế (số ngày do Admin SYNC cấu hình theo đối tượng).

**Phạm vi áp dụng:** Module SYNC.

**Truy vết:** DOC-06 — các FR liên quan.
* **Điều kiện áp dụng (Condition):** Áp dụng khi phát sinh yêu cầu hoặc xử lý dữ liệu thuộc phạm vi nghiệp vụ được quy định tại quy tắc này. Điều kiện kích hoạt chi tiết được xác định theo luồng tương ứng trong BRD-SYNC và FS-SYNC.
* **Hành động & Quy trình xử lý nghiệp vụ (Business Workflow):**
  1. SYNC thực hiện xử lý theo nội dung quy tắc nêu tại phần Phát biểu quy tắc.
  2. Việc phối hợp với module nghiệp vụ hoặc module sở hữu cấu hình được thực hiện theo ranh giới trách nhiệm đã nêu trong BRD-SYNC / FS-SYNC.
* **Xử lý ngoại lệ (Exception Handling):** DOC-04 hiện không quy định thêm nhánh ngoại lệ riêng ngoài nội dung của quy tắc; trường hợp lỗi được xử lý theo quy tắc ghi nhận, phân loại lỗi và thử lại tương ứng.
* **Căn cứ & Nguồn:** `BRD-SYNC.md`; `FS-SYNC.md`.

---

### 2.11. SYNC-BR-011 — Hạn mức bản quyền

* **Phát biểu quy tắc (Statement):** Hạn mức chỉ tính theo hóa đơn (không tính 04/SS), do SYNC kiểm tra và tính. Mỗi hóa đơn theo bộ khóa chỉ tính một lần. Hết hạn mức (`QUOTA_EXCEEDED`) thì dừng phần chưa tải, giữ phần đã tải, không tự thử lại; lượt kế tiếp tự tiếp tục sau khi có thêm hạn mức.

**Phạm vi áp dụng:** Module SYNC.

**Truy vết:** DOC-06 — các FR liên quan.
* **Điều kiện áp dụng (Condition):** Áp dụng khi phát sinh yêu cầu hoặc xử lý dữ liệu thuộc phạm vi nghiệp vụ được quy định tại quy tắc này. Điều kiện kích hoạt chi tiết được xác định theo luồng tương ứng trong BRD-SYNC và FS-SYNC.
* **Hành động & Quy trình xử lý nghiệp vụ (Business Workflow):**
  1. SYNC thực hiện xử lý theo nội dung quy tắc nêu tại phần Phát biểu quy tắc.
  2. Việc phối hợp với module nghiệp vụ hoặc module sở hữu cấu hình được thực hiện theo ranh giới trách nhiệm đã nêu trong BRD-SYNC / FS-SYNC.
* **Xử lý ngoại lệ (Exception Handling):** DOC-04 hiện không quy định thêm nhánh ngoại lệ riêng ngoài nội dung của quy tắc; trường hợp lỗi được xử lý theo quy tắc ghi nhận, phân loại lỗi và thử lại tương ứng.
* **Căn cứ & Nguồn:** `BRD-SYNC.md`; `FS-SYNC.md`.

---

### 2.12. SYNC-BR-012 — Hàng đợi

* **Phát biểu quy tắc (Statement):** Thứ tự ưu tiên: (1) tải chi tiết theo nhu cầu người dùng; (2) đồng bộ thủ công; (3) đồng bộ tự động theo job; (4) quét lại bản ghi lỗi. Tải bổ sung được xếp đầu hàng đợi nhưng không chạy xen khi luồng đang có job khác. SYNC chia lượt giữa các tài khoản.

**Phạm vi áp dụng:** Module SYNC.

**Truy vết:** DOC-06 — các FR liên quan.
* **Điều kiện áp dụng (Condition):** Áp dụng khi phát sinh yêu cầu hoặc xử lý dữ liệu thuộc phạm vi nghiệp vụ được quy định tại quy tắc này. Điều kiện kích hoạt chi tiết được xác định theo luồng tương ứng trong BRD-SYNC và FS-SYNC.
* **Hành động & Quy trình xử lý nghiệp vụ (Business Workflow):**
  1. SYNC thực hiện xử lý theo nội dung quy tắc nêu tại phần Phát biểu quy tắc.
  2. Việc phối hợp với module nghiệp vụ hoặc module sở hữu cấu hình được thực hiện theo ranh giới trách nhiệm đã nêu trong BRD-SYNC / FS-SYNC.
* **Xử lý ngoại lệ (Exception Handling):** DOC-04 hiện không quy định thêm nhánh ngoại lệ riêng ngoài nội dung của quy tắc; trường hợp lỗi được xử lý theo quy tắc ghi nhận, phân loại lỗi và thử lại tương ứng.
* **Căn cứ & Nguồn:** `BRD-SYNC.md`; `FS-SYNC.md`.

---

### 2.13. SYNC-BR-013 — Lịch tự động

* **Phát biểu quy tắc (Statement):** Admin SYNC cấu hình đồng bộ tự động riêng cho từng đối tượng (hóa đơn, 04/SS,...); tài khoản CQT không có lịch riêng. Job chỉ lấy tài khoản còn phiên hợp lệ và có luồng đang bật theo cấu hình TAXACC, kể cả tài khoản đang ẩn. Tắt bật đồng bộ tự động của một đối tượng thì Scheduler không tạo job cho đối tượng đó.

**Phạm vi áp dụng:** Module SYNC.

**Truy vết:** DOC-06 — các FR liên quan.
* **Điều kiện áp dụng (Condition):** Áp dụng khi phát sinh yêu cầu hoặc xử lý dữ liệu thuộc phạm vi nghiệp vụ được quy định tại quy tắc này. Điều kiện kích hoạt chi tiết được xác định theo luồng tương ứng trong BRD-SYNC và FS-SYNC.
* **Hành động & Quy trình xử lý nghiệp vụ (Business Workflow):**
  1. SYNC thực hiện xử lý theo nội dung quy tắc nêu tại phần Phát biểu quy tắc.
  2. Việc phối hợp với module nghiệp vụ hoặc module sở hữu cấu hình được thực hiện theo ranh giới trách nhiệm đã nêu trong BRD-SYNC / FS-SYNC.
* **Xử lý ngoại lệ (Exception Handling):** DOC-04 hiện không quy định thêm nhánh ngoại lệ riêng ngoài nội dung của quy tắc; trường hợp lỗi được xử lý theo quy tắc ghi nhận, phân loại lỗi và thử lại tương ứng.
* **Căn cứ & Nguồn:** `BRD-SYNC.md`; `FS-SYNC.md`.

---

### 2.14. SYNC-BR-014 — Chạy bù

* **Phát biểu quy tắc (Statement):** Khi TAXACC xác nhận cấu hình đồng bộ thay đổi (bật đồng bộ, lùi ngày bắt đầu về trước mốc đã xử lý), SYNC tạo job bù theo phạm vi và điều kiện được xác định. TAXACC sở hữu cấu hình; SYNC không tự thay đổi cấu hình.

**Phạm vi áp dụng:** Module SYNC.

**Truy vết:** DOC-06 — các FR liên quan.
* **Điều kiện áp dụng (Condition):** Áp dụng khi phát sinh yêu cầu hoặc xử lý dữ liệu thuộc phạm vi nghiệp vụ được quy định tại quy tắc này. Điều kiện kích hoạt chi tiết được xác định theo luồng tương ứng trong BRD-SYNC và FS-SYNC.
* **Hành động & Quy trình xử lý nghiệp vụ (Business Workflow):**
  1. SYNC thực hiện xử lý theo nội dung quy tắc nêu tại phần Phát biểu quy tắc.
  2. Việc phối hợp với module nghiệp vụ hoặc module sở hữu cấu hình được thực hiện theo ranh giới trách nhiệm đã nêu trong BRD-SYNC / FS-SYNC.
* **Xử lý ngoại lệ (Exception Handling):** DOC-04 hiện không quy định thêm nhánh ngoại lệ riêng ngoài nội dung của quy tắc; trường hợp lỗi được xử lý theo quy tắc ghi nhận, phân loại lỗi và thử lại tương ứng.
* **Căn cứ & Nguồn:** `BRD-SYNC.md`; `FS-SYNC.md`.

---

### 2.15. SYNC-BR-015 — 04/SS

* **Phát biểu quy tắc (Statement):** Đồng bộ tự động sau khi job hóa đơn hoàn tất hoặc hoàn tất một phần; đồng bộ thủ công theo người yêu cầu qua TBSS. SYNC lưu toàn bộ thông báo (XML gốc, MST gửi, danh sách hóa đơn, trạng thái CQT), không thực hiện liên kết hóa đơn dựa trên khóa (MST bán, Mẫu số HĐ,Ký hiệu HĐ, Số HĐ). Đồng bộ lại không tạo thông báo trùng dựa trên khóa (MST + Mã thông báo); cập nhật trạng thái CQT nếu thay đổi.

**Phạm vi áp dụng:** Module SYNC.

**Truy vết:** DOC-06 — các FR liên quan.
* **Điều kiện áp dụng (Condition):** Áp dụng khi phát sinh yêu cầu hoặc xử lý dữ liệu thuộc phạm vi nghiệp vụ được quy định tại quy tắc này. Điều kiện kích hoạt chi tiết được xác định theo luồng tương ứng trong BRD-SYNC và FS-SYNC.
* **Hành động & Quy trình xử lý nghiệp vụ (Business Workflow):**
  1. SYNC thực hiện xử lý theo nội dung quy tắc nêu tại phần Phát biểu quy tắc.
  2. Việc phối hợp với module nghiệp vụ hoặc module sở hữu cấu hình được thực hiện theo ranh giới trách nhiệm đã nêu trong BRD-SYNC / FS-SYNC.
* **Xử lý ngoại lệ (Exception Handling):** DOC-04 hiện không quy định thêm nhánh ngoại lệ riêng ngoài nội dung của quy tắc; trường hợp lỗi được xử lý theo quy tắc ghi nhận, phân loại lỗi và thử lại tương ứng.
* **Căn cứ & Nguồn:** `BRD-SYNC.md`; `FS-SYNC.md`.

---

### 2.16. SYNC-BR-016 — Phiên CQT

* **Phát biểu quy tắc (Statement):** SYNC lấy phiên hợp lệ từ TAXACC qua API, không nhận thông tin xác thực thô. Phiên hết hạn trong lúc chạy thì job chuyển sang chờ phiên; chỉ tiếp tục khi có phiên hợp lệ. Xác thực, tự đăng nhập, chính sách thử lại đăng nhập thuộc TAXACC. INVOIC chỉ hiển thị hướng dẫn dựa trên trạng thái job, không tự xử lý phiên.

**Phạm vi áp dụng:** Module SYNC.

**Truy vết:** DOC-06 — các FR liên quan.
* **Điều kiện áp dụng (Condition):** Áp dụng khi phát sinh yêu cầu hoặc xử lý dữ liệu thuộc phạm vi nghiệp vụ được quy định tại quy tắc này. Điều kiện kích hoạt chi tiết được xác định theo luồng tương ứng trong BRD-SYNC và FS-SYNC.
* **Hành động & Quy trình xử lý nghiệp vụ (Business Workflow):**
  1. SYNC thực hiện xử lý theo nội dung quy tắc nêu tại phần Phát biểu quy tắc.
  2. Việc phối hợp với module nghiệp vụ hoặc module sở hữu cấu hình được thực hiện theo ranh giới trách nhiệm đã nêu trong BRD-SYNC / FS-SYNC.
* **Xử lý ngoại lệ (Exception Handling):** DOC-04 hiện không quy định thêm nhánh ngoại lệ riêng ngoài nội dung của quy tắc; trường hợp lỗi được xử lý theo quy tắc ghi nhận, phân loại lỗi và thử lại tương ứng.
* **Căn cứ & Nguồn:** `BRD-SYNC.md`; `FS-SYNC.md`.

---

### 2.17. SYNC-BR-017 — Thử lại

* **Phát biểu quy tắc (Statement):** Áp dụng bảng chính sách tại mục 8.2. `LIMIT` (CQT giới hạn truy cập) được phân biệt với `QUOTA_EXCEEDED`.

**Phạm vi áp dụng:** Module SYNC.

**Truy vết:** DOC-06 — các FR liên quan.
* **Điều kiện áp dụng (Condition):** Áp dụng khi phát sinh yêu cầu hoặc xử lý dữ liệu thuộc phạm vi nghiệp vụ được quy định tại quy tắc này. Điều kiện kích hoạt chi tiết được xác định theo luồng tương ứng trong BRD-SYNC và FS-SYNC.
* **Hành động & Quy trình xử lý nghiệp vụ (Business Workflow):**
  1. SYNC thực hiện xử lý theo nội dung quy tắc nêu tại phần Phát biểu quy tắc.
  2. Việc phối hợp với module nghiệp vụ hoặc module sở hữu cấu hình được thực hiện theo ranh giới trách nhiệm đã nêu trong BRD-SYNC / FS-SYNC.
* **Xử lý ngoại lệ (Exception Handling):** DOC-04 hiện không quy định thêm nhánh ngoại lệ riêng ngoài nội dung của quy tắc; trường hợp lỗi được xử lý theo quy tắc ghi nhận, phân loại lỗi và thử lại tương ứng.
* **Căn cứ & Nguồn:** `BRD-SYNC.md`; `FS-SYNC.md`.

---

### 2.18. SYNC-BR-018 — Event

* **Phát biểu quy tắc (Statement):** Chỉ phát sau khi dữ liệu commit thành công. Event mang định danh và metadata cần thiết, không nhất thiết mang toàn bộ payload; module nhận tự quyết định đọc lại dữ liệu và tự tổ chức xử lý (RISK tự quyết kiểm tra ngay hoặc theo lịch riêng).

**Phạm vi áp dụng:** Module SYNC.

**Truy vết:** DOC-06 — các FR liên quan.
* **Điều kiện áp dụng (Condition):** Áp dụng khi phát sinh yêu cầu hoặc xử lý dữ liệu thuộc phạm vi nghiệp vụ được quy định tại quy tắc này. Điều kiện kích hoạt chi tiết được xác định theo luồng tương ứng trong BRD-SYNC và FS-SYNC.
* **Hành động & Quy trình xử lý nghiệp vụ (Business Workflow):**
  1. SYNC thực hiện xử lý theo nội dung quy tắc nêu tại phần Phát biểu quy tắc.
  2. Việc phối hợp với module nghiệp vụ hoặc module sở hữu cấu hình được thực hiện theo ranh giới trách nhiệm đã nêu trong BRD-SYNC / FS-SYNC.
* **Xử lý ngoại lệ (Exception Handling):** DOC-04 hiện không quy định thêm nhánh ngoại lệ riêng ngoài nội dung của quy tắc; trường hợp lỗi được xử lý theo quy tắc ghi nhận, phân loại lỗi và thử lại tương ứng.
* **Căn cứ & Nguồn:** `BRD-SYNC.md`; `FS-SYNC.md`.

---

### 2.19. SYNC-BR-019 — Idempotency

* **Phát biểu quy tắc (Statement):** Mỗi flow xác định khóa định danh, quy tắc chống trùng, checkpoint và xử lý lỗi riêng; retry và chạy lại không tạo bản ghi trùng; job bị gián đoạn chạy tiếp được.

**Phạm vi áp dụng:** Module SYNC.

**Truy vết:** DOC-06 — các FR liên quan.
* **Điều kiện áp dụng (Condition):** Áp dụng khi phát sinh yêu cầu hoặc xử lý dữ liệu thuộc phạm vi nghiệp vụ được quy định tại quy tắc này. Điều kiện kích hoạt chi tiết được xác định theo luồng tương ứng trong BRD-SYNC và FS-SYNC.
* **Hành động & Quy trình xử lý nghiệp vụ (Business Workflow):**
  1. SYNC thực hiện xử lý theo nội dung quy tắc nêu tại phần Phát biểu quy tắc.
  2. Việc phối hợp với module nghiệp vụ hoặc module sở hữu cấu hình được thực hiện theo ranh giới trách nhiệm đã nêu trong BRD-SYNC / FS-SYNC.
* **Xử lý ngoại lệ (Exception Handling):** DOC-04 hiện không quy định thêm nhánh ngoại lệ riêng ngoài nội dung của quy tắc; trường hợp lỗi được xử lý theo quy tắc ghi nhận, phân loại lỗi và thử lại tương ứng.
* **Căn cứ & Nguồn:** `BRD-SYNC.md`; `FS-SYNC.md`.

---

### 2.20. SYNC-BR-020 — Lịch sử và log

* **Phát biểu quy tắc (Statement):** Mỗi yêu cầu là một trigger; kết quả ghi ở cấp chunk và pha. Ghi phương thức tự động hoặc thủ công. Không ghi mật khẩu hoặc token vào log.

**Phạm vi áp dụng:** Module SYNC.

**Truy vết:** DOC-06 — các FR liên quan.
* **Điều kiện áp dụng (Condition):** Áp dụng khi phát sinh yêu cầu hoặc xử lý dữ liệu thuộc phạm vi nghiệp vụ được quy định tại quy tắc này. Điều kiện kích hoạt chi tiết được xác định theo luồng tương ứng trong BRD-SYNC và FS-SYNC.
* **Hành động & Quy trình xử lý nghiệp vụ (Business Workflow):**
  1. SYNC thực hiện xử lý theo nội dung quy tắc nêu tại phần Phát biểu quy tắc.
  2. Việc phối hợp với module nghiệp vụ hoặc module sở hữu cấu hình được thực hiện theo ranh giới trách nhiệm đã nêu trong BRD-SYNC / FS-SYNC.
* **Xử lý ngoại lệ (Exception Handling):** DOC-04 hiện không quy định thêm nhánh ngoại lệ riêng ngoài nội dung của quy tắc; trường hợp lỗi được xử lý theo quy tắc ghi nhận, phân loại lỗi và thử lại tương ứng.
* **Căn cứ & Nguồn:** `BRD-SYNC.md`; `FS-SYNC.md`.

---

### 2.21. SYNC-BR-021 — Phân quyền

* **Phát biểu quy tắc (Statement):** Admin SYNC, Agent, kế toán viên đều xem trạng thái, lịch sử, tạo job (qua module nghiệp vụ). Cấu hình đồng bộ theo đối tượng và giám sát toàn hệ thống chỉ Admin SYNC. Ma trận tại mục 8.1.

**Phạm vi áp dụng:** Module SYNC.

**Truy vết:** DOC-06 — các FR liên quan.
* **Điều kiện áp dụng (Condition):** Áp dụng khi phát sinh yêu cầu hoặc xử lý dữ liệu thuộc phạm vi nghiệp vụ được quy định tại quy tắc này. Điều kiện kích hoạt chi tiết được xác định theo luồng tương ứng trong BRD-SYNC và FS-SYNC.
* **Hành động & Quy trình xử lý nghiệp vụ (Business Workflow):**
  1. SYNC thực hiện xử lý theo nội dung quy tắc nêu tại phần Phát biểu quy tắc.
  2. Việc phối hợp với module nghiệp vụ hoặc module sở hữu cấu hình được thực hiện theo ranh giới trách nhiệm đã nêu trong BRD-SYNC / FS-SYNC.
* **Xử lý ngoại lệ (Exception Handling):** DOC-04 hiện không quy định thêm nhánh ngoại lệ riêng ngoài nội dung của quy tắc; trường hợp lỗi được xử lý theo quy tắc ghi nhận, phân loại lỗi và thử lại tương ứng.
* **Căn cứ & Nguồn:** `BRD-SYNC.md`; `FS-SYNC.md`.

---

### 2.22. SYNC-BR-022 — **Vòng đời job**. Mỗi job, chunk, pha có trạng thái: Đã tiếp nhận, Đan

* **Phát biểu quy tắc (Statement):** **Vòng đời job**. Mỗi job, chunk, pha có trạng thái: Đã tiếp nhận, Đang chạy, Chờ phiên, Chờ thử lại, Hoàn tất, Hoàn tất một phần, Thất bại. Không kết luận Hoàn tất khi còn chunk hoặc pha lỗi hoặc chưa xong. Job gián đoạn chạy tiếp được, không bỏ sót phần chưa xử lý.

**Phạm vi áp dụng:** Module SYNC.

**Truy vết:** DOC-06 — các FR liên quan.
* **Điều kiện áp dụng (Condition):** Áp dụng khi phát sinh yêu cầu hoặc xử lý dữ liệu thuộc phạm vi nghiệp vụ được quy định tại quy tắc này. Điều kiện kích hoạt chi tiết được xác định theo luồng tương ứng trong BRD-SYNC và FS-SYNC.
* **Hành động & Quy trình xử lý nghiệp vụ (Business Workflow):**
  1. SYNC thực hiện xử lý theo nội dung quy tắc nêu tại phần Phát biểu quy tắc.
  2. Việc phối hợp với module nghiệp vụ hoặc module sở hữu cấu hình được thực hiện theo ranh giới trách nhiệm đã nêu trong BRD-SYNC / FS-SYNC.
* **Xử lý ngoại lệ (Exception Handling):** DOC-04 hiện không quy định thêm nhánh ngoại lệ riêng ngoài nội dung của quy tắc; trường hợp lỗi được xử lý theo quy tắc ghi nhận, phân loại lỗi và thử lại tương ứng.
* **Căn cứ & Nguồn:** `BRD-SYNC.md`; `FS-SYNC.md`.

---

### 2.23. SYNC-BR-023 — Trạng thái và tiến độ cho module nghiệp vụ

* **Phát biểu quy tắc (Statement):** SYNC cung cấp qua API: trạng thái và tiến độ theo job, chunk; trạng thái từng hóa đơn của job tải bổ sung; khi job kết thúc, thống kê số hóa đơn thiếu chi tiết, thiếu XML, không tải được; nguyên nhân lỗi. Module nghiệp vụ chịu trách nhiệm hiển thị; SYNC không hiển thị trên giao diện nghiệp vụ.

**Phạm vi áp dụng:** Module SYNC.

**Truy vết:** DOC-06 — các FR liên quan.
* **Điều kiện áp dụng (Condition):** Áp dụng khi phát sinh yêu cầu hoặc xử lý dữ liệu thuộc phạm vi nghiệp vụ được quy định tại quy tắc này. Điều kiện kích hoạt chi tiết được xác định theo luồng tương ứng trong BRD-SYNC và FS-SYNC.
* **Hành động & Quy trình xử lý nghiệp vụ (Business Workflow):**
  1. SYNC thực hiện xử lý theo nội dung quy tắc nêu tại phần Phát biểu quy tắc.
  2. Việc phối hợp với module nghiệp vụ hoặc module sở hữu cấu hình được thực hiện theo ranh giới trách nhiệm đã nêu trong BRD-SYNC / FS-SYNC.
* **Xử lý ngoại lệ (Exception Handling):** DOC-04 hiện không quy định thêm nhánh ngoại lệ riêng ngoài nội dung của quy tắc; trường hợp lỗi được xử lý theo quy tắc ghi nhận, phân loại lỗi và thử lại tương ứng.
* **Căn cứ & Nguồn:** `BRD-SYNC.md`; `FS-SYNC.md`.

---

### 2.24. SYNC-BR-024 — Ghi nhận và phân loại lỗi

* **Phát biểu quy tắc (Statement):** Lỗi được ghi theo chunk kèm mã lỗi, nhóm lỗi, nguyên nhân hiển thị được, thời điểm, số lần thử. Nhóm lỗi: tạm thời (kết nối, timeout, 5xx); CQT trả sai loại dữ liệu; phiên; giới hạn truy cập (LIMIT); hết hạn mức (QUOTA_EXCEEDED); nội bộ xử lý hoặc lưu; dữ liệu hóa đơn không hợp lệ (thiếu MST người bán hoặc số hóa đơn). Lỗi không phân loại được xếp vào lỗi nội bộ.

**Phạm vi áp dụng:** Module SYNC.

**Truy vết:** DOC-06 — các FR liên quan.
* **Điều kiện áp dụng (Condition):** Áp dụng khi phát sinh yêu cầu hoặc xử lý dữ liệu thuộc phạm vi nghiệp vụ được quy định tại quy tắc này. Điều kiện kích hoạt chi tiết được xác định theo luồng tương ứng trong BRD-SYNC và FS-SYNC.
* **Hành động & Quy trình xử lý nghiệp vụ (Business Workflow):**
  1. SYNC thực hiện xử lý theo nội dung quy tắc nêu tại phần Phát biểu quy tắc.
  2. Việc phối hợp với module nghiệp vụ hoặc module sở hữu cấu hình được thực hiện theo ranh giới trách nhiệm đã nêu trong BRD-SYNC / FS-SYNC.
* **Xử lý ngoại lệ (Exception Handling):** DOC-04 hiện không quy định thêm nhánh ngoại lệ riêng ngoài nội dung của quy tắc; trường hợp lỗi được xử lý theo quy tắc ghi nhận, phân loại lỗi và thử lại tương ứng.
* **Căn cứ & Nguồn:** `BRD-SYNC.md`; `FS-SYNC.md`.

---

### 2.25. SYNC-BR-025 — Nhận diện và lưu liên kết hóa đơn

* **Phát biểu quy tắc (Statement):** Trong quá trình đọc, phân tích và chuẩn hóa dữ liệu hóa đơn từ CQT, SYNC nhận diện thông tin về hóa đơn liên quan có trong dữ liệu nguồn, chuẩn hóa thông tin định danh và lưu quan hệ tương ứng với hóa đơn hiện tại. SYNC không suy đoán quan hệ khi thiếu căn cứ. Nếu hóa đơn liên quan chưa tồn tại, SYNC vẫn lưu thông tin định danh/quan hệ lấy được để đối chiếu khi hóa đơn liên quan được đồng bộ sau.

**Phạm vi áp dụng:** Module SYNC.

**Truy vết:** DOC-06 — các FR liên quan.
* **Điều kiện áp dụng (Condition):** Áp dụng khi phát sinh yêu cầu hoặc xử lý dữ liệu thuộc phạm vi nghiệp vụ được quy định tại quy tắc này. Điều kiện kích hoạt chi tiết được xác định theo luồng tương ứng trong BRD-SYNC và FS-SYNC.
* **Hành động & Quy trình xử lý nghiệp vụ (Business Workflow):**
  1. SYNC thực hiện xử lý theo nội dung quy tắc nêu tại phần Phát biểu quy tắc.
  2. Việc phối hợp với module nghiệp vụ hoặc module sở hữu cấu hình được thực hiện theo ranh giới trách nhiệm đã nêu trong BRD-SYNC / FS-SYNC.
* **Xử lý ngoại lệ (Exception Handling):** DOC-04 hiện không quy định thêm nhánh ngoại lệ riêng ngoài nội dung của quy tắc; trường hợp lỗi được xử lý theo quy tắc ghi nhận, phân loại lỗi và thử lại tương ứng.
* **Căn cứ & Nguồn:** `BRD-SYNC.md`; `FS-SYNC.md`.

---

### 2.26. SYNC-BR-026 — Xác định và lưu ngày kê khai

* **Phát biểu quy tắc (Statement):** Trong quá trình xử lý dữ liệu hóa đơn, SYNC xác định ngày kê khai theo căn cứ/cấu hình nghiệp vụ được cung cấp, chuẩn hóa và lưu cùng dữ liệu hóa đơn. Khi đồng bộ lại, SYNC không ghi đè giá trị ngày kê khai do người dùng hoặc module nghiệp vụ chủ động chỉnh sửa/xác nhận, nếu hệ thống cho phép chỉnh sửa/xác nhận trường này.

**Phạm vi áp dụng:** Module SYNC.

**Truy vết:** DOC-06 — các FR liên quan.


---
* **Điều kiện áp dụng (Condition):** Áp dụng khi phát sinh yêu cầu hoặc xử lý dữ liệu thuộc phạm vi nghiệp vụ được quy định tại quy tắc này. Điều kiện kích hoạt chi tiết được xác định theo luồng tương ứng trong BRD-SYNC và FS-SYNC.
* **Hành động & Quy trình xử lý nghiệp vụ (Business Workflow):**
  1. SYNC thực hiện xử lý theo nội dung quy tắc nêu tại phần Phát biểu quy tắc.
  2. Việc phối hợp với module nghiệp vụ hoặc module sở hữu cấu hình được thực hiện theo ranh giới trách nhiệm đã nêu trong BRD-SYNC / FS-SYNC.
* **Xử lý ngoại lệ (Exception Handling):** DOC-04 hiện không quy định thêm nhánh ngoại lệ riêng ngoài nội dung của quy tắc; trường hợp lỗi được xử lý theo quy tắc ghi nhận, phân loại lỗi và thử lại tương ứng.
* **Căn cứ & Nguồn:** `BRD-SYNC.md`; `FS-SYNC.md`.

---

## 3. Tài liệu tham chiếu

- `BRD-SYNC.md` — Phạm vi, UC–FR và quy tắc nghiệp vụ.
- `FS-SYNC.md` — Đặc tả chức năng và chính sách xử lý.
