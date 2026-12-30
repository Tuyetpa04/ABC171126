# DOC-07 — Tiêu chí Nghiệm thu Phân hệ Cổng Tra cứu & Kiểm tra Hóa đơn (KIEMTRAHD)

| **Phiên bản** | **Ngày** | **Tác giả** | **Trạng thái** |
| ------------- | ---------- | ----------- | -------------- |
| 2.0 | 2026-11-08 | BA | Baseline Unified v2.0 |

> **Tiêu chuẩn:** Gherkin BDD (Given / When / Then)  
> **Phân hệ:** `KIEMTRAHD` — Cổng Kiểm tra & Tra cứu Hóa đơn Điện tử Công khai

---

## 1. Danh mục Tiêu chí Chấp nhận

| AC ID | FR ID | Tên kịch bản nghiệm thu | Mức ưu tiên |
|:---:|:---:|---|:---:|
| **KTHD-AC-001** | KTHD-FR-001 | Tra cứu hóa đơn công khai và hiển thị kết quả từ CQT | Must |
| **KTHD-AC-002** | KTHD-FR-001 | Kiểm tra và chuẩn hóa dữ liệu đầu vào tra cứu | Must |
| **KTHD-AC-003** | KTHD-FR-002 | Tải lên và thẩm định tính toàn vẹn file XML hóa đơn | Must |
| **KTHD-AC-004** | KTHD-FR-003 | Xem bản thể hiện HTML và in kết quả kiểm tra | Must |
| **KTHD-AC-005** | KTHD-FR-004 | Tra cứu trạng thái CQT và cập nhật trạng thái hóa đơn nội bộ | Should |

---

## 2. Kịch bản Gherkin Chi tiết

### KTHD-AC-001: Tra cứu hóa đơn công khai và hiển thị kết quả từ CQT (KTHD-FR-001)

```gherkin
Feature: Tra cứu hóa đơn công khai từ CQT
  As a Người dùng tra cứu công khai (ACT-001 hoặc ACT-007)
  I want to tra cứu hóa đơn bằng thông tin hóa đơn và Captcha
  So that tôi xem được trạng thái và thông tin liên quan do CQT trả về

  Scenario: Tra cứu hóa đơn hợp lệ thành công
    Given Người dùng đang ở biểu mẫu tra cứu công khai
    And Captcha SVG do CQT cung cấp đang hiển thị
    When Người dùng nhập đầy đủ thông tin hóa đơn hợp lệ theo KTHD-BR-002
    And nhập Captcha chính xác
    And chọn "Tìm kiếm"
    Then hệ thống kiểm tra dữ liệu đầu vào và Captcha
    And gửi yêu cầu tra cứu đến CQT thông qua proxy service
    And hiển thị kết quả trả về gồm trạng thái hóa đơn tthai, trạng thái xử lý ttxly và tình trạng người nộp thuế theo KTHD-BR-006, KTHD-BR-007 và KTHD-BR-008
    And hiển thị danh sách thông báo sai sót tbssList nếu có
    And hiển thị danh sách hóa đơn liên quan relatedInvoices nếu có
    And làm mới Captcha sau khi gửi yêu cầu tra cứu

  Scenario: Tra cứu với từng nhóm loại hóa đơn được hỗ trợ
    Given Người dùng đang ở biểu mẫu tra cứu công khai
    When Người dùng lần lượt chọn loại hóa đơn thuộc các nhóm Mẫu 1 đến Mẫu 9 theo KTHD-BR-002
    And nhập các thông tin bắt buộc hợp lệ tương ứng
    And nhập Captcha chính xác và chọn "Tìm kiếm"
    Then hệ thống tiếp nhận loại hóa đơn đã chọn
    And xử lý yêu cầu theo dữ liệu đầu vào của loại hóa đơn đó
    And không áp dụng nhánh xử lý đặc biệt riêng cho Mẫu 6

  Scenario: Captcha không hợp lệ
    Given Người dùng đã nhập thông tin tra cứu hợp lệ
    And Captcha đang hiển thị
    When Người dùng nhập Captcha không chính xác và chọn "Tìm kiếm"
    Then hệ thống thông báo mã xác thực không chính xác
    And làm mới Captcha
    And giữ nguyên các thông tin tra cứu đã nhập

  Scenario: Không tìm thấy hóa đơn
    Given Người dùng nhập thông tin tra cứu đúng định dạng
    And CQT trả kết quả không tìm thấy hóa đơn khớp thông tin
    When hệ thống nhận kết quả tra cứu
    Then hệ thống thông báo không tìm thấy hóa đơn
    And không hiển thị dữ liệu hóa đơn không được CQT trả về
```

### KTHD-AC-002: Kiểm tra và chuẩn hóa dữ liệu đầu vào tra cứu (KTHD-FR-001)

```gherkin
Feature: Kiểm tra và chuẩn hóa dữ liệu đầu vào tra cứu
  As a Người dùng tra cứu công khai (ACT-001 hoặc ACT-007)
  I want to nhập thông tin hóa đơn theo đúng định dạng
  So that hệ thống chỉ gửi yêu cầu tra cứu khi dữ liệu hợp lệ

  Scenario: Chấp nhận MST có 10, 12 hoặc 13 chữ số
    Given Người dùng đang nhập thông tin tra cứu
    When Người dùng nhập MST người bán gồm 10, 12 hoặc 13 chữ số
    Then hệ thống chấp nhận MST theo định dạng quy định tại KTHD-BR-002

  Scenario: Chuẩn hóa ký hiệu hóa đơn có 7 ký tự
    Given Người dùng đang nhập ký hiệu hóa đơn
    When Người dùng nhập ký hiệu "1C24TAA" gồm 7 ký tự
    Then hệ thống cắt bỏ ký tự đầu tiên
    And sử dụng ký hiệu "C24TAA" gồm 6 ký tự viết hoa để tra cứu

  Scenario: Chấp nhận ký hiệu hóa đơn tối đa 6 ký tự viết hoa
    Given Người dùng đang nhập ký hiệu hóa đơn
    When Người dùng nhập ký hiệu có tối đa 6 ký tự viết hoa
    Then hệ thống chấp nhận ký hiệu theo KTHD-BR-002

  Scenario: Kiểm tra số hóa đơn từ 1 đến 8 chữ số
    Given Người dùng đang nhập số hóa đơn
    When Người dùng nhập chuỗi gồm từ 1 đến 8 chữ số
    Then hệ thống chấp nhận số hóa đơn

  Scenario: Bắt buộc nhập tổng tiền thanh toán với mọi loại hóa đơn
    Given Người dùng đã chọn một loại hóa đơn thuộc Mẫu 1 đến Mẫu 9
    When Người dùng để trống tổng tiền thanh toán tgtttbso
    And chọn "Tìm kiếm"
    Then hệ thống thông báo trường tổng tiền thanh toán là bắt buộc
    And không gửi yêu cầu tra cứu đến CQT

  Scenario: Từ chối tổng tiền thanh toán sai giới hạn
    Given Người dùng đang nhập tổng tiền thanh toán
    When giá trị nhập vượt quá 14 chữ số phần nguyên hoặc 7 chữ số phần thập phân
    And Người dùng chọn "Tìm kiếm"
    Then hệ thống thông báo dữ liệu tổng tiền thanh toán không hợp lệ
    And không gửi yêu cầu tra cứu đến CQT

  Scenario: Từ chối dữ liệu bắt buộc không hợp lệ
    Given Người dùng đang ở biểu mẫu tra cứu công khai
    When MST, loại hóa đơn, ký hiệu hóa đơn, số hóa đơn hoặc trường bắt buộc khác không đáp ứng KTHD-BR-002
    And Người dùng chọn "Tìm kiếm"
    Then hệ thống thông báo trường dữ liệu không hợp lệ tương ứng
    And không gửi yêu cầu tra cứu đến CQT
```

### KTHD-AC-003: Tải lên và thẩm định tính toàn vẹn file XML hóa đơn (KTHD-FR-002)

```gherkin
Feature: Tải lên và thẩm định XML hóa đơn
  As a Người dùng kiểm tra hóa đơn (ACT-001 hoặc ACT-007)
  I want to tải lên tệp XML hóa đơn để hệ thống thẩm định
  So that tôi xem được kết quả kiểm tra cấu trúc, chữ ký số, mã CQT và thông tin người bán

  Scenario: Thẩm định XML có dữ liệu hợp lệ
    Given Người dùng có tệp hóa đơn XML đọc được
    When Người dùng tải tệp XML lên hệ thống
    Then hệ thống phân tích cấu trúc XML và kiểm tra tính toàn vẹn
    And kiểm tra chữ ký số người bán và hiệu lực chứng thư số
    And kiểm tra thông tin mã CQT theo dữ liệu hóa đơn
    And đối chiếu MST và tên người bán với dữ liệu người nộp thuế
    And kiểm tra thông tin rủi ro người bán
    And tổng hợp kết quả thẩm định để hiển thị tại màn hình đối soát

  Scenario: Tệp không phải XML hoặc không đọc được cấu trúc
    Given Người dùng chọn tệp không phải XML hoặc tệp XML không thể đọc, phân tích
    When Người dùng tải tệp lên hệ thống
    Then hệ thống thông báo tệp không đúng định dạng hoặc không thể phân tích
    And không mở màn hình đối soát

  Scenario: Cấu trúc hoặc tính toàn vẹn XML không đạt
    Given Người dùng tải lên tệp XML có cấu trúc không đáp ứng chuẩn hoặc dữ liệu không bảo đảm tính toàn vẹn
    When hệ thống thực hiện thẩm định
    Then hệ thống ghi nhận kết quả không đạt hoặc cảnh báo tương ứng
    And đưa kết quả vào dữ liệu hiển thị tại màn hình đối soát

  Scenario: Chữ ký số hoặc chứng thư số không hợp lệ
    Given Người dùng tải lên tệp XML có chữ ký số không hợp lệ hoặc chứng thư số không đáp ứng điều kiện hiệu lực tại thời điểm lập hóa đơn
    When hệ thống thực hiện thẩm định chữ ký số
    Then hệ thống ghi nhận kết quả kiểm tra không đạt hoặc cảnh báo tương ứng
    And hiển thị thông tin chữ ký số, chứng thư số được trích xuất nếu có

  Scenario: Hóa đơn có mã nhưng thiếu thông tin mã CQT
    Given Người dùng tải lên tệp XML được xác định là hóa đơn có mã CQT
    And dữ liệu XML không có thông tin mã CQT cần thiết
    When hệ thống kiểm tra thông tin mã CQT
    Then hệ thống ghi nhận cảnh báo về việc thiếu mã CQT

  Scenario: Thông tin MST hoặc tên người bán không khớp
    Given Người dùng tải lên tệp XML có MST hoặc tên người bán không khớp dữ liệu đối chiếu người nộp thuế
    When hệ thống thực hiện đối chiếu thông tin người bán
    Then hệ thống ghi nhận kết quả đối chiếu không khớp
    And hiển thị thông tin tên người nộp thuế đối chiếu được nếu có

  Scenario: Người bán có thông tin rủi ro
    Given MST người bán thuộc trường hợp có cảnh báo rủi ro theo dữ liệu kiểm tra
    When hệ thống thực hiện kiểm tra rủi ro người bán
    Then hệ thống ghi nhận và hiển thị cảnh báo rủi ro tương ứng

  Scenario: Dịch vụ đối chiếu dữ liệu người nộp thuế không khả dụng
    Given dịch vụ đối chiếu dữ liệu người nộp thuế không khả dụng
    When hệ thống thực hiện thẩm định XML
    Then cách xử lý được để mở theo KTHD-BR-003
    And hệ thống không tự suy diễn kết quả đối chiếu người bán
```

### KTHD-AC-004: Xem bản thể hiện HTML và in kết quả kiểm tra (KTHD-FR-003)

```gherkin
Feature: Xem bản thể hiện HTML và in kết quả kiểm tra
  As a Người dùng xem kết quả kiểm tra (ACT-001 hoặc ACT-007)
  I want to xem bản thể hiện HTML và kết quả kiểm tra
  So that tôi có thể đối chiếu và in thông tin hóa đơn

  Scenario: Hiển thị bản thể hiện và kết quả kiểm tra
    Given Người dùng đã có dữ liệu hóa đơn từ tra cứu công khai hoặc kết quả thẩm định XML
    When hệ thống mở màn hình đối soát dạng Split View
    Then khung bên trái hiển thị bản thể hiện HTML của hóa đơn
    And khung bên phải hiển thị kết quả tra cứu hoặc thẩm định có sẵn

  Scenario: Khách vãng lai chỉ thấy các thao tác được phép
    Given Người dùng là khách vãng lai và không có phiên đăng nhập nội bộ
    When hệ thống hiển thị màn hình đối soát
    Then Người dùng được phép xem bản thể hiện HTML và kết quả kiểm tra
    And chỉ hiển thị thao tác "In hóa đơn" và "In kết quả kiểm tra" trong nhóm thao tác được cho phép
    And ẩn thao tác tải XML gốc, thêm ghi chú, gắn nhãn và lưu trữ vào kho dữ liệu doanh nghiệp

  Scenario: In hóa đơn
    Given bản thể hiện HTML của hóa đơn đang hiển thị
    When Người dùng chọn "In hóa đơn"
    Then hệ thống kích hoạt hộp thoại in của trình duyệt

  Scenario: In kết quả kiểm tra
    Given kết quả tra cứu hoặc thẩm định đang hiển thị
    When Người dùng chọn "In kết quả kiểm tra"
    Then hệ thống tạo bản in kết quả kiểm tra

  Scenario: Không tạo được bản thể hiện HTML
    Given hệ thống không thể tạo bản thể hiện HTML từ dữ liệu hóa đơn
    And dữ liệu kết quả tra cứu hoặc thẩm định đã có
    When hệ thống mở màn hình đối soát
    Then hệ thống thông báo không thể hiển thị bản thể hiện hóa đơn
    And kết quả kiểm tra vẫn được hiển thị
```

### KTHD-AC-005: Tra cứu trạng thái CQT và cập nhật trạng thái hóa đơn nội bộ (KTHD-FR-004)

```gherkin
Feature: Tra cứu trạng thái CQT và đồng bộ hóa đơn nội bộ
  As a Kế toán viên (ACT-001)
  I want to tra cứu trạng thái CQT của hóa đơn nội bộ
  So that trạng thái lưu trữ được cập nhật khi có thay đổi từ CQT

  Scenario: Trạng thái CQT thay đổi so với dữ liệu nội bộ
    Given Kế toán viên đã đăng nhập và có quyền truy cập hóa đơn nội bộ
    And trạng thái hóa đơn đang lưu là invoiceInfo.tthai
    When Kế toán viên chọn "Tra cứu trạng thái CQT"
    And hoàn tất xác thực Captcha hợp lệ
    And CQT trả về trạng thái result.tthai khác invoiceInfo.tthai
    Then hệ thống cập nhật trạng thái hóa đơn nội bộ theo result.tthai thông qua patchTthai
    And lưu vết lịch sử kiểm tra
    And thông báo kết quả tra cứu và tình trạng cập nhật

  Scenario: Trạng thái CQT không thay đổi
    Given Kế toán viên đã đăng nhập và có quyền truy cập hóa đơn nội bộ
    And trạng thái hóa đơn đang lưu là invoiceInfo.tthai
    When Kế toán viên chọn "Tra cứu trạng thái CQT"
    And hoàn tất xác thực Captcha hợp lệ
    And CQT trả về trạng thái result.tthai trùng invoiceInfo.tthai
    Then hệ thống giữ nguyên trạng thái hóa đơn nội bộ
    And không cập nhật trạng thái hóa đơn
    And thông báo trạng thái không thay đổi

  Scenario: CQT không trả lời hoặc yêu cầu tra cứu thất bại
    Given Kế toán viên đang thực hiện thao tác "Tra cứu trạng thái CQT"
    When CQT không trả lời hoặc yêu cầu tra cứu thất bại
    Then cách xử lý được để mở theo KTHD-BR-005
    And hệ thống không tự suy diễn trạng thái mới của hóa đơn
```
