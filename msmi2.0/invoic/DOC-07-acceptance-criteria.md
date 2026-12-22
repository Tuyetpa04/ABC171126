# DOC-07 — Tiêu chí Nghiệm thu Phân hệ Quản lý Hóa đơn (INVOIC)

| Phiên bản | Ngày | Trạng thái | Căn cứ |
|---|---|---|---|
| 1.0 | 22/12/2026 | Draft for review | FS-INVOIC v0.2; BRD-INVOIC v0.2 |

## 1. Mục đích và nguyên tắc

AC xác định điều kiện kiểm chứng để nghiệm thu FR. Mỗi AC có kết quả quan sát được; Gherkin dùng Given/When/Then. AC không tạo thêm quy tắc nghiệp vụ hoặc mở rộng phạm vi ngoài BRD/FS. Các kịch bản dưới đây chuẩn hóa tiêu chí đã có trong FS; nơi nguồn chưa cung cấp AC riêng được ghi rõ là cần bổ sung, không tự đặt mã giả định.

## 2. Danh mục Tiêu chí Nghiệm thu

| AC ID | FR ID | Tên kịch bản | Căn cứ |
|---|---|---|---|
| INVOIC-AC-001 | FR-001 | Lọc hóa đơn theo chiều, loại và điều kiện | FS FR-001 AC-01…AC-11 |
| INVOIC-AC-002 | FR-004 | Tải hàng loạt và xử lý dòng lỗi | FS FR-004 |
| INVOIC-AC-003 | FR-006 | Gán ngày kê khai | FS FR-006 |
| INVOIC-AC-004 | FR-006 | Hủy kê khai | FS FR-006 |
| INVOIC-AC-005 | FR-005 | Gán nhãn hàng loạt | FS FR-005 |
| INVOIC-AC-006 | FR-010 | Quản lý danh mục nhãn | FS FR-010 |
| INVOIC-AC-007 | FR-011 | Ẩn/hiện cảnh báo | FS FR-011 |
| INVOIC-AC-008 | FR-012 | Xem thông tin 04/SS và hóa đơn liên quan | FS FR-012 |
| INVOIC-AC-009 | FR-013 | Khởi tạo và theo dõi đồng bộ ngay | FS FR-013 |

## 3. Kịch bản Gherkin

### INVOIC-AC-001 — Lọc hóa đơn theo chiều, loại và điều kiện (INVOIC-FR-001)
```gherkin
Feature: Tra cứu và lọc danh sách hóa đơn
  Scenario: Lọc thành công theo chiều, tài khoản và loại hóa đơn
    Given người dùng đã đăng nhập và có quyền với tài khoản thuế được chọn
    When người dùng chọn chiều mua vào hoặc bán ra và loại hóa đơn thường hoặc MTT
    And nhập các điều kiện lọc hợp lệ rồi yêu cầu tìm kiếm
    Then hệ thống chỉ hiển thị hóa đơn thuộc đúng tài khoản, chiều, loại và thỏa tất cả điều kiện

  Scenario: Từ chối điều kiện lọc không hợp lệ
    Given người dùng đang ở màn hình danh sách hóa đơn
    When Từ ngày lớn hơn Đến ngày hoặc số hóa đơn vượt 8 ký tự hoặc MST sai định dạng
    Then hệ thống thông báo lỗi và không thực hiện truy vấn

  Scenario: Lọc chưa gán nhãn
    Given người dùng chọn điều kiện nhãn là "Chưa gán nhãn"
    When người dùng thực hiện tìm kiếm
    Then hệ thống chỉ trả về hóa đơn chưa có nhãn

  Scenario: Cấu hình cột hiển thị
    Given người dùng đang ở danh sách hóa đơn
    When người dùng thay đổi tên, độ rộng, trạng thái ẩn/hiện hoặc thứ tự cột và lưu
    Then bảng hiển thị theo cấu hình đã lưu trên trình duyệt
    When người dùng chọn Đặt lại
    Then bảng trở về cấu hình mặc định
```

### INVOIC-AC-002 — Tải hàng loạt hóa đơn và xử lý dòng lỗi (INVOIC-FR-004)
```gherkin
Feature: Tải hóa đơn
  Scenario: Tải hàng loạt trong giới hạn
    Given người dùng có quyền tải các hóa đơn đã chọn
    And số hóa đơn được chọn không vượt quá 100
    When người dùng chọn một định dạng XML hoặc PDF và xác nhận tải
    Then hệ thống tải các tệp sẵn sàng
    And nếu có dòng thiếu dữ liệu, hệ thống yêu cầu SYNC bổ sung theo từng dòng
    And ZIP chứa các tệp tải được cùng file log các hóa đơn không tải được nếu có

  Scenario: Không tải XML riêng cho hóa đơn thuộc bảng tổng hợp không có XML
    Given hóa đơn là hóa đơn không mã gửi bảng tổng hợp theo BR-006
    When người dùng yêu cầu tải XML
    Then hệ thống chặn thao tác tại INVOIC
    And không gửi yêu cầu bổ sung XML sang SYNC
```

### INVOIC-AC-003 — Gán ngày kê khai (INVOIC-FR-006)
```gherkin
Feature: Gán ngày kê khai
  Scenario: Gán ngày kê khai hợp lệ
    Given người dùng có quyền thao tác hóa đơn và hóa đơn đáp ứng điều kiện kê khai
    When người dùng chọn tiêu chí Ngày lập hoặc Ngày cấp mã phù hợp và xác nhận
    Then hệ thống lưu ngày kê khai cho hóa đơn
    And hiển thị trạng thái kê khai tương ứng

  Scenario: Cảnh báo hóa đơn bị hủy hoặc thay thế
    Given hóa đơn có trạng thái bị hủy hoặc thay thế
    When người dùng thực hiện gán ngày kê khai
    Then hệ thống hiển thị cảnh báo rủi ro loại trừ chi phí
    And chỉ tiếp tục gán sau khi người dùng xác nhận
```

### INVOIC-AC-004 — Hủy kê khai (INVOIC-FR-006)
```gherkin
Feature: Hủy kê khai
  Scenario: Hủy kê khai sau xác nhận
    Given hóa đơn đang có ngày kê khai
    When người dùng chọn Hủy kê khai và xác nhận
    Then hệ thống đặt ngày kê khai về rỗng
    And tờ khai 01/GTGT đã lưu không bị thay đổi

  Scenario: Người dùng hủy xác nhận
    Given hóa đơn đang có ngày kê khai
    When người dùng hủy hộp thoại xác nhận
    Then ngày kê khai của hóa đơn không thay đổi
```

### INVOIC-AC-005 — Gán nhãn hàng loạt (INVOIC-FR-005)
```gherkin
Feature: Gán nhãn hóa đơn
  Scenario: Bổ sung nhãn cho nhiều hóa đơn
    Given người dùng đã chọn một hoặc nhiều hóa đơn
    And nhãn cần gán tồn tại trong danh mục tài khoản
    When người dùng gán nhãn đã chọn
    Then hệ thống bổ sung nhãn vào các hóa đơn
    And giữ nguyên các nhãn đã có trước đó
```

### INVOIC-AC-006 — Quản lý danh mục nhãn (INVOIC-FR-010)
```gherkin
Feature: Quản lý danh mục nhãn
  Scenario: Từ chối tên nhãn không hợp lệ
    Given người dùng đang tạo hoặc sửa nhãn
    When tên nhãn để trống, trùng hoặc vượt quá 50 ký tự
    Then hệ thống từ chối lưu và thông báo điều kiện không hợp lệ

  Scenario: Đổi tên nhãn đang được sử dụng
    Given một nhãn đang được gắn cho các hóa đơn
    When người dùng đổi tên nhãn hợp lệ
    Then các hóa đơn đang gắn nhãn hiển thị tên mới

  Scenario: Xóa nhãn đang được sử dụng
    Given một nhãn đang được gắn cho các hóa đơn
    When người dùng yêu cầu xóa nhãn
    Then hệ thống cảnh báo và yêu cầu xác nhận
    When người dùng xác nhận xóa
    Then hệ thống gỡ nhãn khỏi các hóa đơn liên quan
    And không thay đổi dữ liệu gốc hóa đơn
```

### INVOIC-AC-007 — Ẩn/Hiện cảnh báo (INVOIC-FR-011)
```gherkin
Feature: Ẩn và hiện cảnh báo
  Scenario: Ẩn cảnh báo hàng loạt sau xác nhận
    Given người dùng chọn các hóa đơn đang ở trạng thái Cảnh báo và chưa bị ẩn
    And số lượng không vượt quá 100
    When người dùng chọn Ẩn cảnh báo và xác nhận
    Then hệ thống đặt hide_status = true
    And kết quả hiển thị chuyển thành Hợp lệ
    And tthai và ttxly không thay đổi

  Scenario: Từ chối xác nhận ẩn cảnh báo
    Given người dùng đã mở hộp thoại xác nhận ẩn cảnh báo
    When người dùng hủy thao tác
    Then hide_status và kết quả hiển thị không thay đổi

  Scenario: Hiện lại cảnh báo
    Given hóa đơn đang bị ẩn cảnh báo
    When người dùng chọn Hiện cảnh báo
    Then hệ thống bỏ cờ ẩn và yêu cầu RISK đánh giá lại
    And hiển thị kết quả RISK trả về
    And nếu đánh giá lại lỗi thì giữ kết quả kiểm tra gần nhất
```

### INVOIC-AC-008 — Xem thông tin liên quan (INVOIC-FR-012)
```gherkin
Feature: Xem thông tin liên quan của hóa đơn
  Scenario: Xem nhanh thông tin 04/SS
    Given hóa đơn có thông báo 04/SS liên quan
    When người dùng mở Thông tin liên quan
    Then hệ thống hiển thị ngày thông báo, tính chất, lý do và tình trạng tiếp nhận CQT
    And vẫn hiển thị thông báo liên quan đến hóa đơn đã bị hủy

  Scenario: Xem danh sách hóa đơn thay thế hoặc điều chỉnh
    Given hóa đơn có trạng thái thay thế, điều chỉnh, bị thay thế hoặc bị điều chỉnh
    And dữ liệu hóa đơn liên quan đã được đồng bộ
    When người dùng chọn trạng thái hóa đơn
    Then hệ thống hiển thị danh sách hóa đơn liên quan đã đồng bộ

  Scenario: Không có dữ liệu liên quan
    Given hệ thống không có dữ liệu liên quan đã đồng bộ
    When người dùng yêu cầu xem thông tin liên quan
    Then hệ thống thông báo không có dữ liệu liên quan
```

### INVOIC-AC-009 — Đồng bộ hóa đơn ngay (INVOIC-FR-013)
```gherkin
Feature: Đồng bộ hóa đơn ngay
  Scenario: Gửi yêu cầu đồng bộ hợp lệ
    Given tài khoản thuế có kết nối CQT hợp lệ
    And luồng hóa đơn được bật tại TAXACC
    When người dùng chọn khoảng ngày hợp lệ và phạm vi dữ liệu rồi xác nhận
    Then INVOIC gửi yêu cầu tới SYNC
    And hiển thị mã job và tiến độ do SYNC trả về

  Scenario: Từ chối điều kiện đầu vào không hợp lệ
    Given người dùng đang nhập yêu cầu đồng bộ
    When khoảng ngày không hợp lệ, có ngày tương lai hoặc Từ ngày trước ngày bắt đầu luồng
    Then INVOIC từ chối yêu cầu
    And không gọi SYNC

  Scenario: Yêu cầu trùng job
    Given đã tồn tại job cùng yêu cầu đang chạy hoặc chờ
    When người dùng gửi yêu cầu trùng
    Then hệ thống hiển thị tiến độ job hiện có
    And không tạo job thứ hai

  Scenario: Chọn nhiều loại hóa đơn
    Given người dùng chọn nhiều loại hóa đơn đang bật
    When người dùng xác nhận đồng bộ
    Then hệ thống gửi yêu cầu riêng cho từng loại hóa đơn

  Scenario: Đồng bộ thủ công hoàn tất
    Given SYNC đã tiếp nhận yêu cầu và trả trạng thái job
    When job hoàn tất hoặc hoàn tất một phần
    Then INVOIC hiển thị trạng thái và thống kê do SYNC trả về
    And không tự suy luận kết quả
    And không thay đổi last_sync_date
```

## 4. FR chưa có AC độc lập đầy đủ trong nguồn

| FR | Nội dung cần có AC chi tiết |
|---|---|
| INVOIC-FR-002 | Chọn nguồn PDF theo thứ tự ưu tiên; fallback HTML; đồng bộ chi tiết; tra cứu CQT/CAPTCHA; lỗi/Chờ phiên |
| INVOIC-FR-003 | Xem XML chỉ đọc; ưu tiên XML CQT; thiếu XML; không có XML; hóa đơn BTH |
| INVOIC-FR-007 | Kiểm tra định dạng/dung lượng/số lượng; mã hóa; quyền xem/tải; PDF NCC mới nhất và fallback bản trước |
| INVOIC-FR-008 | Tạo/sửa ghi chú; giới hạn 500 ký tự; xóa trắng để gỡ |
| INVOIC-FR-009 | In một/hàng loạt; giới hạn 100; chọn bản thể hiện; SYNC lỗi/Chờ phiên |

## 5. Quy tắc nghiệm thu chung

- Người dùng chỉ kiểm thử/thao tác trong phạm vi tài khoản thuế được phân quyền (BR-003).
- Trạng thái job và nguyên nhân đồng bộ phải hiển thị theo dữ liệu SYNC trả về; INVOIC không tự suy luận (BR-020).
- Đồng bộ lại không được ghi đè dữ liệu do người dùng quản lý: ngày kê khai, nhãn, ghi chú, tệp đính kèm và hide_status.
- Dữ liệu ngày tháng/số lượng trong test phải là dữ liệu kiểm thử, không phải giá trị nghiệp vụ mặc định.
