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
| INVOIC-BR-002 | Phân loại chiều và loại hóa đơn | Trong quá trình SYNC đồng bộ hóa đơn, phân loại hóa đơn theo chiều mua vào/bán ra và xác định nhóm MTT theo ký tự thứ 5 của Ký hiệu hóa đơn là `M` hoặc cờ CQT `ttxly = 9`; kết quả loại hóa đơn được thể hiện qua `type` tương ứng. | Classification | Must | UC-001 / FR-001 |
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
| INVOIC-BR-018 | Cấu hình cột | Người dùng cấu hình tên, độ rộng, ẩn/hiện và thứ tự cột; FE lưu localStorage, không đồng bộ thiết bị. | Configuration | Should | UC-001 / FR-001 |
| INVOIC-BR-019 | Khởi tạo đồng bộ qua SYNC | INVOIC lấy cấu hình tài khoản/luồng từ TAXACC, kiểm tra điều kiện trước khi gửi yêu cầu; nhiều loại hóa đơn được gửi thành yêu cầu riêng. | Validation / Orchestration | Must | UC-013 / FR-013 |
| INVOIC-BR-020 | Hiển thị kết quả đồng bộ | INVOIC theo dõi trạng thái job do SYNC trả về và hiển thị kết quả; không tự suy luận trạng thái. | Data presentation | Must | UC-002, UC-003, UC-004, UC-009, UC-013 / FR-002, FR-003, FR-004, FR-009, FR-013 |
| INVOIC-BR-021 | Nhận event SYNC | Sau khi SYNC commit và phát event, INVOIC làm mới dữ liệu hiển thị tương ứng; không giữ bản sao dữ liệu nguồn. | Data consistency | Must | UC-011, UC-013 / FR-011, FR-013 |
| INVOIC-BR-022 | Hiển thị trạng thái/màu sắc | Hiển thị trạng thái hóa đơn, cảnh báo và kết quả kiểm tra theo nội dung/màu được quy định trong BRD-INVOIC. | Presentation | Must | UC-001, UC-002, UC-009, UC-011, UC-012 / FR-001, FR-002, FR-009, FR-011, FR-012 |
| INVOIC-BR-023 | Thông tin liên quan | Cho phép xem thông báo 04/SS và danh sách hóa đơn thay thế/điều chỉnh liên quan đã đồng bộ. | Data presentation | Must | UC-012 / FR-012 |

## 3. Chi tiết quy tắc

### INVOIC-BR-001 — Khóa định danh hóa đơn

- **Statement:** Khóa định danh hóa đơn gồm MST người bán, ký hiệu mẫu số, ký hiệu hóa đơn và số hóa đơn đã chuẩn hóa.
- **Condition:** Khi hệ thống xác định/đối chiếu một hóa đơn trong danh sách hóa đơn.
- **Action:** Chuẩn hóa số hóa đơn bằng cách bỏ các số 0 ở đầu; sử dụng tổ hợp các thành phần nêu trên làm khóa định danh.
- **Exception:** BRD/FS không quy định trường hợp ngoại lệ riêng.
- **Source:** BRD-INVOIC v0.2, mục 6, INVOIC-BR-001.

### INVOIC-BR-002 — Phân luồng hóa đơn

- **Statement:** Trong quá trình SYNC đồng bộ hóa đơn, hóa đơn được phân loại theo chiều mua vào/bán ra và nhóm hóa đơn máy tính tiền (MTT). Việc phân loại MTT căn cứ vào ký tự thứ 5 của Ký hiệu hóa đơn hoặc cờ xác nhận máy tính tiền do Cơ quan Thuế cung cấp.
- **Condition:** Khi SYNC tiếp nhận và xử lý dữ liệu hóa đơn để xác định loại hóa đơn.
- **Action:** (a) Xác định chiều hóa đơn là mua vào hoặc bán ra; (b) nếu ký tự thứ 5 của Ký hiệu hóa đơn mang giá trị `M` (ví dụ `1C24MAA`, `2C24MTT`) theo quy chuẩn Thông tư 78/2021/TT-BTC, hoặc dữ liệu hóa đơn có cờ xác nhận máy tính tiền từ Cơ quan Thuế `ttxly = 9`, phân loại hóa đơn vào nhóm MTT; (c) gán loại tương ứng theo chiều: `purchase_sco` đối với hóa đơn mua vào MTT hoặc `sold_sco` đối với hóa đơn bán ra MTT; (d) trường hợp không thuộc nhóm MTT, sử dụng loại thông thường tương ứng là `purchase` hoặc `sold`.
- **Exception:** Nếu không có điều kiện nhận diện MTT nêu trên, không phân loại hóa đơn vào nhóm MTT. BRD/FS không quy định thêm trường hợp ngoại lệ.
- **Quy ước sử dụng dữ liệu:** Các module sử dụng dữ liệu hóa đơn phải căn cứ vào thông tin `type` do SYNC cung cấp để xác định chiều và nhóm hóa đơn; không tự xây dựng một quy tắc nhận diện MTT khác tại từng module.
- **Source:** Quy tắc nhận diện MTT do người dùng xác nhận; BRD-INVOIC v0.2, mục 6, INVOIC-BR-002.

### INVOIC-BR-003 — Phạm vi dữ liệu và quyền

- **Statement:** Người dùng chỉ được xem và thao tác hóa đơn thuộc các tài khoản thuế mà người dùng được quyền quản lý.
- **Condition:** Khi truy cập danh sách hoặc thực hiện thao tác trên hóa đơn.
- **Action:** Giới hạn dữ liệu theo quyền tài khoản thuế; nhân viên chỉ được truy cập tài khoản do Admin phân quyền.
- **Exception:** BRD/FS không quy định ngoại lệ.
- **Source:** BRD-INVOIC v0.2, mục 6, INVOIC-BR-003.

### INVOIC-BR-004 — Điều kiện lọc hợp lệ

- **Statement:** Điều kiện lọc phải đáp ứng các ràng buộc đầu vào được quy định.
- **Condition:** Khi người dùng thực hiện tra cứu/lọc danh sách hóa đơn.
- **Action:** (a) Từ ngày không lớn hơn Đến ngày; (b) số hóa đơn không quá 8 ký tự; (c) MST người bán/người mua nếu nhập phải đúng định dạng; (d) điều kiện trống được hiểu là không giới hạn; (e) lọc hợp lệ làm mới lựa chọn dòng và tổng tiền; (f) hỗ trợ điều kiện “Chưa gán nhãn”; (g) hóa đơn đã ẩn cảnh báo được lọc theo kết quả “Hợp lệ”.
- **Exception:** Nếu vi phạm (a)–(c), không thực hiện truy vấn.
- **Source:** BRD-INVOIC v0.2, mục 6, INVOIC-BR-004.

### INVOIC-BR-005 — Đồng bộ bổ sung theo nhu cầu

- **Statement:** INVOIC không tự gọi CQT; khi thiếu dữ liệu chi tiết/XML cần thiết, INVOIC yêu cầu SYNC bổ sung.
- **Condition:** Người dùng xem/in hóa đơn thiếu `detail_id` hoặc danh sách hàng hóa chi tiết; hoặc xem/tải XML khi chưa có XML.
- **Action:** Xác nhận dữ liệu thực sự thiếu; kiểm tra trạng thái kết nối CQT theo thông tin TAXACC; gửi yêu cầu SYNC với bộ khóa theo BR-019. Chỉ mở nội dung cần dữ liệu sau khi SYNC báo thành công.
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
- **Action:** Dòng đủ dữ liệu được tải trực tiếp; dòng thiếu dữ liệu được xử lý riêng và yêu cầu SYNC bổ sung. Chỉ tải dòng sẵn sàng hoặc đồng bộ thành công. Tạo ZIP gồm các tệp tải được; tên tệp theo MST bán_MST mua_Ký hiệu_Số HĐ.
- **Exception:** BTH bị bỏ qua khi tải XML. Nếu có dòng không tải được, vẫn tạo gói cho phần tải được và kèm `DanhSachHoaDonChuaTaiDuoc.txt`.
- **Source:** BRD-INVOIC v0.2, mục 6, INVOIC-BR-007.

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
- **Action:** Chấp nhận PDF, PNG, JPG, DOCX, XLSX; giới hạn 5 MB/tệp và 10 tệp/hóa đơn; lưu trữ mã hóa; chỉ người có quyền được xem/tải.
- **Exception:** Chặn tệp thực thi/mã lệnh. Giới hạn áp dụng chung cho tệp chứng từ và PDF NCC; tách biệt với XML/PDF gắn từ email.
- **Source:** BRD-INVOIC v0.2, mục 6, INVOIC-BR-011.

### INVOIC-BR-012 — Ghi chú

- **Statement:** Mỗi hóa đơn có tối đa một ghi chú nội bộ, độ dài không quá 500 ký tự.
- **Condition:** Khi người dùng tạo, sửa hoặc xóa ghi chú.
- **Action:** Lưu nội dung ghi chú; để xóa, người dùng xóa trắng nội dung và lưu.
- **Exception:** BRD/FS không quy định ngoại lệ.
- **Source:** BRD-INVOIC v0.2, mục 6, INVOIC-BR-012.

### INVOIC-BR-013 — Danh mục và gán nhãn

- **Statement:** Nhãn là danh mục dùng chung cho hóa đơn thuộc một tài khoản; một hóa đơn có thể gắn nhiều nhãn.
- **Condition:** Khi tạo nhãn hoặc gán nhãn cho một/nhiều hóa đơn.
- **Action:** Cho phép tạo nhãn ngay trong hộp thoại gán; tên nhãn bắt buộc, không trùng, tối đa 50 ký tự và có màu mặc định. Gán hàng loạt giữ nhãn hiện có và bổ sung nhãn mới.
- **Exception:** BRD/FS không quy định ngoại lệ khác.
- **Source:** BRD-INVOIC v0.2, mục 6, INVOIC-BR-013.

### INVOIC-BR-014 — Xóa/đổi tên nhãn

- **Statement:** Thao tác xóa hoặc đổi tên nhãn phải duy trì tính nhất quán giữa danh mục và các hóa đơn đang sử dụng nhãn.
- **Condition:** Khi người dùng xóa hoặc đổi tên nhãn.
- **Action:** Nếu nhãn đang được sử dụng, cảnh báo và yêu cầu xác nhận; khi xác nhận xóa, gỡ nhãn khỏi toàn bộ hóa đơn. Khi đổi tên, cập nhật tên trên các hóa đơn đang gắn.
- **Exception:** Xóa nhãn không làm thay đổi dữ liệu gốc hóa đơn.
- **Source:** BRD-INVOIC v0.2, mục 6, INVOIC-BR-014.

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

### INVOIC-BR-018 — Cấu hình cột

- **Statement:** Người dùng có thể tùy chỉnh cách hiển thị các cột trong danh sách hóa đơn.
- **Condition:** Khi người dùng thay đổi cấu hình cột.
- **Action:** Cho phép cấu hình tên, độ rộng, trạng thái ẩn/hiện và thứ tự cột; FE lưu cấu hình tại localStorage.
- **Exception:** Cấu hình không đồng bộ giữa các thiết bị.
- **Source:** BRD-INVOIC v0.2 và FS-INVOIC v0.2, phần cấu hình danh sách.

### INVOIC-BR-019 — Khởi tạo đồng bộ qua SYNC

- **Statement:** INVOIC chỉ khởi tạo yêu cầu đồng bộ sau khi kiểm tra điều kiện và sử dụng thông tin cấu hình do TAXACC cung cấp.
- **Condition:** Khi người dùng yêu cầu đồng bộ hóa đơn ngay.
- **Action:** Lấy tài khoản, trạng thái kết nối CQT, cấu hình luồng và ngày bắt đầu từ TAXACC; chỉ hiển thị luồng đang bật. Kiểm tra Từ ngày không sau Đến ngày, không chọn ngày tương lai, Từ ngày không trước ngày bắt đầu luồng và tài khoản có kết nối CQT hợp lệ. Payload gồm module gọi, người yêu cầu, tài khoản, loại hóa đơn, khoảng ngày hoặc bộ khóa hóa đơn và phạm vi dữ liệu (Danh sách/Chi tiết/XML). Nếu chọn nhiều loại, gửi yêu cầu riêng cho từng loại.
- **Exception:** Nếu điều kiện không hợp lệ, không gửi yêu cầu SYNC.
- **Source:** BRD-INVOIC v0.2, mục 6, INVOIC-BR-019; FS-INVOIC v0.2.

### INVOIC-BR-020 — Hiển thị kết quả đồng bộ

- **Statement:** Trạng thái và kết quả job do SYNC cung cấp; INVOIC chỉ theo dõi và hiển thị, không tự suy luận trạng thái.
- **Condition:** Sau khi INVOIC gửi yêu cầu và nhận mã job từ SYNC.
- **Action:** Theo dõi API trạng thái job; hiển thị mã job, trạng thái và thống kê thiếu chi tiết, thiếu XML, không tải được khi job kết thúc.
- **Exception:** Job trùng đang chạy/chờ thì hiển thị job hiện có. Trạng thái LIMIT/Chờ thử lại được thông báo là đang chờ thử lại.
- **Source:** BRD-INVOIC v0.2, mục 6, INVOIC-BR-020; FS-INVOIC v0.2.

### INVOIC-BR-021 — Nhận event SYNC

- **Statement:** INVOIC làm mới dữ liệu hiển thị sau khi SYNC hoàn tất ghi dữ liệu nguồn và phát event.
- **Condition:** Khi nhận event do SYNC phát sau commit.
- **Action:** Làm mới dữ liệu đang hiển thị tương ứng với event; không duy trì bản sao dữ liệu nguồn tại INVOIC.
- **Exception:** BRD/FS không quy định ngoại lệ.
- **Source:** BRD-INVOIC v0.2, mục 6, INVOIC-BR-021; FS-INVOIC v0.2.

### INVOIC-BR-022 — Hiển thị trạng thái/màu sắc

- **Statement:** Trạng thái hóa đơn, cảnh báo và kết quả kiểm tra phải hiển thị theo nội dung và màu sắc quy định trong BRD-INVOIC.
- **Condition:** Khi hiển thị danh sách hoặc chi tiết hóa đơn có các trạng thái/kết quả liên quan.
- **Action:** Sử dụng bảng nội dung và màu sắc tương ứng được quy định trong BRD-INVOIC.
- **Exception:** Không tự định nghĩa hoặc thay đổi ý nghĩa trạng thái/kết quả do phân hệ sở hữu dữ liệu cung cấp.
- **Source:** BRD-INVOIC v0.2, phần quy định hiển thị trạng thái/màu sắc và INVOIC-BR-022.

### INVOIC-BR-023 — Thông tin liên quan

- **Statement:** Người dùng có thể xem thông tin thông báo 04/SS và các hóa đơn có quan hệ thay thế/điều chỉnh với hóa đơn đang xem.
- **Condition:** Khi người dùng mở thông tin liên quan của hóa đơn.
- **Action:** Hiển thị nhanh thông báo 04/SS, kể cả thông báo liên quan hóa đơn đã bị hủy; hiển thị danh sách hóa đơn thay thế, điều chỉnh, bị thay thế hoặc bị điều chỉnh đã đồng bộ.
- **Exception:** INVOIC chỉ hiển thị/liên kết dữ liệu; nghiệp vụ quản lý thông báo 04/SS thuộc TBSS.
- **Source:** BRD-INVOIC v0.2, mục 6, INVOIC-BR-023.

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

### 4.2. Điều kiện nhận diện MTT (INVOIC-BR-002)

| Điều kiện | Phân loại |
|---|---|
| Ký tự thứ 5 của Ký hiệu hóa đơn là `M` (ví dụ `1C24MAA`, `2C24MTT`) | Phân loại MTT; gán `purchase_sco` nếu mua vào hoặc `sold_sco` nếu bán ra |
| `ttxly = 9` do Cơ quan Thuế cung cấp | Phân loại MTT; gán `purchase_sco` nếu mua vào hoặc `sold_sco` nếu bán ra |
| Không thỏa cả hai điều kiện trên | Phân loại thông thường; gán `purchase` nếu mua vào hoặc `sold` nếu bán ra |

## 5. Ranh giới sở hữu và liên kết

- **INVOIC:** ngày kê khai, nhãn, ghi chú, tệp đính kèm/PDF NCC và `hide_status`.
- **TAXACC:** kết nối/phiên CQT, cấu hình luồng và ngày bắt đầu đồng bộ.
- **SYNC:** thực thi đồng bộ, job, dữ liệu nguồn đồng bộ và event; INVOIC kiểm tra điều kiện, gọi API và hiển thị kết quả.
- **RISK:** logic đánh giá và kết quả cảnh báo; INVOIC quản lý ẩn/hiện theo BR-017.
- **TBSS:** quản lý thông báo 04/SS; INVOIC chỉ liên kết/hiển thị theo BR-023.
- **REPORT:** bảng kê và tờ khai; INVOIC quản lý ngày kê khai nhưng không sửa tờ khai đã lưu.

## 6. Điểm cần đối chiếu trước baseline

1. Một số đoạn FS-INVOIC sử dụng tham chiếu BR không đồng nhất với danh mục BR trong BRD-INVOIC. Mapping UC/FR ở tài liệu này được trình bày theo nội dung quy tắc và danh sách UC–FR của BRD; cần BA xác nhận khi baseline.
2. Với các mục mà BRD/FS không quy định rõ ngoại lệ hoặc nguồn chi tiết hơn, tài liệu ghi nhận rõ khoảng trống; không tự bổ sung chính sách mới.
3. Priority được gán theo mức bắt buộc của ràng buộc trong nội dung BRD/FS; mục cấu hình cột được đánh dấu Should do không ảnh hưởng tính đúng đắn dữ liệu/nghiệp vụ.
