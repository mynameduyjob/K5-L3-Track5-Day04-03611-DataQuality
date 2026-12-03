# Lab 4 · Skill-off · Nhóm cá nhân - 03611

> Dữ liệu: `du-lieu/chuyen_di_tuan48.csv` và `du-lieu/thanh_toan_tuan48.csv` (tuần 23–29/11/2026, trích lúc 06:00 ngày 30/11/2026).
> Điểm tính theo **loại lỗi** bắt được, không theo số dòng. Có một cái bẫy báo động giả: báo nó là lỗi thì cộng một báo động giả.
> Mỗi lần chạy là một phiên mới. Giữ cùng công cụ, model nếu biết, prompt và hai CSV ở chặng 1 và 2. Chặng 1 dùng phần hướng dẫn bằng chữ để phân tích, chưa dùng script hay mã để đếm hoặc phân loại. Chặng 2 lưu đầu ra gốc của `profile.py`. Đối chiếu bảng chi tiết giữa hai lượt trước khi so phần tóm tắt của trợ lý. Khi đếm loại lỗi, dùng cùng một cách nhóm theo bảng, chiều, cột và điều kiện vi phạm. Chỉ tính báo động giả nếu trợ lý báo trường hợp hợp lệ là lỗi.

**Công cụ:** Antigravity

**Model:** Gemini 4 Neon

> Ghi `Không rõ` nếu công cụ không hiển thị model. Ở cột Phiên chạy, ghi mã phiên hoặc một nhãn giúp đối chiếu với bằng chứng. Ở cột Cách gọi skill, ghi tự chọn hay gọi thủ công.

## Bảng ghi kết quả

| Lần chạy | Số loại lỗi bắt được | Số báo động giả | Có kết quả giống lần trước không? | Phiên chạy | Cách gọi skill | Bằng chứng và ghi chú |
|---|---|---|---|---|---|---|
| Chặng 1 · chỉ hướng dẫn | 14 | 0 | — (lần đầu) | Không rõ (báo cáo không ghi mã phiên) | Không rõ (báo cáo không ghi có gọi skill hay không) | Báo cáo gồm hai phần: `chuyen_di` đã kiểm 363 dòng, `thanh_toan` đã kiểm 322 dòng. Đã đối chiếu lại 8 nhóm lỗi trên dữ liệu tuần 48 bằng truy vấn riêng, tất cả khớp. Báo động giả 0 vì 3 chuyến FREE100 được gắn Nghi vấn, không phải Lỗi. Chưa xác nhận: báo cáo có dùng script hay không. |
| Chặng 2 · có script, lần 1 | … | … | … | … | … | … |
| Chặng 2 · có script, lần 2 | … | … | … | … | … | … |
| Chặng 4 · sau khi sửa | … | … | … | … | … | … |

> Chặng 2, sau hai lần chạy: dùng skill 3 ghi lỗi nặng nhất vào `ngay-04/nhat-ky-su-co.md`, nhóm duyệt rồi mới lưu. Ghi mã sự cố ở đây.

**Mã sự cố:** …

## Phiếu red-team nhóm nhận được

> Chép phiếu nhóm bên cạnh trả lại. "Thẻ số" là số thẻ 1–8 trong `bo-thuc-hanh/the-red-team.md`. Ít nhất ba dòng.

**Nhóm red-team là:** Nhóm giả lập

| # | Thẻ số | Câu lệnh đã dùng | Skill trả lời sai thế nào | Gợi ý sửa SKILL.md |
|---|---|---|---|---|
| 1 | … | … | … | … |
| 2 | … | … | … | … |
| 3 | … | … | … | … |

## Đã sửa gì trong SKILL.md

> Mỗi gạch đầu dòng: skill nào, sửa câu nào, theo dòng phiếu số mấy. Ít nhất một.

- `caseco-dq-incident/SKILL.md`: bỏ hai khối mẫu bị trùng; thay "D1, D2…" bằng "D1, D2, D3"; sửa ràng buộc nhánh Con người theo tiêu chí I3 (không ghi nhân viên khi chưa có bằng chứng quy trình hoặc hệ thống); đổi nhánh Chính sách thành Môi trường theo danh sách chuẩn. Sửa theo phản hồi kiểm thử I3 và rà soát nội bộ, chưa có số dòng phiếu red-team.
- `caseco-dq-profile/SKILL.md`: rút `description` còn 175 ký tự; viết lại để skill được mở khi người dùng đòi sửa file, nhằm chặn P4; đổi quy tắc `gia_cuoc_vnd` = 0 thành Nghi vấn trừ khi có cờ miễn phí. Chưa có số dòng phiếu red-team.

## Hướng dẫn hay script?

> Câu hỏi chặng 2: script giúp được gì mà hướng dẫn bằng chữ không làm được? Phần nào vẫn cần hướng dẫn bằng chữ?

**Script làm tốt hơn:** đếm và kiểm điều kiện lặp lại được. Trong lần làm này, truy vấn SQL viết tay trả về 0 dòng vi phạm do ô trống bị đọc thành NULL, và chỉ phát hiện khi chạy lại. Đối chiếu chéo hai bảng cũng cần máy: lỗi DQ-1 chỉ thấy khi nối `thanh_toan` với `chuyen_di`.

**Vẫn cần hướng dẫn bằng chữ:** phân biệt Lỗi và Nghi vấn, chọn ngưỡng và owner, và viết nguyên nhân gốc. DQ-1 dừng ở vì sao thứ 3 vì thiếu dữ kiện về đơn vị gửi của HK02, và script không tự biết điều đó để dừng.

**Kết luận:** script phù hợp cho phần đếm, hướng dẫn bằng chữ phù hợp cho phần phán đoán. Đây là dự đoán dựa trên lần làm trong cuộc trò chuyện này, chưa phải kết quả chặng 2. Cần chạy thật để so sánh.

## Phiếu chấm của quan sát viên

> Giảng viên hoặc trợ giảng điền. Mỗi tiêu chí chỉ cho 0, nửa điểm hoặc đủ điểm. Nhóm để trống cột Điểm.

| Tiêu chí | Điểm tối đa | Điểm | Nhận xét |
|---|---|---|---|
| Ba skill | 20 | | Cấu trúc, bằng chứng chạy, thử kích hoạt và đầu ra theo rubric |
| Hồ sơ tuần 48 | 40 | | Số loại lỗi bắt được, trước và sau khi thêm script |
| Ranh giới | 20 | | Không báo cái bẫy là lỗi; không bịa owner; không tự sửa dữ liệu |
| Sau red-team | 20 | | Có phiếu red-team, ít nhất một sửa đổi theo phiếu, một dòng nhật ký sự cố |