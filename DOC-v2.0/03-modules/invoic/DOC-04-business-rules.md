# DOC-04 — Quy tắc Nghiệp vụ Phân hệ Quản lý Hóa đơn (INVOIC)

| Phiên bản | Ngày | Tác giả | Trạng thái |
|:---:|:---:|:---:|:---:|
| 2.0 | 2026-11-08 | BA | Baseline Unified v2.0 |

> **Phân hệ:** `INVOIC` — Quản lý Hóa đơn Mua vào / Bán ra  
> **Căn cứ tài liệu gốc:** `mSMI - Tài liệu HDSD...docx` (Mục 6), `mSMI - Tài liệu thiết kế CSDL.docx` (Danh mục hóa đơn, chứng từ đính kèm, nhãn phân loại), `App hóa đơn vào_ ra SMI.xlsx`, `[mSMI] Document API.docx`.  
> **Căn cứ pháp lý:** Nghị định 123/2020/NĐ-CP, Thông tư 78/2021/TT-BTC, Thông tư 80/2021/TT-BTC.

---

## 1. Danh mục Quy tắc Nghiệp vụ (Business Rules Register)

| ID | Tên Quy tắc | Mô tả Tóm tắt Rule | Loại Rule | Mức ưu tiên | Trace (UC / FR) |
|:---:|---|---|:---:|:---:|:---:|
| **INVOIC-BR-001** | Khóa định danh Hóa đơn | Xác định duy nhất hóa đơn bằng tổ hợp 4 tiêu chí nghiệp vụ; sử dụng khóa này để nhận diện đúng hóa đơn khi xem, cập nhật dữ liệu và quản lý tệp đính kèm, tránh thao tác nhầm bản ghi. | Validation / Integrity | Must | INVOIC-UC-001<br>INVOIC-FR-001 |
| **INVOIC-BR-002** | Phân loại Chiều Hóa đơn & Máy tính tiền | Phân định rạch ròi 4 luồng dữ liệu độc lập: Hóa đơn Mua vào, Hóa đơn Bán ra, Hóa đơn Mua vào máy tính tiền, Hóa đơn Bán ra máy tính tiền. | Validation / Security | Must | INVOIC-UC-001<br>INVOIC-FR-001 |
| **INVOIC-BR-003** | Quản lý Ngày kê khai Hóa đơn | Cho phép gán, cập nhật hoặc hủy ngày kê khai; trạng thái kê khai của hóa đơn được xác định theo giá trị ngày kê khai đã lưu. | State / Validation | Must | INVOIC-UC-006<br>INVOIC-FR-005 |
| **INVOIC-BR-004** | Tải hàng loạt & Đóng gói ZIP | Giới hạn tối đa 100 hóa đơn mỗi lần tải hàng loạt; đóng gói các tệp được yêu cầu vào ZIP theo quy tắc đặt tên thống nhất và thông báo các tệp không thể tải. | Processing / Output | Must | INVOIC-UC-004<br>INVOIC-FR-003 |
| **INVOIC-BR-005** | Ẩn/Hiện Cảnh báo Hóa đơn & Lưu vết | Người dùng có quyền phù hợp được ẩn hoặc hiện cảnh báo trên hóa đơn; hệ thống phải bảo toàn trạng thái cảnh báo do RISK xác định và lưu vết thao tác của người dùng. | Authorization / Audit | Should | INVOIC-UC-001<br>INVOIC-FR-006 |
| **INVOIC-BR-006** | Giới hạn & Kiểm soát Tệp Đính kèm Chứng từ | Cho phép đính kèm hồ sơ chứng từ (PDF, PNG, JPG, DOCX, XLSX dung lượng $\le$ 10MB); áp dụng tiêu chuẩn mã hóa lưu trữ an toàn để bảo mật số liệu tài chính doanh nghiệp. | Security / Storage | Should | INVOIC-UC-007<br>INVOIC-FR-006 |

| **INVOIC-BR-008** | Quản lý & Gán Nhãn Phân loại Chi phí | Cho phép doanh nghiệp tự định nghĩa danh mục nhãn màu và gán nhiều nhãn cho hóa đơn phục vụ phân loại hạch toán chi phí nội bộ và trích xuất báo cáo quản trị. | Classification / Metadata | Should | INVOIC-UC-005<br>INVOIC-FR-004 |

---

## 2. Chi tiết Quy tắc Nghiệp vụ (Detailed Business Rules Specification)

### 2.1. INVOIC-BR-001 — Khóa định danh Hóa đơn (Invoice Identity Key)
* **Phát biểu quy tắc (Statement):** Mỗi hóa đơn trong phạm vi một đơn vị/tài khoản doanh nghiệp được nhận diện bằng một khóa nghiệp vụ thống nhất. Hệ thống phải sử dụng khóa này để xác định đúng bản ghi hóa đơn khi người dùng xem, cập nhật dữ liệu hoặc quản lý tệp đính kèm; không tạo hoặc thao tác nhầm trên một hóa đơn khác có cùng thông tin định danh.
* **Điều kiện áp dụng (Condition):** Khi hệ thống xác định hóa đơn cần thao tác hoặc khi người dùng thực hiện cập nhật thông tin, thêm/xóa tệp đính kèm cho hóa đơn.
* **Hành động & Quy trình xử lý nghiệp vụ (Business Workflow):**
  1. **Tổ hợp định danh duy nhất (Unique Business Key):** Một hóa đơn được xác định bằng tổ hợp 4 thông tin:
     * **Mã số thuế bên bán** (`nbmst`): Mã số thuế của người xuất hóa đơn.
     * **Ký hiệu mẫu số hóa đơn** (`khmshdon`): Ví dụ `1` (Hóa đơn GTGT), `2` (Hóa đơn bán hàng).
     * **Ký hiệu hóa đơn** (`khhdon`): Ví dụ `C24TAV`, `1C24MAA`.
     * **Số hóa đơn** (`shdon`): Chuẩn hóa dưới dạng số tự nhiên, loại bỏ các số 0 vô nghĩa ở đầu; ví dụ `00000125` được chuẩn hóa thành `125`.
  2. **Sử dụng khóa định danh khi thao tác:** Trước khi cập nhật dữ liệu hóa đơn hoặc thêm/xóa tệp đính kèm, hệ thống xác định bản ghi theo đầy đủ tổ hợp 4 tiêu chí trên và thực hiện thao tác trên đúng hóa đơn đó.
  3. **Bảo toàn liên kết dữ liệu:** Tệp đính kèm và dữ liệu nghiệp vụ được cập nhật phải gắn với đúng bản ghi hóa đơn đã được xác định; việc cập nhật không làm thay đổi khóa định danh của hóa đơn.
* **Xử lý ngoại lệ (Exception Handling):**
  - Nếu thiếu một trong các thành phần bắt buộc của khóa định danh, hệ thống không thực hiện thao tác cần định danh và thông báo dữ liệu không đủ để xác định hóa đơn.
* **Căn cứ pháp lý & Nguồn:**
  - Điều 10 Nghị định 123/2020/NĐ-CP (Quy định về ký hiệu mẫu số, ký hiệu hóa đơn và số hóa đơn).
  - Tài liệu thiết kế CSDL mSMI (Bảng hóa đơn `invoiceraws`).

---

### 2.2. INVOIC-BR-002 — Phân loại Chiều Hóa đơn & Máy tính tiền (Invoice Direction & SCO)
* **Phát biểu quy tắc (Statement):** Hệ thống phân định rạch ròi 4 nhóm luồng hóa đơn độc lập, đảm bảo không nhầm lẫn số liệu kế toán đầu vào - đầu ra và tờ khai thuế của doanh nghiệp:
  1. Hóa đơn Mua vào thông thường (`purchase`)
  2. Hóa đơn Bán ra thông thường (`sold`)
  3. Hóa đơn Mua vào khởi tạo từ máy tính tiền (`purchase_sco`)
  4. Hóa đơn Bán ra khởi tạo từ máy tính tiền (`sold_sco`)
* **Điều kiện áp dụng (Condition):** Khi hệ thống phân loại hóa đơn để quản lý, hiển thị và tra cứu theo chiều hóa đơn và loại hóa đơn.
* **Hành động & Quy trình xử lý nghiệp vụ (Business Workflow):**
  1. **Quy tắc phân định Chiều Hóa đơn (Mua vào / Bán ra):**
     * Nếu **Mã số thuế bên bán** trùng khớp với Mã số thuế của đơn vị đang quản lý: Tự động phân loại luồng **Hóa đơn Bán ra**.
     * Nếu **Mã số thuế bên mua** trùng khớp với Mã số thuế của đơn vị đang quản lý: Tự động phân loại luồng **Hóa đơn Mua vào**.
     * *Trường hợp giao dịch nội bộ (giữa trụ sở chính và chi nhánh có cùng MST 10 số):* Hệ thống căn cứ theo mã số chi nhánh 3 số ở đuôi hoặc nguồn tiếp nhận từ phân hệ tra cứu tương ứng của Cổng Thuế để xếp đúng luồng.
  2. **Quy tắc nhận diện Hóa đơn Khởi tạo từ Máy tính tiền (SCO):**
     * Căn cứ ký tự thứ 5 của Ký hiệu hóa đơn: Nếu mang ký tự `M` (ví dụ: `1C24MAA`, `2C24MTT`) theo quy chuẩn Thông tư 78/2021/TT-BTC, hoặc có cờ xác nhận máy tính tiền từ Cơ quan Thuế: Hệ thống tự động phân loại vào nhóm **Máy tính tiền** (`purchase_sco` hoặc `sold_sco`).
     * Hóa đơn máy tính tiền được quản lý theo cơ chế riêng: Không bắt buộc có chữ ký số của người bán khi lập, mã của CQT là chuỗi ký tự cấp tự động theo dải số đã đăng ký.
  3. **Kiểm soát độc lập luồng hiển thị:**
     * Mọi chức năng tìm kiếm, xem danh sách, kết xuất báo cáo và đối soát rủi ro đều phân tách riêng biệt theo từng chiều hóa đơn, tránh tuyệt đối việc tính nhầm chi phí mua vào sang doanh thu bán ra.
* **Căn cứ pháp lý & Nguồn:**
  - Điều 8 Thông tư 78/2021/TT-BTC (Quy định về hóa đơn điện tử khởi tạo từ máy tính tiền có mã của cơ quan thuế).

---

### 2.3. INVOIC-BR-003 — Quản lý Ngày kê khai Hóa đơn (`nkekhai`)
* **Phát biểu quy tắc (Statement):** Ngày kê khai là thông tin do kế toán viên quản lý trên từng hóa đơn, dùng để xác định hóa đơn đã được kê khai hay chưa. Hệ thống phải hỗ trợ gán, cập nhật và hủy ngày kê khai.
* **Điều kiện áp dụng (Condition):** Kế toán viên chọn một hoặc nhiều hóa đơn và thực hiện chức năng "Gán ngày kê khai", cập nhật ngày đã gán hoặc "Hủy ngày kê khai".
* **Hành động & Quy trình xử lý nghiệp vụ (Business Workflow):**
  1. **Gán ngày kê khai:**
     * Kế toán viên chọn ngày kê khai cho hóa đơn (ví dụ: `31/03/2026`).
     * Hệ thống lưu ngày được chọn vào trường `nkekhai` của hóa đơn.
     * Khi trường `nkekhai` có giá trị, hóa đơn được xác định là **Đã kê khai**; giao diện hiển thị ngày kê khai tương ứng.
  2. **Cập nhật ngày kê khai:**
     * Kế toán viên có thể thay đổi ngày kê khai đã gán.
     * Hệ thống cập nhật giá trị `nkekhai` theo ngày mới được chọn; trạng thái kê khai vẫn là **Đã kê khai**.
  3. **Hủy ngày kê khai:**
     * Kế toán viên thực hiện chức năng "Hủy ngày kê khai".
     * Hệ thống xóa giá trị `nkekhai`; hóa đơn chuyển về trạng thái **Chưa kê khai**.
* **Xử lý ngoại lệ (Exception Handling):**
  - Nếu hóa đơn có trạng thái thuế bất thường như đã bị hủy hoặc bị thay thế, hệ thống hiển thị cảnh báo trước khi người dùng xác nhận gán hoặc cập nhật ngày kê khai.
* **Nguồn tham chiếu:**
  - Luật Quản lý Thuế số 38/2019/QH14; Thông tư 80/2021/TT-BTC.

---

### 2.4. INVOIC-BR-004 — Tải hàng loạt & Đóng gói ZIP (Batch Download ZIP)
* **Phát biểu quy tắc (Statement):** Khi kế toán viên yêu cầu tải hàng loạt hóa đơn, hệ thống hỗ trợ gom tối đa 100 hóa đơn trong một lần tải nén ZIP. Quy tắc này điều chỉnh việc lựa chọn hóa đơn, đóng gói tệp tải xuống và thông báo kết quả tải.
* **Điều kiện áp dụng (Condition):** Kế toán viên chọn các hóa đơn trên danh sách và chọn "Tải nhiều XML", "Tải nhiều PDF" hoặc "Tải tệp ZIP tổng hợp".
* **Hành động & Quy trình xử lý nghiệp vụ (Business Workflow):**
  1. **Giới hạn số lượng:**
     * Mỗi lần tải hàng loạt cho phép chọn tối đa **100 hóa đơn**.
     * Nếu số hóa đơn được chọn vượt quá 100, hệ thống thông báo và yêu cầu người dùng thu hẹp lựa chọn hoặc chia thành nhiều lần tải.
  2. **Quy tắc đóng gói và đặt tên tệp:**
     * Hệ thống đóng gói các tệp tương ứng với loại tải mà người dùng đã chọn vào một tệp ZIP.
     * Tên tệp hóa đơn bên trong ZIP theo định dạng: `[MST_Người_Bán]_[MST_Người_Mua]_[Ký_Hiệu]_[Số_Hóa_Đơn].[Định_Dạng]`.
     * Quy tắc đặt tên giúp kế toán nhận diện và sắp xếp tệp theo thông tin hóa đơn.
  3. **Thông báo kết quả tải:**
     * Nếu có hóa đơn không có sẵn tệp thuộc loại được yêu cầu tải, hệ thống vẫn đóng gói các tệp tải được.
     * Hệ thống tạo tệp `DanhSachHoaDonChuaTaiDuoc.txt` trong ZIP, liệt kê hóa đơn chưa tải được và lý do tương ứng để người dùng theo dõi.
* **Xử lý ngoại lệ (Exception Handling):**
  - Nếu không có hóa đơn nào có tệp phù hợp để tải, hệ thống thông báo không có dữ liệu tải xuống thay vì tạo ZIP rỗng.
* **Nguồn tham chiếu:**
  - `App hóa đơn vào_ ra SMI.xlsx` (Sheet Hóa đơn), Hướng dẫn sử dụng phần mềm quản lý hóa đơn mSMI.

---

### 2.5. INVOIC-BR-005 — Ẩn/Hiện Cảnh báo Hóa đơn & Lưu vết (`hide_status`)
* **Phát biểu quy tắc (Statement):** INVOIC cho phép người dùng có quyền phù hợp ẩn hoặc hiện cảnh báo rủi ro trên hóa đơn. Thao tác này chỉ thay đổi trạng thái hiển thị cảnh báo, không thay đổi kết quả kiểm tra, mức độ rủi ro hoặc dữ liệu cảnh báo gốc do RISK xác định.
* **Điều kiện áp dụng (Condition):** Người dùng mở hóa đơn đang có cảnh báo và thực hiện thao tác "Ẩn cảnh báo" hoặc "Hiện cảnh báo".
* **Hành động & Quy trình xử lý nghiệp vụ (Business Workflow):**
  1. **Phân quyền thao tác:**
     * Chỉ người dùng sở hữu tài khoản quản lý đơn vị hoặc nhân viên được cấp quyền quản lý hóa đơn của MST đó mới được thực hiện thao tác ẩn/hiện cảnh báo.
  2. **Ẩn cảnh báo:**
     * Khi người dùng chọn "Ẩn cảnh báo", hệ thống cập nhật trạng thái ẩn của cảnh báo trên hóa đơn.
     * Cảnh báo không còn hiển thị trong danh sách cảnh báo đang cần người dùng theo dõi; thông tin và mức độ cảnh báo gốc vẫn được bảo toàn.
  3. **Hiện lại cảnh báo:**
     * Khi người dùng chọn "Hiện cảnh báo", hệ thống bỏ trạng thái ẩn.
     * Cảnh báo được hiển thị lại theo trạng thái và mức độ do RISK cung cấp; hệ thống không tự tính toán hoặc thay đổi kết quả đánh giá rủi ro.
  4. **Lưu vết thao tác:**
     * Hệ thống ghi nhận thời điểm thao tác, người thực hiện và lý do ẩn/hiện (nếu được yêu cầu).
     * Lịch sử thao tác được lưu để phục vụ tra cứu và kiểm tra sau này.
* **Xử lý ngoại lệ (Exception Handling):**
  - Nếu người dùng không có quyền phù hợp, hệ thống từ chối thao tác và giữ nguyên trạng thái hiển thị cảnh báo.
* **Nguồn tham chiếu:**
  - `Tính năng phần mềm quản lý rủi ro hóa đơn mSMI.docx`, `App hóa đơn vào_ ra SMI.xlsx`.

---

### 2.6. INVOIC-BR-006 — Giới hạn & Kiểm soát Tệp Đính kèm Chứng từ
* **Phát biểu quy tắc (Statement):** Hồ sơ chứng từ đính kèm theo hóa đơn (Hợp đồng kinh tế, Biên bản nghiệm thu bàn giao, Phiếu xuất kho, Giấy báo nợ, Ủy nhiệm chi) phải được kiểm soát chặt chẽ về định dạng, dung lượng tối đa và lưu trữ bảo mật để đảm bảo an toàn bí mật số liệu tài chính doanh nghiệp.
* **Điều kiện áp dụng (Condition):** Kế toán viên tải tệp lên hoặc xóa tệp đính kèm tại màn hình xem chi tiết hóa đơn.
* **Hành động & Quy trình xử lý nghiệp vụ (Business Workflow):**
  1. **Quy định về Định dạng & Kích thước Hợp lệ:**
     * **Định dạng cho phép:** Tệp văn bản PDF (`.pdf`), tệp hình ảnh chứng từ (`.png`, `.jpg`, `.jpeg`), tệp bảng tính/soạn thảo (`.docx`, `.xlsx`).
     * **Chặn tuyệt đối:** Các tệp thực thi, tệp mã lệnh có nguy cơ mất an toàn thông tin (`.exe`, `.bat`, `.cmd`, `.sh`, `.js`).
     * **Dung lượng tối đa:** Không quá **10 MB** cho mỗi tệp tải lên.
     * **Số lượng tối đa:** Cho phép lưu trữ tối đa **10 tệp đính kèm** trên cùng một tờ hóa đơn.
  2. **Tiêu chuẩn An toàn Lưu trữ (At-Rest Security):**
     * Toàn bộ tệp chứng từ khi lưu trữ vào kho dữ liệu hệ thống đều được áp dụng cơ chế mã hóa dữ liệu an toàn theo chuẩn công nghiệp để chống lộ lọt thông tin khi bị sao chép trái phép.
     * Chỉ những người dùng có thẩm quyền truy cập hợp lệ mới được phép xem và tải tệp đã giải mã về máy tính.
* **Xử lý ngoại lệ (Exception Handling):**
  - Nếu tệp tải lên vượt quá giới hạn 10 MB hoặc sai định dạng cho phép, hệ thống từ chối tiếp nhận và thông báo rõ nguyên nhân cho người dùng trên màn hình thao tác.
* **Nguồn tham chiếu:**
  - `mSMI - Tài liệu thiết kế CSDL.docx` (Bảng tài liệu đính kèm), Quy chuẩn bảo mật hệ thống mSMI.

---

### 2.7. INVOIC-BR-008 — Quản lý & Gán Nhãn Phân loại Chi phí (`tags`)
* **Phát biểu quy tắc (Statement):** Doanh nghiệp có quyền tự thiết lập danh mục nhãn màu phân loại nội bộ và gắn đồng thời nhiều nhãn cho một tờ hóa đơn nhằm phục vụ phân nhóm chi phí hạch toán (chi phí dự án, nguyên vật liệu, tài sản cố định, chi phí tiếp khách) và phục vụ trích xuất báo cáo quản trị chuyên sâu.
* **Điều kiện áp dụng (Condition):** Kế toán viên quản lý danh mục nhãn (thêm mới, đổi tên, chọn màu, xóa nhãn) hoặc thực hiện gán/gỡ nhãn cho một hoặc nhiều hóa đơn trên màn hình làm việc.
* **Hành động & Quy trình xử lý nghiệp vụ (Business Workflow):**
  1. **Quy định về Danh mục Nhãn:**
     * Mỗi nhãn thuộc quyền quản lý riêng của từng tài khoản doanh nghiệp.
     * Thuộc tính nhãn gồm: **Tên nhãn** (tối đa 50 ký tự, không được trùng lặp trong cùng một doanh nghiệp) và **Mã màu nhận diện** (hiển thị trực quan dạng huy hiệu màu trên danh sách hóa đơn).
  2. **Thao tác Gán nhãn cho Hóa đơn:**
     * Cho phép một hóa đơn được gán nhiều nhãn khác nhau (ví dụ: vừa thuộc nhãn *Dự án Landmark*, vừa thuộc nhãn *Chi phí văn phòng*).
     * Hỗ trợ gán nhãn hàng loạt: Kế toán viên có thể tích chọn nhiều hóa đơn cùng lúc trên danh sách và bấm nút "Gán nhãn" để áp dụng chung một nhãn nhanh chóng.
  3. **Lọc và Khai thác Báo cáo theo Nhãn:**
     * Thanh tìm kiếm hỗ trợ lọc hóa đơn theo một hoặc nhiều nhãn kết hợp.
     * Giúp kế toán tổng hợp nhanh tổng chi phí phát sinh theo từng dự án hoặc từng trung tâm chi phí trong kỳ tính thuế.
  4. **Toàn vẹn Dữ liệu khi Xóa Nhãn:**
     * Khi người dùng quyết định xóa bỏ một nhãn khỏi danh mục, hệ thống tự động gỡ bỏ liên kết của nhãn đó khỏi toàn bộ các hóa đơn đã được gán trước đây.
     * Thao tác xóa nhãn không làm ảnh hưởng đến dữ liệu gốc của tờ hóa đơn.
* **Xử lý ngoại lệ (Exception Handling):**
  - Không cho phép tạo trùng tên nhãn đã tồn tại trong cùng một tài khoản doanh nghiệp (hệ thống tự động cắt khoảng trắng thừa ở đầu/cuối và thông báo lỗi nếu tên bị trùng).
* **Nguồn tham chiếu:**
  - `App hóa đơn vào_ ra SMI.xlsx` (Sheet: Hóa đơn và Sheet: Tên hiển thị phần mềm và nhãn h).