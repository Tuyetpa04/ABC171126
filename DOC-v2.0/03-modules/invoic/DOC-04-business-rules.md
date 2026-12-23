# DOC-04 — Quy tắc Nghiệp vụ Phân hệ Quản lý Hóa đơn (INVOIC)

| Phiên bản | Ngày | Tác giả | Trạng thái |
|:---:|:---:|:---:|:---:|
| 2.0 | 2026-11-08 | BA | Baseline Unified v2.0 |

> **Phân hệ:** `INVOIC` — Quản lý Hóa đơn Mua vào / Bán ra  
> **Căn cứ tài liệu:** *mSMI - Tài liệu HDSD phần mềm quản lý rủi ro hóa đơn.docx*.  
> **Căn cứ pháp lý:** Luật Quản lý thuế số 108/2025/QH15; Nghị định số 123/2020/NĐ-CP; Nghị định số 254/2026/NĐ-CP; Thông tư số 78/2021/TT-BTC; Thông tư số 91/2026/TT-BTC; Quyết định số 1233/QĐ-CT ngày 27/08/2026.
> **Phạm vi trách nhiệm:** INVOIC quản lý hiển thị và thao tác nghiệp vụ trên hóa đơn; kiểm tra điều kiện, gọi SYNC và tiếp nhận kết quả. INVOIC không tự gọi CQT, không thực thi cơ chế đồng bộ của SYNC và không thực hiện đánh giá rủi ro của RISK.

---

## 1. Danh mục Quy tắc Nghiệp vụ (Business Rules Register)

| ID | Tên Quy tắc | Mô tả Tóm tắt Rule | Loại Rule | Mức ưu tiên | Trace (UC / FR) |
|:---:|---|---|:---:|:---:|:---:|
| **INVOIC-BR-001** | Khóa định danh hóa đơn | Nhận diện hóa đơn bằng MST người bán, ký hiệu mẫu số, ký hiệu hóa đơn và số hóa đơn đã chuẩn hóa; dùng khóa để thao tác đúng bản ghi. | Integrity | Must | UC-001, UC-002, UC-007 |
| **INVOIC-BR-002** | Phân luồng hóa đơn theo type | Sử dụng trường `type` do SYNC cung cấp để phân biệt bốn luồng mua vào/bán ra thông thường và máy tính tiền. | Classification | Must | UC-001 |
| **INVOIC-BR-003** | Phạm vi dữ liệu theo quyền tài khoản thuế | Chỉ hiển thị hóa đơn thuộc tài khoản thuế mà người dùng được quyền quản lý; nhân viên bị giới hạn theo phân quyền của Admin. | Authorization | Must | UC-001–UC-013 |
| **INVOIC-BR-004** | Điều kiện lọc hợp lệ | Kiểm tra điều kiện ngày, số hóa đơn và MST trước khi truy vấn; quy định cách xử lý bộ lọc trống, nhãn và kết quả cảnh báo đã ẩn. | Validation | Must | UC-001 |
| **INVOIC-BR-005** | Đồng bộ bổ sung theo nhu cầu | Khi xem, in hoặc tải thiếu chi tiết/XML, INVOIC xác minh dữ liệu thiếu, kiểm tra trạng thái kết nối và gửi yêu cầu bổ sung tới SYNC. | Integration | Must | UC-002–UC-004, UC-009, UC-013 |
| **INVOIC-BR-006** | Quy tắc xem và tải XML | Kiểm soát trường hợp hóa đơn BTH không có XML riêng, phân biệt xem/tải XML và xác định nguồn XML ưu tiên. | Processing | Must | UC-003, UC-004 |
| **INVOIC-BR-007** | Tải hóa đơn đơn lẻ và hàng loạt | Mỗi lượt chỉ tải XML hoặc PDF; tối đa 100 hóa đơn, xử lý dữ liệu thiếu theo từng dòng và đóng gói kết quả tải được. | Processing / Output | Must | UC-004 |
| **INVOIC-BR-008** | In hóa đơn | Mở bản thể hiện để in; xử lý bổ sung dữ liệu thiếu qua SYNC và giới hạn tối đa 100 hóa đơn/lần. | Processing | Must | UC-009 |
| **INVOIC-BR-009** | Quản lý ngày kê khai | Gán/hủy ngày kê khai theo tiêu chí Ngày cấp mã hoặc Ngày lập; không làm thay đổi tờ khai đã lưu. | State / Validation | Must | UC-006 |
| **INVOIC-BR-010** | Cảnh báo khi kê khai hóa đơn bị hủy hoặc thay thế | Hiển thị cảnh báo rủi ro loại trừ chi phí và yêu cầu xác nhận trước khi gán ngày kê khai. | Validation | Must | UC-006 |
| **INVOIC-BR-011** | Tệp đính kèm chứng từ | Kiểm soát định dạng, dung lượng 5 MB/tệp, số lượng tối đa 10 tệp/hóa đơn, quyền truy cập và lưu trữ. | Security / Storage | Should | UC-007 |
| **INVOIC-BR-012** | Ghi chú nội bộ | Mỗi hóa đơn có tối đa một ghi chú nội bộ, giới hạn 500 ký tự. | Data Management | Should | UC-008 |
| **INVOIC-BR-013** | Quản lý và gán nhãn | Quản lý danh mục nhãn theo tài khoản; hỗ trợ nhiều nhãn trên một hóa đơn và gán nhãn hàng loạt. | Classification / Metadata | Should | UC-005, UC-010 |
| **INVOIC-BR-014** | Xóa và đổi tên nhãn | Cảnh báo/xác nhận khi xóa nhãn đang sử dụng; cập nhật tên nhãn trên các hóa đơn liên kết khi đổi tên. | Data Integrity | Should | UC-010 |
| **INVOIC-BR-015** | Quản lý PDF nhà cung cấp | Cho phép tải nhiều phiên bản PDF NCC; bản mới nhất được ưu tiên hiển thị và việc tải lên tuân theo giới hạn tệp chung. | File Management | Should | UC-002, UC-007 |
| **INVOIC-BR-016** | Ưu tiên nguồn bản hiển thị hóa đơn | Chọn PDF theo thứ tự nguồn ưu tiên; nếu không có PDF phù hợp thì hiển thị HTML, không tự sinh PDF. | Processing / Display | Must | UC-002, UC-008, UC-009 |
| **INVOIC-BR-017** | Ẩn/hiện cảnh báo | INVOIC quản lý `hide_status`; thao tác chỉ thay đổi trạng thái hiển thị, không thay đổi kết quả kiểm tra do RISK tạo. | Authorization / State | Should | UC-011 |

---

## 2. Chi tiết Quy tắc Nghiệp vụ (Detailed Business Rules Specification)

### 2.1. INVOIC-BR-001 — Khóa định danh hóa đơn

* **Phát biểu quy tắc (Statement):** Mỗi hóa đơn được nhận diện bằng một khóa nghiệp vụ gồm bốn thành phần. INVOIC sử dụng khóa này để xác định đúng bản ghi khi xem, cập nhật dữ liệu hoặc quản lý tệp đính kèm.
* **Điều kiện áp dụng (Condition):** Khi xác định hóa đơn cần thao tác hoặc cập nhật dữ liệu, thêm/xóa tệp đính kèm.
* **Hành động & Quy trình xử lý nghiệp vụ (Business Workflow):**
  1. Xác định hóa đơn theo tổ hợp:
     - **MST người bán** (`nbmst`).
     - **Ký hiệu mẫu số hóa đơn** (`khmshdon`).
     - **Ký hiệu hóa đơn** (`khhdon`).
     - **Số hóa đơn** (`shdon`), chuẩn hóa bằng cách loại bỏ các số 0 vô nghĩa ở đầu; ví dụ `00000125` thành `125`.
  2. Trước khi cập nhật thông tin hoặc thêm/xóa tệp đính kèm, xác định bản ghi theo đầy đủ bốn thành phần.
  3. Gắn dữ liệu nghiệp vụ và tệp đính kèm vào đúng bản ghi đã xác định; thao tác cập nhật không làm thay đổi khóa định danh.
* **Xử lý ngoại lệ (Exception Handling):** Nếu thiếu thành phần bắt buộc, không thực hiện thao tác cần định danh và thông báo dữ liệu không đủ để xác định hóa đơn.

* **Nguồn (Source):** *mSMI - Tài liệu HDSD phần mềm quản lý rủi ro hóa đơn.docx*; Luật Quản lý thuế số 108/2025/QH15; Nghị định số 123/2020/NĐ-CP; Nghị định số 254/2026/NĐ-CP; Thông tư số 78/2021/TT-BTC; Thông tư số 91/2026/TT-BTC; Quyết định số 1233/QĐ-CT ngày 27/08/2026.


* **Source:** *mSMI - Tài liệu HDSD phần mềm quản lý rủi ro hóa đơn.docx*; Nghị định số 254/2026/NĐ-CP; Thông tư số 91/2026/TT-BTC; Quyết định số 1233/QĐ-CT ngày 27/08/2026.
### 2.2. INVOIC-BR-002 — Phân luồng hóa đơn theo `type`

* **Phát biểu quy tắc (Statement):** INVOIC sử dụng trường `type` do SYNC cung cấp để phân biệt bốn luồng hóa đơn: `purchase`, `purchase_sco`, `sold`, `sold_sco`.
* **Điều kiện áp dụng (Condition):** Khi hiển thị, lọc hoặc xử lý nghiệp vụ theo chiều và loại hóa đơn.
* **Hành động & Quy trình xử lý nghiệp vụ (Business Workflow):**
  1. Đọc giá trị `type` của hóa đơn từ dữ liệu do SYNC cung cấp.
  2. Ánh xạ các giá trị:
     - `purchase`: hóa đơn mua vào thông thường.
     - `purchase_sco`: hóa đơn mua vào máy tính tiền.
     - `sold`: hóa đơn bán ra thông thường.
     - `sold_sco`: hóa đơn bán ra máy tính tiền.
  3. Sử dụng giá trị này nhất quán trong danh sách, bộ lọc và các thao tác thuộc INVOIC.
  4. Không tự suy luận loại hóa đơn máy tính tiền từ ký hiệu hóa đơn hoặc trường `ttxly`; việc nhận diện và gán `type` thuộc trách nhiệm SYNC.
* **Xử lý ngoại lệ (Exception Handling):** Nếu `type` không có hoặc không thuộc các giá trị được hỗ trợ, không tự gán loại thay thế; xử lý theo cơ chế dữ liệu không hợp lệ và không phân loại nhầm hóa đơn.

* **Nguồn (Source):** *mSMI - Tài liệu HDSD phần mềm quản lý rủi ro hóa đơn.docx*; Luật Quản lý thuế số 108/2025/QH15; Nghị định số 123/2020/NĐ-CP; Nghị định số 254/2026/NĐ-CP; Thông tư số 78/2021/TT-BTC; Thông tư số 91/2026/TT-BTC; Quyết định số 1233/QĐ-CT ngày 27/08/2026.


* **Source:** *mSMI - Tài liệu HDSD phần mềm quản lý rủi ro hóa đơn.docx*; Nghị định số 254/2026/NĐ-CP; Thông tư số 91/2026/TT-BTC; Quyết định số 1233/QĐ-CT ngày 27/08/2026.
### 2.3. INVOIC-BR-003 — Phạm vi dữ liệu theo quyền tài khoản thuế

* **Phát biểu quy tắc (Statement):** Người dùng chỉ được xem và thao tác trên hóa đơn thuộc các tài khoản thuế mà người dùng được quyền quản lý.
* **Điều kiện áp dụng (Condition):** Khi truy cập danh sách, chi tiết hoặc thực hiện chức năng trên hóa đơn.
* **Hành động & Quy trình xử lý nghiệp vụ (Business Workflow):**
  1. Xác định tài khoản thuế mà người dùng hiện tại được quyền quản lý.
  2. Chỉ truy vấn và hiển thị hóa đơn thuộc phạm vi tài khoản thuế đó.
  3. Với nhân viên, chỉ sử dụng danh sách tài khoản thuế được Admin phân quyền cho nhân viên.
  4. Áp dụng cùng phạm vi quyền khi truy cập chi tiết và thực hiện các thao tác nghiệp vụ trên hóa đơn; không chỉ giới hạn ở màn hình danh sách.
* **Xử lý ngoại lệ (Exception Handling):** Nếu người dùng truy cập hóa đơn ngoài phạm vi được phân quyền, từ chối truy cập/thao tác.

* **Nguồn (Source):** *mSMI - Tài liệu HDSD phần mềm quản lý rủi ro hóa đơn.docx*; Luật Quản lý thuế số 108/2025/QH15; Nghị định số 123/2020/NĐ-CP; Nghị định số 254/2026/NĐ-CP; Thông tư số 78/2021/TT-BTC; Thông tư số 91/2026/TT-BTC; Quyết định số 1233/QĐ-CT ngày 27/08/2026.


* **Source:** *mSMI - Tài liệu HDSD phần mềm quản lý rủi ro hóa đơn.docx*.
### 2.4. INVOIC-BR-004 — Điều kiện lọc hợp lệ

* **Phát biểu quy tắc (Statement):** INVOIC chỉ thực hiện truy vấn khi các điều kiện lọc có kiểm tra định dạng đều hợp lệ.
* **Điều kiện áp dụng (Condition):** Khi người dùng nhập hoặc thay đổi điều kiện lọc danh sách hóa đơn.
* **Hành động & Quy trình xử lý nghiệp vụ (Business Workflow):**
  1. Kiểm tra khoảng ngày lập: ngày bắt đầu không được lớn hơn ngày kết thúc.
  2. Kiểm tra số hóa đơn: độ dài không vượt quá 8 ký tự.
  3. Kiểm tra MST người bán và MST người mua nếu có nhập; giá trị phải đúng định dạng MST.
  4. Với điều kiện lọc để trống, không áp dụng điều kiện tương ứng và lấy tất cả dữ liệu trong phạm vi quyền.
  5. Với bộ lọc nhãn, hỗ trợ điều kiện đặc biệt **Chưa gán nhãn** để lấy hóa đơn chưa có nhãn.
  6. Với bộ lọc Kết quả kiểm tra, hóa đơn đã ẩn cảnh báo được tính là **Hợp lệ**.
  7. Sau khi bộ lọc hợp lệ được áp dụng, làm mới lựa chọn dòng và tổng tiền đã tính trước đó để tránh sử dụng dữ liệu lựa chọn cũ.
* **Xử lý ngoại lệ (Exception Handling):** Nếu vi phạm một trong các điều kiện ngày, số hóa đơn hoặc MST, thông báo điều kiện không hợp lệ và không thực hiện truy vấn.

* **Nguồn (Source):** *mSMI - Tài liệu HDSD phần mềm quản lý rủi ro hóa đơn.docx*; Luật Quản lý thuế số 108/2025/QH15; Nghị định số 123/2020/NĐ-CP; Nghị định số 254/2026/NĐ-CP; Thông tư số 78/2021/TT-BTC; Thông tư số 91/2026/TT-BTC; Quyết định số 1233/QĐ-CT ngày 27/08/2026.


* **Source:** *mSMI - Tài liệu HDSD phần mềm quản lý rủi ro hóa đơn.docx*.
### 2.5. INVOIC-BR-005 — Đồng bộ bổ sung theo nhu cầu

* **Phát biểu quy tắc (Statement):** Khi người dùng xem, in hoặc tải hóa đơn thiếu dữ liệu chi tiết hoặc XML cần thiết, INVOIC xác minh tình trạng thiếu và gửi yêu cầu bổ sung tới SYNC. INVOIC không trực tiếp gọi CQT và không thực hiện quá trình đồng bộ.
* **Điều kiện áp dụng (Condition):** Khi thao tác xem/in thiếu `detail_id` hoặc danh sách hàng hóa chi tiết; hoặc thao tác xem/tải XML nhưng chưa có XML.
* **Hành động & Quy trình xử lý nghiệp vụ (Business Workflow):**
  1. Kiểm tra dữ liệu của hóa đơn để xác nhận đúng thành phần đang thiếu: `detail_id`, danh sách hàng hóa chi tiết hoặc XML.
  2. Với yêu cầu cần bổ sung dữ liệu từ CQT, kiểm tra trạng thái kết nối CQT dựa trên cảnh báo sớm do TAXACC cung cấp.
  3. Gửi yêu cầu bổ sung tới SYNC kèm khóa định danh hóa đơn theo BR-001 và thông tin loại dữ liệu cần bổ sung.
  4. Tiếp nhận trạng thái/kết quả xử lý do SYNC trả về và sử dụng kết quả đó để quyết định bước tiếp theo của thao tác người dùng.
  5. Với xem hóa đơn hoặc in hóa đơn, chỉ mở bản thể hiện/tài liệu in khi SYNC báo hóa đơn được bổ sung thành công.
  6. Yêu cầu bổ sung chi tiết/XML theo nhu cầu không bị chặn bởi hạn mức hóa đơn của luồng đồng bộ thông thường.
  7. INVOIC không tự gọi CQT, không quản lý hàng đợi, retry, checkpoint hoặc cơ chế thực thi job của SYNC.
* **Xử lý ngoại lệ (Exception Handling):** Nếu trạng thái kết nối không đáp ứng điều kiện hoặc SYNC tiếp nhận/thực hiện không thành công, không mở nội dung cần dữ liệu còn thiếu; thông báo trạng thái/lỗi theo kết quả nhận được.

* **Nguồn (Source):** *mSMI - Tài liệu HDSD phần mềm quản lý rủi ro hóa đơn.docx*; Luật Quản lý thuế số 108/2025/QH15; Nghị định số 123/2020/NĐ-CP; Nghị định số 254/2026/NĐ-CP; Thông tư số 78/2021/TT-BTC; Thông tư số 91/2026/TT-BTC; Quyết định số 1233/QĐ-CT ngày 27/08/2026.


* **Source:** *mSMI - Tài liệu HDSD phần mềm quản lý rủi ro hóa đơn.docx*; Nghị định số 254/2026/NĐ-CP; Thông tư số 91/2026/TT-BTC.
### 2.6. INVOIC-BR-006 — Quy tắc xem và tải XML

* **Phát biểu quy tắc (Statement):** XML hóa đơn được hiển thị ở chế độ chỉ đọc; INVOIC phân biệt thao tác xem XML và tải XML, đồng thời lựa chọn nguồn XML theo thứ tự ưu tiên được quy định.
* **Điều kiện áp dụng (Condition):** Khi người dùng xem hoặc tải XML của hóa đơn.
* **Hành động & Quy trình xử lý nghiệp vụ (Business Workflow):**
  1. Nhận diện hóa đơn không mã gửi bảng tổng hợp theo điều kiện `!nky` và `hthdon = 2`.
  2. Với trường hợp này, chặn thao tác **Tải XML** ngay tại INVOIC, hiển thị thông báo không có XML riêng và không gửi yêu cầu sang SYNC.
  3. Cung cấp riêng hai thao tác **Xem XML** và **Tải XML**; cả hai đều chỉ đọc, không cho phép sửa nội dung XML.
  4. Nếu có nhiều nguồn XML, ưu tiên XML của CQT cho cả xem và tải.
  5. Nếu chưa có XML cần thiết, áp dụng BR-005 để yêu cầu SYNC bổ sung.
  6. Nếu SYNC trả trạng thái **Không có tệp** do CQT không có XML, hiển thị thông báo không có XML và không tự động gửi yêu cầu thử lại.
* **Xử lý ngoại lệ (Exception Handling):** Không gửi yêu cầu SYNC đối với hóa đơn BTH thuộc trường hợp không có XML riêng; không cho phép sửa XML ở màn hình xem.

* **Nguồn (Source):** *mSMI - Tài liệu HDSD phần mềm quản lý rủi ro hóa đơn.docx*; Luật Quản lý thuế số 108/2025/QH15; Nghị định số 123/2020/NĐ-CP; Nghị định số 254/2026/NĐ-CP; Thông tư số 78/2021/TT-BTC; Thông tư số 91/2026/TT-BTC; Quyết định số 1233/QĐ-CT ngày 27/08/2026.


* **Source:** *mSMI - Tài liệu HDSD phần mềm quản lý rủi ro hóa đơn.docx*; Nghị định số 254/2026/NĐ-CP; Thông tư số 91/2026/TT-BTC; Quyết định số 1233/QĐ-CT ngày 27/08/2026.
### 2.7. INVOIC-BR-007 — Tải hóa đơn đơn lẻ và hàng loạt

* **Phát biểu quy tắc (Statement):** Người dùng tải hóa đơn dưới dạng XML hoặc PDF. Mỗi lượt tải chỉ xử lý một loại tệp; tải hàng loạt tối đa 100 hóa đơn/lần.
* **Điều kiện áp dụng (Condition):** Khi người dùng chọn một hoặc nhiều hóa đơn và yêu cầu tải XML hoặc PDF.
* **Hành động & Quy trình xử lý nghiệp vụ (Business Workflow):**
  1. Xác định loại tệp được yêu cầu; một lượt chỉ chọn XML hoặc PDF, không trộn hai loại.
  2. Kiểm tra số lượng hóa đơn được chọn; tối đa 100 hóa đơn/lần.
  3. Với hóa đơn đã đủ dữ liệu và có tệp phù hợp, đưa trực tiếp vào danh sách tải.
  4. Nếu có hóa đơn thiếu dữ liệu, xử lý theo từng dòng. Với từng hóa đơn cần bổ sung, gửi yêu cầu bổ sung tới SYNC theo BR-005; trạng thái từng dòng lấy từ API SYNC.
  5. Tập hợp các dòng đã có sẵn tệp và các dòng bổ sung thành công để tải; các dòng bổ sung thất bại hoặc không có tệp được ghi nhận là chưa tải được.
  6. Với yêu cầu tải XML, bỏ qua hóa đơn BTH; các hóa đơn này không được tính là tải thành công và không gửi yêu cầu bổ sung XML cho trường hợp không có XML riêng.
  7. Đóng gói các tệp tải được vào ZIP đối với tải hàng loạt. Tên tệp hóa đơn theo cấu trúc: `MST_bán_MST_mua_Ký_hiệu_Số_HĐ`, kèm phần mở rộng tương ứng.
  8. Nếu có hóa đơn chưa tải được, tạo tệp `DanhSachHoaDonChuaTaiDuoc.txt` trong ZIP, liệt kê hóa đơn và lý do chưa tải được.
* **Xử lý ngoại lệ (Exception Handling):** Nếu vượt quá 100 hóa đơn, từ chối lượt tải và yêu cầu người dùng giảm số lượng. Nếu không có tệp nào tải được, thông báo không có dữ liệu tải xuống; không tạo ZIP rỗng.

* **Nguồn (Source):** *mSMI - Tài liệu HDSD phần mềm quản lý rủi ro hóa đơn.docx*; Luật Quản lý thuế số 108/2025/QH15; Nghị định số 123/2020/NĐ-CP; Nghị định số 254/2026/NĐ-CP; Thông tư số 78/2021/TT-BTC; Thông tư số 91/2026/TT-BTC; Quyết định số 1233/QĐ-CT ngày 27/08/2026.


* **Source:** *mSMI - Tài liệu HDSD phần mềm quản lý rủi ro hóa đơn.docx*; Nghị định số 254/2026/NĐ-CP; Thông tư số 91/2026/TT-BTC.
### 2.8. INVOIC-BR-008 — In hóa đơn

* **Phát biểu quy tắc (Statement):** INVOIC hỗ trợ in một hoặc nhiều hóa đơn; bản thể hiện được lựa chọn theo thứ tự nguồn tại BR-016.
* **Điều kiện áp dụng (Condition):** Khi người dùng yêu cầu in một hóa đơn hoặc in hàng loạt.
* **Hành động & Quy trình xử lý nghiệp vụ (Business Workflow):**
  1. Kiểm tra số lượng hóa đơn; tối đa 100 hóa đơn/lần.
  2. Với một hóa đơn, mở tài liệu/bản thể hiện ở tab hoặc cửa sổ mới để người dùng sử dụng lệnh in của trình duyệt.
  3. Chọn nguồn bản thể hiện theo BR-016.
  4. Nếu thiếu dữ liệu chi tiết cần cho bản in, gửi yêu cầu bổ sung tới SYNC theo BR-005 trước khi mở tài liệu.
  5. Với in nhiều hóa đơn, xử lý từng hóa đơn và tổng hợp kết quả.
  6. Hóa đơn SYNC báo lỗi hoặc ở trạng thái **Chờ phiên** được bỏ qua; các hóa đơn còn đủ điều kiện tiếp tục xử lý.
* **Xử lý ngoại lệ (Exception Handling):** Nếu vượt quá 100 hóa đơn, từ chối yêu cầu. Sau khi xử lý, thông báo tổng hợp danh sách hóa đơn không in được và nguyên nhân theo trạng thái nhận từ SYNC.

* **Nguồn (Source):** *mSMI - Tài liệu HDSD phần mềm quản lý rủi ro hóa đơn.docx*; Luật Quản lý thuế số 108/2025/QH15; Nghị định số 123/2020/NĐ-CP; Nghị định số 254/2026/NĐ-CP; Thông tư số 78/2021/TT-BTC; Thông tư số 91/2026/TT-BTC; Quyết định số 1233/QĐ-CT ngày 27/08/2026.


* **Source:** *mSMI - Tài liệu HDSD phần mềm quản lý rủi ro hóa đơn.docx*; Nghị định số 254/2026/NĐ-CP; Thông tư số 91/2026/TT-BTC.
### 2.9. INVOIC-BR-009 — Quản lý ngày kê khai (`nkekhai`)

* **Phát biểu quy tắc (Statement):** INVOIC cho phép gán, cập nhật và hủy ngày kê khai trên hóa đơn. Ngày kê khai được xác định qua một trong hai tiêu chí: Ngày cấp mã hoặc Ngày lập.
* **Điều kiện áp dụng (Condition):** Người dùng chọn một hoặc nhiều hóa đơn và thực hiện gán/cập nhật hoặc hủy ngày kê khai.
* **Hành động & Quy trình xử lý nghiệp vụ (Business Workflow):**
  1. Khi gán ngày kê khai, hiển thị hộp thoại cho phép chọn đúng một trong hai tiêu chí: **Ngày cấp mã** hoặc **Ngày lập**.
  2. Nếu hóa đơn không có mã CQT, không cho phép áp dụng tiêu chí **Ngày cấp mã** cho hóa đơn đó.
  3. Lưu ngày kê khai được xác định vào trường `nkekhai`; khi trường có giá trị, hóa đơn được xác định là đã có ngày kê khai.
  4. Cho phép cập nhật ngày kê khai đã gán bằng cách thực hiện lại thao tác gán và lưu giá trị mới.
  5. Khi người dùng chọn hủy kê khai, yêu cầu xác nhận; sau khi xác nhận, xóa giá trị `nkekhai`.
  6. Việc gán hoặc hủy ngày kê khai không cập nhật hay thay đổi nội dung tờ khai 01/GTGT đã lưu.
  7. Hóa đơn có ngày kê khai rỗng không được đưa vào bảng kê/tờ khai lập mới theo ngày kê khai; hóa đơn vẫn được đưa vào khi lập theo ngày lập hóa đơn.
* **Xử lý ngoại lệ (Exception Handling):** Nếu người dùng hủy xác nhận, giữ nguyên ngày kê khai hiện tại. Không áp dụng tiêu chí Ngày cấp mã cho hóa đơn không có mã CQT.

* **Nguồn (Source):** *mSMI - Tài liệu HDSD phần mềm quản lý rủi ro hóa đơn.docx*; Luật Quản lý thuế số 108/2025/QH15; Nghị định số 123/2020/NĐ-CP; Nghị định số 254/2026/NĐ-CP; Thông tư số 78/2021/TT-BTC; Thông tư số 91/2026/TT-BTC; Quyết định số 1233/QĐ-CT ngày 27/08/2026.


* **Source:** *mSMI - Tài liệu HDSD phần mềm quản lý rủi ro hóa đơn.docx*; Luật Quản lý thuế số 108/2025/QH15; Nghị định số 254/2026/NĐ-CP; Thông tư số 91/2026/TT-BTC.
### 2.10. INVOIC-BR-010 — Cảnh báo khi kê khai hóa đơn bị hủy hoặc thay thế

* **Phát biểu quy tắc (Statement):** Trước khi gán ngày kê khai cho hóa đơn có trạng thái bị hủy hoặc bị thay thế, INVOIC phải cảnh báo rủi ro loại trừ chi phí và yêu cầu người dùng xác nhận.
* **Điều kiện áp dụng (Condition):** Người dùng thực hiện gán ngày kê khai cho hóa đơn có trạng thái bị hủy hoặc bị thay thế.
* **Hành động & Quy trình xử lý nghiệp vụ (Business Workflow):**
  1. Kiểm tra trạng thái nghiệp vụ của hóa đơn trước khi hoàn tất thao tác gán ngày kê khai.
  2. Nếu hóa đơn thuộc trường hợp bị hủy hoặc bị thay thế, hiển thị cảnh báo về rủi ro hóa đơn có thể bị loại trừ chi phí.
  3. Chờ người dùng đang thực hiện thao tác xác nhận.
  4. Chỉ tiếp tục gán ngày kê khai khi người dùng xác nhận.
* **Xử lý ngoại lệ (Exception Handling):** Nếu người dùng không xác nhận, dừng thao tác và giữ nguyên ngày kê khai hiện tại.

* **Nguồn (Source):** *mSMI - Tài liệu HDSD phần mềm quản lý rủi ro hóa đơn.docx*; Luật Quản lý thuế số 108/2025/QH15; Nghị định số 123/2020/NĐ-CP; Nghị định số 254/2026/NĐ-CP; Thông tư số 78/2021/TT-BTC; Thông tư số 91/2026/TT-BTC; Quyết định số 1233/QĐ-CT ngày 27/08/2026.


* **Source:** *mSMI - Tài liệu HDSD phần mềm quản lý rủi ro hóa đơn.docx*; Luật Quản lý thuế số 108/2025/QH15; Nghị định số 254/2026/NĐ-CP; Thông tư số 91/2026/TT-BTC.
### 2.11. INVOIC-BR-011 — Tệp đính kèm chứng từ

* **Phát biểu quy tắc (Statement):** INVOIC cho phép đính kèm hồ sơ chứng từ vào hóa đơn với định dạng, dung lượng và số lượng giới hạn; tệp được lưu trữ bảo mật và chỉ người có quyền mới được xem/tải.
* **Điều kiện áp dụng (Condition):** Người dùng thêm, xem/tải hoặc xóa tệp chứng từ tại màn hình hóa đơn.
* **Hành động & Quy trình xử lý nghiệp vụ (Business Workflow):**
  1. Chỉ chấp nhận các định dạng: PDF, PNG, JPG/JPEG, DOCX, XLSX.
  2. Giới hạn dung lượng tối đa **5 MB cho mỗi tệp**.
  3. Giới hạn tối đa **10 tệp trên một hóa đơn**; giới hạn này được tính chung cho tệp chứng từ và PDF nhà cung cấp theo BR-015.
  4. Chặn tệp thực thi hoặc tệp mã lệnh; không tiếp nhận các tệp không thuộc định dạng được cho phép.
  5. Lưu trữ tệp theo cơ chế mã hóa; chỉ người dùng có quyền truy cập hợp lệ mới được xem hoặc tải tệp.
  6. Tệp chứng từ do người dùng đính kèm được quản lý riêng, không gộp với XML/PDF hóa đơn được nhận từ email.
* **Xử lý ngoại lệ (Exception Handling):** Từ chối tệp sai định dạng, vượt 5 MB hoặc vượt tổng số 10 tệp; thông báo rõ nguyên nhân và không lưu tệp bị từ chối.

* **Nguồn (Source):** *mSMI - Tài liệu HDSD phần mềm quản lý rủi ro hóa đơn.docx*; Luật Quản lý thuế số 108/2025/QH15; Nghị định số 123/2020/NĐ-CP; Nghị định số 254/2026/NĐ-CP; Thông tư số 78/2021/TT-BTC; Thông tư số 91/2026/TT-BTC; Quyết định số 1233/QĐ-CT ngày 27/08/2026.


* **Source:** *mSMI - Tài liệu HDSD phần mềm quản lý rủi ro hóa đơn.docx*.
### 2.12. INVOIC-BR-012 — Ghi chú nội bộ

* **Phát biểu quy tắc (Statement):** Mỗi hóa đơn có tối đa một ghi chú nội bộ do người dùng quản lý, với độ dài không quá 500 ký tự.
* **Điều kiện áp dụng (Condition):** Người dùng thêm, sửa hoặc xóa ghi chú tại hóa đơn.
* **Hành động & Quy trình xử lý nghiệp vụ (Business Workflow):**
  1. Cho phép nhập một nội dung ghi chú cho mỗi hóa đơn.
  2. Giới hạn nội dung ghi chú tối đa 500 ký tự.
  3. Khi sửa, lưu nội dung mới thay thế ghi chú hiện tại.
  4. Khi người dùng xóa toàn bộ nội dung và lưu, hệ thống gỡ ghi chú khỏi hóa đơn.
* **Xử lý ngoại lệ (Exception Handling):** Không lưu nội dung vượt quá 500 ký tự; thông báo giới hạn cho người dùng.

* **Nguồn (Source):** *mSMI - Tài liệu HDSD phần mềm quản lý rủi ro hóa đơn.docx*; Luật Quản lý thuế số 108/2025/QH15; Nghị định số 123/2020/NĐ-CP; Nghị định số 254/2026/NĐ-CP; Thông tư số 78/2021/TT-BTC; Thông tư số 91/2026/TT-BTC; Quyết định số 1233/QĐ-CT ngày 27/08/2026.


* **Source:** *mSMI - Tài liệu HDSD phần mềm quản lý rủi ro hóa đơn.docx*.
### 2.13. INVOIC-BR-013 — Quản lý và gán nhãn

* **Phát biểu quy tắc (Statement):** Danh mục nhãn được quản lý dùng chung trong phạm vi tài khoản; một hóa đơn có thể được gán nhiều nhãn.
* **Điều kiện áp dụng (Condition):** Người dùng tạo nhãn hoặc gán/gỡ nhãn trên một hay nhiều hóa đơn.
* **Hành động & Quy trình xử lý nghiệp vụ (Business Workflow):**
  1. Mỗi tài khoản có danh mục nhãn dùng chung cho các hóa đơn thuộc tài khoản đó.
  2. Cho phép một hóa đơn được gán nhiều nhãn.
  3. Cho phép tạo nhãn ngay trong hộp thoại gán nhãn.
  4. Tên nhãn là bắt buộc, không trùng trong cùng tài khoản và tối đa 50 ký tự; nhãn mới có màu mặc định.
  5. Khi gán nhãn hàng loạt, giữ nguyên các nhãn đã có trên từng hóa đơn và chỉ bổ sung các nhãn mới được chọn.
  6. Hỗ trợ lọc hóa đơn theo một hoặc nhiều nhãn; hỗ trợ điều kiện **Chưa gán nhãn** theo BR-004.
* **Xử lý ngoại lệ (Exception Handling):** Không tạo nhãn nếu tên bị bỏ trống, vượt 50 ký tự hoặc trùng tên trong cùng tài khoản; thông báo lỗi để người dùng điều chỉnh.

* **Nguồn (Source):** *mSMI - Tài liệu HDSD phần mềm quản lý rủi ro hóa đơn.docx*; Luật Quản lý thuế số 108/2025/QH15; Nghị định số 123/2020/NĐ-CP; Nghị định số 254/2026/NĐ-CP; Thông tư số 78/2021/TT-BTC; Thông tư số 91/2026/TT-BTC; Quyết định số 1233/QĐ-CT ngày 27/08/2026.


* **Source:** *mSMI - Tài liệu HDSD phần mềm quản lý rủi ro hóa đơn.docx*.
### 2.14. INVOIC-BR-014 — Xóa và đổi tên nhãn

* **Phát biểu quy tắc (Statement):** Việc xóa hoặc đổi tên nhãn phải bảo đảm nhất quán giữa danh mục nhãn và các hóa đơn đang liên kết.
* **Điều kiện áp dụng (Condition):** Người dùng thực hiện xóa hoặc đổi tên một nhãn trong danh mục.
* **Hành động & Quy trình xử lý nghiệp vụ (Business Workflow):**
  1. Khi nhãn đang được gán cho hóa đơn, hiển thị cảnh báo và yêu cầu người dùng xác nhận trước khi xóa.
  2. Sau khi xác nhận xóa, gỡ liên kết của nhãn khỏi toàn bộ hóa đơn đang sử dụng nhãn đó và xóa nhãn khỏi danh mục.
  3. Không thay đổi dữ liệu gốc của hóa đơn khi xóa nhãn.
  4. Khi đổi tên nhãn, cập nhật tên mới trên danh mục; các hóa đơn đang gắn nhãn hiển thị tên mới theo cùng nhãn.
* **Xử lý ngoại lệ (Exception Handling):** Nếu người dùng không xác nhận xóa, giữ nguyên nhãn và các liên kết hiện có.

* **Nguồn (Source):** *mSMI - Tài liệu HDSD phần mềm quản lý rủi ro hóa đơn.docx*; Luật Quản lý thuế số 108/2025/QH15; Nghị định số 123/2020/NĐ-CP; Nghị định số 254/2026/NĐ-CP; Thông tư số 78/2021/TT-BTC; Thông tư số 91/2026/TT-BTC; Quyết định số 1233/QĐ-CT ngày 27/08/2026.


* **Source:** *mSMI - Tài liệu HDSD phần mềm quản lý rủi ro hóa đơn.docx*.
### 2.15. INVOIC-BR-015 — Quản lý PDF nhà cung cấp

* **Phát biểu quy tắc (Statement):** Người dùng có thể tải lên nhiều phiên bản PDF nhà cung cấp cho cùng một hóa đơn; phiên bản mới nhất được ưu tiên sử dụng khi hiển thị.
* **Điều kiện áp dụng (Condition):** Người dùng tải lên hoặc xóa PDF nhà cung cấp tại màn hình hóa đơn.
* **Hành động & Quy trình xử lý nghiệp vụ (Business Workflow):**
  1. Mỗi lần tải lên chỉ nhận một tệp PDF, dung lượng tối đa 5 MB.
  2. Mỗi lần tải lên được lưu thành một phiên bản riêng; bản tải lên mới nhất là bản được ưu tiên hiển thị theo BR-016.
  3. PDF nhà cung cấp được tính vào giới hạn tối đa 10 tệp/hóa đơn theo BR-011.
  4. Khi xóa bản mới nhất, sử dụng bản tải lên trước đó làm bản PDF nhà cung cấp hiện hành nếu còn tồn tại.
  5. SYNC không tự lấy, thay thế hoặc ghi đè PDF nhà cung cấp do người dùng tải lên.
* **Xử lý ngoại lệ (Exception Handling):** Từ chối tải lên nếu tệp không phải PDF, vượt 5 MB hoặc tổng số tệp đã đạt 10; thông báo nguyên nhân.

* **Nguồn (Source):** *mSMI - Tài liệu HDSD phần mềm quản lý rủi ro hóa đơn.docx*; Luật Quản lý thuế số 108/2025/QH15; Nghị định số 123/2020/NĐ-CP; Nghị định số 254/2026/NĐ-CP; Thông tư số 78/2021/TT-BTC; Thông tư số 91/2026/TT-BTC; Quyết định số 1233/QĐ-CT ngày 27/08/2026.


* **Source:** *mSMI - Tài liệu HDSD phần mềm quản lý rủi ro hóa đơn.docx*.
### 2.16. INVOIC-BR-016 — Ưu tiên nguồn bản hiển thị hóa đơn

* **Phát biểu quy tắc (Statement):** Khi hiển thị hoặc in hóa đơn, INVOIC chọn nguồn PDF đầu tiên khả dụng theo thứ tự ưu tiên. Nếu không có PDF phù hợp, hiển thị HTML hóa đơn và không tự sinh PDF.
* **Điều kiện áp dụng (Condition):** Khi người dùng xem hoặc in bản thể hiện hóa đơn.
* **Hành động & Quy trình xử lý nghiệp vụ (Business Workflow):**
  1. Kiểm tra lần lượt các nguồn theo thứ tự:
     - **Ưu tiên 1:** PDF nhà cung cấp do người dùng tải lên, lấy bản mới nhất.
     - **Ưu tiên 2:** PDF nhận từ email.
     - **Ưu tiên 3:** PDF trong kho lưu trữ hệ thống có metadata PDF đủ dùng, bao gồm PDF CQT đã lấy trước đó.
     - **Ưu tiên 4:** PDF khác trong tệp chứng từ đính kèm.
     - **Ưu tiên 5:** Tự tra cứu PDF, chỉ thực hiện khi các nguồn 1–4 không có PDF và đáp ứng điều kiện tra cứu.
  2. Điều kiện tự tra cứu PDF: có mã tra cứu và MST TCGP thuộc một trong bốn MST `0106026495`, `0101243150`, `0309478306`, `0401486901`; **hoặc** link tra cứu thuộc một trong bốn nhóm tên miền: `tracuuhoadon.minvoice.com.vn`, `meinvoice.vn`, `racuu.xuathoadon.vn`, `in-hoadon.com`.
  3. Khi một nguồn có PDF hợp lệ, sử dụng nguồn đó và không tiếp tục tìm nguồn có mức ưu tiên thấp hơn.
  4. Nếu không có PDF từ các nguồn trên, hiển thị HTML hóa đơn; không tạo PDF thay thế.
  5. Việc tự tra cứu PDF thuộc INVOIC, không thuộc trách nhiệm của SYNC.
* **Xử lý ngoại lệ (Exception Handling):** Nếu không đáp ứng điều kiện tự tra cứu hoặc tra cứu không có PDF, chuyển sang hiển thị HTML; không tự sinh PDF.

* **Nguồn (Source):** *mSMI - Tài liệu HDSD phần mềm quản lý rủi ro hóa đơn.docx*; Luật Quản lý thuế số 108/2025/QH15; Nghị định số 123/2020/NĐ-CP; Nghị định số 254/2026/NĐ-CP; Thông tư số 78/2021/TT-BTC; Thông tư số 91/2026/TT-BTC; Quyết định số 1233/QĐ-CT ngày 27/08/2026.


* **Source:** *mSMI - Tài liệu HDSD phần mềm quản lý rủi ro hóa đơn.docx*; Nghị định số 254/2026/NĐ-CP; Thông tư số 91/2026/TT-BTC.
### 2.17. INVOIC-BR-017 — Ẩn/hiện cảnh báo (`hide_status`)

* **Phát biểu quy tắc (Statement):** INVOIC quản lý trạng thái ẩn/hiện cảnh báo thông qua `hide_status`; kết quả kiểm tra và dữ liệu vi phạm do RISK tạo. Thao tác ẩn/hiện không thay đổi dữ liệu đánh giá gốc.
* **Điều kiện áp dụng (Condition):** Người dùng có quyền thực hiện thao tác ẩn cảnh báo đang hiển thị hoặc hiện lại cảnh báo đã ẩn.
* **Hành động & Quy trình xử lý nghiệp vụ (Business Workflow):**
  1. **Ẩn cảnh báo:**
     - Chỉ cho phép ẩn hóa đơn đang có kết quả **Cảnh báo** và chưa bị ẩn.
     - Khi ẩn, đặt `hide_status = true`; không thay đổi `tthai`, `ttxly` hoặc xóa dữ liệu vi phạm.
     - Hóa đơn đã ẩn được hiển thị kết quả **Hợp lệ** trong bộ lọc/kết quả kiểm tra theo quy định của BR-004.
  2. **Ẩn hàng loạt:**
     - Từ danh sách, cho phép ẩn tối đa 100 hóa đơn/lần.
     - Hiển thị hộp xác nhận trước khi thực hiện.
  3. **Ẩn từ màn hình chi tiết:**
     - Khi người dùng ẩn một hóa đơn từ màn hình chi tiết, thực hiện ngay, không yêu cầu hộp xác nhận.
  4. **Hiện cảnh báo:**
     - Bỏ cờ ẩn để hiển thị lại theo kết quả đánh giá hiện có của RISK: **Cảnh báo** hoặc **Hợp lệ**.
     - Nếu thao tác đánh giá lại gặp lỗi, sử dụng kết quả kiểm tra gần nhất; không tự chuyển kết quả thành **Hợp lệ**.
  5. **Bảo toàn khi đồng bộ:** `hide_status` do INVOIC quản lý và phải được giữ nguyên khi SYNC cập nhật dữ liệu hóa đơn; SYNC không ghi trường này.
* **Xử lý ngoại lệ (Exception Handling):** Từ chối thao tác nếu người dùng không có quyền hoặc hóa đơn không ở trạng thái phù hợp; giữ nguyên `hide_status` và kết quả đánh giá.

---

## 3. Tài liệu liên quan

| Tài liệu | Ghi chú |
|---|---|
| BRD-INVOIC | Căn cứ nghiệp vụ và phạm vi INVOIC; danh mục BR-001 đến BR-017. |
| BRD/FS-SYNC | Thực thi đồng bộ, job, hàng đợi, retry, checkpoint, hạn mức và API trạng thái. |
| BRD/FS-TAXACC | Quản lý tài khoản, phiên CQT và trạng thái kết nối CQT. |
| BRD/FS-RISK | Tạo kết quả kiểm tra và đánh giá rủi ro; INVOIC chỉ hiển thị và quản lý trạng thái ẩn. |
| BRD/FS-TBSS | Quản lý thông báo sai sót 04/SS; INVOIC chỉ liên kết/hiển thị thông tin liên quan. |
| BRD/FS-REPORT | Bảng kê và tờ khai 01/GTGT; INVOIC quản lý ngày kê khai làm dữ liệu đầu vào. |

## 4. Phụ lục

### 4.1. Bảng màu trạng thái hóa đơn

| Mã | Trạng thái hóa đơn | Màu |
|---|---|---|
| 1 | Hóa đơn mới | Xanh lá |
| 2 | Hóa đơn thay thế | Xanh lam |
| 3 | Hóa đơn điều chỉnh | Xanh lam |
| 4 | Hóa đơn đã bị thay thế | Cam |
| 5 | Hóa đơn đã bị điều chỉnh | Cam |
| 6 | Hóa đơn đã bị hủy | Đỏ |

### 4.2. Bảng màu nội dung cảnh báo

| Loại vi phạm | Màu |
|---|---|
| Thiếu file XML | Cam |
| Hóa đơn gửi bảng tổng hợp không có XML | Cam |
| Thiếu thông tin kiểm chứng | Cam |
| Tình trạng pháp lý MST bất thường | Theo màu mã tình trạng NNT |
| Ngày lập hóa đơn ngoài thời gian hoạt động của MST | Đỏ |
| MST thuộc danh sách 1.500 doanh nghiệp rủi ro | Đỏ |
| Lỗi XML | Cam |
| XML bị sửa sau khi ký | Đỏ |
| Chữ ký số hết hiệu lực tại thời điểm ký | Đỏ |
| Tên doanh nghiệp có độ tương đồng từ 70% đến dưới 95% | Cam |
| Tên doanh nghiệp có độ tương đồng dưới 70% | Đỏ |
| Ngày lập lớn hơn ngày ký | Đỏ |
| Ngày lập nhỏ hơn ngày ký | Cam |

### 4.3. Bảng màu kết quả kiểm tra

| Kết quả | Màu |
|---|---|
| Hợp lệ | Xanh lá |
| Cảnh báo | Cam |

* **Nguồn (Source):** *mSMI - Tài liệu HDSD phần mềm quản lý rủi ro hóa đơn.docx*; Luật Quản lý thuế số 108/2025/QH15; Nghị định số 123/2020/NĐ-CP; Nghị định số 254/2026/NĐ-CP; Thông tư số 78/2021/TT-BTC; Thông tư số 91/2026/TT-BTC; Quyết định số 1233/QĐ-CT ngày 27/08/2026.


* **Source:** *mSMI - Tài liệu HDSD phần mềm quản lý rủi ro hóa đơn.docx*.