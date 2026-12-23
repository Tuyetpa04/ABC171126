# DOC-07 — Tiêu chí Nghiệm thu Phân hệ Kết nối Cơ quan Thuế (TAXACC)

| **Phiên bản** | **Ngày**   | **Tác giả** | **Trạng thái** |
| ------------- | ---------- | ----------- | -------------- |
| 0.1           | 2026-12-22 | BA          | Draft          |

> **Tiêu chuẩn tham khảo:** Gherkin BDD (Given / When / Then)  
> **Phân hệ:** `TAXACC` — Kết nối Cơ quan Thuế

---

## 1. Danh mục Tiêu chí Chấp nhận

| AC ID | FR ID | Tên Kịch bản Nghiệm thu | Mức ưu tiên |
|:---:|:---:|---|:---:|
| **TAXACC-AC-001** | TAXACC-FR-001 | Hiển thị danh sách tài khoản CQT theo phạm vi và cấu hình hiển thị | Must |
| **TAXACC-AC-002** | TAXACC-FR-002 | Khai báo tài khoản CQT thành công với thông tin hợp lệ | Must |
| **TAXACC-AC-003** | TAXACC-FR-002 | Lưu tài khoản nhưng thông báo lỗi khi đăng nhập CQT thất bại do sai mật khẩu | Must |
| **TAXACC-AC-004** | TAXACC-FR-003 | Đăng nhập lại tài khoản CQT và chỉ xác nhận thành công khi có phiên hợp lệ | Must |
| **TAXACC-AC-005** | TAXACC-FR-004 | Ngắt kết nối tài khoản CQT và giữ dữ liệu đã đồng bộ | Must |
| **TAXACC-AC-006** | TAXACC-FR-005 | Ẩn tài khoản khỏi danh sách thông thường nhưng không loại khỏi phạm vi đồng bộ và cảnh báo | Should |
| **TAXACC-AC-007** | TAXACC-FR-006 | Hiển thị cảnh báo tài khoản chưa có phiên hoặc có mật khẩu hết hạn, kể cả tài khoản ẩn | Should |
| **TAXACC-AC-008** | TAXACC-FR-007 | Bật/tắt tự đăng nhập độc lập cho từng tài khoản CQT | Must |
| **TAXACC-AC-009** | TAXACC-FR-008 | Tìm kiếm, xem trước và chọn tài khoản trong danh sách cấu hình ngày kê khai | Must |
| **TAXACC-AC-010** | TAXACC-FR-009 | Lưu cấu hình ngày kê khai cho các tài khoản được chọn | Must |
| **TAXACC-AC-011** | TAXACC-FR-010 | Cung cấp thông tin tài khoản và phiên CQT cho SYNC theo phạm vi hợp lệ | Must |
| **TAXACC-AC-012** | TAXACC-FR-011 | Thông báo cho SYNC khi thay đổi cấu hình luồng làm mở rộng phạm vi dữ liệu cần đồng bộ | Must |

---

## 2. Kịch bản Gherkin Chi tiết

### TAXACC-AC-001: Hiển thị danh sách tài khoản CQT theo phạm vi và cấu hình hiển thị (TAXACC-FR-001)
```gherkin
Feature: Quản lý danh sách tài khoản CQT
  As a Người dùng có quyền xem tài khoản CQT
  I want to Xem danh sách tài khoản thuộc phạm vi được phân quyền
  So that Tôi có thể theo dõi thông tin và trạng thái các tài khoản

  Scenario: Hiển thị danh sách theo phạm vi và thứ tự đã cấu hình
    Given Người dùng đã đăng nhập và có quyền xem một tập tài khoản CQT
    And Trong tập tài khoản có tài khoản đang hiển thị và tài khoản đã cấu hình ẩn
    When Người dùng mở danh sách tài khoản CQT
    Then Hệ thống chỉ hiển thị các tài khoản thuộc phạm vi được phép xem và đang ở trạng thái hiển thị
    And Danh sách được sắp xếp theo thứ tự hiển thị đã lưu
    And Thông tin mỗi tài khoản thể hiện trạng thái kết nối và cấu hình 5 luồng
    And Thông tin đồng bộ gần đây được hiển thị nếu SYNC cung cấp dữ liệu
```

### TAXACC-AC-002: Khai báo tài khoản CQT thành công với thông tin hợp lệ (TAXACC-FR-002)
```gherkin
Feature: Khai báo tài khoản CQT
  As an Admin hoặc Agent
  I want to Tạo tài khoản CQT với thông tin và cấu hình luồng hợp lệ
  So that Tài khoản được lưu để sử dụng trong mSMI

  Scenario: Tạo mới tài khoản với thông tin hợp lệ và đăng nhập thành công
    Given Admin hoặc Agent đang khai báo tài khoản CQT mới
    And Username/MST, mật khẩu và cấu hình các luồng đáp ứng điều kiện hợp lệ
    When Người dùng lưu thông tin tài khoản
    Then Hệ thống lưu tài khoản và cấu hình 5 luồng
    And Hệ thống thực hiện đăng nhập CQT theo điều kiện áp dụng
    And Chỉ khi nhận được phiên CQT hợp lệ, trạng thái tài khoản mới được xác nhận là Đã kết nối
    And Hệ thống thông báo kết quả lưu và kết quả đăng nhập
```

### TAXACC-AC-003: Lưu tài khoản nhưng thông báo lỗi khi đăng nhập CQT thất bại do sai mật khẩu (TAXACC-FR-002)
```gherkin
Feature: Xử lý khi đăng nhập CQT thất bại trong lúc khai báo tài khoản
  As an Admin hoặc Agent
  I want to Nhận biết việc lưu tài khoản thành công nhưng kết nối CQT thất bại
  So that Tôi có thể cập nhật thông tin xác thực và đăng nhập lại

  Scenario: CQT từ chối đăng nhập do sai mật khẩu
    Given Admin hoặc Agent đang khai báo tài khoản CQT mới với thông tin cấu hình hợp lệ
    When Người dùng lưu tài khoản và CQT từ chối đăng nhập với mã lỗi "07"
    Then Hệ thống vẫn giữ tài khoản và cấu hình đã lưu
    And Trạng thái tài khoản được ghi nhận là Chưa kết nối
    And Hệ thống hiển thị thông báo lỗi "Tên đăng nhập hoặc mật khẩu không đúng"
    And Người dùng có thể thực hiện đăng nhập lại sau khi xử lý thông tin xác thực
```

### TAXACC-AC-004: Đăng nhập lại tài khoản CQT và chỉ xác nhận thành công khi có phiên hợp lệ (TAXACC-FR-003)
```gherkin
Feature: Đăng nhập lại tài khoản CQT
  As a Người dùng có quyền thao tác trên tài khoản
  I want to Yêu cầu đăng nhập lại tài khoản CQT
  So that Trạng thái kết nối được cập nhật theo kết quả xác thực thực tế

  Scenario: Đăng nhập lại thành công
    Given Tài khoản CQT chưa có phiên hợp lệ
    And Người dùng có quyền yêu cầu đăng nhập lại
    And Tài khoản đủ điều kiện thử lại theo chính sách hiện hành
    When Người dùng yêu cầu đăng nhập lại bằng thông tin xác thực hợp lệ
    Then Hệ thống gửi yêu cầu đăng nhập CQT và xử lý CAPTCHA
    And Hệ thống chỉ ghi nhận Đã kết nối khi nhận được phiên CQT hợp lệ
    And Trạng thái tài khoản được cập nhật theo kết quả đăng nhập

  Scenario: Chưa đến thời điểm được phép thử lại
    Given Tài khoản đang trong thời gian Retry-After hoặc chưa đủ điều kiện thử lại
    When Người dùng yêu cầu đăng nhập lại
    Then Hệ thống không gửi yêu cầu đăng nhập đến CQT
    And Hệ thống thông báo điều kiện hoặc thời điểm có thể thử lại
```

### TAXACC-AC-005: Ngắt kết nối tài khoản CQT và giữ dữ liệu đã đồng bộ (TAXACC-FR-004)
```gherkin
Feature: Ngắt kết nối tài khoản CQT
  As an Admin hoặc Agent
  I want to Đăng xuất CQT đối với một tài khoản
  So that Phiên kết nối và các luồng của tài khoản được tắt theo quy tắc

  Scenario: Xác nhận ngắt kết nối
    Given Tài khoản CQT đang có phiên hoặc cấu hình luồng được bật
    When Admin hoặc Agent chọn Đăng xuất CQT và xác nhận
    Then Hệ thống hủy phiên/token CQT của tài khoản
    And Hệ thống tắt tự đăng nhập và cả 5 cờ luồng của tài khoản
    And Dữ liệu đã đồng bộ được giữ nguyên
    And Cấu hình đồng bộ do SYNC quản lý được giữ nguyên

  Scenario: Hủy thao tác ngắt kết nối
    Given Hệ thống đang hiển thị hộp thoại xác nhận đăng xuất CQT
    When Người dùng chọn Hủy
    Then Hệ thống đóng hộp thoại
    And Phiên CQT, tùy chọn tự đăng nhập và 5 cờ luồng không thay đổi
```

### TAXACC-AC-006: Ẩn tài khoản khỏi danh sách thông thường nhưng không loại khỏi phạm vi đồng bộ và cảnh báo (TAXACC-FR-005)
```gherkin
Feature: Cấu hình hiển thị tài khoản CQT
  As an Admin hoặc Agent
  I want to Ẩn một tài khoản khỏi danh sách thông thường
  So that Danh sách hiển thị phù hợp mà không thay đổi phạm vi nghiệp vụ của tài khoản

  Scenario: Lưu cấu hình ẩn tài khoản
    Given Danh sách có nhiều tài khoản và còn ít nhất một tài khoản được giữ ở trạng thái hiển thị
    When Admin hoặc Agent chuyển một tài khoản sang trạng thái ẩn, nhập thứ tự cho các tài khoản và xác nhận lưu
    Then Hệ thống lưu thứ tự và trạng thái hiển thị mới
    And Tài khoản đã ẩn không xuất hiện trong danh sách thông thường
    And Tài khoản đã ẩn vẫn thuộc phạm vi đồng bộ, bản quyền và cảnh báo kết nối

  Scenario: Không cho phép ẩn toàn bộ tài khoản
    Given Người dùng đang cấu hình trạng thái hiển thị của các tài khoản
    When Người dùng thiết lập tất cả tài khoản thành ẩn và thực hiện lưu
    Then Hệ thống từ chối lưu và thông báo phải còn ít nhất một tài khoản hiển thị
```

### TAXACC-AC-007: Hiển thị cảnh báo tài khoản chưa có phiên hoặc có mật khẩu hết hạn, kể cả tài khoản ẩn (TAXACC-FR-006)
```gherkin
Feature: Theo dõi cảnh báo kết nối
  As a Người dùng có quyền xem tài khoản
  I want to Xem các tài khoản cần xử lý kết nối
  So that Tôi có thể đăng nhập lại hoặc cập nhật mật khẩu phù hợp

  Scenario: Tổng hợp cảnh báo trong phạm vi được xem
    Given Trong phạm vi tài khoản người dùng được xem có tài khoản chưa có phiên hợp lệ hoặc có mật khẩu hết hạn
    And Một số tài khoản đang được cấu hình ẩn
    When Người dùng mở khu vực cảnh báo kết nối
    Then Hệ thống hiển thị số lượng và danh sách tài khoản chưa có phiên hợp lệ
    And Hệ thống hiển thị danh sách tài khoản có mật khẩu hết hạn
    And Các tài khoản đang ẩn vẫn xuất hiện nếu thuộc phạm vi cảnh báo của người dùng
    And Việc xem cảnh báo không tự thay đổi trạng thái kết nối
```

### TAXACC-AC-008: Bật/tắt tự đăng nhập độc lập cho từng tài khoản CQT (TAXACC-FR-007)
```gherkin
Feature: Quản lý tự đăng nhập tài khoản CQT
  As an Admin hoặc Agent
  I want to Bật hoặc tắt tự đăng nhập cho một tài khoản
  So that Chính sách tự đăng nhập được kiểm soát riêng theo từng tài khoản

  Scenario: Tắt tự đăng nhập cho một tài khoản
    Given Hai tài khoản CQT có trạng thái tự đăng nhập độc lập
    When Admin hoặc Agent tắt tự đăng nhập của tài khoản thứ nhất
    Then Hệ thống lưu trạng thái tắt cho tài khoản thứ nhất
    And Trạng thái tự đăng nhập của tài khoản thứ hai không thay đổi
    And 5 cờ cấu hình luồng của cả hai tài khoản không bị thay đổi
```

### TAXACC-AC-009: Tìm kiếm, xem trước và chọn tài khoản trong danh sách cấu hình ngày kê khai (TAXACC-FR-008)
```gherkin
Feature: Xem danh sách cấu hình ngày kê khai
  As an Admin đơn vị hoặc Agent
  I want to Tìm kiếm, xem trước và chọn tài khoản thuế
  So that Tôi có thể xác định tài khoản cần khai báo hoặc cập nhật cấu hình

  Scenario: Tìm kiếm và xem trước cấu hình
    Given Người dùng có quyền quản lý cấu hình ngày kê khai
    And Danh sách có tài khoản đã khai báo và tài khoản chưa có cấu hình
    When Người dùng tìm kiếm theo MST, tên công ty hoặc tên cấu hình
    And Người dùng mở xem trước cấu hình của một tài khoản trong kết quả
    Then Hệ thống chỉ hiển thị các tài khoản phù hợp điều kiện tìm kiếm
    And Hệ thống hiển thị cấu hình hiện tại ở chế độ chỉ đọc
    And Với tài khoản chưa có cấu hình, hệ thống hiển thị cấu hình mặc định
    And Việc xem trước không làm thay đổi dữ liệu

  Scenario: Chọn nhóm tài khoản cùng cấu hình
    Given Có nhiều tài khoản đang sử dụng cùng một tên cấu hình
    When Người dùng chọn tên cấu hình đó
    Then Hệ thống tự chọn các tài khoản đang sử dụng cùng cấu hình
```

### TAXACC-AC-010: Lưu cấu hình ngày kê khai cho các tài khoản được chọn (TAXACC-FR-009)
```gherkin
Feature: Khai báo và cập nhật cấu hình ngày kê khai
  As an Admin đơn vị hoặc Agent
  I want to Thiết lập căn cứ xác định ngày kê khai cho một hoặc nhiều tài khoản
  So that Hóa đơn đồng bộ về sau được gán ngày kê khai theo cấu hình

  Scenario: Lưu cấu hình cho nhiều tài khoản
    Given Người dùng đã chọn một hoặc nhiều tài khoản và mở form cấu hình
    When Người dùng bật hoặc tắt tự động thêm ngày kê khai
    And Người dùng nhập tên cấu hình hợp lệ
    And Người dùng chọn căn cứ Ngày lập, Ngày cấp mã hoặc Ngày ký cho từng tổ hợp nghiệp vụ
    And Người dùng lưu và xác nhận ghi đè cấu hình cũ
    Then Hệ thống áp dụng cùng cấu hình cho tất cả tài khoản đã chọn
    And Hệ thống thông báo kết quả lưu
    And Cấu hình chỉ tác động đến hóa đơn đồng bộ về sau
    And Ngày kê khai của hóa đơn đã tồn tại không bị thay đổi
    And Cờ và ngày bắt đầu của 5 luồng đồng bộ không bị thay đổi

  Scenario: Hủy xác nhận ghi đè
    Given Người dùng đã chỉnh sửa cấu hình và hệ thống hiển thị yêu cầu xác nhận ghi đè
    When Người dùng chọn Hủy
    Then Hệ thống không thay đổi cấu hình đã lưu
```

### TAXACC-AC-011: Cung cấp thông tin tài khoản và phiên CQT cho SYNC theo phạm vi hợp lệ (TAXACC-FR-010)
```gherkin
Feature: Cung cấp dữ liệu tài khoản và phiên CQT cho SYNC
  As a Thành phần SYNC được cấp quyền
  I want to Lấy thông tin tài khoản, cấu hình luồng và phiên CQT
  So that SYNC có dữ liệu cần thiết để thực hiện đồng bộ

  Scenario: Trả thông tin tài khoản và cấu hình luồng
    Given SYNC là thành phần nội bộ được xác thực và có quyền truy cập
    And Tài khoản được yêu cầu thuộc phạm vi hợp lệ
    When SYNC yêu cầu thông tin tài khoản
    Then TAXACC trả trạng thái kết nối, trạng thái phiên và cấu hình 5 luồng gồm cờ bật/tắt cùng ngày bắt đầu
    And Tài khoản ẩn vẫn được trả nếu thuộc phạm vi yêu cầu hợp lệ
    And TAXACC không trả mật khẩu hoặc thông tin xác thực thô

  Scenario: Trả phiên CQT hiện có
    Given Tài khoản được yêu cầu đang có phiên CQT hợp lệ
    When SYNC yêu cầu phiên CQT
    Then TAXACC trả phiên hiện tại cho SYNC
    And TAXACC không đăng nhập lại CQT chỉ để thay thế phiên đang hợp lệ
```

### TAXACC-AC-012: Thông báo cho SYNC khi thay đổi cấu hình luồng làm mở rộng phạm vi dữ liệu cần đồng bộ (TAXACC-FR-011)
```gherkin
Feature: Thông báo thay đổi cấu hình luồng cho SYNC
  As a Thành phần TAXACC
  I want to Thông báo cho SYNC sau khi lưu thành công thay đổi cấu hình luồng thuộc diện cần thông báo
  So that SYNC có thể tự quyết định việc tiếp nhận và xử lý yêu cầu

  Scenario: Bật một luồng trước đó đang tắt
    Given Tài khoản đã được lưu với một luồng đang tắt
    When Người dùng bật luồng đó và lưu cấu hình thành công
    Then TAXACC gửi thông báo sang SYNC kèm định danh tài khoản và thông tin cấu hình thay đổi
    And TAXACC ghi nhận kết quả gửi thông báo

  Scenario: Không gửi thông báo khi thay đổi không mở rộng phạm vi đồng bộ
    Given Tài khoản đã tồn tại và cấu hình luồng không thay đổi theo hướng mở rộng phạm vi dữ liệu
    When Người dùng chỉ thay đổi mật khẩu hoặc thông tin không ảnh hưởng cấu hình luồng và lưu thành công
    Then TAXACC không gửi thông báo yêu cầu đồng bộ bù sang SYNC

  Scenario: Gửi thông báo thất bại
    Given Thay đổi cấu hình luồng thuộc diện cần thông báo đã được lưu thành công
    When Việc gửi thông báo sang SYNC thất bại
    Then TAXACC giữ nguyên cấu hình đã lưu
    And TAXACC ghi nhận lỗi và thực hiện gửi lại theo cơ chế tích hợp
```

---

## 3. Phạm vi bao phủ

| FR | AC |
|---|---|
| TAXACC-FR-001 | TAXACC-AC-001 |
| TAXACC-FR-002 | TAXACC-AC-002, TAXACC-AC-003 |
| TAXACC-FR-003 | TAXACC-AC-004 |
| TAXACC-FR-004 | TAXACC-AC-005 |
| TAXACC-FR-005 | TAXACC-AC-006 |
| TAXACC-FR-006 | TAXACC-AC-007 |
| TAXACC-FR-007 | TAXACC-AC-008 |
| TAXACC-FR-008 | TAXACC-AC-009 |
| TAXACC-FR-009 | TAXACC-AC-010 |
| TAXACC-FR-010 | TAXACC-AC-011 |
| TAXACC-FR-011 | TAXACC-AC-012 |
