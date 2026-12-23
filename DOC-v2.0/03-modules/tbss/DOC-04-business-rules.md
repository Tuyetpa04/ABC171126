# DOC-04 — Quy tắc Nghiệp vụ Phân hệ Quản lý Thông báo Sai sót (TBSS)

| Phiên bản | Ngày | Tác giả | Trạng thái |
|-----------|------|---------|------------|
| 2.1 | 2026-12-23 | BA | Revised |

> **Phân hệ:** `TBSS` — Quản lý Thông báo Hóa đơn Sai sót (Mẫu 04/SS-HĐĐT)  
> **Phạm vi:** Quản lý, phân loại, tra cứu, hiển thị và truy xuất mối liên kết giữa thông báo 04/SS với hóa đơn liên quan. SYNC chịu trách nhiệm kết nối CQT, tiếp nhận và lưu dữ liệu đồng bộ; TBSS xử lý nghiệp vụ phân loại, liên kết và khai thác dữ liệu thông báo đã được cung cấp.

---

## 1. Danh mục Quy tắc Nghiệp vụ

| ID | Tên Quy tắc | Mô tả Rule | Loại Rule | Mức ưu tiên | Trace (UC / FR) |
|:---:|---|---|:---:|:---:|:---:|
| **TBSS-BR-001** | Phân loại Chiều Thông báo 04/SS | Phân loại thông báo thành Mua vào hoặc Bán ra theo chiều nghiệp vụ của hóa đơn được thông báo, phục vụ tra cứu và hiển thị. | Classification | Must | TBSS-UC-001<br>TBSS-FR-001 |
| **TBSS-BR-002** | Xác định Thông báo Mua vào | Chỉ phân loại thông báo thuộc chiều Mua vào khi MST tài khoản khác MST gửi/lập thông báo và tồn tại ít nhất một hóa đơn mua vào khớp bộ khóa định danh. | Classification | Must | TBSS-UC-005<br>TBSS-FR-005 |
| **TBSS-BR-003** | Bảo toàn Thông báo chưa xác định chiều | Bảo toàn thông báo khi chưa đủ căn cứ phân loại; không tự gán chiều và không đưa vào danh sách Mua vào/Bán ra. | Data Integrity | Must | TBSS-UC-001, UC-005<br>TBSS-FR-001, FR-005 |
| **TBSS-BR-004** | Giới hạn hiển thị theo Chiều thông báo | Chỉ hiển thị trong danh sách Mua vào/Bán ra các thông báo đã được phân loại theo chiều tương ứng; thông báo đã phân loại vẫn được hiển thị dù chưa liên kết được hóa đơn. | Presentation | Must | TBSS-UC-001<br>TBSS-FR-001 |
| **TBSS-BR-005** | Liên kết hóa đơn khi tiếp nhận Thông báo 04/SS | Đối chiếu độc lập từng dòng hóa đơn trong thông báo với hóa đơn đã có trong hệ thống theo bộ khóa 4 thành phần và ghi nhận quan hệ khi tìm thấy kết quả phù hợp. | Integrity | Must | TBSS-UC-005<br>TBSS-FR-005 |
| **TBSS-BR-006** | Bổ sung liên kết khi Hóa đơn mới được đồng bộ | Khi hóa đơn mới được đồng bộ, tìm các dòng thông báo 04/SS đã tồn tại theo bộ khóa; phân loại nếu cần và bổ sung quan hệ liên kết còn thiếu, không tạo liên kết trùng. | Integrity | Must | TBSS-UC-005<br>TBSS-FR-006 |
| **TBSS-BR-007** | Quản lý quan hệ liên kết Thông báo – Hóa đơn | Quản lý liên kết ở cấp dòng hóa đơn trong thông báo; một thông báo có thể liên kết nhiều hóa đơn và một hóa đơn có thể liên kết nhiều thông báo. Cung cấp dữ liệu liên quan để INVOIC truy xuất. | Integrity | Must | TBSS-UC-001, UC-005<br>TBSS-FR-001, FR-005, FR-006 |
| **TBSS-BR-008** | Diễn giải dữ liệu theo Phiên bản thông điệp | Nhận diện phiên bản theo PBan và diễn giải các trường tính chất/loại thông báo theo đúng cấu trúc của từng phiên bản 2.0.0, 2.1.0 và 2.1.1. | Data Interpretation | Must | TBSS-UC-002<br>TBSS-FR-002 |
| **TBSS-BR-009** | Hiển thị Trạng thái phản hồi CQT | Hiển thị trạng thái phản hồi CQT theo dữ liệu trạng thái SYNC cung cấp và quy tắc ánh xạ trạng thái đã được xác nhận của hệ thống. | Presentation | Must | TBSS-UC-001, UC-002<br>TBSS-FR-001, FR-002 |
| **TBSS-BR-010** | Tổ chức Danh sách 04/SS theo từng Hóa đơn | Mỗi dòng danh sách tương ứng một hóa đơn trong dshdon; thông tin cấp thông báo được lặp lại trên các dòng tương ứng để phục vụ tra cứu. | Presentation | Must | TBSS-UC-001<br>TBSS-FR-001 |
| **TBSS-BR-011** | Bảo toàn và kết xuất Bản thể hiện theo Phiên bản | Bảo toàn XML gốc cùng PBan và kết xuất bản thể hiện theo đúng phiên bản thông điệp; thông báo đã lưu tiếp tục xem/in được sau thời điểm chuyển đổi phiên bản. | Presentation / Data Integrity | Must | TBSS-UC-002, UC-003<br>TBSS-FR-002, FR-003 |
| **TBSS-BR-012** | Điều hướng từ Thông báo đến Hóa đơn gốc | Cho phép mở hóa đơn gốc tại INVOIC từ số hóa đơn trong bảng chi tiết thông báo; thao tác in/tải bản in hoặc XML được thực hiện bằng chức năng tải riêng. | Navigation | Must | TBSS-UC-002, UC-003<br>TBSS-FR-002, FR-003 |

---

## 2. Chi tiết Quy tắc Nghiệp vụ

### 2.1. TBSS-BR-001: Phân loại Chiều Thông báo 04/SS

Thông báo 04/SS được phân loại theo chiều nghiệp vụ của hóa đơn được đề cập:

- **Thông báo 04/SS Mua vào:** Thông báo liên quan đến hóa đơn đầu vào của doanh nghiệp; bên bán lập thông báo và gửi Cơ quan Thuế về hóa đơn đã lập cho doanh nghiệp.
- **Thông báo 04/SS Bán ra:** Thông báo liên quan đến hóa đơn đầu ra do chính doanh nghiệp lập và gửi Cơ quan Thuế.

Việc phân loại này phục vụ tổ chức danh sách, tra cứu và hiển thị thông báo. Phân loại không làm thay đổi nội dung thông báo hoặc trạng thái xử lý do Cơ quan Thuế trả về.

### 2.2. TBSS-BR-002: Xác định Thông báo Mua vào

Áp dụng khi MST tài khoản đang xử lý khác MST gửi/lập thông báo 04/SS:

1. TBSS đối chiếu các dòng hóa đơn được kê khai trong `dshdon` với dữ liệu hóa đơn trong hệ thống theo bộ khóa gồm:
   - MST người bán (`nbmst`);
   - Mẫu số hóa đơn (`khmshdon`);
   - Ký hiệu hóa đơn (`khhdon`);
   - Số hóa đơn (`shdon`).
2. Hóa đơn dùng làm căn cứ xác định chiều Mua vào phải có trường `type` bằng `purchase` hoặc `purchase_sco`.
3. Chỉ cần tìm thấy ít nhất một hóa đơn mua vào khớp bộ khóa thì thông báo được phân loại thuộc chiều **Mua vào**.
4. Việc xác định chiều Mua vào không đồng nghĩa mọi dòng trong `dshdon` đều đã liên kết; trạng thái liên kết được xác định riêng cho từng dòng theo TBSS-BR-005.

### 2.3. TBSS-BR-003: Bảo toàn Thông báo chưa xác định chiều

Khi MST tài khoản khác MST gửi/lập thông báo nhưng không tìm thấy hóa đơn mua vào phù hợp theo TBSS-BR-002:

1. Không gán thông báo vào chiều Mua vào hoặc Bán ra.
2. Giữ nguyên dữ liệu thông báo đã được SYNC tiếp nhận; không xóa hoặc bỏ qua thông báo chỉ vì chưa xác định được chiều.
3. Không tự tạo quan hệ liên kết cho các dòng hóa đơn chưa tìm thấy hóa đơn tương ứng.
4. Thông báo chưa xác định được chiều không xuất hiện trong danh sách Mua vào hoặc Bán ra.
5. Khi hóa đơn tương ứng được đồng bộ về sau, TBSS thực hiện tìm kiếm, xác định chiều nếu đủ điều kiện và bổ sung liên kết theo TBSS-BR-006.

### 2.4. TBSS-BR-004: Giới hạn hiển thị theo Chiều thông báo

1. Danh sách **Mua vào** chỉ hiển thị thông báo đã được phân loại thuộc chiều Mua vào.
2. Danh sách **Bán ra** chỉ hiển thị thông báo đã được phân loại thuộc chiều Bán ra.
3. Thông báo chưa xác định được chiều được bảo toàn trong dữ liệu nhưng không tự động xuất hiện trong hai danh sách trên.
4. Thông báo đã được phân loại vẫn hiển thị trong danh sách theo chiều tương ứng, kể cả khi một hoặc nhiều dòng hóa đơn trong `dshdon` chưa tìm thấy hóa đơn để liên kết.
5. Việc chưa liên kết được hóa đơn không phải điều kiện loại bỏ một thông báo đã phân loại khỏi danh sách.

### 2.5. TBSS-BR-005: Liên kết hóa đơn khi tiếp nhận Thông báo 04/SS

**Bộ khóa liên kết**

Một dòng hóa đơn trong thông báo 04/SS được đối chiếu với hóa đơn trong hệ thống theo tổ hợp 4 thành phần:

- **MST người bán** (`nbmst`);
- **Mẫu số hóa đơn** (`khmshdon`);
- **Ký hiệu hóa đơn** (`khhdon`);
- **Số hóa đơn** (`shdon`).

**Nguyên tắc xử lý**

1. Khi TBSS tiếp nhận một thông báo 04/SS từ SYNC, hệ thống xử lý từng dòng trong danh sách `dshdon` độc lập.
2. Với mỗi dòng, hệ thống sử dụng đầy đủ 4 thành phần của bộ khóa để tìm hóa đơn tương ứng đã tồn tại trong dữ liệu hóa đơn.
3. Khi tìm thấy hóa đơn khớp khóa, TBSS ghi nhận quan hệ liên kết giữa dòng hóa đơn trong thông báo và hóa đơn tương ứng.
4. Khi không tìm thấy hóa đơn, dòng đó được giữ lại trong dữ liệu thông báo nhưng chưa có quan hệ liên kết. Việc không tìm thấy ở thời điểm tiếp nhận không làm mất thông báo hoặc các liên kết đã xác lập cho những dòng khác.
5. Không tạo nhiều quan hệ trùng lặp cho cùng một cặp dòng thông báo – hóa đơn.

### 2.6. TBSS-BR-006: Bổ sung liên kết khi Hóa đơn mới được đồng bộ

Khi một hóa đơn mới được đồng bộ về hệ thống:

1. TBSS sử dụng bộ khóa 4 thành phần của hóa đơn mới để tìm các dòng hóa đơn trong những thông báo 04/SS đã tồn tại.
2. Phạm vi tìm kiếm bao gồm cả thông báo đã có liên kết với hóa đơn khác và thông báo/dòng hóa đơn hiện chưa có liên kết.
3. Khi tìm thấy dòng thông báo khớp bộ khóa, TBSS kiểm tra chiều thông báo. Nếu thông báo chưa được phân loại thì thực hiện phân loại theo các quy tắc tương ứng, trong đó việc xác định Mua vào phải đáp ứng TBSS-BR-002.
4. Khi đủ điều kiện, TBSS bổ sung quan hệ liên kết giữa dòng thông báo và hóa đơn mới.
5. Trước khi ghi nhận, hệ thống kiểm tra quan hệ đã tồn tại để không tạo liên kết trùng.
6. Việc bổ sung liên kết không làm thay đổi nội dung thông báo nguồn, trạng thái nghiệp vụ của hóa đơn hoặc kết quả đánh giá rủi ro.

### 2.7. TBSS-BR-007: Quản lý quan hệ liên kết Thông báo – Hóa đơn

1. Quan hệ liên kết được quản lý ở cấp từng dòng hóa đơn trong `dshdon`, không chỉ ở cấp thông báo tổng thể.
2. Một thông báo 04/SS có thể có nhiều dòng hóa đơn; từng dòng được đối chiếu và liên kết độc lập.
3. Một hóa đơn có thể được đề cập trong nhiều thông báo 04/SS; hệ thống phải bảo toàn các quan hệ liên kết tương ứng, không giới hạn một hóa đơn chỉ được liên kết với một thông báo.
4. TBSS quản lý dữ liệu liên kết để INVOIC có thể truy xuất các thông báo liên quan đến hóa đơn gốc.
5. Dữ liệu cung cấp cho INVOIC bao gồm:
   - Cờ `hasTbss`: `true` khi hóa đơn có ít nhất một thông báo 04/SS được liên kết;
   - Danh sách `tbssInfo`: thông tin các thông báo liên quan, gồm định danh thông báo và các trường nghiệp vụ tương ứng như `tchat`, `lydo`, `ngaytb` khi có trong dữ liệu nguồn.
6. Trường `tchat` chỉ có ý nghĩa theo dữ liệu nguồn phiên bản 2.0.0; không tự suy diễn hoặc tạo giá trị `tchat` cho các phiên bản không có trường này.

### 2.8. TBSS-BR-008: Diễn giải dữ liệu theo Phiên bản thông điệp

**Nhận diện và phân nhóm phiên bản**

1. TBSS hỗ trợ các phiên bản thông điệp 04/SS: `2.0.0`, `2.1.0` và `2.1.1`.
2. Phiên bản được nhận diện theo trường `PBan` trong XML gốc.
3. Danh sách được phân nhóm theo `PBan`, không căn cứ ngày lập thông báo hoặc ngày đồng bộ:
   - Tab **“04/SS – Từ ngày 01/06/2025”** là tab mặc định, chứa thông báo có `PBan = 2.1.0` hoặc `PBan = 2.1.1`.
   - Tab **“04/SS – Trước ngày 01/06/2025”** chứa thông báo có `PBan = 2.0.0`.
4. Mốc ngày trong tên tab nhằm giúp người dùng nhận biết giai đoạn áp dụng; điều kiện phân nhóm thực tế vẫn là giá trị `PBan`. Hai tab sử dụng chung module và dữ liệu nghiệp vụ nền, không tạo hai quy trình đồng bộ hoặc hai kho dữ liệu riêng.

**Diễn giải trường tính chất/loại thông báo**

5. Đối với `PBan = 2.0.0`, tính chất thông báo được đọc từ `TCTBao/TChat`:
   - `1`: Hủy;
   - `2`: Điều chỉnh;
   - `3`: Thay thế;
   - `4`: Giải trình.
6. Với phiên bản 2.0.0, `Loai` là trường riêng, không thay thế cho `TCTBao/TChat`.
7. Đối với `PBan = 2.1.0` hoặc `2.1.1`, cấu trúc không có `TCTBao/TChat` theo định dạng 2.0.0. Trường XML `Loai` được diễn giải theo đặc tả XML/XSD tương ứng của từng phiên bản để hiển thị một trong hai nhãn **“Thông báo”** hoặc **“Giải trình”**.
8. Không sử dụng `Loai` của phiên bản 2.1.0/2.1.1 để suy diễn các tính chất Hủy/Điều chỉnh/Thay thế/Giải trình của định dạng 2.0.0.
9. Không tự suy luận ý nghĩa cho giá trị trường không được đặc tả; dữ liệu nguồn phải được bảo toàn để có thể đối chiếu.

### 2.9. TBSS-BR-009: Hiển thị Trạng thái phản hồi CQT

1. TBSS sử dụng dữ liệu trạng thái phản hồi CQT đã được SYNC cung cấp; TBSS không trực tiếp gọi API CQT để lấy hoặc cập nhật trạng thái.
2. Các trường trạng thái nguồn gồm `ttxly` và `kqtnhan`.
3. Khi hiển thị, hệ thống ánh xạ các giá trị trạng thái sang các nhãn **“Tiếp nhận”**, **“Không tiếp nhận”** và **“Thông tin chung lỗi”** theo mapping trạng thái đã được xác nhận của hệ thống.
4. Không tự suy diễn trạng thái khi tổ hợp giá trị nguồn chưa có quy tắc mapping được xác nhận.

### 2.10. TBSS-BR-010: Tổ chức Danh sách 04/SS theo từng Hóa đơn

1. Màn hình tra cứu có tên **“Danh sách 04/SS theo từng hóa đơn”**.
2. Mỗi dòng danh sách tương ứng với một hóa đơn được kê khai trong `dshdon` của thông báo 04/SS.
3. Một thông báo có nhiều dòng hóa đơn thì được hiển thị thành nhiều dòng danh sách tương ứng; không gộp các hóa đơn của cùng một thông báo thành một dòng duy nhất.
4. Các thông tin cấp thông báo được lặp lại trên các dòng hóa đơn tương ứng để người dùng có thể tra cứu theo từng hóa đơn.
5. Dòng hóa đơn chưa liên kết vẫn có thể được thể hiện trong danh sách nếu thông báo đã được phân loại theo chiều; việc hiển thị tuân theo TBSS-BR-004.

### 2.11. TBSS-BR-011: Bảo toàn và kết xuất Bản thể hiện theo Phiên bản

1. XML gốc của thông báo phải được bảo toàn cùng thông tin phiên bản `PBan` do SYNC cung cấp.
2. TBSS sử dụng phiên bản đã nhận diện để lựa chọn cách dựng bản thể hiện phù hợp:
   - `2.0.0`: kết xuất theo cấu trúc/mẫu tương ứng phiên bản 2.0.0;
   - `2.1.0`: kết xuất theo cấu trúc/mẫu tương ứng phiên bản 2.1.0;
   - `2.1.1`: kết xuất theo cấu trúc/mẫu tương ứng phiên bản 2.1.1.
3. Việc chuẩn hóa dữ liệu phục vụ hiển thị không được làm mất hoặc thay đổi ý nghĩa của XML nguồn.
4. Nội dung bản thể hiện phải phản ánh dữ liệu thông báo đã lưu, bao gồm thông tin chung và các dòng hóa đơn trong `dshdon`.
5. Các trường thông tin được hiển thị theo dữ liệu thực tế của phiên bản tương ứng; không tự bổ sung giá trị không có trong nguồn.
6. Thông báo đã được lưu phải tiếp tục xem và in được sau mốc chuyển đổi ngày **01/06/2025**; việc chuyển đổi phiên bản không làm mất khả năng khai thác thông báo thuộc phiên bản cũ.
7. Khi tải XML, hệ thống cung cấp tệp XML gốc đã lưu, không tạo lại XML từ dữ liệu đã chuẩn hóa.

### 2.12. TBSS-BR-012: Điều hướng từ Thông báo đến Hóa đơn gốc

1. Tại cửa sổ xem thông báo 04/SS, số hóa đơn trong bảng chi tiết là liên kết có thể nhấn.
2. Khi người dùng nhấn vào số hóa đơn, hệ thống mở màn hình chi tiết của hóa đơn gốc tương ứng tại phân hệ INVOIC.
3. Chỉ điều hướng đến hóa đơn gốc được kê khai trong thông báo; không tự tìm hoặc liên kết hóa đơn thay thế cho hóa đơn gốc.
4. TBSS không xây dựng màn hình chi tiết thông báo riêng; cửa sổ xem bản thể hiện là nơi người dùng xem nội dung thông báo.
5. Cửa sổ xem không cung cấp thao tác in trực tiếp hoặc tải tệp. Người dùng thực hiện tải bản in và/hoặc XML gốc bằng chức năng riêng tại TBSS-FR-003.

---

## 3. Các nội dung ngoài phạm vi TBSS

| Nội dung | Phân hệ chịu trách nhiệm | Ghi chú |
|---|---|---|
| Kết nối API với Cơ quan Thuế để lấy thông báo 04/SS | SYNC | Bao gồm tiếp nhận yêu cầu và thực hiện giao tiếp với hệ thống bên ngoài. |
| Đồng bộ thông báo 04/SS theo lịch hoặc theo yêu cầu | SYNC | Quản lý tiến trình và kết quả đồng bộ; với yêu cầu thủ công, TBSS chuyển yêu cầu và khoảng thời gian sang SYNC. |
| Tải, phân tích và bóc tách XML nhận từ Cơ quan Thuế | SYNC | Bao gồm xử lý dữ liệu đầu vào của tiến trình đồng bộ. |
| Lưu dữ liệu thông báo và XML gốc vào kho dữ liệu | SYNC | TBSS khai thác dữ liệu đã được lưu. |
| Tiếp nhận phản hồi CQT và cập nhật dữ liệu trạng thái nguồn | SYNC | TBSS chỉ sử dụng dữ liệu trạng thái đã được cung cấp để hiển thị theo TBSS-BR-009. |
| Ghi nhận lịch sử, nhật ký và kết quả các lần đồng bộ | SYNC | Thuộc quản lý tiến trình đồng bộ. |
| Quản lý tài khoản thuế, token hoặc cấu hình kết nối CQT | TAXACC / SYNC | Không thuộc nghiệp vụ quản lý thông báo của TBSS. |
| Lập mới và gửi thông báo 04/SS lên CQT | Ngoài phạm vi triển khai | TBSS không thực hiện nghiệp vụ lập/gửi thông báo. |
| Xác định, tìm kiếm hoặc liên kết hóa đơn thay thế cho hóa đơn gốc từ thông báo 04/SS | Ngoài phạm vi triển khai | TBSS chỉ liên kết hóa đơn được kê khai trong thông báo theo bộ khóa đã xác định. |
| Thay đổi quy trình nghiệp vụ của CQT | Ngoài phạm vi triển khai | TBSS không can thiệp quy trình xử lý tại CQT. |
