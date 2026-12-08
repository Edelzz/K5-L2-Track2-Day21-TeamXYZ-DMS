# Day 21 DMS — nhóm g03

Hai lượt `before` và `after` đều có đủ 3 clip và 12 ảnh. Hai ZIP `overlap` chứa bản gán độc lập của video c1 và ba ảnh tổng hợp của c1. Xem [báo cáo](report.md) để biết kết quả và các mục đang chờ review.

Nhãn được xuất từ CVAT Community (máy thành viên D dùng `CVAT 2.83.1`; các thành viên xuất định dạng `CVAT for video 1.1` và `CVAT for images 1.1`). Công cụ kiểm là `dms_lab 1.1.0`, guideline `dms-lab-v1.1`.

## Chạy lại từ gốc repo

```powershell
python -m pip install -r requirements.txt
python -m dms_lab normalize --manifest submission/manifest --input submission/exports/before --out work/replay/before
python -m dms_lab normalize --manifest submission/manifest --input submission/exports/after --out work/replay/after
python -m dms_lab normalize --manifest submission/manifest --input submission/exports/overlap --out work/replay/overlap
python -m dms_lab check --input work/replay/before --out reports/replay/before
python -m dms_lab check --input work/replay/after --out reports/replay/after
python -m dms_lab compare --ref work/replay/after --pred work/replay/overlap --intersect --out qc/replay/agreement.json
python -m dms_lab qc --input submission/qc/qc_input_after.yaml --before submission/qc/qc_input_before.yaml --out qc/replay/qc_summary.json
```

Các ô `result` đang trống trong phiếu QC ghi những mục cần đối chiếu trực quan.

## Đóng góp

| Thành viên | Đóng góp |
|---|---|
| A | Gán c1, rà và sửa biên event, sửa group landmark của ảnh LaPa, cung cấp lại ZIP landmark before có nhãn. |
| B | Gán c2, sửa group cho bốn ảnh, gom và kiểm ZIP, tổng hợp review log, chạy kiểm before/after và đo đồng thuận A–D. |
| C | Gán c3, gửi bộ before và after, review các flag về event, group và điểm bị che. |
| D | Gán độc lập bản c1-r2, bàn giao hai ZIP overlap sạch PII, hoàn thiện README và bổ sung phân tích hạn chế trong báo cáo. |
