# DOC-07 — Tiêu chí Nghiệm thu Phân hệ Kết nối Cơ quan Thuế (TAXACC)

| Phiên bản | Ngày | Tác giả | Trạng thái |
|-----------|------|---------|------------|
| 2.0 | 2026-11-08 | BA | Baseline Unified v2.0 |

> **Tiêu chuẩn tham khảo:** Gherkin BDD (Given / When / Then)  
> **Phân hệ:** `TAXACC` — Kết nối Cơ quan Thuế & Đồng bộ HĐĐT

---

## 1. Danh mục Tiêu chí Chấp nhận

| AC ID | FR ID | Tên Kịch bản Nghiệm thu | Mức ưu tiên |
|:---:|:---:|---|:---:|
| **TAXACC-AC-001** | TAXACC-FR-001 | Đăng ký tài khoản thuế thành công với thông tin hợp lệ | Must |
| **TAXACC-AC-002** | TAXACC-FR-001 | Trả về mã lỗi 07 khi người dùng nhập sai mật khẩu CQT | Must |

---

## 2. Kịch bản Gherkin Chi tiết

### TAXACC-AC-001: Khai báo tài khoản thuế thành công (TAXACC-FR-001)
```gherkin
Feature: Thêm mới tài khoản Cổng HĐĐT Tổng cục Thuế
  As a Kế toán viên (ACT-001)
  I want to Kết nối tài khoản thuế của doanh nghiệp vào mSMI
  So that Hệ thống có thể tự động tải hóa đơn điện tử về

  Scenario: Nhập đúng tài khoản và mật khẩu trang thuế
    Given Kế toán đang ở màn hình Thêm tài khoản thuế
    When Kế toán nhập MST "<MST kiểm thử>" và mật khẩu hợp lệ
    And Kế toán bấm nút "Lưu & Đăng nhập"
    Then Hệ thống vượt Captcha và xác thực thành công với Cổng Thuế
    And Phản hồi mã kết quả "00" (Thành công)
    And Tài khoản mới xuất hiện trên danh sách với trạng thái Đang hoạt động
```

### TAXACC-AC-002: Báo lỗi khi sai mật khẩu thuế (TAXACC-FR-001)
```gherkin
Feature: Xử lý ngoại lệ khi sai thông tin đăng nhập CQT
  As a Kế toán viên (ACT-001)
  I want to Nhận được thông báo lỗi rõ ràng khi gõ sai mật khẩu
  So that Tôi có thể điều chỉnh lại thông tin chính xác

  Scenario: Người dùng nhập sai mật khẩu thuế
    Given Kế toán nhập MST "<MST kiểm thử>" và mật khẩu sai
    When Kế toán bấm "Lưu & Đăng nhập"
    Then Cổng Thuế từ chối xác thực
    And Hệ thống phản hồi mã lỗi "07"
    And Màn hình hiển thị thông báo "Tên đăng nhập hoặc mật khẩu không đúng"
```
