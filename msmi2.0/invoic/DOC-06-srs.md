# DOC-06 — Đặc tả Yêu cầu Phần mềm Phân hệ Quản lý Hóa đơn (INVOIC)

| Phiên bản | Ngày | Trạng thái | Căn cứ |
|---|---|---|---|
| 1.0 | 22/12/2026 | Draft for review | FS-INVOIC v0.2; BRD-INVOIC v0.2 |

## 1. Mục đích và quy ước

Tài liệu đặc tả hành vi hệ thống INVOIC phải cung cấp. Mỗi FR là một yêu cầu chức năng có thể truy vết tới UC và BR. Nội dung dưới đây không biến quy tắc nghiệp vụ thành thao tác người dùng; các ràng buộc BR được dẫn chiếu tại từng FR.

## 2. Danh mục Yêu cầu Chức năng

| FR ID | Tên yêu cầu | Hệ thống phải làm | UC | BR |
|---|---|---|---|---|
| INVOIC-FR-001 | Tra cứu và lọc danh sách hóa đơn | Hiển thị danh sách theo chiều/tài khoản/loại; hỗ trợ lọc kết hợp, phân trang, sắp xếp, tổng số và cấu hình cột. | UC-001 | BR-002,003,004,018,022 |
| INVOIC-FR-002 | Xem chi tiết bản thể hiện hóa đơn | Hiển thị PDF/HTML cùng thông tin người mua/bán, thanh toán, kết quả kiểm tra và tình trạng MST; hỗ trợ tra cứu CQT bằng CAPTCHA. | UC-002 | BR-005,015,016,020,022 |
| INVOIC-FR-003 | Xem XML gốc | Cho phép xem XML gốc ở chế độ chỉ đọc; yêu cầu SYNC bổ sung nếu thiếu theo điều kiện nghiệp vụ. | UC-003 | BR-005,006,020 |
| INVOIC-FR-004 | Tải hóa đơn đơn lẻ và hàng loạt | Cho phép tải XML/PDF; tối đa 100 hóa đơn/lần, xử lý dòng thiếu qua SYNC và tạo ZIP/log phần lỗi. | UC-004 | BR-005,006,007,020 |
| INVOIC-FR-005 | Gán nhãn hóa đơn | Cho phép gán/gỡ một hoặc nhiều nhãn cho một hoặc nhiều hóa đơn. | UC-005 | BR-003,013,014 |
| INVOIC-FR-006 | Gán/Hủy ngày kê khai | Cho phép gán ngày kê khai theo tiêu chí được hỗ trợ và hủy kê khai; cảnh báo trước khi gán hóa đơn bị hủy/thay thế. | UC-006 | BR-009,010 |
| INVOIC-FR-007 | Quản lý tệp đính kèm chứng từ | Cho phép tải lên, xem/tải và quản lý tệp chứng từ/PDF NCC theo giới hạn và quyền. | UC-007 | BR-003,011,015 |
| INVOIC-FR-008 | Ghi chú nội bộ | Cho phép tạo/cập nhật/xóa ghi chú nội bộ của hóa đơn. | UC-008 | BR-003,012 |
| INVOIC-FR-009 | In một hoặc nhiều hóa đơn | Cho phép mở bản thể hiện để in; tối đa 100 hóa đơn/lần và xử lý thiếu dữ liệu qua SYNC. | UC-009 | BR-005,008,016,020 |
| INVOIC-FR-010 | Quản lý danh mục nhãn | Cho phép tạo, đổi tên và xóa nhãn phục vụ phân loại hóa đơn. | UC-010 | BR-013,014 |
| INVOIC-FR-011 | Ẩn/Hiện cảnh báo | Cho phép ẩn cảnh báo và hiện lại theo kết quả đánh giá RISK hiện có; không kích hoạt đánh giá lại. | UC-011 | BR-003,017,021,022 |
| INVOIC-FR-012 | Xem thông tin liên quan của hóa đơn | Cho phép xem nhanh thông tin 04/SS và danh sách hóa đơn thay thế/điều chỉnh liên quan đã đồng bộ. | UC-012 | BR-022,023 |
| INVOIC-FR-013 | Đồng bộ hóa đơn ngay | Cho phép tạo yêu cầu đồng bộ theo tài khoản, loại hóa đơn, khoảng ngày và phạm vi; theo dõi job do SYNC thực hiện. | UC-013 | BR-003,019,020,021 |

## 3. Đặc tả chi tiết Yêu cầu Chức năng

### 3.1. INVOIC-FR-001 — Tra cứu và lọc danh sách hóa đơn
- **Mô tả:** Hiển thị danh sách theo tài khoản, chiều mua vào/bán ra và loại thường/MTT; cho phép lọc kết hợp các tiêu chí trong FS.
- **Đầu vào:** Tài khoản thuế; chiều mua vào/bán ra; loại hóa đơn thường/MTT; khoảng ngày lập và ngày ký; MST/tên người bán hoặc người mua; trạng thái hóa đơn, kê khai và xử lý của CQT; mẫu số, ký hiệu, số hóa đơn; kết quả kiểm tra/rủi ro; nhãn và các tiêu chí lọc khác được FS quy định.
- **Xử lý:** Kiểm tra quyền truy cập và tính hợp lệ của tổ hợp điều kiện lọc; áp dụng đồng thời các tiêu chí được chọn; truy vấn danh sách theo phân trang và sắp xếp; trả tổng số bản ghi và tổng tiền theo FS. Cấu hình hiển thị cột được lưu tại trình duyệt, không làm thay đổi dữ liệu hóa đơn.
- **Đầu ra:** Danh sách phù hợp, tổng số bản ghi và thông báo không có dữ liệu/lỗi đầu vào.
- **BR:** 002,003,004,018,022. **AC:** AC-001.

### 3.2. INVOIC-FR-002 — Xem chi tiết bản thể hiện hóa đơn
- **Mô tả:** Hiển thị bản thể hiện của hóa đơn để người dùng kiểm tra nội dung chứng từ, đồng thời cung cấp các thông tin nghiệp vụ và kết quả kiểm tra liên quan.
- **Đầu vào:** Định danh hóa đơn; CAPTCHA trong trường hợp người dùng chủ động thực hiện tra cứu thông tin tại CQT.
- **Xử lý:** Kiểm tra khả năng truy xuất dữ liệu chi tiết phục vụ hiển thị; nếu dữ liệu cần thiết chưa có thì gửi yêu cầu SYNC bổ sung theo BR-005 và thông báo/theo dõi trạng thái xử lý. Lựa chọn bản thể hiện theo thứ tự ưu tiên tại BR-016; sử dụng HTML khi không có PDF phù hợp. Nội dung hiển thị gồm thông tin định danh hóa đơn, người bán/người mua, hàng hóa/dịch vụ, thuế và tổng tiền, thông tin thanh toán, kết quả kiểm tra và tình trạng MST theo dữ liệu hiện có.
- **Đầu ra:** Màn hình chi tiết; thông báo trạng thái đồng bộ/tra cứu.
- **BR:** 005,015,016,020,022. **AC:** FS chưa tách AC ID độc lập; cần bổ sung kịch bản nghiệm thu (xem DOC-07).

### 3.3. INVOIC-FR-003 — Xem XML gốc
- **Mô tả:** Cho phép xem XML gốc ở chế độ chỉ đọc.
- **Đầu vào:** Định danh hóa đơn.
- **Xử lý:** Kiểm tra sự tồn tại và khả năng truy xuất XML gốc; nếu XML chưa có thì gửi yêu cầu SYNC bổ sung theo BR-005 và xử lý theo trạng thái trả về. Ưu tiên XML do CQT cung cấp. Không thực hiện yêu cầu lấy XML đối với trường hợp hóa đơn không mã thuộc bảng tổng hợp theo điều kiện tại BR-006. Nếu SYNC xác nhận không có tệp XML, thông báo rõ để người dùng phân biệt với lỗi truy xuất hoặc trạng thái Chờ phiên.
- **Đầu ra:** XML hoặc thông báo không có XML/lỗi/Chờ phiên.
- **BR:** 005,006,020. **AC:** FS chưa tách AC ID độc lập; cần bổ sung.

### 3.4. INVOIC-FR-004 — Tải hóa đơn đơn lẻ và hàng loạt
- **Mô tả:** Cung cấp tải XML hoặc PDF cho một/nhiều hóa đơn.
- **Đầu vào:** Danh sách ID hóa đơn; loại tệp XML/PDF.
- **Xử lý:** Kiểm tra giới hạn tối đa 100 hóa đơn/lần và quyền truy cập đối với từng hóa đơn; xử lý độc lập từng dòng để lỗi của một hóa đơn không làm dừng toàn bộ lượt tải. Với dữ liệu/tệp còn thiếu, gửi yêu cầu SYNC bổ sung theo BR-005. Đóng gói các tệp tải được vào ZIP; ghi nhận các hóa đơn không tải được trong log đi kèm. Không tải XML đối với hóa đơn thuộc trường hợp bảng tổng hợp theo BR-006/007.
- **Đầu ra:** Tệp XML/PDF đơn lẻ hoặc tệp ZIP đối với lượt tải nhiều hóa đơn; kèm thông tin/log các hóa đơn không tải được và nguyên nhân tương ứng.
- **BR:** 005,006,007,020. **AC:** INVOIC-AC-002.

### 3.5. INVOIC-FR-005 — Gán nhãn hóa đơn
- **Mô tả:** Cho phép gán/gỡ nhãn trên một hoặc nhiều hóa đơn.
- **Đầu vào:** Danh sách hóa đơn và nhãn.
- **Xử lý:** Kiểm tra quyền thao tác, sự tồn tại và tính hợp lệ của nhãn; bổ sung hoặc gỡ các nhãn do người dùng lựa chọn trên từng hóa đơn. Khi bổ sung nhãn, giữ nguyên các nhãn khác đang được gán; xử lý được thao tác trên một hoặc nhiều hóa đơn theo phạm vi UC-005.
- **Đầu ra:** Danh sách nhãn cập nhật trên hóa đơn.
- **BR:** 003,013,014. **AC:** INVOIC-AC-005.

### 3.6. INVOIC-FR-006 — Gán/Hủy ngày kê khai
- **Mô tả:** Cho phép gán hoặc hủy ngày kê khai của hóa đơn.
- **Đầu vào:** Hóa đơn; tiêu chí Ngày cấp mã hoặc Ngày lập; thao tác hủy nếu có.
- **Xử lý:** Xác định ngày dùng để gán kê khai theo tiêu chí người dùng chọn (Ngày cấp mã hoặc Ngày lập) và các điều kiện tại BR-009. Trước khi ghi nhận, cảnh báo đối với hóa đơn đã bị hủy hoặc bị thay thế theo BR-010. Chỉ cập nhật ngày kê khai sau khi thao tác hợp lệ; khi người dùng xác nhận hủy kê khai, xóa giá trị ngày kê khai của hóa đơn. Không tự động sửa nội dung tờ khai 01/GTGT đã lưu.
- **Đầu ra:** Ngày kê khai/trạng thái hiển thị được cập nhật.
- **BR:** 009,010. **AC:** INVOIC-AC-003, INVOIC-AC-004.

### 3.7. INVOIC-FR-007 — Quản lý tệp đính kèm chứng từ
- **Mô tả:** Cho phép tải lên và truy xuất tệp chứng từ/PDF NCC gắn với hóa đơn.
- **Đầu vào:** Hóa đơn; tệp; thao tác xem/tải/quản lý.
- **Xử lý:** Kiểm tra quyền của người thao tác, định dạng và dung lượng tệp, giới hạn số lượng tệp theo BR-011/015; lưu tệp gắn với đúng hóa đơn và áp dụng cơ chế bảo vệ/mã hóa theo quy định lưu trữ của hệ thống. Khi xem hoặc tải, kiểm tra lại quyền truy cập; phân biệt tệp chứng từ do người dùng đính kèm với PDF nhà cung cấp được quản lý theo BR-015.
- **Đầu ra:** Danh sách tệp và tệp được xem/tải khi hợp lệ.
- **BR:** 003,011,015. **AC:** FS chưa tách AC ID độc lập cho toàn bộ vòng đời tệp; cần bổ sung.

### 3.8. INVOIC-FR-008 — Ghi chú nội bộ
- **Mô tả:** Cho phép lưu một ghi chú nội bộ trên mỗi hóa đơn.
- **Đầu vào:** Định danh hóa đơn và nội dung ghi chú.
- **Xử lý:** Kiểm tra quyền truy cập hóa đơn và giới hạn nội dung tối đa 500 ký tự; tạo mới hoặc cập nhật ghi chú theo nội dung người dùng nhập. Khi người dùng xóa nội dung và lưu, hệ thống gỡ ghi chú khỏi hóa đơn. Ghi chú là thông tin nội bộ, không làm thay đổi nội dung hóa đơn gốc.
- **Đầu ra:** Ghi chú mới/cập nhật hoặc ghi chú đã gỡ.
- **BR:** 003,012. **AC:** FS chưa tách AC ID độc lập; cần bổ sung.

### 3.9. INVOIC-FR-009 — In một hoặc nhiều hóa đơn
- **Mô tả:** Mở bản thể hiện để người dùng in bằng trình duyệt.
- **Đầu vào:** Một/nhiều hóa đơn, tối đa 100.
- **Xử lý:** Kiểm tra số lượng tối đa 100 hóa đơn/lần và dữ liệu cần thiết để tạo bản thể hiện. Với hóa đơn thiếu dữ liệu chi tiết, gửi yêu cầu SYNC bổ sung theo BR-005; khi có dữ liệu, chọn bản thể hiện theo thứ tự ưu tiên tại BR-016. Mở bản thể hiện của các hóa đơn đủ điều kiện để người dùng sử dụng chức năng in của trình duyệt. Hóa đơn có kết quả SYNC lỗi hoặc Chờ phiên không làm gián đoạn các hóa đơn còn lại; tổng hợp danh sách và nguyên nhân không in được.
- **Đầu ra:** Tài liệu mở để in và thông báo các hóa đơn không xử lý được.
- **BR:** 005,008,016,020. **AC:** FS chưa tách AC ID độc lập; cần bổ sung.

### 3.10. INVOIC-FR-010 — Quản lý danh mục nhãn
- **Mô tả:** Cho phép tạo, đổi tên và xóa nhãn.
- **Đầu vào:** Tên/định danh nhãn và thao tác.
- **Xử lý:** Khi tạo mới hoặc đổi tên, kiểm tra tên nhãn bắt buộc, giới hạn độ dài và tính duy nhất trong phạm vi danh mục. Khi xóa nhãn đang được sử dụng, yêu cầu người dùng xác nhận; sau khi xóa, gỡ liên kết nhãn khỏi các hóa đơn đã được gán theo BR-014. Việc quản lý danh mục nhãn không làm thay đổi các dữ liệu nghiệp vụ khác của hóa đơn.
- **Đầu ra:** Danh mục nhãn và liên kết được cập nhật.
- **BR:** 013,014. **AC:** INVOIC-AC-006.

### 3.11. INVOIC-FR-011 — Ẩn/Hiện cảnh báo
- **Mô tả:** Cho phép người dùng ẩn cảnh báo khỏi giao diện làm việc hoặc hiện lại cảnh báo theo kết quả đánh giá RISK hiện có.
- **Đầu vào:** Một hoặc nhiều hóa đơn; thao tác ẩn hoặc hiện cảnh báo.
- **Xử lý:** Kiểm tra quyền thao tác. Khi ẩn, cập nhật cờ `hide_status` theo BR-017; với thao tác hàng loạt, giới hạn số hóa đơn và yêu cầu xác nhận theo quy định. Khi hiện, chỉ bỏ cờ ẩn để cảnh báo được hiển thị lại theo kết quả đánh giá hiện có. Không yêu cầu RISK đánh giá lại khi ẩn hoặc hiện cảnh báo; không thay đổi trạng thái hóa đơn `tthai`/`ttxly` và không xóa kết quả/vi phạm do RISK ghi nhận. INVOIC quản lý trạng thái hiển thị, RISK chịu trách nhiệm về logic và kết quả đánh giá.
- **Đầu ra:** Trạng thái ẩn/hiện được cập nhật; cảnh báo hiển thị theo kết quả đánh giá đang có.
- **BR:** 003,017,021,022. **AC:** INVOIC-AC-007.

### 3.12. INVOIC-FR-012 — Xem thông tin liên quan của hóa đơn
- **Mô tả:** Cho phép xem nhanh thông tin 04/SS và danh sách hóa đơn liên quan.
- **Đầu vào:** Định danh hóa đơn.
- **Xử lý:** Truy xuất và hiển thị thông tin 04/SS liên quan đến hóa đơn, gồm ngày thông báo, tính chất, lý do và tình trạng tiếp nhận của CQT theo dữ liệu đã đồng bộ. Đồng thời hiển thị danh sách hóa đơn có quan hệ thay thế/điều chỉnh và hóa đơn bị thay thế/bị điều chỉnh; cho phép người dùng nhận biết quan hệ giữa hóa đơn đang xem với các hóa đơn liên quan. Chỉ hiển thị dữ liệu quan hệ đã có trong hệ thống, không tự suy luận hoặc tạo quan hệ khi chưa có dữ liệu.
- **Đầu ra:** Thông tin xem nhanh hoặc thông báo không có dữ liệu/lỗi.
- **BR:** 022,023. **AC:** INVOIC-AC-008.

### 3.13. INVOIC-FR-013 — Đồng bộ hóa đơn ngay
- **Mô tả:** Tiếp nhận lựa chọn đồng bộ thủ công, kiểm tra điều kiện và gửi yêu cầu cho SYNC; INVOIC không tự thực thi đồng bộ CQT.
- **Đầu vào:** Tài khoản thuế, loại/luồng hóa đơn, khoảng ngày, phạm vi dữ liệu (Danh sách/Chi tiết/XML).
- **Xử lý:** Lấy thông tin cấu hình tài khoản, trạng thái phiên và mốc ngày bắt đầu từ TAXACC; chỉ cho phép chọn các luồng đồng bộ đang được bật. Kiểm tra quyền, loại hóa đơn, phạm vi dữ liệu và khoảng ngày trước khi gửi yêu cầu. Nếu người dùng chọn nhiều loại hóa đơn, tạo yêu cầu tương ứng theo từng loại theo quy định của FS. INVOIC chỉ tiếp nhận yêu cầu, nhận mã job và theo dõi trạng thái/kết quả do SYNC thực hiện; không tự gọi CQT hoặc xử lý đồng bộ dữ liệu. Hiển thị tiến độ, trạng thái và thống kê kết quả theo dữ liệu SYNC trả về.
- **Đầu ra:** Mã job, tiến độ, kết quả và thống kê thiếu chi tiết/XML/không tải được hoặc thông báo lỗi.
- **BR:** 003,019,020,021. **AC:** INVOIC-AC-009.

## 4. Yêu cầu phi chức năng tham chiếu

| NFR ID | Nhóm | Yêu cầu | FR áp dụng |
|---|---|---|---|
| NFR-01 | Hiệu năng | Tìm kiếm/lọc phản hồi nhanh trên tập hóa đơn lớn; tải ZIP ổn định với 100 hóa đơn; mục tiêu ưu tiên đồng bộ chi tiết ≤ 5 giây. | FR-001,002,004,009 |
| NFR-02 | Độ tin cậy | Không mất/ghi đè dữ liệu kế toán (kê khai, nhãn, ghi chú, hide_status) khi đồng bộ lại/lỗi giữa chừng; thao tác hàng loạt báo rõ từng hóa đơn. | FR-004–FR-011 |
| NFR-03 | Nhất quán | Chiều/loại hóa đơn và số liệu kê khai nhất quán giữa INVOIC và REPORT. | FR-001,006 |
| NFR-04 | Bảo mật | Phân quyền theo MST; tệp đính kèm mã hóa, chặn tệp thực thi; chỉ người có quyền được xem/tải tệp và XML/PDF. | FR-001,002,004,007,011,013 |
| NFR-05 | Khả năng sử dụng | Giữ tên nút/vị trí thao tác chính như v1; thông báo lỗi/cảnh báo rõ nguyên nhân và cách khắc phục. | FR-001–FR-013 |
| NFR-06 | Tương thích | Hỗ trợ Chrome, Firefox; in/xem trước dùng lệnh in trình duyệt. | FR-001–FR-013 |

## 5. Ma trận truy vết

| FR | UC | BR |
|---|---|---|
| FR-001 | UC-001 | BR-002,003,004,018,022 |
| FR-002 | UC-002 | BR-005,015,016,020,022 |
| FR-003 | UC-003 | BR-005,006,020 |
| FR-004 | UC-004 | BR-005,006,007,020 |
| FR-005 | UC-005 | BR-003,013,014 |
| FR-006 | UC-006 | BR-009,010 |
| FR-007 | UC-007 | BR-003,011,015 |
| FR-008 | UC-008 | BR-003,012 |
| FR-009 | UC-009 | BR-005,008,016,020 |
| FR-010 | UC-010 | BR-013,014 |
| FR-011 | UC-011 | BR-003,017,021,022 |
| FR-012 | UC-012 | BR-022,023 |
| FR-013 | UC-013 | BR-003,019,020,021 |

## 6. Điểm cần xác nhận trước baseline

1. FS có một số tham chiếu BR không đồng nhất với danh mục BR-001…BR-023 trong BRD; cần BA xác nhận mapping chính thức.
2. FS-INVOIC v0.2 không cung cấp mức ưu tiên cho đủ 13 FR; không tự gán mức ưu tiên baseline.
3. Với FR-002, FR-003, FR-007, FR-008 và FR-009, FS chưa tách AC độc lập đầy đủ; DOC-07 ghi rõ phần còn thiếu, không suy diễn.
