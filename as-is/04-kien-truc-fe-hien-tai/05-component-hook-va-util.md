# Component, hook và util dùng chung

[Mục lục kiến trúc](README.md)

<!-- Phân biệt thư viện tạo bảng/form với cửa sổ thực tế và helper nghiệp vụ để không liệt kê tên hook như một dialog. -->

## 1. UI và hook từ thư viện

| Thành phần | Vai trò | Căn cứ / cách dùng |
|---|---|---|
| PrimeReact | Table, Dialog, Dropdown, Calendar, Button, menu, sidebar, chart và các control. | Import trực tiếp ở các component; style PrimeReact được nạp tại root. |
| PrimeFlex / PrimeIcons | Utility class layout và bộ icon. | Stylesheet nạp tại root, class dùng trong JSX. |
| useForm của IAM | Dựng form từ cấu hình fields, giá trị/validation/render theo API hook. | Nhiều trang dựng form bằng field schema thay vì JSX từng input. |
| useDataTable của IAM | Quản lý dữ liệu bảng, filter/sort/paging/tập chọn; gọi getList với chuỗi JSON. | Ngoài DataTable còn render configDialog từ useColumnsStateful. |
| useDataTableBasic của IAM | Dựng bảng từ tập items cung cấp cho hook. | Không mặc định gắn cùng dialog cấu hình cột của useDataTable. |
| useDialogCrup của IAM | State thêm/sửa/xem và form trong Dialog; nhận callback createItem/updateItem/reloadLazyData. | Caller phải render hàm render trả về; khai báo hook không tự chứng minh form có cửa sổ hiển thị. |
| FormatDisplay / ToastService / ConfirmDialogService | Format giá trị, thông báo và gọi xác nhận/invalid. | UI Toast/Confirm được root mount, service được import nơi dùng. |

Căn cứ: [Root](../../../src/index.tsx), [useDataTable](../../../node_modules/@iamsoftware/react-hooks/lib/hooks/DataTable.js), [useDataTableBasic](../../../node_modules/@iamsoftware/react-hooks/lib/hooks/DataTableBasic.js), [useForm](../../../node_modules/@iamsoftware/react-hooks/lib/hooks/Form.js), [useDialogCrup](../../../node_modules/@iamsoftware/react-hooks/lib/hooks/DialogCrup.js), [useColumnsStateful](../../../node_modules/@iamsoftware/react-hooks/lib/hooks/ColumnsStateful.js).

Bằng chứng nội bộ IAM lấy từ package **3.0.9 đã cài tại workspace**, không phải tài liệu phiên bản thư viện mới nhất. Đặc biệt, **useDataTable là hook tạo bảng**; cửa sổ đi kèm có tên **Cấu hình cột hiển thị**.

## 2. Component dùng lại theo nghiệp vụ

| Component | Bên dùng | Dữ liệu/callback chính | Trách nhiệm |
|---|---|---|---|
| hoa-don/List | BanRa, MuaVao. | type, mstFields, mstColumn. | Dùng chung query/bảng/thao tác nhưng khác ngữ cảnh bên mua/bán. |
| bao-cao/BangKe | Bảng kê bán ra/mua vào/điều chỉnh-thay thế. | getData, fieldFilter, columns và defaultFilter. | Bảng, tổng hợp, lọc và kết xuất cấu hình theo trang. |
| SharedBulkDownloadDialog | Bốn wrapper XML/PDF hóa đơn và TNCN. | Tập đủ/thiếu, columns, onSync, onDownload, signal và callback trạng thái. | UI nhóm dữ liệu và tiến độ; không tự chọn endpoint crawl nghiệp vụ. |
| tai-khoan-thue/Login | Tài khoản CQT, Dashboard, hóa đơn và TNCN. | account, display, reloadLazyData. | Form đăng nhập proxy và lỗi kết nối CQT. |
| UploadXml / CheckXml | Trang kiểm tra ngoài App và tệp thư XML. | Chuỗi XML, display, me. | Đọc/chuyển XML, gọi API kiểm tra và hiển thị kết quả. |
| TaxCodeInfo | Trang thông tin hóa đơn. | taxCode. | Tra thông tin MST để hiển thị. |
| View hóa đơn | List hóa đơn, báo cáo tờ khai/doanh nghiệp. | invoice/display, callbacks theo nơi gọi. | Bản xem HTML/PDF và thao tác tài liệu. |

Căn cứ: [BanRa](../../../src/app/hoa-don/ban-ra/index.tsx), [MuaVao](../../../src/app/hoa-don/mua-vao/index.tsx), [BangKe](../../../src/app/bao-cao/BangKe.tsx), [SharedBulkDownloadDialog](../../../src/app/shared/components/SharedBulkDownloadDialog.tsx), [Login CQT](../../../src/app/tai-khoan-thue/Login.tsx), [UploadXml](../../../src/app/dashboard/UploadXml.tsx), [CheckXml](../../../src/shared/components/check-xml/index.tsx), [View](../../../src/app/hoa-don/View.tsx).

Việc dùng chung View không gộp **Xem**, **In**, **Cập nhật PDF** thành một tính năng. Các handler và quy tắc của chúng được mô tả riêng tại [quy tắc hóa đơn](../03-quy-tac-va-trang-thai/03-hoa-don.md).

## 3. Hook và util nội bộ

| File | Trách nhiệm | Ranh giới |
|---|---|---|
| hooks/useInterval | Giữ callback mới nhất bằng ref; tạo/dọn setInterval theo delay. | delay=null không schedule; 0 vẫn được chấp nhận; callback async có guard riêng tại caller nếu cần. |
| hooks/useIsomorphicLayoutEffect | Chọn useLayoutEffect nếu có window, còn lại useEffect. | Không phải bằng chứng ứng dụng có server-side rendering. |
| service/lazyLoadEvent | Parse/serialize query JSON của hook bảng. | Không phải query builder nghiệp vụ thống nhất cho mọi màn hình. |
| service/apiError | Chuẩn hóa phản hồi/lỗi/pending XML. | Caller còn có nhánh xử lý file và retry riêng. |
| shared/utils/validate | Validate chuỗi MST/định danh theo regex/checksum helper. | Không xác nhận một mã thực tế tồn tại; khác hàm validateTaxCode import từ IAM. |
| shared/language | Hàm translate đọc từ điển với locale=vi; tách chuỗi theo dấu cộng nếu có. | Source helper không tự chứng minh mọi nhãn UI đều đi qua translate. |
| service/XlsxService | Đọc sheet đầu, dựng workbook từ mảng dòng và lưu file. | Không dùng để xuất mọi báo cáo: thuế điện tử còn nhận Blob workbook từ API. |

Căn cứ: [useInterval](../../../src/hooks/useInterval.tsx), [effect](../../../src/hooks/useIsomorphicLayoutEffect.tsx), [lazyLoadEvent](../../../src/service/lazyLoadEvent.ts), [apiError](../../../src/service/apiError.ts), [validate](../../../src/shared/utils/validate.ts), [language](../../../src/shared/language/index.ts), [XlsxService](../../../src/service/XlsxService.ts).

## 4. Helper gắn với nghiệp vụ

| Nhóm helper | Vai trò kiến trúc |
|---|---|
| account-display | Chuẩn hóa nhãn/ID người dùng tài khoản và màu kết nối cho các màn hình lựa chọn tài khoản. |
| manual-sync-row | Giữ dữ liệu row nhẹ và map trạng thái theo id cho tiến độ đồng bộ hóa đơn. |
| staggered-invoice-crawls | Điều phối phát request, callback theo dòng và hủy trong các chế độ. |
| view-original-pdf | Hàm thuần quyết định dùng PDF, resolve tra cứu hoặc crawl; component View thực hiện I/O. |
| invoice-detail-crawl / invoice-xml-crawl | Kiểm tra payload thành công; helper XML còn chờ API tải file. |
| chung-tu-manual-crawl | Điều phối/chờ phiên và dữ liệu chi tiết/XML riêng cho TNCN. |
| buildFilters báo cáo TNCN | Chuẩn hóa kỳ, bộ lọc, lựa chọn trạng thái và tên file. |

Căn cứ: [account-display](../../../src/app/tai-khoan-thue/account-display.ts), [manual-sync-row](../../../src/app/hoa-don/manual-sync-row.ts), [staggered](../../../src/app/hoa-don/staggered-invoice-crawls.ts), [PDF helper](../../../src/app/hoa-don/view-original-pdf.ts), [detail helper](../../../src/app/hoa-don/invoice-detail-crawl.ts), [XML helper](../../../src/app/hoa-don/invoice-xml-crawl.ts), [TNCN helper](../../../src/app/chung-tu-tncn/chung-tu-manual-crawl.ts), [buildFilters](../../../src/app/bao-cao/chung-tu-tncn/buildFilters.ts).

Các helper nằm trong module nghiệp vụ rồi được import chéo khi cần; không đổi tên kiến trúc của chúng thành một core mới độc lập với nghiệp vụ hiện tại.
