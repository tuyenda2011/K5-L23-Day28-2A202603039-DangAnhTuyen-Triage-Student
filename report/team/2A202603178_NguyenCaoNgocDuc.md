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

Bản gộp cục bộ có 24/40 ca của P2, P4 và P5, đủ 24/24 bằng chứng bằng số và 0 mục trùng. Mẫu lấy từ `sample40.json` trên `main` khớp mẫu nhóm 44 đã kiểm.

## Phần còn lại

- Đối chiếu trên BEV các nhận định dự thảo và hai điểm còn khác với P4.
- Nhận hai bản phân loại của P1 và P3, hợp nhất và kiểm 40/40 ca có mã và bằng chứng bằng số trước khi xuất bản T4.
