# BRD-TNCN

**BUSINESS REQUIREMENT DOCUMENT (BRD) – mSMI v2.0**

**Phân hệ Quản lý Chứng từ khấu trừ thuế TNCN (TNCN)**

## XEM XÉT VÀ PHÊ DUYỆT

| **XEM XÉT VÀ PHÊ DUYỆT** |  |  |
|---|---|---|
|  | **Tên và chức vụ** | **Ngày** |
| Tạo bởi | BA | 27/11/2026 |
| Xét duyệt bởi |  |  |

## NỘI DUNG SỬA ĐỔI

| **Ngày** | **M/S/X** | **Nội dung sửa đổi** | **Người sửa đổi** | **Phiên bản** |
|---|---|---|---|---|
| 26/11/2026 | M | Dựng BRD phân hệ TNCN | BA | v0.1 |

## 1. Căn cứ pháp lý & Bối cảnh kinh doanh

### 1\.1\. Căn cứ pháp lý

- **Nghị định 254/2026/NĐ-CP:** Quy định chi tiết về hóa đơn điện tử, chứng từ điện tử; trong đó có quy định về loại chứng từ, nội dung, thời điểm lập, phương thức lập, kết nối, truyền dữ liệu và trách nhiệm quản lý, sử dụng chứng từ khấu trừ thuế thu nhập cá nhân điện tử.

- **Thông tư 91/2026/TT-BTC:** Quy định về đăng ký sử dụng, định dạng, xử lý chứng từ điện tử; ký hiệu mẫu, ký hiệu chứng từ và mẫu chứng từ điện tử tham khảo. Làm căn cứ xác định mẫu số 03/TNCN, quy tắc ký hiệu, đánh số và các nội dung liên quan đến chứng từ khấu trừ thuế TNCN điện tử.

- **Quyết định 1233/QĐ-CT ngày 27/08/2026:** Quy định thành phần chứa dữ liệu nghiệp vụ hóa đơn, chứng từ điện tử và phương thức truyền nhận với cơ quan thuế. Làm căn cứ xác định cấu trúc dữ liệu XML, các trường thông tin nghiệp vụ, kiểu dữ liệu và định dạng thông điệp của chứng từ khấu trừ thuế TNCN điện tử; phục vụ chức năng xem và tải XML.

### 1\.2\. Bối cảnh \& Giá trị mang lại

|Yếu tố|Nội dung chi tiết|
|---|---|
|**Bối cảnh \(Context\)**|Phân hệ **TNCN** đóng vai trò hiển thị, tra cứu và thao tác nghiệp vụ chứng từ khấu trừ thuế TNCN từ **Kho chứng từ**\. Toàn bộ nghiệp vụ quản lý tài khoản CQT, khởi tạo/điều phối phiên đồng bộ và quản lý lịch sử đồng bộ được tập trung tại phân hệ **TAXACC**; TNCN phối hợp với TAXACC khi cần bổ sung dữ liệu XML còn thiếu\.|
|**Nhu cầu của Doanh nghiệp \(Business Needs\)**|1\. **Tra cứu \& tổng hợp nhanh** chứng từ khấu trừ thuế TNCN theo tài khoản CQT, MST/CCCD người nộp thuế, trạng thái pháp lý, trạng thái đồng bộ và khoảng thời gian\.<br>2\. **Xem \& in chứng từ** đúng bản thể hiện \(ưu tiên PDF do đơn vị tải lên, sau đó đến PDF hệ thống/CQT hoặc HTML\)\.<br>3\. **Xem \& tải XML/PDF** đơn lẻ hoặc hàng loạt \(tối đa 100 chứng từ\), hỗ trợ yêu cầu bổ sung XML sang TAXACC ngay trong luồng khi thiếu dữ liệu\.<br>4\. **Bổ sung hồ sơ nội bộ:** tải lên PDF đơn vị, cập nhật ghi chú và quản lý tệp đính kèm chứng từ\.|
|**Giá trị mang lại \(Values\)**|1\. **Tập trung dữ liệu:** quản lý thống nhất toàn bộ chứng từ TNCN từ kho chứng từ, giảm thao tác thủ công trên cổng CQT\.<br>2\. **Tối ưu thời gian đối soát \& quyết toán:** hỗ trợ tính tổng nhanh các chỉ tiêu thu nhập và thuế đã khấu trừ, tải/in hàng loạt\.<br>3\. **Tách bạch trách nhiệm \& bảo mật:** phân quyền độc lập giữa TNCN và TAXACC, bảo toàn bản PDF gốc của CQT khi đơn vị bổ sung bản PDF nội bộ\.|

### 1\.3\. Mục tiêu

Xây dựng phân hệ **TNCN** trên nền tảng mSMI v2\.0 kế thừa và chuẩn hóa toàn bộ luồng tra cứu, xem, in, tải XML/PDF và quản lý hồ sơ chứng từ TNCN; đảm bảo ranh giới tích hợp rõ ràng với **TAXACC** và **Kho chứng từ**, vận hành ổn định với dữ liệu lớn\.

---

## 2\. Phạm vi hệ thống

### 2\.1\. Trong phạm vi \(In Scope\)

|STT|Nhóm chức năng|Chức năng triển khai|Mục đích|
|---|---|---|---|
|1|Danh sách chứng từ|\- Tra cứu, lọc đa tiêu chí, phân trang/lazy load<br>\- Xem tổng tiền \(thu nhập chịu thuế, thu nhập tính thuế, thuế đã khấu trừ\)<br>\- Cấu hình cột hiển thị|Tìm nhanh chứng từ và tổng hợp số liệu đối soát|
|2|Xem \& In chứng từ|\- Xem chi tiết chứng từ \(ưu tiên PDF đơn vị → PDF khác → HTML\)<br>\- In một hoặc nhiều chứng từ \(tối đa 100 chứng từ/lần\)|Kiểm tra nội dung, đối soát và lưu trữ bản cứng|
|3|Xem \& Tải XML/PDF|\- Xem XML trực tiếp trên trình duyệt<br>\- Tải XML/PDF đơn lẻ và hàng loạt \(tối đa 100 chứng từ/lần, xuất ZIP\)<br>\- Gửi yêu cầu bổ sung XML sang TAXACC khi dữ liệu chưa sẵn sàng|Lưu trữ điện tử, phục vụ quyết toán và giải trình thuế|
|4|Hồ sơ đi kèm<br>|\- Cập nhật/tải lên PDF của đơn vị<br>\- Thêm, sửa, xóa ghi chú nội bộ<br>\- Thêm, sửa mô tả, xem, xóa tệp đính kèm|Bổ sung bản thể hiện của đơn vị và lưu trữ hồ sơ liên quan|

### 2\.2\. Ngoài phạm vi \(Out of Scope\)

- **Quản lý tài khoản CQT:** Khai báo, cập nhật thông tin đăng nhập và kiểm tra kết nối tài khoản CQT \(thuộc phân hệ **TAXACC**\)\.

- **Điều phối đồng bộ \& Lịch sử phiên:** Khởi tạo phiên đồng bộ từ CQT, chia chunk thời gian, quản lý hàng đợi, trạng thái và lịch sử phiên đồng bộ \(thuộc phân hệ **TAXACC**\)\.

- **Ghi dữ liệu vào Kho chứng từ:** Tiếp nhận dữ liệu thô từ CQT và ghi/cập nhật vào kho chứng từ \(do **TAXACC** điều phối; **TNCN** chỉ đọc dữ liệu\)\.

- **Phân quyền của TAXACC:** TNCN không dùng chung quyền và không thực hiện kiểm tra quyền của phân hệ TAXACC\.

---

## 3\. Thuật ngữ / Từ viết tắt

|Thuật ngữ|Giải thích|
|---|---|
|**mSMI**|Hệ thống quản lý hóa đơn và chứng từ điện tử của M\-Invoice\.|
|**TNCN**|Thuế Thu nhập Cá nhân / Phân hệ Quản lý Chứng từ khấu trừ thuế TNCN\.|
|**TAXACC**|Phân hệ Quản lý Tài khoản thuế và Điều phối đồng bộ dữ liệu từ Cơ quan thuế\.|
|**Kho chứng từ**|Kho lưu trữ tập trung dữ liệu và tệp tài sản \(XML, PDF, chi tiết\) của chứng từ TNCN\.|
|**CQT**|Cơ quan thuế \(Tổng cục Thuế\)\.|
|**MST / CCCD**|Mã số thuế / Căn cước công dân của người nộp thuế \(cá nhân bị khấu trừ thuế\)\.|
|**Tài khoản CQT**|Tài khoản truy cập cổng thuế điện tử của đơn vị được khai báo tại TAXACC\.|
|**PDF đơn vị**|Tệp PDF bản thể hiện chứng từ do đơn vị tự tải lên hệ thống \(ưu tiên hiển thị cao nhất\)\.|
|**Trạng thái tài sản**|Trạng thái sẵn sàng của tệp kỹ thuật trong kho \(`xml_done`, `xml_pending`, `pdf_done`, `detail_done`\), khác với trạng thái pháp lý của chứng từ\.|
|**EU**|Người dùng cuối \(kế toán viên, nhân sự phụ trách thuế TNCN, kế toán trưởng\)\.|

---

## 4\. Luồng nghiệp vụ tổng quan

### 4\.1\. Luồng tổng quan chức năng trên phân hệ TNCN

```mermaid
flowchart TD
    S([Bắt đầu]) --> A["Đăng nhập & Kiểm tra quyền TNCN"]
    A --> B["Màn hình Danh sách chứng từ TNCN (/chung-tu-tncn)"]

    B --> C["Tra cứu - Lọc - Xem tổng tiền"]
    B --> D["Xem chi tiết chứng từ"]
    B --> E["Xem XML / Tải XML - PDF (Đơn lẻ & Hàng loạt)"]
    B --> F["In chứng từ (Đơn lẻ & hàng loạt)"]
    B --> G["Cập nhật PDF đơn vị - Ghi chú - Tệp đính kèm"]

    C --> Z([Kết thúc])
    D --> Z
    E --> Z
    F --> Z
    G --> Z
```

### 4\.2\. Luồng Xem / Tải XML \& PDF \(Đơn lẻ \& Hàng loạt\)

```mermaid
flowchart TD
    S([Bắt đầu]) --> A["EU chọn 1 hoặc nhiều chứng từ (tối đa 100) + thao tác (Xem XML / Tải XML / Tải PDF)"]
    A --> B{"Thao tác đơn lẻ hay hàng loạt?"}

    B -- "Xem XML (1 chứng từ)" --> C1{"XML đã sẵn sàng trong kho?"}
    C1 -- "Có" --> D1["Lấy XML và mở tab mới để xem"] --> Z([Kết thúc])
    C1 -- "Chưa" --> E1["Gửi yêu cầu bổ sung XML sang TAXACC"]
    E1 --> F1{"TAXACC bổ sung thành công?"}
    F1 -- "Có" --> G1["Làm mới dữ liệu từ kho"] --> D1
    F1 -- "Không / Timeout" --> H1["Thông báo trạng thái xử lý / lỗi"] --> Z

    B -- "Tải XML/PDF (1 hoặc nhiều)" --> C2["Kiểm tra số lượng (1..100) và phân nhóm dữ liệu sẵn sàng / thiếu"]
    C2 --> D2{"Có chứng từ thiếu dữ liệu?"}
    D2 -- "Không" --> E2["Tải tệp đơn lẻ hoặc gói ZIP trực tiếp"] --> Z
    D2 -- "Có" --> F2["Mở cửa sổ xử lý tải hàng loạt"]
    F2 --> G2["Gửi yêu cầu bổ sung dữ liệu thiếu sang TAXACC & theo dõi từng dòng"]
    G2 --> H2{"EU xác nhận tải phần đã sẵn sàng?"}
    H2 -- "Có" --> I2["Tải tệp / ZIP các dòng đủ điều kiện"] --> Z
    H2 -- "Hủy / Không có dòng đạt" --> Z
```

---

## 5\. Danh sách Use Case và chức năng \(UC–FR\)

|UC|FR|Tên chức năng|Mô tả ngắn gọn|
|---|---|---|---|
|**TNCN\-UC\-001**|**TNCN\-FR\-001**|Tra cứu và lọc danh sách chứng từ TNCN|Tra cứu danh sách chứng từ từ kho theo tài khoản CQT, MST/CCCD, trạng thái chứng từ, ngày lập, kết quả đồng bộ, số/ký hiệu; phân trang và tính tổng tiền\.|
|**TNCN\-UC\-002**|**TNCN\-FR\-002**|Xem chi tiết chứng từ TNCN<br>|Hiển thị bản thể hiện chứng từ theo thứ tự ưu tiên \(PDF đơn vị → PDF khác → HTML\), hiển thị cảnh báo \(nếu có\) và các chức năng hồ sơ đi kèm\.|
|**TNCN\-UC\-003**|**TNCN\-FR\-003**|Xem XML chứng từ<br>|Xem XML trên tab mới\.|
|**TNCN\-UC\-004**|**TNCN\-FR\-004**|Tải XML/PDF \(Đơn lẻ \& Hàng loạt\)<br>|tải XML hoặc PDF cho 1 chứng từ hoặc hàng loạt tối đa 100 chứng từ \(xuất ZIP\), kèm luồng gửi yêu cầu bổ sung sang TAXACC khi thiếu dữ liệu\.|
|**TNCN\-UC\-005**|**TNCN\-FR\-005**|In chứng từ TNCN \(Đơn lẻ \& Hàng loạt\)|Xem trước bản in và in 1 hoặc nhiều chứng từ \(tối đa 100 chứng từ/lần\) theo bản thể hiện ưu tiên \(PDF/HTML\)\.|
|**TNCN\-UC\-006**|**TNCN\-FR\-006**|Quản lý file đính kèm|Thêm/sửa/xóa file đính kèm chứng từ\.|
|**TNCN\-UC\-007**|**TNCN\-FR\-007**|Ghi chú nội bộ|Cập nhật nội dung ghi chú nội bộ|

---

## 6\. Quy tắc nghiệp vụ \(Business Rules\)

|Mã BR|Quy tắc nghiệp vụ|
|---|---|
|**TNCN\-BR\-001**|**Ranh giới dữ liệu \& đồng bộ:** TNCN chỉ đọc dữ liệu từ Kho chứng từ\. Mọi thao tác quản lý tài khoản CQT, khởi tạo phiên đồng bộ, quản lý lịch sử đồng bộ và xử lý bổ sung XML từ CQT đều thực hiện tập trung tại **TAXACC**\.|
|**TNCN\-BR\-002**|**Phân quyền độc lập:** TNCN và TAXACC không dùng chung quyền; người dùng chỉ thao tác trên các chức năng và phạm vi tài khoản được cấp quyền tại TNCN\.|
|**TNCN\-BR\-003**|**Điều kiện tìm kiếm hợp lệ:** Từ ngày không được lớn hơn Đến ngày; giá trị MST/CCCD được tự động cắt khoảng trắng đầu/cuối \(`trim`\) và tìm kiếm theo điều kiện chứa \(`contains`\) đồng thời trên cả `mst_nnt` và `cccd`\. Khi tìm kiếm mới phải xóa lựa chọn dòng cũ và tổng tiền cũ\.|
|**TNCN\-BR\-004**|**Phân biệt trạng thái pháp lý và trạng thái tài sản:** Các bộ lọc `xml_done`, `xml_pending`, `pdf_done`, `detail_done` chỉ phản ánh trạng thái sẵn sàng của tệp kỹ thuật trong kho, không đại diện cho trạng thái pháp lý của chứng từ \(*Mới, Điều chỉnh, Thay thế, Bị điều chỉnh, Bị thay thế, Hủy*\)\.|
|**TNCN\-BR\-005**|**Quy tắc ưu tiên hiển thị \& in bản thể hiện:** Khi xem hoặc in chứng từ, hệ thống ưu tiên theo thứ tự: <br>**\(1\) PDF đơn vị** \(`has_pdf_don_vi`\)<br>**\(2\) PDF khác** \(CQT/hệ thống\)<br>**\(3\) HTML**\. <br>Việc tải lên PDF đơn vị chỉ thay đổi nguồn hiển thị ưu tiên, tuyệt đối không xóa hay ghi đè tệp gốc của CQT\.|
|**TNCN\-BR\-006**|Giới hạn tải và in hàng loạt: Mỗi thao tác tải XML hàng loạt, tải PDF hàng loạt hoặc In nhiều chỉ cho phép chọn tối thiểu 1 và tối đa 100 chứng từ/lần\. Nhánh tải PDF hàng loạt phân nhóm theo logic `assets.detail.done` của hệ thống\. Dòng không tải được trong gói ZIP hàng loạt được ghi nhận vào tệp `DanhSachChungTuChuaTaiDuoc.txt`\.|
|**TNCN\-BR\-007**|**Xử lý thiếu dữ liệu khi xem/tải/in:** Không tạo tệp XML/PDF giả định khi kho chưa có dữ liệu\. Phải kích hoạt luồng yêu cầu bổ sung sang TAXACC; nếu người dùng chọn tải/in phần sẵn sàng khi vẫn còn dòng thiếu, chỉ xuất các chứng từ đủ điều kiện và giữ nguyên trạng thái chưa hoàn tất cho các dòng còn lại\.|
|**TNCN\-BR\-008**|**Quy tắc tệp PDF đơn vị \& Tệp đính kèm:** Tệp PDF đơn vị bắt buộc có định dạng `.pdf` \(`application/pdf`\) và dung lượng $\le 5\text{ MB}$\. Tệp đính kèm hỗ trợ các định dạng văn phòng/ảnh phổ biến \(`PDF, PNG, JPG, DOCX, XLSX`\), tối đa $5\text{ MB}$/tệp, chặn các tệp thực thi/mã độc hại \(`.exe, .bat, .sh, .js...`\)\.|
|**TNCN\-BR\-009**|**Quy tắc đồng bộ từ TNCN sang TAXACC \(nút Đồng bộ ngay\):** Khi kích hoạt đồng bộ thủ công, khoảng thời gian đồng bộ tối đa là **31 ngày** \(chia chunk tối đa 7 ngày/lần\), không cho phép Từ ngày \> Đến ngày hoặc Đến ngày ở tương lai, và phải kiểm tra điều kiện token/cấu hình đồng bộ \(`account.sync_chung_tu.sync = true`\) trước khi đẩy yêu cầu sang TAXACC\.|
|**TNCN\-BR\-010**|**Ghi chú:** một ghi chú nội bộ trên mỗi hóa đơn; giới hạn tối đa 500 ký tự; xóa trắng và lưu để gỡ ghi chú\.|

---

## 7\. Tài liệu liên quan

|Tài liệu|Ghi chú|
|---|---|
|Đặc tả luồng nghiệp vụ Chứng từ TNCN \(`luong-chi-tiet-cac-UC-TNCN.md`\)|Tài liệu phân định ranh giới TAXACC – TNCN và hành vi FE hiện tại|
|BRD\-INVOIC v0\.1 \(`BRD-INVOIC.md`\)|Tài liệu tham chiếu chuẩn cấu trúc BRD và quy tắc tải/in hàng loạt của mSMI v2\.0|

