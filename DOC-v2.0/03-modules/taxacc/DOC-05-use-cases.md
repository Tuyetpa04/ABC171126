# DOC-05 — Ca sử dụng Phân hệ Kết nối Cơ quan Thuế (TAXACC)

| Phiên bản | Ngày | Tác giả | Trạng thái |
|-----------|------|---------|------------|
| 2.0 | 2026-12-22 | BA | Draft |

> **Phân hệ:** `TAXACC` — Kết nối Cơ quan Thuế

## Căn cứ

- mSMI - Tài liệu HDSD phần mềm quản lý rủi ro hóa đơn.docx
- Luật Quản lý thuế số 108/2025/QH15.
- Nghị định số 254/2026/NĐ-CP về hóa đơn điện tử và chứng từ điện tử.
- Thông tư số 91/2026/TT-BTC hướng dẫn một số nội dung về hóa đơn điện tử, chứng từ điện tử.
- Quyết định số 1233/QĐ-CT ngày 27/08/2026 về thành phần dữ liệu nghiệp vụ hóa đơn, chứng từ điện tử và phương thức truyền nhận với cơ quan thuế.

## Căn cứ

- mSMI - Tài liệu HDSD phần mềm quản lý rủi ro hóa đơn.docx.
- Luật Quản lý thuế số 108/2025/QH15.
- Nghị định số 254/2026/NĐ-CP về hóa đơn điện tử và chứng từ điện tử.
- Thông tư số 91/2026/TT-BTC hướng dẫn một số nội dung về hóa đơn điện tử, chứng từ điện tử.
- Quyết định số 1233/QĐ-CT ngày 27/08/2026 về thành phần dữ liệu nghiệp vụ hóa đơn, chứng từ điện tử và phương thức truyền nhận với cơ quan thuế.

---

## 1. Danh sách Ca sử dụng (Use Cases Register)

| UC ID | Tên Use Case | Tác nhân chính | Mức ưu tiên | Trace (BR / FR) |
|:---:|---|:---:|:---:|:---:|
| **TAXACC-UC-001** | Quản lý danh sách tài khoản CQT | Admin, Agent, Kế toán viên | Must | TAXACC-BR-004, BR-005<br>TAXACC-FR-001 |
| **TAXACC-UC-002** | Khai báo và cập nhật tài khoản CQT | Admin, Agent | Must | TAXACC-BR-001, BR-002, BR-003, BR-007, BR-008, BR-009<br>TAXACC-FR-002 |
| **TAXACC-UC-003** | Quản lý kết nối tài khoản CQT | Admin, Agent, Kế toán viên | Must | TAXACC-BR-003, BR-004, BR-006, BR-007, BR-008<br>TAXACC-FR-003, FR-004, FR-007 |
| **TAXACC-UC-004** | Cấu hình hiển thị tài khoản CQT | Admin, Agent | Should | TAXACC-BR-005<br>TAXACC-FR-005 |
| **TAXACC-UC-005** | Theo dõi cảnh báo kết nối | Admin, Agent, Kế toán viên | Should | TAXACC-BR-004, BR-005<br>TAXACC-FR-006 |
| **TAXACC-UC-006** | Khai báo ngày kê khai | Admin đơn vị, Agent | Must | TAXACC-BR-010, BR-011<br>TAXACC-FR-008, FR-009 |
| **TAXACC-UC-007** | Tích hợp với SYNC | SYNC, TAXACC | Must | TAXACC-BR-002, BR-005, BR-008, BR-009, BR-010, BR-011<br>TAXACC-FR-010 |

---

## 2. Đặc tả Chi tiết Ca sử dụng

### 2.1. TAXACC-UC-001: Quản lý danh sách tài khoản CQT

* **Actor**: Admin, Agent, Kế toán viên.
* **Mục tiêu**: Xem các tài khoản CQT thuộc phạm vi được phân quyền, trạng thái kết nối, cấu hình luồng và thông tin đồng bộ gần đây.
* **Trigger**: Người dùng truy cập **Kết nối cơ quan thuế → Danh sách tài khoản**.
* **Tiền điều kiện**:
  - Người dùng đã đăng nhập mSMI.
  - Người dùng có quyền xem danh sách tài khoản CQT trong phạm vi được phân công.
* **Basic Path**:
  1. Người dùng mở màn hình **Danh sách tài khoản CQT**.
  2. Hệ thống xác định phạm vi tài khoản người dùng được phép xem.
  3. Hệ thống lấy các tài khoản trong phạm vi đó và loại khỏi danh sách thông thường các tài khoản đang được cấu hình ẩn.
  4. Hệ thống sắp xếp tài khoản theo thứ tự hiển thị đã lưu.
  5. Hệ thống xác định trạng thái từng tài khoản theo quy tắc trạng thái kết nối.
  6. Hệ thống lấy từ SYNC thông tin thời điểm đồng bộ gần đây của từng luồng.
  7. Hệ thống hiển thị danh sách, trạng thái, cấu hình 5 luồng và các thao tác mà người dùng được phép thực hiện.
* **Alternate Path**:
  - **AF-01 – Cấu hình hiển thị:** Admin/Agent chọn **Cấu hình hiển thị** để chuyển sang TAXACC-UC-004.
  - **AF-02 – Xem lịch sử đồng bộ:** Người dùng chọn **Lịch sử** tại một tài khoản; hệ thống mở chức năng lịch sử đồng bộ của SYNC và lọc theo tài khoản được chọn.
  - **AF-03 – Đăng nhập lại:** Người dùng chọn **Đăng nhập lại** tại tài khoản; hệ thống chuyển sang nhánh đăng nhập lại của TAXACC-UC-003.
  - **AF-04 – Đăng xuất CQT:** Admin/Agent chọn **Đăng xuất CQT**; hệ thống chuyển sang nhánh ngắt kết nối của TAXACC-UC-003.
* **Exception**:
  - **EX-01:** Không tải được danh sách tài khoản → thông báo lỗi và cho phép tải lại.
  - **EX-02:** Không có tài khoản trong phạm vi → hiển thị danh sách rỗng.
  - **EX-03:** Không lấy được thông tin đồng bộ gần đây từ SYNC → vẫn hiển thị danh sách tài khoản; phần thông tin đồng bộ để trống hoặc hiển thị trạng thái không lấy được dữ liệu, không chặn việc xem danh sách.
* **Hậu điều kiện**: Danh sách tài khoản được hiển thị theo phạm vi phân quyền, trạng thái ẩn/hiện và thứ tự đã lưu; không có dữ liệu tài khoản bị thay đổi.
* **Quy tắc nghiệp vụ**: TAXACC-BR-004, BR-005.

---

### 2.2. TAXACC-UC-002: Khai báo và cập nhật tài khoản CQT

* **Actor**: Admin, Agent.
* **Mục tiêu**: Tạo mới hoặc cập nhật thông tin tài khoản CQT và cấu hình các luồng dữ liệu được phép đồng bộ.
* **Trigger**: Admin/Agent chọn **Thêm tài khoản** hoặc **Chỉnh sửa** tại màn hình Danh sách tài khoản CQT.
* **Tiền điều kiện**:
  - Người dùng đã đăng nhập mSMI và có quyền quản lý tài khoản trong phạm vi tương ứng.
  - Khi cập nhật, tài khoản cần sửa đã tồn tại.
* **Basic Path**:
  1. Người dùng chọn **Thêm tài khoản** hoặc chọn một tài khoản và nhấn **Chỉnh sửa**.
  2. Hệ thống hiển thị form khai báo. Với thao tác chỉnh sửa, hệ thống nạp thông tin tài khoản và cấu hình 5 luồng hiện tại.
  3. Người dùng nhập hoặc cập nhật username; nhập mật khẩu khi tạo mới hoặc khi cần thay đổi mật khẩu.
  4. Người dùng cấu hình trạng thái bật/tắt và ngày bắt đầu tương ứng của 5 luồng: bán ra, bán ra MTT, mua vào, mua vào MTT và TNCN.
  5. Người dùng chọn **Lưu**.
  6. Hệ thống kiểm tra username, mật khẩu (khi bắt buộc), trạng thái từng luồng và ngày bắt đầu theo các quy tắc nghiệp vụ.
  7. Nếu dữ liệu hợp lệ, hệ thống lưu thông tin tài khoản và cấu hình 5 luồng. Mật khẩu được bảo vệ theo quy định; không hiển thị lại mật khẩu đã lưu.
  8. Nếu là tài khoản mới, mật khẩu được thay đổi hoặc tài khoản chưa có token, hệ thống thực hiện đăng nhập Cổng HĐĐT theo điều kiện đăng nhập và chính sách thử lại.
  9. Nếu thay đổi thuộc trường hợp phải thông báo, TAXACC gửi thông tin thay đổi cấu hình luồng sang SYNC theo TAXACC-FR-010.
  10. Hệ thống thông báo kết quả lưu và kết quả kết nối; làm mới danh sách tài khoản.
* **Alternate Path**:
  - **AF-01 – Hủy thao tác:** Người dùng đóng hoặc hủy form trước khi lưu → hệ thống đóng form, không ghi nhận thay đổi.
  - **AF-02 – Chỉ cập nhật cấu hình:** Người dùng chỉ thay đổi cấu hình luồng, không đổi mật khẩu và tài khoản đang có token hợp lệ → hệ thống lưu cấu hình, không thực hiện đăng nhập CQT lại.
  - **AF-03 – Không thay đổi ngày của luồng tắt:** Người dùng thao tác với ngày bắt đầu của luồng đang tắt → hệ thống không cho phép thêm hoặc sửa ngày bắt đầu của luồng đó.
* **Exception**:
  - **EX-01:** Username rỗng hoặc chứa khoảng trắng → từ chối lưu và thông báo lỗi.
  - **EX-02:** Luồng được bật nhưng thiếu ngày bắt đầu tương ứng → từ chối lưu.
  - **EX-03:** Ngày bắt đầu lớn hơn ngày hiện tại → từ chối lưu.
  - **EX-04:** Khi cập nhật, ngày bắt đầu mới muộn hơn ngày bắt đầu đã lưu của chính luồng đó → từ chối lưu.
  - **EX-05:** Lưu tài khoản thất bại → thông báo lỗi; không thông báo lưu thành công.
  - **EX-06:** Lưu thành công nhưng đăng nhập CQT thất bại → giữ tài khoản và cấu hình đã lưu, cập nhật trạng thái chưa kết nối, hiển thị lỗi và cho phép người dùng đăng nhập lại.
  - **EX-07:** Lưu thành công nhưng thông báo thay đổi cấu hình sang SYNC thất bại → không hoàn tác cấu hình đã lưu; ghi nhận lỗi và thực hiện gửi lại theo cơ chế tích hợp.
* **Hậu điều kiện**: Thông tin tài khoản và cấu hình 5 luồng được lưu nếu dữ liệu hợp lệ. Việc lưu tài khoản không đồng nghĩa với việc kết nối CQT thành công.
* **Quy tắc nghiệp vụ**: TAXACC-BR-001, BR-002, BR-003, BR-007, BR-008, BR-009.

---

### 2.3. TAXACC-UC-003: Quản lý kết nối tài khoản CQT

* **Actor**: Admin, Agent, Kế toán viên (đăng nhập lại); Admin, Agent (đăng xuất CQT và thay đổi cấu hình tự đăng nhập).
* **Mục tiêu**: Quản lý trạng thái phiên CQT của tài khoản, thực hiện đăng nhập lại, ngắt kết nối và bật/tắt tự đăng nhập cho từng tài khoản.
* **Trigger**: Người dùng chọn thao tác **Đăng nhập lại**, **Đăng xuất CQT** hoặc thay đổi tùy chọn **Tự đăng nhập** tại tài khoản.
* **Tiền điều kiện**:
  - Người dùng đã đăng nhập mSMI.
  - Tài khoản CQT đã được khai báo và thuộc phạm vi truy cập của người dùng.
  - Người dùng có quyền tương ứng với thao tác được thực hiện.

#### 2.3.1. Đăng nhập lại tài khoản CQT (TAXACC-FR-003)

* **Basic Path**:
  1. Người dùng chọn **Đăng nhập lại** tại tài khoản cần kết nối.
  2. Hệ thống hiển thị form đăng nhập lại gồm username và trường nhập mật khẩu mới nếu người dùng có quyền cập nhật mật khẩu. Mật khẩu đã lưu không được hiển thị.
  3. Người dùng xác nhận yêu cầu. Nếu có mật khẩu mới, hệ thống sử dụng và lưu mật khẩu mới theo quy định bảo vệ thông tin xác thực; nếu không, hệ thống sử dụng mật khẩu đã lưu.
  4. Hệ thống kiểm tra kết quả đăng nhập thất bại gần nhất và điều kiện được phép thử lại.
  5. Nếu đủ điều kiện, hệ thống gửi yêu cầu đăng nhập Cổng HĐĐT, xử lý CAPTCHA phía server và áp dụng chính sách thử lại.
  6. Khi CQT xác thực thành công và trả về phiên hợp lệ, hệ thống cập nhật phiên và trạng thái tài khoản, đồng thời làm mới danh sách/cảnh báo liên quan.
  7. TAXACC cung cấp phiên hợp lệ cho SYNC thông qua chức năng tích hợp.
* **Alternate Path**:
  - **AF-01:** Người dùng đóng form hoặc chọn Hủy trước khi xác nhận → không gửi yêu cầu đăng nhập.
  - **AF-02:** Admin/Agent nhập mật khẩu mới → hệ thống dùng mật khẩu mới thay cho mật khẩu đã lưu.
  - **AF-03:** Đăng nhập thành công → SYNC nhận được phiên hợp lệ và tiếp tục xử lý job đang chờ phiên theo quy tắc của SYNC.
* **Exception**:
  - **EX-01:** Chưa đủ điều kiện thử lại hoặc đang trong thời gian chờ → thông báo điều kiện/thời điểm có thể thử lại; không gửi yêu cầu đến CQT.
  - **EX-02:** CQT từ chối đăng nhập hoặc không trả phiên hợp lệ → ghi nhận lỗi, cập nhật trạng thái liên quan và hiển thị thông báo phù hợp.
* **Hậu điều kiện**: Nếu đăng nhập thành công, tài khoản có phiên CQT hợp lệ; nếu thất bại, thông tin lỗi được ghi nhận và tài khoản chưa được xác nhận là đã kết nối.
* **Quy tắc nghiệp vụ**: TAXACC-BR-003, BR-004, BR-007, BR-008.

#### 2.3.2. Ngắt kết nối tài khoản CQT (TAXACC-FR-004)

* **Basic Path**:
  1. Admin/Agent chọn **Đăng xuất CQT** tại tài khoản cần ngắt kết nối.
  2. Hệ thống hiển thị hộp thoại xác nhận, nêu rõ thao tác sẽ hủy phiên CQT, tắt tự đăng nhập và tắt cả 5 cờ luồng của tài khoản.
  3. Người dùng chọn **Đồng ý**.
  4. Hệ thống hủy phiên/token CQT, tắt tùy chọn tự đăng nhập của tài khoản và tắt 5 cờ luồng.
  5. Hệ thống giữ nguyên dữ liệu đã đồng bộ và cấu hình đồng bộ do SYNC quản lý.
  6. Hệ thống thông báo kết quả và làm mới danh sách tài khoản.
* **Alternate Path**:
  - **AF-01:** Người dùng chọn **Hủy** → đóng hộp thoại, không thay đổi dữ liệu.
  - **AF-02:** Tài khoản đang có job SYNC chạy → job được xử lý theo trạng thái chờ phiên của SYNC; các lượt tự động tiếp theo không chọn tài khoản do các cờ luồng đã tắt.
* **Exception**:
  - **EX-01:** Không hủy được phiên CQT → hiển thị lỗi, không thông báo đăng xuất thành công.
* **Hậu điều kiện**: Phiên CQT bị hủy; tự đăng nhập và 5 cờ luồng bị tắt; dữ liệu đã đồng bộ và cấu hình đồng bộ của SYNC được giữ nguyên.
* **Quy tắc nghiệp vụ**: TAXACC-BR-006.

#### 2.3.3. Bật/tắt tự đăng nhập cho tài khoản CQT (TAXACC-FR-007)

* **Basic Path**:
  1. Admin/Agent mở thông tin hoặc thao tác quản lý kết nối của một tài khoản CQT.
  2. Hệ thống hiển thị trạng thái tự đăng nhập hiện tại của tài khoản.
  3. Người dùng bật hoặc tắt tùy chọn **Tự đăng nhập**.
  4. Hệ thống lưu trạng thái tự đăng nhập cho chính tài khoản được chọn và thông báo kết quả.
* **Alternate Path**:
  - **AF-01:** Người dùng không thay đổi trạng thái → hệ thống giữ nguyên cấu hình hiện tại.
* **Exception**:
  - **EX-01:** Không tải được trạng thái hoặc lưu thay đổi thất bại → thông báo lỗi; giữ nguyên trạng thái đã lưu trước đó.
* **Hậu điều kiện**: Chính sách tự đăng nhập được cập nhật riêng cho tài khoản được chọn. Thay đổi này không tự thay đổi 5 cờ cấu hình luồng hoặc cấu hình đồng bộ của SYNC.
* **Quy tắc nghiệp vụ**: TAXACC-BR-007.

---

### 2.4. TAXACC-UC-004: Cấu hình hiển thị tài khoản CQT

* **Actor**: Admin, Agent.
* **Mục tiêu**: Thiết lập thứ tự và trạng thái ẩn/hiện của các tài khoản CQT trong danh sách thông thường.
* **Trigger**: Admin/Agent chọn **Cấu hình hiển thị** tại màn hình Danh sách tài khoản CQT.
* **Tiền điều kiện**:
  - Người dùng đã đăng nhập mSMI và có quyền quản lý tài khoản.
  - Có ít nhất một tài khoản trong phạm vi quản lý.
* **Basic Path**:
  1. Hệ thống hiển thị danh sách tài khoản kèm số thứ tự và trạng thái hiển thị hiện tại.
  2. Người dùng thay đổi số thứ tự và chọn trạng thái ẩn/hiện cho từng tài khoản.
  3. Người dùng chọn **Lưu**.
  4. Hệ thống kiểm tra tất cả tài khoản đã có số thứ tự và còn ít nhất một tài khoản ở trạng thái hiển thị.
  5. Nếu có tài khoản được chuyển sang ẩn, hệ thống hiển thị xác nhận, nêu rõ tài khoản ẩn vẫn thuộc phạm vi đồng bộ, tính bản quyền và cảnh báo kết nối.
  6. Người dùng xác nhận; hệ thống lưu thứ tự và trạng thái hiển thị.
  7. Hệ thống đóng cửa sổ cấu hình và làm mới danh sách tài khoản.
* **Alternate Path**:
  - **AF-01:** Người dùng không xác nhận thao tác ẩn → quay lại màn cấu hình, không lưu thay đổi.
  - **AF-02:** Người dùng đóng cửa sổ trước khi lưu → không ghi nhận thay đổi.
* **Exception**:
  - **EX-01:** Có dòng chưa có số thứ tự → báo lỗi, không lưu.
  - **EX-02:** Người dùng thiết lập ẩn toàn bộ tài khoản → báo lỗi, không lưu.
  - **EX-03:** Lưu thất bại → báo lỗi và giữ nguyên cấu hình đã lưu trước đó.
* **Hậu điều kiện**: Thứ tự và trạng thái hiển thị được cập nhật. Việc ẩn tài khoản chỉ ảnh hưởng danh sách thông thường, không dừng đồng bộ, không loại tài khoản khỏi phạm vi bản quyền hoặc cảnh báo.
* **Quy tắc nghiệp vụ**: TAXACC-BR-005.

---

### 2.5. TAXACC-UC-005: Theo dõi cảnh báo kết nối

* **Actor**: Admin, Agent, Kế toán viên theo phạm vi tài khoản được xem.
* **Mục tiêu**: Nhận biết các tài khoản CQT chưa có phiên kết nối hoặc có mật khẩu hết hạn để thực hiện xử lý.
* **Trigger**: Người dùng truy cập Dashboard hoặc khu vực cảnh báo kết nối.
* **Tiền điều kiện**: Người dùng đã đăng nhập mSMI.
* **Basic Path**:
  1. Hệ thống lấy các tài khoản thuộc phạm vi cảnh báo của người dùng, bao gồm cả tài khoản đang được cấu hình ẩn.
  2. Hệ thống xác định trạng thái tài khoản theo quy tắc trạng thái kết nối.
  3. Hệ thống thống kê và hiển thị số tài khoản không có token.
  4. Với tài khoản có mật khẩu hết hạn, hệ thống hiển thị danh sách cần xử lý và hướng dẫn tương ứng.
  5. Người dùng chọn tài khoản cần xử lý và thực hiện đăng nhập lại hoặc cập nhật mật khẩu theo quyền được cấp.
  6. Hệ thống cập nhật danh sách cảnh báo theo trạng thái tài khoản mới.
* **Alternate Path**:
  - **AF-01:** Người dùng đóng danh sách tài khoản cần xử lý → quay lại Dashboard; cảnh báo tiếp tục hiển thị nếu trạng thái tài khoản chưa thay đổi.
  - **AF-02:** Người dùng chọn thao tác đăng nhập lại → chuyển sang nhánh đăng nhập lại của TAXACC-UC-003.
* **Exception**:
  - **EX-01:** Không có tài khoản CQT trong phạm vi → không hiển thị cảnh báo tài khoản.
  - **EX-02:** Không tải được dữ liệu tài khoản → thông báo lỗi.
* **Hậu điều kiện**: Người dùng biết tài khoản nào cần kết nối lại hoặc cập nhật mật khẩu; việc xem cảnh báo không tự thay đổi trạng thái kết nối.
* **Quy tắc nghiệp vụ**: TAXACC-BR-004, BR-005.

---

### 2.6. TAXACC-UC-006: Khai báo ngày kê khai

* **Actor**: Admin đơn vị, Agent.
* **Mục tiêu**: Xem, tạo và cập nhật cấu hình xác định ngày kê khai tự động cho hóa đơn của một hoặc nhiều tài khoản thuế.
* **Trigger**: Người dùng chọn **Người dùng → Khai báo ngày kê khai**.
* **Tiền điều kiện**:
  - Người dùng đã đăng nhập mSMI.
  - Người dùng có quyền quản lý cấu hình ngày kê khai đối với tài khoản thuộc phạm vi quản lý.

#### 2.6.1. Xem danh sách cấu hình ngày kê khai (TAXACC-FR-008)

* **Basic Path**:
  1. Người dùng mở menu **Khai báo ngày kê khai**.
  2. Hệ thống lấy các tài khoản thuế thuộc phạm vi quản lý.
  3. Hệ thống hiển thị danh sách gồm MST, tên công ty, tên cấu hình, trạng thái tự động thêm ngày kê khai và thao tác.
  4. Người dùng tìm kiếm, sắp xếp, xem trước cấu hình hoặc chọn tài khoản để khai báo/chỉnh sửa.
* **Alternate Path**:
  - **AF-01 – Tìm kiếm:** Người dùng lọc theo MST, tên công ty hoặc tên cấu hình; danh sách hiển thị các tài khoản phù hợp.
  - **AF-02 – Sắp xếp:** Người dùng sắp xếp theo các cột được hỗ trợ.
  - **AF-03 – Xem trước:** Người dùng chọn biểu tượng xem; hệ thống hiển thị cấu hình của tài khoản ở chế độ chỉ đọc. Nếu chưa có cấu hình, hệ thống hiển thị cấu hình mặc định.
  - **AF-04 – Chọn nhóm cùng cấu hình:** Người dùng chọn tên cấu hình; hệ thống tự chọn các tài khoản đang sử dụng cùng cấu hình.
  - **AF-05 – Chỉnh sửa một tài khoản:** Người dùng chọn thao tác sửa tại một dòng; hệ thống mở form cấu hình cho tài khoản đó.
  - **AF-06 – Khai báo nhiều tài khoản:** Người dùng chọn nhiều tài khoản và nhấn **Khai báo ngày kê khai**; hệ thống mở form cấu hình cho các tài khoản được chọn.
* **Exception**:
  - **EX-01:** Người dùng không có quyền → không hiển thị menu hoặc từ chối truy cập.
  - **EX-02:** Không tải được dữ liệu → thông báo lỗi và cho phép tải lại.
  - **EX-03:** Không có kết quả tìm kiếm → hiển thị danh sách rỗng.
  - **EX-04:** Người dùng yêu cầu khai báo khi chưa chọn tài khoản → thông báo yêu cầu chọn ít nhất một tài khoản.
* **Hậu điều kiện**: Danh sách cấu hình được hiển thị; không có dữ liệu cấu hình bị thay đổi.
* **Quy tắc nghiệp vụ**: TAXACC-BR-010.

#### 2.6.2. Khai báo/chỉnh sửa cấu hình ngày kê khai (TAXACC-FR-009)

* **Basic Path**:
  1. Người dùng chọn một hoặc nhiều tài khoản tại danh sách và nhấn **Khai báo ngày kê khai** hoặc chọn sửa tại một tài khoản.
  2. Hệ thống mở form cấu hình. Nếu các tài khoản được chọn cùng cấu hình, hệ thống hiển thị cấu hình đó; nếu khác cấu hình, hệ thống hiển thị cấu hình của tài khoản được chọn đầu tiên. Tài khoản chưa có cấu hình sử dụng giá trị mặc định của hệ thống.
  3. Người dùng bật/tắt **Tự động thêm ngày kê khai**.
  4. Người dùng nhập **Tên cấu hình**.
  5. Với từng tổ hợp loại hóa đơn, trạng thái có mã/không mã và chiều mua vào/bán ra, người dùng chọn căn cứ **Ngày kê khai theo**.
  6. Người dùng nhấn **Lưu**.
  7. Hệ thống kiểm tra dữ liệu và hiển thị xác nhận ghi đè cấu hình cũ.
  8. Người dùng xác nhận.
  9. Hệ thống lưu cùng cấu hình cho tất cả tài khoản được chọn.
  10. Hệ thống thông báo thành công, đóng form và làm mới danh sách.
* **Alternate Path**:
  - **AF-01 – Khôi phục mặc định:** Người dùng chọn **Khôi phục mặc định**; hệ thống đưa các lựa chọn trên form về cấu hình mặc định. Thay đổi chỉ được lưu khi người dùng tiếp tục xác nhận và lưu.
  - **AF-02 – Đóng form:** Người dùng chọn **Đóng** → đóng form, không lưu thay đổi.
  - **AF-03 – Tắt tự động thêm ngày kê khai:** Người dùng bỏ chọn tùy chọn; cấu hình vẫn được lưu nhưng hóa đơn đồng bộ về sau không được tự động gán ngày kê khai.
  - **AF-04 – Sửa nhóm tài khoản cùng cấu hình:** Người dùng chọn nhóm tài khoản cùng tên cấu hình và lưu; cấu hình mới áp dụng cho toàn bộ tài khoản đã chọn.
  - **AF-05 – Tách một tài khoản khỏi nhóm cấu hình:** Người dùng chỉ sửa một tài khoản; cấu hình của các tài khoản còn lại không thay đổi.
  - **AF-06 – Hủy xác nhận ghi đè:** Người dùng chọn Hủy tại hộp thoại xác nhận → không lưu; thông tin đang chỉnh sửa vẫn được giữ trên form.
* **Exception**:
  - **EX-01:** Tên cấu hình trống hoặc trùng tên không hợp lệ → thông báo lỗi, không lưu.
  - **EX-02:** Người dùng không có quyền → từ chối thao tác.
  - **EX-03:** Lưu cấu hình cho nhiều tài khoản thất bại → không lưu một phần; giữ nguyên cấu hình đã lưu trước đó của tất cả tài khoản.
* **Hậu điều kiện**: Cấu hình được lưu cho các tài khoản đã chọn. Cấu hình chỉ tác động đến hóa đơn đồng bộ về sau; không thay đổi ngày kê khai của hóa đơn đã tồn tại và không thay đổi cờ/ngày bắt đầu của 5 luồng đồng bộ.
* **Quy tắc nghiệp vụ**: TAXACC-BR-010, BR-011.

---

### 2.7. TAXACC-UC-007: Tích hợp với SYNC

* **Actor**: SYNC (bên gọi); TAXACC (bên cung cấp dữ liệu và xử lý yêu cầu).
* **Mục tiêu**: Cung cấp cho SYNC thông tin tài khoản, cấu hình luồng và phiên CQT; thông báo cho SYNC khi cấu hình luồng thay đổi.
* **Trigger**:
  - SYNC hoặc module nghiệp vụ được cấp quyền gọi API lấy thông tin tài khoản/cấu hình.
  - SYNC yêu cầu phiên CQT của một tài khoản.
  - TAXACC lưu thành công thay đổi cấu hình luồng thuộc trường hợp phải thông báo.
* **Tiền điều kiện**:
  - Bên gọi là thành phần nội bộ được cấp quyền.
  - Tài khoản được yêu cầu tồn tại và thuộc phạm vi quản lý của TAXACC.
* **Basic Path**:
  1. SYNC gửi yêu cầu lấy thông tin tài khoản và cấu hình luồng.
  2. TAXACC kiểm tra quyền và phạm vi yêu cầu; trả thông tin tài khoản, trạng thái kết nối, trạng thái phiên, cờ bật/tắt và ngày bắt đầu của 5 luồng. Tài khoản ẩn vẫn được trả nếu thuộc phạm vi yêu cầu hợp lệ.
  3. SYNC gửi yêu cầu lấy phiên CQT cho tài khoản cần xử lý.
  4. TAXACC kiểm tra phiên hiện tại. Nếu có phiên hợp lệ, TAXACC trả phiên cho SYNC mà không đăng nhập lại CQT.
  5. Nếu chưa có phiên hợp lệ, TAXACC kiểm tra tùy chọn tự đăng nhập của chính tài khoản và các điều kiện đăng nhập/thử lại.
  6. Nếu được phép tự đăng nhập, TAXACC sử dụng thông tin xác thực đã lưu để đăng nhập CQT theo chính sách CAPTCHA, thử lại và thời gian chờ.
  7. TAXACC trả phiên hợp lệ nếu đăng nhập thành công; nếu không thành công hoặc không đủ điều kiện, trả kết quả không có phiên kèm trạng thái phù hợp.
  8. Khi TAXACC lưu thành công thay đổi cấu hình luồng thuộc trường hợp phải thông báo, TAXACC gửi thông báo sang SYNC kèm định danh tài khoản và dữ liệu cấu hình thay đổi.
* **Alternate Path**:
  - **AF-01 – Không tự đăng nhập:** Tùy chọn tự đăng nhập của tài khoản đang tắt hoặc tài khoản chưa đủ điều kiện đăng nhập lại → TAXACC không gọi CQT, trả kết quả không có phiên kèm trạng thái.
  - **AF-02 – Tài khoản chưa có phiên:** TAXACC vẫn trả cấu hình tài khoản và 5 luồng độc lập với việc tài khoản có phiên CQT hợp lệ hay không.
  - **AF-03 – Thông báo thay đổi cấu hình:** TAXACC gửi thông báo cho SYNC sau khi lưu thành công thay đổi cấu hình luồng thuộc phạm vi quy định.
* **Exception**:
  - **EX-01:** Bên gọi không có quyền hoặc yêu cầu ngoài phạm vi → từ chối yêu cầu.
  - **EX-02:** Không tìm thấy tài khoản được yêu cầu → trả kết quả không tìm thấy tài khoản.
  - **EX-03:** Gửi thông báo thay đổi cấu hình sang SYNC thất bại → ghi nhận lỗi và thực hiện gửi lại; không hoàn tác cấu hình TAXACC đã lưu.
* **Hậu điều kiện**: SYNC nhận được dữ liệu cấu hình và phiên CQT (nếu có) để xử lý nghiệp vụ đồng bộ. TAXACC không tạo hoặc điều phối job đồng bộ.
* **Quy tắc nghiệp vụ**: TAXACC-BR-002, BR-005, BR-008, BR-009, BR-010, BR-011.
