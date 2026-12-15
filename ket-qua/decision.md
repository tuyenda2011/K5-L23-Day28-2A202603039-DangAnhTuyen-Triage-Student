# Quyết định đề xuất - Nhóm 44

**HOLD v2.** Đây là đề xuất để nhóm xem lại, chưa phải quyết định phát hành của coach/lead.

## Căn cứ

- Recall: 5683/6816 xuống 5438/6816, giảm 3,594484 điểm phần trăm.
- Precision: 5683/5869 xuống 5438/5673, giảm 0,973235 điểm phần trăm.
- Recall trọng số: 7231/8658 xuống 6762/8658, giảm 5,416955 điểm phần trăm. Cùng bộ trọng số 1,1,1,2,2 cho v1/v2, dùng để kiểm độ nhạy.
- IDSW tăng 49 lên 94; Fragmentation tăng 207 lên 225.
- Class 5 mất 210/245 TP ròng, recall từ 441/522 còn 231/522. Chưa xác định được phần suy giảm nào do mô hình, nhãn, cảm biến hay quy trình.

## Hồ sơ hiện có

Đã gộp đủ 40/40 ca đúng mẫu 44; không trùng, tất cả có mã hợp lệ và bằng chứng số. Mã đang gán gồm 14 MDL, 9 LBL, 11 SNS, 6 PRC; có cả mã tạm. Đây là mô tả mẫu ưu tiên loại lỗi, chưa phải tỷ lệ nguyên nhân của toàn bộ dữ liệu.

Báo cáo P1 ghi hoàn thành AUTO_REVIEWED 8 ca và 5 phản biện, nhưng các mục P1 trong JSON gộp còn ghi dự thảo. P2 cần đối chiếu bản FINAL được nhắc trong báo cáo. Phản biện P5/P4 còn khác mã ở ca #27; ca #25 cùng mã nhưng khác cách giải thích. Đã ghi các điểm cần kiểm trong hồ sơ phản biện, chưa tự đổi mã của đồng đội.

Đã rà 8 đề xuất sửa nhãn. Hiện chưa đưa thao tác nào vào bản nộp: `fixes.csv` chỉ có header, dùng **0/30 thao tác**. Lý do và bản đề xuất gốc được ghi trong [bảng rà soát trong báo cáo P3](../report/team/2A202603213_LeTrungTa.md). Chưa có kết quả chấm chất lượng nhãn từ coach.

## Điều kiện xem xét lại

1. **Chốt bằng chứng:** P2 đối chiếu bản FINAL của P1 và các ca còn bất đồng. Ca chưa chắc giữ mã tạm, ghi giả thuyết khác và phép đo để phân biệt; không biến kết quả kiểm định dạng thành xác nhận nguyên nhân đúng.
2. **Chốt sửa nhãn:** P3/P4/lead đọc lại 8 đề xuất; chỉ đưa thao tác có căn cứ LiDAR vào `fixes.csv`, tối đa 30 thao tác. Nếu không có sửa đổi đủ căn cứ, có thể giữ 0 thao tác và nêu lý do. Coach xác nhận chất lượng sau sửa.
3. **Kiểm hồi quy:** so v1/v2 trên cùng giao thức và bộ nhãn được xác nhận, tập trung class 5, các track đổi ID và vùng quanh gap. Nếu nhãn đổi, đo lại cả hai phiên bản trên cùng bộ nhãn mới.
4. **Duyệt ngưỡng:** đề xuất lấy v1 làm mốc: recall ≥5683/6816, precision ≥5683/5869, weighted ≥7231/8658, IDSW ≤49, Frag ≤207; class 5 ≥441/522 nếu mẫu số không đổi. Đây là ngưỡng đề xuất, coach/lead cần chốt dung sai và phạm vi áp dụng.

Chỉ xem xét **RELEASE** khi đạt các điều kiện đã được duyệt. Chọn **REWORK** khi xác nhận được lỗi và bên phụ trách sửa: đội mô hình với MDL, P3 với LBL, đội cảm biến với SNS, đội xử lý với PRC. Hồ sơ đủ để rà soát chưa thay thế việc kiểm chất lượng mô hình.

Tag `fixes-d28` và `nop-d28` chưa được tạo trong lượt này. Chưa ghi nhận nộp LMS hoặc nộp exit ticket.
