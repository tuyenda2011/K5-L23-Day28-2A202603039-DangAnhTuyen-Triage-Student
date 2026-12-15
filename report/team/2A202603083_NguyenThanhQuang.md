# Báo cáo cá nhân · Day 28

- MSSV: **2A202603083**
- Họ và tên: **Nguyễn Thanh Quang**
- Mã nhóm và vai trò: **44 · P1 – Trưởng đánh giá**
- Ngày audit: **15/12/2026 (Asia/Saigon)**
- Trạng thái: **P1 PARTIAL**. T2–T3 và QA kỹ thuật PASS; lý do trọng số đã xác nhận, T2–T3 đã bàn giao theo xác nhận của sinh viên. Chưa có xác nhận xem 8 episode, 5 phản biện, bài học cá nhân và hoàn thành đánh giá cá nhân. Chưa có kết quả chấm chính thức.

## Việc đã thực hiện

Tiếp tục checkpoint local/p1/final-official-run02, giữ nguyên mã 44 và thứ tự mẫu. Đã sao lưu nguyên byte ba hồ sơ trước audit ở local/p1/final-audit-20261215/backup/. Gói chính thức student_pack.zip đã hợp lệ; các blocker Data-VF cũ chỉ lưu lịch sử, không phải blocker hiện hành.

| Phần việc | Kết quả / đường dẫn | Trạng thái |
| --- | --- | --- |
| T2 – tái lập | [metrics_repro.md](../../ket-qua/metrics_repro.md): cả v1/v2, 5 sequence/pooled, GT/Pred/TP/FP/FN, recall/precision/IDSW/Frag, đối chiếu công bố, sensitivity | PASS kỹ thuật |
| T3 – slices/thời gian | [slices.md](../../ket-qua/slices.md): distance/class/points/phase/gap/sequence, TP/GT, delta, lost/gained, histogram lỗi đồng thời và giới hạn | PASS kỹ thuật |
| Weighted Recall | Tử/mẫu trọng số, so recall thường, đối chứng trọng số 1; bộ 1,1,1,2,2 theo ví dụ T6 trong slices.md | PASS phép tính; lý do kiểm tra độ nhạy đã được sinh viên xác nhận |
| Chuẩn bị T4 #1–8 | 8/8 dự thảo + đề xuất đa kênh và BEV định lượng; mẫu Python/UI/browser/checkpoint/remote khớp 40/40; Chèn số liệu 8/8; nhập/xuất và tải lại PASS; 6/8 chưa đủ chứng cứ | DRAFT_READY; 0/8 nghiệm thu |
| Phản biện 5 ca | Nguồn P5 thật trên remote, đúng phân công/mẫu 44; 5 dự thảo có phép đo/giả thuyết và nguồn commit | READY_FOR_STUDENT_REVIEW; 5/5 chuẩn bị, 0/5 xác nhận |
| Bàn giao / ôn tập | T2–T3 đã bàn giao theo xác nhận của sinh viên; [HANDOFF.md](../../local/p1/HANDOFF.md) bổ sung lý do weighted và tỷ lệ; [RUNBOOK.md](../../local/p1/RUNBOOK.md) hướng dẫn UI/validator/Exit ticket | T2–T3: đã bàn giao; bản bổ sung chờ P4 tích hợp; triage/Exit ticket chưa hoàn tất |

Chỉ ba hồ sơ P1 là thay đổi dự kiến đưa vào repo. Không sửa TEAM, evalkit, UI, tests, .env hoặc hồ sơ P2–P5. Gói giải nén nguyên trạng và phiếu từng episode giữ ở vùng Git ignore. Không xử lý tiếp Data-VF, không sửa dữ liệu đầu vào, chỉ đề xuất root cause trong bản dự thảo riêng, không ghi đè triage.json/fixes.csv chung.

## Kết quả thực nghiệm đã kiểm

| Chỉ số | v1 | v2 | v2 − v1 |
| --- | --- | --- | --- |
| Recall | 83,3773% (5683/6816) | 79,7829% (5438/6816) | −3,594484 đpt |
| Precision | 96,8308% (5683/5869) | 95,8576% (5438/5673) | −0,973235 đpt |
| GT / Pred | 6816 / 5869 | 6816 / 5673 | 0 / −196 |
| TP / FP / FN | 5683 / 186 / 1133 | 5438 / 235 / 1378 | −245 / +49 / +245 |
| IDSW | 49 | 94 | +45 |
| Fragmentation | 207 | 225 | +18 |
| Weighted Recall, tham khảo | 83,5181% (7231/8658) | 78,1012% (6762/8658) | −5,416955 đpt |

Weighted dùng cùng bộ cho hai bản. Mẫu số 8658=6816+1320+522; tử số 7231=5683+1107+441 (v1), 6762=5438+1093+231 (v2). Trọng số đều bằng 1 trả đúng recall thường; IDSW báo riêng. Lab nêu 1,1,1,2,2 như ví dụ; repo chỉ xác nhận cls=1…5 theo Ngày 24, chưa có tên/ý nghĩa class. Ngày 15/12/2026, Nguyễn Thanh Quang **xác nhận lý do**: đánh giá bổ sung độ nhạy khi tăng tầm quan trọng class 4–5, cùng trọng số/matching cho v1/v2, không gán mức nguy hiểm và không chọn vì mức suy giảm lớn hơn. Trạng thái **CONFIRMED_SENSITIVITY_RATIONALE**; không tuyên bố đây là chính sách rủi ro đã được nhóm/coach duyệt hoặc đã đăng ký trước khi xem kết quả.

Class 5 chiếm **85,71%** TP mất ròng; IDSW tăng **91,84%** (45/49), Fragmentation tăng **8,70%** (18/207). Weighted delta −5,416955 đpt so với delta thường −3,594484 đpt, giảm thêm 1,822472 đpt.

Các lát cần ưu tiên:

- **Class 5:** 441/522 → 231/522, giảm 40,2299 đpt; mất 210/245=85,7143% TP ròng toàn bộ. Pooled che khuất suy giảm tập trung này. Class 2–3 giữ nguyên; không có lát cải thiện.
- **10–30 m:** 2121/2441 → 1950/2441, giảm 7,0053 đpt, mất 171 TP. **≥30 điểm:** 3973/4164 → 3791/4164, giảm 4,3708 đpt, mất 182 TP; suy giảm mới không chỉ ở vật xa/ít điểm.
- **Đầu/giữa/cuối:** mất 117/86/42 TP; cuối có recall tuyệt đối thấp nhất. **Gần gap:** 968/1077 → 923/1077; còn lại 4715/5739 → 4515/5739. FN/GT gần gap thấp hơn phần còn lại cả hai bản; chưa chứng minh PRC.
- Frame có ≥2 track lỗi tăng 217/300 → 266/300. Các dimension chồng nhau, không cộng đóng góp giữa chúng. Mẫu 40 ưu tiên loại lỗi, không đại diện tỷ lệ nguyên nhân toàn bộ suy giảm.

## Kiểm chứng và điều đã học

Checkpoint audit đã ghi nhận **62 passed, 0 failed, 0 skipped**, giữ nguyên bộ test. **python check_setup.py mặc định PASS** sau đặt bản giải nén nguyên trạng tại student_pack/; SHA-256 nội dung khớp pack run02. Lượt hoàn thiện milestone chỉ cập nhật hồ sơ/quy trình và kiểm bảo toàn, không chạy lại phần kỹ thuật đã PASS. Không sửa evalkit/tests để đạt PASS.

Phân tích hai lần độc lập giống nhau, khớp 6 cấu hình CLI chính thức. **60 số đếm công bố khớp tuyệt đối; 24 tỷ lệ khớp làm tròn 0,01 đpt**, sai lệch tối đa 0,004012442 đpt. FP/FN không có mốc công bố trực tiếp; không ghi chênh lệch 0 thay cho không có mốc. Delta tính từ số chưa làm tròn. Kiểm từng sequence/pooled TP+FN=GT, TP+FP=Pred, sáu phân hoạch đủ/không trùng và đối chứng weighted 1.

IoU 0,5 cho recall 82,1303%→78,6238%, vẫn suy giảm. IDSW liền kề 27→51 khác baseline 49→94, không đổi recall/precision/Frag. Không trộn hai quy tắc IDSW hoặc suy nguyên nhân từ sensitivity.

Bằng chứng tổng hợp tại local/p1/final-audit-20261215/: analysis/aggregates.json; qa-status.json; verification-status.json; manual-prep/status.json; final-status.json. Log/phiếu riêng tư giữ cục bộ; không gửi AI. Các checkpoint và backup nguyên byte vẫn giữ để truy vết.

**Bài học thực tế cá nhân: CHỜ NGUYỄN THANH QUANG XÁC NHẬN.** Câu hỏi gợi ý sau kiểm định: vì sao pooled giảm 3,5945 đpt có thể che khuất class giảm 40,2299 đpt, và vì sao số đó chưa phân biệt MDL/LBL? Đây là gợi ý ôn tập, không phải trải nghiệm được viết thay sinh viên.

**Đóng góp T4 xác nhận 0/8; phản biện xác nhận 0/5.** Chỉ cập nhật sau hành động thật. Validator chứng nhận định dạng, không chứng minh root cause đúng hay đã xem. Sinh viên tự trả lời/nộp Exit ticket.

AI hỗ trợ mã và số tổng hợp theo phạm vi quyền ghi nhận ở checkpoint. Cách kiểm lại: official CLI, so report bằng chương trình, lặp, tests, hash và sinh viên xem bằng chứng cục bộ. Không đưa ảnh/cloud/tọa độ/hộp/episode/evidence thật vào ngữ cảnh AI. Sinh viên kiểm nhận kết luận và đóng góp trước khi nộp.

## Nghiệm thu theo rubric (không tự chấm điểm)

PASS là đủ bằng chứng kỹ thuật đã kiểm, không phải điểm đã đạt. Coach chấm độ đúng/chất lượng lập luận; bảng chỉ phản ánh bằng chứng P1 có trong workspace, không nhận thay tiến độ P2–P5 ở kênh khác.

| Tiêu chí | Điểm tối đa | Bằng chứng | Người phụ trách | PASS/PARTIAL/BLOCKED | Việc còn thiếu |
| --- | --- | --- | --- | --- | --- |
| Tái lập số liệu | 12 | metrics_repro.md; 60 số đếm/24 tỷ lệ; sensitivity, 6 CLI | P1 | PASS kỹ thuật | Sinh viên bảo vệ phương pháp; coach nghiệm thu/chấm |
| Cắt lát và thời gian | 15 | slices.md; 6 phân hoạch, TP/GT/delta, class 5, gap, phase, histogram | P1 | PASS kỹ thuật | Sinh viên bảo vệ giả thuyết/giới hạn; coach chấm |
| Phân loại nguyên nhân gốc | 30 | Mẫu 40 khớp browser/evalkit; 8 dự thảo đa kênh; validator định dạng/nhập lại PASS | P2 dẫn; P1 #1–8, cả nhóm | PARTIAL | P1 xem/xác nhận 8 ca, phản biện ≥5 ca thật; P2 gộp 40/40; coach chấm |
| Sửa nhãn trung thực | 15 | Quy tắc ≤30 thao tác; chưa có LBL P1 xác nhận | P3 | BLOCKED trong phạm vi bằng chứng P1 | Căn cứ LiDAR, P3 nộp một lần; coach chấm cải thiện; không tự tạo fixes |
| Weighted Recall | 8 | 7231/8658 → 6762/8658; đối chứng 1; IDSW riêng; lý do độ nhạy đã xác nhận | P1 tính; P4 báo cáo | PASS phần tính và lý do P1 | P4 tích hợp bản bổ sung, nêu giới hạn nghĩa class; coach chấm |
| Báo cáo và quyết định | 12 | Ba hồ sơ P1 hiện hành; HANDOFF cho P4 | P4; P1 bàn giao | PARTIAL | P4 chốt report/decision theo nguyên nhân đã xác minh và điều kiện nghiệm thu |
| Trình bày và Exit ticket | 8 | RUNBOOK có ôn 3 câu, số liệu tổng hợp | P4 slide; từng sinh viên | PARTIAL | Trình bày/chất vấn; sinh viên tự trả lời/nộp; coach chấm |

Không cộng PASS thành điểm đã đạt, không tự nhận 100/100. **P1 chưa COMPLETED.** Điều kiện hoàn tất: T2/T3 PASS; lý do weighted đã xác nhận; 8/8 kiểm định thật; 5/5 phản biện thật; đã bàn giao kết quả cho nhóm, gồm phần triage sau xác nhận; báo cáo cá nhân đầy đủ với bài học thật; sinh viên đã thực hiện đánh giá cá nhân theo quy định; QA kỹ thuật và bảo mật PASS. Hiện lý do weighted và bàn giao T2–T3 đã được sinh viên xác nhận; các điều kiện còn lại về thao tác cá nhân vẫn chờ. Các phần P2–P5 do họ nghiệm thu; Exit ticket do sinh viên tự làm/nộp.

## Bàn giao và thao tác tiếp theo

[Phiên nghiệm thu cục bộ](http://127.0.0.1:8844/) đã sẵn sàng; toàn bộ mã nguyên nhân và evidence có số được điền sẵn cho tám ca. Sinh viên xem frame/BEV và giả thuyết cạnh tranh, chỉnh nếu cần, rồi xác nhận liên tục. Playwright đã thực thi giao diện chính thức bằng profile riêng và kiểm nhập/xuất/lưu qua tải lại; không chụp màn hình, không đưa bằng chứng riêng vào AI. Không nhận thay việc xem của sinh viên. [README phiên](../../local/p1/completion-20261215/README.md) ghi cách mở lại; [bàn giao P2 dự kiến](../../local/p1/completion-20261215/HANDOFF-PENDING.md) ghi điều kiện chuyển giao. Bản đã nghiệm thu chỉ được tạo sau đủ tám xác nhận. T2–T3 vẫn đã bàn giao theo xác nhận sinh viên; AI chưa gửi kết quả mới cho ai.

Phản biện: nhận bản triage thật từ kênh nội bộ vào local/, giữ nguyên nguồn. Chọn đúng **5 ca phân biệt ngoài #1–8** do người khác đã gán trong mẫu 44, tự xem lại và ghi ý kiến có số ở P1_REVIEW. Chưa nhập bản của người khác vào phiên gán P1 nếu chưa xuất sao lưu; P2 xử lý xung đột. Chỉ gửi AI số lượng/trạng thái xác nhận và bài học dùng số tổng hợp; không gửi ID/evidence/ảnh/point cloud/tọa độ từng ca.

Danh sách chính xác hồ sơ P1 được phép chuẩn bị nộp Git: `ket-qua/metrics_repro.md`, `ket-qua/slices.md`, `report/team/2A202603083_NguyenThanhQuang.md`. Phiếu, triage riêng P1, review ledger và checkpoint chỉ chuyển qua kênh nội bộ được lớp duyệt; không đưa lên GitHub. Kiểm bảo toàn và bản sao trước milestone ở local/p1/final-milestone-20261215/; các JSON audit cũ giữ nguyên như bằng chứng lịch sử, không thay thế xác nhận mới trong báo cáo này.

Lịch sử trước lượt commit/push này — Git và bảo mật milestone **PASS**: 35 tệp được đối chiếu hash bảo toàn, gồm mã chính thức/hồ sơ chủ sở hữu khác, .env, ZIP và validator; HEAD không đổi. Ba hồ sơ P1 và .env vẫn untracked; local/student_pack/ZIP bị ignore; **0 tệp staged**. git diff --check và kiểm whitespace riêng ba hồ sơ PASS. Không có thay đổi workspace ngoài ba hồ sơ P1 và .env có từ trước. Bằng chứng mới: local/p1/final-milestone-20261215/status.json và local/p1/submission-audit.json. Chưa stage/commit/push/merge/tag/nộp. Mốc lab: 90′ triage, 110′ fixes một lần, 135′ hồ sơ, 175–180′ Exit ticket; P5/coach xác nhận lịch thực tế và quyền nộp.

## T4 — bản hoàn thiện hiện hành ngày 15/12/2026

**P1 PARTIAL · GROUP SUBMISSION NOT READY.** T2–T3 và lý do weighted đã xác nhận/bàn giao theo checkpoint. 8/8 đề xuất P1; **0/8 nghiệm thu**. Đã bổ sung BEV cho tám ca và chuẩn bị **5 phản biện thật từ tệp P5 trên remote**, **0/5 xác nhận**. Trạng thái phản biện hiện là **READY_FOR_STUDENT_REVIEW**, thay trạng thái chờ đầu vào ở các checkpoint cũ.

| Chỉ số checkpoint bất biến | v1 | v2 |
| --- | --- | --- |
| Recall | 5683/6816 | 5438/6816 |
| Precision | 5683/5869 | 5438/5673 |
| IDSW | 49 | 94 |
| Fragmentation | 207 | 225 |
| Weighted Recall | 7231/8658 | 6762/8658 |

Giữ **62 passed, 0 failed, 0 skipped**, không chạy lại nghiên cứu T2–T3, không tăng test. Mẫu 44 khớp thứ tự 40/40 giữa checkpoint/evalkit/UI và bản sample nhóm trên remote. Theo chỉ thị mới ngày 15/12/2026, người dùng cho phép commit/push ba hồ sơ tổng hợp P1 ở trạng thái PARTIAL. Nhánh công bố được chuẩn bị riêng từ origin/main tại 1d3d7bdffd10, giữ nguyên workspace main; không pull/merge hay sửa phần P2–P5. Đây là cập nhật tiến độ, chưa phải tuyên bố nghiệm thu hoặc nộp bài cuối.

Đã đo thêm các điểm XY lấy mẫu trong hình chữ nhật BEV của nhãn/v1/v2, mật độ trong/ngoài hộp, độ lệch tâm điểm, trục PCA và sai góc modulo 180°, IoU v1-v2 và chênh lệch ứng viên ghép, trên các frame trước–trong–sau. Chúng bổ sung các phép đo support 3D/tốc độ/size/tâm/yaw/class/score/IDSW/gap/đồng thời đã có. **Không đồng nhất điểm BEV XY đã lấy mẫu với số điểm support 3D**. PCA có thể lẫn nền/vật lân cận, không phân biệt đầu/đuôi hoặc kiểm chiều cao. Ứng viên IoU khi không khớp chưa phải correspondence được xác nhận. Không dùng ngưỡng PCA/mật độ/đồng thuận mô hình để tự kết luận nguyên nhân.

Đã lấp phần thiếu phép đo BEV cho **8/8** phiếu; **0/6** ca thiếu chứng cứ được nâng thành kết luận chắc chắn. Giữ **6 ca thiếu chứng cứ và 2 đề xuất tạm**. Mỗi ca có mã tạm có căn cứ, số đo, ủng hộ/phản bác, giả thuyết cạnh tranh, giới hạn và điểm sinh viên cần quyết định. Phân loại dùng so sánh mô tả đa kênh chưa hiệu chuẩn, không tra nguyên nhân theo loại lỗi; kênh dữ liệu chưa được chứng minh độc lập thống kê. Bộ kiểm chữ số chỉ xác minh định dạng.

Nguồn phản biện: `ket-qua/triage_P5_DangAnhTuyen.json` ở commit remote `1fab4391e232`, đã snapshot và hash cục bộ; đủ năm ca khác P1, thuộc phần P5 theo TEAM, sample mã 44 khớp 40/40. Đối chiếu chương trình tạo 0 dự thảo đồng ý tạm và 5 đề nghị xem xét lại; đây chưa là kết luận phản biện được sinh viên xác nhận. Chương trình kiểm các trường số nhận diện được theo độ chính xác viết trong nguồn; số khác/lập luận vẫn phải xem lại. Không sửa mã hoặc evidence gốc của P5, không giả định P5 đã được coach nghiệm thu.

Validator P1 **PASS_FORMAT_ONLY**: đúng tám ca đầu, đủ mã/trường/evidence có số, không trùng ID. Chrome/Playwright đã thực thi Chèn số liệu 8/8; xuất/nhập lại qua UI chính thức, localStorage qua tải lại PASS. Phiên liên tục kiểm cả điều hướng/frame/nguồn của năm phản biện và chặn xuất khi thiếu xác nhận. Không chụp ảnh, trace hoặc gửi dữ liệu chi tiết ra AI. HTML/evalkit/tests/gói đầu vào và phần P2–P5 giữ nguyên.

Phiên hiện hành: `http://127.0.0.1:8844/`; chọn P1 hoặc Phản biện. Mã/số/evidence đã điền; bên trái nêu điểm cần kiểm và quyết định, bên phải là viewer chính thức. Chỉ sinh viên tự xem, chỉnh và xác nhận. Ledger tách dự thảo/xác nhận; xuất P1 sau đủ 8, phản biện sau đủ 5. Chưa có bản xuất P1 đã nghiệm thu. Dữ liệu riêng nằm tại `local/p1/completion-20261215/`, không stage hoặc gửi GitHub.

Báo cáo cá nhân/bài học/Exit ticket ghi theo xác nhận thật. Hiện chưa có bài học hay Exit ticket hoàn tất được xác nhận; tài liệu ôn ba câu đã sẵn sàng. T2–T3 đã bàn giao; phần bổ sung T4 và phản biện chỉ chuẩn bị bàn giao, chưa tuyên bố đã chuyển P2–P5. Xem báo cáo thiếu sót nhóm/rubric trong thư mục completion. Repo hiện public và tài khoản kết nối có quyền push; chưa có bằng chứng coach xác nhận chính sách repo/kênh nộp. Giữ **WAITING_FOR_COACH** cho chính sách; không tự đổi quyền hoặc phát hành dữ liệu chi tiết. Không tự chấm điểm hoặc nhận 100/100.
