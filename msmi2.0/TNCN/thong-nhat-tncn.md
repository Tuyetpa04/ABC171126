# Kế hoạch thống nhất 3 đợt sửa tài liệu TNCN – TAXACC – SYNC

> **Mục đích:** Thống nhất trình tự rà soát và cập nhật bộ tài liệu khi chuyển trách nhiệm đồng bộ dữ liệu từ TAXACC sang module SYNC. Nội dung dưới đây là kế hoạch sửa tài liệu, không mặc định thay thế các quyết định nghiệp vụ chưa được xác nhận.

## Đợt 1 – Sửa kiến trúc và phân định trách nhiệm module

**Mục tiêu:** Làm rõ trách nhiệm của TNCN, TAXACC và SYNC để các tài liệu không còn mô tả chồng chéo hoặc mâu thuẫn.

Các nội dung cần sửa:
- Rà soát toàn bộ BRD/FS TNCN, thay các mô tả TAXACC trực tiếp điều phối đồng bộ bằng mô hình tích hợp với SYNC tại những vị trí phù hợp.
- Xác định rõ TAXACC quản lý tài khoản, thông tin xác thực, phiên đăng nhập và cấu hình luồng đồng bộ.
- Xác định rõ SYNC quản lý pipeline, job, chunk, lịch chạy, hàng đợi, retry, checkpoint và lịch sử đồng bộ.
- Xác định rõ TNCN chịu trách nhiệm nghiệp vụ quản lý chứng từ TNCN, dữ liệu hiển thị và các thao tác nghiệp vụ thuộc module.
- Xác định phạm vi pipeline TNCN trong SYNC; không mặc định tái sử dụng pipeline hóa đơn.
- Phân định quyền sở hữu dữ liệu nguồn từ CQT và dữ liệu do người dùng tạo/tải lên.
- Rà soát lại các sơ đồ, thuật ngữ, tác nhân và quan hệ phụ thuộc giữa ba module.

**Kết quả cần có:** Thống nhất ranh giới trách nhiệm TAXACC – SYNC – TNCN trước khi sửa chi tiết các luồng.

## Đợt 2 – Sửa và chuẩn hóa luồng nghiệp vụ TNCN

**Mục tiêu:** Đảm bảo các luồng nghiệp vụ TNCN phản ánh đúng kiến trúc mới và không làm thay đổi nghiệp vụ hiện hành nếu chưa có quyết định.

Các nội dung cần rà soát:
- Luồng đồng bộ TNCN tự động.
- Luồng người dùng yêu cầu đồng bộ thủ công.
- Luồng đồng bộ danh sách chứng từ và lấy bổ sung dữ liệu/XML/PDF (nếu thuộc phạm vi hỗ trợ thực tế).
- Luồng xử lý khi chưa có phiên đăng nhập, phiên hết hạn hoặc người dùng đăng xuất CQT.
- Luồng bật/tắt cấu hình đồng bộ, thay đổi ngày bắt đầu và đồng bộ bù.
- Luồng xử lý khi tạm dừng, chạy lại, retry hoặc có nhiều yêu cầu đồng bộ trùng nhau.
- Luồng phân biệt trạng thái pháp lý của chứng từ, trạng thái tài nguyên dữ liệu và trạng thái xử lý đồng bộ.
- Luồng xử lý kết quả thành công, thất bại, thành công một phần và dữ liệu không lấy được từ CQT.

**Các điểm cần xác nhận trước khi chốt:**
- TNCN có đồng bộ tự động trong phạm vi v2 hay không.
- Quy tắc chia khoảng thời gian đồng bộ và giới hạn mỗi lần đồng bộ.
- Cách xử lý job đang chạy hoặc đang chờ khi người dùng tắt cấu hình/đăng xuất.
- Quy tắc tiếp tục đồng bộ khi bật lại cấu hình.
- Cách xử lý quota/giới hạn sử dụng riêng cho TNCN, nếu có.

**Kết quả cần có:** Bộ luồng nghiệp vụ TNCN đã thống nhất, làm cơ sở cập nhật BRD và FS.

## Đợt 3 – Hoàn thiện hợp đồng tích hợp, xử lý lỗi và tiêu chí nghiệm thu

**Mục tiêu:** Bổ sung đủ thông tin để Dev, QA và các module liên quan có thể triển khai, tích hợp và kiểm thử nhất quán.

Các nội dung cần sửa:
- Định nghĩa đầu vào/đầu ra giữa TNCN và SYNC khi tạo yêu cầu đồng bộ.
- Định nghĩa dữ liệu TAXACC cung cấp cho SYNC: tài khoản đủ điều kiện, cấu hình luồng, ngày bắt đầu và phiên đăng nhập hợp lệ.
- Định nghĩa cơ chế thông báo thay đổi cấu hình từ TAXACC sang SYNC.
- Định nghĩa mã lỗi, trạng thái job, trạng thái từng chứng từ và cách trả kết quả về TNCN.
- Định nghĩa cơ chế chống tạo job trùng, chống xử lý dữ liệu trùng và bảo toàn dữ liệu người dùng.
- Định nghĩa retry, timeout, phục hồi khi một module tạm thời không hoạt động và cơ chế đối soát khi thông báo giữa các module thất bại.
- Bổ sung yêu cầu phân quyền, ghi log, bảo mật phiên đăng nhập và giới hạn truy cập dữ liệu.
- Bổ sung yêu cầu phi chức năng và tiêu chí nghiệm thu/kiểm thử cho các luồng TNCN tích hợp SYNC.

**Kết quả cần có:** BRD/FS hoàn chỉnh ở mức đủ rõ để Dev triển khai và QA xây dựng test case.

## Nguyên tắc thực hiện

1. Tài liệu GitHub trong repository `Tuyetpa04/ABC171126`, thư mục `msmi2.0`, là nguồn gốc để rà soát và cập nhật.
2. DOC-v2.0, HDSD v1 và tài liệu frontend as-is được dùng để bổ sung, đối chiếu; không tự động xem nội dung trong các tài liệu này là quyết định cuối cùng.
3. Không tự suy diễn nghiệp vụ mới. Mọi nội dung chưa có căn cứ phải được đánh dấu **Cần xác nhận**.
4. Mỗi đợt thực hiện theo trình tự: phân tích vấn đề → đề xuất nội dung sửa → thống nhất → cập nhật GitHub.
5. Chỉ chuyển sang đợt tiếp theo khi các điểm phụ thuộc quan trọng của đợt trước đã được thống nhất.
