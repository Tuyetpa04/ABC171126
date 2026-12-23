# Báo cáo tìm hiểu dự án EVNNPC – Góc độ Business Analyst

> **Dự án:** Xây dựng phần mềm thu thập, giám sát tình trạng vận hành lưới điện của EVNNPC  
> **Ngày lập:** 23/12/2026  
> **Mục đích:** Báo cáo nhận thức ban đầu của BA về dự án, phục vụ trao đổi và đánh giá mức độ nắm bắt thông tin.  
> **Nguồn chính:** [Tổng hợp thông tin dự án EVNNPC – Góc độ BA](./Tong-hop-thong-tin-EVNNPC.md).

---

## 1. Tóm tắt điều hành

Dự án hướng tới xây dựng một nền tảng phần mềm tập trung để thu thập, chuẩn hóa, lưu trữ và giám sát dữ liệu vận hành từ thiết bị/hệ thống tại lưới điện EVNNPC; hỗ trợ hiển thị tình trạng thiết bị, phát hiện điều kiện bất thường, cảnh báo, tra cứu lịch sử và lập báo cáo. Một số nghiệp vụ điều khiển từ xa được đề cập nhưng phải giới hạn theo phạm vi được phê duyệt và quy trình an toàn vận hành.

Dưới góc độ BA, đây không đơn thuần là phần mềm quản lý danh mục thiết bị. Các vấn đề trọng tâm gồm:

1. Nghiệp vụ giám sát tại ba nhóm: TBA phân phối, nhiệt độ TBA 110 kV và ắc quy TBA 110 kV.
2. Luồng dữ liệu từ thiết bị/nguồn dữ liệu hiện trường đến hệ thống tập trung.
3. Quy tắc chất lượng dữ liệu, ngưỡng cảnh báo và vòng đời xử lý cảnh báo.
4. Phân quyền theo vai trò và phạm vi tổ chức/TBA/thiết bị.
5. Tích hợp hệ thống và yêu cầu phi chức năng về tải, độ trễ, sẵn sàng, lưu trữ.
6. Kiểm soát chặt chẽ các nghiệp vụ điều khiển từ xa nếu thuộc phạm vi triển khai.

## 2. Thông tin tổng quan

| Nội dung | Thông tin tổng hợp |
|---|---|
| Tên dự án | Xây dựng phần mềm thu thập, giám sát tình trạng vận hành lưới điện của EVNNPC |
| Chủ đầu tư theo tài liệu tổng hợp | Công ty Công nghệ thông tin Điện lực miền Bắc (NPCIT) |
| Nhóm dự án | Nhóm C |
| Nguồn vốn | Vốn KHCB của EVNNPC |
| Thời gian thực hiện | 2026–2027 |
| Tổng dự toán được nêu | 10.345.776.145 đồng |

Các thông tin trên được trích từ tài liệu tổng hợp BA, cần đối chiếu hồ sơ BCKTKT và quyết định/phê duyệt chính thức trước khi sử dụng làm căn cứ quản lý dự án.

## 3. Bối cảnh và mục tiêu nghiệp vụ

### 3.1. Bối cảnh/vấn đề

Tài liệu tổng hợp nêu các vấn đề hiện trạng chính:

- Dữ liệu giám sát phân tán trên nhiều thiết bị, phần mềm và nhà cung cấp.
- Một số hoạt động kiểm tra còn phụ thuộc nhân viên đến hiện trường.
- Chưa thu thập tập trung, liên tục và đồng nhất cho toàn bộ phạm vi.
- Khả năng phát hiện bất thường và cảnh báo sớm còn hạn chế ở một số hạng mục.
- Khó theo dõi lịch sử, xu hướng và tình trạng tổng thể thiết bị trên phạm vi toàn Tổng công ty.
- PMIS, OMS và phần mềm quản lý máy biến áp đã hỗ trợ một phần nhưng chưa đáp ứng đầy đủ nhu cầu giám sát chi tiết của dự án.

### 3.2. Mục tiêu kỳ vọng

- Tập trung dữ liệu giám sát từ các nguồn/thiết bị.
- Theo dõi tình trạng vận hành thiết bị thường xuyên hơn.
- Phát hiện và thông báo bất thường kịp thời theo quy tắc được xác nhận.
- Hỗ trợ quản lý kỹ thuật, tra cứu lịch sử và báo cáo.
- Hỗ trợ định hướng bảo trì theo tình trạng thiết bị (CBM).

Không mặc định AI hoặc dự báo sự cố là phạm vi đầu tư hiện tại nếu tài liệu được phê duyệt không quy định.

## 4. Phạm vi nghiệp vụ nhận diện

| Nhóm nghiệp vụ | Nội dung giám sát chính | Đầu ra nghiệp vụ |
|---|---|---|
| TBA phân phối | Thông số điện, nhiệt độ MBA, trạng thái thiết bị; tín hiệu RMU/Recloser/LBS theo phạm vi tích hợp | Màn hình giám sát, cảnh báo, lịch sử, báo cáo |
| TBA 110 kV – nhiệt độ | Dữ liệu camera nhiệt/cảm biến, điểm đo, trạng thái kết nối, xu hướng nhiệt độ | Giá trị hiện tại, biểu đồ, sơ đồ/layout nếu được duyệt, cảnh báo |
| TBA 110 kV – ắc quy | Điện áp pin/chuỗi, dòng điện, nội trở, điện trở kết nối, nhiệt độ và trạng thái | Tình trạng pin/chuỗi, xu hướng, cảnh báo, báo cáo |
| Chức năng dùng chung | Quản trị người dùng, phân quyền, danh mục, tiếp nhận dữ liệu, cảnh báo, báo cáo, nhật ký, tích hợp, Web/Mobile | Quản trị và khai thác hệ thống tập trung |
| Điều khiển từ xa | Một số thao tác được nêu trong tài liệu, có kiểm soát quyền, phê duyệt và điều kiện an toàn | Lệnh, phản hồi, trạng thái thực tế và nhật ký |

### 4.1. Phạm vi cần đặc biệt xác nhận

- Danh mục chính xác thiết bị, thông số, điểm đo và điểm điều khiển.
- Hạng mục nào chỉ giám sát, hạng mục nào có điều khiển.
- Đơn vị/địa bàn/TBA được triển khai trong từng giai đoạn.
- Phạm vi Web và Mobile.
- Danh sách báo cáo, biểu đồ, sơ đồ và màn hình phải bàn giao.

## 5. Sơ đồ tổng quan giải pháp nghiệp vụ

Sơ đồ dưới đây là mô hình khái niệm để BA trao đổi; không thay thế kiến trúc kỹ thuật được phê duyệt.

```mermaid
flowchart LR
    A["Thiết bị/cảm biến tại TBA"] --> B["Kênh truyền và giao thức"]
    C["Hệ thống nguồn: PMIS, OMS, OCC/SCADA..."] --> D["Lớp tích hợp/tiếp nhận"]
    B --> D
    D --> E["Kiểm tra và chuẩn hóa dữ liệu"]
    E --> F["Lưu trữ dữ liệu"]
    F --> G["Giám sát Web/Mobile"]
    F --> H["Đánh giá điều kiện cảnh báo"]
    H --> I["Thông báo và quản lý cảnh báo"]
    G --> J["Tra cứu, thống kê, báo cáo"]
    I --> J
    K["Quản trị danh mục, người dùng, phân quyền"] --> D
    K --> G
    K --> I
```

### 5.1. Luồng giá trị cốt lõi

**Nguồn dữ liệu → Thu thập → Kiểm tra/chuẩn hóa → Lưu trữ → Giám sát → Đánh giá ngưỡng → Cảnh báo → Tra cứu/báo cáo.**

Các điểm BA cần làm rõ ở từng bước:

- Nguồn dữ liệu nào chịu trách nhiệm cung cấp và mã định danh nào được sử dụng?
- Chu kỳ gửi/nhận dữ liệu và yêu cầu độ trễ?
- Dữ liệu thiếu, trùng, đến muộn, sai timestamp hoặc không đảm bảo chất lượng được xử lý thế nào?
- Ngưỡng cảnh báo do ai cung cấp, phê duyệt và thay đổi?
- Cảnh báo được gửi cho ai, qua kênh nào và có cần xác nhận/đóng cảnh báo không?

## 6. Quy trình nghiệp vụ khái quát

### 6.1. Thu thập và giám sát

```mermaid
flowchart TD
    A["Thiết bị phát sinh dữ liệu"] --> B["Truyền dữ liệu về hệ thống"]
    B --> C["Tiếp nhận và kiểm tra"]
    C --> D{"Dữ liệu hợp lệ?"}
    D -- "Không" --> E["Ghi nhận lỗi/chất lượng dữ liệu"]
    E --> F["Theo dõi và xử lý dữ liệu lỗi"]
    D -- "Có" --> G["Chuẩn hóa và lưu trữ"]
    G --> H["Hiển thị thông số/trạng thái"]
    H --> I["Đánh giá theo quy tắc/ngưỡng"]
    I --> J{"Có điều kiện cảnh báo?"}
    J -- "Có" --> K["Tạo và gửi cảnh báo"]
    J -- "Không" --> L["Tiếp tục giám sát"]
    K --> M["Lưu lịch sử, phục vụ tra cứu/báo cáo"]
    L --> M
```

### 6.2. Vòng đời cảnh báo – khung cần xác nhận

Các trạng thái như mới phát sinh, đã gửi, đã tiếp nhận, đang xử lý, đã xử lý/đóng chỉ là khung phân tích. Cần xác nhận trạng thái chính thức, vai trò được chuyển trạng thái, điều kiện đóng/mở lại, xử lý cảnh báo lặp và lưu vết.

### 6.3. Điều khiển từ xa

Tài liệu tổng hợp đề cập các cơ chế như SBO, ủy quyền, liên động, cờ “Đang công tác”, phê duyệt hai người đối với một số thao tác và nhật ký bất biến. BA cần thu thập quy trình/chính sách chính thức từ chuyên gia vận hành và phụ lục được duyệt.

**Nguyên tắc bắt buộc khi đặc tả:** phân biệt trạng thái yêu cầu, trạng thái phê duyệt, trạng thái gửi lệnh, xác nhận nhận lệnh và trạng thái thực tế của thiết bị. Không coi việc gửi lệnh thành công là bằng chứng thiết bị đã thực hiện thành công. BA không tự thiết kế hoặc suy diễn quy tắc thao tác thiết bị.

## 7. Stakeholder và phân quyền

### 7.1. Stakeholder sơ bộ

| Nhóm | Vai trò/quan tâm |
|---|---|
| NPCIT | Chủ đầu tư/quản lý hệ thống theo hồ sơ |
| Ban Kỹ thuật EVNNPC | Quản lý kỹ thuật cấp Tổng công ty, theo dõi và báo cáo |
| Công ty Điện lực | Quản lý kỹ thuật theo đơn vị |
| Điện lực | Vận hành trực tiếp, theo dõi thông số và cảnh báo |
| Xí nghiệp Cao thế | Quản lý vận hành TBA 110 kV |
| Người được ủy quyền điều khiển | Thực hiện thao tác theo thẩm quyền |
| Đơn vị phát triển/tích hợp | Phân tích, xây dựng và tích hợp giải pháp |

### 7.2. Ma trận quyền cần xây dựng

Cần phân tích độc lập hai chiều:

- **Quyền chức năng:** xem, tạo, sửa, xóa, cấu hình, xác nhận, xử lý, phê duyệt, điều khiển, xuất báo cáo.
- **Phạm vi dữ liệu:** Tổng công ty, PC, Điện lực, Xí nghiệp, TBA, thiết bị.

Các quyền đặc biệt cần làm rõ: cấu hình ngưỡng, quản lý danh mục, cấp/thu hồi ủy quyền, phê duyệt lệnh và xem nhật ký.

## 8. Dữ liệu và tích hợp

### 8.1. Nhóm dữ liệu chính

| Nhóm dữ liệu | Thuộc tính cần phân tích |
|---|---|
| Tổ chức | Mã/tên đơn vị, cấp tổ chức, quan hệ trực thuộc |
| TBA | Mã, tên, loại, địa chỉ, đơn vị quản lý |
| Thiết bị | Mã, tên, loại, hãng/model, TBA, trạng thái |
| Điểm đo | Mã điểm đo, thông số, đơn vị đo, nguồn |
| Dữ liệu đo | Giá trị, timestamp, chất lượng, nguồn phát sinh |
| Cảnh báo | Loại, mức độ, điều kiện, thời điểm, giá trị, trạng thái |
| Điều khiển | Lệnh, điểm điều khiển, người tạo/duyệt, kết quả |
| Người dùng | Tài khoản, vai trò, đơn vị, phạm vi dữ liệu |
| Nhật ký | Người thao tác, hành động, thời điểm, đối tượng, kết quả |

### 8.2. Hệ thống liên quan được nêu

AD, SSO/OIDC, HRMS, PMIS, OMS, QLMBA, OCC/SCADA, kho dữ liệu và ECP được liệt kê trong tài liệu tổng hợp. Mục đích, chiều trao đổi, tần suất, trường dữ liệu và trách nhiệm của từng hệ thống phải được xác minh theo phụ lục tích hợp; không mặc định tất cả đều tích hợp hai chiều.

### 8.3. Nội dung BA cần có trong đặc tả tích hợp

- Mục đích nghiệp vụ, nguồn và đích dữ liệu.
- Chiều trao đổi, tần suất và điều kiện kích hoạt.
- Mapping trường, kiểu dữ liệu, đơn vị đo, mã định danh.
- Protocol/API, endpoint và phiên bản.
- Xác thực, phân quyền, mã hóa.
- Timeout, retry, chống xử lý trùng, lưu đệm và đồng bộ bù.
- Logging, monitoring, đối soát và đầu mối xử lý lỗi.

## 9. Yêu cầu phi chức năng đáng chú ý

Các chỉ tiêu dưới đây được nêu trong tài liệu tổng hợp và cần đối chiếu hồ sơ gốc, điều kiện đo và phạm vi áp dụng.

| Chỉ tiêu | Giá trị được tổng hợp |
|---|---:|
| Tính sẵn sàng | ≥ 99,5%/tháng |
| RTO | ≤ 4 giờ |
| RPO | ≤ 15 phút với CSDL nghiệp vụ |
| Năng lực thu thập trung bình | 7.400 giá trị/giây |
| Năng lực thu thập đỉnh | ≥ 100.000 giá trị/giây |
| Độ trễ lưu trữ | p95 ≤ 10 giây |
| Độ trễ cảnh báo | p95 ≤ 30 giây |
| Phản hồi màn hình tra cứu | p95 ≤ 3 giây |
| Người dùng đồng thời | ≥ 300 |
| Dữ liệu đo gốc trực tuyến | 12 tháng |
| Khả năng mở rộng | Tăng 50% số TBA bằng mở rộng ngang |

BA cần chuyển các chỉ tiêu thành tiêu chí có thể kiểm thử: điều kiện tải, dữ liệu đầu vào, cách đo, thời gian đo, phạm vi dịch vụ và kết quả mong đợi.

## 10. Rủi ro và vấn đề cần quản lý

| Vấn đề | Tác động tiềm ẩn | Hành động BA |
|---|---|---|
| Nhiều hãng/chuẩn dữ liệu | Khó tích hợp và chuẩn hóa | Lập data dictionary, mapping tín hiệu |
| Mã thiết bị không thống nhất | Sai liên kết dữ liệu | Xác định master data và khóa định danh |
| Dữ liệu thiếu/trùng/đến muộn | Sai lệch giám sát | Đặc tả quy tắc chất lượng dữ liệu |
| Ngưỡng cảnh báo chưa rõ | Cảnh báo sai hoặc bỏ sót | Xác nhận với chuyên gia kỹ thuật |
| Cảnh báo quá nhiều/lặp | Người dùng bỏ sót | Đặc tả chống lặp, phân cấp, định tuyến |
| Phân quyền chưa rõ | Truy cập vượt phạm vi | Xây dựng ma trận quyền và test theo vai trò |
| Lệnh không có phản hồi rõ ràng | Không xác định được kết quả thực tế | Đặc tả máy trạng thái và đối soát |
| Dữ liệu lịch sử lớn | Ảnh hưởng hiệu năng/chi phí | Xác định lưu trữ, phân tầng và truy vấn |
| API thay đổi | Gián đoạn tích hợp | Quản lý version và quy trình thay đổi |

## 11. Kế hoạch BA tiếp theo

| Ưu tiên | Công việc | Đầu ra |
|---:|---|---|
| 1 | Đọc và mô hình hóa quy trình tại Phụ lục I | AS-IS/TO-BE, danh sách điểm cần xác nhận |
| 2 | Rà soát Actor, yêu cầu người dùng, chức năng và 265 Use Case được nêu | Actor list, Use Case inventory, gap/duplicate list |
| 3 | Rà soát quy tắc cảnh báo và thiết kế Web | Business rules, danh sách màn hình, trạng thái cảnh báo |
| 4 | Rà soát đặc tả API và mapping tín hiệu | Integration inventory, interface/data mapping |
| 5 | Rà soát CSDL và từ điển dữ liệu | Data dictionary, ERD review comments |
| 6 | Rà soát Mobile và phân quyền | Permission matrix, mobile requirement list |
| 7 | Xây dựng truy vết và kịch bản nghiệm thu | RTM, UAT scenarios, acceptance criteria |

### 11.1. Các phụ lục cần ưu tiên

Thứ tự đọc đề xuất từ tài liệu tổng hợp:

**I → II → III → IV → IX → VII → V → VI → VIII → X.**

Đặc biệt, cần lấy đúng nội dung phụ lục để xác minh quy trình, yêu cầu, 265 Use Case, quy tắc cảnh báo, API, dữ liệu, giao diện và tiêu chí nghiệm thu. Việc thuyết minh liệt kê phụ lục không đồng nghĩa các phụ lục đã có đầy đủ trong bộ file đang làm việc.

## 12. Câu hỏi cần đưa vào buổi khảo sát

1. Quy trình giám sát hiện tại của từng nhóm TBA đang diễn ra thế nào và điểm khó khăn lớn nhất là gì?
2. Danh mục TBA, thiết bị, điểm đo và mã định danh chuẩn lấy từ hệ thống nào?
3. Những hãng thiết bị/protocol nào nằm trong phạm vi triển khai?
4. Chu kỳ thu thập và yêu cầu độ trễ của từng nhóm thông số là bao nhiêu?
5. Quy tắc chất lượng dữ liệu và xử lý mất kết nối được xác định thế nào?
6. Ai định nghĩa/phê duyệt ngưỡng cảnh báo? Cảnh báo có các mức độ và trạng thái nào?
7. Ai nhận, xác nhận, phân công, xử lý và đóng cảnh báo?
8. Phân quyền được tổ chức theo vai trò và đơn vị/TBA ra sao?
9. Danh mục thao tác điều khiển nào thực sự thuộc phạm vi dự án và quy trình phê duyệt chính thức là gì?
10. Mỗi hệ thống tích hợp cung cấp dữ liệu gì, theo chiều nào, tần suất nào và ai chịu trách nhiệm khi lỗi?
11. Các chỉ tiêu NFR được đo trong điều kiện tải và phạm vi nào?
12. Tiêu chí nghiệm thu được truy vết từ yêu cầu, Use Case và NFR như thế nào?

## 13. Kết luận BA

Nhận thức ban đầu cho thấy dự án có độ phức tạp đáng kể ở ba lớp liên quan chặt chẽ: **nghiệp vụ vận hành điện – dữ liệu/thiết bị hiện trường – nền tảng phần mềm và tích hợp**. BA cần ưu tiên hiểu đúng quy trình vận hành, danh mục tín hiệu/điểm đo, quy tắc cảnh báo, phân quyền và các luồng tích hợp trước khi đi sâu đặc tả màn hình.

Các sơ đồ trong báo cáo là mô hình khái niệm phục vụ trao đổi, không phải thiết kế được phê duyệt. Các con số, danh sách hệ thống và chức năng cần được kiểm tra lại trên hồ sơ gốc và xác nhận với chủ đầu tư/đơn vị nghiệp vụ.

---

## 14. Nhật ký cập nhật

| Phiên bản | Ngày | Nội dung |
|---|---|---|
| 1.0 | 23/12/2026 | Tạo báo cáo tìm hiểu ban đầu dựa trên tài liệu tổng hợp thông tin dự án EVNNPC – góc độ BA |
