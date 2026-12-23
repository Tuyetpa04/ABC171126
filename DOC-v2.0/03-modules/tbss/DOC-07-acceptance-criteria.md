# DOC-07 — Tiêu chí Nghiệm thu Phân hệ Quản lý Thông báo Sai sót (TBSS)

| Phiên bản | Ngày | Tác giả | Trạng thái |
|---|---|---|---|
| 2.1 | 2026-12-23 | BA | Draft |

> **Phân hệ:** `TBSS` — Quản lý Thông báo Hóa đơn Sai sót (Mẫu 04/SS-HĐĐT)
> **Tài liệu đối chiếu:** FS-TBSS v0.2; DOC-04 Business Rules; DOC-05 Use Cases; DOC-06 SRS.

---

## 1. Danh sách Tiêu chí Nghiệm thu (Acceptance Criteria)

| Mã AC | Tiêu đề Kịch bản | Ca sử dụng liên quan | Yêu cầu liên quan |
|:---:|---|:---:|:---:|
| **TBSS-AC-001** | Tra cứu danh sách 04/SS theo từng hóa đơn | TBSS-UC-001 | TBSS-FR-001 |
| **TBSS-AC-002** | Xem bản thể hiện và điều hướng đến hóa đơn gốc | TBSS-UC-002 | TBSS-FR-002 |
| **TBSS-AC-003** | Khởi tạo đồng bộ thủ công 04/SS qua SYNC | TBSS-UC-004 | TBSS-FR-004 |
| **TBSS-AC-004** | Tải bản in/XML thông báo 04/SS | TBSS-UC-003 | TBSS-FR-003 |
| **TBSS-AC-005** | Phân loại và liên kết khi tiếp nhận thông báo 04/SS | — | TBSS-FR-005 |
| **TBSS-AC-006** | Bổ sung liên kết khi hóa đơn mới được đồng bộ | — | TBSS-FR-006 |

---

## 2. Đặc tả Kịch bản Nghiệm thu (Gherkin Scenarios)

### TBSS-AC-001: Tra cứu danh sách 04/SS theo từng hóa đơn

```gherkin
Kịch bản: Tra cứu danh sách 04/SS theo tài khoản, chiều và phiên bản
  Cho rằng Kế toán viên đã đăng nhập và có quyền truy cập tài khoản thuế
  Khi Kế toán viên mở màn hình Quản lý hóa đơn → Thông báo hóa đơn sai sót (04/SS)
  Thì Hệ thống hiển thị hai nhóm phiên bản:
    | Nhóm | Phiên bản XML |
    | 04/SS mới – Từ ngày 01/06/2025 | 2.1.0, 2.1.1 |
    | 04/SS cũ – Trước ngày 01/06/2025 | 2.0.0 |
  Và Hệ thống mặc định chọn nhóm 04/SS mới và chiều Bán ra
  Khi Kế toán viên chọn tài khoản thuế, chiều, nhóm phiên bản và điều kiện lọc
  Và Kế toán viên chọn [Tìm kiếm]
  Thì Hệ thống trả về các hóa đơn trong dshdon phù hợp với điều kiện tra cứu
  Và Mỗi hóa đơn tương ứng một dòng kết quả
  Và Một thông báo có nhiều hóa đơn được hiển thị thành nhiều dòng
  Và Thông tin cấp thông báo được thể hiện trên các dòng hóa đơn tương ứng

Kịch bản: Không có dữ liệu phù hợp
  Cho rằng Kế toán viên đã nhập điều kiện tra cứu hợp lệ
  Khi Kế toán viên chọn [Tìm kiếm] và không có bản ghi phù hợp
  Thì Hệ thống hiển thị “Không có dữ liệu”

Kịch bản: Khoảng ngày không hợp lệ
  Cho rằng Kế toán viên đang nhập điều kiện tra cứu
  Khi Từ ngày lớn hơn Đến ngày
  Và Kế toán viên chọn [Tìm kiếm]
  Thì Hệ thống thông báo lỗi
  Và Không thực hiện truy vấn
```

---

### TBSS-AC-002: Xem bản thể hiện và điều hướng đến hóa đơn gốc

```gherkin
Kịch bản: Xem bản thể hiện thông báo theo phiên bản XML
  Cho rằng Kế toán viên đang xem danh sách 04/SS và có quyền truy cập thông báo được chọn
  Khi Kế toán viên chọn [Xem] tại một thông báo
  Thì Hệ thống hiển thị bản thể hiện theo đúng PBan của XML nguồn
  Và Bảng chi tiết hiển thị các dòng hóa đơn được kê khai trong dshdon
  Và Hệ thống chỉ thể hiện các trường có trong dữ liệu của phiên bản tương ứng

Kịch bản: Mở hóa đơn gốc từ bảng chi tiết thông báo
  Cho rằng Kế toán viên đang xem bản thể hiện thông báo có dòng hóa đơn đã liên kết
  Khi Kế toán viên nhấn vào số hóa đơn trong bảng chi tiết
  Thì Hệ thống mở màn hình chi tiết hóa đơn gốc tương ứng tại INVOIC
  Khi Kế toán viên đóng màn hình chi tiết hóa đơn
  Thì Hệ thống quay lại cửa sổ xem thông báo
```

---

### TBSS-AC-003: Khởi tạo đồng bộ thủ công 04/SS qua SYNC

```gherkin
Kịch bản: Gửi yêu cầu đồng bộ thủ công hợp lệ
  Cho rằng Kế toán viên có quyền thao tác với tài khoản thuế đã được cấu hình tại TAXACC
  Khi Kế toán viên chọn tài khoản thuế và khoảng thời gian hợp lệ
  Và Kế toán viên chọn [Đồng bộ 04/SS]
  Thì TBSS gửi yêu cầu gồm tài khoản thuế và khoảng thời gian sang SYNC
  Và TBSS hiển thị trạng thái hoặc kết quả phản hồi do SYNC cung cấp

Kịch bản: Không gửi yêu cầu khi khoảng thời gian không hợp lệ
  Cho rằng Kế toán viên đang khởi tạo đồng bộ thủ công
  Khi Từ ngày lớn hơn Đến ngày
  Và Kế toán viên chọn [Đồng bộ 04/SS]
  Thì Hệ thống thông báo lỗi
  Và TBSS không gửi yêu cầu sang SYNC

Kịch bản: SYNC phản hồi không có thông báo mới
  Cho rằng TBSS đã gửi yêu cầu đồng bộ hợp lệ sang SYNC
  Khi SYNC phản hồi không có thông báo mới
  Thì TBSS hiển thị kết quả không có dữ liệu mới

Kịch bản: Phân định trách nhiệm kết nối CQT
  Khi Kế toán viên khởi tạo đồng bộ thủ công tại TBSS
  Thì TBSS chỉ gửi yêu cầu sang SYNC
  Và TBSS không trực tiếp gọi API CQT hoặc thực hiện retry kết nối CQT
```

---

### TBSS-AC-004: Tải bản in/XML thông báo 04/SS

```gherkin
Kịch bản: Tải bản in của thông báo
  Cho rằng Kế toán viên đang ở danh sách 04/SS và có quyền truy cập thông báo được chọn
  Khi Kế toán viên chọn [Tải bản in]
  Thì Hệ thống kết xuất tệp theo đúng PBan của XML nguồn
  Và Trình duyệt tải tệp về thiết bị người dùng

Kịch bản: Tải XML gốc của thông báo
  Cho rằng XML gốc của thông báo đã được SYNC lưu và cung cấp
  Khi Kế toán viên chọn [Tải XML] tại thông báo tương ứng
  Thì Hệ thống cung cấp nguyên XML gốc đã lưu
  Và Không chỉnh sửa hoặc tái tạo nội dung XML nguồn

Kịch bản: Không thể cung cấp tệp
  Cho rằng Kế toán viên yêu cầu tải tệp của một thông báo
  Khi Không tìm thấy XML gốc hoặc PBan không hợp lệ, hoặc quá trình kết xuất/tải tệp thất bại
  Thì Hệ thống thông báo lỗi phù hợp
  Và Cho phép Kế toán viên thực hiện lại thao tác
```

---

### TBSS-AC-005: Phân loại và liên kết khi tiếp nhận thông báo 04/SS

```gherkin
Kịch bản: Tiếp nhận thông báo và phân loại chiều
  Cho rằng SYNC đã lưu thông báo 04/SS và chuyển dữ liệu sang TBSS
  Khi TBSS tiếp nhận thông báo
  Thì TBSS xác định chiều theo các quy tắc phân loại tại DOC-04
  Và Không tự gán chiều khi dữ liệu chưa đủ căn cứ
  Và Thông báo chưa xác định chiều được bảo toàn

Kịch bản: Liên kết các hóa đơn đã tồn tại
  Cho rằng thông báo đã đủ điều kiện xác định chiều
  Và INVOIC đã có một hoặc nhiều hóa đơn tương ứng với các dòng trong dshdon
  Khi TBSS thực hiện đối chiếu theo bộ khóa và điều kiện tại DOC-04
  Thì TBSS ghi nhận quan hệ liên kết đối với từng dòng tìm được hóa đơn phù hợp
  Và Không tạo quan hệ liên kết trùng
  Và Việc một dòng không khớp không làm dừng xử lý các dòng còn lại

Kịch bản: Không tìm thấy hóa đơn tương ứng
  Cho rằng thông báo đã được tiếp nhận và có dòng hóa đơn chưa tìm thấy hóa đơn trong INVOIC
  Khi TBSS hoàn tất đối chiếu
  Thì TBSS không tạo quan hệ liên kết cho dòng chưa khớp
  Và Bảo toàn thông báo và dòng hóa đơn để có thể xử lý khi hóa đơn được đồng bộ về sau
```

---

### TBSS-AC-006: Bổ sung liên kết khi hóa đơn mới được đồng bộ

```gherkin
Kịch bản: Tìm thông báo đã tồn tại khi hóa đơn mới được đồng bộ
  Cho rằng INVOIC đã đồng bộ và lưu thành công một hóa đơn mới
  Và TBSS đã tiếp nhận các thông báo 04/SS trước đó
  Khi TBSS tiếp nhận sự kiện hóa đơn mới từ INVOIC
  Thì TBSS sử dụng bộ khóa tại DOC-04 để tìm các dòng hóa đơn trong những thông báo đã tồn tại
  Và Phạm vi tìm kiếm bao gồm cả thông báo đã có liên kết với hóa đơn khác

Kịch bản: Bổ sung quan hệ liên kết phù hợp
  Cho rằng TBSS tìm thấy một hoặc nhiều dòng thông báo khớp với hóa đơn mới
  Khi Thông báo đã được phân loại phù hợp và thỏa mãn điều kiện liên kết tại DOC-04
  Thì TBSS ghi nhận quan hệ liên kết còn thiếu giữa hóa đơn mới và từng thông báo tương ứng
  Và Không tạo quan hệ liên kết đã tồn tại
  Và Không thay đổi nội dung thông báo nguồn hoặc trạng thái nghiệp vụ của hóa đơn

Kịch bản: Chưa đủ điều kiện liên kết
  Cho rằng TBSS tìm thấy thông báo nhưng dữ liệu chưa đủ căn cứ phân loại hoặc liên kết
  Khi TBSS xử lý sự kiện hóa đơn mới
  Thì TBSS không tạo quan hệ liên kết
  Và Giữ nguyên dữ liệu thông báo để có thể xử lý khi đủ điều kiện
```
