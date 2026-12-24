# BÁO CÁO TỔNG HỢP KẾT QUẢ TÌM HIỂU DỰ ÁN

## Xây dựng phần mềm Thu thập, giám sát tình trạng vận hành lưới điện của EVNNPC

**Người thực hiện:** [Tên người thực hiện]  
**Thời gian tìm hiểu:** Từ chiều ngày 23/12/2026 đến ngày 24/12/2026

---

## I. MỤC TIÊU TÌM HIỂU

Sau khi tiếp nhận tài liệu dự án, em tập trung tìm hiểu theo các hướng:

1. Nắm bắt mục tiêu, phạm vi và bối cảnh triển khai dự án.
2. Tìm hiểu nghiệp vụ quản lý, thu thập và giám sát tình trạng vận hành lưới điện.
3. Xác định các nhóm chức năng chính và cách thức hệ thống vận hành.
4. Tìm hiểu các hệ thống bên ngoài cần tích hợp, các yêu cầu phi chức năng và tiêu chí kiểm thử.
5. Tổng hợp thông tin thành góc nhìn tổng quan để làm cơ sở cho các bước phân tích nghiệp vụ chi tiết tiếp theo.

## II. TỔNG QUAN DỰ ÁN

### 1. Thông tin chung

- **Tên dự án:** Xây dựng phần mềm Thu thập, giám sát tình trạng vận hành lưới điện của EVNNPC.
- **Chủ đầu tư:** NPCIT theo nội dung thuyết minh báo cáo kinh tế - kỹ thuật.
- **Nguồn vốn:** Vốn của EVNNPC.
- **Nhóm dự án:** Nhóm C.
- **Thời gian thực hiện:** 2026–2027.
- **Tổng mức đầu tư dự kiến:** 10.345.776.145 đồng.

### 2. Bài toán nghiệp vụ

Qua tìm hiểu, em hiểu rằng dự án hướng đến giải quyết bài toán thu thập và giám sát dữ liệu vận hành lưới điện tập trung.

Các vấn đề nghiệp vụ chính được đặt ra:

- Thông tin tình trạng thiết bị được thu thập từ nhiều nguồn, nhiều loại thiết bị.
- Việc theo dõi, kiểm tra và tổng hợp thông tin còn cần sự tham gia của con người.
- Cần có khả năng giám sát tình trạng thiết bị thường xuyên, tập trung.
- Cần phát hiện và cảnh báo sớm khi thông số vận hành bất thường hoặc vượt ngưỡng.
- Cần lưu trữ dữ liệu lịch sử để tra cứu, phân tích và phục vụ công tác quản lý vận hành.

### 3. Mục tiêu hệ thống

Xây dựng phần mềm có khả năng:

- Thu thập dữ liệu từ thiết bị và các nguồn dữ liệu liên quan.
- Chuẩn hóa, lưu trữ và quản lý dữ liệu.
- Hiển thị tình trạng vận hành thiết bị trên giao diện giám sát.
- Theo dõi thông số, trạng thái và lịch sử vận hành.
- Cấu hình ngưỡng và phát sinh cảnh báo.
- Hỗ trợ tra cứu, thống kê và lập báo cáo.
- Hỗ trợ một số nghiệp vụ điều khiển từ xa theo phạm vi được phê duyệt.

## III. PHẠM VI NGHIỆP VỤ CHÍNH

Qua các tài liệu đã tìm hiểu, em xác định được 3 nhóm nghiệp vụ giám sát trọng tâm:

### 1. Giám sát trạm biến áp phân phối

Đối tượng theo dõi gồm các thiết bị như:

- Máy biến áp (MBA).
- RMU.
- Recloser.
- LBS.
- Các thiết bị và điểm đo liên quan.

Thông tin giám sát có thể bao gồm thông số điện, trạng thái thiết bị, nhiệt độ và các thông số khác theo cấu hình thu thập.

Mục tiêu là theo dõi tình trạng vận hành, phát hiện các dấu hiệu bất thường như quá tải, mất cân bằng pha, nhiệt độ tăng cao và hỗ trợ cảnh báo.

### 2. Giám sát nhiệt độ tại trạm biến áp 110 kV

Tập trung vào việc theo dõi nhiệt độ tại các vị trí, thiết bị và điểm kết nối trong trạm.

Các thông tin cần quan tâm:

- Giá trị nhiệt độ đo được.
- Vị trí hoặc đối tượng đo.
- Lịch sử và xu hướng thay đổi nhiệt độ.
- Trạng thái kết nối và tình trạng dữ liệu.
- Cảnh báo khi nhiệt độ vượt ngưỡng cấu hình.

### 3. Giám sát ắc quy tại trạm biến áp 110 kV

Theo dõi tình trạng hệ thống ắc quy thông qua các thông số như:

- Điện áp từng cell hoặc chuỗi ắc quy.
- Dòng điện.
- Điện trở nội.
- Điện trở kết nối.
- Nhiệt độ ắc quy và môi trường.
- Trạng thái, chất lượng hệ thống ắc quy.

Mục tiêu là hỗ trợ đánh giá tình trạng ắc quy và cảnh báo khi thông số có dấu hiệu bất thường.

## IV. SƠ ĐỒ HÓA GÓC NHÌN TỔNG QUAN HỆ THỐNG

### 1. Sơ đồ tổng quan luồng dữ liệu

```text
       THIẾT BỊ TẠI HIỆN TRƯỜNG
                 |
       +---------+----------+
       |         |          |
    TBA phân   TBA 110kV   Hệ thống
    phối       - Nhiệt độ  ắc quy
       |         |          |
       +---------+----------+
                 |
         THU THẬP DỮ LIỆU
                 |
       Gateway / Kết nối /
       Giao thức truyền thông
                 |
                 v
       NỀN TẢNG PHẦN MỀM
       - Tiếp nhận dữ liệu
       - Kiểm tra, chuẩn hóa
       - Xử lý dữ liệu
       - Lưu trữ dữ liệu
                 |
        +--------+---------+
        |                  |
        v                  v
   GIÁM SÁT             CẢNH BÁO
   - Dashboard          - Kiểm tra ngưỡng
   - Thông số            - Phát hiện bất thường
   - Trạng thái          - Ghi nhận cảnh báo
   - Lịch sử             - Theo dõi xử lý
        |                  |
        +--------+---------+
                 |
                 v
          NGƯỜI SỬ DỤNG
       - Theo dõi vận hành
       - Tra cứu dữ liệu
       - Xử lý cảnh báo
       - Lập báo cáo
       - Điều khiển (nếu được phân quyền)
```

*Đây là sơ đồ khái quát theo góc nhìn phân tích nghiệp vụ, không phải sơ đồ kiến trúc kỹ thuật chính thức.*

### 2. Sơ đồ các nhóm chức năng

```text
PHẦN MỀM THU THẬP, GIÁM SÁT TÌNH TRẠNG VẬN HÀNH LƯỚI ĐIỆN
|
+-- 1. Quản trị hệ thống
|   +-- Quản lý người dùng
|   +-- Quản lý vai trò, phân quyền
|   +-- Quản lý cấu hình
|
+-- 2. Quản lý thiết bị và điểm đo
|   +-- Danh mục trạm
|   +-- Danh mục thiết bị
|   +-- Danh mục thông số
|   +-- Cấu hình thu thập dữ liệu
|
+-- 3. Giám sát trạm biến áp phân phối
+-- 4. Giám sát nhiệt độ trạm 110 kV
+-- 5. Giám sát ắc quy trạm 110 kV
|
+-- 6. Quản lý cảnh báo
|   +-- Cấu hình ngưỡng
|   +-- Phát sinh cảnh báo
|   +-- Theo dõi lịch sử cảnh báo
|
+-- 7. Báo cáo và thống kê
+-- 8. Điều khiển từ xa
|   +-- Gửi lệnh
|   +-- Theo dõi kết quả thực hiện
|
+-- 9. Tích hợp hệ thống
+-- 10. Ứng dụng Web/Mobile
```

*Các nhóm trên là cách em phân loại lại để dễ hình dung phạm vi hệ thống; cần đối chiếu với danh mục chức năng chính thức khi xây dựng baseline nghiệp vụ.*

### 3. Luồng nghiệp vụ cảnh báo

```text
Dữ liệu từ thiết bị
        |
        v
Phần mềm tiếp nhận dữ liệu
        |
        v
Kiểm tra và xử lý dữ liệu
        |
        v
So sánh với ngưỡng cấu hình
        |
        +---- Không vượt ngưỡng
        |          |
        |          v
        |     Tiếp tục giám sát
        |
        +---- Vượt ngưỡng
                   |
                   v
             Phát sinh cảnh báo
                   |
                   v
             Hiển thị/thông báo
                   |
                   v
             Người dùng tiếp nhận
                   |
                   v
             Theo dõi, xử lý
                   |
                   v
             Lưu lịch sử cảnh báo
```

## V. TÍCH HỢP VÀ KIẾN TRÚC Ở MỨC KHÁI QUÁT

Qua tài liệu, em nhận thấy hệ thống không hoạt động độc lập mà có nhu cầu kết nối với các hệ thống và thành phần khác.

Một số hệ thống được đề cập trong nội dung tìm hiểu gồm:

- AD/SSO: phục vụ xác thực và quản lý truy cập.
- HRMS: thông tin nhân sự.
- PMIS, OMS, QLMBA: các hệ thống nghiệp vụ liên quan.
- OCC/SCADA: nguồn dữ liệu hoặc hệ thống vận hành cần làm rõ phạm vi kết nối.
- Data Warehouse: phục vụ khai thác dữ liệu.
- ECP: hệ thống liên quan được đề cập trong tài liệu.

Các giao thức, công nghệ được nhắc đến gồm MQTT, Modbus TCP, IEC 104.

**Điểm cần làm rõ:** Với từng hệ thống tích hợp cần xác định dữ liệu trao đổi, chiều kết nối, phương thức kết nối, tần suất, cơ chế xác thực và trách nhiệm xử lý lỗi.

## VI. MỘT SỐ THÔNG TIN QUY MÔ VÀ YÊU CẦU KỸ THUẬT ĐÁNG CHÚ Ý

Theo nội dung Phụ lục X đã tìm hiểu:

| Hạng mục | Số liệu |
|---|---:|
| Tổng số Use Case | 265 |
| Màn hình Web | 54 |
| Màn hình Mobile | 10 |
| API | 26 |
| Quy tắc cảnh báo | 35 |
| Yêu cầu phi chức năng định lượng | 15 |
| Use Case đơn giản | 45 |
| Use Case trung bình | 138 |
| Use Case phức tạp | 82 |
| TBF | 2.835 |

Một số yêu cầu phi chức năng đáng chú ý:

- Độ sẵn sàng hệ thống: tối thiểu 99,5%/tháng.
- RTO: không quá 4 giờ.
- RPO: không quá 15 phút đối với cơ sở dữ liệu nghiệp vụ; không quá 1 giờ đối với cơ sở dữ liệu chuỗi thời gian.
- Năng lực tiếp nhận dữ liệu trung bình: 7.400 giá trị/giây; tải đỉnh tối thiểu 100.000 giá trị/giây.
- Độ trễ tiếp nhận và lưu trữ dữ liệu p95: không quá 10 giây.
- Độ trễ cảnh báo p95: không quá 30 giây, tối đa 60 giây.
- Thời gian phản hồi truy vấn giao diện: không quá 3 giây; dashboard không quá 5 giây.
- Hỗ trợ tối thiểu 300 người dùng đồng thời.

Các số liệu trên cho thấy hệ thống có yêu cầu đáng kể về khả năng thu thập dữ liệu lớn, xử lý liên tục, độ ổn định và khả năng mở rộng.

## VII. NHỮNG VẤN ĐỀ EM ĐÃ NHẬN DIỆN CẦN PHÂN TÍCH SÂU HƠN

Để chuyển từ góc nhìn tổng quan sang phân tích nghiệp vụ chi tiết, em xác định một số vấn đề cần tiếp tục làm rõ:

1. **Đối tượng sử dụng:** Những nhóm người dùng nào tham gia hệ thống? Vai trò và phạm vi thao tác của từng nhóm ra sao?
2. **Quản lý thiết bị:** Cấu trúc quản lý từ đơn vị, điện lực, trạm đến thiết bị và điểm đo được tổ chức như thế nào?
3. **Dữ liệu thu thập:** Mỗi loại thiết bị có những thông số nào? Đơn vị đo, chu kỳ thu thập và quy tắc kiểm tra dữ liệu ra sao?
4. **Cảnh báo:** Ai được cấu hình ngưỡng? Cảnh báo có những mức độ nào? Quy trình tiếp nhận, xác nhận và xử lý ra sao?
5. **Điều khiển từ xa:** Thiết bị nào được phép điều khiển? Quy trình xác nhận, phân quyền, ghi nhận lệnh và phản hồi kết quả như thế nào?
6. **Tích hợp:** Cần làm rõ mapping dữ liệu, chiều trao đổi và trách nhiệm giữa phần mềm với từng hệ thống bên ngoài.
7. **Báo cáo:** Những báo cáo nào phục vụ quản lý vận hành? Điều kiện lọc, phạm vi dữ liệu và đối tượng sử dụng là gì?
8. **Yêu cầu phi chức năng:** Cần liên kết các chỉ tiêu hiệu năng, an toàn, bảo mật và khả năng phục hồi với kịch bản kiểm thử, nghiệm thu cụ thể.

## VIII. KẾT QUẢ VÀ ĐỊNH HƯỚNG TIẾP THEO

### 1. Kết quả đã đạt được

Sau quá trình tìm hiểu bước đầu, em đã:

- Nắm được mục tiêu và bối cảnh của dự án.
- Nhận diện được 3 nhóm nghiệp vụ giám sát trọng tâm.
- Hệ thống hóa được các nhóm chức năng chính.
- Phác thảo được luồng dữ liệu, luồng giám sát và luồng cảnh báo.
- Nhận diện được các hệ thống tích hợp và một số yêu cầu phi chức năng quan trọng.
- Tổng hợp được quy mô Use Case, màn hình, API và quy tắc cảnh báo theo tài liệu.

### 2. Định hướng tìm hiểu tiếp theo

Em dự kiến tiếp tục đi sâu theo thứ tự:

1. Phân tích chi tiết từng nhóm nghiệp vụ và quy trình thực tế.
2. Xác định actor, vai trò và phân quyền.
3. Đối chiếu danh sách Use Case với nhóm chức năng và màn hình.
4. Phân tích cấu trúc dữ liệu, danh mục thiết bị, điểm đo và quy tắc cảnh báo.
5. Làm rõ các luồng tích hợp và điều khiển từ xa.
6. Xây dựng tài liệu nghiệp vụ chi tiết, sơ đồ quy trình và ma trận truy vết yêu cầu.

### 3. Nhận định tổng quan

Theo góc nhìn của em, đây là dự án xây dựng một nền tảng thu thập và giám sát dữ liệu vận hành lưới điện tập trung, trong đó trọng tâm không chỉ là hiển thị thông số mà còn là quản lý dữ liệu thiết bị, theo dõi tình trạng vận hành, cảnh báo bất thường, lưu trữ lịch sử và hỗ trợ công tác quản lý vận hành.

Đối với vai trò BA, phần cần nắm chắc nhất là mối liên hệ giữa **thiết bị thực tế – dữ liệu thu thập – quy tắc xử lý – cảnh báo – người sử dụng – quy trình xử lý nghiệp vụ**.

Em sẽ tiếp tục rà soát chi tiết các Use Case và phụ lục để chuyển phần tổng quan này thành các tài liệu phân tích nghiệp vụ cụ thể hơn.

---

*Lưu ý: Báo cáo phản ánh kết quả tìm hiểu bước đầu từ bộ tài liệu dự án. Các sơ đồ và cách nhóm chức năng là phần hệ thống hóa theo góc nhìn phân tích nghiệp vụ, không thay thế kiến trúc hoặc baseline chính thức đã được phê duyệt.*
