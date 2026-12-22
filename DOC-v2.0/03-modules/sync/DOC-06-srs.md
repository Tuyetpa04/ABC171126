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
| **SYNC-FR-001** | Tiếp nhận yêu cầu đồng bộ thủ công | Tiếp nhận yêu cầu do module nghiệp vụ gửi sau thao tác của người dùng; kiểm tra cấu trúc và điều kiện kỹ thuật, kiểm tra trùng lặp, tạo job và trả mã job cùng trạng thái tiếp nhận. | Must | SYNC-UC-001; SYNC-BR-001, SYNC-BR-002, SYNC-BR-014, SYNC-BR-016, SYNC-BR-017 |
| **SYNC-FR-002** | Tiếp nhận yêu cầu đồng bộ tự động | Tiếp nhận yêu cầu do Scheduler hoặc tác nhân hệ thống phát sinh; kiểm tra kỹ thuật và trùng lặp, tạo job tự động hoặc ghi nhận lượt bị bỏ theo chính sách điều phối. | Must | SYNC-UC-001; SYNC-BR-001, SYNC-BR-002, SYNC-BR-014, SYNC-BR-016, SYNC-BR-017 |
| **SYNC-FR-003** | Đồng bộ danh sách và thông tin hóa đơn | Truy vấn danh sách/tiêu đề hóa đơn từ CQT theo luồng và khoảng ngày; phân trang, phân tích, chuẩn hóa, định danh, chống trùng và lưu thông tin hóa đơn thuộc phạm vi SYNC quản lý. | Must | SYNC-UC-002; SYNC-BR-003, SYNC-BR-004, SYNC-BR-005, SYNC-BR-006, SYNC-BR-011, SYNC-BR-012, SYNC-BR-013, SYNC-BR-014, SYNC-BR-016, SYNC-BR-017 |
| **SYNC-FR-004** | Đồng bộ chi tiết và XML hóa đơn theo pipeline | Tải và lưu chi tiết dòng hàng, XML cho các hóa đơn đã được xác định trong pipeline đồng bộ theo khoảng ngày; ghi nhận kết quả độc lập theo hóa đơn và loại tài nguyên. | Must | SYNC-UC-002; SYNC-BR-002, SYNC-BR-003, SYNC-BR-004, SYNC-BR-005, SYNC-BR-006, SYNC-BR-011, SYNC-BR-012, SYNC-BR-013, SYNC-BR-014, SYNC-BR-016, SYNC-BR-017 |
| **SYNC-FR-005** | Đồng bộ bổ sung dữ liệu hóa đơn | Tải bổ sung riêng chi tiết hoặc XML cho tập hóa đơn được chỉ định bằng bộ khóa; không truy vấn lại danh sách/tiêu đề và không mở rộng sang hóa đơn ngoài tập yêu cầu. | Must | SYNC-UC-002; SYNC-BR-002, SYNC-BR-003, SYNC-BR-004, SYNC-BR-005, SYNC-BR-006, SYNC-BR-011, SYNC-BR-012, SYNC-BR-013, SYNC-BR-014, SYNC-BR-016, SYNC-BR-017 |
| **SYNC-FR-006** | Đồng bộ dữ liệu thông báo 04/SS | Lấy thông báo 04/SS từ CQT, lưu dữ liệu thông báo và XML gốc, chống trùng theo khóa thông báo, ghi nhận kết quả và phát sự kiện sau commit. | Must | SYNC-UC-003; SYNC-BR-010, SYNC-BR-011, SYNC-BR-012, SYNC-BR-013, SYNC-BR-014, SYNC-BR-016, SYNC-BR-017 |
| **SYNC-FR-007** | Quản lý cấu hình đồng bộ theo đối tượng | Cho phép Admin SYNC tạo, xem và cập nhật cấu hình lịch tự động độc lập theo từng đối tượng dữ liệu; không quản lý thay cấu hình tài khoản/luồng thuộc TAXACC. | Must | SYNC-UC-004; SYNC-BR-008, SYNC-BR-014, SYNC-BR-015 |
| **SYNC-FR-008** | Lập lịch và khởi tạo yêu cầu đồng bộ tự động | Scheduler căn cứ cấu hình đối tượng, điều kiện tài khoản/luồng do TAXACC cung cấp, ngày bắt đầu hoặc checkpoint để xác định phạm vi và gửi yêu cầu đồng bộ tự động. | Must | SYNC-UC-004; SYNC-BR-002, SYNC-BR-005, SYNC-BR-008, SYNC-BR-011, SYNC-BR-014, SYNC-BR-016, SYNC-BR-017 |
| **SYNC-FR-009** | Bù đồng bộ khi thay đổi cấu hình luồng | Tiếp nhận thông báo thay đổi cấu hình luồng đã lưu từ TAXACC; xác định khoảng dữ liệu phát sinh cần bù và tạo yêu cầu bù được xếp hàng theo chính sách yêu cầu thủ công. | Should | SYNC-UC-004; SYNC-BR-002, SYNC-BR-005, SYNC-BR-009, SYNC-BR-014, SYNC-BR-016, SYNC-BR-017 |
| **SYNC-FR-010** | Tra cứu lịch sử và nhật ký đồng bộ | Cho phép tra cứu lịch sử theo tài khoản, đối tượng, phương thức và thời gian; xem chi tiết trigger, chunk, pha, trạng thái, tiến độ và nguyên nhân lỗi theo phạm vi phân quyền. | Must | SYNC-UC-005; SYNC-BR-014, SYNC-BR-015, SYNC-BR-016, SYNC-BR-017 |

---

## 2. Đặc tả Chi tiết Yêu cầu Chức năng

### 2.1. SYNC-FR-001: Tiếp nhận yêu cầu đồng bộ thủ công

* **Mục tiêu:** Tiếp nhận yêu cầu đồng bộ do module nghiệp vụ gửi thay mặt người dùng; kiểm tra tính hợp lệ về mặt kỹ thuật, tạo job và phản hồi kết quả tiếp nhận mà không chờ job thực thi hoàn tất.

* **Đầu vào:**
  - Module nghiệp vụ gửi yêu cầu: INVOIC hoặc TBSS.
  - Thông tin người yêu cầu và vai trò do module gọi chuyển sang để ghi nhận.
  - Tài khoản CQT cần đồng bộ.
  - Flow/đối tượng dữ liệu cần đồng bộ: các luồng hóa đơn bán ra, mua vào, bán ra MTT, mua vào MTT hoặc 04/SS.
  - Tham số phạm vi tương ứng: khoảng ngày (ngày bắt đầu, ngày kết thúc) hoặc tập bộ khóa hóa đơn kèm loại tài nguyên cần lấy (chi tiết hoặc XML).
  - Thông tin phân loại yêu cầu và nguồn gọi để ghi nhận trigger.

* **Xử lý:**
  1. Tiếp nhận yêu cầu từ module nghiệp vụ và xác định pipeline, flow tương ứng.
  2. Kiểm tra pipeline/flow có được hỗ trợ; kiểm tra các tham số bắt buộc có mặt, đúng kiểu và phù hợp với loại yêu cầu.
  3. Không thực hiện thay module nghiệp vụ các kiểm tra điều kiện nghiệp vụ như quyền của người dùng trên MST, trạng thái bật luồng hoặc việc hóa đơn có thực sự thiếu dữ liệu.
  4. Kiểm tra yêu cầu trùng theo tổ hợp tài khoản + flow + khoảng ngày với job đang chạy hoặc đang chờ. Với yêu cầu bổ sung theo tập khóa, áp dụng cơ chế nhận diện/trùng lặp tương ứng của loại yêu cầu bổ sung.
  5. Nếu yêu cầu hợp lệ và không trùng, tạo job, ghi nhận một trigger với phương thức Thủ công và gắn mức ưu tiên theo loại yêu cầu.
  6. Nếu flow đang có job khác nhưng yêu cầu không trùng, đưa job mới vào hàng đợi; việc thực thi tuân theo giới hạn một job tại một thời điểm cho mỗi tài khoản + flow và chính sách ưu tiên tại SYNC-BR-002.
  7. Trả kết quả tiếp nhận ngay sau khi tạo job; không chờ Worker xử lý xong dữ liệu.

* **Đầu ra:**
  - Tiếp nhận thành công: mã job, trạng thái Đã tiếp nhận và xác nhận yêu cầu đã được đưa vào hàng đợi.
  - Bị từ chối: mã lỗi và nguyên nhân, không tạo job.
  - Yêu cầu trùng: thông tin job hiện có để module gọi phản hồi cho người dùng.
  - Trigger được ghi nhận để phục vụ tra cứu lịch sử.

### 2.2. SYNC-FR-002: Tiếp nhận yêu cầu đồng bộ tự động

* **Mục tiêu:** Tiếp nhận yêu cầu do Scheduler hoặc tác nhân tự động của hệ thống phát sinh, áp dụng chính sách kiểm tra và điều phối riêng cho yêu cầu tự động.

* **Đầu vào:**
  - Yêu cầu do Scheduler hoặc tác nhân tự động gửi.
  - Tài khoản CQT, flow/đối tượng dữ liệu và khoảng dữ liệu cần đồng bộ.
  - Loại trigger tự động, ví dụ lịch định kỳ hoặc kích hoạt 04/SS sau job hóa đơn.
  - Thông tin cần thiết để kiểm tra trùng lặp và ghi nhận nguồn phát sinh.

* **Xử lý:**
  1. Tiếp nhận yêu cầu tự động kèm thông tin loại trigger.
  2. Kiểm tra pipeline/flow được hỗ trợ và tính hợp lệ của các tham số kỹ thuật.
  3. Kiểm tra yêu cầu trùng theo tài khoản + flow + khoảng ngày với job đang chạy hoặc đang chờ.
  4. Nếu tài khoản + flow đang có job chạy hoặc đang chờ, bỏ lượt tự động hiện tại; không tạo thêm job chờ.
  5. Nếu không bận và yêu cầu không trùng, tạo job với phương thức Tự động và mức ưu tiên tự động.
  6. Ghi nhận lượt bị bỏ hoặc job được tạo trong lịch sử/nhật ký. Lượt tự động bị bỏ được xem xét lại ở lần Scheduler kích hoạt tiếp theo theo checkpoint; không tự chuyển lượt bị bỏ thành job chờ.
  7. Job bù từ thay đổi cấu hình luồng không đi qua chính sách bỏ lượt tự động; job bù được phân loại phương thức Thủ công và tiếp nhận theo SYNC-FR-001.

* **Đầu ra:**
  - Job tự động được tạo và đưa vào hàng đợi, kèm mã job/trạng thái nội bộ để theo dõi.
  - Hoặc kết quả bỏ lượt/từ chối kèm nguyên nhân được ghi nhận trong nhật ký.
  - Trigger tự động được ghi nhận với phương thức Tự động; không yêu cầu trả mã job cho người dùng cuối.

### 2.3. SYNC-FR-003: Đồng bộ danh sách và thông tin hóa đơn

* **Mục tiêu:** Lấy danh sách/tiêu đề hóa đơn từ CQT theo khoảng thời gian của job, chuẩn hóa và ghi nhận thông tin hóa đơn vào vùng dữ liệu do SYNC quản lý, bảo đảm định danh và chống trùng.

* **Đầu vào:**
  - Job hóa đơn đã được tiếp nhận và đến lượt thực thi.
  - Tài khoản CQT, flow hóa đơn và khoảng ngày cần đồng bộ.
  - Phiên kết nối CQT hợp lệ do TAXACC cung cấp.
  - Thông tin cấu hình/căn cứ xác định ngày kê khai được module liên quan cung cấp, nếu áp dụng.
  - Kết quả phân trang/danh sách hóa đơn trả về từ CQT.

* **Xử lý:**
  1. Lấy phiên CQT hợp lệ thông qua TAXACC; không tiếp nhận hoặc lưu thông tin xác thực thô.
  2. Chia khoảng ngày thành các chunk liên tiếp, mỗi chunk tối đa 31 ngày; thực hiện lần lượt từng chunk và truy vấn danh sách hóa đơn theo trang.
  3. Đọc và phân tích dữ liệu danh sách/tiêu đề; chuẩn hóa các trường cần thiết để ghi nhận hóa đơn.
  4. Xác định bộ khóa định danh hóa đơn gồm MST người bán (nbmst), mẫu số (khmshdon), ký hiệu (khhdon) và số hóa đơn (shdon). Hóa đơn thiếu MST người bán hoặc số hóa đơn bị từ chối riêng và ghi log lỗi; không làm dừng toàn bộ chunk.
  5. Đọc thông tin liên kết hóa đơn có trong dữ liệu nguồn; chuẩn hóa thông tin định danh hóa đơn liên quan và lưu quan hệ tương ứng. Nếu hóa đơn liên quan chưa tồn tại, vẫn lưu thông tin định danh/quan hệ để đối chiếu khi hóa đơn đó được đồng bộ sau.
  6. Xác định ngày kê khai theo căn cứ/cấu hình nghiệp vụ được cung cấp và chuẩn hóa giá trị ngày kê khai.
  7. Với hóa đơn chưa tồn tại theo bộ khóa, tạo bản ghi mới và ghi nhận ngày kê khai theo quy tắc nghiệp vụ. Với hóa đơn đã tồn tại, chỉ cập nhật các trường thuộc phạm vi SYNC quản lý; không tự điền, khôi phục hoặc ghi đè ngày kê khai hiện có của hóa đơn cũ.
  8. Không ghi đè dữ liệu người dùng/nghiệp vụ do module khác quản lý, gồm nhãn, ghi chú, tệp đính kèm, PDF nhà cung cấp, hide_status và kết quả RISK.
  9. Tính hạn mức theo hóa đơn mới dựa trên bộ khóa; một hóa đơn chỉ được tính một lần.
  10. Ghi nhận kết quả danh sách/tiêu đề theo từng chunk ngay khi hoàn tất. Với đồng bộ tự động, cập nhật checkpoint theo các chunk thành công liên tục; không vượt qua chunk lỗi. Đồng bộ thủ công không cập nhật last_sync_date.
  11. Tổng hợp kết quả của pha danh sách/tiêu đề và ghi nhận số hóa đơn mới, cập nhật, bị từ chối do dữ liệu không hợp lệ và lỗi truy vấn (nếu có).

* **Đầu ra:**
  - Bản ghi hóa đơn mới hoặc thông tin hóa đơn hiện có được cập nhật trong phạm vi dữ liệu SYNC quản lý.
  - Thông tin định danh và quan hệ hóa đơn liên quan được lưu khi có dữ liệu nguồn.
  - Ngày kê khai được ghi nhận cho hóa đơn mới theo quy tắc; dữ liệu ngày kê khai của hóa đơn đã tồn tại được bảo toàn.
  - Kết quả đồng bộ danh sách/tiêu đề theo chunk, gồm số lượng nhận được, tạo mới, cập nhật, bị từ chối và lỗi.
  - Checkpoint được cập nhật nếu đáp ứng điều kiện của đồng bộ tự động.

### 2.4. SYNC-FR-004: Đồng bộ chi tiết và XML hóa đơn theo pipeline

* **Mục tiêu:** Tải và lưu hai loại tài nguyên chi tiết dòng hàng và XML cho các hóa đơn được xác định trong pipeline đồng bộ theo khoảng ngày; theo dõi độc lập kết quả của từng tài nguyên.

* **Đầu vào:**
  - Job hóa đơn theo khoảng ngày đã hoàn tất pha lấy danh sách/tiêu đề.
  - Danh sách hóa đơn đã được định danh từ kết quả SYNC-FR-003, kèm bộ khóa và thông tin cần thiết để truy vấn tài nguyên.
  - Tài khoản/flow và phiên CQT hợp lệ do TAXACC cung cấp.
  - Hạn mức đồng bộ còn khả dụng.

* **Xử lý:**
  1. Tiếp nhận danh sách hóa đơn thuộc phạm vi chunk đã lấy được từ pha danh sách/tiêu đề; không tự mở rộng sang hóa đơn ngoài kết quả của chunk.
  2. Với từng hóa đơn, thực hiện lấy chi tiết dòng hàng và XML theo khả năng cung cấp của CQT.
  3. Lưu chi tiết dòng hàng vào vùng dữ liệu nguồn do SYNC quản lý; lưu XML gốc theo cơ chế lưu trữ của hệ thống.
  4. Theo dõi trạng thái riêng cho từng hóa đơn và từng loại tài nguyên (chi tiết, XML); việc một loại tài nguyên thành công không làm mất kết quả của loại còn lại.
  5. Không ghi đè dữ liệu người dùng/nghiệp vụ do module khác quản lý, đặc biệt là nhãn, ghi chú, tệp đính kèm, PDF nhà cung cấp và hide_status.
  6. Áp dụng hạn mức theo SYNC-BR-006. Khi hết hạn mức, dừng phần chưa tải, giữ dữ liệu đã tải thành công và không tự động thử lại phần bị dừng do hết hạn mức.
  7. Áp dụng chính sách phân loại và thử lại theo SYNC-BR-012; lỗi của một chunk/pha được ghi nhận riêng và không làm mất dữ liệu đã commit thành công ở chunk/pha khác.
  8. Khi chunk hoàn tất, ghi nhận kết quả chunk và cập nhật checkpoint tự động theo SYNC-BR-005. Sau khi dữ liệu commit thành công, phát event theo SYNC-BR-013.

* **Đầu ra:**
  - Dữ liệu chi tiết dòng hàng và XML được lưu theo từng hóa đơn khi CQT cung cấp thành công.
  - Trạng thái riêng theo từng hóa đơn/tài nguyên: thành công, thất bại kèm nguyên nhân hoặc không có tài nguyên.
  - Kết quả chunk/pha và thống kê hóa đơn thiếu chi tiết, thiếu XML hoặc không tải được.
  - Event được phát sau commit thành công theo quy tắc tích hợp.

### 2.5. SYNC-FR-005: Đồng bộ bổ sung dữ liệu hóa đơn

* **Mục tiêu:** Tải bổ sung một loại tài nguyên còn thiếu (chi tiết hoặc XML) cho tập hóa đơn được module nghiệp vụ chỉ định, không chạy lại toàn bộ pipeline lấy danh sách/tiêu đề.

* **Đầu vào:**
  - Job bổ sung đã được tiếp nhận qua SYNC-FR-001.
  - Tài khoản CQT và flow tương ứng.
  - Danh sách bộ khóa định danh hóa đơn cần bổ sung.
  - Loại tài nguyên được yêu cầu: chi tiết hoặc XML.
  - Phiên CQT hợp lệ do TAXACC cung cấp và hạn mức còn khả dụng.

* **Xử lý:**
  1. Đưa job bổ sung vào hàng đợi với mức ưu tiên cao nhất theo SYNC-BR-002; nếu flow đang bận, giữ job trong hàng đợi, không bỏ lượt như job tự động.
  2. Lấy phiên CQT hợp lệ thông qua TAXACC.
  3. Với từng bộ khóa trong tập yêu cầu, xác định hóa đơn tương ứng và chỉ tải loại tài nguyên được yêu cầu.
  4. Không truy vấn lại danh sách/tiêu đề, không tự mở rộng tập khóa và không tải loại tài nguyên không được yêu cầu.
  5. Lưu tài nguyên lấy được vào vùng dữ liệu nguồn của hóa đơn; không ghi đè dữ liệu người dùng/nghiệp vụ do module khác quản lý, gồm PDF nhà cung cấp.
  6. Cập nhật kết quả riêng theo từng hóa đơn: thành công, thất bại kèm nguyên nhân hoặc không có tài nguyên.
  7. Trường hợp CQT không có XML cho hóa đơn, ghi nhận trạng thái không có XML; không xem đây là lỗi cần tự động thử lại.
  8. Áp dụng chính sách phiên, hạn mức và retry theo SYNC-BR-006, SYNC-BR-011 và SYNC-BR-012.
  9. Sau khi dữ liệu được commit thành công, phát event theo SYNC-BR-013; ghi nhận kết quả job và lịch sử theo SYNC-BR-014, SYNC-BR-016, SYNC-BR-017.

* **Đầu ra:**
  - Tài nguyên được yêu cầu được lưu cho từng hóa đơn khi CQT cung cấp thành công.
  - Kết quả riêng theo từng hóa đơn và loại tài nguyên, gồm trạng thái thành công, thất bại kèm nguyên nhân hoặc không có tài nguyên.
  - Kết quả tổng hợp của job bổ sung và lịch sử có thể tra cứu.
  - Event sau commit đối với dữ liệu được ghi nhận thành công.

### 2.6. SYNC-FR-006: Đồng bộ dữ liệu thông báo 04/SS

* **Mục tiêu:** Lấy và lưu dữ liệu thông báo 04/SS từ CQT vào vùng dữ liệu nguồn phục vụ phân hệ TBSS, bảo đảm chống trùng và giữ được XML gốc.

* **Đầu vào:**
  - Job 04/SS đã được tiếp nhận theo phương thức thủ công hoặc tự động.
  - Tài khoản CQT và khoảng thời gian của job.
  - Phiên CQT hợp lệ do TAXACC cung cấp.
  - Danh sách thông báo 04/SS do CQT trả về.

* **Xử lý:**
  1. Lấy phiên CQT hợp lệ thông qua TAXACC.
  2. Gọi CQT lấy danh sách thông báo 04/SS trong khoảng thời gian của job.
  3. Với từng thông báo, lấy toàn văn XML và đọc các thông tin nguồn gồm MST gửi 04/SS, danh sách hóa đơn (dshdon) và trạng thái phản hồi CQT.
  4. Kiểm tra trùng theo khóa MST người bán + mã thông báo.
  5. Nếu thông báo chưa tồn tại, lưu bản ghi thông báo và XML gốc. Nếu đã tồn tại, không tạo bản ghi trùng; cập nhật trạng thái CQT khi dữ liệu nguồn có thay đổi.
  6. Không thực hiện liên kết hóa đơn theo bộ khóa hóa đơn trong dữ liệu 04/SS.
  7. Ghi nhận kết quả từng thông báo; lỗi XML của một thông báo không làm dừng xử lý các thông báo còn lại.
  8. Áp dụng chính sách phiên và retry theo SYNC-BR-011, SYNC-BR-012. Dữ liệu được commit thành công mới phát event cho TBSS theo SYNC-BR-013.

* **Đầu ra:**
  - Bản ghi thông báo 04/SS và XML gốc được lưu, truy xuất được.
  - Trạng thái CQT được cập nhật khi có thay đổi mà không tạo thông báo trùng.
  - Kết quả job gồm số thông báo nhận được, số thông báo lưu/cập nhật và số lỗi.
  - Event thông báo dữ liệu mới/cập nhật được phát cho TBSS sau commit thành công.

### 2.7. SYNC-FR-007: Quản lý cấu hình đồng bộ theo đối tượng

* **Mục tiêu:** Cho phép Admin SYNC quản lý cấu hình lịch đồng bộ tự động độc lập theo từng đối tượng dữ liệu; tách biệt cấu hình lịch của SYNC với cấu hình tài khoản/luồng thuộc TAXACC.

* **Đầu vào:**
  - Thao tác xem danh sách, thêm mới hoặc chỉnh sửa cấu hình của Admin SYNC.
  - Đối tượng đồng bộ (ví dụ hóa đơn, 04/SS).
  - Trạng thái bật/tắt đồng bộ tự động.
  - Chu kỳ đồng bộ và đơn vị chu kỳ (ngày/giờ/phút).
  - Thời gian bắt đầu chạy trong ngày.
  - Cửa sổ quét lùi tính theo ngày.

* **Xử lý:**
  1. Kiểm tra quyền Admin SYNC trước khi cho phép xem hoặc thay đổi cấu hình.
  2. Hiển thị danh sách cấu hình hiện tại theo từng đối tượng dữ liệu.
  3. Cho phép Admin SYNC thêm mới hoặc chỉnh sửa cấu hình của một đối tượng.
  4. Kiểm tra các tham số bắt buộc và giá trị hợp lệ trước khi lưu.
  5. Chỉ ghi nhận thay đổi khi lưu thành công; nếu lưu thất bại, giữ nguyên cấu hình đã lưu trước đó.
  6. Cấu hình đã lưu được Scheduler áp dụng từ lần lập lịch kế tiếp.
  7. Không cho phép chức năng này thay đổi tài khoản CQT, cờ bật luồng hoặc ngày bắt đầu luồng do TAXACC quản lý; thay đổi cấu hình lịch không tự hủy job đang chạy.

* **Đầu ra:**
  - Danh sách cấu hình theo đối tượng dữ liệu.
  - Cấu hình mới/cập nhật được lưu và sẵn sàng áp dụng từ lần lập lịch kế tiếp.
  - Thông báo kết quả lưu hoặc lỗi/giá trị không hợp lệ.
  - Không phát sinh thay đổi trên cấu hình tài khoản/luồng do TAXACC quản lý.

### 2.8. SYNC-FR-008: Lập lịch và khởi tạo yêu cầu đồng bộ tự động

* **Mục tiêu:** Tự động xác định thời điểm, tài khoản/luồng và khoảng dữ liệu cần đồng bộ theo cấu hình lịch của đối tượng, sau đó gửi yêu cầu qua cơ chế tiếp nhận job tự động.

* **Đầu vào:**
  - Cấu hình lịch đã lưu theo từng đối tượng từ SYNC-FR-007.
  - Danh sách tài khoản CQT, trạng thái phiên và cấu hình luồng do TAXACC cung cấp.
  - Ngày bắt đầu luồng do TAXACC cung cấp.
  - Checkpoint last_sync_date theo tài khoản, flow và pha.
  - Kết quả job hóa đơn để xác định điều kiện kích hoạt 04/SS sau job.

* **Xử lý:**
  1. Khi đến thời điểm theo thời gian bắt đầu và chu kỳ của đối tượng, Scheduler đọc cấu hình đã lưu.
  2. Nếu cấu hình đối tượng tắt đồng bộ tự động, không tạo yêu cầu cho đối tượng đó.
  3. Với đối tượng đang bật, lấy từ TAXACC danh sách tài khoản có phiên CQT hợp lệ và luồng tương ứng đang bật. Tài khoản đang ẩn vẫn thuộc phạm vi xem xét nếu đáp ứng các điều kiện này.
  4. Với lần đồng bộ tự động đầu tiên, xác định mốc bắt đầu theo ngày bắt đầu luồng do TAXACC cung cấp.
  5. Với các lần tiếp theo, xác định khoảng dữ liệu theo checkpoint last_sync_date tương ứng đúng tài khoản, flow và pha; lùi mốc bắt đầu theo cửa sổ quét lùi của cấu hình đối tượng.
  6. Gửi yêu cầu riêng cho từng tài khoản/luồng đủ điều kiện qua SYNC-FR-002. Việc gửi yêu cầu không đồng nghĩa job chắc chắn được tạo; kết quả tiếp nhận hoặc bỏ lượt phải được ghi nhận.
  7. Khi job hóa đơn của một tài khoản kết thúc ở trạng thái Hoàn tất hoặc Hoàn tất một phần, phát sinh yêu cầu 04/SS tự động cho tài khoản đó qua SYNC-FR-002, không phụ thuộc chu kỳ định kỳ tiếp theo của đối tượng 04/SS.
  8. Nếu job hóa đơn thất bại hoàn toàn hoặc chưa kết thúc, không kích hoạt 04/SS theo kết quả job đó.
  9. Không tự bật luồng, thay đổi ngày bắt đầu hoặc sửa cấu hình tài khoản trên TAXACC.

* **Đầu ra:**
  - Yêu cầu đồng bộ tự động được gửi đến SYNC-FR-002 theo từng tài khoản/luồng đủ điều kiện.
  - Kết quả tạo yêu cầu, bỏ lượt hoặc lỗi lấy dữ liệu điều kiện được ghi nhận trong lịch sử/nhật ký.
  - Yêu cầu 04/SS sau job hóa đơn được phát sinh khi thỏa điều kiện.

### 2.9. SYNC-FR-009: Bù đồng bộ khi thay đổi cấu hình luồng

* **Mục tiêu:** Xác định và tạo yêu cầu đồng bộ bù khi thay đổi cấu hình luồng do TAXACC quản lý làm phát sinh khoảng dữ liệu cần đồng bộ bổ sung.

* **Đầu vào:**
  - Thông báo thay đổi cấu hình đã được TAXACC lưu thành công.
  - Tài khoản CQT và flow bị thay đổi.
  - Loại thay đổi và giá trị cấu hình trước/sau, gồm trạng thái bật luồng hoặc ngày bắt đầu luồng.
  - Checkpoint last_sync_date liên quan để xác định phần dữ liệu đã xử lý.

* **Xử lý:**
  1. Tiếp nhận thông báo thay đổi cấu hình từ TAXACC; không tự sửa cấu hình thuộc quyền sở hữu của TAXACC.
  2. Xác định thay đổi có làm mở rộng phạm vi dữ liệu cần đồng bộ hay không.
  3. Trường hợp bật luồng, xác định khoảng cần bù từ mốc đã xử lý (last_sync_date) đến ngày hiện tại theo quy tắc tại FS-SYNC.
  4. Trường hợp lùi ngày bắt đầu về trước, xác định khoảng bổ sung từ ngày bắt đầu mới đến ngày ngay trước ngày bắt đầu cũ.
  5. Nếu thay đổi không mở rộng khoảng dữ liệu cần đồng bộ, không tạo job bù.
  6. Nếu có khoảng cần bù, tạo yêu cầu bù và phân loại phương thức Thủ công; đưa vào hàng đợi theo chính sách của SYNC-FR-001. Khi flow đang bận, job bù vẫn được giữ trong hàng đợi và không bị bỏ lượt theo chính sách dành cho job tự động.
  7. Khi flow khả dụng, job bù được thực thi theo thứ tự ưu tiên của hàng đợi; giữ nguyên khoảng dữ liệu đã xác định.

* **Đầu ra:**
  - Yêu cầu/job bù được tạo với tài khoản, flow và khoảng ngày cần bù khi có dữ liệu cần bổ sung.
  - Job bù được ghi nhận với phương thức Thủ công và trạng thái hàng đợi.
  - Không tạo job khi thay đổi không phát sinh khoảng dữ liệu cần bù.
  - Cấu hình do TAXACC quản lý không bị SYNC thay đổi.

### 2.10. SYNC-FR-010: Tra cứu lịch sử và nhật ký đồng bộ

* **Mục tiêu:** Cung cấp khả năng tra cứu lịch sử đồng bộ và xem chi tiết kết quả xử lý theo phạm vi phân quyền, phục vụ theo dõi tiến độ và xác định nguyên nhân lỗi.

* **Đầu vào:**
  - Người dùng và vai trò truy cập: Admin SYNC, Agent hoặc kế toán viên.
  - Phạm vi tài khoản được gán cho người dùng; Admin SYNC có phạm vi toàn hệ thống.
  - Điều kiện lọc: tài khoản, đối tượng đồng bộ, phương thức (tự động/thủ công), từ ngày và đến ngày.
  - Trigger/job được chọn để xem chi tiết.

* **Xử lý:**
  1. Kiểm tra quyền và phạm vi tài khoản trước khi trả dữ liệu lịch sử.
  2. Hiển thị danh sách lịch sử theo các điều kiện lọc; hỗ trợ đổi bộ lọc và phân trang mà không phát sinh job đồng bộ mới.
  3. Gom và hiển thị thông tin theo từng trigger, gồm thời điểm, phương thức, người yêu cầu/nguồn kích hoạt, khoảng ngày và trạng thái tổng hợp.
  4. Khi người dùng chọn trigger, hiển thị chi tiết chunk và pha: khoảng ngày chunk, trạng thái, số lượng/kết quả xử lý, mã lỗi và nguyên nhân hiển thị được.
  5. Thể hiện thống kê kết quả phù hợp với loại job, gồm số chunk thành công/lỗi/đang chạy; số hóa đơn tổng, mới, tải thành công; số hóa đơn thiếu chi tiết, thiếu XML hoặc không tải được.
  6. Ghi nhận và hiển thị lỗi theo mã lỗi, nhóm lỗi, nguyên nhân, thời điểm và số lần thử; không hiển thị hoặc lưu mật khẩu/token trong nhật ký.
  7. Không cung cấp thao tác retry hoặc tạo lại job trong chức năng tra cứu này vì tài liệu nguồn hiện tại chỉ xác định hành vi tra cứu và xem chi tiết.

* **Đầu ra:**
  - Danh sách trigger phù hợp điều kiện lọc và phạm vi phân quyền.
  - Chi tiết chunk/pha, trạng thái, tiến độ, số lượng/kết quả và nguyên nhân lỗi của trigger được chọn.
  - Danh sách rỗng khi không có bản ghi phù hợp; thông báo lỗi khi không tải được dữ liệu.
  - Không làm thay đổi dữ liệu hoặc trạng thái job khi chỉ tra cứu lịch sử.

---

## 3. Yêu cầu Phi chức năng và Chính sách xử lý

### 3.1. Yêu cầu phi chức năng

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

### 3.2. Ghi chú trạng thái và chính sách lỗi

#### 3.2.1. Trạng thái job 

|**Trạng thái**|**Ý nghĩa**|**Chuyển tới**|
|---|---|---|
|Đã tiếp nhận|Đã tạo, chờ hàng đợi|Đang chạy|
|Đang chạy|Worker đang thực thi|Chờ phiên, Chờ thử lại, Hoàn tất, Hoàn tất một phần, Thất bại|
|Chờ phiên|Phiên CQT hết hạn, chờ TAXACC có phiên hợp lệ|Đang chạy, Thất bại|
|Chờ thử lại|Lỗi tạm thời, chờ lượt retry|Đang chạy, Thất bại|
|Hoàn tất|Mọi chunk/pha thành công|\(kết thúc\)|
|Hoàn tất một phần|Có chunk thành công và có chunk lỗi hoặc chưa xong|\(kết thúc\)|
|Thất bại|Không có chunk thành công hoặc hết lượt thử lại|\(kết thúc\)|

#### 3.2.2. Chính sách thử lại

|**Mã**|**Loại lỗi**|**Tự động thử lại**|**Cách xử lý**|
|---|---|---|---|
|B1|Lỗi kết nối tạm thời, timeout, 5xx|Có, tối đa 3 lần|Quét lại sau 5 phút|
|B2|CQT trả sai loại dữ liệu|Có, tối đa 3 lần|Xếp cùng nhóm B1|
|B3|Lỗi phiên/token hết hạn|Chỉ sau khi có phiên hợp lệ|Job Chờ phiên; TAXACC xử lý đăng nhập; có phiên thì quét lại với bộ đếm mới; thất bại giữ trạng thái lỗi|
|B4|CQT giới hạn truy cập \(`LIMIT`\)|Có điều kiện|Chờ theo thời gian CQT trả về; không có thì dùng tham số Admin SYNC|
|B5|Hết hạn mức \(`QUOTA_EXCEEDED`\)|Không|Dừng, giữ dữ liệu đã tải; lượt kế tiếp tiếp tục khi có thêm hạn mức|
|B6|Lỗi nội bộ xử lý/lưu dữ liệu|Không tự động|Ghi log, hiển thị lỗi, thử lại thủ công nếu đủ điều kiện|
|B7|Dữ liệu hóa đơn không hợp lệ \(thiếu MST người bán hoặc số hóa đơn\) |Không|Từ chối hóa đơn đó, ghi log, tiếp tục các hóa đơn khác|

#### 3.2.3. Quy ước tích hợp 

- **API tạo yêu cầu \(module nghiệp vụ → SYNC\):** FR\-001\. Trả mã job hoặc lỗi\.

- **API trạng thái \(SYNC → module nghiệp vụ\):** SYNC\-BR\-023\. Trả trạng thái job, tiến độ chunk/pha, trạng thái từng hóa đơn \(job bổ sung\), thống kê thiếu chi tiết, thiếu XML, không tải được, nguyên nhân lỗi\.

- **Event \(SYNC → RISK, TBSS, INVOIC\):** SYNC\-BR\-018\. Phát sau commit, mang định danh và metadata\.

- **API TAXACC \(SYNC → TAXACC\):** lấy phiên hợp lệ, danh sách tài khoản và cấu hình luồng; nhận thông báo thay đổi cấu hình \(FR\-008\)\.

---
