# Báo cáo gửi đội mô hình - Nhóm 44

**DỰ THẢO CHỜ NGHIỆM THU T4–T6 · 15/12/2026.** Khuyến nghị **HOLD v2**: recall và tính liên tục đều suy giảm. Số liệu xác nhận mức suy giảm, chưa đủ bằng chứng phân bổ nguyên nhân MDL/LBL/SNS/PRC.

| Chỉ số | v1 | v2 | Chênh lệch v2 − v1 |
| --- | --- | --- | --- |
| Recall | 83,3773% (5683/6816) | 79,7829% (5438/6816) | −3,594484 đpt |
| Precision | 96,8308% (5683/5869) | 95,8576% (5438/5673) | −0,973235 đpt |
| IDSW / Fragmentation | 49 / 207 | 94 / 225 | +45 / +18 |
| Weighted Recall | 83,5181% (7231/8658) | 78,1012% (6762/8658) | −5,416955 đpt |

**Phương pháp và trọng số.** BEV IoU ≥0,3, greedy, không xét class, không lọc confidence. Cộng tử/mẫu trước khi chia. Trọng số class 1–5 là **1,1,1,2,2**, cùng matching cho v1/v2, theo ví dụ T6 để kiểm độ nhạy khi tăng tầm quan trọng class 4–5. P1 đã xác nhận lý do; chưa có ánh xạ tên class hoặc chính sách rủi ro coach duyệt. Đối chứng mọi trọng số bằng 1 khớp recall thường. Weighted giảm thêm 1,822472 đpt vì class 4–5 đóng góp 224/245 TP mất ròng. IDSW báo riêng.

| Phát hiện / giả thuyết cần kiểm | Bằng chứng tổng hợp | Khuyến nghị / phụ trách |
| --- | --- | --- |
| 1. Suy giảm tập trung class 5; có thể do mô hình, nhãn hoặc điều kiện quan sát | 441/522 còn 231/522; −40,2299 đpt; mất 210/245=85,71% TP ròng | P0: P1/P2 đối chiếu cùng hộp/frame giữa hai bản và bốn giả thuyết bằng LiDAR |
| 2. Suy giảm mới không chỉ ở đối tượng ít điểm | ≥30 điểm: 3973/4164 còn 3791/4164, mất 182 TP. Lát 0–7 điểm chỉ mất thêm 2/888 GT | P1: đội mô hình và P1 kiểm hình học/association, tách khó sẵn có khỏi suy giảm mới |
| 3. Liên tục track xấu hơn; gap chưa chứng minh PRC | IDSW +91,84%; Frag +8,70%. Gần gap: 968/1077 còn 923/1077; còn lại: 4715/5739 còn 4515/5739 | P0: P1/P2 kiểm timestamp/ego/association và track lân cận trước–trong–sau |

**Lát bổ sung.** 10–30 m: 2121/2441 còn 1950/2441 (−7,0053 đpt). Đầu/giữa/cuối mất 117/86/42 TP; cuối khó nhất tuyệt đối (1406/1884=74,6285%). Các phân hoạch chồng nhau, không cộng đóng góp giữa chúng.

**Nguyên nhân trong mẫu và sửa nhãn.** Có 32/40 bản ghi không trùng, thiếu P3 #17–24; P1 mới 0/8 nghiệm thu, 0/5 phản biện xác nhận. Chưa có bằng chứng nghiệm thu chung nên MDL/LBL/SNS/PRC đều **chưa tính phân bố**; không dùng 32 dự thảo làm mẫu số đã xác nhận. Có một thao tác sửa từ nguồn P4, chờ P3 kiểm LiDAR/phạm vi và phê duyệt; chưa có `ket-qua/fixes.csv`, chưa có điểm cải thiện do coach trả.

**Giới hạn và quyết định.** Mẫu 40 ưu tiên loại lỗi không đại diện tỷ lệ nguyên nhân toàn bộ dữ liệu; các hộp cùng track phụ thuộc nhau. Chưa đủ chứng cứ quy phần recall giảm cho từng nguyên nhân. HOLD đến khi đủ 40 ca, phản biện, xác nhận nhãn và các điều kiện trong [decision.md](../../ket-qua/decision.md). Coach/lead chốt ngưỡng và quyết định. Nguồn: [metrics_repro.md](../../ket-qua/metrics_repro.md), [slices.md](../../ket-qua/slices.md). Giữ checkpoint **62 passed, 0 failed, 0 skipped**, không chạy lại pipeline.
