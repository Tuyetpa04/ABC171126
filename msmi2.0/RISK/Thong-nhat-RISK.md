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
| 2 | Chốt phạm vi RISK | ◐ Đã lập phạm vi đề xuất; chờ PO/đầu mối xác nhận 8 quyết định | BA | 16/12/2026 |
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
| Thiếu XML / thiếu dữ liệu | BR-002 quy định chỉ hai kết quả Cảnh báo/Hợp lệ; BR-003 mô tả “Thiếu file XML” và “Thiếu thông tin kiểm chứng” | FR-002 EX-02/03/04 coi thiếu XML là cảnh báo Cam; MTT có trường hợp bỏ qua; trường hợp thiếu khác trả “Thiếu thông tin kiểm chứng” | DOC-v2.0 RISK không thể hiện đầy đủ mô hình ngoại lệ giống BRD/FS hiện tại | FE as-is có quy trình crawl/tải XML và nhánh thiếu XML, nhưng đây là luồng lấy file, không phải kết luận RISK | Cần xác định đây là loại vi phạm, kết quả kiểm tra hay trạng thái chưa kiểm tra; tách lỗi tải file khỏi kết quả đánh giá rủi ro |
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
| SRC-06 | BRD/FS mô tả hai kết quả Cảnh báo/Hợp lệ nhưng thêm các trường hợp “Thiếu XML”, “Thiếu thông tin kiểm chứng” | BRD BR-002/003; FS FR-002 EX-02/04 | Mâu thuẫn mô hình trạng thái | Chuyển thành issue cần chốt ở Bước 4; chưa sửa bằng suy luận |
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

**Việc cần bổ sung để khép Bước 1:**
- [ ] Cung cấp HDSD mSMI 1.0 (đặc biệt mục 6.13, 6.14).
- [ ] Cung cấp tài liệu gốc “Tính năng phần mềm quản lý rủi ro hóa đơn mSMI.docx” nếu còn lưu.
- [ ] Cung cấp backend source hoặc trích xuất liên quan `service_risk`, job kiểm tra, model cảnh báo và API cập nhật `hide_status`.
- [ ] PO xác nhận các khác biệt SRC-01, SRC-02, SRC-05, SRC-06, SRC-11; Dev xác nhận SRC-03, SRC-07, SRC-13, SRC-14 và nguồn dữ liệu tương ứng.

#### 1.6. Kết luận Bước 1

- Đã hoàn tất việc đọc và lập đối chiếu trên các nguồn hiện có: BRD, FS, DOC-v2.0 RISK, tài liệu FE as-is và frontend source.
- Đã xác định các nhóm khác biệt trọng yếu: phạm vi mua/bán; khóa hay không khóa kê khai với danh sách 1.500; mã trạng thái NNT/`tthai`; mô hình kết quả và thiếu dữ liệu; nguồn đối chiếu tên; ẩn/hiện cảnh báo; lịch kiểm tra; traceability UC/FR/BR.
- **Chưa đánh dấu Bước 1 hoàn thành hoàn toàn** do thiếu HDSD mSMI 1.0, tài liệu nghiệp vụ gốc và backend source. Các kết luận về backend/job vẫn là “chưa xác minh”.
- Không có nội dung nào trong bảng đối chiếu này tự động trở thành quy tắc nghiệp vụ đã duyệt. Các điểm SRC cần được đưa vào Issue Log và xác nhận ở các bước tiếp theo.


## Bước 2. Kết quả rà soát và đề xuất phạm vi RISK

> **Trạng thái:** Đã lập phạm vi đề xuất dựa trên BRD/FS RISK, DOC-v2.0 và tài liệu/mã nguồn FE as-is. **Chưa thể coi là phạm vi đã chốt** vì còn các quyết định cần PO/đầu mối nghiệp vụ xác nhận, đặc biệt là chiều hóa đơn, MTT và quyền chặn nghiệp vụ của blacklist.

### 2.1. Căn cứ xác định phạm vi

| Nguồn | Nội dung có thể dùng để xác định phạm vi | Giới hạn / lưu ý |
|---|---|---|
| BRD-RISK v0.1 | Mô tả RISK kiểm tra hóa đơn mua vào/bán ra; hóa đơn thường và MTT; tra cứu MST/CCCD; ẩn/hiện cảnh báo; không chặn gán kê khai/lập tờ khai. | Đây là phạm vi trong bản BRD đang rà soát, chưa phải quyết định đã được PO xác nhận. |
| FS-RISK v0.1 | Có các luồng kiểm tra rủi ro, tra cứu một/nhiều MST hoặc CCCD, ẩn cảnh báo và hiện lại cảnh báo. | FS có điểm chưa nhất quán với BRD và cần xác nhận về trạng thái kết quả sau khi ẩn. |
| DOC-v2.0 RISK | Baseline DOC mô tả trọng tâm kiểm tra hóa đơn mua vào/người bán; blacklist 1.500 DN được mô tả có hành vi ngăn chặn khấu trừ/tự động phân bổ. | Khác đáng kể với BRD-RISK v0.1 về chiều hóa đơn và hành vi chặn; không tự ưu tiên DOC hoặc BRD nếu chưa có quyết định. |
| FE as-is | Có danh sách hóa đơn mua vào/bán ra; màn tra cứu MST/CMND-CCCD; thao tác ẩn cảnh báo trên danh sách/chi tiết. | Chỉ chứng minh bề mặt chức năng FE và request mà FE gửi; không chứng minh đầy đủ logic kiểm tra ở backend hoặc quy tắc nghiệp vụ đã duyệt. |

### 2.2. Bảng phạm vi đề xuất (để PO xác nhận)

| Nhóm | Phạm vi đề xuất | Phân loại | Căn cứ / vấn đề cần chốt |
|---|---|---|---|
| Kiểm tra rủi ro tự động trên hóa đơn mua vào | RISK nhận dữ liệu hóa đơn đã đồng bộ, thực hiện các phép kiểm tra theo danh mục tiêu chí và lưu kết quả/chi tiết vi phạm. | In Scope – đề xuất | Có trong BRD/FS và DOC-v2.0. |
| Kiểm tra rủi ro tự động trên hóa đơn bán ra | Có thể mở rộng tương tự mua vào, nhưng cần chốt từng tiêu chí có áp dụng hay không và MST đối tác nào được đối chiếu. | Open decision | BRD/FS v0.1 có; DOC-v2.0 hiện tập trung mua vào. Không được mặc định tất cả tiêu chí mua vào áp dụng nguyên trạng cho bán ra. |
| Hóa đơn điện tử thông thường | Kiểm tra theo các tiêu chí đủ dữ liệu. | In Scope – đề xuất | Có trong BRD/FS. |
| Hóa đơn khởi tạo từ máy tính tiền (MTT) | Chỉ thực hiện các tiêu chí có dữ liệu tương ứng; quy tắc bỏ qua trường thiếu cần được xác nhận theo từng tiêu chí. | Open decision | BRD/FS có mô tả ngoại lệ MTT; DOC-v2.0 cần đối chiếu/xác nhận phạm vi MTT. |
| Tình trạng pháp lý MST và thời gian hoạt động | Tra cứu/đối chiếu MST đối tác theo chiều hóa đơn và trả kết quả phục vụ đánh giá rủi ro. | In Scope – đề xuất | Có trong BRD/FS và DOC-v2.0; mã trạng thái và chiều áp dụng còn khác nhau giữa nguồn. |
| Danh sách 1.500 DN rủi ro cao | Đối chiếu MST với danh sách và tạo cảnh báo/chi tiết căn cứ. | In Scope – đề xuất; hành vi chặn là Open decision | Có trong các nguồn nhưng DOC-v2.0 yêu cầu ngăn chặn khấu trừ/tự động phân bổ, BRD/FS v0.1 nói không chặn gán kê khai/lập tờ khai. |
| Trạng thái nghiệp vụ hóa đơn (tthai) | Kiểm tra trạng thái bất thường của hóa đơn và lưu cảnh báo. | In Scope – đề xuất | Có trong BRD/FS; bảng mã khác nhau giữa DOC-v2.0 và BRD/FS. |
| XML, chữ ký số, thông tin chủ thể, ngày lập/ngày ký | Đánh giá các tiêu chí có dữ liệu đầu vào; trả tập vi phạm cho kết quả hóa đơn. | In Scope – đề xuất | Có trong BRD/FS; cần chốt chính xác phép kiểm tra và dữ liệu nguồn ở bước 3–5. |
| Tra cứu thủ công MST | Người dùng nhập một MST, xem kết quả tra cứu và xuất Excel. | In Scope theo BRD/FS hiện tại; cần xác nhận ownership | FS mô tả chức năng; FE có màn /hoa-don/kiem-tra-mst. Cần xác nhận đây là chức năng RISK hay tiện ích dùng chung của INVOIC. |
| Tra cứu thủ công CMND/CCCD | Người dùng tra cứu một/nhiều mã và xuất Excel. | In Scope theo BRD/FS hiện tại; cần xác nhận ownership và phạm vi dữ liệu | FS/FE có; DOC-v2.0 RISK không thể hiện rõ trong phần baseline đã rà soát. |
| Ẩn/hiện cảnh báo | Cho phép người dùng ẩn/hiện cảnh báo theo quyền; không thay đổi trạng thái pháp lý/tthai của hóa đơn. | In Scope – đề xuất | BRD/FS có; FE gửi hide_status. Cách thể hiện kết quả sau khi ẩn đang mâu thuẫn giữa nguồn. |
| Quản lý hóa đơn, đồng bộ hóa đơn, tải/xem/in XML/PDF | RISK sử dụng dữ liệu do luồng hóa đơn cung cấp, không sở hữu các chức năng quản lý và đồng bộ hóa đơn. | Out of Scope; Dependency với INVOIC | Tài liệu FE as-is cho thấy các luồng này thuộc khu vực hóa đơn; BRD/FS RISK lấy hóa đơn đã đồng bộ làm tiền điều kiện. |
| Gán/hủy kê khai, lập và nộp tờ khai | Không thuộc chức năng xử lý lõi của RISK; RISK chỉ cung cấp thông tin rủi ro để module nghiệp vụ tiêu thụ. | Out of Scope; Dependency với module kê khai/báo cáo | BRD-RISK v0.1 nêu không chặn thao tác. DOC-v2.0 lại có yêu cầu chặn liên quan blacklist; cần PO quyết định trước khi ghi là nguyên tắc. |
| Báo cáo/tờ khai hiển thị kết quả RISK | Module báo cáo/tờ khai tiêu thụ kết quả RISK; RISK cần cung cấp trạng thái/chi tiết/metadata theo hợp đồng dữ liệu được thống nhất. | Dependency; chưa xác định RISK có sở hữu màn hình hay không | FS mô tả kết quả xuất hiện trên báo cáo/tờ khai; cần xác nhận module sở hữu giao diện và quy tắc hiển thị. |
| Phát hành/gửi thông báo sai sót (TBSS), tạo hóa đơn điều chỉnh/thay thế | Không đưa vào RISK nếu RISK chỉ phát hiện và liên kết thông tin; các thao tác nghiệp vụ phát hành/xử lý thuộc luồng hóa đơn tương ứng. | Out of Scope; Dependency | FE as-is thể hiện màn TBSS để xem/in thông báo; chưa có căn cứ RISK sở hữu phát hành/gửi TBSS. |
| Cấu hình danh mục nguồn ngoài (CQT, blacklist 1.500) | RISK sử dụng dữ liệu/danh mục đã được cung cấp; chức năng quản trị nguồn, nhập/cập nhật danh mục cần xác định chủ sở hữu riêng. | Open decision / Dependency | Các nguồn mô tả việc dùng dữ liệu nhưng chưa xác định rõ module/người vận hành chịu trách nhiệm cập nhật. |

### 2.3. Ranh giới trách nhiệm module – bản đề xuất

| Thành phần | Trách nhiệm đề xuất | RISK tương tác như thế nào |
|---|---|---|
| INVOIC / quản lý hóa đơn | Đồng bộ, lưu trữ, tìm kiếm, xem chi tiết, tải/xem/in XML/PDF; quản lý dữ liệu hóa đơn và trạng thái pháp lý do nguồn hóa đơn cung cấp. | Cung cấp dữ liệu hóa đơn/metadata/XML; nhận kết quả và chi tiết cảnh báo để hiển thị. |
| RISK | Chạy các phép kiểm tra theo tiêu chí được duyệt; lưu kết quả, chi tiết vi phạm, thời điểm kiểm tra; quản lý trạng thái ẩn/hiện nếu PO xác nhận thuộc RISK. | Là nguồn nghiệp vụ của kết quả đánh giá rủi ro; không tự thay đổi dữ liệu pháp lý gốc của hóa đơn. |
| Báo cáo / kê khai | Thực hiện nghiệp vụ báo cáo, gán/hủy kê khai, lập tờ khai theo quy tắc của module sở hữu. | Tiêu thụ kết quả RISK để hiển thị/cảnh báo; việc cho phép hay chặn thao tác phải theo quyết định nghiệp vụ riêng. |
| Dịch vụ/dữ liệu CQT và danh mục rủi ro | Cung cấp thông tin MST, trạng thái NNT, dữ liệu hóa đơn và danh mục DN rủi ro. | RISK truy vấn/đối chiếu; cần xác định chủ sở hữu tích hợp, cập nhật và xử lý lỗi nguồn. |
| Người dùng kế toán | Tra cứu, xem cảnh báo và thực hiện thao tác được phân quyền. | Tương tác qua màn hình thuộc INVOIC/RISK; quyền và audit cần chốt ở các bước sau. |

### 2.4. Các quyết định phạm vi cần PO/đầu mối nghiệp vụ chốt

| ID | Câu hỏi cần quyết định | Các phương án / nội dung cần chốt | Ảnh hưởng nếu chưa chốt |
|---|---|---|---|
| SCOPE-01 | RISK kiểm tra mua vào, bán ra hay cả hai? | (A) Chỉ mua vào theo DOC-v2.0; (B) cả mua vào và bán ra theo BRD/FS v0.1; nếu chọn B, duyệt ma trận tiêu chí theo từng chiều. | Thay đổi phạm vi, dữ liệu đối chiếu, test cases và effort. |
| SCOPE-02 | RISK hỗ trợ hóa đơn MTT không? | (A) Có, theo ma trận tiêu chí có dữ liệu; (B) không thuộc phạm vi; (C) chỉ hỗ trợ một số tiêu chí. | Ảnh hưởng parsing, dữ liệu đầu vào, ngoại lệ và kết quả kiểm tra. |
| SCOPE-03 | Blacklist 1.500 DN có được chặn khấu trừ/gán kê khai/tự động phân bổ không? | (A) chỉ cảnh báo, không chặn như BRD-RISK v0.1; (B) chặn như DOC-v2.0; hoặc quy tắc khác được mô tả rõ thao tác nào bị chặn. | Rủi ro nghiệp vụ/pháp lý và ảnh hưởng module kê khai. |
| SCOPE-04 | Tra cứu MST/CCCD thủ công có thuộc RISK không? | (A) RISK sở hữu; (B) tiện ích dùng chung/INVOIC; xác nhận tra cứu một/nhiều mã, import/export. | Ảnh hưởng ownership, phân quyền, điều hướng và API. |
| SCOPE-05 | RISK có sở hữu thao tác ẩn/hiện cảnh báo không? | (A) RISK quản lý hide_status; (B) INVOIC sở hữu thao tác nhưng dùng kết quả RISK; chốt module lưu và audit. | Ảnh hưởng mô hình dữ liệu, API và đồng bộ hiển thị. |
| SCOPE-06 | RISK cung cấp dữ liệu đến báo cáo/tờ khai ở mức nào? | Chốt trường dữ liệu, module hiển thị và liệu có bất kỳ thao tác nào bị chặn hay chỉ hiển thị cảnh báo. | Ảnh hưởng tích hợp và quy tắc gán kê khai/lập tờ khai. |
| SCOPE-07 | RISK có xử lý chuỗi hóa đơn điều chỉnh/thay thế và TBSS không? | Phân biệt phát hiện/đánh dấu/liên kết tham chiếu với việc tạo, phát hành hoặc gửi thông báo nghiệp vụ. | Nguy cơ mở rộng scope và trùng trách nhiệm với INVOIC/TBSS. |
| SCOPE-08 | Ai quản lý và cập nhật danh mục 1.500 DN, dữ liệu MST và nguồn CQT? | Xác định module/chủ thể vận hành, tần suất, version, nguồn lỗi và quy trình cập nhật. | Không xác định được trách nhiệm dữ liệu và SLA cập nhật. |

### 2.5. Kết luận Bước 2

1. Có thể dùng **phạm vi đề xuất** tại mục 2.2 làm baseline để tiếp tục phân rã nghiệp vụ, nhưng chưa được ghi là phạm vi đã phê duyệt.
2. Ranh giới tạm thời hợp lý là: **RISK đánh giá và quản lý kết quả rủi ro; INVOIC quản lý vòng đời/dữ liệu hóa đơn; module báo cáo/kê khai thực hiện nghiệp vụ kê khai và tiêu thụ kết quả RISK**. Đây là đề xuất phân định trách nhiệm, cần PO/kiến trúc xác nhận.
3. Chưa kết luận RISK chỉ mua vào hay cả mua vào/bán ra; chưa kết luận MTT có trong scope; chưa kết luận blacklist có quyền chặn nghiệp vụ; chưa kết luận tra cứu MST/CCCD và ẩn/hiện cảnh báo thuộc module nào.
4. Không sửa BRD-RISK.md hoặc FS-RISK.md ở bước này. Chỉ cập nhật tài liệu thống nhất để ghi nhận baseline và các quyết định mở.

### 2.6. Điều kiện đóng Bước 2

- [ ] PO/đầu mối nghiệp vụ xác nhận chiều hóa đơn và loại hóa đơn.
- [ ] PO xác nhận quyền chặn/không chặn đối với blacklist 1.500 DN, nêu chính xác thao tác bị ảnh hưởng.
- [ ] PO/BA/Dev xác nhận ownership của tra cứu MST/CCCD và ẩn/hiện cảnh báo.
- [ ] PO/kiến trúc xác nhận ranh giới RISK – INVOIC – Báo cáo/Kê khai.
- [ ] Xác định chủ sở hữu cập nhật dữ liệu CQT và danh mục 1.500 DN.

