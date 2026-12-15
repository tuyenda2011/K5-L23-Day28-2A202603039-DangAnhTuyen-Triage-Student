# Báo cáo cá nhân · Day 28

- **MSSV:** 2A202603025
- **Họ và tên:** Trần Thọ Lâm
- **Mã nhóm và vai trò:** Nhóm 44 — Thành viên (Phụ trách phân loại nguyên nhân gốc và rà soát sửa nhãn cho 8 episode từ #25 đến #32 trong tập mẫu 40 episode)

## Việc đã thực hiện

- **Chặng 3 (Phân loại nguyên nhân gốc — Triage):** Thực hiện phân tích chỉ số LiDAR, khoảng cách, điểm tin cậy và đối chiếu trên khung nhìn BEV cho 8 episode được phân công (#25–#32 trong mẫu 40 episode của nhóm 44), hoàn thiện nhận định kèm dẫn chứng định lượng cho 8/8 episode (gồm 3 trường hợp `MDL`, 3 trường hợp `SNS`, 1 trường hợp `LBL` và 1 trường hợp `PRC`).
- **Chặng 4 (Đề xuất sửa nhãn — Label Fixes):** Rà soát tính hợp lệ của các track nhãn gốc (`L`) trong 8 episode phụ trách trên dữ liệu điểm LiDAR, xác định 1 trường hợp nhãn gốc vẽ hộp tại vùng bị khuất hoàn toàn (0 điểm LiDAR trong suốt 12 frame liên tiếp) và lập 1 đề xuất `delete_label`. Đề xuất này chưa được chốt vì 0 điểm do che khuất chưa chứng minh nhãn thừa.
- **Lưu trữ & Bảo mật kết quả:** Xuất kết quả phần việc cá nhân ra tệp `triage.json` (8 mục) và `fixes.csv` (1 dòng thao tác), bàn giao nội bộ cho nhóm trưởng tổng hợp (không đẩy dữ liệu nhãn/tọa độ VinFast lên kho lưu trữ GitHub công khai theo quy định bảo mật NDA; báo cáo nhóm tổng hợp tại `README.md` / `metrics_repro.md` của repo nhóm).

## Kiểm chứng và điều đã học

- **Kết quả đã kiểm & cách kiểm:** Kiểm chứng chéo 8 episode (#25–#32) bằng cách đối chiếu đồng thời các chỉ số thống kê định lượng (số điểm LiDAR trung vị/nhỏ nhất trong hộp, khoảng cách tới xe thu, điểm tin cậy dự đoán, cờ sát khoảng đứt dữ liệu) với hình ảnh phân bố điểm LiDAR thực tế trên góc nhìn BEV và công cụ kiểm tra cú pháp/tính nhất quán theo thứ tự của bảng sửa nhãn. Kết quả xác nhận 8/8 episode đều có dẫn chứng định lượng đầy đủ và 1/1 dòng đề xuất sửa nhãn đúng cấu trúc; chất lượng sửa vẫn cần kiểm riêng.
- **Điều đã học từ kết quả:** Không phải mọi lỗi `fp` hay `miss` trong bảng đánh giá tự động đều xuất phát từ mô hình. Trong 8 episode kiểm tra, có những trường hợp dự đoán `fp` có mật độ điểm LiDAR rất cao (trung vị 148 điểm, độ tin cậy 0,954) thực chất là vật thể thật bị bỏ sót ở nhãn gốc (`LBL`), hoặc ngược lại có nhãn gốc tồn tại suốt 12 frame nhưng có 0 điểm LiDAR bên trong do bị che khuất (`SNS`), gây phạt oan chỉ số Recall của mô hình nếu không làm sạch nhãn trước khi đánh giá.

## Cập nhật hồ sơ chung và phản biện

Đã có `ket-qua/triage.json` đủ 40 ca, `group_report.md`, `decision.md` và `present.pdf` để nhóm xem lại. Báo cáo và slide đã dùng số liệu 40/40, thay trạng thái thiếu P3 cũ. Số mã đang gán là 14 MDL, 9 LBL, 11 SNS và 6 PRC; chưa phải nguyên nhân chuẩn của coach.

P5 đã đối chiếu 5 ca #25-29 với bản P4: 4 ca cùng mã, ca #27 khác mã (P4 SNS, P5 MDL). Ca #25 cùng LBL nhưng P5 thấy có nhãn lân cận bị lệch, nên chưa thống nhất cách giải thích “thiếu nhãn”. Xem [phần nhận xét trong báo cáo P5](2A202603039_DangAnhTuyen.md). Chưa ghi nhận P4 đã đồng ý hoặc đã hoàn thành phần phản biện riêng 5 ca ngoài phần được giao.

Đề xuất xóa L1335 ở frame 39-50 chưa được nhập vào bản sửa chung: ca này đang gán SNS và chưa có bằng chứng nhãn thừa. Bản sửa nhãn chung sau rà soát hiện có 0 thao tác chốt; các đề xuất ban đầu vẫn được giữ để nhóm đối chiếu. P4/lead cần đọc và chốt nội dung trước khi nộp.


Các tệp triage/fixes riêng đã dọn khỏi thư mục báo cáo sau khi đối chiếu với bản gộp. Hồ sơ nộp dùng `ket-qua/triage.json` và `ket-qua/fixes.csv`; đề xuất sửa nhãn chưa chốt được lưu trong bảng rà soát của báo cáo P3.
