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

## 16. Nhật ký cập nhật

| Phiên bản | Nội dung |
|---|---|
| 1.0 | Tổng hợp thông tin dự án và phân tích định hướng BA từ thuyết minh BCKTKT và nội dung trao đổi |

