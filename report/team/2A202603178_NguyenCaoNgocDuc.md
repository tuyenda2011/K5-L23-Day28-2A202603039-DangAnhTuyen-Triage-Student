# Báo cáo cá nhân · Day 28

- Nguyễn Cao Ngọc Đức · MSSV 2A202603178 · Lớp L2
- Email `26ai.ducncn@vinuni.edu.vn`
- Nhóm 44 · P2 – Trưởng phân loại

## Việc đã thực hiện

Ở T4, mình chuẩn bị mẫu cố định của nhóm 44 và phân loại dự thảo 8 episode ở vị trí #9–16 bằng số liệu. Cả 8 ca đều có mã nguyên nhân và bằng chứng bằng số. Phân bố dự thảo là 5 MDL, 2 LBL và 1 SNS.

Với lệch class và yaw, mình đối chiếu nhãn với cả hai phiên bản dự đoán. Với đổi ID, mình kiểm tra tính liên tục theo frame, chuyển động đã bù ego, số điểm LiDAR và khoảng đứt dữ liệu. Các mã là nhận định từ số liệu, đang chờ đối chiếu trên BEV.

## Kiểm chứng và điều đã học

Mẫu CLI và mẫu của giao diện trùng cả 40 vị trí. Khi tạo lại bản phân loại P2, tám ca khớp đúng thứ tự #9–16 và JSON khớp từng byte với bản đã kiểm. `check_setup.py` đạt và bộ kiểm thử có 9/9 bài đạt. AI hỗ trợ phân tích số liệu cục bộ. Mình kiểm lại bằng công cụ gốc và chạy tái lập độc lập với tệp bàn giao.

Đổi ID là biểu hiện lỗi, còn nguyên nhân có thể nằm ở tracker, nhãn hoặc dữ liệu đầu vào. So với v1 và kiểm khoảng đứt giúp tránh quy tất cả ca đổi ID cho mô hình.

## Phản biện và hợp nhất

Mình đã phản biện 5/5 ca của P4 (#25–29) bằng đối chiếu v1/v2 trên các frame có lỗi, kết hợp số điểm LiDAR, khoảng cách và thời điểm đứt dữ liệu. Ba ca cho giả thuyết cùng hướng, hai ca còn khác mã đề xuất và cần đối chiếu lại trên BEV. Bản nhận xét chi tiết được giữ để bàn giao nội bộ.

Bản `ket-qua/triage.json` trên repo hiện đã đủ 40/40 ca của cả nhóm, gồm đúng 8 ca P2 ở vị trí #9-16. Lượt rà soát điều phối kiểm được 40 mã không trùng, đúng mẫu 44, đủ 40/40 bằng chứng có số. Mã đang gán gồm 14 MDL, 9 LBL, 11 SNS và 6 PRC, có cả mã tạm. Đây là cập nhật theo tệp đã nhận, không phải xác nhận mọi nguyên nhân đã đúng.

## Phần còn lại

- Đối chiếu trên BEV các nhận định dự thảo và hai điểm còn khác với P4.
- Đối chiếu bản FINAL của P1 được nhắc trong báo cáo với phần P1 còn ghi trạng thái dự thảo trong bản gộp.
- Chốt các điểm còn bất đồng trước khi xuất bản T4 chính thức; giữ mã tạm khi chưa đủ chứng cứ.
