# Checklist điều phối · Nhóm 44

Người phụ trách: **Đặng Anh Tuyền — 2A202603039, P5**. Chưa có giờ bắt đầu buổi nên dùng mốc phút theo đề bài.

## Phần P5 đã làm

| Việc | Tệp | Trạng thái |
| --- | --- | --- |
| Kiểm thành viên và phân công | `TEAM.md` | Đủ 5 người, mã nhóm 44, đúng thông tin P5; tệp đã có trong Git. |
| Gán #33–40 | [triage_P5_DangAnhTuyen.json](triage_P5_DangAnhTuyen.json) | Đủ 8 ca, đúng thứ tự mẫu, evidence có số. Đã kiểm BEV; kết quả 2 MDL, 5 SNS, 1 LBL. |
| Nhận xét #25–29 | [review_P5_DangAnhTuyen.md](review_P5_DangAnhTuyen.md) | Đã kiểm đủ 5 ca; có thể gửi P4/P2, chờ bản P4 để đối chiếu ý kiến. |
| Báo cáo cá nhân | [2A202603039_DangAnhTuyen.md](../report/team/2A202603039_DangAnhTuyen.md) | Đủ thông tin, đóng góp, số liệu và điều học được. |
| Exit ticket | [exit_ticket_P5_DangAnhTuyen.md](exit_ticket_P5_DangAnhTuyen.md) | Đủ 3 câu, chưa gửi; giữ cục bộ để nộp qua kênh coach. |

`check_setup.py` báo Sẵn sàng. Mẫu nhóm khớp 40/40 từ 1009 episode. Đã xem 32 lượt frame BEV cho phần gán, 20 lượt cho phần nhận xét và so IoU trên đủ 46 hộp/frame lỗi P5.

Ca #35 còn gán LBL tạm vì chưa loại được che khuất. Ở ca #39, BEV không thấy điểm ngay cả lúc dự đoán vẫn khớp, nên phải dùng số điểm trong `support.csv`. Các chỗ chưa chắc đều có ghi cách kiểm thêm trong tệp gán. Chưa có thao tác sửa nhãn.

## Theo dõi hồ sơ nhóm

| Mốc | Người giữ | Hồ sơ | Hiện trạng |
| --- | --- | --- | --- |
| 10′ | P5 | `TEAM.md`, kiểm setup | Đã kiểm xong. |
| 30′ | P1 | `ket-qua/metrics_repro.md` | Chưa có tệp. |
| 45′ | P1 | `ket-qua/slices.md` | Chưa có tệp. |
| 90′ | P2 | `ket-qua/sample40.json`, `ket-qua/triage.json` | Có mẫu; chưa có bản gán chung đủ 40 ca. |
| 110′ | P3, trưởng nhóm | `ket-qua/fixes.csv`, tag `fixes-d28` | Chưa có tệp và tag. |
| 135′ | P4, các thành viên | Báo cáo nhóm/cá nhân, `decision.md`, `present.pdf`, tag `nop-d28` | Báo cáo nhóm còn mẫu trống; có báo cáo P5, thiếu các phần còn lại và tag. |
| 175–180′ | Từng thành viên | Exit ticket | P5 đã soạn đủ nội dung, chưa gửi. |
| Theo hạn LMS | Từng thành viên | URL repo nhóm | Chưa xác nhận đã nộp. |

## Bàn giao và đưa lên Git

P2 nhập tệp 8 ca P5 vào giao diện với mã 44, kiểm mục trùng rồi gộp cùng các phần khác thành `ket-qua/triage.json`. P4 nhận bản nhận xét 5 ca để đối chiếu. P5 theo dõi các hồ sơ còn thiếu, không viết thay phần P1–P4.

Các tệp đã chuẩn bị để đưa lên Git:

- `.gitignore`
- `ket-qua/sample40.json`
- `ket-qua/triage_P5_DangAnhTuyen.json`
- `ket-qua/review_P5_DangAnhTuyen.md`
- `ket-qua/checklist_P5_DangAnhTuyen.md`
- `report/team/2A202603039_DangAnhTuyen.md`

Chưa stage, commit hoặc push. `src/p5/verify_p5.py` và `local/p5_bev/` đã được Git bỏ qua; `student_pack/` cũng giữ ngoài Git. Exit ticket gửi riêng qua kênh coach.

Đã kiểm GitHub: repo `https://github.com/tuyenda2011/K5-L23-Day28-2A202603039-DangAnhTuyen-Triage-Student` tồn tại, đang PUBLIC; tài khoản kết nối có quyền ADMIN. Chưa thay đổi quyền hoặc chế độ hiển thị. Cần xác nhận đây là repo nhóm cuối và biết kênh nộp exit ticket.

Trước khi chốt tag, kiểm lại nội dung hồ sơ và danh sách stage bằng `git status --short`, `git diff --cached --name-only`. Chỉ tạo `fixes-d28` sau commit sửa nhãn, tạo `nop-d28` sau commit hồ sơ cuối theo `SUBMISSION.md`; sau đó kiểm tag trên GitHub. Hiện chưa đủ hồ sơ chung để chốt hai tag.
