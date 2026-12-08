# Báo cáo QC Day 21 DMS — g03

Nhóm gán state và event cho ba clip 480 frame ở 30 fps. Mỗi clip có ba ảnh tổng hợp và một ảnh LaPa để gán 50 điểm. Hai thành viên gán độc lập c1 và ba ảnh tổng hợp của c1 để đo đồng thuận.

## Kết quả trước và sau sửa

| Phạm vi kiểm tự động | Frame state | Ảnh / điểm | Error | Review |
|---|---:|---:|---:|---:|
| Before | 1.440 | 12 / 600 | 13 | 3 |
| After | 1.440 | 12 / 600 | 0 | 3 |

Cả hai lượt có 0 blocker. Lượt after còn một mục review ở biên c1 và hai mục c3 đã được C đối chiếu. [Báo cáo before](qc/before/report.html) · [Báo cáo after](qc/after/report.html)

Trong mẫu before, có 42/1.440 frame mang thuộc tính event mâu thuẫn với state theo các đoạn đã xác nhận, 250/600 điểm thuộc skeleton thiếu group và 5/8 khoảng event xuất ra có lỗi đã được ghi trong log. Mẫu after chưa có lỗi được xác nhận trong ba tầng này. Phép tính đếm theo từng đơn vị của mỗi tầng, với các khoảng event `pending` vẫn nằm trong mẫu rà soát. Phiếu QC còn các mục đối chiếu trực quan.

## Ca khó và xử lý

- **Biên event c1.** Bản đầu đặt muộn keyframe nhắm mắt. Bản sau xác nhận event frame 18–33. C xác nhận miệng khép ở frame 0–9 và mắt nhắm tới hết clip ở 466–479. ZIP after đã bỏ event ngáp đầu clip và giữ pending cho đoạn nhắm mắt chạm cuối.
- **Group landmark c2.** Bản đầu có đủ điểm nhưng bốn ảnh thiếu group chung. Bản sau gộp box và bảy skeleton trên từng ảnh, kể cả những cụm mà mọi điểm đều `outside` ở ảnh LaPa. Kiểm lại c2 không còn flag. Event điện thoại 99–128 đủ 30 frame. ZIP state `after` của c2 dùng lại bản `before` vì lượt kiểm riêng không có lỗi video cần sửa.
- **Điểm bị che và sự kiện ngắn ở c3.** C xác nhận tay che mắt trái ở frame nguồn 178, giữ các điểm ước lượng ở trạng thái `occluded`. C cũng xác nhận đoạn nhắm mắt 472–479 chạm cuối clip và giữ `partial_event`. Hai quyết định đã được đối chiếu với cùng mã flag ở cả hai lượt và ghi trong [review log](qc/review_log.csv).

## Đồng thuận và quyết định

Sau chỉnh theo phân xử, 62/480 frame c1 (**12,92%**) khác ít nhất một thuộc tính giữa A và D. Eye đạt đồng thuận **98,10%** trên 474 frame (kappa 0,929), mouth đạt **99,58%** (kappa 0,981). Trên ba ảnh chung, 150/150 điểm trong dung sai và NME là 0,00419. Event nhắm mắt 18–33 khớp biên, F1 = 1,0 trên event đủ điều kiện ghép. Phép tính F1 loại các đoạn pending. [Kết quả compare](qc/agreement.json)

Quyết định after là **Hold** do phiếu QC còn mục đối chiếu trực quan. Bản State đã sửa được xác minh sau khi nhập lại CVAT. [Quyết định QC](qc/qc_summary.json)

## Phân xử overlap c1 (reviewer C)

Trước phân xử: event F1 = 1.0; landmark NME = 0.0042 (150/150 điểm đạt); state lệch 69/480 frame (14.38%).

C đã xem trực tiếp từng frame của video g03-c1 tại các đoạn lệch. Kết luận:

| Frame | Trường | A | D | Video | Đúng |
|---|---|---|---|---|---|
| 0-9 | mouth, yawn_event | yawn, true | closed, false | miệng khép, không ngáp | D |
| 17, 34, 237, 241, 345 | eye | half | open | mắt hé | A |
| 365 | eye | open | half | mắt mở | A |
| 71-85 | eye | open | closed | nhắm 15 frame (<16 nên event=false), f70 và f86-87 là half | D |
| 188-193 | eye_left, eye_right | open, closed | closed, open | mắt bên trái ảnh nhắm (trái/phải theo ảnh) -> eye=unknown + review_reason=asymmetric | D |
| 283-284 | mouth | closed | talk | miệng khép, f285 mới bắt đầu nói | A |

Review log ghi cờ ngáp f0–9 là fixed và cờ nhắm mắt chạm cuối clip f466–479 là false_positive.

Đã áp dụng kết luận của C cho frame 0–9, 70–87 và 188–193. Đã xuất lại từ CVAT, kiểm khớp thuộc tính của 480 frame rồi chạy normalize, check và compare cho cả nhóm.

## Ghi chú về việc dùng AI

Nhãn c3 (job state video và job landmark gồm 3 ảnh tổng hợp + ảnh LaPa) được gán với sự hỗ trợ của AI (Claude) theo sự đồng ý của mentor.

Thành viên C đã review và chịu trách nhiệm kết quả.

## Hạn chế

- **Dữ liệu tổng hợp và thời lượng mẫu ngắn:** Ba clip (`16 s`, `480` frame ở 30 fps) và chín ảnh tổng hợp dùng nhân vật hoạt hình (`synthetic_rgb` / `simulated_gray`), chưa phản ánh nhiễu cảm biến, chói sáng hay ảnh hồng ngoại (`NIR`) trong cabin thật; ba ảnh LaPa là ảnh đời thường ngoài xe. Thời lượng 16 s cũng chưa đủ để đánh giá chỉ số mệt mỏi dài hạn (như PERCLOS 60 s).
- **Kiểm tra tự động không thay thế nhãn chuẩn (`accuracy: not_evaluated`):** `dms_lab check` chỉ kiểm tra schema, topology và nhất quán state–event nội bộ. Việc lượt `after` đạt `0 error` không đồng nghĩa độ chính xác tuyệt đối so với gold của giảng viên (nhóm không có gold trong gói đề).
- **Phạm vi đo đồng thuận và trạng thái `Hold` hiện tại:** Overlap chỉ thực hiện bởi hai thành viên (A và D) trên `g03-c1` và ba ảnh tổng hợp, chưa đo chéo `c2`, `c3` hay ảnh LaPa. Trong `agreement.json`, `cohen_kappa` của `head` và `phone_event` là `null` do chỉ có một lớp (`front` / `false`), còn `gaze` loại 46 frame unknown phía A nên chỉ so trên 434/480 frame. Phiếu QC còn các ô đối chiếu trực quan cần xác minh, nên quyết định QC vẫn giữ ở mức **Hold**.
- **Nhạy cảm ở ranh giới ngưỡng và quy ước trái–phải:** Phần lớn trong `69/480` frame lệch A–D phát sinh ở ranh giới `open`/`half`/`closed` (`f17, 34, 71–85, 237, 241, 345, 365`) và nhầm trái/phải theo ảnh khi nhắm một mắt (`f188–193`), cho thấy cần thêm ví dụ neo trực quan trước khi gán hàng loạt.
