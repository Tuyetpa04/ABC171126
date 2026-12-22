# [Suy luận] Đề xuất workaround từ review code FE

[Danh mục review](README.md)

<!-- Khoanh vùng biện pháp trước mắt theo từng nhận xét để đề xuất chưa triển khai không bị hiểu là cơ chế hiện có hoặc quyết định thay kiến trúc. -->

**Trạng thái: đề xuất, chưa triển khai hoặc kiểm chứng hiệu quả.** Nội dung dựa trên 22 nhận xét FE-01–22 trong phần 6, đối chiếu ngày **05/11/2026**. Nhãn **[Suy luận]** áp dụng toàn tài liệu. Tôi không thể xác minh hiệu quả các phương án này khi chưa thực hiện và kiểm tra trên code/runtime.

## 1. Phạm vi đề xuất

Ưu tiên biện pháp khoanh vùng tại FE hiện tại: làm rõ contract, bổ sung guard/cleanup, gom thao tác state và giảm xử lý rời rạc. Những nội dung cần tách module, thay evaluator hoặc thay ownership loading được thực hiện theo từng bước; không coi chúng là bản vá nhỏ đã sẵn sàng áp dụng đồng loạt.

Các cột **Cách kiểm tra** là kiểm tra cần thực hiện sau thay đổi, không phải kết quả đã chạy. Phương án phụ thuộc yêu cầu hoặc contract cần đối chiếu được ghi ngay tại từng dòng. Các đề xuất không thay đổi kết quả trong [danh mục workaround đang có](../../03-11-2026-workaround.md).

## 2. Công nghệ và kiểu dữ liệu

Căn cứ review: [01-cong-nghe-va-kieu-du-lieu.md](01-cong-nghe-va-kieu-du-lieu.md).

| Mã review | Biện pháp trước mắt | Cách thực hiện đề xuất | Cách kiểm tra | Điều kiện / giới hạn |
|---|---|---|---|---|
| FE-01 | Bổ sung kiểu ở biên service | Khai báo DTO cho các request/response đang sửa; dùng unknown và kiểm tra field cần đọc ở dữ liệu chưa rõ cấu trúc. Giữ phạm vi theo module, chưa bật strict toàn dự án. | Kiểm tra kiểu/build; thử payload đủ field, thiếu field, null và sai kiểu tại nhánh đã sửa. | DTO chỉ ghi kỳ vọng FE cho tới khi đối chiếu BE; không tự đổi payload. |
| FE-02 | Khai báo package ứng dụng dùng trực tiếp | Đối chiếu import, manifest và lockfile; thêm dependency trực tiếp với phiên bản đang dùng trong lockfile. Tách thay đổi này khỏi nâng phiên bản. | Cài sạch theo lockfile trong môi trường kiểm tra, build và mở các màn hình dùng package liên quan. | Cần kiểm tra peer dependency tương thích; chưa xác nhận clean install hiện đang lỗi. |
| FE-03 | Khoanh vùng phụ thuộc hook IAM | Tạo adapter mỏng ở những điểm lặp: query bảng, reload, mở form; ghi rõ state nào do hook giữ và callback nào do caller chịu trách nhiệm. | Thử phân trang, filter, selection, mở/sửa/đóng form và reload tại màn hình áp dụng. | Không thay toàn bộ thư viện hoặc sao chép implementation chỉ để tạo wrapper. |
| FE-04 | Làm rõ chữ ký download | Rà caller; bỏ responseType không được sử dụng nếu method chỉ hỗ trợ blob, đồng thời bỏ import dư. | Kiểm tra mọi caller và tải XML đơn/lô, gồm tên file và header số lượng. | Nếu có nhu cầu kiểu khác thì tạo contract rõ; không đổi response type mặc định tùy tiện. |

## 3. Cấu trúc code và phân chia trách nhiệm

Căn cứ review: [02-cau-truc-code-va-phan-chia-trach-nhiem.md](02-cau-truc-code-va-phan-chia-trach-nhiem.md).

| Mã review | Biện pháp trước mắt | Cách thực hiện đề xuất | Cách kiểm tra | Điều kiện / giới hạn |
|---|---|---|---|---|
| FE-05 | Tách từng phần xử lý khỏi màn hình | Ưu tiên helper thuần cho dựng filter, map dữ liệu và điều kiện chọn nhánh; sau đó mới tách hook điều phối. Giữ nguyên thứ tự request và kết quả UI trong mỗi lần tách. | So sánh payload và kết quả trước/sau bằng các case của phần được tách; kiểm tra thao tác chính trên browser. | Không tổ chức lại toàn bộ màn hình cùng một lần. |
| FE-06 | Khoanh vùng thực thi công thức PMKT | Gom evaluate/eval vào một hàm trả kết quả hoặc lỗi có ngữ cảnh cột; thống kê template đang dùng eval và kiểm soát quyền sửa cấu hình theo cơ chế hiện có. | Đối chiếu file xuất với mẫu đã chốt: tiền, tỷ giá, làm tròn, ngày, ttxly=6 và công thức lỗi. | Chưa bỏ eval ngay khi chưa đối chiếu template; giới hạn cú pháp bằng dò chuỗi không phải sandbox. Đích refactor là evaluator có tập hàm cho phép rõ ràng. |
| FE-07 | Tách kết quả lưu và login trong form | Gom orchestration vào hàm/hook trả riêng kết quả lưu metadata và login; UI thông báo theo từng bước và reload sau lưu. | Thử lưu lỗi, lưu thành công/login lỗi và cả hai thành công; kiểm tra submitting được trả lại. | Không tự gửi lại bước tạo hoặc rollback dữ liệu nếu chưa có yêu cầu/contract tương ứng. |

## 4. Quản lý state

Căn cứ review: [03-quan-ly-state.md](03-quan-ly-state.md).

| Mã review | Biện pháp trước mắt | Cách thực hiện đề xuất | Cách kiểm tra | Điều kiện / giới hạn |
|---|---|---|---|---|
| FE-08 | Lập quy ước sở hữu state theo module | Ghi rõ UI state, form state, dữ liệu API và task state; giữ state tại nơi dùng gần nhất, chỉ nâng lên cha/hook chung khi có nhiều nơi cần phối hợp. | Rà các nơi ghi/reset khi đổi account, đóng dialog và rời màn hình. | Không bắt buộc thêm Redux/Zustand hoặc gom mọi dữ liệu vào global store. |
| FE-09 | Gom refresh sau mutation | Tạo callback theo nghiệp vụ tại parent, chỉ rõ cần reload list, detail và tổng nào; truyền callback đó xuống thay cho nhiều xử lý rời rạc. | Sau thêm/sửa/xóa kiểm tra dữ liệu ở list/detail/tổng, cả khi mutation lỗi. | Dùng lại reload của hook hiện có; tránh phát lại request mutation chỉ để làm mới màn hình. |
| FE-10 | Quản lý chuyển trạng thái qua một điểm | Giữ ref cho controller/timer/guard; với state và ref phản chiếu cùng một giá trị thì gom thao tác ghi qua setter/hook. Cân nhắc reducer cục bộ cho nhóm cờ có chuyển trạng thái liên quan. | Thử start, success, error, cancel, đóng/mở lại và đổi account; kiểm tra callback cột đọc đúng account hiện tại. | Không bỏ ref đang xử lý stale closure nếu chưa có cách thay thế tương đương. |
| FE-11 | Khoanh vùng ownership của loading | Bước đầu rà cặp start/stop theo task và dọn ở finally/cleanup; request có loading cục bộ dùng cơ chế skip phù hợp. Sau đó thí điểm quản lý overlay bằng ID task tại một luồng. | Chạy đồng thời request thường và đồng bộ; thử lỗi, hủy, đóng form và timeout; overlay kết thúc đúng theo các task còn chạy. | Chỉ bỏ interval giữ body.loading sau khi kiểm chứng cơ chế thay thế; không reset toàn cục để che một task chưa được stop. |
| FE-12 | Quy ước phiên bản state lưu browser | Giữ cách version stateKey đang có; thêm schema version và reset có mục tiêu cho bảng bị đổi cấu trúc. | Mở bằng state cũ, state mới, dữ liệu lưu lỗi và không có state; kiểm tra thứ tự/ẩn/độ rộng cột. | Không xóa toàn bộ localStorage; chỉ tác động key thuộc chức năng đang sửa. |

### 4.1. Đề xuất global state

<!-- Xác định phạm vi và vòng đời trước khi chọn store để tránh đưa dữ liệu màn hình và dữ liệu phiên khác nhau vào cùng một nơi lưu dùng chung. -->

**Đề xuất cho FE-08–12:** có một nơi sở hữu state dùng chung cấp App, với API đọc/cập nhật/reset rõ ràng. Chọn công cụ là bước sau khi chốt phạm vi; chưa chọn Redux/Zustand hoặc bổ sung dependency trong tài liệu này.

| Dữ liệu | Phạm vi đề xuất | Cách quản lý đề xuất |
|---|---|---|
| Người dùng hiện tại `me` | App/session | Một nguồn dữ liệu và một điểm cập nhật; các module cùng đọc, reset khi logout hoặc nhận phiên không hợp lệ. Quyền UI không thay quyền BE. |
| Breadcrumb và actions của shell | App shell | Một owner ở shell; module đăng ký/cập nhật và dọn dữ liệu theo vòng đời. Có thể giữ RxJS trước mắt nếu subscription được cleanup rõ. |
| Overlay/loading toàn App | App/task | Theo dõi task đang chạy bằng ID và suy ra trạng thái hiển thị; task tự kết thúc trong finally/cleanup. Giữ submitting/loading riêng của form tại form. |
| Account đang chọn | Màn hình/module; chỉ đưa lên App nếu có yêu cầu dùng chung xuyên màn hình | Hiện tại không tự đổi mọi màn hình sang cùng account. Nếu chốt dùng chung, định nghĩa hành vi chuyển account, reset selection và bỏ qua response thuộc account cũ. |
| Danh sách/detail lấy từ API | State dữ liệu server theo module | Xác định key theo account, filter, phân trang và ID; xác định refresh sau mutation. Không sao chép vào global store chỉ để truyền qua ít tầng component. |
| Form values, dialog đang mở, selection, bộ lọc tạm | Component/module | Giữ local hoặc hook/reducer cục bộ; reset theo vòng đời chức năng. |
| Timer, AbortController, request sequence | Ref/hook sở hữu tác vụ | Giữ tài nguyên và cleanup cùng nơi; nếu cần hiển thị tiến độ toàn App thì store chỉ giữ metadata cần render. |
| Cấu hình cột/lựa chọn cần nhớ | State cấu hình có persistence có chủ đích | Version key/schema và reset theo phạm vi. Không persist toàn bộ global state, password, token CQT hoặc nội dung hồ sơ. |

**Phương án trước mắt:** thí điểm owner cấp App cho `me`; giữ cách truyền props hiện có khi chưa gây khó khăn, hoặc dùng Context tách riêng session khi nhiều nhánh cần đọc. Với state nhiều chuyển đổi, dùng reducer/hook để tập trung thao tác ghi. Thực hiện riêng ownership loading vì có cả interceptor và component đang điều khiển; không chuyển đồng loạt mọi state.

**Điều kiện cân nhắc store chuyên dụng:** có nhiều module thực sự cùng đọc/ghi, cần subscribe theo phần dữ liệu, truy vết action hoặc giữ tác vụ qua chuyển route. Khi đó đối chiếu nhu cầu, khả năng tích hợp với hook IAM và chi phí chuyển đổi trước khi chọn thư viện. Đây là tiêu chí đánh giá, chưa phải kết luận một thư viện cụ thể phù hợp.

**Kiểm tra trước khi mở rộng:** logout/login người dùng khác; 401 trong khi có request đang chạy; đổi account với response cũ trả muộn; chuyển route rồi quay lại; nhiều task loading chạy đồng thời. Kiểm tra dữ liệu phiên cũ không tiếp tục được hiển thị sau reset, cùng quy tắc reset của từng module. Global state trong một App không tự giải quyết đồng bộ logout giữa nhiều tab; yêu cầu đó cần thiết kế riêng nếu có.

## 5. Vòng đời component và bất đồng bộ

Căn cứ review: [04-vong-doi-va-bat-dong-bo.md](04-vong-doi-va-bat-dong-bo.md).

| Mã review | Biện pháp trước mắt | Cách thực hiện đề xuất | Cách kiểm tra | Điều kiện / giới hạn |
|---|---|---|---|---|
| FE-13 | Bổ sung cleanup subscription breadcrumb | Giữ hai subscription trong effect và unsubscribe cả hai khi cleanup. | Mount/unmount rồi mount lại; kiểm tra số callback mỗi lần phát sự kiện và breadcrumb/actions hiển thị. | Giữ nguyên BehaviorSubject và dữ liệu sự kiện; đây là sửa vòng đời cục bộ. |
| FE-14 | Chặn phản hồi chi tiết email đến muộn | Dùng sequence hoặc cờ active trong effect; chỉ setMessageDetail nếu request còn thuộc message hiện tại. Abort nếu service hỗ trợ nhưng vẫn giữ guard commit. | Mô phỏng thư A trả chậm, chuyển sang B rồi A mới trả; thử đóng component khi đang tải. | Không coi abort HTTP là bằng chứng backend đã hủy xử lý. |
| FE-15 | Tách policy retry khỏi render | Đặt tên và gom hằng số retry/timeout theo từng nghiệp vụ; tách tiện ích quản lý timer/cancel và cleanup dùng chung ở các chỗ phù hợp. | Kiểm tra số lần gọi, thời gian chờ, điều kiện dừng, lỗi terminal và đóng component. | Giữ khác biệt XML hóa đơn, tờ khai và GNT; không dùng retry tự động chung cho mọi request ghi dữ liệu. |

## 6. Xử lý lỗi và tệp

Căn cứ review: [05-xu-ly-loi-va-tep.md](05-xu-ly-loi-va-tep.md).

| Mã review | Biện pháp trước mắt | Cách thực hiện đề xuất | Cách kiểm tra | Điều kiện / giới hạn |
|---|---|---|---|---|
| FE-16 | Phân biệt dữ liệu rỗng với lỗi xử lý | Tại các catch ảnh hưởng kết quả, trả lỗi có mã/ngữ cảnh field hoặc đánh dấu dòng/cột lỗi; thông báo tổng hợp tại caller thay vì toast từng ô. | Thử field thiếu hợp lệ, công thức lỗi và lỗi request; kiểm tra file xuất không âm thầm coi lỗi là ô trống hợp lệ. | Không ghi password/token, XML hồ sơ hoặc nội dung thư vào log; lỗi có chủ đích được bỏ qua cần comment lý do. |
| FE-17 | Thu hồi Blob URL đúng vòng đời viewer | Quản lý URL PDF hiện tại qua effect/ref; revoke khi thay file hoặc unmount, theo thời điểm viewer không còn dùng URL. | Mở file A, chuyển B, đóng viewer và unmount; kiểm tra file đang xem vẫn tải/hiển thị được. | Không revoke ngay sau khi tạo nếu browser/iframe còn cần đọc; kiểm tra cả nhánh popup bị chặn. |
| FE-18 | Dùng chung giới hạn PDF cho nhãn và validation | Tạo hằng số giới hạn byte dùng cho cả thông báo và kiểm tra trước upload; kiểm tra file tồn tại trước khi đọc attachment[0]. | Thử không có file, MIME sai, dưới ngưỡng, đúng ngưỡng và vượt ngưỡng. | Thống nhất 5 MB là bao nhiêu byte với yêu cầu hiện hành; FE validation không thay kiểm tra BE. |
| FE-19 | Biểu diễn kết quả XML theo mức hoàn tất | Helper trả thêm trạng thái ready/partial/complete/unknown dựa dữ liệu thực có; caller hiển thị số lượng nếu header hợp lệ, giữ thông báo thận trọng khi thiếu header. | Thử đủ, thiếu một phần, số đếm bằng 0, thiếu/sai header, lỗi export và hết lượt polling. | Không tự đổi yêu cầu từ tải phần có sẵn sang bắt buộc tải đủ; ý nghĩa header phải được đối chiếu trước khi gắn complete. |

## 7. Cấu hình và tích hợp

Căn cứ review: [06-cau-hinh-va-tich-hop.md](06-cau-hinh-va-tich-hop.md).

| Mã review | Biện pháp trước mắt | Cách thực hiện đề xuất | Cách kiểm tra | Điều kiện / giới hạn |
|---|---|---|---|---|
| FE-20 | Tập trung cấu hình kết nối plugin | Đưa địa chỉ plugin qua một điểm cấu hình, giữ localhost:16080 làm mặc định khi còn phù hợp; bổ sung trạng thái kết nối và cleanup tại owner. | Thử plugin có/không chạy, kết nối lỗi và mount/unmount dashboard. | Đối chiếu contract plugin trước khi đổi endpoint/protocol; chưa xác nhận có yêu cầu truy cập máy khác. |
| FE-21 | Cô lập chính sách UI trong HTTP client | Giữ interceptor hiện tại làm đầu mối nhưng tách hàm xử lý lỗi/401 và header môi trường; quy định request nào caller tự loading/toast. | Thử 401, lỗi mạng, 5xx, skip-loading, request thành công và caller tự báo lỗi; kiểm tra không báo lặp. | Không thay chính sách xác thực hay thêm retry request chỉ trong lần tách code. |
| FE-22 | Kiểm tra cấu hình trước khi phục vụ bundle | Phân loại biến bắt buộc/tùy chọn; kiểm tra biến bắt buộc trước envsubst/khởi động, với lỗi chỉ nêu tên biến. | Trong môi trường kiểm tra: đủ biến, thiếu từng biến bắt buộc và thiếu biến tùy chọn; kiểm tra URL sau render và lệnh khởi động. | Cần chốt danh sách biến bắt buộc theo deployment; chưa áp fail-fast trên server thật chỉ từ đề xuất này. |

## 8. Thứ tự triển khai đề xuất

1. **Sửa cục bộ có phạm vi rõ:** chữ ký service/import dư (FE-04), cleanup subscription (FE-13), guard phản hồi email (FE-14), Blob URL (FE-17), kiểm tra file (FE-18 sau khi chốt ngưỡng).
2. **Làm rõ dữ liệu và kết quả:** kiểu dữ liệu (FE-01), dependency trực tiếp (FE-02), trạng thái lỗi/xuất file (FE-16, FE-19), cấu hình plugin/runtime (FE-20, FE-22).
3. **Gom trách nhiệm theo module:** adapter hook, tách xử lý khỏi màn hình, orchestration lưu/login, ownership/refresh state, state/ref, loading, state lưu cục bộ, retry và chính sách HTTP (FE-03, FE-05, FE-07–12, FE-15, FE-21).
4. **Xử lý công thức kế toán theo bộ mẫu đối chiếu:** FE-06; có thể khoanh vùng và thống kê template sớm, nhưng thay evaluator cần kiểm tra dữ liệu/cấu hình thực tế trước khi áp dụng.

Đây là trình tự đề xuất theo phạm vi can thiệp, không phải phân hạng sự cố production, cam kết thời gian hay kế hoạch đã được duyệt. Mỗi thay đổi cần review diff và chạy kiểm tra phù hợp với đúng phần bị tác động.
