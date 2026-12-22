# [Suy luận] Review code FE — Cấu trúc code và phân chia trách nhiệm

[Danh mục review](README.md)

<!-- Tách bằng chứng code, tác động suy luận và đề xuất để review không bị hiểu thành sự cố đã xác nhận hoặc thay đổi đã triển khai. -->

Nhãn toàn tài liệu: **[Suy luận]**. Bằng chứng là source đã đọc; đánh giá và đề xuất là nhận định review, chưa kiểm thử runtime.

## FE-05. Màn hình giữ nhiều trách nhiệm cùng lúc

| Nội dung | Nhận xét review |
|---|---|
| Bằng chứng code | List hóa đơn/TNCN/tờ khai và PMKT cùng chứa state, dựng filter/payload, gọi service, điều phối thao tác và JSX. |
| Tác động / giới hạn | [Suy luận] Phạm vi phải đọc khi sửa một tính năng rộng; chưa đo chi phí bảo trì hoặc kết luận file dài gây chậm. |
| Xử lý đang có | Đã tách một số helper: crawl XML, PDF, apiError và service HTTP. |
| Đề xuất | Tách theo trách nhiệm: truy vấn dữ liệu, điều phối tác vụ, chuyển đổi dữ liệu và render; giữ nghiệp vụ liên quan ở cùng module. |

**Vị trí đối chiếu:** [src/app/hoa-don/List.tsx:82](../../../src/app/hoa-don/List.tsx), [src/app/to-khai-thue/List.tsx:9](../../../src/app/to-khai-thue/List.tsx), [src/app/bao-cao/bang-ke-pmkt/index.tsx:21](../../../src/app/bao-cao/bang-ke-pmkt/index.tsx).

## FE-06. Công thức PMKT trộn evaluator, eval và dựng dòng Excel

| Nội dung | Nhận xét review |
|---|---|
| Bằng chứng code | Trong vòng dựng dòng, biểu thức calc được evaluate; nhánh formatDate hoặc fallback gọi eval(field.value); thất bại cuối ghi ô rỗng. |
| Tác động / giới hạn | [Suy luận] Khó đối chiếu cùng một contract biểu thức và kiểm soát lỗi; chưa kết luận có khai thác bảo mật hoặc số liệu sai thực tế. |
| Xử lý đang có | Có mathjs và nhánh riêng cho tổng hóa đơn ttxly=6. |
| Đề xuất | Tách evaluator khỏi JSX/xuất file; quy định tập phép toán/hàm được hỗ trợ; trả kết quả/lỗi có cấu trúc thay vì ngầm chuyển ô rỗng. |

**Vị trí đối chiếu:** [src/app/bao-cao/bang-ke-pmkt/index.tsx:1454](../../../src/app/bao-cao/bang-ke-pmkt/index.tsx), [src/app/bao-cao/bang-ke-pmkt/index.tsx:1414](../../../src/app/bao-cao/bang-ke-pmkt/index.tsx).

## FE-07. Chuỗi lưu rồi login được điều phối trực tiếp trong form

| Nội dung | Nhận xét review |
|---|---|
| Bằng chứng code | Crup tài khoản CQT await create/update trước, sau đó login; nhánh login lỗi đóng form và reload. |
| Tác động / giới hạn | Hai kết quả được gắn trong một handler; [Suy luận] thông báo UI cần phân biệt đã lưu với đăng nhập thất bại. |
| Xử lý đang có | Có nhánh lỗi riêng cho login, finally trả submitting về false. |
| Đề xuất | Tách orchestration thành hàm/hook trả trạng thái rõ cho từng bước; form chỉ quyết định hiển thị theo kết quả. Không tự thêm rollback khi chưa có yêu cầu. |

**Vị trí đối chiếu:** [src/app/tai-khoan-thue/Crup.tsx:204](../../../src/app/tai-khoan-thue/Crup.tsx), [src/app/tai-khoan-thue/Crup.tsx:224](../../../src/app/tai-khoan-thue/Crup.tsx).
