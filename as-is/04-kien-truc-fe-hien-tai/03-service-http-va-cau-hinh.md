# Service, HTTP và cấu hình

[Mục lục kiến trúc](README.md)

<!-- Ghi cả đường đi qua Axios chung và những lời gọi đi thẳng qua browser/Axios gốc để tránh mô tả mọi tải file đều đi qua interceptor. -->

## 1. Các thành phần service

| Thành phần | Trách nhiệm trong source |
|---|---|
| Service | Lớp abstract có static entity, baseURL, baseApiCrawlURL và axios instance dùng chung. Không tự cung cấp CRUD hay cache. |
| EntityService extends Service | getList/get/create/update/delete bằng static method; getList gửi query lazyLoadEvent. |
| Service CRUD theo nghiệp vụ | Ví dụ EmailService, TagsService, ExternalAccountsService khai báo entity và thêm phương thức đặc thù. |
| Service chuyên biệt | UsersService, InvoicesService, DeclarationService tự viết các method/endpoint theo nghiệp vụ, không buộc mọi method đi qua EntityService. |
| Helper điều phối | CrawlDataSync là hàm nhận payload/timeout/signal; các helper đồng bộ/tải gọi service rồi diễn giải kết quả. |
| Component | Dựng bộ lọc, gọi service, xử lý state/loading/lỗi hoặc mở tài liệu theo từng handler. |

Căn cứ: [Service](../../../src/service/Service.ts), [EntityService](../../../src/service/EntityService.ts), [EmailService](../../../src/app/hop-thu-email/EmailService.ts), [InvoicesService](../../../src/app/hoa-don/InvoicesService.ts), [CrawlService](../../../src/service/CrawlService.ts).

Không có một response adapter bắt buộc cho mọi service trong các lớp nền đã đọc. Nhiều method trả res.data, một số tải file giữ metadata/header hoặc trả Blob; caller phải biết dạng phản hồi của method cụ thể.

## 2. CRUD nền

| Method | Request từ EntityService | Kết quả |
|---|---|---|
| getList(lazyLoadEvent) | GET entity, query `{lazyLoadEvent}`. | res.data. |
| get(id) | GET entity/id. | res.data. |
| create(data) | POST entity, body data. | res.data. |
| update(id,data) | PUT entity/id, body data. | res.data. |
| delete(id) | DELETE entity/id. | res.data. |

Căn cứ: [EntityService](../../../src/service/EntityService.ts). Các method đặc thù như PATCH comment/tags hoặc upload multipart nằm ở service riêng; không thay tên update nền thành PATCH khi mô tả hiện trạng.

## 3. Axios và đường đi request

Client ở `service/axios.ts` được tạo với baseURL từ config và withCredentials=true. Request thường bắt đầu loading; response hoặc lỗi dừng loading theo header. Interceptor còn thêm ngrok-skip-browser-warning nếu chuỗi URL kiểm tra chứa ngrok và có headers.

```mermaid
%%{init: {'theme': 'neutral'}}%%
sequenceDiagram
    autonumber
    participant UI as Component hoặc helper
    participant S as Service nghiệp vụ
    participant H as Axios instance
    participant L as LoadingService
    participant A as Đích API của request
    %% Nhánh bỏ loading không bỏ toàn bộ interceptor, đặc biệt vẫn xử lý HTTP 401.
    UI->>S: Gọi method với query hoặc body
    S->>H: Request, có thể ghi đè URL và credentials
    opt Không có header bỏ loading
        H->>L: start
    end
    H->>A: HTTP request
    alt Response thành công
        A-->>H: Response
        opt Không bỏ loading
            H->>L: stop
        end
        H-->>S: Response
        S-->>UI: res.data hoặc dữ liệu method ánh xạ
    else Request lỗi
        A-->>H: Error
        opt Không bỏ loading
            H->>L: stop
        end
        H->>H: 401 chuyển login, nhánh khác xử lý message hoặc fallback
        H-->>UI: Reject qua service, caller có thể catch và finally
    end
```

Căn cứ: [axios](../../../src/service/axios.ts), [AppLoading](../../../src/AppLoading.tsx), [apiError](../../../src/service/apiError.ts).

## 4. Các đích gọi và ngoại lệ

| Đường gọi | Cách cấu hình | Thành phần tiêu biểu |
|---|---|---|
| API ứng dụng | URL tương đối theo baseURL, credentials mặc định true. | UsersService, EntityService và các service nghiệp vụ. |
| Proxy crawl hóa đơn/TNCN | POST URL đầy đủ `${baseURL}/crawl-api/build-request`, vẫn dùng appAxios; hỗ trợ timeout, signal, skipLoading. | CrawlDataSync. |
| API crawl/mTax | Ghép baseApiCrawlURL với api/Declaration, api/Notice, api/Category và api/v1/v2/crawl; nhiều request ghi đè withCredentials=false. | DeclarationService, NoticeService, CategoryService. |
| API tra cứu M-Invoice trực tiếp | URL đầy đủ; có method ghi đè withCredentials=false. | TaxCodeService.getTaxCodeV2, MstMivService.searchCMND. |
| Axios gốc | Import axios trực tiếp, không import instance service/axios. | TaxCodeService.getNoLoading, XlsxService.readExcelUrl và một số xử lý trong module. |
| Browser tải/mở URL | iframe, window.open, anchor hoặc form submit. | Xem/in hóa đơn, TNCN, CheckXml, tải PDF nhiều. Không tự đi qua Axios interceptor. |

Căn cứ: [CrawlService](../../../src/service/CrawlService.ts), [DeclarationService](../../../src/app/to-khai-thue/DeclarationService.tsx), [NoticeService](../../../src/app/to-khai-thue/NoticeService.tsx), [CategoryService](../../../src/app/danh-sach-to-khai-dang-ki/CategoryService.ts), [TaxCodeService](../../../src/service/TaxCodeService.ts), [MstMivService](../../../src/service/MstMivService.ts), [XlsxService](../../../src/service/XlsxService.ts), [View hóa đơn](../../../src/app/hoa-don/View.tsx), [PDF TNCN](../../../src/app/chung-tu-tncn/BulkDownloadPdfDialog.tsx).

`withCredentials:false` không chứng minh API không có xác thực; nó chỉ là cấu hình request FE tại các method đó. Chi tiết quyền và contract thuộc phần phụ thuộc BE/API.

## 5. Query và dữ liệu đầu vào

| Nội dung | Cách xử lý |
|---|---|
| lazyLoadEvent | Hook useDataTable truyền chuỗi JSON; EntityService đặt nó trong một query param. |
| parseLazyLoadEvent | Chấp nhận object hoặc chuỗi JSON object; dữ liệu null, array hoặc JSON lỗi trả null. |
| toLazyLoadEventParam | Giữ nguyên chuỗi; dạng khác JSON.stringify giá trị hoặc object rỗng. |
| Dựng filter | Component tạo field/matchMode/value và chuyển vào hook/service; service nền không biết quy tắc nghiệp vụ của từng field. |
| Multipart | Component/ViewService tạo FormData cho file; header và endpoint theo nghiệp vụ. |
| Ngày V2 | Dialog thuế điện tử định dạng DD/MM/YYYY trong payload, không phải mọi request ngày trong app cùng một định dạng. |

Căn cứ: [lazyLoadEvent](../../../src/service/lazyLoadEvent.ts), [EntityService](../../../src/service/EntityService.ts), [List hóa đơn](../../../src/app/hoa-don/List.tsx), [ViewService TNCN](../../../src/app/chung-tu-tncn/ChungTuTncnViewService.ts), [Crup tờ khai](../../../src/app/to-khai-thue/Crup.tsx).

## 6. Cấu hình FE

| Export / biến | Nguồn | Ý nghĩa trong source |
|---|---|---|
| baseURL | REACT_APP_BASE_URL. | URL nền client ứng dụng và URL tài liệu ở nhiều module. |
| baseApiCrawlURL | REACT_APP_API_CRAWL_URL. | URL đầy đủ cho service mTax/crawl. |
| apiTraCuu | REACT_APP_API_TRA_CUU. | Export có khai báo; khảo sát tham chiếu trong source đã đọc chỉ ghi nhận tại config, chưa có nơi tiêu thụ khác. |
| apiCaptcha | REACT_APP_API_CAPTCHA. | Export có khai báo; API captcha tại HDDTService dùng đường dẫn service riêng, không tự suy nó dùng export này. |
| enableMtaxV2 | REACT_APP_ENABLE_MTAX_V2 !== 'false'. | Chỉ đúng chuỗi false mới tắt; undefined không làm nhánh này false. |

Căn cứ: [config.ts](../../../src/config.ts), [HDDTService](../../../src/pages/kiem-tra-hoa-don/HDDTService.ts), [nhánh V1/V2](../../../src/app/to-khai-thue/Crup.tsx). Tài liệu không chép giá trị .env. Cách thay placeholder khi container khởi động được mô tả riêng tại [build/deploy](07-build-va-trien-khai.md).
