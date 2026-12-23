# DOC-06 — Đặc tả Yêu cầu Chức năng Phân hệ TBSS

| Phiên bản | Ngày | Tác giả | Trạng thái |
|---|---|---|---|
| 2.1 | 2026-12-23 | BA | Draft |

> **Phân hệ:** `TBSS` — Quản lý Thông báo Hóa đơn Sai sót (Mẫu 04/SS-HĐĐT)

## Căn cứ

- mSMI - Tài liệu HDSD phần mềm quản lý rủi ro hóa đơn.docx (Mục 6.16 – Thông báo 04SS).
- Nghị định số 254/2026/NĐ-CP về hóa đơn điện tử và chứng từ điện tử.
- Thông tư số 91/2026/TT-BTC: hướng dẫn nghiệp vụ và Mẫu 04/SS-HĐĐT tại Phụ lục III.
- Quyết định số 1233/QĐ-CT ngày 27/08/2026: căn cứ kỹ thuật về thành phần dữ liệu nghiệp vụ và phương thức truyền nhận với cơ quan thuế, bao gồm các phiên bản thông điệp được áp dụng.
- Quyết định số 1450/QĐ-TCT và các văn bản sửa đổi, bổ sung liên quan: căn cứ đối chiếu cấu trúc dữ liệu phiên bản 2.0.0.

---

## 1. Danh sách yêu cầu chức năng

| Mã FR | Tên chức năng | Mô tả | Ưu tiên | Truy xuất UC / BR |
|---|---|---|:---:|---|
| **TBSS-FR-001** | Tra cứu danh sách 04/SS theo từng hóa đơn | Tra cứu theo tài khoản thuế, chiều Mua vào/Bán ra, nhóm phiên bản và điều kiện lọc; mỗi dòng kết quả tương ứng một hóa đơn trong `dshdon`. | Must | TBSS-UC-001; TBSS-BR-001, TBSS-BR-003, TBSS-BR-004, TBSS-BR-007, TBSS-BR-009, TBSS-BR-010 |
| **TBSS-FR-002** | Xem bản thể hiện thông báo 04/SS | Hiển thị bản thể hiện theo phiên bản XML; cho phép mở hóa đơn gốc tại INVOIC từ số hóa đơn trong bảng chi tiết. | Must | TBSS-UC-002; TBSS-BR-008, TBSS-BR-009, TBSS-BR-011, TBSS-BR-012 |
| **TBSS-FR-003** | Tải bản in/XML thông báo 04/SS | Tải bản in được kết xuất theo phiên bản XML hoặc XML gốc do SYNC lưu. | Should | TBSS-UC-003; TBSS-BR-011, TBSS-BR-012 |
| **TBSS-FR-004** | Khởi tạo đồng bộ thủ công thông báo 04/SS | Tiếp nhận tài khoản và khoảng thời gian do người dùng chọn, gửi yêu cầu đồng bộ sang SYNC. | Must | TBSS-UC-004 |
| **TBSS-FR-005** | Phân loại và liên kết thông báo 04/SS mới | Tiếp nhận thông báo từ SYNC, phân loại chiều và liên kết các hóa đơn đã tồn tại khi tìm thấy theo bộ khóa. | Must | TBSS-UC-005; TBSS-BR-001, TBSS-BR-002, TBSS-BR-003, TBSS-BR-005, TBSS-BR-007 |
| **TBSS-FR-006** | Liên kết thông báo 04/SS với hóa đơn mới | Khi hóa đơn mới được đồng bộ về, tìm thông báo đã tồn tại và ghi nhận/bổ sung liên kết phù hợp. | Must | TBSS-UC-005; TBSS-BR-002, TBSS-BR-003, TBSS-BR-006, TBSS-BR-007 |

---

## 2. Đặc tả chi tiết yêu cầu chức năng

### 2.1. TBSS-FR-001 — Tra cứu danh sách 04/SS theo từng hóa đơn

**Mục tiêu:** Cho phép người dùng tra cứu thông báo 04/SS theo tài khoản thuế, chiều, phiên bản và điều kiện lọc; kết quả được tổ chức theo từng hóa đơn kê khai.

**Đầu vào:**
- Tài khoản thuế.
- Chiều hóa đơn: Mua vào/Bán ra.
- Nhóm phiên bản XML.
- Khoảng ngày thông báo và các điều kiện lọc trên màn hình.
- Thao tác tìm kiếm của người dùng.

**Xử lý:**
1. Kiểm tra quyền truy cập và nạp danh sách tài khoản thuế mà người dùng được phép sử dụng. Nếu chưa có tài khoản thuế, hướng dẫn người dùng khai báo tại TAXACC.
2. Hiển thị hai nhóm tra cứu theo phiên bản:
   - **04/SS mới – Từ ngày 01/06/2025:** chỉ bao gồm PBan 2.1.0 và 2.1.1; mặc định chọn nhóm này.
   - **04/SS cũ – Trước ngày 01/06/2025:** bao gồm PBan 2.0.0.
3. Mặc định chọn chiều Bán ra; cho phép người dùng chuyển sang chiều Mua vào.
4. Căn cứ nhóm phiên bản đang chọn để hiển thị bộ lọc và cột dữ liệu tương ứng:
   - Các trường chung gồm tài khoản thuế, loại hóa đơn, ngày thông báo, kết quả, ký hiệu, số hóa đơn, ngày hóa đơn, lý do, MST và tên người bán/mua.
   - Với PBan 2.0.0, hiển thị trường Tính chất theo TCTBao/TChat.
   - Với PBan 2.1.0/2.1.1, hiển thị trường Loại thông báo theo XML `Loai`, gồm Thông báo/Giải trình.
5. Khi người dùng thực hiện tìm kiếm, kiểm tra tính hợp lệ của khoảng ngày. Nếu Từ ngày lớn hơn Đến ngày, thông báo lỗi và dừng truy vấn.
6. Truy vấn dữ liệu hóa đơn được kê khai trong `dshdon`, giới hạn theo tài khoản thuế, chiều, nhóm phiên bản và các điều kiện lọc đã nhập.
7. Tổ chức kết quả theo từng hóa đơn: mỗi hóa đơn phù hợp tương ứng một dòng; nếu một thông báo kê khai nhiều hóa đơn thì hiển thị thành nhiều dòng, đồng thời thể hiện thông tin cấp thông báo trên các dòng liên quan.
8. Trả kết quả theo cơ chế phân trang. Nếu không có bản ghi phù hợp, hiển thị “Không có dữ liệu”. Nếu truy vấn phát sinh lỗi, thông báo lỗi và giữ nguyên điều kiện lọc để người dùng có thể thực hiện lại.

**Đầu ra:** Danh sách 04/SS theo từng hóa đơn, đúng điều kiện lọc và có phân trang; hoặc thông báo trạng thái/lỗi tương ứng.

### 2.2. TBSS-FR-002 — Xem bản thể hiện thông báo 04/SS

**Mục tiêu:** Cho phép người dùng xem bản thể hiện thông báo 04/SS theo đúng phiên bản XML và mở hóa đơn gốc liên quan tại INVOIC.

**Đầu vào:**
- Thông báo 04/SS được chọn từ danh sách.
- Dữ liệu XML và PBan do SYNC lưu trữ, cung cấp.

**Xử lý:**
1. Kiểm tra thông báo được chọn thuộc tài khoản thuế mà người dùng có quyền truy cập.
2. Lấy dữ liệu thông báo và xác định PBan từ XML nguồn.
3. Chọn mẫu/bộ quy tắc thể hiện tương ứng với PBan và kết xuất nội dung thông báo để hiển thị. Không tự diễn giải XML của phiên bản này bằng cấu trúc thể hiện của phiên bản khác.
4. Hiển thị bản thể hiện trong cửa sổ xem; dữ liệu chi tiết hóa đơn kê khai được trình bày trong bảng chi tiết.
5. Hiển thị số hóa đơn trong bảng chi tiết dưới dạng liên kết điều hướng. Khi người dùng nhấn vào số hóa đơn, mở màn hình chi tiết hóa đơn gốc tương ứng tại INVOIC.
6. Khi người dùng đóng màn hình chi tiết hóa đơn, quay lại cửa sổ xem thông báo; khi đóng cửa sổ xem, quay lại danh sách.
7. Nếu không lấy được dữ liệu hoặc không kết xuất được bản thể hiện, thông báo “Không thể tải bản in thông báo”. Cửa sổ xem chỉ phục vụ xem, không cung cấp thao tác in trực tiếp hoặc tải tệp; chức năng tải thuộc FR-003.

**Đầu ra:** Bản thể hiện thông báo theo PBan và liên kết điều hướng đến hóa đơn gốc tương ứng tại INVOIC.

### 2.3. TBSS-FR-003 — Tải bản in/XML thông báo 04/SS

**Mục tiêu:** Cho phép người dùng tải bản in hoặc XML gốc của thông báo 04/SS đã chọn.

**Đầu vào:**
- Thông báo 04/SS được chọn.
- Loại tệp cần tải: bản in hoặc XML.
- XML gốc và PBan do SYNC lưu trữ, cung cấp.

**Xử lý:**
1. Kiểm tra quyền truy cập của người dùng đối với thông báo được chọn.
2. Lấy thông tin thông báo và xác định PBan từ XML nguồn.
3. Căn cứ lựa chọn của người dùng:
   - Nếu chọn **[Tải bản in]**, kết xuất bản in theo đúng cấu trúc và cách thể hiện của PBan tương ứng.
   - Nếu chọn **[Tải XML]**, cung cấp nguyên XML gốc do SYNC lưu; không chỉnh sửa hoặc tái tạo nội dung XML.
4. Kiểm tra kết quả tạo/lấy tệp trước khi trả về cho trình duyệt.
5. Nếu không tìm thấy XML gốc hoặc PBan không hợp lệ, thông báo không thể tải dữ liệu. Nếu kết xuất hoặc tải tệp thất bại, thông báo lỗi và cho phép người dùng thao tác lại.

**Đầu ra:** Tệp bản in được kết xuất theo PBan hoặc XML gốc của thông báo được tải về thiết bị người dùng.

### 2.4. TBSS-FR-004 — Khởi tạo đồng bộ thủ công thông báo 04/SS

**Mục tiêu:** Cho phép người dùng khởi tạo yêu cầu đồng bộ thông báo 04/SS tại TBSS và chuyển yêu cầu sang SYNC thực hiện kết nối CQT.

**Đầu vào:**
- Tài khoản thuế được chọn.
- Ngày bắt đầu và ngày kết thúc.
- Thao tác **[Đồng bộ 04/SS]** của người dùng.

**Xử lý:**
1. Hiển thị chức năng đồng bộ thủ công tại màn hình danh sách TBSS.
2. Tiếp nhận tài khoản thuế và khoảng thời gian do người dùng chọn.
3. Kiểm tra các trường bắt buộc. Nếu thiếu tài khoản hoặc khoảng thời gian, yêu cầu người dùng bổ sung và không gửi yêu cầu.
4. Kiểm tra khoảng thời gian; nếu Từ ngày lớn hơn Đến ngày, thông báo lỗi và không gửi yêu cầu.
5. Đối chiếu điều kiện tài khoản theo thông tin tài khoản thuế được lưu tại TAXACC. Nếu tài khoản chưa đủ điều kiện kết nối, thông báo lỗi và dừng xử lý.
6. Khi dữ liệu hợp lệ, gửi yêu cầu đồng bộ gồm tài khoản thuế và khoảng thời gian sang SYNC.
7. Tiếp nhận phản hồi từ SYNC và hiển thị trạng thái/kết quả tương ứng. Nếu SYNC cung cấp số lượng thông báo mới, hiển thị số lượng này.
8. Nếu SYNC phản hồi không có thông báo mới, hiển thị kết quả không có dữ liệu mới. Nếu SYNC/CQT phát sinh lỗi hoặc timeout, hiển thị trạng thái/lỗi do SYNC phản hồi.
9. Không thực hiện kết nối API CQT, quản lý phiên/token hoặc retry kết nối tại TBSS. Các công việc này, cùng việc tiếp nhận dữ liệu, lưu XML/PBan và xử lý trùng thông báo, thuộc SYNC.

**Đầu ra:** Yêu cầu đồng bộ được gửi sang SYNC và trạng thái/kết quả phản hồi được hiển thị cho người dùng.

### 2.5. TBSS-FR-005 — Phân loại và liên kết thông báo 04/SS mới

**Mục tiêu:** Tiếp nhận thông báo 04/SS từ SYNC, xác định chiều thông báo và ghi nhận liên kết với các hóa đơn đã tồn tại khi đủ điều kiện.

**Đầu vào:**
- Sự kiện/thông báo 04/SS do SYNC chuyển sang.
- MST tài khoản thuế và MST gửi/lập 04/SS.
- Danh sách hóa đơn hiện có tại INVOIC, bao gồm dữ liệu cần thiết để đối chiếu.
- Dữ liệu các dòng hóa đơn trong `dshdon` của thông báo.

**Xử lý:**
1. Tiếp nhận thông báo 04/SS và dữ liệu liên quan do SYNC chuyển sang. Việc chống trùng thông báo, lưu XML gốc và PBan thuộc SYNC.
2. Kiểm tra dữ liệu định danh cần thiết để phân loại, bao gồm MST tài khoản thuế và MST gửi/lập 04/SS. Nếu thiếu dữ liệu hoặc không đủ căn cứ, bảo toàn thông báo ở trạng thái chưa xác định chiều và không thực hiện liên kết theo chiều.
3. Thực hiện phân loại chiều theo các quy tắc tại DOC-04:
   - Xác định Bán ra khi điều kiện MST tương ứng quy định tại BR được thỏa mãn.
   - Chỉ xác định Mua vào khi có hóa đơn mua vào khớp theo điều kiện tại BR.
   - Nếu chưa đủ căn cứ xác định chiều, giữ thông báo ở trạng thái Chưa xác định chiều; không tự gán chiều mặc định.
4. Với thông báo đã xác định chiều, duyệt từng dòng hóa đơn trong `dshdon` để tìm hóa đơn tương ứng đã tồn tại tại INVOIC theo bộ khóa và điều kiện liên kết quy định tại DOC-04.
5. Với từng dòng tìm được hóa đơn phù hợp, ghi nhận quan hệ liên kết giữa thông báo và hóa đơn. Không tạo quan hệ đã tồn tại; một dòng không khớp không làm dừng việc xử lý các dòng còn lại.
6. Với dòng chưa tìm thấy hóa đơn tương ứng, giữ nguyên dữ liệu dòng hóa đơn và trạng thái chưa liên kết để có thể được đối chiếu khi hóa đơn tương ứng được đồng bộ về sau.
7. Nếu dữ liệu thông báo hoặc hóa đơn thiếu trường khóa/không đọc được, không phân loại hoặc liên kết đối với dữ liệu không đủ căn cứ; ghi nhận lỗi xử lý và tiếp tục xử lý các dữ liệu độc lập khác.
8. Bảo toàn thông báo chưa xác định chiều và các dòng chưa liên kết. Việc hiển thị thông báo theo chiều và cung cấp dữ liệu liên kết để INVOIC truy xuất tuân theo các quy tắc tại DOC-04.

**Đầu ra:** Thông báo được cập nhật kết quả phân loại; các quan hệ liên kết tìm được được ghi nhận; dữ liệu chưa đủ điều kiện vẫn được bảo toàn để xử lý tiếp.

### 2.6. TBSS-FR-006 — Liên kết thông báo 04/SS với hóa đơn mới

**Mục tiêu:** Khi INVOIC đồng bộ và lưu hóa đơn mới thành công, tìm các thông báo 04/SS đã tiếp nhận có chứa hóa đơn đó và bổ sung quan hệ liên kết phù hợp.

**Đầu vào:**
- Sự kiện hóa đơn mới được đồng bộ và lưu thành công từ INVOIC.
- Dữ liệu hóa đơn mới, bao gồm các trường thuộc bộ khóa liên kết.
- Các thông báo 04/SS đã được TBSS tiếp nhận và dữ liệu các dòng hóa đơn trong `dshdon`.

**Xử lý:**
1. Tiếp nhận sự kiện hóa đơn mới từ INVOIC sau khi hóa đơn đã được lưu thành công.
2. Kiểm tra dữ liệu hóa đơn mới có đủ các trường cần thiết để đối chiếu. Nếu thiếu trường khóa hoặc dữ liệu không đọc được, không thực hiện tìm kiếm/liên kết và ghi nhận lỗi xử lý.
3. Sử dụng bộ khóa liên kết quy định tại DOC-04 để tìm các thông báo 04/SS đã tồn tại có dòng hóa đơn tương ứng. Phạm vi tìm kiếm bao gồm cả thông báo đã có liên kết với hóa đơn khác, không chỉ các thông báo chưa có liên kết.
4. Với từng thông báo tìm được, kiểm tra trạng thái phân loại:
   - Nếu thông báo đã được phân loại, giữ nguyên chiều đã xác định; không phân loại lại.
   - Nếu thông báo chưa được phân loại, kiểm tra dữ liệu hiện có và thực hiện phân loại theo các quy tắc tại DOC-04 khi đã đủ căn cứ. Không mặc định thông báo chưa phân loại là Mua vào.
5. Kiểm tra điều kiện liên kết theo DOC-04. Chỉ ghi nhận quan hệ khi thông báo đã xác định chiều phù hợp và dữ liệu hóa đơn đáp ứng điều kiện liên kết.
6. Trước khi ghi nhận, kiểm tra quan hệ giữa thông báo và hóa đơn đã tồn tại hay chưa. Nếu đã tồn tại thì không tạo thêm; nếu chưa tồn tại thì bổ sung quan hệ liên kết.
7. Một hóa đơn mới có thể khớp với nhiều thông báo; xử lý tất cả thông báo phù hợp. Lỗi hoặc dữ liệu không đủ điều kiện của một thông báo không làm mất hoặc ngăn xử lý các thông báo độc lập khác.
8. Nếu không tìm thấy thông báo phù hợp, không phát sinh liên kết. Nếu thông báo chưa đủ điều kiện phân loại/liên kết, giữ nguyên dữ liệu và trạng thái hiện tại để có thể xử lý khi có thêm dữ liệu.

**Đầu ra:** Các quan hệ liên kết phù hợp giữa hóa đơn mới và thông báo 04/SS được ghi nhận, không tạo quan hệ trùng; dữ liệu chưa đủ điều kiện được bảo toàn.
