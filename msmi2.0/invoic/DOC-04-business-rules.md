---
id: "INVOIC-BR-001"
kind: BR
module: "INVOIC"
feature: "invoice-management"
version: 0.1.0
status: draft
traces:
  derived_from: []
---

# INVOIC-BR-001 — Quy tắc nghiệp vụ quản lý hóa đơn

## 1. Mục đích & phạm vi

Tài liệu xác định các quy tắc nghiệp vụ chi phối phân hệ INVOIC. Các quy tắc áp dụng cho việc định danh, phân luồng, tra cứu, xem/in/tải, kê khai, quản lý dữ liệu người dùng và phối hợp với các phân hệ liên quan.

Tài liệu này mô tả **điều kiện và chính sách nghiệp vụ**, không thay thế Use Case (DOC-05) hoặc yêu cầu chức năng (DOC-06). INVOIC không trực tiếp thực hiện kết nối CQT và đồng bộ dữ liệu; các hoạt động đó thuộc TAXACC/SYNC theo ranh giới được nêu trong BRD-INVOIC.

**Nguồn đầu vào:** BRD-INVOIC v0.2 và FS-INVOIC v0.2. Khi nguồn không quy định rõ một trường chi tiết của BR, tài liệu ghi nhận là chưa được quy định thay vì tự bổ sung.

## 2. Danh mục quy tắc nghiệp vụ

| ID | Tên | Mô tả rule | Loại | Priority | Trace (UC/FR) |
|---|---|---|---|---|---|
| INVOIC-BR-001 | Khóa định danh hóa đơn | MST người bán + ký hiệu mẫu số + ký hiệu hóa đơn + số hóa đơn đã chuẩn hóa (bỏ số 0 đầu) xác định hóa đơn. | Validation / Identification | Must | UC-001 / FR-001 |
| INVOIC-BR-002 | Xác định chiều hóa đơn theo `type` | INVOIC sử dụng trường `type` do SYNC cung cấp để xác định chiều mua vào/bán ra và nhóm hóa đơn thông thường/MTT; không tự nhận diện hoặc phân loại MTT. | Data classification | Must | UC-001 / FR-001 |
| INVOIC-BR-003 | Phạm vi dữ liệu và quyền | Chỉ người dùng có quyền với tài khoản thuế được xem/thao tác hóa đơn thuộc tài khoản đó. | Authorization | Must | UC-001, UC-005, UC-007, UC-008, UC-011, UC-013 / FR-001, FR-005, FR-007, FR-008, FR-011, FR-013 |
| INVOIC-BR-004 | Điều kiện lọc hợp lệ | Kiểm tra khoảng ngày, độ dài số hóa đơn và định dạng MST; điều kiện trống không giới hạn; dữ liệu lọc đặc biệt theo nhãn và kết quả kiểm tra. | Validation | Must | UC-001 / FR-001 |
| INVOIC-BR-005 | Đồng bộ bổ sung theo nhu cầu | Khi dữ liệu chi tiết/XML còn thiếu, INVOIC kiểm tra kết nối CQT và yêu cầu SYNC bổ sung; chỉ mở nội dung cần dữ liệu sau khi đồng bộ thành công. | Orchestration / Constraint | Must | UC-002, UC-003, UC-004, UC-009 / FR-002, FR-003, FR-004, FR-009 |
| INVOIC-BR-006 | Quy tắc XML | BTH không có XML riêng; XML chỉ đọc và ưu tiên nguồn CQT; trạng thái không có tệp không tự động thử lại. | Validation / Data handling | Must | UC-003, UC-004 / FR-003, FR-004 |
| INVOIC-BR-007 | Tải hóa đơn | Mỗi lượt chỉ tải XML hoặc PDF; tối đa 100 hóa đơn; chỉ lấy các dòng sẵn sàng/đồng bộ thành công; ZIP kèm log các dòng không tải được. | Constraint / Processing | Must | UC-004 / FR-004 |
| INVOIC-BR-008 | In hóa đơn | Tối đa 100 hóa đơn/lần; mở bản thể hiện ở tab/cửa sổ mới; bỏ qua hóa đơn đồng bộ lỗi/Chờ phiên và thông báo tổng hợp. | Constraint / Processing | Must | UC-009 / FR-009 |
| INVOIC-BR-009 | Kê khai | Gán ngày kê khai theo Ngày cấp mã hoặc Ngày lập; hủy kê khai đưa ngày về rỗng; không sửa tờ khai đã lưu. | Business constraint | Must | UC-006 / FR-006 |
| INVOIC-BR-010 | Cảnh báo khi kê khai hóa đơn bị hủy/thay thế | Hiển thị cảnh báo rủi ro loại trừ chi phí và yêu cầu người thao tác xác nhận trước khi gán kê khai. | Validation / Authorization | Must | UC-006 / FR-006 |
| INVOIC-BR-011 | Tệp đính kèm | Chỉ nhận PDF, PNG, JPG, DOCX, XLSX; tối đa 5 MB/tệp và 10 tệp/hóa đơn; chặn tệp thực thi/mã lệnh. | Validation / Security | Must | UC-007 / FR-007 |
| INVOIC-BR-012 | Ghi chú | Mỗi hóa đơn có một ghi chú nội bộ, tối đa 500 ký tự; xóa ghi chú bằng cách lưu nội dung rỗng. | Constraint | Must | UC-008 / FR-008 |
| INVOIC-BR-013 | Danh mục và gán nhãn | Nhãn dùng chung theo tài khoản; hóa đơn có nhiều nhãn; tên nhãn bắt buộc, không trùng, tối đa 50 ký tự; gán hàng loạt giữ nhãn cũ. | Validation / Classification | Must | UC-005, UC-010 / FR-005, FR-010 |
| INVOIC-BR-014 | Xóa/đổi tên nhãn | Xóa nhãn đang dùng cần xác nhận và gỡ nhãn khỏi hóa đơn; đổi tên cập nhật trên các hóa đơn đang gắn. | Data integrity | Must | UC-010 / FR-010 |
| INVOIC-BR-015 | PDF nhà cung cấp | Cho phép tải lên nhiều PDF NCC, mỗi lần một tệp; áp dụng giới hạn tệp chung; bản mới nhất được ưu tiên, xóa bản mới nhất thì dùng bản trước. | Data handling / Constraint | Must | UC-002, UC-007 / FR-002, FR-007 |
| INVOIC-BR-016 | Thứ tự chọn bản thể hiện | Chọn PDF khả dụng theo thứ tự ưu tiên đã quy định; nếu không có PDF thì hiển thị HTML, không sinh PDF. | Decision / Selection | Must | UC-002, UC-009 / FR-002, FR-009 |
| INVOIC-BR-017 | Ẩn/hiện cảnh báo | INVOIC quản lý cờ ẩn; không thay đổi trạng thái hóa đơn hoặc xóa vi phạm; hiện lại thì yêu cầu RISK đánh giá lại. | State management | Must | UC-011 / FR-011 |

## 3. Chi tiết quy tắc

### INVOIC-BR-001 — Khóa định danh hóa đơn

- **Statement:** Khóa định danh hóa đơn gồm MST người bán, ký hiệu mẫu số, ký hiệu hóa đơn và số hóa đơn đã chuẩn hóa.
- **Condition:** Khi hệ thống xác định/đối chiếu một hóa đơn trong danh sách hóa đơn.
- **Action:** Sử dụng tổ hợp duy nhất của 4 trường nghiệp vụ sau làm khóa định danh (Unique Business Key) cho mỗi hóa đơn:
  1. **Mã số thuế bên bán** (`nbmst`): mã số thuế của người xuất hóa đơn.
  2. **Ký hiệu mẫu số hóa đơn** (`khmshdon`): ký hiệu mẫu số, ví dụ `1` (hóa đơn GTGT), `2` (hóa đơn bán hàng).
  3. **Ký hiệu hóa đơn** (`khhdon`): ký hiệu hóa đơn, ví dụ `C24TAV`, `1C24MAA`.
  4. **Số hóa đơn** (`shdon`): chuẩn hóa về dạng số tự nhiên bằng cách loại bỏ các số 0 vô nghĩa ở đầu trước khi tạo khóa; ví dụ `00000125` được chuẩn hóa thành `125`.
  
  Khóa định danh được tạo từ tổ hợp `nbmst + khmshdon + khhdon + shdon` sau chuẩn hóa; không sử dụng riêng lẻ bất kỳ trường nào làm khóa định danh.
  - Khi hóa đơn đã tồn tại theo khóa định danh, hợp nhất/cập nhật dữ liệu đồng bộ vào bản ghi hiện có, không tạo bản ghi hóa đơn trùng lặp.
  - Việc cập nhật dữ liệu đồng bộ không được ghi đè các thông tin nghiệp vụ do người dùng quản lý: ngày kê khai, ghi chú, nhãn và trạng thái ẩn cảnh báo.
  - Bổ sung/cập nhật dữ liệu chi tiết và liên kết tệp hóa đơn khi nguồn đồng bộ cung cấp dữ liệu còn thiếu hoặc mới hơn.
- **Exception:** BRD/FS không quy định trường hợp ngoại lệ riêng.
- **Source:** BRD-INVOIC v0.2, mục 6, INVOIC-BR-001; docs-minipower/DOC-v2.0/03-modules/invoic/DOC-04, mục 2.1.

### INVOIC-BR-002 — Xác định chiều hóa đơn theo `type`

- **Statement:** INVOIC không thực hiện nhận diện hoặc phân loại hóa đơn máy tính tiền (MTT). INVOIC chỉ đọc trường `type` do SYNC cung cấp để xác định chiều hóa đơn và nhóm hóa đơn khi hiển thị, lọc hoặc xử lý nghiệp vụ.
- **Condition:** Khi INVOIC tiếp nhận và sử dụng dữ liệu hóa đơn đã được SYNC đồng bộ.
- **Action:** Căn cứ giá trị `type` để xác định:
  - `purchase`: hóa đơn mua vào thông thường.
  - `purchase_sco`: hóa đơn mua vào thuộc nhóm MTT.
  - `sold`: hóa đơn bán ra thông thường.
  - `sold_sco`: hóa đơn bán ra thuộc nhóm MTT.
- **Exception:** INVOIC không suy luận lại loại hóa đơn từ Ký hiệu hóa đơn hoặc `ttxly`; việc xác định và gán `type` thuộc trách nhiệm của SYNC.
- **Source:** Quy ước phân định trách nhiệm module do người dùng xác nhận.

### INVOIC-BR-003 — Phạm vi dữ liệu và quyền

- **Statement:** Người dùng chỉ được xem và thao tác hóa đơn thuộc các tài khoản thuế mà người dùng được quyền quản lý.
- **Condition:** Khi truy cập danh sách hoặc thực hiện thao tác trên hóa đơn.
- **Action:** Giới hạn dữ liệu theo quyền tài khoản thuế; nhân viên chỉ được truy cập tài khoản do Admin phân quyền.
- **Exception:** BRD/FS không quy định ngoại lệ.
- **Source:** BRD-INVOIC v0.2, mục 6, INVOIC-BR-003.

### INVOIC-BR-004 — Điều kiện lọc hợp lệ

- **Statement:** Điều kiện lọc phải đáp ứng các ràng buộc đầu vào được quy định.
- **Condition:** Khi người dùng thực hiện tra cứu/lọc danh sách hóa đơn.
- **Action:**
  - a) Kiểm tra khoảng ngày: Từ ngày không lớn hơn Đến ngày.
  - b) Kiểm tra số hóa đơn: độ dài không quá 8 ký tự.
  - c) Kiểm tra MST người bán/người mua: nếu có nhập thì phải đúng định dạng.
  - d) Hiểu điều kiện lọc để trống là không giới hạn theo điều kiện đó.
  - e) Khi điều kiện lọc hợp lệ, làm mới lựa chọn dòng và tổng tiền theo kết quả lọc.
  - f) Hỗ trợ điều kiện lọc “Chưa gán nhãn”.
  - g) Hóa đơn đã ẩn cảnh báo được lọc theo kết quả “Hợp lệ”.
- **Exception:** Nếu vi phạm một trong các điều kiện (a)–(c), không thực hiện truy vấn.
- **Source:** BRD-INVOIC v0.2, mục 6, INVOIC-BR-004.

### INVOIC-BR-005 — Đồng bộ bổ sung theo nhu cầu

- **Statement:** INVOIC không tự gọi CQT; khi thiếu dữ liệu chi tiết/XML cần thiết, INVOIC yêu cầu SYNC bổ sung.
- **Condition:** Người dùng xem/in hóa đơn thiếu `detail_id` hoặc danh sách hàng hóa chi tiết; hoặc xem/tải XML khi chưa có XML.
- **Action:** Xác nhận dữ liệu thực sự thiếu; kiểm tra trạng thái kết nối CQT theo thông tin TAXACC; gửi yêu cầu SYNC theo cấu trúc tích hợp được quy định tại FR/tài liệu tích hợp liên quan. Chỉ mở nội dung cần dữ liệu sau khi SYNC báo thành công.
- **Exception:** Yêu cầu bổ sung chi tiết/XML không bị chặn bởi hạn mức hóa đơn. Nếu SYNC chưa báo thành công thì chưa mở nội dung cần dữ liệu.
- **Source:** BRD-INVOIC v0.2, mục 6, INVOIC-BR-005; FS-INVOIC v0.2.

### INVOIC-BR-006 — Quy tắc XML

- **Statement:** XML hóa đơn là dữ liệu chỉ đọc; với hóa đơn không mã gửi bảng tổng hợp thì không có XML riêng.
- **Condition:** Khi người dùng xem hoặc tải XML.
- **Action:** Với hóa đơn không mã gửi bảng tổng hợp (`!nky` và `hthdon = 2`), chặn thao tác Tải XML tại INVOIC và không gọi SYNC. Nếu có nhiều nguồn XML, ưu tiên XML CQT. Phân biệt thao tác Xem XML và Tải XML.
- **Exception:** Nếu SYNC trả trạng thái “không có tệp”, hiển thị “không có XML” và không thử lại.
- **Source:** BRD-INVOIC v0.2, mục 6, INVOIC-BR-006.

### INVOIC-BR-007 — Tải hóa đơn

- **Statement:** Mỗi lượt tải chỉ xử lý một loại tệp XML hoặc PDF và tối đa 100 hóa đơn.
- **Condition:** Khi người dùng tải một hoặc nhiều hóa đơn.
- **Action:**
  - Mỗi lượt tải chỉ xử lý một loại tệp: XML hoặc PDF; tối đa 100 hóa đơn.
  - Dòng đã có đủ dữ liệu cần thiết được tải trực tiếp; dòng thiếu dữ liệu được xử lý riêng và yêu cầu SYNC bổ sung. Chỉ đưa vào gói tải các dòng đã sẵn sàng hoặc đồng bộ bổ sung thành công.
  - Đóng gói các tệp tải được thành ZIP. Tên tệp hóa đơn theo cấu trúc `[MST_Người_Bán]_[MST_Người_Mua]_[Ký_Hiệu]_[Số_Hóa_Đơn].[Định_Dạng]`.
  - Nếu có hóa đơn không tải được, vẫn tạo gói ZIP cho các tệp tải thành công và kèm `DanhSachHoaDonChuaTaiDuoc.txt` tại thư mục gốc, liệt kê số hóa đơn, ngày lập và lý do chưa tải được.
- **Exception:** BTH bị bỏ qua khi tải XML.
- **Source:** BRD-INVOIC v0.2, mục 6, INVOIC-BR-007; docs-minipower/DOC-v2.0/03-modules/invoic/DOC-04, mục 2.4.

### INVOIC-BR-008 — In hóa đơn

- **Statement:** Một lượt in tối đa 100 hóa đơn; bản thể hiện được chọn theo BR-016.
- **Condition:** Khi người dùng yêu cầu in hóa đơn.
- **Action:** Mở bản thể hiện ở tab/cửa sổ mới để người dùng sử dụng lệnh in của trình duyệt. Nếu thiếu chi tiết, yêu cầu SYNC bổ sung trước.
- **Exception:** Hóa đơn có kết quả SYNC lỗi hoặc Chờ phiên bị bỏ qua; hiển thị thông báo tổng hợp danh sách hóa đơn lỗi.
- **Source:** BRD-INVOIC v0.2, mục 6, INVOIC-BR-008.

### INVOIC-BR-009 — Kê khai

- **Statement:** Ngày kê khai được gán theo một trong hai tiêu chí: Ngày cấp mã hoặc Ngày lập.
- **Condition:** Khi người dùng gán hoặc hủy ngày kê khai hóa đơn.
- **Action:** Gán ngày theo tiêu chí được chọn; khi hủy, yêu cầu xác nhận và đưa ngày kê khai về rỗng. Việc gán/hủy không làm thay đổi tờ khai 01/GTGT đã lưu.
- **Exception:** Hóa đơn không có mã CQT không áp dụng tiêu chí Ngày cấp mã. Hóa đơn ngày kê khai rỗng không vào bảng kê/tờ khai lập mới theo ngày kê khai, nhưng vẫn có thể xuất hiện khi lập theo ngày lập hóa đơn.
- **Source:** BRD-INVOIC v0.2, mục 6, INVOIC-BR-009.

### INVOIC-BR-010 — Cảnh báo khi kê khai hóa đơn bị hủy/thay thế

- **Statement:** Hóa đơn bị hủy hoặc thay thế phải hiển thị cảnh báo rủi ro loại trừ chi phí trước khi gán kê khai.
- **Condition:** Khi người dùng gán ngày kê khai cho hóa đơn thuộc trường hợp bị hủy/thay thế.
- **Action:** Hiển thị cảnh báo và yêu cầu chính người dùng đang thao tác xác nhận trước khi tiếp tục gán.
- **Exception:** BRD/FS không quy định ngoại lệ.
- **Source:** BRD-INVOIC v0.2, mục 6, INVOIC-BR-010.

### INVOIC-BR-011 — Tệp đính kèm

- **Statement:** Tệp chứng từ và PDF NCC phải tuân thủ giới hạn định dạng, dung lượng, số lượng và quyền truy cập.
- **Condition:** Khi người dùng tải lên, xem hoặc tải xuống tệp đính kèm hóa đơn.
- **Action:**
  - Chỉ chấp nhận các định dạng PDF, PNG, JPG/JPEG, DOCX và XLSX; giới hạn dung lượng 5 MB cho mỗi tệp và tối đa 10 tệp trên một hóa đơn.
  - Từ chối tệp thực thi hoặc tệp mã lệnh, bao gồm các định dạng như EXE, BAT, CMD, SH và JS.
  - Tệp được lưu trữ theo cơ chế mã hóa; chỉ người dùng có quyền truy cập hóa đơn tương ứng mới được xem hoặc tải tệp.
- **Exception:** Giới hạn áp dụng chung cho tệp chứng từ và PDF NCC; tách biệt với XML/PDF gắn từ email. Khi tệp vượt dung lượng hoặc sai định dạng cho phép, từ chối tiếp nhận và thông báo nguyên nhân.
- **Source:** BRD-INVOIC v0.2, mục 6, INVOIC-BR-011; docs-minipower/DOC-v2.0/03-modules/invoic/DOC-04, mục 2.6.

### INVOIC-BR-012 — Ghi chú

- **Statement:** Mỗi hóa đơn có tối đa một ghi chú nội bộ, độ dài không quá 500 ký tự.
- **Condition:** Khi người dùng tạo, sửa hoặc xóa ghi chú.
- **Action:** Lưu nội dung ghi chú; để xóa, người dùng xóa trắng nội dung và lưu.
- **Exception:** BRD/FS không quy định ngoại lệ.
- **Source:** BRD-INVOIC v0.2, mục 6, INVOIC-BR-012.

### INVOIC-BR-013 — Danh mục và gán nhãn

- **Statement:** Nhãn là danh mục dùng chung cho hóa đơn thuộc một tài khoản; một hóa đơn có thể gắn nhiều nhãn.
- **Condition:** Khi tạo nhãn hoặc gán nhãn cho một/nhiều hóa đơn.
- **Action:**
  - Cho phép tạo nhãn ngay trong hộp thoại gán; tên nhãn là bắt buộc, tối đa 50 ký tự và có màu nhận diện.
  - Tên nhãn không được trùng trong phạm vi cùng tài khoản; chuẩn hóa khoảng trắng đầu/cuối trước khi kiểm tra trùng tên.
  - Một hóa đơn có thể được gán nhiều nhãn; hỗ trợ gán một nhãn cho nhiều hóa đơn cùng lúc.
  - Hỗ trợ lọc hóa đơn theo một hoặc nhiều nhãn.
  - Khi gán nhãn hàng loạt, giữ nguyên các nhãn hiện có và bổ sung nhãn được chọn.
- **Exception:** Không cho phép tạo nhãn trùng tên trong cùng tài khoản.
- **Source:** BRD-INVOIC v0.2, mục 6, INVOIC-BR-013; docs-minipower/DOC-v2.0/03-modules/invoic/DOC-04, mục 2.8.

### INVOIC-BR-014 — Xóa/đổi tên nhãn

- **Statement:** Thao tác xóa hoặc đổi tên nhãn phải duy trì tính nhất quán giữa danh mục và các hóa đơn đang sử dụng nhãn.
- **Condition:** Khi người dùng xóa hoặc đổi tên nhãn.
- **Action:** Nếu nhãn đang được sử dụng, cảnh báo và yêu cầu xác nhận; khi xác nhận xóa, gỡ nhãn khỏi toàn bộ hóa đơn. Khi đổi tên, cập nhật tên trên các hóa đơn đang gắn.
- **Exception:** Xóa nhãn không làm thay đổi dữ liệu gốc hóa đơn.
- **Source:** BRD-INVOIC v0.2, mục 6, INVOIC-BR-014; docs-minipower/DOC-v2.0/03-modules/invoic/DOC-04, mục 2.8.

### INVOIC-BR-015 — PDF nhà cung cấp

- **Statement:** Người dùng có thể tải lên nhiều phiên bản PDF NCC cho cùng một hóa đơn.
- **Condition:** Khi người dùng tải lên hoặc xóa PDF NCC.
- **Action:** Mỗi lần tải lên một PDF, tối đa 5 MB; tệp được tính vào giới hạn 10 tệp/hóa đơn của BR-011. Bản tải lên mới nhất được ưu tiên hiển thị.
- **Exception:** Khi xóa bản mới nhất, sử dụng bản tải lên trước đó. SYNC không tự lấy hoặc ghi đè PDF NCC.
- **Source:** BRD-INVOIC v0.2, mục 6, INVOIC-BR-015.

### INVOIC-BR-016 — Thứ tự chọn bản thể hiện

- **Statement:** Khi xem/in hóa đơn, hệ thống chọn PDF khả dụng theo thứ tự ưu tiên được quy định.
- **Condition:** Khi cần hiển thị bản thể hiện hóa đơn.
- **Action:** Chọn lần lượt: (1) PDF NCC mới nhất; (2) PDF từ email; (3) PDF trong kho hệ thống, gồm PDF CQT đã lấy; (4) PDF khác trong tệp chứng từ; (5) tự tra cứu PDF nếu các nguồn trước không có và thỏa điều kiện mã tra cứu/MST TCGP hoặc link thuộc nhóm được hỗ trợ.
- **Exception:** Nếu không có PDF phù hợp, hiển thị HTML hóa đơn, không sinh PDF. Tự tra cứu PDF thuộc INVOIC, không thuộc SYNC.
- **Source:** BRD-INVOIC v0.2, mục 6, INVOIC-BR-016.

### INVOIC-BR-017 — Ẩn/hiện cảnh báo

- **Statement:** INVOIC quản lý cờ `hide_status`; RISK quản lý logic và kết quả kiểm tra.
- **Condition:** Khi người dùng ẩn hoặc hiện lại cảnh báo của hóa đơn.
- **Action:** Ẩn đặt `hide_status = true`, chỉ áp dụng cảnh báo chưa ẩn; ẩn hàng loạt tối đa 100 hóa đơn và cần xác nhận, còn ẩn từ màn chi tiết thực hiện ngay. Hiện lại bỏ cờ ẩn và yêu cầu RISK đánh giá lại.
- **Exception:** Ẩn không đổi `tthai`/`ttxly` và không xóa vi phạm. Nếu RISK đánh giá lỗi, giữ kết quả gần nhất, không tự chuyển thành Hợp lệ. SYNC không ghi đè `hide_status`.
- **Source:** BRD-INVOIC v0.2, mục 6, INVOIC-BR-017; FS-INVOIC v0.2.

## 4. Bảng quyết định

### 4.1. Quyết định nguồn bản thể hiện (INVOIC-BR-016)

| Thứ tự | Nguồn | Điều kiện chọn |
|---:|---|---|
| 1 | PDF NCC | Có tệp PDF NCC; chọn bản mới nhất |
| 2 | PDF email | Không có PDF NCC phù hợp |
| 3 | PDF kho hệ thống | Không có nguồn ưu tiên trước; gồm PDF CQT đã lấy |
| 4 | PDF khác trong tệp chứng từ | Không có nguồn ưu tiên trước |
| 5 | Tự tra cứu PDF | Không có nguồn 1–4 và thỏa điều kiện tra cứu nêu trong BRD |
| 6 | HTML hóa đơn | Không có PDF khả dụng; không sinh PDF |

### 4.2. Diễn giải chiều và nhóm hóa đơn từ `type` (INVOIC-BR-002)

| Giá trị `type` SYNC cung cấp | Cách INVOIC hiểu và sử dụng |
|---|---|
| `purchase` | Hóa đơn mua vào thông thường |
| `purchase_sco` | Hóa đơn mua vào thuộc nhóm MTT |
| `sold` | Hóa đơn bán ra thông thường |
| `sold_sco` | Hóa đơn bán ra thuộc nhóm MTT |

**Ranh giới trách nhiệm:** SYNC nhận diện MTT trong quá trình đồng bộ và gán `type` tương ứng. INVOIC chỉ đọc `type`; không kiểm tra ký tự thứ 5 của Ký hiệu hóa đơn hoặc `ttxly` để tự phân loại.

## 5. Nội dung thuộc yêu cầu chức năng, không phải BR

Các nội dung dưới đây vẫn là yêu cầu của phân hệ INVOIC, nhưng mô tả khả năng, cách tương tác hoặc cơ chế triển khai của hệ thống. Vì vậy, không đưa vào danh mục Business Rule; cần được quản lý tại DOC-06 (FR) và/hoặc tài liệu kỹ thuật liên quan. Việc chuyển nhóm không đồng nghĩa loại bỏ yêu cầu.

| Mã tham chiếu cũ | Nội dung | Phân loại phù hợp | Phạm vi cần duy trì ở tài liệu đích |
|---|---|---|---|
| INVOIC-BR-018 | Cấu hình cột danh sách | FR / UI configuration | Cho phép đổi tên, độ rộng, ẩn/hiện, thứ tự cột; lưu cấu hình tại localStorage và không đồng bộ giữa thiết bị. |
| INVOIC-BR-019 | Khởi tạo đồng bộ qua SYNC | FR / Integration | Lấy cấu hình tài khoản/luồng từ TAXACC; kiểm tra đầu vào; tạo yêu cầu SYNC và tách yêu cầu theo từng loại hóa đơn khi chọn nhiều loại. |
| INVOIC-BR-020 | Hiển thị kết quả đồng bộ | FR / Integration | Nhận mã job, theo dõi trạng thái do SYNC trả về và hiển thị trạng thái/thống kê; xử lý trường hợp job trùng hoặc trạng thái chờ thử lại theo đặc tả. |
| INVOIC-BR-021 | Nhận event SYNC | FR / Integration | Tiếp nhận event sau khi SYNC commit và làm mới dữ liệu hiển thị tương ứng; không lưu bản sao dữ liệu nguồn tại INVOIC. |
| INVOIC-BR-022 | Hiển thị trạng thái/màu sắc | FR / UI presentation | Hiển thị trạng thái hóa đơn, cảnh báo và kết quả kiểm tra theo nội dung/màu sắc đã được quy định trong BRD-INVOIC. |
| INVOIC-BR-023 | Thông tin liên quan | FR / Data presentation | Hiển thị thông báo 04/SS và danh sách hóa đơn thay thế/điều chỉnh liên quan đã đồng bộ; nghiệp vụ quản lý thông báo thuộc TBSS. |

**Lưu ý phân loại:** Các điều kiện nghiệp vụ làm căn cứ cho hành vi vẫn được giữ trong các BR có liên quan (ví dụ: quyền truy cập tại BR-003, điều kiện cần dữ liệu bổ sung tại BR-005, giới hạn và điều kiện tải/in tại BR-007/008, thứ tự chọn bản thể hiện tại BR-016). DOC-06 mô tả hệ thống phải cung cấp hành vi nào để thực thi các quy tắc đó; tài liệu tích hợp mô tả chi tiết giao tiếp giữa các module.

## 6. Ranh giới sở hữu và liên kết

- **INVOIC:** ngày kê khai, nhãn, ghi chú, tệp đính kèm/PDF NCC và `hide_status`.
- **TAXACC:** kết nối/phiên CQT, cấu hình luồng và ngày bắt đầu đồng bộ.
- **SYNC:** thực thi đồng bộ, nhận diện/phân loại hóa đơn (bao gồm MTT) và gán trường `type` (`purchase`, `purchase_sco`, `sold`, `sold_sco`), quản lý job, dữ liệu nguồn đồng bộ và event. **INVOIC:** chỉ đọc `type` do SYNC cung cấp để xác định chiều/nhóm hóa đơn; không tự nhận diện MTT.
- **RISK:** logic đánh giá và kết quả cảnh báo; INVOIC quản lý ẩn/hiện theo BR-017.
- **TBSS:** quản lý thông báo 04/SS; INVOIC chỉ liên kết/hiển thị theo yêu cầu chức năng tại mục 5.
- **REPORT:** bảng kê và tờ khai; INVOIC quản lý ngày kê khai nhưng không sửa tờ khai đã lưu.

## 7. Điểm cần đối chiếu trước baseline

1. Một số đoạn FS-INVOIC sử dụng tham chiếu BR không đồng nhất với danh mục BR trong BRD-INVOIC. Mapping UC/FR ở tài liệu này được trình bày theo nội dung quy tắc và danh sách UC–FR của BRD; cần BA xác nhận khi baseline.
2. Với các mục mà BRD/FS không quy định rõ ngoại lệ hoặc nguồn chi tiết hơn, tài liệu ghi nhận rõ khoảng trống; không tự bổ sung chính sách mới.
3. Priority của 17 BR được gán theo mức bắt buộc của ràng buộc trong nội dung BRD/FS. Các yêu cầu cấu hình/giao diện và tích hợp đã được tách khỏi danh mục BR, không còn gán Priority trong tài liệu này.
