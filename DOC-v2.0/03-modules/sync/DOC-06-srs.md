# DOC-06 — Đặc tả Yêu cầu Phần mềm Phân hệ Đồng bộ Dữ liệu (SYNC)

| **Phiên bản** | **Ngày**   | **Tác giả** | **Trạng thái** |
| ------------- | ---------- | ----------- | -------------- |
| 0.1           | 2026-12-22 | BA          | Draft          |

> **Tiêu chuẩn tham khảo:** ISO/IEC/IEEE 29148:2018 / IEEE 830  
> **Phân hệ:** `SYNC` — Đồng bộ dữ liệu từ cơ quan thuế  
> **Căn cứ tài liệu:** *mSMI - Tài liệu HDSD phần mềm quản lý rủi ro hóa đơn.docx*.  
> **Căn cứ pháp lý:** Luật Quản lý thuế số 108/2025/QH15; Nghị định số 254/2026/NĐ-CP; Thông tư số 91/2026/TT-BTC; Quyết định số 1233/QĐ-CT ngày 27/08/2026.

---

## 1. Yêu cầu Chức năng (Functional Requirements Register)

| FR ID | Tên Yêu cầu | Mô tả Chi tiết | Mức ưu tiên | Source (UC / BR) |
|:---:|---|---|:---:|---|
| **SYNC-FR-001** | Tiếp nhận yêu cầu đồng bộ thủ công | Tiếp nhận yêu cầu do module nghiệp vụ gửi sau thao tác của người dùng; kiểm tra cấu trúc và điều kiện kỹ thuật, kiểm tra trùng lặp, tạo job và trả mã job cùng trạng thái tiếp nhận. | Must | SYNC-UC-001; SYNC-BR-001, SYNC-BR-002, SYNC-BR-013, SYNC-BR-015, SYNC-BR-016 |
| **SYNC-FR-002** | Tiếp nhận yêu cầu đồng bộ tự động | Tiếp nhận yêu cầu do Scheduler hoặc tác nhân hệ thống phát sinh; kiểm tra kỹ thuật và trùng lặp, tạo job tự động hoặc ghi nhận lượt bị bỏ theo chính sách điều phối. | Must | SYNC-UC-001; SYNC-BR-001, SYNC-BR-002, SYNC-BR-013, SYNC-BR-015, SYNC-BR-016 |
| **SYNC-FR-003** | Đồng bộ danh sách và thông tin hóa đơn | Truy vấn danh sách/tiêu đề hóa đơn từ CQT theo luồng và khoảng ngày; phân trang, phân tích, chuẩn hóa, định danh, chống trùng và lưu thông tin hóa đơn thuộc phạm vi SYNC quản lý. | Must | SYNC-UC-002; SYNC-BR-003, SYNC-BR-004, SYNC-BR-005, SYNC-BR-006, SYNC-BR-010, SYNC-BR-011, SYNC-BR-012, SYNC-BR-013, SYNC-BR-015, SYNC-BR-016 |
| **SYNC-FR-004** | Đồng bộ chi tiết và XML hóa đơn theo pipeline | Tải và lưu chi tiết dòng hàng, XML cho các hóa đơn đã được xác định trong pipeline đồng bộ theo khoảng ngày; ghi nhận kết quả độc lập theo hóa đơn và loại tài nguyên. | Must | SYNC-UC-002; SYNC-BR-002, SYNC-BR-003, SYNC-BR-004, SYNC-BR-005, SYNC-BR-006, SYNC-BR-010, SYNC-BR-011, SYNC-BR-012, SYNC-BR-013, SYNC-BR-015, SYNC-BR-016 |
| **SYNC-FR-005** | Đồng bộ bổ sung dữ liệu hóa đơn | Tải bổ sung riêng chi tiết hoặc XML cho tập hóa đơn được chỉ định bằng bộ khóa; không truy vấn lại danh sách/tiêu đề và không mở rộng sang hóa đơn ngoài tập yêu cầu. | Must | SYNC-UC-002; SYNC-BR-002, SYNC-BR-003, SYNC-BR-004, SYNC-BR-005, SYNC-BR-006, SYNC-BR-010, SYNC-BR-011, SYNC-BR-012, SYNC-BR-013, SYNC-BR-015, SYNC-BR-016 |
| **SYNC-FR-006** | Đồng bộ dữ liệu thông báo 04/SS | Lấy thông báo 04/SS từ CQT, lưu dữ liệu thông báo và XML gốc, chống trùng theo khóa thông báo, ghi nhận kết quả và phát sự kiện sau commit. | Must | SYNC-UC-003; SYNC-BR-009, SYNC-BR-010, SYNC-BR-011, SYNC-BR-012, SYNC-BR-013, SYNC-BR-015, SYNC-BR-016 |
| **SYNC-FR-011** | Đồng bộ danh sách chứng từ TNCN | Truy vấn danh sách chứng từ TNCN từ CQT theo tài khoản và khoảng thời gian; phân trang, phân tích, định danh và lưu dữ liệu danh sách phục vụ TNCN. | Must | SYNC-UC-006; SYNC-BR-001, SYNC-BR-002, SYNC-BR-010, SYNC-BR-011, SYNC-BR-012, SYNC-BR-013, SYNC-BR-015, SYNC-BR-016, SYNC-BR-017 |
| **SYNC-FR-012** | Đồng bộ chi tiết/XML chứng từ TNCN | Tải và lưu chi tiết và/hoặc XML cho các chứng từ thuộc phạm vi job; ghi nhận độc lập kết quả theo từng chứng từ và loại tài nguyên. | Must | SYNC-UC-006; SYNC-BR-001, SYNC-BR-002, SYNC-BR-010, SYNC-BR-011, SYNC-BR-012, SYNC-BR-013, SYNC-BR-015, SYNC-BR-016, SYNC-BR-017 |
| **SYNC-FR-013** | Đồng bộ bổ sung chứng từ TNCN theo nhu cầu | Tải bổ sung loại tài nguyên được chỉ định cho tập khóa chứng từ do TNCN gửi; không truy vấn lại danh sách và không mở rộng tập khóa hoặc loại tài nguyên. | Must | SYNC-UC-006; SYNC-BR-001, SYNC-BR-002, SYNC-BR-010, SYNC-BR-011, SYNC-BR-012, SYNC-BR-013, SYNC-BR-015, SYNC-BR-016, SYNC-BR-017 |
| **SYNC-FR-007** | Quản lý cấu hình đồng bộ theo đối tượng | Cho phép Admin SYNC tạo, xem và cập nhật cấu hình lịch tự động độc lập theo từng đối tượng dữ liệu; không quản lý thay cấu hình tài khoản/luồng thuộc TAXACC. | Must | SYNC-UC-004; SYNC-BR-007, SYNC-BR-013, SYNC-BR-014 |
| **SYNC-FR-008** | Lập lịch và khởi tạo yêu cầu đồng bộ tự động | Scheduler căn cứ cấu hình đối tượng, điều kiện tài khoản/luồng do TAXACC cung cấp, ngày bắt đầu hoặc checkpoint để xác định phạm vi và gửi yêu cầu đồng bộ tự động. | Must | SYNC-UC-004; SYNC-BR-002, SYNC-BR-005, SYNC-BR-007, SYNC-BR-010, SYNC-BR-013, SYNC-BR-015, SYNC-BR-016 |
| **SYNC-FR-009** | Bù đồng bộ khi thay đổi cấu hình luồng | Tiếp nhận thông báo thay đổi cấu hình luồng đã lưu từ TAXACC; xác định khoảng dữ liệu phát sinh cần bù và tạo yêu cầu bù được xếp hàng theo chính sách yêu cầu thủ công. | Should | SYNC-UC-004; SYNC-BR-002, SYNC-BR-005, SYNC-BR-008, SYNC-BR-013, SYNC-BR-015, SYNC-BR-016 |
| **SYNC-FR-010** | Tra cứu lịch sử và nhật ký đồng bộ | Cho phép tra cứu lịch sử theo tài khoản, đối tượng, phương thức và thời gian; xem chi tiết trigger, chunk, pha, trạng thái, tiến độ và nguyên nhân lỗi theo phạm vi phân quyền. | Must | SYNC-UC-005; SYNC-BR-013, SYNC-BR-014, SYNC-BR-015, SYNC-BR-016 |

---

## 2. Đặc tả Chi tiết Yêu cầu Chức năng

### 2.1. SYNC-FR-001: Tiếp nhận yêu cầu đồng bộ thủ công

* **Mục tiêu:** Tiếp nhận yêu cầu đồng bộ do module nghiệp vụ gửi thay mặt người dùng; kiểm tra tính hợp lệ về mặt kỹ thuật, tạo job và phản hồi kết quả tiếp nhận mà không chờ job thực thi hoàn tất.

* **Đầu vào:**
  - Mã module gửi yêu cầu và mã người yêu cầu.
  - Mã tài khoản CQT cần đồng bộ.
  - Mã flow/đối tượng dữ liệu cần đồng bộ.
  - Khoảng ngày cần đồng bộ (ngày bắt đầu, ngày kết thúc); hoặc danh sách bộ khóa hóa đơn và loại tài nguyên cần bổ sung (chi tiết/XML).
  - Loại yêu cầu và thông tin nguồn phát sinh trigger.

* **Xử lý:**
  1. Tiếp nhận yêu cầu từ module nghiệp vụ và xác định pipeline, flow tương ứng.
  2. Kiểm tra pipeline/flow có được hỗ trợ; kiểm tra các tham số bắt buộc có mặt, đúng kiểu và phù hợp với loại yêu cầu.
  3. Không thực hiện thay module nghiệp vụ các kiểm tra điều kiện nghiệp vụ như quyền của người dùng trên MST, trạng thái bật luồng hoặc việc hóa đơn có thực sự thiếu dữ liệu.
  4. Kiểm tra yêu cầu trùng theo tổ hợp tài khoản + flow + khoảng ngày với job đang chạy hoặc đang chờ. Với yêu cầu bổ sung theo tập khóa, áp dụng cơ chế nhận diện/trùng lặp tương ứng của loại yêu cầu bổ sung.
  5. Nếu yêu cầu hợp lệ và không trùng, tạo job, ghi nhận một trigger với phương thức Thủ công và gắn mức ưu tiên theo loại yêu cầu.
  6. Nếu flow đang có job khác nhưng yêu cầu không trùng, đưa job mới vào hàng đợi; việc thực thi tuân theo giới hạn một job tại một thời điểm cho mỗi tài khoản + flow và chính sách ưu tiên tại SYNC-BR-002.
  7. Trả kết quả tiếp nhận ngay sau khi tạo job; không chờ Worker xử lý xong dữ liệu.

* **Đầu ra:**
  - Khi tiếp nhận thành công: mã job, trạng thái tiếp nhận và thông tin hàng đợi.
  - Khi bị từ chối: mã lỗi và nội dung nguyên nhân.
  - Khi trùng yêu cầu: thông tin định danh/trạng thái job hiện có.
  - Bản ghi trigger tương ứng với yêu cầu được tạo hoặc kết quả tiếp nhận.
### 2.2. SYNC-FR-002: Tiếp nhận yêu cầu đồng bộ tự động

* **Mục tiêu:** Tiếp nhận yêu cầu do Scheduler hoặc tác nhân tự động của hệ thống phát sinh, áp dụng chính sách kiểm tra và điều phối riêng cho yêu cầu tự động.

* **Đầu vào:**
  - Mã tài khoản CQT.
  - Mã flow/đối tượng dữ liệu và khoảng ngày cần đồng bộ.
  - Loại trigger tự động (lịch định kỳ hoặc kích hoạt 04/SS sau job hóa đơn).
  - Thông tin định danh nguồn phát sinh yêu cầu.

* **Xử lý:**
  1. Tiếp nhận yêu cầu tự động kèm thông tin loại trigger.
  2. Kiểm tra pipeline/flow được hỗ trợ và tính hợp lệ của các tham số kỹ thuật.
  3. Kiểm tra yêu cầu trùng theo tài khoản + flow + khoảng ngày với job đang chạy hoặc đang chờ.
  4. Nếu tài khoản + flow đang có job chạy hoặc đang chờ, bỏ lượt tự động hiện tại; không tạo thêm job chờ.
  5. Nếu không bận và yêu cầu không trùng, tạo job với phương thức Tự động và mức ưu tiên tự động.
  6. Ghi nhận lượt bị bỏ hoặc job được tạo trong lịch sử/nhật ký. Lượt tự động bị bỏ được xem xét lại ở lần Scheduler kích hoạt tiếp theo theo checkpoint; không tự chuyển lượt bị bỏ thành job chờ.
  7. Job bù từ thay đổi cấu hình luồng không đi qua chính sách bỏ lượt tự động; job bù được phân loại phương thức Thủ công và tiếp nhận theo SYNC-FR-001.

* **Đầu ra:**
  - Khi được tiếp nhận: mã job nội bộ, trạng thái job và thông tin hàng đợi.
  - Khi bị bỏ lượt hoặc từ chối: mã/trạng thái kết quả và nguyên nhân.
  - Bản ghi trigger tự động và kết quả điều phối trong nhật ký; không yêu cầu phản hồi mã job cho người dùng cuối.
### 2.3. SYNC-FR-003: Đồng bộ danh sách và thông tin hóa đơn

* **Mục tiêu:** Lấy danh sách/tiêu đề hóa đơn từ CQT theo khoảng thời gian của job, chuẩn hóa và ghi nhận thông tin hóa đơn vào vùng dữ liệu do SYNC quản lý, bảo đảm định danh và chống trùng.

* **Đầu vào:**
  - Mã job hóa đơn.
  - Mã tài khoản CQT, mã flow hóa đơn, ngày bắt đầu và ngày kết thúc.
  - Phiên kết nối CQT hợp lệ do TAXACC cung cấp.
  - Căn cứ/cấu hình xác định ngày kê khai (nếu áp dụng).
  - Dữ liệu danh sách/tiêu đề hóa đơn và thông tin phân trang do CQT trả về.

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
  - Bản ghi hóa đơn mới được tạo hoặc bản ghi hiện có được cập nhật trong phạm vi SYNC quản lý.
  - Thông tin định danh và quan hệ hóa đơn liên quan được lưu khi có dữ liệu nguồn.
  - Ngày kê khai của hóa đơn mới được xác định theo quy tắc; ngày kê khai của hóa đơn đã tồn tại được giữ nguyên.
  - Kết quả xử lý theo chunk: số hóa đơn nhận được, tạo mới, cập nhật, bị từ chối và lỗi.
  - Giá trị checkpoint mới (nếu đủ điều kiện cập nhật).
### 2.4. SYNC-FR-004: Đồng bộ chi tiết và XML hóa đơn theo pipeline

* **Mục tiêu:** Tải và lưu hai loại tài nguyên chi tiết dòng hàng và XML cho các hóa đơn được xác định trong pipeline đồng bộ theo khoảng ngày; theo dõi độc lập kết quả của từng tài nguyên.

* **Đầu vào:**
  - Mã job hóa đơn theo khoảng ngày.
  - Danh sách hóa đơn đã được định danh từ pha danh sách/tiêu đề, gồm bộ khóa và thông tin cần thiết để truy vấn tài nguyên.
  - Mã tài khoản CQT, mã flow và phiên CQT hợp lệ do TAXACC cung cấp.
  - Thông tin hạn mức đồng bộ còn khả dụng.

* **Xử lý:**
  1. Tiếp nhận danh sách hóa đơn thuộc phạm vi chunk đã lấy được từ pha danh sách/tiêu đề; không tự mở rộng sang hóa đơn ngoài kết quả của chunk.
  2. Với từng hóa đơn, thực hiện lấy chi tiết dòng hàng và XML theo khả năng cung cấp của CQT.
  3. Lưu chi tiết dòng hàng vào vùng dữ liệu nguồn do SYNC quản lý; lưu XML gốc theo cơ chế lưu trữ của hệ thống.
  4. Theo dõi trạng thái riêng cho từng hóa đơn và từng loại tài nguyên (chi tiết, XML); việc một loại tài nguyên thành công không làm mất kết quả của loại còn lại.
  5. Không ghi đè dữ liệu người dùng/nghiệp vụ do module khác quản lý, đặc biệt là nhãn, ghi chú, tệp đính kèm, PDF nhà cung cấp và hide_status.
  6. Áp dụng hạn mức theo SYNC-BR-006. Khi hết hạn mức, dừng phần chưa tải, giữ dữ liệu đã tải thành công và không tự động thử lại phần bị dừng do hết hạn mức.
  7. Áp dụng chính sách phân loại và thử lại theo SYNC-BR-011; lỗi của một chunk/pha được ghi nhận riêng và không làm mất dữ liệu đã commit thành công ở chunk/pha khác.
  8. Khi chunk hoàn tất, ghi nhận kết quả chunk và cập nhật checkpoint tự động theo SYNC-BR-005. Sau khi dữ liệu commit thành công, phát event theo SYNC-BR-012.

* **Đầu ra:**
  - Dữ liệu chi tiết dòng hàng và XML được lưu theo từng hóa đơn khi CQT cung cấp thành công.
  - Trạng thái xử lý độc lập theo từng hóa đơn và từng loại tài nguyên: thành công, thất bại kèm nguyên nhân hoặc không có tài nguyên.
  - Kết quả xử lý theo chunk/pha và số lượng hóa đơn thiếu chi tiết, thiếu XML hoặc không tải được.
  - Event tích hợp được phát sau khi dữ liệu tương ứng commit thành công.
### 2.5. SYNC-FR-005: Đồng bộ bổ sung dữ liệu hóa đơn

* **Mục tiêu:** Tải bổ sung một loại tài nguyên còn thiếu (chi tiết hoặc XML) cho tập hóa đơn được module nghiệp vụ chỉ định, không chạy lại toàn bộ pipeline lấy danh sách/tiêu đề.

* **Đầu vào:**
  - Mã job bổ sung.
  - Mã tài khoản CQT và mã flow tương ứng.
  - Danh sách bộ khóa định danh hóa đơn cần bổ sung.
  - Loại tài nguyên cần lấy: chi tiết hoặc XML.
  - Phiên CQT hợp lệ do TAXACC cung cấp và thông tin hạn mức còn khả dụng.

* **Xử lý:**
  1. Đưa job bổ sung vào hàng đợi với mức ưu tiên cao nhất theo SYNC-BR-002; nếu flow đang bận, giữ job trong hàng đợi, không bỏ lượt như job tự động.
  2. Lấy phiên CQT hợp lệ thông qua TAXACC.
  3. Với từng bộ khóa trong tập yêu cầu, xác định hóa đơn tương ứng và chỉ tải loại tài nguyên được yêu cầu.
  4. Không truy vấn lại danh sách/tiêu đề, không tự mở rộng tập khóa và không tải loại tài nguyên không được yêu cầu.
  5. Lưu tài nguyên lấy được vào vùng dữ liệu nguồn của hóa đơn; không ghi đè dữ liệu người dùng/nghiệp vụ do module khác quản lý, gồm PDF nhà cung cấp.
  6. Cập nhật kết quả riêng theo từng hóa đơn: thành công, thất bại kèm nguyên nhân hoặc không có tài nguyên.
  7. Trường hợp CQT không có XML cho hóa đơn, ghi nhận trạng thái không có XML; không xem đây là lỗi cần tự động thử lại.
  8. Áp dụng chính sách phiên, hạn mức và retry theo SYNC-BR-006, SYNC-BR-010 và SYNC-BR-011.
  9. Sau khi dữ liệu được commit thành công, phát event theo SYNC-BR-012; ghi nhận kết quả job và lịch sử theo SYNC-BR-013, SYNC-BR-015, SYNC-BR-016.

* **Đầu ra:**
  - Tài nguyên được yêu cầu được lưu cho từng hóa đơn khi CQT cung cấp thành công.
  - Kết quả theo từng hóa đơn và loại tài nguyên: thành công, thất bại kèm nguyên nhân hoặc không có tài nguyên.
  - Kết quả tổng hợp job bổ sung và bản ghi lịch sử xử lý.
  - Event tích hợp được phát sau commit đối với dữ liệu lưu thành công.
### 2.6. SYNC-FR-006: Đồng bộ dữ liệu thông báo 04/SS

* **Mục tiêu:** Lấy và lưu dữ liệu thông báo 04/SS từ CQT vào vùng dữ liệu nguồn phục vụ phân hệ TBSS, bảo đảm chống trùng và giữ được XML gốc.

* **Đầu vào:**
  - Mã job 04/SS.
  - Mã tài khoản CQT và khoảng thời gian cần đồng bộ.
  - Phiên CQT hợp lệ do TAXACC cung cấp.
  - Danh sách thông báo 04/SS và XML tương ứng do CQT trả về.

* **Xử lý:**
  1. Lấy phiên CQT hợp lệ thông qua TAXACC.
  2. Gọi CQT lấy danh sách thông báo 04/SS trong khoảng thời gian của job.
  3. Với từng thông báo, lấy toàn văn XML và đọc các thông tin nguồn gồm MST gửi 04/SS, danh sách hóa đơn (dshdon) và trạng thái phản hồi CQT.
  4. Kiểm tra trùng theo khóa MST người bán + mã thông báo.
  5. Nếu thông báo chưa tồn tại, lưu bản ghi thông báo và XML gốc. Nếu đã tồn tại, không tạo bản ghi trùng; cập nhật trạng thái CQT khi dữ liệu nguồn có thay đổi.
  6. Không thực hiện liên kết hóa đơn theo bộ khóa hóa đơn trong dữ liệu 04/SS.
  7. Ghi nhận kết quả từng thông báo; lỗi XML của một thông báo không làm dừng xử lý các thông báo còn lại.
  8. Áp dụng chính sách phiên và retry theo SYNC-BR-010, SYNC-BR-011. Dữ liệu được commit thành công mới phát event cho TBSS theo SYNC-BR-012.

* **Đầu ra:**
  - Bản ghi thông báo 04/SS và XML gốc được tạo/lưu trữ.
  - Trạng thái CQT của thông báo hiện có được cập nhật khi dữ liệu nguồn thay đổi; không tạo bản ghi trùng.
  - Kết quả xử lý gồm số thông báo nhận được, số thông báo tạo mới/cập nhật và số lỗi.
  - Event thông báo dữ liệu mới/cập nhật được phát cho TBSS sau commit thành công.
### 2.7. SYNC-FR-007: Quản lý cấu hình đồng bộ theo đối tượng

* **Mục tiêu:** Cho phép Admin SYNC quản lý cấu hình lịch đồng bộ tự động độc lập theo từng đối tượng dữ liệu; tách biệt cấu hình lịch của SYNC với cấu hình tài khoản/luồng thuộc TAXACC.

* **Đầu vào:**
  - Mã đối tượng dữ liệu cần cấu hình.
  - Trạng thái bật/tắt đồng bộ tự động.
  - Giá trị chu kỳ và đơn vị chu kỳ (ngày/giờ/phút).
  - Thời gian bắt đầu chạy trong ngày.
  - Số ngày của cửa sổ quét lùi.
  - Dữ liệu cấu hình hiện tại (đối với thao tác xem hoặc cập nhật).

* **Xử lý:**
  1. Kiểm tra quyền Admin SYNC trước khi cho phép xem hoặc thay đổi cấu hình.
  2. Hiển thị danh sách cấu hình hiện tại theo từng đối tượng dữ liệu.
  3. Cho phép Admin SYNC thêm mới hoặc chỉnh sửa cấu hình của một đối tượng.
  4. Kiểm tra các tham số bắt buộc và giá trị hợp lệ trước khi lưu.
  5. Chỉ ghi nhận thay đổi khi lưu thành công; nếu lưu thất bại, giữ nguyên cấu hình đã lưu trước đó.
  6. Cấu hình đã lưu được Scheduler áp dụng từ lần lập lịch kế tiếp.
  7. Không cho phép chức năng này thay đổi tài khoản CQT, cờ bật luồng hoặc ngày bắt đầu luồng do TAXACC quản lý; thay đổi cấu hình lịch không tự hủy job đang chạy.

* **Đầu ra:**
  - Danh sách cấu hình đồng bộ theo đối tượng dữ liệu.
  - Bản ghi cấu hình mới hoặc cấu hình đã cập nhật được lưu thành công.
  - Kết quả thao tác lưu: xác nhận thành công hoặc thông báo lỗi/giá trị không hợp lệ.
  - Cấu hình tài khoản CQT và flow do TAXACC quản lý không bị thay đổi.
### 2.8. SYNC-FR-008: Lập lịch và khởi tạo yêu cầu đồng bộ tự động

* **Mục tiêu:** Tự động xác định thời điểm, tài khoản/luồng và khoảng dữ liệu cần đồng bộ theo cấu hình lịch của đối tượng, sau đó gửi yêu cầu qua cơ chế tiếp nhận job tự động.

* **Đầu vào:**
  - Cấu hình lịch đã lưu theo từng đối tượng dữ liệu.
  - Danh sách tài khoản CQT, trạng thái phiên và trạng thái flow do TAXACC cung cấp.
  - Ngày bắt đầu flow do TAXACC cung cấp.
  - Checkpoint last_sync_date theo tài khoản, flow và pha.
  - Kết quả/trạng thái job hóa đơn dùng để xác định điều kiện kích hoạt 04/SS sau job.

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
  - Danh sách yêu cầu đồng bộ tự động được tạo và gửi tiếp nhận theo từng tài khoản/flow đủ điều kiện, kèm khoảng ngày tương ứng.
  - Kết quả xử lý từng lượt lập lịch: tạo yêu cầu, bỏ lượt hoặc lỗi kèm nguyên nhân.
  - Yêu cầu đồng bộ 04/SS được phát sinh sau job hóa đơn khi đáp ứng điều kiện.
### 2.9. SYNC-FR-009: Bù đồng bộ khi thay đổi cấu hình luồng

* **Mục tiêu:** Xác định và tạo yêu cầu đồng bộ bù khi thay đổi cấu hình luồng do TAXACC quản lý làm phát sinh khoảng dữ liệu cần đồng bộ bổ sung.

* **Đầu vào:**
  - Thông tin thay đổi cấu hình flow đã được TAXACC lưu thành công.
  - Mã tài khoản CQT và mã flow bị thay đổi.
  - Loại thay đổi cùng giá trị cấu hình trước và sau thay đổi (trạng thái flow/ngày bắt đầu flow).
  - Checkpoint last_sync_date liên quan.

* **Xử lý:**
  1. Tiếp nhận thông báo thay đổi cấu hình từ TAXACC; không tự sửa cấu hình thuộc quyền sở hữu của TAXACC.
  2. Xác định thay đổi có làm mở rộng phạm vi dữ liệu cần đồng bộ hay không.
  3. Trường hợp bật luồng, xác định khoảng cần bù từ mốc đã xử lý (last_sync_date) đến ngày hiện tại theo quy tắc tại FS-SYNC.
  4. Trường hợp lùi ngày bắt đầu về trước, xác định khoảng bổ sung từ ngày bắt đầu mới đến ngày ngay trước ngày bắt đầu cũ.
  5. Nếu thay đổi không mở rộng khoảng dữ liệu cần đồng bộ, không tạo job bù.
  6. Nếu có khoảng cần bù, tạo yêu cầu bù và phân loại phương thức Thủ công; đưa vào hàng đợi theo chính sách của SYNC-FR-001. Khi flow đang bận, job bù vẫn được giữ trong hàng đợi và không bị bỏ lượt theo chính sách dành cho job tự động.
  7. Khi flow khả dụng, job bù được thực thi theo thứ tự ưu tiên của hàng đợi; giữ nguyên khoảng dữ liệu đã xác định.

* **Đầu ra:**
  - Yêu cầu/job bù được tạo với mã tài khoản, flow và khoảng ngày cần bù khi phát sinh dữ liệu cần đồng bộ.
  - Trạng thái tiếp nhận và thông tin hàng đợi của job bù; job được phân loại là yêu cầu thủ công.
  - Kết quả không tạo job khi thay đổi không làm phát sinh khoảng dữ liệu cần bù.
  - Không có thay đổi đối với cấu hình thuộc quyền quản lý của TAXACC.
### 2.10. SYNC-FR-010: Tra cứu lịch sử và nhật ký đồng bộ

* **Mục tiêu:** Cung cấp khả năng tra cứu lịch sử đồng bộ và xem chi tiết kết quả xử lý theo phạm vi phân quyền, phục vụ theo dõi tiến độ và xác định nguyên nhân lỗi.

* **Đầu vào:**
  - Điều kiện lọc lịch sử: mã tài khoản, đối tượng đồng bộ, phương thức đồng bộ, thời gian bắt đầu và kết thúc.
  - Phạm vi tài khoản được phép tra cứu.
  - Mã trigger/job được chọn để xem chi tiết.
  - Thông tin phân trang và sắp xếp kết quả (nếu có).

* **Xử lý:**
  1. Kiểm tra quyền và phạm vi tài khoản trước khi trả dữ liệu lịch sử.
  2. Hiển thị danh sách lịch sử theo các điều kiện lọc; hỗ trợ đổi bộ lọc và phân trang mà không phát sinh job đồng bộ mới.
  3. Gom và hiển thị thông tin theo từng trigger, gồm thời điểm, phương thức, người yêu cầu/nguồn kích hoạt, khoảng ngày và trạng thái tổng hợp.
  4. Khi người dùng chọn trigger, hiển thị chi tiết chunk và pha: khoảng ngày chunk, trạng thái, số lượng/kết quả xử lý, mã lỗi và nguyên nhân hiển thị được.
  5. Thể hiện thống kê kết quả phù hợp với loại job, gồm số chunk thành công/lỗi/đang chạy; số hóa đơn tổng, mới, tải thành công; số hóa đơn thiếu chi tiết, thiếu XML hoặc không tải được.
  6. Ghi nhận và hiển thị lỗi theo mã lỗi, nhóm lỗi, nguyên nhân, thời điểm và số lần thử; không hiển thị hoặc lưu mật khẩu/token trong nhật ký.
  7. Không cung cấp thao tác retry hoặc tạo lại job trong chức năng tra cứu này vì tài liệu nguồn hiện tại chỉ xác định hành vi tra cứu và xem chi tiết.

* **Đầu ra:**
  - Danh sách trigger/job phù hợp điều kiện lọc và phạm vi dữ liệu được phép truy cập.
  - Chi tiết trigger/job gồm nguồn phát sinh, thời điểm, khoảng ngày, trạng thái và tiến độ.
  - Chi tiết chunk/pha, số lượng/kết quả xử lý, mã lỗi, nhóm lỗi và nguyên nhân.
  - Danh sách rỗng khi không có dữ liệu phù hợp hoặc thông báo lỗi khi truy vấn thất bại.
  - Không phát sinh thay đổi dữ liệu hoặc trạng thái job từ thao tác tra cứu.
### 2.11. SYNC-FR-011: Đồng bộ danh sách chứng từ TNCN

* **Mục tiêu:** Lấy danh sách chứng từ TNCN từ CQT theo phạm vi tài khoản và khoảng thời gian của job; phân tích, định danh và lưu dữ liệu danh sách phục vụ TNCN.

* **Đầu vào:**
  - Mã job và mã module gửi yêu cầu (TNCN).
  - Mã tài khoản CQT.
  - Khoảng thời gian cần đồng bộ (ngày bắt đầu, ngày kết thúc).
  - Phiên CQT hợp lệ do TAXACC cung cấp khi thực thi.

* **Xử lý:**
  1. Tiếp nhận job danh sách chứng từ TNCN theo cơ chế chung tại SYNC-FR-001.
  2. Lấy phiên CQT hợp lệ thông qua TAXACC.
  3. Truy vấn danh sách chứng từ TNCN theo tài khoản và khoảng thời gian được yêu cầu; xử lý các trang dữ liệu theo phản hồi CQT.
  4. Phân tích dữ liệu trả về, xác định định danh chứng từ và ghi nhận dữ liệu danh sách vào vùng dữ liệu nguồn phục vụ TNCN.
  5. Ghi nhận kết quả truy vấn, số lượng chứng từ nhận được và lỗi theo job/pha.
  6. Sau khi dữ liệu commit thành công, phát sự kiện theo cơ chế tích hợp.

* **Đầu ra:**
  - Dữ liệu danh sách chứng từ TNCN được ghi nhận trong phạm vi SYNC quản lý.
  - Kết quả job/pha, số lượng chứng từ nhận được và thông tin lỗi (nếu có).
  - Sự kiện thông báo dữ liệu đã được ghi nhận sau commit.
  
### 2.12. SYNC-FR-012: Đồng bộ chi tiết/XML chứng từ TNCN

* **Mục tiêu:** Tải và lưu chi tiết và/hoặc XML cho các chứng từ TNCN thuộc phạm vi job; ghi nhận riêng kết quả từng loại tài nguyên theo từng chứng từ.

* **Đầu vào:**
  - Mã job và mã module gửi yêu cầu (TNCN).
  - Mã tài khoản CQT.
  - Tập chứng từ thuộc phạm vi job, được xác định theo thông tin yêu cầu hoặc dữ liệu danh sách đã đồng bộ.
  - Loại tài nguyên cần tải: chi tiết, XML hoặc cả hai.
  - Phiên CQT hợp lệ do TAXACC cung cấp khi thực thi.

* **Xử lý:**
  1. Tiếp nhận job chi tiết/XML theo cơ chế chung tại SYNC-FR-001.
  2. Lấy phiên CQT hợp lệ thông qua TAXACC.
  3. Xác định tập chứng từ thuộc phạm vi job và loại tài nguyên cần tải.
  4. Với từng chứng từ, tải loại tài nguyên được yêu cầu từ CQT; không tự mở rộng sang chứng từ ngoài phạm vi job.
  5. Lưu chi tiết và XML theo vùng dữ liệu nguồn tương ứng; kết quả tải chi tiết và XML được ghi nhận độc lập.
  6. Ghi nhận kết quả theo từng chứng từ/tài nguyên; lỗi của một chứng từ không làm mất dữ liệu đã lưu thành công của chứng từ khác.
  7. Sau khi dữ liệu commit thành công, phát sự kiện theo cơ chế tích hợp.

* **Đầu ra:**
  - Chi tiết và/hoặc XML chứng từ TNCN được lưu theo phạm vi yêu cầu.
  - Trạng thái riêng cho từng chứng từ và loại tài nguyên.
  - Kết quả job/pha, thống kê thành công/thất bại và nguyên nhân lỗi nếu có.

### 2.13. SYNC-FR-013: Đồng bộ bổ sung chứng từ TNCN theo nhu cầu

* **Mục tiêu:** Thực hiện yêu cầu tải bổ sung từ TNCN cho tập chứng từ và loại tài nguyên cụ thể, không truy vấn lại danh sách hoặc mở rộng phạm vi yêu cầu.

* **Đầu vào:**
  - Mã job và mã module gửi yêu cầu (TNCN).
  - Mã tài khoản CQT.
  - Tập khóa định danh chứng từ cần tải bổ sung.
  - Loại tài nguyên cần tải bổ sung: chi tiết, XML hoặc cả hai.
  - Phiên CQT hợp lệ do TAXACC cung cấp khi thực thi.

* **Xử lý:**
  1. Tiếp nhận yêu cầu bổ sung theo cơ chế chung tại SYNC-FR-001; kiểm tra cấu trúc tập khóa và loại tài nguyên.
  2. Tạo job/trigger bổ sung riêng, ghi nhận nguồn yêu cầu TNCN và đưa vào hàng đợi theo chính sách ưu tiên của SYNC-BR-002.
  3. Lấy phiên CQT hợp lệ thông qua TAXACC.
  4. Với từng khóa chứng từ, chỉ tải loại tài nguyên được chỉ định trong yêu cầu.
  5. Không truy vấn lại danh sách chứng từ; không tự bổ sung khóa hoặc loại tài nguyên khác.
  6. Ghi nhận độc lập kết quả theo từng khóa và loại tài nguyên. Khóa không xác định được hoặc tài nguyên không có từ CQT được ghi nhận trạng thái tương ứng.
  7. Sau khi dữ liệu commit thành công, phát sự kiện theo cơ chế tích hợp.

* **Đầu ra:**
  - Dữ liệu bổ sung được lưu cho các chứng từ/tài nguyên hợp lệ thuộc tập yêu cầu.
  - Trạng thái xử lý riêng theo từng khóa và loại tài nguyên.
  - Kết quả job/trigger, lỗi và trường hợp không có tài nguyên (nếu có).
  - Không phát sinh tải dữ liệu ngoài tập khóa và loại tài nguyên được yêu cầu.

---

## 3. Yêu cầu Phi chức năng và Chính sách xử lý

### 3.1. Yêu cầu phi chức năng

|**Mã**|**Yêu cầu / ràng buộc**|**Phạm vi áp dụng**|
|---|---|---|
|NFR\-01|Tiếp nhận yêu cầu trả mã job ngay, không chờ batch hoàn tất\. Mục tiêu ưu tiên đồng bộ chi tiết một hóa đơn ≤ 5 giây \(theo INVOIC NFR\-01\); chỉ tiêu cho các tác vụ khác chưa xác định\.|FR\-001, FR\-005, FR\-011, FR\-012, FR\-013|
|NFR\-02|Chạy lại, retry, event lặp không tạo bản ghi trùng; job gián đoạn chạy tiếp được, không bỏ sót phần chưa xử lý\.|FR\-003 đến FR\-006, FR\-009, FR\-011 đến FR\-013|
|NFR\-03|Lỗi một chunk không làm mất kết quả chunk khác; checkpoint không nhảy qua chunk lỗi\.|FR\-003, FR\-004|
|NFR\-04|Có cơ chế giới hạn đồng thời, khóa phiên, khóa chunk, throttle khi gọi Cổng HĐĐT|FR\-003 đến FR\-006, FR\-011 đến FR\-013|
|NFR\-05|Quyền truy cập kiểm tra phía server theo vai trò và phạm vi tài khoản, không chỉ ẩn thao tác trên giao diện\.|FR\-001, FR\-007, FR\-010|
|NFR\-06|Không ghi mật khẩu, token vào log; có log theo trigger, đối tượng, chunk, pha\.|Toàn module|
|NFR\-07|Truy vấn lịch sử phân trang, đối chiếu bộ khóa dùng truy vấn có chỉ mục\.|FR\-003, FR\-006, FR\-010|
|NFR\-08|Thông báo lỗi rõ nguyên nhân bằng tiếng Việt; hỗ trợ Chrome, Firefox bản ổn định gần nhất \(màn Cấu hình, Lịch sử\)\.|FR\-007, FR\-010|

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

- **API trạng thái \(SYNC → module nghiệp vụ\):** theo mục 3.2.3. Trả trạng thái job, tiến độ chunk/pha, trạng thái từng hóa đơn \(job bổ sung\), thống kê thiếu chi tiết, thiếu XML, không tải được, nguyên nhân lỗi\.

- **Event \(SYNC → RISK, TBSS, INVOIC\):** SYNC\-BR\-012\. Phát sau commit, mang định danh và metadata\.

- **API TAXACC \(SYNC → TAXACC\):** lấy phiên hợp lệ, danh sách tài khoản và cấu hình luồng; nhận thông báo thay đổi cấu hình \(FR\-009\)\.

---
