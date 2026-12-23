# DOC-06 — Đặc tả Yêu cầu Phần mềm Phân hệ Kết nối Cơ quan Thuế (TAXACC)

| Phiên bản | Ngày | Tác giả | Trạng thái |
|-----------|------|---------|------------|
| 2.0 | 2026-12-22 | BA | Draft |

> **Tiêu chuẩn tham khảo:** ISO/IEC/IEEE 29148:2018  
> **Phân hệ:** `TAXACC` — Kết nối Cơ quan Thuế  
> **Tài liệu liên quan:** DOC-04 — Business Rules; DOC-05 — Use Cases; FS-TAXACC.

## Căn cứ

- mSMI - Tài liệu HDSD phần mềm quản lý rủi ro hóa đơn.docx.
- Luật Quản lý thuế số 108/2025/QH15.
- Nghị định số 254/2026/NĐ-CP về hóa đơn điện tử và chứng từ điện tử.
- Thông tư số 91/2026/TT-BTC hướng dẫn một số nội dung về hóa đơn điện tử, chứng từ điện tử.
- Quyết định số 1233/QĐ-CT ngày 27/08/2026 về thành phần dữ liệu nghiệp vụ hóa đơn, chứng từ điện tử và phương thức truyền nhận với cơ quan thuế.

---

## 1. Yêu cầu Chức năng (Functional Requirements Register)

| FR ID | Tên Yêu cầu | Mô tả Chi tiết | Mức ưu tiên | Source (UC / BR) |
|:---:|---|---|:---:|:---:|
| **TAXACC-FR-001** | Quản lý danh sách tài khoản CQT | Hệ thống phải hiển thị danh sách tài khoản CQT trong phạm vi phân quyền, bao gồm thông tin tài khoản, trạng thái kết nối, cấu hình 5 luồng và thông tin đồng bộ gần đây do SYNC cung cấp. | Must | TAXACC-UC-001<br>TAXACC-BR-004, BR-005 |
| **TAXACC-FR-002** | Khai báo và cập nhật tài khoản CQT | Hệ thống phải cho phép Admin/Agent tạo mới hoặc cập nhật thông tin tài khoản CQT và cấu hình bật/tắt, ngày bắt đầu của 5 luồng dữ liệu. | Must | TAXACC-UC-002<br>TAXACC-BR-001, BR-002, BR-003, BR-007, BR-008, BR-009 |
| **TAXACC-FR-003** | Đăng nhập lại tài khoản CQT | Hệ thống phải cho phép người dùng có quyền yêu cầu đăng nhập lại tài khoản CQT bằng thông tin xác thực đã lưu hoặc mật khẩu mới theo quyền được cấp; kết quả kết nối chỉ được xác nhận khi có phiên CQT hợp lệ. | Must | TAXACC-UC-003<br>TAXACC-BR-001, BR-003, BR-004, BR-007, BR-008 |
| **TAXACC-FR-004** | Ngắt kết nối tài khoản CQT | Hệ thống phải cho phép Admin/Agent đăng xuất CQT đối với một tài khoản, hủy phiên CQT, tắt tự đăng nhập và tắt 5 cờ luồng của tài khoản đó. | Must | TAXACC-UC-003<br>TAXACC-BR-006 |
| **TAXACC-FR-005** | Cấu hình hiển thị tài khoản CQT | Hệ thống phải cho phép Admin/Agent thay đổi thứ tự và trạng thái ẩn/hiện tài khoản trong danh sách thông thường mà không làm thay đổi phạm vi đồng bộ, bản quyền hoặc cảnh báo. | Should | TAXACC-UC-004<br>TAXACC-BR-005 |
| **TAXACC-FR-006** | Theo dõi cảnh báo kết nối | Hệ thống phải thống kê và hiển thị các tài khoản chưa có phiên CQT hoặc có mật khẩu hết hạn trong phạm vi người dùng được xem, bao gồm cả tài khoản đang ẩn. | Should | TAXACC-UC-005<br>TAXACC-BR-004, BR-005 |
| **TAXACC-FR-007** | Bật/tắt tự đăng nhập cho tài khoản CQT | Hệ thống phải cho phép Admin/Agent bật hoặc tắt chính sách tự đăng nhập riêng cho từng tài khoản CQT. | Must | TAXACC-UC-003<br>TAXACC-BR-007 |
| **TAXACC-FR-008** | Xem danh sách cấu hình ngày kê khai | Hệ thống phải hiển thị danh sách tài khoản thuế và thông tin cấu hình ngày kê khai trong phạm vi quản lý; hỗ trợ tìm kiếm, sắp xếp, xem trước và chọn tài khoản. | Must | TAXACC-UC-006<br>TAXACC-BR-010 |
| **TAXACC-FR-009** | Khai báo và cập nhật cấu hình ngày kê khai | Hệ thống phải cho phép người có quyền tạo mới hoặc cập nhật cấu hình ngày kê khai cho một hoặc nhiều tài khoản thuế; cấu hình xác định căn cứ gán ngày kê khai theo từng tổ hợp nghiệp vụ. | Must | TAXACC-UC-006<br>TAXACC-BR-010, BR-011 |
| **TAXACC-FR-010** | Cung cấp thông tin tài khoản và phiên CQT cho SYNC | TAXACC phải cung cấp cho SYNC thông tin tài khoản, trạng thái kết nối, cấu hình 5 luồng và phiên CQT hợp lệ theo phạm vi yêu cầu; không cung cấp mật khẩu hoặc thông tin xác thực thô. | Must | TAXACC-UC-007<br>TAXACC-BR-003, BR-004, BR-005, BR-007, BR-008 |
| **TAXACC-FR-011** | Thông báo thay đổi cấu hình luồng cho SYNC | TAXACC phải thông báo cho SYNC sau khi lưu thành công thay đổi cấu hình tài khoản làm mở rộng phạm vi dữ liệu cần đồng bộ; TAXACC không tạo hoặc điều phối job đồng bộ. | Must | TAXACC-UC-002, UC-007<br>TAXACC-BR-009 |

---

## 2. Đặc tả Chi tiết Yêu cầu Chức năng

### 2.1. TAXACC-FR-001: Quản lý danh sách tài khoản CQT

* **Mục tiêu:** Cung cấp danh sách tài khoản CQT theo phạm vi phân quyền, giúp người dùng theo dõi thông tin tài khoản, trạng thái kết nối, cấu hình luồng và thông tin đồng bộ gần đây.
* **Tác nhân:** Admin, Agent, Kế toán viên.
* **Đầu vào:**
  - Thông tin người dùng và phạm vi tài khoản được phân quyền.
  - Điều kiện lọc, tìm kiếm hoặc phân trang (nếu có).
  - Danh sách tài khoản và cấu hình hiển thị đã lưu.
  - Trạng thái tài khoản và phiên CQT đã được TAXACC ghi nhận.
  - Thông tin thời điểm đồng bộ gần đây của từng luồng do SYNC cung cấp.
* **Xử lý:**
  1. Xác định phạm vi tài khoản người dùng được phép xem.
  2. Lấy các tài khoản thuộc phạm vi; loại khỏi danh sách thông thường các tài khoản được cấu hình ẩn.
  3. Sắp xếp danh sách theo thứ tự hiển thị đã lưu.
  4. Xác định trạng thái tài khoản theo TAXACC-BR-004: Mật khẩu hết hạn, Đã kết nối hoặc Chưa kết nối.
  5. Lấy thông tin đồng bộ gần đây từ SYNC cho từng luồng tương ứng.
  6. Hiển thị thông tin tài khoản, trạng thái, 5 cờ luồng, ngày bắt đầu và các thao tác người dùng được phép thực hiện.
* **Đầu ra:**
  - Danh sách tài khoản CQT theo phạm vi phân quyền, trạng thái ẩn/hiện và thứ tự đã lưu.
  - Trạng thái kết nối, cấu hình 5 luồng và thông tin đồng bộ gần đây (nếu lấy được từ SYNC).
  - Thông báo lỗi tải danh sách hoặc thông tin đồng bộ khi có lỗi.
* **Quy tắc/ràng buộc:**
  - Tài khoản ẩn không xuất hiện trong danh sách thông thường nhưng vẫn thuộc phạm vi đồng bộ, bản quyền và cảnh báo.
  - Không gọi CQT để kiểm tra phiên theo thời gian thực chỉ nhằm hiển thị danh sách.
  - Nếu không lấy được thông tin gần đây từ SYNC, vẫn hiển thị danh sách tài khoản; phần thông tin đồng bộ được để trống hoặc thể hiện không lấy được dữ liệu.
  - Tuân thủ TAXACC-BR-004 và TAXACC-BR-005.

### 2.2. TAXACC-FR-002: Khai báo và cập nhật tài khoản CQT

* **Mục tiêu:** Cho phép Admin/Agent tạo mới hoặc cập nhật thông tin tài khoản CQT và cấu hình 5 luồng dữ liệu thuộc tài khoản.
* **Tác nhân:** Admin, Agent.
* **Đầu vào:**
  - Thao tác được chọn: tạo mới hoặc cập nhật.
  - Username/MST tài khoản CQT.
  - Mật khẩu mới (bắt buộc khi tạo mới; khi cập nhật chỉ nhập nếu cần thay đổi).
  - Trạng thái bật/tắt của 5 luồng: bán ra, bán ra MTT, mua vào, mua vào MTT và TNCN.
  - Ngày bắt đầu tương ứng của từng luồng.
  - Thông tin tài khoản và cấu hình hiện tại (đối với cập nhật).
* **Xử lý:**
  1. Khi tạo mới, hiển thị form trống; khi cập nhật, nạp thông tin tài khoản và cấu hình 5 luồng hiện tại.
  2. Chuẩn hóa username bằng cách cắt khoảng trắng đầu/cuối; từ chối username rỗng hoặc chứa khoảng trắng.
  3. Kiểm tra điều kiện mật khẩu theo trường hợp tạo mới/cập nhật và các quy tắc bảo vệ thông tin xác thực.
  4. Với từng luồng, kiểm tra: nếu bật thì phải có ngày bắt đầu; ngày bắt đầu không được lớn hơn ngày hiện tại.
  5. Khi cập nhật, ngày bắt đầu của từng luồng chỉ được giữ nguyên hoặc lùi về trước, không được chuyển muộn hơn ngày đã lưu. Không cho thêm/sửa ngày bắt đầu của luồng đang tắt.
  6. Lưu thông tin tài khoản và cấu hình 5 luồng khi dữ liệu hợp lệ.
  7. Nếu là tài khoản mới, mật khẩu được thay đổi hoặc tài khoản chưa có token, thực hiện đăng nhập CQT theo điều kiện kết nối và chính sách thử lại.
  8. Nếu thay đổi cấu hình thuộc trường hợp phải thông báo, phát sinh thông báo sang SYNC theo TAXACC-FR-011 sau khi cấu hình đã lưu thành công.
  9. Trả kết quả lưu và kết quả đăng nhập; làm mới danh sách tài khoản.
* **Đầu ra:**
  - Bản ghi tài khoản mới hoặc thông tin tài khoản đã cập nhật.
  - Cấu hình mới nhất của 5 luồng, gồm cờ bật/tắt và ngày bắt đầu.
  - Kết quả đăng nhập CQT nếu phát sinh yêu cầu đăng nhập.
  - Thông báo kết quả lưu; thông tin lỗi xác thực, lỗi lưu hoặc lỗi gửi thông báo sang SYNC (nếu có).
* **Quy tắc/ràng buộc:**
  - Lưu tài khoản thành công không đồng nghĩa với đăng nhập CQT thành công.
  - Nếu lưu thành công nhưng đăng nhập thất bại, giữ tài khoản và cấu hình đã lưu; trạng thái tài khoản là Chưa kết nối và cho phép đăng nhập lại.
  - Không đăng nhập lại khi chỉ cập nhật cấu hình, không đổi mật khẩu và tài khoản đang có token hợp lệ.
  - Thông báo SYNC chỉ phát sinh khi: bật một luồng trước đó đang tắt; lùi ngày bắt đầu của một luồng đang bật; hoặc tạo mới tài khoản có ít nhất một luồng bật.
  - Nếu gửi thông báo thất bại, không hoàn tác cấu hình đã lưu; ghi nhận lỗi và thực hiện gửi lại.
  - Tuân thủ TAXACC-BR-001, BR-002, BR-003, BR-007, BR-008 và BR-009.

### 2.3. TAXACC-FR-003: Đăng nhập lại tài khoản CQT

* **Mục tiêu:** Cho phép người dùng chủ động yêu cầu hệ thống đăng nhập lại một tài khoản CQT và cập nhật trạng thái kết nối khi nhận được phiên hợp lệ.
* **Tác nhân:** Admin, Agent, Kế toán viên; quyền nhập/cập nhật mật khẩu mới chỉ thuộc Admin/Agent.
* **Đầu vào:**
  - Định danh tài khoản CQT cần đăng nhập lại.
  - Mật khẩu mới (nếu Admin/Agent nhập).
  - Mật khẩu đã lưu (được hệ thống sử dụng nội bộ khi không có mật khẩu mới).
  - Kết quả đăng nhập thất bại gần nhất, nhóm lỗi và thời điểm Retry-After (nếu có).
* **Xử lý:**
  1. Hiển thị thông tin tài khoản và form đăng nhập lại; không hiển thị mật khẩu đã lưu.
  2. Nếu người dùng có quyền và nhập mật khẩu mới, sử dụng mật khẩu mới và cập nhật thông tin xác thực đã lưu theo quy tắc bảo vệ.
  3. Kiểm tra nhóm lỗi gần nhất và điều kiện được phép thử lại.
  4. Nếu chưa đủ điều kiện thử lại hoặc còn thời gian Retry-After, không gửi yêu cầu đến CQT và trả thông tin thời điểm/điều kiện có thể thử lại.
  5. Nếu đủ điều kiện, gửi yêu cầu đăng nhập CQT, xử lý CAPTCHA phía server và áp dụng chính sách thử lại.
  6. Chỉ xác nhận đăng nhập thành công khi nhận được phiên CQT hợp lệ; lưu/cập nhật phiên và trạng thái tài khoản.
  7. Khi đăng nhập thất bại, ghi nhận lỗi và cập nhật trạng thái tài khoản tương ứng.
* **Đầu ra:**
  - Kết quả đăng nhập: thành công kèm phiên hợp lệ, hoặc thất bại/không đủ điều kiện kèm trạng thái và thông tin lỗi phù hợp.
  - Trạng thái kết nối tài khoản được cập nhật.
  - Thông tin cảnh báo liên quan được làm mới.
* **Quy tắc/ràng buộc:**
  - Không hiển thị mật khẩu đã lưu.
  - Không tự động thử lại đối với sai username/mật khẩu hoặc tài khoản bị khóa; trường hợp sai mật khẩu chỉ được thử lại sau khi thông tin mật khẩu được cập nhật.
  - Tuân thủ TAXACC-BR-001, BR-003, BR-004, BR-007 và BR-008.

### 2.4. TAXACC-FR-004: Ngắt kết nối tài khoản CQT

* **Mục tiêu:** Ngắt phiên CQT của một tài khoản mà không xóa dữ liệu đã đồng bộ hoặc cấu hình đồng bộ do SYNC quản lý.
* **Tác nhân:** Admin, Agent.
* **Đầu vào:**
  - Định danh tài khoản CQT cần đăng xuất.
  - Kết quả xác nhận thao tác của người dùng.
* **Xử lý:**
  1. Hiển thị hộp thoại xác nhận, nêu rõ thao tác sẽ hủy phiên CQT, tắt tự đăng nhập và tắt cả 5 cờ luồng của tài khoản.
  2. Chỉ tiếp tục khi người dùng xác nhận.
  3. Hủy phiên/token CQT của tài khoản.
  4. Tắt chính sách tự đăng nhập của tài khoản và tắt 5 cờ luồng: bán ra, bán ra MTT, mua vào, mua vào MTT và TNCN.
  5. Giữ nguyên dữ liệu đã đồng bộ và cấu hình đồng bộ theo đối tượng do SYNC quản lý.
  6. Cập nhật trạng thái tài khoản và thông tin cảnh báo liên quan.
* **Đầu ra:**
  - Kết quả ngắt kết nối.
  - Trạng thái phiên, cờ tự đăng nhập và 5 cờ luồng sau thao tác.
  - Thông báo lỗi nếu không hủy được phiên CQT.
* **Quy tắc/ràng buộc:**
  - Hủy xác nhận thì không thay đổi dữ liệu.
  - Không xóa dữ liệu hóa đơn đã đồng bộ hoặc cấu hình đồng bộ do SYNC quản lý.
  - Nếu job SYNC đang chạy khi phiên bị hủy, việc xử lý job tuân theo quy tắc vòng đời job của SYNC; TAXACC không tự điều phối job.
  - Tuân thủ TAXACC-BR-006.

### 2.5. TAXACC-FR-005: Cấu hình hiển thị tài khoản CQT

* **Mục tiêu:** Cho phép Admin/Agent sắp xếp và kiểm soát việc hiển thị tài khoản trong danh sách thông thường.
* **Tác nhân:** Admin, Agent.
* **Đầu vào:**
  - Danh sách tài khoản thuộc phạm vi quản lý.
  - Thứ tự hiển thị được nhập cho từng tài khoản.
  - Trạng thái ẩn/hiện được chọn cho từng tài khoản.
  - Xác nhận của người dùng khi có tài khoản được chuyển sang ẩn.
* **Xử lý:**
  1. Hiển thị danh sách tài khoản cùng thứ tự và trạng thái hiển thị hiện tại.
  2. Tiếp nhận thay đổi thứ tự và trạng thái ẩn/hiện.
  3. Kiểm tra mọi tài khoản có số thứ tự và sau khi thay đổi còn ít nhất một tài khoản hiển thị.
  4. Nếu có tài khoản được chuyển sang ẩn, hiển thị xác nhận về phạm vi ảnh hưởng.
  5. Chỉ lưu khi người dùng xác nhận; lưu thứ tự và trạng thái hiển thị mới.
  6. Làm mới danh sách tài khoản theo cấu hình vừa lưu.
* **Đầu ra:**
  - Thứ tự hiển thị và trạng thái ẩn/hiện mới của các tài khoản.
  - Thông báo kết quả lưu hoặc lỗi kiểm tra/lưu.
* **Quy tắc/ràng buộc:**
  - Từ chối lưu nếu có tài khoản chưa có số thứ tự hoặc nếu thao tác làm ẩn toàn bộ tài khoản.
  - Tài khoản ẩn vẫn được xem xét trong phạm vi đồng bộ, bản quyền và cảnh báo kết nối.
  - Tuân thủ TAXACC-BR-005.

### 2.6. TAXACC-FR-006: Theo dõi cảnh báo kết nối

* **Mục tiêu:** Giúp người dùng nhận biết tài khoản CQT chưa có phiên kết nối hoặc có mật khẩu hết hạn để thực hiện xử lý.
* **Tác nhân:** Admin, Agent, Kế toán viên theo phạm vi tài khoản được xem.
* **Đầu vào:**
  - Phạm vi tài khoản người dùng được phép xem.
  - Thông tin tài khoản, trạng thái mật khẩu và trạng thái phiên đã lưu.
  - Trạng thái ẩn/hiện của tài khoản.
* **Xử lý:**
  1. Lấy tài khoản thuộc phạm vi cảnh báo của người dùng, bao gồm cả tài khoản đang được cấu hình ẩn.
  2. Xác định trạng thái tài khoản theo TAXACC-BR-004.
  3. Thống kê và hiển thị số tài khoản chưa có token/phiên hợp lệ.
  4. Hiển thị danh sách tài khoản có mật khẩu hết hạn và hướng dẫn xử lý tương ứng.
  5. Cho phép người dùng chọn tài khoản và thực hiện thao tác đăng nhập lại hoặc cập nhật mật khẩu theo quyền.
  6. Làm mới cảnh báo sau khi trạng thái tài khoản thay đổi.
* **Đầu ra:**
  - Số lượng và danh sách tài khoản chưa có phiên hợp lệ.
  - Danh sách tài khoản có mật khẩu hết hạn.
  - Trạng thái cảnh báo sau khi dữ liệu tài khoản thay đổi.
* **Quy tắc/ràng buộc:**
  - Cảnh báo được xác định từ dữ liệu tài khoản/trạng thái đã lưu; không yêu cầu gọi CQT theo thời gian thực chỉ để dựng cảnh báo.
  - Tài khoản ẩn vẫn xuất hiện trong phạm vi cảnh báo.
  - Việc xem cảnh báo không tự thay đổi trạng thái kết nối.
  - Tuân thủ TAXACC-BR-004 và BR-005.

### 2.7. TAXACC-FR-007: Bật/tắt tự đăng nhập cho tài khoản CQT

* **Mục tiêu:** Cho phép Admin/Agent kiểm soát chính sách tự đăng nhập độc lập cho từng tài khoản CQT.
* **Tác nhân:** Admin, Agent.
* **Đầu vào:**
  - Định danh tài khoản CQT.
  - Trạng thái tự đăng nhập hiện tại.
  - Trạng thái tự đăng nhập mới do người dùng chọn (bật/tắt).
* **Xử lý:**
  1. Lấy và hiển thị trạng thái tự đăng nhập hiện tại của tài khoản được chọn.
  2. Tiếp nhận thao tác bật hoặc tắt tự đăng nhập.
  3. Lưu trạng thái mới gắn với chính tài khoản được chọn.
  4. Trả kết quả lưu và cập nhật trạng thái hiển thị.
* **Đầu ra:**
  - Trạng thái tự đăng nhập mới của tài khoản.
  - Thông báo lưu thành công hoặc lỗi; nếu lưu thất bại, trạng thái đã lưu trước đó được giữ nguyên.
* **Quy tắc/ràng buộc:**
  - Chính sách được quản lý riêng theo từng tài khoản, không phải một cờ bật/tắt dùng chung toàn hệ thống.
  - Thay đổi tự đăng nhập không tự thay đổi 5 cờ cấu hình luồng hoặc cấu hình đồng bộ của SYNC.
  - Khi đăng xuất CQT theo FR-004, tự đăng nhập của tài khoản bị tắt.
  - Tuân thủ TAXACC-BR-007.

### 2.8. TAXACC-FR-008: Xem danh sách cấu hình ngày kê khai

* **Mục tiêu:** Cung cấp danh sách tài khoản thuế và cấu hình ngày kê khai để người dùng tìm kiếm, xem trước và chọn tài khoản cần khai báo/cập nhật.
* **Tác nhân:** Admin đơn vị, Agent.
* **Đầu vào:**
  - Phạm vi tài khoản thuế người dùng được phép quản lý.
  - Điều kiện tìm kiếm theo MST, tên công ty hoặc tên cấu hình.
  - Tiêu chí sắp xếp và phân trang.
  - Thông tin cấu hình ngày kê khai hiện tại của từng tài khoản.
* **Xử lý:**
  1. Lấy các tài khoản thuế thuộc phạm vi quản lý.
  2. Hiển thị MST, tên công ty, tên cấu hình, trạng thái tự động thêm ngày kê khai và thao tác.
  3. Cho phép tìm kiếm theo MST, tên công ty hoặc tên cấu hình; hỗ trợ sắp xếp danh sách.
  4. Với tài khoản chưa khai báo, hiển thị tên cấu hình trống.
  5. Cho phép xem trước cấu hình hiện tại ở chế độ chỉ đọc; nếu tài khoản chưa có cấu hình, hiển thị cấu hình mặc định.
  6. Cho phép chọn một hoặc nhiều tài khoản. Khi chọn một tên cấu hình, tự chọn các tài khoản khác đang sử dụng cùng cấu hình.
  7. Chuyển sang FR-009 khi người dùng yêu cầu khai báo/cập nhật cấu hình cho các tài khoản đã chọn.
* **Đầu ra:**
  - Danh sách tài khoản và thông tin cấu hình ngày kê khai theo phạm vi, điều kiện tìm kiếm và sắp xếp.
  - Thông tin cấu hình ở chế độ xem trước.
  - Tập tài khoản được chọn để chuyển sang FR-009.
* **Quy tắc/ràng buộc:**
  - Chỉ người dùng có quyền mới được truy cập chức năng.
  - Xem trước không làm thay đổi dữ liệu.
  - Tuân thủ TAXACC-BR-010.

### 2.9. TAXACC-FR-009: Khai báo và cập nhật cấu hình ngày kê khai

* **Mục tiêu:** Cho phép người dùng thiết lập hoặc thay đổi cách xác định ngày kê khai tự động cho hóa đơn của một hoặc nhiều tài khoản thuế.
* **Tác nhân:** Admin đơn vị, Agent.
* **Đầu vào:**
  - Một hoặc nhiều tài khoản được chọn từ FR-008.
  - Cờ “Tự động thêm ngày kê khai”.
  - Tên cấu hình.
  - Bảng căn cứ “Ngày kê khai theo” cho từng tổ hợp loại hóa đơn, có mã/không mã và chiều mua vào/bán ra.
  - Xác nhận ghi đè cấu hình cũ (khi lưu).
* **Xử lý:**
  1. Mở form cấu hình cho các tài khoản được chọn.
  2. Nếu chọn một tài khoản hoặc nhiều tài khoản cùng cấu hình, nạp cấu hình hiện tại. Nếu chọn nhiều tài khoản khác cấu hình, nạp cấu hình của tài khoản được chọn đầu tiên. Nếu tài khoản chưa có cấu hình, nạp cấu hình mặc định.
  3. Cho phép bật/tắt “Tự động thêm ngày kê khai” và nhập tên cấu hình.
  4. Hiển thị các tổ hợp trong bảng cấu hình; mỗi dòng cho phép chọn một căn cứ: Ngày lập, Ngày cấp mã hoặc Ngày ký.
  5. Khi người dùng chọn Lưu, kiểm tra dữ liệu và yêu cầu xác nhận ghi đè cấu hình cũ.
  6. Sau khi người dùng xác nhận, áp dụng cùng cấu hình cho tất cả tài khoản đã chọn.
  7. Khi người dùng chọn Khôi phục mặc định, đưa các trường trên form về giá trị mặc định; thao tác chỉ có hiệu lực khi người dùng tiếp tục lưu.
  8. Khi người dùng bỏ chọn “Tự động thêm ngày kê khai”, vẫn lưu cấu hình; các hóa đơn đồng bộ về sau không được tự động gán ngày kê khai.
* **Đầu ra:**
  - Cấu hình ngày kê khai được lưu cho tất cả tài khoản đã chọn.
  - Trạng thái tự động thêm ngày kê khai và bảng căn cứ mới.
  - Thông báo kết quả lưu hoặc lỗi kiểm tra/xác nhận.
* **Quy tắc/ràng buộc:**
  - Tên cấu hình bắt buộc và không được trùng.
  - Giá trị mặc định theo tổ hợp:
  
    | Có mã | Chiều | Ngày kê khai theo mặc định |
    |:---:|---|---|
    | Có | Mua vào | Ngày lập |
    | Có | Bán ra | Ngày cấp mã |
    | Không | Mua vào | Ngày ký |
    | Không | Bán ra | Ngày lập |
  - Hủy xác nhận hoặc đóng form trước khi lưu thì không thay đổi cấu hình đã lưu.
  - Cấu hình chỉ tác động đến hóa đơn đồng bộ về sau; không thay đổi ngày kê khai của hóa đơn đã tồn tại.
  - Lưu cấu hình ngày kê khai không thay đổi cờ/ngày bắt đầu của 5 luồng và không phát sinh thông báo hoặc job đồng bộ SYNC.
  - Tuân thủ TAXACC-BR-010 và BR-011.

### 2.10. TAXACC-FR-010: Cung cấp thông tin tài khoản và phiên CQT cho SYNC

* **Mục tiêu:** Cung cấp dữ liệu do TAXACC quản lý để SYNC xác định tài khoản đủ điều kiện xử lý và sử dụng phiên CQT khi thực hiện đồng bộ.
* **Bên gọi:** SYNC.
* **Đầu vào:**
  - Yêu cầu lấy danh sách/thông tin tài khoản hoặc yêu cầu lấy phiên CQT.
  - Định danh tài khoản và/hoặc điều kiện phạm vi, luồng cần truy vấn.
  - Thông tin xác thực của thành phần nội bộ gọi API.
  - Dữ liệu tài khoản, cấu hình 5 luồng và phiên CQT đã lưu trong TAXACC.
* **Xử lý:**
  1. Xác thực thành phần nội bộ gọi API và kiểm tra phạm vi dữ liệu được phép truy cập.
  2. Khi nhận yêu cầu lấy thông tin tài khoản, trả dữ liệu tài khoản theo phạm vi yêu cầu, bao gồm cả tài khoản ẩn nếu tài khoản đáp ứng điều kiện lấy dữ liệu.
  3. Dữ liệu cấu hình trả về bao gồm trạng thái kết nối, trạng thái phiên và cờ bật/tắt cùng ngày bắt đầu của 5 luồng.
  4. Khi nhận yêu cầu lấy phiên, kiểm tra tài khoản có phiên CQT hợp lệ hay không.
  5. Nếu có phiên hợp lệ, trả phiên hiện tại; không thực hiện đăng nhập CQT lại chỉ để thay thế phiên đang hợp lệ.
  6. Nếu chưa có phiên hợp lệ, kiểm tra chính sách tự đăng nhập riêng của tài khoản và điều kiện thử lại theo TAXACC-BR-007.
  7. Nếu đủ điều kiện, thực hiện đăng nhập CQT; xử lý CAPTCHA, số lượt thử lại và thời gian chờ theo chính sách.
  8. Trả phiên hợp lệ nếu đăng nhập thành công; nếu không thành công hoặc không đủ điều kiện, trả kết quả không có phiên kèm trạng thái phù hợp.
* **Đầu ra:**
  - Thông tin tài khoản, trạng thái kết nối và cấu hình 5 luồng theo phạm vi yêu cầu.
  - Phiên CQT hợp lệ hoặc kết quả không có phiên kèm trạng thái tương ứng.
  - Kết quả xác thực/ủy quyền hoặc thông tin lỗi khi yêu cầu không hợp lệ.
* **Quy tắc/ràng buộc:**
  - Không trả mật khẩu hoặc thông tin xác thực thô cho SYNC.
  - Việc lấy thông tin tài khoản/cấu hình 5 luồng không phụ thuộc vào việc tài khoản có phiên CQT hợp lệ hay không.
  - Chỉ tự động đăng nhập khi chính sách tự đăng nhập của chính tài khoản được bật và đáp ứng điều kiện thử lại.
  - TAXACC chỉ cung cấp dữ liệu và phiên; không tạo, xếp hàng hoặc điều phối job đồng bộ.
  - Tuân thủ TAXACC-BR-003, BR-004, BR-005, BR-007 và BR-008.

### 2.11. TAXACC-FR-011: Thông báo thay đổi cấu hình luồng cho SYNC

* **Mục tiêu:** Thông báo cho SYNC khi cấu hình tài khoản thay đổi theo hướng mở rộng phạm vi dữ liệu cần đồng bộ, để SYNC tự quyết định việc tiếp nhận và xử lý yêu cầu.
* **Bên gửi/Bên nhận:** TAXACC → SYNC.
* **Đầu vào:**
  - Kết quả lưu thành công tài khoản và cấu hình 5 luồng từ FR-002.
  - Định danh tài khoản.
  - Cấu hình luồng trước và sau thay đổi: loại luồng, cờ bật/tắt và ngày bắt đầu.
* **Xử lý:**
  1. Chỉ xét phát sinh thông báo sau khi thông tin tài khoản/cấu hình đã được lưu thành công.
  2. Phát sinh thông báo khi có một trong các thay đổi:
     - Bật một luồng trước đó đang tắt.
     - Lùi ngày bắt đầu của một luồng đang bật.
     - Tạo mới tài khoản có ít nhất một luồng được bật.
  3. Tạo nội dung thông báo gồm định danh tài khoản và thông tin luồng/cấu hình cần thiết để SYNC nhận biết thay đổi.
  4. Gửi thông báo sang SYNC.
  5. Ghi nhận kết quả tiếp nhận; nếu gửi thất bại, ghi nhận lỗi và thực hiện gửi lại theo cơ chế tích hợp.
  6. Không phát sinh thông báo yêu cầu đồng bộ bù đối với thay đổi không mở rộng phạm vi dữ liệu, chẳng hạn chỉ đổi mật khẩu hoặc thông tin không ảnh hưởng cấu hình luồng.
* **Đầu ra:**
  - Thông báo thay đổi cấu hình luồng được gửi sang SYNC, kèm thông tin tài khoản và cấu hình liên quan.
  - Kết quả tiếp nhận thông báo hoặc thông tin lỗi phục vụ ghi nhận và gửi lại.
* **Quy tắc/ràng buộc:**
  - Không gửi thông báo nếu thao tác lưu tài khoản/cấu hình thất bại.
  - Gửi thông báo thất bại không làm hoàn tác cấu hình TAXACC đã lưu.
  - TAXACC không tạo hoặc điều phối job; việc kiểm tra trùng, xếp hàng và tạo job thuộc SYNC.
  - Việc tắt luồng do đăng xuất CQT theo FR-004 không phát sinh yêu cầu đồng bộ bù.
  - Tuân thủ TAXACC-BR-009.

---

## 3. Yêu cầu phi chức năng liên quan

| Mã | Yêu cầu/ràng buộc | Phạm vi áp dụng |
|---|---|---|
| **TAXACC-NFR-001** | Kiểm tra quyền và phạm vi tài khoản ở phía server; không chỉ dựa vào việc ẩn thao tác trên giao diện. | FR-001 đến FR-011 |
| **TAXACC-NFR-002** | Mật khẩu CQT phải được bảo vệ khi lưu trữ và sử dụng; không trả mật khẩu qua API và không ghi mật khẩu vào log. | FR-002, FR-003, FR-010 |
| **TAXACC-NFR-003** | Thông báo thay đổi cấu hình sang SYNC phải được ghi nhận và có cơ chế gửi lại khi thất bại; không làm mất thay đổi đã lưu tại TAXACC. | FR-002, FR-011 |
| **TAXACC-NFR-004** | Khi lưu cấu hình cho nhiều tài khoản, dữ liệu phải được cập nhật nhất quán theo kết quả xác nhận; không để xảy ra trạng thái cập nhật một phần. | FR-009 |
| **TAXACC-NFR-005** | Danh sách tài khoản và danh sách cấu hình ngày kê khai phải hỗ trợ tìm kiếm, sắp xếp và phân trang theo phạm vi được phân quyền. | FR-001, FR-008 |
| **TAXACC-NFR-006** | Nhật ký thao tác không được chứa mật khẩu hoặc thông tin xác thực thô. | FR-002, FR-003, FR-004, FR-007, FR-009 |

---

## 4. Trạng thái và dữ liệu nghiệp vụ liên quan

### 4.1. Trạng thái tài khoản CQT

| Thứ tự ưu tiên | Điều kiện | Trạng thái |
|:---:|---|---|
| 1 | Mật khẩu đã hết hạn | Mật khẩu hết hạn |
| 2 | Mật khẩu chưa hết hạn và có phiên/token CQT hợp lệ | Đã kết nối |
| 3 | Không thuộc hai trường hợp trên | Chưa kết nối |

Trạng thái được xác định từ dữ liệu tài khoản và phiên đã lưu; không phải kết quả kiểm tra phiên CQT theo thời gian thực mỗi khi tải danh sách.

### 4.2. Năm luồng cấu hình trên tài khoản

| Luồng | Cờ cấu hình | Ngày bắt đầu |
|---|---|---|
| Hóa đơn bán ra | Bật/tắt bán ra | Ngày lập hóa đơn sớm nhất được đồng bộ |
| Hóa đơn bán ra MTT | Bật/tắt bán ra MTT | Ngày lập hóa đơn sớm nhất được đồng bộ |
| Hóa đơn mua vào | Bật/tắt mua vào | Ngày lập hóa đơn sớm nhất được đồng bộ |
| Hóa đơn mua vào MTT | Bật/tắt mua vào MTT | Ngày lập hóa đơn sớm nhất được đồng bộ |
| TNCN | Bật/tắt TNCN | Ngày chứng từ sớm nhất được đồng bộ |

### 4.3. Căn cứ xác định ngày kê khai mặc định

| Có mã | Chiều hóa đơn | Ngày kê khai theo mặc định |
|---|---|---|
| Có | Mua vào | Ngày lập |
| Có | Bán ra | Ngày cấp mã |
| Không | Mua vào | Ngày ký |
| Không | Bán ra | Ngày lập |

