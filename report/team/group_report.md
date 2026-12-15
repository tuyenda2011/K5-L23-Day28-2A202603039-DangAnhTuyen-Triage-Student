# Báo cáo gửi đội mô hình - Nhóm 44

**Đề xuất HOLD v2.** Recall giảm 3,5945 điểm phần trăm, IDSW gần gấp đôi. Bản gán đã đủ 40 ca, nhưng còn bất đồng về nguyên nhân và chưa có sửa nhãn nào đủ căn cứ để chốt trong lượt rà soát này.

## Số liệu tái lập

| Chỉ số | v1 | v2 | Chênh lệch v2 - v1 |
| --- | --- | --- | --- |
| Recall | 83,3773% (5683/6816) | 79,7829% (5438/6816) | -3,594484 đpt |
| Precision | 96,8308% (5683/5869) | 95,8576% (5438/5673) | -0,973235 đpt |
| IDSW / Fragmentation | 49 / 207 | 94 / 225 | +45 / +18 |
| Recall có trọng số | 83,5181% (7231/8658) | 78,1012% (6762/8658) | -5,416955 đpt |

Khớp tham lam với BEV IoU ≥0,3, không xét class, không lọc confidence; cộng tử số và mẫu số của 5 sequence trước khi chia. Trọng số class 1-5 là **1,1,1,2,2**, dùng cùng bộ cho hai bản theo ví dụ T6 để kiểm độ nhạy. P1 đã xác nhận lý do chọn; đây chưa phải trọng số rủi ro vận hành. Recall có trọng số giảm nhiều hơn recall thường 1,822472 đpt. IDSW tính riêng.

## Nguyên nhân trong mẫu 40 ca

| Mã được gán | Số ca / tổng ca đã gán | Tỷ lệ trong mẫu |
| --- | --- | --- |
| MDL | 14/40 | 35,0% |
| LBL | 9/40 | 22,5% |
| SNS | 11/40 | 27,5% |
| PRC | 6/40 | 15,0% |

`triage.json` khớp mẫu nhóm 44, không trùng và có số trong 40/40 bằng chứng. Bảng trên mô tả **các mã hiện đang gán**, gồm cả mã tạm; không phải phân bố nguyên nhân đã được coach xác nhận. Mẫu ưu tiên loại lỗi nên chưa đủ chứng cứ quy phần recall giảm cho từng nguyên nhân. Báo cáo P1 ghi đã AUTO_REVIEWED 8 ca và 5 phản biện, nhưng phần P1 trong JSON gộp vẫn ghi trạng thái dự thảo; cần đối chiếu bản FINAL trước khi chốt nộp.

## Phát hiện và việc nên làm

| Phát hiện | Bằng chứng | Khuyến nghị | Ưu tiên |
| --- | --- | --- | --- |
| Suy giảm tập trung ở class 5 | 441/522 còn 231/522; giảm 40,2299 đpt, chiếm 210/245 = 85,71% TP mất ròng | P1/P2 kiểm cùng hộp/frame, nhãn và association trước khi quy cho mô hình | Cao |
| Suy giảm mới không chỉ ở vật ít điểm | Lát ≥30 điểm mất 182 TP: 3973/4164 còn 3791/4164; lát 0-7 điểm chỉ mất thêm 2/888 GT | Đội mô hình kiểm định vị, class và tracker trên các ca đã đối chiếu | Cao |
| Track kém liên tục hơn, chưa chứng minh do gap | IDSW 49 lên 94, Frag 207 lên 225; gần gap 968/1077 còn 923/1077 | Kiểm timestamp, ego và track lân cận; so với vùng ngoài gap | Cao |

## Sửa nhãn và quyết định

P3 đã đưa lên 8 đề xuất. Rà lại thấy có lệnh không đổi nhãn gốc, có giá trị chỉ làm tròn nhãn, có sửa hướng chưa rõ phạm vi và có lệnh xóa hộp vẫn có nhiều điểm. Vì vậy **`fixes.csv` hiện chỉ có header, 0/30 thao tác**; 8 đề xuất được lưu và giải thích trong [bảng rà soát trong báo cáo P3](2A202603213_LeTrungTa.md). Chưa có điểm cải thiện nhãn do coach trả, không tự tính mức tăng recall sau sửa.

Giữ **HOLD** vì các chỉ số đều xấu hơn v1. Việc đã đủ tệp không đồng nghĩa mô hình đủ điều kiện phát hành. P4/lead cần xem lại các ca còn bất đồng và căn cứ sửa nhãn, rồi chốt điều kiện trong [decision.md](../../ket-qua/decision.md). Các lát có thể chồng nhau; không cộng đóng góp giữa các lát. Số liệu chi tiết ở [metrics_repro.md](../../ket-qua/metrics_repro.md) và [slices.md](../../ket-qua/slices.md).
