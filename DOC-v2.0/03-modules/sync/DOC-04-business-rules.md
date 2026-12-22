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

* **Statement:** Module nghiệp vụ và SYNC kiểm tra điều kiện đồng bộ theo đúng phạm vi trách nhiệm của từng module.

* **Condition:** Khi module nghiệp vụ yêu cầu SYNC thực hiện một tác vụ đồng bộ.


* **Action:**
  1. Module nghiệp vụ (INVOIC, TBSS) kiểm tra các điều kiện nghiệp vụ trước khi gọi SYNC, gồm quyền trên MST, khoảng ngày hợp lệ, trạng thái luồng, phiên kết nối và điều kiện phát sinh nhu cầu tải dữ liệu.
  2. Cấu hình luồng và ngày bắt đầu do TAXACC sở hữu; module nghiệp vụ đọc thông tin này thông qua TAXACC.
  3. SYNC chỉ kiểm tra các điều kiện thuộc phạm vi kỹ thuật như pipeline được hỗ trợ, cấu trúc tham số, yêu cầu trùng lặp và khóa job; không thực hiện lại việc kiểm tra điều kiện nghiệp vụ.
* **Exception:** Nếu pipeline/flow không được hỗ trợ, hoặc tham số bắt buộc bị thiếu/sai kiểu, SYNC từ chối yêu cầu và trả mã lỗi/nêu tham số lỗi. SYNC không từ chối thay module nghiệp vụ dựa trên các điều kiện nghiệp vụ thuộc trách nhiệm của module gọi.
* **Source:** `BRD-SYNC.md`; `FS-SYNC.md`.

---

### 2.2. SYNC-BR-002 — Tiếp nhận và xử lý yêu cầu đồng bộ trùng hoặc khi luồng bận

* **Statement:** SYNC kiểm soát yêu cầu đồng bộ trùng và xử lý theo trạng thái của luồng.

* **Condition:** Khi SYNC tiếp nhận yêu cầu có khả năng trùng với job hiện hữu hoặc khi luồng liên quan đang bận.


* **Action:**
  1. Yêu cầu có cùng tài khoản, flow và khoảng ngày với job đang chạy hoặc đang chờ bị chặn; SYNC trả về mã job hiện có.
  2. Giới hạn mỗi queue chỉ có một job chạy tại một thời điểm được áp dụng ở bước thực thi, không áp dụng ở bước tiếp nhận. Khóa phiên có thời hạn.
  3. Yêu cầu thủ công và tải bổ sung khi luồng đang có job khác được xếp hàng theo mức ưu tiên tại SYNC-BR-007. Tải bổ sung ưu tiên cao được xếp đầu hàng đợi nhưng không chạy xen khi luồng đang có job khác.
  4. Yêu cầu tự động gặp luồng đang có job thì bỏ lượt; lượt sau tiếp tục theo checkpoint.
  5. Khóa chunk được xác định theo tổ hợp tài khoản, luồng, pha, ngày bắt đầu và ngày kết thúc.
* **Exception:** Nếu yêu cầu trùng tài khoản + flow + khoảng ngày với job đang chạy hoặc đang chờ, SYNC không tạo job mới và trả mã job hiện có. Nếu luồng đang bận nhưng yêu cầu không trùng, yêu cầu thủ công/tải bổ sung vẫn được xếp hàng; riêng yêu cầu tự động bị bỏ lượt và ghi log, lượt sau tiếp tục theo checkpoint.
* **Source:** `BRD-SYNC.md`; `FS-SYNC.md`.

---

### 2.3. SYNC-BR-003 — Ghi nhận và cập nhật dữ liệu hóa đơn

* **Statement:** SYNC ghi nhận và cập nhật dữ liệu hóa đơn theo quy tắc nghiệp vụ thống nhất.

* **Condition:** Khi SYNC ghi nhận hoặc cập nhật dữ liệu hóa đơn từ nguồn CQT.

* **Quy tắc con:**
  1. **Định danh và chống trùng hóa đơn:** Mỗi hóa đơn được xác định theo MST người bán, ký hiệu mẫu số, ký hiệu hóa đơn và số hóa đơn đã chuẩn hóa. Hóa đơn thiếu MST người bán hoặc số hóa đơn bị từ chối và ghi log lỗi.
  2. **Phạm vi dữ liệu được phép ghi:** SYNC được ghi dữ liệu nguồn của hóa đơn gồm header, chi tiết, trạng thái và tài nguyên nguồn như XML. SYNC không ghi đè nhãn, ghi chú, tệp đính kèm, PDF nhà cung cấp do người dùng cập nhật, `hide_status`, kết quả RISK hoặc dữ liệu quản lý tài khoản TAXACC.
  3. **Liên kết hóa đơn:** SYNC nhận diện thông tin hóa đơn liên quan có trong dữ liệu nguồn, chuẩn hóa định danh và lưu quan hệ. Không suy đoán quan hệ khi thiếu căn cứ. Nếu hóa đơn liên quan chưa tồn tại, lưu thông tin định danh/quan hệ lấy được để đối chiếu khi hóa đơn đó được đồng bộ.
  4. **Ngày kê khai:** SYNC xác định ngày kê khai theo căn cứ/cấu hình nghiệp vụ được cung cấp, chuẩn hóa và lưu cùng dữ liệu hóa đơn. Không ghi đè giá trị do người dùng hoặc module nghiệp vụ chủ động chỉnh sửa/xác nhận nếu hệ thống cho phép chỉnh sửa/xác nhận trường này.


* **Action:**
  1. SYNC chuẩn hóa khóa định danh gồm MST người bán, ký hiệu mẫu số, ký hiệu hóa đơn và số hóa đơn trước khi ghi nhận; không tạo bản ghi trùng khi đồng bộ lại.
  2. SYNC chỉ ghi các trường dữ liệu nguồn thuộc phạm vi quản lý; không ghi đè dữ liệu do người dùng hoặc module khác quản lý.
  3. SYNC trích xuất và lưu liên kết hóa đơn khi dữ liệu nguồn có đủ căn cứ; không tự suy đoán quan hệ. Trường hợp hóa đơn liên quan chưa tồn tại, lưu thông tin định danh/quan hệ có được để đối chiếu khi hóa đơn đó được đồng bộ.
  4. SYNC xác định, chuẩn hóa và lưu ngày kê khai theo căn cứ/cấu hình nghiệp vụ được cung cấp; không ghi đè giá trị do người dùng hoặc module nghiệp vụ chủ động chỉnh sửa/xác nhận nếu hệ thống cho phép chỉnh sửa/xác nhận trường này.
* **Exception:** Nếu hóa đơn thiếu MST người bán hoặc số hóa đơn, SYNC từ chối riêng hóa đơn đó và ghi log lỗi, không dừng toàn bộ chunk. Nếu dữ liệu nguồn không đủ căn cứ xác định hóa đơn liên quan hoặc ngày kê khai, SYNC không tự suy đoán; vẫn tiếp tục ghi nhận các dữ liệu hóa đơn hợp lệ khác. Nếu hóa đơn liên quan chưa tồn tại, SYNC lưu thông tin định danh/quan hệ để đối chiếu sau.
* **Source:** `BRD-SYNC.md`; `FS-SYNC.md`.

---

### 2.4. SYNC-BR-004 — Phạm vi dữ liệu của pipeline hóa đơn

* **Statement:** Pipeline hóa đơn bao gồm các pha tải danh sách/tiêu đề, chi tiết dòng hàng và XML.

* **Condition:** Khi pipeline hóa đơn được thực thi.


* **Action:**
  1. SYNC thực hiện pha tải danh sách/tiêu đề hóa đơn.
  2. SYNC thực hiện pha tải chi tiết dòng hàng hóa/dịch vụ.
  3. SYNC thực hiện pha tải XML của hóa đơn.
* **Exception:** Nếu một pha tải dữ liệu phát sinh lỗi, SYNC ghi nhận lỗi ở chunk/pha tương ứng và xử lý theo chính sách lỗi, thử lại tại SYNC-BR-012 và SYNC-BR-017; không được coi các pha chưa hoàn tất là đã thành công.
* **Source:** `BRD-SYNC.md`; `FS-SYNC.md`.

---

### 2.5. SYNC-BR-005 — Quản lý tiến trình đồng bộ

* **Statement:** SYNC quản lý tiến trình đồng bộ theo chunk, kết quả xử lý và checkpoint.

* **Condition:** Khi yêu cầu đồng bộ có phạm vi thời gian và tiến trình được xử lý theo chunk/checkpoint.

* **Quy tắc con:**
  1. **Phân đoạn khoảng thời gian:** Chia khoảng ngày thành các chunk liên tiếp, tối đa 31 ngày lịch mỗi chunk.
  2. **Ghi nhận kết quả:** Chunk hoàn tất phải được cập nhật ngay; lỗi một chunk không làm mất kết quả chunk khác và không được kết luận toàn job thành công chỉ vì có chunk thành công.
  3. **Checkpoint:** Lần tự động đầu tiên lấy từ ngày bắt đầu luồng do TAXACC cấu hình; các lần sau tiếp tục từ checkpoint của đúng tài khoản/luồng/pha. Chỉ tiến checkpoint qua các chunk thành công liên tục cuối cùng. Đồng bộ thủ công không cập nhật checkpoint.
  4. **Quét lùi:** Các lần tự động quét lùi theo số ngày được Admin SYNC cấu hình theo đối tượng để nhận diện dữ liệu cập nhật muộn, điều chỉnh, hủy hoặc thay thế.


* **Action:**
  1. SYNC chia khoảng ngày thành các chunk liên tiếp, mỗi chunk tối đa 31 ngày lịch; việc chia chunk không làm thay đổi khoảng ngày đã yêu cầu.
  2. Kết quả từng chunk được ghi nhận độc lập ngay khi hoàn tất. Lỗi ở một chunk không làm mất kết quả của chunk khác.
  3. Checkpoint đồng bộ tự động được cập nhật theo chunk thành công liên tục cuối cùng, không vượt qua khoảng lỗi. Đồng bộ thủ công không cập nhật last_sync_date.
  4. Lần tự động đầu tiên lấy mốc từ ngày bắt đầu luồng do TAXACC cấu hình; các lần sau tiếp tục theo checkpoint tương ứng tài khoản, luồng và pha.
  5. Các lần tự động áp dụng cửa sổ quét lùi do Admin SYNC cấu hình theo đối tượng để nhận diện dữ liệu cập nhật muộn, điều chỉnh, hủy hoặc thay thế.
* **Exception:** Nếu một chunk lỗi, SYNC ghi nhận lỗi chunk và tiếp tục xử lý các chunk khác theo khả năng thực thi; kết quả chunk đã hoàn tất vẫn được giữ. Checkpoint không vượt qua chunk lỗi hoặc khoảng dữ liệu chưa hoàn tất. Nếu job bị gián đoạn, phần chưa xử lý được tiếp tục theo tiến trình đã lưu.
* **Source:** `BRD-SYNC.md`; `FS-SYNC.md`.

---

### 2.6. SYNC-BR-006 — Quản lý hạn mức đồng bộ

* **Statement:** SYNC kiểm tra và tính hạn mức đồng bộ theo hóa đơn.

* **Condition:** Khi SYNC kiểm tra và ghi nhận mức sử dụng hạn mức trong quá trình đồng bộ hóa đơn.


* **Action:**
  1. Hạn mức chỉ tính theo hóa đơn, không tính thông báo 04/SS.
  2. Mỗi hóa đơn theo bộ khóa định danh chỉ được tính một lần.
  3. Khi hết hạn mức (QUOTA_EXCEEDED), SYNC dừng phần dữ liệu chưa tải và giữ phần đã tải thành công.
  4. SYNC không tự động thử lại phần bị dừng do hết hạn mức; lượt đồng bộ tiếp theo tiếp tục khi có thêm hạn mức.
* **Exception:** Khi CQT trả QUOTA_EXCEEDED, SYNC dừng phần dữ liệu chưa tải, giữ dữ liệu đã tải thành công và không tự động thử lại. Phần còn lại chỉ được tiếp tục ở lượt đồng bộ sau khi có thêm hạn mức.
* **Source:** `BRD-SYNC.md`; `FS-SYNC.md`.

---

### 2.7. SYNC-BR-007 — Điều phối hàng đợi và ưu tiên job

* **Statement:** SYNC điều phối thứ tự thực thi job và phân bổ lượt xử lý.

* **Condition:** Khi có nhiều job cùng chờ thực thi hoặc nhiều tài khoản cần được xử lý.


* **Action:**
  1. Thứ tự ưu tiên job: (i) tải chi tiết theo nhu cầu người dùng; (ii) đồng bộ thủ công; (iii) đồng bộ tự động theo job; (iv) quét lại bản ghi lỗi.
  2. Tải bổ sung được xếp đầu hàng đợi nhưng không chạy xen khi luồng đang có job khác.
  3. SYNC chia lượt xử lý giữa các tài khoản.
* **Exception:** Nếu luồng đang có job chạy, job khác không được chạy đồng thời trên cùng luồng mà phải chờ theo hàng đợi. Riêng yêu cầu tự động đến khi luồng đang có job chạy hoặc đang chờ thì bị bỏ lượt theo SYNC-BR-002; yêu cầu thủ công và tải bổ sung không bị loại chỉ vì luồng đang bận.
* **Source:** `BRD-SYNC.md`; `FS-SYNC.md`.

---

### 2.8. SYNC-BR-008 — Cấu hình và thực thi lịch đồng bộ tự động

* **Statement:** SYNC quản lý cấu hình và việc tạo job đồng bộ tự động theo đối tượng.

* **Condition:** Khi Scheduler đánh giá lịch tự động và lựa chọn tài khoản/luồng để tạo job.


* **Action:**
  1. Admin SYNC cấu hình đồng bộ tự động riêng cho từng đối tượng dữ liệu (hóa đơn, 04/SS,...); tài khoản CQT không có lịch riêng.
  2. Scheduler chỉ tạo job cho tài khoản còn phiên hợp lệ và có luồng đang bật theo cấu hình TAXACC, kể cả tài khoản đang ẩn.
  3. Khi đồng bộ tự động của một đối tượng bị tắt, Scheduler không tạo job tự động cho đối tượng đó.
* **Exception:** Nếu tài khoản không có phiên hợp lệ hoặc luồng không được bật theo cấu hình TAXACC, Scheduler không tạo job cho tài khoản/luồng đó trong lượt chạy. Nếu cấu hình đồng bộ tự động của đối tượng bị tắt, Scheduler không tạo job tự động cho đối tượng đó.
* **Source:** `BRD-SYNC.md`; `FS-SYNC.md`.

---

### 2.9. SYNC-BR-009 — Chạy bù khi thay đổi cấu hình đồng bộ

* **Statement:** SYNC tạo job bù khi thay đổi cấu hình làm phát sinh dữ liệu cần đồng bộ.

* **Condition:** Khi TAXACC thông báo thay đổi cấu hình có thể làm phát sinh khoảng dữ liệu chưa được đồng bộ.


* **Action:**
  1. Khi TAXACC xác nhận thay đổi cấu hình đồng bộ, SYNC xác định phạm vi dữ liệu cần bù theo thay đổi được thông báo.
  2. Các trường hợp thay đổi được nêu gồm bật đồng bộ hoặc lùi ngày bắt đầu về trước mốc đã xử lý.
  3. SYNC tạo job bù theo phạm vi và điều kiện đã xác định; không tự thay đổi cấu hình do TAXACC sở hữu.
* **Exception:** Nếu TAXACC không xác nhận thay đổi cấu hình thuộc trường hợp cần bù, SYNC không tự tạo job bù và không tự thay đổi cấu hình. Khi thay đổi được xác nhận nhưng không phát sinh khoảng dữ liệu cần đồng bộ bù, không tạo job bù.
* **Source:** `BRD-SYNC.md`; `FS-SYNC.md`.

---

### 2.10. SYNC-BR-010 — Đồng bộ dữ liệu thông báo 04/SS

* **Statement:** SYNC đồng bộ và lưu trữ dữ liệu thông báo 04/SS theo quy tắc chống trùng.

* **Condition:** Khi có yêu cầu đồng bộ thông báo 04/SS thủ công hoặc tự động.


* **Action:**
  1. Đồng bộ tự động 04/SS được thực hiện sau khi job hóa đơn hoàn tất hoặc hoàn tất một phần; đồng bộ thủ công được thực hiện theo yêu cầu qua TBSS.
  2. SYNC lưu dữ liệu thông báo gồm XML gốc, MST gửi, danh sách hóa đơn và trạng thái CQT.
  3. SYNC không thực hiện liên kết hóa đơn dựa trên khóa MST bán, mẫu số hóa đơn, ký hiệu hóa đơn và số hóa đơn.
  4. Khi đồng bộ lại, SYNC chống trùng thông báo theo khóa MST + mã thông báo và cập nhật trạng thái CQT nếu có thay đổi.
* **Exception:** Nếu job hóa đơn thất bại hoàn toàn, điều kiện kích hoạt tự động 04/SS sau job hóa đơn không được đáp ứng nên SYNC không tạo job 04/SS tự động. Nếu thông báo đã tồn tại theo khóa MST + mã thông báo, SYNC không tạo bản ghi trùng mà cập nhật trạng thái CQT khi có thay đổi.
* **Source:** `BRD-SYNC.md`; `FS-SYNC.md`.

---

### 2.11. SYNC-BR-011 — Sử dụng phiên kết nối CQT

* **Statement:** SYNC sử dụng phiên kết nối CQT do TAXACC quản lý.

* **Condition:** Khi job cần truy cập CQT thông qua phiên kết nối do TAXACC quản lý.


* **Action:**
  1. SYNC lấy phiên hợp lệ từ TAXACC thông qua API; không tiếp nhận thông tin xác thực thô.
  2. Nếu phiên hết hạn trong khi job đang chạy, job chuyển sang trạng thái chờ phiên và chỉ tiếp tục khi có phiên hợp lệ.
  3. Việc xác thực, tự đăng nhập và chính sách thử lại đăng nhập thuộc trách nhiệm TAXACC.
  4. INVOIC chỉ hiển thị hướng dẫn dựa trên trạng thái job, không tự xử lý phiên kết nối.
* **Exception:** Nếu phiên CQT hết hạn trong khi job đang chạy, job chuyển sang Chờ phiên và tạm dừng truy cập CQT; chỉ tiếp tục khi TAXACC cung cấp phiên hợp lệ. SYNC không tự đăng nhập hoặc tự xử lý thông tin xác thực. Việc xác thực và đăng nhập lại thuộc TAXACC.
* **Source:** `BRD-SYNC.md`; `FS-SYNC.md`.

---

### 2.12. SYNC-BR-012 — Chính sách thử lại theo nhóm lỗi

* **Statement:** SYNC áp dụng chính sách thử lại theo nhóm lỗi.

* **Condition:** Khi một chunk hoặc pha đồng bộ phát sinh lỗi thuộc nhóm có chính sách retry.


* **Action:**
  1. SYNC phân loại lỗi và áp dụng chính sách thử lại tương ứng theo bảng tại mục 8.2.
  2. Lỗi LIMIT (CQT giới hạn truy cập) được xử lý phân biệt với QUOTA_EXCEEDED (hết hạn mức đồng bộ); không áp dụng cùng một chính sách cho hai nhóm lỗi này.
* **Exception:** Với lỗi LIMIT, SYNC chờ theo thời gian CQT trả về rồi mới thực hiện lại theo chính sách. Với lỗi QUOTA_EXCEEDED, SYNC không tự động thử lại. Với lỗi nội bộ xử lý/lưu dữ liệu, SYNC không tự động thử lại mà ghi log và cho phép thử lại thủ công nếu đủ điều kiện. Các lỗi phiên chỉ được thử lại sau khi có phiên hợp lệ.
* **Source:** `BRD-SYNC.md`; `FS-SYNC.md`.

---

### 2.13. SYNC-BR-013 — Phát sự kiện sau khi ghi nhận dữ liệu thành công

* **Statement:** SYNC chỉ phát sự kiện sau khi dữ liệu được ghi nhận thành công.

* **Condition:** Khi dữ liệu đồng bộ đã được ghi nhận thành công và cần thông báo cho module liên quan.


* **Action:**
  1. SYNC chỉ phát event sau khi dữ liệu đã commit thành công.
  2. Event mang định danh và metadata cần thiết, không bắt buộc chứa toàn bộ payload.
  3. Module nhận tự quyết định việc đọc lại dữ liệu và tổ chức xử lý tiếp; RISK tự quyết định kiểm tra ngay hay theo lịch riêng.
* **Exception:** Nếu dữ liệu chưa commit thành công, SYNC không phát event. Event chỉ được phát sau commit; module nhận tự quyết định việc đọc lại dữ liệu và xử lý tiếp, do đó SYNC không thay module nhận thực hiện nghiệp vụ phía sau.
* **Source:** `BRD-SYNC.md`; `FS-SYNC.md`.

---

### 2.14. SYNC-BR-014 — Ghi nhận lịch sử và nhật ký đồng bộ

* **Statement:** SYNC ghi nhận lịch sử và nhật ký của quá trình đồng bộ.

* **Condition:** Khi SYNC tiếp nhận, thực thi hoặc kết thúc một yêu cầu đồng bộ.


* **Action:**
  1. Mỗi yêu cầu đồng bộ được ghi nhận như một trigger.
  2. Kết quả xử lý được ghi nhận ở cấp chunk và pha; phương thức kích hoạt được ghi nhận là tự động hoặc thủ công.
  3. Nhật ký không lưu mật khẩu hoặc token.
* **Exception:** Nếu log có chứa hoặc có nguy cơ chứa thông tin xác thực, SYNC không ghi mật khẩu hoặc token vào nhật ký. Lỗi xử lý nghiệp vụ vẫn phải được ghi nhận theo mã lỗi, nhóm lỗi, nguyên nhân hiển thị được, thời điểm và số lần thử tại SYNC-BR-017.
* **Source:** `BRD-SYNC.md`; `FS-SYNC.md`.

---

### 2.15. SYNC-BR-015 — Phân quyền sử dụng và quản trị SYNC

* **Statement:** SYNC kiểm soát quyền sử dụng, cấu hình và giám sát theo vai trò.

* **Condition:** Khi người dùng hoặc thành phần hệ thống truy cập chức năng quản trị, giám sát hoặc tra cứu SYNC.


* **Action:**
  1. Admin SYNC, Agent và kế toán viên được xem trạng thái, lịch sử và tạo job thông qua module nghiệp vụ.
  2. Chỉ Admin SYNC được cấu hình đồng bộ theo đối tượng và giám sát toàn hệ thống.
  3. Việc phân quyền thực hiện theo ma trận tại mục 8.1.
* **Exception:** Nếu người dùng không có vai trò hoặc phạm vi quyền tương ứng, không cho phép thực hiện chức năng quản trị/cấu hình/giám sát ngoài quyền được cấp. Agent và kế toán viên không được sử dụng chức năng cấu hình đồng bộ theo đối tượng hoặc giám sát toàn hệ thống dành riêng cho Admin SYNC.
* **Source:** `BRD-SYNC.md`; `FS-SYNC.md`.

---

### 2.16. SYNC-BR-016 — Vòng đời và trạng thái job

* **Statement:** SYNC quản lý vòng đời và trạng thái của job, chunk và pha đồng bộ.

* **Condition:** Khi job, chunk hoặc pha đồng bộ được tiếp nhận, thực thi, tạm dừng hoặc kết thúc.


* **Action:**
  1. Job, chunk và pha có các trạng thái: Đã tiếp nhận, Đang chạy, Chờ phiên, Chờ thử lại, Hoàn tất, Hoàn tất một phần và Thất bại.
  2. Không kết luận job Hoàn tất khi còn chunk hoặc pha lỗi hoặc chưa xử lý xong.
  3. Job bị gián đoạn có thể tiếp tục chạy; phần dữ liệu chưa xử lý không bị bỏ sót.
* **Exception:** Nếu còn chunk hoặc pha lỗi/chưa hoàn tất, job không được chuyển sang Hoàn tất mà phải phản ánh trạng thái Hoàn tất một phần, Chờ thử lại, Chờ phiên hoặc Thất bại theo kết quả thực tế. Job bị gián đoạn không được đánh dấu hoàn tất khi còn dữ liệu chưa xử lý.
* **Source:** `BRD-SYNC.md`; `FS-SYNC.md`.

---

### 2.17. SYNC-BR-017 — Ghi nhận và phân loại lỗi đồng bộ

* **Statement:** SYNC ghi nhận và phân loại lỗi phát sinh trong quá trình đồng bộ.

* **Condition:** Khi quá trình đồng bộ phát sinh lỗi ở bất kỳ chunk hoặc pha xử lý nào.


* **Action:**
  1. Lỗi được ghi nhận theo chunk, gồm mã lỗi, nhóm lỗi, nguyên nhân hiển thị được, thời điểm và số lần thử.
  2. Các nhóm lỗi gồm: lỗi tạm thời (kết nối, timeout, 5xx); CQT trả sai loại dữ liệu; lỗi phiên; giới hạn truy cập (LIMIT); hết hạn mức (QUOTA_EXCEEDED); lỗi xử lý hoặc lưu dữ liệu nội bộ; dữ liệu hóa đơn không hợp lệ (thiếu MST người bán hoặc số hóa đơn).
  3. Lỗi không phân loại được được xếp vào nhóm lỗi nội bộ.
* **Exception:** Nếu lỗi không khớp nhóm lỗi đã định nghĩa, SYNC xếp lỗi vào nhóm lỗi nội bộ. Lỗi LIMIT, QUOTA_EXCEEDED và lỗi phiên phải được phân loại riêng, không gộp thành lỗi tạm thời chung; chính sách xử lý tương ứng thực hiện theo SYNC-BR-012.
* **Source:** `BRD-SYNC.md`; `FS-SYNC.md`.

---


## 3. Tài liệu tham chiếu

- `BRD-SYNC.md` — Phạm vi, UC–FR và quy tắc nghiệp vụ.
- `FS-SYNC.md` — Đặc tả chức năng và chính sách xử lý.
