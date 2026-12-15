# Báo cáo cá nhân · Day 28

- Họ và tên: **Đặng Anh Tuyền**
- MSSV: **2A202603039**
- Mã nhóm: **44**
- Vai trò: **P5 – Điều phối**

## Việc đã làm

Em kiểm tra thông tin và phân công trong `TEAM.md`, lập bảng theo dõi hồ sơ để theo dõi các mốc nộp và ghi lại những tệp nhóm còn thiếu.

Ở T4, em phụ trách [8 episode #33–40 trong bản gộp](../../ket-qua/triage.json). Kết quả gán gồm 2 MDL, 5 SNS và 1 LBL. Em đã so sánh v1/v2, xem BEV tại 32 lượt frame và ghi bằng chứng cho từng ca. Ngoài ra, em kiểm tra thêm 5 ca #25–29 (nhận xét ở cuối báo cáo này) của P4, xem 20 lượt frame BEV và viết nhận xét. Đã đối chiếu bản P4: 4/5 ca cùng mã, ca #27 khác mã; ca #25 cùng mã nhưng khác cách giải thích. Chưa có xác nhận P4 đồng ý đổi kết luận.

Em cũng đã soạn đủ 3 câu exit ticket. Phần P5 trước đó đã commit/push. Lượt cập nhật báo cáo và rà soát hồ sơ hiện tại chưa stage hoặc commit; exit ticket và LMS chưa ghi nhận đã nộp.

## Kết quả kiểm tra và điều học được

`check_setup.py` báo **Sẵn sàng.** Mẫu nhóm 44 khớp đủ 40/40 ca lấy từ 1009 episode. Khi so hai phiên bản, em dùng cùng nhãn, frame và ngưỡng BEV IoU 0.3.

Trong 8 ca được giao, v2 bỏ sót 46/46 hộp/frame lỗi, còn v1 bỏ sót 33/46 trên đúng tập đó. Chênh lệch 13 hộp/frame nằm ở hai ca MDL, lần lượt là 11 và 2. Đây chỉ là mẫu lỗi đã chọn từ v2, chưa thể dùng để kết luận recall hoặc tỷ lệ nguyên nhân của toàn bộ dữ liệu.

Em thấy cần phân biệt số frame với số episode. Một ca kéo dài trong khoảng 8 frame nhưng chỉ có 4 frame lỗi; ca khác lỗi 13 frame vẫn chỉ tính là 1 episode. Nếu đếm toàn bộ khoảng đầu–cuối sẽ làm sai số frame lỗi.

Một điểm nữa là gần khoảng đứt dữ liệu chưa chắc do quy trình. Ở sequence đã kiểm, tỷ lệ miss quanh gap là 63/263 = 23.95%, thấp hơn 267/892 = 29.93% ở ngoài. Vì vậy cần xem từng track, timestamp và BEV trước khi gán PRC.

## Những chỗ còn chưa chắc

Em đã xem tổng cộng 52 lượt frame BEV cho phần gán và nhận xét, có cả frame trước/sau lỗi để so sánh. IoU được kiểm trên đủ 46 hộp/frame lỗi P5. Timestamp CSV khớp mốc ego, nhưng vẫn có thể có lệch nội dung mà chỉ kiểm timestamp chưa phát hiện được.

Ca #35 hiện gán LBL tạm vì nhãn không có điểm hỗ trợ, nhưng chưa loại được che khuất. Một số ca SNS cũng cần LiDAR đầy đủ để kiểm thêm. Đặc biệt, có ca xa không thấy điểm trên BEV dù `support.csv` vẫn ghi có điểm và dự đoán vẫn khớp. Vì vậy em không dùng ảnh BEV trống để khẳng định nhãn sai hoặc cảm biến mất dữ liệu. Chưa chốt thao tác sửa nhãn nào trong phần P5. Đề xuất P3 xóa ca #35 vẫn chưa đủ căn cứ nên không đưa vào bản sửa chờ kiểm.

Bản chung đã có đủ 40/40 ca và giữ nguyên 8 ca P5. Em đã cập nhật checklist, đối chiếu bản P4 và rà 8 đề xuất sửa nhãn; kết quả nằm trong báo cáo cá nhân P3. Báo cáo nhóm, decision và slide đã đồng bộ để người dùng đọc lại. Còn cần nhận bản FINAL P1, xử lý các điểm chưa thống nhất và chốt hồ sơ với nhóm trước khi tạo tag. Ảnh BEV và mã Python kiểm tra được giữ cục bộ, không đưa lên Git.


## Phản biện 5 ca

Nhóm **44**, MSSV **2A202603039**. Em kiểm các ca #25–29 của P4 bằng CSV, so v1/v2 và xem 20 lượt frame BEV. Đã đối chiếu với 8 ca P4 đã có trong `ket-qua/triage.json`. Các mã dưới đây là nhận xét của em, chưa phải kết luận chung.

Ngưỡng khớp là BEV IoU ≥ 0.3, khớp tham lam và không xét class. Số điểm trung vị tính trên khoảng đầu–cuối episode; số frame lỗi lấy từ danh sách `frames`.

| # | Episode | Nhận xét từ dữ liệu | Cần kiểm thêm |
| --- | --- | --- | --- |
| 25 | `03-fp-P20133-23` | Nghi LBL do nhãn lệch hộp. Có 8 frame FP ở 23–30, trung vị 148 điểm, thấp nhất 49, score 0.954. BEV 22,23,27,30 cho thấy hộp dự đoán có cụm điểm nhưng nhãn lân cận lệch. IoU với L1261 từ 0.643 ở frame 21 giảm còn 0.386 ở 22, 0.245 ở 23, rồi lên 0.929 ở 31. Ở frame 23, tâm nhãn lệch khoảng 2.46 m theo y so với dự đoán. | Chưa thể gọi là thiếu nhãn vì đã có nhãn gần đó. Cả v1/v2 có hộp cùng vị trí ở các frame đã xem. Cần so chuyển động nhãn với ego và các track khác để phân biệt lỗi riêng track với PRC. Chưa đề xuất thêm nhãn. |
| 26 | `03-miss-L1262-27` | Nghi SNS: cả hai bản miss 3/3, số điểm 15,17,20; xa trung vị 32.18 m. Đã xem BEV 26,27,29,31. Các frame 27,28,29 vẫn có dự đoán gần nhãn nhưng IoU chỉ 0.259,0.201,0.294. Đến frame 31, số điểm tăng lên 102 và IoU đạt 0.844. | Miss ở đây là do IoU dưới 0.3, không phải hoàn toàn không có dự đoán. Điểm thưa có thể làm hộp lệch, nhưng cũng cần xét MDL hoặc LBL. Cần LiDAR đầy đủ để phân biệt. |
| 27 | `04-fp-P20285-39` | Nghi MDL: FP ở cả 3 frame 39–41, support đều 0, score 0.417, xa trung vị 9.88 m. BEV 38–41 cho thấy hộp v2 không có cụm điểm trong hộp hoặc vùng mở rộng mỗi cạnh 1 m, trong khi vật thể lân cận vẫn có điểm. IoU với mọi nhãn và hộp v1 đều 0 ở 39–41. | Dữ liệu nghiêng về hộp ảo của v2. Nếu quan sát bổ sung cho thấy vật thể thật ít phản xạ thì cần xét lại LBL; chưa sửa nhãn để khớp v2. |
| 28 | `03-miss-L1335-39` | Nghi SNS gây miss. Cả v1/v2 miss 12/12, support 0, xa trung vị 38.66 m. Đã xem BEV 39,43,50,51: vùng hộp trống trong đoạn lỗi, đến 51 có lại 30 điểm và cả hai bản khớp IoU 0.750. Diễn biến giống ca #33 cùng sequence. | Yaw nhãn nhảy 178.8 độ cũng cần kiểm, nhưng quay hộp 180 độ không đổi vùng hình chữ nhật trên BEV, nên chưa giải thích được các miss. Cần tách vấn đề hướng nhãn khỏi việc mất điểm, đồng thời kiểm khả năng nhãn hoặc nội dung bị lệch. |
| 29 | `04-miss-L1246-20` | Nghi MDL: v2 miss ở 20,21,22,24, v1 chỉ miss 1/4. Đã xem BEV 19,20,22,24. Frame 20 và 22 có cụm rõ, support 590 và 1058; IoU v1 là 0.897,0.902 còn v2 đều 0. Frame 24 chỉ còn 64 điểm và cả hai bản miss. Không sát gap. | Chưa quy chắc frame 24 cho MDL. Frame 23 không lỗi, nên episode chỉ có 4 frame lỗi. Nhãn có bước yaw 29.5 độ và diện tích 0.96 m²; cần kiểm các thay đổi này trước khi loại hẳn LBL. |

Em đã so từng mã với bản P4: 4/5 cùng mã, #27 còn khác mã. Chưa có xác nhận P4 đồng ý đổi kết luận. Số điểm XY trên BEV chỉ là mẫu hiển thị, không thay thế `support.csv`. Ảnh và mã kiểm nằm ở `local/p5_bev/`, không đưa lên Git. Các ca chưa chắc đã ghi rõ cách kiểm thêm, nên vẫn có thể bàn giao bản nhận xét này.


### Đối chiếu bản P4 đã nhận

| Ca | Mã P4 | Nhận xét P5 | Kết quả đối chiếu |
| --- | --- | --- | --- |
| #25 | LBL | LBL tạm | Cùng mã, khác cách giải thích: có L1261 gần dự đoán và lệch tâm, chưa đủ để gọi chỉ là thiếu nhãn. |
| #26 | SNS | SNS | Cùng mã; bổ sung rằng vẫn có dự đoán nhưng IoU thấp hơn 0.3. |
| #27 | SNS | MDL | Chưa thống nhất: hộp FP riêng v2 có 0 điểm, không phải nhãn thiếu điểm. Cần phân biệt hộp ảo với vật thể ít phản xạ. |
| #28 | SNS | SNS | Cùng mã cho miss; lật yaw là vấn đề nhãn cần xét riêng. Chưa đủ căn cứ xóa nhãn. |
| #29 | MDL | MDL | Cùng mã; frame 24 cả hai bản miss nên không quy chắc toàn bộ episode cho suy giảm riêng v2. |

### Phạm vi số đo để trả lời nhận xét P1

IoU trong phần P5 là **IoU lớn nhất giữa một hộp nhãn và tất cả hộp dự đoán ở đúng frame**, tính riêng v1/v2, kể cả giá trị dưới ngưỡng khớp 0.3. Nó không phải trung bình IoU của các cặp đã khớp trong summary episode. Ví dụ: #36 tại f1/f2 có max IoU v1 0.845/0.847, v2 đều 0; #38 max IoU v2 lớn nhất trên 13 frame lỗi là 0.077. Số miss v1/v2 vẫn lấy theo phép ghép greedy chính thức, không đổi cách đếm vì có ứng viên dưới ngưỡng.

Điểm của từng frame lấy từ `support.csv` theo nguồn label, sequence, frame và track. Trung vị của episode do evalkit tính trên cả khoảng f0-f1; #39 có 4 frame lỗi nhưng khoảng dài 8 frame, nên trung vị 24 điểm không phải trung vị riêng bốn frame lỗi. Đếm XY trên BEV chỉ dùng để xem bối cảnh, không thay số điểm hỗ trợ 3D.

Báo cáo P1 nói có nhận xét chi tiết về 9 phát biểu số, nhưng tệp chi tiết đó chưa có trong workspace này. Phần trên làm rõ phương pháp P5; chưa khẳng định đã giải quyết từng ý trong tệp chưa nhận được. Không sửa dữ liệu của P1 hoặc tự coi hai bên đã thống nhất.


## Theo dõi mốc nộp

| Mốc | Hồ sơ | Trạng thái trước khi người dùng kiểm lại |
| --- | --- | --- |
| 10′ | TEAM, setup | Đã kiểm đủ thông tin nhóm 44. |
| 30′ / 45′ | Metrics, slices | Đủ tệp và số liệu. |
| 90′ | Sample, triage | Đủ 40/40 ca, đúng mẫu, không trùng; mã tạm vẫn cần nhóm chốt. |
| 110′ | Fixes, tag fixes-d28 | Có bản 0 thao tác sau rà soát; chưa tạo tag. |
| 135′ | Báo cáo nhóm/cá nhân, decision, present, tag nop-d28 | Đủ tệp để đọc lại, chưa chốt tag. |
| 175-180′ | Exit ticket | P5 có đủ 3 câu, giữ cục bộ để gửi riêng; chưa ghi nhận gửi. |
| Hạn LMS | URL repo nhóm | Chưa xác nhận đã nộp. |

Cần P1/P2 đối chiếu bản FINAL của Quang với phần còn ghi dự thảo trong bản gộp, P3/lead xem lại căn cứ sửa nhãn và P4 bổ sung phần phản biện riêng nếu đã làm. Chưa đặt giờ tuyệt đối vì chưa có giờ bắt đầu buổi.

Hồ sơ nộp chỉ giữ các đường dẫn trong SUBMISSION.md. Bản gán riêng đã có trong triage.json; nhận xét P5 và bảng rà sửa nhãn đã gộp vào báo cáo cá nhân tương ứng. Exit ticket P5 được giữ ở local/submission_cleanup_20261215/ket-qua/ để gửi riêng. Mã Python và ảnh kiểm chỉ lưu cục bộ. Lượt dọn hồ sơ này chưa stage, commit hoặc push.
