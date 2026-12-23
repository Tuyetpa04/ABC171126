# DOC-04 — Quy tắc Nghiệp vụ Phân hệ Kết nối Cơ quan Thuế (TAXACC)

| Phiên bản | Ngày | Tác giả | Trạng thái |
|-----------|------|---------|------------|
| 2.0 | 2026-11-08 | BA | Baseline Unified v2.0 |

> **Phân hệ:** `TAXACC` — Kết nối Cơ quan Thuế & Đồng bộ HĐĐT  
> **Căn cứ tài liệu:** *mSMI - Tài liệu HDSD phần mềm quản lý rủi ro hóa đơn.docx*.  
> **Căn cứ pháp lý:** Luật Quản lý thuế số 108/2025/QH15; Nghị định số 254/2026/NĐ-CP; Thông tư số 91/2026/TT-BTC; Quyết định số 1233/QĐ-CT ngày 27/08/2026.

---

## 1. Danh mục Quy tắc Nghiệp vụ (Business Rules Register)

| ID | Tên Quy tắc | Mô tả Tóm tắt Rule | Loại Rule | Mức ưu tiên | Trace (UC / FR) |
|:---:|---|---|:---:|:---:|:---:|
| **TAXACC-BR-001** | Bảng Mã lỗi Đăng nhập CQT | Quá trình xác thực với Cổng HĐĐT Tổng cục Thuế bắt buộc phân loại phản hồi theo bảng mã lỗi chuẩn (`00` đến `07`) để hiển thị thông báo chính xác cho người dùng. | Validation | Must | TAXACC-UC-001<br>TAXACC-FR-001 |
| **TAXACC-BR-002** | Mã hóa Mật khẩu Tài khoản Thuế | Mật khẩu tài khoản Thuế của doanh nghiệp bắt buộc phải được mã hóa đối xứng AES-256-CBC trước khi lưu vào CSDL; chỉ giải mã trong RAM khi gửi request đăng nhập sang CQT. | Security / Crypto | Must | TAXACC-UC-001<br>TAXACC-FR-001 |
| **TAXACC-BR-003** | Điều kiện đăng nhập và kết nối CQT | Chỉ xác định kết nối thành công khi CQT trả về phiên hợp lệ; việc đăng nhập phải sử dụng thông tin xác thực đã lưu hoặc mật khẩu mới được người có quyền cung cấp, đồng thời tuân thủ điều kiện thử lại. | Authentication | Must | TAXACC-UC-002, 003, 009<br>TAXACC-FR-002, 003, 010 |
| **TAXACC-BR-004** | Xác định trạng thái tài khoản CQT | Trạng thái tài khoản được xác định từ tình trạng mật khẩu và thông tin phiên đã lưu theo thứ tự ưu tiên: Mật khẩu hết hạn, Đã kết nối, Chưa kết nối; không kiểm tra phiên CQT thời gian thực khi tải danh sách hoặc cảnh báo. | State / Validation | Must | TAXACC-UC-001, 003, 006, 009<br>TAXACC-FR-001, 003, 006, 010 |
| **TAXACC-BR-005** | Phạm vi ảnh hưởng của cấu hình ẩn/hiện tài khoản | Cấu hình ẩn/hiện và thứ tự chỉ điều khiển cách hiển thị danh sách thông thường; tài khoản ẩn vẫn thuộc phạm vi đồng bộ, tính bản quyền và cảnh báo kết nối. | Display / Scope | Must | TAXACC-UC-001, 005, 006, 009<br>TAXACC-FR-001, 005, 006, 010 |
| **TAXACC-BR-006** | Ngắt kết nối tài khoản CQT | Khi Admin/Agent xác nhận đăng xuất CQT, hệ thống hủy phiên CQT, tắt tự đăng nhập và cả 5 cờ luồng của tài khoản; dữ liệu đã đồng bộ và cấu hình đồng bộ do SYNC quản lý được giữ nguyên. | Account Lifecycle | Must | TAXACC-UC-004<br>TAXACC-FR-004 |
| **TAXACC-BR-007** | Chính sách tự đăng nhập và thử lại | Việc tự đăng nhập phụ thuộc chính sách toàn hệ thống và điều kiện thử lại theo nhóm lỗi; phải tôn trọng Retry-After, không tự động thử lại khi sai thông tin đăng nhập hoặc tài khoản bị khóa. | Authentication / Retry | Must | TAXACC-UC-002, 003, 007, 009<br>TAXACC-FR-002, 003, 007, 010 |
| **TAXACC-BR-008** | Quản lý và bảo vệ thông tin xác thực CQT | Thông tin xác thực được lưu trữ an toàn, không hiển thị lại hoặc trả qua API; chỉ được sử dụng nội bộ cho yêu cầu đăng nhập CQT và không được ghi vào nhật ký. | Security | Must | TAXACC-UC-002, 003, 009<br>TAXACC-FR-002, 003, 010 |
| **TAXACC-BR-009** | Điều kiện thông báo thay đổi cấu hình luồng cho SYNC | TAXACC thông báo SYNC khi thêm tài khoản có luồng bật, bật một luồng đang tắt hoặc lùi ngày bắt đầu của luồng đang bật; thay đổi không mở rộng phạm vi dữ liệu không phát sinh yêu cầu đồng bộ bù. | Integration | Must | TAXACC-UC-002, 009<br>TAXACC-FR-002, 010 |
| **TAXACC-BR-010** | Quản lý cấu hình ngày kê khai | Cấu hình ngày kê khai gồm cờ tự động thêm, tên cấu hình và căn cứ ngày kê khai theo từng tổ hợp loại hóa đơn, trạng thái có mã/không mã và chiều mua vào/bán ra; một lần lưu áp dụng cho toàn bộ tài khoản được chọn. | Configuration | Must | TAXACC-UC-008<br>TAXACC-FR-008, 009 |
| **TAXACC-BR-011** | Xác định ngày kê khai tự động cho hóa đơn | Khi cấu hình bật tự động thêm ngày kê khai, hóa đơn đồng bộ về sau thời điểm lưu được gán ngày kê khai theo căn cứ đã cấu hình cho đúng tổ hợp; cấu hình không làm thay đổi ngày kê khai của hóa đơn đã tồn tại. | Data Processing | Must | TAXACC-UC-008<br>TAXACC-FR-009 |




---

## 2. Chi tiết Quy tắc Nghiệp vụ (Detailed Business Rules Specification)

### 2.1. TAXACC-BR-001: Bảng Mã lỗi Đăng nhập CQT
Quá trình xác thực thông tin tài khoản thuế trên Cổng Dịch vụ Hóa đơn điện tử của Tổng cục Thuế bắt buộc chuẩn hóa theo bảng mã lỗi:

| Mã lỗi (`errorCode`) | Thông điệp nghiệp vụ hiển thị (`message`) | Hướng xử lý kỹ thuật & Hướng dẫn người dùng |
|:---:|---|---|
| `00` | Thành công | Lưu thông tin tài khoản vào bảng `externalaccounts`, kích hoạt cơ chế đồng bộ tự động. |
| `01` | Bạn chưa nhập đủ thông tin username/password | Bắt buộc điền đầy đủ cả Mã số thuế và Mật khẩu trên biểu mẫu. |
| `02` | Username không đúng định dạng mã số thuế | Kiểm tra định dạng MST: 10 chữ số (doanh nghiệp) hoặc 13 chữ số có gạch nối `-` (chi nhánh). |
| `03` | Mật khẩu phải bao gồm chữ hoa, chữ thường, chữ số, ký tự đặc biệt | Yêu cầu người dùng kiểm tra lại quy chuẩn mật khẩu theo chính sách của Tổng cục Thuế. |
| `04` | Không lấy được captcha từ CQT | Tự động thử lại kết nối 3 lần qua Proxy IP khác hoặc thông báo kiểm tra đường truyền CQT. |
| `05` | Trang web của CQT gián đoạn, vui lòng thử lại sau | Cổng Thuế bảo trì hoặc quá tải; lưu trạng thái tạm dừng và lập lịch thử lại sau 15 phút. |
| `06` | Không xác thực được Captcha, vui lòng thử lại | Tự động lấy lại Captcha SVG/hình ảnh mới và gửi lại cho module OCR/giải mã. |
| `07` | Tên đăng nhập hoặc mật khẩu không đúng | Thông báo người dùng kiểm tra đăng nhập trực tiếp trên trang `hoadondientu.gdt.gov.vn`. |

---

* **Source:** *mSMI - Tài liệu HDSD phần mềm quản lý rủi ro hóa đơn.docx*; Luật Quản lý thuế số 108/2025/QH15; Nghị định số 254/2026/NĐ-CP; Thông tư số 91/2026/TT-BTC; Quyết định số 1233/QĐ-CT ngày 27/08/2026.


* **Source:** *mSMI - Tài liệu HDSD phần mềm quản lý rủi ro hóa đơn.docx*.
### 2.2. TAXACC-BR-002: Mã hóa Mật khẩu Tài khoản Thuế (AES-256-CBC)
* **Statement**: Mật khẩu tài khoản Thuế của người dùng là thông tin nhạy cảm cấp độ tối mật, bắt buộc phải được mã hóa trước khi ghi vào CSDL và tuyệt đối không bao giờ xuất hiện ở dạng plain text trong nhật ký hệ thống.
* **Condition**: Kích hoạt khi người dùng tạo mới tài khoản thuế (`POST /external-accounts`) hoặc cập nhật mật khẩu (`PUT /external-accounts/:id`).
* **Action / Algorithm**:
  1. Sinh ngẫu nhiên Vector khởi tạo `iv` (16 bytes) cho mỗi lần mã hóa.
  2. Áp dụng thuật toán mã hóa đối xứng `AES-256-CBC` kết hợp với khóa bí mật ứng dụng (`APP_SECRET_KEY`) cấu hình trong biến môi trường máy chủ.
  3. Lưu chuỗi mật mã hóa (`encryptedPassword`) và chuỗi `iv` vào bảng `externalaccounts`.
  4. Khi Worker cào hóa đơn cần gửi yêu cầu đăng nhập sang CQT:
     - Đọc dữ liệu từ DB, giải mã trong RAM.
     - Sử dụng mật khẩu trong bộ nhớ đệm để gửi payload đăng nhập lấy Token JWT từ CQT.
     - Sau khi nhận Token hoặc gặp lỗi, lập tức xóa biến plain text khỏi bộ nhớ RAM để chống rò rỉ (Garbage Collection).
  5. Cấm tuyệt đối việc in log mật khẩu (`console.log`, log file, Winston logger) ở bất kỳ tầng nào.
* **Schema / Fields**: `externalaccounts.password` (chuỗi hex/base64 mã hóa), `externalaccounts.iv`.

* **Source:** *mSMI - Tài liệu HDSD phần mềm quản lý rủi ro hóa đơn.docx*; Luật Quản lý thuế số 108/2025/QH15; Nghị định số 254/2026/NĐ-CP; Thông tư số 91/2026/TT-BTC; Quyết định số 1233/QĐ-CT ngày 27/08/2026.


* **Source:** *mSMI - Tài liệu HDSD phần mềm quản lý rủi ro hóa đơn.docx*.
### 2.3. TAXACC-BR-003: Điều kiện đăng nhập và kết nối CQT
* **Statement**: Tài khoản TAXACC chỉ được xác định là đã kết nối khi hệ thống nhận được phiên CQT hợp lệ. Việc lưu thông tin tài khoản hoặc cấu hình luồng không đồng nghĩa với đăng nhập CQT thành công.
* **Condition**: Áp dụng khi tạo mới tài khoản, cập nhật mật khẩu, tài khoản chưa có phiên hợp lệ, người dùng yêu cầu đăng nhập lại hoặc SYNC yêu cầu TAXACC cung cấp phiên.
* **Action**:
  1. Khi tạo mới tài khoản, đổi mật khẩu hoặc tài khoản chưa có token, TAXACC thực hiện đăng nhập Cổng HĐĐT bằng thông tin xác thực tương ứng.
  2. Khi người dùng đăng nhập lại, mặc định sử dụng mật khẩu đã lưu. Admin/Agent có thể nhập mật khẩu mới; Kế toán viên không có quyền cập nhật mật khẩu.
  3. TAXACC xử lý CAPTCHA tự động phía server; người dùng không phải nhập CAPTCHA trên form đăng nhập lại.
  4. Chỉ ghi nhận đăng nhập thành công khi nhận được phiên CQT hợp lệ. Khi thành công, lưu/cập nhật phiên và cung cấp phiên cho SYNC qua TAXACC-FR-010.
  5. Nếu lưu tài khoản/cấu hình thành công nhưng đăng nhập thất bại, vẫn giữ tài khoản và cấu hình đã lưu; trạng thái tài khoản là Chưa kết nối và cho phép thực hiện đăng nhập lại.
  6. Khi SYNC yêu cầu phiên, TAXACC trả phiên hiện có nếu còn hợp lệ; nếu chưa có phiên, việc tự đăng nhập phải tuân thủ TAXACC-BR-007.
* **Exception**:
  - Thông tin xác thực không hợp lệ hoặc tài khoản CQT bị khóa: không xác định kết nối thành công; xử lý theo nhóm lỗi tại TAXACC-BR-001 và TAXACC-BR-007.
  - Không đủ điều kiện thử lại: không gửi yêu cầu đăng nhập đến CQT; trả kết quả không có phiên và trạng thái phù hợp.
  - Đăng nhập thất bại sau khi lưu tài khoản: không hoàn tác tài khoản/cấu hình đã lưu.

* **Source:** *mSMI - Tài liệu HDSD phần mềm quản lý rủi ro hóa đơn.docx*; Luật Quản lý thuế số 108/2025/QH15; Nghị định số 254/2026/NĐ-CP; Thông tư số 91/2026/TT-BTC; Quyết định số 1233/QĐ-CT ngày 27/08/2026.


* **Source:** *mSMI - Tài liệu HDSD phần mềm quản lý rủi ro hóa đơn.docx*.
### 2.4. TAXACC-BR-004: Xác định trạng thái tài khoản CQT
* **Statement**: Trạng thái kết nối hiển thị của tài khoản CQT được suy ra từ dữ liệu tài khoản và phiên đã lưu, theo thứ tự ưu tiên cố định.
* **Condition**: Áp dụng khi hiển thị danh sách tài khoản, cảnh báo kết nối, cập nhật kết quả đăng nhập hoặc cung cấp thông tin tài khoản cho module nội bộ.
* **Action**:
  1. Nếu thông tin tài khoản cho biết mật khẩu đã hết hạn, xác định trạng thái là **Mật khẩu hết hạn**.
  2. Nếu mật khẩu chưa hết hạn và tài khoản có phiên/token CQT hợp lệ, xác định trạng thái là **Đã kết nối**.
  3. Nếu không thuộc hai trường hợp trên, xác định trạng thái là **Chưa kết nối**.
  4. Cập nhật trạng thái khi thông tin mật khẩu hoặc phiên thay đổi sau thao tác đăng nhập, đăng nhập lại hoặc đăng xuất.
  5. Khi tải danh sách hoặc cảnh báo, sử dụng dữ liệu trạng thái đã có; không gọi CQT để kiểm tra phiên theo thời gian thực chỉ nhằm hiển thị trạng thái.
* **Exception**:
  - Không tải được dữ liệu tài khoản: thông báo lỗi tải dữ liệu; không tự suy diễn trạng thái.
  - Không có token hoặc phiên không còn hợp lệ: không hiển thị trạng thái Đã kết nối.

* **Source:** *mSMI - Tài liệu HDSD phần mềm quản lý rủi ro hóa đơn.docx*; Luật Quản lý thuế số 108/2025/QH15; Nghị định số 254/2026/NĐ-CP; Thông tư số 91/2026/TT-BTC; Quyết định số 1233/QĐ-CT ngày 27/08/2026.


* **Source:** *mSMI - Tài liệu HDSD phần mềm quản lý rủi ro hóa đơn.docx*.
### 2.5. TAXACC-BR-005: Phạm vi ảnh hưởng của cấu hình ẩn/hiện tài khoản
* **Statement**: Cấu hình ẩn/hiện và thứ tự tài khoản chỉ điều khiển việc trình bày danh sách tài khoản thông thường, không thay đổi trạng thái tài khoản hoặc phạm vi xử lý nghiệp vụ.
* **Condition**: Áp dụng khi Admin/Agent cấu hình thứ tự và trạng thái hiển thị tài khoản.
* **Action**:
  1. Lưu thứ tự hiển thị cho các tài khoản trong phạm vi quản lý; mọi tài khoản phải có số thứ tự.
  2. Khi lưu cấu hình ẩn/hiện, bảo đảm còn ít nhất một tài khoản ở trạng thái hiển thị.
  3. Trước khi lưu thao tác ẩn tài khoản, hiển thị xác nhận nêu rõ tài khoản ẩn vẫn được đồng bộ nếu đủ điều kiện, vẫn tính bản quyền và vẫn thuộc phạm vi cảnh báo kết nối.
  4. Danh sách thông thường loại tài khoản ẩn và sắp xếp các tài khoản còn hiển thị theo thứ tự đã lưu.
  5. Khi cung cấp danh sách tài khoản cho SYNC hoặc tính cảnh báo, không loại tài khoản chỉ vì tài khoản đó đang ẩn.
* **Exception**:
  - Có dòng chưa có số thứ tự hoặc thao tác làm ẩn toàn bộ tài khoản: từ chối lưu.
  - Người dùng không xác nhận thao tác ẩn: không lưu thay đổi.

* **Source:** *mSMI - Tài liệu HDSD phần mềm quản lý rủi ro hóa đơn.docx*; Luật Quản lý thuế số 108/2025/QH15; Nghị định số 254/2026/NĐ-CP; Thông tư số 91/2026/TT-BTC; Quyết định số 1233/QĐ-CT ngày 27/08/2026.


* **Source:** *mSMI - Tài liệu HDSD phần mềm quản lý rủi ro hóa đơn.docx*.
### 2.6. TAXACC-BR-006: Ngắt kết nối tài khoản CQT
* **Statement**: Đăng xuất CQT là thao tác ngắt phiên kết nối của một tài khoản CQT, không phải đăng xuất người dùng khỏi mSMI và không xóa dữ liệu đã đồng bộ.
* **Condition**: Admin/Agent yêu cầu đăng xuất CQT đối với tài khoản thuộc phạm vi quản lý.
* **Action**:
  1. Hiển thị hộp thoại xác nhận, nêu rõ thao tác sẽ hủy phiên CQT, tắt tự đăng nhập và tắt cả 5 cờ đồng bộ của tài khoản.
  2. Chỉ thực hiện khi người dùng xác nhận.
  3. Hủy phiên/token CQT của tài khoản.
  4. Tắt cờ tự đăng nhập của tài khoản và toàn bộ 5 cờ luồng: bán ra, bán ra MTT, mua vào, mua vào MTT và TNCN.
  5. Giữ nguyên dữ liệu đã đồng bộ và cấu hình đồng bộ theo đối tượng do SYNC quản lý.
  6. Cập nhật trạng thái tài khoản và danh sách cảnh báo sau khi đăng xuất.
* **Exception**:
  - Người dùng hủy xác nhận: không thay đổi dữ liệu.
  - Không hủy được phiên CQT: thông báo lỗi, không thông báo đăng xuất thành công.
  - Job SYNC đang chạy khi phiên bị hủy: xử lý trạng thái chờ phiên theo quy tắc vòng đời job của SYNC; TAXACC không tự tạo hoặc điều phối job.

* **Source:** *mSMI - Tài liệu HDSD phần mềm quản lý rủi ro hóa đơn.docx*; Luật Quản lý thuế số 108/2025/QH15; Nghị định số 254/2026/NĐ-CP; Thông tư số 91/2026/TT-BTC; Quyết định số 1233/QĐ-CT ngày 27/08/2026.


* **Source:** *mSMI - Tài liệu HDSD phần mềm quản lý rủi ro hóa đơn.docx*.
### 2.7. TAXACC-BR-007: Chính sách tự đăng nhập và thử lại
* **Statement**: TAXACC chỉ tự động đăng nhập CQT khi chính sách tự đăng nhập toàn hệ thống được bật và yêu cầu đăng nhập đáp ứng điều kiện thử lại tương ứng với loại lỗi gần nhất.
* **Condition**: Áp dụng khi tạo/cập nhật tài khoản cần đăng nhập, khi người dùng yêu cầu đăng nhập lại và khi SYNC yêu cầu TAXACC cung cấp phiên nhưng tài khoản chưa có phiên hợp lệ.
* **Action**:
  1. Chỉ Admin được bật hoặc tắt chính sách tự đăng nhập toàn hệ thống.
  2. Khi chính sách tắt, TAXACC không tự gửi yêu cầu đăng nhập CQT; tài khoản không có phiên được xác định là Chưa kết nối.
  3. Khi chính sách bật, kiểm tra kết quả đăng nhập thất bại gần nhất và điều kiện thử lại của nhóm lỗi trước khi gửi yêu cầu mới.
  4. Tôn trọng thời điểm Retry-After được ghi nhận; không gửi yêu cầu đăng nhập khi vẫn còn thời gian chờ.
  5. Không tự động thử lại đối với lỗi sai username/mật khẩu hoặc tài khoản bị khóa. Trường hợp sai mật khẩu, chỉ cho phép thử lại sau khi thông tin mật khẩu được cập nhật.
  6. Áp dụng số lượt thử lại và thời gian chờ theo nhóm lỗi được quy định trong chính sách đăng nhập; xử lý CAPTCHA tự động phía server.
  7. Khi không thể tự đăng nhập, trả kết quả không có phiên để bên gọi xử lý theo trạng thái tương ứng; việc chờ phiên và tiếp tục job thuộc SYNC.
* **Exception**:
  - Chính sách tự đăng nhập tắt hoặc chưa hết Retry-After: không gửi yêu cầu đến CQT.
  - Sai username/mật khẩu hoặc tài khoản bị khóa: không tự động thử lại.
  - Lỗi CQT/CAPTCHA: chỉ thử lại trong giới hạn và thời gian chờ của nhóm lỗi tương ứng; không tự lặp vô hạn.

* **Source:** *mSMI - Tài liệu HDSD phần mềm quản lý rủi ro hóa đơn.docx*; Luật Quản lý thuế số 108/2025/QH15; Nghị định số 254/2026/NĐ-CP; Thông tư số 91/2026/TT-BTC; Quyết định số 1233/QĐ-CT ngày 27/08/2026.


* **Source:** *mSMI - Tài liệu HDSD phần mềm quản lý rủi ro hóa đơn.docx*.
### 2.8. TAXACC-BR-008: Quản lý và bảo vệ thông tin xác thực CQT
* **Statement**: Thông tin xác thực CQT phải được bảo vệ trong toàn bộ vòng đời lưu trữ và sử dụng; không được hiển thị lại cho người dùng, trả về qua API hoặc ghi vào nhật ký.
* **Condition**: Áp dụng khi tạo mới/cập nhật tài khoản, đăng nhập lại và khi TAXACC cung cấp dữ liệu tài khoản hoặc phiên cho module nội bộ.
* **Action**:
  1. Khi tạo mới hoặc cập nhật mật khẩu, mã hóa mật khẩu trước khi lưu theo thuật toán và cách quản lý khóa được quy định tại TAXACC-BR-002.
  2. Khi sửa tài khoản, không trả mật khẩu đã lưu về giao diện; trường mật khẩu chỉ được nhập khi người có quyền cần thay đổi mật khẩu.
  3. Khi đăng nhập CQT, chỉ giải mã và sử dụng mật khẩu trong xử lý nội bộ phía server; không trả mật khẩu hoặc thông tin xác thực thô cho SYNC hay module nghiệp vụ.
  4. Khi trả dữ liệu tài khoản qua API, chỉ cung cấp định danh, trạng thái, cấu hình luồng và phiên hợp lệ theo đúng phạm vi API; không bao gồm mật khẩu.
  5. Không ghi mật khẩu hoặc thông tin xác thực thô vào console, log ứng dụng, log lỗi hoặc nhật ký thao tác.
* **Exception**:
  - Không thể mã hóa hoặc lưu thông tin xác thực: từ chối hoàn tất thao tác lưu và thông báo lỗi.
  - Yêu cầu API đòi hỏi trả mật khẩu/thông tin xác thực thô: từ chối cung cấp dữ liệu đó.

* **Source:** *mSMI - Tài liệu HDSD phần mềm quản lý rủi ro hóa đơn.docx*; Luật Quản lý thuế số 108/2025/QH15; Nghị định số 254/2026/NĐ-CP; Thông tư số 91/2026/TT-BTC; Quyết định số 1233/QĐ-CT ngày 27/08/2026.


* **Source:** *mSMI - Tài liệu HDSD phần mềm quản lý rủi ro hóa đơn.docx*.
### 2.9. TAXACC-BR-009: Điều kiện thông báo thay đổi cấu hình luồng cho SYNC
* **Statement**: TAXACC có trách nhiệm thông báo SYNC khi thay đổi cấu hình tài khoản làm mở rộng phạm vi dữ liệu cần đồng bộ; TAXACC không tạo hoặc điều phối job đồng bộ.
* **Condition**: Áp dụng sau khi FR-002 lưu thành công một trong các thay đổi cấu hình luồng thuộc diện thông báo.
* **Action**:
  1. Phát sinh thông báo khi: (a) bật một luồng trước đó đang tắt; (b) lùi ngày bắt đầu của một luồng đang bật; hoặc (c) thêm mới tài khoản có ít nhất một luồng bật.
  2. Thông báo phải nhận diện được tài khoản và luồng liên quan, cờ bật/tắt cùng ngày bắt đầu cần thiết để SYNC xác định phạm vi thay đổi.
  3. Chỉ gửi thông báo sau khi cấu hình mới đã được lưu thành công.
  4. Với thay đổi không mở rộng phạm vi dữ liệu, ví dụ chỉ đổi mật khẩu hoặc chỉ thay đổi thông tin không ảnh hưởng luồng, không phát sinh yêu cầu đồng bộ bù.
  5. Việc tiếp nhận, kiểm tra trùng, xếp hàng và tạo job sau thông báo thuộc trách nhiệm SYNC.
* **Exception**:
  - Gửi thông báo sang SYNC thất bại: không hoàn tác cấu hình TAXACC đã lưu; ghi nhận lỗi và thực hiện gửi lại cho đến khi thông báo được tiếp nhận.
  - Lưu cấu hình thất bại: không gửi thông báo thay đổi sang SYNC.

* **Source:** *mSMI - Tài liệu HDSD phần mềm quản lý rủi ro hóa đơn.docx*; Luật Quản lý thuế số 108/2025/QH15; Nghị định số 254/2026/NĐ-CP; Thông tư số 91/2026/TT-BTC; Quyết định số 1233/QĐ-CT ngày 27/08/2026.


* **Source:** *mSMI - Tài liệu HDSD phần mềm quản lý rủi ro hóa đơn.docx*.
### 2.10. TAXACC-BR-010: Quản lý cấu hình ngày kê khai
* **Statement**: Cấu hình ngày kê khai được quản lý theo tài khoản thuế và gồm cờ tự động thêm ngày kê khai, tên cấu hình và bảng căn cứ ngày kê khai theo từng tổ hợp loại hóa đơn, trạng thái có mã/không mã và chiều mua vào/bán ra.
* **Condition**: Áp dụng khi người dùng có quyền xem danh sách, khai báo hoặc chỉnh sửa cấu hình ngày kê khai cho một hoặc nhiều tài khoản.
* **Action**:
  1. Danh sách cấu hình chỉ hiển thị tài khoản trong phạm vi quản lý của người dùng; tài khoản chưa khai báo hiển thị tên cấu hình trống.
  2. Cho phép chọn một hoặc nhiều tài khoản để khai báo/chỉnh sửa. Khi chọn nhiều tài khoản, một lần lưu áp dụng cùng tên cấu hình, cờ tự động thêm và bảng căn cứ cho tất cả tài khoản được chọn.
  3. Bảng căn cứ có một dòng cho mỗi tổ hợp loại hóa đơn, có mã/không mã và chiều mua vào/bán ra; trường “Ngày kê khai theo” nhận một trong các giá trị: Ngày lập, Ngày cấp mã hoặc Ngày ký.
  4. Giá trị mặc định theo tài liệu chức năng: có mã–mua vào: Ngày lập; có mã–bán ra: Ngày cấp mã; không mã–mua vào: Ngày ký; không mã–bán ra: Ngày lập.
  5. Tên cấu hình là bắt buộc và không được trùng. Khi lưu nhiều tài khoản, yêu cầu xác nhận ghi đè cấu hình cũ trước khi áp dụng.
  6. Bỏ chọn “Tự động thêm ngày kê khai” vẫn cho phép lưu cấu hình; từ thời điểm lưu, hóa đơn đồng bộ về không được tự động gán ngày kê khai.
  7. Khôi phục mặc định chỉ thay đổi dữ liệu trên form; chỉ có hiệu lực khi người dùng nhấn Lưu.
  8. Lưu cấu hình ngày kê khai không thay đổi cờ/ngày bắt đầu của 5 luồng đồng bộ và không phát sinh thông báo SYNC hoặc job đồng bộ.
* **Exception**:
  - Không có tài khoản được chọn, không có quyền, tên cấu hình trống/trùng hoặc dữ liệu cấu hình không hợp lệ: từ chối lưu và thông báo lý do.
  - Người dùng hủy xác nhận ghi đè hoặc đóng form trước khi lưu: không thay đổi cấu hình đã lưu.
  - Lưu cho nhiều tài khoản không thành công: không để xảy ra trạng thái chỉ một phần tài khoản được cập nhật.

* **Source:** *mSMI - Tài liệu HDSD phần mềm quản lý rủi ro hóa đơn.docx*; Luật Quản lý thuế số 108/2025/QH15; Nghị định số 254/2026/NĐ-CP; Thông tư số 91/2026/TT-BTC; Quyết định số 1233/QĐ-CT ngày 27/08/2026.


* **Source:** *mSMI - Tài liệu HDSD phần mềm quản lý rủi ro hóa đơn.docx*; Nghị định số 254/2026/NĐ-CP; Thông tư số 91/2026/TT-BTC.
### 2.11. TAXACC-BR-011: Xác định ngày kê khai tự động cho hóa đơn
* **Statement**: Hệ thống chỉ tự động gán ngày kê khai cho hóa đơn đồng bộ về sau thời điểm lưu cấu hình khi cấu hình tương ứng bật “Tự động thêm ngày kê khai”; căn cứ ngày được xác định theo đúng tổ hợp loại hóa đơn, có mã/không mã và chiều mua vào/bán ra.
* **Condition**: Áp dụng khi hóa đơn mới được đồng bộ về và xử lý theo cấu hình ngày kê khai đang có hiệu lực của tài khoản thuế.
* **Action**:
  1. Kiểm tra cờ “Tự động thêm ngày kê khai” của cấu hình đang áp dụng cho tài khoản.
  2. Nếu cờ tắt, không tự động gán ngày kê khai cho hóa đơn.
  3. Nếu cờ bật, xác định dòng cấu hình theo loại hóa đơn, trạng thái có mã/không mã và chiều mua vào/bán ra.
  4. Lấy giá trị ngày theo căn cứ đã cấu hình: Ngày lập, Ngày cấp mã hoặc Ngày ký; áp dụng cho hóa đơn mới được đồng bộ về sau thời điểm lưu cấu hình.
  5. Không thay đổi ngày kê khai của hóa đơn đã tồn tại khi đồng bộ lại; thay đổi cấu hình chỉ có hiệu lực đối với hóa đơn đồng bộ về sau.
* **Exception**:
  - Không tìm thấy dòng cấu hình tương ứng hoặc không có giá trị ngày nguồn theo căn cứ đã chọn: không tự suy diễn ngày kê khai; xử lý theo trạng thái dữ liệu của hóa đơn.
  - Cấu hình tắt tự động thêm: để trống ngày kê khai tự động, không ảnh hưởng việc đồng bộ hóa đơn.


---

* **Source:** *mSMI - Tài liệu HDSD phần mềm quản lý rủi ro hóa đơn.docx*; Luật Quản lý thuế số 108/2025/QH15; Nghị định số 254/2026/NĐ-CP; Thông tư số 91/2026/TT-BTC; Quyết định số 1233/QĐ-CT ngày 27/08/2026.


* **Source:** *mSMI - Tài liệu HDSD phần mềm quản lý rủi ro hóa đơn.docx*; Nghị định số 254/2026/NĐ-CP; Thông tư số 91/2026/TT-BTC.