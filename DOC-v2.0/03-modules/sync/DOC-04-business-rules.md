# DOC-04 — Quy tắc Nghiệp vụ Phân hệ Đồng bộ Dữ liệu (SYNC)

| **Phiên bản** | **Ngày**   | **Tác giả** | **Trạng thái** |
| ------------- | ---------- | ----------- | -------------- |
| 0.1           | 2026-12-25 | BA          | Draft          |

> **Phân hệ:** `SYNC` — Đồng bộ dữ liệu từ cơ quan thuế  
> **Căn cứ tài liệu:** *mSMI - Tài liệu HDSD phần mềm quản lý rủi ro hóa đơn.docx*.  
> **Căn cứ pháp lý:** Luật Quản lý thuế số 108/2025/QH15; Nghị định số 254/2026/NĐ-CP; Thông tư số 91/2026/TT-BTC; Quyết định số 1233/QĐ-CT ngày 27/08/2026.

---

## 1. Danh mục Quy tắc Nghiệp vụ (Business Rules Register)

| **ID** | **Tên Quy tắc** | **Mô tả Tóm tắt Rule** | **Loại Rule** | **Mức ưu tiên** | **Trace (UC / FR)** |
|:---:|---|---|:---:|:---:|---|
| **SYNC-BR-001** | Phân định trách nhiệm kiểm tra điều kiện đồng bộ | Module nghiệp vụ kiểm tra điều kiện nghiệp vụ; SYNC kiểm tra điều kiện kỹ thuật và tiếp nhận job. | Validation | Must | SYNC-UC-001, SYNC-UC-006<br>SYNC-FR-001, SYNC-FR-002, SYNC-FR-011, SYNC-FR-012, SYNC-FR-013 |
| **SYNC-BR-002** | Kiểm soát và điều phối job đồng bộ | Kiểm soát yêu cầu trùng lặp, tiếp nhận, xếp hàng, ưu tiên và điều phối thực thi job. | Process / Validation | Must | SYNC-UC-001, SYNC-UC-002, SYNC-UC-004, SYNC-UC-006<br>SYNC-FR-001, SYNC-FR-002, SYNC-FR-004, SYNC-FR-005, SYNC-FR-008, SYNC-FR-009, SYNC-FR-011, SYNC-FR-012, SYNC-FR-013 |
| **SYNC-BR-003** | Ghi nhận và cập nhật dữ liệu hóa đơn | Định danh, chống trùng, giới hạn quyền ghi, lưu liên kết hóa đơn và ngày kê khai. | Data / Validation | Must | SYNC-UC-002<br>SYNC-FR-003, SYNC-FR-004, SYNC-FR-005 |
| **SYNC-BR-004** | Phạm vi dữ liệu của pipeline hóa đơn | Pipeline hóa đơn gồm tải danh sách/tiêu đề, chi tiết dòng hàng và XML. | Process | Must | SYNC-UC-002<br>SYNC-FR-003, SYNC-FR-004, SYNC-FR-005 |
| **SYNC-BR-005** | Quản lý tiến trình đồng bộ | Quản lý chunk, kết quả từng chunk, checkpoint và cửa sổ quét lùi. | Process / Data | Must | SYNC-UC-002, SYNC-UC-004<br>SYNC-FR-003, SYNC-FR-004, SYNC-FR-005, SYNC-FR-008, SYNC-FR-009 |
| **SYNC-BR-006** | Quản lý hạn mức đồng bộ | Hạn mức tính theo hóa đơn; quy định cách xử lý khi hết hạn mức. | Validation | Must | SYNC-UC-002<br>SYNC-FR-003, SYNC-FR-004, SYNC-FR-005 |
| **SYNC-BR-007** | Cấu hình và thực thi lịch đồng bộ tự động | Lịch cấu hình theo đối tượng và điều kiện lựa chọn tài khoản/luồng chạy. | Process | Must | SYNC-UC-004<br>SYNC-FR-007, SYNC-FR-008 |
| **SYNC-BR-008** | Chạy bù khi thay đổi cấu hình đồng bộ | Tạo job bù khi thay đổi cấu hình làm phát sinh khoảng dữ liệu cần đồng bộ. | Process | Must | SYNC-UC-004<br>SYNC-FR-009 |
| **SYNC-BR-009** | Đồng bộ dữ liệu thông báo 04/SS | Quy định kích hoạt, lưu trữ và chống trùng dữ liệu 04/SS. | Process / Data | Must | SYNC-UC-003<br>SYNC-FR-006 |
| **SYNC-BR-010** | Sử dụng phiên kết nối CQT | SYNC lấy phiên hợp lệ từ TAXACC và xử lý khi phiên hết hạn. | Integration / Validation | Must | SYNC-UC-002, SYNC-UC-003, SYNC-UC-006, SYNC-UC-004<br>SYNC-FR-003, SYNC-FR-004, SYNC-FR-005, SYNC-FR-006, SYNC-FR-012, SYNC-FR-013, SYNC-FR-008 |
| **SYNC-BR-011** | Chính sách thử lại theo nhóm lỗi | Quy định thử lại theo loại lỗi và phân biệt LIMIT với QUOTA_EXCEEDED. | Process | Must | SYNC-UC-002, SYNC-UC-003, SYNC-UC-006<br>SYNC-FR-003, SYNC-FR-004, SYNC-FR-005, SYNC-FR-006, SYNC-FR-012, SYNC-FR-013 |
| **SYNC-BR-012** | Phát sự kiện sau khi ghi nhận dữ liệu thành công | Chỉ phát event sau commit; event hóa đơn gửi RISK và TBSS; module nhận tự quyết định xử lý tiếp. | Integration | Must | SYNC-UC-002, SYNC-UC-003, SYNC-UC-006<br>SYNC-FR-003, SYNC-FR-004, SYNC-FR-005, SYNC-FR-006, SYNC-FR-012, SYNC-FR-013 |
| **SYNC-BR-013** | Ghi nhận lịch sử và nhật ký đồng bộ | Ghi nhận trigger, kết quả chunk/pha và không lưu thông tin xác thực nhạy cảm. | Audit | Must | SYNC-UC-001, SYNC-UC-002, SYNC-UC-003, SYNC-UC-006, SYNC-UC-004, SYNC-UC-005<br>SYNC-FR-001, SYNC-FR-002, SYNC-FR-003, SYNC-FR-004, SYNC-FR-005, SYNC-FR-006, SYNC-FR-007, SYNC-FR-008, SYNC-FR-009, SYNC-FR-010, SYNC-FR-011, SYNC-FR-012, SYNC-FR-013 |
| **SYNC-BR-014** | Phân quyền sử dụng và quản trị SYNC | Quy định quyền cấu hình, giám sát và tra cứu theo vai trò/phạm vi tài khoản. | Security | Must | SYNC-UC-004, SYNC-UC-005<br>SYNC-FR-007, SYNC-FR-010 |
| **SYNC-BR-015** | Vòng đời và trạng thái job | Quy định trạng thái và điều kiện kết thúc job. | Process | Must | SYNC-UC-001, SYNC-UC-002, SYNC-UC-003, SYNC-UC-006, SYNC-UC-004, SYNC-UC-005<br>SYNC-FR-001, SYNC-FR-002, SYNC-FR-003, SYNC-FR-004, SYNC-FR-005, SYNC-FR-006, SYNC-FR-008, SYNC-FR-009, SYNC-FR-010, SYNC-FR-011, SYNC-FR-012, SYNC-FR-013 |
| **SYNC-BR-016** | Ghi nhận và phân loại lỗi đồng bộ | Ghi nhận mã lỗi, nhóm lỗi, nguyên nhân, thời điểm và số lần thử. | Process / Audit | Must | SYNC-UC-001, SYNC-UC-002, SYNC-UC-003, SYNC-UC-006, SYNC-UC-004, SYNC-UC-005<br>SYNC-FR-001, SYNC-FR-002, SYNC-FR-003, SYNC-FR-004, SYNC-FR-005, SYNC-FR-006, SYNC-FR-008, SYNC-FR-009, SYNC-FR-010, SYNC-FR-011, SYNC-FR-012, SYNC-FR-013 |
| **SYNC-BR-017** | Phạm vi và xử lý pipeline đồng bộ chứng từ TNCN | Quy định phạm vi đồng bộ danh sách, chi tiết/XML và đồng bộ bổ sung theo đúng loại tác vụ, tập chứng từ và tài nguyên được yêu cầu. | Process / Integration / Data | Must | SYNC-UC-006<br>SYNC-FR-011, SYNC-FR-012, SYNC-FR-013 |

---

### 2.1. SYNC-BR-001 — Phân định trách nhiệm kiểm tra điều kiện đồng bộ

* **Statement:** Module nghiệp vụ và SYNC kiểm tra điều kiện đồng bộ theo đúng phạm vi trách nhiệm của từng module.

* **Condition:** Khi module nghiệp vụ yêu cầu SYNC thực hiện một tác vụ đồng bộ.

* **Action:**
  1. Module nghiệp vụ (INVOIC, TBSS, TNCN) kiểm tra các điều kiện nghiệp vụ trước khi gọi SYNC, gồm quyền trên MST, khoảng ngày hợp lệ, trạng thái luồng, phiên kết nối và điều kiện phát sinh nhu cầu tải dữ liệu.
  2. Cấu hình luồng và ngày bắt đầu do TAXACC sở hữu; module nghiệp vụ đọc thông tin này thông qua TAXACC.
  3. SYNC chỉ kiểm tra các điều kiện thuộc phạm vi kỹ thuật như pipeline được hỗ trợ, cấu trúc tham số, yêu cầu trùng lặp và khóa job; không thực hiện lại việc kiểm tra điều kiện nghiệp vụ.

* **Exception:** Nếu pipeline/flow không được hỗ trợ, hoặc tham số bắt buộc bị thiếu/sai kiểu, SYNC từ chối yêu cầu và trả mã lỗi/nêu tham số lỗi. SYNC không từ chối thay module nghiệp vụ dựa trên các điều kiện nghiệp vụ thuộc trách nhiệm của module gọi.


### 2.2. SYNC-BR-002 — Kiểm soát và điều phối job đồng bộ

* **Statement:** SYNC kiểm soát việc tiếp nhận, xếp hàng và điều phối thực thi job đồng bộ, bảo đảm xử lý đúng thứ tự ưu tiên và không thực thi đồng thời nhiều job trên cùng một luồng của một tài khoản.

* **Condition:** Khi SYNC tiếp nhận yêu cầu đồng bộ hoặc có job đang chờ đủ điều kiện được thực thi.

* **Action:**
  1. **Kiểm tra yêu cầu trùng lặp:**
     - SYNC kiểm tra job hiện hữu theo tổ hợp tài khoản, luồng đồng bộ và khoảng thời gian yêu cầu.
     - Nếu đã có job cùng tổ hợp đang chạy hoặc đang chờ, SYNC không tạo job mới và trả về mã job đã tồn tại.
     - Nếu không có job trùng lặp, SYNC tiếp nhận yêu cầu và tạo job theo quy định.

  2. **Tiếp nhận và xếp hàng job:**
     - Job thủ công và job tải chi tiết/tải bổ sung của các module nghiệp vụ sau khi được tiếp nhận sẽ được đưa vào hàng đợi để chờ thực thi nếu luồng tương ứng đang có job chạy hoặc đang chờ.
     - Job tự động được tiếp nhận và đưa vào hàng đợi khi luồng tương ứng chưa có job chạy hoặc đang chờ.
     - Job đã được tiếp nhận phải được duy trì trong hàng đợi cho đến khi đủ điều kiện thực thi hoặc được xử lý theo quy tắc ngoại lệ tương ứng.

  3. **Xác định thứ tự ưu tiên thực thi:** Khi lựa chọn job tiếp theo, SYNC áp dụng thứ tự ưu tiên từ cao xuống thấp:
     - (i) Tải chi tiết hoặc tải bổ sung theo nhu cầu người dùng, bao gồm yêu cầu từ TNCN.
     - (ii) Đồng bộ thủ công.
     - (iii) Đồng bộ tự động theo job.
     - (iv) Quét lại bản ghi lỗi.

  4. **Kiểm soát thực thi đồng thời theo luồng:**
     - Tại cùng một thời điểm, mỗi luồng của một tài khoản chỉ được thực thi một job.
     - Nếu luồng đang có job chạy, các job khác thuộc cùng luồng phải chờ; không thực thi đồng thời trên cùng luồng.
     - Job đang chờ không được chạy xen vào giữa các pha hoặc các chunk của job đang thực thi.
     - Khi job hiện tại kết thúc, SYNC xem xét job đủ điều kiện tiếp theo của luồng theo thứ tự ưu tiên.

  5. **Phân bổ lượt xử lý giữa các tài khoản:**
     - Khi nhiều tài khoản có job đủ điều kiện thực thi, SYNC phân bổ lượt xử lý giữa các tài khoản, tránh để hàng đợi của một tài khoản chiếm toàn bộ lượt xử lý.
     - Việc phân bổ lượt giữa các tài khoản không làm thay đổi thứ tự ưu tiên các nhóm job quy định tại khoản 3.

* **Exception:**
  - **Yêu cầu trùng lặp:** Nếu đã có job cùng tài khoản, luồng đồng bộ và khoảng thời gian yêu cầu đang chạy hoặc đang chờ, SYNC không tạo job mới và trả về mã job đã tồn tại.
  - **Yêu cầu tự động khi luồng đang bận:** Nếu luồng của tài khoản đã có job đang chạy hoặc đang chờ, SYNC bỏ lượt yêu cầu đồng bộ tự động phát sinh tại thời điểm đó; không tạo job chờ cho yêu cầu này. Lượt đồng bộ tự động tiếp theo được xử lý theo cơ chế kích hoạt và checkpoint tương ứng.
  - **Job thủ công hoặc tải chi tiết/tải bổ sung khi luồng đang bận:** Không bị bỏ lượt chỉ vì luồng đang có job chạy hoặc đang chờ; job được giữ trong hàng đợi để thực thi khi luồng đủ điều kiện.
  - **Thực thi đồng thời:** Job khác thuộc cùng luồng không được thực thi đồng thời với job đang chạy; phải chờ đến khi luồng đủ điều kiện tiếp nhận lượt thực thi tiếp theo.


### 2.3. SYNC-BR-003 — Ghi nhận và cập nhật dữ liệu hóa đơn

* **Statement:** SYNC ghi nhận và cập nhật dữ liệu hóa đơn theo quy tắc nghiệp vụ thống nhất.

* **Condition:** Khi SYNC ghi nhận hoặc cập nhật dữ liệu hóa đơn từ nguồn CQT.

* **Action:**
  1. **Định danh và chống trùng hóa đơn:** Mỗi hóa đơn được định danh bằng một bộ khóa gồm đúng 4 thành phần: (1) mã số thuế người bán (`nbmst`); (2) ký hiệu mẫu số (`khmshdon`); (3) ký hiệu hóa đơn (`khhdon`); và (4) số hóa đơn (`shdon`). SYNC chuẩn hóa các thành phần của bộ khóa trước khi đối chiếu và ghi nhận; hóa đơn thiếu mã số thuế người bán hoặc số hóa đơn bị từ chối và ghi log lỗi. Khi đồng bộ lại, SYNC cập nhật bản ghi theo bộ khóa này, không tạo bản ghi hóa đơn trùng.
  2. **Phạm vi dữ liệu được phép ghi:** SYNC được ghi dữ liệu nguồn của hóa đơn gồm header, chi tiết, trạng thái và tài nguyên nguồn như XML. SYNC không ghi đè nhãn, ghi chú, tệp đính kèm, PDF nhà cung cấp do người dùng cập nhật, `hide_status`, kết quả RISK hoặc dữ liệu quản lý tài khoản TAXACC.
  3. **Liên kết hóa đơn:** SYNC nhận diện thông tin hóa đơn liên quan có trong dữ liệu nguồn, chuẩn hóa định danh và lưu quan hệ. Không suy đoán quan hệ khi thiếu căn cứ. Nếu hóa đơn liên quan chưa tồn tại, lưu thông tin định danh/quan hệ lấy được để đối chiếu khi hóa đơn đó được đồng bộ.
  4. **Ngày kê khai:** Khi tạo bản ghi hóa đơn mới, SYNC xác định và gán ngày kê khai theo cấu hình được cung cấp: Ngày lập, Ngày ký hoặc Ngày cấp mã. Khi hóa đơn đã tồn tại, SYNC không thực hiện gán ngày kê khai trong lần đồng bộ lại; không bổ sung hoặc khôi phục giá trị kể cả khi trường ngày kê khai đang trống, và không ghi đè giá trị hiện có.

* **Exception:** Nếu hóa đơn thiếu MST người bán hoặc số hóa đơn, SYNC từ chối riêng hóa đơn đó và ghi log lỗi, không dừng toàn bộ chunk. Nếu dữ liệu nguồn không đủ căn cứ xác định hóa đơn liên quan, SYNC không tự suy đoán quan hệ nhưng vẫn tiếp tục ghi nhận dữ liệu hóa đơn hợp lệ khác. Nếu hóa đơn liên quan chưa tồn tại, SYNC lưu thông tin định danh/quan hệ có được để đối chiếu sau. Nếu hóa đơn mới không có dữ liệu của trường ngày được chọn làm căn cứ trong cấu hình, SYNC không tự thay bằng trường ngày còn lại và không tự suy đoán ngày kê khai. Nếu hóa đơn đã tồn tại nhưng ngày kê khai đang trống, SYNC giữ nguyên trạng thái trống, không tự gán hoặc khôi phục ngày kê khai khi đồng bộ lại.

* **Source:** *mSMI - Tài liệu HDSD phần mềm quản lý rủi ro hóa đơn.docx*; Nghị định số 254/2026/NĐ-CP; Thông tư số 91/2026/TT-BTC; Quyết định số 1233/QĐ-CT ngày 27/08/2026.

### 2.4. SYNC-BR-004 — Phạm vi dữ liệu của pipeline hóa đơn

* **Statement:** Pipeline đồng bộ hóa đơn gồm ba nhóm dữ liệu: danh sách/tiêu đề hóa đơn, chi tiết dòng hàng hóa/dịch vụ và XML hóa đơn. SYNC thực hiện các pha tương ứng với loại job và phạm vi dữ liệu được yêu cầu.

* **Condition:** Khi SYNC thực thi job đồng bộ hóa đơn theo khoảng thời gian hoặc job tải bổ sung dữ liệu cho các hóa đơn được chỉ định.

* **Action:**
  1. **Xác định các pha của pipeline:**
     - Pha danh sách/tiêu đề lấy tập hóa đơn thuộc tài khoản, luồng và khoảng thời gian của job; dữ liệu nhận được được xử lý và ghi nhận theo quy tắc tại SYNC-BR-003.
     - Pha chi tiết tải các dòng hàng hóa/dịch vụ của hóa đơn thuộc phạm vi job.
     - Pha XML tải tài nguyên XML tương ứng với hóa đơn thuộc phạm vi job.
     - Đối với hóa đơn thường và hóa đơn máy tính tiền (MTT), SYNC sử dụng pipeline tương ứng với loại flow được yêu cầu; không tự chuyển một loại flow sang loại còn lại.

  2. **Thực hiện pipeline đồng bộ theo khoảng thời gian:**
     - SYNC thực hiện pha danh sách/tiêu đề để xác định các hóa đơn thuộc khoảng thời gian được yêu cầu.
     - Trên cơ sở tập hóa đơn được xác định, SYNC thực hiện tải dữ liệu chi tiết và XML.
     - Kết quả tải chi tiết và XML được ghi nhận theo từng hóa đơn; việc tải thành công một loại dữ liệu không được hiểu là loại dữ liệu còn lại cũng đã tải thành công.

  3. **Thực hiện job tải bổ sung:**
     - Khi nhận yêu cầu tải bổ sung, SYNC sử dụng tập khóa hóa đơn và loại tài nguyên được chỉ định để xác định dữ liệu cần tải.
     - Nếu yêu cầu tải chi tiết, SYNC chỉ thực hiện pha tải chi tiết cho các hóa đơn được chỉ định.
     - Nếu yêu cầu tải XML, SYNC chỉ thực hiện pha tải XML cho các hóa đơn được chỉ định.
     - Job tải bổ sung không chạy lại pha danh sách/tiêu đề và không tự mở rộng sang loại tài nguyên hoặc hóa đơn ngoài phạm vi yêu cầu.

  4. **Ghi nhận kết quả theo pha và hóa đơn:**
     - SYNC ghi nhận kết quả của pha tải danh sách/tiêu đề ở phạm vi job hoặc chunk; kết quả tải chi tiết và XML được ghi nhận theo từng hóa đơn.
     - Kết quả của từng loại dữ liệu phải phản ánh đúng việc tải và ghi nhận thực tế; không suy diễn thành công từ kết quả của pha hoặc loại dữ liệu khác.
     - Dữ liệu đã ghi nhận thành công được giữ lại khi pha hoặc hóa đơn khác phát sinh lỗi; việc xác định trạng thái tổng thể của job thực hiện theo SYNC-BR-015.

* **Exception:**
  - Nếu pha danh sách/tiêu đề không lấy được dữ liệu cho một chunk, SYNC ghi nhận kết quả của chunk đó và không có tập hóa đơn từ chunk đó để thực hiện tải chi tiết hoặc XML.
  - Nếu tải chi tiết hoặc XML thất bại đối với một hóa đơn, SYNC ghi nhận kết quả thất bại tương ứng; không làm mất dữ liệu đã tải thành công của hóa đơn đó hoặc các hóa đơn khác.
  - Nếu yêu cầu tải bổ sung chứa khóa hóa đơn không xác định được bản ghi tương ứng, SYNC ghi nhận kết quả cho hóa đơn đó và không tự thay bằng hóa đơn khác.
  - Nếu CQT không cung cấp XML cho hóa đơn được yêu cầu tải bổ sung, SYNC ghi nhận kết quả không có XML; không ghi nhận là tải XML thành công.


### 2.5. SYNC-BR-005 — Quản lý tiến trình đồng bộ

* **Statement:** SYNC quản lý tiến trình đồng bộ theo khoảng thời gian, chunk, kết quả xử lý và checkpoint.

* **Condition:** Khi SYNC tiếp nhận yêu cầu đồng bộ dữ liệu có phạm vi thời gian xác định bởi tham số `ge` và `le`.

* **Action:**
  1. **Chia khoảng ngày đồng bộ:**
     1. **Kiểm tra khoảng thời gian:** SYNC xác định chênh lệch giữa ngày kết thúc và ngày bắt đầu theo hai tham số `le` và `ge`:

        $\Delta t = Date(le) - Date(ge)$
     2. **Tra cứu trong phạm vi không quá 31 ngày:** Nếu `Δt ≤ 31 ngày`, SYNC gửi một request tra cứu với nguyên giá trị `ge` và `le` của yêu cầu, không chia chunk.
     3. **Chia chunk khi phạm vi vượt quá 31 ngày:** Nếu `Δt > 31 ngày`, SYNC chia khoảng thời gian thành chuỗi chunk liên tiếp, không chồng lấn và không bỏ sót ngày nào: `[ge₁, le₁], [ge₂, le₂], …, [geₙ, leₙ]`. Mỗi chunk có khoảng thời gian tối đa 31 ngày; chunk đầu bắt đầu tại `ge`, chunk cuối kết thúc tại `le`.
     4. **Thực hiện tuần tự và giãn cách request:** SYNC gửi request theo thứ tự thời gian, lần lượt từng chunk. Giữa hai request chunk liên tiếp, SYNC chờ một khoảng ngẫu nhiên từ 1,5 đến 3 giây trước khi gửi request tiếp theo.
  2. **Xử lý kết quả từng chunk:** SYNC ghi nhận độc lập kết quả từng chunk ngay khi hoàn tất. Nếu một chunk lỗi, SYNC ghi nhận lỗi của chunk đó và tiếp tục xử lý các chunk tiếp theo, không làm mất kết quả của các chunk đã thành công. Việc tiếp tục chỉ áp dụng khi lỗi không thuộc trường hợp buộc dừng job theo chính sách lỗi tại SYNC-BR-011.
  3. **Cập nhật checkpoint:** Checkpoint đồng bộ tự động chỉ được cập nhật qua các chunk thành công liên tục cuối cùng, không vượt qua chunk lỗi hoặc khoảng dữ liệu chưa hoàn tất. Đồng bộ thủ công không cập nhật `last_sync_date`.
  4. **Mốc đồng bộ tự động và quét lùi:** Lần tự động đầu tiên lấy mốc từ ngày bắt đầu luồng do TAXACC cấu hình; các lần sau tiếp tục theo checkpoint tương ứng tài khoản, luồng và pha. Các lần tự động áp dụng cửa sổ quét lùi do Admin SYNC cấu hình theo đối tượng để nhận diện dữ liệu cập nhật muộn, điều chỉnh, hủy hoặc thay thế.

* **Exception:** Nếu một chunk lỗi nhưng lỗi không thuộc trường hợp buộc dừng job, SYNC ghi nhận lỗi và tiếp tục các chunk tiếp theo; chunk lỗi vẫn được giữ là chưa hoàn tất và checkpoint không được vượt qua chunk đó. Nếu lỗi thuộc trường hợp phải dừng job theo SYNC-BR-011, SYNC dừng chuỗi request và ghi nhận trạng thái job tương ứng. Nếu job bị gián đoạn, SYNC giữ kết quả các chunk đã hoàn tất và tiếp tục phần chưa xử lý theo tiến trình đã lưu. Nếu khoảng thời gian không hợp lệ hoặc `ge` lớn hơn `le`, SYNC không thực hiện request và ghi nhận lỗi tham số.


### 2.6. SYNC-BR-006 — Quản lý hạn mức đồng bộ

* **Statement:** SYNC kiểm tra và tính hạn mức đồng bộ theo hóa đơn.

* **Condition:** Khi SYNC kiểm tra và ghi nhận mức sử dụng hạn mức trong quá trình đồng bộ hóa đơn.

* **Action:**
  1. Hạn mức chỉ tính theo hóa đơn, không tính thông báo 04/SS.
  2. Mỗi hóa đơn theo bộ khóa định danh chỉ được tính một lần.
  3. Khi hết hạn mức (QUOTA_EXCEEDED), SYNC dừng phần dữ liệu chưa tải và giữ phần đã tải thành công.
  4. SYNC không tự động thử lại phần bị dừng do hết hạn mức; lượt đồng bộ tiếp theo tiếp tục khi có thêm hạn mức.

* **Exception:** Khi CQT trả QUOTA_EXCEEDED, SYNC dừng phần dữ liệu chưa tải, giữ dữ liệu đã tải thành công và không tự động thử lại. Phần còn lại chỉ được tiếp tục ở lượt đồng bộ sau khi có thêm hạn mức.

* **Source:** *mSMI - Tài liệu HDSD phần mềm quản lý rủi ro hóa đơn.docx*.

### 2.7. SYNC-BR-007 — Cấu hình và thực thi lịch đồng bộ tự động

* **Statement:** SYNC quản lý cấu hình lịch đồng bộ tự động theo từng đối tượng dữ liệu. Scheduler sử dụng cấu hình này để xác định thời điểm chạy, phạm vi dữ liệu và các tài khoản/luồng đủ điều kiện tạo job; lịch tự động không được cấu hình riêng theo từng tài khoản CQT.

* **Condition:** Khi đến thời điểm chạy theo cấu hình của đối tượng dữ liệu hoặc khi job hóa đơn của một tài khoản hoàn tất/hoàn tất một phần và đủ điều kiện kích hoạt đồng bộ 04/SS tự động.

* **Action:**
  1. **Cấu hình lịch theo đối tượng dữ liệu:**
     - Admin SYNC tạo và quản lý cấu hình độc lập cho từng đối tượng đồng bộ, ví dụ hóa đơn và 04/SS.
     - Mỗi cấu hình xác định đối tượng đồng bộ, trạng thái bật/tắt đồng bộ tự động, chu kỳ đồng bộ, đơn vị chu kỳ (ngày/giờ/phút), thời gian bắt đầu chạy trong ngày và cửa sổ quét lùi tính theo ngày.
     - Admin SYNC có thể thêm hoặc sửa cấu hình. Hệ thống chỉ lưu khi các tham số bắt buộc có giá trị hợp lệ; cấu hình đã lưu được Scheduler áp dụng từ lần lập lịch kế tiếp.
     - Việc thay đổi cấu hình lịch của đối tượng không làm thay đổi cờ bật luồng hoặc ngày bắt đầu của từng tài khoản; các thông tin này do TAXACC quản lý. Thay đổi cấu hình lịch cũng không tự hủy job đang chạy.

  2. **Xác định tài khoản và luồng đủ điều kiện:**
     - Khi đến lượt chạy, Scheduler đọc cấu hình của đối tượng. Nếu cấu hình đang tắt đồng bộ tự động, Scheduler không tạo job cho đối tượng đó.
     - Với cấu hình đang bật, Scheduler lấy từ TAXACC danh sách tài khoản còn phiên CQT hợp lệ và có luồng tương ứng đang bật.
     - Tài khoản đang ẩn vẫn thuộc phạm vi xem xét; trạng thái ẩn không phải là điều kiện loại trừ nếu tài khoản còn phiên hợp lệ và luồng tương ứng đang bật.
     - Scheduler không tự bật luồng, thay đổi ngày bắt đầu hoặc sửa cấu hình tài khoản trên TAXACC.

  3. **Xác định khoảng dữ liệu cho từng tài khoản/luồng:**
     - Với lần đồng bộ tự động đầu tiên của luồng, mốc bắt đầu lấy theo ngày bắt đầu luồng do TAXACC cung cấp.
     - Với các lần tiếp theo, Scheduler sử dụng checkpoint `last_sync_date` tương ứng với đúng tài khoản, luồng và pha; khoảng bắt đầu được lùi theo số ngày cửa sổ quét lùi trong cấu hình của đối tượng.
     - Scheduler xác định khoảng ngày riêng cho từng tài khoản/luồng đủ điều kiện và gửi yêu cầu tạo job qua cơ chế tiếp nhận job tự động tại SYNC-FR-002.
     - Việc cập nhật checkpoint và xử lý chunk thuộc quy tắc tại SYNC-BR-005; Scheduler không tự đánh dấu dữ liệu là đã đồng bộ khi job chưa đạt điều kiện cập nhật checkpoint.

  4. **Kích hoạt đồng bộ 04/SS sau job hóa đơn:**
     - Khi job hóa đơn của một tài khoản kết thúc ở trạng thái Hoàn tất hoặc Hoàn tất một phần, Scheduler phát sinh yêu cầu đồng bộ 04/SS tự động cho tài khoản đó qua SYNC-FR-002.
     - Việc kích hoạt 04/SS theo kết quả job hóa đơn là trigger sau job, không phụ thuộc việc đến chu kỳ lịch định kỳ tiếp theo của đối tượng 04/SS.
     - Nếu job hóa đơn thất bại hoàn toàn hoặc chưa kết thúc, điều kiện kích hoạt 04/SS sau job chưa được đáp ứng.

  5. **Điều phối yêu cầu tự động:**
     - Mỗi yêu cầu được gửi qua cơ chế tiếp nhận job tự động và chịu kiểm tra trùng lặp, điều kiện luồng bận và chính sách bỏ lượt tại SYNC-BR-002.
     - Việc Scheduler tạo yêu cầu không đồng nghĩa job chắc chắn được tạo; kết quả tiếp nhận hoặc bỏ lượt phải được ghi nhận theo trigger/lịch sử đồng bộ.

* **Exception:**
  - Nếu cấu hình đối tượng bị tắt, Scheduler không tạo job tự động cho đối tượng đó.
  - Nếu không lấy được danh sách tài khoản hoặc cấu hình luồng từ TAXACC, Scheduler ghi nhận lỗi, không tạo job cho phạm vi không xác định được và chờ lượt lập lịch tiếp theo.
  - Nếu tài khoản không có phiên CQT hợp lệ hoặc luồng tương ứng không được bật, Scheduler không tạo job cho tài khoản/luồng đó trong lượt chạy; tài khoản không có phiên hợp lệ được ghi nhận để theo dõi.
  - Nếu tài khoản/luồng đã có job đang chạy hoặc đang chờ, yêu cầu tự động của lượt hiện tại được xử lý theo quy tắc bỏ lượt tại SYNC-BR-002; không tạo thêm job chờ.
  - Nếu cấu hình được thêm hoặc sửa nhưng chưa lưu thành công, Scheduler tiếp tục sử dụng cấu hình đã lưu trước đó; không áp dụng các giá trị chưa được lưu.
  - Nếu job hóa đơn thất bại hoàn toàn, Scheduler không kích hoạt job 04/SS tự động theo kết quả của job hóa đơn đó.


### 2.8. SYNC-BR-008 — Chạy bù khi thay đổi cấu hình đồng bộ

* **Statement:** SYNC tạo job bù khi thay đổi cấu hình làm phát sinh dữ liệu cần đồng bộ.

* **Condition:** Khi TAXACC thông báo thay đổi cấu hình có thể làm phát sinh khoảng dữ liệu chưa được đồng bộ.

* **Action:**
  1. Khi TAXACC xác nhận thay đổi cấu hình đồng bộ, SYNC xác định phạm vi dữ liệu cần bù theo thay đổi được thông báo.
  2. Các trường hợp thay đổi được nêu gồm bật đồng bộ hoặc lùi ngày bắt đầu về trước mốc đã xử lý.
  3. SYNC tạo job bù theo phạm vi và điều kiện đã xác định; không tự thay đổi cấu hình do TAXACC sở hữu.

* **Exception:** Nếu TAXACC không xác nhận thay đổi cấu hình thuộc trường hợp cần bù, SYNC không tự tạo job bù và không tự thay đổi cấu hình. Khi thay đổi được xác nhận nhưng không phát sinh khoảng dữ liệu cần đồng bộ bù, không tạo job bù.


### 2.9. SYNC-BR-009 — Đồng bộ dữ liệu thông báo 04/SS

* **Statement:** SYNC đồng bộ và lưu trữ dữ liệu thông báo 04/SS theo quy tắc chống trùng.

* **Condition:** Khi có yêu cầu đồng bộ thông báo 04/SS thủ công hoặc tự động.

* **Action:**
  1. Đồng bộ tự động 04/SS được thực hiện sau khi job hóa đơn hoàn tất hoặc hoàn tất một phần; đồng bộ thủ công được thực hiện theo yêu cầu qua TBSS.
  2. SYNC lưu dữ liệu thông báo gồm XML gốc, MST gửi, danh sách hóa đơn và trạng thái CQT.
  3. SYNC không thực hiện liên kết hóa đơn dựa trên khóa MST bán, mẫu số hóa đơn, ký hiệu hóa đơn và số hóa đơn.
  4. Khi đồng bộ lại, SYNC chống trùng thông báo theo khóa MST + mã thông báo và cập nhật trạng thái CQT nếu có thay đổi.

* **Exception:** Nếu job hóa đơn thất bại hoàn toàn, điều kiện kích hoạt tự động 04/SS sau job hóa đơn không được đáp ứng nên SYNC không tạo job 04/SS tự động. Nếu thông báo đã tồn tại theo khóa MST + mã thông báo, SYNC không tạo bản ghi trùng mà cập nhật trạng thái CQT khi có thay đổi.

* **Source:** *mSMI - Tài liệu HDSD phần mềm quản lý rủi ro hóa đơn.docx*; Quyết định số 1233/QĐ-CT ngày 27/08/2026.

### 2.10. SYNC-BR-010 — Sử dụng phiên kết nối CQT

* **Statement:** SYNC sử dụng phiên kết nối CQT do TAXACC quản lý.

* **Condition:** Khi job cần truy cập CQT thông qua phiên kết nối do TAXACC quản lý.

* **Action:**
  1. SYNC lấy phiên hợp lệ từ TAXACC thông qua API; không tiếp nhận thông tin xác thực thô.
  2. Nếu phiên hết hạn trong khi job đang chạy, job chuyển sang trạng thái chờ phiên và chỉ tiếp tục khi có phiên hợp lệ.
  3. Việc xác thực, tự đăng nhập và chính sách thử lại đăng nhập thuộc trách nhiệm TAXACC.
  4. INVOIC chỉ hiển thị hướng dẫn dựa trên trạng thái job, không tự xử lý phiên kết nối.

* **Exception:** Nếu phiên CQT hết hạn trong khi job đang chạy, job chuyển sang Chờ phiên và tạm dừng truy cập CQT; chỉ tiếp tục khi TAXACC cung cấp phiên hợp lệ. SYNC không tự đăng nhập hoặc tự xử lý thông tin xác thực. Việc xác thực và đăng nhập lại thuộc TAXACC.


### 2.11. SYNC-BR-011 — Chính sách thử lại theo nhóm lỗi

* **Statement:** SYNC áp dụng chính sách thử lại theo nhóm lỗi.

* **Condition:** Khi một chunk hoặc pha đồng bộ phát sinh lỗi thuộc nhóm có chính sách retry.

* **Action:**
  1. SYNC phân loại lỗi và áp dụng chính sách thử lại tương ứng theo bảng tại mục 8.2.
  2. Lỗi LIMIT (CQT giới hạn truy cập) được xử lý phân biệt với QUOTA_EXCEEDED (hết hạn mức đồng bộ); không áp dụng cùng một chính sách cho hai nhóm lỗi này.

* **Exception:** Với lỗi LIMIT, SYNC chờ theo thời gian CQT trả về rồi mới thực hiện lại theo chính sách. Với lỗi QUOTA_EXCEEDED, SYNC không tự động thử lại. Với lỗi nội bộ xử lý/lưu dữ liệu, SYNC không tự động thử lại mà ghi log và cho phép thử lại thủ công nếu đủ điều kiện. Các lỗi phiên chỉ được thử lại sau khi có phiên hợp lệ.


### 2.12. SYNC-BR-012 — Phát sự kiện sau khi ghi nhận dữ liệu thành công

* **Statement:** SYNC chỉ phát sự kiện sau khi dữ liệu được ghi nhận thành công.

* **Condition:** Khi dữ liệu đồng bộ đã được ghi nhận thành công và cần thông báo cho module liên quan.

* **Action:**
  1. SYNC chỉ phát event sau khi dữ liệu đã commit thành công.
  2. Event mang định danh và metadata cần thiết, không bắt buộc chứa toàn bộ payload.
  3. Event hóa đơn sau commit được gửi cho RISK và TBSS. Module nhận tự quyết định việc đọc lại dữ liệu và tổ chức xử lý tiếp; RISK tự quyết định kiểm tra ngay hay theo lịch riêng; TBSS dùng event hóa đơn mới để bổ sung liên kết 04/SS. INVOIC không phát sự kiện liên kết 04/SS.

* **Exception:** Nếu dữ liệu chưa commit thành công, SYNC không phát event. Event chỉ được phát sau commit; module nhận tự quyết định việc đọc lại dữ liệu và xử lý tiếp, do đó SYNC không thay module nhận thực hiện nghiệp vụ phía sau.


### 2.13. SYNC-BR-013 — Ghi nhận lịch sử và nhật ký đồng bộ

* **Statement:** SYNC ghi nhận lịch sử và nhật ký của quá trình đồng bộ.

* **Condition:** Khi SYNC tiếp nhận, thực thi hoặc kết thúc một yêu cầu đồng bộ.

* **Action:**
  1. Mỗi yêu cầu đồng bộ được ghi nhận như một trigger.
  2. Kết quả xử lý được ghi nhận ở cấp chunk và pha; phương thức kích hoạt được ghi nhận là tự động hoặc thủ công.
  3. Nhật ký không lưu mật khẩu hoặc token.

* **Exception:** Nếu log có chứa hoặc có nguy cơ chứa thông tin xác thực, SYNC không ghi mật khẩu hoặc token vào nhật ký. Lỗi xử lý nghiệp vụ vẫn phải được ghi nhận theo mã lỗi, nhóm lỗi, nguyên nhân hiển thị được, thời điểm và số lần thử tại SYNC-BR-016.

* **Source:** *mSMI - Tài liệu HDSD phần mềm quản lý rủi ro hóa đơn.docx* (nội dung về lịch sử đồng bộ).

### 2.14. SYNC-BR-014 — Phân quyền sử dụng và quản trị SYNC

* **Statement:** SYNC kiểm soát quyền sử dụng, cấu hình và giám sát theo vai trò.

* **Condition:** Khi người dùng hoặc thành phần hệ thống truy cập chức năng quản trị, giám sát hoặc tra cứu SYNC.

* **Action:**
  1. Admin SYNC, Agent và kế toán viên được xem trạng thái, lịch sử và tạo job thông qua module nghiệp vụ.
  2. Chỉ Admin SYNC được cấu hình đồng bộ theo đối tượng và giám sát toàn hệ thống.
  3. Việc phân quyền thực hiện theo ma trận tại mục 8.1.

* **Exception:** Nếu người dùng không có vai trò hoặc phạm vi quyền tương ứng, không cho phép thực hiện chức năng quản trị/cấu hình/giám sát ngoài quyền được cấp. Agent và kế toán viên không được sử dụng chức năng cấu hình đồng bộ theo đối tượng hoặc giám sát toàn hệ thống dành riêng cho Admin SYNC.

* **Source:** *mSMI - Tài liệu HDSD phần mềm quản lý rủi ro hóa đơn.docx* (nội dung về phân quyền người dùng trong phạm vi được HDSD mô tả).

### 2.15. SYNC-BR-015 — Vòng đời và trạng thái job

* **Statement:** SYNC quản lý vòng đời và trạng thái của job, chunk và pha đồng bộ.

* **Condition:** Khi job, chunk hoặc pha đồng bộ được tiếp nhận, thực thi, tạm dừng hoặc kết thúc.

* **Action:**
  1. Job, chunk và pha có các trạng thái: Đã tiếp nhận, Đang chạy, Chờ phiên, Chờ thử lại, Hoàn tất, Hoàn tất một phần và Thất bại.
  2. Không kết luận job Hoàn tất khi còn chunk hoặc pha lỗi hoặc chưa xử lý xong.
  3. Job bị gián đoạn có thể tiếp tục chạy; phần dữ liệu chưa xử lý không bị bỏ sót.

* **Exception:** Nếu còn chunk hoặc pha lỗi/chưa hoàn tất, job không được chuyển sang Hoàn tất mà phải phản ánh trạng thái Hoàn tất một phần, Chờ thử lại, Chờ phiên hoặc Thất bại theo kết quả thực tế. Job bị gián đoạn không được đánh dấu hoàn tất khi còn dữ liệu chưa xử lý.


### 2.16. SYNC-BR-016 — Ghi nhận và phân loại lỗi đồng bộ

* **Statement:** SYNC ghi nhận và phân loại lỗi phát sinh trong quá trình đồng bộ.

* **Condition:** Khi quá trình đồng bộ phát sinh lỗi ở bất kỳ chunk hoặc pha xử lý nào.

* **Action:**
  1. Lỗi được ghi nhận theo chunk, gồm mã lỗi, nhóm lỗi, nguyên nhân hiển thị được, thời điểm và số lần thử.
  2. Các nhóm lỗi gồm: lỗi tạm thời (kết nối, timeout, 5xx); CQT trả sai loại dữ liệu; lỗi phiên; giới hạn truy cập (LIMIT); hết hạn mức (QUOTA_EXCEEDED); lỗi xử lý hoặc lưu dữ liệu nội bộ; dữ liệu hóa đơn không hợp lệ (thiếu MST người bán hoặc số hóa đơn).
  3. Lỗi không phân loại được được xếp vào nhóm lỗi nội bộ.

* **Exception:** Nếu lỗi không khớp nhóm lỗi đã định nghĩa, SYNC xếp lỗi vào nhóm lỗi nội bộ. Lỗi LIMIT, QUOTA_EXCEEDED và lỗi phiên phải được phân loại riêng, không gộp thành lỗi tạm thời chung; chính sách xử lý tương ứng thực hiện theo SYNC-BR-011.

### 2.17. SYNC-BR-017 — Phạm vi và xử lý pipeline đồng bộ chứng từ TNCN

* **Statement:** SYNC tiếp nhận và thực hiện các yêu cầu đồng bộ chứng từ TNCN theo đúng loại tác vụ và phạm vi dữ liệu được module TNCN yêu cầu; SYNC quản lý job, tiến trình, kết quả và lịch sử thực thi.

* **Condition:** Khi TNCN gửi yêu cầu đồng bộ danh sách chứng từ, đồng bộ chi tiết/XML hoặc đồng bộ bổ sung theo nhu cầu.

* **Action:**
  1. **Đồng bộ danh sách chứng từ:** SYNC truy vấn danh sách chứng từ TNCN từ CQT theo tài khoản và khoảng thời gian của job; xử lý phân trang, ghi nhận dữ liệu danh sách và thông tin định danh chứng từ vào vùng dữ liệu nguồn phục vụ TNCN.
  2. **Đồng bộ chi tiết/XML:** SYNC tải chi tiết và/hoặc XML cho các chứng từ thuộc phạm vi job được yêu cầu; ghi nhận độc lập kết quả chi tiết và XML theo từng chứng từ. Thành công của một loại tài nguyên không được suy diễn thành thành công của loại còn lại.
  3. **Đồng bộ bổ sung theo nhu cầu:** SYNC tiếp nhận tập khóa chứng từ và loại tài nguyên cần tải do TNCN gửi; chỉ xử lý đúng các chứng từ và loại tài nguyên được chỉ định. Job bổ sung không truy vấn lại danh sách và không tự mở rộng tập khóa hoặc loại tài nguyên.
  4. Mỗi loại yêu cầu được ghi nhận thành job/trigger riêng, có loại tác vụ, nguồn yêu cầu, tài khoản và phạm vi xử lý tương ứng; kết quả được ghi nhận theo job, pha và từng chứng từ khi phù hợp.
  5. SYNC sử dụng phiên CQT do TAXACC cung cấp; áp dụng chính sách hàng đợi, ưu tiên, retry, trạng thái và lịch sử dùng chung của SYNC. TNCN không trực tiếp truy cập CQT và không quản lý job hoặc lịch sử đồng bộ.
  6. Sau khi dữ liệu được ghi nhận thành công và commit, SYNC phát sự kiện theo cơ chế tích hợp để TNCN có thể cập nhật trạng thái/đọc dữ liệu tương ứng.

* **Exception:**
  - Nếu yêu cầu thiếu/sai tham số kỹ thuật, SYNC từ chối tiếp nhận và nêu tham số lỗi; không tạo job.
  - Nếu một chứng từ hoặc một loại tài nguyên tải thất bại, SYNC ghi nhận kết quả riêng và tiếp tục xử lý các chứng từ/tài nguyên khác khi lỗi cho phép tiếp tục.
  - Nếu phiên CQT hết hạn, job chuyển sang Chờ phiên và chỉ tiếp tục khi TAXACC cung cấp phiên hợp lệ.
  - Nếu CQT không có XML cho chứng từ được yêu cầu, SYNC ghi nhận trạng thái không có XML; không ghi nhận là tải thành công.
  - Với job bổ sung, khóa chứng từ không xác định được được ghi nhận kết quả riêng; SYNC không thay bằng chứng từ khác.

* **Source:** *mSMI - Tài liệu HDSD phần mềm quản lý rủi ro hóa đơn.docx* (phạm vi tích hợp và nguyên tắc vận hành SYNC); yêu cầu nghiệp vụ đồng bộ chứng từ TNCN được đặc tả tại module TNCN.

---
