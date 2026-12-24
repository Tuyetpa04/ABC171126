# BÁO CÁO TỔNG HỢP KẾT QUẢ TÌM HIỂU DỰ ÁN

**Xây dựng phần mềm Thu thập, giám sát tình trạng vận hành lưới điện của EVNNPC**

Thời gian tìm hiểu: 23–24/12/2026 · Phiên bản 1.2  
Nguồn: Thuyết minh Báo cáo kinh tế – kỹ thuật (BCKTKT) và Phụ lục I–X. Ký hiệu: **TM** = Thuyết minh, **PL** = Phụ lục.

---

## 1. Tóm tắt

- **Bài toán:** EVNNPC chưa có phần mềm tập trung giám sát vận hành thời gian thực; dữ liệu từ các phần mềm thiết bị không đồng bộ.
- **Công việc:** xây dựng, tích hợp, triển khai và bàn giao phần mềm Web, ứng dụng di động theo thiết kế chi tiết đã phê duyệt (PL I–X).
- **Khối lượng:** 265 Use Case, 54 màn hình Web, 10 màn hình di động, 26 API, 35 quy tắc cảnh báo.
- **Ràng buộc chính:** không phân tích, thiết kế chi tiết lại; thay đổi thiết kế phải được Chủ đầu tư chấp thuận và không làm tăng chi phí đã phê duyệt.

## 2. Thông tin chung

| Nội dung | Thông tin |
|---|---|
| Chủ đầu tư | Công ty Công nghệ thông tin Điện lực miền Bắc (NPCIT) |
| Nhóm dự án | Nhóm C |
| Nguồn vốn | Vốn KHCB của Tổng công ty Điện lực miền Bắc |
| Địa điểm | Số 11 Cửa Bắc, phường Ba Đình, Hà Nội |
| Thời gian thực hiện | 2026–2027 |

## 3. Sự cần thiết đầu tư

### 3.1. Đối tượng quản lý

- 129.405 máy biến áp phân phối (đến tháng 08/2025), trong đó 82.307 thuộc ngành điện và 47.098 của khách hàng.
- 375 TBA 110 kV với 666 máy biến áp 110 kV.

### 3.2. Hiện trạng và hạn chế

| Lĩnh vực | Hạn chế |
|---|---|
| Lưới trung hạ áp | Kiểm tra, đo chủ yếu thủ công; không cảnh báo sớm; rủi ro mất an toàn |
| Nhiệt độ TBA 110 kV | Đo bằng súng bắn nhiệt, camera hồng ngoại; không liên tục; khó đánh giá xu hướng |
| Ắc quy TBA 110 kV | Đo và ghi báo cáo hằng ngày; phần mềm giám sát chỉ cài tại trạm |
| PMIS | Không quản lý thông số vận hành TBA phân phối, nhiệt độ TBA 110 kV |
| OMS | Cập nhật sự cố thủ công; không giám sát vận hành TBA |
| Quản lý máy biến áp (QLMBA) | Có U, I, P chu kỳ 30 phút; chưa giám sát chi tiết lộ nhánh, nhiệt độ |

### 3.3. Mục tiêu đầu tư

- Vận hành lưới điện an toàn, tin cậy; hạn chế sự cố.
- Giám sát liên tục, phục vụ bảo trì theo tình trạng (CBM).
- Phát hiện nhanh bất thường và cảnh báo sớm.
- Điều khiển xa có kiểm soát tại TBA phân phối.
- Giảm thời gian kiểm tra định kỳ, tăng năng suất lao động.
- Tạo nền tảng dữ liệu cho phân tích nâng cao ở giai đoạn sau.

## 4. Phạm vi nghiệp vụ

### 4.1. Ba đối tượng giám sát

| | TBA phân phối | Nhiệt độ TBA 110 kV | Ắc quy TBA 110 kV |
|---|---|---|---|
| Dữ liệu chính | Điện áp, dòng điện, cosφ; nhiệt độ MBA, ATM, môi trường; mức dầu, rơ le gas, chạm vỏ | Nhiệt độ các điểm đo trên MBA, máy cắt, dao cách ly, TU, TI, cáp, tủ, tụ bù… | Điện áp bình/giàn, dòng điện, nội trở, điện trở kết nối, nhiệt độ bình và phòng |
| Thiết bị đo | Cảm biến, bộ thu phát | Camera nhiệt, cảm biến nhiệt | Mô-đun điều khiển chuỗi ắc quy |
| Kết nối | MQTT qua TLS (chính) hoặc IEC 104 qua VPN | Modbus TCP hoặc IEC 104 qua WAN/OT | Modbus TCP hoặc IEC 104 |
| Chu kỳ mặc định | 5 phút | 15 phút | 15 phút |

Ngoài ra, hệ thống nhận trạng thái **LBS, Recloser** trung thế từ Trung tâm điều khiển xa (OCC) Tổng công ty qua IEC 104.

### 4.2. Điều khiển xa

- **Đối tượng:** đèn chiếu sáng, quạt làm mát MBA, ATM tổng, dàn tụ bù tại TBA phân phối có thiết bị nhận lệnh đã kiểm định.
- **Kiểm soát:** ủy quyền, liên động, cờ “Đang công tác”, nhật ký bất biến. ATM tổng cần người thứ hai phê duyệt và xác thực đa yếu tố (MFA).

### 4.3. Ngoài phạm vi

- Điều khiển TBA 110 kV và LBS/Recloser.
- Dự báo bằng trí tuệ nhân tạo.
- Đầu tư trung tâm dự phòng thảm họa riêng.
- Chi phí máy chủ, lưu trữ, mạng (EVNNPC bố trí từ hạ tầng hiện có).

## 5. Sơ đồ hóa hệ thống

*Các sơ đồ dưới đây được vẽ lại từ nội dung TM và Phụ lục.*

### 5.1. Luồng dữ liệu tổng thể

```mermaid
flowchart LR
    subgraph SRC["Nguồn dữ liệu"]
        A["TBA phân phối"]
        B["TBA 110 kV:<br/>nhiệt độ, ắc quy"]
        C["OCC:<br/>LBS, Recloser"]
    end
    A -->|"MQTT TLS / IEC 104"| P["Lớp tiếp nhận tín hiệu"]
    B -->|"Modbus TCP / IEC 104"| P
    C -->|"IEC 104"| P
    P --> Q["Hàng đợi thông điệp"]
    Q --> S["Dịch vụ xử lý:<br/>giám sát, cảnh báo,<br/>điều khiển, báo cáo"]
    S <--> D[("CSDL và lưu trữ")]
    S <--> G["API Gateway"]
    G <--> W["Web"]
    G <--> M["Ứng dụng di động"]
    S <--> X["Hệ thống dùng chung EVNNPC"]
```

### 5.2. Phân rã chức năng

```mermaid
flowchart LR
    R["Phần mềm thu thập,<br/>giám sát lưới điện"]
    R --> W["Web"]
    R --> M["Ứng dụng di động"]
    W --> W1["Quản trị: truy cập, phân quyền,<br/>danh mục, thiết bị"]
    W --> W2["Giám sát nhiệt độ TBA 110 kV"]
    W --> W3["Giám sát ắc quy TBA 110 kV"]
    W --> W4["Giám sát TBA phân phối"]
    W --> W5["Điều khiển thiết bị<br/>TBA phân phối"]
    W --> W6["Tích hợp, chia sẻ dữ liệu"]
    M --> M1["Cảnh báo, thông báo<br/>TBA 110 kV"]
    M --> M2["Cảnh báo, thông báo<br/>TBA phân phối"]
    M --> M3["Lịch sử cảnh báo"]
```

Ba phân hệ giám sát cùng gồm: thiết lập, thu thập, hiển thị, kiểm thử tín hiệu và thời gian (end-to-end), cảnh báo, lịch sử và báo cáo.

### 5.3. Luồng xử lý cảnh báo

```mermaid
flowchart TD
    A["Tiếp nhận dữ liệu đo"] --> B{"Chất lượng dữ liệu đạt?"}
    B -->|"Không"| C["Xử lý theo quy tắc<br/>chất lượng dữ liệu / mất kết nối"]
    B -->|"Đạt"| D{"Vượt ngưỡng đủ<br/>thời gian duy trì?"}
    D -->|"Chưa"| A
    D -->|"Có"| E["Phát sinh hoặc cập nhật mức<br/>Warning / Major / Critical"]
    E --> F["Hiển thị Web,<br/>gửi thông báo đẩy"]
    F --> G["Người dùng xác nhận, xử lý"]
    G --> H{"Thỏa điều kiện phục hồi?"}
    H -->|"Chưa"| G
    H -->|"Có"| I["Kết thúc cảnh báo,<br/>lưu lịch sử"]
```

Quy tắc chính (PL IX, mục II.7):

- Ngưỡng ưu tiên từ cụ thể đến chung: Điểm đo → Thiết bị đo → Loại thiết bị → TBA → Đơn vị → Hệ thống.
- Mỗi cặp quy tắc – điểm đo chỉ có tối đa 01 cảnh báo đang hiệu lực.
- Cảnh báo Major, Critical chưa xác nhận được nhắc lại (mặc định 15 phút, tối đa 4 lần).
- Cảnh báo chuyển trạng thái trên 5 lần trong 30 phút bị gắn cờ “Dao động”.
- Giá trị ngưỡng mặc định là đề xuất, Chủ đầu tư phê duyệt trước vận hành thử.

### 5.4. Luồng điều khiển xa (Chọn – Thực hiện)

```mermaid
sequenceDiagram
    actor U as Người được ủy quyền
    participant S as Phần mềm
    participant G as Gateway tại TBA
    U->>S: Tạo lệnh
    S->>S: Kiểm tra ủy quyền, liên động, cờ công tác
    Note over U,S: ATM tổng: người thứ hai phê duyệt, xác thực MFA
    S->>G: Gửi lệnh Chọn
    G-->>S: Xác nhận chọn (tối đa 10 giây)
    S->>G: Gửi lệnh Thực hiện
    G-->>S: Phản hồi kết quả (tối đa 30 giây)
    S->>S: Ghi nhật ký bất biến
    S-->>U: Hiển thị kết quả
```

Quá thời gian hoặc phản hồi trái lệnh sẽ phát sinh cảnh báo.

## 6. Người dùng và phân quyền

| Nhóm người dùng | Phạm vi dữ liệu | Chức năng chính |
|---|---|---|
| Quản trị hệ thống NPCIT | Toàn hệ thống | Người dùng, phân quyền, danh mục, vận hành hệ thống |
| Ban Kỹ thuật EVNNPC | Toàn EVNNPC | Theo dõi giám sát, cảnh báo, báo cáo |
| Công ty Điện lực | Đơn vị mình | Giám sát TBA phân phối, báo cáo, xử lý cảnh báo |
| Xí nghiệp Cao thế | Phạm vi quản lý | Giám sát nhiệt độ, ắc quy TBA 110 kV; báo cáo |
| Điện lực | TBA được giao | Theo dõi thông số, nhận cảnh báo, tra cứu |
| Người dùng di động | Theo quyền | Nhận cảnh báo, tra cứu nhanh |
| Người điều khiển được ủy quyền | TBA được ủy quyền | Thực hiện, phê duyệt lệnh |

Đăng nhập một lần (SSO) theo chuẩn OIDC, liên kết Active Directory; phần mềm không lưu mật khẩu người dùng.

## 7. Tích hợp hệ thống (TM, PL VII)

| Hệ thống | Chiều dữ liệu | Nội dung |
|---|---|---|
| AD/SSO | Vào | Xác thực, tài khoản, nhóm quyền |
| HRMS | Vào | Người dùng, đơn vị, cơ cấu tổ chức |
| PMIS, OMS, QLMBA | Hai chiều theo phê duyệt | Danh mục TBA, MBA, thiết bị, tham chiếu nghiệp vụ |
| OCC/SCADA (DataDiOT) | Vào | Sự kiện, tín hiệu LBS/Recloser |
| Kho dữ liệu, ECP | Ra | Cung cấp dữ liệu qua API dùng chung |
| Ứng dụng hiện trường dùng chung | Hai chiều | Thông báo, tra cứu, xác nhận và ghi chú |

## 8. Quy mô phần mềm

### 8.1. Phân bổ 265 Use Case (tổng hợp từ PL X, mục 3)

| Nhóm chức năng | Mã UC | Số lượng |
|---|---|---:|
| Đăng nhập, đăng xuất | 1–2 | 2 |
| Dashboard | 3–12 | 10 |
| Phân quyền, người dùng, nhật ký, cấu hình thông báo | 13–20 | 8 |
| Đồng bộ và danh mục dùng chung | 21–31 | 11 |
| Thiết bị và kết nối thu thập | 32–43 | 12 |
| Cấu hình giám sát, ngưỡng, chu kỳ | 44–70 | 27 |
| Thu thập, xử lý dữ liệu | 71–106 | 36 |
| LBS, Recloser, kết nối OCC | 107–113 | 7 |
| Kiểm thử end-to-end | 114–119 | 6 |
| Hiển thị giám sát, biểu đồ | 120–141 | 22 |
| Cảnh báo (Web) | 142–176 | 35 |
| Báo cáo | 177–189 | 13 |
| Gửi thông báo, cảnh báo | 190–195 | 6 |
| API | 196–214 | 19 |
| Ứng dụng di động | 215–255 | 41 |
| Điều khiển thiết bị | 256–265 | 10 |
| **Tổng** | | **265** |

### 8.2. Chỉ số quy mô

| Chỉ số | Giá trị |
|---|---|
| Độ phức tạp Use Case | 45 đơn giản · 138 trung bình · 82 phức tạp |
| Tổng điểm TBF | 2.835 |
| Màn hình | 54 Web · 10 di động |
| API đặc tả | 26 (API-197 đến API-222) |
| Quy tắc cảnh báo | 35 |
| Chỉ tiêu phi chức năng định lượng | 15 |

### 8.3. Giả thiết thiết kế hạ tầng

- 500 TBA 110 kV (hiện có 375, dự phòng phát triển) và 20.000 TBA phân phối lắp thiết bị theo lộ trình.
- 2.953 tài khoản, 300 người dùng đồng thời.
- Khoảng 638,4 triệu bản ghi đo/ngày.
- Môi trường chính: 28 máy ảo, 272 vCPU, 992 GB RAM, khoảng 23 TB SSD; môi trường thử nghiệm: 4 máy ảo.

## 9. Yêu cầu phi chức năng chính

| Chỉ tiêu | Yêu cầu |
|---|---|
| Sẵn sàng | ≥ 99,5%/tháng |
| Khôi phục (RTO) | ≤ 4 giờ |
| Điểm khôi phục (RPO) | ≤ 15 phút (CSDL nghiệp vụ); ≤ 1 giờ (chuỗi thời gian) |
| Năng lực thu thập | Trung bình 7.400 giá trị/giây; đỉnh ≥ 100.000 giá trị/giây |
| Độ trễ tiếp nhận – lưu trữ | p95 ≤ 10 giây |
| Độ trễ cảnh báo trên Web | p95 ≤ 30 giây; tối đa 60 giây |
| Phản hồi giao diện | Tra cứu p95 ≤ 3 giây; dashboard ≤ 5 giây |
| Lưu trữ | Dữ liệu đo gốc 12 tháng; tổng hợp giờ, cảnh báo 5 năm |
| An toàn thông tin | Không còn lỗ hổng mức Nghiêm trọng/Cao khi nghiệm thu |
| Mở rộng | Tăng 50% số TBA chỉ cần bổ sung nút, không đổi kiến trúc |

*p95: 95% trường hợp đạt ngưỡng.*

## 10. Triển khai, bàn giao và nghiệm thu

### 10.1. Các bước triển khai

```mermaid
flowchart LR
    A["Tiếp nhận thiết kế,<br/>khảo sát kết nối"] --> B["Thiết kế mức lập trình,<br/>lập trình, tích hợp"]
    B --> C["Kiểm thử nội bộ,<br/>đóng gói"]
    C --> D["Cài đặt,<br/>cấu hình"]
    D --> E["Kiểm thử,<br/>vận hành thử"]
    E --> F["Đào tạo, bàn giao,<br/>nghiệm thu"]
```

### 10.2. Sản phẩm bàn giao (PL X, mục 4.4)

- Mã nguồn, bộ cài đặt, tệp cấu hình, hướng dẫn triển khai.
- Thiết kế mức lập trình, ERD vật lý, DDL/migration, OpenAPI 3.x.
- Kịch bản, kết quả và báo cáo kiểm thử.
- Tài liệu sử dụng, quản trị, vận hành; bảng kê phần mềm nền tảng và giấy phép.
- Hồ sơ đề xuất cấp độ an toàn thông tin.

### 10.3. Điều kiện nghiệm thu và bảo hành

- 100% Use Case đạt kịch bản kiểm thử; UC mức ưu tiên 1 đạt trước vận hành thử.
- Kiểm thử end-to-end trên tối thiểu 3 TBA 110 kV và 10 TBA phân phối.
- Đạt 15 chỉ tiêu phi chức năng; không còn lỗ hổng mức Nghiêm trọng/Cao.
- Đào tạo trực tuyến: 2 lớp, 500 người/lớp, 2 ngày/lớp.
- Bảo hành tối thiểu 12 tháng, đường dây nóng 24/7.

| Mức sự cố khi bảo hành | Phản hồi | Khắc phục |
|---|---|---|
| Mức 1: ngừng hệ thống, mất thu thập trên 10% TBA, lỗi điều khiển | ≤ 30 phút | Tạm thời ≤ 4 giờ; triệt để ≤ 3 ngày |
| Mức 2: lỗi một chức năng chính | ≤ 2 giờ | ≤ 24 giờ |
| Mức 3: không ảnh hưởng vận hành | ≤ 1 ngày làm việc | ≤ 5 ngày làm việc |

## 11. Rủi ro cần lưu ý

| Rủi ro | Hướng xử lý đề xuất |
|---|---|
| Chi phí bản quyền, thuê bao phát sinh ngoài dự toán | Lập bảng kê phần mềm, giấy phép từ sớm |
| Nền tảng sẵn có của EVNNPC không đủ điều kiện, phải dùng giải pháp tương đương trong giá trị dự toán | Xác nhận phiên bản, quyền sử dụng, tài nguyên trước khi chốt công nghệ |
| Tỷ lệ nén dữ liệu thực tế thấp hơn giả định 4:1 | Thử nghiệm sớm trên dữ liệu mẫu |
| Thông số kết nối thiết bị chưa được xác nhận tại hiện trường | Lên lịch khảo sát ngay đầu dự án |

## 12. Nội dung cần làm rõ

1. RTO 4 giờ: TM tính từ khi hạ tầng máy chủ sẵn sàng; PL X áp dụng cho sự cố máy chủ/dịch vụ trong Trung tâm dữ liệu.
2. PMIS, OMS, QLMBA: TM mô tả đồng bộ từ PMIS, OMS và cấp dữ liệu cho QLMBA; PL VII ghi cả ba là hai chiều theo phê duyệt.
3. Xác nhận bằng văn bản tài nguyên máy chủ, lưu trữ, mạng do EVNNPC bố trí.

## 13. Bước tiếp theo

1. Đọc sâu PL I, II và lập danh sách câu hỏi.
2. Rà soát PL V, VII để chuẩn bị thiết kế mức lập trình.
3. Lập kế hoạch nhân sự, tiến độ, khảo sát hiện trường.
