# Quyết định đề xuất - Nhóm 44

**DỰ THẢO CHỜ P4/LEAD NGHIỆM THU · 15/12/2026. Khuyến nghị HOLD v2.** Đây là quyết định đánh giá mô hình, độc lập với trạng thái hồ sơ nộp hiện là NOT READY.

| Lựa chọn | Căn cứ | Điều kiện / người phụ trách |
| --- | --- | --- |
| RELEASE | Chưa có bằng chứng đủ mạnh: recall 5683/6816 còn 5438/6816 (−3,594484 đpt); weighted 7231/8658 còn 6762/8658 (−5,416955 đpt); precision 5683/5869 còn 5438/5673 | Chỉ xem xét sau các điều kiện dưới và coach/lead duyệt |
| HOLD (đề xuất hiện tại) | IDSW 49 lên 94; Fragmentation 207 lên 225; class 5 mất 210/245 TP ròng. Chưa phân biệt nguyên nhân; 32/40 bản ghi, P1 0/8 nghiệm thu, phản biện 0/5 | P1/P2 hoàn tất bằng chứng và phản biện; P3 kiểm nhãn; P4/lead chốt lại quyết định |
| REWORK | Hợp lý khi phép đo phân biệt xác nhận lỗi cụ thể. Suy giảm metric hiện chưa định danh bộ phận cần sửa | Nếu MDL: đội mô hình sửa detector/tracker; LBL: P3 sửa theo LiDAR; SNS: đội cảm biến; PRC: đội xử lý. Mỗi việc phải có ca xác nhận, người nhận và kiểm hồi quy |

Điều kiện xem xét gỡ HOLD:

1. P2 có 40/40 episode đúng mẫu 44, không trùng/thiếu, schema hợp lệ, evidence có số và nghiệm thu thật. P1 xác nhận 8 ca và 5 phản biện; ca chưa đủ chứng cứ phải có mã tạm, giả thuyết cạnh tranh và phép đo phân biệt. Không đổi tạm thành kết luận chắc chắn bằng chương trình.
2. P3 kiểm thao tác sửa trên điểm LiDAR, tối đa 30 thao tác; lead kiểm tag `fixes-d28` trước mốc nộp một lần. Coach xác nhận mức cải thiện, không tự suy điểm hoặc tạo nhãn khớp v2.
3. Đối chiếu cùng hộp/frame v1/v2 cho class 5, association trước–trong–sau và timestamp/ego ở cửa sổ gần gap so với cửa sổ đối chứng. Chưa có các phép đo xác nhận này thì duy trì HOLD.
4. Ngưỡng **đề xuất để coach duyệt**, không phải chuẩn đã được phê duyệt: trên cùng giao thức và bộ nhãn được coach xác nhận, recall ≥5683/6816, precision ≥5683/5869, weighted ≥7231/8658, IDSW ≤49, Fragmentation ≤207; class 5 ≥441/522 khi mẫu số giữ nguyên. Nếu nhãn đổi, tái đo cả v1/v2 cùng bộ mới và báo tử/mẫu, không so trực tiếp mẫu số khác.
5. Các lát class/distance/points/time không có suy giảm chưa giải thích; coach chốt dung sai và phạm vi ứng dụng. Bộ 1,1,1,2,2 chỉ là kiểm độ nhạy theo ví dụ T6, chưa phải trọng số rủi ro vận hành.

Không suy tỷ lệ nguyên nhân từ mẫu ưu tiên 40 episode ra toàn bộ suy giảm. Chưa có nguyên nhân mẫu đã nghiệm thu hoặc mức cải thiện nhãn coach xác nhận; đó là giới hạn quyết định hiện hành. Nguồn tổng hợp: [metrics_repro.md](metrics_repro.md), [slices.md](slices.md), [báo cáo nhóm](../report/team/group_report.md).
