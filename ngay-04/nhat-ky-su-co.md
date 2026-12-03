# Nhật ký sự cố chất lượng dữ liệu · Nhóm cá nhân - 03611

> Mỗi sự cố một mục, đánh mã DQ-1, DQ-2… theo thứ tự. Lab 4 cần ít nhất một mục cho lỗi nặng nhất của tuần 48.
> Skill 3 nháp, nhóm duyệt. Mỗi lần "vì sao" dẫn một dữ kiện trong danh sách, ví dụ "(D2)". Thiếu dữ kiện thì dừng và ghi **Cần hỏi thêm:**, không bịa.
> Nhánh xương cá chọn một trong: con người, quy trình, hệ thống, dữ liệu đầu vào, đo lường, môi trường.
> Owner là chức danh nghiệp vụ trong `references/owners.md`, không phải Data Engineering hay IT.
> Đổi dòng tiêu đề dưới đây thành `### DQ-1 · <tên ngắn của sự cố>` rồi điền.

### DQ-1 · Đơn vị nghìn đồng lẫn với đồng ở đối tác HK02

| Trường | Giá trị |
|---|---|
| Quy tắc trượt | Chưa có. DQ-R01 đến DQ-R06 không bao phủ đơn vị tiền. Đề xuất thêm thẻ Nhất quán cho `thanh_toan.don_vi` và Hợp lệ cho `chuyen_di.gia_cuoc_vnd` |
| Phát hiện lúc, bởi | Khi kiểm tra tuần 48, qua đối chiếu chéo `thanh_toan` với `chuyen_di` (báo cáo chặng 1). Chưa có ngày giờ phát hiện |
| Mức độ | Mức 1, đề xuất. Sai lệch ảnh hưởng đối soát tài chính, khiến khoản của HK02 sai 1000 lần nếu cộng thẳng |
| Owner | Trưởng phòng Tài chính & Thanh toán. Thông báo thêm: Trưởng phòng Định giá & Chính sách giá, vì 4 dòng `gia_cuoc_vnd` cũng sai |
| SLA | 4 giờ làm việc, báo owner ngay |
| Ảnh hưởng | 15 dòng `thanh_toan` có `don_vi` = `nghin_VND` (ví dụ CX48011 ghi 160 thay vì 160000). 4 chuyến `chuyen_di` có `gia_cuoc_vnd` = 105, 26, 90, 107 (CX48150, CX48192, CX48230, CX48306). Tất cả thuộc kênh `doi_tac`, đối tác HK02 |
| Trạng thái | Mở, chờ owner xác nhận. Không đóng |

**Dữ kiện:**
- D1: `thanh_toan` có 307 dòng `VND` và 15 dòng `nghin_VND`.
- D2: 15 dòng `nghin_VND` đều thuộc chuyến kênh `doi_tac`, đối tác HK02.
- D3: 4 chuyến HK02 (CX48150, CX48192, CX48230, CX48306) có `gia_cuoc_vnd` = 105, 26, 90, 107. Giá trị này là nghìn đồng, trong khi tên cột ghi VND, và `chuyen_di` không có cột đơn vị.
- D4: 11 chuyến HK02 còn lại có `gia_cuoc_vnd` đúng đơn vị đồng (ví dụ 160000), trong khi `so_tien` của thanh toán cho cùng chuyến ghi 160 nghìn đồng.
- D5: hai bảng không dùng cùng một quy ước đơn vị cho cùng một đối tác.
- D6: chưa có dữ kiện về đơn vị HK02 gửi giá, và bước nạp nào có quy đổi đơn vị hay không.

**5 lần vì sao**

1. Vì sao 15 dòng thanh toán ghi 160, 46, 139… mà không có đơn vị đồng? Vì các dòng này có `don_vi` = `nghin_VND`, không được quy về đồng (D1, D2).
2. Vì sao một chuyến HK02 có giá 105 còn chuyến khác có giá 105000 trong cùng cột? Vì `chuyen_di` chỉ có cột `gia_cuoc_vnd` không có đơn vị, nên giá được ghi đúng giá trị nguồn gửi về (D3, D4).
3. Vì sao giá nguồn gửi về không được quy đổi trước khi ghi? **Chưa đủ dữ kiện.** Chưa biết HK02 gửi giá theo đơn vị nào và bước nạp nào có quy đổi (D6). Dừng ở đây, không bịa thêm bước.
4. (Không ghi. Chờ D6.)
5. (Không ghi. Chờ D6.)

**Nguyên nhân gốc (tạm thời):** dữ liệu đầu vào từ đối tác HK02 không được chuẩn hóa về một đơn vị trước khi nạp, và hai bảng lưu theo quy ước khác nhau. · **Nhánh xương cá:** Dữ liệu đầu vào (tạm thời)

**Sửa ở nguồn (đề xuất, chờ owner xác nhận):** chuẩn hóa đơn vị khi nạp dữ liệu HK02, quy đổi nghìn đồng sang đồng trước khi ghi. Owner xác nhận giá đúng cho từng dòng rồi mới sửa dữ liệu gốc. · **Quy tắc mới (đề xuất):** Nhất quán cho `thanh_toan.don_vi` thuộc danh mục đang hiệu lực; Hợp lệ cho `chuyen_di.gia_cuoc_vnd` không nhỏ hơn ngưỡng owner duyệt (đề xuất 1000, chưa duyệt) · **Cần hỏi thêm:** (1) HK02 gửi giá theo đơn vị nào, có ghi trong hợp đồng hoặc đặc tả nạp không? (2) Bước nạp nào quy đổi đơn vị, do ai phụ trách? (3) Owner Tài chính xác nhận khoản thu thực tế của 15 chuyến là bao nhiêu đồng? (4) Tuần khác có chuyến HK02 nào cùng lỗi không?