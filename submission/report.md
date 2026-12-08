# Báo cáo QC Day 21 DMS — g03

Nhóm gán state và event cho ba clip 480 frame ở 30 fps. Mỗi clip có ba ảnh tổng hợp và một ảnh LaPa để gán 50 điểm. Hai thành viên gán độc lập c1 và ba ảnh tổng hợp của c1 để đo đồng thuận.

## Kết quả trước và sau sửa

| Phạm vi kiểm tự động | Frame state | Ảnh / điểm | Error | Review |
|---|---:|---:|---:|---:|
| Before | 1.440 | 12 / 600 | 13 | 3 |
| After | 1.440 | 12 / 600 | 0 | 4 |

Cả hai lượt có 0 blocker. Lượt after còn hai mục review ở biên c1 và hai mục c3 đã được C đối chiếu. [Báo cáo before](qc/before/report.html) · [Báo cáo after](qc/after/report.html)

Trong mẫu before, có 42/1.440 frame mang thuộc tính event mâu thuẫn với state theo các đoạn đã xác nhận, 250/600 điểm thuộc skeleton thiếu group và 5/8 khoảng event xuất ra có lỗi đã được ghi trong log. Mẫu after chưa có lỗi được xác nhận trong ba tầng này. Phép tính đếm theo từng đơn vị của mỗi tầng, với các khoảng event `pending` vẫn nằm trong mẫu rà soát. Cần hoàn tất phân xử để kết luận chất lượng toàn lô.

## Ca khó và xử lý

- **Biên event c1.** Bản đầu có đoạn nhắm mắt đủ ngưỡng nhưng keyframe `true` đặt muộn. Bản sau có event nhắm mắt frame 18–33. Đối chiếu từng frame trong export cho thấy hai đoạn 0–9 (ngáp) và 466–479 (nhắm mắt) có state nhất quán, cờ `partial_event` và trạng thái `pending`. C đã xem trên video: f0–9 không có ngáp, miệng khép (confirmed, A cần sửa); f466–479 nhắm mắt thật tới cuối clip, giữ `partial_event` (false_positive).
- **Group landmark c2.** Bản đầu có đủ điểm nhưng bốn ảnh thiếu group chung. Bản sau gộp box và bảy skeleton trên từng ảnh, kể cả những cụm mà mọi điểm đều `outside` ở ảnh LaPa. Kiểm lại c2 không còn flag. Event điện thoại 99–128 đủ 30 frame. ZIP state `after` của c2 dùng lại bản `before` vì lượt kiểm riêng không có lỗi video cần sửa.
- **Điểm bị che và sự kiện ngắn ở c3.** C xác nhận tay che mắt trái ở frame nguồn 178, giữ các điểm ước lượng ở trạng thái `occluded`. C cũng xác nhận đoạn nhắm mắt 472–479 chạm cuối clip và giữ `partial_event`. Hai quyết định đã được đối chiếu với cùng mã flag ở cả hai lượt và ghi trong [review log](qc/review_log.csv).

## Đồng thuận và quyết định

Trên video c1, 69/480 frame (**14,38%**) khác ít nhất một thuộc tính giữa A và D (cụ thể: `eye` đạt đồng thuận 95,57% / kappa 0,813 trên 474 frame cùng 6 frame `unknown` trùng khớp; `mouth` đạt 97,50% / kappa 0,893). Trên ba ảnh chung, cả 150 điểm nằm trong dung sai và NME là 0,00419. Hai bản khớp đúng biên event nhắm mắt 18–33. Event duy nhất đủ điều kiện ghép có F1 = 1,0. Phép tính F1 loại các đoạn `pending`. Đây là phép đo đồng thuận giữa hai bản gán. [Kết quả compare](qc/agreement.json)

Quyết định hiện tại là **Hold** cho cả hai lượt. C đã phân xử xong bất đồng A–D và hai ca biên c1 (xem mục "Phân xử overlap c1"): f0–9 không có ngáp (confirmed, A cần sửa), f466–479 nhắm mắt thật tới cuối clip (false_positive). [Quyết định QC](qc/qc_summary.json)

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

review_log: dòng 17 (c1 yawn f0-9) = confirmed; dòng 18 (c1 eyes_closed f466-479, chạm cuối clip) = false_positive.

Việc còn lại: A sửa 3 đoạn (f0-9, f71-85 kèm f70 và f86-87, f188-193) trên CVAT rồi export lại after; B chạy lại normalize, check, compare.

Quyết định giữ Hold cho tới khi chạy lại xong.

## Ghi chú về việc dùng AI

Nhãn c3 (job state video và job landmark gồm 3 ảnh tổng hợp + ảnh LaPa) được gán với sự hỗ trợ của AI (Claude) theo sự đồng ý của mentor.

Thành viên C đã review và chịu trách nhiệm kết quả.

## Hạn chế

- **Dữ liệu tổng hợp và thời lượng mẫu ngắn:** Ba clip (`16 s`, `480` frame ở 30 fps) và chín ảnh tổng hợp dùng nhân vật hoạt hình (`synthetic_rgb` / `simulated_gray`), chưa phản ánh nhiễu cảm biến, chói sáng hay ảnh hồng ngoại (`NIR`) trong cabin thật; ba ảnh LaPa là ảnh đời thường ngoài xe. Thời lượng 16 s cũng chưa đủ để đánh giá chỉ số mệt mỏi dài hạn (như PERCLOS 60 s).
- **Kiểm tra tự động không thay thế nhãn chuẩn (`accuracy: not_evaluated`):** `dms_lab check` chỉ kiểm tra schema, topology và nhất quán state–event nội bộ. Việc lượt `after` đạt `0 error` không đồng nghĩa độ chính xác tuyệt đối so với gold của giảng viên (nhóm không có gold trong gói đề).
- **Phạm vi đo đồng thuận và trạng thái `Hold` hiện tại:** Overlap chỉ thực hiện bởi hai thành viên (A và D) trên `g03-c1` và ba ảnh tổng hợp, chưa đo chéo `c2`, `c3` hay ảnh LaPa. Trong `agreement.json`, `cohen_kappa` của `head` và `phone_event` là `null` do chỉ có một lớp (`front` / `false`), còn `gaze` loại `31` frame `unknown` phía A nên chỉ so trên `449/480` frame. Sau phân xử của C vẫn còn ba đoạn trên `c1` (`f0–9`, `f71–85`, `f188–193`) cần A sửa và các ô đối chiếu trực quan còn trống trong `qc_form.csv`, nên quyết định QC vẫn giữ ở mức **Hold**.
- **Nhạy cảm ở ranh giới ngưỡng và quy ước trái–phải:** Phần lớn trong `69/480` frame lệch A–D phát sinh ở ranh giới `open`/`half`/`closed` (`f17, 34, 71–85, 237, 241, 345, 365`) và nhầm trái/phải theo ảnh khi nhắm một mắt (`f188–193`), cho thấy cần thêm ví dụ neo trực quan trước khi gán hàng loạt.
