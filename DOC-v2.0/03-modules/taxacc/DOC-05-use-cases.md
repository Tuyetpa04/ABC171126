# DOC-05 — Ca sử dụng Phân hệ Kết nối Cơ quan Thuế (TAXACC)

| **Phiên bản** | **Ngày**   | **Tác giả** | **Trạng thái** |
| ------------- | ---------- | ----------- | -------------- |
| 0.1           | 2026-12-22 | BA          | Draft          |

> **Phân hệ:** `TAXACC` — Kết nối Cơ quan Thuế  
> **Căn cứ tài liệu:** *mSMI - Tài liệu HDSD phần mềm quản lý rủi ro hóa đơn.docx*.  
> **Nguồn tham chiếu hệ thống:** Môi trường test mSMI: https://test-qlhd.minvoice.com.vn/ (đối chiếu giao diện và hành vi hiện tại của hệ thống).  
> **Căn cứ pháp lý:** Luật Quản lý thuế số 108/2025/QH15; Luật Bảo vệ dữ liệu cá nhân số 91/2025/QH15; Nghị định số 254/2026/NĐ-CP; Thông tư số 91/2026/TT-BTC; Quyết định số 1233/QĐ-CT ngày 27/08/2026.

---

## 1. Danh sách Ca sử dụng (Use Cases Register)

| **UC ID** | **Tên** | **Actor chính** | **Priority** | **Trace (BR/FR)** |
| --------- | ------- | --------------- | ------------ | ----------------- |
| **TAXACC-UC-001** | Quản lý danh sách tài khoản CQT | Admin, Agent, Kế toán viên | Must | TAXACC-BR-004<br>TAXACC-FR-001 |
| **TAXACC-UC-002** | Khai báo và cập nhật tài khoản CQT | Admin, Agent | Must | TAXACC-BR-001, BR-002, BR-008, BR-009<br>TAXACC-FR-002 |
| **TAXACC-UC-003** | Quản lý kết nối tài khoản CQT | Admin, Agent, Kế toán viên | Must | TAXACC-BR-006, BR-007, BR-008<br>TAXACC-FR-003, FR-004, FR-007 |
| **TAXACC-UC-004** | Cấu hình hiển thị tài khoản CQT | Admin, Agent | Should | TAXACC-BR-005<br>TAXACC-FR-005 |
| **TAXACC-UC-005** | Theo dõi cảnh báo kết nối | Admin, Agent, Kế toán viên | Should | TAXACC-BR-004<br>TAXACC-FR-006 |
| **TAXACC-UC-006** | Khai báo ngày kê khai | Admin đơn vị, Agent | Must | TAXACC-BR-010, BR-011<br>TAXACC-FR-008, FR-009 |
| **TAXACC-UC-007** | Cung cấp thông tin tài khoản và phiên CQT cho SYNC | SYNC | Must | TAXACC-BR-002, BR-003, BR-008<br>TAXACC-FR-010 |

---

## 2. Đặc tả Chi tiết Ca sử dụng

### 2.1. TAXACC-UC-001 — Quản lý danh sách tài khoản CQT

- **Actor**: Admin, Agent, Kế toán viên.
- **Preconditions**: Người dùng đã đăng nhập mSMI và có quyền xem danh sách tài khoản CQT trong phạm vi được phân công.
- **Main Flow**:
  1. Người dùng mở màn hình **Danh sách tài khoản CQT**.
  2. Hệ thống hiển thị danh sách tài khoản trong phạm vi người dùng được phép xem, cùng trạng thái kết nối, cấu hình 5 luồng, thông tin đồng bộ gần đây và các thao tác được phép.
- **Alternative Flow**:
  - **AF-01 – Cấu hình hiển thị:** Admin/Agent chọn **Cấu hình hiển thị**; thực hiện TAXACC-UC-004.
  - **AF-02 – Xem lịch sử đồng bộ:** Người dùng chọn **Lịch sử** tại một tài khoản; hệ thống mở chức năng lịch sử đồng bộ của SYNC theo tài khoản được chọn.
  - **AF-03 – Đăng nhập lại:** Người dùng chọn **Đăng nhập lại**; thực hiện nhánh đăng nhập lại của TAXACC-UC-003.
  - **AF-04 – Đăng xuất CQT:** Admin/Agent chọn **Đăng xuất CQT**; thực hiện nhánh ngắt kết nối của TAXACC-UC-003.
- **Exceptions**:
  - **EX-01:** Không tải được danh sách tài khoản → thông báo lỗi và cho phép tải lại.
  - **EX-02:** Không có tài khoản trong phạm vi → hiển thị danh sách rỗng.
  - **EX-03:** Không lấy được thông tin đồng bộ từ SYNC → vẫn hiển thị danh sách tài khoản; thông tin đồng bộ được để trống hoặc thể hiện trạng thái không tải được.
- **Postconditions**: Danh sách tài khoản được hiển thị; không có dữ liệu tài khoản bị thay đổi.

---

### 2.2. TAXACC-UC-002 — Khai báo và cập nhật tài khoản CQT

- **Actor**: Admin, Agent.
- **Preconditions**: Người dùng đã đăng nhập mSMI và có quyền quản lý tài khoản trong phạm vi tương ứng; tài khoản cần cập nhật đã tồn tại.
- **Main Flow**:
  1. Người dùng chọn **Thêm tài khoản** hoặc chọn một tài khoản và nhấn **Chỉnh sửa**.
  2. Hệ thống hiển thị form khai báo; với thao tác chỉnh sửa, form hiển thị thông tin tài khoản và cấu hình 5 luồng hiện tại.
  3. Người dùng nhập/cập nhật username, mật khẩu (khi tạo mới hoặc cần thay đổi) và cấu hình bật/tắt cùng ngày bắt đầu của 5 luồng: bán ra, bán ra MTT, mua vào, mua vào MTT và TNCN.
  4. Người dùng chọn **Lưu**.
  5. Hệ thống kiểm tra dữ liệu và thông báo kết quả lưu. Nếu lưu thành công, thông tin tài khoản và cấu hình 5 luồng được cập nhật.
- **Alternative Flow**:
  - **AF-01 – Hủy thao tác:** Người dùng đóng hoặc hủy form trước khi lưu → không ghi nhận thay đổi.
  - **AF-02 – Chỉ cập nhật cấu hình luồng:** Người dùng chỉ thay đổi cấu hình luồng, không đổi mật khẩu và tài khoản đang có phiên hợp lệ → hệ thống lưu cấu hình mà không yêu cầu đăng nhập CQT lại.
  - **AF-03 – Luồng đang tắt:** Người dùng thao tác với ngày bắt đầu của luồng đang tắt → hệ thống không cho phép thêm hoặc sửa ngày bắt đầu của luồng đó.
- **Exceptions**:
  - **EX-01:** Username rỗng hoặc chứa khoảng trắng → từ chối lưu và thông báo lỗi.
  - **EX-02:** Luồng được bật nhưng thiếu ngày bắt đầu tương ứng → từ chối lưu.
  - **EX-03:** Ngày bắt đầu lớn hơn ngày hiện tại → từ chối lưu.
  - **EX-04:** Khi cập nhật, ngày bắt đầu mới muộn hơn ngày bắt đầu đã lưu của chính luồng đó → từ chối lưu.
  - **EX-05:** Lưu tài khoản thất bại → thông báo lỗi; dữ liệu đã lưu trước đó được giữ nguyên.
  - **EX-06:** Lưu thành công nhưng kết nối CQT không thành công → giữ thông tin tài khoản và cấu hình đã lưu; thông báo trạng thái kết nối và cho phép người dùng thực hiện đăng nhập lại tại TAXACC-UC-003.
  - **EX-07:** Lưu thành công nhưng việc thông báo thay đổi cấu hình luồng sang SYNC gặp lỗi → không hoàn tác dữ liệu đã lưu; lỗi tích hợp được ghi nhận và xử lý theo đặc tả tích hợp.
- **Postconditions**: Thông tin tài khoản và cấu hình 5 luồng được lưu nếu dữ liệu hợp lệ. Lưu tài khoản không đồng nghĩa với kết nối CQT thành công.

---

### 2.3. TAXACC-UC-003 — Quản lý kết nối tài khoản CQT

- **Actor**: Admin, Agent, Kế toán viên (đăng nhập lại); Admin, Agent (đăng xuất CQT và thay đổi cấu hình tự đăng nhập).
- **Preconditions**: Người dùng đã đăng nhập mSMI; tài khoản CQT đã được khai báo và thuộc phạm vi truy cập; người dùng có quyền tương ứng với thao tác.

#### 2.3.1. Đăng nhập lại tài khoản CQT (TAXACC-FR-003)

- **Main Flow**:
  1. Người dùng chọn **Đăng nhập lại** tại tài khoản cần kết nối.
  2. Hệ thống hiển thị form đăng nhập lại; mật khẩu đã lưu không được hiển thị. Người dùng có quyền cập nhật mật khẩu có thể nhập mật khẩu mới.
  3. Người dùng xác nhận yêu cầu đăng nhập.
  4. Hệ thống thực hiện đăng nhập Cổng HĐĐT và thông báo kết quả.
- **Alternative Flow**:
  - **AF-01 – Hủy đăng nhập:** Người dùng đóng form hoặc chọn **Hủy** trước khi xác nhận → không thực hiện yêu cầu đăng nhập.
  - **AF-02 – Cập nhật mật khẩu:** Người dùng có quyền nhập mật khẩu mới → hệ thống sử dụng mật khẩu mới cho yêu cầu đăng nhập.
- **Exceptions**:
  - **EX-01:** Chưa đủ điều kiện đăng nhập lại hoặc đang trong thời gian chờ → thông báo điều kiện/thời điểm có thể thử lại.
  - **EX-02:** CQT từ chối đăng nhập hoặc không trả phiên hợp lệ → thông báo đăng nhập không thành công; tài khoản không được xác nhận là đã kết nối.
- **Postconditions**: Nếu đăng nhập thành công, tài khoản có phiên CQT hợp lệ; nếu thất bại, tài khoản chưa được xác nhận là đã kết nối.

#### 2.3.2. Ngắt kết nối tài khoản CQT (TAXACC-FR-004)

- **Main Flow**:
  1. Admin/Agent chọn **Đăng xuất CQT** tại tài khoản cần ngắt kết nối.
  2. Hệ thống hiển thị xác nhận, nêu rõ thao tác sẽ hủy phiên CQT, tắt tự đăng nhập và tắt 5 cờ luồng của tài khoản.
  3. Người dùng chọn **Đồng ý**.
  4. Hệ thống thực hiện ngắt kết nối và thông báo kết quả.
- **Alternative Flow**:
  - **AF-01 – Hủy thao tác:** Người dùng chọn **Hủy** → không thay đổi trạng thái tài khoản.
- **Exceptions**:
  - **EX-01:** Không ngắt được phiên CQT → thông báo lỗi; không thông báo đăng xuất thành công.
- **Postconditions**: Khi ngắt kết nối thành công, phiên CQT bị hủy, tự đăng nhập và 5 cờ luồng bị tắt; dữ liệu đã đồng bộ và cấu hình đồng bộ do SYNC quản lý được giữ nguyên.

#### 2.3.3. Bật/tắt tự đăng nhập cho tài khoản CQT (TAXACC-FR-007)

- **Main Flow**:
  1. Admin/Agent mở thông tin hoặc thao tác quản lý kết nối của tài khoản CQT.
  2. Hệ thống hiển thị trạng thái **Tự đăng nhập** hiện tại.
  3. Người dùng bật hoặc tắt tùy chọn **Tự đăng nhập**.
  4. Hệ thống lưu thay đổi và thông báo kết quả.
- **Alternative Flow**:
  - **AF-01 – Không thay đổi:** Người dùng không thay đổi trạng thái → giữ nguyên cấu hình hiện tại.
- **Exceptions**:
  - **EX-01:** Không tải được trạng thái hoặc lưu thay đổi thất bại → thông báo lỗi; giữ nguyên trạng thái đã lưu trước đó.
- **Postconditions**: Trạng thái tự đăng nhập được cập nhật riêng cho tài khoản được chọn; không tự thay đổi 5 cờ cấu hình luồng hoặc cấu hình đồng bộ của SYNC.

---

### 2.4. TAXACC-UC-004 — Cấu hình hiển thị tài khoản CQT

- **Actor**: Admin, Agent.
- **Preconditions**: Người dùng đã đăng nhập mSMI, có quyền quản lý tài khoản và có ít nhất một tài khoản trong phạm vi quản lý.
- **Main Flow**:
  1. Người dùng mở chức năng **Cấu hình hiển thị**.
  2. Hệ thống hiển thị danh sách tài khoản cùng số thứ tự và trạng thái hiển thị hiện tại.
  3. Người dùng thay đổi số thứ tự và trạng thái ẩn/hiện của các tài khoản, sau đó chọn **Lưu**.
  4. Hệ thống kiểm tra dữ liệu; nếu có tài khoản được chuyển sang ẩn, hệ thống yêu cầu xác nhận.
  5. Người dùng xác nhận (nếu được yêu cầu); hệ thống lưu cấu hình và thông báo kết quả.
- **Alternative Flow**:
  - **AF-01 – Hủy xác nhận ẩn:** Người dùng không xác nhận → không lưu thay đổi.
  - **AF-02 – Đóng trước khi lưu:** Người dùng đóng cửa sổ → không ghi nhận thay đổi.
- **Exceptions**:
  - **EX-01:** Có tài khoản chưa được gán số thứ tự → thông báo lỗi, không lưu.
  - **EX-02:** Người dùng thiết lập ẩn toàn bộ tài khoản → thông báo lỗi, không lưu.
  - **EX-03:** Lưu thất bại → thông báo lỗi và giữ nguyên cấu hình đã lưu trước đó.
- **Postconditions**: Thứ tự và trạng thái hiển thị được cập nhật. Việc ẩn tài khoản chỉ ảnh hưởng danh sách thông thường, không dừng đồng bộ, không loại tài khoản khỏi phạm vi bản quyền hoặc cảnh báo kết nối.

---

### 2.5. TAXACC-UC-005 — Theo dõi cảnh báo kết nối

- **Actor**: Admin, Agent, Kế toán viên theo phạm vi tài khoản được xem.
- **Preconditions**: Người dùng đã đăng nhập mSMI.
- **Main Flow**:
  1. Người dùng mở Dashboard hoặc khu vực cảnh báo kết nối.
  2. Hệ thống hiển thị thông tin cảnh báo đối với các tài khoản thuộc phạm vi người dùng được xem, bao gồm tài khoản đang được cấu hình ẩn.
  3. Người dùng xem số lượng và danh sách tài khoản cần xử lý.
  4. Người dùng chọn tài khoản và thao tác đăng nhập lại hoặc cập nhật mật khẩu theo quyền được cấp.
- **Alternative Flow**:
  - **AF-01 – Đóng danh sách cảnh báo:** Người dùng đóng danh sách cần xử lý → quay lại màn hình trước; cảnh báo vẫn được giữ nếu tình trạng tài khoản chưa thay đổi.
  - **AF-02 – Đăng nhập lại:** Người dùng chọn **Đăng nhập lại** → thực hiện nhánh đăng nhập lại của TAXACC-UC-003.
- **Exceptions**:
  - **EX-01:** Không có tài khoản CQT thuộc phạm vi cảnh báo → không hiển thị cảnh báo tài khoản.
  - **EX-02:** Không tải được dữ liệu cảnh báo → thông báo lỗi.
- **Postconditions**: Người dùng xem được các tài khoản cần xử lý; việc xem cảnh báo không tự thay đổi trạng thái kết nối.

---

### 2.6. TAXACC-UC-006 — Khai báo ngày kê khai

- **Actor**: Admin đơn vị, Agent.
- **Preconditions**: Người dùng đã đăng nhập mSMI và có quyền quản lý cấu hình ngày kê khai đối với tài khoản thuộc phạm vi quản lý.

#### 2.6.1. Xem danh sách cấu hình ngày kê khai (TAXACC-FR-008)

- **Main Flow**:
  1. Người dùng mở menu **Khai báo ngày kê khai**.
  2. Hệ thống hiển thị danh sách tài khoản thuế trong phạm vi quản lý, gồm MST, tên công ty, tên cấu hình, trạng thái tự động thêm ngày kê khai và thao tác.
  3. Người dùng tìm kiếm, sắp xếp, xem trước cấu hình hoặc chọn tài khoản để khai báo/chỉnh sửa.
- **Alternative Flow**:
  - **AF-01 – Tìm kiếm:** Người dùng lọc theo MST, tên công ty hoặc tên cấu hình.
  - **AF-02 – Sắp xếp:** Người dùng sắp xếp theo các cột được hỗ trợ.
  - **AF-03 – Xem trước:** Người dùng chọn biểu tượng xem → hệ thống hiển thị cấu hình ở chế độ chỉ đọc; nếu chưa có cấu hình, hiển thị cấu hình mặc định.
  - **AF-04 – Chọn nhóm cùng cấu hình:** Người dùng chọn tên cấu hình → hệ thống chọn các tài khoản đang sử dụng cùng cấu hình.
  - **AF-05 – Chỉnh sửa một tài khoản:** Người dùng chọn thao tác sửa tại một dòng.
  - **AF-06 – Khai báo nhiều tài khoản:** Người dùng chọn nhiều tài khoản và nhấn **Khai báo ngày kê khai**.
- **Exceptions**:
  - **EX-01:** Người dùng không có quyền → không hiển thị menu hoặc từ chối truy cập.
  - **EX-02:** Không tải được dữ liệu → thông báo lỗi và cho phép tải lại.
  - **EX-03:** Không có kết quả tìm kiếm → hiển thị danh sách rỗng.
  - **EX-04:** Người dùng yêu cầu khai báo khi chưa chọn tài khoản → thông báo yêu cầu chọn ít nhất một tài khoản.
- **Postconditions**: Danh sách cấu hình được hiển thị; không có dữ liệu cấu hình bị thay đổi.

#### 2.6.2. Khai báo/chỉnh sửa cấu hình ngày kê khai (TAXACC-FR-009)

- **Main Flow**:
  1. Người dùng chọn một hoặc nhiều tài khoản và mở form **Khai báo ngày kê khai**.
  2. Hệ thống hiển thị cấu hình tương ứng; nếu các tài khoản có cấu hình khác nhau, form hiển thị cấu hình của tài khoản được chọn đầu tiên. Tài khoản chưa có cấu hình sử dụng giá trị mặc định.
  3. Người dùng bật/tắt **Tự động thêm ngày kê khai**, nhập **Tên cấu hình** và chọn căn cứ **Ngày kê khai theo** cho từng tổ hợp loại hóa đơn, trạng thái có mã/không mã và chiều mua vào/bán ra.
  4. Người dùng chọn **Lưu**.
  5. Hệ thống kiểm tra dữ liệu và yêu cầu xác nhận nếu cần ghi đè cấu hình cũ.
  6. Người dùng xác nhận; hệ thống lưu cấu hình cho các tài khoản được chọn và thông báo kết quả.
- **Alternative Flow**:
  - **AF-01 – Khôi phục mặc định:** Người dùng chọn **Khôi phục mặc định** → các lựa chọn trên form trở về cấu hình mặc định; chỉ được lưu khi người dùng tiếp tục chọn **Lưu** và xác nhận.
  - **AF-02 – Đóng form:** Người dùng chọn **Đóng** → không lưu thay đổi.
  - **AF-03 – Tắt tự động thêm ngày kê khai:** Người dùng bỏ chọn tùy chọn; cấu hình vẫn được lưu nhưng không bật việc tự động gán ngày kê khai cho hóa đơn đồng bộ về sau.
  - **AF-04 – Sửa nhóm tài khoản cùng cấu hình:** Người dùng chỉnh sửa và lưu nhóm tài khoản → cấu hình mới áp dụng cho các tài khoản được chọn.
  - **AF-05 – Chỉ sửa một tài khoản:** Người dùng chỉ chọn một tài khoản để sửa → cấu hình của các tài khoản còn lại không thay đổi.
  - **AF-06 – Hủy xác nhận ghi đè:** Người dùng chọn **Hủy** tại hộp thoại xác nhận → không lưu; thông tin đang chỉnh sửa vẫn được giữ trên form.
- **Exceptions**:
  - **EX-01:** Tên cấu hình trống hoặc trùng tên không hợp lệ → thông báo lỗi, không lưu.
  - **EX-02:** Người dùng không có quyền → từ chối thao tác.
  - **EX-03:** Lưu cấu hình cho nhiều tài khoản thất bại → không lưu một phần; giữ nguyên cấu hình đã lưu trước đó của tất cả tài khoản.
- **Postconditions**: Cấu hình được lưu cho các tài khoản đã chọn. Cấu hình chỉ tác động đến hóa đơn đồng bộ về sau; không thay đổi ngày kê khai của hóa đơn đã tồn tại và không thay đổi cờ/ngày bắt đầu của 5 luồng đồng bộ.

---

### 2.7. TAXACC-UC-007 — Cung cấp thông tin tài khoản và phiên CQT cho SYNC

- **Actor**: SYNC (bên yêu cầu); TAXACC (bên cung cấp).
- **Preconditions**: SYNC là thành phần nội bộ được cấp quyền truy cập chức năng tích hợp; tài khoản được yêu cầu thuộc phạm vi quản lý của TAXACC.
- **Main Flow**:
  1. SYNC gửi yêu cầu lấy thông tin tài khoản, cấu hình 5 luồng hoặc phiên CQT.
  2. TAXACC trả thông tin tương ứng theo yêu cầu và phạm vi được phép.
  3. Trường hợp yêu cầu lấy phiên, TAXACC trả phiên hiện có nếu hợp lệ; nếu chưa có phiên, việc tự đăng nhập được thực hiện theo trạng thái tự đăng nhập và điều kiện đăng nhập của tài khoản.
  4. TAXACC trả kết quả có phiên hoặc không có phiên kèm trạng thái tương ứng cho SYNC.
- **Alternative Flow**:
  - **AF-01 – Không đủ điều kiện tự đăng nhập:** Tài khoản tắt tự đăng nhập hoặc chưa đủ điều kiện đăng nhập lại → TAXACC trả kết quả không có phiên kèm trạng thái phù hợp.
  - **AF-02 – Chưa có phiên CQT:** TAXACC vẫn cung cấp thông tin tài khoản và cấu hình 5 luồng theo yêu cầu hợp lệ, độc lập với việc tài khoản có phiên CQT hay không.
- **Exceptions**:
  - **EX-01:** Bên gọi không có quyền hoặc yêu cầu ngoài phạm vi → từ chối yêu cầu.
  - **EX-02:** Không tìm thấy tài khoản được yêu cầu → trả kết quả không tìm thấy tài khoản.
- **Postconditions**: SYNC nhận được thông tin tài khoản, cấu hình luồng và kết quả phiên CQT (nếu có) để phục vụ xử lý đồng bộ. TAXACC không tạo hoặc điều phối job đồng bộ.
