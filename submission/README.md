# Day 21 · DMS — Bài nộp nhóm ThemThitCho

Repo: fork của `K5-Track2-Day21-DMS` (`K5-L2-Track2-DAY21-NhomThemThitCho-DMS`). Tag nộp: `day21-submission`.

## Phiên bản

CVAT 2.81.0, dms_lab 1.1.0, guideline dms-lab-v1.1

Toolkit mới được test trên CVAT 2.75, nên preflight báo WARN phiên bản (0 FAIL).

## Lệnh chạy lại

Chạy từ gốc repo, theo đúng thứ tự (cần gói `day21-gXX-package.zip` và `.env` riêng của nhóm, không nằm trong repo):

```powershell
python -m dms_lab prepare --manifest data/manifests/clips.csv --out data/prepared --seed 21
python -m dms_lab preflight --config config/lab.yaml --cvat on

# Tạo task (mỗi người một clip; dry-run trước, thêm --apply khi đã đọc danh sách)
python -m dms_lab create-tasks --clips c1 --apply            # A
python -m dms_lab create-tasks --clips c2 --apply            # B
python -m dms_lab create-tasks --clips c3 --apply            # C
python -m dms_lab create-tasks --clips c1 --replica 2 --apply  # D (độc lập, đuôi -r2)

# Lượt trước khi sửa
python -m dms_lab export --out exports/before
python -m dms_lab normalize --input exports/before --out work/before
python -m dms_lab check --input work/before --out reports/before

# Lượt sau khi sửa
python -m dms_lab export --out exports/after
python -m dms_lab normalize --input exports/after --out work/after
python -m dms_lab check --input work/after --out reports/after

# Overlap và QC
python -m dms_lab export --replica 2 --out exports/overlap
python -m dms_lab normalize --input exports/overlap --out work/overlap
python -m dms_lab compare --ref work/after --pred work/overlap --intersect --out qc/agreement.json
python -m dms_lab qc --form-template qc/qc_form.csv
python -m dms_lab qc --input qc/qc_input_after.yaml --before qc/qc_input_before.yaml --out qc/qc_summary.json
```

## Bảng đóng góp

| Thành viên | Vai trò | Đóng góp |
|---|---|---|
| 2A202603297 — Nguyễn Công Bảo Long | Nhóm trưởng, Annotator c1, Reviewer/Adjudicator | Gán clip c1 + ảnh thật LaPa, review flag (`qc/review_log.csv`), phân xử bất đồng c1, điền `qc/qc_form.csv`, nộp bài LMS. |
| 2A202603260 — Bùi Quốc Bình | Annotator c2, Data Engineer / QC | Gán clip c2, làm sạch ZIP, gom ZIP chạy `normalize`/`check`/`compare`/`qc`, đóng gói `submission/` và gắn tag `day21-submission`. |
| 2A202603236 — Nguyễn Thị Ngọc | Annotator c3, Report | Gán clip c3, sửa lỗi sau review, viết `submission/report.md` và `submission/README.md`. |
| 2A202603259 — Phạm Võ Quang Hưng  | Annotator độc lập c1 (-r2), Hỗ trợ QC | Gán độc lập clip c1 + 3 ảnh tổng hợp (`-r2`), đối chiếu phân xử bất đồng c1 với A, tổng hợp ca khó cho báo cáo. |

Ảnh, video, `.env`, token CVAT và gói đề không được đưa lên repo.
