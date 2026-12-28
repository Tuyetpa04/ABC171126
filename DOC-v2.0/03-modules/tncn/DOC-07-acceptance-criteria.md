# DOC-07 — Tiêu chí Nghiệm thu Phân hệ Chứng từ Khấu trừ Thuế TNCN (TNCN)

| **Phiên bản** | **Ngày** | **Tác giả** | **Trạng thái** |
| ------------- | -------- | ----------- | -------------- |
| 0.1 | 2026-12-28 | BA | Draft |

> **Tiêu chuẩn:** Gherkin BDD (Given / When / Then)  
> **Phân hệ:** `TNCN` — Quản lý Chứng từ Khấu trừ Thuế Thu nhập Cá nhân Điện tử  
> **Căn cứ:** `BRD-TNCN.md`; `FS-TNCN.md`; `DOC-04-business-rules.md`; `DOC-06-srs.md`.  
> **Căn cứ pháp lý:** Nghị định 254/2026/NĐ-CP; Thông tư 91/2026/TT-BTC; Quyết định 1233/QĐ-CT ngày 27/08/2026.

---

## 1. Danh mục Tiêu chí Chấp nhận (Acceptance Criteria Register)

| AC ID | FR ID | Tên kịch bản nghiệm thu | Mức ưu tiên |
|:---:|:---:|---|:---:|
| **TNCN-AC-001** | TNCN-FR-001 | Tra cứu, lọc và phân trang danh sách chứng từ TNCN | Must |
| **TNCN-AC-002** | TNCN-FR-002 | Xem chi tiết và bản thể hiện theo thứ tự ưu tiên | Must |
| **TNCN-AC-003** | TNCN-FR-003 | Xem XML gốc và xử lý trường hợp thiếu XML | Must |
| **TNCN-AC-004** | TNCN-FR-004 | Tải XML/PDF đơn lẻ và hàng loạt | Must |
| **TNCN-AC-005** | TNCN-FR-005 | In một hoặc nhiều chứng từ TNCN | Must |
| **TNCN-AC-006** | TNCN-FR-006 | Quản lý PDF đơn vị và tệp đính kèm chứng từ | Could |
| **TNCN-AC-007** | TNCN-FR-007 | Tạo, cập nhật và xóa ghi chú nội bộ | Could |
| **TNCN-AC-008** | TNCN-FR-008 | Yêu cầu đồng bộ chứng từ TNCN ngay | Must |

---

## 2. Kịch bản Gherkin Chi tiết

### TNCN-AC-001: Tra cứu, lọc và phân trang danh sách chứng từ TNCN (TNCN-FR-001)

```gherkin
Feature: Tra cứu và lọc danh sách chứng từ TNCN
  As a Kế toán viên (ACT-001)
  I want to tra cứu chứng từ theo tài khoản CQT và các điều kiện
  So that tôi xác định được chứng từ cần kiểm tra hoặc xử lý

  Scenario: Tra cứu theo MST/CCCD
    Given người dùng có quyền truy cập tài khoản CQT "0101234567"
    And Kho chứng từ có các chứng từ của người nộp thuế với MST hoặc CCCD khác nhau
    When người dùng nhập MST/CCCD "0123456789" và nhấn "Tìm kiếm"
    Then hệ thống chỉ trả về chứng từ có trường MST hoặc CCCD chứa giá trị "0123456789"
    And hệ thống loại bỏ khoảng trắng ở đầu và cuối giá trị trước khi tìm kiếm

  Scenario: Kết hợp nhiều điều kiện lọc
    Given danh sách có chứng từ thuộc các tài khoản, trạng thái và ngày lập khác nhau
    When người dùng chọn tài khoản CQT "0101234567"
    And chọn trạng thái chứng từ "Mới"
    And nhập khoảng ngày lập từ "01/09/2026" đến "30/09/2026"
    And nhấn "Tìm kiếm"
    Then mọi chứng từ trả về đồng thời thỏa mãn các điều kiện đã chọn

  Scenario: Từ ngày lớn hơn Đến ngày
    Given người dùng đang ở màn hình danh sách chứng từ TNCN
    When người dùng nhập Từ ngày "30/09/2026" và Đến ngày "01/09/2026"
    And nhấn "Tìm kiếm"
    Then hệ thống thông báo khoảng thời gian không hợp lệ
    And không thực hiện truy vấn theo điều kiện không hợp lệ

  Scenario: Phân biệt trạng thái chứng từ và trạng thái tài sản
    Given chứng từ có trạng thái pháp lý "Mới"
    And XML của chứng từ chưa có trong Kho chứng từ
    When hệ thống hiển thị danh sách
    Then trạng thái chứng từ vẫn hiển thị là "Mới"
    And trạng thái XML được thể hiện riêng là chưa có
    And hệ thống không chuyển trạng thái pháp lý thành trạng thái đồng bộ

  Scenario: Tính tổng các chỉ tiêu tiền theo bộ lọc hiện tại
    Given bộ lọc hiện tại trả về các chứng từ có chỉ tiêu thu nhập chịu thuế, thu nhập tính thuế và thuế đã khấu trừ
    When người dùng yêu cầu xem tổng tiền
    Then hệ thống tính tổng từng chỉ tiêu trên tập chứng từ thuộc bộ lọc hiện tại
    And chỉ hiển thị tổng của tập dữ liệu hiện tại

  Scenario: Tìm kiếm mới làm mất lựa chọn và tổng cũ
    Given người dùng đã chọn một số dòng và đã xem tổng tiền của kết quả trước
    When người dùng thay đổi điều kiện và nhấn "Tìm kiếm"
    Then hệ thống xóa lựa chọn dòng cũ
    And hệ thống không giữ lại tổng tiền của kết quả tìm kiếm trước

  Scenario: Chỉ truy cập chứng từ thuộc phạm vi được phân quyền
    Given người dùng chỉ được phân quyền với tài khoản CQT "0101234567"
    And Kho chứng từ có dữ liệu của tài khoản CQT "0109999999"
    When người dùng tìm kiếm hoặc truy cập dữ liệu thuộc tài khoản "0109999999"
    Then hệ thống từ chối truy cập dữ liệu ngoài phạm vi được phân quyền
```

### TNCN-AC-002: Xem chi tiết và bản thể hiện theo thứ tự ưu tiên (TNCN-FR-002)

```gherkin
Feature: Xem chi tiết chứng từ TNCN
  As a Kế toán viên (ACT-001)
  I want to xem thông tin và bản thể hiện chứng từ
  So that tôi kiểm tra và đối chiếu nội dung chứng từ

  Scenario: Mở chi tiết khi dữ liệu đã sẵn sàng
    Given chứng từ "00000125" đã có dữ liệu chi tiết trong Kho chứng từ
    When người dùng chọn chứng từ và nhấn "Xem"
    Then hệ thống mở màn hình chi tiết chứng từ
    And hiển thị thông tin đơn vị trả thu nhập, người nộp thuế, thu nhập và thuế TNCN

  Scenario: Ưu tiên PDF đơn vị
    Given chứng từ "00000125" có PDF đơn vị được đánh dấu "has_pdf_don_vi"
    And chứng từ có PDF khác trong Kho chứng từ
    When người dùng mở chi tiết
    Then hệ thống hiển thị PDF đơn vị
    And không xóa hoặc ghi đè PDF gốc của CQT

  Scenario: Sử dụng PDF khác khi không có PDF đơn vị
    Given chứng từ "00000125" không có PDF đơn vị
    And chứng từ có PDF khác trong Kho chứng từ
    When người dùng mở chi tiết
    Then hệ thống hiển thị PDF khác

  Scenario: Sử dụng HTML khi không có PDF phù hợp
    Given chứng từ "00000125" không có PDF đơn vị và không có PDF khác phù hợp
    And dữ liệu cần thiết để dựng bản thể hiện HTML đã sẵn sàng
    When người dùng mở chi tiết
    Then hệ thống hiển thị bản thể hiện HTML
    And không tự tạo tệp PDF

  Scenario: Thiếu dữ liệu chi tiết
    Given chứng từ "00000125" chưa có dữ liệu chi tiết cần thiết
    When người dùng yêu cầu xem chi tiết
    Then TNCN gửi yêu cầu bổ sung dữ liệu sang SYNC
    And TNCN chỉ hiển thị đầy đủ chi tiết sau khi dữ liệu được bổ sung và sẵn sàng trong Kho chứng từ
    And SYNC chịu trách nhiệm thực hiện đồng bộ và quản lý job
```

### TNCN-AC-003: Xem XML gốc và xử lý trường hợp thiếu XML (TNCN-FR-003)

```gherkin
Feature: Xem XML chứng từ TNCN
  As a Kế toán viên (ACT-001)
  I want to xem XML gốc của chứng từ
  So that tôi kiểm tra được dữ liệu XML nguồn

  Scenario: Xem XML đã có
    Given chứng từ "00000125" có tệp XML gốc trong Kho chứng từ
    When người dùng chọn "Xem XML"
    Then hệ thống mở tab trình duyệt mới và hiển thị nội dung XML
    And XML được hiển thị ở chế độ chỉ đọc
    And thao tác xem không tự động tải tệp về thiết bị

  Scenario: Thiếu XML và SYNC bổ sung thành công
    Given chứng từ "00000125" chưa có XML trong Kho chứng từ
    When người dùng chọn "Xem XML"
    Then TNCN gửi yêu cầu bổ sung XML sang SYNC
    And chỉ hiển thị XML sau khi SYNC hoàn tất và XML đã sẵn sàng trong Kho chứng từ

  Scenario: SYNC xử lý thất bại hoặc timeout
    Given chứng từ "00000125" chưa có XML
    And SYNC trả kết quả thất bại hoặc timeout
    When TNCN nhận kết quả xử lý
    Then hệ thống thông báo trạng thái hoặc lỗi tương ứng
    And không tạo XML thay thế
    And không hiển thị yêu cầu như đã hoàn tất thành công
```

### TNCN-AC-004: Tải XML/PDF đơn lẻ và hàng loạt (TNCN-FR-004)

```gherkin
Feature: Tải XML hoặc PDF chứng từ TNCN
  As a Kế toán viên (ACT-001)
  I want to tải XML hoặc PDF của một hoặc nhiều chứng từ
  So that tôi lưu trữ tệp phục vụ đối soát và quyết toán

  Scenario: Tải XML đơn lẻ khi XML đã có
    Given chứng từ "00000125" có XML trong Kho chứng từ
    When người dùng chọn "Tải XML"
    Then hệ thống tải đúng tệp XML của chứng từ đã chọn

  Scenario: Tải PDF đơn lẻ khi PDF đã có
    Given chứng từ "00000125" có PDF sẵn sàng trong Kho chứng từ
    When người dùng chọn "Tải PDF"
    Then hệ thống tải đúng tệp PDF của chứng từ đã chọn

  Scenario: Tải hàng loạt 50 chứng từ có đủ XML
    Given người dùng đã chọn 50 chứng từ đều có XML sẵn sàng
    When người dùng chọn "Tải nhiều XML"
    Then hệ thống tạo một tệp ZIP
    And ZIP chứa đúng 50 tệp XML tương ứng với các chứng từ đã chọn

  Scenario: Tải hàng loạt có chứng từ thiếu XML
    Given người dùng đã chọn 3 chứng từ để tải XML
    And chứng từ "00000125" đã có XML
    And chứng từ "00000126" thiếu XML nhưng SYNC bổ sung thành công
    And chứng từ "00000127" không có XML sau xử lý
    When người dùng chọn "Tải nhiều XML"
    Then ZIP chỉ chứa XML của chứng từ "00000125" và "00000126"
    And tệp "DanhSachChungTuChuaTaiDuoc.txt" liệt kê chứng từ "00000127" cùng lý do không tải được

  Scenario: Tải hàng loạt PDF theo điều kiện dữ liệu sẵn sàng
    Given người dùng đã chọn các chứng từ để tải PDF
    And hệ thống xác định điều kiện sẵn sàng theo trạng thái chi tiết và metadata PDF
    When người dùng xác nhận tải
    Then hệ thống chỉ đóng gói các PDF đủ điều kiện
    And các dòng không tải được được ghi nhận trong tệp kết quả nếu có tệp tải thành công

  Scenario: Vượt giới hạn 100 chứng từ
    Given người dùng chọn 101 chứng từ
    When người dùng yêu cầu tải hàng loạt
    Then hệ thống từ chối yêu cầu
    And thông báo chỉ được tải tối đa 100 chứng từ mỗi lần

  Scenario: Không có chứng từ tải được
    Given tất cả chứng từ được chọn đều không có tệp tải được sau xử lý
    When hệ thống hoàn tất xử lý
    Then hệ thống không tạo ZIP rỗng
    And thông báo không có dữ liệu tải xuống
```

### TNCN-AC-005: In một hoặc nhiều chứng từ TNCN (TNCN-FR-005)

```gherkin
Feature: In bản thể hiện chứng từ TNCN
  As a Kế toán viên (ACT-001)
  I want to mở bản thể hiện của một hoặc nhiều chứng từ để in
  So that tôi có bản in phục vụ lưu trữ và đối chiếu

  Scenario: In một chứng từ đã có đủ dữ liệu
    Given chứng từ "00000125" có dữ liệu chi tiết và bản thể hiện sẵn sàng
    When người dùng chọn chứng từ và nhấn "In"
    Then hệ thống mở bản thể hiện trong tab hoặc cửa sổ mới
    And người dùng có thể sử dụng chức năng in của trình duyệt

  Scenario: In nhiều chứng từ có dữ liệu sẵn sàng
    Given người dùng chọn 3 chứng từ đều có dữ liệu chi tiết và bản thể hiện
    When người dùng chọn "In nhiều"
    Then hệ thống tổng hợp bản thể hiện của cả 3 chứng từ
    And mỗi chứng từ bắt đầu trên trang mới
    And người dùng có thể in bằng chức năng của trình duyệt

  Scenario: In nhiều và bỏ qua chứng từ không đủ điều kiện
    Given người dùng chọn 3 chứng từ để in
    And hai chứng từ có bản thể hiện sẵn sàng
    And một chứng từ thiếu dữ liệu và SYNC trả kết quả bổ sung thất bại
    When người dùng yêu cầu in
    Then hệ thống chỉ mở bản thể hiện của hai chứng từ đủ điều kiện
    And thông báo chứng từ bị bỏ qua cùng trạng thái/lý do nhận được

  Scenario: Vượt giới hạn 100 chứng từ
    Given người dùng chọn 101 chứng từ
    When người dùng chọn "In nhiều"
    Then hệ thống từ chối yêu cầu
    And thông báo chỉ được in tối đa 100 chứng từ mỗi lần
```

### TNCN-AC-006: Quản lý PDF đơn vị và tệp đính kèm chứng từ (TNCN-FR-006)

```gherkin
Feature: Quản lý PDF đơn vị và tệp đính kèm chứng từ
  As a Kế toán viên (ACT-001)
  I want to tải lên và quản lý tệp liên quan đến chứng từ
  So that bản thể hiện và hồ sơ nội bộ được lưu cùng chứng từ

  Scenario: Tải lên PDF đơn vị hợp lệ
    Given chứng từ "00000125" chưa có PDF đơn vị
    And tệp "BanTheHien.pdf" có định dạng PDF và dung lượng 3 MB
    When người dùng tải tệp lên chứng từ
    Then hệ thống lưu PDF đơn vị và đánh dấu nguồn PDF đơn vị
    And PDF đơn vị được ưu tiên khi xem bản thể hiện
    And PDF gốc của CQT không bị xóa hoặc ghi đè

  Scenario: Từ chối PDF đơn vị vượt dung lượng
    Given người dùng chọn tệp PDF đơn vị có dung lượng 6 MB
    When người dùng tải tệp lên
    Then hệ thống từ chối tệp
    And thông báo dung lượng tối đa là 5 MB mỗi tệp

  Scenario: Tải lên tệp đính kèm hợp lệ
    Given chứng từ "00000125" có ít hơn 10 tệp đính kèm
    And tệp "BienBanDoiChieu.pdf" thuộc định dạng được hỗ trợ và có dung lượng 3 MB
    When người dùng tải tệp lên chứng từ
    Then hệ thống lưu tệp và liên kết với đúng chứng từ
    And danh sách tệp đính kèm hiển thị tệp vừa tải lên

  Scenario: Từ chối định dạng không được hỗ trợ
    Given người dùng chọn tệp "script.exe"
    When người dùng tải tệp lên chứng từ
    Then hệ thống từ chối tệp
    And không lưu tệp vào hồ sơ chứng từ

  Scenario: Từ chối khi vượt số lượng tệp đính kèm
    Given chứng từ đã có 10 tệp đính kèm
    When người dùng tải thêm một tệp
    Then hệ thống từ chối thao tác
    And thông báo giới hạn tối đa 10 tệp trên một chứng từ

  Scenario: Sửa mô tả và xóa tệp đính kèm
    Given chứng từ có tệp đính kèm "BienBanDoiChieu.pdf"
    When người dùng cập nhật mô tả của tệp và lưu
    Then hệ thống hiển thị mô tả mới
    When người dùng chọn xóa tệp và xác nhận
    Then hệ thống gỡ tệp khỏi danh sách đính kèm của chứng từ
```

### TNCN-AC-007: Tạo, cập nhật và xóa ghi chú nội bộ (TNCN-FR-007)

```gherkin
Feature: Quản lý ghi chú nội bộ chứng từ TNCN
  As a Kế toán viên (ACT-001)
  I want to tạo, chỉnh sửa và xóa ghi chú của chứng từ
  So that tôi lưu thông tin xử lý nội bộ gắn với chứng từ

  Scenario: Tạo ghi chú mới
    Given chứng từ "00000125" chưa có ghi chú
    When người dùng nhập "Chờ đối chiếu hồ sơ" và lưu
    Then ghi chú được lưu đúng nội dung "Chờ đối chiếu hồ sơ"
    And chứng từ chỉ có một ghi chú nội bộ

  Scenario: Chỉnh sửa ghi chú hiện có
    Given chứng từ "00000125" có ghi chú "Chờ đối chiếu"
    When người dùng đổi nội dung thành "Đã hoàn tất đối chiếu" và lưu
    Then nội dung ghi chú được cập nhật thành "Đã hoàn tất đối chiếu"
    And không tạo thêm ghi chú thứ hai

  Scenario: Xóa ghi chú bằng nội dung trống
    Given chứng từ "00000125" có ghi chú "Đã hoàn tất đối chiếu"
    When người dùng xóa trắng nội dung và lưu
    Then ghi chú được gỡ khỏi chứng từ

  Scenario: Từ chối ghi chú vượt 500 ký tự
    Given người dùng nhập ghi chú có 501 ký tự
    When người dùng lưu ghi chú cho chứng từ "00000125"
    Then hệ thống thông báo nội dung vượt quá 500 ký tự
    And không lưu nội dung không hợp lệ

  Scenario: Hủy thay đổi ghi chú
    Given chứng từ "00000125" có ghi chú "Chờ đối chiếu"
    When người dùng sửa nội dung nhưng hủy trước khi lưu
    Then nội dung ghi chú đã lưu vẫn là "Chờ đối chiếu"
```

---



### TNCN-AC-008: Yêu cầu đồng bộ chứng từ TNCN ngay (TNCN-FR-008)

```gherkin
Feature: Yêu cầu đồng bộ chứng từ TNCN ngay
  As a Kế toán viên (ACT-001)
  I want to gửi yêu cầu đồng bộ chứng từ theo tài khoản CQT và khoảng ngày
  So that dữ liệu chứng từ được SYNC tiếp nhận để đồng bộ

  Scenario: Gửi yêu cầu đồng bộ với dữ liệu hợp lệ
    Given người dùng có quyền thao tác trên tài khoản CQT "0101234567"
    And tài khoản có token/kết nối đáp ứng điều kiện và cấu hình đồng bộ đang bật
    When người dùng chọn tài khoản "0101234567"
    And nhập Từ ngày "01/09/2026" và Đến ngày "15/09/2026"
    And xác nhận Đồng bộ ngay
    Then TNCN kiểm tra dữ liệu và điều kiện đồng bộ hợp lệ
    And TNCN gửi yêu cầu sang SYNC với đúng tài khoản và khoảng ngày
    And TNCN hiển thị trạng thái tiếp nhận theo phản hồi của SYNC

  Scenario: Từ ngày lớn hơn Đến ngày
    Given người dùng đang tạo yêu cầu đồng bộ ngay
    When người dùng nhập Từ ngày "15/09/2026" và Đến ngày "01/09/2026"
    And xác nhận yêu cầu
    Then TNCN thông báo khoảng ngày không hợp lệ
    And TNCN không gửi yêu cầu sang SYNC

  Scenario: Đến ngày nằm trong tương lai
    Given người dùng đang tạo yêu cầu đồng bộ ngay
    When người dùng nhập Đến ngày là ngày sau ngày hiện tại
    And xác nhận yêu cầu
    Then TNCN thông báo ngày đồng bộ không hợp lệ
    And TNCN không gửi yêu cầu sang SYNC

  Scenario: Khoảng ngày vượt quá 31 ngày
    Given người dùng đang tạo yêu cầu đồng bộ ngay
    When người dùng nhập khoảng ngày dài hơn 31 ngày
    And xác nhận yêu cầu
    Then TNCN thông báo khoảng ngày vượt giới hạn
    And TNCN không gửi yêu cầu sang SYNC

  Scenario: Tài khoản không thuộc phạm vi được phân quyền
    Given người dùng không có quyền thao tác trên tài khoản CQT "0109999999"
    When người dùng chọn tài khoản "0109999999" để đồng bộ
    Then TNCN từ chối thao tác
    And TNCN không gửi yêu cầu sang SYNC

  Scenario: Token hoặc kết nối không đáp ứng điều kiện
    Given tài khoản CQT được chọn không có token/kết nối đáp ứng điều kiện đồng bộ
    When người dùng xác nhận yêu cầu đồng bộ
    Then TNCN thông báo điều kiện tài khoản không đáp ứng
    And TNCN không gửi yêu cầu sang SYNC

  Scenario: Cấu hình đồng bộ chưa bật
    Given tài khoản CQT được chọn có cấu hình `account.sync_chung_tu.sync = false`
    When người dùng xác nhận yêu cầu đồng bộ
    Then TNCN thông báo cấu hình đồng bộ chưa được bật
    And TNCN không gửi yêu cầu sang SYNC

  Scenario: SYNC không tiếp nhận yêu cầu
    Given dữ liệu đầu vào và điều kiện đồng bộ đều hợp lệ
    And SYNC trả về lỗi hoặc không tiếp nhận yêu cầu
    When TNCN nhận phản hồi
    Then TNCN hiển thị trạng thái/lỗi theo phản hồi của SYNC
    And TNCN không thông báo yêu cầu đã được tiếp nhận thành công

  Scenario: Phân định trách nhiệm xử lý đồng bộ
    Given TNCN đã gửi yêu cầu đồng bộ hợp lệ sang SYNC
    When SYNC tiếp nhận yêu cầu
    Then SYNC chịu trách nhiệm tạo và thực hiện job đồng bộ
    And SYNC quản lý lịch sử đồng bộ
    And TNCN không tự tạo job hoặc quản lý lịch sử đồng bộ
```

## 3. Ma trận truy vết AC – FR – BR

| AC | FR | BR liên quan |
|---|---|---|
| TNCN-AC-001 | TNCN-FR-001 | TNCN-BR-001, 002, 003, 004 |
| TNCN-AC-002 | TNCN-FR-002 | TNCN-BR-005, 007, 008 |
| TNCN-AC-003 | TNCN-FR-003 | TNCN-BR-001, 007 |
| TNCN-AC-004 | TNCN-FR-004 | TNCN-BR-001, 006, 007, 008 |
| TNCN-AC-005 | TNCN-FR-005 | TNCN-BR-005, 006, 007 |
| TNCN-AC-006 | TNCN-FR-006 | TNCN-BR-008 |
| TNCN-AC-007 | TNCN-FR-007 | TNCN-BR-010 |
| TNCN-AC-008 | TNCN-FR-008 | TNCN-BR-001, 009 |

