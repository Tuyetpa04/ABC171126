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
| 1 | Rà soát nguồn và căn cứ | ☐ Chưa làm | | |
| 2 | Chốt phạm vi RISK | ☐ Chưa làm | | |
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
- [ ] Xác nhận bảng mã tình trạng người nộp thuế và các mã được xem là bất thường.
- [ ] Xác nhận cách áp dụng danh sách 1.500 doanh nghiệp: nguồn danh sách, khóa đối chiếu, thời điểm cập nhật và cách xử lý bản ghi trùng/không hợp lệ.

### Cách thực hiện
1. Lập **Danh mục tiêu chí RISK chuẩn** với tối thiểu các cột: Mã tiêu chí, Tên tiêu chí, Đối tượng áp dụng, Dữ liệu cần có, Nguồn dữ liệu, Điều kiện vi phạm, Điều kiện bỏ qua, Nội dung cảnh báo, Mức độ/màu, BR liên quan, Trạng thái xác nhận.
2. Tách tiêu chí độc lập khỏi nhóm tiêu chí để tránh cách hiểu “sáu loại” nhưng lại có nhiều điều kiện con.
3. Rà soát từng dòng với PO/đầu mối nghiệp vụ; không tự gán mức độ nếu chưa có quyết định.

### Các điểm cần xác nhận cụ thể
- [ ] “Sáu loại vi phạm” trong tài liệu nguồn là sáu nhóm hay sáu điều kiện kiểm tra độc lập?
- [ ] Quy tắc đối chiếu MST đối tác: mua vào dùng MST người bán, bán ra dùng MST người mua có áp dụng đồng nhất cho từng tiêu chí hay có ngoại lệ?
- [ ] Quy tắc tên người bán/người mua: nguồn so sánh và vai trò của từng bên có đúng như mô tả hiện tại ở BR-008/FS không?
- [ ] Danh sách 1.500 doanh nghiệp: ai cung cấp, định dạng, phiên bản, tần suất cập nhật và xử lý khi không tải được?
- [ ] Bảng mã `tthai`: xác nhận các mã 04, 05, 06 là trạng thái cảnh báo; các mã 01, 02, 03 ở bảng tình trạng NNT được xử lý đúng theo bảng đã duyệt.

### Đầu ra cần có
- Danh mục tiêu chí kiểm tra đã được xác nhận.
- Bảng áp dụng tiêu chí theo chiều hóa đơn và loại hóa đơn.
- Bảng mã `tthai`, tình trạng NNT và màu sắc được duyệt.

### Điều kiện hoàn thành
- [ ] Không còn tiêu chí nào thiếu điều kiện kích hoạt, dữ liệu đầu vào hoặc cách xử lý khi không áp dụng.

---

## Bước 4. Chốt kết quả kiểm tra và cách tổng hợp

### Công việc
- [ ] Chốt ý nghĩa và phạm vi sử dụng hai kết quả hóa đơn: **Cảnh báo** và **Hợp lệ**.
- [ ] Làm rõ “Thiếu file XML” và “Thiếu thông tin kiểm chứng” là kết quả độc lập, loại cảnh báo hay trạng thái kiểm tra chưa hoàn tất. Nội dung này cần thống nhất vì BR-002 nói hai giá trị Cảnh báo/Hợp lệ là toàn bộ kết quả, trong khi BR-003 và FS có mô tả các trường hợp thiếu dữ liệu.
- [ ] Chốt cách xử lý khi một hóa đơn có nhiều vi phạm cùng lúc.
- [ ] Chốt việc một vi phạm có đủ làm hóa đơn thành Cảnh báo hay có tiêu chí chỉ hiển thị thông tin mà không ảnh hưởng kết quả.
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
- [ ] Xác nhận thời điểm chạy kiểm tra lần đầu sau khi hóa đơn đồng bộ thành công.
- [ ] Xác nhận lịch kiểm tra MST: BR-010 hiện mô tả lỗi thử lại sau 5 phút, thành công kiểm tra lại sau 2 ngày.
- [ ] Xác nhận lịch kiểm tra dữ liệu hóa đơn: BR-010 hiện mô tả lỗi thử lại sau 5 phút, thành công kiểm tra lại sau 8 giờ.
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

### Công việc
- [ ] Xác nhận thao tác ẩn một hóa đơn và ẩn nhiều hóa đơn.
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
| RISK-OPEN-001 | Phân biệt Cảnh báo/Hợp lệ với “Thiếu file XML”, “Thiếu thông tin kiểm chứng” | BR-002, BR-003, FS-FR-002 | PO / Nghiệp vụ | | | ☐ Open |
| RISK-OPEN-002 | Nguồn và điều kiện đối chiếu tên người bán/người mua | BR-008, FS-FR-002 AC-05 | PO + Dev | | | ☐ Open |
| RISK-OPEN-003 | Thuật toán, ngưỡng và trường hợp biên của so khớp tên/địa chỉ | BR-008, phụ lục màu | PO + Dev | | | ☐ Open |
| RISK-OPEN-004 | Mức độ cảnh báo của ngày lập so với ngày ký | BR-009, phụ lục 8.3 | PO / Nghiệp vụ | | | ☐ Open |
| RISK-OPEN-005 | Ma trận trường thiếu và tiêu chí bỏ qua với hóa đơn MTT | BR-003, FS-FR-002 | PO + Dev | | | ☐ Open |
| RISK-OPEN-006 | Lịch kiểm tra, retry và trạng thái khi kiểm tra một phần | BR-010, FS-FR-002 | PO + Dev | | | ☐ Open |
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
