# Phiếu săn lỗi · 10 dòng · Chu trình 1 · Nhóm cá nhân 03611

> File: `du-lieu/chuyen_di_10_dong.csv`. Làm theo cặp trong 8 phút, rồi đổi phiếu với cặp bên cạnh để chấm chéo.
> Mỗi dòng ghi đúng một trong ba chữ: **Lỗi** (chắc chắn sai theo một quy tắc đã biết), **Nghi vấn** (bất thường, cần nghiệp vụ xác nhận), **Sạch**.
> Dòng Lỗi hoặc Nghi vấn ghi một trong sáu chiều: Chính xác, Đầy đủ, Nhất quán, Kịp thời, Duy nhất, Hợp lệ. Bằng chứng là cột và giá trị cụ thể, không viết "trông lạ".
> Cột "Phe thấy đau nhất" ghi Marketing, Tài chính hoặc Data Science: lỗi này làm hỏng quyết định của ai.

| Dòng | Chuyến | Lỗi hay nghi vấn | Chiều | Bằng chứng | Phe thấy đau nhất |
|---|---|---|---|---|---|
| 1 | CX1001 | Sạch | Sạch | Sạch | Sạch |
| 2 | CX1002 | Lỗi | Đầy đủ | gia_cuoc_vnd trống với trang_thai = hoan_thanh | Tài chính |
| 3 | CX1003 | Lỗi | Nhất quán | kenh = "Doi tac" trong khi các dòng khác là doi_tac | Marketing |
| 4 | CX1004 | Lỗi | Hợp lệ | ket_thuc_luc 08:05 sớm hơn dat_luc 08:20 | Data Science |
| 5 | CX1005 | Nghi vấn | Kịp thời | ghi_nhan_luc 2026-11-25 10:15, trễ 3 ngày so với chuyến kết thúc 2026-11-22 09:01 | Tài chính |
| 6 | CX1005 | Lỗi | Duy nhất | chuyen_id CX1005 xuất hiện hai lần; dòng này có ghi_nhan_luc 2026-11-22 09:02, còn dòng 5 là 2026-11-25 10:15. Nếu cộng cả hai, doanh thu 112000 bị tính gấp đôi | Tài chính |
| 7 | CX1007 | Nghi vấn | chính xác | gia_cuoc_vnd = 47, thấp bất thường so với 41000–112000 của các chuyến khác; có thể thiếu ba số 0 (47000) | Tài chính |
| 8 | CX1008 | Nghi vấn | Hợp lệ | tai_xe_id = "TX0023-B" không đúng định dạng TX + 4 số; không khớp được với hồ sơ tài xế | Data Science |
| 9 | CX1009 | Lỗi | Hợp lệ | ket_thuc_luc 2026-12-22 09:05 nằm sau ghi_nhan_luc 2026-11-22 09:06 một tháng, và thời lượng chuyến khoảng 30 ngày | Data Science |
| 10 | CX1010 | Lỗi | Hợp lệ | gia_cuoc_vnd = -45000, giá cước âm | Tài chính |

**Cặp chấm chéo là:** Dòng 5 và dòng 6 (CX1005), vì hai dòng cùng chuyến và cùng giá trị ở mọi cột trừ ghi_nhan_luc.
**Một dòng hai cặp ghi khác nhau, và nhóm chốt thế nào:** Dòng 5 chỉ khác dòng 6 ở ghi_nhan_luc. Đề xuất chốt: giữ dòng 6 (ghi nhận sớm hơn, cùng ngày kết thúc chuyến) làm bản ghi chuẩn, còn dòng 5 đánh dấu Nghi vấn để nghiệp vụ Tài chính xác nhận có phải ghi nhận lại muộn hay không. Đây là đề xuất, cần nhóm xác nhận trước khi áp dụng.
