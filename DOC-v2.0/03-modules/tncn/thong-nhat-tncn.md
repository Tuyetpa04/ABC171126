# Kế hoạch thống nhất 3 đợt sửa tài liệu TNCN – TAXACC – SYNC

> **Mục đích:** Thống nhất trình tự rà soát và cập nhật bộ tài liệu khi chuyển trách nhiệm đồng bộ dữ liệu từ TAXACC sang module SYNC. Nội dung dưới đây là kế hoạch sửa tài liệu, không mặc định thay thế các quyết định nghiệp vụ chưa được xác nhận.

## Đợt 1 – Sửa kiến trúc và phân định trách nhiệm module

**Mục tiêu:** Làm rõ trách nhiệm của TNCN, TAXACC và SYNC để các tài liệu không còn mô tả chồng chéo hoặc mâu thuẫn.

### Checklist vấn đề và nội dung thống nhất

- ~~1. Phân định vai trò TAXACC, SYNC và TNCN trong yêu cầu đồng bộ TNCN.~~
  - **Đã thống nhất:** TNCN chịu trách nhiệm nghiệp vụ và khởi tạo yêu cầu đồng bộ; TAXACC cung cấp phiên đăng nhập và cấu hình luồng; SYNC tiếp nhận, thực thi và quản lý tiến trình đồng bộ.

- ~~2. TNCN có sử dụng SYNC làm module thực thi đồng bộ không?~~
  - **Đã thống nhất:** TNCN gửi yêu cầu đồng bộ sang SYNC; SYNC là module thực thi và quản lý việc đồng bộ dữ liệu TNCN. TAXACC không trực tiếp điều phối hoặc thực hiện đồng bộ TNCN.

- ~~3. TNCN có pipeline riêng trong SYNC không?~~
  - **Đã thống nhất:** TNCN có pipeline riêng trong SYNC, tách biệt với pipeline đồng bộ hóa đơn của INVOIC. Có thể tái sử dụng các cơ chế nền dùng chung của SYNC như quản lý job, retry, trạng thái và checkpoint; các quy tắc nghiệp vụ, dữ liệu và xử lý đặc thù phải được định nghĩa riêng cho TNCN.

- **4. Ai chịu trách nhiệm khởi tạo yêu cầu đồng bộ TNCN?**
  - Trạng thái: Đã được xác định trong nguyên tắc phân vai ở mục 1; cần cụ thể hóa theo từng luồng nghiệp vụ ở bước rà soát tiếp theo.

- ~~5. Ai quản lý lịch sử, trạng thái và tiến độ đồng bộ TNCN?~~
  - **Đã thống nhất:** SYNC quản lý trạng thái và tiến độ xử lý job/chunk; TNCN tiếp nhận kết quả từ SYNC để hiển thị và phục vụ nghiệp vụ. Lịch sử đồng bộ kỹ thuật thuộc SYNC. TNCN không có lịch sử thao tác nghiệp vụ của người dùng.

- ~~6. Ai sở hữu và ghi dữ liệu vào Kho chứng từ?~~
  - **Đã thống nhất:** SYNC ghi dữ liệu nguồn lấy từ CQT vào Kho chứng từ theo phạm vi được phân quyền. TNCN quản lý dữ liệu nghiệp vụ do TNCN tạo ra hoặc người dùng tải lên. Khi đồng bộ lại, SYNC không được ghi đè dữ liệu do người dùng tạo/tải lên.

- ~~7. Ai xử lý yêu cầu bổ sung XML/tài liệu còn thiếu?~~
  - **Đã thống nhất:** TNCN xác định nhu cầu nghiệp vụ và khởi tạo yêu cầu bổ sung XML/tài liệu. SYNC tiếp nhận và thực thi yêu cầu thông qua pipeline TNCN, quản lý job, tiến độ và kết quả. SYNC ghi tài nguyên nguồn lấy được từ CQT vào Kho chứng từ theo nguyên tắc đã thống nhất ở mục 6. TNCN tiếp nhận kết quả để cập nhật trạng thái tài nguyên và hiển thị cho người dùng.

- ~~8. TAXACC cung cấp phiên đăng nhập và cấu hình luồng cho SYNC như thế nào khi áp dụng TNCN?~~
  - **Đã thống nhất:** TAXACC là nguồn cung cấp thông tin phiên đăng nhập CQT hợp lệ và cấu hình luồng TNCN cho SYNC. SYNC lấy thông tin phiên và cấu hình từ TAXACC để thực thi pipeline TNCN; không tự quản lý thông tin xác thực tài khoản CQT. Khi cấu hình luồng thay đổi, TAXACC thông báo cho SYNC để xử lý theo cấu hình mới. Khi phiên đăng nhập hết hạn hoặc không hợp lệ, SYNC xử lý job theo cơ chế chờ phiên đã định nghĩa trong SYNC; TAXACC chịu trách nhiệm đăng nhập lại và cung cấp phiên hợp lệ.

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

### Các vấn đề đã thống nhất trong Đợt 2

- ~~9. TNCN có đồng bộ tự động trong phạm vi mSMI v2.0 không?~~
  - **Đã thống nhất:** Đưa đồng bộ tự động TNCN vào phạm vi v2.0. Admin/Agent bật hoặc tắt luồng TNCN và cấu hình ngày bắt đầu tại TAXACC. SYNC lấy cấu hình từ TAXACC, tự động lập lịch và thực thi đồng bộ bằng pipeline TNCN riêng. Khi bật luồng lần đầu hoặc lùi ngày bắt đầu, TAXACC thông báo để SYNC xem xét tạo job bù. Khi luồng bị tắt, SYNC không tạo job tự động mới cho luồng đó. Lịch chạy cụ thể, quy tắc checkpoint và cách xử lý job đang chạy khi tắt luồng sẽ được thống nhất riêng.

- ~~10. Quy tắc lịch chạy và checkpoint đồng bộ tự động TNCN được quản lý như thế nào?~~
  - **Đã thống nhất:** SYNC quản lý lịch chạy và checkpoint của pipeline đồng bộ tự động TNCN. Lần đồng bộ đầu tiên căn cứ vào ngày bắt đầu được cấu hình tại TAXACC; các lần tiếp theo tiếp tục dựa trên checkpoint do SYNC quản lý. Checkpoint TNCN được quản lý riêng theo từng tài khoản và luồng TNCN, độc lập với checkpoint của pipeline hóa đơn INVOIC. Khi bật luồng lần đầu hoặc lùi ngày bắt đầu, SYNC xem xét tạo job đồng bộ bù cho khoảng thời gian cần bổ sung mà không làm mất checkpoint hiện có. Quy tắc cập nhật checkpoint phải bảo đảm khoảng thời gian tương ứng đã được xử lý thành công; cách xử lý trường hợp thành công một phần cần được thống nhất riêng.

**Các điểm cần xác nhận trước khi chốt:**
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
