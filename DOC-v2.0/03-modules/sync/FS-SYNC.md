# FS - SYNC

# FUNCTIONAL SPEC (FS) – mSMI v2.0

## Module SYNC – Đồng bộ dữ liệu từ cơ quan thuế

| **XEM XÉT VÀ PHÊ DUYỆT** | | |
|---|---|---|
| | **Tên và chức vụ** | **Ngày** |
| Tạo bởi | BA | 08/12/2026 |
| Xét duyệt bởi | | |

**Lịch sử thay đổi**

| **Phiên bản** | **Ngày** | **Mô tả thay đổi** | **Người thực hiện** | **Trạng thái** |
|---|---|---|---|---|
| v0.1 | 08/12/2026 | Tạo FS module SYNC từ BRD-SYNC v0.1 | BA | Draft |
| v0.2 | 25/12/2026 | Remap FR/BR theo DOC-04–07: 10 FR, BR-001–016. Tách FR-003/FR-004. Ngày kê khai theo SYNC-BR-003: đồng bộ lại không đụng `nkekhai`. | BA | Draft |

---

## 1. Giới thiệu

### 1.1. Mục đích

Tài liệu mô tả hành vi hệ thống, luồng xử lý, dữ liệu vào/ra và tiêu chí chấp nhận của các yêu cầu chức năng thuộc module SYNC. Dùng làm căn cứ phát triển, kiểm thử và nghiệm thu. Mã FR/BR/AC theo DOC-04–07 hiện tại.

### 1.2. Phạm vi chức năng

| **Mã UC** | **Use Case** | **Mã FR** | **Chức năng** |
|---|---|---|---|
| SYNC-UC-001 | Tiếp nhận yêu cầu đồng bộ | SYNC-FR-001 | Tiếp nhận yêu cầu đồng bộ thủ công |
| | | SYNC-FR-002 | Tiếp nhận yêu cầu đồng bộ tự động |
| SYNC-UC-002 | Đồng bộ dữ liệu hóa đơn | SYNC-FR-003 | Đồng bộ danh sách và thông tin hóa đơn |
| | | SYNC-FR-004 | Đồng bộ chi tiết và XML hóa đơn theo pipeline |
| | | SYNC-FR-005 | Đồng bộ bổ sung dữ liệu hóa đơn |
| SYNC-UC-003 | Đồng bộ dữ liệu thông báo 04/SS | SYNC-FR-006 | Đồng bộ dữ liệu thông báo 04/SS |
| SYNC-UC-004 | Quản lý cấu hình và lịch đồng bộ | SYNC-FR-007 | Quản lý cấu hình đồng bộ theo đối tượng |
| | | SYNC-FR-008 | Lập lịch và khởi tạo yêu cầu đồng bộ tự động |
| | | SYNC-FR-009 | Bù đồng bộ khi thay đổi cấu hình luồng |
| SYNC-UC-005 | Theo dõi và xử lý lỗi đồng bộ | SYNC-FR-010 | Tra cứu lịch sử và nhật ký đồng bộ |

### 1.3. Tài liệu tham chiếu

| **Tài liệu** | **Nội dung tham chiếu** |
|---|---|
| DOC-04, DOC-05, DOC-06, DOC-07 SYNC | SSOT mã và hành vi |
| BRD-SYNC | Phạm vi, UC–FR, BR, phụ lục |
| Định hướng tách module SYNC (07/12/2026) | Vai trò SYNC, pipeline, tích hợp (T/I/B/R) |
| BRD/FS-TAXACC | Phiên, cấu hình luồng, ngày bắt đầu |
| BRD/FS-INVOIC | Đồng bộ chi tiết theo nhu cầu, tải hàng loạt, khóa định danh, bảo toàn dữ liệu kế toán |
| BRD/FS-TBSS | Đồng bộ 04/SS, phân loại chiều, liên kết hóa đơn |
| BRD/FS-RISK | Kiểm tra sau đồng bộ (nhận event) |

### 1.4. Tác nhân và thuật ngữ

Thuật ngữ dùng chung theo BRD-SYNC mục 3. Tác nhân bổ sung:

| **Tác nhân** | **Mô tả** |
|---|---|
| Module nghiệp vụ | INVOIC, TBSS: kiểm tra điều kiện nghiệp vụ rồi gọi API SYNC; hiển thị trạng thái và kết quả |
| Scheduler | Thành phần lập lịch của SYNC |
| TAXACC | Cung cấp phiên hợp lệ, danh sách tài khoản và cấu hình luồng |
| Admin SYNC | Quản trị cấu hình vận hành, giám sát toàn hệ thống |
| Agent, Kế toán viên | Xem lịch sử, tạo job qua module nghiệp vụ, thử lại trong phạm vi tài khoản được gán |

---

## 2. Đặc tả chức năng chi tiết

### 2.1. SYNC-UC-001 – Tiếp nhận yêu cầu đồng bộ

#### SYNC-FR-001: Tiếp nhận yêu cầu đồng bộ thủ công

| **Thuộc tính** | **Mô tả chi tiết** |
|---|---|
| **Mã chức năng** | SYNC-FR-001 |
| **Tên chức năng** | Tiếp nhận yêu cầu đồng bộ thủ công |
| **Mô tả** | Nhận yêu cầu đồng bộ do module nghiệp vụ gửi qua API sau khi người dùng thao tác (ví dụ Đồng bộ hóa đơn ngay, Đồng bộ 04/SS). Kiểm tra kỹ thuật và trùng lặp, tạo job, trả mã tham chiếu. |
| **Trigger** | Module nghiệp vụ gọi API tạo yêu cầu đồng bộ sau khi đã kiểm tra điều kiện nghiệp vụ. |
| **Vai trò** | Module nghiệp vụ (thay mặt Admin, Agent, kế toán viên). |
| **Tiền điều kiện** | Module nghiệp vụ đã kiểm tra: quyền trên MST, khoảng ngày hợp lệ, luồng đang bật, phiên kết nối, hóa đơn thực sự thiếu dữ liệu (nếu yêu cầu theo tập khóa). |
| **Luồng chính** | **Bước 1:** Module nghiệp vụ gửi yêu cầu.<br>**Bước 2:** SYNC xác định pipeline, flow tương ứng.<br>**Bước 3:** SYNC kiểm tra kỹ thuật: pipeline, flow được hỗ trợ, tham số bắt buộc đủ và đúng kiểu. Không kiểm tra lại điều kiện nghiệp vụ thuộc module gọi.<br>**Bước 4:** SYNC kiểm tra trùng lặp (tài khoản + flow + khoảng ngày) với job đang chạy hoặc đang chờ. Yêu cầu bổ sung theo tập khóa áp dụng cơ chế trùng tương ứng.<br>**Bước 5:** SYNC tạo job, ghi trigger phương thức Thủ công, gắn mức ưu tiên theo loại yêu cầu.<br>**Bước 6:** Nếu flow đang có job khác nhưng yêu cầu không trùng, đưa job vào hàng đợi theo SYNC-BR-002.<br>**Bước 7:** SYNC trả mã job và trạng thái Đã tiếp nhận ngay, không chờ batch hoàn tất. |
| **Luồng thay thế** | **AF-01:** Yêu cầu tải bổ sung theo tập khóa hóa đơn → xử lý theo FR-005, ưu tiên cao.<br>**AF-02:** Flow đang có job khác (không trùng) → job được xếp hàng theo mức ưu tiên; giới hạn một job chạy tại một thời điểm áp dụng khi thực thi. |
| **Luồng ngoại lệ** | **EX-01:** Pipeline/Flow không được hỗ trợ → từ chối, trả mã lỗi.<br>**EX-02:** Thiếu tham số bắt buộc hoặc sai kiểu → từ chối, nêu tham số lỗi.<br>**EX-03:** Yêu cầu trùng tài khoản + flow + khoảng ngày với job đang chạy hoặc đang chờ → chặn, trả mã job hiện có. |
| **Hậu điều kiện** | Có job mới ở trạng thái Đã tiếp nhận hoặc yêu cầu bị từ chối với nguyên nhân rõ. SYNC không thay đổi dữ liệu hóa đơn ở bước này. |
| **Quy tắc nghiệp vụ** | SYNC-BR-001, SYNC-BR-002, SYNC-BR-013, SYNC-BR-015, SYNC-BR-016 |
| **Tiêu chí chấp nhận** | Theo SYNC-AC-001: yêu cầu hợp lệ tạo job và trả mã không chờ xong; trùng job đang chạy hoặc đang chờ bị chặn kèm mã job hiện có; yêu cầu không trùng khi luồng bận được xếp hàng; thiếu/sai tham số bị từ chối, không tạo job; mỗi yêu cầu được ghi thành một trigger. |

##### Đặc tả dữ liệu vào/ra (API)

| **Tham số** | **Mô tả** | **Bắt buộc** | **Ghi chú** |
|---|---|---|---|
| Module gọi | INVOIC / TBSS | Có | Dùng cho log và phân quyền kỹ thuật |
| Người yêu cầu | Người dùng thao tác và vai trò | Có | SYNC chỉ ghi nhận, không kiểm tra quyền nghiệp vụ |
| Tài khoản | MST/tài khoản CQT cần đồng bộ | Có | |
| Flow | Hóa đơn bán ra, Hóa đơn mua vào, Hóa đơn bán ra MTT, Hóa đơn mua vào MTT, 04/SS | Có | |
| Loại hóa đơn | Thường / Máy tính tiền | Khi flow hóa đơn | |
| Khoảng ngày | Từ ngày, Đến ngày | Khi đồng bộ theo khoảng | Kiểu ngày hợp lệ |
| Tập khóa hóa đơn | Danh sách bộ khóa hóa đơn | Khi bổ sung | |
| Phạm vi | Danh sách / Chi tiết / XML | Theo flow | |
| **Kết quả trả về** | Mã job, trạng thái, hoặc mã lỗi và nguyên nhân | | |

#### SYNC-FR-002: Tiếp nhận yêu cầu đồng bộ tự động

| **Thuộc tính** | **Mô tả chi tiết** |
|---|---|
| **Mã chức năng** | SYNC-FR-002 |
| **Tên chức năng** | Tiếp nhận yêu cầu đồng bộ tự động |
| **Mô tả** | Cổng tiếp nhận trigger tự động như lịch (FR-008), 04/SS sau job hóa đơn và tác nhân tự động khác. Job bù từ FR-009 được phân loại phương thức Thủ công và tiếp nhận theo FR-001, không áp dụng quy tắc bỏ lượt tự động. |
| **Trigger** | Scheduler hoặc tác nhân tự động của hệ thống gửi yêu cầu. |
| **Vai trò** | Hệ thống. |
| **Tiền điều kiện** | Điều kiện chạy do bên phát sinh trigger xác định theo FR-008 và FR-009. |
| **Luồng chính** | **Bước 1:** Nhận yêu cầu tự động kèm loại trigger.<br>**Bước 2:** Kiểm tra kỹ thuật và trùng lặp như FR-001.<br>**Bước 3:** Nếu tài khoản + flow đang có job chạy hoặc đang chờ, bỏ lượt; không tạo job chờ.<br>**Bước 4:** Nếu không bận và không trùng, tạo job phương thức Tự động, mức ưu tiên tự động.<br>**Bước 5:** Ghi nhận lượt bị bỏ hoặc job được tạo. Lượt bị bỏ được xem lại ở lần Scheduler kích hoạt tiếp theo theo checkpoint. |
| **Luồng thay thế** | **AF-01:** Luồng đang có job chạy hoặc đang chờ → bỏ lượt tự động, ghi log; lượt sau chạy lại theo checkpoint. |
| **Luồng ngoại lệ** | **EX-01:** Tham số kỹ thuật sai → từ chối, ghi log.<br>**EX-02:** Yêu cầu trùng tài khoản + flow + khoảng ngày → bỏ qua, ghi log. |
| **Hậu điều kiện** | Job tự động được tạo hoặc lượt bị bỏ có ghi nhận. |
| **Quy tắc nghiệp vụ** | SYNC-BR-001, SYNC-BR-002, SYNC-BR-013, SYNC-BR-015, SYNC-BR-016 |
| **Tiêu chí chấp nhận** | Theo SYNC-AC-002: job tự động ghi phương thức Tự động; luồng đang có job chạy hoặc đang chờ thì bỏ lượt, không tạo job; yêu cầu trùng không tạo job thứ hai; tham số kỹ thuật không hợp lệ bị từ chối. |

### 2.2. SYNC-UC-002 – Đồng bộ dữ liệu hóa đơn

#### SYNC-FR-003: Đồng bộ danh sách và thông tin hóa đơn

| **Thuộc tính** | **Mô tả chi tiết** |
|---|---|
| **Mã chức năng** | SYNC-FR-003 |
| **Tên chức năng** | Đồng bộ danh sách và thông tin hóa đơn |
| **Mô tả** | Lấy danh sách/tiêu đề hóa đơn từ CQT theo khoảng thời gian của job, chuẩn hóa và ghi nhận thông tin hóa đơn vào vùng dữ liệu do SYNC quản lý. Chi tiết dòng hàng và XML thuộc FR-004. |
| **Trigger** | Job flow hóa đơn đến lượt thực thi theo hàng đợi. |
| **Vai trò** | Hệ thống (Worker). |
| **Tiền điều kiện** | Job đã tiếp nhận; tài khoản có phiên hợp lệ do TAXACC cung cấp; còn hạn mức. |
| **Luồng chính** | **Bước 1:** Lấy phiên hợp lệ qua TAXACC; không nhận thông tin xác thực thô.<br>**Bước 2:** Chia khoảng ngày thành các chunk tối đa 31 ngày; truy vấn danh sách theo trang.<br>**Bước 3:** Đọc, phân tích danh sách/tiêu đề; chuẩn hóa trường cần ghi.<br>**Bước 4:** Xác định bộ khóa `nbmst` + `khmshdon` + `khhdon` + `shdon`. Hóa đơn thiếu MST người bán hoặc số hóa đơn bị từ chối riêng, ghi log, không dừng chunk.<br>**Bước 5:** Đọc thông tin liên kết hóa đơn có trong dữ liệu nguồn; lưu quan hệ. Hóa đơn liên quan chưa tồn tại vẫn lưu định danh/quan hệ để đối chiếu sau.<br>**Bước 6:** Với hóa đơn chưa tồn tại, xác định ngày kê khai theo cấu hình (Ngày lập, Ngày ký hoặc Ngày cấp mã). Thiếu trường ngày căn cứ thì không thay bằng trường khác và không suy đoán.<br>**Bước 7:** Chống trùng theo bộ khóa. Hóa đơn mới được tạo và ghi `nkekhai` theo bước 6. Hóa đơn đã tồn tại chỉ cập nhật trường thuộc phạm vi SYNC; không gán, không bổ sung, không ghi đè `nkekhai`, kể cả khi đang trống.<br>**Bước 8:** Không ghi đè nhãn, ghi chú, tệp đính kèm, PDF nhà cung cấp, `hide_status`, kết quả RISK.<br>**Bước 9:** Tính hạn mức theo hóa đơn mới; mỗi hóa đơn tính một lần.<br>**Bước 10:** Ghi kết quả chunk ngay. Tự động thì cập nhật checkpoint theo chunk thành công liên tục. Thủ công không cập nhật `last_sync_date`.<br>**Bước 11:** Tổng hợp kết quả pha danh sách: số nhận, tạo mới, cập nhật, từ chối, lỗi. |
| **Luồng thay thế** | **AF-01:** Đồng bộ thủ công → không cập nhật `last_sync_date`.<br>**AF-02:** Hóa đơn liên quan chưa tồn tại → vẫn lưu định danh và quan hệ lấy được từ nguồn. |
| **Luồng ngoại lệ** | **EX-01:** Một chunk lỗi → ghi lỗi chunk, các chunk khác tiếp tục; checkpoint không vượt chunk lỗi.<br>**EX-02:** Phiên hết hạn → job Chờ phiên.<br>**EX-03:** Hết hạn mức (`QUOTA_EXCEEDED`) → dừng phần chưa tải, giữ phần đã tải, không tự thử lại.<br>**EX-04:** CQT giới hạn truy cập (`LIMIT`) → chờ theo bảng 4.2 (B4).<br>**EX-05:** Hóa đơn thiếu MST người bán hoặc số hóa đơn → từ chối riêng, ghi log, tiếp tục. |
| **Hậu điều kiện** | Bản ghi hóa đơn mới hoặc bản ghi hiện có được cập nhật trong phạm vi SYNC. `nkekhai` chỉ gán cho hóa đơn mới; hóa đơn đã tồn tại giữ nguyên `nkekhai`. Dữ liệu người dùng/nghiệp vụ được giữ nguyên. |
| **Quy tắc nghiệp vụ** | SYNC-BR-003, SYNC-BR-004, SYNC-BR-005, SYNC-BR-006, SYNC-BR-010, SYNC-BR-011, SYNC-BR-012, SYNC-BR-013, SYNC-BR-015, SYNC-BR-016 |
| **Tiêu chí chấp nhận** | Theo SYNC-AC-003, gồm: đồng bộ lại không tạo hóa đơn trùng; bảo toàn dữ liệu INVOIC; kết quả chunk công bố ngay; chunk lỗi không làm mất chunk khác; checkpoint không vượt chunk lỗi; thủ công không cập nhật `last_sync_date`; hạn mức một lần mỗi hóa đơn mới; hóa đơn thường và MTT cùng pipeline; lưu liên kết hóa đơn; gán `nkekhai` cho hóa đơn mới; đồng bộ lại không ghi đè `nkekhai` đã có; đồng bộ lại không bổ sung `nkekhai` đang trống; hóa đơn mới thiếu trường ngày căn cứ thì không suy đoán; từ chối riêng hóa đơn thiếu định danh; hết hạn mức dừng phần chưa tải; phiên hết hạn thì Chờ phiên. |

#### SYNC-FR-004: Đồng bộ chi tiết và XML hóa đơn theo pipeline

| **Thuộc tính** | **Mô tả chi tiết** |
|---|---|
| **Mã chức năng** | SYNC-FR-004 |
| **Tên chức năng** | Đồng bộ chi tiết và XML hóa đơn theo pipeline |
| **Mô tả** | Tải và lưu chi tiết dòng hàng và XML cho các hóa đơn đã được xác định ở pha danh sách/tiêu đề của job theo khoảng ngày. Kết quả từng loại tài nguyên ghi độc lập. |
| **Trigger** | Pha danh sách/tiêu đề của chunk đã xác định tập hóa đơn. |
| **Vai trò** | Hệ thống (Worker). |
| **Tiền điều kiện** | Có danh sách hóa đơn từ FR-003; phiên CQT hợp lệ; còn hạn mức. |
| **Luồng chính** | **Bước 1:** Tiếp nhận danh sách hóa đơn thuộc chunk; không mở rộng sang hóa đơn ngoài kết quả chunk.<br>**Bước 2:** Với từng hóa đơn, lấy chi tiết dòng hàng và XML theo khả năng CQT.<br>**Bước 3:** Lưu chi tiết và XML gốc vào vùng nguồn do SYNC quản lý.<br>**Bước 4:** Theo dõi trạng thái riêng từng hóa đơn và từng loại tài nguyên; một loại thành công không suy ra loại còn lại thành công.<br>**Bước 5:** Không ghi đè nhãn, ghi chú, tệp đính kèm, PDF nhà cung cấp, `hide_status`.<br>**Bước 6:** Áp dụng hạn mức theo SYNC-BR-006. Hết hạn mức thì dừng phần chưa tải, giữ phần đã tải, không tự thử lại.<br>**Bước 7:** Áp dụng phân loại và thử lại theo SYNC-BR-011. Lỗi một chunk/pha không làm mất dữ liệu đã commit ở chunk/pha khác.<br>**Bước 8:** Chunk hoàn tất thì ghi kết quả và cập nhật checkpoint tự động theo SYNC-BR-005. Sau commit, phát event theo SYNC-BR-012. |
| **Luồng thay thế** | **AF-01:** CQT không có XML → ghi nhận không có XML, không tự thử lại tài nguyên này. |
| **Luồng ngoại lệ** | **EX-01:** Tải chi tiết hoặc XML thất bại với một hóa đơn → ghi thất bại hóa đơn đó; giữ dữ liệu đã tải thành công.<br>**EX-02:** Phiên hết hạn → job Chờ phiên.<br>**EX-03:** Hết hạn mức → theo SYNC-BR-006. |
| **Hậu điều kiện** | Chi tiết và XML được lưu khi CQT cung cấp thành công. Có thống kê hóa đơn thiếu chi tiết, thiếu XML, không tải được. |
| **Quy tắc nghiệp vụ** | SYNC-BR-002, SYNC-BR-003, SYNC-BR-004, SYNC-BR-005, SYNC-BR-006, SYNC-BR-010, SYNC-BR-011, SYNC-BR-012, SYNC-BR-013, SYNC-BR-015, SYNC-BR-016 |
| **Tiêu chí chấp nhận** | Theo SYNC-AC-004: trạng thái riêng cho chi tiết và XML; ghi nhận thiếu chi tiết, thiếu XML, không tải được khi job kết thúc; hết hạn mức dừng phần chưa tải; không ghi đè dữ liệu người dùng và PDF nhà cung cấp. |

#### SYNC-FR-005: Đồng bộ bổ sung dữ liệu hóa đơn

| **Thuộc tính** | **Mô tả chi tiết** |
|---|---|
| **Mã chức năng** | SYNC-FR-005 |
| **Tên chức năng** | Đồng bộ bổ sung dữ liệu hóa đơn |
| **Mô tả** | Tải bổ sung chi tiết hoặc XML cho tập hóa đơn được chỉ định bằng bộ khóa, ưu tiên cao nhất. Không truy vấn lại danh sách/tiêu đề và không mở rộng tập yêu cầu. PDF nhà cung cấp thuộc INVOIC. |
| **Trigger** | INVOIC gửi yêu cầu bổ sung (qua FR-001) sau khi xác định hóa đơn thiếu chi tiết hoặc XML. |
| **Vai trò** | Hệ thống (Worker). |
| **Tiền điều kiện** | INVOIC đã xác định hóa đơn thiếu và đã kiểm tra quyền; tài khoản có phiên hợp lệ. |
| **Luồng chính** | **Bước 1:** Đưa job bổ sung vào hàng đợi ưu tiên cao nhất; flow đang bận thì giữ hàng đợi, không bỏ lượt như job tự động.<br>**Bước 2:** Lấy phiên hợp lệ qua TAXACC.<br>**Bước 3:** Với từng bộ khóa, chỉ tải loại tài nguyên được yêu cầu.<br>**Bước 4:** Không truy vấn lại danh sách/tiêu đề, không mở rộng tập khóa, không tải loại tài nguyên ngoài yêu cầu.<br>**Bước 5:** Lưu tài nguyên vào vùng nguồn; không ghi đè dữ liệu người dùng/nghiệp vụ, gồm PDF nhà cung cấp. Không gán hay ghi đè `nkekhai` của hóa đơn đã tồn tại.<br>**Bước 6:** Cập nhật kết quả riêng từng hóa đơn: thành công, thất bại kèm nguyên nhân, hoặc không có tài nguyên.<br>**Bước 7:** CQT không có XML → ghi nhận không có XML, không tự thử lại.<br>**Bước 8:** Áp dụng phiên, hạn mức, retry theo SYNC-BR-006, SYNC-BR-010, SYNC-BR-011.<br>**Bước 9:** Sau commit, phát event theo SYNC-BR-012; ghi lịch sử theo SYNC-BR-013, SYNC-BR-015, SYNC-BR-016. |
| **Luồng thay thế** | **AF-01:** Yêu cầu nhiều hóa đơn → xử lý từng hóa đơn, trạng thái riêng từng dòng. |
| **Luồng ngoại lệ** | **EX-01:** Phiên hết hạn → job Chờ phiên; INVOIC chỉ hiển thị hướng dẫn.<br>**EX-02:** Đồng bộ lỗi → trạng thái thất bại cho hóa đơn đó.<br>**EX-03:** CQT không có XML → ghi nhận không có tệp, không thử lại.<br>**EX-04:** Hết hạn mức → theo SYNC-BR-006. |
| **Hậu điều kiện** | Chỉ tài nguyên được yêu cầu của tập khóa chỉ định được cập nhật; trạng thái từng hóa đơn truy vấn được. |
| **Quy tắc nghiệp vụ** | SYNC-BR-002, SYNC-BR-003, SYNC-BR-004, SYNC-BR-005, SYNC-BR-006, SYNC-BR-010, SYNC-BR-011, SYNC-BR-012, SYNC-BR-013, SYNC-BR-015, SYNC-BR-016 |
| **Tiêu chí chấp nhận** | Theo SYNC-AC-005: ưu tiên cao nhất; chỉ xử lý tập khóa yêu cầu; chỉ tải loại tài nguyên yêu cầu; trạng thái riêng từng hóa đơn; lỗi một hóa đơn không dừng hóa đơn khác; CQT không có XML được ghi nhận; Chờ phiên khi phiên hết hạn; không ghi đè dữ liệu module khác; không tự tải PDF nhà cung cấp; ghi lịch sử và phát event sau khi lưu. |

### 2.3. SYNC-UC-003 – Đồng bộ dữ liệu thông báo 04/SS

#### SYNC-FR-006: Đồng bộ dữ liệu thông báo 04/SS

| **Thuộc tính** | **Mô tả chi tiết** |
|---|---|
| **Mã chức năng** | SYNC-FR-006 |
| **Tên chức năng** | Đồng bộ dữ liệu thông báo 04/SS |
| **Mô tả** | Lấy và lưu dữ liệu thông báo 04/SS từ CQT vào vùng nguồn phục vụ TBSS; chống trùng; giữ XML gốc. SYNC không liên kết hóa đơn. |
| **Trigger** | (1) Thủ công: TBSS gọi SYNC theo yêu cầu người dùng (FR-001).<br>(2) Tự động: sau khi job hóa đơn của tài khoản hoàn tất hoặc hoàn tất một phần (FR-008, FR-002). |
| **Vai trò** | Hệ thống (Worker). |
| **Tiền điều kiện** | Job 04/SS đã tiếp nhận; tài khoản có phiên hợp lệ. Thủ công: TBSS đã kiểm tra điều kiện nghiệp vụ trước khi gọi. |
| **Luồng chính** | **Bước 1:** Lấy phiên hợp lệ qua TAXACC.<br>**Bước 2:** Gọi CQT lấy danh sách thông báo 04/SS trong khoảng thời gian của job.<br>**Bước 3:** Với từng thông báo, lấy toàn văn XML: MST gửi 04/SS, danh sách hóa đơn (`dshdon`), trạng thái phản hồi CQT.<br>**Bước 4:** Kiểm tra trùng theo khóa MST người bán + mã thông báo.<br>**Bước 5:** Chưa tồn tại thì lưu bản ghi và XML gốc. Đã tồn tại thì không tạo trùng; cập nhật trạng thái CQT nếu nguồn đổi.<br>**Bước 6:** Không liên kết hóa đơn theo bộ khóa trong dữ liệu 04/SS.<br>**Bước 7:** Ghi kết quả từng thông báo; lỗi XML một thông báo không dừng các thông báo còn lại.<br>**Bước 8:** Áp dụng phiên và retry theo SYNC-BR-010, SYNC-BR-011. Sau commit, phát event cho TBSS theo SYNC-BR-012. |
| **Luồng thay thế** | **AF-01:** Thông báo đã tồn tại → không tạo trùng; cập nhật trạng thái CQT nếu đổi. |
| **Luồng ngoại lệ** | **EX-01:** XML một thông báo lỗi hoặc không đọc được → ghi lỗi thông báo đó, tiếp tục.<br>**EX-02:** Phiên hết hạn → job Chờ phiên.<br>**EX-03:** CQT lỗi, timeout → retry theo bảng 4.2. |
| **Hậu điều kiện** | Thông báo thô và XML gốc được lưu, truy xuất được; event đã phát sau commit. Số lượng 04/SS không tính vào hạn mức hóa đơn. |
| **Quy tắc nghiệp vụ** | SYNC-BR-009, SYNC-BR-010, SYNC-BR-011, SYNC-BR-012, SYNC-BR-013, SYNC-BR-015, SYNC-BR-016 |
| **Tiêu chí chấp nhận** | Theo SYNC-AC-006: lưu thông báo lấy được; đồng bộ lại không tạo trùng; XML gốc nguyên vẹn và truy xuất được; lỗi một thông báo không làm mất thông báo khác; Chờ phiên khi phiên hết hạn; retry khi CQT lỗi hoặc timeout; phát event cho TBSS sau khi lưu; 04/SS tự động chỉ chạy sau job hóa đơn đạt điều kiện. |

### 2.4. SYNC-UC-004 – Quản lý cấu hình và lịch đồng bộ

#### SYNC-FR-007: Quản lý cấu hình đồng bộ theo đối tượng

| **Thuộc tính** | **Mô tả chi tiết** |
|---|---|
| **Mã chức năng** | SYNC-FR-007 |
| **Tên chức năng** | Quản lý cấu hình đồng bộ theo đối tượng |
| **Mô tả** | Admin SYNC cấu hình đồng bộ tự động riêng cho từng đối tượng (hóa đơn, 04/SS, …). Cấu hình là căn cứ để Scheduler tạo job. Cờ bật luồng và ngày bắt đầu theo tài khoản do TAXACC quản lý. |
| **Trigger** | Admin SYNC mở màn hình Cấu hình đồng bộ. |
| **Vai trò** | Admin SYNC. |
| **Tiền điều kiện** | Người dùng có quyền Admin SYNC. |
| **Luồng chính** | **Bước 1:** Kiểm tra quyền Admin SYNC.<br>**Bước 2:** Hiển thị danh sách cấu hình hiện tại theo đối tượng.<br>**Bước 3:** Admin thêm mới hoặc sửa cấu hình.<br>**Bước 4:** Kiểm tra tham số bắt buộc và giá trị hợp lệ.<br>**Bước 5:** Chỉ ghi nhận khi lưu thành công; lưu thất bại thì giữ cấu hình đã lưu trước đó.<br>**Bước 6:** Scheduler dùng cấu hình đã lưu từ lần lập lịch kế tiếp.<br>**Bước 7:** Không đổi tài khoản CQT, cờ bật luồng hoặc ngày bắt đầu luồng thuộc TAXACC; không tự hủy job đang chạy. |
| **Luồng thay thế** | **AF-01:** Tắt đồng bộ tự động → Scheduler không tạo job tự động cho đối tượng đó.<br>**AF-02:** Đóng màn hình trước khi lưu → không ghi nhận thay đổi. |
| **Luồng ngoại lệ** | **EX-01:** Không có quyền Admin SYNC → từ chối xem hoặc sửa.<br>**EX-02:** Thiếu tham số bắt buộc hoặc giá trị không hợp lệ → từ chối lưu, nêu nguyên nhân.<br>**EX-03:** Lưu thất bại → giữ cấu hình đã lưu trước đó. |
| **Hậu điều kiện** | Cấu hình từng đối tượng được lưu độc lập. Không đổi cấu hình TAXACC; job đang chạy không bị hủy. |
| **Quy tắc nghiệp vụ** | SYNC-BR-007, SYNC-BR-013, SYNC-BR-014 |
| **Tiêu chí chấp nhận** | Theo SYNC-AC-007: cấu hình độc lập từng đối tượng; chỉ Admin SYNC xem và sửa; đủ tham số mới lưu; thiếu tham số bị từ chối; tắt cấu hình thì không tạo job tự động; không đổi cấu hình luồng TAXACC; không hủy job đang chạy; đóng trước khi lưu thì không ghi nhận. |

##### Đặc tả giao diện

| **Tham số** | **Kiểu dữ liệu** | **Bắt buộc** | **Ý nghĩa** |
|---|---|---|---|
| Đối tượng đồng bộ | Select | Có | Chọn loại dữ liệu: hóa đơn, 04/SS, … |
| Bật đồng bộ tự động | Boolean | Có | Cho phép Scheduler tạo job cho đối tượng |
| Chu kỳ đồng bộ | Select/Number | Có | Khoảng thời gian giữa các lần chạy |
| Đơn vị | Select | Có | Ngày / Giờ / Phút |
| Thời gian bắt đầu chạy | Time | Có | Thời điểm trong ngày bắt đầu lịch chạy tự động |
| Cửa sổ quét lùi | Number (ngày) | Có | Số ngày quét lại trước checkpoint |

#### SYNC-FR-008: Lập lịch và khởi tạo yêu cầu đồng bộ tự động

| **Thuộc tính** | **Mô tả chi tiết** |
|---|---|
| **Mã chức năng** | SYNC-FR-008 |
| **Tên chức năng** | Lập lịch và khởi tạo yêu cầu đồng bộ tự động |
| **Mô tả** | Scheduler tạo yêu cầu tự động theo cấu hình của từng đối tượng (FR-007). Chỉ lấy tài khoản còn phiên hợp lệ và có luồng đang bật. |
| **Trigger** | Đến thời điểm chạy theo thời gian bắt đầu và chu kỳ của đối tượng; hoặc job hóa đơn hoàn tất / hoàn tất một phần (để kích hoạt 04/SS). |
| **Vai trò** | Hệ thống. |
| **Tiền điều kiện** | Đối tượng có bật đồng bộ tự động. |
| **Luồng chính** | **Bước 1:** Đến thời điểm chạy, Scheduler đọc cấu hình đã lưu.<br>**Bước 2:** Đối tượng tắt → không tạo yêu cầu.<br>**Bước 3:** Đối tượng bật → lấy từ TAXACC tài khoản có phiên hợp lệ và luồng đang bật, gồm cả tài khoản đang ẩn.<br>**Bước 4:** Lần đầu lấy mốc từ ngày bắt đầu luồng; lần sau theo `last_sync_date` đúng tài khoản/luồng/pha, lùi theo cửa sổ quét lùi.<br>**Bước 5:** Gửi từng yêu cầu qua FR-002. Gửi yêu cầu không đồng nghĩa job chắc chắn được tạo; ghi nhận tiếp nhận hoặc bỏ lượt.<br>**Bước 6:** Job hóa đơn Hoàn tất hoặc Hoàn tất một phần → phát sinh yêu cầu 04/SS qua FR-002, không chờ chu kỳ định kỳ tiếp theo của 04/SS.<br>**Bước 7:** Không tự bật luồng, đổi ngày bắt đầu hoặc sửa cấu hình TAXACC. |
| **Luồng thay thế** | **AF-01:** Luồng đang có job chạy hoặc đang chờ → bỏ lượt tự động theo FR-002. |
| **Luồng ngoại lệ** | **EX-01:** Đối tượng tắt → không tạo job.<br>**EX-02:** Không lấy được tài khoản hoặc cấu hình luồng từ TAXACC → ghi lỗi, không tạo job, chờ lượt sau.<br>**EX-03:** Tài khoản không có phiên hợp lệ hoặc luồng không bật → không tạo job cho tài khoản/luồng đó.<br>**EX-04:** Job hóa đơn thất bại hoàn toàn hoặc chưa kết thúc → không kích hoạt 04/SS theo job đó. |
| **Hậu điều kiện** | Yêu cầu tự động được gửi tiếp nhận khi đủ điều kiện; lịch sử ghi theo trigger. |
| **Quy tắc nghiệp vụ** | SYNC-BR-002, SYNC-BR-005, SYNC-BR-007, SYNC-BR-010, SYNC-BR-013, SYNC-BR-015, SYNC-BR-016 |
| **Tiêu chí chấp nhận** | Theo SYNC-AC-008: thời gian chạy và chu kỳ lấy từ cấu hình đối tượng; chỉ lập lịch cho luồng đang bật; tài khoản ẩn vẫn xử lý nếu đủ điều kiện; lần đầu theo ngày bắt đầu luồng; lần sau theo `last_sync_date` trừ cửa sổ quét lùi; 04/SS chỉ sau job hóa đơn hoàn tất hoặc hoàn tất một phần; bỏ lượt khi luồng đang có job; ghi lỗi khi không lấy được dữ liệu TAXACC; không tạo job khi không có phiên hợp lệ. |

#### SYNC-FR-009: Bù đồng bộ khi thay đổi cấu hình luồng

| **Thuộc tính** | **Mô tả chi tiết** |
|---|---|
| **Mã chức năng** | SYNC-FR-009 |
| **Tên chức năng** | Bù đồng bộ khi thay đổi cấu hình luồng |
| **Mô tả** | Khi TAXACC xác nhận cấu hình luồng thay đổi, SYNC xem xét và tạo job bù theo phạm vi xác định. TAXACC sở hữu cấu hình; SYNC không thay đổi cấu hình đó. |
| **Trigger** | TAXACC thông báo thay đổi cấu hình đã lưu (bật luồng, lùi ngày bắt đầu về trước mốc đã xử lý). |
| **Vai trò** | Hệ thống. |
| **Tiền điều kiện** | Cấu hình mới đã được TAXACC lưu thành công. |
| **Luồng chính** | **Bước 1:** Nhận thông báo thay đổi; không tự sửa cấu hình TAXACC.<br>**Bước 2:** Xác định thay đổi có mở rộng phạm vi dữ liệu cần đồng bộ hay không.<br>**Bước 3:** Bật luồng: khoảng bù từ `last_sync_date` đến ngày hiện tại.<br>**Bước 4:** Lùi ngày bắt đầu về trước: khoảng bổ sung từ ngày bắt đầu mới đến ngày ngay trước ngày bắt đầu cũ.<br>**Bước 5:** Không mở rộng khoảng dữ liệu → không tạo job bù.<br>**Bước 6:** Có khoảng cần bù → tạo yêu cầu bù, phương thức Thủ công, tiếp nhận theo FR-001. Luồng đang bận thì giữ hàng đợi, không bỏ lượt như job tự động.<br>**Bước 7:** Luồng khả dụng thì job bù chạy theo thứ tự ưu tiên hàng đợi; giữ nguyên khoảng ngày đã xác định. |
| **Luồng thay thế** | **AF-01:** Thay đổi không mở rộng khoảng dữ liệu → không tạo job bù. |
| **Hậu điều kiện** | Job bù được tạo nếu có khoảng cần bù. Cấu hình TAXACC không đổi. |
| **Quy tắc nghiệp vụ** | SYNC-BR-002, SYNC-BR-005, SYNC-BR-008, SYNC-BR-013, SYNC-BR-015, SYNC-BR-016 |
| **Tiêu chí chấp nhận** | Theo SYNC-AC-009: bật lại luồng thì tạo job bù; lùi ngày bắt đầu về trước mốc đã xử lý thì tạo job bù; không mở rộng khoảng thì không tạo job; SYNC không sửa cấu hình TAXACC; job bù ghi phương thức Thủ công; luồng bận vẫn giữ hàng đợi; luồng khả dụng thì xử lý theo ưu tiên hàng đợi. |

### 2.5. SYNC-UC-005 – Theo dõi và xử lý lỗi đồng bộ

#### SYNC-FR-010: Tra cứu lịch sử và nhật ký đồng bộ

| **Thuộc tính** | **Mô tả chi tiết** |
|---|---|
| **Mã chức năng** | SYNC-FR-010 |
| **Tên chức năng** | Tra cứu lịch sử và nhật ký đồng bộ |
| **Mô tả** | Tra cứu lịch sử theo tài khoản, đối tượng, phương thức, thời gian; xem trigger, chunk, pha, trạng thái, tiến độ, nguyên nhân lỗi. Admin SYNC xem toàn hệ thống. Chức năng này không tạo lại job và không retry. |
| **Trigger** | Người dùng mở màn hình Lịch sử đồng bộ. |
| **Vai trò** | Admin SYNC, Agent, kế toán viên (theo phạm vi tài khoản được gán). |
| **Luồng chính** | **Bước 1:** Kiểm tra quyền và phạm vi tài khoản.<br>**Bước 2:** Hiển thị danh sách theo bộ lọc; đổi bộ lọc hoặc phân trang không tạo job mới.<br>**Bước 3:** Gom theo từng trigger: thời điểm, phương thức, người yêu cầu/nguồn, khoảng ngày, trạng thái tổng hợp.<br>**Bước 4:** Chọn trigger để xem chunk và pha: khoảng ngày, trạng thái, số lượng/kết quả, mã lỗi, nguyên nhân.<br>**Bước 5:** Thống kê theo loại job: chunk thành công/lỗi/đang chạy; hóa đơn tổng, mới, tải thành công; thiếu chi tiết, thiếu XML, không tải được.<br>**Bước 6:** Hiển thị lỗi theo mã, nhóm, nguyên nhân, thời điểm, số lần thử; không hiển thị mật khẩu/token. |
| **Luồng thay thế** | **AF-01:** Đổi bộ lọc hoặc phân trang → tải lại dữ liệu, không phát sinh yêu cầu đồng bộ. |
| **Luồng ngoại lệ** | **EX-01:** Không có bản ghi → danh sách rỗng.<br>**EX-02:** Không có quyền hoặc ngoài phạm vi → từ chối.<br>**EX-03:** Khoảng thời gian không hợp lệ → báo lỗi, không truy vấn.<br>**EX-04:** Truy vấn thất bại → báo không tải được; không đổi trạng thái job. |
| **Hậu điều kiện** | Không thay đổi dữ liệu hoặc trạng thái job. |
| **Quy tắc nghiệp vụ** | SYNC-BR-013, SYNC-BR-014, SYNC-BR-015, SYNC-BR-016 |
| **Tiêu chí chấp nhận** | Theo SYNC-AC-010: lọc theo tài khoản, đối tượng, phương thức, khoảng thời gian; khoảng thời gian không hợp lệ bị từ chối; mỗi yêu cầu là một trigger; kết quả ở cấp chunk và pha; không kết luận thành công chỉ vì một chunk thành công; Agent/kế toán viên chỉ xem tài khoản được gán; Admin xem toàn hệ thống; lỗi hiển thị được; nhật ký không chứa mật khẩu/token; đổi bộ lọc không tạo job; danh sách rỗng khi không có bản ghi; không tải được thì thông báo và cho phép tải lại. |

##### Đặc tả giao diện – Bộ lọc

| **Tên trường** | **Mô tả** | **Kiểu dữ liệu** | **Bắt buộc** | **Giá trị hợp lệ** |
|---|---|---|---|---|
| Tài khoản | Tài khoản CQT | Select | Có | Theo phạm vi phân quyền |
| Đối tượng | Loại dữ liệu đồng bộ | Select | Có | Hóa đơn bán ra, mua vào (thường/MTT), bổ sung chi tiết/XML, 04/SS |
| Phương thức | Kiểu kích hoạt | Select | Không | Tự động / Thủ công |
| Từ ngày | Ngày bắt đầu tra cứu | Date | Không | Không lớn hơn Đến ngày |
| Đến ngày | Ngày kết thúc tra cứu | Date | Không | Không nhỏ hơn Từ ngày |

##### Thông tin lịch sử và chi tiết

| **Nhóm** | **Trường** | **Mô tả** |
|---|---|---|
| Trigger | Thời điểm, phương thức, người yêu cầu, khoảng ngày yêu cầu | Thông tin yêu cầu tổng thể |
| Trigger | Trạng thái tổng hợp, tổng kết | Số chunk thành công/lỗi/đang chạy; số hóa đơn tổng, tải thành công, mới; thống kê thiếu chi tiết/XML/không tải được |
| Chunk | Khoảng ngày chunk | Tối đa 31 ngày lịch |
| Chunk/pha | Pha, trạng thái, kết quả/số lượng, nguyên nhân lỗi | Mã lỗi và thông tin hiển thị được cho người dùng |

---

## 3. Yêu cầu phi chức năng

| **Mã** | **Yêu cầu / ràng buộc** | **Phạm vi áp dụng** |
|---|---|---|
| NFR-01 | Tiếp nhận yêu cầu trả mã job ngay, không chờ batch hoàn tất. Mục tiêu ưu tiên đồng bộ chi tiết một hóa đơn ≤ 5 giây (theo INVOIC NFR-01); chỉ tiêu cho các tác vụ khác chưa xác định. | FR-001, FR-005 |
| NFR-02 | Chạy lại, retry, event lặp không tạo bản ghi trùng; job gián đoạn chạy tiếp được, không bỏ sót phần chưa xử lý. | FR-003 đến FR-006, FR-009 |
| NFR-03 | Lỗi một chunk không làm mất kết quả chunk khác; checkpoint không nhảy qua chunk lỗi. | FR-003, FR-004 |
| NFR-04 | Có cơ chế giới hạn đồng thời, khóa phiên, khóa chunk, throttle khi gọi Cổng HĐĐT | FR-003 đến FR-006 |
| NFR-05 | Quyền truy cập kiểm tra phía server theo vai trò và phạm vi tài khoản, không chỉ ẩn thao tác trên giao diện. | FR-001, FR-007, FR-010 |
| NFR-06 | Không ghi mật khẩu, token vào log; có log theo trigger, đối tượng, chunk, pha. | Toàn module |
| NFR-07 | Truy vấn lịch sử phân trang, đối chiếu bộ khóa dùng truy vấn có chỉ mục. | FR-003, FR-006, FR-010 |
| NFR-08 | Thông báo lỗi rõ nguyên nhân bằng tiếng Việt; hỗ trợ Chrome, Firefox bản ổn định gần nhất (màn Cấu hình, Lịch sử). | FR-007, FR-010 |

---

## 4. Ghi chú trạng thái và chính sách lỗi

### 4.1. Trạng thái job

| **Trạng thái** | **Ý nghĩa** | **Chuyển tới** |
|---|---|---|
| Đã tiếp nhận | Đã tạo, chờ hàng đợi | Đang chạy |
| Đang chạy | Worker đang thực thi | Chờ phiên, Chờ thử lại, Hoàn tất, Hoàn tất một phần, Thất bại |
| Chờ phiên | Phiên CQT hết hạn, chờ TAXACC có phiên hợp lệ | Đang chạy, Thất bại |
| Chờ thử lại | Lỗi tạm thời, chờ lượt retry | Đang chạy, Thất bại |
| Hoàn tất | Mọi chunk/pha thành công | (kết thúc) |
| Hoàn tất một phần | Có chunk thành công và có chunk lỗi hoặc chưa xong | (kết thúc) |
| Thất bại | Không có chunk thành công hoặc hết lượt thử lại | (kết thúc) |

### 4.2. Chính sách thử lại

| **Mã** | **Loại lỗi** | **Tự động thử lại** | **Cách xử lý** |
|---|---|---|---|
| B1 | Lỗi kết nối tạm thời, timeout, 5xx | Có, tối đa 3 lần | Quét lại sau 5 phút |
| B2 | CQT trả sai loại dữ liệu | Có, tối đa 3 lần | Xếp cùng nhóm B1 |
| B3 | Lỗi phiên/token hết hạn | Chỉ sau khi có phiên hợp lệ | Job Chờ phiên; TAXACC xử lý đăng nhập; có phiên thì quét lại với bộ đếm mới; thất bại giữ trạng thái lỗi |
| B4 | CQT giới hạn truy cập (`LIMIT`) | Có điều kiện | Chờ theo thời gian CQT trả về; không có thì dùng tham số Admin SYNC |
| B5 | Hết hạn mức (`QUOTA_EXCEEDED`) | Không | Dừng, giữ dữ liệu đã tải; lượt kế tiếp tiếp tục khi có thêm hạn mức |
| B6 | Lỗi nội bộ xử lý/lưu dữ liệu | Không tự động | Ghi log, hiển thị lỗi, thử lại thủ công nếu đủ điều kiện |
| B7 | Dữ liệu hóa đơn không hợp lệ (thiếu MST người bán hoặc số hóa đơn) | Không | Từ chối hóa đơn đó, ghi log, tiếp tục các hóa đơn khác |

### 4.3. Quy ước tích hợp

- **API tạo yêu cầu (module nghiệp vụ → SYNC):** FR-001. Trả mã job hoặc lỗi.
- **API trạng thái (SYNC → module nghiệp vụ):** trả trạng thái job, tiến độ chunk/pha, trạng thái từng hóa đơn (job bổ sung), thống kê thiếu chi tiết, thiếu XML, không tải được, nguyên nhân lỗi. Module nghiệp vụ hiển thị; SYNC không hiển thị trên giao diện nghiệp vụ.
- **Event (SYNC → RISK, TBSS):** SYNC-BR-012. Phát sau commit, mang định danh và metadata. INVOIC không phát sự kiện liên kết 04/SS.
- **API TAXACC (SYNC → TAXACC):** lấy phiên hợp lệ, danh sách tài khoản và cấu hình luồng; nhận thông báo thay đổi cấu hình (FR-009).

---
