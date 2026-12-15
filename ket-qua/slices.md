# Cắt lát — Nhóm 44 · Đặng Anh Tuyền

Mỗi ô recall ghi cả tỉ lệ và tử số / mẫu số, ví dụ `71,2% (412/579)`. Lát có mẫu số dưới 30 thì ghi rõ là ít mẫu. Dùng cùng điều kiện lọc hộp nhãn cho v1 và v2. Một hộp được tính vào tử số khi `lab_match >= 0`. Xem ví dụ ở mục 5 của `docs/lab-day28.html`.

| Lát | Định nghĩa | Recall v1 (a/b) | Recall v2 (a/b) | Nhận xét |
| --- | --- | --- | --- | --- |
| class: 1 | class nhãn 1–5; cùng matching class-agnostic | 82.8366% (3808/4597) | 82.3798% (3787/4597) | Δ=-0.4568 đpt; GT=4597; lost=21; gained=0 |
| class: 2 | class nhãn 1–5; cùng matching class-agnostic | 90.9910% (202/222) | 90.9910% (202/222) | Δ=+0.0000 đpt; GT=222; lost=0; gained=0 |
| class: 3 | class nhãn 1–5; cùng matching class-agnostic | 80.6452% (125/155) | 80.6452% (125/155) | Δ=+0.0000 đpt; GT=155; lost=0; gained=0 |
| class: 4 | class nhãn 1–5; cùng matching class-agnostic | 83.8636% (1107/1320) | 82.8030% (1093/1320) | Δ=-1.0606 đpt; GT=1320; lost=14; gained=0 |
| class: 5 | class nhãn 1–5; cùng matching class-agnostic | 84.4828% (441/522) | 44.2529% (231/522) | Δ=-40.2299 đpt; GT=522; lost=210; gained=0 |
| distance: 0–10 m | BEV hypot(x,y); [0,10), [10,30), [30,+∞) m | 92.3077% (492/533) | 91.1820% (486/533) | Δ=-1.1257 đpt; GT=533; lost=6; gained=0 |
| distance: 10–30 m | BEV hypot(x,y); [0,10), [10,30), [30,+∞) m | 86.8906% (2121/2441) | 79.8853% (1950/2441) | Δ=-7.0053 đpt; GT=2441; lost=171; gained=0 |
| distance: 30+ m | BEV hypot(x,y); [0,10), [10,30), [30,+∞) m | 79.9063% (3070/3842) | 78.1364% (3002/3842) | Δ=-1.7699 đpt; GT=3842; lost=68; gained=0 |
| gap: còn lại | ego.T[g]=null, g>0; gần nếu g−2≤frame≤g+1 | 82.1572% (4715/5739) | 78.6722% (4515/5739) | Δ=-3.4849 đpt; GT=5739; lost=200; gained=0 |
| gap: gần | ego.T[g]=null, g>0; gần nếu g−2≤frame≤g+1 | 89.8793% (968/1077) | 85.7010% (923/1077) | Δ=-4.1783 đpt; GT=1077; lost=45; gained=0 |
| phase: cuối | min(2,floor(3*frame/n_frames)); đầu/giữa/cuối | 76.8577% (1448/1884) | 74.6285% (1406/1884) | Δ=-2.2293 đpt; GT=1884; lost=42; gained=0 |
| phase: giữa | min(2,floor(3*frame/n_frames)); đầu/giữa/cuối | 83.1647% (1808/2174) | 79.2088% (1722/2174) | Δ=-3.9558 đpt; GT=2174; lost=86; gained=0 |
| phase: đầu | min(2,floor(3*frame/n_frames)); đầu/giữa/cuối | 87.9985% (2427/2758) | 83.7563% (2310/2758) | Δ=-4.2422 đpt; GT=2758; lost=117; gained=0 |
| points: 0 | support src=label ghép (frame,id); missing tách khỏi 0 | 7.0878% (46/649) | 6.9337% (45/649) | Δ=-0.1541 đpt; GT=649; lost=1; gained=0 |
| points: 1–7 | support src=label ghép (frame,id); missing tách khỏi 0 | 11.2971% (27/239) | 10.8787% (26/239) | Δ=-0.4184 đpt; GT=239; lost=1; gained=0 |
| points: 30+ | support src=label ghép (frame,id); missing tách khỏi 0 | 95.4131% (3973/4164) | 91.0423% (3791/4164) | Δ=-4.3708 đpt; GT=4164; lost=182; gained=0 |
| points: 8–29 | support src=label ghép (frame,id); missing tách khỏi 0 | 92.8005% (1637/1764) | 89.3424% (1576/1764) | Δ=-3.4580 đpt; GT=1764; lost=61; gained=0 |
| points: missing | support src=label ghép (frame,id); missing tách khỏi 0 | N/A (0/0) | N/A (0/0) | Δ=N/A; GT=0; lost=0; gained=0; ít mẫu (<30) |
| sequence: sequence_01 | phân hoạch sequence_01…05 | 86.1011% (1431/1662) | 81.2274% (1350/1662) | Δ=-4.8736 đpt; GT=1662; lost=81; gained=0 |
| sequence: sequence_02 | phân hoạch sequence_01…05 | 91.4736% (987/1079) | 86.2836% (931/1079) | Δ=-5.1900 đpt; GT=1079; lost=56; gained=0 |
| sequence: sequence_03 | phân hoạch sequence_01…05 | 75.2381% (869/1155) | 71.4286% (825/1155) | Δ=-3.8095 đpt; GT=1155; lost=44; gained=0 |
| sequence: sequence_04 | phân hoạch sequence_01…05 | 78.0591% (1110/1422) | 75.3165% (1071/1422) | Δ=-2.7426 đpt; GT=1422; lost=39; gained=0 |
| sequence: sequence_05 | phân hoạch sequence_01…05 | 85.8478% (1286/1498) | 84.1789% (1261/1498) | Δ=-1.6689 đpt; GT=1498; lost=25; gained=0 |

## Lát nào suy giảm nhiều nhất từ v1 sang v2?

Class 5 suy giảm mạnh nhất: 441/522 → 231/522, **−40,2299 đpt**, mất 210 TP; chiếm **210/245 = 85,7143%** số mất ròng toàn bộ. Không có lát GT>0 nào cải thiện; class 2–3 giữ nguyên, không gọi là cải thiện.

## Lát nào có recall thấp ở cả hai bản (khả năng không phải do mô hình)?

Lát 0 điểm: 46/649 → 45/649 (7,0878% → 6,9337%); 1–7 điểm: 27/239 → 26/239 (11,2971% → 10,8787%). Hai lát gộp chỉ mất thêm 2 TP trên 888 GT. Gợi ý xem SNS/LBL/đồng bộ cho mức khó sẵn có; chưa xác nhận nguyên nhân. Lát ≥30 điểm mất 182 TP trên 4164 GT, nên chưa có cơ sở quy toàn bộ suy giảm mới cho ít điểm.

## Đọc kết quả và giới hạn

Lost = v1 khớp/v2 không; gained = v2 khớp/v1 không. ΔRecall = 100×(gained−lost)/GT.
Ngưỡng ngoài ví dụ <10 m và <8 điểm là lựa chọn mô tả của P1, áp nhất quán cho hai bản.
Không coi các hộp liên tiếp cùng track là các quan sát độc lập; không gọi chênh lệch là có ý nghĩa thống kê.
Mỗi dimension là một phân hoạch riêng, không cộng các dimension với nhau.

### class

Lát có đóng góp mất ròng lớn nhất (GT≥30): 5; lost−gained=210, Δ=-40.2299 đpt; GT=522.

Cải thiện: không có trong phép đo này.

Ổn định ròng: 2, 3.

Đổi chiều so pooled: không có trong phép đo này.

### distance

Lát có đóng góp mất ròng lớn nhất (GT≥30): 10–30 m; lost−gained=171, Δ=-7.0053 đpt; GT=2441.

Cải thiện: không có trong phép đo này.

Ổn định ròng: không có trong phép đo này.

Đổi chiều so pooled: không có trong phép đo này.

### gap

Lát có đóng góp mất ròng lớn nhất (GT≥30): còn lại; lost−gained=200, Δ=-3.4849 đpt; GT=5739.

Cải thiện: không có trong phép đo này.

Ổn định ròng: không có trong phép đo này.

Đổi chiều so pooled: không có trong phép đo này.

### phase

Lát có đóng góp mất ròng lớn nhất (GT≥30): đầu; lost−gained=117, Δ=-4.2422 đpt; GT=2758.

Cải thiện: không có trong phép đo này.

Ổn định ròng: không có trong phép đo này.

Đổi chiều so pooled: không có trong phép đo này.

### points

Lát có đóng góp mất ròng lớn nhất (GT≥30): 30+; lost−gained=182, Δ=-4.3708 đpt; GT=4164.

Cải thiện: không có trong phép đo này.

Ổn định ròng: không có trong phép đo này.

Đổi chiều so pooled: không có trong phép đo này.

### sequence

Lát có đóng góp mất ròng lớn nhất (GT≥30): sequence_01; lost−gained=81, Δ=-4.8736 đpt; GT=1662.

Cải thiện: không có trong phép đo này.

Ổn định ròng: không có trong phép đo này.

Đổi chiều so pooled: không có trong phép đo này.

## Gần gap và lỗi đồng thời

| Vùng | Lỗi v1 / GT | Lỗi v2 / GT |
| --- | --- | --- |
| còn lại | 17.8428% (1024/5739) | 21.3278% (1224/5739) |
| gần | 10.1207% (109/1077) | 14.2990% (154/1077) |

| Bản | Sequence | Frame có ≥2 track lỗi / tổng frame | Track-frame lỗi | Histogram (số track lỗi:số frame) |
| --- | --- | --- | ---: | --- |
| v1 | sequence_01 | 88.3333% (53/60) | 324 | {'0': 2, '1': 5, '10': 4, '11': 2, '12': 2, '14': 2, '2': 6, '3': 12, '4': 7, '5': 2, '6': 4, '7': 3, '8': 7, '9': 2} |
| v1 | sequence_02 | 43.3333% (26/60) | 92 | {'0': 14, '1': 20, '2': 14, '3': 7, '4': 3, '5': 1, '6': 1} |
| v1 | sequence_03 | 66.6667% (40/60) | 438 | {'0': 8, '1': 12, '10': 1, '11': 3, '12': 1, '13': 1, '14': 2, '15': 2, '16': 1, '2': 8, '24': 1, '3': 5, '34': 1, '4': 3, '5': 1, '53': 1, '6': 5, '7': 1, '71': 1, '8': 1, '9': 1} |
| v1 | sequence_04 | 80.0000% (48/60) | 351 | {'0': 5, '1': 7, '10': 1, '11': 1, '12': 1, '14': 2, '15': 1, '16': 1, '17': 1, '2': 12, '23': 1, '24': 1, '29': 2, '3': 11, '4': 5, '5': 3, '6': 1, '7': 1, '8': 2, '9': 1} |
| v1 | sequence_05 | 83.3333% (50/60) | 264 | {'0': 5, '1': 5, '10': 1, '11': 2, '12': 1, '15': 1, '2': 13, '22': 1, '3': 9, '4': 7, '5': 7, '7': 3, '8': 4, '9': 1} |
| v2 | sequence_01 | 96.6667% (58/60) | 476 | {'0': 1, '1': 1, '10': 1, '11': 6, '12': 6, '13': 1, '14': 3, '15': 1, '16': 2, '17': 1, '2': 2, '3': 6, '4': 5, '5': 8, '6': 3, '7': 4, '8': 1, '9': 8} |
| v2 | sequence_02 | 71.6667% (43/60) | 216 | {'0': 7, '1': 10, '11': 3, '13': 1, '2': 10, '3': 12, '4': 4, '5': 3, '6': 4, '7': 2, '8': 1, '9': 3} |
| v2 | sequence_03 | 91.6667% (55/60) | 531 | {'1': 5, '10': 1, '11': 2, '12': 1, '13': 2, '14': 3, '16': 2, '17': 2, '2': 7, '24': 1, '3': 10, '34': 1, '4': 6, '5': 3, '52': 1, '6': 4, '67': 1, '7': 2, '8': 4, '9': 2} |
| v2 | sequence_04 | 93.3333% (56/60) | 444 | {'0': 2, '1': 2, '10': 1, '11': 2, '12': 2, '14': 2, '15': 1, '17': 1, '18': 1, '2': 6, '28': 2, '3': 10, '31': 1, '4': 10, '40': 1, '5': 7, '6': 3, '7': 3, '8': 2, '9': 1} |
| v2 | sequence_05 | 90.0000% (54/60) | 357 | {'0': 2, '1': 4, '10': 3, '11': 5, '12': 2, '15': 1, '2': 11, '22': 1, '3': 6, '4': 4, '5': 5, '6': 3, '7': 1, '8': 7, '9': 5} |

Histogram đếm một track mỗi frame, gộp mọi loại lỗi; phía L và P là hai đơn vị riêng. Dùng frame sự kiện thật, không kéo đầy khoảng episode. Đồng thời/gần gap là tương quan; MDL/LBL/SNS/PRC vẫn cần kiểm định trực quan và giả thuyết cạnh tranh.

## Recall có trọng số (bàn giao P4)

Trọng số dùng chung v1/v2: {'1': 1, '2': 1, '3': 1, '4': 2, '5': 2}. Trạng thái: **CONFIRMED_SENSITIVITY_RATIONALE** — Nguyễn Thanh Quang xác nhận trong phiên làm việc ngày 15/12/2026 (Asia/Saigon).

Đây là phép đánh giá bổ sung để kiểm tra độ nhạy của chất lượng mô hình khi tăng tầm quan trọng của class 4–5. Dùng đúng ví dụ T6, giữ cùng trọng số và matching cho v1/v2; không chọn trọng số vì kết quả suy giảm lớn hơn. Không suy đoán tên hoặc mức độ nguy hiểm của class.

| Bản | Tử số trọng số | Mẫu số trọng số | Weighted recall | Recall thường | Δ weighted−thường (đpt) |
| --- | ---: | ---: | --- | --- | --- |
| v1 | 7231 | 8658 | 83.5181% (7231/8658) | 83.3773% (5683/6816) | +0.140786 |
| v2 | 6762 | 8658 | 78.1012% (6762/8658) | 79.7829% (5438/6816) | -1.681686 |

ΔWeighted v2−v1 = -5.416955 đpt; ΔRecall thường = -3.594484 đpt.

Tử số = Σw_class×TP_class; mẫu số = Σw_class×GT_class; trọng số đơn vị đã kiểm bằng recall thường. IDSW báo riêng trong metrics_repro.md.

## Final audit — diễn giải có căn cứ và phản chứng

Ngày 15/12/2026, gói student_pack.zip chính thức; nguồn số liệu local/p1/final-audit-20261215/analysis/aggregates.json trùng checkpoint run02. GT là kích thước mẫu tính theo hộp-frame, không phải số track độc lập.

| Phát hiện | Giả thuyết được gợi ý | Phản chứng / phép đo còn thiếu |
| --- | --- | --- |
| Class 5 chỉ chiếm 522/6816=7,6585% GT nhưng 210/245=85,7143% TP mất | Suy giảm tập trung theo class | Chưa biết nghĩa class Ngày 24; kiểm nhãn/score/yaw/size/đồng bộ trước gán MDL/LBL |
| 10–30 m mất 171/245=69,7959% TP; xa ≥30 m mất 68 TP | Suy giảm mới không chỉ ở vật rất xa | Class/distance/points chồng nhau; cần phân tầng chung trước quy nguyên nhân |
| ≥30 điểm mất 182/245=74,2857%; <8 điểm mất 2/245=0,8163% | Ít điểm giải thích mức khó sẵn có, chưa giải thích phần lớn suy giảm mới | Nhiều điểm không chứng minh nhãn đúng; cần BEV và kiểm hình học |
| Gần gap mất 45/1077; còn lại mất 200/5739 | Delta gần gap xấu hơn khoảng 0,6934 đpt | FN/GT v2 gần gap 154/1077=14,2990% thấp hơn phần còn lại 1224/5739=21,3278%; không ủng hộ diễn giải mọi lỗi dồn gần gap |
| Đầu/giữa/cuối mất 117/86/42 TP; cuối có recall v2 thấp nhất 1406/1884=74,6285% | Suy giảm mới lớn nhất ở đầu, mức khó tuyệt đối cao nhất ở cuối | Thành phần class/distance/points thay đổi; không suy drift hoặc PRC chỉ từ vị trí |

Class 5 **làm thay đổi nhận định chung**: pooled giảm 3,5945 đpt che khuất class giảm 40,2299 đpt; class 2–3 giữ nguyên. Không có lát đổi dấu so pooled; không bịa lát cải thiện. Theo sequence, giảm theo tỷ lệ mạnh nhất ở sequence_02 (−5,1900 đpt, mất 56/1079), còn số TP mất lớn nhất ở sequence_01 (81/1662); đây là hai cách xếp hạng khác nhau.

Lát points:missing có GT=0, TP=0 cả hai bản, recall/delta N/A, không phải 0%. Không có lát không rỗng trong bảng chính có GT<30; ngưỡng 30 chỉ là cờ mô tả, không chứng minh độ tin cậy thống kê.

Sáu phân hoạch kiểm trên từng dòng nhãn từng sequence: tổng mask đúng 1. Mỗi dimension cộng về GT=6816, TP v1=5683, TP v2=5438; không cộng các dimension với nhau. Khoảng cách dùng miền nửa kín; thiếu points tách khỏi 0; hộp gần nhiều gap chỉ đếm một lần. Frame 0…59 chia đầu 0…19, giữa 20…39, cuối 40…59. Gap nhận từ ego.T[g]=null, g>0; vùng gần là g−2…g+1.

Gộp histogram: frame có ≥2 track lỗi **217/300=72,3333% → 266/300=88,6667%**; track-frame lỗi **1469 → 2024**. Đây là mọi loại sự kiện, gồm phía L và P; một đối tượng có thể được đếm ở hai phía. Không đồng nhất với FN/episode/IDSW. Histogram toàn sequence chưa chứng minh vị trí đỉnh lỗi quanh gap; cần xem heatmap cục bộ và so cửa sổ cùng thành phần class. Không đánh đồng tương quan với nhân quả, không coi hộp cùng track là độc lập.

## Nguồn và xác nhận trọng số

Hướng dẫn chính thức [mục 2](../docs/lab-day28.html) xác nhận cls=1…5 theo cuboid Ngày 24; mục T6, dòng 251, nêu **ví dụ** trọng số 2 cho class 4–5, 1 cho phần còn lại. Repo chưa cung cấp ánh xạ tên/ý nghĩa class Ngày 24. Bộ **1,1,1,2,2** khớp ví dụ này; tài liệu không xác nhận đây là mức độ nguy hiểm của từng class.

**Lý do đã được Nguyễn Thanh Quang xác nhận ngày 15/12/2026:** dùng bộ trọng số theo ví dụ T6 như một phép đánh giá bổ sung, kiểm tra độ nhạy của chất lượng mô hình khi tăng tầm quan trọng của class 4–5. Cùng bộ trọng số dương và cùng matching áp cho hai phiên bản, so với recall thường và đối chứng mọi trọng số bằng 1. Không lựa chọn vì nó tạo ra suy giảm lớn hơn; không diễn giải thành chính sách rủi ro đã được nhóm/coach phê duyệt. Việc chưa có ánh xạ tên class là giới hạn diễn giải, không phải điều kiện còn thiếu cho lý do kiểm tra độ nhạy đã xác nhận. Đây là xác nhận trong phiên hiện tại, không phải bằng chứng rằng bộ trọng số đã được đăng ký trước khi xem kết quả.

Đối chứng trọng số đều bằng 1, cùng matching: v1=5683/6816=83,3773%, v2=5438/6816=79,7829%, trùng recall thường chính xác trong chương trình. Với bộ tham khảo: mẫu số 8658=6816+1320+522; tử số 7231=5683+1107+441 (v1), 6762=5438+1093+231 (v2); mất có trọng số 469=245+14+210. IDSW 49→94 báo riêng, không nằm trong công thức weighted.

Đoạn bàn giao P4: “Tại BEV IoU ≥0,3, greedy, class-agnostic, recall thường là 83,3773% (5683/6816) → 79,7829% (5438/6816), Δ=−3,594484 đpt. Cùng bộ trọng số {1:1,2:1,3:1,4:2,5:2} theo ví dụ T6, weighted là 83,5181% (7231/8658) → 78,1012% (6762/8658), Δ=−5,416955 đpt, âm hơn delta thường 1,822472 đpt. Lý do kiểm tra độ nhạy khi tăng tầm quan trọng class 4–5 đã được sinh viên xác nhận; không gán ý nghĩa nguy hiểm hoặc chọn bộ trọng số theo mức suy giảm. Class 4–5 chứa 224/245 TP mất; riêng class 5 là 210/245=85,71%. IDSW=49→94 (+91,84%), Frag=207→225 (+8,70%), báo riêng. QA checkpoint: 62/62 passed, 0 failed, 0 skipped. Mẫu ưu tiên 40 ca không cho phép quy tỷ lệ nguyên nhân ra toàn bộ recall giảm.”

Sinh viên xác nhận **đã bàn giao T2–T3 nội bộ** trong phiên ngày 15/12/2026. P4 dùng số tổng hợp trên khi hoàn thiện báo cáo; chưa có bằng chứng trong workspace về việc P4 đã tích hợp bản bổ sung lý do trọng số.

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
