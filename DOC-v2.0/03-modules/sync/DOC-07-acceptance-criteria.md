# DOC-07 — Tiêu chí Nghiệm thu Phân hệ Đồng bộ Dữ liệu (SYNC)

| **Phiên bản** | **Ngày**   | **Tác giả** | **Trạng thái** |
| ------------- | ---------- | ----------- | -------------- |
| 0.1           | 2026-12-25 | BA          | Draft          |

> **Tiêu chuẩn tham khảo:** Gherkin BDD (Given / When / Then)  
> **Phân hệ:** `SYNC` — Đồng bộ dữ liệu từ cơ quan thuế  

---

## 1. Danh mục Tiêu chí Chấp nhận

| AC ID | FR ID | Tên Kịch bản Nghiệm thu | Mức ưu tiên |
|:---:|:---:|---|:---:|
| **SYNC-AC-001** | SYNC-FR-001 | Tiếp nhận yêu cầu đồng bộ thủ công | Must |
| **SYNC-AC-002** | SYNC-FR-002 | Tiếp nhận yêu cầu đồng bộ tự động | Must |
| **SYNC-AC-003** | SYNC-FR-003 | Đồng bộ danh sách và thông tin hóa đơn | Must |
| **SYNC-AC-004** | SYNC-FR-004 | Đồng bộ chi tiết và XML hóa đơn theo pipeline | Must |
| **SYNC-AC-005** | SYNC-FR-005 | Đồng bộ bổ sung dữ liệu hóa đơn | Must |
| **SYNC-AC-011** | SYNC-FR-011 | Đồng bộ danh sách chứng từ TNCN | Must |
| **SYNC-AC-012** | SYNC-FR-012 | Đồng bộ chi tiết/XML chứng từ TNCN | Must |
| **SYNC-AC-013** | SYNC-FR-013 | Đồng bộ bổ sung chứng từ TNCN theo nhu cầu | Must |
| **SYNC-AC-006** | SYNC-FR-006 | Đồng bộ dữ liệu thông báo 04/SS | Must |
| **SYNC-AC-007** | SYNC-FR-007 | Quản lý cấu hình đồng bộ theo đối tượng | Must |
| **SYNC-AC-008** | SYNC-FR-008 | Lập lịch và khởi tạo yêu cầu đồng bộ tự động | Must |
| **SYNC-AC-009** | SYNC-FR-009 | Bù đồng bộ khi thay đổi cấu hình luồng | Should |
| **SYNC-AC-010** | SYNC-FR-010 | Tra cứu lịch sử và nhật ký đồng bộ | Must |

---

## 2. Kịch bản Gherkin Chi tiết

### SYNC-AC-001: Tiếp nhận yêu cầu đồng bộ thủ công (SYNC-FR-001)

~~~gherkin
Feature: Tiếp nhận yêu cầu đồng bộ thủ công

  Scenario: Tiếp nhận yêu cầu thủ công hợp lệ
    Given module nghiệp vụ gửi yêu cầu có tài khoản, flow và tham số bắt buộc hợp lệ
    When SYNC tiếp nhận yêu cầu
    Then SYNC tạo một job ở trạng thái Đã tiếp nhận
    And phản hồi chứa mã job và trạng thái tiếp nhận
    And phản hồi được trả về mà không chờ Worker hoàn tất đồng bộ
    And trigger của job được ghi nhận với phương thức Thủ công

  Scenario: Chặn yêu cầu trùng với job đang chạy
    Given đã có job cùng tài khoản, flow và khoảng ngày ở trạng thái Đang chạy
    When SYNC tiếp nhận yêu cầu thủ công có cùng tài khoản, flow và khoảng ngày
    Then SYNC không tạo job mới
    And phản hồi cho biết yêu cầu bị trùng và trả mã job hiện có

  Scenario: Chặn yêu cầu trùng với job đang chờ
    Given đã có job cùng tài khoản, flow và khoảng ngày đang chờ trong hàng đợi
    When SYNC tiếp nhận yêu cầu thủ công có cùng tài khoản, flow và khoảng ngày
    Then SYNC không tạo job mới
    And phản hồi cho biết yêu cầu bị trùng và trả mã job hiện có

  Scenario: Xếp hàng yêu cầu không trùng khi luồng đang bận
    Given một job của cùng luồng đang chạy hoặc đang chờ
    And yêu cầu mới có tham số không trùng với job hiện có
    When SYNC tiếp nhận yêu cầu mới
    Then SYNC tạo job mới và đưa vào hàng đợi theo chính sách ưu tiên
    And job mới không được thực thi đồng thời với job đang chạy của cùng luồng

  Scenario: Từ chối yêu cầu thiếu hoặc sai kiểu tham số
    Given yêu cầu thiếu tham số bắt buộc hoặc có tham số sai kiểu dữ liệu
    When SYNC kiểm tra yêu cầu
    Then SYNC từ chối yêu cầu
    And phản hồi nêu tham số không hợp lệ
    And không tạo job và không ghi nhận trigger của job

  Scenario: Ghi nhận từng yêu cầu thành một trigger
    Given module nghiệp vụ gửi một yêu cầu hợp lệ
    When SYNC tạo job
    Then lịch sử có một trigger gắn với job vừa tạo
    And trigger ghi nhận phương thức Thủ công
~~~

### SYNC-AC-002: Tiếp nhận yêu cầu đồng bộ tự động (SYNC-FR-002)

~~~gherkin
Feature: Tiếp nhận yêu cầu đồng bộ tự động

  Scenario: Ghi nhận job tự động với đúng phương thức
    Given Scheduler hoặc tác nhân tự động gửi yêu cầu có tham số kỹ thuật hợp lệ
    When SYNC tiếp nhận yêu cầu
    Then SYNC tạo job và đưa vào hàng đợi
    And trigger của job được ghi nhận với phương thức Tự động

  Scenario: Bỏ lượt tự động khi luồng đang có job chạy
    Given cùng tài khoản và flow đang có job ở trạng thái Đang chạy
    When SYNC tiếp nhận yêu cầu tự động cho luồng đó
    Then SYNC không tạo job mới
    And lượt tự động bị bỏ được ghi nhận trong log

  Scenario: Bỏ lượt tự động khi luồng đang có job chờ
    Given cùng tài khoản và flow đang có job ở trạng thái Đã tiếp nhận
    When SYNC tiếp nhận yêu cầu tự động cho luồng đó
    Then SYNC không tạo job mới
    And lượt tự động bị bỏ được ghi nhận trong log

  Scenario: Không tạo job thứ hai cho yêu cầu tự động trùng
    Given đã có job cùng tài khoản, flow và khoảng ngày đang chạy hoặc đang chờ
    When SYNC tiếp nhận yêu cầu tự động trùng
    Then SYNC không tạo job thứ hai
    And kết quả bỏ qua yêu cầu được ghi nhận trong log

  Scenario: Từ chối yêu cầu tự động có tham số kỹ thuật không hợp lệ
    Given yêu cầu tự động thiếu tham số bắt buộc hoặc sai kiểu
    When SYNC kiểm tra yêu cầu
    Then SYNC từ chối yêu cầu
    And lỗi được ghi nhận trong log
    And không tạo job
~~~

### SYNC-AC-003: Đồng bộ danh sách và thông tin hóa đơn (SYNC-FR-003)

~~~gherkin
Feature: Đồng bộ danh sách và thông tin hóa đơn

  Scenario: Đồng bộ lại hóa đơn đã tồn tại
    Given dữ liệu nguồn có hóa đơn đã tồn tại với cùng bộ khóa định danh
    When SYNC đồng bộ lại khoảng ngày chứa hóa đơn đó
    Then SYNC không tạo thêm bản ghi hóa đơn trùng
    And chỉ cập nhật các trường thuộc phạm vi SYNC quản lý

  Scenario: Bảo toàn dữ liệu do INVOIC hoặc module khác quản lý
    Given hóa đơn đã có nhãn, ghi chú, tệp đính kèm và dữ liệu người dùng hoặc nghiệp vụ
    When SYNC đồng bộ lại hóa đơn đó
    Then các dữ liệu do module khác quản lý vẫn được giữ nguyên
    And hide_status không bị SYNC thay đổi

  Scenario: Công bố kết quả ngay khi một chunk hoàn tất
    Given job có nhiều chunk và chunk đầu tiên đã xử lý xong
    When chunk đầu tiên hoàn tất
    Then kết quả chunk đầu tiên được lưu và có thể được bên đọc truy vấn
    And không phải chờ các chunk còn lại hoàn tất mới đọc được kết quả chunk này

  Scenario: Tiếp tục xử lý chunk khác khi một chunk lỗi
    Given job có nhiều chunk
    And một chunk phát sinh lỗi xử lý
    When Worker tiếp tục xử lý job
    Then lỗi được ghi nhận cho chunk bị lỗi
    And các chunk khác vẫn được tiếp tục xử lý
    And kết quả của chunk thành công được giữ nguyên

  Scenario: Không cập nhật checkpoint vượt qua chunk lỗi
    Given các chunk được xử lý theo thứ tự
    And có chunk lỗi trước một hoặc nhiều chunk phía sau
    When SYNC cập nhật checkpoint tự động
    Then last_sync_date không vượt qua chunk lỗi
    And checkpoint chỉ phản ánh phạm vi chunk thành công liên tục

  Scenario: Không cập nhật last_sync_date đối với đồng bộ thủ công
    Given job đồng bộ được tiếp nhận với phương thức Thủ công
    When job xử lý thành công một hoặc nhiều chunk
    Then SYNC không cập nhật last_sync_date từ job thủ công

  Scenario: Chỉ tính hạn mức một lần cho mỗi hóa đơn mới
    Given dữ liệu nguồn chứa một hóa đơn chưa tồn tại theo bộ khóa định danh
    When SYNC ghi nhận hóa đơn đó
    Then hóa đơn mới được tính hạn mức một lần
    And các lần đồng bộ lại cùng hóa đơn không làm tính hạn mức thêm lần nữa

  Scenario: Xử lý hóa đơn thường và hóa đơn MTT theo cùng pipeline
    Given có yêu cầu đồng bộ hóa đơn thường và yêu cầu đồng bộ hóa đơn MTT
    When SYNC xử lý từng yêu cầu
    Then cả hai loại được xử lý qua pipeline hóa đơn
    And loại hóa đơn được xác định theo tham số loại hóa đơn của yêu cầu

  Scenario: Lưu thông tin định danh và quan hệ hóa đơn liên quan
    Given dữ liệu nguồn của hóa đơn có thông tin hóa đơn liên quan
    When SYNC đọc và chuẩn hóa dữ liệu nguồn
    Then SYNC lưu thông tin định danh của hóa đơn liên quan
    And SYNC lưu quan hệ tương ứng với hóa đơn đang đồng bộ

  Scenario: Lưu quan hệ khi hóa đơn liên quan chưa tồn tại
    Given dữ liệu nguồn có thông tin hóa đơn liên quan
    And hóa đơn liên quan chưa được đồng bộ vào hệ thống
    When SYNC xử lý hóa đơn hiện tại
    Then SYNC vẫn lưu thông tin định danh và quan hệ lấy được từ nguồn
    And thông tin quan hệ có thể được đối chiếu khi hóa đơn liên quan được đồng bộ sau

  Scenario: Gán ngày kê khai cho hóa đơn mới
    Given dữ liệu nguồn có hóa đơn chưa tồn tại theo bộ khóa định danh
    And có căn cứ hoặc cấu hình ngày kê khai được cung cấp
    And hóa đơn mới có dữ liệu của trường ngày được chọn làm căn cứ
    When SYNC ghi nhận hóa đơn mới
    Then SYNC xác định ngày kê khai theo căn cứ hoặc cấu hình được cung cấp
    And giá trị ngày kê khai được chuẩn hóa và lưu cùng bản ghi hóa đơn mới

  Scenario: Đồng bộ lại không ghi đè ngày kê khai đã có
    Given hóa đơn đã tồn tại và trường ngày kê khai đang có giá trị
    When SYNC đồng bộ lại hóa đơn đó
    Then ngày kê khai hiện có được giữ nguyên
    And SYNC không ghi đè ngày kê khai

  Scenario: Đồng bộ lại không bổ sung ngày kê khai đang trống
    Given hóa đơn đã tồn tại và trường ngày kê khai đang trống
    When SYNC đồng bộ lại hóa đơn đó
    Then trường ngày kê khai vẫn trống
    And SYNC không gán, không bổ sung và không khôi phục ngày kê khai

  Scenario: Hóa đơn mới thiếu trường ngày căn cứ
    Given dữ liệu nguồn có hóa đơn chưa tồn tại theo bộ khóa định danh
    And cấu hình chọn một trường ngày làm căn cứ ngày kê khai
    And hóa đơn mới không có dữ liệu của trường ngày đó
    When SYNC ghi nhận hóa đơn mới
    Then SYNC không thay bằng trường ngày còn lại
    And SYNC không tự suy đoán ngày kê khai

  Scenario: Từ chối riêng hóa đơn thiếu thông tin định danh bắt buộc
    Given dữ liệu danh sách có một hóa đơn thiếu MST người bán hoặc số hóa đơn
    When SYNC phân tích dữ liệu hóa đơn
    Then hóa đơn thiếu thông tin định danh bị từ chối và ghi log lỗi
    And các hóa đơn hợp lệ khác trong chunk vẫn được xử lý

  Scenario: Dừng phần chưa tải khi hết hạn mức
    Given job đã tải và lưu được một phần dữ liệu hóa đơn
    And CQT trả lỗi hết hạn mức QUOTA_EXCEEDED
    When SYNC xử lý lỗi hết hạn mức
    Then SYNC dừng phần dữ liệu chưa tải
    And dữ liệu đã tải được giữ nguyên
    And job không tự động thử lại theo chính sách hết hạn mức

  Scenario: Đưa job về trạng thái Chờ phiên khi phiên CQT hết hạn
    Given job đang xử lý và phiên CQT hết hạn
    When SYNC nhận diện lỗi phiên
    Then job chuyển sang trạng thái Chờ phiên
    And dữ liệu đã xử lý trước đó được giữ nguyên

  Scenario: Xử lý giới hạn truy cập CQT
    Given CQT trả lỗi giới hạn truy cập LIMIT
    When SYNC xử lý lỗi
    Then job chờ theo thời gian do CQT trả về
    And nếu CQT không trả thời gian chờ thì áp dụng tham số cấu hình của Admin SYNC

  Scenario: Tổng hợp kết quả khi job kết thúc
    Given job đã xử lý xong các chunk hoặc dừng theo trạng thái kết thúc
    When SYNC tổng hợp kết quả job
    Then kết quả thể hiện số hóa đơn thiếu chi tiết, thiếu XML và không tải được
    And trạng thái tổng hợp phản ánh kết quả các chunk và pha đã thực hiện
~~~

### SYNC-AC-004: Đồng bộ chi tiết và XML hóa đơn theo pipeline (SYNC-FR-004)

~~~gherkin
Feature: Đồng bộ chi tiết và XML hóa đơn theo pipeline

  Scenario: Ghi nhận trạng thái riêng cho chi tiết và XML
    Given một hóa đơn cần đồng bộ chi tiết và XML
    When SYNC xử lý hai loại tài nguyên
    Then trạng thái tải chi tiết được ghi nhận độc lập
    And trạng thái tải XML được ghi nhận độc lập

  Scenario: Ghi nhận hóa đơn thiếu chi tiết sau khi job kết thúc
    Given CQT không cung cấp được dữ liệu chi tiết cho một hóa đơn
    When job hoàn tất xử lý
    Then hóa đơn được thống kê trong số lượng thiếu chi tiết
    And kết quả không bị gộp nhầm với trạng thái thiếu XML

  Scenario: Ghi nhận hóa đơn thiếu XML sau khi job kết thúc
    Given CQT không cung cấp được XML cho một hóa đơn
    When job hoàn tất xử lý
    Then hóa đơn được thống kê trong số lượng thiếu XML
    And kết quả không bị gộp nhầm với trạng thái thiếu chi tiết

  Scenario: Ghi nhận hóa đơn không tải được
    Given quá trình tải tài nguyên của một hóa đơn phát sinh lỗi
    When job kết thúc
    Then hóa đơn được ghi nhận trong thống kê không tải được
    And thông tin lỗi được lưu để tra cứu

  Scenario: Dừng phần chưa tải khi hết hạn mức
    Given job đã tải được một phần chi tiết hoặc XML
    And CQT trả lỗi QUOTA_EXCEEDED
    When SYNC xử lý lỗi
    Then phần dữ liệu đã tải được giữ nguyên
    And phần chưa tải được dừng
    And job không tự động thử lại do lỗi hết hạn mức

  Scenario: Không ghi đè dữ liệu người dùng và PDF nhà cung cấp
    Given hóa đơn đã có dữ liệu người dùng, tệp đính kèm hoặc PDF nhà cung cấp do người dùng cập nhật
    When SYNC tải hoặc đồng bộ lại chi tiết hoặc XML
    Then dữ liệu người dùng và tệp đính kèm được giữ nguyên
    And PDF nhà cung cấp không bị thay thế bởi dữ liệu do SYNC tải
    And hide_status không bị SYNC thay đổi
~~~

### SYNC-AC-005: Đồng bộ bổ sung dữ liệu hóa đơn (SYNC-FR-005)

~~~gherkin
Feature: Đồng bộ bổ sung dữ liệu hóa đơn

  Scenario: Job bổ sung được ưu tiên cao nhất trong hàng đợi
    Given hàng đợi có job bổ sung, job thủ công thông thường và job tự động đang chờ
    When Worker chọn job tiếp theo
    Then job bổ sung được chọn theo mức ưu tiên cao nhất

  Scenario: Chỉ xử lý các hóa đơn thuộc tập khóa yêu cầu
    Given job bổ sung chứa một tập bộ khóa hóa đơn xác định
    When Worker xử lý job bổ sung
    Then SYNC chỉ xử lý các hóa đơn thuộc tập bộ khóa được gửi
    And không mở rộng tập khóa sang hóa đơn khác

  Scenario: Chỉ tải loại tài nguyên được yêu cầu
    Given job bổ sung yêu cầu tải chi tiết hoặc XML cho tập khóa hóa đơn
    When Worker xử lý từng hóa đơn trong tập khóa
    Then SYNC chỉ tải loại tài nguyên được yêu cầu
    And không tự chuyển yêu cầu sang loại tài nguyên khác

  Scenario: Cập nhật trạng thái riêng cho từng hóa đơn
    Given job bổ sung có nhiều hóa đơn trong tập khóa
    When Worker xử lý xong từng hóa đơn
    Then trạng thái từng hóa đơn được ghi nhận độc lập
    And trạng thái có thể tra cứu theo từng hóa đơn trong tập yêu cầu

  Scenario: Ghi nhận lỗi riêng của một hóa đơn và tiếp tục hóa đơn khác
    Given job bổ sung có nhiều hóa đơn
    And một hóa đơn phát sinh lỗi khi tải tài nguyên
    When Worker tiếp tục xử lý job
    Then hóa đơn lỗi được ghi nhận trạng thái thất bại kèm nguyên nhân
    And các hóa đơn còn lại vẫn được xử lý

  Scenario: Ghi nhận trường hợp CQT không có XML
    Given job bổ sung yêu cầu XML cho hóa đơn không có dữ liệu XML từ CQT
    When SYNC kiểm tra kết quả tải
    Then trạng thái hóa đơn được ghi nhận là không có tệp
    And trường hợp không có tệp không bị ghi nhận thành tải thành công hoặc lỗi tải thông thường

  Scenario: Đưa job về trạng thái Chờ phiên khi phiên CQT hết hạn
    Given job bổ sung đang xử lý và phiên CQT hết hạn
    When SYNC nhận diện lỗi phiên
    Then job chuyển sang trạng thái Chờ phiên
    And trạng thái được cung cấp để INVOIC hiển thị hướng dẫn phù hợp

  Scenario: Không ghi đè dữ liệu do module khác quản lý
    Given hóa đơn đã có dữ liệu người dùng, tệp đính kèm hoặc PDF nhà cung cấp do người dùng cập nhật
    When SYNC lưu dữ liệu bổ sung
    Then dữ liệu người dùng và tệp đính kèm được giữ nguyên
    And hide_status không bị SYNC thay đổi

  Scenario: Không tự tải PDF từ nhà cung cấp
    Given job bổ sung chỉ yêu cầu chi tiết hoặc XML từ CQT
    When SYNC thực hiện job
    Then SYNC không gửi yêu cầu tải PDF từ nhà cung cấp
    And PDF nhà cung cấp tiếp tục thuộc phạm vi xử lý của INVOIC

  Scenario: Ghi lịch sử và phát event sau khi lưu dữ liệu
    Given dữ liệu bổ sung của một hoặc nhiều hóa đơn đã được lưu
    When SYNC hoàn tất bước lưu
    Then lịch sử job ghi nhận kết quả xử lý
    And event được phát sau commit
~~~

### SYNC-AC-006: Đồng bộ dữ liệu thông báo 04/SS (SYNC-FR-006)

~~~gherkin
Feature: Đồng bộ dữ liệu thông báo 04/SS

  Scenario: Lưu các thông báo lấy được từ CQT
    Given CQT trả về danh sách thông báo 04/SS trong khoảng thời gian của job
    When SYNC xử lý danh sách thông báo
    Then từng thông báo lấy được được lưu vào vùng dữ liệu nguồn thuộc TBSS
    And kết quả job ghi nhận số thông báo nhận được

  Scenario: Không tạo thông báo trùng khi đồng bộ lại
    Given thông báo đã tồn tại với khóa MST người bán và mã thông báo
    When SYNC đồng bộ lại khoảng thời gian có thông báo đó
    Then SYNC không tạo bản ghi thông báo trùng

  Scenario: Lưu nguyên vẹn XML gốc và cho phép truy xuất
    Given CQT cung cấp XML của một thông báo 04/SS
    When SYNC lưu thông báo
    Then XML gốc được lưu nguyên vẹn
    And XML gốc có thể được truy xuất cùng thông báo

  Scenario: Tiếp tục xử lý khi XML của một thông báo lỗi
    Given danh sách có nhiều thông báo
    And XML của một thông báo bị lỗi hoặc không đọc được
    When SYNC xử lý danh sách
    Then lỗi được ghi nhận cho thông báo đó
    And các thông báo còn lại vẫn được xử lý

  Scenario: Đưa job về trạng thái Chờ phiên khi phiên CQT hết hạn
    Given job 04/SS đang xử lý và phiên CQT hết hạn
    When SYNC nhận diện lỗi phiên
    Then job chuyển sang trạng thái Chờ phiên

  Scenario: Thử lại khi CQT lỗi hoặc timeout
    Given CQT phát sinh lỗi kết nối tạm thời hoặc timeout
    When SYNC xử lý lỗi theo chính sách thử lại
    Then job được đưa vào cơ chế thử lại theo bảng chính sách lỗi
    And kết quả các thông báo đã lưu trước đó được giữ nguyên

  Scenario: Phát event cho TBSS sau khi lưu
    Given dữ liệu thông báo 04/SS đã được lưu thành công
    When giao dịch lưu dữ liệu được commit
    Then SYNC phát event 04/SS cho TBSS
    And event chỉ được phát sau commit

  Scenario: Chỉ khởi chạy 04/SS tự động sau khi job hóa đơn đạt điều kiện
    Given job hóa đơn của tài khoản chưa kết thúc
    When Scheduler kiểm tra điều kiện khởi tạo 04/SS
    Then chưa tạo yêu cầu 04/SS tự động
    When job hóa đơn chuyển sang Hoàn tất hoặc Hoàn tất một phần
    Then Scheduler mới tạo yêu cầu 04/SS tự động cho tài khoản
~~~

### SYNC-AC-007: Quản lý cấu hình đồng bộ theo đối tượng (SYNC-FR-007)

~~~gherkin
Feature: Quản lý cấu hình đồng bộ theo đối tượng

  Scenario: Lưu cấu hình độc lập theo từng đối tượng
    Given hệ thống có từ hai đối tượng đồng bộ trở lên
    When Admin SYNC lưu cấu hình cho một đối tượng
    Then cấu hình của đối tượng được lưu riêng
    And cấu hình của các đối tượng còn lại không bị thay đổi

  Scenario: Chỉ Admin SYNC được xem và sửa cấu hình
    Given người dùng không có vai trò Admin SYNC
    When người dùng truy cập chức năng xem hoặc sửa cấu hình
    Then hệ thống từ chối truy cập
    And người dùng không thể thay đổi dữ liệu cấu hình

  Scenario: Admin SYNC xem danh sách cấu hình
    Given người dùng có vai trò Admin SYNC
    When người dùng mở màn hình Cấu hình đồng bộ
    Then hệ thống hiển thị danh sách cấu hình hiện tại

  Scenario: Lưu cấu hình khi đủ tham số bắt buộc và hợp lệ
    Given Admin SYNC nhập đầy đủ đối tượng, trạng thái bật/tắt, chu kỳ, đơn vị, thời gian bắt đầu và cửa sổ quét lùi
    And các giá trị nhập đúng kiểu dữ liệu
    When Admin SYNC chọn Lưu
    Then hệ thống lưu cấu hình
    And cấu hình đã lưu được hiển thị khi mở lại màn hình

  Scenario: Từ chối lưu khi thiếu tham số bắt buộc
    Given Admin SYNC bỏ trống một hoặc nhiều tham số bắt buộc
    When Admin SYNC chọn Lưu
    Then hệ thống từ chối lưu
    And thông báo rõ tham số còn thiếu
    And cấu hình đã lưu trước đó không bị thay đổi

  Scenario: Không tạo job tự động khi tắt cấu hình đối tượng
    Given cấu hình của một đối tượng đang bật đồng bộ tự động
    When Admin SYNC lưu cấu hình với trạng thái tắt
    And Scheduler đến lượt lập lịch cho đối tượng đó
    Then Scheduler không tạo job tự động cho đối tượng

  Scenario: Không làm thay đổi cấu hình luồng thuộc TAXACC
    Given TAXACC đang lưu cờ bật luồng và ngày bắt đầu của tài khoản
    When Admin SYNC thay đổi cấu hình vận hành của đối tượng trong SYNC
    Then cờ bật luồng và ngày bắt đầu trên TAXACC vẫn giữ nguyên

  Scenario: Không hủy job đang chạy khi sửa cấu hình
    Given một job đang ở trạng thái Đang chạy
    When Admin SYNC lưu thay đổi cấu hình đối tượng
    Then job đang chạy tiếp tục theo trạng thái hiện tại
    And việc lưu cấu hình không hủy job đó

  Scenario: Không ghi nhận thay đổi khi đóng màn hình trước khi lưu
    Given Admin SYNC đã thay đổi giá trị trên màn hình nhưng chưa lưu
    When Admin SYNC đóng màn hình
    Then cấu hình đã lưu trước đó được giữ nguyên
    And các thay đổi chưa lưu không được ghi nhận
~~~

### SYNC-AC-008: Lập lịch và khởi tạo yêu cầu đồng bộ tự động (SYNC-FR-008)

~~~gherkin
Feature: Lập lịch và khởi tạo yêu cầu đồng bộ tự động

  Scenario: Lấy thời gian chạy và chu kỳ từ cấu hình đối tượng
    Given đối tượng có cấu hình thời gian bắt đầu chạy và chu kỳ đã lưu
    When Scheduler đến lượt lập lịch
    Then Scheduler sử dụng thời gian bắt đầu chạy và chu kỳ của đối tượng
    And không lấy thời gian chạy hoặc chu kỳ từ cấu hình tài khoản CQT

  Scenario: Chỉ lập lịch cho luồng đang bật
    Given danh sách tài khoản có luồng đang bật và luồng đang tắt
    When Scheduler lấy danh sách tài khoản đủ điều kiện
    Then yêu cầu tự động chỉ được tạo cho luồng đang bật
    And luồng đang tắt không phát sinh job

  Scenario: Vẫn xử lý tài khoản đang ẩn nếu luồng đủ điều kiện
    Given tài khoản đang ở trạng thái ẩn
    And tài khoản có phiên hợp lệ và luồng tương ứng đang bật
    When Scheduler lập lịch đồng bộ
    Then tài khoản vẫn được đưa vào danh sách xử lý

  Scenario: Xác định khoảng ngày cho lần đồng bộ tự động đầu tiên
    Given luồng chưa có last_sync_date
    And TAXACC cung cấp ngày bắt đầu của luồng
    When Scheduler xác định khoảng ngày đồng bộ lần đầu
    Then ngày bắt đầu của khoảng đồng bộ được lấy từ ngày bắt đầu của luồng

  Scenario: Xác định khoảng ngày cho các lần đồng bộ tiếp theo
    Given luồng đã có last_sync_date
    And đối tượng có cấu hình cửa sổ quét lùi
    When Scheduler xác định khoảng ngày đồng bộ tiếp theo
    Then mốc lấy dữ liệu được xác định từ last_sync_date lùi theo cửa sổ quét lùi
    And last_sync_date được xác định đúng theo tài khoản, luồng và pha

  Scenario: Chỉ khởi tạo 04/SS sau khi job hóa đơn hoàn tất hoặc hoàn tất một phần
    Given job hóa đơn của tài khoản chưa kết thúc
    When Scheduler kiểm tra điều kiện khởi tạo 04/SS
    Then chưa tạo yêu cầu 04/SS tự động
    When job hóa đơn chuyển sang Hoàn tất hoặc Hoàn tất một phần
    Then Scheduler mới tạo yêu cầu 04/SS tự động cho tài khoản

  Scenario: Bỏ lượt khi tài khoản đang có phiên chạy
    Given tài khoản đang có phiên chạy
    When Scheduler đến lượt lập lịch cho tài khoản đó
    Then Scheduler bỏ lượt hiện tại
    And không tạo job đồng bộ mới cho tài khoản trong lượt đó

  Scenario: Ghi nhận lỗi khi không lấy được dữ liệu từ TAXACC
    Given Scheduler không lấy được danh sách tài khoản hoặc cấu hình luồng từ TAXACC
    When Scheduler thực hiện lập lịch
    Then lỗi được ghi nhận
    And không tạo job cho dữ liệu không lấy được
    And Scheduler chờ lượt lập lịch tiếp theo để xử lý lại

  Scenario: Không tạo job khi tài khoản không có phiên hợp lệ
    Given tài khoản không có phiên CQT hợp lệ
    When Scheduler lập lịch đồng bộ cho tài khoản
    Then Scheduler không tạo job cho tài khoản đó
    And việc bỏ qua tài khoản được ghi nhận
~~~

### SYNC-AC-009: Bù đồng bộ khi thay đổi cấu hình luồng (SYNC-FR-009)

~~~gherkin
Feature: Bù đồng bộ khi thay đổi cấu hình luồng

  Scenario: Tạo job bù khi bật lại luồng đã tắt
    Given luồng của tài khoản được bật lại sau thời gian tắt
    And luồng có last_sync_date đã được ghi nhận
    When SYNC nhận thông báo thay đổi cấu hình đã lưu từ TAXACC
    Then SYNC xác định khoảng bù từ last_sync_date đến ngày hiện tại
    And tạo job bù cho khoảng dữ liệu được bổ sung

  Scenario: Tạo job bù khi lùi ngày bắt đầu về trước mốc đã xử lý
    Given ngày bắt đầu mới sớm hơn ngày bắt đầu cũ
    And hệ thống đã xử lý dữ liệu từ ngày bắt đầu cũ
    When SYNC nhận thông báo thay đổi cấu hình đã lưu từ TAXACC
    Then SYNC xác định khoảng bù từ ngày bắt đầu mới đến ngày ngay trước ngày bắt đầu cũ
    And tạo job bù cho khoảng ngày đó

  Scenario: Không tạo job bù khi thay đổi không mở rộng khoảng dữ liệu
    Given cấu hình mới không làm mở rộng khoảng dữ liệu cần đồng bộ
    When SYNC nhận thông báo thay đổi cấu hình đã lưu từ TAXACC
    Then SYNC không tạo job bù

  Scenario: Không thay đổi cấu hình do TAXACC sở hữu
    Given TAXACC đã lưu cấu hình luồng mới
    When SYNC tiếp nhận và xử lý thông báo thay đổi cấu hình
    Then SYNC chỉ đọc thông tin cấu hình được thông báo
    And không ghi sửa cờ bật luồng hoặc ngày bắt đầu trên TAXACC

  Scenario: Ghi nhận job bù với phương thức Thủ công
    Given thay đổi cấu hình tạo ra khoảng dữ liệu cần bù
    When SYNC tạo job bù
    Then trigger của job bù được ghi nhận với phương thức Thủ công
    And job áp dụng chính sách hàng đợi của yêu cầu thủ công

  Scenario: Giữ job bù trong hàng đợi khi luồng đang bận
    Given luồng đang có job chạy hoặc job chờ
    And có yêu cầu tạo job bù không trùng
    When SYNC tiếp nhận job bù
    Then job bù vẫn được giữ trong hàng đợi
    And job bù không bị bỏ lượt theo quy tắc dành cho job tự động

  Scenario: Xử lý job bù khi luồng khả dụng
    Given job bù đang chờ trong hàng đợi
    And luồng đã khả dụng để xử lý
    When Worker chọn job tiếp theo
    Then job bù được chọn theo thứ tự ưu tiên của hàng đợi thủ công
    And khoảng ngày bù được giữ nguyên như khi tạo job
~~~

### SYNC-AC-010: Tra cứu lịch sử và nhật ký đồng bộ (SYNC-FR-010)

~~~gherkin
Feature: Tra cứu lịch sử và nhật ký đồng bộ

  Scenario: Lọc lịch sử theo tài khoản, đối tượng và phương thức
    Given lịch sử có các trigger thuộc nhiều tài khoản, đối tượng và phương thức
    When người dùng chọn bộ lọc tài khoản, đối tượng và phương thức
    Then danh sách chỉ hiển thị các trigger thỏa mãn các điều kiện đã chọn

  Scenario: Lọc lịch sử theo khoảng thời gian
    Given lịch sử có trigger ở các thời điểm khác nhau
    When người dùng nhập Từ ngày và Đến ngày hợp lệ
    Then danh sách chỉ hiển thị trigger thuộc khoảng thời gian đã chọn

  Scenario: Từ chối khoảng thời gian lọc không hợp lệ
    Given Từ ngày lớn hơn Đến ngày
    When người dùng thực hiện tìm kiếm
    Then hệ thống không thực hiện truy vấn với khoảng thời gian không hợp lệ
    And thông báo điều kiện ngày không hợp lệ

  Scenario: Hiển thị từng yêu cầu dưới dạng một trigger
    Given có nhiều yêu cầu đồng bộ đã được tiếp nhận
    When người dùng mở danh sách lịch sử
    Then mỗi yêu cầu được thể hiện bằng một trigger tương ứng
    And các yêu cầu khác nhau không bị gộp thành một trigger

  Scenario: Hiển thị kết quả ở cấp chunk và pha
    Given trigger có nhiều chunk hoặc nhiều pha xử lý
    When người dùng mở chi tiết trigger
    Then hệ thống hiển thị kết quả theo từng chunk và pha
    And thông tin hiển thị gồm trạng thái, kết quả hoặc số lượng và nguyên nhân lỗi nếu có

  Scenario: Không kết luận trigger thành công khi chỉ một chunk thành công
    Given trigger có nhiều chunk và chỉ một phần chunk thành công
    When hệ thống tổng hợp trạng thái trigger
    Then trạng thái trigger phản ánh kết quả tổng thể của các chunk
    And không hiển thị trigger là Hoàn tất chỉ dựa trên một chunk thành công

  Scenario: Giới hạn lịch sử theo phạm vi tài khoản được gán
    Given người dùng là Agent hoặc kế toán viên chỉ được gán một số tài khoản
    When người dùng tra cứu lịch sử
    Then chỉ lịch sử thuộc các tài khoản được gán được hiển thị
    And lịch sử của tài khoản ngoài phạm vi không được trả về

  Scenario: Admin SYNC xem lịch sử toàn hệ thống
    Given người dùng có vai trò Admin SYNC
    When người dùng mở màn hình lịch sử
    Then người dùng có thể tra cứu lịch sử trên toàn hệ thống

  Scenario: Hiển thị thông tin lỗi có thể tra cứu
    Given một chunk hoặc pha phát sinh lỗi
    When người dùng mở chi tiết trigger
    Then lỗi hiển thị mã lỗi, nhóm lỗi, nguyên nhân và chunk hoặc pha liên quan

  Scenario: Không ghi thông tin xác thực vào nhật ký
    Given job sử dụng thông tin phiên hoặc token để kết nối CQT
    When SYNC ghi nhật ký xử lý
    Then nhật ký không chứa mật khẩu hoặc token

  Scenario: Đổi bộ lọc hoặc phân trang không tạo job đồng bộ
    Given người dùng đang xem danh sách lịch sử
    When người dùng thay đổi bộ lọc hoặc chuyển trang
    Then hệ thống chỉ tải lại dữ liệu lịch sử
    And không tạo trigger hoặc job đồng bộ mới

  Scenario: Hiển thị danh sách rỗng khi không có bản ghi phù hợp
    Given không có lịch sử thỏa mãn điều kiện lọc
    When người dùng thực hiện tìm kiếm
    Then hệ thống hiển thị danh sách rỗng

  Scenario: Thông báo và cho phép tải lại khi không tải được lịch sử
    Given dịch vụ truy vấn lịch sử phát sinh lỗi
    When người dùng mở hoặc tải lại danh sách lịch sử
    Then hệ thống hiển thị thông báo lỗi
    And cho phép người dùng thực hiện tải lại
~~~


### SYNC-AC-011: Đồng bộ danh sách chứng từ TNCN (SYNC-FR-011)

~~~gherkin
Feature: Đồng bộ danh sách chứng từ TNCN

  Scenario: Truy vấn danh sách theo tài khoản và khoảng thời gian
    Given TNCN gửi yêu cầu đồng bộ danh sách với tài khoản và khoảng thời gian hợp lệ
    When Worker SYNC thực hiện job
    Then SYNC truy vấn danh sách chứng từ TNCN từ CQT theo đúng tài khoản và khoảng thời gian
    And dữ liệu danh sách nhận được được ghi nhận trong vùng dữ liệu phục vụ TNCN

  Scenario: Xử lý danh sách có nhiều trang
    Given CQT trả về danh sách chứng từ TNCN có nhiều trang
    When SYNC xử lý kết quả truy vấn
    Then SYNC lấy và xử lý các trang theo thông tin phân trang của CQT
    And kết quả ghi nhận phản ánh dữ liệu các trang đã xử lý

  Scenario: Ghi nhận kết quả khi một trang hoặc pha phát sinh lỗi
    Given job đồng bộ danh sách đang xử lý nhiều trang
    And một trang phát sinh lỗi
    When SYNC xử lý lỗi
    Then lỗi được ghi nhận tại trang hoặc pha tương ứng
    And dữ liệu đã ghi nhận thành công không bị mất

  Scenario: Chờ phiên khi phiên CQT hết hạn
    Given job đồng bộ danh sách chứng từ TNCN đang chạy
    And phiên CQT hết hạn
    When SYNC nhận diện lỗi phiên
    Then job chuyển sang Chờ phiên
    And job chỉ tiếp tục khi TAXACC cung cấp phiên hợp lệ

  Scenario: Phát sự kiện sau khi dữ liệu danh sách được commit
    Given dữ liệu danh sách chứng từ TNCN đã được lưu thành công
    When giao dịch lưu dữ liệu được commit
    Then SYNC phát sự kiện theo cơ chế tích hợp
    And sự kiện không được phát trước commit
~~~

### SYNC-AC-012: Đồng bộ chi tiết/XML chứng từ TNCN (SYNC-FR-012)

~~~gherkin
Feature: Đồng bộ chi tiết/XML chứng từ TNCN

  Scenario: Chỉ tải loại tài nguyên được yêu cầu
    Given job yêu cầu tải chi tiết, XML hoặc cả hai cho tập chứng từ xác định
    When Worker SYNC xử lý job
    Then SYNC chỉ tải các loại tài nguyên được yêu cầu
    And không tải loại tài nguyên ngoài phạm vi job

  Scenario: Ghi nhận độc lập kết quả chi tiết và XML
    Given một chứng từ được yêu cầu tải cả chi tiết và XML
    When SYNC xử lý hai loại tài nguyên
    Then kết quả chi tiết và XML được ghi nhận độc lập
    And thành công của một loại tài nguyên không làm loại còn lại được đánh dấu thành công

  Scenario: Ghi nhận kết quả riêng theo từng chứng từ
    Given job có nhiều chứng từ thuộc phạm vi xử lý
    When SYNC tải chi tiết/XML cho từng chứng từ
    Then trạng thái và kết quả được ghi nhận riêng cho từng chứng từ
    And lỗi của một chứng từ không làm mất dữ liệu đã lưu thành công của chứng từ khác

  Scenario: Ghi nhận trường hợp CQT không cung cấp XML
    Given job yêu cầu XML cho một chứng từ mà CQT không cung cấp XML
    When SYNC xử lý kết quả từ CQT
    Then SYNC ghi nhận trạng thái không có XML
    And không ghi nhận là tải XML thành công

  Scenario: Chờ phiên khi phiên CQT hết hạn
    Given job chi tiết/XML chứng từ TNCN đang chạy
    And phiên CQT hết hạn
    When SYNC nhận diện lỗi phiên
    Then job chuyển sang Chờ phiên
    And job chỉ tiếp tục khi TAXACC cung cấp phiên hợp lệ
~~~

### SYNC-AC-013: Đồng bộ bổ sung chứng từ TNCN theo nhu cầu (SYNC-FR-013)

~~~gherkin
Feature: Đồng bộ bổ sung chứng từ TNCN theo nhu cầu

  Scenario: Chỉ xử lý các khóa chứng từ được yêu cầu
    Given TNCN gửi job bổ sung với tập khóa chứng từ xác định
    When Worker SYNC xử lý job
    Then SYNC chỉ xử lý các chứng từ thuộc tập khóa được gửi
    And không mở rộng tập khóa sang chứng từ khác

  Scenario: Chỉ tải loại tài nguyên được chỉ định
    Given job bổ sung yêu cầu chi tiết hoặc XML cho tập khóa chứng từ
    When Worker SYNC xử lý từng khóa
    Then SYNC chỉ tải loại tài nguyên được chỉ định
    And không truy vấn lại danh sách chứng từ

  Scenario: Ghi nhận riêng kết quả theo khóa và tài nguyên
    Given job bổ sung có nhiều khóa chứng từ
    When SYNC xử lý các khóa và loại tài nguyên được yêu cầu
    Then kết quả được ghi nhận riêng theo từng khóa và loại tài nguyên
    And lỗi của một khóa không làm mất kết quả thành công của khóa khác

  Scenario: Ghi nhận khóa chứng từ không xác định được
    Given tập khóa yêu cầu có một khóa không xác định được chứng từ tương ứng
    When SYNC xử lý job bổ sung
    Then SYNC ghi nhận kết quả riêng cho khóa không xác định được
    And không thay thế khóa đó bằng chứng từ khác

  Scenario: Chờ phiên khi phiên CQT hết hạn
    Given job bổ sung chứng từ TNCN đang chạy
    And phiên CQT hết hạn
    When SYNC nhận diện lỗi phiên
    Then job chuyển sang Chờ phiên
    And job chỉ tiếp tục khi TAXACC cung cấp phiên hợp lệ

  Scenario: Ghi nhận lịch sử cho yêu cầu bổ sung
    Given TNCN gửi một yêu cầu đồng bộ bổ sung hợp lệ
    When SYNC tiếp nhận và tạo job
    Then yêu cầu được ghi nhận thành trigger riêng
    And trigger ghi nhận nguồn yêu cầu là TNCN và loại tác vụ bổ sung
~~~
