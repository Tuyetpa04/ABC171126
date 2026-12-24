| 2.1 | Chỉnh lại mục 3 theo đúng mục V.3 của Thuyết minh BCKTKT: 3 phân hệ chức năng WEB, 1 nhóm chức năng APP; tách riêng nhóm quản trị hệ thống dùng chung trên WEB; làm rõ phạm vi cảnh báo/thông báo APP và giới hạn điều khiển TBA phân phối. |\n# Tổng hợp thông tin dự án EVNNPC – Góc độ Business Analyst

> **Tên dự án:** Xây dựng phần mềm thu thập, giám sát tình trạng vận hành lưới điện của EVNNPC  
> **Nguồn tham chiếu chính:** Thuyết minh Báo cáo kinh tế - kỹ thuật (BCKTKT) trong bộ hồ sơ dự án được cung cấp.  
> **Mục đích tài liệu:** Tổng hợp nhận thức ban đầu của BA về bối cảnh, phạm vi, nghiệp vụ, chức năng, dữ liệu, tích hợp, NFR, rủi ro và kế hoạch phân tích.

## 1. Lưu ý về mức độ xác nhận thông tin

Tài liệu này là bản tổng hợp phân tích BA từ thuyết minh và nội dung trao đổi. Các sơ đồ và danh sách Use Case/phân hệ dưới đây là mô hình phân tích định hướng, **không thay thế** các phụ lục thiết kế được phê duyệt. Khi có khác biệt, cần ưu tiên hồ sơ chính thức và xác nhận của chủ đầu tư/đơn vị nghiệp vụ.

Một số thông tin chi tiết như quy trình AS-IS/TO-BE, quy tắc cảnh báo, ánh xạ tín hiệu, phân quyền, API và máy trạng thái điều khiển cần được đối chiếu với các phụ lục tương ứng.

## 2. Thông tin tổng quan dự án

| Nội dung | Thông tin |
|---|---|
| Tên dự án | Xây dựng phần mềm thu thập, giám sát tình trạng vận hành lưới điện của EVNNPC |
| Chủ đầu tư theo thuyết minh | Công ty Công nghệ thông tin Điện lực miền Bắc (NPCIT) |
| Nhóm dự án | Nhóm C |
| Nguồn vốn | Vốn KHCB của EVNNPC |
| Thời gian thực hiện | 2026–2027 |
| Tổng dự toán được nêu trong tài liệu | 10.345.776.145 đồng |

### 2.1. Bối cảnh và bài toán nghiệp vụ

EVNNPC quản lý số lượng lớn tài sản, thiết bị và trạm biến áp. Thuyết minh nêu số liệu tham chiếu gồm 129.405 máy biến áp phân phối (tháng 08/2025), 375 trạm biến áp 110 kV và 666 máy biến áp 110 kV.

Các vấn đề hiện trạng được nhận diện trong hồ sơ và nội dung phân tích:

- Dữ liệu giám sát nằm ở nhiều thiết bị, phần mềm và nhà cung cấp khác nhau.
- Một số hoạt động kiểm tra vẫn phụ thuộc vào nhân viên đến hiện trường.
- Chưa có khả năng thu thập tập trung, liên tục và đồng nhất cho mọi hạng mục.
- Phát hiện bất thường và cảnh báo sớm còn hạn chế ở một số phạm vi.
- Khó theo dõi lịch sử, xu hướng và tình trạng tổng thể của thiết bị trên phạm vi toàn Tổng công ty.
- Các hệ thống hiện có như PMIS, OMS và phần mềm quản lý máy biến áp đã hỗ trợ một phần nghiệp vụ nhưng chưa đáp ứng đầy đủ nhu cầu giám sát chi tiết theo phạm vi dự án.

### 2.2. Bài toán cần giải quyết

Xây dựng nền tảng phần mềm tập trung để tiếp nhận dữ liệu từ thiết bị/hệ thống hiện trường, chuẩn hóa, lưu trữ, hiển thị, giám sát, phát hiện điều kiện bất thường, phát cảnh báo và cung cấp báo cáo phục vụ vận hành, quản lý kỹ thuật.

Luồng giá trị tổng quát:

**Thiết bị/nguồn dữ liệu → Thu thập → Kiểm tra và chuẩn hóa → Lưu trữ → Giám sát/hiển thị → Đánh giá ngưỡng → Cảnh báo → Tra cứu/báo cáo.**

### 2.3. Mục tiêu nghiệp vụ

- Nâng cao an toàn và độ tin cậy vận hành lưới điện.
- Giám sát tình trạng thiết bị liên tục hơn, giảm phụ thuộc vào kiểm tra thủ công.
- Phát hiện và thông báo bất thường kịp thời.
- Tập trung dữ liệu để hỗ trợ quản lý, điều hành.
- Hỗ trợ bảo trì theo tình trạng thiết bị (Condition-Based Maintenance – CBM).
- Tạo nền tảng dữ liệu cho phân tích sâu hơn trong tương lai.

**Phạm vi cần lưu ý:** Không mặc định AI/dự báo sự cố là chức năng thuộc phạm vi đầu tư hiện tại nếu hồ sơ được duyệt không quy định.

## 3. Phạm vi nghiệp vụ theo nhiệm vụ, kết quả đầu ra trong thuyết minh

Theo mục **V.3 – Nhiệm vụ, kết quả đầu ra** của Thuyết minh BCKTKT, phạm vi chức năng được tổ chức thành **3 phân hệ chức năng trên WEB và 1 nhóm chức năng trên ứng dụng di động APP**. Không tách các nội dung con thành các phân hệ độc lập nếu thuyết minh không xác định như vậy.

### 3.1. WEB – Phân hệ giám sát nhiệt độ TBA 110 kV

Các chức năng được nêu trong thuyết minh:

- Thiết lập, quản lý giám sát nhiệt độ TBA 110 kV.
- Đồng bộ dữ liệu nhiệt độ tại TBA 110 kV.
- Hiển thị kết quả thu thập dữ liệu nhiệt và lịch sử đồng bộ dữ liệu.
- Kiểm tra tín hiệu đo nhiệt độ, thời gian khi thực hiện giám sát (Test end-to-end).
- Cảnh báo, thông báo giám sát nhiệt độ; xem lịch sử cảnh báo, thông báo.
- Báo cáo, thống kê giám sát nhiệt độ TBA 110 kV.
- Giám sát tình trạng phát nhiệt tại TBA 110 kV thông qua sơ đồ một sợi.
- Giám sát trạng thái thiết bị đo nhiệt độ thông qua sơ đồ bố trí có kèm thiết bị đo nhiệt trên bản đồ layout.

### 3.2. WEB – Phân hệ giám sát trạng thái ắc quy tại TBA 110 kV

Các chức năng được nêu trong thuyết minh:

- Thiết lập, quản lý giám sát trạng thái ắc quy tại TBA 110 kV.
- Thu thập dữ liệu trạng thái ắc quy tại TBA 110 kV.
- Hiển thị kết quả giám sát ắc quy.
- Kiểm tra tín hiệu đo ắc quy, thời gian khi thực hiện giám sát (Test end-to-end).
- Cảnh báo thông số ắc quy bất thường.
- Xem lịch sử cảnh báo thông số ắc quy bất thường.
- Báo cáo, thống kê trạng thái ắc quy.

### 3.3. WEB – Phân hệ giám sát TBA phân phối

Các chức năng được nêu trong thuyết minh:

- Thiết lập, quản lý giám sát TBA phân phối.
- Thu thập dữ liệu giám sát TBA phân phối.
- Hiển thị kết quả giám sát TBA phân phối.
- Kiểm tra tín hiệu đo thông số, thời gian khi thực hiện giám sát (Test end-to-end).
- Cảnh báo thông số TBA phân phối bất thường.
- Xem lịch sử cảnh báo thông số TBA phân phối bất thường.
- Báo cáo, thống kê giám sát TBA phân phối.
- Tích hợp, chia sẻ với các hệ thống phần mềm dùng chung.
- Phân hệ điều khiển thiết bị tại TBA phân phối, gồm:
  - Quản lý danh mục điểm điều khiển và kiểm định.
  - Ủy quyền thực hiện, phê duyệt lệnh điều khiển.
  - Thiết lập quy tắc liên động, cờ “Đang công tác”.
  - Điều khiển đèn chiếu sáng, quạt làm mát MBA.
  - Điều khiển đóng/cắt ATM tổng, dàn tụ bù.
  - Theo dõi nhật ký, báo cáo lệnh điều khiển.

Thuyết minh nêu rõ điều khiển xa có kiểm soát áp dụng tại TBA phân phối có thiết bị nhận lệnh đã được kiểm định; không áp dụng điều khiển đối với TBA 110 kV và LBS/Recloser. Với ATM tổng, có yêu cầu phê duyệt hai người; cơ chế điều khiển được mô tả gồm Chọn – Thực hiện, ủy quyền, kiểm tra liên động, cờ “Đang công tác” và nhật ký bất biến.

### 3.4. Ứng dụng di động APP mobile – Cảnh báo, thông báo giám sát

Đây là **một nhóm chức năng APP**, không phải một phân hệ giám sát độc lập tương đương ba phân hệ WEB. Theo thuyết minh, APP được tích hợp vào ứng dụng hiện trường dùng chung của EVNNPC và tập trung vào cảnh báo/thông báo, lịch sử cảnh báo:

- Cảnh báo, thông báo giám sát TBA 110 kV:
  - Cảnh báo, thông báo giám sát nhiệt độ TBA 110 kV.
  - Cảnh báo, thông báo tình trạng kết nối đến TBA 110 kV.
  - Cảnh báo, thông báo tình trạng kết nối đến thiết bị thu thập dữ liệu tại TBA 110 kV.
  - Cảnh báo, thông báo trạng thái ắc quy.
- Cảnh báo, thông báo giám sát TBA phân phối:
  - Cảnh báo, thông báo tình trạng kết nối đến TBA phân phối.
  - Cảnh báo, thông báo tình trạng kết nối đến thiết bị thu thập dữ liệu tại TBA phân phối.
- Lịch sử cảnh báo, thông báo.

Phần nội dung đầu tư mô tả cụ thể thêm các thông báo đẩy trên APP, gồm: cảnh báo nhiệt độ TBA 110 kV; cảnh báo giám sát nhiệt độ TBA phân phối; mất kết nối của thiết bị thu thập tại TBA 110 kV/TBA phân phối; mất kết nối của TBA 110 kV/TBA phân phối tới phần mềm trung tâm; và cảnh báo quá ngưỡng đối với điện áp pin, nội trở trong của pin, nhiệt độ pin, dòng của một chuỗi pin, nhiệt độ môi trường.

### 3.5. Chức năng quản trị hệ thống dùng chung trên WEB

Trong mục WEB, thuyết minh liệt kê nhóm **Quản trị hệ thống** gồm:

- Quản lý truy cập hệ thống.
- Quản trị phân quyền, người dùng.
- Quản lý danh mục dùng chung.
- Quản lý các thiết bị tại TBA 110 kV.
- Quản lý các thiết bị tại TBA phân phối.

Nhóm này là chức năng quản trị/hỗ trợ dùng chung, được trình bày riêng trong danh sách WEB; không làm thay đổi cách xác định ba phân hệ chức năng WEB nêu tại mục 3.1–3.3.

### 3.6. Phân biệt phạm vi WEB và APP

| Nền tảng | Nhóm chức năng theo thuyết minh | Nội dung trọng tâm |
|---|---|---|
| WEB | Phân hệ giám sát nhiệt độ TBA 110 kV | Thiết lập, đồng bộ, hiển thị, Test end-to-end, cảnh báo, lịch sử, báo cáo, sơ đồ một sợi và layout |
| WEB | Phân hệ giám sát trạng thái ắc quy TBA 110 kV | Thiết lập, thu thập, hiển thị, Test end-to-end, cảnh báo, lịch sử, báo cáo |
| WEB | Phân hệ giám sát TBA phân phối | Thiết lập, thu thập, hiển thị, Test end-to-end, cảnh báo, lịch sử, báo cáo, tích hợp/chia sẻ và điều khiển thiết bị tại TBA phân phối |
| WEB | Quản trị hệ thống | Truy cập, người dùng/phân quyền, danh mục dùng chung, thiết bị tại TBA 110 kV và TBA phân phối |
| APP | Cảnh báo, thông báo giám sát | Cảnh báo nhiệt độ, trạng thái ắc quy, mất kết nối TBA/thiết bị thu thập và lịch sử cảnh báo/thông báo |

**Lưu ý về phạm vi:** Thuyết minh có mô tả các thông số và nghiệp vụ chi tiết hơn tại mục V.2 – Nội dung đầu tư; phần này cần được dùng để làm rõ nội dung bên trong từng phân hệ, không tự ý biến từng loại tín hiệu, cảnh báo, báo cáo hoặc thao tác thành một phân hệ độc lập. Chi tiết yêu cầu người sử dụng thuộc Phụ lục II; danh mục yêu cầu chức năng và mức ưu tiên thuộc Phụ lục III; 265 Use Case thuộc Phụ lục IV; màn hình WEB/APP lần lượt được mô tả tại Phụ lục IX/VIII; ma trận truy vết và tiêu chí nghiệm thu thuộc Phụ lục X.

## 4. Stakeholder và người dùng

### 4.1. Các bên liên quan sơ bộ

| Stakeholder | Vai trò | Nhu cầu/quan tâm |
|---|---|---|
| NPCIT | Chủ đầu tư/quản lý hệ thống theo hồ sơ | Quản trị, vận hành, phân quyền, tích hợp |
| Ban Kỹ thuật EVNNPC | Quản lý kỹ thuật cấp Tổng công ty | Theo dõi tổng thể, báo cáo và điều hành |
| Công ty Điện lực (PC) | Quản lý kỹ thuật cấp đơn vị | Theo dõi TBA/thiết bị thuộc phạm vi |
| Điện lực | Vận hành trực tiếp | Theo dõi thông số, tiếp nhận cảnh báo |
| Xí nghiệp Cao thế | Quản lý vận hành TBA 110 kV | Giám sát nhiệt độ và ắc quy |
| Người được ủy quyền điều khiển | Thực hiện thao tác theo thẩm quyền | Gửi lệnh, theo dõi phản hồi và nhật ký |
| Đơn vị phát triển/tích hợp | Xây dựng giải pháp | Triển khai theo yêu cầu và thiết kế được duyệt |

### 4.2. Phân quyền cần phân tích

Cần tách biệt:
- **Quyền chức năng:** xem, tạo, sửa, xóa, cấu hình, xác nhận, phê duyệt, điều khiển, xuất báo cáo.
- **Phạm vi dữ liệu:** Tổng công ty, PC, Điện lực, Xí nghiệp, TBA, thiết bị.
- **Quyền theo kênh:** Web/Mobile nếu có khác biệt.
- **Quyền đặc biệt:** cấu hình ngưỡng, cấp/thu hồi ủy quyền, phê duyệt lệnh, xem nhật ký.

Các câu hỏi cần xác nhận:
1. Một người có thể có nhiều vai trò không?
2. Người dùng cấp PC được xem dữ liệu của những đơn vị trực thuộc nào?
3. Khi người dùng chuyển đơn vị, quyền được cập nhật ra sao?
4. Ai được cấu hình ngưỡng cảnh báo?
5. Ai được tiếp nhận, xác nhận, xử lý và đóng cảnh báo?
6. Ai được khởi tạo và ai được phê duyệt lệnh điều khiển?

## 5. Quy trình nghiệp vụ cần mô hình hóa

Các luồng dưới đây là khung phân tích tổng quát; cần đối chiếu Phụ lục I để xác định quy trình chính thức.

### 5.1. Thu thập và giám sát dữ liệu

1. Thiết bị/cảm biến tại TBA phát sinh dữ liệu.
2. Dữ liệu được truyền qua kênh/protocol tương ứng.
3. Hệ thống tiếp nhận, kiểm tra định dạng, timestamp, nguồn và chất lượng dữ liệu.
4. Chuẩn hóa và lưu trữ dữ liệu.
5. Hiển thị thông số/trạng thái trên Web/Mobile theo quyền.
6. Đánh giá điều kiện cảnh báo theo cấu hình.
7. Gửi cảnh báo đến người dùng/nhóm phụ trách.
8. Lưu lịch sử, phục vụ tra cứu và báo cáo.

### 5.2. Giám sát nhiệt độ TBA 110 kV

- Khai báo TBA, thiết bị, camera/cảm biến và điểm đo.
- Cấu hình chu kỳ thu thập, đơn vị đo và ngưỡng.
- Tiếp nhận dữ liệu nhiệt độ.
- Kiểm tra chất lượng dữ liệu và tình trạng kết nối.
- Hiển thị giá trị hiện tại, lịch sử, biểu đồ, sơ đồ/layout.
- So sánh ngưỡng và phát cảnh báo.
- Tra cứu lịch sử và báo cáo.

### 5.3. Giám sát ắc quy TBA 110 kV

- Khai báo hệ thống/chuỗi ắc quy và từng pin.
- Ánh xạ điểm đo với thông số.
- Tiếp nhận điện áp, dòng điện, nội trở, nhiệt độ và các thông số liên quan.
- Kiểm tra dữ liệu và trạng thái kết nối.
- Hiển thị tình trạng từng pin/chuỗi.
- Đánh giá ngưỡng, phát cảnh báo.
- Tra cứu lịch sử và báo cáo.

### 5.4. Giám sát TBA phân phối

- Khai báo TBA, MBA, thiết bị và điểm đo.
- Tiếp nhận thông số điện, nhiệt độ và trạng thái.
- Hiển thị theo TBA/thiết bị/thời gian.
- Phát hiện các điều kiện bất thường được định nghĩa.
- Gửi cảnh báo.
- Tra cứu lịch sử và báo cáo.

### 5.5. Điều khiển thiết bị từ xa

Phạm vi được nêu trong phần phân tích gồm các thao tác như bật/tắt đèn chiếu sáng, điều khiển quạt làm mát MBA, chuyển chế độ quạt và một số thao tác ATM tổng/dàn tụ bù. Cần kiểm tra danh mục điểm điều khiển và điều kiện áp dụng trong phụ lục được duyệt.

Các cơ chế kiểm soát được đề cập gồm Select Before Operate (SBO), ủy quyền, liên động, cờ “Đang công tác”, phê duyệt hai người đối với ATM tổng và nhật ký bất biến.

Vòng đời lệnh ở mức khái niệm:

**Khởi tạo yêu cầu → Kiểm tra quyền/điều kiện an toàn → Phê duyệt theo quy định → Gửi lệnh → Nhận phản hồi → Đối chiếu trạng thái thực tế → Ghi nhật ký.**

Các trạng thái phải phân biệt rõ:
- Yêu cầu được tạo.
- Đang chờ phê duyệt.
- Đã phê duyệt/từ chối.
- Đang gửi lệnh.
- Thiết bị đã nhận lệnh (nếu có xác nhận).
- Thực hiện thành công/thất bại/hết thời gian chờ/không xác định.
- Trạng thái thực tế sau thao tác.

**Nguyên tắc phân tích an toàn:** Không đồng nhất “gửi lệnh thành công” với “thiết bị đã thực hiện thành công”. Logic, điều kiện và quyền điều khiển phải được chuyên gia vận hành/OT xác nhận; BA không tự đặt quy tắc thao tác thiết bị.

## 6. Phân rã chức năng sơ bộ

| Mã | Phân hệ | Chức năng cần phân tích |
|---|---|---|
| F01 | Quản trị hệ thống | Người dùng, vai trò, quyền, danh mục dùng chung |
| F02 | Quản lý thiết bị | TBA, thiết bị, điểm đo/điểm điều khiển |
| F03 | Giám sát nhiệt độ 110 kV | Thu thập, hiển thị, lịch sử, sơ đồ/layout, cảnh báo |
| F04 | Giám sát ắc quy 110 kV | Thu thập, hiển thị pin/chuỗi, lịch sử, cảnh báo |
| F05 | Giám sát TBA phân phối | Thông số điện, nhiệt độ, trạng thái và cảnh báo |
| F06 | Quản lý cảnh báo | Danh sách, chi tiết, xác nhận/xử lý, lịch sử |
| F07 | Báo cáo thống kê | Báo cáo theo đơn vị, TBA, thiết bị và thời gian |
| F08 | Điều khiển thiết bị | Ủy quyền, phê duyệt, gửi lệnh, phản hồi, nhật ký |
| F09 | Tích hợp hệ thống | Đồng bộ danh mục, tiếp nhận/chia sẻ dữ liệu, API |
| F10 | Mobile App | Tra cứu và nhận thông báo theo quyền/phạm vi |

Đây là nhóm phân hệ phục vụ phân tích, không khẳng định là cấu trúc module cuối cùng trong thiết kế.

### 6.1. Use Case khởi đầu

| Mã | Use Case | Actor chính | Kết quả |
|---|---|---|---|
| UC01 | Đăng nhập | Người dùng | Truy cập hệ thống theo quyền |
| UC02 | Xem danh sách TBA | Nhân viên vận hành | Danh sách TBA trong phạm vi |
| UC03 | Xem thông số vận hành | Nhân viên Điện lực | Theo dõi thông số điện |
| UC04 | Xem nhiệt độ TBA 110 kV | Xí nghiệp Cao thế | Theo dõi nhiệt độ |
| UC05 | Xem thông số ắc quy | Xí nghiệp Cao thế | Theo dõi tình trạng ắc quy |
| UC06 | Tiếp nhận cảnh báo | Người vận hành | Nhận biết bất thường |
| UC07 | Tra cứu lịch sử cảnh báo | Người vận hành | Xem lịch sử |
| UC08 | Xem báo cáo | Cán bộ quản lý | Theo dõi tình hình |
| UC09 | Cấu hình điểm giám sát | Người có quyền | Cấu hình giám sát |
| UC10 | Thực hiện lệnh điều khiển | Người được ủy quyền | Thao tác theo quy trình được duyệt |

Danh sách trên chỉ là mẫu khởi đầu. Thuyết minh/danh mục phụ lục được đề cập có tổng cộng 265 Use Case; cần lấy nội dung Phụ lục IV để rà soát đầy đủ và tránh tạo Use Case trùng lặp.

## 7. Phân tích dữ liệu nghiệp vụ

### 7.1. Nhóm dữ liệu chính

| Nhóm | Trường/thông tin cần xem xét |
|---|---|
| Tổ chức | Tổng công ty, PC, Điện lực, Xí nghiệp |
| TBA | Mã, tên, loại, địa chỉ, đơn vị quản lý |
| Thiết bị | Mã, tên, loại, hãng/model, TBA, trạng thái |
| Điểm đo | Mã điểm đo, thông số, đơn vị đo, nguồn |
| Dữ liệu đo | Giá trị, timestamp, chất lượng, nguồn phát sinh |
| Cảnh báo | Loại, mức độ, điều kiện, thời điểm, giá trị, trạng thái |
| Điều khiển | Lệnh, điểm điều khiển, người tạo, người duyệt, kết quả |
| Người dùng | Tài khoản, vai trò, đơn vị, phạm vi dữ liệu |
| Nhật ký | Người thao tác, hành động, thời điểm, đối tượng, kết quả |

### 7.2. Quan hệ dữ liệu khái niệm

**Đơn vị quản lý → TBA → Thiết bị → Điểm đo/điểm điều khiển → Dữ liệu đo/lệnh điều khiển → Cảnh báo, lịch sử và báo cáo.**

Đây không phải ERD chính thức. Cần đối chiếu Phụ lục V để xác định entity, khóa chính/ngoại, cardinality và quy tắc lưu trữ.

### 7.3. Câu hỏi BA về dữ liệu

- Mã TBA và mã thiết bị lấy từ hệ thống nguồn nào?
- Mã thiết bị có thống nhất giữa PMIS/OMS và hệ thống mới không?
- Một thiết bị có nhiều điểm đo không? Một điểm đo có thể đổi thiết bị không?
- Khi thay cảm biến, lịch sử dữ liệu được liên kết thế nào?
- Dữ liệu trùng lặp, đến muộn hoặc sai timestamp được xử lý ra sao?
- Mất kết nối được biểu diễn bằng trạng thái nào?
- Dữ liệu lỗi cảm biến được phân biệt với bất thường vận hành thế nào?
- Thời gian lưu, phân tầng lưu trữ và chính sách xóa/ẩn dữ liệu ra sao?

### 7.4. Thời gian lưu trữ được nêu trong thuyết minh

| Loại dữ liệu | Thời gian/chế độ lưu |
|---|---|
| Dữ liệu đo gốc | 12 tháng trực tuyến |
| Dữ liệu tổng hợp theo giờ | 05 năm |
| Cảnh báo và lệnh điều khiển | 05 năm |
| Dữ liệu vận hành | Tài liệu nêu yêu cầu lưu tối thiểu 01 năm; cần đối chiếu cách áp dụng với từng loại dữ liệu |

## 8. Tích hợp hệ thống

### 8.1. Hệ thống liên quan được nêu/đề cập

| Hệ thống | Mục đích tích hợp cần xác minh |
|---|---|
| AD | Tài khoản/danh tính |
| SSO/OIDC | Xác thực đăng nhập |
| HRMS | Thông tin nhân sự, đơn vị |
| PMIS | Danh mục thiết bị/tài sản |
| OMS | Thông tin lưới điện, TBA và nghiệp vụ liên quan |
| QLMBA | Dữ liệu liên quan máy biến áp |
| OCC/SCADA | Tín hiệu thiết bị như Recloser, LBS theo phạm vi |
| Kho dữ liệu | Chia sẻ/khai thác dữ liệu || ECP | Trao đổi dữ liệu qua API |

Danh sách và chiều trao đổi phải xác nhận theo Phụ lục VII, không mặc định tất cả hệ thống đều tích hợp hai chiều.

### 8.2. Các nội dung cần đặc tả cho từng interface

1. Mục đích nghiệp vụ và hệ thống chịu trách nhiệm.
2. Nguồn/đích dữ liệu và chiều trao đổi.
3. Danh sách trường, kiểu dữ liệu, đơn vị đo, mã định danh.
4. Phương thức/protocol và endpoint.
5. Tần suất: real-time, theo lịch hay theo yêu cầu.
6. Cơ chế xác thực, phân quyền và mã hóa.
7. Timeout, retry, idempotency và xử lý dữ liệu trùng.
8. Xử lý lỗi, lưu đệm và đồng bộ bù.
9. Logging, monitoring và đối soát.
10. Versioning và đầu mối hỗ trợ.

### 8.3. Protocol/kênh kỹ thuật

Các giao thức được nhắc trong phân tích gồm MQTT, Modbus TCP và IEC 104. Cần đối chiếu tài liệu kiến trúc/đặc tả để xác định giao thức áp dụng cho từng loại thiết bị, luồng và chiều dữ liệu.

## 9. Yêu cầu phi chức năng (NFR)

Các chỉ tiêu dưới đây được tổng hợp từ thuyết minh đã đọc; cần xác nhận cách đo, điều kiện tải và phạm vi áp dụng khi lập test/acceptance criteria.

| Nhóm | Chỉ tiêu nêu trong tài liệu |
|---|---|
| Tính sẵn sàng | ≥ 99,5%/tháng |
| RTO | ≤ 4 giờ |
| RPO | ≤ 15 phút với CSDL nghiệp vụ |
| Năng lực thu thập trung bình | 7.400 giá trị/giây |
| Năng lực thu thập đỉnh | ≥ 100.000 giá trị/giây |
| Độ trễ lưu trữ | p95 ≤ 10 giây |
| Độ trễ cảnh báo | p95 ≤ 30 giây |
| Phản hồi màn hình tra cứu | p95 ≤ 3 giây |
| Người dùng đồng thời | ≥ 300 |
| Dữ liệu đo gốc | 12 tháng trực tuyến |
| Mở rộng | Tăng 50% số TBA bằng mở rộng ngang |

Các nhóm NFR BA cần quản lý:
- Performance: tải thu thập, truy vấn, báo cáo và số người dùng đồng thời.
- Availability/Recovery: mất kết nối thiết bị, lỗi dịch vụ, CSDL và hạ tầng.
- Security: SSO/OIDC, AD, MFA theo trường hợp, phân quyền, audit log, mã hóa.
- Data quality: định dạng, timestamp, nguồn, chất lượng, trùng lặp, dữ liệu thiếu.
- Usability: khả năng tra cứu, lọc, đọc cảnh báo và thao tác trên Web/Mobile.
- Maintainability/Scalability: cấu hình, giám sát, mở rộng và quản lý phiên bản tích hợp.

## 10. Rủi ro và điểm cần làm rõ

| Rủi ro/điểm chưa rõ | Tác động | Hướng xử lý BA |
|---|---|---|
| Nhiều hãng thiết bị, chuẩn dữ liệu khác nhau | Khó tích hợp/chuẩn hóa | Data dictionary và mapping tín hiệu |
| Mã thiết bị không thống nhất | Gắn nhầm dữ liệu | Xác định master data và khóa định danh |
| Mất kết nối/mất dữ liệu | Thiếu dữ liệu giám sát | Quy tắc trạng thái, buffer, retry, đồng bộ bù |
| Ngưỡng cảnh báo chưa rõ | Cảnh báo sai/thiếu | Xác nhận với chuyên gia kỹ thuật |
| Cảnh báo lặp/quá nhiều | Người dùng bỏ sót cảnh báo | Quy tắc chống lặp, duy trì, phân cấp và định tuyến |
| Phân quyền không chính xác | Lộ dữ liệu/thao tác trái quyền | Ma trận quyền chức năng và phạm vi dữ liệu |
| Lệnh điều khiển không có phản hồi | Không rõ kết quả thực tế | Máy trạng thái, timeout, đối soát trạng thái |
| Dữ liệu lịch sử lớn | Ảnh hưởng hiệu năng/chi phí | Chính sách lưu trữ, phân tầng và truy vấn |
| API bên ngoài thay đổi | Gián đoạn tích hợp | Versioning, quản lý thay đổi, đầu mối hỗ trợ |

## 11. Bộ câu hỏi khảo sát khách hàng

### 11.1. Quy trình nghiệp vụ
1. Quy trình giám sát TBA hiện tại được thực hiện như thế nào?
2. Công việc nào đang thủ công và vì sao?
3. Khi phát hiện bất thường, ai tiếp nhận và chịu trách nhiệm?
4. Có cần xác nhận đã nhận cảnh báo không?
5. Có cần ghi nhận nguyên nhân, biện pháp và kết quả xử lý không?
6. Quy trình phê duyệt điều khiển hiện hành là gì?

### 11.2. Thiết bị và dữ liệu
1. Danh mục TBA/thiết bị lấy từ hệ thống nào?
2. Có bao nhiêu loại thiết bị và nhà cung cấp?
3. Chuẩn dữ liệu của từng nhà cung cấp là gì?
4. Chu kỳ thu thập của từng thông số?
5. Danh sách điểm đo và đơn vị đo đã được chuẩn hóa chưa?
6. Cách xử lý dữ liệu thiếu, trùng, đến muộn và sai chất lượng?

### 11.3. Cảnh báo
1. Danh mục loại cảnh báo và mức độ?
2. Ai có quyền cấu hình ngưỡng?
3. Ngưỡng có phụ thuộc loại thiết bị/điều kiện vận hành không?
4. Cần thời gian duy trì trước khi phát cảnh báo không?
5. Có cơ chế xác nhận, phân công, xử lý và đóng cảnh báo không?
6. Kênh thông báo và nhóm người nhận?

### 11.4. Phân quyền
1. Một tài khoản có nhiều vai trò không?
2. Phạm vi dữ liệu phân theo đơn vị, TBA hay thiết bị?
3. Ai được cấu hình hệ thống và danh mục?
4. Ai được điều khiển, ai phê duyệt?
5. Cách cấp, gia hạn và thu hồi ủy quyền?
6. Quyền Web/Mobile có khác nhau không?

### 11.5. Tích hợp
1. API/interface đã tồn tại hay phải xây mới?
2. Hệ thống nào là nguồn dữ liệu chuẩn?
3. Chiều và tần suất đồng bộ?
4. Cơ chế xác thực và bảo mật?
5. Khi tích hợp lỗi, bên nào xử lý?
6. Có cơ chế đối soát và đồng bộ bù không?

## 12. Bộ tài liệu/sản phẩm BA cần xây dựng hoặc rà soát

| STT | Tài liệu/sản phẩm | Mục đích |
|---:|---|---|
| 1 | Project Overview | Tổng quan mục tiêu, phạm vi, bối cảnh |
| 2 | Stakeholder Register | Danh sách và trách nhiệm bên liên quan |
| 3 | Business Glossary | Thuật ngữ nghiệp vụ điện |
| 4 | AS-IS Process | Quy trình hiện tại |
| 5 | TO-BE Process | Quy trình mục tiêu |
| 6 | Business Requirements | Yêu cầu nghiệp vụ |
| 7 | Functional Requirements | Yêu cầu chức năng |
| 8 | Use Case Specification | Đặc tả luồng và ngoại lệ |
| 9 | Business Rules | Quy tắc cảnh báo, phân quyền, điều khiển |
| 10 | Data Dictionary | Định nghĩa dữ liệu |
| 11 | Integration Specification | Đặc tả API/protocol/mapping |
| 12 | Permission Matrix | Ma trận quyền |
| 13 | UI/UX Specification | Đặc tả màn hình và tương tác |
| 14 | RTM | Truy vết yêu cầu đến thiết kế/test/nghiệm thu |
| 15 | UAT Scenarios | Kịch bản nghiệm thu người dùng |

## 13. Kế hoạch tìm hiểu dự án đề xuất

### Giai đoạn 1 – Hiểu tổng quan
- Đọc thuyết minh BCKTKT.
- Nắm mục tiêu, hiện trạng, phạm vi, quy mô, đơn vị tham gia.
- Lập Project Overview và Stakeholder Register.

**Đầu ra:** Project Overview, Stakeholder Register.

### Giai đoạn 2 – Hiểu nghiệp vụ chuyên ngành
- Tìm hiểu TBA 110 kV và TBA phân phối.
- Tìm hiểu MBA, ATM, Recloser, LBS, cảm biến, camera nhiệt, hệ thống ắc quy.
- Tìm hiểu các thông số và quy trình vận hành liên quan.

**Đầu ra:** Business Glossary, sơ đồ quy trình nghiệp vụ.

### Giai đoạn 3 – Phân tích chức năng
- Rà soát Actor, yêu cầu người dùng, danh sách chức năng và Use Case.
- Phân tích luồng chính, luồng thay thế, ngoại lệ và business rules.
- Rà soát phân quyền và Web/Mobile.

**Đầu ra:** Functional Analysis, Use Case Specification, Permission Matrix.

### Giai đoạn 4 – Dữ liệu và tích hợp
- Rà soát ERD, từ điển dữ liệu và ánh xạ tín hiệu.
- Đọc đặc tả API/protocol.
- Làm rõ chất lượng dữ liệu, đồng bộ, retry, lưu trữ và đối soát.

**Đầu ra:** Data Dictionary, Integration Specification.

### Giai đoạn 5 – Kiểm thử và nghiệm thu
- Truy vết yêu cầu với thiết kế và chức năng.
- Xây dựng test scenario theo vai trò, nghiệp vụ, dữ liệu và ngoại lệ.
- Kiểm tra NFR, cảnh báo, phân quyền và điều khiển theo quy trình được duyệt.

**Đầu ra:** RTM, UAT Scenarios, danh sách vấn đề và tiêu chí nghiệm thu.

## 14. Các phụ lục cần đọc tiếp

Thuyết minh liệt kê 10 phụ lục. Cần thu thập bản đầy đủ và rà soát nội dung thực tế:

| Ưu tiên | Phụ lục | Nội dung BA cần khai thác |
|---:|---|---|
| 1 | I | Quy trình nghiệp vụ, lưu đồ |
| 2 | II | Actor, yêu cầu người sử dụng |
| 3 | III | Danh sách yêu cầu chức năng |
| 4 | IV | Use Case (được nêu tổng cộng 265 Use Case) |
| 5 | V | Thiết kế cơ sở dữ liệu |
| 6 | VI | Khung giao diện |
| 7 | VII | Đặc tả API, tích hợp, ánh xạ tín hiệu |
| 8 | VIII | Thiết kế chi tiết Mobile App |
| 9 | IX | Thiết kế Web, từ điển dữ liệu, quy tắc cảnh báo |
| 10 | X | Ma trận truy vết yêu cầu và tiêu chí nghiệm thu |

**Thứ tự đọc đề xuất:** I → II → III → IV → IX → VII → V → VI → VIII → X.

Lưu ý: danh mục phụ lục trong thuyết minh không đồng nghĩa các phụ lục đã nằm trong file ZIP. Cần kiểm tra bộ hồ sơ thực tế trước khi kết luận tài liệu nào đã có.

## 15. Kết luận – 5 trọng tâm BA phải nắm

1. **Nghiệp vụ vận hành lưới điện:** hiểu TBA, thiết bị, thông số và cách nhân viên giám sát.
2. **Quy tắc cảnh báo:** hiểu điều kiện phát sinh, ngưỡng, thời gian duy trì, người nhận và vòng đời xử lý.
3. **Luồng dữ liệu và tích hợp:** hiểu dữ liệu từ thiết bị/hệ thống nguồn đi vào, được chuẩn hóa, lưu trữ và chia sẻ thế nào.
4. **Phân quyền và điều khiển:** hiểu ai được xem dữ liệu nào, ai được thao tác/phê duyệt và điều kiện an toàn.
5. **Yêu cầu và nghiệm thu:** bảo đảm yêu cầu có thể truy vết đến chức năng, dữ liệu, giao diện, tích hợp và kịch bản kiểm thử.

Đây không chỉ là phần mềm quản lý danh mục thiết bị. Đây là hệ thống giám sát vận hành có tiếp nhận dữ liệu từ thiết bị hiện trường, xử lý dữ liệu liên tục, cảnh báo và một số nghiệp vụ điều khiển từ xa. BA cần phối hợp chặt chẽ với chuyên gia kỹ thuật điện, chuyên gia SCADA/OT, đội tích hợp, phát triển và kiểm thử.

---


## 16. Phân tích Phụ lục I – Quy trình nghiệp vụ

> **Phạm vi nội dung:** Phần này tổng hợp cấu trúc quy trình nghiệp vụ Phụ lục I đã được rà soát trong bộ hồ sơ dự án. Nội dung diễn giải theo góc độ BA; không thay thế lưu đồ, mô tả bước và quy định nghiệp vụ gốc. Những điểm cần xác nhận được ghi rõ là câu hỏi/đề xuất phân tích.

### 16.1. Cấu trúc nghiệp vụ tổng thể

Có thể nhóm các quy trình trong Phụ lục I thành ba nhóm:

1. **Thiết lập dữ liệu và kết nối:** chuẩn bị dữ liệu tổ chức, danh mục TBA/thiết bị và kết nối nguồn dữ liệu.
2. **Cấu hình hệ thống giám sát:** thiết lập thông số thu thập, điểm đo, ngưỡng và cấu hình thông báo.
3. **Vận hành giám sát:** thu thập dữ liệu, theo dõi trạng thái, hiển thị, cảnh báo, thông báo, báo cáo và một số nghiệp vụ điều khiển thiết bị.

Cách nhóm này giúp BA nhìn được chuỗi phụ thuộc: dữ liệu/danh mục và kết nối phải sẵn sàng trước khi cấu hình; cấu hình phải có trước khi vận hành giám sát ổn định.

### 16.2. Danh mục nhóm quy trình

| Nhóm | Quy trình/nội dung được rà soát | Mục tiêu nghiệp vụ |
|---|---|---|
| I. Thiết lập | Đồng bộ dữ liệu HRMS/PMIS/OMS và các nguồn danh mục liên quan | Có dữ liệu tổ chức, TBA, thiết bị làm cơ sở quản lý |
| I. Thiết lập | Kết nối TBA 110 kV và các gateway/thiết bị thu thập dữ liệu ắc quy | Hình thành kênh tiếp nhận dữ liệu từ các nguồn hiện trường |
| II. Cấu hình | Đồng bộ/cấu hình thông số hệ thống | Bảo đảm cấu hình cần thiết được thiết lập và cập nhật |
| II. Cấu hình | Cấu hình thiết bị và điểm đo | Ánh xạ đúng thiết bị, điểm đo và thông số cần giám sát |
| II. Cấu hình | Cấu hình ngưỡng | Xác định điều kiện đánh giá bất thường theo quy định nghiệp vụ |
| II. Cấu hình | Cấu hình thông báo | Xác định cách thức và đối tượng nhận thông báo |
| III. Vận hành | Thu thập dữ liệu ắc quy TBA 110 kV | Tiếp nhận dữ liệu phục vụ theo dõi tình trạng ắc quy |
| III. Vận hành | Thu thập dữ liệu TBA phân phối | Tiếp nhận dữ liệu giám sát thiết bị/lưới điện phân phối |
| III. Vận hành | Giám sát nhiệt độ TBA 110 kV | Theo dõi nhiệt độ tại các thiết bị/điểm đo thuộc phạm vi |
| III. Vận hành | Giám sát ắc quy TBA 110 kV | Theo dõi thông số và tình trạng hệ thống ắc quy |
| III. Vận hành | Giám sát dữ liệu TBA phân phối | Theo dõi thông số và trạng thái vận hành |
| III. Vận hành | Hiển thị kết quả giám sát | Cung cấp màn hình, danh sách và thông tin để người dùng theo dõi |
| III. Vận hành | Hiển thị cảnh báo | Giúp người dùng nhận biết các điều kiện bất thường |
| III. Vận hành | Gửi thông báo/cảnh báo | Chuyển thông tin đến người dùng/nhóm liên quan theo cấu hình |
| III. Vận hành | Báo cáo thống kê | Tổng hợp dữ liệu phục vụ quản lý và đánh giá |
| III. Vận hành | Điều khiển thiết bị TBA phân phối | Hỗ trợ nghiệp vụ điều khiển từ xa trong phạm vi được phê duyệt |

### 16.3. Phân tích theo góc độ BA

#### A. Nhóm thiết lập dữ liệu và kết nối

BA cần làm rõ:

- Hệ thống nào là nguồn dữ liệu chuẩn cho từng nhóm danh mục (tổ chức, TBA, thiết bị và thông tin liên quan)?
- Đồng bộ một chiều hay hai chiều; đồng bộ toàn bộ hay chỉ dữ liệu thay đổi?
- Khi dữ liệu nguồn thay đổi, hệ thống đích cập nhật theo lịch hay gần thời gian thực?
- Cách xử lý bản ghi không hợp lệ, thiếu trường, trùng mã hoặc không tìm thấy quan hệ tham chiếu?
- Làm thế nào để nhận biết kết nối/gateway đang hoạt động, mất kết nối hoặc gửi dữ liệu không hợp lệ?
- Khi kết nối được khôi phục, dữ liệu bị gián đoạn có được gửi bù không và cơ chế đối soát là gì?

**Đầu ra BA nên chuẩn bị:** sơ đồ nguồn–đích dữ liệu; danh mục hệ thống tích hợp; mapping mã tổ chức/TBA/thiết bị; quy tắc đồng bộ; danh sách trạng thái kết nối và tình huống lỗi.

#### B. Nhóm cấu hình hệ thống giám sát

BA cần phân biệt rõ các loại cấu hình:

- Cấu hình kết nối/nguồn dữ liệu.
- Cấu hình thiết bị và điểm đo.
- Cấu hình thông số, đơn vị đo và chu kỳ thu thập.
- Cấu hình ngưỡng/điều kiện cảnh báo.
- Cấu hình kênh thông báo và nhóm người nhận.

Các câu hỏi cần xác nhận:

1. Vai trò nào được tạo, sửa, phê duyệt và áp dụng cấu hình?
2. Cấu hình có phạm vi toàn Tổng công ty, theo đơn vị, theo TBA hay theo thiết bị?
3. Thay đổi cấu hình có lưu phiên bản, người thay đổi, thời điểm hiệu lực và lý do không?
4. Cấu hình mới áp dụng ngay hay từ một thời điểm xác định?
5. Có cơ chế kiểm tra cấu hình thiếu/sai trước khi kích hoạt không?
6. Khi cấu hình thay đổi, dữ liệu và cảnh báo lịch sử được diễn giải theo cấu hình tại thời điểm phát sinh như thế nào?

**Đầu ra BA nên chuẩn bị:** danh mục cấu hình; ma trận vai trò/quyền; business rules; quy trình phê duyệt/thay đổi cấu hình nếu có; tiêu chí kiểm tra cấu hình.

#### C. Nhóm vận hành giám sát

BA nên phân tách các hoạt động không đồng nhất sau:

- **Thu thập dữ liệu:** hệ thống tiếp nhận dữ liệu từ nguồn.
- **Kiểm tra chất lượng dữ liệu:** xác định dữ liệu hợp lệ, thiếu, trễ, trùng hoặc không đáng tin cậy.
- **Giám sát:** hiển thị giá trị/trạng thái và hỗ trợ người dùng theo dõi.
- **Đánh giá điều kiện:** đối chiếu dữ liệu với ngưỡng/quy tắc đã cấu hình.
- **Phát sinh cảnh báo:** tạo bản ghi cảnh báo khi điều kiện thỏa mãn.
- **Thông báo:** chuyển thông tin cảnh báo tới người nhận qua kênh được cấu hình.
- **Xử lý cảnh báo:** ghi nhận việc tiếp nhận, phân công, xử lý và kết quả nếu quy trình nghiệp vụ có quy định.
- **Báo cáo:** tổng hợp dữ liệu, trạng thái và lịch sử theo tiêu chí.

Không nên gộp “cảnh báo” và “thông báo” thành một khái niệm: cảnh báo là sự kiện/bản ghi nghiệp vụ; thông báo là cơ chế truyền thông tin tới người dùng. Việc người dùng đã nhận thông báo cũng không mặc nhiên chứng minh sự cố đã được xử lý.

### 16.4. Các điểm BA cần đặc biệt làm rõ

| Chủ đề | Vấn đề cần xác nhận | Lý do |
|---|---|---|
| Đồng bộ danh mục | Quy tắc tạo mới, cập nhật, ngừng sử dụng và xử lý trùng mã | Tránh sai lệch dữ liệu giữa các hệ thống |
| Kết nối thiết bị | Trạng thái kết nối, timeout, lỗi truyền và đồng bộ bù | Phân biệt mất dữ liệu với thiết bị không phát sinh dữ liệu |
| Chất lượng dữ liệu | Cách nhận biết dữ liệu thiếu, trễ, bất thường hoặc không hợp lệ | Tránh đưa dữ liệu không tin cậy vào đánh giá |
| Điểm đo | Mapping điểm đo–thiết bị–thông số–đơn vị đo | Tránh hiển thị sai đại lượng hoặc sai thiết bị |
| Ngưỡng cảnh báo | Nguồn phê duyệt, phạm vi áp dụng, phiên bản và thời điểm hiệu lực | Tránh cảnh báo sai hoặc không nhất quán |
| Cảnh báo lặp | Quy tắc gộp, duy trì, nhắc lại và kết thúc cảnh báo | Hạn chế nhiều cảnh báo cho cùng một tình trạng |
| Người nhận | Cách xác định người/nhóm nhận theo đơn vị, vai trò và ca trực | Bảo đảm thông tin đến đúng đầu mối |
| Xử lý cảnh báo | Trạng thái tiếp nhận, phân công, xử lý, đóng và lý do | Theo dõi được trách nhiệm và lịch sử |
| Báo cáo | Chỉ tiêu, bộ lọc, phạm vi dữ liệu, thời điểm chốt số liệu | Bảo đảm các đơn vị hiểu thống nhất số liệu |
| Điều khiển | Phạm vi điểm điều khiển, vai trò, phê duyệt, liên động và phản hồi | Đây là nghiệp vụ nhạy cảm, phải theo thiết kế/quy trình được phê duyệt |

### 16.5. Lưu ý riêng đối với quy trình điều khiển thiết bị

Phụ lục I có đề cập quy trình điều khiển thiết bị TBA phân phối. Ở góc độ BA, cần làm rõ yêu cầu hệ thống và trách nhiệm nghiệp vụ, không tự suy diễn logic thao tác thiết bị.

Cần xác nhận với đơn vị vận hành và hồ sơ thiết kế được duyệt:
- Danh mục thiết bị/điểm điều khiển thuộc phạm vi dự án.
- Vai trò được phép khởi tạo, phê duyệt và theo dõi yêu cầu.
- Điều kiện cho phép/từ chối theo quy trình vận hành đã ban hành.
- Cách ghi nhận kết quả gửi lệnh, phản hồi từ hệ thống/thiết bị và trạng thái thực tế.
- Cách xử lý timeout, mất kết nối, phản hồi không rõ ràng hoặc trạng thái không khớp.
- Yêu cầu lưu vết người thao tác, người phê duyệt, thời điểm, nội dung và kết quả.

**Điểm kiểm soát yêu cầu:** phải phân biệt “yêu cầu được tạo”, “đã được phê duyệt”, “lệnh đã gửi”, “có phản hồi” và “trạng thái thực tế đã được xác nhận”. Không coi việc gửi lệnh thành công là bằng chứng thiết bị đã thực hiện thành công.

### 16.6. Bộ sản phẩm BA nên tạo từ Phụ lục I

| STT | Sản phẩm | Nội dung |
|---:|---|---|
| 1 | Process Inventory | Danh mục quy trình, nhóm nghiệp vụ, mục tiêu và đầu mối |
| 2 | BPMN/Activity Diagram | Luồng nghiệp vụ, vai trò, điểm quyết định và ngoại lệ |
| 3 | Actor & Permission Matrix | Vai trò tham gia và quyền theo từng bước |
| 4 | Business Rules Catalog | Quy tắc đồng bộ, cấu hình, cảnh báo, thông báo và điều khiển |
| 5 | Data/Integration Mapping | Nguồn dữ liệu, trường dữ liệu, mã định danh và chiều đồng bộ |
| 6 | Exception Catalog | Lỗi kết nối, lỗi dữ liệu, lỗi cấu hình và cách xử lý nghiệp vụ |
| 7 | RTM | Truy vết quy trình/yêu cầu đến chức năng, test và nghiệm thu |

### 16.7. Kết luận BA từ Phụ lục I

Phụ lục I cho thấy phạm vi nghiệp vụ không chỉ là xem dashboard. Hệ thống bao gồm chuỗi công việc từ thiết lập dữ liệu và kết nối, cấu hình giám sát, đến thu thập, theo dõi, cảnh báo, thông báo, báo cáo và điều khiển trong phạm vi được duyệt.

Khi tiếp tục phân tích, BA nên ưu tiên xác nhận ba lớp:

1. **Đầu vào:** danh mục chuẩn, thiết bị/điểm đo, nguồn dữ liệu và trạng thái kết nối.
2. **Xử lý nghiệp vụ:** cấu hình, kiểm tra chất lượng, đánh giá ngưỡng, phát cảnh báo và phân quyền.
3. **Đầu ra/trách nhiệm:** màn hình, thông báo, báo cáo, lịch sử và trách nhiệm xử lý/điều khiển.

Các câu hỏi và đầu ra nêu trong phần này là hướng phân tích BA cần xác nhận với chủ đầu tư/đơn vị nghiệp vụ; không được xem là yêu cầu đã được phê duyệt nếu chưa có căn cứ trong hồ sơ chính thức.

## 17. Nhật ký cập nhật

| Phiên bản | Nội dung |
|---|---|
| 1.0 | Tổng hợp thông tin dự án và phân tích định hướng BA từ thuyết minh BCKTKT và nội dung trao đổi |
| 1.1 | Bổ sung phân tích Phụ lục I: nhóm quy trình, điểm cần làm rõ và sản phẩm BA đề xuất |

## 18. Phân tích Phụ lục II – Mô tả yêu cầu người sử dụng nghiệp vụ

> **Phạm vi:** Phần này tổng hợp Phụ lục II theo góc độ Business Analyst (BA). Nội dung gồm nhận diện phạm vi, nhóm tác nhân, luồng nghiệp vụ, điểm cần xác nhận và sản phẩm phân tích đề xuất. Các nhận định/đề xuất BA không thay thế yêu cầu chính thức hoặc quyết định của đơn vị nghiệp vụ.

### 18.1. Vai trò của Phụ lục II trong bộ hồ sơ

Phụ lục II mô tả yêu cầu người sử dụng nghiệp vụ đối với phần mềm. Tài liệu giúp BA hiểu người dùng cần thực hiện những nghiệp vụ gì, các nhóm chức năng phục vụ hoạt động nào và cách các nghiệp vụ liên kết với nhau.

Phụ lục có bốn phần chính:

| Phần | Nội dung | Giá trị sử dụng đối với BA |
|---|---|---|
| I | Thiết lập nền tảng và cấu hình giám sát | Xác định dữ liệu nền, người dùng, thiết bị, điểm đo và cấu hình |
| II | Vận hành thu thập dữ liệu, giám sát và xử lý cảnh báo | Xác định luồng vận hành chính và kết quả hệ thống cần cung cấp |
| III | Theo dõi sau vận hành, phân tích và khai thác dữ liệu | Xác định tra cứu, báo cáo, tích hợp, Mobile và điều khiển |
| IV | Mô tả cách thức triển khai chi tiết các luồng nghiệp vụ | Hiểu trình tự phối hợp giữa người dùng, hệ thống và nguồn dữ liệu |

Tài liệu ghi nhận nội dung điều khiển thiết bị tại TBA phân phối được bổ sung với nhóm UC256–UC265; nội dung dự đoán nhiệt độ bằng AI được loại khỏi phạm vi. BA cần dùng đúng phiên bản hồ sơ đã được thống nhất khi lập baseline yêu cầu.

### 18.2. Phân tích Phần I – Thiết lập nền tảng và cấu hình giám sát

Nhóm nghiệp vụ này chuẩn bị điều kiện để hệ thống có thể thu thập và giám sát dữ liệu.

| Nhóm nghiệp vụ | Nội dung cần quản lý | Trọng tâm phân tích BA |
|---|---|---|
| Quản trị người dùng | Tài khoản, vai trò, nhân viên, phân hệ | Vai trò, phạm vi dữ liệu, vòng đời tài khoản |
| Cấu hình cảnh báo dùng chung | Loại cảnh báo, kênh gửi, người nhận | Quy tắc kích hoạt, nhóm nhận và cấu hình theo phạm vi |
| Đồng bộ danh mục | Dữ liệu từ HRMS, AD, OMS, PMIS và nguồn liên quan | Nguồn dữ liệu chủ, mapping, tần suất và xử lý sai lệch |
| Quản lý thiết bị thu thập | Thiết bị/kênh thu thập tại TBA 110 kV và TBA phân phối | Quan hệ thiết bị – gateway – TBA – điểm đo |
| Cấu hình giám sát nhiệt độ | Điểm đo, chu kỳ, ngưỡng và người nhận cảnh báo | Đơn vị đo, phạm vi áp dụng, phiên bản cấu hình |
| Cấu hình giám sát TBA phân phối | Thông số, thiết bị, ngưỡng, cảnh báo | Chuẩn hóa thông số theo loại thiết bị và TBA |
| Cấu hình giám sát ắc quy | Thiết bị, nhóm thông số, ngưỡng | Cấu trúc pin/chuỗi, đơn vị và chất lượng dữ liệu |

**Nhận định BA:** dữ liệu nền phải được chuẩn hóa và liên kết nhất quán. Cần phân biệt thiết bị điện, thiết bị thu thập, điểm đo và thông số đo; không nên coi đây là cùng một đối tượng dữ liệu.

Các câu hỏi cần xác nhận:
- Hệ thống nào là nguồn chính thức cho từng danh mục?
- Mã TBA, thiết bị và điểm đo được quản lý theo quy tắc nào?
- Khi thay đổi đơn vị quản lý hoặc thay thế thiết bị, lịch sử được liên kết ra sao?
- Cấu hình được áp dụng theo cấp toàn hệ thống, đơn vị, TBA, loại thiết bị hay điểm đo?
- Quy tắc ưu tiên giữa cấu hình cấp cha và cấp chi tiết là gì?
- Ai được tạo, sửa, phê duyệt và kích hoạt cấu hình?

### 18.3. Phân tích Phần II – Thu thập dữ liệu, giám sát và cảnh báo

Đây là nhóm nghiệp vụ vận hành cốt lõi. Có thể phân rã thành các hoạt động sau:

1. **Tiếp nhận dữ liệu:** nhận dữ liệu từ thiết bị, gateway hoặc hệ thống nguồn.
2. **Kiểm tra dữ liệu:** kiểm tra cấu trúc, nguồn gửi, timestamp, tính đầy đủ và chất lượng.
3. **Chuẩn hóa và lưu trữ:** quy đổi/mapping theo danh mục và lưu dữ liệu theo thiết kế.
4. **Đánh giá trạng thái:** đối chiếu dữ liệu với cấu hình và quy tắc nghiệp vụ đã được phê duyệt.
5. **Hiển thị:** cập nhật dashboard, danh sách, biểu đồ, sơ đồ hoặc màn hình chi tiết.
6. **Phát sinh cảnh báo:** tạo bản ghi khi điều kiện cảnh báo được thỏa mãn.
7. **Gửi thông báo:** chuyển thông tin đến người nhận theo cấu hình.
8. **Lưu lịch sử và báo cáo:** hỗ trợ tra cứu, đối soát và khai thác dữ liệu.

| Nhóm nghiệp vụ | Nội dung BA cần xác định |
|---|---|
| Thu thập nhiệt độ TBA 110 kV | Nguồn dữ liệu, điểm đo, chu kỳ, timestamp, chất lượng và trạng thái kết nối |
| Thu thập dữ liệu ắc quy | Cấu trúc pin/chuỗi, nhóm thông số, đơn vị, dữ liệu thiếu hoặc bất thường |
| Thu thập dữ liệu TBA phân phối | Loại TBA/thiết bị, danh mục thông số và nguồn dữ liệu |
| Theo dõi dữ liệu SCADA/OCC | Phạm vi tín hiệu, nguồn chịu trách nhiệm và quy tắc đồng bộ |
| Kiểm tra tín hiệu/end-to-end | Giá trị tham chiếu, sai lệch chấp nhận và cách ghi nhận kết quả |
| Giám sát trực tuyến | Bộ lọc, cách hiển thị, phạm vi dữ liệu theo quyền và độ mới dữ liệu |
| Cảnh báo/thông báo | Điều kiện phát sinh, mức độ, người nhận, kênh gửi và lịch sử |

**Cần phân biệt rõ các tình huống dữ liệu:**
- Không có dữ liệu mới.
- Thiết bị hoặc kênh truyền mất kết nối.
- Dữ liệu đến muộn hoặc trùng lặp.
- Dữ liệu sai định dạng/không hợp lệ.
- Dữ liệu hợp lệ nhưng vượt ngưỡng nghiệp vụ.

Không nên gộp các tình huống này thành một trạng thái “lỗi” duy nhất vì nguyên nhân và cách xử lý có thể khác nhau.

### 18.4. Phân tích Phần III – Khai thác dữ liệu và nghiệp vụ sau vận hành

| Nhóm | Nội dung | Câu hỏi BA trọng tâm |
|---|---|---|
| Tra cứu lịch sử | Lịch sử cảnh báo, sự kiện và dữ liệu giám sát | Bộ lọc, phân quyền, thời gian lưu và cách xuất dữ liệu |
| Báo cáo | Báo cáo thống kê theo thiết bị/TBA/đơn vị/thời gian | Công thức, chỉ tiêu, kỳ chốt số liệu và mẫu báo cáo |
| Nhật ký | Nhật ký hoạt động, đồng bộ và thao tác | Sự kiện nào phải lưu, ai được xem và thời hạn lưu |
| API/tích hợp | Chia sẻ dữ liệu giám sát, cảnh báo, lịch sử và báo cáo | Hệ thống nhận, chiều trao đổi, xác thực và giới hạn truy cập |
| Mobile App | Nhận thông báo và tra cứu trên thiết bị di động | Phạm vi chức năng, quyền và tính nhất quán với Web |
| Điều khiển TBA phân phối | Nghiệp vụ điều khiển theo phạm vi được duyệt | Ủy quyền, phê duyệt, kiểm soát, phản hồi và lưu vết |

Tài liệu xác định nghiệp vụ điều khiển thiết bị tại TBA phân phối là nội dung được bổ sung. Phạm vi này cần được quản lý riêng, không suy rộng sang TBA 110 kV hoặc các điểm thuộc phạm vi SCADA/OCC nếu hồ sơ không quy định.

### 18.5. Phân tích Phần IV – Luồng nghiệp vụ tổng thể

Có thể nhóm các bước mô tả trong Phần IV thành chuỗi tổng quan:

| Nhóm bước | Nội dung |
|---|---|
| B1 | Đăng nhập và kiểm tra quyền |
| B2 | Đồng bộ, chuẩn hóa dữ liệu danh mục |
| B3 | Cấu hình thiết bị/kênh thu thập |
| B4 | Cấu hình giám sát và ngưỡng |
| B5 | Thu thập dữ liệu định kỳ/theo yêu cầu |
| B6 | Xác thực, tiếp nhận và xử lý bản tin |
| B7 | Giám sát qua dashboard, danh sách, sơ đồ và bản đồ |
| B8 | Xem chi tiết, phân tích và tra cứu |
| B9 | Phát sinh cảnh báo, gửi thông báo và theo dõi xử lý |
| B10 | Đối soát, báo cáo và khai thác liên thông |

Chuỗi này là cách nhóm để hỗ trợ BA đọc và mô hình hóa; khi xây BPMN chính thức cần giữ đúng tên bước, điều kiện rẽ nhánh và vai trò trong lưu đồ gốc.

### 18.6. Nhóm tác nhân và trách nhiệm cần mô hình hóa

| Nhóm tác nhân | Trách nhiệm nghiệp vụ cần làm rõ |
|---|---|
| Quản trị hệ thống | Quản lý tài khoản, vai trò, danh mục, cấu hình và đồng bộ |
| Cán bộ quản lý kỹ thuật cấp PC | Theo dõi dữ liệu thuộc phạm vi đơn vị và thực hiện cấu hình được phân quyền |
| Cán bộ Xí nghiệp Cao thế | Theo dõi dữ liệu TBA 110 kV, nhiệt độ và ắc quy |
| Cán bộ đội quản lý lưới điện khu vực | Theo dõi TBA phân phối, thông số và cảnh báo |
| Cán bộ vận hành được ủy quyền | Thực hiện nghiệp vụ thuộc phạm vi được giao |
| Người phê duyệt | Phê duyệt/từ chối yêu cầu trong trường hợp quy trình yêu cầu |
| Hệ thống | Đồng bộ, xử lý dữ liệu, đánh giá điều kiện, phát cảnh báo và ghi nhật ký |
| Thiết bị/gateway/hệ thống nguồn | Cung cấp dữ liệu hoặc phản hồi trạng thái theo interface |

BA cần tách **quyền chức năng** khỏi **phạm vi dữ liệu**. Ví dụ, quyền xem cảnh báo không đồng nghĩa người dùng được xem cảnh báo của mọi đơn vị. Cần lập ma trận vai trò × chức năng × phạm vi tổ chức/TBA × kênh Web/Mobile.

### 18.7. Phân tích chuyên sâu các chủ đề nghiệp vụ

#### A. Đồng bộ và quản lý dữ liệu nền

- Xác định nguồn dữ liệu chủ cho tổ chức, nhân sự, TBA, thiết bị và danh mục liên quan.
- Quy định xử lý tạo mới, cập nhật, ngừng hiệu lực, trùng mã và thiếu quan hệ tham chiếu.
- Làm rõ đồng bộ toàn phần/đồng bộ thay đổi, lịch chạy, retry và đồng bộ bù.
- Ghi nhận lịch sử đồng bộ, số bản ghi thành công/thất bại và nguyên nhân.

#### B. Cấu hình giám sát

- Phân biệt cấu hình kết nối, thiết bị, điểm đo, thông số, chu kỳ, ngưỡng và thông báo.
- Làm rõ quyền sửa cấu hình và yêu cầu phê duyệt nếu có.
- Lưu phiên bản, người thay đổi, thời điểm hiệu lực và lý do thay đổi.
- Xác định cách xử lý khi cấu hình thiếu, sai đơn vị hoặc không tương thích thiết bị.
- Làm rõ việc thay đổi cấu hình ảnh hưởng thế nào đến việc giải thích dữ liệu/cảnh báo lịch sử.

#### C. Cảnh báo và thông báo

Không đồng nhất các khái niệm:

| Khái niệm | Định nghĩa làm việc cho BA |
|---|---|
| Điều kiện cảnh báo | Quy tắc xác định khi nào phát sinh bất thường |
| Cảnh báo | Bản ghi/sự kiện nghiệp vụ do hệ thống tạo ra |
| Thông báo | Thông tin được chuyển đến người dùng qua một kênh |
| Tiếp nhận | Người dùng ghi nhận đã nhận/trông thấy cảnh báo |
| Xử lý | Hoạt động nghiệp vụ được thực hiện để kiểm tra/khắc phục |
| Đóng cảnh báo | Kết thúc vòng đời cảnh báo theo quy tắc được thống nhất |

Cần xác nhận trạng thái, vai trò được phép chuyển trạng thái, lý do bắt buộc, cơ chế nhắc lại/gộp cảnh báo và cách liên kết cảnh báo với sự cố. Việc đã gửi hoặc đã nhận thông báo không chứng minh bất thường đã được khắc phục.

#### D. Điều khiển thiết bị tại TBA phân phối

Đây là nghiệp vụ cần phân tích và kiểm soát riêng. BA cần làm rõ:
- Danh mục thiết bị/điểm điều khiển được phê duyệt thuộc phạm vi.
- Vai trò được khởi tạo, phê duyệt, theo dõi và tra cứu.
- Điều kiện cho phép/từ chối theo quy trình vận hành do đơn vị có thẩm quyền ban hành.
- Trạng thái yêu cầu, kết quả gửi, phản hồi và trạng thái thực tế được xác nhận.
- Cách xử lý timeout, mất kết nối, phản hồi không rõ ràng hoặc trạng thái không khớp.
- Yêu cầu lưu vết đầy đủ người thực hiện, người phê duyệt, thời điểm, nội dung và kết quả.

Ở mức mô hình yêu cầu, cần phân biệt: **yêu cầu được tạo → chờ/đã phê duyệt hoặc từ chối → đang xử lý → có kết quả phản hồi → trạng thái thực tế được xác nhận**. Đây là khung phân tích đề xuất; trạng thái và quy tắc chính thức phải theo hồ sơ thiết kế/quy trình được duyệt và xác nhận bởi chuyên gia vận hành. BA không tự đặt logic thao tác thiết bị.

### 18.8. Danh sách vấn đề cần xác nhận

| STT | Chủ đề | Câu hỏi cần xác nhận | Mức độ |
|---:|---|---|---|
| 1 | Nguồn dữ liệu | Hệ thống nào là nguồn chuẩn cho từng danh mục? | Cao |
| 2 | Phân quyền | Phạm vi quyền theo vai trò, đơn vị, TBA hay kết hợp? | Cao |
| 3 | Đồng bộ | Xử lý lỗi, trùng, thiếu và dữ liệu đến muộn như thế nào? | Cao |
| 4 | Ngưỡng | Quy tắc kế thừa/ưu tiên cấu hình giữa các cấp là gì? | Cao |
| 5 | Chất lượng dữ liệu | Định nghĩa dữ liệu hợp lệ, cũ, thiếu và bất thường? | Cao |
| 6 | Cảnh báo | Cảnh báo, thông báo và sự cố có quan hệ thế nào? | Cao |
| 7 | Vòng đời cảnh báo | Ai tiếp nhận, phân công, xử lý và đóng? | Cao |
| 8 | Báo cáo | Công thức, chỉ tiêu, mẫu và kỳ chốt số liệu? | Trung bình |
| 9 | API | Hệ thống nhận, chiều trao đổi và quyền truy cập? | Cao |
| 10 | Mobile | Chức năng nào có trên App và khác Web ở điểm nào? | Trung bình |
| 11 | Điều khiển | Trạng thái, phê duyệt, phản hồi và xử lý ngoại lệ đã được đặc tả đầy đủ chưa? | Rất cao |
| 12 | Nghiệm thu | Mỗi yêu cầu có tiêu chí và dữ liệu kiểm thử tương ứng chưa? | Cao |

### 18.9. Các điểm cần đối chiếu giữa các phụ lục

1. Đối chiếu tên và mã Use Case được dẫn trong Phụ lục II với danh sách Phụ lục IV; không tự suy luận mã bị thiếu hoặc mã trùng.
2. Đối chiếu tên vai trò giữa Phụ lục II, ma trận phân quyền và các Use Case để xác định vai trò độc lập hay tên gọi khác nhau.
3. Đối chiếu phạm vi thiết bị/TBA giữa Phụ lục II, Phụ lục III và Phụ lục IV, đặc biệt với nghiệp vụ điều khiển.
4. Đối chiếu trường dữ liệu, trạng thái, ngưỡng và công thức báo cáo với Phụ lục V, VII và IX.
5. Đối chiếu tiêu chí nghiệm thu và bằng chứng kiểm thử với Phụ lục X.
6. Xác nhận phiên bản Phụ lục II đang dùng là phiên bản baseline, bao gồm các nội dung được bổ sung/loại bỏ trong các lần hiệu chỉnh.

### 18.10. Sản phẩm BA nên xây dựng từ Phụ lục II

| STT | Sản phẩm | Nội dung chính |
|---:|---|---|
| 1 | Business Process Inventory | Danh sách nhóm quy trình, mục tiêu, đầu vào/đầu ra |
| 2 | BPMN/Activity Diagram | Luồng tổng thể, vai trò, điểm quyết định và ngoại lệ |
| 3 | Actor & Permission Matrix | Vai trò, quyền chức năng và phạm vi dữ liệu |
| 4 | Functional Requirement List | Yêu cầu chức năng được chuẩn hóa và đánh mã |
| 5 | Use Case Specification | Tiền điều kiện, kích hoạt, luồng chính, luồng thay thế, hậu điều kiện |
| 6 | Business Rules Catalog | Quy tắc đồng bộ, cấu hình, cảnh báo, phân quyền và điều khiển |
| 7 | Data Dictionary | Định nghĩa trường, kiểu dữ liệu, đơn vị, nguồn và quy tắc |
| 8 | Integration Mapping | Hệ thống nguồn/đích, mapping và chiều trao đổi |
| 9 | Alert Lifecycle | Trạng thái, vai trò và quy tắc xử lý cảnh báo |
| 10 | Control Request Lifecycle | Trạng thái yêu cầu, phê duyệt, phản hồi và lưu vết |
| 11 | RTM | Truy vết yêu cầu – Use Case – chức năng – kiểm thử – nghiệm thu |
| 12 | UAT Scenarios | Kịch bản theo vai trò, dữ liệu, luồng chính và ngoại lệ |

### 18.11. Thứ tự ưu tiên nghiên cứu

1. **Nắm nghiệp vụ:** đọc Phần I, II và IV; lập process inventory và sơ đồ tổng quan.
2. **Nắm yêu cầu chức năng:** phân tích từng nhóm nghiệp vụ, actor, đầu vào/đầu ra, luồng thay thế và ngoại lệ.
3. **Nắm dữ liệu/tích hợp:** đối chiếu danh mục, điểm đo, nguồn dữ liệu và interface.
4. **Nắm kiểm soát:** phân quyền, cảnh báo, nhật ký và điều khiển.
5. **Truy vết/nghiệm thu:** đối chiếu Phụ lục III, IV và X để bảo đảm yêu cầu có thể kiểm thử.

### 18.12. Kết luận BA từ Phụ lục II

Phụ lục II cho thấy hệ thống có phạm vi rộng hơn việc thu thập và hiển thị dữ liệu. Các nhóm nghiệp vụ bao gồm quản trị nền tảng, đồng bộ danh mục, cấu hình giám sát, thu thập dữ liệu, giám sát trực tuyến, cảnh báo, báo cáo, tích hợp, Mobile và điều khiển thiết bị trong phạm vi được duyệt.

Ba lớp BA cần nắm xuyên suốt:

- **Đầu vào:** người dùng, danh mục, thiết bị/điểm đo, nguồn dữ liệu và cấu hình.
- **Xử lý:** đồng bộ, kiểm tra chất lượng, đánh giá điều kiện, phân quyền và quản lý trạng thái.
- **Đầu ra:** màn hình, cảnh báo/thông báo, báo cáo, API, lịch sử và bằng chứng kiểm soát.

Các câu hỏi và sản phẩm nêu trên là đề xuất phân tích để xác nhận với chủ đầu tư/đơn vị nghiệp vụ; không mặc nhiên là yêu cầu đã được phê duyệt.

## 19. Nhật ký cập nhật

| Phiên bản | Nội dung |
|---|---|
| 1.0 | Tổng hợp thông tin dự án và phân tích định hướng BA từ thuyết minh BCKTKT và nội dung trao đổi |
| 1.1 | Bổ sung phân tích Phụ lục I: nhóm quy trình, điểm cần làm rõ và sản phẩm BA đề xuất |
| 1.2 | Bổ sung phân tích Phụ lục II: cấu trúc yêu cầu người dùng, nhóm nghiệp vụ, tác nhân, vấn đề cần xác nhận và sản phẩm BA |


## 20. Phân tích Phụ lục III – Bảng sắp xếp thứ tự ưu tiên các yêu cầu chức năng

### 20.1. Thông tin và vai trò của Phụ lục III

Phụ lục III có tên **“Bảng sắp xếp thứ tự ưu tiên các yêu cầu chức năng (người sử dụng)”**, phiên bản 10/2026, có ghi nhận việc chỉnh sửa theo ý kiến thẩm định tại các mốc 14/9, 06/10, 13/10 và 15/10/2026.

Phụ lục này liệt kê **265 yêu cầu chức năng**, mã yêu cầu được sử dụng để liên kết với Phụ lục IV và bảng Use Case trong dự toán. Đây là tài liệu quan trọng để BA quản lý danh mục yêu cầu, thứ tự triển khai và truy vết sang thiết kế, kiểm thử, nghiệm thu.

### 20.2. Thống kê tổng quan

| Tiêu chí | Số lượng |
|---|---:|
| Tổng số yêu cầu chức năng | 265 |
| M1 | 167 |
| M2 | 97 |
| M3 | 1 |
| Phân loại Input | 127 |
| Phân loại Output | 138 |

Theo cách thể hiện trong Phụ lục IV, cả 265 yêu cầu đều được đánh dấu là yêu cầu thuộc phạm vi bắt buộc (BMT = B). Vì vậy, cần phân biệt rõ **phạm vi yêu cầu** với **thứ tự ưu tiên**: M1/M2/M3 là thứ tự triển khai, kiểm thử và nghiệm thu, không tự động có nghĩa là loại bỏ yêu cầu khỏi phạm vi.
### 20.3. Ý nghĩa các mức ưu tiên

- **M1:** nhóm cần được triển khai trước khi chạy thí điểm. Bao gồm các năng lực nền tảng và vận hành cốt lõi như truy cập, phân quyền, danh mục, thu thập dữ liệu, giám sát, cảnh báo và kiểm thử xuyên suốt.
- **M2:** nhóm cần hoàn thành trước khi kết thúc giai đoạn thí điểm. Nội dung gồm một số chức năng thống kê dashboard, dữ liệu SCADA, báo cáo, chia sẻ API, lịch sử cảnh báo trên Mobile và điều khiển thiết bị.
- **M3:** nhóm ưu tiên sau cùng; trong bảng hiện có một yêu cầu là báo cáo thống kê lệnh điều khiển.

**Lưu ý BA:** không diễn giải M2/M3 thành “ngoài phạm vi” hoặc “không cần nghiệm thu”. Cần xác nhận kế hoạch phát hành, mốc nghiệm thu và tiêu chí hoàn thành tương ứng với từng mức ưu tiên.

### 20.4. Cấu trúc nhóm yêu cầu

Phụ lục III tổ chức yêu cầu theo hai nền tảng chính:

**A. Web – 13 nhóm chức năng**

1. Quản lý truy cập.
2. Quản lý vai trò/người dùng.
3. Danh mục dùng chung.
4. Quản lý thiết bị/kênh thu thập.
5. Giám sát nhiệt độ và ắc quy tại TBA 110kV.
6. Thu thập dữ liệu.
7. Kiểm tra tín hiệu nhiệt độ/tem thời gian và kiểm thử xuyên suốt.
8. Kết quả giám sát.
9. Lịch sử cảnh báo/sự cố.
10. Báo cáo thống kê.
11. Cảnh báo/thông báo.
12. Tích hợp với các hệ thống dùng chung EVNNPC.
13. Điều khiển thiết bị tại TBA phân phối.

**B. Mobile – 2 nhóm chức năng**

1. Cảnh báo/thông báo phục vụ giám sát tại TBA 110kV.
2. Lịch sử cảnh báo/sự cố.

Khi lập danh mục yêu cầu, nên giữ nguyên mã và tên gốc của từng yêu cầu; có thể bổ sung các cột nền tảng, phân hệ, actor, mức ưu tiên, loại Input/Output và liên kết Use Case để thuận tiện quản lý.

### 20.5. Các năng lực chức năng chính được thể hiện

**Quản trị và danh mục**
- Đăng nhập một lần (SSO/OIDC) liên kết với AD.
- Quản lý vai trò, module, tài khoản và gán vai trò.
- Đồng bộ thông tin nhân sự từ HRMS; quản lý nhật ký hoạt động và cấu hình thông báo.
- Đồng bộ danh mục từ HRMS, PMIS, OMS; quản lý danh mục đơn vị, TBA và thiết bị.

**Thiết bị, cấu hình và thu thập dữ liệu**
- Quản lý thiết bị/kênh thu thập tại TBA 110kV và TBA phân phối.
- Cấu hình và theo dõi tình trạng kết nối thiết bị.
- Cấu hình ngưỡng giám sát nhiệt độ theo các cấp hệ thống, đơn vị, TBA, loại thiết bị, thiết bị và điểm đo.
- Với ngưỡng nhiệt độ TBA phân phối, tài liệu nêu thứ tự ưu tiên cấu hình: TBA → đơn vị → hệ thống.
- Giám sát ắc quy theo các nhóm chỉ tiêu được liệt kê trong tài liệu như điện áp cell, điện áp giàn, dòng điện giàn, điện trở kết nối, điện trở trong, nhiệt độ ắc quy và nhiệt độ phòng.
- Thu thập dữ liệu ắc quy và dữ liệu TBA phân phối; các tín hiệu đo được nêu gồm nhiệt độ đầu cực hạ áp, ATM đầu pha, máy biến áp, đầu cực cao áp, FCO, dòng điện tổng, dòng trung tính MBA, điện áp pha/dây, hệ số công suất tổng, dòng nhánh và hệ số công suất nhánh.
- Theo dõi dữ liệu LBS/Recloser từ OCC/SCADA.
- Kiểm tra xuyên suốt giá trị đo và tem thời gian.

**Giám sát, cảnh báo và khai thác dữ liệu**
- Hiển thị dashboard, biểu đồ, sơ đồ một sợi, bản đồ eMap và dữ liệu hiện tại/lịch sử.
- Các nhóm cảnh báo bao gồm nhiệt độ/thiết bị/môi trường tại TBA 110kV, mất kết nối, chỉ tiêu ắc quy, nhiệt độ TBA phân phối, máy biến áp, quá tải, mất cân bằng pha, mất điện, hệ số công suất thấp, điện áp cao/thấp, trạng thái thiết bị và kết nối.
- Có các báo cáo về giám sát nhiệt độ, ắc quy, TBA phân phối, cảnh báo và hiệu quả hoạt động thiết bị/TBA.
- Chia sẻ API đối với dữ liệu giám sát nhiệt độ, ắc quy, cảnh báo, MBA, ảnh/vị trí eMap, báo cáo, nhật ký; tài liệu cũng nêu dữ liệu SCADA DataDiOT và đồng bộ sự kiện SCADA.

**Mobile**
- Danh sách/chi tiết cảnh báo, bộ lọc, liên kết mở nội dung liên quan, xác nhận đã xem/tiếp nhận (ACK), ghi chú và đồng bộ với Web.
- Một số yêu cầu mô tả lấy 20 bản ghi mỗi lần và lưu cache 50 bản ghi gần nhất khi offline. BA cần giữ nguyên điều kiện cụ thể của từng yêu cầu, không khái quát thành một quy tắc áp dụng cho toàn bộ Mobile.

### 20.6. Nhóm điều khiển thiết bị tại TBA phân phối – UC256 đến UC265

Phụ lục III bổ sung nhóm yêu cầu điều khiển thiết bị tại TBA phân phối, gồm các nội dung được gắn mã UC256–UC265:

| Mã UC | Nội dung khái quát |
|---|---|
| UC256 | Quản lý danh mục điểm điều khiển; gắn TBA, thiết bị, loại điểm, địa chỉ lệnh và điểm phản hồi; điểm điều khiển ở trạng thái chưa xác thực cho đến khi được kiểm tra thực địa |
| UC257 | Phân quyền và phê duyệt điều khiển theo người dùng, phạm vi, loại điều khiển, vai trò và thời hạn; có yêu cầu ngăn người dùng tự phê duyệt |
| UC258 | Điều khiển bật/tắt chiếu sáng |
| UC259 | Điều khiển quạt làm mát MBA với các chế độ được mô tả trong yêu cầu |
| UC260 | Điều khiển đóng/mở ATM tổng; có yêu cầu phê duyệt, MFA, cờ trạng thái công tác, timeout và phản hồi sau lệnh |
| UC261 | Điều khiển đóng/mở tụ bù; có yêu cầu liên động |
| UC262 | Cấu hình quy tắc/điều kiện liên động; quản lý phiên bản, phê duyệt và kiểm thử |
| UC263 | Theo dõi trạng thái lệnh và nhật ký không được sửa đổi |
| UC264 | Báo cáo thống kê lệnh điều khiển |
| UC265 | Tiếp nhận phản hồi lệnh và trạng thái điểm điều khiển |

**Điều kiện phạm vi quan trọng:** nhóm UC256–UC265 chỉ được kích hoạt sau khi các điểm điều khiển đã được kiểm tra/xác thực tại hiện trường và quy tắc liên động được phê duyệt. Đây là điều kiện cần được thể hiện thành điều kiện sẵn sàng triển khai/nghiệm thu, không chỉ là ghi chú giao diện.

Phụ lục phân biệt nhóm điều khiển tại TBA phân phối với giám sát LBS/Recloser thuộc OCC/SCADA. BA cần làm rõ ranh giới hệ thống, quyền sở hữu lệnh và trách nhiệm phản hồi giữa các hệ thống liên quan.

Đối với phân tích yêu cầu, cần quản lý vòng đời lệnh ở mức trạng thái nghiệp vụ: tạo yêu cầu → chờ phê duyệt (nếu áp dụng) → được cho phép → đang xử lý → thành công/thất bại/hết hạn. Đây là **mô hình phân tích đề xuất**, không khẳng định là bộ trạng thái nguyên văn đã được phê duyệt trong tài liệu. Cần phân biệt rõ lệnh đã gửi, thiết bị đã phản hồi và trạng thái thực tế đã được xác nhận. Nội dung BA chỉ tập trung vào yêu cầu phân quyền, phê duyệt, liên động, phản hồi, nhật ký và tiêu chí nghiệm thu; không thay thế quy trình vận hành thiết bị chuyên ngành.

### 20.7. Nhận định BA và các điểm cần xác nhận

1. **Phạm vi và ưu tiên:** xác nhận mốc hoàn thành/kiểm thử/nghiệm thu của M1, M2, M3; bảo đảm không hiểu ưu tiên là loại trừ phạm vi.
2. **Nguồn dữ liệu chuẩn:** xác định hệ thống nguồn (source of truth) cho từng danh mục và quy tắc xử lý khi dữ liệu giữa HRMS, PMIS, OMS và hệ thống đích khác nhau.
3. **Đồng bộ dữ liệu:** làm rõ lịch đồng bộ, đồng bộ tăng/đầy đủ, retry, xử lý bản ghi trùng, dữ liệu thiếu và cơ chế bù dữ liệu.
4. **Phân quyền:** tách quyền chức năng (được dùng module/thao tác nào) khỏi phạm vi dữ liệu (được xem/quản lý đơn vị, TBA, thiết bị nào).
5. **Cấu hình ngưỡng:** xác nhận thứ tự ưu tiên cấu hình, cơ chế kế thừa, ghi đè, hiệu lực theo thời gian và lưu vết thay đổi.
6. **Chất lượng dữ liệu:** thống nhất cách phân biệt dữ liệu hợp lệ, bất thường, đến muộn, trùng lặp, thiếu dữ liệu và mất kết nối; làm rõ cách xử lý tem thời gian.
7. **Cảnh báo và sự cố:** phân biệt phát sinh cảnh báo, gửi thông báo, người dùng ACK, ghi nhận xử lý và đóng sự cố; xác định vai trò được thực hiện từng bước.
8. **Mobile offline:** xác nhận phạm vi dữ liệu cache, thời gian lưu, cách đồng bộ lại, xử lý xung đột và hành vi khi người dùng ghi chú/ACK lúc mất mạng.
9. **API và tích hợp:** xác định hệ thống tiêu thụ, chiều dữ liệu, cơ chế xác thực/ủy quyền, giới hạn truy cập, phiên bản API và xử lý lỗi.
10. **Điều khiển:** xác nhận danh sách điểm điều khiển đủ điều kiện, thẩm quyền/phê duyệt, nguyên tắc chống tự phê duyệt, điều kiện liên động, timeout, phản hồi, trạng thái xác nhận và nhật ký kiểm toán.
11. **Tiêu chí nghiệm thu:** mỗi yêu cầu cần có điều kiện tiền đề, dữ liệu kiểm thử, kết quả mong đợi và bằng chứng nghiệm thu tương ứng.

### 20.8. Lưu ý khi quản lý và truy vết yêu cầu

- Giữ nguyên mã yêu cầu và mã UC, kể cả khi thứ tự trình bày trong tài liệu không tăng dần. Nhóm UC256–UC265 được trình bày trước nhóm 215–255; khi chuẩn hóa danh mục có thể sắp xếp để dễ đọc nhưng không đổi mã gốc.
- Một số yêu cầu có tên gần giống nhau giữa Web và Mobile hoặc giữa các nhóm nghiệp vụ. Không gộp chỉ dựa trên tên; cần kiểm tra actor, nền tảng, điều kiện, đầu vào/đầu ra và tiêu chí nghiệm thu.
- Không suy luận chiều tích hợp API chỉ từ nhãn Input/Output. Cần đối chiếu mô tả chi tiết và tài liệu tích hợp.
- Cần đối chiếu UC83 giữa Phụ lục II, III và IV để xác định đây là nội dung bị thiếu trong bản trích xuất hay vấn đề đánh số/tham chiếu.
- Cần rà soát sự nhất quán của tên vai trò (ví dụ nhân sự kỹ thuật PC, nhân viên kỹ thuật, người vận hành được ủy quyền) và phạm vi thiết bị/đơn vị mà vai trò được phép truy cập.
- Các điểm nêu trên là vấn đề BA cần xác nhận qua đối chiếu tài liệu và làm việc với chủ đầu tư/đơn vị nghiệp vụ; không tự ý sửa nội dung gốc của yêu cầu.

### 20.9. Sản phẩm BA nên tạo từ Phụ lục III

| Sản phẩm | Nội dung chính |
|---|---|
| Functional Requirement List | Danh mục 265 yêu cầu, mã, mô tả, nền tảng, phân hệ, Input/Output, M1/M2/M3 |
| Requirement Catalogue | Actor, tiền điều kiện, luồng chính, ngoại lệ, quy tắc và tiêu chí nghiệm thu |
| RTM | Liên kết yêu cầu Phụ lục III với quy trình Phụ lục I, yêu cầu người dùng Phụ lục II, UC Phụ lục IV, thiết kế và test case |
| Business Rules Catalog | Quy tắc phân quyền, đồng bộ, ngưỡng, cảnh báo, ACK, liên động và trạng thái lệnh |
| Data Dictionary | Danh mục, thiết bị, điểm đo, đơn vị đo, dữ liệu đo, cảnh báo và trạng thái |
| Integration Specification | Nguồn/đích, mapping, tần suất, xác thực, lỗi và cơ chế đồng bộ |
| Permission Matrix | Vai trò × chức năng × phạm vi dữ liệu |
| UAT/Test Scenarios | Kịch bản theo mức ưu tiên, luồng bình thường, ngoại lệ và điều kiện nghiệm thu |
| Control Command Lifecycle | Trạng thái nghiệp vụ, vai trò, phê duyệt, phản hồi và audit log của yêu cầu điều khiển |

### 20.10. Kết luận BA từ Phụ lục III

Phụ lục III là cơ sở để quản lý 265 yêu cầu chức năng theo mức ưu tiên và nền tảng Web/Mobile. Giá trị chính đối với BA là biến bảng yêu cầu thành danh mục có thể truy vết, phân rã thành Use Case, quy tắc nghiệp vụ, dữ liệu, tích hợp và kịch bản kiểm thử.

Ba điểm cần kiểm soát xuyên suốt là: **(1)** không nhầm mức ưu tiên với phạm vi bắt buộc; **(2)** giữ nguyên mã yêu cầu để truy vết giữa các phụ lục; **(3)** quản lý riêng điều kiện sẵn sàng và kiểm soát đối với nhóm điều khiển UC256–UC265.

Các nhận định và sản phẩm BA đề xuất trong mục này là nội dung phân tích, cần được xác nhận với các bên liên quan; chúng không tự động trở thành yêu cầu đã được phê duyệt.



## 22. Phân tích Phụ lục IV – Bảng chuyển đổi yêu cầu chức năng sang Use Case và phân loại độ phức tạp

### 22.1. Thông tin chung và cách hiểu tài liệu

Phụ lục IV phiên bản 10/2026 (hiệu chỉnh theo ý kiến thẩm định ngày 14/9, 06/10, 13/10 và 15/10/2026) chuyển các yêu cầu chức năng thành các trường hợp sử dụng (Use Case – UC), mô tả tác nhân chính, các giao dịch (Transaction), phân loại BMT và độ phức tạp.

- Tổng số: **265 UC**.
- Đơn giản: **45 UC**; Trung bình: **138 UC**; Phức tạp: **82 UC**.
- Tiêu chí độ phức tạp theo số giao dịch: Đơn giản ≤ 3; Trung bình 4–7; Phức tạp > 7.
- Bảng phân loại BMT của các UC trong phụ lục đều ghi **B**.
- Phân hệ Web có UC 1–214 và nhóm UC 256–265; phân hệ App có UC 215–255. Cách đánh số này cần được giữ nguyên khi truy vết, không tự sắp xếp lại hoặc cấp mã mới.

**Lưu ý:** Phân loại BMT và phân loại độ phức tạp là hai trường thông tin khác nhau. Không được suy luận rằng UC “Đơn giản” có thể bỏ qua, hoặc UC có ít giao dịch thì không cần đặc tả ngoại lệ, bảo mật và tiêu chí nghiệm thu.

### 22.2. Cấu trúc Use Case theo phân hệ

**A. Phân hệ Web**

1. **Quản lý truy cập hệ thống:** đăng nhập SSO EVNNPC qua OIDC/liên kết AD và đăng xuất.
2. **Quản trị phân quyền, người dùng:** quản lý người dùng, vai trò và quyền truy cập.
3. **Quản lý danh mục dùng chung:** khai thác, đồng bộ các danh mục phục vụ nghiệp vụ.
4. **Quản lý thiết bị/kênh thu thập dữ liệu:** quản lý thiết bị thu thập, kênh và điểm đo tại TBA 110 kV và TBA phân phối.
5. **Dịch vụ giám sát nhiệt độ và trạng thái ắc quy tại TBA 110 kV:** cấu hình phạm vi giám sát, ngưỡng, chu kỳ và thông tin theo dõi.
6. **Thu thập dữ liệu:** đồng bộ dữ liệu nhiệt độ, thu thập dữ liệu ắc quy và dữ liệu tại TBA phân phối.
7. **Kiểm tra tín hiệu đo nhiệt độ và timestamp (Test end-to-end):** kiểm tra xuyên suốt dữ liệu tại TBA 110 kV, dữ liệu ắc quy và TBA phân phối.
8. **Thông tin kết quả giám sát:** hiển thị kết quả giám sát nhiệt độ 110 kV, TBA phân phối và ắc quy.
9. **Lịch sử cảnh báo, sự cố:** tra cứu lịch sử theo các nhóm nhiệt độ 110 kV, ắc quy và TBA phân phối.
10. **Báo cáo thống kê:** báo cáo giám sát nhiệt độ 110 kV, ắc quy và TBA phân phối.
11. **Cảnh báo, thông báo:** phát và hiển thị cảnh báo trên website theo nhóm đối tượng giám sát.
12. **Tích hợp với các hệ thống phần mềm dùng chung EVNNPC:** các API chia sẻ dữ liệu giám sát, cảnh báo, báo cáo, log và tích hợp dữ liệu/sự kiện SCADA.
13. **Điều khiển thiết bị tại TBA phân phối:** nhóm UC256–UC265, gồm danh mục điểm điều khiển, ủy quyền/phê duyệt, điều khiển các nhóm thiết bị, quy tắc liên động, nhật ký, báo cáo và tiếp nhận phản hồi.

**B. Phân hệ App**

1. Gửi cảnh báo, thông báo giám sát tại TBA 110 kV và TBA phân phối, bao gồm các nhóm nhiệt độ, ắc quy và trạng thái.
2. Lịch sử cảnh báo, sự cố theo nhóm giám sát nhiệt độ 110 kV, ắc quy và TBA phân phối.

Phụ lục nêu rõ 35 UC ứng dụng di động (UC221–UC255) được viết lại giao dịch theo đặc thù mobile: tải danh sách từng phần, lưu đệm ngoại tuyến, mở chi tiết từ thông báo đẩy bằng deep link và xác nhận ACK đồng bộ với Web. Các UC này dùng chung 03 màn hình lịch sử tại Phụ lục VIII, khác nhau theo bộ lọc loại cảnh báo và quy tắc cảnh báo; tài liệu phân loại lại nhóm này xuống Trung bình (5 giao dịch).

### 22.3. Những nội dung nghiệp vụ quan trọng rút ra từ các UC

**1. Truy cập và phân quyền**
- Đăng nhập sử dụng SSO EVNNPC; hệ thống chuyển tới máy chủ định danh, nhận mã ủy quyền, đổi token và kiểm tra trạng thái tài khoản, vai trò, phạm vi.
- Tác nhân được mô tả theo nhiều nhóm: người dùng NPC/PC, người dùng có vai trò quản lý, quản trị hệ thống và người dùng PC được ủy quyền.
- BA cần mô hình hóa cả quyền chức năng và phạm vi dữ liệu theo đơn vị/TBA; không chỉ lập danh sách vai trò chung.

**2. Danh mục, thiết bị và cấu hình thu thập**
- Các UC bao quát quản lý thiết bị/kênh thu thập, điểm đo, trạng thái kết nối, chu kỳ đồng bộ và cấu hình theo phạm vi.
- Cần làm rõ quan hệ dữ liệu: đơn vị – TBA – thiết bị – kênh – điểm đo; mã định danh và quy tắc đồng bộ với hệ thống nguồn.
- Cần đặc tả riêng các tình huống thiết bị chưa cấu hình, ngừng hoạt động, mất kết nối, dữ liệu đến trễ hoặc không hợp lệ.

**3. Thu thập và kiểm thử end-to-end**
- Phụ lục có nhóm UC riêng cho đồng bộ nhiệt độ TBA 110 kV, thu thập dữ liệu ắc quy, thu thập dữ liệu TBA phân phối và kiểm tra end-to-end giá trị đo/timestamp.
- Đây là căn cứ để BA xác định các điểm kiểm soát: nguồn dữ liệu, thời điểm đo, thời điểm nhận, đơn vị đo, chất lượng dữ liệu, trạng thái xử lý và khả năng đối soát.
- Không nên đồng nhất “đã nhận bản tin” với “dữ liệu hợp lệ” hoặc “đã hiển thị trên màn hình”.

**4. Giám sát và cảnh báo**
- Kết quả giám sát được thể hiện qua dashboard, danh sách, sơ đồ 1 sợi/eMap, bản đồ và thông tin chi tiết.
- Lịch sử cảnh báo được chia theo nhóm đối tượng và loại cảnh báo; một số UC mobile cho phép lọc theo thời gian, TBA, mức độ, trạng thái xử lý, mở chi tiết qua deep link, ACK và ghi chú.
- Cần phân biệt rõ: điều kiện phát sinh cảnh báo, bản ghi cảnh báo, thông báo gửi tới người dùng, ACK tiếp nhận và trạng thái xử lý/đóng cảnh báo.
- Các quy tắc cảnh báo mã AR được dẫn chiếu sang Phụ lục IX, mục II.7; không tự xây dựng ngưỡng hoặc công thức cảnh báo chỉ dựa trên tên UC.

**5. Báo cáo và tích hợp**
- UC báo cáo bao gồm các nhóm giám sát nhiệt độ, ắc quy và TBA phân phối.
- Nhóm tích hợp gồm API chia sẻ dữ liệu giám sát, cảnh báo, trạng thái thiết bị, MBA, ảnh eMap/vị trí thiết bị, báo cáo, log, dữ liệu SCADA qua DataDiOT và sự kiện vận hành SCADA.
- Cần đặc tả theo từng API: bên cung cấp/bên tiêu thụ, dữ liệu, chiều trao đổi, xác thực/ủy quyền, tần suất, giới hạn, mã lỗi, timeout, retry, logging và tiêu chí nghiệm thu. Tên UC “cấu hình API” chưa đủ để thay thế đặc tả hợp đồng API.

**6. Nhóm điều khiển thiết bị tại TBA phân phối (UC256–UC265)**
- UC256: quản lý danh mục điểm điều khiển, địa chỉ lệnh và điểm phản hồi; trạng thái ban đầu “Chưa kiểm định”, chỉ chuyển sang trạng thái cho phép sau khi có thông tin kiểm định tại hiện trường.
- UC257: quản lý ủy quyền theo người dùng, phạm vi, loại lệnh, vai trò thực hiện/phê duyệt và thời hạn; tài liệu nêu nguyên tắc không tự phê duyệt lệnh của chính mình.
- UC258–UC261: các nhóm chức năng điều khiển đèn chiếu sáng, quạt làm mát MBA, ATM tổng và dàn tụ bù.
- UC262: quản lý quy tắc liên động, phiên bản, phê duyệt và chạy thử.
- UC263–UC264: theo dõi trạng thái, nhật ký và báo cáo lệnh điều khiển.
- UC265: tiếp nhận phản hồi từ gateway, đối chiếu lệnh và cập nhật trạng thái lệnh/điểm điều khiển.

Đối với BA, cần mô hình hóa vòng đời yêu cầu/lệnh và trạng thái phản hồi; phân biệt yêu cầu được tạo, được phê duyệt, được gửi, thiết bị phản hồi và trạng thái thực tế được xác nhận. Cần làm rõ quyền hạn, phạm vi, điều kiện cho phép, cơ chế chặn, hết hạn, hủy, lỗi và lưu vết. Đây là phân tích yêu cầu phần mềm và kiểm soát an toàn ở mức nghiệp vụ, không phải hướng dẫn thao tác thiết bị ngoài hiện trường.

### 22.4. Các điểm hiệu chỉnh và lưu ý được chính Phụ lục IV nêu

- Bổ sung nhóm XIII “Điều khiển thiết bị tại TBA phân phối” gồm UC256–UC265 để khép kín phạm vi tín hiệu điều khiển đã nêu trong Thuyết minh; đánh số tiếp theo nhằm giữ nguyên mã UC đã truy vết ở các tài liệu khác.
- Viết lại giao dịch của 35 UC mobile (UC221–UC255) theo đặc thù ứng dụng di động và phân loại lại độ phức tạp.
- Phân biệt các cặp/nhóm UC có mô tả gần giống hoặc trùng lặp: UC38, UC42; UC115, UC118, UC119; UC147, UC155; UC146, UC176.
- Tài liệu nêu các sửa lỗi sao chép ở UC105, UC106, UC118, UC119 và mô tả UC42; đồng thời sửa lỗi chính tả và đánh số giao dịch UC146, UC176.
- Quy tắc cảnh báo mã AR được dẫn chiếu tới Phụ lục IX, mục II.7.
- Truy vết UC – màn hình – API – đối tượng dữ liệu – kịch bản kiểm thử – chi phí được dẫn chiếu tới Phụ lục X.

### 22.5. Nhận xét BA và các điểm cần xác nhận

Các nội dung dưới đây là nhận xét phân tích từ bảng UC, không phải kết luận rằng tài liệu đã quy định đầy đủ:

1. **Tác nhân và quyền:** Chuẩn hóa tên vai trò NPC/PC, người quản lý, quản trị hệ thống, người thực hiện và người phê duyệt; xác định quyền theo đơn vị/TBA và quyền xem/sửa/ACK/đóng/xuất dữ liệu.
2. **Đặc tả giao dịch:** Bổ sung tiền điều kiện, hậu điều kiện, luồng thay thế, ngoại lệ, thông báo lỗi và dữ liệu đầu vào/đầu ra cho các UC quan trọng. Một số mô tả hiện mới liệt kê thao tác chính.
3. **Đồng bộ và chất lượng dữ liệu:** Xác định nguồn chuẩn, khóa định danh, xử lý trùng, thiếu, sai đơn vị, dữ liệu đến muộn, mất kết nối, đồng bộ bù và đối soát.
4. **Ngưỡng và quy tắc cảnh báo:** Đối chiếu từng UC với mã AR ở Phụ lục IX; xác nhận điều kiện phát sinh/kết thúc, mức độ, chống lặp, thời gian duy trì, người nhận và cách xử lý.
5. **Cảnh báo trên Web và App:** Làm rõ trạng thái ACK/đóng có dùng chung giữa hai nền tảng không; xử lý xung đột cập nhật và đồng bộ khi thiết bị di động ngoại tuyến.
6. **API:** Phân biệt API cấu hình/kiểm tra kết nối với API nghiệp vụ thực sự; cần có schema, ví dụ dữ liệu, bảo mật, giới hạn, retry và tiêu chí kiểm thử.
7. **Phân loại độ phức tạp:** Kiểm tra tính nhất quán giữa số giao dịch ghi trong UC và nhãn Đơn giản/Trung bình/Phức tạp; đồng thời xem xét các luồng ngoại lệ và tích hợp có thể chưa phản ánh hết độ phức tạp.
8. **Nhóm điều khiển:** Cần tiêu chí nghiệm thu độc lập cho điểm điều khiển, quyền/phê duyệt, quy tắc liên động, phản hồi, nhật ký và kiểm soát phiên bản. Chỉ đưa vào vận hành khi các điều kiện kiểm định và phê duyệt liên quan đã được xác nhận bởi đơn vị có thẩm quyền.
9. **Kiểm tra nhất quán nội dung:** Rà soát UC220 vì phần mô tả chi tiết có chỗ nhắc “cảnh báo trạng thái TBA 110 kV” trong UC thuộc TBA phân phối; đối chiếu UC245, UC247, UC249, UC251, UC253, UC255 với các UC mobile cùng nhóm để xác nhận giao dịch rút gọn có chủ đích hay còn thiếu bước chi tiết.
10. **Truy vết xuyên tài liệu:** Đối chiếu từng UC với Phụ lục III (yêu cầu chức năng), Phụ lục VIII (màn hình), Phụ lục IX (quy tắc cảnh báo/thiết kế Web) và Phụ lục X (RTM, kiểm thử, chi phí); giữ nguyên mã UC kể cả khi sắp xếp lại thứ tự trình bày.

### 22.6. Sản phẩm BA nên lập từ Phụ lục IV

- Use Case Catalogue: mã UC, tên, phân hệ, nhóm chức năng, tác nhân, độ phức tạp, BMT và trạng thái đặc tả.
- Use Case Specification cho các luồng trọng yếu, có tiền/hậu điều kiện, luồng chính, luồng thay thế, ngoại lệ và dữ liệu.
- Actor & Permission Matrix: vai trò, quyền chức năng và phạm vi dữ liệu.
- Business Rules Catalogue: quy tắc cấu hình, thu thập, chất lượng dữ liệu, cảnh báo, ACK và điều kiện điều khiển.
- Data Dictionary và Data Mapping: danh mục, điểm đo, bản tin, cảnh báo, log, trạng thái và dữ liệu tích hợp.
- API/Integration Specification: hợp đồng API và kịch bản lỗi.
- Alert Lifecycle và Control Command Lifecycle: vòng đời cảnh báo và vòng đời yêu cầu/lệnh/phản hồi.
- RTM: liên kết yêu cầu Phụ lục III ↔ UC Phụ lục IV ↔ màn hình Phụ lục VIII/IX ↔ API ↔ dữ liệu ↔ test case ↔ chi phí Phụ lục X.
- UAT/Test Scenario: kiểm thử luồng chính, phân quyền, dữ liệu bất thường, mất kết nối, đồng bộ, cảnh báo, mobile offline và các điều kiện kiểm soát đối với nhóm UC điều khiển.

### 22.7. Kết luận dành cho BA

Phụ lục IV là cầu nối giữa danh sách yêu cầu chức năng và phạm vi có thể đặc tả/kiểm thử/nghiệm thu. Giá trị chính không chỉ nằm ở 265 mã UC, mà ở việc xác định tác nhân, chuỗi giao dịch và độ phức tạp. Khi triển khai phân tích chi tiết, cần ưu tiên các luồng xuyên suốt thu thập – kiểm tra dữ liệu – giám sát – cảnh báo – xử lý – báo cáo/tích hợp; đồng thời quản lý riêng nhóm UC256–UC265 do có yêu cầu về ủy quyền, phê duyệt, liên động, phản hồi và nhật ký.

Các điểm nhận xét và sản phẩm BA đề xuất trong mục này cần được xác nhận với chủ đầu tư, đơn vị nghiệp vụ và đơn vị kỹ thuật; không tự động thay thế yêu cầu đã được phê duyệt trong hồ sơ.

## 23. Phân tích Phụ lục V – Thiết kế cơ sở dữ liệu

### 23.1. Vai trò và phạm vi của phụ lục

Phụ lục V mô tả thiết kế dữ liệu làm cơ sở triển khai, quản lý, vận hành và nghiệm thu phần mềm. Dưới góc độ BA, tài liệu này giúp xác định các đối tượng nghiệp vụ được quản lý, quan hệ giữa chúng, vòng đời dữ liệu và các yêu cầu về chất lượng, lưu trữ, truy vết.

Các nội dung cần được đọc cùng:
- Phụ lục I: quy trình nghiệp vụ.
- Phụ lục II: yêu cầu người sử dụng.
- Phụ lục III: danh sách yêu cầu chức năng và mức ưu tiên.
- Phụ lục IV: Use Case và giao dịch.
- Phụ lục VII: thiết kế tích hợp/API.
- Phụ lục IX: giao diện Web, từ điển dữ liệu và quy tắc cảnh báo.
- Phụ lục X: ma trận truy vết và nghiệm thu.

**Lưu ý:** Tên bảng/trường và mô hình dưới đây được tổng hợp theo nội dung Phụ lục V đã phân tích. Khi lập Data Dictionary/ERD chính thức, cần đối chiếu nguyên bản sơ đồ, bảng đặc tả và DDL; không tự xem tên minh họa hoặc nhận xét BA là thay đổi thiết kế đã phê duyệt.

### 23.2. Nguyên tắc và kiến trúc lưu trữ

Phụ lục đề cập các nguyên tắc chính:
- Tách dữ liệu danh mục/cấu hình, dữ liệu đo, cảnh báo/sự cố, nhật ký và dữ liệu điều khiển theo mục đích sử dụng.
- Bảo đảm định danh, quan hệ tham chiếu và tính toàn vẹn dữ liệu.
- Lưu vết nguồn phát sinh và các mốc thời gian liên quan.
- Hỗ trợ dữ liệu khối lượng lớn, phân vùng và mở rộng lưu trữ.
- Bảo đảm phân quyền, mã hóa, sao lưu và khả năng phục hồi.

Các nhóm thành phần lưu trữ được mô tả gồm:

| Thành phần | Nhóm dữ liệu/giá trị sử dụng |
|---|---|
| CSDL quan hệ | Danh mục, người dùng, phân quyền, cấu hình, cảnh báo, sự cố, nhật ký và dữ liệu giao dịch |
| Kho dữ liệu chuỗi thời gian/bản tin | Bản tin thô, dữ liệu đo và payload có khối lượng lớn |
| Cache | Phiên, danh mục hoặc trạng thái truy cập thường xuyên |
| Hàng đợi sự kiện | Trung chuyển bản tin, sự kiện, cảnh báo và tác vụ đồng bộ |
| Object/File Storage | Ảnh, tệp eMap, báo cáo, tệp đính kèm và bản sao lưu |

Với dữ liệu tệp, cần phân biệt nội dung tệp với metadata tham chiếu trong CSDL, ví dụ định danh, vị trí lưu, định dạng, dung lượng và checksum.

### 23.3. Các nhóm dữ liệu nghiệp vụ

| Nhóm dữ liệu | Bảng/đối tượng tiêu biểu được đề cập | Ý nghĩa nghiệp vụ |
|---|---|---|
| Người dùng và phân quyền | SYS_USER, SYS_ROLE, SYS_PERMISSION | Tài khoản, vai trò và quyền |
| Danh mục tổ chức/tài sản | SYS_ORG_UNIT, MD_STATION, MD_TRANSFORMER, MD_DEVICE | Đơn vị, TBA, MBA và thiết bị |
| Điểm đo | MD_MEASURE_POINT | Định nghĩa tín hiệu/điểm đo |
| Cấu hình | CFG_THRESHOLD, CFG_ALERT_RULE | Ngưỡng và quy tắc cảnh báo |
| Thu thập và dữ liệu đo | RAW_MESSAGE, TS_MEASUREMENT | Bản tin nguồn và giá trị đo đã xử lý |
| Cảnh báo/sự cố | ALM_ALERT, ALM_ALERT_HISTORY, ALM_INCIDENT | Cảnh báo, lịch sử trạng thái và quá trình xử lý || Thông báo | ALM_NOTIFICATION, DEV_PUSH_TOKEN | Thông báo và thông tin phục vụ push |
| Tích hợp | CFG_INTEGRATION, CFG_SYNC_JOB, API_LOG | Cấu hình kết nối, tác vụ đồng bộ và nhật ký API |
| Sự kiện SCADA | SCADA_EVENT | Sự kiện nhận từ nguồn SCADA theo phạm vi |
| Kiểm thử E2E | E2E_TEST_SESSION, E2E_TEST_RESULT | Phiên kiểm thử và kết quả đối soát |
| Điều khiển | CTL_CONTROL_POINT, CTL_AUTHORIZATION, CTL_INTERLOCK_RULE, CTL_COMMAND, CTL_COMMAND_LOG | Điểm điều khiển, ủy quyền, quy tắc, lệnh và nhật ký |

Danh sách này là chỉ mục nhóm đối tượng để BA tra cứu; cần xác nhận tên vật lý, trường, khóa và quan hệ theo bản thiết kế chi tiết.

### 23.4. Quan hệ dữ liệu nghiệp vụ cần hiểu

Chuỗi quan hệ khái niệm:

**Đơn vị quản lý → TBA → MBA/thiết bị → kênh/điểm đo → bản tin/dữ liệu đo → kết quả giám sát/cảnh báo → lịch sử xử lý/báo cáo.**

Ngoài chuỗi chính còn có các quan hệ:
- Người dùng – vai trò – quyền – phạm vi đơn vị/TBA.
- Thiết bị – kênh thu thập – điểm đo – cấu hình thu thập.
- Điểm đo/đối tượng giám sát – ngưỡng – quy tắc cảnh báo – phiên bản hiệu lực.
- Cảnh báo – thông báo – người nhận – lịch sử ACK/xử lý.
- Hệ thống nguồn – cấu hình tích hợp – tác vụ đồng bộ – nhật ký giao dịch.
- Điểm điều khiển – ủy quyền – quy tắc liên động – lệnh – phản hồi – nhật ký.

BA cần xác nhận cardinality và vòng đời của từng quan hệ, ví dụ một thiết bị có nhiều điểm đo hay không; khi thay thiết bị/cảm biến thì lịch sử dữ liệu cũ được liên kết thế nào; cấu hình ngưỡng có kế thừa theo cấp hay không.

### 23.5. Quy tắc dữ liệu quan trọng

Các nguyên tắc nghiệp vụ/kỹ thuật cần đưa vào Data Dictionary và Business Rules Catalog:

1. **Định danh và toàn vẹn:** xác định khóa nghiệp vụ, khóa kỹ thuật, khóa ngoại và quy tắc chống trùng.
2. **Dấu thời gian:** phân biệt thời điểm thiết bị đo với thời điểm hệ thống nhận dữ liệu; thống nhất quy tắc lưu UTC và xử lý múi giờ nguồn.
3. **Chất lượng dữ liệu:** phân biệt dữ liệu hợp lệ, thiếu, trễ, trùng, ngoài dải, sai đơn vị và mất kết nối; không tự động coi giá trị vượt ngưỡng là dữ liệu lỗi.
4. **Lịch sử:** dữ liệu đo, cảnh báo, sự cố và audit cần có chính sách lưu giữ/truy vết phù hợp; xác định rõ trường hợp được hiệu chỉnh và người thực hiện.
5. **Cấu hình có phiên bản:** thay đổi ngưỡng/quy tắc cần lưu phiên bản, thời điểm hiệu lực, người thay đổi và phê duyệt nếu quy định.
6. **Tệp đính kèm:** quản lý metadata, quyền truy cập, định dạng, dung lượng và kiểm tra toàn vẹn.
7. **Đồng bộ:** xác định nguồn chuẩn, khóa đối chiếu, cơ chế idempotency, retry, đồng bộ bù và xử lý xung đột.
8. **Nhật ký:** ghi nhận người/tác nhân, thời điểm, đối tượng, hành động, kết quả và mã tương quan khi phù hợp.

Đặc biệt, với dữ liệu đo, cần tách tối thiểu:
- `measured_at`: thời điểm phép đo được tạo tại nguồn.
- `received_at`: thời điểm hệ thống tiếp nhận.

Hai mốc này hỗ trợ đánh giá độ trễ, dữ liệu đến muộn và kiểm thử end-to-end; không nên dùng thay thế cho nhau.

### 23.6. Dung lượng, hiệu năng và lưu trữ

Các giả định định lượng được nêu trong phần phân tích Phụ lục V:

| Chỉ tiêu | Giá trị tham chiếu |
|---|---:|
| Tốc độ dữ liệu đo trung bình | Khoảng 7.389 giá trị/giây |
| Số bản ghi đo/ngày | Khoảng 638,4 triệu |
| Dung lượng dữ liệu đo gốc/năm sau nén | Khoảng 2,10 TB |
| Tổng dung lượng năm thứ 5 cho một bản sao | Khoảng 7,55 TB |

Cơ cấu bản ghi/ngày được nêu:
- Nhiệt độ TBA 110 kV: khoảng 38,4 triệu.
- Ắc quy TBA 110 kV: khoảng 24 triệu.
- TBA phân phối: khoảng 576 triệu.

Thiết kế lưu trữ có đề cập phân vùng dữ liệu chuỗi thời gian theo tháng và khả năng chia nhỏ theo đơn vị/trạm khi cần.

**Góc nhìn BA/kiểm thử:** Đây là giả định thiết kế cần kiểm chứng bằng dữ liệu mẫu và thử tải. Cần làm rõ cách tính bản ghi, kích thước trung bình, hệ số nén, thời gian lưu online/archive, dung lượng bản sao dự phòng và mức tăng trưởng theo năm. Không lấy riêng số liệu dung lượng để kết luận hệ thống đã đáp ứng hiệu năng.

### 23.7. Sao lưu, phục hồi và an toàn dữ liệu

Các chỉ tiêu được tổng hợp từ Phụ lục V:

| Chỉ tiêu | Yêu cầu tham chiếu |
|---|---|
| RPO CSDL quan hệ | ≤ 15 phút |
| RPO dữ liệu chuỗi thời gian | ≤ 1 giờ |
| RTO | ≤ 4 giờ |
| Sao lưu toàn bộ | Hằng tuần |
| Sao lưu gia tăng | Hằng ngày |
| Thời gian lưu backup | 4 tuần |
| Kiểm thử phục hồi | 6 tháng/lần |

Các nội dung an toàn được đề cập gồm phân tách tài khoản quản trị/ứng dụng/báo cáo/tích hợp, mã hóa kết nối, mã hóa bản sao lưu và quản lý bí mật ngoài mã nguồn.

BA cần chuyển các yêu cầu này thành tiêu chí nghiệm thu có thể kiểm chứng: phạm vi dữ liệu, kịch bản sự cố, cách đo RPO/RTO, bằng chứng khôi phục và trách nhiệm phê duyệt kết quả.

### 23.8. Kiểm thử End-to-End và chất lượng dữ liệu

Phụ lục nêu các tiêu chí dung sai tham chiếu cho một số loại tín hiệu:

| Loại tín hiệu | Dung sai/tiêu chí tham chiếu |
|---|---|
| Nhiệt độ | ±2°C hoặc ±2% giá trị đo, lấy giá trị lớn hơn |
| Điện áp hạ thế | ±1% |
| Dòng điện | ±2% khi đáp ứng điều kiện áp dụng |
| Hệ số công suất | ±0,02 |
| Điện áp ắc quy | ±0,5% |
| Nội trở/điện trở kết nối ắc quy | ±5% |
| Tín hiệu trạng thái số | Đúng 100% lần thử |
| Timestamp | Sai số không quá 2 giây |
| Độ trễ tiếp nhận TBA phân phối | ≤ 60 giây |
| Độ trễ tiếp nhận TBA 110 kV | ≤ 120 giây |

Kết quả kiểm thử được tổ chức theo phiên kiểm thử và kết quả chi tiết (ví dụ E2E_TEST_SESSION, E2E_TEST_RESULT).

BA cần xác nhận với đơn vị kỹ thuật/đo lường: điều kiện thiết bị chuẩn, cách xác định giá trị tham chiếu, cách tính dung sai, số lần thử, cách xử lý mẫu không hợp lệ và bằng chứng nghiệm thu. Các con số trên là tiêu chí trong tài liệu, không phải hướng dẫn thao tác tại hiện trường.

### 23.9. Nhóm dữ liệu điều khiển

Phụ lục bổ sung nhóm đối tượng dữ liệu phục vụ quản lý điều khiển tại TBA phân phối, gồm:
- Điểm điều khiển và thông tin ánh xạ điểm lệnh/điểm phản hồi.
- Thông tin ủy quyền và phạm vi quyền.
- Quy tắc liên động và phiên bản.
- Cờ/trạng thái liên quan đến điều kiện công tác.
- Lệnh điều khiển, trạng thái và kết quả.
- Nhật ký lệnh và phản hồi.

Máy trạng thái được mô tả ở mức khái quát gồm các trạng thái như DRAFT, PENDING_APPROVAL, APPROVED, SELECTED, EXECUTING và các trạng thái kết thúc SUCCESS, FAILED, TIMEOUT, CANCELLED, REJECTED.

BA cần đối chiếu chính xác điều kiện chuyển trạng thái, vai trò được phép, dữ liệu phản hồi, timeout, hủy/từ chối và tính bất biến của nhật ký với Use Case Phụ lục IV. Phải phân biệt “lệnh đã gửi”, “thiết bị đã phản hồi” và “trạng thái thực tế được xác nhận”. Nội dung này chỉ phục vụ đặc tả và kiểm soát phần mềm; các điều kiện vận hành phải do đơn vị có thẩm quyền xác nhận.

### 23.10. Nhận xét BA và các điểm cần xác nhận

1. **Data Dictionary:** Chuẩn hóa tên logic/tên vật lý, mô tả, kiểu dữ liệu, độ dài, đơn vị đo, nullable, default, PK/FK, unique và quy tắc kiểm tra.
2. **ERD:** Xác nhận cardinality, quan hệ nhiều-nhiều, lịch sử hiệu lực và cách xử lý khi danh mục nguồn thay đổi.
3. **Nguồn dữ liệu chuẩn:** Lập bảng nguồn chuẩn cho tổ chức, TBA, MBA, thiết bị, điểm đo, người dùng và dữ liệu đo.
4. **Định danh điểm đo:** Xác định quy tắc mã hóa và ánh xạ giữa thiết bị hiện trường, gateway, SCADA và phần mềm.
5. **Chất lượng dữ liệu:** Chuẩn hóa mã chất lượng và phân biệt mất kết nối, không có dữ liệu, dữ liệu trễ, dữ liệu sai định dạng và giá trị bất thường.
6. **Ngưỡng/cảnh báo:** Đối chiếu cấu hình ngưỡng, phiên bản và phạm vi áp dụng với Phụ lục II, III, IV và IX.
7. **Cảnh báo/sự cố/thông báo:** Làm rõ quan hệ một-nhiều, người nhận, ACK, ghi chú, đóng cảnh báo và lưu lịch sử.
8. **Lưu trữ:** Xác nhận thời gian lưu từng loại dữ liệu, phân tầng online/archive, chính sách xóa/ẩn và khả năng truy xuất dữ liệu lịch sử.
9. **Tích hợp:** Đối chiếu bảng mapping, mã lỗi, retry, đồng bộ bù và nhật ký với Phụ lục VII.
10. **Điều khiển:** Kiểm tra tính nhất quán của CTL data model và máy trạng thái với UC256–UC265; xác định dữ liệu nào bắt buộc lưu vết.
11. **Dung lượng:** Xác minh công thức tính dung lượng, giả định tăng trưởng, nén, backup và bản sao dự phòng.
12. **Nghiệm thu:** Chuyển các yêu cầu dữ liệu, E2E, bảo mật, backup/restore và hiệu năng thành test case có đầu vào, bước kiểm tra và kết quả mong đợi.

### 23.11. Sản phẩm BA nên lập từ Phụ lục V

| Sản phẩm | Nội dung |
|---|---|
| Business Data Model | Đối tượng dữ liệu nghiệp vụ và quan hệ |
| Data Dictionary | Định nghĩa bảng/trường, kiểu, đơn vị, khóa và quy tắc |
| ERD | Quan hệ logic/vật lý và cardinality |
| Data Mapping | Mapping nguồn – đích, mã định danh và chuyển đổi |
| Data Quality Rules | Quy tắc hợp lệ, thiếu, trễ, trùng và bất thường |
| Data Lifecycle | Vòng đời, lưu giữ, archive và truy xuất |
| Alert Data Model | Quan hệ cảnh báo, thông báo, sự cố và lịch sử |
| Control Data Model | Điểm điều khiển, ủy quyền, lệnh, phản hồi và audit |
| NFR/Acceptance Matrix | Dung lượng, hiệu năng, RPO/RTO, backup/restore và E2E |
| RTM | Truy vết dữ liệu với yêu cầu, UC, API, màn hình và test case |

### 23.12. Kết luận BA từ Phụ lục V

Phụ lục V là nền tảng để hiểu cách hệ thống định danh, lưu trữ, liên kết, truy vết và bảo vệ dữ liệu. BA cần tập trung vào ba lớp: **danh mục/cấu hình** (đối tượng được quản lý và quy tắc áp dụng), **dữ liệu đo/cảnh báo** (nguồn, thời gian, chất lượng và vòng đời), và **dữ liệu điều khiển/nhật ký** (quyền, trạng thái, phản hồi và kiểm toán).

Các nhận xét BA trong mục này là nội dung phân tích cần xác nhận với chủ đầu tư, đơn vị nghiệp vụ, kiến trúc sư và DBA; không thay thế thiết kế dữ liệu đã được phê duyệt.

## 24. Phân tích Phụ lục VI – Khung giao diện và danh mục màn hình tổng thể

### 24.1. Vai trò và phạm vi của phụ lục

Phụ lục VI xác định khung giao diện chung, danh mục màn hình Web/Mobile, thành phần hiển thị, nguyên tắc tương tác và tiêu chí nghiệm thu giao diện cho phần mềm Thu thập, giám sát tình trạng vận hành lưới điện EVNNPC.

Tài liệu đóng vai trò cầu nối giữa yêu cầu chức năng/Use Case và thiết kế màn hình. Đây là khung tổng thể; cần đọc cùng:
- Phụ lục III: yêu cầu chức năng.
- Phụ lục IV: Use Case và giao dịch.
- Phụ lục V: thiết kế cơ sở dữ liệu.
- Phụ lục VIII: thiết kế chi tiết ứng dụng di động.
- Phụ lục IX: thiết kế chi tiết ứng dụng Web.
- Phụ lục X: ma trận truy vết, kiểm thử và nghiệm thu.

Khi đặc tả hoặc nghiệm thu, cần đối chiếu bản chi tiết tương ứng; không suy diễn các trường, quy tắc hay thao tác chưa được mô tả trong phụ lục chi tiết.

### 24.2. Nguyên tắc thiết kế giao diện

Phụ lục nêu các nguyên tắc chính:
1. Giao diện tiếng Việt, thuật ngữ thống nhất với nghiệp vụ điện lực.
2. Web hỗ trợ responsive trên máy tính và máy tính bảng; Mobile ưu tiên thông báo, tra cứu và xử lý cảnh báo.
3. Phân quyền theo vai trò và phạm vi đơn vị; phải kiểm tra ở cả giao diện và máy chủ/API.
4. Trạng thái bình thường/cảnh báo/sự cố cần thể hiện bằng màu sắc, biểu tượng và nhãn chữ, không chỉ dựa vào màu.
5. Danh sách hỗ trợ tìm kiếm, lọc, sắp xếp, phân trang và xuất dữ liệu theo quyền.
6. Biểu mẫu thể hiện trường bắt buộc, kiểm tra định dạng và xác nhận với thao tác có ảnh hưởng dữ liệu.
7. Dữ liệu giám sát phải thể hiện thời điểm cập nhật gần nhất, chất lượng và nguồn dữ liệu.

### 24.3. Khung giao diện Web chung

Khung giao diện được tổ chức thành sáu vùng:
- **Đầu trang:** logo, tên hệ thống, đơn vị, người dùng và thông báo; hỗ trợ truy cập hồ sơ/đăng xuất.
- **Điều hướng:** menu theo module và vai trò; ẩn/hiện theo quyền, hỗ trợ thu gọn.
- **Bộ lọc chung:** đơn vị, loại trạm, trạm và khoảng thời gian; duy trì điều kiện khi chuyển giữa các màn hình liên quan.
- **Vùng nội dung:** KPI, biểu đồ, bảng, eMap và thông tin chi tiết; có trạng thái Loading, Empty, Error và Stale.
- **Vùng cảnh báo:** mức độ, thời gian, đối tượng và trạng thái xử lý; ưu tiên cảnh báo nghiêm trọng.
- **Chân trang:** phiên bản, hỗ trợ và thời gian hệ thống.

### 24.4. Danh mục 20 màn hình Web

| Mã | Màn hình | Chức năng chính |
|---|---|---|
| WEB-01 | Đăng nhập/đăng xuất | Đăng nhập SSO EVNNPC |
| WEB-02 | Dashboard tổng thể | KPI, biểu đồ và drill-down |
| WEB-03 | Quản trị người dùng | Tra cứu, đồng bộ, khóa/mở và phân vai trò |
| WEB-04 | Vai trò và phân quyền | Thêm, sửa và gán quyền |
| WEB-05 | Danh mục đơn vị/TBA/MBA | Đồng bộ, tra cứu và xem lịch sử |
| WEB-06 | Danh mục thiết bị/kênh | Quản lý thiết bị, giao thức và kết nối |
| WEB-07 | Danh sách điểm đo | Cấu hình, kích hoạt và ánh xạ nguồn |
| WEB-08 | Cấu hình chu kỳ đồng bộ | Cấu hình, chạy thử và bật/tắt |
| WEB-09 | Cấu hình ngưỡng cảnh báo | Tạo phiên bản, duyệt và áp dụng |
| WEB-10 | Giám sát nhiệt độ TBA 110 kV | Giá trị, xu hướng, eMap và ảnh nhiệt |
| WEB-11 | Giám sát ắc quy TBA 110 kV | Điện áp, dòng, nội trở và nhiệt độ |
| WEB-12 | Giám sát TBA phân phối | Nhiệt độ, thông số điện, trạng thái và biểu đồ |
| WEB-13 | Giám sát SCADA OCC | Sự kiện, timestamp và nguồn |
| WEB-14 | Kiểm thử end-to-end | Phát lệnh kiểm thử, nhận dữ liệu và đối soát |
| WEB-15 | Cảnh báo đang hoạt động | Xác nhận, giao xử lý, ghi chú và đóng |
| WEB-16 | Lịch sử cảnh báo/sự cố | Tra cứu, timeline và xuất dữ liệu |
| WEB-17 | Báo cáo thống kê | Xem trước, xuất và lưu tham số |
| WEB-18 | Cấu hình API/tích hợp | Kiểm tra kết nối, bật/tắt và xem log |
| WEB-19 | Nhật ký hệ thống | Tra cứu, đối soát và xuất |
| WEB-20 | Điều khiển thiết bị TBA phân phối | Ủy quyền, liên động, thực hiện lệnh và phê duyệt |

Các màn hình cần đặc biệt chú ý:
- WEB-01 sử dụng SSO qua OIDC; không mặc định có biểu mẫu nhập mật khẩu riêng.
- WEB-02 là điểm vào tổng quan, cần làm rõ KPI, bộ lọc và quy tắc drill-down.
- WEB-10, WEB-11, WEB-12 là các màn hình giám sát nghiệp vụ trọng tâm.
- WEB-15 và WEB-16 phục vụ vòng đời cảnh báo/sự cố.
- WEB-20 liên quan đến điều khiển thiết bị TBA phân phối, phải đối chiếu chặt với UC256–UC265 và các yêu cầu an toàn/ủy quyền đã được phê duyệt.

### 24.5. Danh mục 10 màn hình Mobile

| Mã | Màn hình | Nội dung chính |
|---|---|---|
| APP01 | Trang vào module/tổng quan thông báo | Số cảnh báo chưa xử lý |
| APP02 | Thông báo cảnh báo TBA 110 kV | Cảnh báo nhiệt, ắc quy và kết nối |
| APP03 | Thông báo cảnh báo TBA phân phối | Cảnh báo vận hành và trạng thái |
| APP04 | Lịch sử cảnh báo nhiệt TBA 110 kV | Danh sách cảnh báo nhiệt |
| APP05 | Lịch sử cảnh báo ắc quy TBA 110 kV | Cảnh báo giàn/bình |
| APP06 | Lịch sử cảnh báo TBA phân phối | Nhóm cảnh báo theo quy tắc AR-P |
| APP07 | Chi tiết cảnh báo | Giá trị, ngưỡng, mã quy tắc và lịch sử |
| APP08 | Cảnh báo trạng thái ắc quy | Thông số ắc quy bất thường |
| APP09 | Cảnh báo kết nối thiết bị TBA 110 kV | Mất kết nối bộ thu thập/thiết bị đo |
| APP10 | Cảnh báo kết nối thiết bị TBA phân phối | Mất kết nối gateway/cảm biến |

Mobile được tích hợp vào ứng dụng hiện trường dùng chung EVNNPC. Phạm vi được mô tả tập trung vào nhận thông báo, tra cứu lịch sử và xác nhận xử lý cảnh báo; không có chức năng điều khiển thiết bị. BA cần tránh mặc định Mobile có toàn bộ chức năng tương đương Web.

### 24.6. Cấu trúc đặc tả màn hình

Mỗi màn hình chi tiết cần làm rõ tối thiểu:
1. Mã và tên màn hình.
2. Tác nhân, vai trò và quyền.
3. Điều kiện vào/tiền điều kiện.
4. Thành phần giao diện và trường dữ liệu.
5. Quy tắc kiểm tra/validation.
6. Thao tác và kết quả tương ứng.
7. Nguồn dữ liệu/API, phân trang và cache.
8. Trạng thái Loading, Empty, Error, mất kết nối hoặc dữ liệu cũ.
9. Nhật ký cần ghi nhận.
10. Tiêu chí nghiệm thu về chức năng, hiệu năng, bảo mật và tương thích.

Đây là cấu trúc đầu vào để BA lập Screen Specification; cần lấy nội dung Phụ lục VIII/IX để điền đặc tả thực tế, không tự tạo trường hoặc hành vi chưa có căn cứ.

### 24.7. Quy tắc hiển thị và kiểm tra dữ liệu

- Thời gian hiển thị theo định dạng `dd/MM/yyyy HH:mm:ss`; khi trao đổi liên hệ thống cần xác định rõ múi giờ.
- Giá trị đo đi kèm đơn vị đo, chất lượng dữ liệu và thời điểm nhận; không làm tròn theo cách gây hiểu sai việc so sánh ngưỡng.
- Dữ liệu quá chu kỳ cho phép phải được gắn nhãn chậm cập nhật/dữ liệu cũ hoặc mất dữ liệu theo đúng trạng thái.
- Mức cảnh báo được thể hiện bằng nhãn và màu: INFO (xanh dương), WARNING (vàng/cam), MAJOR (đỏ), CRITICAL (đỏ). Cần đối chiếu bảng màu/quy tắc chi tiết tại Phụ lục IX.
- Các thao tác nhạy cảm như cập nhật ngưỡng, thay đổi phân quyền, cấu hình tích hợp và đóng sự cố cần cơ chế xác nhận và ghi nhật ký theo quy định.

Với dữ liệu giám sát, BA cần giữ phân biệt giữa thời điểm đo (`measured_at`), thời điểm nhận (`received_at`), chất lượng dữ liệu (`quality`) và trạng thái hiển thị dữ liệu cũ/mất dữ liệu.

### 24.8. Wireframe và nhóm màn hình trọng yếu

Phụ lục nêu bố cục/nhóm thành phần cho các màn hình:
- Dashboard tổng thể: bộ lọc, KPI, biểu đồ và danh sách cảnh báo.
- Giám sát nhiệt độ 110 kV: cây đơn vị/trạm, sơ đồ một sợi/eMap, điểm đo và ảnh nhiệt.
- Giám sát ắc quy 110 kV: trạm, giàn, cell, thông số và ngưỡng.
- Giám sát TBA phân phối: bản đồ, MBA, thiết bị, điểm đo và timestamp.
- Sơ đồ một sợi/eMap: canvas, lớp thiết bị và chú giải trạng thái.
- Cảnh báo: bộ lọc, danh sách và timeline xử lý.
- Báo cáo: loại báo cáo, tham số, xem trước và lịch sử xuất.
- Tích hợp: hệ thống nguồn/đích, xác thực, timeout, retry và log.
- Mobile thông báo: danh sách cảnh báo, badge chưa đọc và chi tiết cảnh báo.

### 24.9. Ma trận trường dữ liệu và quyền giao diện

| Nhóm màn hình | Trường dữ liệu trọng yếu | Quyền cần kiểm soát |
|---|---|---|
| Danh mục/cấu hình | Mã, tên, đơn vị, loại, trạng thái, hiệu lực, nguồn | Xem/thêm/sửa/xóa/duyệt theo vai trò |
| Giám sát | Đối tượng, giá trị, đơn vị, quality, measured_at, received_at, nguồn | Xem theo phạm vi; không sửa dữ liệu đo |
| Cảnh báo/sự cố | Mức độ, trạng thái, giá trị, ngưỡng, thời gian, người xử lý, timeline | Xem/ACK/giao xử lý/đóng theo vai trò |
| Tích hợp | Hệ thống, chiều trao đổi, trạng thái, lần chạy, duration, lỗi/correlation | Quản trị tích hợp; che thông tin bí mật |

Ẩn nút trên giao diện không thay thế kiểm tra quyền tại backend/API. Cần kiểm thử cả quyền chức năng và phạm vi dữ liệu theo đơn vị/TBA.

### 24.10. Tiêu chí nghiệm thu giao diện

Các nhóm tiêu chí được nêu gồm:
1. **Đầy đủ:** chức năng tại Phụ lục III–IV có màn hình hoặc cơ chế xử lý được truy vết.
2. **Đúng quyền:** kiểm thử vai trò và phạm vi đơn vị ở giao diện lẫn API.
3. **Khả dụng:** bố cục không vỡ, thao tác rõ ràng.
4. **Tương thích:** kiểm thử trình duyệt, hệ điều hành và thiết bị theo kế hoạch.
5. **Hiệu năng:** đáp ứng NFR của BCKTKT.
6. **An toàn:** kiểm tra XSS/CSRF, đầu vào, che dữ liệu nhạy cảm và quản lý phiên.
7. **Truy vết:** có liên kết mã màn hình, Use Case, API và đối tượng dữ liệu.

Tài liệu cũng yêu cầu không gom/tách màn hình làm giảm phạm vi nghiệp vụ; thao tác cập nhật phải kiểm tra quyền tại máy chủ, xác nhận khi cần và ghi nhật ký. Việc tinh chỉnh thẩm mỹ không được làm phát sinh khối lượng/chi phí ngoài phạm vi được duyệt.
### 24.11. Nhận xét BA và các điểm cần xác nhận

1. **Ranh giới Web/Mobile:** xác nhận rõ chức năng nào chỉ có trên Web, chức năng nào có trên Mobile; không suy diễn quyền điều khiển trên Mobile.
2. **Danh mục màn hình – Use Case:** lập ma trận Screen–UC, bảo đảm mọi UC có màn hình hoặc cơ chế xử lý phù hợp và không bỏ sót luồng thay thế/ngoại lệ.
3. **Phân quyền:** xác định quyền theo vai trò, đơn vị, TBA và thao tác; kiểm thử cả giao diện và API.
4. **Bộ lọc dùng chung:** xác nhận phạm vi áp dụng, cách giữ điều kiện lọc, quyền xem dữ liệu và hành vi khi chuyển màn hình.
5. **Chất lượng dữ liệu:** chuẩn hóa cách hiển thị dữ liệu trễ, mất kết nối, không hợp lệ và không có dữ liệu; phân biệt thời điểm đo/nhận.
6. **Cảnh báo:** làm rõ màu, nhãn, mức độ, thứ tự ưu tiên, trạng thái ACK/giao xử lý/đóng và lịch sử.
7. **Thao tác nhạy cảm:** xác định thao tác cần xác nhận, phê duyệt, audit và thông báo kết quả.
8. **WEB-20:** quản lý riêng yêu cầu điều khiển; đối chiếu UC256–UC265, Phụ lục V và quy trình an toàn. Không tự xây dựng quy tắc thao tác thiết bị.
9. **eMap/sơ đồ/ảnh nhiệt:** xác định nguồn tệp, phiên bản, quyền truy cập, quy tắc gắn thiết bị/điểm đo và trạng thái khi không tải được.
10. **Nghiệm thu:** chuyển tiêu chí giao diện thành test case theo vai trò, độ phân giải, trạng thái dữ liệu, lỗi kết nối và truy vết.

### 24.12. Sản phẩm BA nên lập từ Phụ lục VI

| Sản phẩm | Nội dung |
|---|---|
| Screen Catalogue | Danh mục màn hình, mã, nền tảng, module và trạng thái |
| Screen–UC Matrix | Truy vết màn hình với Use Case và yêu cầu |
| Actor/Permission Matrix | Vai trò, quyền thao tác và phạm vi dữ liệu |
| Screen Specification | Trường, thành phần, thao tác, validation, API và trạng thái |
| User Flow/Wireflow | Luồng điều hướng và tương tác giữa màn hình |
| UI Business Rules | Quy tắc lọc, hiển thị, cảnh báo, xác nhận và dữ liệu cũ |
| Data Display Mapping | Trường giao diện ↔ API ↔ dữ liệu/đơn vị/chất lượng |
| UI Acceptance Criteria | Tiêu chí kiểm thử giao diện, responsive, bảo mật và truy vết |
| RTM | Liên kết yêu cầu ↔ UC ↔ màn hình ↔ API/dữ liệu ↔ test case |

### 24.13. Kết luận BA từ Phụ lục VI

Phụ lục VI trả lời bốn câu hỏi nền tảng: hệ thống có những màn hình nào; mỗi màn hình phục vụ nghiệp vụ gì; người dùng được xem/thao tác những gì; và giao diện được nghiệm thu theo tiêu chí nào. Giá trị chính đối với BA là xác lập phạm vi giao diện và tạo đầu mối truy vết từ yêu cầu/Use Case sang thiết kế, dữ liệu, API và kiểm thử.

Khi phân tích tiếp, cần đọc Phụ lục VIII và IX để hoàn thiện đặc tả từng màn hình, trường dữ liệu, thao tác và quy tắc hiển thị. Các nhận xét BA ở mục này là nội dung cần xác nhận với chủ đầu tư/đơn vị nghiệp vụ/kỹ thuật, không thay thế thiết kế được phê duyệt.


## 25. Phân tích Phụ lục VII – Đặc tả API và tích hợp hệ thống

### 25.1. Vai trò và phạm vi

Phụ lục VII quy định danh mục API, cấu trúc request/response, dữ liệu trao đổi, phương thức kết nối, yêu cầu bảo mật, giám sát, xử lý lỗi và tiêu chí kiểm thử/nghiệm thu tích hợp. Danh mục API được đánh số từ API-197 đến API-222 (26 API).

Đây là căn cứ để BA phân tích ranh giới giữa phần mềm giám sát và các hệ thống/thiết bị liên quan; xác định dữ liệu nguồn–đích, quy tắc trao đổi, trách nhiệm tích hợp và kịch bản kiểm thử. Danh mục API không thay thế tài liệu OpenAPI 3.x và mapping chi tiết được yêu cầu khi triển khai.

### 25.2. Danh mục API theo nhóm nghiệp vụ

| Nhóm | Mã API | Nội dung |
|---|---|---|
| Xác thực/phiên | API-197 | Trao đổi mã xác thực SSO |
| Giám sát TBA 110 kV | API-198–API-207 | Dữ liệu nhiệt độ; danh sách và trạng thái thiết bị đo nhiệt; dữ liệu/cảnh báo ắc quy và nhiệt độ; dữ liệu MBA; ảnh eMap, vị trí thiết bị và ảnh nhiệt |
| Giám sát TBA phân phối | API-208–API-211 | Dữ liệu giám sát; thiết bị đo nhiệt; cảnh báo nhiệt độ; trạng thái thiết bị đo nhiệt |
| Báo cáo/nhật ký | API-212–API-213 | Truy vấn dữ liệu báo cáo; truy vấn log thay đổi dữ liệu |
| SCADA/điều khiển | API-214–API-220 | Tiếp nhận dữ liệu SCADA qua DataDiOT; đồng bộ sự kiện vận hành; tạo, phê duyệt/từ chối, thực hiện, hủy và tra cứu lệnh/nhật ký điều khiển |
| Mobile/cảnh báo | API-221–API-222 | Đăng ký/hủy Push Token; tra cứu và xác nhận cảnh báo |

### 25.3. Các nhóm dữ liệu và nghiệp vụ tích hợp trọng yếu

**Giám sát TBA 110 kV:** API phục vụ truy vấn nhiệt độ, trạng thái thiết bị đo, thông số ắc quy, cảnh báo, thông tin MBA, ảnh eMap/vị trí thiết bị và ảnh nhiệt. Nhóm dữ liệu ắc quy được mô tả gồm điện áp bình/chuỗi, dòng điện, nội trở, điện trở kết nối, nhiệt độ bình/phòng và chất lượng dữ liệu.

**Giám sát TBA phân phối:** API cung cấp dữ liệu đo, danh mục/trạng thái thiết bị đo nhiệt và cảnh báo nhiệt độ.

**Báo cáo và truy vết:** API hỗ trợ truy vấn dữ liệu báo cáo và nhật ký thay đổi, phục vụ quản trị, kiểm tra và kiểm toán.

**SCADA và điều khiển:** API tiếp nhận sự kiện/tín hiệu SCADA, đồng bộ sự kiện vận hành và quản lý vòng đời lệnh điều khiển. Cần phân biệt việc tạo/gửi lệnh với phản hồi và trạng thái thực tế của thiết bị; không đồng nhất phản hồi kỹ thuật của API với kết quả thao tác ngoài hiện trường.

**Mobile và cảnh báo:** API quản lý Push Token và hỗ trợ tra cứu/xác nhận cảnh báo trên kênh ứng dụng di động.

### 25.4. Trường dữ liệu và quy tắc trao đổi

Các trường được nêu trong đặc tả minh họa cách API mang định danh đối tượng, thời gian, giá trị đo và chất lượng dữ liệu. Ví dụ với API truy vấn nhiệt độ TBA 110 kV, các tham số gồm mã trạm, mã thiết bị, mã điểm đo, thời gian bắt đầu/kết thúc và thông tin phân trang; dữ liệu trả về có định danh trạm/thiết bị/điểm đo, tên điểm đo, thời điểm đo/nhận, giá trị, đơn vị và mã chất lượng.

Với dữ liệu SCADA, đặc tả đề cập các thông tin như eventId, sourceSystem, deviceCode, pointCode, eventTime, value/status và qualityCode. Cần hỗ trợ nhận diện bản ghi trùng, phản hồi kết quả theo từng bản ghi và xử lý lỗi phù hợp.

Các nguyên tắc kỹ thuật chung được nêu gồm:
- API REST sử dụng HTTPS và JSON UTF-8.
- Có versioning API, phân trang và giới hạn truy vấn.
- Có request/correlation ID và timestamp để truy vết.
- Có cơ chế chống xử lý trùng/idempotency phù hợp với từng luồng.
- Có xác thực, phân quyền và kiểm soát truy cập máy–máy.
- Không ghi token, secret hoặc thông tin xác thực đầy đủ vào log.

Các giá trị giới hạn, thời hạn token, timeout và kích thước lô cần được đối chiếu với đặc tả endpoint/OpenAPI được phê duyệt trước khi đưa vào thiết kế hoặc tiêu chí nghiệm thu.

### 25.5. Giao thức kết nối thiết bị

Phụ lục đề cập các giao thức chính:
- **IEC 60870-5-104:** phục vụ trao đổi tín hiệu/sự kiện SCADA trong phạm vi kết nối được thiết kế.
- **MQTT 3.1.1/5.0:** phục vụ truyền dữ liệu từ gateway/thiết bị, có yêu cầu bảo mật và cơ chế QoS/lưu đệm theo cấu hình.
- **Modbus TCP:** phục vụ kết nối nội bộ giữa thiết bị/bộ thu thập và máy chủ tại trạm theo phạm vi thiết kế.

Tài liệu mapping tín hiệu cần liên kết mã điểm, tên tín hiệu, đơn vị, địa chỉ/IOA, kiểu dữ liệu và quy tắc nghiệp vụ. BA cần phối hợp với chuyên gia OT/SCADA để xác nhận mapping thực tế; không tự suy diễn địa chỉ hoặc quy tắc điều khiển.

### 25.6. Bảo mật, giám sát và xử lý lỗi

Các nhóm yêu cầu cần được đưa vào phân tích:
- Xác thực và phân quyền tập trung; quản lý token/chứng thư/secret an toàn.
- Giới hạn lưu lượng và kiểm soát truy cập theo nguồn kết nối.
- Ghi log có định danh tương quan, nhưng che dữ liệu bí mật.
- Theo dõi số request, tỷ lệ lỗi, độ trễ, timeout, retry, backlog và dữ liệu bị từ chối.
- Phân loại lỗi xác thực, phân quyền, dữ liệu không hợp lệ, không tìm thấy, xung đột/trùng, vượt giới hạn, lỗi hệ thống nguồn và timeout.
- Có phương án retry, lưu đệm, đối soát và xử lý thông điệp lỗi/DLQ theo từng giao thức.

Phụ lục cũng nêu các chỉ tiêu SLA/hiệu năng cho API và khả năng tiếp nhận lại dữ liệu SCADA. Khi lập test case, cần lấy đúng ngưỡng trong bản đặc tả được duyệt và xác định rõ điều kiện đo, tải thử, thời gian đo và cách tính kết quả.

### 25.7. Quy trình lệnh điều khiển – góc độ phân tích

Nhóm API-216 đến API-220 bao phủ việc tạo lệnh, phê duyệt/từ chối, thực hiện, hủy và tra cứu nhật ký. Các trạng thái được nêu trong đặc tả gồm DRAFT, PENDING_APPROVAL, APPROVED, REJECTED, SELECTED, EXECUTING và CANCELLED.

BA cần lập state transition table riêng, trong đó làm rõ:
- Vai trò được tạo, phê duyệt, thực hiện hoặc hủy lệnh.
- Điều kiện tiền kiểm và liên động do đơn vị vận hành phê duyệt.
- Điều kiện chuyển trạng thái và trạng thái kết thúc thành công/thất bại.
- Xử lý timeout, mất kết nối, gửi lại và phản hồi không xác định.
- Cách đối chiếu kết quả API với trạng thái thực tế của thiết bị.
- Nhật ký bất biến, mã tương quan và bằng chứng phê duyệt.

Đây là nghiệp vụ OT có rủi ro cao. BA chỉ đặc tả quy trình và yêu cầu đã được chủ đầu tư/đơn vị vận hành xác nhận; không tự xây dựng hướng dẫn thao tác thiết bị hoặc quy tắc liên động.

### 25.8. Sản phẩm bàn giao và nghiệm thu tích hợp

Phụ lục nêu các sản phẩm chính:
1. Tài liệu OpenAPI 3.x đầy đủ endpoint, schema, ví dụ, security scheme và mã lỗi.
2. Tài liệu mapping nguồn–đích, quy tắc chuyển đổi, miền giá trị và đơn vị.
3. Bộ kiểm thử API gồm trường hợp hợp lệ/không hợp lệ, xác thực, phân quyền, idempotency, rate limit và timeout.
4. Biên bản kiểm thử tích hợp và đối soát dữ liệu với đại diện hệ thống nguồn/đích.
5. Tài liệu vận hành về cấu hình, chứng thư/secret, log, dashboard, cảnh báo và DLQ.
6. Kết quả kiểm thử an toàn thông tin và danh sách vấn đề còn tồn tại/biện pháp xử lý được phê duyệt.

### 25.9. Các điểm BA cần xác nhận

1. **Chủ quản và đầu mối hệ thống:** xác định đơn vị quản lý, đầu mối nghiệp vụ/kỹ thuật và môi trường kết nối của từng hệ thống nguồn/đích.
2. **Chiều trao đổi:** xác nhận API nào đọc, ghi, nhận sự kiện hay đồng bộ hai chiều; xác định hệ thống nào là nguồn dữ liệu chuẩn.
3. **Định danh:** thống nhất mã đơn vị, TBA, MBA, thiết bị, điểm đo, điểm điều khiển và event giữa các hệ thống.
4. **Data mapping:** xác nhận kiểu dữ liệu, đơn vị, miền giá trị, timezone, quy tắc chuyển đổi và dữ liệu thiếu/sai.
5. **Tần suất và độ trễ:** xác định real-time, polling, batch, chu kỳ đồng bộ và yêu cầu dữ liệu đến muộn.
6. **Chất lượng dữ liệu:** phân biệt GOOD/BAD/UNCERTAIN/STALE (nếu áp dụng), mất kết nối, không có dữ liệu và giá trị bất thường.
7. **Cảnh báo/ACK:** xác định vòng đời cảnh báo, người nhận, xác nhận, giao xử lý, đóng và đồng bộ trạng thái giữa Web/Mobile.
8. **Điều khiển:** xác nhận vai trò, phê duyệt, liên động, trạng thái, timeout, phản hồi và đối chiếu trạng thái thực tế với đơn vị vận hành.
9. **Lỗi và phục hồi:** thống nhất retry, idempotency, lưu đệm, DLQ, đồng bộ bù và đối soát.
10. **Bảo mật:** xác nhận cơ chế SSO, service identity, chứng thư, phân quyền, phân vùng mạng và quy trình cấp/thu hồi thông tin xác thực.
11. **SLA/hiệu năng:** thống nhất cách đo và điều kiện nghiệm thu cho từng endpoint/luồng.
12. **Phiên bản và thay đổi:** quy định quản lý version API, thông báo thay đổi schema và tương thích ngược.

### 25.10. Sản phẩm BA nên lập từ Phụ lục VII

| Sản phẩm | Nội dung |
|---|---|
| Integration Catalogue | Danh mục hệ thống, chủ quản, chiều trao đổi và mục đích |
| Interface/API Catalogue | Mã API, endpoint, phương thức, trigger, tần suất và hệ thống liên quan |
| Data Mapping | Mapping trường nguồn–đích, kiểu, đơn vị và quy tắc chuyển đổi |
| Data Dictionary/API Schema | Định nghĩa request/response, mã trạng thái và mã lỗi |
| Protocol/Signal Mapping | Mapping tín hiệu thiết bị, điểm đo, đơn vị và mã giao thức |
| Interface Sequence Diagram | Trình tự trao đổi giữa phần mềm, gateway và hệ thống nguồn/đích |
| Error & Retry Matrix | Phân loại lỗi, retry, timeout, DLQ và đồng bộ bù |
| Security Matrix | Cơ chế xác thực, phân quyền, chứng thư và phạm vi mạng |
| Control State Transition | Trạng thái lệnh, điều kiện chuyển trạng thái và vai trò |
| Integration Test Suite | Test case API, E2E, đối soát, hiệu năng và bảo mật |
| RTM | Truy vết yêu cầu ↔ UC ↔ API ↔ dữ liệu ↔ màn hình ↔ test case |

### 25.11. Kết luận BA từ Phụ lục VII

Phụ lục VII trả lời bốn câu hỏi: phần mềm trao đổi dữ liệu với hệ thống nào; dữ liệu nào được trao đổi; kết nối và bảo vệ dữ liệu ra sao; và tích hợp được kiểm thử/nghiệm thu theo tiêu chí nào. BA cần sử dụng phụ lục này cùng Phụ lục V (mô hình dữ liệu), Phụ lục III–IV (yêu cầu và Use Case), Phụ lục VI (giao diện) và các phụ lục thiết kế Web/Mobile để tạo chuỗi truy vết xuyên suốt.

Các nội dung phân tích và sản phẩm BA nêu trên là đầu việc cần xác nhận/hoàn thiện; không thay thế OpenAPI, tài liệu kiến trúc tích hợp hoặc quy trình vận hành được phê duyệt.


## 26. Nhật ký cập nhật

| Phiên bản | Nội dung |
|---|---|
| 1.0 | Tổng hợp thông tin dự án và phân tích định hướng BA từ thuyết minh BCKTKT và nội dung trao đổi |
| 1.1 | Bổ sung phân tích Phụ lục I: nhóm quy trình, điểm cần làm rõ và sản phẩm BA đề xuất |
| 1.2 | Bổ sung phân tích Phụ lục II: cấu trúc yêu cầu người dùng, nhóm nghiệp vụ, tác nhân, vấn đề cần xác nhận và sản phẩm BA |
| 1.3 | Bổ sung phân tích Phụ lục III: thống kê 265 yêu cầu, mức ưu tiên, nhóm Web/Mobile, UC256–UC265, điểm cần xác nhận và sản phẩm BA |
| 1.4 | Bổ sung phân tích Phụ lục IV: 265 UC, cấu trúc Web/App, tác nhân/giao dịch, độ phức tạp, nhóm điều khiển, điểm cần xác nhận và sản phẩm BA |
| 1.5 | Bổ sung phân tích Phụ lục V: kiến trúc lưu trữ, nhóm dữ liệu, quy tắc dữ liệu, dung lượng, RPO/RTO, E2E và sản phẩm BA |
| 1.6 | Bổ sung phân tích Phụ lục VI: khung giao diện, 20 màn hình Web, 10 màn hình Mobile, quy tắc hiển thị, phân quyền, nghiệm thu và sản phẩm BA |
| 1.7 | Bổ sung phân tích Phụ lục VII: danh mục API-197–API-222, giao thức, mapping dữ liệu, bảo mật, xử lý lỗi, điều khiển, nghiệm thu và sản phẩm BA |

## 27. Phân tích Phụ lục VIII – Đặc tả chức năng Mobile App

### 27.1. Vai trò và phạm vi

Phụ lục VIII là tài liệu đặc tả chức năng và thành phần giao diện thuộc phạm vi Mobile App của phần mềm thu thập, giám sát tình trạng vận hành lưới điện EVNNPC. Tài liệu tập trung mô tả các màn hình, thành phần hiển thị và thao tác trên ứng dụng di động; không nên hiểu đây là đặc tả toàn bộ hệ thống Web.

Mobile App được tích hợp vào ứng dụng hiện trường dùng chung của EVNNPC. Theo nội dung đặc tả được tổng hợp:
- Đăng nhập thông qua cơ chế SSO của ứng dụng hiện trường (OIDC); không có màn hình đăng nhập riêng và không xử lý mật khẩu trên Mobile App.
- Người dùng tiếp nhận thông báo đẩy (Push Notification), tra cứu lịch sử và xem chi tiết cảnh báo.
- Có các thao tác xác nhận đã tiếp nhận cảnh báo (ACK) và ghi chú xử lý theo quyền được cấp.
- Phạm vi giám sát trên Mobile tập trung vào cảnh báo TBA 110 kV, TBA phân phối, tình trạng ắc quy và kết nối thiết bị thu thập dữ liệu.
- Không thực hiện cấu hình hoặc điều khiển thiết bị trên Mobile App theo phạm vi được mô tả; cấu hình nhận cảnh báo được thực hiện trên Web.

### 27.2. Danh mục màn hình Mobile App

Danh mục 10 màn hình được nhận diện trong Phụ lục VIII:

| STT | Màn hình | Mục đích nghiệp vụ | Use Case liên quan được nêu |
|---|---|---|---|
| 1 | Trang vào module / Tổng quan thông báo | Tổng hợp và tiếp nhận thông báo | UC215–UC220 |
| 2 | Thông báo cảnh báo TBA 110 kV | Xem danh sách cảnh báo TBA 110 kV | UC215, UC216 |
| 3 | Thông báo cảnh báo TBA phân phối | Xem cảnh báo TBA phân phối | UC219, UC220 |
| 4 | Lịch sử cảnh báo nhiệt TBA 110 kV | Tra cứu lịch sử cảnh báo nhiệt | UC221–UC225 |
| 5 | Lịch sử cảnh báo ắc quy TBA 110 kV | Tra cứu thông số và cảnh báo ắc quy | UC226–UC233 |
| 6 | Lịch sử cảnh báo TBA phân phối | Tra cứu lịch sử cảnh báo vận hành | UC234–UC255 |
| 7 | Chi tiết cảnh báo và liên kết nội dung giám sát | Xem thông tin và xác nhận xử lý cảnh báo | UC215–UC255 |
| 8 | Cảnh báo trạng thái ắc quy TBA 110 kV | Theo dõi cảnh báo ắc quy | UC217 |
| 9 | Cảnh báo kết nối thiết bị thu thập tại TBA 110 kV | Theo dõi mất/khôi phục kết nối | UC218, UC225 |
| 10 | Cảnh báo kết nối thiết bị thu thập tại TBA phân phối | Theo dõi kết nối thiết bị tại trạm | UC220, UC254, UC255 |

Các màn hình có thể dùng chung thành phần và không nhất thiết tương ứng một-một với Use Case. BA cần đối chiếu bảng đặc tả gốc và Phụ lục IV để xác nhận mã UC, tên màn hình và quan hệ truy vết trước khi chốt Screen–UC Matrix.

### 27.3. Nguyên tắc giao diện và hiển thị

Các nguyên tắc đáng chú ý trong đặc tả gồm:

**Bố cục và trải nghiệm**
- Giao diện sử dụng tiếng Việt, phù hợp kích thước và thao tác trên điện thoại.
- Ưu tiên khả năng tiếp nhận cảnh báo và tra cứu nhanh.
- Điều hướng nhất quán giữa các màn hình.
- Giữ điều kiện lọc khi chuyển màn hình trong các luồng có liên quan.

**Tìm kiếm và lọc**
- Các tiêu chí lọc có thể gồm đơn vị, loại trạm, TBA, nhóm cảnh báo, mức độ cảnh báo và khoảng thời gian.
- Phạm vi dữ liệu trả về phải tuân thủ quyền của người dùng.
- Cần xác nhận cách kết hợp nhiều điều kiện lọc, sắp xếp, phân trang và hành vi khi không có kết quả.

**Hiển thị cảnh báo**
- Thông tin cần thể hiện phù hợp với loại cảnh báo, tối thiểu xem xét mức độ, thời điểm phát sinh, đối tượng, trạng thái xử lý và giá trị/ngưỡng nếu có.
- Cần phân biệt cảnh báo mới, đã ACK và các trạng thái xử lý tiếp theo theo quy trình được duyệt.
- Khi người dùng mở thông báo, cần điều hướng tới đúng cảnh báo/đối tượng liên quan nếu có hỗ trợ deep link.

**Trạng thái dữ liệu**
- Thiết kế cần phân biệt trạng thái đang tải (Loading), không có dữ liệu (Empty), lỗi (Error) và dữ liệu cũ (Stale).
- Dữ liệu quá chu kỳ cập nhật cần được nhận diện là chậm cập nhật hoặc mất dữ liệu; không trình bày như dữ liệu hiện thời bình thường.
- Cần phân biệt thời điểm đo và thời điểm hệ thống nhận dữ liệu nếu thông tin này được API cung cấp.

**Phân quyền và nhật ký**
- Quyền xem và thao tác phải theo vai trò và phạm vi đơn vị/dữ liệu.
- Backend/API phải kiểm tra quyền; ẩn nút trên giao diện không được xem là biện pháp phân quyền đầy đủ.
- Các thao tác ACK và cập nhật thông tin xử lý cần được ghi nhận để truy vết theo yêu cầu.

### 27.4. Luồng nghiệp vụ Mobile App khái quát

Luồng sử dụng tổng quát:
1. Người dùng đăng nhập ứng dụng hiện trường thông qua SSO/OIDC.
2. Mobile App nhận thông báo đẩy khi có cảnh báo thuộc phạm vi người dùng được nhận.
3. Người dùng mở thông báo hoặc truy cập module để xem danh sách cảnh báo.
4. Người dùng lọc, tra cứu và mở chi tiết cảnh báo.
5. Người dùng xác nhận đã tiếp nhận (ACK) và/hoặc ghi chú xử lý nếu được phân quyền.
6. Hệ thống cập nhật trạng thái, đồng bộ với các kênh liên quan và ghi nhật ký theo thiết kế.

Đây là luồng khái quát phục vụ phân tích; điều kiện phát Push, trạng thái cảnh báo, quyền ACK, quy tắc ghi chú và cơ chế đồng bộ phải được xác nhận từ Use Case, API và quy trình nghiệp vụ chi tiết.

### 27.5. Quan hệ với dữ liệu và API

Phụ lục VIII cần được đối chiếu trực tiếp với:
- **Phụ lục V – Cơ sở dữ liệu:** các đối tượng liên quan gồm tổ chức/đơn vị, người dùng, trạm, thiết bị, điểm đo, dữ liệu đo, cảnh báo, thông báo, thông tin xử lý sự cố và nhật ký.
- **Phụ lục VII – API:** API-221–API-222 được tổng hợp là nhóm API phục vụ đăng ký/hủy Push Token và tra cứu/xác nhận cảnh báo trên Mobile.
- **Phụ lục IV – Use Case:** xác nhận actor, tiền điều kiện, luồng chính, luồng thay thế/ngoại lệ và hậu điều kiện của từng thao tác.
- **Phụ lục VI và IX – Giao diện:** xác nhận ranh giới chức năng Web/Mobile và tính nhất quán về trạng thái, thuật ngữ, bộ lọc và quy tắc hiển thị.

Không suy diễn cấu trúc bảng, tên trường API hoặc quy tắc nghiệp vụ chi tiết chỉ từ tên màn hình; cần dùng schema/API và mô hình dữ liệu đã được phê duyệt.

### 27.6. Các điểm BA cần xác nhận

1. **Ranh giới Web/Mobile:** chức năng nào chỉ có trên Web, chức năng nào có trên Mobile; xác nhận rõ Mobile không có quyền cấu hình/điều khiển thiết bị trong phạm vi hiện tại.
2. **Đối tượng nhận Push:** điều kiện phát sinh thông báo, nhóm người nhận, phạm vi đơn vị và cách xử lý khi người dùng thay đổi vai trò/đơn vị.
3. **Vòng đời cảnh báo:** định nghĩa trạng thái mới, ACK, đang xử lý, đã xử lý/đóng; xác định ai được chuyển trạng thái.
4. **ACK:** ACK là xác nhận cá nhân hay xác nhận chung của cảnh báo; có cho phép ACK nhiều lần, thu hồi ACK hoặc ACK khi ngoại tuyến không.
5. **Ghi chú xử lý:** ai được ghi chú, có sửa/xóa được không, có cần đính kèm bằng chứng và lưu lịch sử phiên bản không.
6. **Deep link:** khi chạm Push Notification, hệ thống xử lý ra sao nếu người dùng chưa đăng nhập, cảnh báo đã đóng hoặc không còn quyền truy cập.
7. **Ngoại tuyến:** dữ liệu nào được lưu đệm, thời hạn lưu, cách đồng bộ lại và xử lý xung đột khi có nhiều người cùng thao tác.
8. **Chất lượng dữ liệu:** quy tắc hiển thị dữ liệu trễ, mất kết nối, không hợp lệ và không có dữ liệu.
9. **Phân quyền:** kiểm thử quyền theo vai trò, đơn vị, TBA và từng hành động trên cả Mobile lẫn API.
10. **Thông báo:** quy tắc badge/chưa đọc, âm thanh/rung (nếu áp dụng), nhóm/gộp thông báo, chống gửi trùng và xử lý khi thiết bị không nhận được Push.
11. **Tương thích:** phiên bản hệ điều hành, loại thiết bị, quyền thông báo của hệ điều hành và yêu cầu hiệu năng.
12. **Kiểm toán:** dữ liệu nhật ký cần lưu cho thao tác ACK, ghi chú và các lần đồng bộ.

### 27.7. Sản phẩm BA nên lập từ Phụ lục VIII

| Sản phẩm | Nội dung |
|---|---|
| Mobile Screen Catalogue | Danh mục màn hình, mã, mục đích và nền tảng |
| Screen–UC Matrix | Truy vết màn hình với Use Case/yêu cầu |
| Mobile User Flow | Luồng điều hướng, mở Push, tra cứu và xử lý cảnh báo |
| Mobile Screen Specification | Thành phần, trường hiển thị, thao tác, validation và trạng thái |
| Push Notification Rules | Điều kiện phát, người nhận, nội dung, deep link và xử lý lỗi |
| Alert State/ACK Matrix | Trạng thái cảnh báo, quyền và điều kiện ACK |
| Offline & Sync Rules | Lưu đệm, đồng bộ lại và xử lý xung đột |
| Mobile Permission Matrix | Vai trò, phạm vi dữ liệu và quyền thao tác |
| API–Screen Mapping | Liên kết màn hình/thao tác với API và dữ liệu |
| Mobile Acceptance Criteria | Tiêu chí kiểm thử giao diện, thông báo, phân quyền, ngoại tuyến và tương thích |
| RTM | Truy vết yêu cầu ↔ Use Case ↔ màn hình ↔ API ↔ dữ liệu ↔ test case |

### 27.8. Kết luận BA từ Phụ lục VIII

Phụ lục VIII làm rõ trải nghiệm và phạm vi nghiệp vụ trên Mobile App: tiếp nhận thông báo, tra cứu cảnh báo, xem chi tiết, xác nhận ACK và ghi chú xử lý theo quyền. Mobile là kênh hỗ trợ người vận hành tiếp cận thông tin cảnh báo; không nên mặc định đây là kênh cấu hình hoặc điều khiển thiết bị.

Các điểm cần ưu tiên làm rõ là vòng đời cảnh báo và ACK, quy tắc Push/deep link, phân quyền theo đơn vị, dữ liệu cũ/mất kết nối, lưu đệm ngoại tuyến và đồng bộ trạng thái với Web. BA cần nối Phụ lục VIII với Use Case, API, cơ sở dữ liệu và tiêu chí nghiệm thu để bảo đảm truy vết xuyên suốt.

### 27.9. Ghi chú về mức độ xác nhận

## 28. Phân tích Phụ lục IX – Đặc tả chức năng phần mềm Web

### 28.1. Vai trò và phạm vi tài liệu

Phụ lục IX là tài liệu đặc tả chức năng phần mềm Web của dự án “Xây dựng phần mềm thu thập, giám sát tình trạng vận hành lưới điện của EVNNPC”, phiên bản 2.0, hiệu chỉnh ngày 16/10/2026 theo nội dung tài liệu được cung cấp.

Tài liệu mô tả các màn hình, trường dữ liệu, bộ lọc, thao tác, trạng thái và phản hồi hệ thống. Đây là căn cứ để BA làm rõ yêu cầu, đội phát triển thiết kế/hiện thực chức năng, QA xây dựng kiểm thử và các bên nghiệm thu. Phụ lục IX cần được đọc cùng Use Case, yêu cầu người dùng, mô hình dữ liệu, API và ma trận truy vết; không thay thế các tài liệu đó.

### 28.2. Cấu trúc 14 nhóm chức năng

| STT | Nhóm chức năng | Phạm vi nghiệp vụ chính |
|---:|---|---|
| 1 | Tiện ích và quy định chung | Quy tắc giao diện, tìm kiếm, lọc, sắp xếp, phân trang và trạng thái hiển thị |
| 2 | Quản lý truy cập và Dashboard | Đăng nhập, dashboard tổng quan, danh sách/bản đồ/sơ đồ TBA |
| 3 | Quản trị phân quyền, người dùng | Phân hệ, vai trò, quyền, đồng bộ nhân sự và nhật ký |
| 4 | Quản lý danh mục dùng chung | Đồng bộ PMIS/OMS; danh mục đơn vị, TBA, MBA và thiết bị |
| 5 | Quản lý thiết bị và kênh thu thập | Gateway, camera nhiệt, cảm biến, IED, thiết bị thu thập và kết nối |
| 6 | Cấu hình giám sát, điểm đo và cảnh báo | Điểm đo, chu kỳ, ngưỡng, cấu hình cảnh báo và sơ đồ/eMap |
| 7 | Thu thập dữ liệu và giám sát luồng thu thập | Theo dõi bản tin, luồng xử lý, SCADA/OCC và trạng thái dữ liệu |
| 8 | Kiểm thử end-to-end | Đối soát giá trị đo và timestamp với dữ liệu tham chiếu hiện trường |
| 9 | Giám sát vận hành | Giám sát nhiệt độ, TBA phân phối và ắc quy |
| 10 | Lịch sử cảnh báo và sự cố | Tra cứu lịch sử cảnh báo, trạng thái và quá trình xử lý |
| 11 | Báo cáo thống kê | Báo cáo nhiệt độ, ắc quy và TBA phân phối |
| 12 | Trung tâm cảnh báo và thông báo Web | Tập trung cảnh báo, tiếp nhận, giao xử lý, cập nhật và đóng |
| 13 | Cấu hình API và tích hợp | Quản lý kết nối, cấu hình tích hợp và nhật ký |
| 14 | Điều khiển thiết bị tại TBA phân phối | Điểm điều khiển, ủy quyền, liên động, thực hiện lệnh và nhật ký |

Có thể khái quát chuỗi nghiệp vụ thành: **quản lý danh mục/thiết bị → cấu hình giám sát → thu thập dữ liệu → giám sát và phát hiện bất thường → cảnh báo/xử lý → báo cáo và khai thác**. Đây là mô hình tổng hợp phục vụ BA, không phải trình tự kỹ thuật bắt buộc cho mọi chức năng.

### 28.3. Phân tích các nhóm chức năng

#### A. Truy cập, Dashboard và quản trị người dùng

Dashboard cung cấp góc nhìn tổng quan và khả năng đi sâu theo đơn vị, TBA, thiết bị, thời gian và loại giám sát. Các màn hình được mô tả bao gồm đăng nhập; danh sách TBA 110 kV; thống kê thu thập; dữ liệu nhiệt độ bất thường; trạng thái ắc quy; thiết bị đo nhiệt; sơ đồ một sợi/eMap TBA 110 kV; danh sách và bản đồ TBA phân phối.

Nhóm quản trị bao gồm quản lý phân hệ, vai trò/quyền, đồng bộ HRMS và nhân viên, nhật ký hoạt động, cấu hình người nhận thông báo/cảnh báo. Ma trận quyền được mô tả có các quyền như xem, thêm, sửa, xóa, duyệt và xuất; phạm vi dữ liệu gắn với đơn vị (scope_org_id).

BA cần xác nhận:
- SSO/đăng nhập, vòng đời tài khoản và cách xử lý tài khoản không còn hiệu lực.
- Một người có thể có nhiều vai trò hay không; quy tắc kết hợp quyền khi có nhiều vai trò.
- Phạm vi kế thừa giữa Tổng công ty, PC, Điện lực, Xí nghiệp và TBA.
- Quyền ở giao diện có được kiểm tra tương ứng tại API/backend hay không.
- Những thao tác nào bắt buộc lưu dữ liệu trước/sau và lý do thay đổi.

#### B. Danh mục dùng chung, thiết bị và kênh thu thập

Danh mục dùng chung tiếp nhận dữ liệu PMIS/OMS và quản lý quan hệ đơn vị – TBA – MBA – thiết bị. Chức năng đồng bộ có các thông tin vận hành như lịch/chu kỳ, watermark, lần chạy gần nhất, số bản ghi, kết quả, lỗi, correlation ID và lịch sử; có thể chạy đồng bộ ngay ngoài lịch.

Quản lý thiết bị/kênh thu thập bao gồm thiết bị tại TBA 110 kV và TBA phân phối, gateway, camera nhiệt, cảm biến, IED, thiết bị đo ắc quy, cấu hình giao thức và gắn thiết bị với TBA/điểm đo. Tài liệu đề cập các giao thức như IEC 104, MQTT, Modbus, API và ONVIF trong các trường hợp áp dụng.

Các trạng thái kết nối/thiết bị được nêu gồm ONLINE, OFFLINE, STALE và INACTIVE. BA cần phân biệt trạng thái thiết bị, trạng thái kênh truyền, trạng thái bản tin và độ mới của dữ liệu; không gộp chúng thành một trạng thái chung.

Câu hỏi cần xác nhận:
- Hệ thống nguồn nào là chủ quản cho từng loại danh mục?
- Quy tắc mapping mã đơn vị/TBA/MBA/thiết bị và xử lý trùng/thiếu mã?
- Quan hệ giữa thiết bị điện, thiết bị thu thập, gateway, kênh và điểm đo?
- Khi thay thế thiết bị/cảm biến, lịch sử dữ liệu được liên kết và truy xuất thế nào?
- Chu kỳ đồng bộ, retry, đồng bộ bù và xử lý bản ghi lỗi?

#### C. Cấu hình giám sát, điểm đo và cảnh báo

Nhóm cấu hình gồm khai báo điểm đo nhiệt, chu kỳ đồng bộ/thu thập, ngưỡng nhiệt độ, cấu hình nhận cảnh báo nhiệt/mất kết nối/ắc quy, đồng bộ sơ đồ một sợi/eMap, gán điểm đo TBA phân phối và cấu hình ngưỡng/chu kỳ cho ắc quy.

Các nội dung cần quản lý gồm loại tín hiệu, thiết bị gắn điểm đo, đơn vị đo, chu kỳ thu thập, mức Warning/Major/Critical, số chu kỳ duy trì, vùng trễ, phiên bản cấu hình, thời gian hiệu lực, người tạo/duyệt và trạng thái áp dụng. Tài liệu nêu cơ chế kế thừa ngưỡng theo các cấp điểm đo → thiết bị đo → loại thiết bị → TBA → đơn vị → hệ thống; cần xác nhận quy tắc ưu tiên thực tế khi có cấu hình ở nhiều cấp.

Một số chu kỳ mặc định được nêu trong từ điển trường dữ liệu:
- TBA phân phối: 1–60 phút, mặc định 5 phút.
- Nhiệt độ TBA 110 kV: 5–60 phút, mặc định 15 phút.
- Thu thập thông số ắc quy TBA 110 kV: 5–60 phút, mặc định 15 phút.
- Đồng bộ danh mục: 1–24 giờ.

Các giá trị này cần đối chiếu cấu hình riêng từng màn hình/tín hiệu và được chủ đầu tư/đơn vị nghiệp vụ phê duyệt trước khi coi là baseline vận hành.

#### D. Thu thập dữ liệu và giám sát luồng

Nhóm chức năng theo dõi luồng thu thập TBA 110 kV/ắc quy, TBA phân phối, SCADA LBS/Recloser và kết nối OCC. Chuỗi xử lý khái quát gồm chọn/đăng ký điểm đo, gửi yêu cầu thu thập, nhận bản tin, kiểm tra/giải mã, lưu dữ liệu và hiển thị kết quả.

Thông tin cần theo dõi có thể gồm thiết bị nguồn, bản tin, giá trị đo, quality, measured_at, received_at, trạng thái giải mã/lưu, lỗi và lịch sử xử lý. Các trạng thái thành công, đang xử lý, lỗi hoặc chậm cập nhật cần được định nghĩa rõ theo từng bước.

BA cần tách biệt:
- Thiết bị/kênh mất kết nối.
- Không có bản tin mới hoặc dữ liệu đến muộn.
- Bản tin sai định dạng/không giải mã được.
- Dữ liệu không đạt chất lượng.
- Dữ liệu hợp lệ nhưng vượt ngưỡng nghiệp vụ.

#### E. Kiểm thử end-to-end

Chức năng E2E hỗ trợ chọn loại kiểm thử, đơn vị/TBA, thiết bị/điểm đo và thời điểm đối soát; lấy giá trị hệ thống, nhập giá trị tham chiếu hiện trường cùng timestamp, tính chênh lệch và kết luận ĐẠT/KHÔNG ĐẠT; lưu biên bản và xuất PDF.

Các dung sai ví dụ trong tài liệu gồm:
- Nhiệt độ: ±2 °C hoặc ±2%.
- Điện áp: ±1%.
- Dòng điện: ±2%.
- cosφ: ±0,02.
- Đồng hồ: sai số thời gian ≤ 2 giây.

Một điểm được đánh giá đạt khi cả sai số giá trị và sai số thời gian đáp ứng dung sai; phiên kiểm thử được mô tả là đạt khi 100% điểm được kiểm thử đạt. BA cần xác nhận công thức, quy tắc làm tròn, cách chọn mẫu, nguồn giá trị tham chiếu, xử lý thiếu timestamp và phê duyệt kết quả.

#### F. Giám sát vận hành, lịch sử và báo cáo

Giám sát vận hành bao gồm nhiệt độ TBA 110 kV, thông số TBA phân phối, trạng thái ắc quy TBA 110 kV và biểu đồ thông số TBA phân phối. Màn hình có thể hiển thị KPI, biểu đồ xu hướng, danh sách điểm đo, giá trị/đơn vị, quality, thời điểm đo/nhận, ảnh nhiệt, sơ đồ một sợi hoặc eMap.

Lịch sử cảnh báo/sự cố hỗ trợ tra cứu theo đối tượng, mức độ, thời gian và trạng thái. Vòng đời trạng thái được mô tả khái quát là NEW → ACK → PROCESSING → CLOSED; cần xác nhận vai trò, điều kiện chuyển trạng thái, thông tin bắt buộc và trường hợp mở lại/đóng tự động.

Báo cáo gồm giám sát nhiệt độ TBA 110 kV, ắc quy TBA 110 kV và TBA phân phối; hỗ trợ chọn mẫu, đơn vị/TBA, khoảng thời gian, tham số, xem trước, xuất XLSX/PDF và theo dõi lịch sử kết xuất. BA cần làm rõ công thức KPI, cách tổng hợp, múi giờ, kỳ chốt số liệu, quyền xuất và giới hạn dữ liệu.

#### G. Trung tâm cảnh báo và thông báo Web

Trung tâm cảnh báo tập trung cảnh báo từ TBA 110 kV, ắc quy và TBA phân phối. Người dùng có thể lọc theo đơn vị, nhóm/mức độ, trạng thái và thời gian; xem chi tiết; ACK; giao người xử lý; ghi chú; đóng và xuất dữ liệu theo quyền.

Cần phân biệt bản ghi cảnh báo (ALM_ALERT) với hồ sơ xử lý sự cố (ALM_INCIDENT). Hai đối tượng có liên quan nhưng không mặc nhiên là một. Việc gửi/nhận thông báo cũng không đồng nghĩa sự cố đã được xử lý hoặc cảnh báo đã đóng.

#### H. API, tích hợp và điều khiển TBA phân phối

Cấu hình tích hợp quản lý hệ thống nguồn/đích, chiều IN/OUT/IN-OUT, endpoint tham chiếu, phương thức xác thực, timeout, retry và trạng thái. Giao diện cần hỗ trợ kiểm tra kết nối, bật/tắt cấu hình, chạy lại tác vụ, xem log và che token/mật khẩu/secret.

Nhóm điều khiển TBA phân phối gồm danh mục điểm điều khiển, ủy quyền, quy tắc liên động/khóa, bảng điều khiển và nhật ký/báo cáo lệnh. Tài liệu đề cập các đối tượng như đèn, quạt, ATM tổng và tụ bù; đồng thời nêu kiểm tra quyền, chế độ tại chỗ/từ xa, kết nối, liên động, khóa khi công tác, phê duyệt hai người đối với ATM tổng và xác thực lại MFA cho một số lệnh theo quy định.

Vòng đời lệnh được mô tả gồm các trạng thái như DRAFT, PENDING_APPROVAL, APPROVED, SELECTED, EXECUTING, SUCCESS, FAILED và TIMEOUT. Đây là nghiệp vụ OT có rủi ro cao: BA chỉ ghi nhận và truy vết yêu cầu đã được chủ đầu tư/đơn vị vận hành phê duyệt; không tự đặt logic thao tác, điều kiện liên động hoặc hướng dẫn vận hành thiết bị. Cần phân biệt trạng thái yêu cầu, trạng thái truyền lệnh, phản hồi thiết bị và trạng thái thực tế được xác nhận.

### 28.4. Quy tắc nghiệp vụ xuyên suốt

#### Quy tắc cảnh báo

- Thứ tự ngưỡng: Warning < Major < Critical.
- Có cơ chế kế thừa ngưỡng theo cấp cấu hình; cần chốt quy tắc ưu tiên khi có nhiều cấp cùng khai báo.
- Chống trùng cảnh báo: tài liệu mô tả tối đa một cảnh báo đang hiệu lực cho mỗi cặp quy tắc và điểm đo.
- Có cơ chế chống dao động, số chu kỳ duy trì/vùng trễ và nhắc lại cảnh báo Major/Critical chưa ACK theo cấu hình.
- Quality BAD/UNCERTAIN không dùng để kích hoạt cảnh báo vận hành theo quy tắc được nêu.
- Cấu hình ngưỡng có phiên bản, người duyệt và thời điểm hiệu lực.
- Giá trị ngưỡng mặc định cần được chủ đầu tư phê duyệt trước vận hành thử.

#### Quy tắc dữ liệu và hiển thị

- Giá trị đo cần đi kèm đơn vị, quality và timestamp phù hợp.
- Phân biệt thời điểm đo (measured_at) và thời điểm nhận (received_at).
- Dữ liệu chậm/mất phải được nhận diện, không trình bày như dữ liệu hiện thời bình thường.
- Định dạng thời gian hiển thị được nêu là dd/MM/yyyy HH:mm:ss.
- Giới hạn khoảng thời gian tra cứu giám sát/lịch sử được nêu tối đa 31 ngày; báo cáo/nhật ký tối đa 366 ngày.
- Khi khoảng thời gian giám sát vượt 2 ngày, tài liệu nêu việc chuyển sang dữ liệu tổng hợp giờ.
- Không làm tròn số liệu theo cách làm sai lệch việc so sánh ngưỡng.

Các giới hạn trên cần được kiểm tra theo từng màn hình/API và thống nhất với chính sách lưu trữ, phân tầng dữ liệu trong Phụ lục V.

#### Quy tắc giao diện dùng chung

- Giao diện tiếng Việt, responsive trên máy tính và máy tính bảng.
- Hỗ trợ tìm kiếm, lọc, sắp xếp và phân trang; mặc định 10 bản ghi/trang, có thể chọn 20/50/100 theo màn hình.
- Có trạng thái Loading, Empty, Error và Stale.
- Icon cần có tooltip; thao tác nguy hiểm như xóa/ngừng phải xác nhận.
- Thay đổi dữ liệu quan trọng cần có xác nhận và nhật ký.
- Phân quyền phải được kiểm tra ở backend/API, không chỉ ẩn nút trên giao diện.

### 28.5. Các nhóm dữ liệu/đối tượng BA cần theo dõi

| Nhóm | Đối tượng tiêu biểu được nhắc trong đặc tả | Mục đích phân tích |
|---|---|---|
| Người dùng/phân quyền | SYS_USER, SYS_ROLE, SYS_PERMISSION, SYS_USER_ROLE | Tài khoản, vai trò và quyền |
| Danh mục | SYS_ORG_UNIT, MD_STATION, MD_DEVICE | Đơn vị, TBA và thiết bị |
| Điểm đo/dữ liệu đo | MD_MEASURE_POINT, TS_MEASUREMENT | Ánh xạ tín hiệu và lịch sử giá trị |
| Bản tin thu thập | RAW_MESSAGE | Truy vết bản tin nguồn |
| Cấu hình | CFG_INTEGRATION, CFG_SYNC_JOB, CFG_ALERT_RULE, CFG_THRESHOLD | Tích hợp, đồng bộ và ngưỡng |
| Cảnh báo/sự cố | ALM_ALERT, ALM_INCIDENT, ALM_NOTIFICATION | Vòng đời cảnh báo, sự cố và thông báo |
| Nhật ký | AUDIT_LOG, API_LOG | Kiểm toán và xử lý lỗi |
| Điều khiển | CTL_CONTROL_POINT, CTL_COMMAND, CTL_COMMAND_LOG | Điểm điều khiển, lệnh và lịch sử |
| Kiểm thử E2E | E2E_TEST_SESSION, E2E_TEST_RESULT | Phiên và kết quả đối soát |

Tên bảng/đối tượng trong phần này là các tên được nêu trong nội dung đặc tả/tổng hợp; BA cần đối chiếu Phụ lục V và thiết kế CSDL được duyệt trước khi coi là physical schema chính thức.

### 28.6. Các vấn đề BA cần xác nhận

| STT | Chủ đề | Nội dung cần xác nhận | Ưu tiên |
|---:|---|---|---|
| 1 | Phân quyền | Vai trò, quyền chức năng và phạm vi đơn vị/TBA; quy tắc nhiều vai trò | Cao |
| 2 | Danh mục | Nguồn chuẩn PMIS/OMS/HRMS; mapping mã và xử lý sai lệch | Cao |
| 3 | Thiết bị/điểm đo | Quan hệ TBA – MBA – thiết bị – gateway – kênh – điểm đo | Cao |
| 4 | Thu thập | Chu kỳ, retry, timeout, bản tin trùng/đến muộn và đồng bộ bù | Cao |
| 5 | Chất lượng dữ liệu | Định nghĩa GOOD/BAD/UNCERTAIN/STALE và cách hiển thị | Cao |
| 6 | Ngưỡng | Giá trị chính thức, kế thừa, duyệt, hiệu lực và rollback | Cao |
| 7 | Cảnh báo | Chống trùng/dao động, nhắc lại, ACK, giao xử lý và đóng | Cao |
| 8 | E2E | Nguồn tham chiếu, dung sai, timestamp, công thức và biên bản | Cao |
| 9 | Dashboard | Định nghĩa KPI, độ trễ, drill-down và bộ lọc thống nhất | Trung bình |
| 10 | Báo cáo | Công thức, mẫu, tổng hợp, kỳ chốt và giới hạn xuất | Trung bình |
| 11 | Tích hợp | Chủ quản hệ thống, endpoint, chiều trao đổi, xác thực và lỗi | Cao |
| 12 | Điều khiển | Quyền, phê duyệt, liên động, khóa, phản hồi và trạng thái thực tế | Rất cao |
| 13 | Nhật ký | Sự kiện bắt buộc lưu, dữ liệu trước/sau, thời hạn và quyền tra cứu | Cao |
| 14 | Nghiệm thu | Tiêu chí đo được cho từng màn hình, luồng, trạng thái và vai trò | Cao |

### 28.7. Sản phẩm BA nên xây dựng từ Phụ lục IX

| Sản phẩm | Nội dung |
|---|---|
| Web Screen Catalogue | Danh mục màn hình, mã, mục đích, actor và phân hệ |
| Screen Specification | Trường dữ liệu, bộ lọc, thao tác, validation và trạng thái |
| Screen–Use Case Matrix | Truy vết màn hình với UC/yêu cầu |
| Role & Permission Matrix | Vai trò × chức năng × phạm vi dữ liệu × hành động |
| Business Rules Catalogue | Quy tắc ngưỡng, quality, cảnh báo, đồng bộ và trạng thái |
| Data Dictionary | Định nghĩa trường, kiểu, đơn vị, timestamp, nguồn và miền giá trị |
| Device/Point Mapping | Quan hệ TBA – thiết bị – kênh – điểm đo |
| Alert Lifecycle Matrix | Trạng thái cảnh báo, vai trò, điều kiện chuyển và thông báo |
| E2E Test Specification | Dữ liệu tham chiếu, dung sai, timestamp và kết quả |
| Integration Configuration Matrix | Hệ thống, endpoint, chiều trao đổi, xác thực và xử lý lỗi |
| Control State Matrix | Trạng thái lệnh, vai trò và điều kiện chuyển trạng thái đã được phê duyệt |
| RTM & UAT | Truy vết yêu cầu – UC – màn hình – API – dữ liệu – test – nghiệm thu |

### 28.8. Liên kết Phụ lục IX với các phụ lục khác

- **Phụ lục II:** đối chiếu quy trình nghiệp vụ và vai trò.
- **Phụ lục III:** đối chiếu danh mục yêu cầu, mã và mức ưu tiên.
- **Phụ lục IV:** đối chiếu Use Case, actor, luồng chính/ngoại lệ và hậu điều kiện.
- **Phụ lục V:** xác nhận entity, trường dữ liệu, quan hệ, lưu trữ và chất lượng dữ liệu.
- **Phụ lục VI:** thống nhất quy tắc giao diện và phạm vi màn hình Web.
- **Phụ lục VII:** ánh xạ màn hình/thao tác với API và hệ thống tích hợp.
- **Phụ lục VIII:** phân định chức năng Web và Mobile, nhất là cảnh báo/ACK.
- **Phụ lục X:** truy vết yêu cầu với tiêu chí nghiệm thu và bằng chứng kiểm thử.

### 28.9. Kết luận BA từ Phụ lục IX

Phụ lục IX mô tả phạm vi chức năng Web tương đối rộng, bao phủ quản trị, danh mục, thiết bị/kênh thu thập, cấu hình giám sát, tiếp nhận dữ liệu, kiểm thử E2E, giám sát vận hành, cảnh báo, báo cáo, tích hợp và điều khiển TBA phân phối.

BA cần tập trung làm rõ ba chuỗi xuyên suốt:

1. **Chuỗi dữ liệu:** nguồn → thiết bị/gateway → kênh/bản tin → kiểm tra chất lượng → điểm đo → lưu trữ → màn hình/báo cáo.
2. **Chuỗi cảnh báo:** cấu hình ngưỡng → đánh giá dữ liệu → phát cảnh báo → thông báo → ACK/giao xử lý → đóng và lưu lịch sử.
3. **Chuỗi điều khiển:** điểm điều khiển → ủy quyền/phê duyệt → kiểm tra điều kiện theo quy trình được duyệt → gửi lệnh → nhận phản hồi → xác nhận trạng thái thực tế → nhật ký.

Các chuỗi trên là khung phân tích để BA truy vết, không thay thế thiết kế kỹ thuật hoặc quy trình vận hành được phê duyệt. Những thông số mặc định, trạng thái và quy tắc nêu trong phụ lục cần được đối chiếu với các phụ lục liên quan và xác nhận của chủ đầu tư/đơn vị nghiệp vụ trước khi chốt baseline.

### 28.10. Ghi chú về mức độ xác nhận

Nội dung mục này là bản tổng hợp và phân tích BA từ Phụ lục IX được cung cấp trong cuộc trao đổi. Các danh sách nhóm chức năng, quy tắc và thông số cần được rà soát lại với bản gốc ở cấp trường/màn hình và đối chiếu Phụ lục X trước khi sử dụng làm tiêu chí phát triển hoặc nghiệm thu. Những câu hỏi và sản phẩm BA đề xuất là đầu việc cần xác nhận, không mặc nhiên là yêu cầu đã được phê duyệt.

## 29. Nhật ký cập nhật

| Phiên bản | Nội dung |
|---|---|
| 1.9 | Bổ sung phân tích Phụ lục IX: 14 nhóm chức năng Web, luồng dữ liệu/giám sát/cảnh báo/điều khiển, quy tắc dùng chung, vấn đề cần xác nhận và sản phẩm BA |

## 30. Phân tích Phụ lục X – Ma trận truy vết yêu cầu và tiêu chí nghiệm thu

### 30.1. Mục đích và vai trò

Phụ lục X thiết lập mối liên kết giữa yêu cầu chức năng, Use Case, màn hình/cơ chế xử lý, API/giao thức, đối tượng dữ liệu, kịch bản kiểm thử và khối lượng tính toán trong dự toán. Đây là căn cứ để kiểm soát phạm vi trong quá trình phát triển, kiểm thử, nghiệm thu và bàn giao.

Các liên kết cần được đối chiếu với:
- Phụ lục III: yêu cầu chức năng và mức độ ưu tiên.
- Phụ lục IV: danh mục và đặc tả Use Case.
- Phụ lục V: mô hình/đối tượng dữ liệu.
- Phụ lục VII: API và giao thức tích hợp.
- Phụ lục VIII, IX: giao diện Mobile/Web.
- Các kịch bản kiểm thử và bảng tính khối lượng trong hồ sơ dự toán.

Mọi thay đổi yêu cầu cần được đánh giá tác động và cập nhật đồng bộ các thành phần liên quan trong ma trận truy vết.

### 30.2. Quy mô truy vết được nêu trong Phụ lục X

| Chỉ tiêu | Giá trị |
|---|---:|
| Tổng số Use Case | 265 |
| UC được truy vết tới màn hình/cơ chế xử lý | 265/265 |
| Màn hình thuộc Phụ lục IX | 54 |
| Màn hình thuộc Phụ lục VIII | 10 |
| UC đơn giản | 45 |
| UC trung bình | 138 |
| UC phức tạp | 82 |
| Tổng điểm TBF | 2.835 |
| API được đặc tả | 26 (API-197 đến API-222) |
| Quy tắc cảnh báo | 35 |
| Chỉ tiêu phi chức năng định lượng | 15 |

Quy ước điểm độ phức tạp UC:
- Đơn giản: 5 điểm.
- Trung bình: 10 điểm.
- Phức tạp: 15 điểm.

Tổng điểm TBF là đầu vào được sử dụng trong bảng tính 4.1.UCP của dự toán. BA cần đối chiếu mã UC, mức độ phức tạp và cách tính điểm với bản gốc/bảng dự toán khi kiểm soát thay đổi phạm vi.

### 30.3. Cấu trúc ma trận truy vết

Các thông tin chính cần theo dõi cho mỗi UC gồm:

| Thành phần | Nội dung kiểm soát |
|---|---|
| Mã UC, tên UC | Định danh và nghiệp vụ/chức năng |
| Ưu tiên | Mức ưu tiên 1, 2 hoặc 3 |
| Độ phức tạp/điểm UC | Cơ sở phân loại và tính khối lượng |
| Màn hình/cơ chế xử lý | Nơi người dùng thực hiện hoặc theo dõi nghiệp vụ |
| API/giao thức | Giao diện tích hợp hoặc cơ chế truyền nhận liên quan |
| Đối tượng dữ liệu | Các đối tượng/bảng dữ liệu được sử dụng |
| Kịch bản kiểm thử | Test Case chứng minh UC hoạt động đúng |
| Điểm UC | Trọng số đóng góp vào TBF |

Quy ước mã Test Case được nêu: `TC-<số UC>.<số thứ tự>`. Ví dụ trong tài liệu: UC1 có các mã TC-001.01 đến TC-001.04; UC14 có TC-014.01 đến TC-014.10; UC260 có TC-260.01 đến TC-260.11.

Theo quy ước của phụ lục, mỗi giao dịch của UC có ít nhất một kịch bản đúng; mỗi UC có ít nhất một kịch bản sai/biên và một kịch bản phân quyền. Cần kiểm tra tính bao phủ thực tế theo từng UC, không chỉ dựa vào số lượng Test Case.

### 30.4. Chỉ tiêu phi chức năng và ngưỡng nghiệm thu

Phụ lục X nêu 15 chỉ tiêu NFR định lượng. Các giá trị đáng chú ý được tổng hợp như sau:

| Mã | Chỉ tiêu | Giá trị yêu cầu được nêu |
|---|---|---|
| NFR-01 | Tính sẵn sàng | ≥ 99,5%/tháng |
| NFR-02 | RTO | ≤ 4 giờ |
| NFR-03 | RPO | ≤ 15 phút với CSDL nghiệp vụ; ≤ 1 giờ với CSDL chuỗi thời gian |
| NFR-04 | Năng lực thu thập | Trung bình 7.400 giá trị/giây; đỉnh ≥ 100.000 giá trị/giây |
| NFR-05 | Độ trễ tiếp nhận – lưu trữ | p95 ≤ 10 giây |
| NFR-06 | Độ trễ cảnh báo | p95 ≤ 30 giây; tối đa ≤ 60 giây |
| NFR-07 | Phản hồi giao diện | Tra cứu ≤ 3 giây; dashboard ≤ 5 giây |
| NFR-08 | Người dùng đồng thời | ≥ 300 |
| NFR-09 | Gửi lệnh điều khiển | ≤ 3 giây sau xác nhận; tỷ lệ xử lý thành công phía phần mềm ≥ 99% |
| NFR-10 | Lưu trữ | Dữ liệu đo gốc 12 tháng; dữ liệu tổng hợp theo giờ 5 năm |
| NFR-11 | Tài nguyên | CPU p95 ≤ 70%; RAM ≤ 80%; lưu trữ ≤ 80% |
| NFR-12 | Mở rộng | Tăng 50% số TBA bằng bổ sung nút xử lý/lưu trữ |
| NFR-13 | An toàn thông tin | Không còn lỗ hổng mức Nghiêm trọng/Cao |
| NFR-14 | IPv6 | Hỗ trợ song song IPv4/IPv6 |
| NFR-15 | Đồng bộ thời gian | Máy chủ lệch ≤ 1 giây; gateway/thiết bị lệch ≤ 2 giây |

Các quy mô kiểm thử khác được nêu gồm 2.953 tài khoản, tối thiểu 300 người dùng đồng thời, API nghiệp vụ tối thiểu 50 giao dịch/giây và bộ giả lập 20.000 TBA phân phối cùng 500 TBA 110 kV. Tài liệu cũng nêu yêu cầu dữ liệu không bị mất khi mất kết nối tối đa 24 giờ nếu dữ liệu được đệm tại gateway.

BA/QA cần chuyển mỗi NFR thành kịch bản đo có điều kiện đầu vào, môi trường, công cụ, cách lấy mẫu, công thức tính, ngưỡng đạt/không đạt và bằng chứng kết quả. Cần làm rõ phạm vi đo của từng chỉ tiêu, đặc biệt phân biệt năng lực phía phần mềm với khả năng thực thi của thiết bị/đường truyền hiện trường.

### 30.5. Kiểm thử End-to-End dữ liệu giám sát

Phạm vi kiểm thử được nêu:
- Tối thiểu 03 TBA 110 kV.
- Tối thiểu 10 TBA phân phối.
- Mỗi loại tín hiệu tối thiểu 03 lần đo.
- Phiên kiểm thử đạt khi 100% điểm đo trong phạm vi thử nghiệm đáp ứng dung sai.

Các dung sai được nêu:

| Loại tín hiệu | Dung sai |
|---|---|
| Nhiệt độ | ±2°C hoặc ±2% giá trị đo, lấy giá trị lớn hơn |
| Điện áp hạ thế | ±1% |
| Dòng điện | ±2% khi I ≥ 10% Iđm |
| Hệ số công suất cosφ | ±0,02 |
| Điện áp bình/giàn ắc quy | ±0,5% |
| Nội trở, điện trở kết nối ắc quy | ±5% |
| Tín hiệu trạng thái | Đúng 100% các lần tác động thử |
| Timestamp | Sai số ≤ 2 giây |
| Độ trễ tiếp nhận | ≤ 60 giây với TBA phân phối; ≤ 120 giây với TBA 110 kV |

BA cần làm rõ nguồn giá trị tham chiếu hiện trường, cách đồng bộ thời gian, công thức tính sai số, quy tắc làm tròn, cách chọn mẫu và cách xử lý trường hợp thiếu dữ liệu hoặc timestamp không hợp lệ.

### 30.6. Các nhóm nghiệm thu

Phụ lục X tổ chức nghiệm thu theo 7 nhóm:

1. **Nghiệm thu chức năng:** 100% UC thuộc các mức ưu tiên 1, 2, 3 phải đạt toàn bộ kịch bản kiểm thử trước nghiệm thu bàn giao; UC ưu tiên 1 phải đạt trước vận hành thử. Không còn lỗi nghiêm trọng/cao; lỗi trung bình còn lại phải có kế hoạch khắc phục được Chủ đầu tư chấp thuận.
2. **Nghiệm thu cảnh báo:** kiểm tra vượt ngưỡng, duy trì, phục hồi, dao động trạng thái (flapping), nhắc lại và tính đơn điệu của ngưỡng; kết quả phải đúng 100% theo quy tắc cảnh báo.
3. **Nghiệm thu điều khiển:** thử tại tối thiểu 03 TBA phân phối có thiết bị nhận lệnh; mỗi loại lệnh tối thiểu 05 lần. Các trường hợp hợp lệ phải được xử lý/phản hồi đúng hạn; các trường hợp vi phạm liên động hoặc điều kiện khóa phải bị chặn đúng. Kiểm tra các trường hợp như Đang công tác, chế độ Tại chỗ, lệnh hết hạn, mã lệnh trùng và yêu cầu phê duyệt hai người đối với ATM tổng.
4. **Nghiệm thu giao diện:** đối chiếu màn hình với wireframe, thành phần, kiểu dữ liệu, miền giá trị và thông báo lỗi; kiểm thử trên Chrome, Edge, Firefox, Safari, Android và iOS theo phạm vi phiên bản quy định trong hồ sơ.
5. **Nghiệm thu dữ liệu:** đối chiếu ERD vật lý, từ điển dữ liệu, DDL/migration, khả năng chống trùng, toàn vẹn dữ liệu, sao lưu và khôi phục theo RPO/RTO.
6. **Nghiệm thu tích hợp:** đối chiếu OpenAPI 3.x với Phụ lục VII; kiểm thử từng hệ thống nguồn/đích và lập biên bản, số liệu đối soát. Nguyên tắc đối soát được nêu: `Gửi = Nhận + Từ chối có lý do`.
7. **Nghiệm thu an toàn thông tin:** không còn lỗ hổng nghiêm trọng/cao; có chứng nhận rà soát bảo mật phần mềm nội bộ; hồ sơ đề xuất cấp độ được phê duyệt trước vận hành chính thức.

Đối với điều khiển, BA phải phân biệt rõ trạng thái yêu cầu, trạng thái truyền lệnh, phản hồi thiết bị và trạng thái thực tế được xác nhận. Không được xem “gửi lệnh thành công” là bằng chứng duy nhất cho thấy thiết bị đã thực hiện thành công. Quy tắc thao tác và liên động phải do đơn vị vận hành/chuyên gia OT phê duyệt.

### 30.7. Sản phẩm bàn giao

Sáu nhóm sản phẩm bàn giao được nêu:

| STT | Nhóm sản phẩm |
|---:|---|
| 1 | Mã nguồn, bộ cài đặt, tệp cấu hình đã che bí mật và hướng dẫn triển khai trên nền tảng container |
| 2 | Thiết kế kỹ thuật mức lập trình, ERD vật lý, DDL/migration và OpenAPI 3.x |
| 3 | Bộ kịch bản kiểm thử theo ma trận và kết quả thực hiện |
| 4 | Báo cáo kiểm thử hiệu năng, khôi phục, E2E và điều khiển tại hiện trường |
| 5 | Tài liệu hướng dẫn sử dụng, quản trị, vận hành; bảng kê phần mềm nền tảng và giấy phép |
| 6 | Hồ sơ đề xuất cấp độ và phương án bảo đảm an toàn thông tin theo cấp độ |

### 30.8. Công việc BA cần thực hiện từ Phụ lục X

| Nhóm công việc | Việc BA cần làm |
|---|---|
| Quản lý yêu cầu | Đối chiếu toàn bộ 265 UC với yêu cầu chức năng, mã và mức ưu tiên |
| Kiểm soát phạm vi | Kiểm tra UC có màn hình/cơ chế xử lý, API/giao thức và dữ liệu liên quan |
| Kiểm soát dữ liệu | Đối chiếu trường trên giao diện, đối tượng dữ liệu và từ điển dữ liệu |
| Truy vết kiểm thử | Kiểm tra mỗi yêu cầu/UC có Test Case và bằng chứng tương ứng |
| Nghiệm thu | Chuyển tiêu chí định tính/định lượng thành điều kiện kiểm chứng được |
| Quản lý thay đổi | Đánh giá tác động của thay đổi tới UC, màn hình, API, dữ liệu, Test Case và khối lượng dự toán |

Các câu hỏi rà soát trọng tâm:
- Có yêu cầu nào chưa được chuyển thành UC hoặc chưa có Test Case?
- Có UC nào chưa truy vết tới màn hình/cơ chế xử lý, API hoặc dữ liệu phù hợp?
- Test Case đã bao phủ luồng đúng, luồng sai/biên và phân quyền chưa?
- NFR có môi trường, cách đo, công thức và bằng chứng nghiệm thu rõ ràng chưa?
- Tiêu chí nghiệm thu điều khiển có được đơn vị vận hành phê duyệt và phân biệt rõ phản hồi phần mềm với trạng thái thiết bị thực tế không?
- Thay đổi yêu cầu có làm thay đổi độ phức tạp, điểm TBF hoặc khối lượng dự toán không?

### 30.9. Liên kết Phụ lục X với các phụ lục khác

- Phụ lục III cung cấp yêu cầu và mức ưu tiên để làm đầu vào truy vết.
- Phụ lục IV cung cấp UC, actor, luồng nghiệp vụ và điều kiện hậu xử lý.
- Phụ lục V cung cấp đối tượng dữ liệu để đối chiếu với từng UC.
- Phụ lục VII cung cấp API/giao thức và nội dung tích hợp.
- Phụ lục VIII, IX cung cấp màn hình để đối chiếu với UC và tiêu chí giao diện.
- Phụ lục X liên kết các thành phần trên với Test Case, NFR, bằng chứng và điều kiện nghiệm thu.

### 30.10. Kết luận BA từ Phụ lục X

Phụ lục X là tài liệu kiểm soát tính đầy đủ và khả năng nghiệm thu của phạm vi phần mềm. Giá trị lớn nhất đối với BA không chỉ nằm ở danh sách 265 UC mà ở khả năng truy vết xuyên suốt từ yêu cầu đến thiết kế, dữ liệu, tích hợp, kiểm thử và bàn giao.

BA nên duy trì ma trận truy vết như một tài liệu sống trong suốt dự án; mỗi thay đổi cần xác định rõ các UC, màn hình, API, đối tượng dữ liệu, Test Case, NFR và sản phẩm bàn giao bị ảnh hưởng. Các con số, ngưỡng và quy tắc trong phần tổng hợp này cần được kiểm tra lại với bản gốc Phụ lục X và các tài liệu được phê duyệt trước khi dùng làm baseline hợp đồng hoặc nghiệm thu.

## 31. Nhật ký cập nhật

| Phiên bản | Nội dung |
|---|---|
| 2.0 | Bổ sung phân tích Phụ lục X: ma trận truy vết 265 UC, phân loại/điểm TBF, NFR, kiểm thử E2E, 7 nhóm nghiệm thu, sản phẩm bàn giao và đầu việc BA |
