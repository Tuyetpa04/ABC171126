# Thống nhất nghiệp vụ TBSS – SYNC và phiên bản 04/SS

## 1. Phân chia trách nhiệm giữa SYNC và TBSS

### SYNC
- Chịu trách nhiệm thực hiện đồng bộ với Cơ quan Thuế (CQT): kết nối, gửi yêu cầu, nhận dữ liệu/phản hồi từ CQT.
- Lưu dữ liệu 04/SS được đồng bộ vào hệ thống, bao gồm dữ liệu XML gốc.
- Xử lý việc nhận diện/trùng lặp thông báo trong quá trình đồng bộ.
- Cung cấp kết quả/dữ liệu đã đồng bộ để TBSS xử lý nghiệp vụ.

### TBSS
- Chỉ gửi yêu cầu đồng bộ 04/SS sang SYNC; không trực tiếp kết nối hoặc gọi API CQT.
- Tiếp nhận dữ liệu 04/SS do SYNC đã đồng bộ và lưu vào hệ thống để thực hiện nghiệp vụ TBSS.
- Phân loại thông báo 04/SS theo nghiệp vụ TBSS.
- Tìm và gắn liên kết giữa thông báo 04/SS với hóa đơn liên quan.
- Quản lý, tra cứu, xem và in các thông báo đã được tiếp nhận/lưu trong mSMI.

Ranh giới trách nhiệm: SYNC thực hiện đồng bộ với CQT và lưu dữ liệu; TBSS thực hiện phân loại, tìm kiếm và liên kết hóa đơn. Không đưa nghiệp vụ kết nối CQT hoặc xử lý đồng bộ trực tiếp trở lại TBSS.

## 2. Quy tắc phân loại, liên kết và hiển thị 04/SS

### 2.1. Phân loại thông báo
- Việc xác định chiều mua vào/bán ra thực hiện theo tiêu chí nghiệp vụ đã có trong BRD/FS module TBSS; không tự thiết kế lại tiêu chí.
- Trường hợp MST tài khoản đang đăng nhập trùng với MST gửi 04/SS (MST lập thông báo): phân loại chiều bán ra.
- Trường hợp MST tài khoản khác MST gửi 04/SS: chỉ phân loại chiều mua vào khi tìm thấy ít nhất một hóa đơn mua vào khớp theo bộ khóa liên kết.
- Trường hợp MST tài khoản khác MST gửi 04/SS và không tìm thấy hóa đơn mua vào khớp: để trống trường phân loại và trường liên kết; không áp dụng quy tắc BR-003 bỏ qua thông báo.
- Không kiểm tra/xác thực chữ ký số của thông báo trong phạm vi xử lý TBSS.

### 2.2. Tìm và liên kết hóa đơn
- Bộ khóa tìm kiếm/liên kết hóa đơn gồm: MST người bán (MST lập 04/SS) + Ký hiệu mẫu hóa đơn + Ký hiệu hóa đơn + Số hóa đơn.
- Thực hiện tìm và liên kết theo từng hóa đơn/dòng dữ liệu của thông báo.
- Không tìm thấy hóa đơn tương ứng thì để trống liên kết của hóa đơn/dòng đó.
- Thông báo đã được phân loại nhưng chưa liên kết được hóa đơn vẫn được hiển thị trong danh sách theo chiều đã phân loại. Cụ thể, 04/SS có chiều bán ra nhưng chưa liên kết hóa đơn vẫn hiển thị trong danh sách Bán ra.
- Trường hợp thông báo chưa xác định được chiều phân loại thì để trống trường phân loại và liên kết; không tự gán vào danh sách Mua vào hoặc Bán ra.

### 2.3. Danh sách và thao tác đồng bộ
- Danh sách 04/SS mặc định hiển thị chiều bán ra; người dùng có thể chuyển sang xem chiều mua vào.
- Đồng bộ thủ công được khởi tạo từ thao tác của người dùng trên màn hình TBSS; TBSS gửi yêu cầu sang SYNC.
- Khi đồng bộ thủ công, người dùng chọn khoảng thời gian cần đồng bộ 04/SS (không phải khoảng thời gian đồng bộ hóa đơn).
- Việc kiểm tra và xử lý thông báo trùng thuộc trách nhiệm SYNC.

## 3. Phiên bản thông điệp 04/SS

- Phiên bản 2.1.0 là phiên bản cũ.
- Phiên bản 2.1.1 là phiên bản mới.
- Hệ thống cần hỗ trợ tiếp nhận và xử lý dữ liệu của cả hai phiên bản.
- Trong thời gian chuyển tiếp, CQT tiếp nhận song song thông điệp phiên bản 2.1.0 và 2.1.1; phiên bản 2.1.0 được tiếp nhận đến hết ngày 31/12/2026.
- Từ ngày 01/01/2027, theo mốc chuyển tiếp tại Quyết định 1233/QĐ-CT, hệ thống thông tin quản lý thuế chuyển sang tiếp nhận phiên bản 2.1.1.

## 4. Nguyên tắc xử lý hai phiên bản tại mSMI

- SYNC cần nhận diện/tiếp nhận được dữ liệu thông điệp 2.1.0 và 2.1.1 trong giai đoạn CQT cho phép.
- Dữ liệu của hai phiên bản cần được đọc và ánh xạ về mô hình dữ liệu nội bộ thống nhất để TBSS thực hiện các nghiệp vụ chung.
- Nhận diện phiên bản thông điệp thông qua trường `PBan`.
- Cần giữ được thông tin phiên bản nguồn của từng thông báo để phục vụ lựa chọn cách đọc, hiển thị và in phù hợp.
- Dữ liệu XML gốc nhận từ CQT cần được lưu/bảo toàn để có thể đối chiếu khi cần.
- Mẫu xem/in phải thể hiện đúng dữ liệu và cấu trúc tương ứng với thông báo nguồn; không dùng một mẫu mới để làm thay đổi cách thể hiện dữ liệu lịch sử.

## 5. Mốc chuyển tiếp và dữ liệu lịch sử

- Thông báo đã đồng bộ và lưu trong mSMI: sau ngày 31/12/2026 vẫn phải đọc, xem và in được từ dữ liệu đã lưu.
- Việc thay đổi phiên bản thông điệp không được làm mất hoặc làm sai lệch dữ liệu thông báo đã lưu, cũng không được làm mất liên kết thông báo – hóa đơn đã ghi nhận.
- Thông báo cũ chưa đồng bộ tại mSMI: khả năng đồng bộ lại sau khi CQT nâng cấp phụ thuộc vào API và chính sách cung cấp dữ liệu thực tế của CQT. Cần kiểm tra thực tế sau khi CQT nâng cấp; hiện chưa kết luận API còn trả về dữ liệu cũ hay không.
- Không đồng nhất thời hạn CQT tiếp nhận thông điệp 2.1.0 với khả năng xem lại thông báo cũ đã được lưu tại mSMI. Đây là hai tình huống khác nhau.

## 6. Đối chiếu biểu mẫu 04/SS theo quy định

### 6.1. Mẫu theo quy định trước và mẫu theo Thông tư 91/2026/TT-BTC

Mẫu 04/SS-HĐĐT ban hành kèm Thông tư 91/2026/TT-BTC có tiêu đề “THÔNG BÁO HÓA ĐƠN ĐIỆN TỬ ĐÃ LẬP SAI” và bảng chi tiết gồm 9 cột:

1. STT
2. Mã CQT cấp
3. Ký hiệu mẫu hóa đơn
4. Ký hiệu hóa đơn
5. Số hóa đơn điện tử
6. Ngày lập hóa đơn
7. Loại hóa đơn điện tử
8. Thông báo/Giải trình
9. Lý do/Thông báo của CQT

Mẫu này có phần ghi chú về mã CQT cấp và trường hợp người bán thông báo hoặc người nộp thuế giải trình; phần cuối mẫu thể hiện chữ ký số của người mua (nếu có) và chữ ký số/chữ ký điện tử của người nộp thuế hoặc đại diện hợp pháp.

### 6.2. Lưu ý khi so sánh phiên bản thông điệp

- Quyết định 1233/QĐ-CT quy định thời gian tiếp nhận song song hai phiên bản thông điệp 2.1.0 và 2.1.1.
- Mẫu 04/SS theo Nghị định 70/2025/NĐ-CP và mẫu theo Thông tư 91/2026/TT-BTC đều thể hiện bảng 9 cột nêu trên.
- Vì vậy, không thể lấy riêng sự khác nhau của mẫu in để kết luận đầy đủ khác biệt cấu trúc giữa thông điệp XML 2.1.0 và 2.1.1.
- Việc xác định chính xác các trường XML được thêm, bỏ, đổi tên, đổi kiểu dữ liệu hoặc thay đổi quy tắc bắt buộc phải dựa trên đặc tả thông điệp/XSD tương ứng của Quyết định 1233/QĐ-CT và bộ đặc tả phiên bản 2.1.0 đang sử dụng. Không tự suy đoán mapping XML khi chưa có đủ đặc tả.

## 7. Căn cứ pháp lý đã đối chiếu

- **Nghị định 254/2026/NĐ-CP:** quy định về hóa đơn điện tử, chứng từ điện tử; là căn cứ pháp lý cấp nghị định trong bộ quy định mới.
- **Thông tư 91/2026/TT-BTC:** hướng dẫn một số nội dung của Luật Quản lý thuế và Nghị định 254/2026/NĐ-CP; ban hành mẫu 04/SS-HĐĐT tại phụ lục kèm theo.
- **Quyết định 1233/QĐ-CT ngày 27/08/2026:** ban hành quy định về thành phần chứa dữ liệu nghiệp vụ hóa đơn, chứng từ điện tử và phương thức truyền nhận với CQT; thay thế Quyết định 1306/QĐ-CT. Quyết định nêu rõ giai đoạn tiếp nhận song song thông điệp 2.1.0 và 2.1.1, trong đó 2.1.0 được tiếp nhận đến hết ngày 31/12/2026.

## 8. Nội dung cần kiểm chứng kỹ thuật trước khi chốt mapping

- Đối chiếu XSD/đặc tả đầy đủ của thông điệp 2.1.0 và 2.1.1 để lập bảng mapping từng trường.
- Đối chiếu cách đọc và xử lý trường `PBan` trong thông điệp 2.1.0 và 2.1.1.
- Kiểm tra API CQT sau nâng cấp có cho phép truy vấn/lấy lại thông báo thuộc khoảng thời gian cũ chưa từng được đồng bộ hay không.
- Kiểm thử việc xem/in thông báo đã lưu thuộc cả hai phiên bản, đặc biệt dữ liệu 2.1.0 sau ngày 31/12/2026.

---

## Nguồn đối chiếu

- [Quyết định 1233/QĐ-CT – bản PDF](https://cdn.thuvienphapluat.vn/uploads/mst/images/MinhThu/29-8-2026/QD-1233-CT.pdf)
- [Thông tư 91/2026/TT-BTC – Cổng thông tin Chính phủ](https://chinhphu.vn/?classid=1&docid=219006&orggroupid=4&pageid=27160)
- [Mẫu 04/SS-HĐĐT kèm Thông tư 91/2026/TT-BTC](https://cdn.thuvienphapluat.vn/uploads/mst/images/HaiYen/t8-2026/mau-04-SS.pdf)
- [Mẫu 04/SS-HĐĐT kèm Nghị định 70/2025/NĐ-CP](https://datafiles.chinhphu.vn/cpp/files/vbpq/2025/3/70-nd-cp.signed.pdf)
