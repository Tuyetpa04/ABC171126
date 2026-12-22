# DOC-07 — Tiêu chí Nghiệm thu Phân hệ Đồng bộ Dữ liệu (SYNC)

| Phiên bản | Ngày | Tác giả | Trạng thái |
|---|---|---|---|
| 0.1 | 2026-12-08 | BA | Draft — tách từ BRD-SYNC / FS-SYNC |

> **Tiêu chuẩn tham khảo:** Tiêu chí chấp nhận theo từng FR, sẵn sàng chuyển thành kịch bản kiểm thử BDD  
> **Phân hệ:** `SYNC` — Đồng bộ dữ liệu từ cơ quan thuế  
> **Nguồn:** Các mục “Tiêu chí chấp nhận” trong từng FR của `FS-SYNC.md`.

---

## 1. Danh mục Tiêu chí Nghiệm thu

| FR ID | Tên yêu cầu | Tiêu chí chấp nhận theo FS nguồn |
|---|---|---|
| SYNC-FR-001 | SYNC-FR-001: Tiếp nhận yêu cầu đồng bộ thủ công | **AC\-01:** Yêu cầu hợp lệ → tạo job và trả mã tham chiếu mà không chờ đồng bộ xong\.<br>**AC\-0****2****:** Yêu cầu trùng job đang chạy hoặc đang chờ → bị chặn kèm mã job hiện có\. Luồng đang có job khác \(không trùng\) → job được xếp hàng\.<br>**AC\-0****3****:** Tham số thiếu hoặc sai kiểu → bị từ chối, không tạo job\.<br>**AC\-0****4****:** Mỗi yêu cầu được ghi thành một trigger\./ |
| SYNC-FR-002 | SYNC-FR-002: Tiếp nhận yêu cầu đồng bộ tự động | **AC\-01:** Yêu cầu tự động được ghi với phương thức Tự động\.<br>**AC\-02:** Luồng đang có job chạy hoặc đang chờ thì lượt tự động bị bỏ, không tạo job\.<br>**AC\-03:** Yêu cầu trùng không tạo job thứ hai\./ |
| SYNC-FR-003 | SYNC-FR-003: Đồng bộ danh sách và chi tiết hóa đơn | **AC-01:** Đồng bộ lại cùng khoảng ngày không tạo hóa đơn trùng\.<br>**AC-02:** Đồng bộ lại không làm mất hoặc thay đổi nhãn, ghi chú, tệp đính kèm và dữ liệu người dùng/nghiệp vụ khác do INVOIC quản lý; ngày kê khai xử lý theo SYNC-BR-026; `hide_status` không bị SYNC thay đổi\.<br>**AC-03:** Chunk xong là kết quả chunk đó hiển thị cho bên đọc ngay, không chờ chunk khác\.<br>**AC-04:** Lỗi một chunk không làm mất kết quả chunk khác; `last_sync_date` không nhảy qua chunk lỗi\.<br>**AC-05:** Đồng bộ thủ công không cập nhật `last_sync_date`\.<br>**AC-06:** Kết thúc job có số hóa đơn thiếu chi tiết, thiếu XML, không tải được\.<br>**AC-07:** Mỗi hóa đơn chỉ tính hạn mức một lần; hết hạn mức thì dừng phần chưa tải, giữ phần đã tải\.<br>**AC-08:** Hóa đơn thường và MTT cùng pipeline, phân biệt bằng tham số loại hóa đơn\.<br>**AC-09:** Khi dữ liệu nguồn có thông tin hóa đơn liên quan, SYNC lưu thông tin định danh và quan hệ tương ứng\.<br>**AC-10:** Khi hóa đơn liên quan chưa tồn tại, SYNC vẫn lưu thông tin quan hệ để đối chiếu sau khi hóa đơn liên quan được đồng bộ\.<br>**AC-11:** SYNC xác định và lưu ngày kê khai theo căn cứ/cấu hình được cung cấp\.<br>**AC-12:** Đồng bộ lại không làm thay đổi `hide_status`; trường này do INVOIC quản lý\./ |
| SYNC-FR-004 | SYNC-FR-004: Đồng bộ bổ sung dữ liệu hóa đơn | **AC\-01:** Job bổ sung có ưu tiên cao hơn job thủ công và tự động trong hàng đợi\.<br>**AC\-02:** Trạng thái tra cứu được theo từng hóa đơn trong tập yêu cầu\.<br>**AC\-03:** Không ghi đè dữ liệu người dùng và tệp đính kèm, gồm PDF nhà cung cấp người dùng cập nhật\.<br>**AC\-04:** SYNC không tự lấy PDF từ nhà cung cấp\.<br>**AC\-05:** Lỗi phiên CQT thể hiện bằng trạng thái Chờ phiên để INVOIC hiển thị hướng dẫn\./ |
| SYNC-FR-005 | SYNC-FR-005: Đồng bộ dữ liệu thông báo 04/SS | **AC\-01:** SYNC lưu mọi thông báo lấy về\.<br>**AC\-02:** Đồng bộ lại cùng khoảng thời gian không tạo thông báo trùng\.<br>**AC\-03:** XML gốc của mỗi thông báo lưu nguyên vẹn và truy xuất được\.<br>**AC\-04:** Lỗi một thông báo không làm mất các thông báo khác\.<br>**AC\-05:** Sau lưu, event 04/SS được phát cho TBSS\.<br>**AC\-06:** 04/SS tự động chỉ chạy sau khi job hóa đơn hoàn tất hoặc hoàn tất một phần\./ |
| SYNC-FR-006 | SYNC-FR-006: Quản lý cấu hình đồng bộ theo đối tượng | **AC\-01:** Mỗi đối tượng có cấu hình độc lập\.<br>**AC\-02:** Chỉ Admin SYNC xem và sửa cấu hình\.<br>**AC\-03:** Đủ tham số bắt buộc mới lưu được\.<br>**AC\-04:** Tắt Bật đồng bộ tự động thì không phát sinh job tự động cho đối tượng đó\.<br>**AC\-05:** Sửa cấu hình không làm thay đổi cấu hình luồng của tài khoản trên TAXACC\.<br>**AC\-06:** Sửa cấu hình không hủy job đang chạy\./ |
| SYNC-FR-007 | SYNC-FR-007: Lập lịch và khởi tạo job đồng bộ tự động | **AC\-01:** Thời gian chạy và chu kỳ lấy từ cấu hình của đối tượng, không lấy từ tài khoản CQT\.<br>**AC\-02:** Chỉ xử lý luồng đang bật; tài khoản ẩn vẫn được đồng bộ nếu đủ điều kiện\.<br>**AC\-03:** Lần tự động đầu tiên lấy từ ngày bắt đầu của luồng; lần sau theo `last_sync_date` trừ cửa sổ quét lùi\.<br>**AC\-04:** 04/SS tự động chỉ phát sinh sau khi job hóa đơn hoàn tất hoặc hoàn tất một phần\.<br>**AC\-05:** Tài khoản đang có phiên chạy thì bỏ lượt\./ |
| SYNC-FR-008 | SYNC-FR-008: Bù đồng bộ khi thay đổi cấu hình | **AC\-01:** Lùi ngày bắt đầu về trước mốc đã xử lý thì phát sinh job bù cho khoảng được bổ sung\.<br>**AC\-0****2****:** SYNC không sửa cấu hình của TAXACC\.<br>**AC\-03:** Job bù được ghi nhận với phương thức Thủ công và được đưa vào hàng đợi theo chính sách của FR\-001\.<br>**AC\-04:** Khi luồng đang có job chạy hoặc đang chờ, job bù vẫn được giữ trong hàng đợi, không bị bỏ lượt như job tự động\.<br>**AC\-05:** Khi luồng khả dụng, job bù được lấy ra xử lý theo thứ tự ưu tiên của hàng đợi thủ công; khoảng ngày cần bù được giữ nguyên\. |
| SYNC-FR-009 | SYNC-FR-009: Tra cứu lịch sử và nhật ký đồng bộ | **AC\-01:** Lọc theo tài khoản, đối tượng, phương thức \(tự động/thủ công\), từ ngày, đến ngày\.<br>**AC\-02:** Mỗi yêu cầu là một trigger; kết quả ở cấp chunk và pha\.<br>**AC\-03:** Không kết luận trigger thành công chỉ vì một chunk thành công\.<br>**AC\-04:** Admin SYNC xem toàn hệ thống; Agent, kế toán viên chỉ xem tài khoản được gán\.<br>**AC\-05:** Mỗi lỗi hiển thị mã, nhóm, nguyên nhân, chunk/pha\.<br>**AC\-06:** Nhật ký không chứa mật khẩu, token\.<br>**AC\-07:** Đổi bộ lọc hoặc phân trang không tạo job mới\./ |

---

## 2. Nguyên tắc truy vết

- Mỗi nhóm tiêu chí được giữ theo đúng FR tương ứng trong DOC-06.
- Các mã AC-01, AC-02… bên trong từng FR được giữ nguyên theo FS nguồn; chưa đánh lại thành mã AC toàn cục để tránh thay đổi mã tham chiếu hiện có.
- Các tiêu chí còn thiếu hoặc cần dữ liệu kiểm thử cụ thể sẽ được xác định trong bước rà soát/chuẩn hóa tiếp theo, không tự bổ sung trong bước tách tài liệu.
