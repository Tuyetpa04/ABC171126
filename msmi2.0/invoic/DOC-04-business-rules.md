# DOC-04 — Quy tắc Nghiệp vụ Phân hệ Quản lý Hóa đơn (INVOIC)

| Phiên bản | Ngày | Trạng thái | Căn cứ |
|---|---|---|---|
| 1.0 | 22/12/2026 | Draft for review | BRD-INVOIC v0.2; FS-INVOIC v0.2 |

## 1. Mục đích và phạm vi

Tài liệu xác định quy tắc, chính sách và ràng buộc nghiệp vụ chi phối INVOIC. BR không mô tả chuỗi thao tác giao diện hoặc thay thế FR. Hành vi hệ thống thực thi quy tắc thuộc DOC-06; tương tác tác nhân thuộc DOC-05; điều kiện kiểm chứng thuộc DOC-07.

## 2. Danh mục Quy tắc Nghiệp vụ

| BR ID | Tên | Quy tắc |
|---|---|---|
| INVOIC-BR-001 | Khóa định danh hóa đơn | Khóa gồm MST người bán + ký hiệu mẫu số + ký hiệu hóa đơn + số hóa đơn đã chuẩn hóa (bỏ số 0 đầu). |
| INVOIC-BR-002 | Phân luồng hóa đơn | Tách mua vào/bán ra; nhận diện MTT theo ký tự thứ tư trong nhóm 6 ký tự ký hiệu là M hoặc ttxly = 9. |
| INVOIC-BR-003 | Phạm vi dữ liệu và quyền | Người dùng chỉ xem/thao tác hóa đơn thuộc tài khoản thuế được quyền quản lý; nhân viên theo phân quyền Admin. |
| INVOIC-BR-004 | Điều kiện lọc hợp lệ | Từ ngày ≤ đến ngày; số hóa đơn tối đa 8 ký tự; MST nhập vào đúng định dạng; điều kiện trống là không giới hạn; lọc hợp lệ làm mới lựa chọn và tổng tiền; hỗ trợ “Chưa gán nhãn”; hóa đơn ẩn cảnh báo được lọc là “Hợp lệ”. Vi phạm điều kiện đầu vào thì không truy vấn. |
| INVOIC-BR-005 | Đồng bộ bổ sung theo nhu cầu | Khi xem/in/tải thiếu chi tiết hoặc xem/tải XML thiếu XML, INVOIC xác nhận thiếu, kiểm tra trạng thái kết nối CQT từ TAXACC rồi yêu cầu SYNC bổ sung với bộ khóa theo BR-019. Chỉ mở nội dung cần dữ liệu sau khi SYNC báo thành công. INVOIC không tự gọi CQT; yêu cầu bổ sung chi tiết/XML không bị chặn bởi hạn mức hóa đơn. |
| INVOIC-BR-006 | Quy tắc XML | Hóa đơn không mã gửi bảng tổng hợp (!nky và hthdon = 2) không có XML riêng; chặn tải XML tại INVOIC, không gọi SYNC. XML chỉ đọc; ưu tiên XML CQT. SYNC trả “không có tệp” thì hiển thị không có XML, không thử lại. Xem XML và tải XML là hai thao tác khác nhau. |
| INVOIC-BR-007 | Tải hóa đơn | Mỗi lượt tải chỉ một loại XML hoặc PDF; tối đa 100 hóa đơn/lần. Dòng đủ dữ liệu tải trực tiếp; dòng thiếu xử lý từng dòng và yêu cầu SYNC bổ sung. Chỉ tải dòng sẵn sàng/đồng bộ thành công; BTH bị bỏ qua khi tải XML. ZIP chứa phần tải được và file log DanhSachHoaDonChuaTaiDuoc.txt nếu có lỗi. Tên tệp theo MST bán_MST mua_Ký hiệu_Số HĐ. |
| INVOIC-BR-008 | In hóa đơn | In tối đa 100 hóa đơn/lần. Mở bản thể hiện ở tab/cửa sổ mới và dùng lệnh in trình duyệt. Chọn bản thể hiện theo BR-016; nếu thiếu chi tiết phải yêu cầu SYNC trước. Hóa đơn SYNC lỗi/Chờ phiên bị bỏ qua và tổng hợp thông báo lỗi. |
| INVOIC-BR-009 | Kê khai | Gán ngày kê khai theo một trong hai tiêu chí: Ngày cấp mã hoặc Ngày lập; hóa đơn không có mã CQT không dùng Ngày cấp mã. Hủy kê khai cần xác nhận và đưa ngày kê khai về rỗng. Gán/hủy không sửa tờ khai 01/GTGT đã lưu. Hóa đơn ngày kê khai rỗng không vào bảng kê/tờ khai lập mới theo ngày kê khai, nhưng vẫn có thể xuất hiện khi lập theo ngày lập hóa đơn. |
| INVOIC-BR-010 | Cảnh báo khi kê khai hóa đơn bị hủy/thay thế | Hiển thị cảnh báo rủi ro loại trừ chi phí và yêu cầu người dùng đang thao tác xác nhận trước khi gán. |
| INVOIC-BR-011 | Tệp đính kèm | PDF, PNG, JPG, DOCX, XLSX; tối đa 5 MB/tệp và 10 tệp/hóa đơn; chặn tệp thực thi/mã lệnh; lưu trữ mã hóa; chỉ người có quyền được xem/tải. Áp dụng chung cho chứng từ và PDF NCC; tách biệt tệp XML/PDF gắn từ email. |
| INVOIC-BR-012 | Ghi chú | Một ghi chú nội bộ/hóa đơn, tối đa 500 ký tự; xóa trắng và lưu để gỡ ghi chú. |
| INVOIC-BR-013 | Danh mục và gán nhãn | Danh mục nhãn dùng chung cho hóa đơn của tài khoản; một hóa đơn có nhiều nhãn; có thể tạo nhãn ngay trong hộp thoại gán. Tên bắt buộc, không trùng, tối đa 50 ký tự, có màu mặc định. Gán hàng loạt giữ nhãn cũ và bổ sung nhãn mới. |
| INVOIC-BR-014 | Xóa/đổi tên nhãn | Xóa nhãn đang dùng phải cảnh báo và yêu cầu xác nhận; khi xác nhận thì gỡ nhãn khỏi toàn bộ hóa đơn, không đổi dữ liệu gốc. Đổi tên cập nhật trên các hóa đơn đang gắn. |
| INVOIC-BR-015 | PDF nhà cung cấp | Có thể tải lên nhiều lần, mỗi lần một PDF, tối đa 5 MB; tệp tính vào giới hạn 10 tệp theo BR-011. Bản mới nhất ưu tiên hiển thị; xóa bản mới nhất thì dùng bản trước đó. SYNC không tự lấy/ghi đè PDF NCC. |
| INVOIC-BR-016 | Thứ tự chọn bản thể hiện | Chọn PDF khả dụng theo thứ tự: (1) PDF NCC mới nhất; (2) PDF email; (3) PDF kho hệ thống, gồm PDF CQT đã lấy; (4) PDF khác trong tệp chứng từ; (5) tự tra cứu khi 1–4 không có và thỏa điều kiện mã tra cứu/MST TCGP hoặc link thuộc nhóm được hỗ trợ; (6) không có PDF thì hiển thị HTML, không sinh PDF. Tự tra cứu thuộc INVOIC, không thuộc SYNC. |
| INVOIC-BR-017 | Ẩn/hiện cảnh báo | INVOIC sở hữu hide_status, RISK sở hữu kết quả kiểm tra. Ẩn đặt hide_status=true, không đổi tthai/ttxly và không xóa vi phạm; chỉ áp dụng cảnh báo chưa ẩn. Ẩn hàng loạt tối đa 100 hóa đơn và có xác nhận; ẩn từ chi tiết thực hiện ngay. Hiện cảnh báo bỏ cờ ẩn và yêu cầu RISK đánh giá lại; nếu đánh giá lỗi thì giữ kết quả gần nhất, không tự chuyển Hợp lệ. SYNC không ghi đè hide_status. |
| INVOIC-BR-018 | Cấu hình cột | Người dùng được cấu hình tên, độ rộng, ẩn/hiện và thứ tự cột. FE lưu ở localStorage, không đồng bộ giữa thiết bị. |
| INVOIC-BR-019 | Khởi tạo đồng bộ qua SYNC | INVOIC lấy tài khoản, trạng thái kết nối CQT, cấu hình luồng và ngày bắt đầu từ TAXACC. Chỉ hiển thị luồng đang bật. Trước khi gửi SYNC, kiểm tra Từ ngày ≤ Đến ngày; không có ngày tương lai; Từ ngày không trước ngày bắt đầu luồng; tài khoản có kết nối CQT hợp lệ. Payload gồm module gọi, người yêu cầu, tài khoản, loại hóa đơn, khoảng ngày hoặc bộ khóa hóa đơn, phạm vi dữ liệu (Danh sách/Chi tiết/XML). Chọn nhiều loại thì gửi yêu cầu riêng từng loại. |
| INVOIC-BR-020 | Hiển thị kết quả đồng bộ | SYNC trả mã job ngay; INVOIC theo dõi API trạng thái và chỉ hiển thị, không tự suy luận. Job trùng đang chạy/chờ thì hiển thị job hiện có. Khi kết thúc hiển thị thống kê thiếu chi tiết, thiếu XML, không tải được. LIMIT/Chờ thử lại được thông báo là đang chờ thử lại. |
| INVOIC-BR-021 | Nhận event SYNC | Sau khi SYNC commit và phát event, INVOIC làm mới dữ liệu đã hiển thị tương ứng; INVOIC không giữ bản sao dữ liệu nguồn. |
| INVOIC-BR-022 | Hiển thị trạng thái/màu sắc | Hiển thị nội dung và màu trạng thái hóa đơn, nội dung cảnh báo và kết quả kiểm tra theo các bảng quy định trong BRD-INVOIC. |
| INVOIC-BR-023 | Thông tin liên quan | Người dùng xem nhanh thông báo 04/SS của hóa đơn, kể cả thông báo liên quan hóa đơn đã bị hủy; hoặc xem danh sách hóa đơn thay thế/điều chỉnh/bị thay thế/bị điều chỉnh đã đồng bộ. |

## 3. Ranh giới sở hữu nghiệp vụ

- INVOIC sở hữu dữ liệu người dùng: ngày kê khai, nhãn, ghi chú, tệp đính kèm/PDF NCC, hide_status.
- SYNC sở hữu thực thi đồng bộ, job, dữ liệu nguồn đồng bộ và event; INVOIC chỉ kiểm tra điều kiện, gọi API và hiển thị.
- TAXACC sở hữu kết nối/phiên CQT, cấu hình luồng và ngày bắt đầu đồng bộ.
- RISK sở hữu logic đánh giá và kết quả cảnh báo; INVOIC chỉ hiển thị và quản lý ẩn/hiện theo BR-017.
- TBSS sở hữu thông báo 04/SS; INVOIC chỉ hiển thị/liên kết theo BR-023.
- REPORT sở hữu bảng kê và tờ khai; INVOIC quản lý ngày kê khai nhưng không sửa tờ khai đã lưu.

## 4. Liên kết BR–UC–FR

| BR | UC | FR |
|---|---|---|
| BR-001,002,003,004,018,022 | UC-001 | FR-001 |
| BR-005,015,016,020,022 | UC-002 | FR-002 |
| BR-005,006,020 | UC-003 | FR-003 |
| BR-005,006,007,020 | UC-004 | FR-004 |
| BR-003,013,014 | UC-005, UC-010 | FR-005, FR-010 |
| BR-009,010 | UC-006 | FR-006 |
| BR-003,011,015 | UC-007 | FR-007 |
| BR-003,012 | UC-008 | FR-008 |
| BR-005,008,016,020 | UC-009 | FR-009 |
| BR-003,017,021,022 | UC-011 | FR-011 |
| BR-022,023 | UC-012 | FR-012 |
| BR-003,019,020,021 | UC-013 | FR-013 |

## 5. Nguồn và điểm cần đối chiếu

Nguồn là BRD-INVOIC v0.2 (BR-001 đến BR-023) và FS-INVOIC v0.2. Một số đoạn FS dùng tham chiếu BR không đồng nhất với danh mục BR trong BRD. Bảng liên kết được chuẩn hóa theo nội dung quy tắc trong BRD; BA cần xác nhận mapping tham chiếu trước baseline. Không tự thay đổi quy tắc nguồn.
