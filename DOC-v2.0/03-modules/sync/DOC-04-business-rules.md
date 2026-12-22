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
| **SYNC-BR-001** | Phân định trách nhiệm kiểm tra điều kiện đồng bộ | Module nghiệp vụ kiểm tra điều kiện nghiệp vụ; SYNC kiểm tra điều kiện kỹ thuật và tiếp nhận job. | Validation | Must | SYNC-FR-001–009 |
| **SYNC-BR-002** | Tiếp nhận và xử lý yêu cầu đồng bộ trùng hoặc khi luồng bận | Chống trùng yêu cầu; phân biệt xử lý yêu cầu thủ công, chạy bù và tự động khi luồng bận. | Process / Validation | Must | SYNC-FR-001–009 |
| **SYNC-BR-003** | Ghi nhận và cập nhật dữ liệu hóa đơn | Định danh, chống trùng, giới hạn quyền ghi, lưu liên kết hóa đơn và ngày kê khai. | Data / Validation | Must | SYNC-FR-001–009 |
| **SYNC-BR-004** | Phạm vi dữ liệu của pipeline hóa đơn | Pipeline hóa đơn gồm tải danh sách/tiêu đề, chi tiết dòng hàng và XML. | Process | Must | SYNC-FR-001–009 |
| **SYNC-BR-005** | Quản lý tiến trình đồng bộ | Quản lý chunk, kết quả từng chunk, checkpoint và cửa sổ quét lùi. | Process / Data | Must | SYNC-FR-001–009 |
| **SYNC-BR-006** | Quản lý hạn mức đồng bộ | Hạn mức tính theo hóa đơn; quy định cách xử lý khi hết hạn mức. | Validation | Must | SYNC-FR-001–009 |
| **SYNC-BR-007** | Điều phối hàng đợi và ưu tiên job | Quy định thứ tự ưu tiên, giới hạn thực thi và phân bổ lượt job. | Process | Must | SYNC-FR-001–009 |
| **SYNC-BR-008** | Cấu hình và thực thi lịch đồng bộ tự động | Lịch cấu hình theo đối tượng và điều kiện lựa chọn tài khoản/luồng chạy. | Process | Must | SYNC-FR-001–009 |
| **SYNC-BR-009** | Chạy bù khi thay đổi cấu hình đồng bộ | Tạo job bù khi thay đổi cấu hình làm phát sinh khoảng dữ liệu cần đồng bộ. | Process | Must | SYNC-FR-001–009 |
| **SYNC-BR-010** | Đồng bộ dữ liệu thông báo 04/SS | Quy định kích hoạt, lưu trữ và chống trùng dữ liệu 04/SS. | Process / Data | Must | SYNC-FR-001–009 |
| **SYNC-BR-011** | Sử dụng phiên kết nối CQT | SYNC lấy phiên hợp lệ từ TAXACC và xử lý khi phiên hết hạn. | Integration / Validation | Must | SYNC-FR-001–009 |
| **SYNC-BR-012** | Chính sách thử lại theo nhóm lỗi | Quy định thử lại theo loại lỗi và phân biệt LIMIT với QUOTA_EXCEEDED. | Process | Must | SYNC-FR-001–009 |
| **SYNC-BR-013** | Phát sự kiện sau khi ghi nhận dữ liệu thành công | Chỉ phát event sau commit; module nhận tự quyết định xử lý tiếp. | Integration | Must | SYNC-FR-001–009 |
| **SYNC-BR-014** | Ghi nhận lịch sử và nhật ký đồng bộ | Ghi nhận trigger, kết quả chunk/pha và không lưu thông tin xác thực nhạy cảm. | Audit | Must | SYNC-FR-001–009 |
| **SYNC-BR-015** | Phân quyền sử dụng và quản trị SYNC | Quy định quyền cấu hình, giám sát và tra cứu theo vai trò/phạm vi tài khoản. | Security | Must | SYNC-FR-001–009 |
| **SYNC-BR-016** | Vòng đời và trạng thái job | Quy định trạng thái và điều kiện kết thúc job. | Process | Must | SYNC-FR-001–009 |
| **SYNC-BR-017** | Ghi nhận và phân loại lỗi đồng bộ | Ghi nhận mã lỗi, nhóm lỗi, nguyên nhân, thời điểm và số lần thử. | Process / Audit | Must | SYNC-FR-001–009 |

---

### 2.1. SYNC-BR-001 — Phân định trách nhiệm kiểm tra điều kiện đồng bộ

* **Phát biểu quy tắc (Statement):** Module nghiệp vụ (INVOIC, TBSS) kiểm tra điều kiện nghiệp vụ rồi mới gọi SYNC: quyền trên MST, khoảng ngày (không tương lai, từ ngày ≤ đến ngày, không trước ngày bắt đầu của luồng), luồng đang bật, phiên kết nối, hóa đơn thực sự thiếu chi tiết. Cấu hình luồng và ngày bắt đầu do TAXACC sở hữu; module nghiệp vụ đọc qua TAXACC. SYNC chỉ kiểm tra kỹ thuật (pipeline được hỗ trợ, tham số đúng cấu trúc), trùng lặp và khóa job; SYNC không kiểm tra lại điều kiện nghiệp vụ.

**Phạm vi áp dụng:** Module SYNC.

**Truy vết:** DOC-06 — các FR liên quan.
* **Hành động & Quy trình xử lý nghiệp vụ (Business Workflow):**
  1. SYNC thực hiện xử lý theo nội dung quy tắc nêu tại phần Phát biểu quy tắc.
  2. Việc phối hợp với module nghiệp vụ hoặc module sở hữu cấu hình được thực hiện theo ranh giới trách nhiệm đã nêu trong BRD-SYNC / FS-SYNC.
* **Xử lý ngoại lệ (Exception Handling):** DOC-04 hiện không quy định thêm nhánh ngoại lệ riêng ngoài nội dung của quy tắc; trường hợp lỗi được xử lý theo quy tắc ghi nhận, phân loại lỗi và thử lại tương ứng.
* **Căn cứ & Nguồn:** `BRD-SYNC.md`; `FS-SYNC.md`.

---

### 2.2. SYNC-BR-002 — Tiếp nhận và xử lý yêu cầu đồng bộ trùng hoặc khi luồng bận

* **Phát biểu quy tắc (Statement):** Yêu cầu cùng tài khoản + flow + khoảng ngày với job đang chạy hoặc đang chờ bị chặn, SYNC trả mã job hiện có. Giới hạn mỗi queue chỉ có một job chạy tại một thời điểm áp dụng ở bước thực thi, không áp dụng ở bước tiếp nhận; khóa phiên có thời hạn. Yêu cầu thủ công và tải bổ sung khi luồng đang có job khác được xếp hàng theo mức ưu tiên (SYNC-BR-007); tải bổ sung ưu tiên cao chỉ được xếp đầu hàng đợi, không chạy xen khi luồng đang có job khác. Yêu cầu tự động gặp luồng đang có job thì bỏ lượt; lượt sau chạy lại theo checkpoint. Khóa chunk theo tổ hợp tài khoản, luồng, pha, ngày bắt đầu, ngày kết thúc.

**Phạm vi áp dụng:** Module SYNC.

**Truy vết:** DOC-06 — các FR liên quan.
* **Hành động & Quy trình xử lý nghiệp vụ (Business Workflow):**
  1. SYNC thực hiện xử lý theo nội dung quy tắc nêu tại phần Phát biểu quy tắc.
  2. Việc phối hợp với module nghiệp vụ hoặc module sở hữu cấu hình được thực hiện theo ranh giới trách nhiệm đã nêu trong BRD-SYNC / FS-SYNC.
* **Xử lý ngoại lệ (Exception Handling):** DOC-04 hiện không quy định thêm nhánh ngoại lệ riêng ngoài nội dung của quy tắc; trường hợp lỗi được xử lý theo quy tắc ghi nhận, phân loại lỗi và thử lại tương ứng.
* **Căn cứ & Nguồn:** `BRD-SYNC.md`; `FS-SYNC.md`.

---

### 2.3. SYNC-BR-003 — Ghi nhận và cập nhật dữ liệu hóa đơn

* **Phát biểu quy tắc (Statement):** SYNC phải định danh và cập nhật hóa đơn theo bộ khóa thống nhất; chỉ ghi các trường thuộc phạm vi dữ liệu nguồn do SYNC quản lý; nhận diện và lưu liên kết hóa đơn khi có căn cứ từ dữ liệu nguồn; xác định và lưu ngày kê khai theo căn cứ/cấu hình nghiệp vụ được cung cấp. Khi đồng bộ lại, SYNC không tạo bản ghi hóa đơn trùng và không ghi đè dữ liệu do người dùng hoặc module khác quản lý.

* **Quy tắc con:**
  1. **Định danh và chống trùng hóa đơn:** Mỗi hóa đơn được xác định theo MST người bán, ký hiệu mẫu số, ký hiệu hóa đơn và số hóa đơn đã chuẩn hóa. Hóa đơn thiếu MST người bán hoặc số hóa đơn bị từ chối và ghi log lỗi.
  2. **Phạm vi dữ liệu được phép ghi:** SYNC được ghi dữ liệu nguồn của hóa đơn gồm header, chi tiết, trạng thái và tài nguyên nguồn như XML. SYNC không ghi đè nhãn, ghi chú, tệp đính kèm, PDF nhà cung cấp do người dùng cập nhật, `hide_status`, kết quả RISK hoặc dữ liệu quản lý tài khoản TAXACC.
  3. **Liên kết hóa đơn:** SYNC nhận diện thông tin hóa đơn liên quan có trong dữ liệu nguồn, chuẩn hóa định danh và lưu quan hệ. Không suy đoán quan hệ khi thiếu căn cứ. Nếu hóa đơn liên quan chưa tồn tại, lưu thông tin định danh/quan hệ lấy được để đối chiếu khi hóa đơn đó được đồng bộ.
  4. **Ngày kê khai:** SYNC xác định ngày kê khai theo căn cứ/cấu hình nghiệp vụ được cung cấp, chuẩn hóa và lưu cùng dữ liệu hóa đơn. Không ghi đè giá trị do người dùng hoặc module nghiệp vụ chủ động chỉnh sửa/xác nhận nếu hệ thống cho phép chỉnh sửa/xác nhận trường này.

**Phạm vi áp dụng:** Pipeline hóa đơn thuộc module SYNC.

**Truy vết:** DOC-06 — các FR liên quan.
* **Hành động & Quy trình xử lý nghiệp vụ (Business Workflow):**
  1. SYNC chuẩn hóa khóa định danh của hóa đơn trước khi ghi nhận.
  2. SYNC cập nhật các trường thuộc phạm vi quản lý theo dữ liệu nguồn.
  3. SYNC trích xuất và lưu thông tin liên kết, ngày kê khai khi có đủ căn cứ.
* **Xử lý ngoại lệ (Exception Handling):** Hóa đơn thiếu thành phần bắt buộc của khóa định danh bị từ chối và ghi nhận lỗi. Dữ liệu liên kết hoặc ngày kê khai không đủ căn cứ thì không tự suy đoán; các trường hợp này không làm mất dữ liệu hóa đơn nguồn hợp lệ.
* **Căn cứ & Nguồn:** `BRD-SYNC.md`; `FS-SYNC.md`.

---

### 2.4. SYNC-BR-004 — Phạm vi dữ liệu của pipeline hóa đơn

* **Phát biểu quy tắc (Statement):** Gồm tải danh sách/tiêu đề, tải chi tiết dòng hàng và tải XML.

**Phạm vi áp dụng:** Module SYNC.

**Truy vết:** DOC-06 — các FR liên quan.
* **Hành động & Quy trình xử lý nghiệp vụ (Business Workflow):**
  1. SYNC thực hiện xử lý theo nội dung quy tắc nêu tại phần Phát biểu quy tắc.
  2. Việc phối hợp với module nghiệp vụ hoặc module sở hữu cấu hình được thực hiện theo ranh giới trách nhiệm đã nêu trong BRD-SYNC / FS-SYNC.
* **Xử lý ngoại lệ (Exception Handling):** DOC-04 hiện không quy định thêm nhánh ngoại lệ riêng ngoài nội dung của quy tắc; trường hợp lỗi được xử lý theo quy tắc ghi nhận, phân loại lỗi và thử lại tương ứng.
* **Căn cứ & Nguồn:** `BRD-SYNC.md`; `FS-SYNC.md`.

---

### 2.5. SYNC-BR-005 — Quản lý tiến trình đồng bộ

* **Phát biểu quy tắc (Statement):** SYNC phải quản lý phạm vi và tiến trình đồng bộ theo từng phần dữ liệu. Khoảng ngày dài hơn 31 ngày được chia thành các chunk liên tiếp, mỗi chunk tối đa 31 ngày lịch; việc chia chunk không làm thay đổi khoảng ngày đã yêu cầu. Kết quả của từng chunk phải được ghi nhận độc lập ngay khi hoàn tất. Checkpoint của đồng bộ tự động được cập nhật theo chunk thành công liên tục cuối cùng, không nhảy qua khoảng lỗi. Đồng bộ thủ công không cập nhật `last_sync_date`. Các lần tự động tiếp theo sử dụng checkpoint tương ứng tài khoản, luồng và pha, có áp dụng cửa sổ quét lùi do Admin SYNC cấu hình theo đối tượng.

* **Quy tắc con:**
  1. **Phân đoạn khoảng thời gian:** Chia khoảng ngày thành các chunk liên tiếp, tối đa 31 ngày lịch mỗi chunk.
  2. **Ghi nhận kết quả:** Chunk hoàn tất phải được cập nhật ngay; lỗi một chunk không làm mất kết quả chunk khác và không được kết luận toàn job thành công chỉ vì có chunk thành công.
  3. **Checkpoint:** Lần tự động đầu tiên lấy từ ngày bắt đầu luồng do TAXACC cấu hình; các lần sau tiếp tục từ checkpoint của đúng tài khoản/luồng/pha. Chỉ tiến checkpoint qua các chunk thành công liên tục cuối cùng. Đồng bộ thủ công không cập nhật checkpoint.
  4. **Quét lùi:** Các lần tự động quét lùi theo số ngày được Admin SYNC cấu hình theo đối tượng để nhận diện dữ liệu cập nhật muộn, điều chỉnh, hủy hoặc thay thế.

**Phạm vi áp dụng:** Các pipeline đồng bộ có xử lý theo khoảng thời gian và checkpoint.

**Truy vết:** DOC-06 — các FR liên quan.
* **Hành động & Quy trình xử lý nghiệp vụ (Business Workflow):**
  1. SYNC xác định khoảng ngày cần xử lý và chia thành các chunk.
  2. SYNC ghi nhận kết quả từng chunk độc lập.
  3. Sau khi xử lý, SYNC cập nhật checkpoint theo nguyên tắc liên tục và áp dụng cửa sổ quét lùi ở lần tự động kế tiếp.
* **Xử lý ngoại lệ (Exception Handling):** Chunk lỗi không làm mất kết quả của chunk đã thành công. Checkpoint không được vượt qua chunk lỗi hoặc khoảng dữ liệu chưa hoàn tất.
* **Căn cứ & Nguồn:** `BRD-SYNC.md`; `FS-SYNC.md`.

---

### 2.6. SYNC-BR-006 — Quản lý hạn mức đồng bộ

* **Phát biểu quy tắc (Statement):** Hạn mức chỉ tính theo hóa đơn (không tính 04/SS), do SYNC kiểm tra và tính. Mỗi hóa đơn theo bộ khóa chỉ tính một lần. Hết hạn mức (`QUOTA_EXCEEDED`) thì dừng phần chưa tải, giữ phần đã tải, không tự thử lại; lượt kế tiếp tự tiếp tục sau khi có thêm hạn mức.

**Phạm vi áp dụng:** Module SYNC.

**Truy vết:** DOC-06 — các FR liên quan.
* **Hành động & Quy trình xử lý nghiệp vụ (Business Workflow):**
  1. SYNC thực hiện xử lý theo nội dung quy tắc nêu tại phần Phát biểu quy tắc.
  2. Việc phối hợp với module nghiệp vụ hoặc module sở hữu cấu hình được thực hiện theo ranh giới trách nhiệm đã nêu trong BRD-SYNC / FS-SYNC.
* **Xử lý ngoại lệ (Exception Handling):** Khi hết hạn mức (`QUOTA_EXCEEDED`), SYNC dừng phần dữ liệu chưa tải, giữ phần đã tải thành công và không tự động thử lại. Lượt đồng bộ tiếp theo tiếp tục khi có thêm hạn mức.
* **Căn cứ & Nguồn:** `BRD-SYNC.md`; `FS-SYNC.md`.

---

### 2.7. SYNC-BR-007 — Điều phối hàng đợi và ưu tiên job

* **Phát biểu quy tắc (Statement):** Thứ tự ưu tiên: (1) tải chi tiết theo nhu cầu người dùng; (2) đồng bộ thủ công; (3) đồng bộ tự động theo job; (4) quét lại bản ghi lỗi. Tải bổ sung được xếp đầu hàng đợi nhưng không chạy xen khi luồng đang có job khác. SYNC chia lượt giữa các tài khoản.

**Phạm vi áp dụng:** Module SYNC.

**Truy vết:** DOC-06 — các FR liên quan.
* **Hành động & Quy trình xử lý nghiệp vụ (Business Workflow):**
  1. SYNC thực hiện xử lý theo nội dung quy tắc nêu tại phần Phát biểu quy tắc.
  2. Việc phối hợp với module nghiệp vụ hoặc module sở hữu cấu hình được thực hiện theo ranh giới trách nhiệm đã nêu trong BRD-SYNC / FS-SYNC.
* **Xử lý ngoại lệ (Exception Handling):** DOC-04 hiện không quy định thêm nhánh ngoại lệ riêng ngoài nội dung của quy tắc; trường hợp lỗi được xử lý theo quy tắc ghi nhận, phân loại lỗi và thử lại tương ứng.
* **Căn cứ & Nguồn:** `BRD-SYNC.md`; `FS-SYNC.md`.

---

### 2.8. SYNC-BR-008 — Cấu hình và thực thi lịch đồng bộ tự động

* **Phát biểu quy tắc (Statement):** Admin SYNC cấu hình đồng bộ tự động riêng cho từng đối tượng (hóa đơn, 04/SS,...); tài khoản CQT không có lịch riêng. Job chỉ lấy tài khoản còn phiên hợp lệ và có luồng đang bật theo cấu hình TAXACC, kể cả tài khoản đang ẩn. Tắt bật đồng bộ tự động của một đối tượng thì Scheduler không tạo job cho đối tượng đó.

**Phạm vi áp dụng:** Module SYNC.

**Truy vết:** DOC-06 — các FR liên quan.
* **Hành động & Quy trình xử lý nghiệp vụ (Business Workflow):**
  1. SYNC thực hiện xử lý theo nội dung quy tắc nêu tại phần Phát biểu quy tắc.
  2. Việc phối hợp với module nghiệp vụ hoặc module sở hữu cấu hình được thực hiện theo ranh giới trách nhiệm đã nêu trong BRD-SYNC / FS-SYNC.
* **Xử lý ngoại lệ (Exception Handling):** DOC-04 hiện không quy định thêm nhánh ngoại lệ riêng ngoài nội dung của quy tắc; trường hợp lỗi được xử lý theo quy tắc ghi nhận, phân loại lỗi và thử lại tương ứng.
* **Căn cứ & Nguồn:** `BRD-SYNC.md`; `FS-SYNC.md`.

---

### 2.9. SYNC-BR-009 — Chạy bù khi thay đổi cấu hình đồng bộ

* **Phát biểu quy tắc (Statement):** Khi TAXACC xác nhận cấu hình đồng bộ thay đổi (bật đồng bộ, lùi ngày bắt đầu về trước mốc đã xử lý), SYNC tạo job bù theo phạm vi và điều kiện được xác định. TAXACC sở hữu cấu hình; SYNC không tự thay đổi cấu hình.

**Phạm vi áp dụng:** Module SYNC.

**Truy vết:** DOC-06 — các FR liên quan.
* **Hành động & Quy trình xử lý nghiệp vụ (Business Workflow):**
  1. SYNC thực hiện xử lý theo nội dung quy tắc nêu tại phần Phát biểu quy tắc.
  2. Việc phối hợp với module nghiệp vụ hoặc module sở hữu cấu hình được thực hiện theo ranh giới trách nhiệm đã nêu trong BRD-SYNC / FS-SYNC.
* **Xử lý ngoại lệ (Exception Handling):** DOC-04 hiện không quy định thêm nhánh ngoại lệ riêng ngoài nội dung của quy tắc; trường hợp lỗi được xử lý theo quy tắc ghi nhận, phân loại lỗi và thử lại tương ứng.
* **Căn cứ & Nguồn:** `BRD-SYNC.md`; `FS-SYNC.md`.

---

### 2.10. SYNC-BR-010 — Đồng bộ dữ liệu thông báo 04/SS

* **Phát biểu quy tắc (Statement):** Đồng bộ tự động sau khi job hóa đơn hoàn tất hoặc hoàn tất một phần; đồng bộ thủ công theo người yêu cầu qua TBSS. SYNC lưu toàn bộ thông báo (XML gốc, MST gửi, danh sách hóa đơn, trạng thái CQT), không thực hiện liên kết hóa đơn dựa trên khóa (MST bán, Mẫu số HĐ,Ký hiệu HĐ, Số HĐ). Đồng bộ lại không tạo thông báo trùng dựa trên khóa (MST + Mã thông báo); cập nhật trạng thái CQT nếu thay đổi.

**Phạm vi áp dụng:** Module SYNC.

**Truy vết:** DOC-06 — các FR liên quan.
* **Hành động & Quy trình xử lý nghiệp vụ (Business Workflow):**
  1. SYNC thực hiện xử lý theo nội dung quy tắc nêu tại phần Phát biểu quy tắc.
  2. Việc phối hợp với module nghiệp vụ hoặc module sở hữu cấu hình được thực hiện theo ranh giới trách nhiệm đã nêu trong BRD-SYNC / FS-SYNC.
* **Xử lý ngoại lệ (Exception Handling):** DOC-04 hiện không quy định thêm nhánh ngoại lệ riêng ngoài nội dung của quy tắc; trường hợp lỗi được xử lý theo quy tắc ghi nhận, phân loại lỗi và thử lại tương ứng.
* **Căn cứ & Nguồn:** `BRD-SYNC.md`; `FS-SYNC.md`.

---

### 2.11. SYNC-BR-011 — Sử dụng phiên kết nối CQT

* **Phát biểu quy tắc (Statement):** SYNC lấy phiên hợp lệ từ TAXACC qua API, không nhận thông tin xác thực thô. Phiên hết hạn trong lúc chạy thì job chuyển sang chờ phiên; chỉ tiếp tục khi có phiên hợp lệ. Xác thực, tự đăng nhập, chính sách thử lại đăng nhập thuộc TAXACC. INVOIC chỉ hiển thị hướng dẫn dựa trên trạng thái job, không tự xử lý phiên.

**Phạm vi áp dụng:** Module SYNC.

**Truy vết:** DOC-06 — các FR liên quan.
* **Hành động & Quy trình xử lý nghiệp vụ (Business Workflow):**
  1. SYNC thực hiện xử lý theo nội dung quy tắc nêu tại phần Phát biểu quy tắc.
  2. Việc phối hợp với module nghiệp vụ hoặc module sở hữu cấu hình được thực hiện theo ranh giới trách nhiệm đã nêu trong BRD-SYNC / FS-SYNC.
* **Xử lý ngoại lệ (Exception Handling):** DOC-04 hiện không quy định thêm nhánh ngoại lệ riêng ngoài nội dung của quy tắc; trường hợp lỗi được xử lý theo quy tắc ghi nhận, phân loại lỗi và thử lại tương ứng.
* **Căn cứ & Nguồn:** `BRD-SYNC.md`; `FS-SYNC.md`.

---

### 2.12. SYNC-BR-012 — Chính sách thử lại theo nhóm lỗi

* **Phát biểu quy tắc (Statement):** Áp dụng bảng chính sách tại mục 8.2. `LIMIT` (CQT giới hạn truy cập) được phân biệt với `QUOTA_EXCEEDED`.

**Phạm vi áp dụng:** Module SYNC.

**Truy vết:** DOC-06 — các FR liên quan.
* **Hành động & Quy trình xử lý nghiệp vụ (Business Workflow):**
  1. SYNC thực hiện xử lý theo nội dung quy tắc nêu tại phần Phát biểu quy tắc.
  2. Việc phối hợp với module nghiệp vụ hoặc module sở hữu cấu hình được thực hiện theo ranh giới trách nhiệm đã nêu trong BRD-SYNC / FS-SYNC.
* **Xử lý ngoại lệ (Exception Handling):** DOC-04 hiện không quy định thêm nhánh ngoại lệ riêng ngoài nội dung của quy tắc; trường hợp lỗi được xử lý theo quy tắc ghi nhận, phân loại lỗi và thử lại tương ứng.
* **Căn cứ & Nguồn:** `BRD-SYNC.md`; `FS-SYNC.md`.

---

### 2.13. SYNC-BR-013 — Phát sự kiện sau khi ghi nhận dữ liệu thành công

* **Phát biểu quy tắc (Statement):** Chỉ phát sau khi dữ liệu commit thành công. Event mang định danh và metadata cần thiết, không nhất thiết mang toàn bộ payload; module nhận tự quyết định đọc lại dữ liệu và tự tổ chức xử lý (RISK tự quyết kiểm tra ngay hoặc theo lịch riêng).

**Phạm vi áp dụng:** Module SYNC.

**Truy vết:** DOC-06 — các FR liên quan.
* **Hành động & Quy trình xử lý nghiệp vụ (Business Workflow):**
  1. SYNC thực hiện xử lý theo nội dung quy tắc nêu tại phần Phát biểu quy tắc.
  2. Việc phối hợp với module nghiệp vụ hoặc module sở hữu cấu hình được thực hiện theo ranh giới trách nhiệm đã nêu trong BRD-SYNC / FS-SYNC.
* **Xử lý ngoại lệ (Exception Handling):** DOC-04 hiện không quy định thêm nhánh ngoại lệ riêng ngoài nội dung của quy tắc; trường hợp lỗi được xử lý theo quy tắc ghi nhận, phân loại lỗi và thử lại tương ứng.
* **Căn cứ & Nguồn:** `BRD-SYNC.md`; `FS-SYNC.md`.

---

### 2.14. SYNC-BR-014 — Ghi nhận lịch sử và nhật ký đồng bộ

* **Phát biểu quy tắc (Statement):** Mỗi yêu cầu là một trigger; kết quả ghi ở cấp chunk và pha. Ghi phương thức tự động hoặc thủ công. Không ghi mật khẩu hoặc token vào log.

**Phạm vi áp dụng:** Module SYNC.

**Truy vết:** DOC-06 — các FR liên quan.
* **Hành động & Quy trình xử lý nghiệp vụ (Business Workflow):**
  1. SYNC thực hiện xử lý theo nội dung quy tắc nêu tại phần Phát biểu quy tắc.
  2. Việc phối hợp với module nghiệp vụ hoặc module sở hữu cấu hình được thực hiện theo ranh giới trách nhiệm đã nêu trong BRD-SYNC / FS-SYNC.
* **Xử lý ngoại lệ (Exception Handling):** DOC-04 hiện không quy định thêm nhánh ngoại lệ riêng ngoài nội dung của quy tắc; trường hợp lỗi được xử lý theo quy tắc ghi nhận, phân loại lỗi và thử lại tương ứng.
* **Căn cứ & Nguồn:** `BRD-SYNC.md`; `FS-SYNC.md`.

---

### 2.15. SYNC-BR-015 — Phân quyền sử dụng và quản trị SYNC

* **Phát biểu quy tắc (Statement):** Admin SYNC, Agent, kế toán viên đều xem trạng thái, lịch sử, tạo job (qua module nghiệp vụ). Cấu hình đồng bộ theo đối tượng và giám sát toàn hệ thống chỉ Admin SYNC. Ma trận tại mục 8.1.

**Phạm vi áp dụng:** Module SYNC.

**Truy vết:** DOC-06 — các FR liên quan.
* **Hành động & Quy trình xử lý nghiệp vụ (Business Workflow):**
  1. SYNC thực hiện xử lý theo nội dung quy tắc nêu tại phần Phát biểu quy tắc.
  2. Việc phối hợp với module nghiệp vụ hoặc module sở hữu cấu hình được thực hiện theo ranh giới trách nhiệm đã nêu trong BRD-SYNC / FS-SYNC.
* **Xử lý ngoại lệ (Exception Handling):** DOC-04 hiện không quy định thêm nhánh ngoại lệ riêng ngoài nội dung của quy tắc; trường hợp lỗi được xử lý theo quy tắc ghi nhận, phân loại lỗi và thử lại tương ứng.
* **Căn cứ & Nguồn:** `BRD-SYNC.md`; `FS-SYNC.md`.

---

### 2.16. SYNC-BR-016 — Vòng đời và trạng thái job

* **Phát biểu quy tắc (Statement):** **Vòng đời job**. Mỗi job, chunk, pha có trạng thái: Đã tiếp nhận, Đang chạy, Chờ phiên, Chờ thử lại, Hoàn tất, Hoàn tất một phần, Thất bại. Không kết luận Hoàn tất khi còn chunk hoặc pha lỗi hoặc chưa xong. Job gián đoạn chạy tiếp được, không bỏ sót phần chưa xử lý.

**Phạm vi áp dụng:** Module SYNC.

**Truy vết:** DOC-06 — các FR liên quan.
* **Hành động & Quy trình xử lý nghiệp vụ (Business Workflow):**
  1. SYNC thực hiện xử lý theo nội dung quy tắc nêu tại phần Phát biểu quy tắc.
  2. Việc phối hợp với module nghiệp vụ hoặc module sở hữu cấu hình được thực hiện theo ranh giới trách nhiệm đã nêu trong BRD-SYNC / FS-SYNC.
* **Xử lý ngoại lệ (Exception Handling):** DOC-04 hiện không quy định thêm nhánh ngoại lệ riêng ngoài nội dung của quy tắc; trường hợp lỗi được xử lý theo quy tắc ghi nhận, phân loại lỗi và thử lại tương ứng.
* **Căn cứ & Nguồn:** `BRD-SYNC.md`; `FS-SYNC.md`.

---

### 2.17. SYNC-BR-017 — Ghi nhận và phân loại lỗi đồng bộ

* **Phát biểu quy tắc (Statement):** Lỗi được ghi theo chunk kèm mã lỗi, nhóm lỗi, nguyên nhân hiển thị được, thời điểm, số lần thử. Nhóm lỗi: tạm thời (kết nối, timeout, 5xx); CQT trả sai loại dữ liệu; phiên; giới hạn truy cập (LIMIT); hết hạn mức (QUOTA_EXCEEDED); nội bộ xử lý hoặc lưu; dữ liệu hóa đơn không hợp lệ (thiếu MST người bán hoặc số hóa đơn). Lỗi không phân loại được xếp vào lỗi nội bộ.

**Phạm vi áp dụng:** Module SYNC.

**Truy vết:** DOC-06 — các FR liên quan.
* **Hành động & Quy trình xử lý nghiệp vụ (Business Workflow):**
  1. SYNC thực hiện xử lý theo nội dung quy tắc nêu tại phần Phát biểu quy tắc.
  2. Việc phối hợp với module nghiệp vụ hoặc module sở hữu cấu hình được thực hiện theo ranh giới trách nhiệm đã nêu trong BRD-SYNC / FS-SYNC.
* **Xử lý ngoại lệ (Exception Handling):** DOC-04 hiện không quy định thêm nhánh ngoại lệ riêng ngoài nội dung của quy tắc; trường hợp lỗi được xử lý theo quy tắc ghi nhận, phân loại lỗi và thử lại tương ứng.
* **Căn cứ & Nguồn:** `BRD-SYNC.md`; `FS-SYNC.md`.

---


## 3. Tài liệu tham chiếu

- `BRD-SYNC.md` — Phạm vi, UC–FR và quy tắc nghiệp vụ.
- `FS-SYNC.md` — Đặc tả chức năng và chính sách xử lý.
