# Tổng hợp thông tin dự án EVNNPC – Góc độ Business Analyst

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

## 3. Phạm vi nghiệp vụ

Có thể chia phạm vi nghiệp vụ thành ba nhóm chính và các chức năng dùng chung.

### 3.1. Giám sát TBA phân phối

Các nội dung nghiệp vụ cần phân tích:

- Giám sát nhiệt độ MBA và các điểm đo liên quan.
- Giám sát thông số điện: điện áp, dòng điện, công suất, hệ số công suất, góc lệch pha.
- Giám sát trạng thái thiết bị và tín hiệu liên quan.
- Giám sát mức dầu, rơle Gas và các tín hiệu khác nếu thuộc danh mục được duyệt.
- Giám sát sự cố/trạng thái RMU, Recloser, LBS theo phạm vi tích hợp.
- Cảnh báo quá tải, lệch pha, quá nhiệt và các bất thường được cấu hình.
- Tra cứu dữ liệu lịch sử và báo cáo.
- Một số chức năng điều khiển từ xa có kiểm soát theo phạm vi được phê duyệt.

### 3.2. Giám sát nhiệt độ TBA 110 kV

- Quản lý TBA, thiết bị đo, camera nhiệt/cảm biến và điểm đo.
- Tiếp nhận dữ liệu nhiệt độ và trạng thái kết nối.
- Hiển thị nhiệt độ theo thiết bị/điểm đo.
- Hiển thị sơ đồ một sợi (Single Line Diagram) và bố trí thiết bị (Layout) nếu được quy định.
- Theo dõi xu hướng, lịch sử nhiệt độ.
- Đánh giá ngưỡng và phát cảnh báo quá nhiệt/mất kết nối.
- Tra cứu và lập báo cáo.

### 3.3. Giám sát ắc quy TBA 110 kV

Nhóm thông số được đề cập trong phân tích gồm:

- Điện áp từng pin và điện áp chuỗi.
- Dòng điện.
- Nội trở pin.
- Điện trở kết nối.
- Nhiệt độ pin và nhiệt độ môi trường.
- Trạng thái thiết bị/chuỗi và chất lượng dữ liệu.

Nghiệp vụ tổng quát: thu thập → kiểm tra dữ liệu → hiển thị → so sánh ngưỡng → cảnh báo → lưu lịch sử → báo cáo.

### 3.4. Chức năng dùng chung

- Quản trị người dùng, vai trò và phân quyền.
- Quản lý danh mục tổ chức, TBA, thiết bị và điểm đo.
- Tiếp nhận, chuẩn hóa và lưu trữ dữ liệu.
- Quản lý cảnh báo.
- Báo cáo, thống kê và tra cứu lịch sử.
- Tích hợp và chia sẻ dữ liệu.
- Web và Mobile App theo phạm vi được duyệt.
- Nhật ký hệ thống và nhật ký nghiệp vụ.

### 3.5. Phân biệt các nhóm giám sát

| Tiêu chí | TBA phân phối | TBA 110 kV – nhiệt độ | TBA 110 kV – ắc quy |
|---|---|---|---|
| Trọng tâm | Thông số điện, nhiệt độ, trạng thái thiết bị | Nhiệt độ thiết bị/điểm đo | Tình trạng pin và chuỗi ắc quy |
| Nguồn dữ liệu | Cảm biến, bộ thu phát, OCC/SCADA và nguồn liên quan | Camera nhiệt/cảm biến nhiệt | Bộ giám sát ắc quy/module đo |
| Đầu ra | Màn hình giám sát, cảnh báo, báo cáo | Nhiệt độ, biểu đồ, sơ đồ/layout, cảnh báo | Thông số pin, xu hướng, cảnh báo |
| Điều khiển | Có một số điểm điều khiển từ xa theo phạm vi | Không mặc định có điều khiển | Không mặc định có điều khiển |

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
| Kho dữ liệu | Chia sẻ/khai thác dữ liệu |
| ECP | Trao đổi dữ liệu qua API |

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
