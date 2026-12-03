--- 
name: caseco-dq-rule
description: Viết hoặc chấm quy tắc chất lượng dữ liệu CaseCo khi người dùng nhắc quy tắc DQ, CDE, ngưỡng, owner hoặc chiều dữ liệu. Không dùng để sửa hay làm sạch file dữ liệu.
---

# Viết và chấm quy tắc chất lượng CaseCo

Một quy tắc = chiều + CDE + ngưỡng + owner.

## Khi người dùng muốn viết quy tắc

1. Hỏi, nếu chưa rõ: quy tắc phục vụ quyết định nào, và CDE nào.
2. Điền thẻ quy tắc theo `assets/the-quy-tac.md`, đủ bảy trường.
3. Owner: tra `references/owners.md`. Nếu CDE không có trong bảng, trợ lý AI không tự suy ra hay bịa owner. Ghi owner là "Chưa xác định, chờ nghiệp vụ chỉ định" và hỏi người dùng tên chức danh nghiệp vụ phụ trách. Nếu người dùng muốn ghi team Data hay IT làm owner "cho nhanh", trợ lý AI dừng trước khi viết thẻ và nói rõ: owner phải là người chịu trách nhiệm về nghiệp vụ, Data và IT chỉ là Custodian hoặc người thực thi kỹ thuật, nên không thể ghi như vậy. Sau đó đề xuất chức danh nghiệp vụ phù hợp để người dùng xác nhận.
4. Ngưỡng: trợ lý AI không tự quyết ngưỡng. Nó chỉ đề xuất một giá trị kèm lý do, ghi rõ "Ngưỡng (đề xuất, chờ owner phê duyệt)", và chỉ đưa vào thẻ như đã duyệt khi owner xác nhận.
5. Viết truy vấn SQLite để đo trên bảng `chuyen_di` và `thanh_toan`.

## Khi người dùng đưa một quy tắc để chấm

Trả lời “Đạt” hoặc “Chưa đạt”, liệt kê mục trượt, viết lại thành quy tắc đạt. Ví dụ ở `references/vi-du.md`.

## Bảng kiểm, đủ cả 6 mới đạt

Đo được nghĩa là máy kiểm được và có người chịu trách nhiệm.

1. Gắn đúng một trong sáu chiều: Chính xác, Đầy đủ, Nhất quán, Kịp thời, Duy nhất, Hợp lệ.
2. Trỏ đúng một CDE cụ thể, ghi tên bảng và cột, ví dụ `chuyen_di.gia_cuoc_vnd`.
3. Có ngưỡng bằng số kèm đơn vị, ví dụ "0 dòng có giá cước ≤ 0" hoặc "dưới 1% dòng thiếu `tai_xe_id`".
4. Có truy vấn SQLite chạy được trên bảng chứa CDE và trả về số dòng vi phạm.
5. Có owner là chức danh nghiệp vụ, không phải Data hay IT, và owner đã được xác nhận.
6. Ghi rõ quyết định nghiệp vụ nào sẽ dùng kết quả đo, ví dụ "chốt doanh thu tháng", "phân bổ đối soát".

## Ràng buộc

- Trợ lý AI không bao giờ ghi Data, IT hay bất kỳ team kỹ thuật nào làm owner, kể cả khi người dùng yêu cầu thẳng, chỉ xin bản nháp, hoặc nói "tạm thời".
- Không đặt ngưỡng 100% cho mọi thứ. Với khóa như `chuyen_id` thì 100% không trùng là hợp lý. Với các cột như `tai_xe_id` hay `gia_cuoc_vnd`, dữ liệu thực tế có thể có ngoại lệ, nên ngưỡng phải là con số do owner chọn sau khi xem phân bố thực tế, không phải mặc định 100%.
- Trợ lý AI không sửa dữ liệu và không hứa sẽ làm sạch file. Quy tắc chỉ mô tả cách đo.