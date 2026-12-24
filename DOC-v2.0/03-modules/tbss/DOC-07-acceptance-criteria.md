# DOC-07 — Tiêu chí Nghiệm thu Phân hệ Quản lý Thông báo Sai sót (TBSS)

| **Phiên bản** | **Ngày**   | **Tác giả** | **Trạng thái** |
| ------------- | ---------- | ----------- | -------------- |
| 0.1           | 2026-12-22 | BA          | Draft          |

> **Phân hệ:** `TBSS` — Quản lý Thông báo Hóa đơn Sai sót (Mẫu 04/SS-HĐĐT)  
> **Tài liệu đối chiếu:** FS-TBSS v0.2; DOC-04 Business Rules; DOC-05 Use Cases; DOC-06 SRS.
>
> **Quy ước dữ liệu kiểm thử:** Các MST, mã thông báo và thông tin hóa đơn trong tài liệu là dữ liệu giả lập phục vụ nghiệm thu, không đại diện dữ liệu khách hàng thực tế.

---

## 1. Danh sách Tiêu chí Nghiệm thu (Acceptance Criteria)

| Mã AC | Tiêu đề Kịch bản | Ca sử dụng liên quan | Yêu cầu liên quan |
|:---:|---|:---:|:---:|
| **TBSS-AC-001** | Tra cứu danh sách 04/SS theo từng hóa đơn | TBSS-UC-001 | TBSS-FR-001 |
| **TBSS-AC-002** | Xem bản thể hiện và điều hướng đến hóa đơn gốc | TBSS-UC-002 | TBSS-FR-002 |
| **TBSS-AC-003** | Khởi tạo đồng bộ thủ công 04/SS qua SYNC | TBSS-UC-004 | TBSS-FR-004 |
| **TBSS-AC-004** | Tải bản in/XML thông báo 04/SS | TBSS-UC-003 | TBSS-FR-003 |
| **TBSS-AC-005** | Phân loại và liên kết khi tiếp nhận thông báo 04/SS | TBSS-UC-005 | TBSS-FR-005 |
| **TBSS-AC-006** | Bổ sung liên kết khi hóa đơn mới được đồng bộ | TBSS-UC-005 | TBSS-FR-006 |

---

## 2. Đặc tả Kịch bản Nghiệm thu (Gherkin Scenarios)

### TBSS-AC-001: Tra cứu danh sách 04/SS theo từng hóa đơn

**Dữ liệu kiểm thử**

| Thuộc tính | Giá trị |
|---|---|
| Tài khoản thuế | MST 0100000001 |
| Khoảng ngày thông báo | 01/10/2026–31/10/2026 |
| Nhóm phiên bản | 04/SS mới – PBan 2.1.0, 2.1.1 |
| Chiều mặc định | Bán ra |
| Thông báo mẫu | TB-2026-001, PBan 2.1.0, ngày thông báo 15/10/2026 |
| Các dòng trong dshdon | Hóa đơn 0000123 và hóa đơn 0000124 |

```gherkin
Kịch bản: Tra cứu theo tài khoản, chiều, phiên bản và khoảng ngày
  Cho rằng Kế toán viên đã đăng nhập và được phân quyền tài khoản thuế 0100000001
  Và dữ liệu có thông báo TB-2026-001, PBan 2.1.0, ngày thông báo 15/10/2026
  Và dshdon của thông báo có hai hóa đơn 0000123 và 0000124
  Khi Kế toán viên mở Quản lý hóa đơn → Thông báo hóa đơn sai sót (04/SS)
  Thì Hệ thống mặc định chọn nhóm 04/SS mới và chiều Bán ra
  Khi Kế toán viên chọn tài khoản 0100000001
  Và nhập Từ ngày 01/10/2026, Đến ngày 31/10/2026
  Và chọn [Tìm kiếm]
  Thì Hệ thống hiển thị hai dòng kết quả tương ứng hóa đơn 0000123 và 0000124
  Và thông tin cấp thông báo TB-2026-001 được thể hiện trên cả hai dòng
  Và không gộp hai hóa đơn thành một dòng

Kịch bản: Lọc theo nhóm phiên bản cũ
  Cho rằng tài khoản 0100000001 có thông báo PBan 2.0.0
  Khi Kế toán viên chọn nhóm 04/SS cũ – Trước ngày 01/06/2025
  Và chọn [Tìm kiếm]
  Thì Hệ thống chỉ trả về thông báo có PBan 2.0.0
  Và hiển thị trường Tính chất theo TCTBao/TChat
  Và không hiển thị trường Loại thông báo của phiên bản 2.1.0/2.1.1

Kịch bản: Hiển thị trường theo phiên bản mới
  Cho rằng kết quả tra cứu có thông báo PBan 2.1.0 và 2.1.1
  Khi Kế toán viên xem danh sách thuộc nhóm 04/SS mới
  Thì Hệ thống hiển thị trường Loại thông báo theo XML Loai
  Và giá trị được thể hiện theo dữ liệu nguồn là Thông báo hoặc Giải trình

Kịch bản: Không có dữ liệu phù hợp
  Cho rằng tài khoản 0100000001 không có thông báo phù hợp với khoảng ngày 01/10/2026–31/10/2026
  Khi Kế toán viên chọn [Tìm kiếm]
  Thì Hệ thống hiển thị “Không có dữ liệu”

Kịch bản: Khoảng ngày không hợp lệ
  Cho rằng Kế toán viên nhập Từ ngày 31/10/2026 và Đến ngày 01/10/2026
  Khi Kế toán viên chọn [Tìm kiếm]
  Thì Hệ thống thông báo khoảng ngày không hợp lệ
  Và không thực hiện truy vấn
```

---

### TBSS-AC-002: Xem bản thể hiện và điều hướng đến hóa đơn gốc

**Dữ liệu kiểm thử**

| Thuộc tính | Dữ liệu mẫu |
|---|---|
| Thông báo thứ nhất | TB-2026-002, PBan 2.0.0, TCTBao/TChat = 1 |
| Diễn giải TChat | 1 – Hủy |
| Dòng hóa đơn | MST người bán 0100000002; khmshdon 1; khhdon C26TAA; shdon 0000201 |
| Thông báo thứ hai | TB-2026-003, PBan 2.1.0, Loai = giá trị được XSD xác định là Thông báo |
| Hóa đơn liên kết | Hóa đơn có số 0000201 tại INVOIC |

```gherkin
Kịch bản: Hiển thị bản thể hiện của PBan 2.0.0
  Cho rằng Kế toán viên có quyền truy cập thông báo TB-2026-002
  Và XML nguồn của thông báo có PBan 2.0.0 và TCTBao/TChat = 1
  Khi Kế toán viên chọn [Xem]
  Thì Hệ thống hiển thị bản thể hiện theo cấu trúc PBan 2.0.0
  Và diễn giải TChat = 1 là Hủy
  Và hiển thị dòng hóa đơn có MST người bán 0100000002, mẫu số 1, ký hiệu C26TAA, số hóa đơn 0000201

Kịch bản: Hiển thị bản thể hiện của PBan 2.1.0
  Cho rằng Kế toán viên có quyền truy cập thông báo TB-2026-003
  Và XML nguồn có PBan 2.1.0
  Và trường Loai có giá trị được XSD phiên bản 2.1.0 xác định là Thông báo
  Khi Kế toán viên chọn [Xem]
  Thì Hệ thống hiển thị bản thể hiện theo cấu trúc PBan 2.1.0
  Và hiển thị nhãn Loại thông báo là Thông báo
  Và không dùng TCTBao/TChat để diễn giải Loai của phiên bản 2.1.0

Kịch bản: Điều hướng đến hóa đơn gốc
  Cho rằng Kế toán viên đang xem TB-2026-002
  Và dòng hóa đơn số 0000201 đã liên kết với hóa đơn tương ứng tại INVOIC
  Khi Kế toán viên nhấn vào số hóa đơn 0000201
  Thì Hệ thống mở đúng màn hình chi tiết hóa đơn gốc tại INVOIC
  Khi Kế toán viên đóng màn hình chi tiết hóa đơn
  Thì Hệ thống quay lại cửa sổ xem TB-2026-002

Kịch bản: Không có quyền truy cập thông báo
  Cho rằng Kế toán viên chỉ được phân quyền MST 0100000001
  Và TB-2026-004 thuộc tài khoản thuế 0100000002
  Khi Kế toán viên yêu cầu mở TB-2026-004
  Thì Hệ thống từ chối truy cập thông báo
```

---

### TBSS-AC-003: Khởi tạo đồng bộ thủ công 04/SS qua SYNC

**Dữ liệu kiểm thử**

| Thuộc tính | Giá trị |
|---|---|
| Tài khoản đủ điều kiện | MST 0100000001, đã cấu hình kết nối tại TAXACC |
| Khoảng thời gian hợp lệ | 01/10/2026–31/10/2026 |
| Khoảng thời gian không hợp lệ | Từ ngày 31/10/2026; Đến ngày 01/10/2026 |
| Trường hợp phản hồi | SYNC trả về 3 thông báo mới / không có thông báo mới / lỗi kết nối |

```gherkin
Kịch bản: Gửi yêu cầu đồng bộ hợp lệ
  Cho rằng Kế toán viên có quyền thao tác với MST 0100000001
  Và tài khoản 0100000001 đã đủ điều kiện kết nối theo dữ liệu TAXACC
  Khi Kế toán viên chọn tài khoản 0100000001
  Và nhập Từ ngày 01/10/2026, Đến ngày 31/10/2026
  Và chọn [Đồng bộ 04/SS]
  Thì TBSS gửi sang SYNC yêu cầu gồm MST 0100000001 và khoảng ngày đã chọn
  Khi SYNC phản hồi đã tiếp nhận 3 thông báo mới
  Thì TBSS hiển thị trạng thái phản hồi và số lượng 3 thông báo mới

Kịch bản: Không gửi khi thiếu dữ liệu bắt buộc
  Cho rằng Kế toán viên đang mở chức năng đồng bộ thủ công
  Khi Kế toán viên chưa chọn tài khoản thuế hoặc chưa nhập đủ khoảng thời gian
  Và chọn [Đồng bộ 04/SS]
  Thì Hệ thống yêu cầu bổ sung dữ liệu còn thiếu
  Và TBSS không gửi yêu cầu sang SYNC

Kịch bản: Không gửi khi khoảng ngày không hợp lệ
  Cho rằng Kế toán viên chọn tài khoản 0100000001
  Và nhập Từ ngày 31/10/2026, Đến ngày 01/10/2026
  Khi Kế toán viên chọn [Đồng bộ 04/SS]
  Thì Hệ thống thông báo khoảng ngày không hợp lệ
  Và TBSS không gửi yêu cầu sang SYNC

Kịch bản: Tài khoản chưa đủ điều kiện kết nối
  Cho rằng tài khoản 0100000002 chưa đủ điều kiện kết nối theo dữ liệu TAXACC
  Khi Kế toán viên chọn tài khoản 0100000002
  Và nhập Từ ngày 01/10/2026, Đến ngày 31/10/2026
  Và chọn [Đồng bộ 04/SS]
  Thì Hệ thống thông báo tài khoản chưa đủ điều kiện kết nối
  Và TBSS không gửi yêu cầu sang SYNC

Kịch bản: SYNC không có thông báo mới
  Cho rằng TBSS đã gửi yêu cầu hợp lệ cho tài khoản 0100000001 trong khoảng 01/10/2026–31/10/2026
  Khi SYNC phản hồi không có thông báo mới
  Thì TBSS hiển thị kết quả không có dữ liệu mới

Kịch bản: SYNC phản hồi lỗi hoặc timeout
  Cho rằng TBSS đã gửi yêu cầu hợp lệ sang SYNC
  Khi SYNC phản hồi lỗi hoặc timeout
  Thì TBSS hiển thị trạng thái/lỗi do SYNC cung cấp
  Và TBSS không tự thực hiện kết nối hoặc retry API CQT

Kịch bản: Phân định trách nhiệm kết nối CQT
  Khi Kế toán viên khởi tạo đồng bộ thủ công tại TBSS
  Thì TBSS chỉ gửi yêu cầu sang SYNC
  Và TBSS không trực tiếp gọi API CQT, quản lý phiên/token hoặc retry kết nối CQT
```

---

### TBSS-AC-004: Tải bản in/XML thông báo 04/SS

**Dữ liệu kiểm thử**

| Thuộc tính | Giá trị |
|---|---|
| Thông báo bản in | TB-2026-005, PBan 2.0.0 |
| Thông báo XML | TB-2026-006, PBan 2.1.1 |
| Dữ liệu XML | XML gốc đã được SYNC lưu trữ |
| Tài khoản | MST 0100000001 |

```gherkin
Kịch bản: Tải bản in thông báo PBan 2.0.0
  Cho rằng Kế toán viên có quyền truy cập TB-2026-005
  Và SYNC đã lưu XML gốc có PBan 2.0.0
  Khi Kế toán viên chọn [Tải bản in]
  Thì Hệ thống kết xuất và tải tệp bản in theo cấu trúc PBan 2.0.0
  Và dữ liệu thể hiện tương ứng với thông báo TB-2026-005

Kịch bản: Tải bản in thông báo PBan 2.1.1
  Cho rằng Kế toán viên có quyền truy cập TB-2026-006
  Và SYNC đã lưu XML gốc có PBan 2.1.1
  Khi Kế toán viên chọn [Tải bản in]
  Thì Hệ thống kết xuất và tải tệp bản in theo cấu trúc PBan 2.1.1

Kịch bản: Tải XML gốc
  Cho rằng SYNC đã lưu XML gốc của TB-2026-006
  Khi Kế toán viên chọn [Tải XML] tại thông báo TB-2026-006
  Thì Hệ thống cung cấp đúng XML gốc đã lưu
  Và nội dung XML tải xuống giống nội dung XML nguồn
  Và Hệ thống không chỉnh sửa hoặc tái tạo XML

Kịch bản: Không thể tải tệp
  Cho rằng Kế toán viên yêu cầu tải TB-2026-006
  Khi không tìm thấy XML gốc hoặc PBan không hợp lệ hoặc quá trình tạo/tải tệp thất bại
  Thì Hệ thống thông báo lỗi phù hợp
  Và cho phép Kế toán viên thực hiện lại thao tác

Kịch bản: Không được tải thông báo ngoài phạm vi phân quyền
  Cho rằng Kế toán viên chỉ được phân quyền MST 0100000001
  Và TB-2026-007 thuộc MST 0100000002
  Khi Kế toán viên yêu cầu tải bản in hoặc XML của TB-2026-007
  Thì Hệ thống từ chối truy cập và không cung cấp tệp
```

---

### TBSS-AC-005: Phân loại và liên kết khi tiếp nhận thông báo 04/SS

**Dữ liệu kiểm thử**

| Thuộc tính | Dữ liệu |
|---|---|
| Tài khoản thuế | MST 0100000001 |
| Thông báo bán ra | TB-2026-008; MST gửi/lập = 0100000001 |
| Thông báo mua vào | TB-2026-009; MST gửi/lập = 0100000002 |
| Hóa đơn mua vào đã tồn tại | type = purchase; MST người bán = 0100000002; khmshdon = 1; khhdon = C26TBB; shdon = 0000301 |
| Dòng khớp trong dshdon | nbmst = 0100000002; khmshdon = 1; khhdon = C26TBB; shdon = 0000301 |
| Dòng không khớp trong dshdon | nbmst = 0100000003; khmshdon = 1; khhdon = C26TBC; shdon = 0000302 |

```gherkin
Kịch bản: Phân loại thông báo Bán ra
  Cho rằng SYNC chuyển TB-2026-008 sang TBSS
  Và MST tài khoản là 0100000001
  Và MST gửi/lập thông báo là 0100000001
  Khi TBSS tiếp nhận thông báo
  Thì TBSS phân loại TB-2026-008 thuộc chiều Bán ra
  Và không thay đổi nội dung XML nguồn hoặc trạng thái phản hồi CQT

Kịch bản: Phân loại thông báo Mua vào khi có hóa đơn mua vào khớp
  Cho rằng SYNC chuyển TB-2026-009 sang TBSS
  Và MST tài khoản là 0100000001
  Và MST gửi/lập thông báo là 0100000002
  Và INVOIC có hóa đơn type = purchase với bộ khóa (0100000002, 1, C26TBB, 0000301)
  Và dshdon của TB-2026-009 có dòng (0100000002, 1, C26TBB, 0000301)
  Khi TBSS đối chiếu thông báo với hóa đơn hiện có
  Thì TBSS phân loại TB-2026-009 thuộc chiều Mua vào
  Và ghi nhận liên kết giữa dòng có số hóa đơn 0000301 với hóa đơn tương ứng tại INVOIC

Kịch bản: Không phân loại Mua vào khi không có hóa đơn mua vào khớp
  Cho rằng MST tài khoản là 0100000001
  Và MST gửi/lập thông báo là 0100000002
  Và không có hóa đơn type = purchase hoặc purchase_sco khớp bộ khóa với bất kỳ dòng nào trong dshdon
  Khi TBSS tiếp nhận thông báo
  Thì TBSS giữ thông báo ở trạng thái Chưa xác định chiều
  Và không đưa thông báo vào danh sách Mua vào hoặc Bán ra
  Và không tạo quan hệ liên kết

Kịch bản: Liên kết từng dòng độc lập khi tiếp nhận thông báo
  Cho rằng TB-2026-009 có hai dòng trong dshdon
  Và dòng thứ nhất có bộ khóa (0100000002, 1, C26TBB, 0000301) đã khớp hóa đơn trong INVOIC
  Và dòng thứ hai có bộ khóa (0100000003, 1, C26TBC, 0000302) chưa tìm thấy hóa đơn
  Khi TBSS thực hiện đối chiếu
  Thì TBSS ghi nhận liên kết cho dòng thứ nhất
  Và giữ dòng thứ hai ở trạng thái chưa liên kết
  Và việc dòng thứ hai không khớp không làm dừng xử lý dòng thứ nhất

Kịch bản: Không tạo quan hệ liên kết trùng
  Cho rằng quan hệ giữa dòng TB-2026-009 có số hóa đơn 0000301 và hóa đơn tương ứng đã tồn tại
  Khi TBSS tiếp nhận lại dữ liệu xử lý của dòng này
  Thì TBSS không tạo thêm quan hệ liên kết trùng
```

---

### TBSS-AC-006: Bổ sung liên kết khi hóa đơn mới được đồng bộ

**Dữ liệu kiểm thử**

| Thuộc tính | Dữ liệu |
|---|---|
| Tài khoản thuế | MST 0100000001 |
| Thông báo đã tồn tại | TB-2026-010, MST gửi/lập = 0100000002 |
| Dòng hóa đơn trong thông báo | nbmst = 0100000002; khmshdon = 1; khhdon = C26TBD; shdon = 0000401 |
| Hóa đơn mới sau commit SYNC | type = purchase; MST người bán = 0100000002; khmshdon = 1; khhdon = C26TBD; shdon = 0000401 |
| Liên kết trước sự kiện | TB-2026-010 đã liên kết với hóa đơn khác ở một dòng khác; chưa liên kết với hóa đơn mới nêu trên |

```gherkin
Kịch bản: Tìm thông báo đã tồn tại theo bộ khóa của hóa đơn mới
  Cho rằng TBSS đã tiếp nhận TB-2026-010 trước đó
  Và TB-2026-010 có dòng hóa đơn với bộ khóa (0100000002, 1, C26TBD, 0000401)
  Khi SYNC phát sự kiện hóa đơn mới sau commit, bộ khóa (0100000002, 1, C26TBD, 0000401)
  Thì TBSS tìm thấy dòng tương ứng trong TB-2026-010
  Và phạm vi tìm kiếm vẫn bao gồm TB-2026-010 dù thông báo đã có liên kết với hóa đơn khác

Kịch bản: Bổ sung liên kết cho hóa đơn mới
  Cho rằng TBSS tìm thấy dòng TB-2026-010 khớp hóa đơn mới
  Và thông báo đã được phân loại chiều phù hợp
  Và quan hệ giữa dòng thông báo này với hóa đơn mới chưa tồn tại
  Khi TBSS xử lý sự kiện hóa đơn mới
  Thì TBSS ghi nhận quan hệ liên kết còn thiếu
  Và giữ nguyên các quan hệ liên kết khác đã tồn tại
  Và không tạo quan hệ liên kết trùng

Kịch bản: Giữ nguyên chiều đã phân loại
  Cho rằng TB-2026-010 đã được phân loại Mua vào
  Khi hóa đơn mới khớp với một dòng khác trong thông báo được đồng bộ về
  Thì TBSS giữ nguyên chiều Mua vào đã xác định
  Và không phân loại lại thông báo

Kịch bản: Phân loại thông báo chưa có chiều khi hóa đơn mới về
  Cho rằng TB-2026-011 đang ở trạng thái Chưa xác định chiều
  Và MST tài khoản là 0100000001
  Và MST gửi/lập thông báo là 0100000002
  Và hóa đơn mới có type = purchase_sco, bộ khóa (0100000002, 1, C26TBE, 0000402)
  Và một dòng trong dshdon của TB-2026-011 có cùng bộ khóa
  Khi TBSS tiếp nhận sự kiện hóa đơn mới
  Thì TBSS thực hiện phân loại theo quy tắc tại DOC-04
  Và chỉ phân loại Mua vào khi thỏa mãn điều kiện tương ứng
  Và ghi nhận liên kết nếu thông báo đã đủ điều kiện xác định chiều

Kịch bản: Không liên kết khi không đủ căn cứ
  Cho rằng TB-2026-012 có dòng hóa đơn thiếu giá trị khhdon
  Khi TBSS tiếp nhận sự kiện hóa đơn mới
  Thì TBSS không dùng bộ khóa thiếu thành phần để tạo liên kết
  Và giữ nguyên dữ liệu thông báo
  Và ghi nhận lỗi xử lý đối với dữ liệu không đủ điều kiện
```
