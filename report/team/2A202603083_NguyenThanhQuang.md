# Báo cáo cá nhân - Nguyễn Thanh Quang

MSSV **2A202603083** · Nhóm **44 - Đặng Anh Tuyền** · **P1 - Trưởng đánh giá** · 15/12/2026 (GMT+7).

**P1 TECHNICAL WORK COMPLETED.** T2–T3, Weighted Recall, 8/8 episode và 5/5 phản biện AUTO_REVIEWED đã hoàn tất; Validator và UI PASS. Bài học cá nhân và nội dung ba câu Exit ticket đều **CONFIRMED_BY_STUDENT** theo xác nhận trực tiếp của Nguyễn Thanh Quang trong phiên ngày 15/12/2026 (GMT+7).

| Phạm vi kết thúc | Trạng thái thực tế |
| --- | --- |
| P1 TECHNICAL WORK | COMPLETED |
| P1 ADMINISTRATIVE TASKS | PENDING: Exit ticket READY_TO_SUBMIT, bàn giao P2 READY_TO_SEND; chưa thực sự nộp/gửi |
| P1 | PENDING_ADMINISTRATIVE: phần kỹ thuật hoàn tất; chưa đủ bằng chứng kết thúc hai thủ tục gửi/nộp |
| GROUP SUBMISSION | Chưa xác minh hoàn tất: checkpoint chưa có bản hợp nhất `ket-qua/triage.json` và `ket-qua/fixes.csv`; theo người dùng, đồng đội làm trên main nhưng chưa push. Không dùng trạng thái repo để kết luận phần việc chưa công bố của họ |

Sinh viên xác nhận đã đọc và đồng ý bài học, đã đọc và xác nhận cả ba câu Exit ticket, chấp nhận 8/8 episode và 5/5 phản biện AUTO_REVIEWED, đồng thời xác nhận coach đã cho phép ghi nhận phương pháp tự động hóa trong hồ sơ hiện tại. Đây là xác nhận nội dung thực tế trong phiên này; không đồng nghĩa đã quan sát thủ công từng ca, đã nộp Exit ticket hoặc đã bàn giao P2. Không còn chờ xác nhận lại các nội dung trên.

## Việc đã thực hiện

| Phần việc | Kết quả và bằng chứng | Trạng thái |
| --- | --- | --- |
| T2 tái lập | [metrics_repro.md](../../ket-qua/metrics_repro.md): v1/v2, tử/mẫu, 60 số đếm và 24 tỷ lệ khớp số công bố ở độ làm tròn 0,01 đpt | Hoàn thành; giữ nguyên kết quả/bàn giao theo checkpoint |
| T3 cắt lát/thời gian | [slices.md](../../ket-qua/slices.md): 6 phân hoạch, paired lost/gained, gap, vị trí và lỗi đồng thời | Hoàn thành; giữ nguyên kết quả |
| Weighted Recall | Cùng trọng số 1,1,1,2,2, lý do và đối chứng mọi trọng số bằng 1 đã kiểm | Hoàn thành; lý do đã được sinh viên xác nhận theo checkpoint |
| T4 tám ca #1–8 | Có mã hợp lệ, evidence định lượng, giả thuyết cạnh tranh, phép đo phân biệt, giới hạn và nguồn | FINAL; AUTO_REVIEWED 8/8; HUMAN_REVIEWED 0/8 |
| Phản biện P5 | Năm ca khác nhau ngoài phần P1, nguồn thật ghim commit/hash; có kiểm số và đề nghị xem lại | AUTO_REVIEWED 5/5; HUMAN_REVIEWED 0/5 |
| Validator/UI | Schema/mẫu/ID/evidence và đối chiếu nguồn PASS; nhập/xuất, tải lại, nhập lặp PASS | Hoàn thành kỹ thuật; không chấm nguyên nhân đúng |
| Bàn giao P2 | Gói P1_P2_HANDOFF_FINAL.zip, manifest, tin nhắn và hướng dẫn nhập/xử lý xung đột | READY_TO_SEND; chưa gửi/chưa xác nhận nhận |
| Bài học cá nhân | Sinh viên đã đọc và đồng ý nội dung, giữ giải thích hỗ trợ AI và kiểm chứng | CONFIRMED_BY_STUDENT |
| Exit ticket | Đủ ba câu theo mẫu, đúng Nguyễn Thanh Quang, MSSV 2A202603083, nhóm 44; nội dung đã được sinh viên xác nhận | Nội dung CONFIRMED_BY_STUDENT; nộp bài READY_TO_SUBMIT, chưa nộp |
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

Giữ checkpoint **62 passed, 0 failed, 0 skipped**; không chạy lại bộ test hoặc T2–T3 đã PASS, không thêm công cụ hoặc test. Lượt chốt này chỉ đối chiếu hồ sơ hiện có, đủ ba câu Exit ticket, manifest/hash gói bàn giao và phạm vi Git. Metrics v1/v2, sáu phân hoạch, Weighted Recall/lý do, mẫu 40 và toàn bộ đầu vào không đổi; không sửa evalkit, HTML chính thức hoặc dữ liệu đồng đội.

Chi tiết chỉ ở `local/p1/completion-20261215/final/`: triage FINAL, năm phản biện, ledger, validator, kiểm UI, đối chiếu nguồn, authorization, bài học, Exit ticket, manifest và gói bàn giao. Nguồn đo ở thư mục cha được sao vào gói nội bộ để truy vết. Trạng thái hiện hành: `final/execution-summary.json`, `final/validator.json`, `final/browser-final-validation.json`, `final/final-status.json`; các draft/status ở thư mục chuẩn bị là checkpoint lịch sử. Phiên 8844 vẫn giữ ledger xác nhận thủ công riêng, không được dùng số 0 của ledger đó để suy ra chưa có AUTO_REVIEWED.

## Bài học cá nhân — CONFIRMED_BY_STUDENT

Nguyễn Thanh Quang, MSSV 2A202603083, P1 nhóm 44, đã xác nhận trực tiếp trong phiên ngày 15/12/2026: đã đọc và đồng ý nội dung bài học cá nhân. Giữ nguyên nội dung đã xác nhận dưới đây và nguồn gốc hỗ trợ AI; xác nhận nội dung không đổi ledger quan sát thủ công.

Tái lập Recall và Precision cần giữ cùng giao thức matching và cộng TP, GT, Pred trước khi chia. Phân tích slices cần đọc cả tử số và mẫu số, tránh cộng các lát chồng nhau. Recall thường giảm từ 83,3773% xuống 79,7829%; Weighted Recall với cùng trọng số 1,1,1,2,2 giảm từ 83,5181% xuống 78,1012%. Bộ trọng số này dùng để kiểm độ nhạy khi tăng tầm quan trọng class 4–5, chưa phải trọng số rủi ro được coach phê duyệt.

Class 5 mất ròng 210/245 TP, nên cần ưu tiên kiểm tra, nhưng chưa thể quy toàn bộ phần mất cho MDL. Phân biệt MDL, LBL, SNS và PRC cần đối chiếu LiDAR, hình học nhãn trước–trong–sau, hai phiên bản và timestamp/ego, đồng thời nêu giả thuyết cạnh tranh cùng phép đo bác bỏ. Số điểm trong hộp phụ thuộc hình học hộp; BEV XY lấy mẫu khác support LiDAR 3D. Vì vậy một chỉ số riêng lẻ hoặc sự trùng thời điểm không đủ chứng minh nguyên nhân.

Tự động hóa giúp truy vết số đo, phát hiện khác biệt phạm vi và kiểm tính nhất quán. Khi kiểm gợi ý AI, cần truy về nguồn, xác định Unicode/định nghĩa trường, frame, track, phiên bản và phép gộp. Validator và nhập lại UI kiểm schema, phạm vi và một số quan hệ dữ liệu; chúng không chứng minh nguyên nhân tham chiếu của coach đúng. Tám ca và năm phản biện ở lượt cuối được ghi AUTO_REVIEWED theo quyền đã xác nhận, giữ mã tạm và bất định; không khai HUMAN_REVIEWED.

## Exit ticket và bàn giao T4

Exit ticket có bản trả lời hoàn chỉnh theo templates/exit_ticket.md, biên tập từ EXIT_TICKET_STUDY.md: phân biệt LBL/MDL; episode thay frame; kết luận bất định/phép đo bổ sung. Ví dụ được kiểm trực tiếp: **40 episode = 148 lượt frame-sự-kiện; 8 ca P1 = 13 lượt**, nên phần P1 là **20%** theo ca nhưng **8,7838%** theo lượt frame-sự-kiện. Đây là tổng n_frames của episode, khác frame vật lý phân biệt; ví dụ cho thấy trọng số theo thời lượng, không suy tỷ lệ nguyên nhân/rủi ro toàn bộ dữ liệu.

Bản cuối: `local/p1/completion-20261215/final/EXIT_TICKET_FINAL.md`. Nội dung **CONFIRMED_BY_STUDENT**: sinh viên đã đọc và xác nhận cả ba câu trong phiên ngày 15/12/2026. Trạng thái nộp **READY_TO_SUBMIT**, chưa nộp chính thức. Người dùng cho phép nộp khi coach cho phép nộp tự động, có đúng kênh chính thức và quyền truy cập; chưa xác định được link bài/form Day 28 hoặc thông báo cho phép tự động nộp. Quyền dùng AI soạn nội dung được ghi riêng với quyền tự động nộp. Xác nhận nội dung không phải bằng chứng SUBMITTED.

Người nhận T4: **Nguyễn Cao Ngọc Đức – P2**. Đã chuẩn bị đủ gói FINAL, phản biện, validator, nguồn đo/manifest và P2_MESSAGE_READY.txt. **READY_TO_SEND**, chưa gửi/chưa có phản hồi nhận vì chưa xác định được kênh nội bộ được coach duyệt. Đây là phương án chuẩn bị bàn giao được chỉ thị cho phép khi chưa gửi trực tiếp được. Không chọn email/kênh thay lớp hoặc ghi đè triage.json chung. T2–T3 đã bàn giao theo checkpoint; T4 chưa được ghi SENT/RECEIVED.

Tệp cần gửi: `local/p1/completion-20261215/final/P1_P2_HANDOFF_FINAL.zip`; dùng nguyên tin nhắn `local/p1/completion-20261215/final/P2_MESSAGE_READY.txt`. Đã đối chiếu gói có đủ 8 episode, 5 phản biện, Validator/UI PASS, nhóm 44, đúng người nhận; 15 tệp trong manifest khớp SHA-256/kích thước trong manifest, tổng 16 mục gồm manifest. Gói chỉ chứa hồ sơ và số đo dẫn xuất nội bộ phục vụ truy vết, không có ảnh, nhãn đầu vào, point cloud, `.env` hoặc student_pack; chỉ được gửi qua kênh nội bộ được duyệt. Gói hiện có được giữ nguyên.

## Sử dụng AI, bảo mật và phần còn chờ

AI hỗ trợ mã đo/kiểm, tự động hóa và soạn hồ sơ theo quyền người dùng xác nhận coach cho phép. Số đo từng ca được kiểm cục bộ với dữ liệu được giao; lượt chốt này chỉ dùng số tổng hợp và trạng thái để biên tập. Gợi ý AI được đối chiếu nguồn số, giao thức matching chính thức, phạm vi thống kê, hash bảo toàn và UI roundtrip đã PASS. Bài học và Exit ticket có hỗ trợ AI đã được sinh viên đọc và xác nhận; AUTO_REVIEWED vẫn phân biệt với HUMAN_REVIEWED, không phát sinh xác nhận quan sát thủ công.

Repository Public: lượt chốt chỉ commit/push `report/team/2A202603083_NguyenThanhQuang.md` theo ủy quyền. `.env`, `local/`, student_pack, dữ liệu VinFast, ảnh, nhãn, point cloud, ZIP và bằng chứng chi tiết không được stage/push. Không ghi đè công việc đồng đội, không force push hoặc tạo tag nộp thay lead. Metrics, slices và báo cáo nhóm giữ nguyên.

Hai việc hành chính P1 còn thiếu là nộp đúng Exit ticket khi đủ điều kiện và gửi gói P2 qua kênh nội bộ được coach duyệt, lưu bằng chứng thực tế tương ứng. SUBMISSION.md chỉ quy định loại kênh và tài khoản LMS cá nhân; hồ sơ, Gmail và tìm kiếm Drive ở checkpoint chưa xác định được kênh phù hợp. Việc P5 làm rõ phạm vi số liệu vẫn là giới hạn của phản biện đã hoàn tất, không phải yêu cầu xác nhận lại sinh viên. Trạng thái nộp chung của nhóm độc lập với phần kỹ thuật P1; không suy từ báo cáo P1 rằng cả nhóm đã nộp bài. Coach quyết định điểm, không tự chấm 100/100.

## Chốt riêng phần Quang trên main — 15/12/2026

Theo chỉ thị bổ sung của người dùng, chỉ cập nhật báo cáo Nguyễn Thanh Quang; đồng đội đang làm trên main và chưa push. Không chờ hoặc hợp nhất phần chưa công bố của họ, không thay đổi triage.json chung, fixes.csv, báo cáo nhóm hoặc tag nộp của lead.

| Mục kiểm tra | Kết quả thực tế |
| --- | --- |
| Episode / phản biện | 8/8 AUTO_REVIEWED; 5/5 AUTO_REVIEWED |
| Bài học / nội dung Exit ticket | CONFIRMED_BY_STUDENT; giữ nguyên bản FINAL và ghi nhận hỗ trợ AI |
| QA | PASS theo hồ sơ FINAL; checkpoint 62 passed, 0 failed, 0 skipped; không chạy lại mô hình/test |
| Gói bàn giao | CRC PASS; 16 mục, gồm manifest và 15 tệp khớp SHA-256/kích thước; payload cục bộ không đổi |
| Exit ticket | Đúng họ tên, MSSV 2A202603083, nhóm 44; đủ ba câu trả lời; chưa nộp |
| Tìm kênh ở lượt chốt | Gmail không có thông báo kênh Day 28 phù hợp; danh bạ không có người nhận khớp; công cụ trình duyệt không liệt kê phiên đang kết nối, công cụ ứng dụng báo không kết nối được native pipe |
| Bàn giao / nộp chính thức | READY_TO_SEND / READY_TO_SUBMIT; chưa có bằng chứng gửi, nhận hoặc nộp; không ghi SENT, RECEIVED, SUBMITTED hay P1 COMPLETED |
| Bảo mật | PASS trong phạm vi gói bàn giao và thay đổi Git của lượt chốt: gói không có ảnh, nhãn đầu vào, point cloud, .env hoặc student_pack; local/ và ZIP vẫn bị Git bỏ qua; chỉ stage báo cáo cá nhân tổng hợp |

Không gửi gói qua kênh tự chọn hoặc GitHub Public. Hồ sơ chi tiết và kết quả kiểm tra giữ cục bộ; phần việc kỹ thuật P1 đã hoàn tất, hai thủ tục hành chính vẫn chờ đúng kênh và quyền truy cập. Chưa có bằng chứng để xác nhận hoàn tất hành chính hoặc nộp bài chung của nhóm.
