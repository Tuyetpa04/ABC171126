# DOC-04 — Quy tắc Nghiệp vụ Phân hệ Chứng từ Khấu trừ Thuế TNCN (TNCN)

| **Phiên bản** | **Ngày** | **Tác giả** | **Trạng thái** |
| ------------- | -------- | ----------- | -------------- |
| 0.1 | 2026-12-28 | BA | Draft |

> **Phân hệ:** `TNCN` — Quản lý Chứng từ Khấu trừ Thuế Thu nhập Cá nhân Điện tử  
> **Căn cứ tài liệu:** `BRD-TNCN.md`; `FS-TNCN.md`.  
> **Căn cứ pháp lý:** Nghị định số 254/2026/NĐ-CP; Thông tư số 91/2026/TT-BTC; Quyết định số 1233/QĐ-CT ngày 27/08/2026.

---

## 1. Danh mục Quy tắc Nghiệp vụ (Business Rules Register)

| **ID** | **Tên Quy tắc** | **Mô tả Tóm tắt Rule** | **Loại Rule** | **Mức ưu tiên** | **Trace (UC / FR)** |
|:---:|---|---|:---:|:---:|:---:|
| **TNCN-BR-001** | Phạm vi dữ liệu và phân quyền TNCN | Chỉ truy cập chứng từ thuộc tài khoản CQT trong phạm vi người dùng được phân quyền tại TNCN; không dùng chung quyền với TAXACC. | Authorization | Must | TNCN-UC-001–008; TNCN-FR-001–008 |
| **TNCN-BR-002** | Điều kiện tìm kiếm và lọc chứng từ | Kiểm tra khoảng ngày; chuẩn hóa MST/CCCD và áp dụng điều kiện tìm kiếm theo quy tắc đã xác định; làm mới lựa chọn và tổng tiền khi tìm kiếm mới. | Validation | Must | TNCN-UC-001; TNCN-FR-001 |
| **TNCN-BR-003** | Phân biệt trạng thái chứng từ và trạng thái tài sản | Trạng thái pháp lý của chứng từ độc lập với trạng thái sẵn sàng của XML, PDF và dữ liệu chi tiết trong Kho chứng từ. | Classification | Must | TNCN-UC-001–005; TNCN-FR-001–005 |
| **TNCN-BR-004** | Tổng hợp chỉ tiêu tiền | Tổng tiền được tính theo tập chứng từ thuộc bộ lọc hiện tại, gồm tổng thu nhập chịu thuế, tổng thu nhập tính thuế và tổng thuế TNCN đã khấu trừ. | Computation | Must | TNCN-UC-001; TNCN-FR-001 |
| **TNCN-BR-005** | Ưu tiên nguồn bản thể hiện | Khi xem hoặc in, chọn bản thể hiện theo thứ tự PDF đơn vị, PDF khác trong kho, sau đó HTML; PDF đơn vị không ghi đè PDF gốc CQT. | Processing / Display | Must | TNCN-UC-002, TNCN-UC-005; TNCN-FR-002, TNCN-FR-005 |
| **TNCN-BR-006** | Giới hạn tải và in hàng loạt | Mỗi lượt tải hoặc in hàng loạt xử lý từ 1 đến 100 chứng từ; kết quả chỉ gồm các chứng từ đủ điều kiện. | Validation / Output | Must | TNCN-UC-004, TNCN-UC-005; TNCN-FR-004, TNCN-FR-005 |
| **TNCN-BR-007** | Bổ sung dữ liệu/XML còn thiếu | TNCN gửi yêu cầu bổ sung XML hoặc dữ liệu cần thiết sang SYNC; SYNC thực hiện đồng bộ và quản lý job/lịch sử, TNCN xử lý theo kết quả trả về. | Integration | Must | TNCN-UC-002, TNCN-UC-003, TNCN-UC-004, TNCN-UC-005; TNCN-FR-002–005 |
| **TNCN-BR-008** | Quản lý PDF đơn vị và tệp đính kèm | Kiểm soát định dạng, dung lượng, số lượng và thao tác quản lý tệp; bảo toàn tệp gốc từ CQT. | File Management / Security | Should | TNCN-UC-002, TNCN-UC-006; TNCN-FR-002, TNCN-FR-006 |
| **TNCN-BR-009** | Đồng bộ ngay từ TNCN | Kiểm tra tài khoản, khoảng ngày, điều kiện token/cấu hình trước khi gửi yêu cầu đồng bộ sang SYNC; khoảng ngày tối đa 31 ngày và chia chunk tối đa 7 ngày. | Integration / Validation | Must | TNCN-UC-008; TNCN-FR-008 |
| **TNCN-BR-010** | Ghi chú nội bộ chứng từ | Mỗi chứng từ có tối đa một ghi chú nội bộ, không quá 500 ký tự; xóa trắng và lưu để gỡ ghi chú. | Data Management | Should | TNCN-UC-007; TNCN-FR-007 |

---

## 2. Chi tiết Quy tắc Nghiệp vụ (Detailed Business Rules Specification)

### 2.1. TNCN-BR-001 — Phạm vi dữ liệu và phân quyền TNCN

* **Statement:** Người dùng chỉ được xem và thao tác trên chứng từ TNCN thuộc các tài khoản CQT nằm trong phạm vi được phân quyền tại phân hệ TNCN. Quyền truy cập TNCN được quản lý độc lập, không sử dụng thay thế hoặc kế thừa quyền của TAXACC.

* **Condition:** Khi truy cập danh sách, xem chi tiết, xem/tải XML/PDF, in chứng từ hoặc quản lý tệp đính kèm và ghi chú.

* **Action:**
  1. Xác định người dùng hiện tại và phạm vi tài khoản CQT được phân quyền tại TNCN.
  2. Chỉ truy vấn và hiển thị chứng từ thuộc phạm vi tài khoản được phép.
  3. Áp dụng cùng phạm vi quyền khi truy cập dữ liệu chi tiết, XML/PDF, tệp đính kèm và ghi chú; không chỉ giới hạn ở màn hình danh sách.
  4. Việc chọn tài khoản CQT trong bộ lọc chỉ cho phép chọn tài khoản thuộc phạm vi được phân quyền.
  5. Việc TAXACC quản lý thông tin tài khoản CQT và phiên/kết nối CQT không làm thay đổi cơ chế phân quyền nghiệp vụ của TNCN.

* **Exception:** Nếu người dùng truy cập chứng từ hoặc tài khoản ngoài phạm vi được phân quyền, từ chối truy cập/thao tác và không trả dữ liệu tương ứng.

* **Source:** `BRD-TNCN.md`; `FS-TNCN.md`.

### 2.2. TNCN-BR-002 — Điều kiện tìm kiếm và lọc chứng từ

* **Statement:** TNCN chỉ thực hiện truy vấn danh sách theo các điều kiện tìm kiếm hợp lệ; các điều kiện lọc được kết hợp để xác định tập chứng từ cần hiển thị.

* **Condition:** Khi người dùng nhập/chọn điều kiện và thực hiện tìm kiếm danh sách chứng từ TNCN.

* **Action:**
  1. Kiểm tra khoảng ngày; **Từ ngày** không được lớn hơn **Đến ngày**.
  2. Với giá trị MST/CCCD, loại bỏ khoảng trắng ở đầu và cuối trước khi truy vấn.
  3. Tìm kiếm MST/CCCD theo điều kiện chứa trên cả trường MST và CCCD của người nộp thuế.
  4. Kết hợp các điều kiện lọc được hỗ trợ, gồm tài khoản CQT, MST/CCCD, tên người nộp thuế, trạng thái chứng từ, khoảng ngày lập, trạng thái tài sản, số chứng từ và ký hiệu chứng từ.
  5. Khi người dùng thực hiện tìm kiếm mới, xóa lựa chọn dòng cũ và kết quả tổng tiền đã tính trước đó.
  6. Hiển thị kết quả theo cơ chế phân trang/lazy load và các cột được cấu hình.

* **Exception:** Nếu Từ ngày lớn hơn Đến ngày, thông báo điều kiện ngày không hợp lệ và không thực hiện truy vấn theo điều kiện đó.

* **Source:** `BRD-TNCN.md`; `FS-TNCN.md`.

### 2.3. TNCN-BR-003 — Phân biệt trạng thái chứng từ và trạng thái tài sản

* **Statement:** Trạng thái pháp lý/nghiệp vụ của chứng từ và trạng thái sẵn sàng của tài sản kỹ thuật trong Kho chứng từ là hai nhóm thông tin độc lập, không được sử dụng thay thế cho nhau.

* **Condition:** Khi hiển thị danh sách, lọc chứng từ hoặc xác định khả năng xem, tải và in dữ liệu.

* **Action:**
  1. Hiển thị trạng thái pháp lý/nghiệp vụ của chứng từ theo dữ liệu chứng từ, gồm các trạng thái được hệ thống hỗ trợ như Mới, Điều chỉnh, Thay thế, Bị điều chỉnh, Bị thay thế và Hủy.
  2. Hiển thị/truy vấn trạng thái tài sản riêng biệt, gồm XML đã có/chưa có, PDF đã có và dữ liệu chi tiết đã có.
  3. Không diễn giải các cờ `xml_done`, `xml_pending`, `pdf_done`, `detail_done` thành trạng thái pháp lý của chứng từ.
  4. Sử dụng trạng thái tài sản để xác định dữ liệu nào có thể xem/tải/in hoặc cần gửi yêu cầu bổ sung.

* **Exception:** Nếu trạng thái tài sản chưa sẵn sàng, không suy luận rằng chứng từ không tồn tại hoặc đã bị hủy; chuyển sang xử lý thiếu dữ liệu theo BR-007.

* **Source:** `BRD-TNCN.md`; `FS-TNCN.md`.

### 2.4. TNCN-BR-004 — Tổng hợp chỉ tiêu tiền

* **Statement:** TNCN hỗ trợ tính tổng các chỉ tiêu tiền trên tập chứng từ phù hợp với bộ lọc hiện tại để phục vụ đối soát.

* **Condition:** Khi người dùng yêu cầu xem tổng tiền tại màn hình danh sách chứng từ.

* **Action:**
  1. Sử dụng tập chứng từ thuộc bộ lọc hiện tại và phạm vi tài khoản người dùng được phép truy cập.
  2. Tính tổng thu nhập chịu thuế.
  3. Tính tổng thu nhập tính thuế.
  4. Tính tổng số thuế TNCN đã khấu trừ.
  5. Hiển thị kết quả tổng hợp tương ứng với tập dữ liệu hiện tại.
  6. Khi điều kiện tìm kiếm thay đổi, loại bỏ kết quả tổng tiền cũ; chỉ hiển thị kết quả tính theo tập dữ liệu mới sau khi được yêu cầu/tính lại.

* **Exception:** Nếu không có chứng từ phù hợp, hiển thị kết quả tổng bằng 0 hoặc trạng thái không có dữ liệu theo quy ước giao diện; không sử dụng tổng tiền của lần tìm kiếm trước.

* **Source:** `BRD-TNCN.md`; `FS-TNCN.md`.

### 2.5. TNCN-BR-005 — Ưu tiên nguồn bản thể hiện

* **Statement:** Khi xem hoặc in chứng từ, TNCN lựa chọn bản thể hiện theo thứ tự ưu tiên: PDF đơn vị, PDF khác trong Kho chứng từ, sau đó HTML.

* **Condition:** Khi người dùng mở chi tiết hoặc yêu cầu in một/nhiều chứng từ.

* **Action:**
  1. Kiểm tra PDF đơn vị được người dùng tải lên và đánh dấu là nguồn ưu tiên (`has_pdf_don_vi`).
  2. Nếu không có PDF đơn vị phù hợp, sử dụng PDF khác hiện có trong Kho chứng từ.
  3. Nếu không có PDF phù hợp, sử dụng bản thể hiện HTML.
  4. Với thao tác in nhiều, áp dụng thứ tự ưu tiên riêng cho từng chứng từ; chỉ tổng hợp các bản thể hiện đủ điều kiện.
  5. Khi người dùng tải lên PDF đơn vị hợp lệ, cập nhật nguồn bản thể hiện ưu tiên mà không xóa hoặc ghi đè PDF gốc của CQT.

* **Exception:** Nếu không có PDF và dữ liệu HTML chưa sẵn sàng, không tạo bản thể hiện giả định; xử lý bổ sung dữ liệu theo BR-007 và thông báo trạng thái nếu chưa thể hiển thị/in.

* **Source:** `BRD-TNCN.md`; `FS-TNCN.md`; Nghị định số 254/2026/NĐ-CP; Thông tư số 91/2026/TT-BTC.

### 2.6. TNCN-BR-006 — Giới hạn tải và in hàng loạt

* **Statement:** Mỗi lượt tải XML hàng loạt, tải PDF hàng loạt hoặc in nhiều chứng từ chỉ xử lý tối thiểu 1 và tối đa 100 chứng từ.

* **Condition:** Khi người dùng chọn nhiều chứng từ và thực hiện tải XML, tải PDF hoặc in.

* **Action:**
  1. Kiểm tra số lượng chứng từ được chọn trước khi xử lý.
  2. Chấp nhận số lượng từ 1 đến 100 chứng từ cho mỗi lượt.
  3. Với tải hàng loạt, chỉ đưa vào kết quả các chứng từ có tệp tương ứng sẵn sàng hoặc đã bổ sung thành công.
  4. Với nhánh tải PDF hàng loạt, xác định dữ liệu đủ điều kiện theo trạng thái chi tiết/tài sản PDF, bao gồm điều kiện `assets.detail.done` theo luồng hệ thống.
  5. Đóng gói các tệp tải được thành ZIP.
  6. Nếu có chứng từ không tải được, ghi nhận danh sách và nguyên nhân vào `DanhSachChungTuChuaTaiDuoc.txt` trong gói ZIP.
  7. Với in nhiều, chỉ tổng hợp bản thể hiện đủ điều kiện; chứng từ thiếu dữ liệu hoặc xử lý thất bại được loại khỏi lượt in và thông báo kết quả.

* **Exception:** Nếu số lượng vượt 100, từ chối lượt thao tác và yêu cầu người dùng giảm số lượng. Nếu không có tệp nào tải được, thông báo không có dữ liệu tải xuống và không tạo ZIP rỗng.

* **Source:** `BRD-TNCN.md`; `FS-TNCN.md`.

### 2.7. TNCN-BR-007 — Bổ sung dữ liệu/XML còn thiếu

* **Statement:** Khi dữ liệu XML hoặc dữ liệu chi tiết cần cho thao tác chưa có trong Kho chứng từ, TNCN gửi yêu cầu bổ sung sang SYNC. SYNC chịu trách nhiệm tiếp nhận, thực hiện đồng bộ và quản lý job/lịch sử đồng bộ; TNCN không trực tiếp thực hiện đồng bộ với CQT.

* **Condition:** Khi người dùng xem XML, xem chi tiết, tải XML/PDF hoặc in chứng từ mà dữ liệu cần thiết chưa sẵn sàng.

* **Action:**
  1. Xác định loại dữ liệu còn thiếu: XML, PDF hoặc dữ liệu chi tiết.
  2. Tạo yêu cầu bổ sung với định danh chứng từ và loại dữ liệu cần bổ sung.
  3. Gửi yêu cầu từ TNCN sang SYNC; không gửi trực tiếp yêu cầu đến CQT.
  4. SYNC tiếp nhận yêu cầu, tạo/thực hiện job bổ sung và cập nhật kết quả vào Kho chứng từ theo trách nhiệm của SYNC.
  5. TNCN tiếp nhận trạng thái/kết quả trả về, sau đó truy xuất lại dữ liệu từ Kho chứng từ khi dữ liệu đã sẵn sàng.
  6. Với xem XML, chỉ mở nội dung XML khi XML đã có; hiển thị ở chế độ chỉ đọc.
  7. Với tải/in hàng loạt, xử lý trạng thái từng chứng từ; cho phép tiếp tục với phần dữ liệu đã sẵn sàng theo lựa chọn của người dùng.
  8. TAXACC chỉ đảm nhiệm quản lý tài khoản CQT và phiên/kết nối CQT; không quản lý job hoặc lịch sử đồng bộ.

* **Exception:** Nếu SYNC không tiếp nhận, xử lý thất bại hoặc timeout, thông báo trạng thái/lỗi theo kết quả nhận được; không tạo XML/PDF hoặc bản thể hiện giả định và không coi dữ liệu là đã bổ sung thành công.

* **Source:** `BRD-TNCN.md`; `FS-TNCN.md`.

### 2.8. TNCN-BR-008 — Quản lý PDF đơn vị và tệp đính kèm

* **Statement:** TNCN cho phép người dùng tải lên PDF đơn vị và quản lý tệp đính kèm liên quan đến chứng từ; tệp tải lên phải đáp ứng giới hạn định dạng, dung lượng và số lượng.

* **Condition:** Khi người dùng tải lên PDF đơn vị hoặc thêm, xem/tải, sửa mô tả, xóa tệp đính kèm tại chứng từ.

* **Action:**
  1. PDF đơn vị chỉ chấp nhận định dạng PDF (`application/pdf`) và dung lượng tối đa 5 MB/tệp.
  2. Tệp đính kèm chấp nhận các định dạng PDF, PNG, JPG/JPEG, DOCX và XLSX.
  3. Dung lượng tối đa của mỗi tệp đính kèm là 5 MB; số lượng tối đa là 10 tệp trên một chứng từ.
  4. Không tiếp nhận tệp thực thi hoặc tệp mã lệnh như `.exe`, `.bat`, `.sh`, `.js` và các định dạng không được hỗ trợ.
  5. Cho phép xem/tải tệp đã đính kèm, cập nhật mô tả và xóa tệp theo thao tác người dùng.
  6. Việc tải lên PDF đơn vị chỉ thay đổi nguồn bản thể hiện ưu tiên; không xóa hoặc ghi đè PDF gốc từ CQT.
  7. Tệp đính kèm được gắn với đúng chứng từ và chỉ người có quyền truy cập chứng từ mới được xem/tải.

* **Exception:** Từ chối tệp sai định dạng, vượt dung lượng hoặc vượt số lượng cho phép; thông báo nguyên nhân và không lưu tệp bị từ chối.

* **Source:** `BRD-TNCN.md`; `FS-TNCN.md`.

### 2.9. TNCN-BR-009 — Đồng bộ ngay từ TNCN

* **Statement:** TNCN cung cấp thao tác Đồng bộ ngay để người dùng khởi tạo yêu cầu đồng bộ theo tài khoản CQT và khoảng ngày. TNCN kiểm tra dữ liệu đầu vào và điều kiện trước khi gửi yêu cầu sang SYNC; SYNC thực hiện đồng bộ và quản lý lịch sử.

* **Condition:** Người dùng chọn **Đồng bộ ngay**, tài khoản CQT, Từ ngày và Đến ngày tại phân hệ TNCN.

* **Action:**
  1. Kiểm tra tài khoản CQT được chọn thuộc phạm vi người dùng được phép thao tác tại TNCN.
  2. Kiểm tra Từ ngày không lớn hơn Đến ngày.
  3. Kiểm tra Đến ngày không nằm trong tương lai.
  4. Kiểm tra khoảng thời gian yêu cầu không vượt quá 31 ngày.
  5. Kiểm tra điều kiện token/kết nối và cấu hình cho phép đồng bộ của tài khoản, bao gồm `account.sync_chung_tu.sync = true`.
  6. Nếu dữ liệu hợp lệ, TNCN gửi yêu cầu đồng bộ sang SYNC với tài khoản và khoảng ngày đã chọn.
  7. SYNC tiếp nhận yêu cầu, tạo và thực hiện đồng bộ; việc chia chunk thời gian tối đa 7 ngày/lần và quản lý job/lịch sử thuộc SYNC.
  8. TNCN hiển thị phản hồi tiếp nhận hoặc trạng thái do SYNC trả về; không tự quản lý hàng đợi, retry, checkpoint hoặc lịch sử đồng bộ.

* **Exception:** Nếu dữ liệu nhập không hợp lệ hoặc điều kiện token/cấu hình không đáp ứng, không gửi yêu cầu sang SYNC và thông báo nguyên nhân. Nếu SYNC không tiếp nhận yêu cầu, hiển thị lỗi theo phản hồi.

* **Source:** `BRD-TNCN.md`; `FS-TNCN.md`.

### 2.10. TNCN-BR-010 — Ghi chú nội bộ chứng từ

* **Statement:** Mỗi chứng từ TNCN có tối đa một ghi chú nội bộ do người dùng quản lý; nội dung ghi chú không vượt quá 500 ký tự.

* **Condition:** Khi người dùng thêm, sửa hoặc xóa ghi chú tại danh sách hoặc màn hình chi tiết chứng từ.

* **Action:**
  1. Cho phép tạo một ghi chú nội bộ cho mỗi chứng từ.
  2. Giới hạn nội dung ghi chú tối đa 500 ký tự.
  3. Khi cập nhật, nội dung mới thay thế nội dung ghi chú hiện tại.
  4. Khi người dùng xóa trắng nội dung và lưu, hệ thống gỡ ghi chú khỏi chứng từ.
  5. Khi người dùng hủy thao tác trước khi lưu, giữ nguyên nội dung ghi chú hiện tại.

* **Exception:** Nếu nội dung vượt quá 500 ký tự, không lưu và thông báo giới hạn cho người dùng.

* **Source:** `BRD-TNCN.md`; `FS-TNCN.md`.

---
