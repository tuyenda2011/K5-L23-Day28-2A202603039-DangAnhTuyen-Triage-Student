# Báo cáo cá nhân - Nguyễn Thanh Quang

MSSV **2A202603083** · Nhóm **44 - Đặng Anh Tuyền** · **P1 - Trưởng đánh giá** · 15/12/2026.

**P1 PARTIAL — chưa nghiệm thu.** T2–T3 và Weighted Recall giữ kết quả đã kiểm chứng. Tám dự thảo và năm phản biện đã chuẩn bị, còn xác nhận cá nhân, làm rõ phạm vi số liệu nguồn P5 và bàn giao T4 thực tế. Báo cáo tổng hợp này không xác nhận P1 hoàn thành hoặc cả nhóm đã nộp bài.

## Việc đã thực hiện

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

## Kiểm chứng và điều đã học

Giữ checkpoint **62 passed, 0 failed, 0 skipped**; không chạy lại pipeline/test đã hoàn tất. Phép đo cũ đã đối chiếu CLI, số công bố, TP+FN=GT, TP+FP=Pred, 6 phân hoạch, đối chứng weighted và hash bảo toàn. Lượt hoàn thiện kiểm nguồn P5 với remote hiện tại, số trong evidence tự động với nguồn phép đo, đủ bốn giả thuyết, schema/mẫu 44 và tính nhất quán số tổng hợp. Bổ sung 164 bản ghi hình học theo frame cho 13 phiếu cục bộ (tọa độ XYZ, kích thước, yaw, class, ID, confidence, support/khoảng cách nếu có); không chạy lại matching hoặc đổi dữ liệu gốc.

Tám dự thảo có số điểm support, khoảng cách, tâm/kích thước/yaw/class/confidence/ID/tốc độ, gap, lỗi đồng thời, đối chiếu v1/v2 và hình học BEV. BEV XY lấy mẫu không phải support 3D; PCA có thể lẫn nền và không kiểm chiều cao. Mã tạm từ so sánh mô tả chưa hiệu chuẩn không chứng minh nhân quả. Có đủ phép đo chưa đồng nghĩa đã phân biệt được sáu ca thiếu chứng cứ. Validator và nhập lại UI chỉ chứng minh định dạng, không chứng minh nguyên nhân đúng.

Năm phản biện có nguồn thật, đã chuẩn bị; trạng thái hiện tại là **READY_FOR_STUDENT_REVIEW**, không còn chờ đầu vào. Nguồn P5 ghim commit và SHA-256, đã đối chiếu lại với remote `fccb2b2418998c9fc9398709e316fc4faa415275`; năm ca khác nhau và ngoài phần P1. Bốn trường số nhận diện được khác summary episode và chưa khớp các frame/cửa sổ sẵn có ở độ chính xác đã viết; một ca chưa có trường số được bộ phân tích nhận diện. Bảng đối chiếu cục bộ nêu số nguồn, số chính thức, tập dòng/phía/track, phiên bản, phép gộp và việc cần P5/sinh viên làm rõ. Phạm vi chưa kiểm hết không chứng minh số nguồn sai; không tự đổi kết luận gốc của P5. Đề xuất phản biện và lý do đã bổ sung giới hạn này, nhưng kết quả chỉ hoàn tất sau khi sinh viên xem/xác nhận thật.

T2–T3 đã bàn giao nội bộ theo checkpoint. Phần T4 đã chuẩn bị để P2 nhận sau nghiệm thu, chưa xác nhận gửi. Hồ sơ T6 đã soạn theo checkpoint trước, chờ P4/lead duyệt. P2 giữ triage/sample chung, P3 giữ fixes, P4 giữ báo cáo/quyết định/slide và P5 giữ tag/nộp bài; việc hoàn thành phần kỹ thuật P1 không thay cho nghiệm thu các phần này.

Phiên duy nhất tại `http://127.0.0.1:8844/` có tám ca P1, năm phản biện, nguồn P5 chỉ đọc, số/evidence điền sẵn và tài liệu ôn tập. Kiểm tra trình duyệt cục bộ đã điều hướng đủ 13 ca và 52 mốc frame; nhập/xuất lại bằng giao diện chính thức và tải lại localStorage PASS. Ứng dụng chặn nghiệm thu/xuất khi thiếu xác nhận sinh viên; tự động hóa tạo **0** xác nhận. Bản triage đã nghiệm thu chưa được xuất, bản bàn giao P2 mới được chuẩn bị. Các phép kiểm và ledger chỉ nằm trong `local/`, không phải tệp nộp công khai.

**Bài học cá nhân: có dự thảo, chưa được sinh viên xác nhận. Exit ticket: chưa có bằng chứng tự làm/nộp.** Dự thảo ngắn đã đưa vào ô bài học trong cùng phiên: tái lập Recall/Precision, slices, Weighted Recall, class 5, bốn nguyên nhân, bằng chứng định lượng, giới hạn tự động hóa/validator và kiểm lại gợi ý AI. Nội dung dựa trên phần việc có bằng chứng, chờ sinh viên đọc/sửa trước khi đưa vào báo cáo như bài học của mình. Tài liệu ôn đủ ba câu Exit ticket và ví dụ tổng hợp về episode/frame đã sẵn sàng; không phải bài làm được nộp thay sinh viên.

## Sử dụng AI, quyền chia sẻ và phần còn lại

Tôi sử dụng AI như một công cụ hỗ trợ xây dựng mã đo/kiểm tra, chuẩn bị dự thảo và tổng hợp số liệu cho phần việc P1. Tôi chỉ cung cấp số liệu tổng hợp và trạng thái; dữ liệu từng ca được xử lý bằng chương trình chạy cục bộ, không đưa ảnh, nhãn, point cloud, tọa độ hoặc evidence riêng vào chat. Quy trình kiểm chứng gồm đối chiếu giao thức chính thức, truy vết nguồn số đo, kiểm tra bảo toàn đầu vào và thử nhập/xuất lại kết quả. Tôi cần trực tiếp xem bằng chứng, cân nhắc các giả thuyết cạnh tranh và tự quyết định trước khi nghiệm thu; kết quả kiểm tra tự động chưa xác nhận nguyên nhân đúng hoặc thay thế việc quan sát của tôi.

Repo GitHub hiện Public. Lượt hoàn thiện này chỉ cập nhật báo cáo cá nhân với số tổng hợp và trạng thái; giữ nguyên `metrics_repro.md`, `slices.md` và công việc của đồng đội. Hồ sơ chi tiết tiếp tục giữ trong `local/`, cùng với dữ liệu đầu vào và thông tin cấu hình riêng nằm ngoài Git. Việc cập nhật báo cáo không đồng nghĩa T4 đã được nghiệm thu hoặc hồ sơ nhóm đã được nộp; chia sẻ bằng chứng chi tiết vẫn cần tuân theo kênh do coach duyệt.

P1 còn cần sinh viên nghiệm thu 8/8 ca, xác nhận 5/5 phản biện, tự viết/xác nhận bài học và thực hiện Exit ticket; sau đó xuất và bàn giao T4 qua kênh nội bộ được lớp duyệt. Phiên cục bộ có tải trực tiếp bản xuất sau đủ xác nhận, không cần tìm lại từng tệp. Coach quyết định điểm và chính sách chia sẻ. Không tự nhận P1 COMPLETED hoặc 100/100.
