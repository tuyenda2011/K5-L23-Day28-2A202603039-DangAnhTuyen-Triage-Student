# Tái lập số liệu — Nhóm 44 · Đặng Anh Tuyền

Lệnh đã chạy cục bộ (wrapper truyền thêm `--pack` tuyệt đối và `--json`):

```
python -m evalkit --metrics all --v1
python -m evalkit --metrics all
```

## Gộp 5 sequence

| Chỉ số | Bản | Đội mô hình công bố | Nhóm đo | Chênh lệch | Tử số / mẫu số | Giải thích chênh lệch |
| --- | --- | --- | --- | --- | --- | --- |
| Recall | v1 | 83.3800% | 83.3773% | -0.002653 đpt | 5683/6816 | Khớp sau làm tròn 0,01 đpt |
| Recall | v2 | 79.7800% | 79.7829% | +0.002864 đpt | 5438/6816 | Khớp sau làm tròn 0,01 đpt |
| Precision | v1 | 96.8300% | 96.8308% | +0.000806 đpt | 5683/5869 | Khớp sau làm tròn 0,01 đpt |
| Precision | v2 | 95.8600% | 95.8576% | -0.002429 đpt | 5438/5673 | Khớp sau làm tròn 0,01 đpt |
| IDSW | v1 | 49 | 49 | +0.000000 | 49 sự kiện; không có mẫu số | Khớp |
| IDSW | v2 | 94 | 94 | +0.000000 | 94 sự kiện; không có mẫu số | Khớp |
| Frag | v1 | 207 | 207 | +0.000000 | 207 sự kiện; không có mẫu số | Khớp |
| Frag | v2 | 225 | 225 | +0.000000 | 225 sự kiện; không có mẫu số | Khớp |

Recall = TP / số hộp nhãn. Precision = TP / số hộp dự đoán. IDSW và Frag là số đếm sự kiện, ghi số đếm và cách đếm vào cột bằng chứng.

## Theo sequence (v1)

| Sequence | Số hộp nhãn | Số hộp dự đoán | TP | Recall | Precision | IDSW | Frag |
| --- | --- | --- | --- | --- | --- | --- | --- |
| sequence_01 | 1662 | 1450 | 1431 | 86.1011% (1431/1662) | 98.6897% (1431/1450) | 18 | 57 |
| sequence_02 | 1079 | 987 | 987 | 91.4736% (987/1079) | 100.0000% (987/987) | 0 | 26 |
| sequence_03 | 1155 | 1006 | 869 | 75.2381% (869/1155) | 86.3817% (869/1006) | 12 | 33 |
| sequence_04 | 1422 | 1125 | 1110 | 78.0591% (1110/1422) | 98.6667% (1110/1125) | 10 | 50 |
| sequence_05 | 1498 | 1301 | 1286 | 85.8478% (1286/1498) | 98.8470% (1286/1301) | 9 | 41 |

## Theo sequence (v2)

| Sequence | Số hộp nhãn | Số hộp dự đoán | TP | Recall | Precision | IDSW | Frag |
| --- | --- | --- | --- | --- | --- | --- | --- |
| sequence_01 | 1662 | 1378 | 1350 | 81.2274% (1350/1662) | 97.9681% (1350/1378) | 25 | 62 |
| sequence_02 | 1079 | 941 | 931 | 86.2836% (931/1079) | 98.9373% (931/941) | 11 | 32 |
| sequence_03 | 1155 | 969 | 825 | 71.4286% (825/1155) | 85.1393% (825/969) | 22 | 34 |
| sequence_04 | 1422 | 1099 | 1071 | 75.3165% (1071/1422) | 97.4522% (1071/1099) | 20 | 54 |
| sequence_05 | 1498 | 1286 | 1261 | 84.1789% (1261/1498) | 98.0560% (1261/1286) | 16 | 43 |

## Giao thức đã kiểm

- BEV IoU ≥ 0,3; greedy IoU cao nhất trước; hòa theo chỉ số dòng nhãn rồi dự đoán; không xét class.
- Cộng TP, GT, Pred trước khi chia; không trung bình recall sequence.
- IDSW: đổi pred ID so với lần khớp gần nhất của track nhãn, kể cả sau miss/gap.
- Frag: số đoạn dòng nhãn liên tiếp khớp trừ 1, chặn dưới bằng 0. Dòng nhãn vắng không tự tạo đoạn mới.
- Không lọc score; mẫu số 0 hiển thị N/A. Mọi bảng dưới là tổng hợp.

## Kiểm đếm đầy đủ

| Bản | Sequence | TP | FP | FN | GT | Pred |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| v1 | sequence_01 | 1431 | 19 | 231 | 1662 | 1450 |
| v1 | sequence_02 | 987 | 0 | 92 | 1079 | 987 |
| v1 | sequence_03 | 869 | 137 | 286 | 1155 | 1006 |
| v1 | sequence_04 | 1110 | 15 | 312 | 1422 | 1125 |
| v1 | sequence_05 | 1286 | 15 | 212 | 1498 | 1301 |
| v1 | pooled | 5683 | 186 | 1133 | 6816 | 5869 |
| v2 | sequence_01 | 1350 | 28 | 312 | 1662 | 1378 |
| v2 | sequence_02 | 931 | 10 | 148 | 1079 | 941 |
| v2 | sequence_03 | 825 | 144 | 330 | 1155 | 969 |
| v2 | sequence_04 | 1071 | 28 | 351 | 1422 | 1099 |
| v2 | sequence_05 | 1261 | 25 | 237 | 1498 | 1286 |
| v2 | pooled | 5438 | 235 | 1378 | 6816 | 5673 |

## Độ nhạy giao thức

Mỗi thí nghiệm chỉ đổi một yếu tố so với baseline.

| Thí nghiệm | Bản | Recall (TP/GT) | Precision (TP/Pred) | IDSW | Frag | ΔRecall so baseline (đpt) |
| --- | --- | --- | --- | ---: | ---: | ---: |
| baseline | v1 | 83.3773% (5683/6816) | 96.8308% (5683/5869) | 49 | 207 | +0.000000 |
| baseline | v2 | 79.7829% (5438/6816) | 95.8576% (5438/5673) | 94 | 225 | +0.000000 |
| consecutive_idsw | v1 | 83.3773% (5683/6816) | 96.8308% (5683/5869) | 27 | 207 | +0.000000 |
| consecutive_idsw | v2 | 79.7829% (5438/6816) | 95.8576% (5438/5673) | 51 | 225 | +0.000000 |
| iou_0.5 | v1 | 82.1303% (5598/6816) | 95.3825% (5598/5869) | 48 | 221 | -1.247066 |
| iou_0.5 | v2 | 78.6238% (5359/6816) | 94.4650% (5359/5673) | 92 | 233 | -1.159038 |

## Chênh lệch v2 − v1

| Chỉ số | Chênh lệch | Tương đối so v1 |
| --- | --- | --- |
| tp | -245 | -4.3111% |
| n_gt | 0 | 0.0000% |
| n_pred | -196 | -3.3396% |
| fn | 245 | 21.6240% |
| fp | 49 | 26.3441% |
| idsw | 45 | 91.8367% |
| frag | 18 | 8.6957% |
| recall | -3.594484 đpt | -4.3111% |
| precision | -0.973235 đpt | -1.0051% |

## Đối chiếu công bố theo sequence

| Bản | Sequence | Chỉ số | Công bố | Đo | Sai lệch (đpt cho tỷ lệ; số đếm cho phần còn lại) |
| --- | --- | --- | --- | --- | --- |
| v1 | sequence_01 | tp | 1431 | 1431 | 0 |
| v1 | sequence_01 | n_gt | 1662 | 1662 | 0 |
| v1 | sequence_01 | n_pred | 1450 | 1450 | 0 |
| v1 | sequence_01 | fn | N/A (không công bố) | 231 | N/A (không công bố) |
| v1 | sequence_01 | fp | N/A (không công bố) | 19 | N/A (không công bố) |
| v1 | sequence_01 | idsw | 18 | 18 | 0 |
| v1 | sequence_01 | frag | 57 | 57 | 0 |
| v1 | sequence_01 | recall | 86.1000% | 86.1011% | 0.0010830324909782973 |
| v1 | sequence_01 | precision | 98.6900% | 98.6897% | -0.0003448275862072414 |
| v1 | sequence_02 | tp | 987 | 987 | 0 |
| v1 | sequence_02 | n_gt | 1079 | 1079 | 0 |
| v1 | sequence_02 | n_pred | 987 | 987 | 0 |
| v1 | sequence_02 | fn | N/A (không công bố) | 92 | N/A (không công bố) |
| v1 | sequence_02 | fp | N/A (không công bố) | 0 | N/A (không công bố) |
| v1 | sequence_02 | idsw | 0 | 0 | 0 |
| v1 | sequence_02 | frag | 26 | 26 | 0 |
| v1 | sequence_02 | recall | 91.4700% | 91.4736% | 0.003586654309550852 |
| v1 | sequence_02 | precision | 100.0000% | 100.0000% | 0.0 |
| v1 | sequence_03 | tp | 869 | 869 | 0 |
| v1 | sequence_03 | n_gt | 1155 | 1155 | 0 |
| v1 | sequence_03 | n_pred | 1006 | 1006 | 0 |
| v1 | sequence_03 | fn | N/A (không công bố) | 286 | N/A (không công bố) |
| v1 | sequence_03 | fp | N/A (không công bố) | 137 | N/A (không công bố) |
| v1 | sequence_03 | idsw | 12 | 12 | 0 |
| v1 | sequence_03 | frag | 33 | 33 | 0 |
| v1 | sequence_03 | recall | 75.2400% | 75.2381% | -0.001904761904758523 |
| v1 | sequence_03 | precision | 86.3800% | 86.3817% | 0.0017097415506928115 |
| v1 | sequence_04 | tp | 1110 | 1110 | 0 |
| v1 | sequence_04 | n_gt | 1422 | 1422 | 0 |
| v1 | sequence_04 | n_pred | 1125 | 1125 | 0 |
| v1 | sequence_04 | fn | N/A (không công bố) | 312 | N/A (không công bố) |
| v1 | sequence_04 | fp | N/A (không công bố) | 15 | N/A (không công bố) |
| v1 | sequence_04 | idsw | 10 | 10 | 0 |
| v1 | sequence_04 | frag | 50 | 50 | 0 |
| v1 | sequence_04 | recall | 78.0600% | 78.0591% | -0.0009282700421886503 |
| v1 | sequence_04 | precision | 98.6700% | 98.6667% | -0.0033333333333329662 |
| v1 | sequence_05 | tp | 1286 | 1286 | 0 |
| v1 | sequence_05 | n_gt | 1498 | 1498 | 0 |
| v1 | sequence_05 | n_pred | 1301 | 1301 | 0 |
| v1 | sequence_05 | fn | N/A (không công bố) | 212 | N/A (không công bố) |
| v1 | sequence_05 | fp | N/A (không công bố) | 15 | N/A (không công bố) |
| v1 | sequence_05 | idsw | 9 | 9 | 0 |
| v1 | sequence_05 | frag | 41 | 41 | 0 |
| v1 | sequence_05 | recall | 85.8500% | 85.8478% | -0.0022029372496734645 |
| v1 | sequence_05 | precision | 98.8500% | 98.8470% | -0.0029592621060725577 |
| v2 | sequence_01 | tp | 1350 | 1350 | 0 |
| v2 | sequence_01 | n_gt | 1662 | 1662 | 0 |
| v2 | sequence_01 | n_pred | 1378 | 1378 | 0 |
| v2 | sequence_01 | fn | N/A (không công bố) | 312 | N/A (không công bố) |
| v2 | sequence_01 | fp | N/A (không công bố) | 28 | N/A (không công bố) |
| v2 | sequence_01 | idsw | 25 | 25 | 0 |
| v2 | sequence_01 | frag | 62 | 62 | 0 |
| v2 | sequence_01 | recall | 81.2300% | 81.2274% | -0.0025631768953093825 |
| v2 | sequence_01 | precision | 97.9700% | 97.9681% | -0.0019303338171239304 |
| v2 | sequence_02 | tp | 931 | 931 | 0 |
| v2 | sequence_02 | n_gt | 1079 | 1079 | 0 |
| v2 | sequence_02 | n_pred | 941 | 941 | 0 |
| v2 | sequence_02 | fn | N/A (không công bố) | 148 | N/A (không công bố) |
| v2 | sequence_02 | fp | N/A (không công bố) | 10 | N/A (không công bố) |
| v2 | sequence_02 | idsw | 11 | 11 | 0 |
| v2 | sequence_02 | frag | 32 | 32 | 0 |
| v2 | sequence_02 | recall | 86.2800% | 86.2836% | 0.0035959221501347116 |
| v2 | sequence_02 | precision | 98.9400% | 98.9373% | -0.002699256110516579 |
| v2 | sequence_03 | tp | 825 | 825 | 0 |
| v2 | sequence_03 | n_gt | 1155 | 1155 | 0 |
| v2 | sequence_03 | n_pred | 969 | 969 | 0 |
| v2 | sequence_03 | fn | N/A (không công bố) | 330 | N/A (không công bố) |
| v2 | sequence_03 | fp | N/A (không công bố) | 144 | N/A (không công bố) |
| v2 | sequence_03 | idsw | 22 | 22 | 0 |
| v2 | sequence_03 | frag | 34 | 34 | 0 |
| v2 | sequence_03 | recall | 71.4300% | 71.4286% | -0.0014285714285744433 |
| v2 | sequence_03 | precision | 85.1400% | 85.1393% | -0.0006811145510932093 |
| v2 | sequence_04 | tp | 1071 | 1071 | 0 |
| v2 | sequence_04 | n_gt | 1422 | 1422 | 0 |
| v2 | sequence_04 | n_pred | 1099 | 1099 | 0 |
| v2 | sequence_04 | fn | N/A (không công bố) | 351 | N/A (không công bố) |
| v2 | sequence_04 | fp | N/A (không công bố) | 28 | N/A (không công bố) |
| v2 | sequence_04 | idsw | 20 | 20 | 0 |
| v2 | sequence_04 | frag | 54 | 54 | 0 |
| v2 | sequence_04 | recall | 75.3200% | 75.3165% | -0.003544303797464732 |
| v2 | sequence_04 | precision | 97.4500% | 97.4522% | 0.0022292993630546043 |
| v2 | sequence_05 | tp | 1261 | 1261 | 0 |
| v2 | sequence_05 | n_gt | 1498 | 1498 | 0 |
| v2 | sequence_05 | n_pred | 1286 | 1286 | 0 |
| v2 | sequence_05 | fn | N/A (không công bố) | 237 | N/A (không công bố) |
| v2 | sequence_05 | fp | N/A (không công bố) | 25 | N/A (không công bố) |
| v2 | sequence_05 | idsw | 16 | 16 | 0 |
| v2 | sequence_05 | frag | 43 | 43 | 0 |
| v2 | sequence_05 | recall | 84.1800% | 84.1789% | -0.001094793057410115 |
| v2 | sequence_05 | precision | 98.0600% | 98.0560% | -0.004012441679634993 |

QA: kiểm TP+FN=GT, TP+FP=Pred, phân hoạch lát, trọng số đơn vị, đối chiếu CLI chính thức cả 6 cấu hình và chạy lặp 2 lần. Không tự quy sai lệch cho một nguyên nhân khi chưa có phép thử xác nhận.

## Final audit 15/12/2026 — phân biệt công bố và tái lập

Nguồn chính thức student_pack.zip. Kết quả trong local/p1/final-audit-20261215/analysis/aggregates.json trùng toàn bộ số đo checkpoint final-official-run02. Đã sao lưu ba hồ sơ trước audit; không xử lý tiếp Data-VF.

Chương trình cục bộ đã đối chiếu model_report.json: **60 số đếm được công bố khớp tuyệt đối** (TP, GT, Pred, IDSW, Frag ở 5 sequence và pooled, cả hai bản). Report không công bố trực tiếp **24 ô FP/FN**, nên N/A/None ở cột công bố và chênh lệch nghĩa là không có mốc so sánh, không phải chênh lệch 0. FP=Pred−TP và FN=GT−TP đã được tính và kiểm đầy đủ phía trên.

**24 tỷ lệ recall/precision** (pooled và từng sequence) đều khớp khi làm tròn đến **0,01 đpt**. Sai lệch tuyệt đối lớn nhất **0,004012442 đpt**, nhỏ hơn nửa đơn vị làm tròn 0,005 đpt. Kiểm tra này chặt hơn mô tả dung sai cũ 0,1%; các sai lệch nhỏ là do số công bố đã làm tròn, không phải bằng chứng về lỗi mô hình hoặc dữ liệu. README hiển thị 83,4%→79,8%, ít chữ số hơn model_report.

Delta Recall đo từ TP/GT chưa làm tròn là −3,594484 đpt; delta từ số công bố hai chữ số là −3,600000 đpt. Chênh hai delta là +0,005516 đpt, phù hợp việc làm tròn riêng hai tỷ lệ. Không lấy hiệu hai tỷ lệ đã làm tròn để thay số đo.

IoU 0,5 làm mất thêm 85 TP v1 và 79 TP v2; delta v2−v1 vẫn âm, −3,506455 đpt. Kết luận suy giảm bền với hai ngưỡng đã thử, không khẳng định cho mọi ngưỡng. Quy tắc IDSW liền kề giảm 49→27 ở v1, 94→51 ở v2; phần chênh 22/43 là thay đổi baseline đếm sau lần khớp không liền kề. Chỉ đổi IDSW không đổi recall, precision hay Frag. IDSW đo trên track nhãn, không cộng sự kiện phía prediction từ bảng episode. Frag xét chuỗi dòng nhãn có mặt; frame nhãn vắng không tự kết thúc một đoạn khớp.

Lệnh audit thực tế tại gốc repo:

```powershell
.\.venv\Scripts\python.exe -X utf8 local/p1/p1qa.py analyze --coach-approved --pack student_pack --out local/p1/final-audit-20261215/analysis
.\.venv\Scripts\python.exe -X utf8 check_setup.py
```

Wrapper gọi CLI với --pack tuyệt đối và --json, cho baseline, --iou 0.5 và --consecutive-idsw, mỗi cấu hình cả v1/v2. Chạy lặp 2 lần giống nhau, khớp 6 CLI; kiểm TP+FN=GT và TP+FP=Pred ở từng sequence/pooled; không làm tròn trước khi tính delta. **62 passed, 0 failed, 0 skipped; checker PASS.** Hash gói/checkpoint và .env kiểm ở final-status.json. Thư mục output đã tồn tại; chạy lại chọn tên mới. Không có điểm coach hoặc nguyên nhân episode được chương trình xác nhận.

## Bàn giao T2–T3 — milestone 15/12/2026

Nguyễn Thanh Quang xác nhận **đã bàn giao T2–T3 qua kênh nội bộ** trong phiên làm việc này. Giữ nguyên kết quả và bằng chứng QA checkpoint **62 passed, 0 failed, 0 skipped**; lượt hoàn thiện hồ sơ không chạy lại evalkit hoặc tăng số test. P4 kiểm nhận bản bổ sung lý do trọng số tại [slices.md](slices.md).

| Nội dung cho lead/P4 | Số liệu đã khóa |
| --- | --- |
| Recall v1 → v2 | 5683/6816 → 5438/6816; 83,3773% → 79,7829%; −3,594484 đpt |
| Precision v1 → v2 | 5683/5869 → 5438/5673; 96,8308% → 95,8576%; −0,973235 đpt |
| Weighted Recall v1 → v2 | 7231/8658 → 6762/8658; 83,5181% → 78,1012%; −5,416955 đpt |
| So sánh hai delta recall | Weighted giảm thêm 1,822472 đpt so với recall thường |
| IDSW, báo riêng | 49 → 94; +45 sự kiện; 100×45/49 = **91,84%** |
| Fragmentation | 207 → 225; +18 sự kiện; 100×18/207 = **8,70%** |
| Class 5 | 441/522 → 231/522; −40,2299 đpt; **210/245 = 85,71%** TP mất ròng |
| Lát quan trọng | 10–30 m mất 171 TP; ≥30 điểm mất 182 TP; đầu/giữa/cuối mất 117/86/42; gần gap mất 45 TP |

Bộ trọng số 1,1,1,2,2 theo ví dụ T6 được sinh viên xác nhận dùng để **kiểm tra độ nhạy khi tăng tầm quan trọng class 4–5**, áp như nhau cho v1/v2. Không gán mức nguy hiểm, không chọn vì mức suy giảm lớn hơn. Recall và precision giảm, trong khi IDSW/Frag tăng: cần báo đồng thời các chỉ số này.

Các lát chồng nhau nên không cộng đóng góp giữa các dimension. FN/GT gần gap thấp hơn phần còn lại; chưa đủ kết luận PRC. GT là nhãn thực hành; matching không xét class. Chưa thể quy 245 TP mất ròng cho MDL/LBL/SNS/PRC từ số tổng hợp hoặc ngoại suy tỷ lệ nguyên nhân của mẫu ưu tiên 40 ca. Sinh viên phải xem từng ca cục bộ và tự xác nhận; AI không nhận dữ liệu episode.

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
