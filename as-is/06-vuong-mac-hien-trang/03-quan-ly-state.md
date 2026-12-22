# [Suy luận] Review code FE — Quản lý state

[Danh mục review](README.md)

<!-- Tách bằng chứng code, tác động suy luận và đề xuất để review không bị hiểu thành sự cố đã xác nhận hoặc thay đổi đã triển khai. -->

Nhãn toàn tài liệu: **[Suy luận]**. Bằng chứng là source đã đọc; đánh giá và đề xuất là nhận định review, chưa kiểm thử runtime.

## FE-08. State được quản lý qua nhiều cơ chế, chưa có quy ước chung thể hiện tại root

| Nội dung | Nhận xét review |
|---|---|
| Bằng chứng code | App giữ me bằng useState; form dùng Formik/hook IAM; shell dùng BehaviorSubject; loading dùng biến module; cột bảng lưu localStorage. |
| Tác động / giới hạn | [Suy luận] Cần lần theo từng cơ chế để xác định nơi sở hữu/cập nhật/reset dữ liệu. Không dùng việc thiếu Redux/Zustand làm bằng chứng lỗi. |
| Xử lý đang có | Có phân chia cục bộ theo component, helper và hook; chưa ghi nhận business store tập trung tại root đã đọc. |
| Đề xuất | Quy định riêng UI state, form state, server data và tác vụ nền; chỉ đưa state dùng chung thật sự lên phạm vi chung, không gom mọi state vào một store. |

**Vị trí đối chiếu:** [src/app/index.tsx:28](../../../src/app/index.tsx), [src/app/AppBreadCrumb.tsx:8](../../../src/app/AppBreadCrumb.tsx), [src/AppLoading.tsx:1](../../../src/AppLoading.tsx).

## FE-09. Làm mới dữ liệu sau cập nhật phụ thuộc callback từng màn hình

| Nội dung | Nhận xét review |
|---|---|
| Bằng chứng code | List truyền reloadLazyData xuống View và các component con; lưu/xóa hoặc thao tác thành công gọi callback để nạp lại. |
| Tác động / giới hạn | [Suy luận] Tính đầy đủ của việc refresh cần rà từng nhánh; chưa ghi nhận cơ chế invalidation theo key tập trung trong phạm vi đã đọc. |
| Xử lý đang có | Hook bảng cung cấp reload và caller chủ động gọi. |
| Đề xuất | Xác định danh sách/detail/tổng nào bị ảnh hưởng bởi mỗi mutation, gom chính sách refresh theo module; không mặc định bắt buộc thêm thư viện cache. |

**Vị trí đối chiếu:** [src/app/hoa-don/List.tsx:1701](../../../src/app/hoa-don/List.tsx), [src/app/hoa-don/View.tsx:21](../../../src/app/hoa-don/View.tsx).

## FE-10. Một số trạng thái được giữ đồng thời bằng state và ref

| Nội dung | Nhận xét review |
|---|---|
| Bằng chứng code | Crup tờ khai có syncPhase và syncPhaseRef; setSyncPhaseSafe cập nhật cả hai. List TNCN cập nhật accountsRef/getValueRef để callback cột đọc hiện tại. |
| Tác động / giới hạn | [Suy luận] Các chỗ ghi cần đi cùng quy ước để state/ref không lệch. Ref xử lý stale closure tại TNCN có lý do cụ thể trong comment, không tự coi dùng ref là lỗi. |
| Xử lý đang có | Có setter phối hợp cho syncPhase và helper lấy tài khoản hiện tại. |
| Đề xuất | Phân biệt ref cho tài nguyên/guard với state để render; gom chuyển trạng thái qua reducer/hook khi một nghiệp vụ có nhiều cờ liên quan. |

**Vị trí đối chiếu:** [src/app/to-khai-thue/Crup.tsx:181](../../../src/app/to-khai-thue/Crup.tsx), [src/app/chung-tu-tncn/List.tsx:123](../../../src/app/chung-tu-tncn/List.tsx), [src/app/chung-tu-tncn/List.tsx:453](../../../src/app/chung-tu-tncn/List.tsx).

## FE-11. Loading có nhiều nơi ghi và cơ chế giữ lại bằng interval

| Nội dung | Nhận xét review |
|---|---|
| Bằng chứng code | LoadingService đếm ở module và ghi body.loading; Axios start/stop; Crup tờ khai có interval 500 ms thêm lại class khi đang sync. |
| Tác động / giới hạn | Đây là nhiều nguồn điều khiển cùng một DOM class; [Suy luận] khó truy vết khi loading không khớp thao tác. Chưa tái hiện kẹt/nhấp nháy loading. |
| Xử lý đang có | Có loadingStartedRef và start/stop guard; request nền dùng x-skip-loading. |
| Đề xuất | Định nghĩa một nơi sở hữu overlay; gắn loading với request/task cụ thể và cleanup của task; rà khả năng bỏ interval giữ class sau khi thống nhất ownership. |

**Vị trí đối chiếu:** [src/AppLoading.tsx:1](../../../src/AppLoading.tsx), [src/service/axios.ts:23](../../../src/service/axios.ts), [src/app/to-khai-thue/Crup.tsx:670](../../../src/app/to-khai-thue/Crup.tsx).

## FE-12. State bảng lưu browser được xử lý tương thích bằng đổi key

| Nội dung | Nhận xét review |
|---|---|
| Bằng chứng code | Báo cáo TNCN dùng stateKey bao-cao-chung-tu-tncn-v3; comment nêu tránh header cũ trong ColumnsState/localStorage. |
| Tác động / giới hạn | Thay đổi schema cột có liên hệ với state đã lưu; chưa xác nhận có migration dùng chung cho mọi bảng. |
| Xử lý đang có | Đổi key phiên bản tại bảng này. |
| Đề xuất | Quy ước version/schema và reset/migrate cho state lưu cục bộ; ghi rõ phạm vi key theo màn hình/người dùng nếu có yêu cầu. |

**Vị trí đối chiếu:** [src/app/bao-cao/chung-tu-tncn/index.tsx:320](../../../src/app/bao-cao/chung-tu-tncn/index.tsx).
