# Thống nhất nghiệp vụ RISK – Checklist trước khi cập nhật BRD

> **Mục đích:** Tập hợp các công việc cần rà soát, xác nhận và chốt nghiệp vụ trước khi chỉnh sửa `BRD-RISK.md`. Đây là tài liệu làm việc; các nội dung chưa được PO/đầu mối nghiệp vụ xác nhận không được coi là yêu cầu đã chốt.
>
> **Phạm vi tài liệu:** Module RISK trong `msmi2.0/RISK/`.
>
> **Tài liệu đối chiếu hiện tại:**
> - `BRD-RISK.md` – BRD module RISK.
> - `FS-RISK.md` – FS module RISK.
> - Tài liệu DOC-v2.0 về RISK được BRD dẫn chiếu.
> - HDSD mSMI 1.0 và frontend as-is được BRD dẫn chiếu (dùng để nhận diện hành vi hiện tại, không mặc nhiên xem là quy tắc nghiệp vụ v2).
>
> **Nguyên tắc:** Phân biệt rõ (1) quy tắc nghiệp vụ đã xác nhận, (2) hành vi hệ thống hiện tại, (3) đề xuất cần duyệt, và (4) vấn đề chưa đủ thông tin. Không tự suy diễn để lấp khoảng trống.

## 0. Theo dõi tiến độ

| Bước | Nội dung | Trạng thái | Người phụ trách | Ngày chốt / Biên bản |
|---|---|---|---|---|
| 1 | Rà soát nguồn và căn cứ | ◐ Đã rà soát nguồn hiện có; còn thiếu nguồn gốc/backend | BA | 16/12/2026 |
| 2 | Chốt phạm vi RISK | ☑ Hoàn thành: đã chốt phạm vi hóa đơn, chức năng tra cứu, nguyên tắc cảnh báo/không chặn nghiệp vụ, ranh giới trách nhiệm module và chia sẻ kết quả qua CSDL | BA | 18/12/2026 |
| 3 | Chốt danh mục tiêu chí kiểm tra | ☐ Chưa làm | | |
| 4 | Chốt kết quả kiểm tra và cách tổng hợp | ☐ Chưa làm | | |
| 5 | Chốt dữ liệu đầu vào và quy tắc đối chiếu | ☐ Chưa làm | | |
| 6 | Chốt lịch kiểm tra, retry và xử lý lỗi | ☐ Chưa làm | | |
| 7 | Chốt ẩn/hiện cảnh báo | ☐ Chưa làm | | |
| 8 | Chốt tích hợp với module liên quan | ☐ Chưa làm | | |
| 9 | Chốt danh sách vấn đề mở và quyết định | ☐ Chưa làm | | |
| 10 | Chuẩn bị cấu trúc và tiêu chí nghiệm thu BRD | ☐ Chưa làm | | |

---

## Bước 1. Rà soát nguồn và căn cứ

### Công việc
- [ ] Đọc toàn bộ `BRD-RISK.md`, ghi nhận phạm vi, luồng nghiệp vụ, UC/FR, BR và phụ lục.
- [ ] Đọc toàn bộ `FS-RISK.md`, đối chiếu từng UC/FR, luồng chính, luồng thay thế, ngoại lệ và AC với BRD.
- [ ] Đối chiếu nội dung RISK trong DOC-v2.0 theo đúng phạm vi được BRD dẫn chiếu; ghi rõ phần nào là yêu cầu gốc, phần nào đã được thay đổi ở v2.
- [ ] Đối chiếu HDSD mSMI 1.0 và frontend as-is để nhận diện hành vi đang có (màn hình, trường dữ liệu, thao tác, trạng thái).
- [ ] Với mỗi điểm khác nhau, ghi nguồn, nội dung, mức độ ảnh hưởng và người có thẩm quyền xác nhận.

### Cách thực hiện
1. Lập bảng đối chiếu theo chủ đề: tiêu chí rủi ro, kết quả, tra cứu MST/CCCD, lịch kiểm tra, ẩn/hiện cảnh báo, tích hợp.
2. Gắn nhãn từng nội dung: **Đã có căn cứ**, **Hành vi as-is**, **Đề xuất**, **Chưa rõ / cần xác nhận**.
3. Không lấy hành vi FE hiện tại làm căn cứ duy nhất để kết luận nghiệp vụ.

### Đầu ra cần có
- Bảng nguồn yêu cầu và mức độ tin cậy.
- Danh sách điểm khác nhau giữa BRD, FS, DOC-v2.0 và as-is.
- Danh sách câu hỏi cần PO/đầu mối nghiệp vụ trả lời.

### Điều kiện hoàn thành
- [ ] Mỗi quy tắc dự kiến đưa vào BRD đều có nguồn hoặc được ghi rõ là quyết định mới cần xác nhận.

---

## Bước 2. Chốt phạm vi module RISK

### Công việc
- [ ] Xác nhận RISK kiểm tra hóa đơn mua vào và bán ra.
- [ ] Xác nhận phạm vi loại hóa đơn: hóa đơn điện tử thông thường và hóa đơn khởi tạo từ máy tính tiền (MTT).
- [ ] Xác nhận RISK chịu trách nhiệm kiểm tra/gắn kết quả/cảnh báo và tra cứu định danh đến đâu.
- [ ] Xác nhận các chức năng thuộc module khác: danh sách và chi tiết hóa đơn thuộc INVOIC; gán/hủy kê khai và lập tờ khai thuộc module hóa đơn/báo cáo theo BRD hiện tại.
- [ ] Xác nhận cảnh báo RISK có được phép ngăn chặn thao tác nghiệp vụ nào không. BRD hiện tại nêu RISK không chặn gán kê khai hoặc lập tờ khai, kể cả hóa đơn thuộc danh sách 1.500 doanh nghiệp hoặc đang Cảnh báo.
- [ ] Xác nhận các loại mã tra cứu: MST, CMND/CCCD; phạm vi tra cứu một mã, nhiều mã và xuất Excel.

### Cách thực hiện
1. Vẽ ranh giới trách nhiệm RISK – INVOIC – Báo cáo/Tờ khai.
2. Với mỗi chức năng, ghi rõ module sở hữu dữ liệu, module xử lý và module hiển thị.
3. Đưa mọi yêu cầu nằm ngoài ranh giới vào mục phụ thuộc/tác động, không đưa nhầm thành chức năng RISK.

### Đầu ra cần có
- Bảng In Scope / Out of Scope / Dependency.
- Sơ đồ ranh giới module và trách nhiệm.

### Điều kiện hoàn thành
- [ ] PO/đầu mối nghiệp vụ xác nhận phạm vi và các thao tác RISK không được phép chặn.

---

## Bước 3. Chốt danh mục tiêu chí kiểm tra rủi ro

### Công việc
- [ ] Xác nhận danh mục tiêu chí kiểm tra cuối cùng; BRD hiện tại mô tả các nhóm gồm tình trạng pháp lý MST, thời gian hoạt động MST, danh sách 1.500 doanh nghiệp, trạng thái nghiệp vụ hóa đơn, XML/chữ ký số/thông tin chủ thể và đối chiếu ngày lập – ngày ký.
- [ ] Xác nhận từng tiêu chí áp dụng cho hóa đơn mua vào, bán ra, hóa đơn thường và MTT.
- [ ] Xác nhận điều kiện phát sinh vi phạm, điều kiện không áp dụng và trường hợp không đủ dữ liệu.
- [ ] Xác nhận mã tiêu chí, tên tiêu chí, nội dung cảnh báo, mức độ/màu và thông tin giải thích hiển thị.
- [ ] Xác nhận bảng mã `tthai` và nhóm trạng thái được xem là bất thường.
- [x] Sử dụng nguyên bảng mã tình trạng người nộp thuế tại BRD mục 8.2, giữ nguyên nhãn, phân loại bất thường và màu: mã 00 (không bất thường, Xanh lá); 01 (bất thường, Đỏ); 02 (bất thường, Vàng); 03 (bất thường, Đỏ); 04 (không bất thường, Xanh lá); 05 (bất thường, Cam); 06 (bất thường, Cam); 07 (bất thường, Đỏ); 09 (bất thường, Vàng). Không tự bổ sung mã không có trong bảng BRD (đã xác nhận; xem SCOPE-93).
- [ ] Xác nhận cách áp dụng danh sách 1.500 doanh nghiệp: nguồn danh sách, khóa đối chiếu, thời điểm cập nhật và cách xử lý bản ghi trùng/không hợp lệ.

### Cách thực hiện
1. Lập **Danh mục tiêu chí RISK chuẩn** với tối thiểu các cột: Mã tiêu chí, Tên tiêu chí, Đối tượng áp dụng, Dữ liệu cần có, Nguồn dữ liệu, Điều kiện vi phạm, Điều kiện bỏ qua, Nội dung cảnh báo, Mức độ/màu, BR liên quan, Trạng thái xác nhận.
2. Giữ cấu trúc sáu nhóm tiêu chí kiểm tra độc lập; làm rõ các tiêu chí/điều kiện thành phần bên trong từng nhóm, không đánh đồng nhóm tiêu chí với điều kiện con.
3. Rà soát từng dòng với PO/đầu mối nghiệp vụ; không tự gán mức độ nếu chưa có quyết định.

### Các điểm cần xác nhận cụ thể
- [x] “Sáu loại vi phạm” trong tài liệu nguồn là **sáu nhóm tiêu chí kiểm tra độc lập** (đã xác nhận; xem SCOPE-25).
- [x] Giữ nguyên danh sách sáu nhóm tiêu chí kiểm tra độc lập theo BRD hiện tại; không tự ý thêm, bớt hoặc gộp/tách nhóm (đã xác nhận; xem SCOPE-26).
- [x] Cả sáu nhóm tiêu chí đều áp dụng cho **hóa đơn mua vào**, bao gồm hóa đơn điện tử thông thường và hóa đơn MTT; không áp dụng cho hóa đơn bán ra (đã xác nhận; xem SCOPE-27 và SCOPE-87).
- [x] Đối với các tiêu chí kiểm tra tình trạng pháp lý và thời gian hoạt động của MST trên hóa đơn mua vào, sử dụng **MST người bán** trên hóa đơn làm MST đối chiếu (đã xác nhận; xem SCOPE-88).
- [x] Phạm vi kiểm tra tên trên hóa đơn: kiểm tra **cả tên người mua và tên người bán** (đã xác nhận; xem SCOPE-89).
- [x] Quy tắc ghép cặp khi đối chiếu tên: tên người bán trên hóa đơn đối chiếu với tên doanh nghiệp theo MST người bán; tên người mua trên hóa đơn đối chiếu với tên doanh nghiệp theo MST người mua (đã xác nhận; xem SCOPE-90).
- [x] XML thiếu cây thẻ hoặc sai cú pháp là một điều kiện vi phạm độc lập (đã xác nhận; xem SCOPE-96).
- [x] Chứng thư số vi phạm nếu `signingTime` nằm ngoài khoảng hiệu lực `[validFrom, validTo]`; nằm trong khoảng thì không vi phạm (đã xác nhận; xem SCOPE-96).
- [x] Đối chiếu thông tin chủ thể ký số gồm tên và địa chỉ của người bán/người mua; cùng áp dụng quy tắc tương đồng: từ 95% (bao gồm 95%) là hợp lệ; từ 70% đến dưới 95% (bao gồm 70%) là vi phạm Cam; dưới 70% là vi phạm Đỏ (đã xác nhận; xem SCOPE-96).
- [x] Đối với tiêu chí doanh nghiệp rủi ro, chỉ cần xác định hệ thống có danh sách doanh nghiệp rủi ro được lưu trong CSDL và danh sách này được cập nhật; nguồn cung cấp, định dạng tiếp nhận và quy trình cập nhật không thuộc nội dung cần chốt trong phạm vi RISK (đã xác nhận; xem SCOPE-91).
- [x] Quy tắc kiểm tra trạng thái hóa đơn (`tthai`): chỉ kiểm tra khi trạng thái hóa đơn thay đổi, không kiểm tra ở lần lưu/đồng bộ đầu tiên. Khi thay đổi thành **Đã bị hủy**, ghi cảnh báo và ghi nhận 01 vi phạm để đánh giá kết quả kiểm tra. Khi thay đổi thành **Đã bị thay thế** hoặc **Đã bị điều chỉnh**, chỉ ghi nội dung vào ô cảnh báo, không ghi nhận vi phạm và không đánh giá lại kết quả kiểm tra. Hóa đơn đã bị hủy không chuyển sang trạng thái khác (đã xác nhận; xem SCOPE-86).
- [x] Sử dụng sáu mã trạng thái `tthai` theo BRD mục 8.1 và áp dụng cách xử lý theo SCOPE-86/SCOPE-92; mã và nhãn trạng thái được ghi nhận tại SCOPE-92.
- [x] Làm rõ quan hệ giữa nguyên tắc thiếu dữ liệu tại SCOPE-33 và ngoại lệ hóa đơn MTT tại BR-003: SCOPE-33 là nguyên tắc chung; riêng hóa đơn MTT nếu thiếu chữ ký số, ngày ký hoặc thông tin người mua thì bỏ qua bước kiểm tra tương ứng. Nếu các bước còn lại thực hiện được không phát hiện vi phạm thì kết quả là Hợp lệ theo BR-003. Tiếp tục kiểm tra các tiêu chí khác có đủ dữ liệu (đã xác nhận; xem SCOPE-95).
- [x] Thống nhất xử lý chênh lệch mã `tthai` giữa BRD mục 8.1 và 8.3: lấy sáu mã 1–6 theo mục 8.1 làm căn cứ; các tham chiếu 04, 05, 06 tại mục 8.3 được hiểu lần lượt là mã 4, 5, 6. Khi cập nhật BRD, chỉnh các tham chiếu tại mục 8.3 cho thống nhất với mục 8.1 (đã xác nhận; xem SCOPE-94).

### Đầu ra cần có
- Danh mục tiêu chí kiểm tra đã được xác nhận.
- Bảng áp dụng tiêu chí theo chiều hóa đơn và loại hóa đơn.
- Bảng mã `tthai`, tình trạng NNT và màu sắc được duyệt.

### Điều kiện hoàn thành
- [ ] Không còn tiêu chí nào thiếu điều kiện kích hoạt, dữ liệu đầu vào hoặc cách xử lý khi không áp dụng.

---

## Bước 4. Chốt kết quả kiểm tra và cách tổng hợp

### Công việc
- [x] Kết quả kiểm tra hóa đơn gồm hai giá trị: **Cảnh báo (màu cam)** và **Hợp lệ (màu xanh)** (đã xác nhận; xem SCOPE-28).
- [x] “Thiếu file XML” và “Thiếu thông tin kiểm chứng” là các trường hợp thuộc kết quả **Cảnh báo**, không phải kết quả độc lập (đã xác nhận; xem SCOPE-28).
- [x] Nếu một hóa đơn có từ hai vi phạm trở lên, chỉ cần phát hiện ít nhất một vi phạm là kết luận hóa đơn Cảnh báo (màu cam); xem SCOPE-29.
- [x] Một vi phạm đã đủ làm hóa đơn thành Cảnh báo; không đặt ngoại lệ chỉ hiển thị thông tin trong quy tắc tổng hợp kết quả ở quyết định này.
- [ ] Chốt thứ tự ưu tiên màu đại diện khi có nhiều vi phạm; BR-013 hiện nêu Đỏ > Cam > Vàng.
- [ ] Phân biệt kết quả kiểm tra thực tế, trạng thái ẩn cảnh báo và kết quả hiển thị trên từng màn hình/báo cáo/tờ khai.
- [ ] Chốt cách biểu diễn trạng thái khi kiểm tra chưa chạy, đang chạy, lỗi hoặc chỉ kiểm tra được một phần (nếu có).

### Cách thực hiện
1. Xây dựng bảng trạng thái gồm: Trạng thái kiểm tra, Ý nghĩa, Điều kiện chuyển trạng thái, Dữ liệu lưu, Nội dung hiển thị.
2. Lập bảng tình huống tổng hợp: không vi phạm; một vi phạm; nhiều vi phạm khác mức; thiếu XML; thiếu thông tin; lỗi truy xuất nguồn; kiểm tra một phần.
3. Với từng tình huống, PO xác nhận kết quả cuối cùng và nội dung người dùng nhìn thấy.
4. Đảm bảo BRD và FS sử dụng cùng thuật ngữ, không dùng “kết quả kiểm tra” thay cho “trạng thái ẩn” hoặc ngược lại.

### Đầu ra cần có
- Bảng trạng thái và chuyển trạng thái.
- Bảng quy tắc tổng hợp nhiều vi phạm.
- Quy ước nội dung cảnh báo và màu sắc.

### Điều kiện hoàn thành
- [ ] Mọi tình huống đầu vào đều xác định được kết quả hoặc được đánh dấu rõ là chưa có quyết định.

---

## Bước 5. Chốt dữ liệu đầu vào và quy tắc đối chiếu

### Công việc
- [ ] Lập ma trận dữ liệu đầu vào cho từng tiêu chí: trường dữ liệu, nguồn, chủ thể liên quan, thời điểm lấy dữ liệu, bắt buộc/không bắt buộc.
- [ ] Chốt MST nào được dùng để tra cứu theo chiều mua vào/bán ra và theo từng tiêu chí.
- [ ] Chốt nguồn đối chiếu tên người bán, tên người mua, chủ thể ký số và thông tin CQT.
- [ ] Chốt thuật toán chuẩn hóa và so khớp tên/địa chỉ nếu sử dụng độ tương đồng.
- [ ] Xác nhận ngưỡng so khớp, trường hợp sát ngưỡng, viết tắt, khác dấu, khác thứ tự từ, thiếu dữ liệu và kết quả không xác định.
- [ ] Chốt kiểm tra XML: dữ liệu nào được băm/đối chiếu, trường hợp XML thiếu cấu trúc hoặc không đọc được.
- [ ] Chốt kiểm tra chữ ký số: nguồn thời gian ký, thời hạn chứng thư và cách xử lý dữ liệu chứng thư không đầy đủ.
- [ ] Chốt ma trận trường thông tin có thể thiếu trên hóa đơn MTT và tiêu chí nào được bỏ qua tương ứng.
- [ ] Chốt hành vi khi dữ liệu MST/CQT hoặc danh sách 1.500 không truy xuất được.

### Cách thực hiện
1. Tạo một dòng cho mỗi phép đối chiếu; không gộp nhiều nguồn dữ liệu vào một mô tả chung.
2. Với mỗi phép đối chiếu, ghi rõ: dữ liệu A, dữ liệu B, nguồn A/B, cách chuẩn hóa, điều kiện so sánh, ngưỡng, kết quả khi thiếu dữ liệu.
3. Đối với so khớp tên, yêu cầu PO/Dev thống nhất thuật toán và ví dụ kiểm thử trước khi ghi thành quy tắc.
4. Với MTT, lập ma trận Trường dữ liệu × Tiêu chí kiểm tra để chỉ rõ bỏ qua bước nào và vẫn chạy bước nào.

### Đầu ra cần có
- Ma trận nguồn dữ liệu và trường dữ liệu.
- Ma trận đối chiếu theo tiêu chí.
- Ma trận thiếu dữ liệu/khả năng áp dụng cho MTT.
- Bộ ví dụ kiểm thử cho so khớp tên và ngày tháng.

### Điều kiện hoàn thành
- [ ] Dev có thể xác định dữ liệu nào cần đọc và cách so sánh mà không phải tự chọn nguồn hoặc tự đặt ngưỡng.

---

## Bước 6. Chốt lịch kiểm tra, retry và xử lý lỗi

### Công việc
- [x] Xác nhận thời điểm chạy kiểm tra lần đầu sau khi hóa đơn đồng bộ thành công đối với tra cứu MST người bán (đã chốt tại SCOPE-74).
- [x] Xác nhận có cơ chế retry khi tra cứu MST người bán thất bại; số lần retry và khoảng thời gian giữa các lần retry chưa được chốt nên không đưa thông số cụ thể vào BRD. Khi tra cứu thành công, chu kỳ tra cứu định kỳ 2 ngày vẫn được giữ theo SCOPE-74.
- [x] Đã chốt bỏ quy định retry cố định 5 phút cho nhóm kiểm tra dữ liệu hóa đơn; thời điểm kiểm tra thực hiện theo SCOPE-79.
- [ ] Làm rõ lịch được áp dụng theo từng tiêu chí, từng nguồn dữ liệu, từng hóa đơn hay toàn bộ job.
- [ ] Chốt cách xử lý khi một nguồn thành công nhưng nguồn khác lỗi.
- [ ] Chốt thời điểm tính chu kỳ tiếp theo, số lần retry, điều kiện dừng retry và cách ghi nhận lỗi.
- [ ] Chốt xử lý khi dữ liệu nguồn thay đổi giữa hai lần kiểm tra.
- [ ] Chốt cơ chế tránh tạo cảnh báo trùng, tiếp tục job bị gián đoạn và không bỏ sót hóa đơn.

### Cách thực hiện
1. Vẽ timeline cho lần kiểm tra đầu, lần kiểm tra định kỳ và lần retry.
2. Phân biệt lỗi tạm thời, lỗi dữ liệu, không tìm thấy dữ liệu và lỗi hệ thống.
3. Xác định trạng thái kết quả khi job chạy một phần hoặc chưa hoàn thành.
4. PO xác nhận quy tắc nghiệp vụ; Dev xác nhận khả năng triển khai, quan sát job và khôi phục.

### Đầu ra cần có
- Bảng lịch chạy và retry.
- Bảng phân loại lỗi và cách xử lý.
- Luồng job kiểm tra, tiếp tục và chống trùng.

### Điều kiện hoàn thành
- [ ] Có thể xác định rõ khi nào hệ thống kiểm tra, kiểm tra lại, dừng retry và hiển thị kết quả nào.

---

## Bước 7. Chốt quy tắc ẩn và hiện cảnh báo

### Công việc- [ ] Xác nhận thao tác ẩn một hóa đơn và ẩn nhiều hóa đơn.
- [ ] Xác nhận điều kiện hiển thị hộp thoại xác nhận và việc có/không yêu cầu lý do.
- [ ] Chốt dữ liệu nào thay đổi khi ẩn: trạng thái hiển thị, kết quả thực tế, danh sách vi phạm và lịch sử.
- [ ] Chốt phạm vi đồng bộ trạng thái ẩn sang danh sách hóa đơn, báo cáo và tờ khai.
- [ ] Chốt hành vi khi người dùng hiện lại cảnh báo: bỏ ẩn, đánh giá lại và hiển thị kết quả mới nhất.
- [ ] Chốt trường hợp đánh giá lại thất bại: BR-012 hiện yêu cầu hiển thị tình trạng của lần kiểm tra gần nhất, không tự chuyển sang Hợp lệ.
- [ ] Làm rõ nếu hiện lại thất bại thì trạng thái ẩn được bỏ ngay hay chỉ bỏ sau khi đánh giá lại thành công.
- [ ] Xác nhận quyền thực hiện, ghi nhận người thao tác và thời điểm thao tác (nếu cần).

### Cách thực hiện
1. Vẽ state diagram riêng cho kết quả kiểm tra và trạng thái ẩn.
2. Lập bảng trước/sau cho ẩn một, ẩn nhiều, hủy xác nhận, hiện lại thành công, hiện lại không còn vi phạm và hiện lại bị lỗi.
3. Đối chiếu BR-011/BR-012 với FR-004/FR-005; xử lý khác biệt về cách gọi “kết quả thành Hợp lệ” và “trạng thái hiển thị thành Hợp lệ”.
4. Xác nhận cách đồng bộ sang các module tiêu thụ kết quả.

### Đầu ra cần có
- Sơ đồ trạng thái ẩn/hiện và kết quả thực tế.
- Bảng quyền và điều kiện thao tác.
- Bảng tác động dữ liệu sau từng thao tác.

### Điều kiện hoàn thành
- [ ] Không còn cách hiểu rằng ẩn cảnh báo xóa vi phạm hoặc thay đổi kết quả kiểm tra thực tế nếu nghiệp vụ không xác nhận điều đó.

---

## Bước 8. Chốt tích hợp với module liên quan

### Công việc
- [ ] Xác định dữ liệu RISK cung cấp cho INVOIC: kết quả, danh sách vi phạm, nội dung, màu, thời điểm kiểm tra và trạng thái ẩn (nếu có).
- [ ] Xác định dữ liệu RISK cung cấp cho báo cáo và tờ khai.
- [ ] Xác định module nào là nguồn dữ liệu chuẩn cho hóa đơn và các trường liên quan.
- [ ] Chốt cơ chế đồng bộ khi kiểm tra lại, phát sinh/mất vi phạm, ẩn hoặc hiện cảnh báo.
- [ ] Chốt cách xử lý khi module nhận dữ liệu lỗi, chậm hoặc chưa có kết quả.
- [ ] Chốt cách nhận biết dữ liệu cũ và thời điểm kết quả được cập nhật.

### Cách thực hiện
1. Vẽ sơ đồ luồng dữ liệu RISK → INVOIC / Báo cáo / Tờ khai.
2. Lập bảng payload ở mức nghiệp vụ: trường dữ liệu, ý nghĩa, nguồn, thời điểm cập nhật, quy tắc khi null.
3. Xác định trách nhiệm lưu trữ và hiển thị; không mô tả chi tiết kỹ thuật API trong BRD nếu chưa cần thiết.
4. Đối chiếu nguyên tắc không chặn gán kê khai/lập tờ khai với cách các module tiêu thụ trạng thái cảnh báo.

### Đầu ra cần có
- Sơ đồ tích hợp.
- Bảng dữ liệu trao đổi và trách nhiệm module.
- Danh sách tình huống đồng bộ lỗi/chậm/chưa có dữ liệu.

### Điều kiện hoàn thành
- [ ] Các module liên quan thống nhất ý nghĩa và cách sử dụng kết quả RISK.

---

## Bước 9. Lập và xử lý danh sách vấn đề mở

### Công việc
- [ ] Tập hợp tất cả điểm chưa thống nhất từ Bước 1–8.
- [ ] Phân loại vấn đề: cần PO quyết định, cần nghiệp vụ xác nhận, cần Dev đánh giá, cần kiểm tra hệ thống hiện tại.
- [ ] Gán người phụ trách và hạn xử lý.
- [ ] Ghi lại quyết định, người xác nhận, ngày xác nhận và tài liệu bị ảnh hưởng.
- [ ] Với vấn đề chưa thể chốt, ghi rõ giả định tạm thời (nếu được phép), rủi ro và người phê duyệt; nếu chưa được phép giả định thì để mở.

### Mẫu Issue Log

| ID | Vấn đề / Câu hỏi | Tài liệu / mục liên quan | Loại xác nhận | Người phụ trách | Quyết định / Kết quả | Trạng thái |
|---|---|---|---|---|---|---|
| RISK-OPEN-001 | Phân biệt Cảnh báo/Hợp lệ với “Thiếu file XML”, “Thiếu thông tin kiểm chứng” | BR-002, BR-003, FS-FR-002 | PO / Nghiệp vụ | Kết quả gồm Cảnh báo (màu cam) và Hợp lệ (màu xanh); “Thiếu file XML” và “Thiếu thông tin kiểm chứng” thuộc Cảnh báo. | Người dùng xác nhận ngày 16/12/2026 | ☑ Closed |
| RISK-OPEN-002 | Nguồn và điều kiện đối chiếu tên, địa chỉ người bán/người mua | BR-008, FS-FR-002 AC-05 | PO + Nghiệp vụ | Tên và địa chỉ người bán trên hóa đơn đối chiếu với thông tin doanh nghiệp tra cứu theo MST người bán. Tên người mua trên hóa đơn đối chiếu với tên đăng ký tài khoản doanh nghiệp (`account.company_name`); địa chỉ người mua đối chiếu với địa chỉ đăng ký của tài khoản doanh nghiệp đã lưu trong CSDL. Không yêu cầu xác định tên trường CSDL địa chỉ người mua ở bước chốt nghiệp vụ này. | Người dùng xác nhận ngày 18/12/2026 | ☑ Closed |
| RISK-OPEN-003 | Thuật toán/chi tiết chuẩn hóa và đo tương đồng tên, địa chỉ | BR-008, SCOPE-90, SCOPE-96 | PO + Dev | Nguồn đối chiếu tên người mua đã chốt là `account.company_name`; tên người bán đối chiếu theo MST người bán. Ngưỡng và mức vi phạm đã chốt tại SCOPE-96. Còn cần đặc tả chi tiết thuật toán chuẩn hóa/đo tương đồng nếu tài liệu kỹ thuật chưa quy định. | Người dùng xác nhận nguồn đối chiếu người mua ngày 18/12/2026 | ☐ Open |
| RISK-OPEN-004 | Quy tắc đối chiếu ngày lập và ngày ký | BR-009, phụ lục 8.3 | PO / Nghiệp vụ | Chỉ có hai trường hợp: ngày ký trùng ngày lập thì hợp lệ; ngày ký khác ngày lập thì phát sinh cảnh báo với nội dung “Ngày ký hóa đơn không trùng ngày lập”. Không sử dụng điều kiện riêng “ngày lập lớn hơn ngày ký”. | Người dùng xác nhận trong phiên làm việc ngày 18/12/2026 | ☑ Closed |
| RISK-OPEN-005 | Ma trận trường thiếu và tiêu chí bỏ qua với hóa đơn MTT | BR-003, FS-FR-002 | PO + Dev | Khi MTT thiếu chữ ký số: bỏ qua kiểm tra tính toàn vẹn dựa trên chữ ký số, hiệu lực chứng thư và thông tin chủ thể ký; vẫn kiểm tra cấu trúc/cú pháp XML và các tiêu chí độc lập đủ dữ liệu. Khi thiếu ngày ký: bỏ qua đối chiếu ngày lập – ngày ký và kiểm tra hiệu lực chứng thư tại thời điểm ký; vẫn chạy các tiêu chí không phụ thuộc ngày ký. Khi thiếu thông tin người mua: bỏ qua đối chiếu tên/địa chỉ người mua; vẫn đối chiếu thông tin người bán và các tiêu chí khác đủ dữ liệu. Áp dụng ngoại lệ MTT tại BR-003: nếu các bước còn thực hiện được không phát hiện vi phạm thì kết quả Hợp lệ. | Người dùng đồng ý ma trận trong phiên làm việc ngày 18/12/2026 | ☑ Closed |
| RISK-OPEN-006 | Số lần/khoảng thời gian retry và trạng thái khi kiểm tra một phần | BR-010, FS-FR-002 | PO + Dev | Có cơ chế retry khi kiểm tra/tra cứu thất bại; số lần và khoảng thời gian retry chưa được chốt, không đưa thông số cụ thể vào BRD. Khi một số tiêu chí kiểm tra thành công nhưng tiêu chí khác thất bại do không lấy được dữ liệu, hệ thống vẫn thực hiện các tiêu chí còn đủ dữ liệu; kết quả tổng thể áp dụng nguyên tắc thiếu dữ liệu theo SCOPE-33 và các ngoại lệ MTT theo SCOPE-95/SCOPE-100. Khi retry lấy được dữ liệu và kết quả tiêu chí thay đổi, cập nhật tiêu chí đó và đánh giá lại kết quả tổng thể theo SCOPE-77/SCOPE-78. | Người dùng xác nhận trong phiên làm việc ngày 18/12/2026. | ☑ Closed |
| RISK-OPEN-007 | Tách kết quả thực tế và trạng thái hiển thị sau khi ẩn | BR-011/012, FS-FR-004/005 | PO + Dev | | | ☐ Open |
| RISK-OPEN-008 | Quy tắc đồng bộ RISK với INVOIC, báo cáo và tờ khai | Scope, FR-001/004/005 | PO + Dev | | | ☐ Open |
| RISK-OPEN-009 | Phiên bản, nguồn và lịch cập nhật danh sách 1.500 doanh nghiệp | BR-006 | PO + Dev | | | ☐ Open |
| RISK-OPEN-010 | Rà soát mã BR dẫn chiếu sai/không nhất quán trong phụ lục | Phụ lục 8.1–8.3 | BA | | | ☐ Open |

### Điều kiện hoàn thành
- [ ] Mỗi vấn đề có quyết định hoặc được ghi nhận rõ là chưa chốt; không để câu hỏi ngầm trong BRD.

---

## Bước 10. Chuẩn bị cấu trúc và tiêu chí nghiệm thu BRD

### Công việc
- [ ] Thống nhất cấu trúc BRD sau khi chốt nghiệp vụ: Bối cảnh, Mục tiêu, Phạm vi, Thuật ngữ, Luồng nghiệp vụ, UC/FR mức nghiệp vụ, BR, dữ liệu/đối chiếu, tích hợp, phụ lục.
- [ ] Chuẩn hóa mã UC, FR, BR và cách dẫn chiếu giữa nội dung chính với phụ lục.
- [ ] Kiểm tra mọi tiêu chí trong danh mục RISK đều truy vết được tới BR và FR tương ứng.
- [ ] Kiểm tra mỗi BR có điều kiện, dữ liệu đầu vào, kết quả và ngoại lệ cần thiết.
- [ ] Kiểm tra mỗi FR có mục tiêu, tác nhân, trigger, tiền điều kiện, luồng chính, luồng thay thế, ngoại lệ, hậu điều kiện và AC phù hợp.
- [ ] Rà soát lỗi trùng lặp, sai mã tham chiếu, thuật ngữ không nhất quán và lỗi trình bày.
- [ ] Ghi phiên bản, ngày sửa đổi, nội dung thay đổi và người sửa.

### Cách thực hiện
1. Chỉ bắt đầu sửa BRD sau khi các đầu ra bắt buộc của Bước 1–9 đã sẵn sàng hoặc các vấn đề còn mở đã được PO chấp thuận ghi nhận.
2. Sửa theo thứ tự: phạm vi → luồng nghiệp vụ → danh mục tiêu chí → kết quả/trạng thái → BR → UC/FR ở mức BRD → phụ lục.
3. Sau khi sửa, rà soát traceability BRD ↔ FS; ghi rõ nội dung nào cần cập nhật FS tiếp theo.
4. Không tự sửa FS cùng lúc nếu chưa thống nhất phạm vi thay đổi; tạo danh sách tác động riêng.

### Đầu ra cần có
- BRD-RISK bản cập nhật có lịch sử thay đổi.
- Bảng traceability tiêu chí ↔ BR ↔ FR/UC ↔ AC.
- Danh sách nội dung cần cập nhật tiếp trong FS-RISK.

### Điều kiện hoàn thành
- [ ] PO/đầu mối nghiệp vụ duyệt các quyết định nghiệp vụ.
- [ ] Dev xác nhận các điểm dữ liệu/luồng xử lý có ảnh hưởng triển khai.
- [ ] BA hoàn tất kiểm tra tính nhất quán và truy vết.

---

## Tiêu chí sẵn sàng bắt đầu sửa BRD

Chỉ coi là sẵn sàng khi có đủ các đầu ra tối thiểu sau:

- [ ] Phạm vi RISK và ranh giới với INVOIC/Báo cáo/Tờ khai đã được xác nhận.
- [ ] Danh mục tiêu chí kiểm tra và điều kiện áp dụng đã được xác nhận.
- [ ] Quy tắc kết quả Cảnh báo/Hợp lệ, thiếu dữ liệu và tổng hợp nhiều vi phạm đã được xác nhận.
- [ ] Ma trận nguồn dữ liệu và cách đối chiếu theo từng tiêu chí đã được xác nhận.
- [ ] Lịch kiểm tra, retry, lỗi và kiểm tra một phần đã được thống nhất.
- [ ] Quy tắc ẩn/hiện cảnh báo và tác động liên module đã được thống nhất.
- [ ] Các vấn đề mở có quyết định hoặc được ghi nhận minh bạch là chưa chốt.

**Lưu ý:** Checklist này là kế hoạch làm việc và danh sách điểm cần xác nhận dựa trên BRD/FS hiện tại; không phải bản thay thế BRD và không tự biến các đề xuất thành yêu cầu đã duyệt.


### Kết quả thực hiện Bước 1 – Rà soát nguồn và căn cứ

**Ngày thực hiện:** 16/12/2026  
**Phạm vi đã kiểm tra:** BRD-RISK, FS-RISK trên GitHub; bộ DOC-v2.0 phần RISK; tài liệu frontend as-is; mã nguồn frontend được cung cấp; file bối cảnh dự án và file khai báo repository.

**Trạng thái:** Đã rà soát các nguồn hiện có. Chưa thể kết luận Bước 1 hoàn tất tuyệt đối vì thiếu một số tài liệu gốc được các tài liệu RISK dẫn chiếu (chi tiết tại mục 1.5).

#### 1.1. Danh mục nguồn đã kiểm tra

| Nguồn | Phiên bản / dấu hiệu nhận diện | Nội dung đã kiểm tra | Giá trị sử dụng | Giới hạn |
|---|---|---|---|---|
| `msmi2.0/RISK/BRD-RISK.md` | v0.1, ngày 25/11/2026, trạng thái Draft | Toàn bộ tài liệu: bối cảnh, phạm vi, luồng, UC/FR, BR-001 đến BR-013, phụ lục | Nguồn yêu cầu RISK hiện hành trong repository | Chưa có phê duyệt; một số quy tắc và dẫn chiếu chưa nhất quán |
| `msmi2.0/RISK/FS-RISK.md` | v0.1, ngày 25/11/2026, trạng thái Draft | Toàn bộ FR-001 đến FR-005, luồng, ngoại lệ, AC, NFR | Đặc tả chi tiết hiện tại để đối chiếu với BRD | Chưa có phê duyệt; có điểm diễn giải khác BRD và có nội dung cần làm rõ |
| `DOC-v2.0/03-modules/risk/DOC-04-business-rules.md` | v2.0, ngày 08/11/2026, Baseline Unified v2.0 | Danh mục và chi tiết BR-001 đến BR-006 | Căn cứ nghiệp vụ RISK trong bộ DOC-v2.0 | Có quy tắc cũ/khác với BRD hiện tại; không thể tự động coi toàn bộ là yêu cầu đã duyệt |
| `DOC-v2.0/03-modules/risk/DOC-05-use-cases.md` | v2.0, ngày 08/11/2026 | UC-001 đến UC-004 | Đối chiếu phạm vi và luồng use case | Có UC và hành vi không còn tương ứng với BRD/FS v0.1 |
| `DOC-v2.0/03-modules/risk/DOC-06-srs.md` | v2.0, ngày 08/11/2026 | FR-001 đến FR-005 và mô tả chi tiết | Đối chiếu yêu cầu chức năng, dữ liệu và xử lý | Một số mô tả mâu thuẫn với BRD/FS hiện tại, cần xác định nội dung nào được kế thừa |
| `DOC-v2.0/03-modules/risk/DOC-07-acceptance-criteria.md` | v2.0, ngày 08/11/2026 | AC-001 đến AC-004 | Đối chiếu tiêu chí nghiệm thu đã có trong baseline | Có kịch bản khóa kê khai và chỉ tập trung hóa đơn mua vào, khác định hướng BRD hiện tại |
| Frontend as-is: `docs/as-is/01-pham-vi-he-thong.md` | Snapshot frontend commit `6fe08922d289c57569537559c387d21bababfc41` | Phạm vi màn hình hóa đơn, tra cứu MST/CCCD, tình trạng doanh nghiệp | Nhận diện các màn hình và thao tác đang được ghi nhận | Là tài liệu mô tả FE; không chứng minh toàn bộ xử lý backend |
| Frontend as-is: `02-luong-nghiep-vu/04-hoa-don.md`, `03-quy-tac-va-trang-thai/03-hoa-don.md`, `10-danh-muc-trang-thai.md`, `05-phu-thuoc-be-api/03-hoa-don-va-tep.md`, `05-phu-thuoc-be-api/07-hop-thu-danh-muc-va-tra-cuu.md` | Cùng snapshot nêu trên | Ẩn cảnh báo, tra cứu MST/CCCD, trường `warning.status`, `hide_status`, API FE gọi | Bằng chứng hành vi FE as-is ở mức code/documentation | Không xác nhận thuật toán đánh giá rủi ro backend |
| Frontend source: `src/app/hoa-don/List.tsx`, `View.tsx`, `InvoicesService.ts`, các trang tra cứu MST/CCCD | Snapshot `frontend-main-src.zip`, commit ghi trong archive là `f4bb22955b6eadf688a6229495d68cfe6ab87544` | Nút ẩn/hiện cảnh báo, gọi PATCH `hide_status`, các màn hình hóa đơn và tra cứu | Kiểm chứng một số thao tác FE trực tiếp trong source | Chưa có backend source trong các file được cung cấp; không kết luận xử lý phía server |

#### 1.2. Bảng đối chiếu theo chủ đề

| Chủ đề | BRD-RISK v0.1 | FS-RISK v0.1 | DOC-v2.0 RISK | Frontend as-is / source | Nhận định và việc cần xử lý |
|---|---|---|---|---|---|
| Phạm vi hóa đơn | Mua vào và bán ra; hóa đơn thường và MTT | Mua/bán, thường/MTT | Các mô tả cốt lõi tập trung hóa đơn mua vào/người bán | FE có danh sách mua vào và bán ra, dùng chung component List/View | BRD/FS đang mở rộng so với baseline DOC-v2.0. Cần xác nhận đây là chủ trương v2 đã chốt; FE hiện có hai chiều không đồng nghĩa backend đã kiểm tra rủi ro cả hai chiều |
| Danh mục tiêu chí | Nêu sáu nhóm/loại ở phần phạm vi; BR-004 đến BR-009 phân rã thành nhiều quy tắc | FR-002 mô tả các bước: MST, thời gian hoạt động, danh sách 1.500, tthai, XML/chữ ký/tên, ngày ký-ngày lập | DOC-04 có sáu BR: pháp lý MST, blacklist, trạng thái hóa đơn, mốc thời gian, XML/chữ ký, tên/địa chỉ | Tài liệu FE as-is không xác nhận có engine kiểm tra đầy đủ các tiêu chí này | Cần lập một danh mục tiêu chí duy nhất và làm rõ “sáu loại” là sáu nhóm hay sáu rule; không gộp rule có nguồn dữ liệu/điều kiện khác nhau |
| MST đối chiếu | BR-001: mua vào dùng MST người bán; bán ra dùng MST người mua | FR-002 bước 1 áp dụng cho pháp lý, thời gian hoạt động và danh sách 1.500; AC-01 nhắc BR-004/005/006 | DOC-04 chủ yếu dùng `nbmst` của người bán và hóa đơn mua vào | FE có tra cứu MST/CCCD độc lập và mở tình trạng doanh nghiệp từ hóa đơn | Cần PO xác nhận phạm vi mua/bán và từng tiêu chí; DOC-v2.0 không đủ căn cứ để suy rộng quy tắc hai chiều |
| Trạng thái pháp lý NNT | BR-004 dẫn bảng 8.2; bảng có mã 00,01,02,03,04,05,06,07,09 | FR-002 dẫn bảng mã BRD 8.1 (có vẻ nhầm số mục); AC-01/02 có chỗ dẫn mã BR khác | DOC-04 mô tả các mã 00,01,02,03,05 và cách gán màu khác bảng BRD | FE as-is có màn tra cứu MST và chuẩn hóa nhãn trạng thái, nhưng tài liệu FE không xác nhận đầy đủ bảng mã cảnh báo RISK | Cần PO duyệt bảng mã và cách diễn giải. Cần sửa tham chiếu mục trong FS sau khi thống nhất |
| Danh sách 1.500 DN | BR-006 cảnh báo nhưng không chặn gán kê khai/lập tờ khai | FR-002 AC-03 ghi rõ không khóa gán kê khai/lập tờ khai | DOC-04 BR-002 và DOC-06 FR-002 mô tả khóa tự động phân bổ/khấu trừ; DOC-07 AC-001 yêu cầu kế toán dừng thanh toán/không kê khai | FE as-is không cung cấp bằng chứng xác nhận có/không khóa từ backend | Đây là khác biệt nghiệp vụ trọng yếu. Hướng BRD v0.1 là không chặn; cần PO xác nhận quyết định thay đổi so với DOC-v2.0 và ghi nguồn quyết định |
| Trạng thái `tthai` | BR-007 cảnh báo hóa đơn đã bị thay thế/điều chỉnh/hủy; bảng 8.1 đánh dấu mã 4,5,6 bất thường | FR-002 bước 5 dùng nhóm đã bị thay thế/điều chỉnh/hủy | DOC-04 BR-003 diễn giải mã 2,3,4 là bị điều chỉnh/thay thế/hủy; các nhãn/mã khác với bảng BRD | FE as-is có trạng thái `tthai` và mở hóa đơn liên quan cho một tập trạng thái; tài liệu FE cảnh báo không tự suy diễn state machine | Cần xác nhận bảng mã chuẩn từ nguồn dữ liệu CQT và phân biệt “hóa đơn thay thế/điều chỉnh” với “hóa đơn bị thay thế/điều chỉnh” |
| XML/chữ ký số/tên chủ thể | BR-008 kiểm tra hash, chứng thư, tên người bán so với CSDL Thuế và tên người mua so với `account.company_name` | FR-002 bước 6 nói kiểm tra người bán theo vai trò đối tác; AC-05 lại so khớp cả người bán và người mua với hai nguồn nêu trong BR-008 | DOC-04/06 mô tả kiểm tra XML, chữ ký và so khớp tên/địa chỉ, nhưng mô tả thuật toán/nguồn chưa đồng nhất với BRD | FE có luồng upload/kiểm tra XML nhưng tài liệu as-is nhấn mạnh không coi FE là bộ tự xác minh chữ ký độc lập | Cần PO/Dev xác nhận nguồn so sánh từng bên, phạm vi kiểm tra chữ ký và algorithm thực tế; không mô tả FE là đã xác thực chữ ký nếu chỉ gọi API |
| Ngày lập và ngày ký | BR-009: lập > ký là cảnh báo bất thường; lập < ký là cần xác nhận; bằng nhau hợp lệ | FR-002 AC-06: lập > ký Đỏ; lập < ký Cam; bằng nhau hợp lệ | DOC-v2.0 không thấy rule tương ứng được mô tả rõ như BR-009 | Không tìm thấy bằng chứng FE as-is xác định rule này | Cần PO xác nhận ý nghĩa nghiệp vụ và mức màu; đồng thời rà soát lỗi lặp ký hiệu (b) trong BR-009 |
| Thiếu XML / thiếu dữ liệu | BR-002 quy định hai kết quả Cảnh báo/Hợp lệ; BR-003 mô tả “Thiếu file XML” và “Thiếu thông tin kiểm chứng” | FR-002 EX-02/03/04 mô tả các trường hợp thiếu dữ liệu | DOC-v2.0 RISK không thể hiện đầy đủ mô hình ngoại lệ giống BRD/FS hiện tại | FE as-is có quy trình crawl/tải XML và nhánh thiếu XML, nhưng đây là luồng lấy file, không phải kết luận RISK | Đã chốt: hai trường hợp “Thiếu file XML” và “Thiếu thông tin kiểm chứng” thuộc kết quả Cảnh báo; xem SCOPE-28 |
| Ẩn/hiện cảnh báo | BR-011 nói ẩn chỉ thay đổi hiển thị, không đổi kết quả thực tế/vi phạm; BR-012 hiện lại thì đánh giá lại | FR-004 ghi kết quả hiển thị thành Hợp lệ; FR-005 bỏ ẩn và đánh giá lại | DOC-05 UC-004 yêu cầu nhập lý do, lưu origin_status và loại khỏi dashboard | FE List yêu cầu xác nhận khi ẩn nhiều; View có nút ẩn/hiện; gọi PATCH `hide_status`; tài liệu as-is ghi handler không đổi `tthai` hoặc `ttxly` | Có khác biệt rõ giữa DOC-v2.0, BRD và FE. BRD v0.1 gần với hành vi FE hơn DOC-05 về việc không nhập lý do; cần xác nhận backend lưu gì và kết quả hiển thị ở các điểm tích hợp |
| Lịch kiểm tra/retry | BR-010: chạy ngay sau đồng bộ; MST lỗi 5 phút/thành công 2 ngày; dữ liệu hóa đơn lỗi 5 phút/thành công 8 giờ | FR-001 trigger và EX-01 mô tả kiểm tra ngay/retry 5 phút; chưa mô tả chi tiết từng loại nguồn như BR-010 | DOC-v2.0 nêu quét định kỳ nhưng không có lịch tương đương rõ trong tài liệu đã kiểm tra | FE as-is có đồng bộ/crawl nhưng không chứng minh lịch job RISK backend | Cần xác minh với Dev/backend; không dùng luồng crawl FE để suy ra lịch job RISK |
| Tra cứu MST/CCCD | BRD mô tả nhập một/nhiều mã, Excel và xuất Excel | FR-003 mô tả nhập một/nhiều mã, import Excel, khử trùng, xuất Excel | DOC-05/06 mô tả API tra cứu trực tuyến và dữ liệu trả về, nhưng khác tên API/nguồn | FE as-is có hai tab MST và CMND/CCCD, nhập tay/Excel, tra cứu và xuất Excel; MST dùng endpoint manager; CCCD có proxy và fallback theo nhánh lỗi | Có bằng chứng FE cho chức năng tra cứu; cần giữ rõ khác biệt MST và CCCD về API, fallback và xử lý không tìm thấy |
| Tích hợp hiển thị | BRD nói kết quả hiển thị trên INVOIC, báo cáo và tờ khai; RISK không chặn thao tác kê khai | FR-001 AC-05 yêu cầu kết quả thống nhất ở điểm hiển thị đã tích hợp | DOC-v2.0 mô tả Dashboard/giám sát thuế và khóa gợi ý khấu trừ | FE as-is thể hiện `warning.status` ở danh sách hóa đơn và bảng kê; có màn Tình trạng doanh nghiệp | Cần chốt trường dữ liệu và nguồn hiển thị chính thức; bằng chứng FE chỉ cho biết một số nơi đọc `warning.status`, không xác nhận toàn bộ đồng bộ backend |

#### 1.3. Các sai khác / vấn đề đã phát hiện cần ghi nhận

| ID tạm | Vấn đề | Căn cứ | Phân loại | Hướng xử lý đề xuất (chưa phải quyết định nghiệp vụ) |
|---|---|---|---|---|
| SRC-01 | DOC-v2.0 mô tả khóa khấu trừ/gán kê khai khi thuộc danh sách 1.500, trong khi BRD/FS v0.1 nói không chặn | DOC-04 BR-002, DOC-06 FR-002, DOC-07 AC-001 vs BRD BR-006, FS FR-002 AC-03 | Khác biệt nghiệp vụ cần PO xác nhận | Xác nhận quyết định v2 và căn cứ thay đổi; sau đó thống nhất toàn bộ tài liệu |
| SRC-02 | DOC-v2.0 tập trung người bán/hóa đơn mua vào, BRD/FS v0.1 mở rộng cả mua vào và bán ra | DOC-04/05/06 vs BRD Scope, BR-001, FS FR-002 | Khác biệt phạm vi | PO xác nhận phạm vi chính thức; Dev xác nhận nguồn dữ liệu/logic hai chiều |
| SRC-03 | Mã `tthai` trong DOC-v2.0 khác bảng mã ở BRD | DOC-04 BR-003 vs BRD phụ lục 8.1 | Mâu thuẫn dữ liệu tham chiếu | Xác minh từ schema/nguồn CQT hoặc backend; PO duyệt bảng mã chuẩn |
| SRC-04 | Bảng mã tình trạng NNT và mức màu giữa DOC-v2.0 và BRD khác nhau | DOC-04 BR-001 vs BRD phụ lục 8.2 | Mâu thuẫn quy tắc | Chốt danh mục mã, nhãn, màu và tiêu chí nào làm cảnh báo |
| SRC-05 | DOC-05 UC-004 yêu cầu nhập lý do khi ẩn; BRD/FS và FE as-is không yêu cầu | DOC-05 UC-004 vs BRD BR-011, FS FR-004, FE source | Khác biệt nghiệp vụ/hành vi | PO xác nhận bỏ yêu cầu nhập lý do hay giữ lại; nếu bỏ, cần ghi rõ quyết định |
| SRC-06 | BRD/FS mô tả hai kết quả Cảnh báo/Hợp lệ nhưng thêm các trường hợp “Thiếu XML”, “Thiếu thông tin kiểm chứng” | BRD BR-002/003; FS FR-002 EX-02/04 | Mô tả chưa rõ quan hệ giữa kết quả và trường hợp thiếu dữ liệu | Đã chốt: “Thiếu file XML” và “Thiếu thông tin kiểm chứng” thuộc kết quả Cảnh báo; xem SCOPE-28 |
| SRC-07 | Nguồn so sánh tên người mua/người bán chưa thống nhất | BRD BR-008 vs FS FR-002 bước 6 và AC-05 vs DOC-04 BR-006 | Thiếu nhất quán nguồn dữ liệu | Lập ma trận từng bên và nguồn; PO/Dev xác nhận |
| SRC-08 | DOC-v2.0, BRD và FS dùng mã BR/FR/UC khác hệ thống; traceability có nguy cơ sai | DOC-04/05/06 vs BRD/FS v0.1 | Lỗi cấu trúc/truy vết | Lập mapping mã cũ ↔ mã hiện tại, không giữ nguyên tham chiếu sai |
| SRC-09 | BRD phụ lục dẫn chiếu sai mã BR: bảng tthai ghi BR-006 trong khi quy tắc trạng thái là BR-007; bảng tình trạng NNT ghi BR-003 trong khi quy tắc pháp lý là BR-004 | BRD phụ lục 8.1, 8.2; BR-004, BR-007 | Lỗi biên tập/truy vết | Sửa khi cập nhật BRD sau khi chốt danh mục rule |
| SRC-10 | FS FR-002 bước 2 dẫn bảng mã ở BRD mục 8.1, trong khi bảng tình trạng NNT ở mục 8.2; AC-01 dẫn BR không khớp tiêu chí | FS FR-002; BRD phụ lục | Lỗi tham chiếu | Sửa đồng bộ sau khi chốt danh mục |
| SRC-11 | DOC-05 UC-003 mô tả tab đối soát hóa đơn bị thay đổi và liên kết song song, nhưng BRD/FS v0.1 không có UC riêng tương ứng | DOC-05 UC-003 vs BRD/FS | Khác biệt phạm vi/chức năng | PO xác nhận có đưa chức năng liên kết hóa đơn thay thế/điều chỉnh vào RISK hay thuộc INVOIC/TBSS |
| SRC-12 | BRD BR-009 có ký hiệu (b) bị lặp cho điều kiện ngày lập < ngày ký và ngày lập = ngày ký | BRD BR-009 | Lỗi biên tập | Sửa ký hiệu sau khi xác nhận nội dung rule |
| SRC-13 | FE as-is thể hiện `hide_status` là trường riêng và handler không đổi `tthai`/`ttxly`; BRD thuật ngữ mô tả ẩn như chuyển kết quả từ Cảnh báo sang Hợp lệ | FE as-is R-INV-020, source `InvoicesService.patchHideStatus`; BRD mục 3, BR-011 | Khác biệt mô hình dữ liệu/diễn đạt | Giữ riêng kết quả kiểm tra và trạng thái ẩn trong mô hình BRD; xác minh backend |
| SRC-14 | BRD/FS mô tả lịch retry/job RISK nhưng nguồn FE hiện có không xác nhận lịch chạy backend | BRD BR-010; FS FR-001; frontend as-is | Thiếu bằng chứng nguồn | Yêu cầu Dev cung cấp job/backend source hoặc xác nhận lịch đang vận hành |
| SRC-15 | Các tiêu chí ngày lập/ngày ký và kiểm tra tên/địa chỉ có trong BRD/FS nhưng không được chứng minh bởi tài liệu FE as-is đã đọc | BRD BR-008/009; FS FR-002 | Chưa có bằng chứng as-is | Xác minh bằng backend/source nghiệp vụ hoặc quyết định PO; không coi FE là căn cứ |

#### 1.4. Bằng chứng FE as-is đã xác minh

1. **Màn hình và chức năng tra cứu:** tài liệu as-is liệt kê `/hoa-don/kiem-tra-mst` với hai tab MST và CMND/CCCD; hỗ trợ nhập tay hoặc upload Excel, tra cứu và xuất Excel. Luồng MST gọi `TaxCodeService.searchTaxCode`; CCCD gọi proxy `searchCMNDv2` và chỉ fallback `searchCMND` khi request reject. Đây là mô tả luồng FE, không phải xác nhận chất lượng hay tính sẵn sàng của nguồn dữ liệu.
2. **Ẩn cảnh báo nhiều hóa đơn:** tài liệu as-is ghi thao tác chọn dòng → xác nhận → PATCH `hide_status=true`; quy tắc as-is nêu handler không đổi `tthai` hoặc `ttxly`.
3. **Ẩn/hiện trên chi tiết:** source `src/app/hoa-don/View.tsx` hiển thị nút “Hiện cảnh báo” khi `invoice.warning.hide_status` là true và nút “Ẩn cảnh báo” khi false; thao tác gọi `patchHideStatus(false/true)`.
4. **API FE:** `src/app/hoa-don/InvoicesService.ts` gọi PATCH `invoices/{id}/hide_status` với payload `{ hide_status }`.
5. **Hai kết quả hiển thị:** tài liệu danh mục trạng thái as-is ghi `warning.status` có hai nhãn “Cảnh báo” và “Hợp lệ”, nhưng nói rõ tài liệu/source FE không định nghĩa đầy đủ thuật toán backend xác định hợp lệ.
6. **Các điểm hiển thị:** source FE đọc `warning.status` ở danh sách hóa đơn và bảng kê. Đây là bằng chứng các điểm đọc trường trên FE, không đủ để kết luận quy tắc đồng bộ toàn hệ thống.

#### 1.5. Nguồn chưa có / chưa thể xác minh

- **HDSD mSMI 1.0:** file bối cảnh dự án nêu đây là nguồn thông tin mSMI 1.0; DOC-v2.0 cũng dẫn chiếu HDSD, đặc biệt mục 6.13 và 6.14. Tuy nhiên, trong các file được cung cấp ở phiên làm việc này không có file HDSD.docx. Vì vậy chưa đối chiếu trực tiếp được nội dung HDSD.
- **Tài liệu gốc “Tính năng phần mềm quản lý rủi ro hóa đơn mSMI.docx”, tài liệu thiết kế CSDL, Document API:** DOC-v2.0 ghi các tài liệu này là căn cứ, nhưng các file gốc không có trong bộ file hiện nhận được. Chưa thể xác minh DOC-v2.0 trích dẫn có chính xác và đầy đủ hay không.
- **Backend source:** bộ source được cung cấp trong phiên này là frontend. Chưa có `backend/service_risk/`, routes hoặc models để xác minh engine đánh giá, lịch job, dữ liệu lưu và xử lý lỗi.
- **Repository:** đã truy cập được repository theo đúng khai báo `Tuyetpa04/ABC171126`, nhánh `main`; không chuyển repository.

**Việc cần bổ sung để khép Bước 1:**- [ ] Cung cấp HDSD mSMI 1.0 (đặc biệt mục 6.13, 6.14).
- [ ] Cung cấp tài liệu gốc “Tính năng phần mềm quản lý rủi ro hóa đơn mSMI.docx” nếu còn lưu.
- [ ] Cung cấp backend source hoặc trích xuất liên quan `service_risk`, job kiểm tra, model cảnh báo và API cập nhật `hide_status`.
- [ ] PO xác nhận các khác biệt SRC-01, SRC-02, SRC-05, SRC-06, SRC-11; Dev xác nhận SRC-03, SRC-07, SRC-13, SRC-14 và nguồn dữ liệu tương ứng.

#### 1.6. Kết luận Bước 1

- Đã hoàn tất việc đọc và lập đối chiếu trên các nguồn hiện có: BRD, FS, DOC-v2.0 RISK, tài liệu FE as-is và frontend source.
- Đã xác định các nhóm khác biệt trọng yếu: phạm vi mua/bán; khóa hay không khóa kê khai với danh sách 1.500; mã trạng thái NNT/`tthai`; mô hình kết quả và thiếu dữ liệu; nguồn đối chiếu tên; ẩn/hiện cảnh báo; lịch kiểm tra; traceability UC/FR/BR.
- **Chưa đánh dấu Bước 1 hoàn thành hoàn toàn** do thiếu HDSD mSMI 1.0, tài liệu nghiệp vụ gốc và backend source. Các kết luận về backend/job vẫn là “chưa xác minh”.
- Không có nội dung nào trong bảng đối chiếu này tự động trở thành quy tắc nghiệp vụ đã duyệt. Các điểm SRC cần được đưa vào Issue Log và xác nhận ở các bước tiếp theo.


## Bước 2. Chốt phạm vi module RISK

> **Trạng thái:** Đang thực hiện. Chỉ ghi nhận các quyết định đã được người dùng xác nhận; các nội dung chưa xác nhận không được xem là phạm vi đã chốt.

### 2.1. Quyết định đã chốt

| ID | Nội dung | Quyết định | Căn cứ xác nhận | Trạng thái |
|---|---|---|---|---|
| SCOPE-01 | Chiều hóa đơn RISK kiểm tra | **Chỉ kiểm tra hóa đơn mua vào. Không kiểm tra hóa đơn bán ra.** | Người dùng chốt phương án A tại phiên làm việc ngày 16/12/2026. | Đã chốt |
| SCOPE-02 | Loại hóa đơn thuộc phạm vi kiểm tra | **Bao gồm cả hóa đơn điện tử thông thường và hóa đơn MTT.** | Người dùng xác nhận tại phiên làm việc ngày 16/12/2026. | Đã chốt |
| SCOPE-03 | Xử lý hóa đơn thuộc danh sách 1.500 doanh nghiệp trên tờ khai 01/GTGT | **Hóa đơn thuộc danh sách 1.500 doanh nghiệp chưa được kế toán trưởng xác nhận không được đưa vào tờ khai 01/GTGT.** | Người dùng điều chỉnh và xác nhận lại tại phiên làm việc ngày 16/12/2026. | Đã chốt |
| SCOPE-04 | Hành động sau khi kế toán trưởng xác nhận | **Sau khi kế toán trưởng xác nhận, hóa đơn đủ điều kiện được đưa vào tờ khai; kế toán viên phải tải lại trang và thực hiện lại thao tác lập tờ khai vì lần lập trước chưa được lưu.** | Người dùng mô tả và xác nhận quy trình tại phiên làm việc ngày 16/12/2026. | Đã chốt |
| SCOPE-05 | Thông tin lưu vết xác nhận của kế toán trưởng | **Lưu người xác nhận và thời điểm xác nhận.** | Người dùng chọn phương án A tại phiên làm việc ngày 16/12/2026. | Đã chốt |
| SCOPE-06 | Gán hóa đơn vào kỳ kê khai | **Hóa đơn thuộc danh sách 1.500 doanh nghiệp vẫn được phép gán vào kỳ kê khai; chỉ không được đưa vào tờ khai 01/GTGT khi chưa được kế toán trưởng xác nhận.** | Người dùng điều chỉnh và xác nhận lại tại phiên làm việc ngày 16/12/2026. | Đã chốt |
| SCOPE-07 | Lập và lưu tờ khai 01/GTGT | **Khi người dùng chọn thông tin lập tờ khai, hệ thống lấy các hóa đơn và tính toán; nếu còn hóa đơn thuộc danh sách 1.500 doanh nghiệp chưa được kế toán trưởng xác nhận thì thông báo và hiển thị danh sách cụ thể các hóa đơn đó. Kế toán viên vẫn được lập/kiểm tra tờ khai nhưng khi nhấn Lưu, hệ thống phải kiểm tra lại; chỉ cho lưu khi không còn hóa đơn thuộc danh sách này chưa được xác nhận.** | Người dùng mô tả và xác nhận quy trình tại phiên làm việc ngày 16/12/2026. | Đã chốt |
| SCOPE-08 | Thông tin hiển thị trong danh sách hóa đơn chưa được xác nhận | **Danh sách chỉ cần hiển thị thông tin nhận diện hóa đơn; không cần hiển thị trạng thái xác nhận riêng hoặc người đã xác nhận.** | Người dùng xác nhận tại phiên làm việc ngày 16/12/2026. | Đã chốt |
| SCOPE-09 | Phạm vi chức năng tra cứu MST/CMND/CCCD | **Chức năng tra cứu MST và CMND/CCCD tiếp tục thuộc phạm vi module RISK trong mSMI 2.0.** | Người dùng xác nhận tại phiên làm việc ngày 16/12/2026. | Đã chốt |
| SCOPE-10 | Thao tác tra cứu MST/CMND/CCCD | **Giữ đầy đủ các thao tác hiện tại: nhập một mã, tra cứu, import Excel để tra cứu nhiều mã và xuất Excel. Tra cứu nhiều mã bắt buộc thực hiện bằng import Excel, không hỗ trợ nhập tay nhiều mã.** | Người dùng xác nhận và làm rõ tại phiên làm việc ngày 16/12/2026. | Đã chốt |
| SCOPE-11 | Xử lý mã trùng khi import Excel tra cứu nhiều MST/CMND/CCCD | **Hệ thống tự động loại bỏ mã trùng trong file Excel trước khi thực hiện tra cứu.** | Người dùng xác nhận tại phiên làm việc ngày 16/12/2026. | Đã chốt |
| SCOPE-12 | Nội dung file Excel kết quả tra cứu | **Quyết định cũ về việc chỉ xuất thông tin tra cứu thành công đã được thay thế bởi SCOPE-13; áp dụng SCOPE-13: xuất đầy đủ tất cả các dòng và trường thông tin trong danh sách kết quả trên màn hình, không lọc theo tình trạng tra cứu.** | Người dùng điều chỉnh và xác nhận tại phiên làm việc ngày 16/12/2026; được thay thế bởi SCOPE-13. | Đã thay thế |
| SCOPE-13 | Nội dung xuất Excel kết quả tra cứu | **Khi xuất Excel, xuất đầy đủ các trường thông tin và tất cả các dòng có trong danh sách kết quả tra cứu trên màn hình; không lọc bỏ dòng theo tình trạng tra cứu.** | Người dùng điều chỉnh và xác nhận tại phiên làm việc ngày 16/12/2026. | Đã chốt |
| SCOPE-14 | Cách hiển thị khi tra cứu mã không tìm thấy thông tin | **Khi tra cứu một hoặc nhiều mã MST hoặc CMND/CCCD mà không tìm thấy thông tin trên nguồn tra cứu, hệ thống vẫn hiển thị dòng kết quả tương ứng và hiển thị “Không tìm thấy thông tin” tại cột “Tình trạng”.** | Người dùng điều chỉnh và xác nhận tại phiên làm việc ngày 21/12/2026. | Đã chốt |
| SCOPE-15 | Thông báo khi tra cứu một mã gặp lỗi kỹ thuật | **Màn hình hiển thị thông báo riêng “Tra cứu thất bại, vui lòng thử lại” khi dịch vụ tra cứu gặp lỗi kỹ thuật hoặc không phản hồi.** | Người dùng xác nhận tại phiên làm việc ngày 16/12/2026. | Đã chốt |
| SCOPE-16 | Tiếp tục tra cứu Excel khi một số mã gặp lỗi kỹ thuật | **Khi tra cứu nhiều mã bằng Excel, nếu một số mã gặp lỗi kỹ thuật thì hệ thống vẫn tiếp tục tra cứu các mã còn lại.** | Người dùng xác nhận tại phiên làm việc ngày 16/12/2026. | Đã chốt |
| SCOPE-17 | Thông tin tổng kết sau tra cứu Excel | **Sau khi tra cứu nhiều mã bằng Excel, màn hình chỉ hiển thị tổng số MST trong danh sách kết quả; không hiển thị các số liệu tổng kết phân loại khác.** | Người dùng xác nhận tại phiên làm việc ngày 16/12/2026. | Đã chốt |
| SCOPE-18 | Thứ tự dữ liệu trong file Excel kết quả tra cứu | **File Excel kết quả được xuất theo đúng thứ tự của danh sách kết quả tra cứu trên màn hình.** | Người dùng xác nhận tại phiên làm việc ngày 16/12/2026. | Đã chốt |
| SCOPE-19 | Kiểm tra cấu trúc file Excel đầu vào | **Nếu file Excel không có cột chứa mã MST/CMND/CCCD hoặc hệ thống không đọc được dữ liệu trong file thì hiển thị thông báo lỗi và dừng lượt tra cứu.** | Người dùng xác nhận tại phiên làm việc ngày 16/12/2026. | Đã chốt |
| SCOPE-20 | Xử lý dòng trống hoặc không có mã trong Excel đầu vào | **Hệ thống bỏ qua các dòng trống hoặc dòng không có mã MST/CMND/CCCD và tiếp tục tra cứu các dòng hợp lệ còn lại.** | Người dùng xác nhận tại phiên làm việc ngày 16/12/2026. | Đã chốt |
| SCOPE-21 | Xử lý mã số thuế không đúng định dạng trong Excel | **Không bỏ qua mã số thuế không hợp lệ. Ghi trạng thái “Mã số thuế không hợp lệ” vào cột “Tình trạng” và hiển thị màu vàng.** | Người dùng xác nhận tại phiên làm việc ngày 16/12/2026. | Đã chốt |
| SCOPE-22 | Xử lý CMND/CCCD không đúng định dạng trong Excel | **Không bỏ qua mã CMND/CCCD không hợp lệ. Ghi trạng thái “Số CMND/CCCD không hợp lệ” vào cột “Tình trạng” và hiển thị màu vàng.** | Người dùng xác nhận tại phiên làm việc ngày 16/12/2026. | Đã chốt |
| SCOPE-23 | Xuất Excel các mã không hợp lệ | **Khi xuất Excel kết quả tra cứu, giữ lại các dòng có mã số thuế hoặc CMND/CCCD không hợp lệ và giữ nguyên trạng thái tương ứng trong cột “Tình trạng”.** | Người dùng xác nhận tại phiên làm việc ngày 16/12/2026. | Đã chốt |
| SCOPE-24 | Trạng thái mã không có kết quả tra cứu trong Excel | **Với tất cả mã không có kết quả tra cứu, bất kể nguyên nhân không có kết quả, ghi “Chưa có thông tin” vào cột “Tình trạng” và hiển thị màu vàng; giữ dòng trong danh sách kết quả tra cứu. Mã không hợp lệ vẫn áp dụng trạng thái riêng theo SCOPE-21 và SCOPE-22.** | Người dùng điều chỉnh và xác nhận tại phiên làm việc ngày 16/12/2026. | Đã chốt |
| SCOPE-25 | Cách hiểu sáu loại vi phạm trong tài liệu nguồn | **“Sáu loại vi phạm” là sáu nhóm tiêu chí kiểm tra độc lập.** | Người dùng xác nhận tại phiên làm việc ngày 16/12/2026. | Đã chốt |
| SCOPE-26 | Danh sách sáu nhóm tiêu chí kiểm tra RISK | **Giữ nguyên sáu nhóm tiêu chí kiểm tra độc lập theo đúng danh sách hiện tại trong BRD; không tự ý thêm, bớt hoặc gộp/tách nhóm ở bước này.** | Người dùng xác nhận tại phiên làm việc ngày 16/12/2026. | Đã chốt |
| SCOPE-27 | Phạm vi áp dụng của sáu nhóm tiêu chí kiểm tra | **Cả sáu nhóm tiêu chí kiểm tra đều áp dụng cho cả hóa đơn điện tử thông thường và hóa đơn MTT.** | Người dùng xác nhận tại phiên làm việc ngày 16/12/2026. | Đã chốt |
| SCOPE-87 | Chiều hóa đơn áp dụng sáu nhóm tiêu chí kiểm tra | **Cả sáu nhóm tiêu chí kiểm tra chỉ áp dụng cho hóa đơn mua vào; không áp dụng cho hóa đơn bán ra. Phạm vi loại hóa đơn gồm hóa đơn điện tử thông thường và hóa đơn MTT.** | Người dùng xác nhận trong phiên làm việc ngày 18/12/2026. | Đã chốt |\n| SCOPE-28 | Kết quả kiểm tra và phân loại trường hợp thiếu dữ liệu | **Kết quả kiểm tra hóa đơn gồm hai giá trị: Cảnh báo (màu cam) và Hợp lệ (màu xanh). “Thiếu file XML” và “Thiếu thông tin kiểm chứng” thuộc kết quả Cảnh báo, không phải kết quả độc lập.** | Người dùng xác nhận tại phiên làm việc ngày 16/12/2026. | Đã chốt |
| SCOPE-88 | MST dùng để kiểm tra tình trạng pháp lý và thời gian hoạt động | **Đối với các tiêu chí kiểm tra tình trạng pháp lý và thời gian hoạt động của MST trên hóa đơn mua vào, sử dụng MST người bán trên hóa đơn làm MST đối chiếu.** | Người dùng xác nhận trong phiên làm việc ngày 18/12/2026. | Đã chốt |
| SCOPE-89 | Phạm vi kiểm tra tên người mua và người bán trên hóa đơn | **Thực hiện kiểm tra cả tên người mua và tên người bán trên hóa đơn.** Nguồn dữ liệu dùng để đối chiếu và cách ghép từng tên với MST tương ứng chưa được quyết định trong nội dung này. | Người dùng xác nhận trong phiên làm việc ngày 18/12/2026. | Đã chốt |
| SCOPE-90 | Quy tắc ghép cặp tên người mua/người bán với MST để đối chiếu | **Tên người bán trên hóa đơn được đối chiếu với tên doanh nghiệp theo MST người bán; tên người mua trên hóa đơn được đối chiếu với tên đăng ký của tài khoản doanh nghiệp (`account.company_name`).** Nguồn đối chiếu tên người mua là tài khoản doanh nghiệp, không phải tên doanh nghiệp tra cứu theo MST người mua. Thuật toán/điều kiện so khớp tên và địa chỉ áp dụng theo SCOPE-96. | Người dùng xác nhận trong phiên làm việc ngày 18/12/2026. | Đã chốt |
| SCOPE-91 | Phạm vi thông tin cần xác định về danh sách doanh nghiệp rủi ro | **Trong phạm vi nghiệp vụ RISK, chỉ cần xác định hệ thống có danh sách doanh nghiệp rủi ro được lưu trong CSDL và danh sách này được cập nhật để phục vụ kiểm tra. Không yêu cầu chốt nguồn cung cấp, định dạng tiếp nhận hoặc quy trình cập nhật danh sách trong nội dung thống nhất RISK.** | Người dùng xác nhận trong phiên làm việc ngày 18/12/2026. | Đã chốt |
| SCOPE-29 | Quy tắc tổng hợp nhiều vi phạm | **Chỉ cần hóa đơn có ít nhất một vi phạm thì kết luận hóa đơn là Cảnh báo (màu cam); không cần có từ hai vi phạm trở lên mới chuyển thành Cảnh báo.** | Người dùng xác nhận tại phiên làm việc ngày 16/12/2026. | Đã chốt |
| SCOPE-30 | Hiển thị khi hóa đơn có nhiều vi phạm | **Màn hình hiển thị tất cả các vi phạm được phát hiện trên hóa đơn; không chỉ hiển thị một vi phạm đại diện.** | Người dùng xác nhận tại phiên làm việc ngày 16/12/2026. | Đã chốt |
| SCOPE-31 | Thứ tự hiển thị các vi phạm | **Khi một hóa đơn có nhiều vi phạm, hiển thị các vi phạm theo đúng thứ tự sáu nhóm tiêu chí kiểm tra trong BRD hiện tại.** | Người dùng xác nhận tại phiên làm việc ngày 16/12/2026. | Đã chốt |
| SCOPE-32 | Kết quả khi không phát hiện vi phạm | **Nếu hóa đơn không có vi phạm ở cả sáu nhóm tiêu chí kiểm tra thì kết luận là Hợp lệ (màu xanh).** | Người dùng xác nhận tại phiên làm việc ngày 16/12/2026. | Đã chốt |
| SCOPE-33 | Xử lý khi không đủ dữ liệu cho một hoặc nhiều tiêu chí kiểm tra | **Nếu không đủ dữ liệu để kiểm tra một hoặc nhiều tiêu chí thì kết luận hóa đơn là Cảnh báo (màu cam), đồng thời vẫn tiếp tục kiểm tra các tiêu chí còn lại có đủ dữ liệu.** | Người dùng xác nhận tại phiên làm việc ngày 16/12/2026. | Đã chốt |### 2.2. Phạm vi áp dụng của quyết định
| SCOPE-34 | Hiển thị khi vừa có vi phạm vừa có tiêu chí thiếu dữ liệu | **Khi hóa đơn vừa có vi phạm được phát hiện, vừa có một hoặc nhiều tiêu chí không đủ dữ liệu kiểm tra, màn hình hiển thị tất cả vi phạm đã phát hiện và thông tin về các tiêu chí không đủ dữ liệu.** | Người dùng xác nhận tại phiên làm việc ngày 16/12/2026. | Đã chốt |
| SCOPE-35 | Hiển thị lý do cụ thể khi tiêu chí không đủ dữ liệu | **Khi một tiêu chí không đủ dữ liệu kiểm tra, hệ thống hiển thị lý do cụ thể tương ứng với tiêu chí đó, không chỉ hiển thị thông báo chung.** | Người dùng xác nhận tại phiên làm việc ngày 16/12/2026. | Đã chốt |- RISK chỉ thực hiện kiểm tra rủi ro trên **hóa đơn mua vào**; chiều hóa đơn bán ra nằm ngoài phạm vi.
| SCOPE-36 | Vị trí và màu hiển thị lý do thiếu dữ liệu | **Thông tin/lý do cụ thể của các tiêu chí không đủ dữ liệu được hiển thị chung với danh sách vi phạm đã phát hiện và sử dụng màu cam.** | Người dùng xác nhận tại phiên làm việc ngày 16/12/2026. | Đã chốt |- Phạm vi loại hóa đơn bao gồm **hóa đơn điện tử thông thường và hóa đơn MTT**.
| SCOPE-37 | Thứ tự hiển thị danh sách vi phạm và lý do thiếu dữ liệu | **Danh sách vi phạm và lý do thiếu dữ liệu được hiển thị theo thông tin/thứ tự đọc được từ CSDL; hệ thống không tự sắp xếp lại danh sách theo sáu nhóm tiêu chí hoặc theo thứ tự ưu tiên khác.** | Người dùng xác nhận tại phiên làm việc ngày 16/12/2026. | Đã chốt |- Việc MTT thiếu trường dữ liệu nào, tiêu chí nào được áp dụng/bỏ qua và cách tổng hợp kết quả sẽ được chốt riêng ở các bước nghiệp vụ tiếp theo; quyết định này chưa xác nhận chi tiết xử lý đó.
| SCOPE-38 | Cách hiển thị kết quả kiểm tra tại chi tiết hóa đơn | **Tại chi tiết hóa đơn, hệ thống hiển thị đầy đủ kết quả kiểm tra của từng nội dung, gồm cả kết quả hợp lệ và không hợp lệ; trình bày theo các nhóm và đúng thứ tự như ảnh mẫu người dùng cung cấp: Ngày ký hóa đơn → Thông tin chữ ký số → Tình trạng file hóa đơn → Tình trạng cấp mã của Cơ quan thuế → Kiểm tra tên đơn vị mua. Trong từng nhóm, hiển thị trạng thái và thông tin chi tiết tương ứng.** | Người dùng xác nhận tại phiên làm việc ngày 16/12/2026. | Đã chốt |- Với hóa đơn thuộc **danh sách 1.500 doanh nghiệp**, nếu chưa được **kế toán trưởng xác nhận** thì không được đưa vào tờ khai 01/GTGT.
| SCOPE-39 | Phạm vi nhóm hiển thị tại chi tiết hóa đơn | **Tại chi tiết hóa đơn, chỉ hiển thị năm nhóm nội dung kiểm tra theo ảnh mẫu; không hiển thị các nhóm kiểm tra RISK khác ngoài năm nhóm này.** | Người dùng xác nhận tại phiên làm việc ngày 16/12/2026. | Đã chốt |
| SCOPE-40 | Lý do khi ẩn cảnh báo | **Không bắt buộc người dùng nhập lý do khi thực hiện ẩn cảnh báo.** | Người dùng xác nhận tại phiên làm việc ngày 16/12/2026. | Đã chốt |
| SCOPE-41 | Hành vi khi hiện lại cảnh báo | **Khi người dùng chọn “Hiện cảnh báo”, hệ thống chỉ bỏ trạng thái ẩn và hiển thị lại tình trạng cảnh báo hiện tại của hóa đơn; không thực hiện đánh giá/kiểm tra lại hóa đơn.** | Người dùng xác nhận tại phiên làm việc ngày 16/12/2026; thay thế nội dung chốt trước đó. | Đã chốt |
| SCOPE-42 | Quyền ẩn/hiện cảnh báo | **Tất cả người dùng có quyền truy cập chức năng đều được phép ẩn và hiện cảnh báo.** | Người dùng xác nhận tại phiên làm việc ngày 16/12/2026. | Đã chốt |
| SCOPE-43 | Ảnh hưởng của thao tác ẩn cảnh báo | **Khi người dùng ẩn cảnh báo, hệ thống chỉ ẩn phần cảnh báo trên giao diện; kết quả kiểm tra và tình trạng Cảnh báo/Hợp lệ của hóa đơn vẫn được giữ nguyên.** | Người dùng xác nhận tại phiên làm việc ngày 16/12/2026. | Đã chốt |
| SCOPE-44 | Kiểm tra tự động khi cảnh báo đang bị ẩn | **Nếu hóa đơn đang bị ẩn cảnh báo, lượt kiểm tra tự động tiếp theo vẫn cập nhật kết quả kiểm tra theo dữ liệu mới và các vi phạm phát hiện được; trạng thái ẩn trên giao diện tiếp tục được giữ nguyên cho đến khi người dùng chủ động chọn “Hiện cảnh báo”.** | Người dùng xác nhận tại phiên làm việc ngày 16/12/2026. | Đã chốt |
| SCOPE-45 | Phạm vi thao tác ẩn cảnh báo | **Người dùng được phép ẩn cảnh báo cho một hóa đơn trên màn hình chi tiết hoặc ẩn nhiều hóa đơn được chọn từ màn hình danh sách.** | Người dùng xác nhận tại phiên làm việc ngày 16/12/2026. | Đã chốt |
| SCOPE-46 | Xác nhận trước khi ẩn nhiều cảnh báo | **Khi người dùng thực hiện ẩn cảnh báo cho nhiều hóa đơn được chọn từ màn hình danh sách, hệ thống giữ hộp thoại xác nhận trước khi thực hiện thao tác.** | Người dùng xác nhận tại phiên làm việc ngày 16/12/2026. | Đã chốt |
| SCOPE-47 | Điều kiện trạng thái khi ẩn nhiều cảnh báo | **Khi người dùng chọn nhiều hóa đơn để ẩn cảnh báo, hệ thống chỉ thực hiện ẩn đối với các hóa đơn đang có trạng thái Cảnh báo; các hóa đơn đang ở trạng thái Hợp lệ được bỏ qua.** | Người dùng xác nhận tại phiên làm việc ngày 16/12/2026. | Đã chốt |
| SCOPE-48 | Thông báo sau khi ẩn nhiều cảnh báo | **Sau khi thực hiện thao tác ẩn cảnh báo cho nhiều hóa đơn, hệ thống chỉ thông báo số lượng hóa đơn ẩn thành công; không cần thông báo số lượng hóa đơn bị bỏ qua.** | Người dùng xác nhận tại phiên làm việc ngày 16/12/2026. | Đã chốt |- Sau khi kế toán trưởng xác nhận, hóa đơn được phép đưa vào tờ khai 01/GTGT.
| SCOPE-49 | Phạm vi thao tác hiện cảnh báo | **Người dùng chỉ được hiện cảnh báo cho từng hóa đơn tại màn hình xem chi tiết hóa đơn; không hỗ trợ hiện cảnh báo hàng loạt từ màn hình danh sách.** | Người dùng xác nhận tại phiên làm việc ngày 16/12/2026. | Đã chốt |
| SCOPE-50 | Lưu lịch sử thao tác ẩn/hiện cảnh báo | **Không lưu lịch sử thao tác ẩn hoặc hiện cảnh báo (không ghi nhận người thực hiện và thời điểm thao tác để tra cứu lịch sử).** | Người dùng xác nhận tại phiên làm việc ngày 16/12/2026. | Đã chốt |
| SCOPE-51 | Dấu hiệu nhận biết hóa đơn đã ẩn cảnh báo trên danh sách | **Tại màn hình danh sách hóa đơn, khi cảnh báo đã được ẩn thì không hiển thị dấu hiệu riêng (ví dụ nhãn “Đã ẩn cảnh báo”); chỉ ẩn nội dung cảnh báo trên giao diện, đồng thời giữ nguyên kết quả kiểm tra và trạng thái Cảnh báo/Hợp lệ của hóa đơn.** | Người dùng xác nhận tại phiên làm việc ngày 16/12/2026. | Đã chốt |
| SCOPE-52 | Dấu hiệu và nút thao tác khi cảnh báo đã ẩn tại chi tiết hóa đơn | **Tại màn hình chi tiết hóa đơn, không hiển thị nhãn hoặc biểu tượng riêng báo trạng thái đã ẩn cảnh báo. Nút thao tác đổi từ “Ẩn cảnh báo” thành “Hiện cảnh báo” để người dùng có thể hiển thị lại cảnh báo.** | Người dùng xác nhận tại phiên làm việc ngày 16/12/2026. | Đã chốt |
| SCOPE-53 | Nút hiện cảnh báo khi kết quả kiểm tra tự động chuyển sang Hợp lệ | **Nếu hóa đơn đang bị ẩn cảnh báo và lượt kiểm tra tự động tiếp theo cập nhật kết quả thành Hợp lệ, nút “Hiện cảnh báo” vẫn được giữ nguyên tại màn hình chi tiết cho đến khi người dùng chủ động chọn nút này.** | Người dùng xác nhận tại phiên làm việc ngày 16/12/2026. | Đã chốt |
| SCOPE-54 | Xử lý khi hiện cảnh báo đối với hóa đơn đã Hợp lệ | **Khi người dùng chọn “Hiện cảnh báo” trong lúc kết quả kiểm tra hiện tại của hóa đơn là Hợp lệ, hệ thống chỉ bỏ cờ/trạng thái ẩn cảnh báo được lưu trong CSDL và hiển thị kết quả hiện tại là Hợp lệ (màu xanh); không chạy kiểm tra lại và không thay đổi kết quả kiểm tra. Thay đổi chính của thao tác là cập nhật cờ ẩn cảnh báo trong CSDL.** | Người dùng xác nhận tại phiên làm việc ngày 16/12/2026. | Đã chốt |
| SCOPE-55 | Đơn vị cung cấp danh sách 1.500 doanh nghiệp | **Danh sách 1.500 doanh nghiệp do Tổng cục Thuế (TCT) cung cấp.** | Người dùng xác nhận tại phiên làm việc ngày 16/12/2026. | Đã chốt |
| SCOPE-56 | Dữ liệu hiệu lực cảnh báo của MST trong danh sách doanh nghiệp rủi ro | **Mỗi MST trong danh sách doanh nghiệp rủi ro có thông tin ngày hiệu lực và trạng thái kích hoạt cảnh báo được lưu trong CSDL. Hệ thống lưu lịch sử từng khoảng hiệu lực của từng MST.** | Người dùng xác nhận trong phiên làm việc ngày 18/12/2026. | Đã chốt |
| SCOPE-57 | Phạm vi ngày của khoảng hiệu lực | **Ngày bắt đầu và ngày kết thúc của mỗi khoảng hiệu lực đều được tính bao gồm. Việc xác định hóa đơn thuộc khoảng hiệu lực chỉ căn cứ vào ngày lập hóa đơn, không xét giờ/phút.** | Người dùng xác nhận trong phiên làm việc ngày 18/12/2026. | Đã chốt |
| SCOPE-58 | Khoảng hiệu lực chưa có ngày kết thúc | **Nếu MST đang được kích hoạt cảnh báo và khoảng hiệu lực chưa có ngày kết thúc thì hiệu lực tiếp tục kéo dài cho đến khi có cập nhật ngừng kích hoạt.** | Người dùng xác nhận trong phiên làm việc ngày 18/12/2026. | Đã chốt |
| SCOPE-59 | Ngày ngừng kích hoạt cảnh báo | **Ngày ngừng kích hoạt được tính là ngày kết thúc khoảng hiệu lực và vẫn thuộc khoảng hiệu lực đó.** | Người dùng xác nhận trong phiên làm việc ngày 18/12/2026. | Đã chốt |
| SCOPE-60 | Lưu các lần thay đổi trạng thái kích hoạt | **Mỗi lần thay đổi kích hoạt/ngừng kích hoạt được ghi nhận thành một khoảng hiệu lực riêng; không gộp các khoảng hiệu lực, kể cả khi các lần thay đổi xảy ra trong cùng một ngày.** | Người dùng xác nhận trong phiên làm việc ngày 18/12/2026. | Đã chốt |
| SCOPE-61 | Điều kiện xác định hóa đơn thuộc khoảng hiệu lực | **Chỉ kiểm tra tiêu chí doanh nghiệp rủi ro đối với hóa đơn có MST tương ứng và ngày lập hóa đơn nằm trong khoảng hiệu lực cảnh báo của MST. Hóa đơn có ngày lập nằm ngoài các khoảng hiệu lực không thuộc phạm vi kiểm tra theo khoảng hiệu lực đó.** | Người dùng xác nhận trong phiên làm việc ngày 18/12/2026. | Đã chốt |
| SCOPE-62 | MST không có trong danh sách doanh nghiệp rủi ro | **Khi dữ liệu danh sách đã có trong CSDL và được truy vấn thành công nhưng không có MST của hóa đơn, xác định MST đó không thuộc danh sách doanh nghiệp rủi ro; tiêu chí này không phát sinh vi phạm. Không đồng nhất trường hợp không có MST trong danh sách với trường hợp không có dữ liệu danh sách để kiểm tra.** | Người dùng xác nhận trong phiên làm việc ngày 18/12/2026. | Đã chốt |
| SCOPE-63 | Hóa đơn đã có kết quả tiêu chí trong khoảng hiệu lực trước đó | **Nếu hóa đơn đã có kết quả kiểm tra tiêu chí doanh nghiệp rủi ro và ngày lập hóa đơn đồng thời thuộc một khoảng hiệu lực mới, giữ nguyên kết quả đã có; không kiểm tra trùng tiêu chí này cho hóa đơn đó.** | Người dùng xác nhận trong phiên làm việc ngày 18/12/2026. | Đã chốt |
| SCOPE-64 | Hóa đơn chưa có kết quả tiêu chí trong khoảng hiệu lực | **Nếu hóa đơn nằm trong khoảng hiệu lực cảnh báo nhưng chưa có kết quả kiểm tra tiêu chí doanh nghiệp rủi ro thì thực hiện kiểm tra tiêu chí này.** | Người dùng xác nhận trong phiên làm việc ngày 18/12/2026. | Đã chốt |
| SCOPE-65 | Khi MST ngừng kích hoạt hoặc bị xóa khỏi danh sách | **Khi MST chuyển sang trạng thái không kích hoạt hoặc bị xóa khỏi danh sách doanh nghiệp rủi ro, kết quả kiểm tra tiêu chí doanh nghiệp rủi ro đã có của các hóa đơn được giữ nguyên; không tự động kiểm tra lại, xóa hoặc đổi kết quả đó.** | Người dùng xác nhận trong phiên làm việc ngày 18/12/2026. | Đã chốt |
| SCOPE-66 | Điều chỉnh ngày bắt đầu khoảng hiệu lực | **Khi ngày bắt đầu hiệu lực được dời muộn hơn, chỉ kiểm tra các hóa đơn có ngày lập từ ngày hiệu lực mới trở đi thuộc khoảng hiệu lực; kết quả của các hóa đơn có ngày lập trước ngày hiệu lực mới được giữ nguyên. Khi ngày bắt đầu được lùi sớm hơn, kiểm tra bổ sung các hóa đơn có ngày lập từ ngày hiệu lực mới đến trước ngày hiệu lực cũ, nếu chưa có kết quả tiêu chí tương ứng.** | Người dùng xác nhận trong phiên làm việc ngày 18/12/2026. | Đã chốt |
| SCOPE-67 | Lưu lịch sử kiểm tra tiêu chí doanh nghiệp rủi ro | **Không lưu lịch sử các lần kiểm tra tiêu chí doanh nghiệp rủi ro. Khi có kết quả mới, cập nhật trực tiếp kết quả hiện tại của tiêu chí tương ứng.** | Người dùng xác nhận trong phiên làm việc ngày 18/12/2026; thay thế quyết định lưu lịch sử từng lần kiểm tra đã trao đổi trước đó. | Đã chốt |
| SCOPE-68 | Phạm vi kiểm tra lại khi dữ liệu danh sách thay đổi | **Khi dữ liệu liên quan đến tiêu chí doanh nghiệp rủi ro thay đổi, chỉ cập nhật/kiểm tra lại tiêu chí doanh nghiệp rủi ro cho các hóa đơn thuộc phạm vi bị ảnh hưởng; không chạy lại toàn bộ sáu nhóm tiêu chí. Trạng thái ẩn cảnh báo tiếp tục được giữ nguyên theo SCOPE-44.** | Người dùng xác nhận trong phiên làm việc ngày 18/12/2026. | Đã chốt |
| SCOPE-69 | Cập nhật kết quả tổng thể sau khi một tiêu chí thay đổi | **Sau khi cập nhật kết quả của một tiêu chí, hệ thống tính lại kết quả tổng thể của hóa đơn dựa trên kết quả hiện tại của cả sáu nhóm tiêu chí. Việc tính lại kết quả tổng thể không đồng nghĩa với chạy lại các tiêu chí còn lại.** | Người dùng xác nhận trong phiên làm việc ngày 18/12/2026. | Đã chốt |
| SCOPE-70 | Trách nhiệm cung cấp, cập nhật và tiếp nhận danh sách doanh nghiệp rủi ro | **Tổng cục Thuế (TCT) chịu trách nhiệm cung cấp và cập nhật danh sách 1.500 doanh nghiệp rủi ro; hệ thống mSMI tiếp nhận, lưu trữ danh sách trong CSDL và sử dụng dữ liệu đó để phục vụ kiểm tra.** | Người dùng xác nhận trong phiên làm việc ngày 18/12/2026. | Đã chốt |
| SCOPE-71 | Phạm vi trách nhiệm của module RISK đối với danh sách 1.500 doanh nghiệp | **Việc tiếp nhận và lưu trữ danh sách 1.500 doanh nghiệp không thuộc phạm vi trách nhiệm của module RISK. Module cụ thể chịu trách nhiệm tiếp nhận và lưu trữ danh sách chưa được xác định trong quyết định này.** | Người dùng xác nhận trong phiên làm việc ngày 18/12/2026. | Đã chốt |
| SCOPE-72 | Cách RISK sử dụng danh sách 1.500 doanh nghiệp | **Module RISK chỉ đọc và sử dụng danh sách 1.500 doanh nghiệp từ module quản lý dữ liệu chung để thực hiện kiểm tra tiêu chí doanh nghiệp rủi ro; RISK không tiếp nhận hoặc lưu trữ danh sách này.** | Người dùng xác nhận trong phiên làm việc ngày 18/12/2026. | Đã chốt |
| SCOPE-73 | Trách nhiệm tra cứu tình trạng người nộp thuế | **Module RISK tự thực hiện tra cứu MST người bán trên Cơ sở dữ liệu quốc gia về người nộp thuế để kiểm tra tình trạng người nộp thuế; không thông qua dịch vụ tra cứu do module dùng chung thực hiện.** | Người dùng xác nhận trong phiên làm việc ngày 18/12/2026. | Đã chốt |
| SCOPE-74 | Thời điểm tra cứu và nguyên tắc retry MST người bán trên CSDL quốc gia về người nộp thuế | **RISK thực hiện tra cứu MST người bán lần đầu ngay sau khi hóa đơn đồng bộ thành công. Khi tra cứu thất bại, hệ thống có cơ chế retry; số lần retry và khoảng thời gian giữa các lần retry chưa được chốt, không quy định cụ thể trong BRD. Khi tra cứu thành công, hệ thống tiếp tục tra cứu định kỳ sau mỗi 2 ngày. Lịch định kỳ không được làm trì hoãn lượt tra cứu đầu tiên sau khi đồng bộ hóa đơn thành công.** | Người dùng xác nhận trong phiên làm việc ngày 18/12/2026: có cơ chế retry khi tra cứu thất bại nhưng chưa chốt số lần và khoảng thời gian retry; chu kỳ tra cứu định kỳ 2 ngày khi tra cứu thành công được giữ theo quyết định trước đó. | Đã chốt |
| SCOPE-75 | Cập nhật kết quả khi tình trạng người nộp thuế thay đổi | **Khi một lần tra cứu định kỳ thành công phát hiện tình trạng người nộp thuế của MST người bán đã thay đổi, RISK cập nhật kết quả của tiêu chí kiểm tra tình trạng người nộp thuế tương ứng và tính lại kết quả tổng thể của hóa đơn dựa trên các kết quả tiêu chí hiện tại.** | Người dùng xác nhận trong phiên làm việc ngày 18/12/2026. | Đã chốt |
| SCOPE-76 | Cập nhật thời điểm tra cứu khi tình trạng người nộp thuế không thay đổi | **Nếu lần tra cứu định kỳ thành công nhưng tình trạng người nộp thuế không thay đổi, RISK không cần cập nhật riêng thời điểm tra cứu gần nhất để làm căn cứ tính chu kỳ 2 ngày tiếp theo.** | Người dùng xác nhận trong phiên làm việc ngày 18/12/2026. | Đã chốt |
| SCOPE-77 | Nguyên tắc cập nhật kết quả khi kết quả tiêu chí thay đổi | **Áp dụng cho cả sáu nhóm tiêu chí: khi kiểm tra phát hiện kết quả của một tiêu chí thay đổi, hệ thống cập nhật kết quả hiện tại của tiêu chí đó và đánh giá lại trạng thái tổng thể của hóa đơn dựa trên kết quả hiện tại của cả sáu nhóm tiêu chí. Không chạy lại các tiêu chí khác nếu kết quả/dữ liệu của các tiêu chí đó không thay đổi.** | Người dùng xác nhận trong phiên làm việc ngày 18/12/2026. | Đã chốt |
| SCOPE-78 | Cập nhật tiêu chí khi trạng thái tổng thể không thay đổi | **Khi kết quả của một tiêu chí thay đổi, hệ thống vẫn cập nhật kết quả hiện tại của tiêu chí đó và đánh giá lại trạng thái tổng thể của hóa đơn. Nếu kết quả đánh giá tổng thể không thay đổi (ví dụ vẫn là Cảnh báo), hệ thống giữ nguyên trạng thái tổng thể hiện tại tương ứng.** | Người dùng xác nhận trong phiên làm việc ngày 18/12/2026. | Đã chốt |
| SCOPE-79 | Thời điểm kiểm tra dữ liệu hóa đơn | **Các tiêu chí kiểm tra dựa trên dữ liệu hóa đơn chỉ được thực hiện khi hóa đơn mới được đồng bộ thành công vào hệ thống hoặc khi thông tin hóa đơn có thay đổi. Không thực hiện kiểm tra định kỳ 8 giờ/lần nếu hóa đơn và thông tin liên quan không thay đổi.** | Người dùng xác nhận trong phiên làm việc ngày 18/12/2026. | Đã chốt |
| SCOPE-80 | Retry đối với nhóm kiểm tra dữ liệu hóa đơn | **Không áp dụng quy định retry cố định sau 5 phút đối với nhóm kiểm tra dữ liệu hóa đơn.** | Người dùng xác nhận trong phiên làm việc ngày 18/12/2026. | Đã chốt |
| SCOPE-81 | Màu hiển thị nội dung chi tiết cảnh báo | **Trong phần chi tiết hóa đơn, tất cả nội dung cảnh báo và vi phạm đều hiển thị màu cam, không phân biệt nhóm tiêu chí hoặc mức độ vi phạm.** | Người dùng xác nhận trong phiên làm việc ngày 18/12/2026. | Đã chốt |
| SCOPE-82 | Màu kết quả hóa đơn trên danh sách | **Trên danh sách hóa đơn, nếu kết quả tổng thể là Cảnh báo thì luôn hiển thị màu cam. Tại phần chi tiết hóa đơn, tất cả nội dung cảnh báo và vi phạm cũng hiển thị màu cam theo SCOPE-81.** | Người dùng xác nhận trong phiên làm việc ngày 18/12/2026. | Đã chốt |
| SCOPE-83 | Các thao tác khác trên kết quả kiểm tra hóa đơn | **Không bổ sung thao tác nào khác để người dùng thực hiện trực tiếp trên kết quả kiểm tra hóa đơn ngoài các thao tác đã thống nhất.** | Người dùng xác nhận trong phiên làm việc ngày 18/12/2026. | Đã chốt |
| SCOPE-84 | Ranh giới trách nhiệm giữa RISK, INVOIC và module Báo cáo/Tờ khai | **RISK chịu trách nhiệm thực hiện kiểm tra rủi ro, lưu kết quả kiểm tra và danh sách vi phạm. INVOIC chịu trách nhiệm hiển thị kết quả kiểm tra trên danh sách và chi tiết hóa đơn. Module Báo cáo/Tờ khai sử dụng kết quả RISK trong nghiệp vụ kê khai.** | Người dùng xác nhận trong phiên làm việc ngày 18/12/2026. | Đã chốt |
| SCOPE-85 | Cách các module sử dụng kết quả kiểm tra RISK | **RISK lưu kết quả kiểm tra và danh sách vi phạm vào CSDL; các module khác đọc dữ liệu đã lưu trong CSDL để hiển thị hoặc sử dụng cho nghiệp vụ của module mình.** | Người dùng xác nhận trong phiên làm việc ngày 18/12/2026. | Đã chốt |
| SCOPE-86 | Quy tắc kiểm tra và xử lý trạng thái nghiệp vụ hóa đơn (`tthai`) | **Chỉ kiểm tra tiêu chí trạng thái hóa đơn khi trạng thái của hóa đơn thay đổi; không kiểm tra ở lần lưu/đồng bộ đầu tiên. Nếu trạng thái thay đổi thành “Đã bị hủy”, hệ thống ghi nội dung cảnh báo và ghi nhận 01 vi phạm để tham gia đánh giá kết quả kiểm tra. Nếu trạng thái thay đổi thành “Đã bị thay thế” hoặc “Đã bị điều chỉnh”, hệ thống chỉ ghi nội dung tương ứng vào ô cảnh báo, không ghi nhận vi phạm và không đánh giá lại kết quả kiểm tra. Hóa đơn đã bị hủy không chuyển sang trạng thái khác.** | Người dùng xác nhận trong phiên làm việc ngày 18/12/2026. | Đã chốt |
| SCOPE-92 | Bảng mã và quy tắc xử lý trạng thái hóa đơn (`tthai`) | **Sử dụng sáu mã trạng thái theo BRD mục 8.1: (1) Hóa đơn mới; (2) Hóa đơn thay thế; (3) Hóa đơn điều chỉnh; (4) Hóa đơn đã bị thay thế; (5) Hóa đơn đã bị điều chỉnh; (6) Hóa đơn đã bị hủy. Áp dụng quy tắc xử lý theo SCOPE-86: không kiểm tra ở lần lưu/đồng bộ đầu tiên; chỉ xử lý khi trạng thái thay đổi. Mã 1, 2, 3 không phát sinh vi phạm theo tiêu chí trạng thái. Khi chuyển sang mã 4 hoặc 5, chỉ ghi nội dung tương ứng vào ô cảnh báo, không ghi nhận vi phạm và không đánh giá lại kết quả kiểm tra. Khi chuyển sang mã 6, ghi cảnh báo và ghi nhận 01 vi phạm để tham gia đánh giá kết quả kiểm tra. Hóa đơn đã bị hủy không chuyển sang trạng thái khác.** | Người dùng xác nhận nội dung SCOPE-92 trong phiên làm việc ngày 18/12/2026; danh mục mã/nhãn theo BRD mục 8.1, quy tắc xử lý theo SCOPE-86. | Đã chốt |
| SCOPE-97 | Nguồn đối chiếu tên người mua | **Tên người mua trên hóa đơn được đối chiếu với tên đăng ký của tài khoản doanh nghiệp (`account.company_name`), không đối chiếu với tên doanh nghiệp tra cứu theo MST người mua. Tên người bán trên hóa đơn tiếp tục đối chiếu với tên doanh nghiệp theo MST người bán.** | Người dùng xác nhận trong phiên làm việc ngày 18/12/2026. | Đã chốt |
| SCOPE-98 | Nguồn đối chiếu địa chỉ người bán/người mua | **Địa chỉ người bán trên hóa đơn được đối chiếu với địa chỉ doanh nghiệp tra cứu theo MST người bán. Địa chỉ người mua trên hóa đơn được đối chiếu với địa chỉ đăng ký của tài khoản doanh nghiệp đã lưu trong CSDL. Chưa xác định tên trường CSDL cụ thể của địa chỉ người mua và không yêu cầu chốt tên trường ở bước nghiệp vụ này.** | Người dùng xác nhận trong phiên làm việc ngày 18/12/2026. | Đã chốt |
| SCOPE-100 | Ma trận dữ liệu thiếu và tiêu chí bỏ qua đối với hóa đơn MTT | **Khi hóa đơn MTT thiếu chữ ký số, bỏ qua kiểm tra tính toàn vẹn dựa trên chữ ký số, hiệu lực chứng thư số và đối chiếu thông tin chủ thể ký; vẫn kiểm tra cấu trúc/cú pháp XML và các tiêu chí độc lập có đủ dữ liệu. Khi thiếu ngày ký, bỏ qua đối chiếu ngày lập – ngày ký và kiểm tra hiệu lực chứng thư tại thời điểm ký; vẫn thực hiện các tiêu chí không phụ thuộc ngày ký. Khi thiếu thông tin người mua, bỏ qua đối chiếu tên/địa chỉ người mua; vẫn đối chiếu thông tin người bán và các tiêu chí khác đủ dữ liệu. Áp dụng ngoại lệ MTT tại BR-003: nếu các bước còn thực hiện được không phát hiện vi phạm thì hóa đơn được kết luận Hợp lệ.** | Người dùng đồng ý trong phiên làm việc ngày 18/12/2026. | Đã chốt |
| SCOPE-101 | Nguyên tắc retry khi kiểm tra/tra cứu thất bại | **Hệ thống có cơ chế retry khi hoạt động kiểm tra hoặc tra cứu thất bại. Số lần retry và khoảng thời gian giữa các lần retry chưa được chốt; không đưa các thông số này vào BRD. Đối với tra cứu MST người bán, giữ nguyên thời điểm tra cứu lần đầu ngay sau khi hóa đơn đồng bộ thành công và chu kỳ tra cứu định kỳ 2 ngày sau khi tra cứu thành công theo SCOPE-74; không quy định số lần/khoảng thời gian retry sau khi tra cứu thất bại.** | Người dùng xác nhận trong phiên làm việc ngày 18/12/2026. | Đã chốt |
| SCOPE-102 | Xử lý khi một phần tiêu chí kiểm tra thành công, một phần thất bại | **Khi một số tiêu chí kiểm tra thành công nhưng tiêu chí khác thất bại do không lấy được dữ liệu, hệ thống vẫn thực hiện các tiêu chí còn đủ dữ liệu. Kết quả tổng thể áp dụng nguyên tắc thiếu dữ liệu theo SCOPE-33; riêng các trường hợp thiếu dữ liệu của hóa đơn MTT áp dụng ngoại lệ theo SCOPE-95 và SCOPE-100. Khi cơ chế retry lấy được dữ liệu và kết quả của tiêu chí thay đổi, hệ thống cập nhật kết quả tiêu chí đó và đánh giá lại kết quả tổng thể dựa trên kết quả hiện tại của cả sáu nhóm tiêu chí theo SCOPE-77 và SCOPE-78. Không quy định số lần hoặc khoảng thời gian retry cụ thể trong BRD theo SCOPE-101.** | Người dùng xác nhận trong phiên làm việc ngày 18/12/2026. | Đã chốt |
| SCOPE-99 | Quy tắc đối chiếu ngày lập và ngày ký hóa đơn | **Chỉ có hai trường hợp: (1) Ngày ký trùng ngày lập: hợp lệ, không phát sinh cảnh báo. (2) Ngày ký khác ngày lập: phát sinh cảnh báo với nội dung “Ngày ký hóa đơn không trùng ngày lập”. Không sử dụng điều kiện riêng “ngày lập lớn hơn ngày ký”.** | Người dùng xác nhận trong phiên làm việc ngày 18/12/2026. | Đã chốt |
| SCOPE-96 | Điều kiện vi phạm XML, hiệu lực chứng thư số và ngưỡng đối chiếu thông tin chủ thể | **(1) XML có cây thẻ thiếu hoặc sai định dạng cú pháp là một vi phạm độc lập. (2) Chứng thư số vi phạm khi thời điểm ký `signingTime` nằm ngoài khoảng hiệu lực từ `validFrom` đến `validTo`; nếu nằm trong khoảng thì không vi phạm. (3) Thông tin chủ thể ký số là thông tin của người bán/người mua; các trường cần đối chiếu gồm tên và địa chỉ. (4) Ngưỡng tương đồng: từ 95% trở lên (bao gồm 95%) là hợp lệ, không vi phạm; từ 70% đến dưới 95% (bao gồm 70%) là vi phạm mức Cam; dưới 70% là vi phạm mức Đỏ. | Người dùng xác nhận trong phiên làm việc ngày 18/12/2026. | Đã chốt; riêng nguồn đối chiếu người mua tiếp tục làm rõ |
| SCOPE-95 | Quan hệ giữa nguyên tắc thiếu dữ liệu và ngoại lệ áp dụng cho hóa đơn MTT | **SCOPE-33 là nguyên tắc chung: nếu không đủ dữ liệu để kiểm tra một hoặc nhiều tiêu chí thì kết luận Cảnh báo và vẫn tiếp tục kiểm tra các tiêu chí còn đủ dữ liệu. Riêng hóa đơn MTT áp dụng ngoại lệ tại BR-003: nếu thiếu chữ ký số, ngày ký hoặc thông tin người mua thì bỏ qua bước kiểm tra tương ứng; nếu các bước còn lại có thể thực hiện và không phát hiện vi phạm thì hóa đơn được coi là Hợp lệ. Ngoại lệ này chỉ áp dụng cho các trường hợp thiếu thông tin nêu tại BR-003; các tiêu chí khác vẫn được kiểm tra khi đủ dữ liệu.** | Người dùng xác nhận cách hiểu trong phiên làm việc ngày 18/12/2026. | Đã chốt |
| SCOPE-94 | Cách hiểu thống nhất mã `tthai` tại BRD mục 8.3 khi có chênh lệch với mục 8.1 | **Lấy sáu mã và nhãn trạng thái tại BRD mục 8.1 (mã 1–6) làm căn cứ. Các tham chiếu 04, 05, 06 tại mục 8.3 được hiểu lần lượt là mã 4, 5, 6 trong mục 8.1. Khi cập nhật BRD, chỉnh các tham chiếu tại mục 8.3 để thống nhất cách ghi mã với mục 8.1; không thay đổi nội dung nghiệp vụ đã chốt tại SCOPE-86 và SCOPE-92.** | Người dùng xác nhận trong phiên làm việc ngày 18/12/2026. | Đã chốt |
| SCOPE-93 | Bảng mã tình trạng người nộp thuế và phân loại bất thường | **Sử dụng nguyên bảng mã tại BRD-RISK mục 8.2, không tự ý thêm, bớt hoặc thay đổi nhãn, phân loại bất thường và màu. Các mã theo BRD: 00 – NNT đang hoạt động (đã được cấp GCN ĐKT), không bất thường, Xanh lá; 01 – NNT ngừng hoạt động và đã đóng MST, bất thường, Đỏ; 02 – NNT đã chuyển cơ quan thuế quản lý, bất thường, Vàng; 03 – NNT ngừng hoạt động nhưng chưa hoàn thành thủ tục đóng MST, bất thường, Đỏ; 04 – NNT đang hoạt động (được cấp thông báo MST), không bất thường, Xanh lá; 05 – NNT tạm nghỉ kinh doanh có thời hạn, bất thường, Cam; 06 – NNT không hoạt động tại địa chỉ đã đăng ký, bất thường, Cam; 07 – NNT chờ làm thủ tục phá sản, bất thường, Đỏ; 09 – NNT chờ xác minh tình trạng hoạt động tại địa chỉ đã đăng ký, bất thường, Vàng. Bảng BRD không liệt kê mã 08; không tự suy diễn hoặc bổ sung mã này.** | Người dùng xác nhận trong phiên làm việc ngày 18/12/2026: lấy theo BRD hiện tại, giữ nguyên bảng mã và cách phân loại tại mục 8.2. | Đã chốt |
- Hóa đơn thuộc **danh sách 1.500 doanh nghiệp vẫn được phép gán vào kỳ kê khai**; việc gán kỳ không đồng nghĩa với được đưa hóa đơn vào tờ khai 01/GTGT.
- Khi người dùng chọn thông tin lập tờ khai, hệ thống lấy các hóa đơn và tính toán; nếu còn hóa đơn thuộc danh sách 1.500 doanh nghiệp chưa được kế toán trưởng xác nhận thì thông báo và **hiển thị danh sách cụ thể các hóa đơn đó**.
- Danh sách hóa đơn chưa được xác nhận chỉ cần hiển thị thông tin nhận diện hóa đơn; không cần hiển thị trạng thái xác nhận riêng hoặc người đã xác nhận. Thông tin người xác nhận và thời điểm xác nhận vẫn được lưu theo SCOPE-05.
- Khi import Excel để tra cứu nhiều MST/CMND/CCCD, hệ thống tự động loại bỏ các mã trùng trước khi thực hiện tra cứu.
- Nếu file Excel không có cột chứa mã MST/CMND/CCCD hoặc hệ thống không đọc được dữ liệu trong file thì hiển thị thông báo lỗi và dừng lượt tra cứu.
- Hệ thống bỏ qua các dòng trống hoặc dòng không có mã MST/CMND/CCCD và tiếp tục tra cứu các dòng hợp lệ còn lại.
- Không bỏ qua mã số thuế không hợp lệ; ghi “Mã số thuế không hợp lệ” vào cột “Tình trạng” và hiển thị màu vàng.
- Không bỏ qua mã CMND/CCCD không hợp lệ; ghi “Số CMND/CCCD không hợp lệ” vào cột “Tình trạng” và hiển thị màu vàng.
- Khi xuất Excel kết quả tra cứu, giữ lại các dòng có mã số thuế hoặc CMND/CCCD không hợp lệ và giữ nguyên trạng thái tương ứng trong cột “Tình trạng”.
- Khi xuất Excel, xuất đầy đủ các trường thông tin và tất cả các dòng có trong danh sách kết quả tra cứu trên màn hình; không lọc bỏ dòng theo tình trạng tra cứu.
- File Excel kết quả được xuất theo đúng thứ tự của danh sách kết quả tra cứu trên màn hình.
- Với tất cả mã không có kết quả tra cứu trong lượt tra cứu Excel, bất kể nguyên nhân không có kết quả, ghi “Chưa có thông tin” vào cột “Tình trạng”, hiển thị màu vàng và giữ dòng trong danh sách kết quả; mã không hợp lệ vẫn áp dụng trạng thái riêng theo SCOPE-21 và SCOPE-22.
- “Sáu loại vi phạm” được hiểu là **sáu nhóm tiêu chí kiểm tra độc lập**; giữ nguyên danh sách sáu nhóm như BRD hiện tại theo SCOPE-25 và SCOPE-26.
- Cả sáu nhóm tiêu chí đều áp dụng cho **hóa đơn điện tử thông thường và hóa đơn MTT** theo SCOPE-27.\n- Kết quả kiểm tra hóa đơn gồm **Cảnh báo (màu cam)** và **Hợp lệ (màu xanh)**; “Thiếu file XML” và “Thiếu thông tin kiểm chứng” thuộc kết quả Cảnh báo theo SCOPE-28.
- Chỉ cần phát hiện **ít nhất một vi phạm** trong hóa đơn thì kết luận hóa đơn là **Cảnh báo (màu cam)** theo SCOPE-29.
- Khi hóa đơn không có vi phạm ở cả sáu nhóm tiêu chí kiểm tra, kết luận là **Hợp lệ (màu xanh)** theo SCOPE-32.
- Nếu không đủ dữ liệu để kiểm tra một hoặc nhiều tiêu chí, kết luận hóa đơn là **Cảnh báo (màu cam)**; hệ thống vẫn tiếp tục kiểm tra các tiêu chí còn lại có đủ dữ liệu theo SCOPE-33.
- Khi hóa đơn vừa có vi phạm, vừa có tiêu chí không đủ dữ liệu kiểm tra, màn hình hiển thị **tất cả vi phạm đã phát hiện** và **thông tin về các tiêu chí không đủ dữ liệu** theo SCOPE-34.
- Với mỗi tiêu chí không đủ dữ liệu kiểm tra, hệ thống hiển thị **lý do cụ thể tương ứng**, không chỉ hiển thị thông báo chung theo SCOPE-35.
- Lý do cụ thể của tiêu chí không đủ dữ liệu được hiển thị **chung với danh sách vi phạm đã phát hiện** và dùng **màu cam** theo SCOPE-36.
- Danh sách vi phạm và lý do thiếu dữ liệu giữ theo thông tin/thứ tự đọc được từ CSDL; hệ thống **không tự sắp xếp lại** theo sáu nhóm tiêu chí hoặc thứ tự ưu tiên khác theo SCOPE-37.
- Tại màn hình chi tiết hóa đơn, hiển thị đầy đủ kết quả hợp lệ và không hợp lệ theo các nhóm và đúng thứ tự ảnh mẫu: **Ngày ký hóa đơn → Thông tin chữ ký số → Tình trạng file hóa đơn → Tình trạng cấp mã của Cơ quan thuế → Kiểm tra tên đơn vị mua**; mỗi nội dung có trạng thái và thông tin chi tiết tương ứng theo SCOPE-38.
- Phạm vi hiển thị tại chi tiết hóa đơn chỉ gồm **năm nhóm trên ảnh mẫu**; không hiển thị các nhóm kiểm tra RISK khác theo SCOPE-39.
- Khi hóa đơn có nhiều vi phạm, màn hình hiển thị **tất cả các vi phạm được phát hiện**, theo SCOPE-30; thứ tự hiển thị tuân theo **thứ tự sáu nhóm tiêu chí kiểm tra trong BRD hiện tại**, theo SCOPE-31.
- Khi tra cứu một mã MST hoặc CMND/CCCD mà không tìm thấy thông tin, màn hình hiển thị thông báo “Không tìm thấy dữ liệu”.
- Khi tra cứu một mã gặp lỗi kỹ thuật hoặc dịch vụ tra cứu không phản hồi, màn hình hiển thị thông báo riêng “Tra cứu thất bại, vui lòng thử lại”.
- Khi tra cứu nhiều mã bằng Excel, lỗi kỹ thuật ở một số mã không làm dừng toàn bộ lượt tra cứu; hệ thống tiếp tục tra cứu các mã còn lại.
- Kế toán viên vẫn được lập/kiểm tra tờ khai. Khi nhấn **Lưu**, hệ thống kiểm tra lại và chỉ cho lưu nếu không còn hóa đơn thuộc danh sách 1.500 doanh nghiệp chưa được xác nhận.
- Sau khi kế toán trưởng xác nhận các hóa đơn còn thiếu, kế toán viên phải tải lại trang và thực hiện lại thao tác lập tờ khai; lần lập trước chưa được lưu.

### 2.3. Nội dung chưa chốt

Không còn nội dung nghiệp vụ thuộc phạm vi Bước 2 đang chờ người dùng xác nhận. Quy trình tiếp nhận/lưu trữ danh sách 1.500 doanh nghiệp không thuộc phạm vi thống nhất nghiệp vụ của RISK. Trách nhiệm tra cứu MST người bán và lịch tra cứu trên Cơ sở dữ liệu quốc gia về người nộp thuế đã chốt tại SCOPE-73 và SCOPE-74.

### 2.4. Điều kiện hoàn thành Bước 2

- [x] Chốt chiều hóa đơn: chỉ mua vào.
- [x] Chốt loại hóa đơn: hóa đơn điện tử thông thường và hóa đơn MTT.
- [x] Chốt nguyên tắc hóa đơn thuộc danh sách 1.500 chưa được kế toán trưởng xác nhận không được đưa vào tờ khai 01/GTGT.
- [x] Chốt lưu người xác nhận và thời điểm kế toán trưởng xác nhận.
- [x] Chốt hóa đơn thuộc danh sách 1.500 vẫn được phép gán vào kỳ kê khai; chỉ chặn đưa vào tờ khai 01/GTGT khi chưa được kế toán trưởng xác nhận.
- [x] Chốt luồng lập/lưu tờ khai: hệ thống lấy hóa đơn và tính toán khi chọn thông tin lập; cảnh báo nếu còn hóa đơn 1.500 chưa xác nhận; kiểm tra lại tại thời điểm nhấn Lưu và chỉ cho lưu khi không còn hóa đơn chưa xác nhận. Sau khi xác nhận, kế toán viên tải lại trang và lập lại tờ khai.
- [x] Chốt phạm vi chức năng tra cứu và ẩn/hiện cảnh báo theo các quyết định đã ghi tại SCOPE-09, SCOPE-10 và SCOPE-40 đến SCOPE-54.
- [x] Chốt ranh giới trách nhiệm nghiệp vụ: RISK kiểm tra và lưu kết quả; INVOIC hiển thị kết quả trên danh sách/chi tiết hóa đơn; module Báo cáo/Tờ khai sử dụng kết quả trong nghiệp vụ kê khai theo SCOPE-84.
- [x] Chốt cách chia sẻ kết quả: RISK lưu kết quả kiểm tra và danh sách vi phạm vào CSDL; các module khác đọc dữ liệu đã lưu để sử dụng theo nghiệp vụ của mình theo SCOPE-85.

**Kết luận:** Bước 2 – Chốt phạm vi module RISK: **Hoàn thành** (18/12/2026).

**Nguyên tắc cập nhật:** Chỉ bổ sung một dòng vào mục 2.1 sau khi người dùng xác nhận rõ quyết định tương ứng. Không ghi phương án đề xuất hoặc câu hỏi chưa trả lời vào mục quyết định đã chốt.