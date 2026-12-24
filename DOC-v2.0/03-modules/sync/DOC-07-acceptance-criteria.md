# DOC-07 — Tiêu chí Nghiệm thu Phân hệ Đồng bộ Dữ liệu (SYNC)

| **Phiên bản** | **Ngày**   | **Tác giả** | **Trạng thái** |
| ------------- | ---------- | ----------- | -------------- |
| 0.1           | 2026-12-22 | BA          | Draft          |

> **Tiêu chuẩn tham khảo:** Gherkin BDD (Given / When / Then)  
> **Phân hệ:** `SYNC` — Đồng bộ dữ liệu từ cơ quan thuế  
> **Căn cứ tài liệu gốc:** Tiêu chí chấp nhận của từng FR trong `FS-SYNC.md`.  
> **Ánh xạ FR:** DOC-07 theo 10 FR của DOC-06. FS-SYNC còn 9 FR.

---

## 1. Danh mục Tiêu chí Chấp nhận

| AC ID | FR ID | Tên Kịch bản Nghiệm thu | Mức ưu tiên |
|:---:|:---:|---|:---:|
| **SYNC-AC-001** | SYNC-FR-001 | Tiếp nhận yêu cầu đồng bộ thủ công | Must |
| **SYNC-AC-002** | SYNC-FR-002 | Tiếp nhận yêu cầu đồng bộ tự động | Must |
| **SYNC-AC-003** | SYNC-FR-003 | Đồng bộ danh sách và thông tin hóa đơn | Must |
| **SYNC-AC-004** | SYNC-FR-004 | Đồng bộ chi tiết và XML hóa đơn theo pipeline | Must |
| **SYNC-AC-005** | SYNC-FR-005 | Đồng bộ bổ sung dữ liệu hóa đơn | Must |
| **SYNC-AC-006** | SYNC-FR-006 | Đồng bộ dữ liệu thông báo 04/SS | Must |
| **SYNC-AC-007** | SYNC-FR-007 | Quản lý cấu hình đồng bộ theo đối tượng | Must |
| **SYNC-AC-008** | SYNC-FR-008 | Lập lịch và khởi tạo yêu cầu đồng bộ tự động | Must |
| **SYNC-AC-009** | SYNC-FR-009 | Bù đồng bộ khi thay đổi cấu hình luồng | Should |
| **SYNC-AC-010** | SYNC-FR-010 | Tra cứu lịch sử và nhật ký đồng bộ | Must |

---

## 2. Kịch bản Gherkin Chi tiết

### SYNC-AC-001: Tiếp nhận yêu cầu đồng bộ thủ công (SYNC-FR-001)

```gherkin
Feature: Tiếp nhận yêu cầu đồng bộ thủ công
  Scenario: Yêu cầu hợp lệ → tạo job và trả mã tham chiếu mà không chờ đồng bộ xong.
    Given hệ thống SYNC đáp ứng các tiền điều kiện của SYNC-FR-001
    When yêu cầu được kích hoạt và xử lý theo đặc tả SYNC-FR-001
    Then Yêu cầu hợp lệ → tạo job và trả mã tham chiếu mà không chờ đồng bộ xong.
    And Yêu cầu trùng job đang chạy hoặc đang chờ → bị chặn kèm mã job hiện có. Luồng đang có job khác (không trùng) → job được xếp hàng.
    And Tham số thiếu hoặc sai kiểu → bị từ chối, không tạo job.
    And Mỗi yêu cầu được ghi thành một trigger.|
```

### SYNC-AC-002: Tiếp nhận yêu cầu đồng bộ tự động (SYNC-FR-002)

```gherkin
Feature: Tiếp nhận yêu cầu đồng bộ tự động
  Scenario: Yêu cầu tự động được ghi với phương thức Tự động.
    Given hệ thống SYNC đáp ứng các tiền điều kiện của SYNC-FR-002
    When yêu cầu được kích hoạt và xử lý theo đặc tả SYNC-FR-002
    Then Yêu cầu tự động được ghi với phương thức Tự động.
    And Luồng đang có job chạy hoặc đang chờ thì lượt tự động bị bỏ, không tạo job.
    And Yêu cầu trùng không tạo job thứ hai.|
```

### SYNC-AC-003: Đồng bộ danh sách và thông tin hóa đơn (SYNC-FR-003)

```gherkin
Feature: Đồng bộ danh sách và thông tin hóa đơn
  Scenario: Đồng bộ lại cùng khoảng ngày không tạo hóa đơn trùng.
    Given hệ thống SYNC đáp ứng các tiền điều kiện của SYNC-FR-003
    When yêu cầu được kích hoạt và xử lý theo đặc tả SYNC-FR-003
    Then Đồng bộ lại cùng khoảng ngày không tạo hóa đơn trùng.
    And Đồng bộ lại không làm mất hoặc thay đổi nhãn, ghi chú, tệp đính kèm và dữ liệu người dùng/nghiệp vụ khác do INVOIC quản lý; ngày kê khai xử lý theo SYNC-BR-003 và cấu hình TAXACC-BR-011; `hide_status` không bị SYNC thay đổi.
    And Chunk xong là kết quả chunk đó hiển thị cho bên đọc ngay, không chờ chunk khác.
    And Lỗi một chunk không làm mất kết quả chunk khác; `last_sync_date` không nhảy qua chunk lỗi.
    And Đồng bộ thủ công không cập nhật `last_sync_date`.
    And Mỗi hóa đơn chỉ tính hạn mức một lần.
    And Hóa đơn thường và MTT cùng pipeline, phân biệt bằng tham số loại hóa đơn.
    And Khi dữ liệu nguồn có thông tin hóa đơn liên quan, SYNC lưu thông tin định danh và quan hệ tương ứng.
    And Khi hóa đơn liên quan chưa tồn tại, SYNC vẫn lưu thông tin quan hệ để đối chiếu sau khi hóa đơn liên quan được đồng bộ.
    And SYNC xác định và lưu ngày kê khai theo căn cứ/cấu hình được cung cấp.
    And Đồng bộ lại không làm thay đổi `hide_status`; trường này do INVOIC quản lý.|
```

### SYNC-AC-004: Đồng bộ chi tiết và XML hóa đơn theo pipeline (SYNC-FR-004)

```gherkin
Feature: Đồng bộ chi tiết và XML hóa đơn theo pipeline
  Scenario: Kết thúc job có số hóa đơn thiếu chi tiết, thiếu XML, không tải được.
    Given hệ thống SYNC đáp ứng các tiền điều kiện của SYNC-FR-004
    When yêu cầu được kích hoạt và xử lý theo đặc tả SYNC-FR-004
    Then Kết thúc job có số hóa đơn thiếu chi tiết, thiếu XML, không tải được.
    And Hết hạn mức thì dừng phần chưa tải, giữ phần đã tải.
    And Không ghi đè dữ liệu người dùng và tệp đính kèm, gồm PDF nhà cung cấp người dùng cập nhật; `hide_status` không bị SYNC thay đổi.
    And Trạng thái chi tiết và XML được ghi nhận độc lập theo từng hóa đơn.|
```

### SYNC-AC-005: Đồng bộ bổ sung dữ liệu hóa đơn (SYNC-FR-005)

```gherkin
Feature: Đồng bộ bổ sung dữ liệu hóa đơn
  Scenario: Job bổ sung có ưu tiên cao hơn job thủ công và tự động trong hàng đợi.
    Given hệ thống SYNC đáp ứng các tiền điều kiện của SYNC-FR-005
    When yêu cầu được kích hoạt và xử lý theo đặc tả SYNC-FR-005
    Then Job bổ sung có ưu tiên cao hơn job thủ công và tự động trong hàng đợi.
    And Trạng thái tra cứu được theo từng hóa đơn trong tập yêu cầu.
    And Không ghi đè dữ liệu người dùng và tệp đính kèm, gồm PDF nhà cung cấp người dùng cập nhật.
    And SYNC không tự lấy PDF từ nhà cung cấp.
    And Lỗi phiên CQT thể hiện bằng trạng thái Chờ phiên để INVOIC hiển thị hướng dẫn.|
```

### SYNC-AC-006: Đồng bộ dữ liệu thông báo 04/SS (SYNC-FR-006)

```gherkin
Feature: Đồng bộ dữ liệu thông báo 04/SS
  Scenario: SYNC lưu mọi thông báo lấy về.
    Given hệ thống SYNC đáp ứng các tiền điều kiện của SYNC-FR-006
    When yêu cầu được kích hoạt và xử lý theo đặc tả SYNC-FR-006
    Then SYNC lưu mọi thông báo lấy về.
    And Đồng bộ lại cùng khoảng thời gian không tạo thông báo trùng.
    And XML gốc của mỗi thông báo lưu nguyên vẹn và truy xuất được.
    And Lỗi một thông báo không làm mất các thông báo khác.
    And Sau lưu, event 04/SS được phát cho TBSS.
    And 04/SS tự động chỉ chạy sau khi job hóa đơn hoàn tất hoặc hoàn tất một phần.|
```

### SYNC-AC-007: Quản lý cấu hình đồng bộ theo đối tượng (SYNC-FR-007)

```gherkin
Feature: Quản lý cấu hình đồng bộ theo đối tượng
  Scenario: Mỗi đối tượng có cấu hình độc lập.
    Given hệ thống SYNC đáp ứng các tiền điều kiện của SYNC-FR-007
    When yêu cầu được kích hoạt và xử lý theo đặc tả SYNC-FR-007
    Then Mỗi đối tượng có cấu hình độc lập.
    And Chỉ Admin SYNC xem và sửa cấu hình.
    And Đủ tham số bắt buộc mới lưu được.
    And Tắt Bật đồng bộ tự động thì không phát sinh job tự động cho đối tượng đó.
    And Sửa cấu hình không làm thay đổi cấu hình luồng của tài khoản trên TAXACC.
    And Sửa cấu hình không hủy job đang chạy.|
```

### SYNC-AC-008: Lập lịch và khởi tạo yêu cầu đồng bộ tự động (SYNC-FR-008)

```gherkin
Feature: Lập lịch và khởi tạo yêu cầu đồng bộ tự động
  Scenario: Thời gian chạy và chu kỳ lấy từ cấu hình của đối tượng, không lấy từ tài khoản CQT.
    Given hệ thống SYNC đáp ứng các tiền điều kiện của SYNC-FR-008
    When yêu cầu được kích hoạt và xử lý theo đặc tả SYNC-FR-008
    Then Thời gian chạy và chu kỳ lấy từ cấu hình của đối tượng, không lấy từ tài khoản CQT.
    And Chỉ xử lý luồng đang bật; tài khoản ẩn vẫn được đồng bộ nếu đủ điều kiện.
    And Lần tự động đầu tiên lấy từ ngày bắt đầu của luồng; lần sau theo `last_sync_date` trừ cửa sổ quét lùi.
    And 04/SS tự động chỉ phát sinh sau khi job hóa đơn hoàn tất hoặc hoàn tất một phần.
    And Tài khoản đang có phiên chạy thì bỏ lượt.|
```

### SYNC-AC-009: Bù đồng bộ khi thay đổi cấu hình luồng (SYNC-FR-009)

```gherkin
Feature: Bù đồng bộ khi thay đổi cấu hình luồng
  Scenario: Lùi ngày bắt đầu về trước mốc đã xử lý thì phát sinh job bù cho khoảng được bổ sung.
    Given hệ thống SYNC đáp ứng các tiền điều kiện của SYNC-FR-009
    When yêu cầu được kích hoạt và xử lý theo đặc tả SYNC-FR-009
    Then Lùi ngày bắt đầu về trước mốc đã xử lý thì phát sinh job bù cho khoảng được bổ sung.
    And SYNC không sửa cấu hình của TAXACC.
    And Job bù được ghi nhận với phương thức Thủ công và được đưa vào hàng đợi theo chính sách của FR-001.
    And Khi luồng đang có job chạy hoặc đang chờ, job bù vẫn được giữ trong hàng đợi, không bị bỏ lượt như job tự động.
    And Khi luồng khả dụng, job bù được lấy ra xử lý theo thứ tự ưu tiên của hàng đợi thủ công; khoảng ngày cần bù được giữ nguyên.
```

### SYNC-AC-010: Tra cứu lịch sử và nhật ký đồng bộ (SYNC-FR-010)

```gherkin
Feature: Tra cứu lịch sử và nhật ký đồng bộ
  Scenario: Lọc theo tài khoản, đối tượng, phương thức (tự động/thủ công), từ ngày, đến ngày.
    Given hệ thống SYNC đáp ứng các tiền điều kiện của SYNC-FR-010
    When yêu cầu được kích hoạt và xử lý theo đặc tả SYNC-FR-010
    Then Lọc theo tài khoản, đối tượng, phương thức (tự động/thủ công), từ ngày, đến ngày.
    And Mỗi yêu cầu là một trigger; kết quả ở cấp chunk và pha.
    And Không kết luận trigger thành công chỉ vì một chunk thành công.
    And Admin SYNC xem toàn hệ thống; Agent, kế toán viên chỉ xem tài khoản được gán.
    And Mỗi lỗi hiển thị mã, nhóm, nguyên nhân, chunk/pha.
    And Nhật ký không chứa mật khẩu, token.
    And Đổi bộ lọc hoặc phân trang không tạo job mới.|
```
