# Báo cáo cá nhân - Nguyễn Thanh Quang

MSSV **2A202603083** · Nhóm **44 - Đặng Anh Tuyền** · **P1 - Trưởng đánh giá** · 15/12/2026 (GMT+7).

**P1 COMPLETED_AUTO_REVIEWED trong phạm vi phân tích, kiểm chứng và chuẩn bị hồ sơ được ủy quyền.** Đã hoàn tất 8/8 episode và 5/5 phản biện bằng phương pháp tự động được người dùng xác nhận coach cho phép; triage FINAL đã nhập/xuất lại thành công qua giao diện chính thức. T4 **READY_TO_SEND**, chưa gửi P2; Exit ticket đã soạn đủ ba câu, chưa nộp chính thức. Không xác nhận cả nhóm đã nộp bài hoặc điểm coach.

## Việc đã thực hiện

| Phần việc | Kết quả và bằng chứng | Trạng thái |
| --- | --- | --- |
| T2 tái lập | [metrics_repro.md](../../ket-qua/metrics_repro.md): v1/v2, tử/mẫu, 60 số đếm và 24 tỷ lệ khớp số công bố ở độ làm tròn 0,01 đpt | Giữ nguyên kết quả/bàn giao theo checkpoint |
| T3 cắt lát/thời gian | [slices.md](../../ket-qua/slices.md): 6 phân hoạch, paired lost/gained, gap, vị trí và lỗi đồng thời | Giữ nguyên kết quả |
| Weighted Recall | Cùng trọng số 1,1,1,2,2, lý do và đối chứng mọi trọng số bằng 1 đã kiểm | Hoàn thành; lý do đã được sinh viên xác nhận theo checkpoint |
| T4 tám ca #1–8 | Có mã hợp lệ, evidence định lượng, giả thuyết cạnh tranh, phép đo phân biệt, giới hạn và nguồn | FINAL; AUTO_REVIEWED 8/8; HUMAN_REVIEWED 0/8 |
| Phản biện P5 | Năm ca khác nhau ngoài phần P1, nguồn thật ghim commit/hash; có kiểm số và đề nghị xem lại | AUTO_REVIEWED 5/5; HUMAN_REVIEWED 0/5 |
| Validator/UI | Schema/mẫu/ID/evidence và đối chiếu nguồn PASS; nhập/xuất, tải lại, nhập lặp PASS | Hoàn thành kỹ thuật; không chấm nguyên nhân đúng |
| Bàn giao P2 | Gói P1_P2_HANDOFF_FINAL.zip, manifest, tin nhắn và hướng dẫn nhập/xử lý xung đột | READY_TO_SEND; chưa gửi/chưa xác nhận nhận |
| Bài học cá nhân | Nội dung đề xuất từ việc đã kiểm chứng, có ghi hỗ trợ AI | Đã biên tập; chưa xác nhận trải nghiệm cá nhân độc lập |
| Exit ticket | Đủ ba câu theo mẫu, có lập luận và ví dụ tổng hợp đã kiểm, giữ cục bộ | AI_ASSISTED_ANSWER_COMPLETE; NOT_SUBMITTED |
| Hỗ trợ T6 | [Báo cáo nhóm](group_report.md), [quyết định](../../ket-qua/decision.md), [5 slide](../../ket-qua/present.pdf) từ số tổng hợp | Giữ nguyên; chờ P4/lead nghiệm thu phần của họ |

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

## Nghiệm thu tám episode và giới hạn

Người dùng xác nhận coach cho phép **AUTO_REVIEWED cho 8 episode, 5 phản biện và AI soạn Exit ticket** trong phiên ngày 15/12/2026. Ledger tự động lưu riêng, không tạo lời xác nhận sinh viên trong phiên yêu cầu quan sát thủ công. Không sửa mã nguồn chính thức hoặc bỏ điều kiện nghiệm thu của giao diện đó; số xác nhận thủ công vẫn bằng 0.

Đã đối chiếu trực tiếp **164 bản ghi hình học**, **104 phép so BEV**, **156 thống kê cửa sổ** cho 13 ca bằng chương trình cục bộ: XYZ, kích thước, yaw, class, confidence, support/khoảng cách, timestamp/gap; đúng tập track và cửa sổ trước–trong–sau của v1/v2; IoU và số điểm BEV với dữ liệu được giao. Đề xuất bốn giả thuyết được tái lập từ nguồn đo, không gán hàng loạt theo loại lỗi. Tốc độ snapshot UI được so với phép tính Python ở độ chính xác 3 chữ số của snapshot, không đổi số nguồn.

**8/8 có mã tạm và đủ evidence; 6/8 vẫn chưa đủ chứng cứ phân biệt, 2/8 là đề xuất tạm chưa hiệu chuẩn.** RUBRIC.md cho phép mã tạm khi kèm số đo, giả thuyết còn lại và phép đo phân biệt. AUTO_REVIEWED xác nhận quy trình kiểm/hồ sơ trong phạm vi được phép, không biến bất định thành nguyên nhân chắc chắn. Xếp giả thuyết dùng mức nhất quán mô tả, số kênh ủng hộ và quy tắc hòa được ghi rõ; chưa hiệu chuẩn hoặc chứng minh độc lập thống kê. Evidence giữ cả ủng hộ/phản bác, cạnh tranh, phép đo tiếp và giới hạn.

BEV XY lấy mẫu khác support LiDAR 3D; PCA có thể lẫn nền và không kiểm chiều cao/đầu đuôi. Support trong cuboid phụ thuộc hình học nhãn. V2 không phải nhãn chuẩn; cả hai bản có thể cùng chịu sai lệch nhãn. Gần gap/lỗi đồng thời chưa chứng minh PRC/SNS. Không dùng nhãn sạch, đáp án ẩn hoặc mô hình chạy lại; chưa biết nguyên nhân tham chiếu coach.

Tệp `triage.p1.FINAL.json` đúng schema `ep/root_cause/evidence`, đúng thứ tự tám mục đầu mẫu 44, không trùng ID/vượt phạm vi; mẫu 40 khớp sampler JavaScript gốc. Đã nhập FINAL vào **error_triage.html nguyên trạng**, điều hướng 8 ca/29 mốc frame, xuất lại bằng nhau, tải lại localStorage và nhập lặp PASS trong context riêng; không thay phần P2–P5. Validator là **PASS_SCHEMA_AND_MEASURED_SOURCE_CONSISTENCY**, vượt kiểm định dạng đơn thuần nhưng không chứng minh nguyên nhân đúng hoặc điểm coach.

## Kết quả năm phản biện

**5/5 AUTO_REVIEWED** từ nguồn P5 trên remote hiện hành; năm ca khác nhau ngoài P1. Giữ nguyên tệp nguồn/evidence nguyên văn, ghim commit và SHA-256. Mỗi nhận xét có kết luận đồng đội, phương pháp, đối chiếu, đề nghị xem lại, giả thuyết cạnh tranh, phép đo bổ sung và giới hạn; không khai đồng đội đã đồng ý hoặc sinh viên đã quan sát thủ công.

Bộ đọc cũ bỏ sót trường số do biểu diễn Unicode/cách viết. Chuẩn hóa NFC **chỉ để phân tích**, mở rộng từ vựng, nhận diện **9 phát biểu số ở đủ 5 ca**; không còn ca trắng vì chưa nhận diện trường số. Đã xét **1648 thống kê phạm vi**: v1/v2, track liên quan riêng/gộp, event frames, trước/trong/sau, ngữ cảnh ±2/±3, từng frame, mean/median/min/max và độ chính xác nguồn. IoU dùng ghép greedy chính thức từng frame ở ngưỡng 0,3; không chạy lại pipeline metrics/mô hình.

Kết quả: **4 phát biểu khớp summary chính thức; 4 IoU có ứng viên số trùng ở phạm vi khác; 1 chưa tái lập trong phạm vi đã kiểm.** Bốn trường cũ không còn hoàn toàn thiếu ứng viên, nhưng trùng số không chứng minh phạm vi P5 dự định. Đề nghị P5 làm rõ frame/track/phía/phiên bản/tập đối tượng và phép gộp. Năm nhận xét là đề nghị xem lại có giới hạn, không tự sửa mã/evidence nguồn hoặc kết luận số P5 chắc chắn sai. Phản biện có căn cứ vẫn hoàn tất dù chưa đồng ý với kết luận ban đầu.

## Kiểm chứng và bảo toàn

Giữ checkpoint **62 passed, 0 failed, 0 skipped**; không chạy lại bộ test hoặc T2–T3 đã PASS. Các phép kiểm mới dành cho bản FINAL. Metrics v1/v2, sáu phân hoạch, Weighted Recall/lý do, mẫu 40 và toàn bộ đầu vào không đổi; không sửa evalkit, HTML chính thức hoặc dữ liệu đồng đội.

Chi tiết chỉ ở `local/p1/completion-20261215/final/`: triage FINAL, năm phản biện, ledger, validator, kiểm UI, đối chiếu nguồn, authorization, bài học, Exit ticket, manifest và gói bàn giao. Nguồn đo ở thư mục cha được sao vào gói nội bộ để truy vết. Trạng thái hiện hành: `final/execution-summary.json`, `final/validator.json`, `final/browser-final-validation.json`, `final/final-status.json`; các draft/status ở thư mục chuẩn bị là checkpoint lịch sử. Phiên 8844 vẫn giữ ledger xác nhận thủ công riêng, không được dùng số 0 của ledger đó để suy ra chưa có AUTO_REVIEWED.

## Bài học cá nhân — nội dung đề xuất có hỗ trợ AI

Tái lập Recall và Precision cần giữ cùng giao thức matching và cộng TP, GT, Pred trước khi chia. Phân tích slices cần đọc cả tử số và mẫu số, tránh cộng các lát chồng nhau. Recall thường giảm từ 83,3773% xuống 79,7829%; Weighted Recall với cùng trọng số 1,1,1,2,2 giảm từ 83,5181% xuống 78,1012%. Bộ trọng số này dùng để kiểm độ nhạy khi tăng tầm quan trọng class 4–5, chưa phải trọng số rủi ro được coach phê duyệt.

Class 5 mất ròng 210/245 TP, nên cần ưu tiên kiểm tra, nhưng chưa thể quy toàn bộ phần mất cho MDL. Phân biệt MDL, LBL, SNS và PRC cần đối chiếu LiDAR, hình học nhãn trước–trong–sau, hai phiên bản và timestamp/ego, đồng thời nêu giả thuyết cạnh tranh cùng phép đo bác bỏ. Số điểm trong hộp phụ thuộc hình học hộp; BEV XY lấy mẫu khác support LiDAR 3D. Vì vậy một chỉ số riêng lẻ hoặc sự trùng thời điểm không đủ chứng minh nguyên nhân.

Tự động hóa giúp truy vết số đo, phát hiện khác biệt phạm vi và kiểm tính nhất quán. Khi kiểm gợi ý AI, cần truy về nguồn, xác định Unicode/định nghĩa trường, frame, track, phiên bản và phép gộp. Validator và nhập lại UI kiểm schema, phạm vi và một số quan hệ dữ liệu; chúng không chứng minh nguyên nhân tham chiếu của coach đúng. Tám ca và năm phản biện ở lượt cuối được ghi AUTO_REVIEWED theo quyền đã xác nhận, giữ mã tạm và bất định; không khai HUMAN_REVIEWED.

## Exit ticket và bàn giao T4

Exit ticket có bản trả lời hoàn chỉnh theo templates/exit_ticket.md, biên tập từ EXIT_TICKET_STUDY.md: phân biệt LBL/MDL; episode thay frame; kết luận bất định/phép đo bổ sung. Ví dụ được kiểm trực tiếp: **40 episode = 148 lượt frame-sự-kiện; 8 ca P1 = 13 lượt**, nên phần P1 là **20%** theo ca nhưng **8,7838%** theo lượt frame-sự-kiện. Đây là tổng n_frames của episode, khác frame vật lý phân biệt; ví dụ cho thấy trọng số theo thời lượng, không suy tỷ lệ nguyên nhân/rủi ro toàn bộ dữ liệu.

Bản trả lời ghi hỗ trợ AI được phép; chưa có bằng chứng nộp đúng kênh coach, không khai sinh viên tự làm độc lập hoặc đã nộp. Bài học là đề xuất từ hồ sơ thực tế, chưa ghi thành xác nhận trải nghiệm cá nhân của sinh viên.

Người nhận T4: **Nguyễn Cao Ngọc Đức – P2**. Đã chuẩn bị đủ gói FINAL, phản biện, validator, nguồn đo/manifest và P2_MESSAGE_READY.txt. **READY_TO_SEND**, chưa gửi/chưa có phản hồi nhận vì chưa xác định được kênh nội bộ được coach duyệt. Đây là phương án chuẩn bị bàn giao được chỉ thị cho phép khi chưa gửi trực tiếp được. Không chọn email/kênh thay lớp hoặc ghi đè triage.json chung. T2–T3 đã bàn giao theo checkpoint; T4 chưa được ghi SENT/RECEIVED.

## Sử dụng AI, quyền công khai và phần còn chờ

AI hỗ trợ mã đo/kiểm, tự động hóa và soạn hồ sơ theo quyền người dùng xác nhận coach cho phép. Dữ liệu từng ca được xử lý xác định trên máy; không đưa ảnh, nhãn, point cloud, tọa độ, số từng hộp hoặc evidence episode vào ngữ cảnh AI bên ngoài. Chỉ số tổng hợp/trạng thái dùng để biên tập báo cáo. Gợi ý AI được kiểm bằng nguồn số, giao thức chính thức, thống kê phạm vi, hash bảo toàn và UI roundtrip. AUTO_REVIEWED phân biệt rõ với HUMAN_REVIEWED; không có xác nhận thủ công mới.

Repo hiện Public. Commit/push lượt này chỉ gồm báo cáo cá nhân tổng hợp theo ủy quyền người dùng; không công khai evidence episode/track. Không đưa .env, local/, student_pack, ảnh, nhãn, point cloud, ZIP hoặc checkpoint vào commit; không force push/thay công việc đồng đội/tạo tag nộp thay lead. Metrics, slices và báo cáo nhóm giữ nguyên. Quyền công khai chi tiết chưa xác nhận nên chi tiết chỉ chuyển qua kênh nội bộ được coach duyệt.

Còn chờ ngoài hồ sơ tự động: gửi gói P2 qua kênh được lớp duyệt và xác nhận nhận; nộp Exit ticket khi có kênh/quyền truy cập/ủy quyền nộp; sinh viên đọc/sửa/xác nhận nếu dùng bài học như trải nghiệm của mình; P5 làm rõ phạm vi số nguồn; P4/lead nghiệm thu hồ sơ nhóm; coach chấm điểm. SUBMISSION.md quy định kênh nội bộ, kênh Exit ticket và tài khoản LMS cá nhân; chưa có thông tin kênh/tài khoản để tự thực hiện các bước đó. Thao tác tối thiểu còn thiếu là chuyển đúng gói đã chuẩn bị và nộp đúng bản Exit ticket đã soạn qua kênh được xác nhận. Không tự chấm 100/100 hoặc coi FINAL P1 là bằng chứng nhóm đã nộp bài.
