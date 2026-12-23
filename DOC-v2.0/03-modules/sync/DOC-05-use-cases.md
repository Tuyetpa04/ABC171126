# DOC-05 — Ca sử dụng Phân hệ Đồng bộ Dữ liệu (SYNC)

| Phiên bản | Ngày | Tác giả | Trạng thái |
|:---:|:---:|:---:|:---:|
| 0.1 | 2026-12-08 | BA | Draft — chuẩn hóa cấu trúc từ BRD-SYNC / FS-SYNC |

> **Phân hệ:** `SYNC` — Đồng bộ dữ liệu từ cơ quan thuế  

## Căn cứ

- mSMI - Tài liệu HDSD phần mềm quản lý rủi ro hóa đơn.docx
- Luật Quản lý thuế số 108/2025/QH15.
- Nghị định số 254/2026/NĐ-CP về hóa đơn điện tử và chứng từ điện tử.
- Thông tư số 91/2026/TT-BTC hướng dẫn một số nội dung về hóa đơn điện tử, chứng từ điện tử; trong đó có Mẫu 04/SS-HĐĐT tại Phụ lục III.
- Quyết định số 1233/QĐ-CT ngày 27/08/2026 về thành phần dữ liệu nghiệp vụ hóa đơn, chứng từ điện tử và phương thức truyền nhận với cơ quan thuế.

## Căn cứ

- mSMI - Tài liệu HDSD phần mềm quản lý rủi ro hóa đơn.docx.
- Luật Quản lý thuế số 108/2025/QH15.
- Nghị định số 254/2026/NĐ-CP về hóa đơn điện tử và chứng từ điện tử.
- Thông tư số 91/2026/TT-BTC; Mẫu 04/SS-HĐĐT tại Phụ lục III ban hành kèm theo Thông tư.
- Quyết định số 1233/QĐ-CT ngày 27/08/2026 về thành phần dữ liệu nghiệp vụ hóa đơn, chứng từ điện tử và phương thức truyền nhận với cơ quan thuế.

---

## 1. Danh sách Ca sử dụng (Use Cases Register)

| UC ID | Tên Use Case | Tác nhân chính | Mức ưu tiên | Trace (BR / FR) |
|:---:|---|---|:---:|---|
| **SYNC-UC-001** | Tiếp nhận yêu cầu đồng bộ | Module nghiệp vụ, Scheduler, hệ thống | Must | SYNC-BR-003, SYNC-BR-004, SYNC-BR-012, SYNC-BR-020, SYNC-BR-022<br>SYNC-FR-001, SYNC-FR-002 |
| **SYNC-UC-002** | Đồng bộ dữ liệu hóa đơn | Worker SYNC; INVOIC là module yêu cầu | Must | SYNC-BR-005 đến SYNC-BR-012, SYNC-BR-016 đến SYNC-BR-019, SYNC-BR-023 đến SYNC-BR-026<br>SYNC-FR-003, SYNC-FR-004 |
| **SYNC-UC-003** | Đồng bộ dữ liệu thông báo 04/SS | Worker SYNC; TBSS là module yêu cầu/nhận dữ liệu | Must | SYNC-BR-001, SYNC-BR-015, SYNC-BR-018 đến SYNC-BR-020<br>SYNC-FR-005 |
| **SYNC-UC-004** | Quản lý cấu hình và lịch đồng bộ | Admin SYNC, Scheduler, TAXACC | Must | SYNC-BR-010, SYNC-BR-013, SYNC-BR-014<br>SYNC-FR-006, SYNC-FR-007, SYNC-FR-008 |
| **SYNC-UC-005** | Theo dõi và xử lý lỗi đồng bộ | Admin SYNC, Agent, Kế toán viên | Must | SYNC-BR-020 đến SYNC-BR-024<br>SYNC-FR-009 |

---

## 2. Đặc tả Chi tiết Ca sử dụng

### 2.1. SYNC-UC-001: Tiếp nhận yêu cầu đồng bộ

* **Actor**: Module nghiệp vụ, Scheduler, hệ thống.
* **Preconditions**: Module gọi đã kiểm tra điều kiện nghiệp vụ thuộc phạm vi quản lý; tài khoản, luồng và phiên kết nối đáp ứng điều kiện tương ứng.
* **Basic Path**:
  1. Module hoặc tác nhân khởi tạo yêu cầu theo phương thức phù hợp.
  2. SYNC tiếp nhận, xác định pipeline/flow và kiểm tra cấu trúc tham số.
  3. SYNC kiểm tra trùng lặp, tạo hoặc xếp job theo chính sách ưu tiên.
  4. Worker thực thi pipeline/flow tương ứng, ghi nhận kết quả theo chunk/pha.
  5. SYNC cập nhật trạng thái, tiến độ, log và phát event sau khi dữ liệu commit thành công.
* **Alternative / Exception**: Theo luồng thay thế, ngoại lệ và chính sách trạng thái tại SYNC-FR-001, SYNC-FR-002.
* **Postconditions**: Job và kết quả xử lý được ghi nhận; module nghiệp vụ có thể truy vấn trạng thái/kết quả qua API.
* **Traceability**: SYNC-BR-003, SYNC-BR-004, SYNC-BR-012, SYNC-BR-020, SYNC-BR-022; SYNC-FR-001, SYNC-FR-002.

### 2.2. SYNC-UC-002: Đồng bộ dữ liệu hóa đơn

* **Actor**: Worker SYNC; INVOIC là module yêu cầu.
* **Preconditions**: Module gọi đã kiểm tra điều kiện nghiệp vụ thuộc phạm vi quản lý; tài khoản, luồng và phiên kết nối đáp ứng điều kiện tương ứng.
* **Basic Path**:
  1. Module hoặc tác nhân khởi tạo yêu cầu theo phương thức phù hợp.
  2. SYNC tiếp nhận, xác định pipeline/flow và kiểm tra cấu trúc tham số.
  3. SYNC kiểm tra trùng lặp, tạo hoặc xếp job theo chính sách ưu tiên.
  4. Worker thực thi pipeline/flow tương ứng, ghi nhận kết quả theo chunk/pha.
  5. SYNC cập nhật trạng thái, tiến độ, log và phát event sau khi dữ liệu commit thành công.
* **Alternative / Exception**: Theo luồng thay thế, ngoại lệ và chính sách trạng thái tại SYNC-FR-003, SYNC-FR-004.
* **Postconditions**: Job và kết quả xử lý được ghi nhận; module nghiệp vụ có thể truy vấn trạng thái/kết quả qua API.
* **Traceability**: SYNC-BR-005 đến SYNC-BR-012, SYNC-BR-016 đến SYNC-BR-019, SYNC-BR-023 đến SYNC-BR-026; SYNC-FR-003, SYNC-FR-004.

### 2.3. SYNC-UC-003: Đồng bộ dữ liệu thông báo 04/SS

* **Actor**: Worker SYNC; TBSS là module yêu cầu/nhận dữ liệu.
* **Preconditions**: Module gọi đã kiểm tra điều kiện nghiệp vụ thuộc phạm vi quản lý; tài khoản, luồng và phiên kết nối đáp ứng điều kiện tương ứng.
* **Basic Path**:
  1. Module hoặc tác nhân khởi tạo yêu cầu theo phương thức phù hợp.
  2. SYNC tiếp nhận, xác định pipeline/flow và kiểm tra cấu trúc tham số.
  3. SYNC kiểm tra trùng lặp, tạo hoặc xếp job theo chính sách ưu tiên.
  4. Worker thực thi pipeline/flow tương ứng, ghi nhận kết quả theo chunk/pha.
  5. SYNC cập nhật trạng thái, tiến độ, log và phát event sau khi dữ liệu commit thành công.
* **Alternative / Exception**: Theo luồng thay thế, ngoại lệ và chính sách trạng thái tại SYNC-FR-005.
* **Postconditions**: Job và kết quả xử lý được ghi nhận; module nghiệp vụ có thể truy vấn trạng thái/kết quả qua API.
* **Traceability**: SYNC-BR-001, SYNC-BR-015, SYNC-BR-018 đến SYNC-BR-020; SYNC-FR-005.

### 2.4. SYNC-UC-004: Quản lý cấu hình và lịch đồng bộ

* **Actor**: Admin SYNC, Scheduler, TAXACC.
* **Preconditions**: Module gọi đã kiểm tra điều kiện nghiệp vụ thuộc phạm vi quản lý; tài khoản, luồng và phiên kết nối đáp ứng điều kiện tương ứng.
* **Basic Path**:
  1. Module hoặc tác nhân khởi tạo yêu cầu theo phương thức phù hợp.
  2. SYNC tiếp nhận, xác định pipeline/flow và kiểm tra cấu trúc tham số.
  3. SYNC kiểm tra trùng lặp, tạo hoặc xếp job theo chính sách ưu tiên.
  4. Worker thực thi pipeline/flow tương ứng, ghi nhận kết quả theo chunk/pha.
  5. SYNC cập nhật trạng thái, tiến độ, log và phát event sau khi dữ liệu commit thành công.
* **Alternative / Exception**: Theo luồng thay thế, ngoại lệ và chính sách trạng thái tại SYNC-FR-006, SYNC-FR-007, SYNC-FR-008.
* **Postconditions**: Job và kết quả xử lý được ghi nhận; module nghiệp vụ có thể truy vấn trạng thái/kết quả qua API.
* **Traceability**: SYNC-BR-010, SYNC-BR-013, SYNC-BR-014; SYNC-FR-006, SYNC-FR-007, SYNC-FR-008.

### 2.5. SYNC-UC-005: Theo dõi và xử lý lỗi đồng bộ

* **Actor**: Admin SYNC, Agent, Kế toán viên.
* **Preconditions**: Module gọi đã kiểm tra điều kiện nghiệp vụ thuộc phạm vi quản lý; tài khoản, luồng và phiên kết nối đáp ứng điều kiện tương ứng.
* **Basic Path**:
  1. Module hoặc tác nhân khởi tạo yêu cầu theo phương thức phù hợp.
  2. SYNC tiếp nhận, xác định pipeline/flow và kiểm tra cấu trúc tham số.
  3. SYNC kiểm tra trùng lặp, tạo hoặc xếp job theo chính sách ưu tiên.
  4. Worker thực thi pipeline/flow tương ứng, ghi nhận kết quả theo chunk/pha.
  5. SYNC cập nhật trạng thái, tiến độ, log và phát event sau khi dữ liệu commit thành công.
* **Alternative / Exception**: Theo luồng thay thế, ngoại lệ và chính sách trạng thái tại SYNC-FR-009.
* **Postconditions**: Job và kết quả xử lý được ghi nhận; module nghiệp vụ có thể truy vấn trạng thái/kết quả qua API.
* **Traceability**: SYNC-BR-020 đến SYNC-BR-024; SYNC-FR-009.

