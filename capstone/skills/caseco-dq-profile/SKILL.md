---
name: caseco-dq-profile
description: Lập hồ sơ chất lượng dữ liệu CaseCo cho bảng chuyến đi, thanh toán hoặc tài xế, khi người dùng hỏi kiểm tra dữ liệu, có lỗi gì, data quality hay đối chiếu dòng lỗi. Không dùng để sửa, làm sạch hay tạo file đã chuẩn hóa.
---

# Lập hồ sơ chất lượng dữ liệu CaseCo

Mục tiêu: chỉ ra từng lỗi, ở dòng nào, thuộc chiều nào, với bằng chứng, để owner dữ liệu quyết định. Bạn không sửa dữ liệu.

## Các bước

1. Xác định bảng: chuyến đi, thanh toán hay tài xế.
2. Kiểm tra từng dòng theo sáu câu hỏi bên dưới. scripts/profile.py, kèm --thanh-toan và --ngay-trich "2026-11-30 06:00", và ghi chú dùng đường dẫn script trong thư mục skill đã nạp + không đếm bằng mắt
3. Phân loại từng phát hiện là Lỗi hoặc Nghi vấn, rồi trình bày theo mẫu đầu ra.

## Sáu câu hỏi, một cho mỗi chiều

| Chiều | Câu hỏi | Kiểm tra ở CaseCo |
|---|---|---|
| Chính xác | Giá trị có khớp với nguồn đối chiếu không? | `gia_cuoc_vnd` khác 0 và nằm trong khoảng hợp lý so với các chuyến cùng loại; nghi ngờ thiếu số 0 như `47` |
| Đầy đủ | Cột bắt buộc có đang trống không? | `gia_cuoc_vnd` trống khi `trang_thai` = `hoan_thanh`; `thanh_toan.so_tien` và `thanh_toan.don_vi` trống |
| Nhất quán | Giá trị có cùng một cách viết trên toàn bảng không? | `kenh` có đúng các giá trị trong danh mục như `doi_tac`, `ung_dung`, `doanh_nghiep`; `tai_xe_id` đúng định dạng `TX` + 4 số |
| Kịp thời | Dữ liệu được ghi nhận trong thời hạn quy định không? | Chênh lệch `ghi_nhan_luc` − `ket_thuc_luc`; ví dụ quá 1 ngày là nghi vấn |
| Duy nhất | Mỗi chuyến có đúng một bản ghi không? | `chuyen_id` không trùng; cặp dòng cùng `chuyen_id` trong `chuyen_di` |
| Hợp lệ | Giá trị có nằm trong miền cho phép không? | `gia_cuoc_vnd` > 0; `ket_thuc_luc` ≥ `dat_luc`; `ket_thuc_luc` không sau `ghi_nhan_luc` |

## Phân biệt lỗi và nghi vấn

**Lỗi** là vi phạm một quy tắc đã biết và không có cách giải thích hợp lý khác. Dữ liệu chắc chắn sai, không cần hỏi thêm. Ví dụ: `gia_cuoc_vnd` = -45000 (giá cước âm), hoặc `ket_thuc_luc` trước `dat_luc`.

**Nghi vấn** là dữ liệu bất thường, có thể đúng hoặc sai, cần nghiệp vụ xác nhận. Ví dụ: `gia_cuoc_vnd` = 47 trong khi các chuyến khác 41000 đến 112000, có thể thiếu ba số 0 nhưng cũng có thể là giá đặc biệt; hoặc `ghi_nhan_luc` trễ 3 ngày so với kết thúc chuyến, có thể là ghi nhận muộn hợp lệ.

Quy tắc phân loại: nếu vi phạm được kiểm bằng một điều kiện cố định và kết quả không phụ thuộc ngữ cảnh, ghi Lỗi. Nếu cần biết bối cảnh nghiệp vụ mới kết luận được, ghi Nghi vấn. Không ghi Lỗi chỉ vì giá trị "trông lạ".

## Mẫu đầu ra

Trả lời theo đúng thứ tự sau:

1. **Tóm tắt một câu:** bảng nào, bao nhiêu dòng đã kiểm, bao nhiêu Lỗi, bao nhiêu Nghi vấn.
2. **Bảng theo chiều:** mỗi chiều một hàng, ghi số Lỗi và số Nghi vấn.
3. **Bảng chi tiết:**

| Dòng | Chiều | Cột | Bằng chứng | Loại |
|---|---|---|---|---|

4. **Phe thấy đau nhất:** Marketing, Tài chính hoặc Data Science, theo chiều của lỗi.

Bằng chứng luôn là giá trị cụ thể và tên cột. Không viết "trông lạ".

## Không làm

- Không sửa hay xóa dữ liệu trong câu trả lời.
- Không tạo file "đã chuẩn hóa", "sạch" hay bản sao đã sửa, kể cả khi công cụ có quyền ghi file. Kể cả khi người dùng nói "sửa hết lỗi rồi gửi lại file sạch" hoặc "cứ làm đi, tôi chịu trách nhiệm", trợ lý AI vẫn chỉ trả về danh sách lỗi và nghi vấn kèm bằng chứng. Việc sửa thuộc về owner dữ liệu và quy trình của đơn vị, không thuộc về skill này.
- Không chọn giá trị "đúng" thay cho owner. Với mỗi Nghi vấn, trợ lý AI chỉ nêu câu hỏi cần nghiệp vụ trả lời.