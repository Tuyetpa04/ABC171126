# BÁO CÁO TỔNG QUAN KẾT QUẢ TÌM HIỂU DỰ ÁN

## Xây dựng phần mềm Thu thập, giám sát tình trạng vận hành lưới điện của EVNNPC

| Thông tin | Nội dung |
|---|---|
| Dự án | Xây dựng phần mềm Thu thập, giám sát tình trạng vận hành lưới điện của EVNNPC |
| Phạm vi báo cáo | Tổng hợp thông tin và phân tích sơ bộ từ bộ tài liệu dự án |
| Thời gian tìm hiểu | 23–24/12/2026 |
| Phiên bản | 1.0 |

---

## 1. TÓM TẮT ĐIỀU HÀNH

Dự án **Xây dựng phần mềm Thu thập, giám sát tình trạng vận hành lưới điện của EVNNPC** được triển khai nhằm hình thành một hệ thống giám sát tập trung, giúp thu thập và theo dõi thông tin vận hành từ các thiết bị, trạm điện trên lưới. Thay vì dữ liệu được khai thác phân tán qua nhiều nguồn, hệ thống hướng tới việc tập hợp thông tin về một đầu mối để người dùng thuận tiện theo dõi, tra cứu và nắm bắt tình trạng thiết bị.

Phần mềm tập trung vào ba nhóm đối tượng: trạm biến áp phân phối, nhiệt độ tại trạm biến áp 110 kV và hệ thống ắc quy tại trạm biến áp 110 kV. Đây là ba nhóm nghiệp vụ giám sát nổi bật, bên cạnh các chức năng quản trị, tích hợp, cảnh báo, báo cáo và các chức năng hỗ trợ vận hành khác. Với các nhóm nghiệp vụ này, hệ thống không chỉ hiển thị thông số và trạng thái vận hành mà còn hỗ trợ theo dõi diễn biến dữ liệu, phát hiện trường hợp vượt ngưỡng cấu hình, gửi cảnh báo và lưu lại thông tin phục vụ tra cứu, quản lý.

Để đáp ứng các nhu cầu trên, phần mềm cần kết nối với thiết bị và các nguồn dữ liệu liên quan, tổ chức tiếp nhận, chuẩn hóa, lưu trữ và cung cấp dữ liệu trên nền tảng Web/Mobile. Một số nghiệp vụ điều khiển từ xa cũng được đề cập trong tài liệu; phạm vi thực hiện cụ thể cần tuân theo yêu cầu, điều kiện vận hành và cơ chế phân quyền được phê duyệt.

Bộ tài liệu hiện thể hiện quy mô gồm **265 Use Case, 54 màn hình Web, 10 màn hình Mobile, 26 API và 35 quy tắc cảnh báo**. Bên cạnh phạm vi chức năng, dự án cũng đặt ra các yêu cầu đáng chú ý về khả năng tiếp nhận dữ liệu lớn, tốc độ xử lý, tính sẵn sàng, phục hồi và mở rộng hệ thống.

Báo cáo này tổng hợp những thông tin chính đã tìm hiểu từ hồ sơ dự án, qua đó phác họa bức tranh chung về mục tiêu, phạm vi nghiệp vụ, các nhóm chức năng và những vấn đề cần tiếp tục làm rõ. Các sơ đồ trong báo cáo được xây dựng nhằm hỗ trợ hình dung và trao đổi về hệ thống ở góc độ phân tích nghiệp vụ; không thay thế tài liệu thiết kế hoặc các nội dung đã được phê duyệt chính thức.

## 2. THÔNG TIN CHUNG VỀ DỰ ÁN

### 2.1. Thông tin dự án

- **Tên dự án:** Xây dựng phần mềm Thu thập, giám sát tình trạng vận hành lưới điện của EVNNPC.
- **Chủ đầu tư:** NPCIT theo nội dung thuyết minh báo cáo kinh tế - kỹ thuật.
- **Nguồn vốn:** Vốn của EVNNPC.
- **Nhóm dự án:** Nhóm C.
- **Thời gian thực hiện:** 2026–2027.
- **Tổng mức đầu tư dự kiến:** 10.345.776.145 đồng.

### 2.2. Bối cảnh và bài toán nghiệp vụ

Từ nội dung tài liệu, bài toán trọng tâm của dự án là tổ chức thu thập và giám sát dữ liệu vận hành lưới điện theo hướng tập trung. Dữ liệu liên quan đến tình trạng thiết bị được tạo ra từ nhiều loại thiết bị và nguồn thu thập khác nhau; do đó cần có cơ chế tiếp nhận, chuẩn hóa, lưu trữ và khai thác thống nhất.

Các nhu cầu nghiệp vụ chính gồm:

- Theo dõi tập trung tình trạng và thông số vận hành của thiết bị.
- Hạn chế sự phụ thuộc vào việc kiểm tra, tổng hợp thông tin thủ công.
- Theo dõi diễn biến thông số và lịch sử vận hành.
- Phát hiện trường hợp thông số bất thường hoặc vượt ngưỡng cấu hình.
- Cung cấp thông tin cảnh báo để hỗ trợ người vận hành tiếp nhận và xử lý.
- Lưu trữ dữ liệu phục vụ tra cứu, thống kê và công tác quản lý vận hành.

### 2.3. Mục tiêu hệ thống

Hệ thống hướng tới các năng lực chính:

1. Thu thập dữ liệu từ thiết bị và các nguồn dữ liệu liên quan.
2. Tiếp nhận, kiểm tra, chuẩn hóa và lưu trữ dữ liệu.
3. Quản lý thông tin trạm, thiết bị, điểm đo và thông số giám sát.
4. Hiển thị tình trạng vận hành, thông số và lịch sử trên giao diện giám sát.
5. Cấu hình ngưỡng, phát sinh và quản lý cảnh báo.
6. Hỗ trợ tra cứu, thống kê và lập báo cáo.
7. Hỗ trợ các nghiệp vụ điều khiển từ xa trong phạm vi được phê duyệt và phân quyền.

## 3. PHẠM VI NGHIỆP VỤ TRỌNG TÂM

### 3.1. Giám sát trạm biến áp phân phối

**Đối tượng giám sát** được đề cập gồm:

- Máy biến áp (MBA).
- RMU.
- Recloser.
- LBS.
- Các thiết bị và điểm đo liên quan.

**Nhóm thông tin giám sát** có thể bao gồm thông số điện, trạng thái thiết bị, nhiệt độ và các thông số khác theo cấu hình thu thập.

**Mục đích nghiệp vụ:** theo dõi tình trạng vận hành, nhận diện các dấu hiệu bất thường như quá tải, mất cân bằng pha hoặc nhiệt độ tăng cao, từ đó hỗ trợ phát cảnh báo và công tác quản lý vận hành.

### 3.2. Giám sát nhiệt độ tại trạm biến áp 110 kV

Nghiệp vụ tập trung theo dõi nhiệt độ tại các vị trí, thiết bị và điểm kết nối trong trạm.

Các thông tin cần quản lý, khai thác gồm:

- Giá trị nhiệt độ đo được.
- Vị trí hoặc đối tượng đo.
- Lịch sử và xu hướng thay đổi nhiệt độ.
- Trạng thái kết nối và tình trạng dữ liệu.
- Cảnh báo khi nhiệt độ vượt ngưỡng cấu hình.

### 3.3. Giám sát hệ thống ắc quy tại trạm biến áp 110 kV

Nghiệp vụ theo dõi tình trạng hệ thống ắc quy thông qua các thông số:

- Điện áp từng cell hoặc chuỗi ắc quy.
- Dòng điện.
- Điện trở nội.
- Điện trở kết nối.
- Nhiệt độ ắc quy và môi trường.
- Trạng thái, chất lượng hệ thống ắc quy.

**Mục đích nghiệp vụ:** hỗ trợ đánh giá tình trạng hệ thống ắc quy và nhận biết các trường hợp thông số có dấu hiệu bất thường.

## 4. MÔ HÌNH TỔNG QUAN HỆ THỐNG

### 4.1. Sơ đồ luồng dữ liệu tổng quát

```mermaid
flowchart TB
    subgraph FIELD["Nguồn dữ liệu hiện trường"]
        D1["TBA phân phối"]
        D2["TBA 110 kV - Giám sát nhiệt độ"]
        D3["Hệ thống ắc quy"]
    end
    D1 --> G["Thu thập dữ liệu<br/>Gateway / Kết nối / Giao thức"]
    D2 --> G
    D3 --> G
    G --> P["Nền tảng phần mềm"]
    P --> I["Tiếp nhận dữ liệu"]
    P --> V["Kiểm tra và chuẩn hóa"]
    P --> S["Lưu trữ dữ liệu"]
    I --> M["Giám sát trực quan<br/>Dashboard / Thông số / Trạng thái / Lịch sử"]
    V --> M
    S --> M
    I --> A["Quản lý cảnh báo<br/>Kiểm tra ngưỡng / Phát sinh / Theo dõi / Tra cứu"]
    V --> A
    S --> A
    M --> U["Người sử dụng"]
    A --> U
    U --> U1["Theo dõi tình trạng vận hành"]
    U --> U2["Tra cứu dữ liệu"]
    U --> U3["Tiếp nhận và xử lý cảnh báo"]
    U --> U4["Lập và khai thác báo cáo"]
    U --> U5["Điều khiển theo quyền"]
```

*Sơ đồ thể hiện góc nhìn luồng nghiệp vụ và dữ liệu ở mức khái quát; không phải sơ đồ kiến trúc kỹ thuật chính thức.*

### 4.2. Sơ đồ phân rã nhóm chức năng

```mermaid
flowchart TB
    SYS["Phần mềm thu thập, giám sát tình trạng vận hành lưới điện"]
    SYS --> F1["1. Quản trị hệ thống"]
    F1 --> F11["Quản lý người dùng"]
    F1 --> F12["Quản lý vai trò và phân quyền"]
    F1 --> F13["Quản lý cấu hình"]
    SYS --> F2["2. Quản lý dữ liệu thiết bị"]
    F2 --> F21["Danh mục đơn vị/trạm"]
    F2 --> F22["Danh mục thiết bị"]
    F2 --> F23["Danh mục thông số, điểm đo"]
    F2 --> F24["Cấu hình thu thập dữ liệu"]
    SYS --> F3["3. Giám sát TBA phân phối"]
    SYS --> F4["4. Giám sát nhiệt độ TBA 110 kV"]
    SYS --> F5["5. Giám sát hệ thống ắc quy TBA 110 kV"]
    SYS --> F6["6. Quản lý cảnh báo"]
    F6 --> F61["Cấu hình ngưỡng"]
    F6 --> F62["Phát sinh cảnh báo"]
    F6 --> F63["Theo dõi và tra cứu cảnh báo"]
    SYS --> F7["7. Báo cáo và thống kê"]
    SYS --> F8["8. Điều khiển từ xa"]
    F8 --> F81["Gửi lệnh điều khiển"]
    F8 --> F82["Theo dõi phản hồi và kết quả"]
    SYS --> F9["9. Tích hợp hệ thống"]
    SYS --> F10["10. Ứng dụng Web/Mobile"]
```

*Đây là cách phân nhóm chức năng phục vụ phân tích tổng quan. Cần đối chiếu với danh mục chức năng và Use Case chính thức trước khi sử dụng làm baseline.*

### 4.3. Luồng nghiệp vụ cảnh báo khái quát

```mermaid
flowchart TD
    D["Dữ liệu từ thiết bị"] --> R["Tiếp nhận dữ liệu"]
    R --> C["Kiểm tra và xử lý dữ liệu"]
    C --> T{"Đối chiếu ngưỡng cấu hình"}
    T -->|"Không vượt ngưỡng"| M["Tiếp tục giám sát"]
    M --> R
    T -->|"Vượt ngưỡng"| A["Phát sinh cảnh báo"]
    A --> N["Hiển thị / Thông báo"]
    N --> U["Người dùng tiếp nhận"]
    U --> H["Theo dõi, xử lý"]
    H --> L["Lưu lịch sử cảnh báo"]
```

Luồng trên mô tả chuỗi xử lý tổng quát. Các trạng thái cảnh báo, quy tắc chuyển trạng thái, cơ chế xác nhận và trách nhiệm xử lý cần được làm rõ theo đặc tả nghiệp vụ chi tiết.

## 5. TÍCH HỢP HỆ THỐNG VÀ CÔNG NGHỆ LIÊN QUAN

### 5.1. Các hệ thống được đề cập

Trong tài liệu có đề cập đến các hệ thống/thành phần liên quan sau:

| Hệ thống/thành phần | Vai trò khái quát cần xác định |
|---|---|
| AD/SSO | Xác thực và quản lý truy cập |
| HRMS | Thông tin nhân sự |
| PMIS | Hệ thống nghiệp vụ liên quan |
| OMS | Hệ thống nghiệp vụ liên quan |
| QLMBA | Hệ thống nghiệp vụ liên quan |
| OCC/SCADA | Hệ thống vận hành/nguồn dữ liệu cần làm rõ phạm vi kết nối |
| Data Warehouse | Khai thác, tổng hợp dữ liệu |
| ECP | Hệ thống liên quan được đề cập trong tài liệu |

### 5.2. Giao thức và công nghệ

Các giao thức/công nghệ được nhắc đến gồm MQTT, Modbus TCP và IEC 104.

### 5.3. Các nội dung cần làm rõ khi phân tích tích hợp

Đối với từng kết nối, cần xác định tối thiểu:

- Hệ thống nguồn và hệ thống đích.
- Chiều trao đổi dữ liệu.
- Danh mục dữ liệu và quy tắc mapping.
- Giao thức, phương thức kết nối và cơ chế xác thực.
- Tần suất hoặc điều kiện đồng bộ.
- Cơ chế xử lý lỗi, mất kết nối và gửi lại dữ liệu.
- Đơn vị chịu trách nhiệm quản lý, vận hành và hỗ trợ kết nối.

## 6. QUY MÔ VÀ CÁC YÊU CẦU PHI CHỨC NĂNG ĐÁNG CHÚ Ý

### 6.1. Thống kê quy mô theo Phụ lục X

| Hạng mục | Số lượng |
|---|---:|
| Use Case | 265 |
| Màn hình Web | 54 |
| Màn hình Mobile | 10 |
| API | 26 |
| Quy tắc cảnh báo | 35 |
| Yêu cầu phi chức năng định lượng | 15 |
| Use Case đơn giản | 45 |
| Use Case trung bình | 138 |
| Use Case phức tạp | 82 |
| TBF | 2.835 |

### 6.2. Một số chỉ tiêu phi chức năng

| Nhóm yêu cầu | Chỉ tiêu được nêu trong tài liệu |
|---|---|
| Độ sẵn sàng | Tối thiểu 99,5%/tháng |
| Khả năng phục hồi | RTO không quá 4 giờ |
| RPO cơ sở dữ liệu nghiệp vụ | Không quá 15 phút |
| RPO cơ sở dữ liệu chuỗi thời gian | Không quá 1 giờ |
| Năng lực tiếp nhận dữ liệu trung bình | 7.400 giá trị/giây |
| Năng lực tiếp nhận dữ liệu tải đỉnh | Tối thiểu 100.000 giá trị/giây |
| Độ trễ tiếp nhận và lưu trữ dữ liệu | p95 không quá 10 giây |
| Độ trễ cảnh báo | p95 không quá 30 giây; tối đa 60 giây |
| Thời gian phản hồi truy vấn giao diện | Không quá 3 giây |
| Thời gian phản hồi dashboard | Không quá 5 giây |
| Người dùng đồng thời | Tối thiểu 300 |

Các chỉ tiêu trên cho thấy hệ thống có yêu cầu đáng kể về năng lực thu thập dữ liệu, xử lý liên tục, độ ổn định, khả năng phục hồi và mở rộng. Đây là các yếu tố cần được liên kết với thiết kế giải pháp, kịch bản kiểm thử và tiêu chí nghiệm thu.

## 7. CÁC VẤN ĐỀ NGHIỆP VỤ CẦN PHÂN TÍCH TIẾP

Các nội dung dưới đây là danh sách vấn đề cần làm rõ trong giai đoạn phân tích chi tiết:

| Nhóm vấn đề | Nội dung cần làm rõ |
|---|---|
| Người dùng và phân quyền | Các nhóm người dùng; vai trò; phạm vi dữ liệu được xem; quyền cấu hình, xác nhận và xử lý |
| Cấu trúc quản lý thiết bị | Quan hệ giữa đơn vị, trạm, thiết bị, thành phần thiết bị và điểm đo |
| Dữ liệu thu thập | Danh mục thông số; đơn vị đo; chu kỳ thu thập; timestamp; quy tắc kiểm tra chất lượng dữ liệu |
| Cảnh báo | Điều kiện phát sinh; ngưỡng; mức độ; trạng thái; cơ chế xác nhận; quy trình xử lý và đóng cảnh báo |
| Điều khiển từ xa | Danh mục thiết bị được điều khiển; điều kiện cho phép; phân quyền; xác nhận; phản hồi và nhật ký lệnh |
| Tích hợp | Chiều trao đổi; mapping; giao thức; tần suất; xác thực; xử lý lỗi và mất kết nối |
| Báo cáo | Danh mục báo cáo; đối tượng sử dụng; bộ lọc; phạm vi dữ liệu; cách tổng hợp |
| Yêu cầu phi chức năng | Cách đo lường; điều kiện kiểm thử; ngưỡng chấp nhận; trách nhiệm đáp ứng |

## 8. KẾT QUẢ TỔNG HỢP VÀ ĐỊNH HƯỚNG TRIỂN KHAI PHÂN TÍCH

### 8.1. Kết quả tổng hợp bước đầu

Qua rà soát bộ tài liệu, các nội dung đã được hệ thống hóa gồm:

- Mục tiêu, bối cảnh và thông tin chung của dự án.
- Ba nhóm nghiệp vụ giám sát trọng tâm.
- Các nhóm chức năng chính ở mức tổng quan.
- Sơ đồ luồng dữ liệu, sơ đồ phân rã chức năng và luồng cảnh báo.
- Danh sách hệ thống tích hợp và giao thức được đề cập.
- Các số liệu quy mô Use Case, màn hình, API, quy tắc cảnh báo.
- Một số chỉ tiêu phi chức năng và nhóm vấn đề cần phân tích sâu hơn.

### 8.2. Định hướng phân tích tiếp theo

1. Rà soát và phân loại 265 Use Case theo nhóm nghiệp vụ, actor và chức năng.
2. Xác định vai trò người dùng, phạm vi dữ liệu và ma trận phân quyền.
3. Phân tích mô hình tổ chức, trạm, thiết bị, điểm đo và danh mục thông số.
4. Đặc tả quy trình thu thập, kiểm tra, chuẩn hóa và lưu trữ dữ liệu.
5. Phân tích quy tắc cảnh báo, vòng đời cảnh báo và trách nhiệm xử lý.
6. Làm rõ quy trình điều khiển từ xa, điều kiện an toàn và cơ chế ghi nhận kết quả.
7. Xây dựng ma trận tích hợp cho từng hệ thống liên quan.
8. Liên kết yêu cầu phi chức năng với kịch bản kiểm thử và tiêu chí nghiệm thu.

### 8.3. Nhận định tổng quan

Dự án có thể được nhìn nhận là việc xây dựng nền tảng thu thập và giám sát dữ liệu vận hành lưới điện tập trung. Giá trị nghiệp vụ cốt lõi nằm ở khả năng kết nối dữ liệu từ thiết bị, quản lý thống nhất thông tin vận hành, theo dõi diễn biến, phát hiện tình trạng bất thường, hỗ trợ xử lý cảnh báo và cung cấp dữ liệu phục vụ quản lý.

Trọng tâm phân tích nghiệp vụ là làm rõ mối liên hệ xuyên suốt giữa:

**Thiết bị thực tế → Dữ liệu thu thập → Quy tắc xử lý → Thông tin giám sát/cảnh báo → Người sử dụng → Quy trình xử lý nghiệp vụ.**

---

## 9. PHẠM VI VÀ LƯU Ý SỬ DỤNG BÁO CÁO

1. Báo cáo được tổng hợp từ bộ tài liệu dự án đã rà soát, nhằm cung cấp góc nhìn tổng quan ở thời điểm tìm hiểu.
2. Các sơ đồ luồng dữ liệu, luồng cảnh báo và cách phân nhóm chức năng là nội dung hệ thống hóa phục vụ trao đổi, không phải thiết kế kiến trúc hoặc đặc tả chức năng đã được phê duyệt.
3. Các vai trò, quy trình, mapping tích hợp và quy tắc nghiệp vụ chi tiết cần được đối chiếu với phụ lục, Use Case và xác nhận từ các bên liên quan trước khi đưa vào baseline.
4. Các số liệu và chỉ tiêu kỹ thuật cần được kiểm tra lại trên tài liệu gốc khi sử dụng cho thiết kế, lập kế hoạch kiểm thử hoặc nghiệm thu.
