# Báo cáo cá nhân · Day 28

- Họ và tên: **Đặng Anh Tuyền**
- MSSV: **2A202603039**
- Mã nhóm: **44**
- Vai trò: **P5 – Điều phối**

## Việc đã làm

Em kiểm tra thông tin và phân công trong `TEAM.md`, lập [checklist](../../ket-qua/checklist_P5_DangAnhTuyen.md) để theo dõi các mốc nộp và ghi lại những tệp nhóm còn thiếu.

Ở T4, em phụ trách [8 episode #33–40](../../ket-qua/triage_P5_DangAnhTuyen.json). Kết quả gán gồm 2 MDL, 5 SNS và 1 LBL. Em đã so sánh v1/v2, xem BEV tại 32 lượt frame và ghi bằng chứng cho từng ca. Ngoài ra, em kiểm tra thêm [5 ca #25–29](../../ket-qua/review_P5_DangAnhTuyen.md) của P4, xem 20 lượt frame BEV và viết nhận xét. Hiện chưa có bản gán P4 để đối chiếu ý kiến.

Em cũng đã soạn đủ 3 câu [exit ticket](../../ket-qua/exit_ticket_P5_DangAnhTuyen.md). Các tệp đang ở máy, chưa commit/push, gửi exit ticket hoặc nộp LMS.

## Kết quả kiểm tra và điều học được

`check_setup.py` báo **Sẵn sàng.** Mẫu nhóm 44 khớp đủ 40/40 ca lấy từ 1009 episode. Khi so hai phiên bản, em dùng cùng nhãn, frame và ngưỡng BEV IoU 0.3.

Trong 8 ca được giao, v2 bỏ sót 46/46 hộp/frame lỗi, còn v1 bỏ sót 33/46 trên đúng tập đó. Chênh lệch 13 hộp/frame nằm ở hai ca MDL, lần lượt là 11 và 2. Đây chỉ là mẫu lỗi đã chọn từ v2, chưa thể dùng để kết luận recall hoặc tỷ lệ nguyên nhân của toàn bộ dữ liệu.

Em thấy cần phân biệt số frame với số episode. Một ca kéo dài trong khoảng 8 frame nhưng chỉ có 4 frame lỗi; ca khác lỗi 13 frame vẫn chỉ tính là 1 episode. Nếu đếm toàn bộ khoảng đầu–cuối sẽ làm sai số frame lỗi.

Một điểm nữa là gần khoảng đứt dữ liệu chưa chắc do quy trình. Ở sequence đã kiểm, tỷ lệ miss quanh gap là 63/263 = 23.95%, thấp hơn 267/892 = 29.93% ở ngoài. Vì vậy cần xem từng track, timestamp và BEV trước khi gán PRC.

## Những chỗ còn chưa chắc

Em đã xem tổng cộng 52 lượt frame BEV cho phần gán và nhận xét, có cả frame trước/sau lỗi để so sánh. IoU được kiểm trên đủ 46 hộp/frame lỗi P5. Timestamp CSV khớp mốc ego, nhưng vẫn có thể có lệch nội dung mà chỉ kiểm timestamp chưa phát hiện được.

Ca #35 hiện gán LBL tạm vì nhãn không có điểm hỗ trợ, nhưng chưa loại được che khuất. Một số ca SNS cũng cần LiDAR đầy đủ để kiểm thêm. Đặc biệt, có ca xa không thấy điểm trên BEV dù `support.csv` vẫn ghi có điểm và dự đoán vẫn khớp. Vì vậy em không dùng ảnh BEV trống để khẳng định nhãn sai hoặc cảm biến mất dữ liệu. Chưa có thao tác sửa nhãn nào trong phần P5.

Các tệp đã sẵn sàng bàn giao cho P2/P4. P2 sẽ gộp 8 ca vào `triage.json` chung; việc đối chiếu bản P4 và chốt tag còn chờ hồ sơ nhóm. Ảnh BEV và mã Python kiểm tra được giữ cục bộ, không đưa lên Git.
