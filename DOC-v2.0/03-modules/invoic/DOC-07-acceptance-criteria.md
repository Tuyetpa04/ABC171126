# DOC-07 — Tiêu chí Nghiệm thu Phân hệ Quản lý Hóa đơn (INVOIC)

| **Phiên bản** | **Ngày**   | **Tác giả** | **Trạng thái** |
| ------------- | ---------- | ----------- | -------------- |
| 0.1           | 2026-12-22 | BA          | Draft          |

> **Tiêu chuẩn:** Gherkin BDD (Given / When / Then)  
> **Phân hệ:** `INVOIC` — Quản lý Hóa đơn Mua vào / Bán ra

---

## 1. Danh mục Tiêu chí Chấp nhận

| AC ID | FR ID | Tên kịch bản nghiệm thu | Mức ưu tiên |
|:---:|:---:|---|:---:|
| **INVOIC-AC-001** | INVOIC-FR-001 | Tra cứu và lọc danh sách theo loại hóa đơn, khoảng ngày và các điều kiện kết hợp | Must |
| **INVOIC-AC-002** | INVOIC-FR-002 | Xem chi tiết và bản thể hiện hóa đơn theo nguồn dữ liệu ưu tiên | Must |
| **INVOIC-AC-003** | INVOIC-FR-003 | Xem XML gốc và xử lý trường hợp không có XML | Must |
| **INVOIC-AC-004** | INVOIC-FR-004 | Tải XML/PDF đơn lẻ và hàng loạt | Must |
| **INVOIC-AC-005** | INVOIC-FR-005 | Gán và gỡ nhãn cho một hoặc nhiều hóa đơn | Should |
| **INVOIC-AC-006** | INVOIC-FR-006 | Gán ngày kê khai theo Ngày lập/Ngày cấp mã và hủy kê khai | Must |
| **INVOIC-AC-007** | INVOIC-FR-007 | Quản lý tệp đính kèm và PDF nhà cung cấp | Could |
| **INVOIC-AC-008** | INVOIC-FR-008 | Tạo, sửa và xóa ghi chú nội bộ | Could |
| **INVOIC-AC-009** | INVOIC-FR-009 | In một hoặc nhiều hóa đơn | Must |
| **INVOIC-AC-010** | INVOIC-FR-010 | Tạo, đổi tên và xóa nhãn trong danh mục | Should |
| **INVOIC-AC-011** | INVOIC-FR-011 | Ẩn và hiện lại cảnh báo kiểm tra hóa đơn | Should |
| **INVOIC-AC-012** | INVOIC-FR-012 | Xem thông báo 04/SS và hóa đơn liên quan | Should |
| **INVOIC-AC-013** | INVOIC-FR-013 | Gửi yêu cầu đồng bộ hóa đơn ngay và theo dõi job | Must |

---

## 2. Kịch bản Gherkin Chi tiết

### INVOIC-AC-001: Tra cứu và lọc danh sách hóa đơn (INVOIC-FR-001)

```gherkin
Feature: Tra cứu và lọc danh sách hóa đơn
  As a Kế toán viên (ACT-001)
  I want to tìm hóa đơn theo tài khoản, loại hóa đơn và các điều kiện
  So that tôi xác định được hóa đơn cần kiểm tra hoặc xử lý

  Scenario: Lọc hóa đơn máy tính tiền mua vào trong tháng 03/2026
    Given Kế toán đang xem hóa đơn mua vào của tài khoản thuế 0101234567
    And dữ liệu có hóa đơn type = "purchase_sco" và type = "purchase"
    When Kế toán chọn loại hóa đơn Máy tính tiền
    And Kế toán nhập Ngày lập từ "01/03/2026" đến "31/03/2026"
    And Kế toán nhấn "Tìm kiếm"
    Then hệ thống chỉ trả về hóa đơn có type = "purchase_sco"
    And ngày tdlap của từng hóa đơn nằm trong khoảng từ "01/03/2026" đến "31/03/2026"

  Scenario: Kết hợp nhiều điều kiện lọc
    Given danh sách có hóa đơn của người bán MST "0312345678"
    And các hóa đơn có số "0001234" và "0001235"
    When Kế toán lọc MST người bán "0312345678"
    And nhập Số hóa đơn "0001234"
    And chọn trạng thái kê khai "Chưa kê khai"
    And nhấn "Tìm kiếm"
    Then mọi hóa đơn trả về đồng thời thỏa mãn cả ba điều kiện đã chọn

  Scenario: Từ ngày lớn hơn Đến ngày
    Given Kế toán đang ở màn hình lọc danh sách hóa đơn
    When Kế toán nhập Từ ngày "31/03/2026" và Đến ngày "01/03/2026"
    And nhấn "Tìm kiếm"
    Then hệ thống thông báo khoảng thời gian không hợp lệ
    And không thực hiện truy vấn

  Scenario: Số hóa đơn vượt quá 8 ký tự
    Given Kế toán đang ở màn hình lọc danh sách hóa đơn
    When Kế toán nhập Số hóa đơn "000123456"
    And nhấn "Tìm kiếm"
    Then hệ thống thông báo Số hóa đơn không được vượt quá 8 ký tự
    And không thực hiện truy vấn
```

### INVOIC-AC-002: Xem chi tiết và bản thể hiện hóa đơn (INVOIC-FR-002)

```gherkin
Feature: Xem chi tiết và bản thể hiện hóa đơn
  As a Kế toán viên (ACT-001)
  I want to xem nội dung và thông tin kiểm tra của hóa đơn
  So that tôi có thể đối chiếu thông tin hóa đơn

  Scenario: Mở chi tiết khi dữ liệu chi tiết đã có
    Given hóa đơn số "0001234" có detail_id và danh sách hàng hóa chi tiết
    And hóa đơn có PDF trong kho lưu trữ hệ thống
    When Kế toán chọn hóa đơn "0001234" và nhấn "Xem"
    Then hệ thống mở màn hình chi tiết hóa đơn
    And hiển thị bản PDF cùng thông tin người bán, người mua, thanh toán và kết quả kiểm tra

  Scenario: Thiếu dữ liệu chi tiết và SYNC bổ sung thành công
    Given hóa đơn số "0001235" chưa có detail_id hoặc danh sách hàng hóa chi tiết
    And điều kiện yêu cầu bổ sung theo BR-005 được đáp ứng
    When Kế toán yêu cầu xem hóa đơn "0001235"
    Then INVOIC gửi yêu cầu bổ sung dữ liệu tới SYNC
    And chỉ mở màn hình chi tiết sau khi SYNC báo bổ sung thành công

  Scenario: SYNC trả trạng thái Chờ phiên
    Given hóa đơn số "0001235" thiếu dữ liệu chi tiết
    And SYNC trả trạng thái job "Chờ phiên"
    When Kế toán yêu cầu xem hóa đơn
    Then hệ thống không mở màn hình chi tiết
    And hiển thị hướng dẫn đăng nhập lại tài khoản CQT qua TAXACC

  Scenario: Ưu tiên PDF nhà cung cấp mới nhất
    Given hóa đơn số "0001234" có PDF nhà cung cấp tải lên ngày "20/03/2026"
    And hóa đơn có PDF email và PDF trong kho lưu trữ hệ thống
    When Kế toán mở chi tiết hóa đơn
    Then hệ thống hiển thị PDF nhà cung cấp tải lên ngày "20/03/2026"

  Scenario: Không có PDF phù hợp
    Given hóa đơn số "0001236" không có PDF từ các nguồn được ưu tiên và không đủ điều kiện tra cứu PDF tự động
    When Kế toán mở chi tiết hóa đơn
    Then hệ thống hiển thị bản thể hiện HTML
    And không tự tạo tệp PDF

  Scenario: Nhập sai CAPTCHA khi tra cứu CQT
    Given Kế toán đang ở màn hình chi tiết hóa đơn và CAPTCHA đang hiển thị
    When Kế toán nhập mã CAPTCHA không chính xác và xác nhận tra cứu
    Then hệ thống thông báo mã xác thực không chính xác
    And làm mới CAPTCHA để Kế toán nhập lại
```

### INVOIC-AC-003: Xem XML gốc (INVOIC-FR-003)

```gherkin
Feature: Xem XML gốc
  As a Kế toán viên (ACT-001)
  I want to xem nội dung XML gốc của hóa đơn
  So that tôi kiểm tra được dữ liệu nguồn của hóa đơn

  Scenario: Xem XML đã có
    Given hóa đơn số "0001234" có tệp XML gốc
    When Kế toán chọn "Xem XML"
    Then hệ thống hiển thị toàn bộ cấu trúc XML ở chế độ chỉ đọc
    And không tải tệp XML về thiết bị

  Scenario: Thiếu XML và SYNC bổ sung thành công
    Given hóa đơn số "0001235" chưa có XML
    And hóa đơn đủ điều kiện yêu cầu bổ sung theo BR-005 và BR-006
    When Kế toán chọn "Xem XML"
    Then INVOIC gửi yêu cầu bổ sung phạm vi XML tới SYNC
    And chỉ hiển thị XML sau khi SYNC báo bổ sung thành công

  Scenario: Hóa đơn BTH không có XML riêng
    Given hóa đơn số "0001236" có "!nky" và hthdon = 2
    When Kế toán chọn "Xem XML"
    Then hệ thống thông báo hóa đơn BTH không có XML riêng
    And không gửi yêu cầu bổ sung tới SYNC

  Scenario: SYNC thông báo không có tệp
    Given hóa đơn số "0001235" chưa có XML
    And SYNC trả kết quả "Không có tệp"
    When hệ thống nhận kết quả bổ sung
    Then hệ thống thông báo không có XML
    And không tự động gửi yêu cầu thử lại
```

### INVOIC-AC-004: Tải hóa đơn đơn lẻ và hàng loạt (INVOIC-FR-004)

```gherkin
Feature: Tải hóa đơn XML hoặc PDF
  As a Kế toán viên (ACT-001)
  I want to tải một hoặc nhiều hóa đơn
  So that tôi lưu trữ được tệp hóa đơn phục vụ nghiệp vụ

  Scenario: Tải hàng loạt 50 hóa đơn PDF thành công
    Given Kế toán đã chọn 50 hóa đơn có dữ liệu PDF
    When Kế toán chọn "Tải nhiều PDF" và xác nhận tải
    Then hệ thống tạo một tệp ZIP
    And ZIP chứa đúng 50 tệp PDF tương ứng với 50 hóa đơn đã chọn
    And tên từng tệp theo cấu trúc MST_bán_MST_mua_Ký_hiệu_Số_HĐ

  Scenario: Tải XML hàng loạt có hóa đơn thiếu dữ liệu
    Given Kế toán đã chọn 3 hóa đơn để tải XML
    And hóa đơn "0001234" đã có XML
    And hóa đơn "0001235" thiếu XML nhưng SYNC bổ sung thành công
    And hóa đơn "0001236" không có tệp XML sau xử lý
    When Kế toán chọn "Tải nhiều XML" và xác nhận tải
    Then ZIP chứa XML của hóa đơn "0001234" và "0001235"
    And file "DanhSachHoaDonChuaTaiDuoc.txt" liệt kê hóa đơn "0001236" cùng lý do
    And INVOIC không tự suy luận trạng thái từng dòng ngoài kết quả SYNC

  Scenario: Bỏ qua XML của hóa đơn BTH
    Given Kế toán đã chọn hóa đơn "0001237" có "!nky" và hthdon = 2 để tải XML
    When Kế toán xác nhận tải
    Then hệ thống không gửi yêu cầu XML của hóa đơn "0001237" tới SYNC
    And ghi hóa đơn vào "DanhSachHoaDonChuaTaiDuoc.txt"

  Scenario: Vượt giới hạn số hóa đơn
    Given Kế toán chọn 101 hóa đơn
    When Kế toán yêu cầu tải hàng loạt
    Then hệ thống từ chối yêu cầu
    And thông báo chỉ được tải tối đa 100 hóa đơn mỗi lần

  Scenario: Không có hóa đơn tải được
    Given tất cả hóa đơn đã chọn đều không có tệp tải được
    When hệ thống hoàn tất xử lý tải
    Then hệ thống không tạo ZIP rỗng
    And thông báo không có dữ liệu tải xuống
```

### INVOIC-AC-005: Gán nhãn hóa đơn (INVOIC-FR-005)

```gherkin
Feature: Gán và gỡ nhãn hóa đơn
  As a Kế toán viên (ACT-001)
  I want to gán hoặc gỡ nhãn cho hóa đơn
  So that tôi phân loại hóa đơn phục vụ quản lý nội bộ

  Scenario: Gán một nhãn cho 10 hóa đơn
    Given nhãn "Chi phí Dự án Alpha" đã tồn tại trong tài khoản thuế
    And Kế toán đã chọn 10 hóa đơn
    When Kế toán chọn nhãn "Chi phí Dự án Alpha" và lưu
    Then cả 10 hóa đơn đều được gán nhãn "Chi phí Dự án Alpha"
    And nhãn được hiển thị trên danh sách của cả 10 hóa đơn

  Scenario: Gán hàng loạt không làm mất nhãn riêng đang có
    Given hóa đơn "0001234" đang có nhãn "Nội địa"
    And hóa đơn "0001235" đang có nhãn "Dự án Beta"
    And Kế toán chọn cả hai hóa đơn để gán nhãn "Chi phí Dự án Alpha"
    When Kế toán lưu thao tác gán nhãn
    Then hóa đơn "0001234" có cả nhãn "Nội địa" và "Chi phí Dự án Alpha"
    And hóa đơn "0001235" có cả nhãn "Dự án Beta" và "Chi phí Dự án Alpha"

  Scenario: Gỡ nhãn đã gán
    Given hóa đơn "0001234" đang được gán nhãn "Chi phí Dự án Alpha"
    When Kế toán bỏ chọn nhãn này và lưu
    Then liên kết nhãn "Chi phí Dự án Alpha" với hóa đơn "0001234" bị gỡ
```

### INVOIC-AC-006: Gán / Hủy ngày kê khai (INVOIC-FR-006)

```gherkin
Feature: Gán và hủy ngày kê khai hóa đơn
  As a Kế toán viên (ACT-001)
  I want to gán hoặc hủy ngày kê khai cho hóa đơn
  So that tôi xác định được hóa đơn thuộc phạm vi kê khai phù hợp

  Scenario: Gán ngày kê khai theo Ngày lập
    Given hóa đơn số "0001234" có ngày lập tdlap = "15/03/2026"
    And trường nkekhai đang rỗng
    When Kế toán chọn hóa đơn và gán kê khai theo tiêu chí "Ngày lập"
    Then trường nkekhai của hóa đơn được cập nhật thành "15/03/2026"
    And trạng thái kê khai hiển thị "Đã kê khai"

  Scenario: Gán ngày kê khai theo Ngày cấp mã
    Given hóa đơn số "0001235" có ngày cấp mã "20/03/2026"
    And hóa đơn có mã CQT
    When Kế toán chọn hóa đơn và gán kê khai theo tiêu chí "Ngày cấp mã"
    Then trường nkekhai của hóa đơn được cập nhật thành "20/03/2026"

  Scenario: Không áp dụng Ngày cấp mã cho hóa đơn không có mã CQT
    Given hóa đơn số "0001236" không có mã CQT
    When Kế toán chọn gán kê khai theo tiêu chí "Ngày cấp mã"
    Then hệ thống bỏ qua hóa đơn "0001236"
    And thông báo kết quả hóa đơn không đủ điều kiện

  Scenario: Cảnh báo khi kê khai hóa đơn bị hủy hoặc bị thay thế
    Given hóa đơn số "0001237" có trạng thái "Bị hủy"
    When Kế toán gán ngày kê khai cho hóa đơn
    Then hệ thống hiển thị cảnh báo rủi ro loại trừ chi phí
    And chỉ cập nhật nkekhai sau khi Kế toán xác nhận

  Scenario: Hủy ngày kê khai
    Given hóa đơn số "0001234" có nkekhai = "15/03/2026"
    When Kế toán chọn "Hủy kê khai" và xác nhận
    Then trường nkekhai được đặt về null
    And trạng thái kê khai hiển thị "Chưa kê khai"
    And tờ khai 01/GTGT đã lưu không bị thay đổi
```

### INVOIC-AC-007: Quản lý tệp đính kèm chứng từ (INVOIC-FR-007)

```gherkin
Feature: Quản lý tệp đính kèm chứng từ
  As a Kế toán viên (ACT-001)
  I want to tải lên và quản lý tệp chứng từ của hóa đơn
  So that hồ sơ chứng từ được lưu cùng hóa đơn liên quan

  Scenario: Tải lên tệp PDF hợp lệ
    Given hóa đơn số "0001234" đang có tổng cộng 2 tệp đính kèm và PDF NCC
    And tệp "BienBanDoiChieu.pdf" có dung lượng 3 MB
    When Kế toán tải tệp lên hóa đơn "0001234"
    Then hệ thống lưu tệp và liên kết với hóa đơn "0001234"
    And danh sách tệp hiển thị tệp "BienBanDoiChieu.pdf"

  Scenario: Từ chối tệp vượt dung lượng
    Given hóa đơn số "0001234" có ít hơn 10 tệp
    And tệp "ChungTu.pdf" có dung lượng 6 MB
    When Kế toán tải tệp lên
    Then hệ thống từ chối tệp
    And thông báo dung lượng tối đa là 5 MB mỗi tệp

  Scenario: Từ chối định dạng không được hỗ trợ
    Given Kế toán chọn tệp "script.exe"
    When Kế toán tải tệp lên hóa đơn
    Then hệ thống từ chối tệp
    And không lưu tệp vào hồ sơ hóa đơn

  Scenario: Chặn khi vượt tổng số 10 tệp
    Given hóa đơn số "0001234" đã có tổng cộng 10 tệp tính cả PDF NCC
    When Kế toán tải thêm một tệp
    Then hệ thống từ chối thao tác
    And thông báo giới hạn tối đa 10 tệp trên một hóa đơn

  Scenario: Ưu tiên PDF NCC mới nhất và quay về bản trước khi xóa
    Given hóa đơn số "0001234" có PDF NCC "NCC_01.pdf" tải lên ngày "10/03/2026"
    And PDF NCC "NCC_02.pdf" được tải lên ngày "20/03/2026"
    When Kế toán xem bản thể hiện hóa đơn
    Then hệ thống ưu tiên hiển thị "NCC_02.pdf"
    When Kế toán xóa "NCC_02.pdf"
    Then hệ thống ưu tiên hiển thị lại "NCC_01.pdf"
```

### INVOIC-AC-008: Ghi chú nội bộ (INVOIC-FR-008)

```gherkin
Feature: Ghi chú nội bộ hóa đơn
  As a Kế toán viên (ACT-001)
  I want to tạo, chỉnh sửa và xóa ghi chú của hóa đơn
  So that tôi lưu lại thông tin xử lý nội bộ

  Scenario: Tạo ghi chú mới
    Given hóa đơn số "0001234" chưa có ghi chú
    When Kế toán nhập "Chờ bổ sung biên bản đối chiếu" và lưu
    Then ghi chú của hóa đơn được lưu đúng nội dung "Chờ bổ sung biên bản đối chiếu"

  Scenario: Chỉnh sửa ghi chú hiện có
    Given hóa đơn số "0001234" có ghi chú "Chờ bổ sung biên bản"
    When Kế toán đổi nội dung thành "Đã nhận biên bản ngày 20/03/2026" và lưu
    Then hóa đơn chỉ còn một ghi chú với nội dung mới

  Scenario: Xóa ghi chú bằng nội dung trống
    Given hóa đơn số "0001234" có ghi chú "Đã nhận biên bản"
    When Kế toán xóa trắng nội dung và lưu
    Then ghi chú được gỡ khỏi hóa đơn

  Scenario: Từ chối ghi chú vượt 500 ký tự
    Given Kế toán nhập ghi chú có 501 ký tự cho hóa đơn "0001234"
    When Kế toán lưu ghi chú
    Then hệ thống thông báo nội dung vượt quá 500 ký tự
    And không lưu nội dung không hợp lệ
```

### INVOIC-AC-009: In một hoặc nhiều hóa đơn (INVOIC-FR-009)

```gherkin
Feature: In bản thể hiện hóa đơn
  As a Kế toán viên (ACT-001)
  I want to mở bản thể hiện của một hoặc nhiều hóa đơn để in
  So that tôi có bản in phục vụ lưu trữ và đối chiếu

  Scenario: In một hóa đơn đã có đủ dữ liệu
    Given hóa đơn số "0001234" đã có dữ liệu chi tiết và bản thể hiện PDF
    When Kế toán chọn hóa đơn "0001234" và nhấn "In"
    Then hệ thống mở bản thể hiện hóa đơn trong tab hoặc cửa sổ mới
    And Kế toán có thể sử dụng chức năng in của trình duyệt

  Scenario: In nhiều hóa đơn và bỏ qua hóa đơn lỗi
    Given Kế toán chọn 3 hóa đơn để in
    And hóa đơn "0001234" và "0001235" có đủ dữ liệu
    And hóa đơn "0001236" có job bổ sung trả lỗi từ SYNC
    When Kế toán nhấn "In"
    Then hệ thống mở bản thể hiện của "0001234" và "0001235"
    And bỏ qua "0001236"
    And hiển thị kết quả tổng hợp kèm trạng thái/lý do do SYNC trả về

  Scenario: Vượt giới hạn số hóa đơn in
    Given Kế toán chọn 101 hóa đơn
    When Kế toán nhấn "In"
    Then hệ thống từ chối yêu cầu
    And thông báo chỉ được in tối đa 100 hóa đơn mỗi lần
```

### INVOIC-AC-010: Quản lý danh mục nhãn (INVOIC-FR-010)

```gherkin
Feature: Quản lý danh mục nhãn
  As a Kế toán viên (ACT-001)
  I want to tạo, đổi tên và xóa nhãn
  So that danh mục nhãn phản ánh cách phân loại hóa đơn của tài khoản

  Scenario: Tạo nhãn mới
    Given tài khoản thuế "0101234567" chưa có nhãn "Chi phí Dự án Alpha"
    When Kế toán tạo nhãn "Chi phí Dự án Alpha"
    Then nhãn được tạo trong danh mục của tài khoản "0101234567"
    And nhãn có màu mặc định

  Scenario: Từ chối tên nhãn trùng
    Given danh mục tài khoản "0101234567" đã có nhãn "Chi phí Dự án Alpha"
    When Kế toán tạo nhãn "Chi phí Dự án Alpha"
    Then hệ thống thông báo tên nhãn đã tồn tại
    And không tạo thêm nhãn trùng tên

  Scenario: Đổi tên nhãn đang được sử dụng
    Given nhãn "Chi phí Dự án Alpha" đang gắn với hóa đơn "0001234" và "0001235"
    When Kế toán đổi tên nhãn thành "Chi phí dự án A"
    Then tên nhãn trên danh mục được cập nhật thành "Chi phí dự án A"
    And cả hai hóa đơn hiển thị tên nhãn mới

  Scenario: Xóa nhãn đang được sử dụng và xác nhận
    Given nhãn "Chi phí dự án A" đang gắn với hóa đơn "0001234" và "0001235"
    When Kế toán chọn xóa nhãn
    Then hệ thống cảnh báo nhãn đang được sử dụng và yêu cầu xác nhận
    When Kế toán xác nhận xóa
    Then nhãn bị xóa khỏi danh mục
    And liên kết nhãn bị gỡ khỏi hai hóa đơn
    And dữ liệu gốc của hai hóa đơn không thay đổi
```

### INVOIC-AC-011: Ẩn / Hiện cảnh báo (INVOIC-FR-011)

```gherkin
Feature: Ẩn và hiện cảnh báo hóa đơn
  As a Kế toán viên (ACT-001)
  I want to ẩn cảnh báo đã xác minh và hiện lại khi cần
  So that tôi quản lý cách hiển thị cảnh báo mà không thay đổi kết quả đánh giá gốc

  Scenario: Ẩn cảnh báo của một hóa đơn từ màn hình chi tiết
    Given hóa đơn số "0001234" có kết quả RISK là "Cảnh báo"
    And hide_status = false
    When Kế toán chọn "Ẩn cảnh báo" tại màn hình chi tiết
    Then hide_status được đặt thành true
    And kết quả kiểm tra hiển thị chuyển thành "Hợp lệ"
    And tthai, ttxly và dữ liệu vi phạm không thay đổi

  Scenario: Ẩn cảnh báo hàng loạt
    Given Kế toán chọn 10 hóa đơn có kết quả "Cảnh báo" và chưa bị ẩn
    When Kế toán chọn "Ẩn cảnh báo"
    Then hệ thống hiển thị hộp thoại xác nhận
    When Kế toán xác nhận
    Then hide_status của 10 hóa đơn được đặt thành true

  Scenario: Hiện lại cảnh báo
    Given hóa đơn số "0001234" có hide_status = true
    And kết quả RISK gần nhất là "Cảnh báo"
    When Kế toán chọn "Hiện cảnh báo"
    Then hide_status được đặt thành false
    And kết quả kiểm tra hiển thị lại "Cảnh báo"
    And hệ thống không yêu cầu đánh giá RISK lại

  Scenario: Không chuyển mặc định sang Hợp lệ khi đánh giá lại lỗi
    Given hóa đơn số "0001234" có kết quả RISK gần nhất là "Cảnh báo"
    And yêu cầu đánh giá lại phát sinh lỗi
    When hệ thống cập nhật trạng thái hiển thị
    Then hệ thống giữ kết quả đánh giá gần nhất
    And không tự chuyển kết quả sang "Hợp lệ"
```

### INVOIC-AC-012: Xem thông tin liên quan của hóa đơn (INVOIC-FR-012)

```gherkin
Feature: Xem thông tin liên quan của hóa đơn
  As a Kế toán viên (ACT-001)
  I want to xem thông báo 04/SS và các hóa đơn liên quan
  So that tôi kiểm tra được quan hệ nghiệp vụ giữa các hóa đơn

  Scenario: Xem nhanh thông tin thông báo 04/SS
    Given hóa đơn số "0001234" có thông báo 04/SS liên kết
    And thông báo có ngày "20/03/2026", tính chất "Điều chỉnh", lý do "Sai thông tin hàng hóa", tình trạng tiếp nhận "Đã tiếp nhận"
    When Kế toán mở Thông tin liên quan
    Then hệ thống hiển thị ngày thông báo "20/03/2026"
    And hiển thị tính chất "Điều chỉnh"
    And hiển thị lý do "Sai thông tin hàng hóa"
    And hiển thị tình trạng tiếp nhận "Đã tiếp nhận"

  Scenario: Xem danh sách hóa đơn thay thế hoặc điều chỉnh
    Given hóa đơn số "0001234" có liên kết với hóa đơn thay thế số "0001235"
    When Kế toán chọn trạng thái liên quan "Thay thế"
    Then hệ thống hiển thị hóa đơn số "0001235" trong danh sách liên quan

  Scenario: Không có dữ liệu liên quan
    Given hóa đơn số "0001236" không có dữ liệu 04/SS hoặc liên kết hóa đơn đã đồng bộ
    When Kế toán mở Thông tin liên quan
    Then hệ thống thông báo không có dữ liệu liên quan
```

### INVOIC-AC-013: Đồng bộ hóa đơn ngay (INVOIC-FR-013)

```gherkin
Feature: Yêu cầu đồng bộ hóa đơn ngay
  As a Kế toán viên (ACT-001)
  I want to gửi yêu cầu đồng bộ theo tài khoản, loại hóa đơn, thời gian và phạm vi dữ liệu
  So that tôi chủ động cập nhật dữ liệu hóa đơn

  Scenario: Gửi yêu cầu đồng bộ hợp lệ
    Given Kế toán có quyền với tài khoản thuế "0101234567"
    And tài khoản có phiên CQT hợp lệ
    And luồng mua vào đang bật với ngày bắt đầu "01/01/2026"
    When Kế toán chọn luồng mua vào
    And chọn khoảng ngày từ "01/03/2026" đến "31/03/2026"
    And chọn phạm vi "Danh sách"
    And xác nhận đồng bộ
    Then INVOIC gửi yêu cầu tới SYNC với tài khoản, luồng, khoảng ngày và phạm vi đã chọn
    And hiển thị mã job cùng trạng thái do SYNC trả về

  Scenario: Từ chối khoảng ngày không hợp lệ
    Given Kế toán đang cấu hình yêu cầu đồng bộ
    When Kế toán nhập Từ ngày "31/03/2026" và Đến ngày "01/03/2026"
    Then hệ thống thông báo khoảng ngày không hợp lệ
    And không gửi yêu cầu tới SYNC

  Scenario: Từ chối luồng chưa bật
    Given luồng hóa đơn máy tính tiền bán ra đang tắt trên TAXACC
    When Kế toán chọn luồng này để đồng bộ
    Then hệ thống không cho gửi yêu cầu đồng bộ luồng
    And không gọi SYNC

  Scenario: Không tạo job trùng
    Given SYNC đã có job đồng bộ cùng tài khoản, luồng, khoảng ngày và phạm vi ở trạng thái đang chạy
    When Kế toán gửi yêu cầu đồng bộ có cùng thông tin
    Then INVOIC hiển thị job hiện có do SYNC trả về
    And không tạo job thứ hai

  Scenario: Job Chờ phiên
    Given SYNC trả job có trạng thái "Chờ phiên"
    When INVOIC nhận trạng thái job
    Then hệ thống hiển thị hướng dẫn đăng nhập lại CQT qua TAXACC
    And không tự suy luận nguyên nhân lỗi phía CQT

  Scenario: Quota vượt giới hạn khi đồng bộ danh sách
    Given SYNC trả mã lỗi "QUOTA_EXCEEDED" cho phạm vi "Danh sách"
    When INVOIC nhận kết quả job
    Then hệ thống thông báo vượt quota
    And giữ lại phần dữ liệu đã tải
    And không thay đổi last_sync_date
```
