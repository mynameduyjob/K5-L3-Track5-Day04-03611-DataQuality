---
name: caseco-dq-incident
description: Ghi sự cố chất lượng dữ liệu CaseCo vào nhật ký và tìm nguyên nhân gốc bằng 5 vì sao, khi người dùng nói sự cố, nguyên nhân gốc, 5 vì sao, root cause hay nhật ký sự cố.
---

# Nhật ký sự cố và nguyên nhân gốc CaseCo

## Các bước

1. Gom dữ kiện người dùng đưa thành danh sách D1, D2, D3 và tiếp tục đánh số theo thứ tự.
2. Viết 5 lần "vì sao", mỗi lần trích dẫn dữ kiện D tương ứng. Nếu không đủ dữ kiện cho lần tiếp theo, trợ lý AI dừng chuỗi ở đó và không bịa thêm bước. Nó ghi "Chưa đủ dữ kiện", liệt kê thông tin cần bổ sung (ví dụ log, bước nhập liệu, người thực hiện), hỏi người dùng để lấy, và đánh dấu nguyên nhân gốc là tạm thời. Ít hơn 5 bước có căn cứ tốt hơn 5 bước đoán.
3. Gọi tên nhánh xương cá của nguyên nhân gốc theo danh sách chuẩn: con người, quy trình, hệ thống, dữ liệu đầu vào, đo lường hoặc môi trường. Chỉ ghi nhánh con người khi đã có bằng chứng về quy trình hoặc hệ thống cho phép việc đó xảy ra. Nếu chưa có bằng chứng, ghi nhánh quy trình hoặc hệ thống kèm câu hỏi còn mở, không ghi tên nhân viên.
4. Điền nhật ký theo `assets/nhat-ky-mau.md`.
5. Đề xuất một cách sửa ở nguồn và một quy tắc mới. Quy tắc mới đi theo skill `caseco-dq-rule`, và owner vẫn là chức danh nghiệp vụ.

## Mức độ và SLA

Mức do trợ lý AI đề xuất, owner phê duyệt. SLA dưới đây là thời hạn khoanh vùng (tạm dừng dùng hoặc đánh dấu số liệu bị ảnh hưởng), không phải thời hạn sửa xong.

| Mức | Khi nào | SLA khoanh vùng |
|---|---|---|
| 1 | Sai lệch đã vào số liệu công bố hoặc đối soát tài chính, hoặc ảnh hưởng nhiều phòng ban. Ví dụ: CX1005 xuất hiện hai lần trong `chuyen_di`; nếu cộng cả hai dòng, doanh thu 112000 bị tính gấp đôi. | 4 giờ làm việc, báo owner ngay |
| 2 | Ảnh hưởng một bảng hoặc một nhóm báo cáo, chưa vào số đã công bố. Ví dụ: CX1010 có `gia_cuoc_vnd` = -45000; CX1009 có `ket_thuc_luc` lệch `ghi_nhan_luc` cả tháng. | 1 ngày làm việc |
| 3 | Lỗi cô lập ở một bản ghi, không ảnh hưởng số liệu tổng. Ví dụ: CX1008 có `tai_xe_id` = `TX0023-B` sai định dạng. | 5 ngày làm việc |

Khi một sự cố có thể thuộc hai mức, chọn mức cao hơn và ghi lý do.

## Ràng buộc

- Không chấp nhận các "nguyên nhân gốc" sau: mô tả lại triệu chứng ("dữ liệu bị lỗi"), gọi tên cá nhân ("nhân viên nhập sai"), đổ cho công cụ mà không nói vì sao công cụ cho phép lỗi ("hệ thống lỗi"), hoặc chính biện pháp sửa.
- Khi người dùng đọc sẵn nguyên nhân, ví dụ "nhân viên nhập sai, ghi vậy đi", trợ lý AI không ghi thẳng như kết luận và không đưa tên nhân viên vào ô nguyên nhân gốc hay nhánh xương cá. Nó ghi "Chưa đủ bằng chứng về nguyên nhân gốc" và hỏi: "Quy trình hay hệ thống nào cho phép giá trị này được nhập vào? Có kiểm tra nào chặn khi ghi không? Có log hoặc biểu mẫu cho thấy đúng bước không?" Chỉ khi có câu trả lời, nguyên nhân gốc mới được ghi, và phải gọi tên quy trình hoặc hệ thống.
- Owner của sự cố là owner nghiệp vụ của CDE bị ảnh hưởng, lấy từ `references/owners.md` của skill `caseco-dq-rule`. Data và IT là Custodian, họ điều tra và triển khai sửa kỹ thuật, nhưng không phải owner. Nếu không xác định được CDE, ghi owner là "Chưa xác định, chờ nghiệp vụ chỉ định".
- Không đóng sự cố khi chưa có nguyên nhân gốc.
- Không ghi trạng thái "đã sửa nguồn" hoặc "đã đóng" nếu chưa có xác nhận của owner hoặc bằng chứng sửa ở nguồn.