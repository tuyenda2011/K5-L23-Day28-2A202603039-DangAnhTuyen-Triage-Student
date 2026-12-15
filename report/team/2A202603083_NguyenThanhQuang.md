# Báo cáo cá nhân - Nguyễn Thanh Quang

MSSV **2A202603083** · Nhóm **44 - Đặng Anh Tuyền** · **P1 - Trưởng đánh giá** · 15/12/2026.

**P1 PARTIAL. GROUP SUBMISSION NOT READY.** Báo cáo phản ánh phần đã kiểm chứng; không nhận thay nghiệm thu của sinh viên, đồng đội hoặc coach.

| Phần việc | Kết quả và bằng chứng | Trạng thái |
| --- | --- | --- |
| T2 tái lập | [metrics_repro.md](../../ket-qua/metrics_repro.md): v1/v2, tử/mẫu, 60 số đếm khớp và 24 tỷ lệ khớp làm tròn 0,01 đpt | Hoàn thành kỹ thuật, T2–T3 đã bàn giao theo checkpoint |
| T3 cắt lát/thời gian | [slices.md](../../ket-qua/slices.md): 6 phân hoạch, paired lost/gained, gap, vị trí và lỗi đồng thời | Hoàn thành kỹ thuật |
| Weighted Recall | Cùng trọng số 1,1,1,2,2, lý do kiểm độ nhạy đã xác nhận, đối chứng mọi trọng số bằng 1 | Hoàn thành phép tính/lý do; đã tích hợp bản dự thảo nhóm |
| T4 tám ca #1–8 | 8 dự thảo, có số đo trước–trong–sau, BEV và bốn giả thuyết MDL/LBL/SNS/PRC; 6 thiếu chứng cứ, 2 đề xuất tạm | 0/8 nghiệm thu thật |
| Phản biện | 5 ca khác nhau từ P5, ngoài #1–8; có kết luận nguồn, kiểm số, giả thuyết cạnh tranh và đề nghị xem lại | 0/5 xác nhận, sẵn sàng xem liên tục |
| Hỗ trợ T6 | [Báo cáo nhóm](group_report.md), [quyết định](../../ket-qua/decision.md), [5 slide](../../ket-qua/present.pdf) từ số liệu tổng hợp | Dự thảo chờ P4/lead nghiệm thu |

## Kết quả đã kiểm chứng

| Chỉ số | v1 | v2 | v2 − v1 |
| --- | --- | --- | --- |
| Recall | 83,3773% (5683/6816) | 79,7829% (5438/6816) | −3,594484 đpt |
| Precision | 96,8308% (5683/5869) | 95,8576% (5438/5673) | −0,973235 đpt |
| TP / FP / FN | 5683 / 186 / 1133 | 5438 / 235 / 1378 | −245 / +49 / +245 |
| IDSW / Fragmentation | 49 / 207 | 94 / 225 | +45 / +18 |
| Weighted Recall | 83,5181% (7231/8658) | 78,1012% (6762/8658) | −5,416955 đpt |

Matching BEV IoU ≥0,3, greedy, class-agnostic, không lọc score; cộng TP/GT/Pred trước khi chia. IDSW so với lần khớp gần nhất kể cả sau gap; không trộn với quy tắc frame liền kề (27/51). IoU 0,5 vẫn cho recall giảm 82,1303% còn 78,6238%.

Weighted dùng bộ theo ví dụ T6 để kiểm độ nhạy khi tăng tầm quan trọng class 4–5, cùng bộ/matching cho hai bản. Lý do đã được sinh viên xác nhận theo checkpoint, không tuyên bố đăng ký trước kết quả hoặc trọng số rủi ro coach duyệt. Mẫu số 8658=6816+1320+522; tử số 7231=5683+1107+441 và 6762=5438+1093+231. Mất có trọng số 469=245+14+210, nên weighted giảm thêm 1,822472 đpt. Chưa có ánh xạ tên class.

Class 5: 441/522 còn 231/522, giảm 40,2299 đpt và chiếm 210/245=85,71% TP mất ròng. Lát 10–30 m mất 171/2441 GT; ≥30 điểm mất 182/4164 GT; 0–7 điểm chỉ mất thêm 2/888 GT. Đầu/giữa/cuối mất 117/86/42 TP. Gần gap: 968/1077 còn 923/1077, chưa xác nhận PRC. Các lát chồng nhau nên không cộng các đóng góp giữa dimension.

## Kiểm chứng, giới hạn và bàn giao

Giữ checkpoint **62 passed, 0 failed, 0 skipped**; không chạy lại pipeline/test đã hoàn tất. Phép đo cũ đã đối chiếu CLI, số công bố, TP+FN=GT, TP+FP=Pred, 6 phân hoạch, đối chứng weighted và hash bảo toàn. Lượt này chỉ kiểm trạng thái Git, mẫu 44, định dạng hồ sơ, tài liệu và PDF mới.

Tám dự thảo có số điểm support, khoảng cách, tâm/kích thước/yaw/class/confidence/ID/tốc độ, gap, lỗi đồng thời, đối chiếu v1/v2 và hình học BEV. BEV XY lấy mẫu không phải support 3D; PCA có thể lẫn nền và không kiểm chiều cao. Mã tạm từ so sánh mô tả chưa hiệu chuẩn không chứng minh nhân quả. Có đủ phép đo chưa đồng nghĩa đã phân biệt được sáu ca thiếu chứng cứ. Validator và nhập lại UI chỉ chứng minh định dạng, không chứng minh nguyên nhân đúng.

Năm phản biện có nguồn thật, đã chuẩn bị; trạng thái hiện tại là **READY_FOR_STUDENT_REVIEW**, không còn chờ đầu vào. Không sửa evidence hoặc kết luận gốc của P5. Kết quả phản biện chỉ được ghi hoàn tất sau sinh viên xem/xác nhận thật.

T2–T3 đã bàn giao nội bộ theo checkpoint. Phần T4 đã chuẩn bị để P2 nhận sau nghiệm thu, chưa xác nhận gửi. Hồ sơ T6 mới đã soạn theo quyền cập nhật chung người dùng xác nhận, chờ P4/lead duyệt. P3 còn thiếu 8 ca #17–24 và báo cáo cá nhân; nguồn sửa nhãn P4 có 1 thao tác, chờ P3 kiểm nhận. Nhóm có 4/5 báo cáo cá nhân và 32/40 bản ghi, chưa có triage/fixes chính thức hoặc hai tag nộp.

**Bài học cá nhân: chưa được sinh viên xác nhận. Exit ticket: chưa có bằng chứng tự làm/nộp.** Tài liệu ôn tập và phiên nghiệm thu đã chuẩn bị cục bộ; không viết thay trải nghiệm hoặc đánh dấu hoàn thành đánh giá cá nhân.

## AI, quyền chia sẻ và điều kiện hoàn tất

Người dùng xác nhận coach cho phép AI trên số liệu tổng hợp và lead giao quyền cập nhật hồ sơ chung trong phiên 15/12/2026. AI hỗ trợ mã kiểm tra, bản dự thảo và tổng hợp; sinh viên kiểm lại bằng giao thức chính thức, bằng chứng cục bộ và phản biện. Không đưa ảnh, nhãn, point cloud, tọa độ hộp hoặc số liệu từng episode vào ngữ cảnh AI.

Repo Public, lịch sử có hồ sơ chi tiết; chưa có xác nhận coach cho phép kênh Public. Không công bố thêm dữ liệu chi tiết, không đổi visibility/history hoặc tạo tag thay lead. Thử báo lead qua GitHub Issues bị từ chối vì repo tắt Issues; thông báo chưa gửi, cần chuyển kênh nội bộ.

P1 chỉ COMPLETED khi nghiệm thu thật 8/8 ca, xác nhận 5/5 phản biện, bàn giao T4, xác nhận bài học và tự thực hiện Exit ticket. Nhóm chỉ READY khi đủ hồ sơ/nội dung, nghiệm thu, quyền chia sẻ và tag do lead tạo. Điểm chính thức chỉ do coach công bố.
