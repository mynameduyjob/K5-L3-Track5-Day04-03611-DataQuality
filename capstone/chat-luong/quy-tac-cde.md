# Quy tắc chất lượng cho CDE · Nhóm Cá nhân - 03611

> **Cuối buổi (phần capstone 2:25–2:45):** dùng skill `caseco-dq-rule` nháp ít nhất hai quy tắc cho mỗi CDE
> `chuyen_di.gia_cuoc_vnd`, `chuyen_di.trang_thai`, `chuyen_di.tai_xe_id`. Nhóm quyết ngưỡng và owner.
> Dòng **Nguồn:** ghi `Nhóm` nếu nhóm tự viết. Nếu dùng AI, ghi tên công cụ thực tế và phần nhóm chỉnh, ví dụ `Codex, nhóm sửa cách đo`. Đây là thói quen minh bạch về đóng góp của AI, dùng lại ở Ngày 13.
>
> **Trước buổi Ngày 5:** thêm thẻ tới ít nhất 12 quy tắc (DQ-R07 trở đi), phủ đủ sáu chiều, có `chuyen_di.kenh`
> và `thanh_toan.so_tien`/`thanh_toan.don_vi`, ít nhất một quy tắc đối chiếu hai bảng. Mỗi thẻ có
> **Hành động khi trượt:** `chặn`, `cảnh báo` hoặc `cách ly`, và một câu SQL cùng mã trong `dq_rules.sql`.
>
> Owner phải trùng `capstone/skills/caseco-dq-rule/references/owners.md`. Ngưỡng là con số.
> "Khi trượt" ghi "Mở sự cố mức 1/2/3, báo <ai>". Cách viết theo `capstone/skills/caseco-dq-rule/assets/the-quy-tac.md`.

### DQ-R01 · Giá cước âm

| Trường | Giá trị |
|---|---|
| Chiều | Hợp lệ |
| CDE và phạm vi | `chuyen_di.gia_cuoc_vnd` · mọi chuyến có giá khác trống; vi phạm khi giá nhỏ hơn 0 |
| Ngưỡng | 0 dòng vi phạm. Đề xuất, chờ owner phê duyệt |
| Đo bằng | `capstone/chat-luong/dq_rules.sql` DQ-R01 · chạy sau mỗi đợt nạp `chuyen_di` (đề xuất) |
| Owner | Trưởng phòng Định giá & Chính sách giá |
| Khi trượt | Mức 2 (đề xuất). Báo owner, không sửa dữ liệu ở bước đo |
| Phục vụ quyết định | Đối soát doanh thu chuyến |

**Nguồn:** tuần 48 có 2 dòng vi phạm (CX48104, CX48241) · **Hành động khi trượt:** tạo nhật ký sự cố mức 2, đánh dấu số liệu bị ảnh hưởng

### DQ-R02 · Giá cước trống trên chuyến hoàn thành

| Trường | Giá trị |
|---|---|
| Chiều | Đầy đủ |
| CDE và phạm vi | `chuyen_di.gia_cuoc_vnd` · chuyến có `trang_thai` là hoàn thành (kể cả giá trị có khoảng trắng); vi phạm khi giá trống |
| Ngưỡng | 0 dòng vi phạm. Đề xuất, chờ owner phê duyệt |
| Đo bằng | `capstone/chat-luong/dq_rules.sql` DQ-R02 · chạy sau mỗi đợt nạp `chuyen_di` (đề xuất) |
| Owner | Trưởng phòng Định giá & Chính sách giá |
| Khi trượt | Mức 2 (đề xuất). Báo owner, không sửa dữ liệu ở bước đo |
| Phục vụ quyết định | Đối soát doanh thu chuyến |

**Nguồn:** tuần 48 có 6 dòng vi phạm (CX48078, CX48125, CX48183, CX48206, CX48227, CX48288) · **Hành động khi trượt:** tạo nhật ký sự cố mức 2, đối chiếu với bản ghi thanh toán

### DQ-R03 · Trạng thái có khoảng trắng hoặc ngoài danh mục

| Trường | Giá trị |
|---|---|
| Chiều | Nhất quán |
| CDE và phạm vi | `chuyen_di.trang_thai` · mọi chuyến; vi phạm khi giá trị chứa khoảng trắng hoặc không thuộc danh mục trạng thái đang hiệu lực |
| Ngưỡng | 0 dòng vi phạm. Đề xuất, chờ owner phê duyệt danh mục trạng thái |
| Đo bằng | `capstone/chat-luong/dq_rules.sql` DQ-R03 · chạy sau mỗi đợt nạp `chuyen_di` (đề xuất) |
| Owner | Giám đốc Vận hành |
| Khi trượt | Mức 3 (đề xuất). Báo owner, không sửa dữ liệu ở bước đo |
| Phục vụ quyết định | Báo cáo số chuyến hoàn thành |

**Nguồn:** tuần 48 có 3 dòng vi phạm (CX48002, CX48139, CX48259, đều là `hoan thanh`) · **Hành động khi trượt:** tạo nhật ký sự cố mức 3, đề xuất chuẩn hóa giá trị khi ghi ở nguồn

### DQ-R04 · Chuyến không hoàn thành nhưng có thanh toán

| Trường | Giá trị |
|---|---|
| Chiều | Nhất quán |
| CDE và phạm vi | `chuyen_di.trang_thai` và `thanh_toan` · chuyến có `trang_thai` khác hoàn thành (ví dụ `huy`) nhưng có ít nhất một bản ghi thanh toán |
| Ngưỡng | 0 dòng vi phạm. Đề xuất, chờ owner phê duyệt |
| Đo bằng | `capstone/chat-luong/dq_rules.sql` DQ-R04 · chạy sau mỗi đợt nạp `chuyen_di` và `thanh_toan` (đề xuất) |
| Owner | Giám đốc Vận hành |
| Khi trượt | Mức 1 (đề xuất), vì có thể ảnh hưởng đối soát tài chính. Báo owner ngay |
| Phục vụ quyết định | Đối soát thanh toán |

**Nguồn:** tuần 48 có 0 dòng vi phạm, trong khi có 29 chuyến `huy` và không chuyến nào có thanh toán · **Hành động khi trượt:** tạm dừng đối soát các dòng liên quan, báo owner, mở nhật ký sự cố mức 1

### DQ-R05 · Tài xế trống

| Trường | Giá trị |
|---|---|
| Chiều | Đầy đủ |
| CDE và phạm vi | `chuyen_di.tai_xe_id` · mọi chuyến; vi phạm khi giá trị trống |
| Ngưỡng | 0 dòng vi phạm. Đề xuất, chờ owner phê duyệt |
| Đo bằng | `capstone/chat-luong/dq_rules.sql` DQ-R05 · chạy sau mỗi đợt nạp `chuyen_di` (đề xuất) |
| Owner | Trưởng phòng Quản lý Đối tác Tài xế |
| Khi trượt | Mức 3 (đề xuất). Báo owner, không sửa dữ liệu ở bước đo |
| Phục vụ quyết định | Đối soát và tính thu nhập theo tài xế |

**Nguồn:** tuần 48 có 4 dòng vi phạm (CX48098, CX48109, CX48119, CX48319) · **Hành động khi trượt:** tạo nhật ký sự cố mức 3

### DQ-R06 · Mã tài xế sai định dạng

| Trường | Giá trị |
|---|---|
| Chiều | Hợp lệ |
| CDE và phạm vi | `chuyen_di.tai_xe_id` · giá trị khác trống; vi phạm khi không đúng dạng `TX` theo sau bởi 4 chữ số |
| Ngưỡng | 0 dòng vi phạm. Đề xuất, chờ owner phê duyệt |
| Đo bằng | `capstone/chat-luong/dq_rules.sql` DQ-R06 · chạy sau mỗi đợt nạp `chuyen_di` (đề xuất) |
| Owner | Trưởng phòng Quản lý Đối tác Tài xế |
| Khi trượt | Mức 3 (đề xuất). Báo owner, không sửa dữ liệu ở bước đo |
| Phục vụ quyết định | Đối soát và tính thu nhập theo tài xế |

**Nguồn:** tuần 48 có 5 dòng vi phạm (`TX0041-B` ở CX48012, CX48031; `TX0023-B` ở CX48072, CX48094, CX48196) · **Hành động khi trượt:** tạo nhật ký sự cố mức 3, đối chiếu hồ sơ tài xế
