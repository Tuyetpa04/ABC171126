# State, loading và xử lý lỗi

[Mục lục kiến trúc](README.md)

<!-- Ghi nơi sở hữu state và nơi tạo hiệu ứng toàn cục vì callback, interceptor và DOM class đang cùng tham gia điều khiển giao diện. -->

## 1. Các nơi giữ state

| Phạm vi | Cơ chế quan sát | Dữ liệu điển hình | Căn cứ |
|---|---|---|---|
| App | useState và truyền prop. | me, truyền xuống Topbar và một số module. | [App](../../../src/app/index.tsx) |
| Màn hình nghiệp vụ | useState/useEffect. | Tài khoản đang chọn, danh sách, bộ lọc, tập chọn, tổng tiền, cửa sổ đang mở. | [List hóa đơn](../../../src/app/hoa-don/List.tsx), [List TNCN](../../../src/app/chung-tu-tncn/List.tsx) |
| Form/hook IAM | Hook có state riêng và trả hàm render/điều khiển. | Form values, submitting, mode thêm/sửa, dữ liệu bảng/phân trang. | [DialogCrup](../../../node_modules/@iamsoftware/react-hooks/lib/hooks/DialogCrup.js), [DataTable](../../../node_modules/@iamsoftware/react-hooks/lib/hooks/DataTable.js) |
| Formik | useFormik tại component. | Ngày, loại crawl, dữ liệu form đồng bộ. | [Đồng bộ hóa đơn](../../../src/app/tai-khoan-thue/DialogSyncInvoiceNow.tsx), [Crup tờ khai](../../../src/app/to-khai-thue/Crup.tsx) |
| Ref phục vụ điều phối | useRef. | Controller, request đang chạy, sequence, timer, guard và cờ đã giữ loading. | [List tờ khai](../../../src/app/to-khai-thue/List.tsx), [cửa sổ tải chung](../../../src/app/shared/components/SharedBulkDownloadDialog.tsx) |
| Đối tượng cấp module | Biến/Subject khai báo ngoài component. | loadingCount; BehaviorSubject breadcrumb/actions; Subject lệnh lưu danh mục. | [AppLoading](../../../src/AppLoading.tsx), [Breadcrumb](../../../src/app/AppBreadCrumb.tsx), [CreateProduct](../../../src/app/danh-muc/hang-hoa/CreateProduct.tsx) |

Khảo sát `src` chưa ghi nhận cấu hình store Redux/Zustand, QueryClient hoặc Provider state dùng chung tại root. Mô tả hiện trạng dựa vào các nơi giữ state có bằng chứng ở bảng, không suy ra ứng dụng có một kho dữ liệu/cache server tập trung.

## 2. Truyền state và phối hợp giữa component

| Cách phối hợp | Ví dụ |
|---|---|
| Parent giữ dữ liệu, child nhận props. | List hóa đơn giữ invoice/display; View nhận invoice, setInvoice, reloadLazyData và callback thao tác. |
| Parent mở cửa sổ bằng state. | setDisplayComment(item), setDisplayTags(item), setDisplayView(true). |
| Child thông báo thay đổi qua callback. | Lưu ghi chú/tệp rồi gọi reloadLazyData; wrapper tải truyền onSync/onDownload cho cửa sổ chung. |
| Hook trả API điều khiển. | useDialogCrup trả create/update/render; useDataTable trả render/reload và tập chọn. |
| RxJS giữa phần shell và module. | Module phát action, Topbar phát breadcrumb; AppBreadCrumb subscribe và cập nhật state render. |

Căn cứ: [List](../../../src/app/hoa-don/List.tsx), [View](../../../src/app/hoa-don/View.tsx), [SharedBulkDownloadDialog](../../../src/app/shared/components/SharedBulkDownloadDialog.tsx), [AppBreadCrumb](../../../src/app/AppBreadCrumb.tsx).

Trong effect AppBreadCrumb đã đọc, các subscription không được giữ vào biến và không có return unsubscribe. Ngược lại, subscription Subject trong Screen nhập danh mục có cleanup unsubscribe. Đây là sự khác nhau trong source, chưa đo tác động runtime.

## 3. Lưu cục bộ và cache trong component

| Dữ liệu | Vị trí lưu | Phạm vi và cách đọc |
|---|---|---|
| Cấu hình cột | localStorage bởi useColumnsStateful của IAM. | Key dựa vào stateKey, window.location.hash và đặc tả cột; lưu tên/thứ tự/độ rộng/ẩn cột. |
| Mẫu đích xuất kế toán | localStorage, key smi-ept-to. | Trang bảng kê kế toán đọc/ghi lựa chọn to; không phải danh sách hóa đơn. |
| Kết quả tra cứu định danh | Object state info trong tab MST/CCCD. | Dùng lại trong vòng đời component theo handler; không phải cache tập trung có TTL. |
| Dữ liệu phiên đăng nhập | Trong source App là me ở state; request gửi credentials. | Không ghi nhận ở các file này cơ chế lưu access token vào localStorage của App. Cơ chế server nằm ngoài phần FE đã đọc. |

Căn cứ: [ColumnsStateful](../../../node_modules/@iamsoftware/react-hooks/lib/hooks/ColumnsStateful.js), [bảng kê kế toán](../../../src/app/bao-cao/bang-ke-pmkt/index.tsx), [MST](../../../src/app/hoa-don/kiem-tra-mst/MST.tsx), [CCCD](../../../src/app/hoa-don/kiem-tra-mst/CCCD.tsx), [App](../../../src/app/index.tsx).

## 4. Loading toàn cục và cục bộ

| Lớp | Cách hoạt động | Nơi gọi |
|---|---|---|
| LoadingService | loadingCount cấp module; start tăng và thêm body.loading; stop giảm tối thiểu 0, chỉ bỏ class khi count=0; reset đưa về 0 và bỏ class. | Interceptor và handler nghiệp vụ. |
| AppLoading | Component hiển thị ở root; nội dung loader được style theo class loading của body. | Root render bên ngoài Routes. |
| Header bỏ loading | hasSkipLoadingHeader quyết định request có tăng/giảm loading chung không. | Polling, crawl hoặc caller tự giữ loading. |
| Loading cục bộ | submitting/isSyncing/status từng dòng; nút dùng thuộc tính loading hoặc disabled. | Form, bảng tiến độ và cửa sổ. |
| Loading giữ bởi component | loadingStartedRef để tránh start/stop lặp; các dialog thuế còn có interval giữ body.loading khi đang sync. | Crup tờ khai và giấy nộp tiền. |
| Class phục vụ cửa sổ tài liệu | Component thêm/bỏ body.has-dialog-maximized khi display thay đổi. | View hóa đơn, View TNCN, CheckXml. |

Căn cứ: [AppLoading](../../../src/AppLoading.tsx), [Root](../../../src/index.tsx), [axios](../../../src/service/axios.ts), [Crup tờ khai](../../../src/app/to-khai-thue/Crup.tsx), [Crup giấy nộp tiền](../../../src/app/giay-nop-tien/Crup.tsx), [CheckXml](../../../src/shared/components/check-xml/index.tsx).

Không mô tả mọi loading là một state React dùng chung: source có cả bộ đếm, state/ref cục bộ và thao tác DOM class trực tiếp.

## 5. Trách nhiệm xử lý lỗi

| Vị trí | Trách nhiệm có bằng chứng |
|---|---|
| Axios interceptor | 401 chuyển login; request nền bỏ toast/loading theo header; request thường ưu tiên message API rồi fallback mạng/hệ thống bận. |
| apiError.ts | Bóc message/code/description, nhận diện pending, phân loại phản hồi tải XML, nhận diện lỗi mạng và header bỏ loading. |
| CrawlService | Chuẩn hóa hủy, timeout và thông điệp crawl trước khi throw lại. |
| Service riêng | Một số method catch và đổi message; nhiều method chỉ trả res.data và để lỗi đi lên. |
| Component/hook | Catch theo nghiệp vụ, giữ errorMessage, đóng cửa sổ, cập nhật lý do từng dòng, dọn finally hoặc retry có giới hạn. |
| Root | Root đã đọc không có ErrorBoundary cho lỗi render; Toast/Confirm là UI phản hồi, không thay ErrorBoundary. |

Căn cứ: [axios](../../../src/service/axios.ts), [apiError](../../../src/service/apiError.ts), [CrawlService](../../../src/service/CrawlService.ts), [View TNCN](../../../src/app/chung-tu-tncn/View.tsx), [List tờ khai](../../../src/app/to-khai-thue/List.tsx), [Root](../../../src/index.tsx).

Các giới hạn retry và ý nghĩa từng trạng thái được giữ ở [quy tắc phản hồi](../03-quy-tac-va-trang-thai/11-ma-loi-va-phan-hoi.md), [quy tắc thuế điện tử](../03-quy-tac-va-trang-thai/06-thue-dien-tu.md). Không bổ sung một cơ chế retry/rollback chung cho mọi API nếu source không có.
