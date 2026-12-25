# DOC-07 — Tiêu chí Nghiệm thu Phân hệ Kiểm soát Rủi ro Thuế (RISK)

| **Phiên bản** | **Ngày**   | **Tác giả** | **Trạng thái** |
| ------------- | ---------- | ----------- | -------------- |
| 0.1           | 2026-12-25 | BA          | Draft          |

> **Tiêu chuẩn tham khảo:** Gherkin BDD (Given / When / Then)  
> **Phân hệ:** `RISK` — Kiểm soát & Cảnh báo Rủi ro Thuế  
> **Căn cứ FR:** DOC-06 RISK (FR-001 sự kiện … FR-009 tra cứu)

---

## 1. Danh mục Tiêu chí Chấp nhận

| AC ID | FR ID | Tên Kịch bản Nghiệm thu | Mức ưu tiên |
|:---:|:---:|---|:---:|
| **RISK-AC-001** | RISK-FR-001 | Tiếp nhận sự kiện hóa đơn mua vào và kích hoạt kiểm tra rủi ro | Must |
| **RISK-AC-002** | RISK-FR-001 | Không kiểm tra hóa đơn bán ra; sự kiện lặp không tạo kết quả trùng | Must |
| **RISK-AC-003** | RISK-FR-002 | Lưu tình trạng MST người bán để hiển thị, không đưa vào tổng hợp rủi ro | Must |
| **RISK-AC-004** | RISK-FR-003 | Ghi nhận vi phạm khi ngày lập nằm ngoài thời gian hoạt động của MST người bán | Must |
| **RISK-AC-005** | RISK-FR-004 | Cảnh báo người bán thuộc danh sách 1.500 DN, không chặn Gán kê khai (Gán ngày kê khai) | Must |
| **RISK-AC-006** | RISK-FR-005 | Xử lý thay đổi tthai: mã 4/5 cảnh báo thông tin, mã 6 ghi một vi phạm | Must |
| **RISK-AC-007** | RISK-FR-006 | Kiểm tra XML, chữ ký số và độ tương đồng tên/địa chỉ | Must |
| **RISK-AC-008** | RISK-FR-007 | Ghi nhận vi phạm khi ngày ký khác ngày lập hóa đơn | Must |
| **RISK-AC-009** | RISK-FR-008 | Tổng hợp năm nhóm tiêu chí thành Cảnh báo hoặc Hợp lệ | Must |
| **RISK-AC-010** | RISK-FR-009 | Tra cứu một hoặc nhiều MST/CCCD và xuất Excel | Must |

---

## 2. Kịch bản Gherkin Chi tiết

### RISK-AC-001: Tiếp nhận sự kiện hóa đơn mua vào và kích hoạt kiểm tra rủi ro (RISK-FR-001)
```gherkin
Feature: Tiếp nhận sự kiện và kích hoạt kiểm tra rủi ro
  As a RISK
  I want to Tiếp nhận sự kiện đồng bộ/cập nhật hóa đơn từ SYNC
  So that Hóa đơn mua vào được kiểm tra rủi ro theo dữ liệu hiện tại

  Scenario: Hóa đơn mua vào đồng bộ thành công
    Given Hóa đơn mua vào "0005678" đã được SYNC ghi nhận thành công
    When SYNC gửi sự kiện đồng bộ thành công cho hóa đơn đó
    Then RISK tiếp nhận sự kiện và kích hoạt các tiêu chí kiểm tra tương ứng
    And Kết quả các tiêu chí được chuyển sang RISK-FR-008 để tổng hợp
```

### RISK-AC-002: Không kiểm tra hóa đơn bán ra; sự kiện lặp không tạo kết quả trùng (RISK-FR-001)
```gherkin
Feature: Phạm vi sự kiện và chống xử lý trùng
  As a RISK
  I want to Chỉ kiểm tra hóa đơn mua vào và bỏ qua sự kiện đã xử lý
  So that Kết quả rủi ro không bị tạo sai phạm vi hoặc trùng lặp

  Scenario: Hóa đơn bán ra
    Given Hóa đơn bán ra đã được SYNC ghi nhận thành công
    When SYNC gửi sự kiện đồng bộ thành công cho hóa đơn đó
    Then RISK không kích hoạt kiểm tra rủi ro
    And RISK không tạo kết quả kiểm tra rủi ro cho hóa đơn bán ra

  Scenario: Sự kiện gửi lặp
    Given RISK đã tiếp nhận và xử lý xong một sự kiện của hóa đơn mua vào
    When SYNC gửi lại cùng sự kiện đó
    Then RISK không kích hoạt lượt kiểm tra mới
    And RISK không tạo kết quả trùng
```

### RISK-AC-003: Lưu tình trạng MST người bán để hiển thị, không đưa vào tổng hợp rủi ro (RISK-FR-002)
```gherkin
Feature: Kiểm tra tình trạng pháp lý MST người bán
  As a Kế toán viên
  I want to Thấy tình trạng MST người bán mới nhất
  So that Tôi nhận biết thông tin hiển thị mà không làm đổi kết quả rủi ro chỉ vì MST

  Scenario: Tra cứu thành công tình trạng MST
    Given Hóa đơn mua vào có MST người bán "0101234567"
    And Nguồn tình trạng MST trả mã "00"
    When RISK thực hiện RISK-FR-002
    Then Hệ thống lưu nội dung tình trạng và màu sắc tương ứng để hiển thị
    And Hệ thống không hiển thị mã tình trạng trên giao diện
    And Kết quả tình trạng MST không được đưa vào tổng hợp RISK-FR-008

  Scenario: Tình trạng MST thay đổi
    Given Hóa đơn mua vào đã có kết quả kiểm tra rủi ro
    When Tình trạng MST người bán thay đổi
    Then Hệ thống cập nhật nội dung và màu sắc hiển thị
    And Kết quả kiểm tra rủi ro tổng thể không đổi chỉ vì tình trạng MST thay đổi
```

### RISK-AC-004: Ghi nhận vi phạm khi ngày lập nằm ngoài thời gian hoạt động của MST người bán (RISK-FR-003)
```gherkin
Feature: Đối chiếu ngày lập hóa đơn với mốc thời gian pháp lý của người bán
  As a RISK
  I want to Phát hiện hóa đơn lập ngoài thời gian hoạt động hợp lệ của người bán
  So that Vi phạm được ghi nhận để tổng hợp kết quả rủi ro

  Scenario: Ngày lập nằm trong thời gian tạm ngừng kinh doanh
    Given Người bán có thời gian tạm ngừng từ 01/01/2026 đến 30/06/2026
    When Hóa đơn mua vào có ngày lập 15/03/2026 được kiểm tra
    Then Hệ thống ghi nhận vi phạm "Hóa đơn lập trong thời gian doanh nghiệp người bán đang đăng ký tạm ngừng kinh doanh"

  Scenario: Ngày lập bằng ngày bắt đầu tạm ngừng kinh doanh
    Given Người bán có thời gian tạm ngừng từ 01/01/2026 đến 30/06/2026
    When Hóa đơn mua vào có ngày lập 01/01/2026 được kiểm tra
    Then Hệ thống ghi nhận vi phạm "Hóa đơn lập trong thời gian doanh nghiệp người bán đang đăng ký tạm ngừng kinh doanh"

  Scenario: Ngày lập bằng ngày kết thúc tạm ngừng kinh doanh
    Given Người bán có thời gian tạm ngừng từ 01/01/2026 đến 30/06/2026
    When Hóa đơn mua vào có ngày lập 30/06/2026 được kiểm tra
    Then Hệ thống ghi nhận vi phạm "Hóa đơn lập trong thời gian doanh nghiệp người bán đang đăng ký tạm ngừng kinh doanh"

  Scenario: Ngày lập trước ngày thành lập doanh nghiệp người bán
    Given Người bán có ngày thành lập là 01/06/2026
    When Hóa đơn mua vào có ngày lập 15/05/2026 được kiểm tra
    Then Hệ thống ghi nhận vi phạm "Hóa đơn lập trước ngày doanh nghiệp người bán được cấp phép thành lập"

  Scenario: Ngày lập bằng ngày thành lập doanh nghiệp người bán
    Given Người bán có ngày thành lập là 01/06/2026
    When Hóa đơn mua vào có ngày lập 01/06/2026 được kiểm tra
    Then Hệ thống không ghi nhận vi phạm theo điều kiện ngày lập trước ngày thành lập

  Scenario: Ngày lập sau ngày đóng MST
    Given Người bán có ngày đóng MST là 30/06/2026
    When Hóa đơn mua vào có ngày lập 01/07/2026 được kiểm tra
    Then Hệ thống ghi nhận vi phạm "Hóa đơn lập sau ngày người bán đã hoàn tất thủ tục đóng mã số thuế"

  Scenario: Ngày lập bằng ngày đóng MST
    Given Người bán có ngày đóng MST là 30/06/2026
    When Hóa đơn mua vào có ngày lập 30/06/2026 được kiểm tra
    Then Hệ thống không ghi nhận vi phạm theo điều kiện ngày lập sau ngày đóng MST

  Scenario: Ngày lập trong thời gian hoạt động hợp lệ
    Given Người bán có ngày thành lập là 01/01/2025
    And Người bán không có thời gian tạm ngừng đang hiệu lực
    And Người bán chưa có ngày đóng MST
    When Hóa đơn mua vào có ngày lập 15/03/2026 được kiểm tra
    Then Tiêu chí không phát sinh vi phạm

  Scenario: Thiếu dữ liệu mốc thời gian cần đối chiếu
    Given Hóa đơn mua vào có ngày lập
    And Dữ liệu mốc thời gian pháp lý của người bán bị thiếu để đối chiếu
    When RISK thực hiện RISK-FR-003
    Then Hệ thống ghi nhận lý do thiếu dữ liệu
    And Hệ thống không kết luận tiêu chí hợp lệ chỉ vì thiếu dữ liệu
```

### RISK-AC-005: Cảnh báo người bán thuộc danh sách 1.500 DN, không chặn Gán kê khai (Gán ngày kê khai) (RISK-FR-004)
```gherkin
Feature: Đối chiếu MST người bán với danh sách doanh nghiệp rủi ro cao
  As a RISK
  I want to Ghi nhận vi phạm khi người bán thuộc danh sách 1.500 DN tại ngày lập hóa đơn
  So that Kết quả rủi ro được lưu mà RISK không chặn Gán kê khai (Gán ngày kê khai)

  Scenario: MST thuộc danh sách có hiệu lực tại ngày lập
    Given Danh sách 1.500 DN rủi ro cao đang hiệu lực chứa MST "0101234567"
    When Hóa đơn mua vào có MST người bán "0101234567" và ngày lập thuộc thời điểm hiệu lực được kiểm tra
    Then Hệ thống ghi nhận vi phạm và nội dung "Doanh nghiệp thuộc danh mục rủi ro cao 1.500 DN của Tổng cục Thuế"
    And RISK không chặn Gán kê khai (Gán ngày kê khai)

  Scenario: Ngày lập trước thời điểm hiệu lực của danh sách
    Given Danh sách 1.500 DN mới có hiệu lực sau ngày lập hóa đơn
    When Hóa đơn được đồng bộ sau thời điểm danh sách có hiệu lực
    Then Hệ thống không ghi nhận vi phạm theo danh sách mới cho hóa đơn đó
```

### RISK-AC-006: Xử lý thay đổi tthai: mã 4/5 cảnh báo thông tin, mã 6 ghi một vi phạm (RISK-FR-005)
```gherkin
Feature: Kiểm tra trạng thái nghiệp vụ hóa đơn
  As a RISK
  I want to Xử lý khi tthai của hóa đơn thay đổi
  So that Cảnh báo thông tin và vi phạm được ghi đúng theo mã trạng thái

  Scenario: Hóa đơn đã bị thay thế
    Given Hóa đơn mua vào đã lưu với tthai khác 4
    When tthai chuyển sang 4
    Then Hệ thống ghi nhận cảnh báo thông tin
    And Hệ thống không ghi nhận vi phạm theo tiêu chí trạng thái
    And Cảnh báo này không tự làm thay đổi kết quả rủi ro tổng thể

  Scenario: Hóa đơn đã bị hủy
    Given Hóa đơn mua vào đã lưu với tthai khác 6
    When tthai chuyển sang 6
    Then Hệ thống ghi nhận cảnh báo và 01 vi phạm
    And Kết quả được chuyển sang RISK-FR-008 để tổng hợp lại

  Scenario: Lần lưu đầu tiên
    Given Hóa đơn mua vào được lưu lần đầu với tthai = 6
    When RISK xử lý tiêu chí trạng thái
    Then Hệ thống không ghi nhận vi phạm trạng thái chỉ vì lần lưu đầu tiên
```

### RISK-AC-007: Kiểm tra XML, chữ ký số và độ tương đồng tên/địa chỉ (RISK-FR-006)
```gherkin
Feature: Kiểm tra XML, chữ ký số và thông tin người bán/người mua
  As a RISK
  I want to Phát hiện XML lỗi, chữ ký không hợp lệ và sai lệch tên/địa chỉ
  So that Vi phạm hoặc thiếu dữ liệu được ghi nhận đúng loại hóa đơn

  Scenario: Hóa đơn phải có XML nhưng thiếu file
    Given Hóa đơn mua vào thuộc trường hợp phải có XML và không có file XML
    When RISK thực hiện RISK-FR-006
    Then Hệ thống ghi nhận lý do "Thiếu file XML"
    And Kết quả tổng thể là Cảnh báo sau khi tổng hợp

  Scenario: Hóa đơn gửi bảng tổng hợp không có XML
    Given Hóa đơn mua vào gửi bảng tổng hợp và không có XML
    When RISK thực hiện RISK-FR-006
    Then Hệ thống ghi nhận cảnh báo thông tin "Hóa đơn gửi bảng tổng hợp không có XML"
    And Việc thiếu XML trong trường hợp này không tự làm kết quả tổng thể thành Cảnh báo

  Scenario: Độ tương đồng tên người bán dưới 95%
    Given Hóa đơn có XML hợp lệ
    And Tên người bán trên hóa đơn có độ tương đồng dưới 95% so với tên doanh nghiệp tra cứu theo MST
    When RISK đối chiếu tên người bán
    Then Hệ thống ghi nhận vi phạm "Sai tên đơn vị bán hàng"

  Scenario: XML sai cú pháp hoặc thiếu cây thẻ
    Given Hóa đơn mua vào có file XML sai cú pháp hoặc thiếu cây thẻ
    When RISK thực hiện RISK-FR-006
    Then Hệ thống ghi nhận vi phạm độc lập "Lỗi XML"
    And Các nội dung kiểm tra độc lập khác vẫn được thực hiện nếu đủ dữ liệu

  Scenario: DigestValue không khớp nội dung đã ký
    Given Hóa đơn có XML và dữ liệu chữ ký số
    And Mã băm SHA-256 trên khối DLHDon không khớp giá trị DigestValue
    When RISK kiểm tra tính toàn vẹn dữ liệu sau ký
    Then Hệ thống ghi nhận vi phạm "Dữ liệu hóa đơn đã bị can thiệp, chỉnh sửa trái phép sau khi ký số"

  Scenario: Chứng thư số hết hiệu lực tại thời điểm ký
    Given Hóa đơn có signingTime nằm ngoài khoảng validFrom đến validTo của chứng thư số
    When RISK kiểm tra hiệu lực chứng thư số
    Then Hệ thống ghi nhận vi phạm "Chữ ký số đã hết hiệu lực tại thời điểm ký"

  Scenario: Độ tương đồng địa chỉ người bán dưới 95%
    Given Hóa đơn có XML hợp lệ
    And Địa chỉ người bán trên hóa đơn có độ tương đồng dưới 95% so với địa chỉ doanh nghiệp tra cứu theo MST
    When RISK đối chiếu địa chỉ người bán
    Then Hệ thống ghi nhận vi phạm "Sai địa chỉ đơn vị bán hàng"

  Scenario: Độ tương đồng tên người mua dưới 95%
    Given Hóa đơn có XML hợp lệ
    And Tên người mua trên hóa đơn có độ tương đồng dưới 95% so với tên đăng ký của tài khoản doanh nghiệp
    When RISK đối chiếu tên người mua
    Then Hệ thống ghi nhận vi phạm "Sai tên đơn vị mua hàng"

  Scenario: Độ tương đồng địa chỉ người mua dưới 95%
    Given Hóa đơn có XML hợp lệ
    And Địa chỉ người mua trên hóa đơn có độ tương đồng dưới 95% so với địa chỉ đăng ký của tài khoản doanh nghiệp
    When RISK đối chiếu địa chỉ người mua
    Then Hệ thống ghi nhận vi phạm "Sai địa chỉ đơn vị mua hàng"

  Scenario: Hóa đơn MTT thiếu chữ ký số
    Given Hóa đơn mua vào máy tính tiền thiếu chữ ký số
    When RISK thực hiện RISK-FR-006
    Then Hệ thống bỏ qua kiểm tra tính toàn vẹn dữ liệu và hiệu lực chứng thư số
    And Việc thiếu chữ ký số không tự làm kết quả tổng thể thành Cảnh báo
    And Các kiểm tra độc lập còn đủ dữ liệu vẫn được thực hiện
```

### RISK-AC-008: Ghi nhận vi phạm khi ngày ký khác ngày lập hóa đơn (RISK-FR-007)
```gherkin
Feature: Đối chiếu ngày ký với ngày lập hóa đơn
  As a RISK
  I want to Phát hiện hóa đơn có ngày ký khác ngày lập
  So that Vi phạm được chuyển sang bước tổng hợp

  Scenario: Ngày ký khác ngày lập
    Given Hóa đơn mua vào có ngày lập 10/03/2026 và ngày ký 11/03/2026
    When RISK thực hiện RISK-FR-007
    Then Hệ thống ghi nhận cảnh báo "Ngày ký hóa đơn không trùng ngày lập"
    And Hệ thống tính 01 vi phạm

  Scenario: Hóa đơn BTH thiếu ngày ký
    Given Hóa đơn gửi bảng tổng hợp thiếu ngày ký
    When RISK thực hiện RISK-FR-007
    Then Hệ thống bỏ qua đối chiếu ngày ký với ngày lập
    And Việc thiếu ngày ký không tự làm kết quả tổng thể thành Cảnh báo
```

### RISK-AC-009: Tổng hợp năm nhóm tiêu chí thành Cảnh báo hoặc Hợp lệ (RISK-FR-008)
```gherkin
Feature: Tổng hợp và lưu kết quả kiểm tra rủi ro
  As a RISK
  I want to Tổng hợp năm nhóm tiêu chí đánh giá rủi ro
  So that Hóa đơn mua vào có kết quả Cảnh báo hoặc Hợp lệ

  Scenario: Có ít nhất một vi phạm
    Given Hóa đơn mua vào có ít nhất một vi phạm từ RISK-FR-003 đến RISK-FR-007
    When RISK thực hiện RISK-FR-008
    Then Kết quả tổng thể là Cảnh báo
    And Kết quả tình trạng MST của RISK-FR-002 không tham gia phép tổng hợp

  Scenario: Không có vi phạm và không thiếu dữ liệu ảnh hưởng kết luận
    Given Năm nhóm tiêu chí không có vi phạm
    And Không có thiếu dữ liệu bắt buộc ảnh hưởng đến khả năng kết luận
    And Chỉ có cảnh báo thông tin không ảnh hưởng kết quả tổng thể
    When RISK thực hiện RISK-FR-008
    Then Kết quả tổng thể là Hợp lệ
```

### RISK-AC-010: Tra cứu một hoặc nhiều MST/CCCD và xuất Excel (RISK-FR-009)
```gherkin
Feature: Tra cứu MST hoặc CCCD
  As a Kế toán viên
  I want to Tra cứu một hoặc nhiều mã và xuất kết quả
  So that Tôi kiểm tra thông tin đối tác mà không làm đổi kết quả rủi ro hóa đơn

  Scenario: Tra cứu một MST thành công
    Given Kế toán viên đang ở màn hình tra cứu MST
    When Người dùng nhập MST "0100109106" và chọn Tìm kiếm
    Then Hệ thống hiển thị kết quả tra cứu tương ứng

  Scenario: Không tìm thấy thông tin
    Given Người dùng tra cứu một mã có dữ liệu nhưng nguồn không tìm thấy
    When Hệ thống nhận kết quả tra cứu
    Then Hệ thống vẫn hiển thị dòng kết quả
    And Cột tình trạng hiển thị "Không tìm thấy thông tin"

  Scenario: Xuất Excel
    Given Màn hình đang hiển thị các dòng kết quả, gồm dòng không tìm thấy thông tin
    When Người dùng chọn xuất Excel
    Then Hệ thống xuất toàn bộ dòng đang hiển thị, giữ nguyên nội dung và thứ tự
    And Việc tra cứu và xuất Excel không làm thay đổi kết quả kiểm tra rủi ro của hóa đơn

  Scenario: Tra cứu Excel bỏ dòng trống và mã trùng
    Given Người dùng chọn file Excel có dòng trống và có mã bị lặp trong phạm vi cột và dòng đã khai báo
    When Người dùng thực hiện tra cứu nhiều mã
    Then Hệ thống bỏ qua dòng trống và loại giá trị trùng trước khi gửi yêu cầu tra cứu

  Scenario: File Excel hoặc phạm vi không có giá trị để tra cứu
    Given File Excel hoặc phạm vi dữ liệu được chọn không có giá trị để tra cứu
    When Người dùng thực hiện tra cứu nhiều mã
    Then Hệ thống thông báo "Không tìm thấy dữ liệu"
    And Hệ thống không thực hiện tra cứu

  Scenario: Mã sai định dạng vẫn được gửi tra cứu
    Given Người dùng tra cứu một mã có dữ liệu nhưng sai định dạng
    When Hệ thống gửi yêu cầu tra cứu
    Then Hệ thống không loại mã chỉ vì sai định dạng
    And Nếu nguồn không tìm thấy thông tin, cột tình trạng hiển thị "Không tìm thấy thông tin"

  Scenario: Xuất Excel khi không có dòng kết quả
    Given Màn hình tra cứu không có dòng kết quả
    When Người dùng chọn xuất Excel
    Then Hệ thống thông báo "Không tìm thấy dữ liệu"
    And Hệ thống không tải file
```

