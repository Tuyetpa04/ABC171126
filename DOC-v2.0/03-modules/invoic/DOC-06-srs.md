# DOC-06 — Đặc tả Yêu cầu Phần mềm Phân hệ Quản lý Hóa đơn (INVOIC)

| Phiên bản | Ngày | Tác giả | Trạng thái |
|:---:|:---:|:---:|:---:|
| 2.0 | 2026-12-23 | BA | Baseline Unified v2.0 |

> **Phân hệ:** `INVOIC` — Quản lý Hóa đơn Mua vào / Bán ra  
> **Căn cứ:** BRD-INVOIC v0.2; FS-INVOIC v0.2; DOC-04 — Quy tắc nghiệp vụ INVOIC; DOC-05 — Ca sử dụng INVOIC.

---

## 1. Yêu cầu Chức năng (Functional Requirements Register)

| FR ID | Tên Yêu cầu | Mô tả Chi tiết | Mức ưu tiên | Source (UC / BR) |
|:---:|---|---|:---:|:---:|
| **INVOIC-FR-001** | Tra cứu và lọc danh sách hóa đơn | Hiển thị danh sách hóa đơn mua vào/bán ra theo tài khoản thuế và loại hóa đơn; hỗ trợ lọc kết hợp nhiều tiêu chí, phân trang, sắp xếp và cấu hình cột. | Must | INVOIC-UC-001; BR-001, BR-002, BR-003, BR-004 |
| **INVOIC-FR-002** | Xem chi tiết bản thể hiện hóa đơn | Hiển thị chi tiết hóa đơn, bản thể hiện PDF/HTML, thông tin kiểm tra và tình trạng MST; hỗ trợ tra cứu trạng thái trên CQT và cập nhật PDF NCC. | Must | INVOIC-UC-002; BR-001, BR-003, BR-005, BR-015, BR-016 |
| **INVOIC-FR-003** | Xem XML gốc | Hiển thị cấu trúc XML gốc của hóa đơn ở chế độ chỉ đọc; yêu cầu SYNC bổ sung khi XML thực sự còn thiếu và đủ điều kiện. | Must | INVOIC-UC-003; BR-001, BR-003, BR-005, BR-006 |
| **INVOIC-FR-004** | Tải hóa đơn đơn lẻ và hàng loạt | Cho phép tải XML hoặc PDF của một hoặc nhiều hóa đơn; tải hàng loạt tối đa 100 hóa đơn/lần, xử lý dữ liệu thiếu qua SYNC và thông báo các dòng không tải được. | Must | INVOIC-UC-004; BR-001, BR-003, BR-005, BR-006, BR-007, BR-011, BR-015 |
| **INVOIC-FR-005** | Gán nhãn hóa đơn | Cho phép gán hoặc gỡ một/nhiều nhãn cho một/nhiều hóa đơn; hỗ trợ gán từ danh sách và màn hình chi tiết. | Should | INVOIC-UC-005; BR-003, BR-013 |
| **INVOIC-FR-006** | Gán / Hủy ngày kê khai | Cho phép gán, cập nhật hoặc hủy ngày kê khai cho một/nhiều hóa đơn theo tiêu chí Ngày cấp mã hoặc Ngày lập. | Must | INVOIC-UC-006; BR-003, BR-009, BR-010 |
| **INVOIC-FR-007** | Quản lý tệp đính kèm chứng từ | Cho phép tải lên, xem, tải xuống và xóa tệp chứng từ gắn với hóa đơn, bao gồm PDF NCC; áp dụng kiểm soát định dạng, dung lượng, số lượng và quyền truy cập. | Could | INVOIC-UC-007; BR-001, BR-003, BR-011, BR-015 |
| **INVOIC-FR-008** | Ghi chú nội bộ | Cho phép tạo, chỉnh sửa và xóa ghi chú nội bộ của từng hóa đơn. | Could | INVOIC-UC-008; BR-003, BR-012 |
| **INVOIC-FR-009** | In một hoặc nhiều hóa đơn | Cho phép mở bản thể hiện để in một hoặc nhiều hóa đơn; giới hạn tối đa 100 hóa đơn/lần và tổng hợp các hóa đơn không in được. | Must | INVOIC-UC-009; BR-001, BR-003, BR-005, BR-008, BR-016 |
| **INVOIC-FR-010** | Quản lý danh mục nhãn | Cho phép tạo mới, đổi tên và xóa nhãn trong danh mục dùng chung của tài khoản thuế. | Should | INVOIC-UC-010; BR-003, BR-013, BR-014 |
| **INVOIC-FR-011** | Ẩn / Hiện cảnh báo | Cho phép ẩn cảnh báo đã xác minh và hiện lại kết quả đánh giá RISK; không thay đổi trạng thái nghiệp vụ hoặc dữ liệu vi phạm của hóa đơn. | Should | INVOIC-UC-011; BR-003, BR-017 |
| **INVOIC-FR-012** | Xem thông tin liên quan của hóa đơn | Cho phép xem nhanh thông tin thông báo 04/SS và danh sách hóa đơn thay thế/điều chỉnh/bị thay thế/bị điều chỉnh đã có liên kết. | Should | INVOIC-UC-012; BR-001, BR-003 |
| **INVOIC-FR-013** | Đồng bộ hóa đơn ngay | Cho phép người dùng yêu cầu đồng bộ theo tài khoản, loại hóa đơn, khoảng thời gian và phạm vi dữ liệu; INVOIC kiểm tra điều kiện, gửi yêu cầu tới SYNC và hiển thị trạng thái/kết quả. | Must | INVOIC-UC-013; BR-003 |

---

## 2. Đặc tả Chi tiết Yêu cầu Chức năng

### 2.1. INVOIC-FR-001: Tra cứu và lọc danh sách hóa đơn

- **Mục tiêu:** Hiển thị danh sách hóa đơn theo tài khoản thuế, chiều mua vào/bán ra và loại hóa đơn; hỗ trợ tìm kiếm kết hợp nhiều điều kiện để xác định hóa đơn cần xử lý.
- **Đầu vào:**
  - Tài khoản thuế và loại/chiều hóa đơn (`type`): `purchase` (mua vào – hóa đơn thường), `sold` (bán ra – hóa đơn thường), `purchase_sco` (mua vào – hóa đơn máy tính tiền), `sold_sco` (bán ra – hóa đơn máy tính tiền).
  - Khoảng ngày lập hóa đơn (`tdlap`): Từ ngày – Đến ngày hoặc mốc thời gian có sẵn.
  - **Khoảng ngày ký số (`nky`):** Từ ngày – Đến ngày hoặc mốc thời gian có sẵn.
  - Thông tin người bán/người mua: MST và tên đối tác; mua vào sử dụng `nbmst`/`nbten`, bán ra sử dụng `nmmst`/`nmten`.
  - Trạng thái hóa đơn: Hóa đơn mới, thay thế, điều chỉnh, bị thay thế, bị điều chỉnh, bị hủy.
  - Kết quả Tổng cục Thuế (`ttxly`), kết quả kiểm tra: Tất cả / Cảnh báo / Hợp lệ.
  - Trạng thái kê khai: Tất cả / Đã kê khai / Chưa kê khai.
  - Ký hiệu mẫu số, ký hiệu hóa đơn, số hóa đơn.
  - Nhãn hóa đơn: một/nhiều nhãn hoặc điều kiện đặc biệt Chưa gán nhãn.
  - Tham số phân trang, sắp xếp và cấu hình cột hiển thị.
- **Xử lý:**
  1. Hệ thống xác định tài khoản thuế và giá trị `type` được chọn; mỗi giá trị `type` đồng thời xác định chiều hóa đơn (mua vào/bán ra) và loại hóa đơn (thường/máy tính tiền). Chỉ truy xuất dữ liệu thuộc phạm vi tài khoản người dùng có quyền quản lý.
  2. Hệ thống sử dụng trực tiếp trường `type` do SYNC cung cấp để phân loại và truy vấn; INVOIC không tách chiều và loại hóa đơn thành hai điều kiện độc lập, cũng không tự suy luận `type` từ ký hiệu hóa đơn hoặc `ttxly`.
  3. Hệ thống kết hợp các điều kiện tìm kiếm do người dùng nhập/chọn. Các điều kiện không được nhập được xem là không giới hạn kết quả theo điều kiện đó.
  4. Kiểm tra tính hợp lệ của điều kiện trước khi truy vấn:
     - Từ ngày không được lớn hơn Đến ngày đối với khoảng ngày lập và khoảng ngày ký.
     - Số hóa đơn không quá 8 ký tự.
     - MST người bán/người mua, nếu có nhập, phải đúng định dạng MST.
     - Điều kiện Nhãn = Chưa gán nhãn chỉ trả về hóa đơn chưa được gán nhãn.
  5. Nếu điều kiện không hợp lệ, hệ thống thông báo lỗi và không thực hiện truy vấn.
  6. Nếu điều kiện hợp lệ, hệ thống truy vấn danh sách theo các điều kiện kết hợp; kết quả phải thỏa mãn đồng thời các điều kiện lọc.
  7. Hệ thống hiển thị danh sách có phân trang, tổng số bản ghi và hỗ trợ sắp xếp theo cột.
  8. Khi áp dụng bộ lọc hợp lệ, hệ thống làm mới lựa chọn dòng và tổng tiền đã tính trước đó.
  9. Hệ thống hiển thị trạng thái hóa đơn, kết quả kiểm tra, nội dung cảnh báo và kết quả đồng bộ theo dữ liệu do module sở hữu cung cấp. Hóa đơn đã ẩn cảnh báo được lọc theo kết quả hiển thị Hợp lệ.
  10. Người dùng có thể thay đổi tên cột, độ rộng, trạng thái ẩn/hiện và thứ tự cột; cấu hình được lưu trên trình duyệt và không đồng bộ giữa các thiết bị. Người dùng có thể đặt lại cấu hình mặc định.
  11. Khi người dùng quay lại danh sách sau khi xem chi tiết hoặc thực hiện thao tác khác, hệ thống giữ bộ lọc và trang hiện tại.
- **Đầu ra:** Danh sách hóa đơn phù hợp điều kiện, tổng số bản ghi, phân trang và tổng tiền; hoặc thông báo lỗi điều kiện lọc/danh sách không có dữ liệu.

### 2.2. INVOIC-FR-002: Xem chi tiết bản thể hiện hóa đơn

- **Mục tiêu:** Hiển thị thông tin chi tiết và bản thể hiện hóa đơn để người dùng kiểm tra nội dung hóa đơn, thông tin người bán/người mua, thanh toán, kết quả kiểm tra và tình trạng hoạt động MST.
- **Đầu vào:**
  - Khóa định danh hóa đơn: MST người bán (`nbmst`), ký hiệu mẫu số (`khmshdon`), ký hiệu hóa đơn (`khhdon`), số hóa đơn (`shdon`).
  - Yêu cầu xem chi tiết hóa đơn.
  - Dữ liệu chi tiết dòng hàng (`detail_id`/danh sách hàng hóa chi tiết), dữ liệu PDF và thông tin nguồn bản thể hiện hiện có.
  - CAPTCHA khi người dùng yêu cầu tra cứu trạng thái hóa đơn trên CQT.
  - Tệp PDF NCC khi người dùng tải lên từ màn hình xem hóa đơn.
- **Xử lý:**
  1. Người dùng chọn hóa đơn và yêu cầu xem chi tiết.
  2. INVOIC kiểm tra dữ liệu chi tiết dòng hàng. Nếu hóa đơn chưa có `detail_id` hoặc danh sách hàng hóa chi tiết, INVOIC xác nhận dữ liệu thực sự thiếu, kiểm tra trạng thái kết nối CQT theo thông tin cảnh báo sớm từ TAXACC và gửi yêu cầu bổ sung tới SYNC theo BR-005.
  3. INVOIC nhận mã job/trạng thái từ SYNC và theo dõi kết quả. Chỉ mở màn hình chi tiết khi SYNC báo dữ liệu hóa đơn được bổ sung thành công; nếu lỗi hoặc Chờ phiên thì hiển thị trạng thái tương ứng và không tự suy luận nguyên nhân phía CQT.
  4. Khi đủ điều kiện hiển thị, hệ thống lấy thông tin hóa đơn, thông tin người bán/người mua, thông tin thanh toán, kết quả kiểm tra và tình trạng hoạt động MST.
  5. Hệ thống quyết định bản thể hiện PDF theo thứ tự ưu tiên:
     - PDF NCC do người dùng tải lên, lấy bản tải lên mới nhất.
     - PDF từ email.
     - PDF trong kho lưu trữ hệ thống theo metadata.
     - PDF từ tệp chứng từ đính kèm khác.
     - Chỉ khi các nguồn trên không có, thực hiện tra cứu PDF tự động nếu hóa đơn đủ điều kiện mã tra cứu/MST TCGP hoặc thuộc một trong các miền hỗ trợ theo BR-016.
     - Nếu không có PDF phù hợp, hiển thị bản thể hiện HTML; không tự tạo PDF.
  6. Người dùng có thể yêu cầu tra cứu trạng thái hóa đơn trên CQT. Hệ thống hiển thị CAPTCHA, tiếp nhận mã xác thực và thực hiện tra cứu theo chức năng; nếu CAPTCHA sai, thông báo lỗi và làm mới CAPTCHA.
  7. Người dùng có thể tải lên PDF NCC. Mỗi lần tải lên là một tệp PDF, tối đa 5 MB/tệp và tuân thủ giới hạn tổng số tệp tại BR-011. Bản tải lên mới nhất được ưu tiên hiển thị; khi xóa bản mới nhất, hệ thống sử dụng bản tải lên trước đó nếu còn.
  8. Hệ thống hiển thị các chức năng liên quan gồm xem XML, tải hóa đơn, gán nhãn, quản lý tệp đính kèm, ghi chú, in và ẩn/hiện cảnh báo.
- **Đầu ra:** Màn hình chi tiết và bản thể hiện PDF/HTML theo nguồn ưu tiên; thông tin kiểm tra/MST; kết quả tra cứu CQT hoặc trạng thái/lỗi bổ sung dữ liệu.

### 2.3. INVOIC-FR-003: Xem XML gốc

- **Mục tiêu:** Cho phép người dùng xem nội dung XML gốc của hóa đơn để kiểm tra dữ liệu nguồn; nội dung XML chỉ đọc và không làm thay đổi dữ liệu hóa đơn.
- **Đầu vào:**
  - Hóa đơn được chọn theo khóa định danh.
  - Yêu cầu Xem XML từ danh sách hoặc màn hình chi tiết.
  - Tệp XML hiện có và trạng thái dữ liệu XML.
- **Xử lý:**
  1. Người dùng chọn Xem XML.
  2. INVOIC kiểm tra dữ liệu XML của hóa đơn. Nếu XML chưa có, INVOIC xác nhận dữ liệu thực sự thiếu, kiểm tra trạng thái kết nối CQT theo thông tin cảnh báo sớm của TAXACC và gửi yêu cầu bổ sung phạm vi XML tới SYNC theo BR-005.
  3. Khi SYNC báo bổ sung thành công, hệ thống truy xuất XML. Nếu có nhiều nguồn XML, ưu tiên XML của CQT.
  4. Hệ thống hiển thị toàn bộ cấu trúc XML dưới dạng cây hoặc văn bản có cấu trúc trong cửa sổ xem; nội dung ở chế độ chỉ đọc.
  5. Trường hợp hóa đơn không mã gửi bảng tổng hợp, được nhận diện bằng `!nky` và `hthdon = 2`, không có XML riêng; hệ thống thông báo và không gửi yêu cầu bổ sung tới SYNC.
  6. Nếu SYNC trả trạng thái không có tệp, hệ thống thông báo không có XML và không tự động gửi yêu cầu thử lại.
  7. Thao tác Xem XML chỉ hiển thị nội dung, không tự tải tệp XML về thiết bị.
- **Đầu ra:** Cửa sổ hiển thị XML gốc ở chế độ chỉ đọc; hoặc thông báo không có XML/lỗi truy xuất/trạng thái bổ sung dữ liệu.

### 2.4. INVOIC-FR-004: Tải hóa đơn đơn lẻ và hàng loạt

- **Mục tiêu:** Cho phép tải XML hoặc PDF của một hóa đơn hoặc nhiều hóa đơn; xử lý các hóa đơn còn thiếu dữ liệu trong cùng luồng tải và thông báo rõ kết quả từng hóa đơn.
- **Đầu vào:**
  - Danh sách hóa đơn được chọn theo khóa định danh.
  - Loại tệp cần tải: XML hoặc PDF; mỗi lượt chỉ chọn một loại tệp.
  - Phạm vi tải: một hóa đơn hoặc nhiều hóa đơn, tối đa 100 hóa đơn/lần.
- **Xử lý:**
  1. Người dùng chọn hóa đơn và loại tệp cần tải.
  2. Hệ thống kiểm tra số lượng hóa đơn được chọn. Nếu vượt 100 hóa đơn/lần, từ chối yêu cầu và thông báo giới hạn.
  3. Hệ thống kiểm tra dữ liệu từng hóa đơn, phân thành nhóm đủ dữ liệu và nhóm thực sự thiếu dữ liệu theo loại tệp được chọn.
  4. Hóa đơn đủ dữ liệu được đưa trực tiếp vào danh sách tải.
  5. Với hóa đơn thiếu dữ liệu, INVOIC kiểm tra điều kiện bổ sung theo BR-005, kiểm tra trạng thái kết nối CQT từ TAXACC và gửi một yêu cầu bổ sung tới SYNC kèm tập khóa hóa đơn thiếu. Trạng thái từng dòng được lấy từ kết quả SYNC; INVOIC không tự suy luận trạng thái.
  6. Với yêu cầu tải XML, hóa đơn BTH thuộc trường hợp `!nky` và `hthdon = 2` bị loại khỏi danh sách yêu cầu SYNC; hệ thống thông báo không có XML riêng và ghi nhận hóa đơn trong danh sách chưa tải được.
  7. Hệ thống chỉ đưa vào kết quả tải các hóa đơn đủ dữ liệu hoặc bổ sung thành công. Các hóa đơn lỗi, không có tệp hoặc không bổ sung thành công được ghi vào `DanhSachHoaDonChuaTaiDuoc.txt` kèm lý do.
  8. Với tải hàng loạt, hệ thống đóng gói các tệp tải được thành ZIP. Tên tệp hóa đơn theo cấu trúc MST bán – MST mua – ký hiệu – số hóa đơn; file danh sách chưa tải được được đặt kèm trong ZIP.
  9. Nếu không có hóa đơn nào tải được, hệ thống không tạo ZIP rỗng và thông báo không có dữ liệu tải xuống.
  10. Với tải đơn lẻ, hệ thống tải trực tiếp tệp tương ứng khi dữ liệu đã sẵn sàng; nếu thiếu dữ liệu thì áp dụng cùng quy trình bổ sung và trả trạng thái.
- **Đầu ra:** Tệp XML/PDF đơn lẻ hoặc tệp ZIP chứa các hóa đơn tải được và `DanhSachHoaDonChuaTaiDuoc.txt`; hoặc thông báo không có tệp tải được/kết quả từng dòng.

### 2.5. INVOIC-FR-005: Gán nhãn hóa đơn

- **Mục tiêu:** Cho phép người dùng gán hoặc gỡ nhãn cho một hoặc nhiều hóa đơn để phân loại nội bộ và hỗ trợ lọc danh sách.
- **Đầu vào:**
  - Một hoặc nhiều hóa đơn được chọn.
  - Danh sách nhãn hiện có của tài khoản thuế.
  - Danh sách nhãn người dùng chọn gán hoặc gỡ.
  - Tên nhãn mới nếu người dùng tạo nhãn ngay trong hộp thoại gán.
- **Xử lý:**
  1. Người dùng chọn một hoặc nhiều hóa đơn và mở chức năng Gán nhãn.
  2. Hệ thống hiển thị danh mục nhãn; với thao tác nhiều hóa đơn, trạng thái chọn thể hiện các nhãn chung đang được gán.
  3. Người dùng chọn một hoặc nhiều nhãn và lưu.
  4. Hệ thống tạo liên kết nhãn – hóa đơn cho các nhãn được chọn.
  5. Khi gán hàng loạt, hệ thống bổ sung nhãn mới nhưng giữ nguyên các nhãn hiện có riêng của từng hóa đơn.
  6. Khi người dùng bỏ chọn nhãn đã gán và lưu, hệ thống gỡ liên kết nhãn tương ứng khỏi hóa đơn được chọn.
  7. Người dùng có thể tạo nhãn mới ngay trong hộp thoại gán. Hệ thống kiểm tra tên bắt buộc, không trùng và tối đa 50 ký tự; nhãn mới được tạo với màu mặc định và có thể chọn gán ngay.
  8. Nhãn và liên kết nhãn – hóa đơn là dữ liệu do INVOIC quản lý, không bị SYNC ghi đè.
- **Đầu ra:** Danh sách nhãn được cập nhật trên hóa đơn; nhãn hiển thị trên danh sách và được sử dụng làm điều kiện lọc.

### 2.6. INVOIC-FR-006: Gán / Hủy ngày kê khai

- **Mục tiêu:** Quản lý ngày kê khai của hóa đơn để xác định hóa đơn được đưa vào bảng kê/tờ khai lập mới theo ngày kê khai hoặc ngày lập hóa đơn.
- **Đầu vào:**
  - Một hoặc nhiều hóa đơn được chọn.
  - Tiêu chí ngày kê khai: **Ngày cấp mã** hoặc **Ngày lập**.
  - Yêu cầu Hủy kê khai và xác nhận của người dùng.
- **Xử lý:**
  1. Người dùng chọn một hoặc nhiều hóa đơn và mở chức năng Gán kê khai.
  2. Hệ thống hiển thị hộp thoại cấu hình ngày kê khai với đúng hai tiêu chí: Ngày cấp mã hoặc Ngày lập.
  3. Khi chọn Ngày lập, hệ thống lấy ngày lập của từng hóa đơn làm ngày kê khai.
  4. Khi chọn Ngày cấp mã, hệ thống lấy ngày cấp mã của từng hóa đơn. Hóa đơn không có mã CQT không áp dụng tiêu chí này; hệ thống bỏ qua hóa đơn không hợp lệ và thông báo kết quả từng hóa đơn.
  5. Trước khi gán ngày kê khai cho hóa đơn bị hủy hoặc bị thay thế, hệ thống hiển thị cảnh báo rủi ro loại trừ chi phí và chỉ tiếp tục khi người dùng xác nhận.
  6. Hệ thống cập nhật trường `nkekhai` cho các hóa đơn đủ điều kiện; ngày kê khai được hiển thị trên danh sách.
  7. Khi người dùng chọn Hủy kê khai, hệ thống yêu cầu xác nhận. Sau khi xác nhận, hệ thống xóa giá trị `nkekhai`; nếu người dùng từ chối, giữ nguyên giá trị hiện tại.
  8. Việc gán/hủy ngày kê khai không sửa đổi tờ khai 01/GTGT đã lưu. Hóa đơn có ngày kê khai rỗng không xuất hiện trong bảng kê/tờ khai lập mới theo ngày kê khai, nhưng vẫn được xét khi lập theo ngày lập hóa đơn.
  9. Ngày kê khai tự động được SYNC gán cho hóa đơn mới được hiển thị; người dùng vẫn có thể gán lại hoặc hủy theo quyền.
- **Đầu ra:** Trường `nkekhai` được cập nhật hoặc xóa; trạng thái kê khai và cột Ngày kê khai được làm mới; kết quả từng hóa đơn được thông báo.

### 2.7. INVOIC-FR-007: Quản lý tệp đính kèm chứng từ

- **Mục tiêu:** Cho phép lưu trữ và quản lý hồ sơ chứng từ gắn với từng hóa đơn, bao gồm tệp do người dùng tải lên và PDF NCC.
- **Đầu vào:**
  - Hóa đơn cần quản lý tệp.
  - Tệp tải lên: PDF, PNG, JPG/JPEG, DOCX hoặc XLSX.
  - Yêu cầu xem, tải xuống hoặc xóa tệp.
- **Xử lý:**
  1. Người dùng mở khu vực Tài liệu đính kèm tại chi tiết hóa đơn.
  2. Khi tải lên, hệ thống kiểm tra định dạng tệp; từ chối tệp thực thi hoặc tệp mã lệnh.
  3. Hệ thống kiểm tra dung lượng tối đa 5 MB/tệp và tổng số tệp tối đa 10 tệp/hóa đơn. Giới hạn tổng số lượng áp dụng chung cho tệp chứng từ và PDF NCC.
  4. Tệp hợp lệ được lưu trữ mã hóa và liên kết với đúng hóa đơn. Chỉ người có quyền đối với tài khoản thuế tương ứng mới được xem/tải tệp.
  5. Người dùng có thể xem, tải xuống hoặc xóa tệp đã đính kèm.
  6. PDF NCC được tải lên từ màn hình xem hóa đơn; mỗi lần tải lên một tệp PDF, tối đa 5 MB và tính vào giới hạn 10 tệp/hóa đơn.
  7. Có thể tải lên PDF NCC nhiều lần. Hệ thống ưu tiên bản tải lên mới nhất khi hiển thị; khi xóa bản mới nhất, sử dụng bản tải lên trước đó nếu còn.
  8. Tệp XML/PDF nhận từ email được quản lý tách biệt với tệp người dùng đính kèm. SYNC không tự lấy hoặc ghi đè PDF NCC.
- **Đầu ra:** Danh sách tệp đính kèm của hóa đơn được cập nhật; tệp hợp lệ có thể xem/tải xuống hoặc bị xóa theo quyền.

### 2.8. INVOIC-FR-008: Ghi chú nội bộ

- **Mục tiêu:** Cho phép người dùng ghi nhận thông tin trao đổi/hạch toán nội bộ trên từng hóa đơn.
- **Đầu vào:**
  - Hóa đơn cần ghi chú.
  - Nội dung ghi chú dạng văn bản, tối đa 500 ký tự; nội dung trống dùng để xóa ghi chú.
- **Xử lý:**
  1. Người dùng mở chức năng Ghi chú tại hóa đơn.
  2. Hệ thống hiển thị ghi chú hiện có nếu hóa đơn đã có ghi chú.
  3. Người dùng nhập mới hoặc chỉnh sửa nội dung ghi chú và chọn lưu.
  4. Hệ thống kiểm tra nội dung không vượt quá 500 ký tự.
  5. Hệ thống lưu nội dung ghi chú. Mỗi hóa đơn chỉ có một ghi chú nội bộ; nội dung mới thay thế nội dung cũ.
  6. Nếu người dùng xóa trắng nội dung và lưu, hệ thống gỡ ghi chú khỏi hóa đơn.
  7. Ghi chú là dữ liệu do INVOIC quản lý và không bị SYNC ghi đè.
- **Đầu ra:** Nội dung ghi chú được lưu và hiển thị trên hóa đơn; hoặc thông báo lỗi khi nội dung vượt giới hạn.

### 2.9. INVOIC-FR-009: In một hoặc nhiều hóa đơn

- **Mục tiêu:** Cho phép người dùng mở bản thể hiện hóa đơn để in bằng chức năng in của trình duyệt.
- **Đầu vào:**
  - Một hoặc nhiều hóa đơn được chọn.
  - Yêu cầu In; tối đa 100 hóa đơn/lần.
  - Dữ liệu chi tiết và nguồn bản thể hiện PDF/HTML hiện có.
- **Xử lý:**
  1. Người dùng chọn một hoặc nhiều hóa đơn và yêu cầu In.
  2. Hệ thống kiểm tra số lượng; nếu vượt 100 hóa đơn/lần thì từ chối yêu cầu.
  3. Với từng hóa đơn, hệ thống kiểm tra dữ liệu chi tiết. Nếu thiếu chi tiết, INVOIC xác nhận thiếu thực sự, kiểm tra trạng thái kết nối CQT theo thông tin TAXACC và gửi yêu cầu bổ sung tới SYNC theo BR-005.
  4. Hệ thống chỉ mở bản thể hiện của hóa đơn được SYNC bổ sung thành công hoặc đã có đủ dữ liệu. Hóa đơn lỗi/Chờ phiên được bỏ qua và ghi nhận vào kết quả tổng hợp.
  5. Hệ thống chọn bản thể hiện theo thứ tự ưu tiên tại BR-016: PDF NCC mới nhất, PDF email, PDF kho lưu trữ hệ thống, PDF từ chứng từ đính kèm khác, PDF tra cứu tự động khi đủ điều kiện; nếu không có PDF phù hợp thì hiển thị HTML.
  6. Với một hóa đơn, hệ thống mở bản thể hiện ở tab/cửa sổ mới để người dùng sử dụng lệnh in của trình duyệt.
  7. Với nhiều hóa đơn, hệ thống tiếp tục xử lý các hóa đơn đủ điều kiện và tổng hợp danh sách hóa đơn không in được cùng trạng thái/lý do từ SYNC.
- **Đầu ra:** Bản thể hiện của các hóa đơn đủ điều kiện được mở để in; danh sách các hóa đơn không in được và lý do tương ứng.

### 2.10. INVOIC-FR-010: Quản lý danh mục nhãn

- **Mục tiêu:** Cho phép quản lý danh mục nhãn dùng chung cho các hóa đơn thuộc một tài khoản thuế.
- **Đầu vào:**
  - Tài khoản thuế và danh mục nhãn hiện có.
  - Thao tác tạo mới, đổi tên hoặc xóa nhãn.
  - Tên nhãn mới/tên nhãn sau chỉnh sửa.
  - Xác nhận xóa khi nhãn đang được sử dụng.
- **Xử lý:**
  1. Người dùng mở Quản lý danh mục nhãn; hệ thống hiển thị danh mục nhãn của tài khoản.
  2. Khi tạo mới hoặc đổi tên, hệ thống kiểm tra tên nhãn bắt buộc, không trùng trong danh mục và tối đa 50 ký tự; tên được so sánh sau khi loại bỏ khoảng trắng đầu/cuối.
  3. Nhãn mới được tạo với màu mặc định và có thể được sử dụng tại chức năng Gán nhãn.
  4. Khi đổi tên, hệ thống cập nhật tên nhãn trên tất cả hóa đơn đang liên kết với nhãn đó.
  5. Khi xóa nhãn chưa được sử dụng, hệ thống xóa nhãn khỏi danh mục.
  6. Khi xóa nhãn đang được sử dụng, hệ thống cảnh báo và yêu cầu xác nhận. Nếu người dùng xác nhận, hệ thống xóa nhãn khỏi danh mục và gỡ liên kết nhãn khỏi toàn bộ hóa đơn; dữ liệu gốc hóa đơn không thay đổi. Nếu người dùng hủy, giữ nguyên nhãn và các liên kết.
- **Đầu ra:** Danh mục nhãn được tạo mới/cập nhật/xóa; các liên kết nhãn – hóa đơn được cập nhật nhất quán.

### 2.11. INVOIC-FR-011: Ẩn / Hiện cảnh báo

- **Mục tiêu:** Cho phép người dùng ẩn cảnh báo sau khi xác minh và hiện lại kết quả đánh giá RISK khi cần; không thay đổi kết quả đánh giá gốc hoặc trạng thái nghiệp vụ hóa đơn.
- **Đầu vào:**
  - Một hoặc nhiều hóa đơn đang có kết quả kiểm tra Cảnh báo và chưa bị ẩn.
  - Yêu cầu Ẩn cảnh báo hoặc Hiện cảnh báo.
  - Xác nhận của người dùng đối với thao tác ẩn nhiều hóa đơn.
- **Xử lý:**
  1. Người dùng chọn hóa đơn có kết quả kiểm tra Cảnh báo và chưa bị ẩn.
  2. Với thao tác ẩn nhiều hóa đơn từ danh sách, hệ thống giới hạn tối đa 100 hóa đơn/lần và hiển thị hộp thoại xác nhận.
  3. Khi người dùng xác nhận, INVOIC đặt `hide_status = true`; kết quả kiểm tra hiển thị chuyển sang Hợp lệ.
  4. Khi ẩn một hóa đơn từ màn hình chi tiết, hệ thống thực hiện ngay, không yêu cầu xác nhận.
  5. Thao tác ẩn không thay đổi `tthai`, `ttxly` và không xóa dữ liệu vi phạm do RISK cung cấp.
  6. Khi người dùng chọn Hiện cảnh báo, INVOIC đặt `hide_status = false` và hiển thị lại kết quả đánh giá RISK hiện có (Cảnh báo hoặc Hợp lệ); không yêu cầu đánh giá lại.
  7. Nếu có yêu cầu đánh giá lại từ luồng khác nhưng phát sinh lỗi, hệ thống sử dụng kết quả kiểm tra gần nhất, không tự chuyển sang Hợp lệ.
  8. `hide_status` được giữ nguyên khi SYNC cập nhật hóa đơn; SYNC không ghi trường này.
- **Đầu ra:** Cờ `hide_status` được cập nhật; kết quả kiểm tra hiển thị theo trạng thái ẩn/hiện; dữ liệu trạng thái nghiệp vụ và vi phạm không thay đổi.

### 2.12. INVOIC-FR-012: Xem thông tin liên quan của hóa đơn

- **Mục tiêu:** Cho phép người dùng xem nhanh thông tin thông báo sai sót 04/SS và các hóa đơn có quan hệ thay thế/điều chỉnh với hóa đơn đang xem.
- **Đầu vào:**
  - Hóa đơn được chọn.
  - Thông tin 04/SS do TBSS quản lý và dữ liệu liên kết hóa đơn đã có trong hệ thống.
  - Yêu cầu xem thông tin liên quan hoặc danh sách hóa đơn liên quan.
- **Xử lý:**
  1. Người dùng truy cập danh sách hóa đơn.
  2. Hệ thống hiển thị thông tin liên quan nếu hóa đơn có dữ liệu 04/SS hoặc liên kết với hóa đơn khác.
  3. Người dùng chọn Thông tin liên quan để xem nhanh thông báo 04/SS.
  4. Hệ thống hiển thị các thông tin có sẵn của thông báo: ngày thông báo, tính chất, lý do và tình trạng tiếp nhận CQT.
  5. Với hóa đơn có trạng thái thay thế, điều chỉnh, bị thay thế hoặc bị điều chỉnh, người dùng chọn trạng thái tương ứng để xem danh sách hóa đơn liên quan đã được đồng bộ.
  6. Thông tin 04/SS liên quan vẫn được hiển thị đối với hóa đơn đã bị hủy nếu dữ liệu có sẵn.
  7. Nếu không có dữ liệu liên quan đã đồng bộ, hệ thống thông báo không có dữ liệu. Nếu truy xuất lỗi, hiển thị thông báo lỗi chung.
  8. Khi người dùng đóng cửa sổ/popup, hệ thống quay lại màn hình trước đó; thao tác xem không làm thay đổi dữ liệu hóa đơn.
- **Đầu ra:** Thông tin 04/SS hoặc danh sách hóa đơn liên quan được hiển thị; hoặc thông báo không có dữ liệu/lỗi truy xuất.

### 2.13. INVOIC-FR-013: Đồng bộ hóa đơn ngay

- **Mục tiêu:** Cho phép người dùng chủ động khởi tạo yêu cầu đồng bộ hóa đơn; INVOIC chỉ kiểm tra điều kiện, gửi yêu cầu tới SYNC và hiển thị trạng thái/kết quả, không thực thi đồng bộ.
- **Đầu vào:**
  - Tài khoản thuế thuộc phạm vi người dùng được phân quyền.
  - Chiều/loại hóa đơn: Mua vào, Bán ra, Mua vào MTT, Bán ra MTT; chỉ các luồng đang bật trên TAXACC.
  - Khoảng thời gian: mốc thời gian có sẵn hoặc Từ ngày – Đến ngày.
  - Phạm vi dữ liệu: Danh sách / Chi tiết / XML.
  - Phiên CQT, trạng thái kết nối, cấu hình luồng và ngày bắt đầu luồng do TAXACC cung cấp.
- **Xử lý:**
  1. Người dùng mở chức năng Đồng bộ hóa đơn ngay từ danh sách. Hệ thống mặc định thông tin tài khoản, chiều và loại hóa đơn đang chọn nếu có.
  2. Người dùng chọn tài khoản thuế, khoảng thời gian, loại hóa đơn/luồng và phạm vi dữ liệu cần đồng bộ.
  3. INVOIC lấy trạng thái kết nối CQT, cấu hình luồng và ngày bắt đầu từ TAXACC; chỉ cho phép chọn tài khoản trong phạm vi quyền và luồng đang bật.
  4. INVOIC kiểm tra điều kiện trước khi gửi yêu cầu:
     - Tài khoản thuộc phạm vi quyền của người dùng.
     - Tài khoản có phiên CQT hợp lệ.
     - Luồng tương ứng đang bật.
     - Từ ngày không lớn hơn Đến ngày.
     - Khoảng ngày không chứa ngày tương lai.
     - Từ ngày không trước ngày bắt đầu của luồng.
  5. Nếu vi phạm điều kiện, hệ thống thông báo lý do và không gọi SYNC.
  6. Nếu hợp lệ, người dùng xác nhận; INVOIC gửi yêu cầu tới SYNC với thông tin người yêu cầu, tài khoản, loại hóa đơn, khoảng ngày hoặc tập khóa hóa đơn và phạm vi dữ liệu.
  7. Nếu chọn nhiều loại hóa đơn, INVOIC gửi một yêu cầu riêng cho từng loại.
  8. INVOIC nhận mã job và hiển thị trạng thái, tiến độ, kết quả và thống kê theo dữ liệu SYNC trả về. Nếu SYNC trả về job đang chạy/chờ tương ứng, INVOIC hiển thị job hiện có, không tạo job thứ hai.
  9. Khi SYNC thông báo dữ liệu đã được ghi nhận, INVOIC làm mới dữ liệu tương ứng đang hiển thị; không duy trì bản sao độc lập của dữ liệu nguồn và không tự suy luận kết quả đồng bộ.
  10. Nếu job chuyển sang Chờ phiên, hệ thống hướng dẫn người dùng đăng nhập lại CQT qua TAXACC và thực hiện lại thao tác theo trạng thái job.
  11. Đồng bộ thủ công không làm thay đổi `last_sync_date`. Nếu SYNC trả `QUOTA_EXCEEDED`, áp dụng cho phạm vi Danh sách (hóa đơn mới); hệ thống thông báo và giữ phần dữ liệu đã tải.
- **Đầu ra:** Mã job và trạng thái/tiến độ/kết quả do SYNC trả về; hoặc thông báo lý do từ chối. Dữ liệu danh sách được làm mới sau khi SYNC ghi nhận dữ liệu.

---

## 3. Yêu cầu Phi chức năng

| Mã NFR | Nhóm | Yêu cầu | FR áp dụng |
|:---:|---|---|---|
| NFR-01 | Hiệu năng | Tra cứu/lọc và hiển thị danh sách phải đáp ứng thao tác trên tập dữ liệu hóa đơn lớn; thao tác tải/in hàng loạt hỗ trợ tối đa 100 hóa đơn/lần. | FR-001, FR-004, FR-009 |
| NFR-02 | Độ tin cậy | Không làm mất hoặc ghi đè dữ liệu do INVOIC quản lý (ngày kê khai, nhãn, ghi chú, tệp đính kèm, PDF NCC, `hide_status`) khi SYNC cập nhật dữ liệu nguồn. Kết quả thao tác hàng loạt phải thể hiện được trạng thái từng hóa đơn. | FR-004 đến FR-011 |
| NFR-03 | Nhất quán | Chiều/loại hóa đơn sử dụng theo `type` do SYNC cung cấp; ngày kê khai và dữ liệu phục vụ bảng kê/tờ khai phải nhất quán với REPORT theo quy tắc đã thống nhất. | FR-001, FR-006 |
| NFR-04 | Bảo mật | Phân quyền truy cập theo tài khoản thuế; tệp đính kèm được lưu trữ mã hóa, chặn tệp thực thi/mã lệnh; chỉ người có quyền mới được xem/tải dữ liệu và tệp. | FR-001 đến FR-013 |
| NFR-05 | Khả năng sử dụng | Tên chức năng và thao tác chính nhất quán; thông báo lỗi/cảnh báo phải nêu rõ trạng thái hoặc nguyên nhân do module tích hợp trả về và hướng xử lý phù hợp. | FR-001 đến FR-013 |
| NFR-06 | Tương thích | Hỗ trợ trình duyệt Chrome và Firefox; chức năng in sử dụng khả năng in của trình duyệt. | FR-001 đến FR-013 |
