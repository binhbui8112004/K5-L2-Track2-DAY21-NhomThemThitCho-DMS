# Báo cáo Day 21 · DMS — Nhóm ThemThitCho

## 1. Ca khó

| # | Clip/ảnh | Frame/điểm | Vấn đề | Cách xử lý theo guideline v1.1 |
|---|---|---|---|---|
| 1 | g03-c3 video | 125–139 (half ở 124, 140–141) | Nhắm mắt đúng 15 frame = 0,5 s | `eye=closed`, `eyes_closed_event=false` (chưa đủ ≥ 16 frame) |
| 2 | g03-c3 video | 472–479 | Nhắm mắt chạm biên cuối clip, 8 frame | `eyes_closed_event=true` + `review_reason=partial_event`; `check` ghi `pending` (flag EVENT_DURATION) |
| 3 | g03-c3 video | 55–84 | Ngáp đúng 30 frame | `mouth=yawn`, `yawn_event=true` ở 55, `false` ở 85 |
| 4 | g03-c3 video | 296–329, 360–394 | Khẩu trang 2 lần, hở 330–359 | `mouth=occluded`, `yawn_event=unknown`, không nối event qua đoạn hở |
| 5 | g03-c3 video | 174–192 / 228–254 | Tay che mắt trái (theo ảnh) / kính râm | `eye=occluded` + `review_reason=occlusion`, `eyes_closed_event=unknown`; kính râm: `gaze=unknown` |
| 6 | g03-c3 video | 21–29 | Khung hình mờ | Mắt vẫn thấy mở: giữ `open` + `review_reason=blur` |
| 7 | `g03-c3_f00178.png` | mắt trái p14–21, p30 | Tay che | `occluded` + `visibility_reason=hand` (flag VISIBILITY_MIN là đúng guideline) |
| 8 | `g03-c3_f00233.png` / `f00319.png` | 2 mắt / môi, p12–13 | Kính râm / khẩu trang | Mắt và môi `outside` + `sunglasses`/`mask`; mũi dưới khẩu trang `occluded` + `mask` |
| 9 | ảnh LaPa `g03-c3r` | 50 điểm | Há miệng to, mặt nghiêng | Gợi ý MediaPipe chạy local, rồi kiểm tra bằng mắt. Môi trong bám viền răng và viền môi dưới |

## 2. Số liệu trước / sau (theo từng tầng)

Mẫu số tính riêng từng tầng (state, event, landmark), không cộng chung.

Lượt before được gộp cả 3 clip và 12 ảnh, theo `qc/before/summary.json`. Bảo Long đã review cả 7 flag trong `qc/review_log.csv`:

| Tầng | Mẫu số | Flag trước | Lỗi xác nhận trước | Tỉ lệ lỗi trước | Lỗi xác nhận sau | Tỉ lệ lỗi sau |
|---|---:|---:|---:|---:|---:|---:|
| State (frame) | 1440 | 0 | 0 | 0 % | 0 | 0 % |
| Event | 5 (3 confirmed, 2 pending) | 2 `EVENT_DURATION` | 0 | 0 % | 0 | 0 % |
| Landmark (điểm) | 600 (12 ảnh) | 5 `VISIBILITY_MIN` | 0 | 0 % | 0 | 0 % |

Lượt after (`reports/after`, `reports/before_after_compare.json`):
- `normalize`: 1440 state, 5 event, 600 landmark, 12 face, không có lỗi ánh xạ frame.
- `check`: 7 flag review, 0 blocker, 0 error. Đây đúng là 7 flag đã review ở trên.
- So before với after: 0 khác biệt state, 3 event confirmed khớp nhau (F1 = 1,0), 0 lỗi landmark theo ngưỡng công cụ. Không có nhãn nào phải sửa nên hai lượt giống nhau.

- **Flag:** 0 blocker, 0 error, 7 review. Có 44 frame state chứa ít nhất một trường unknown, đều có `review_reason`.
- **Kết quả review:** cả 7 flag là `false_positive`. Không có flag nào phải sửa trên CVAT:
  - 2 `EVENT_DURATION` (c1 frame 466–479, c3 frame 472–479): mắt nhắm chạm cuối clip, giữ `partial_event` và để `pending`.
  - 4 `VISIBILITY_MIN` ở ảnh LaPa `g03-c2r`: lông mày và mắt bị tóc mái và kính râm che. Giữ `occluded` kèm ước lượng và `visibility_reason`.
  - 1 `VISIBILITY_MIN` ở ảnh `g03-c3_f00178`: tay che mắt trái. Giữ `occluded` + `hand`, ước lượng từ mắt phải đối xứng.

Riêng c3 (Ngọc), theo `check` lượt before và after:

| Mục | Số liệu |
|---|---|
| Frame state | 480 frame, 1 track `face_state` |
| Event | 2 event: yawn 55–84 (`confirmed`, 30 frame) và eyes_closed 472–479 (`pending`, chạm biên) |
| Đoạn unknown | 5 đoạn, đều do che khuất: gaze 228–254, yawn_event 296–329 và 360–394, eyes_closed_event 174–192 và 228–254 |
| Điểm landmark | 200 điểm: 153 visible, 11 occluded, 36 outside |
| Flag | 0 blocker, 0 error, 2 review. Cả before và after đều giống nhau, vì 2 flag là `false_positive` nên không phải sửa |

**Quyết định QC: Release cả trước lẫn sau.** Đầu vào `qc`:

| Tầng | Mẫu số | Lỗi xác nhận | Tỉ lệ |
|---|---:|---:|---:|
| `A_state_frames` | 1440 | 0 | 0 % |
| `A_landmark_points` | 600 | 0 | 0 % |
| `B_events` | 5 | 0 (0 critical chưa xử lý) | 0 % |

Ngoài ra: `permission_ok`, `reference_ok` (overlap c1 không có bất đồng) và `review_complete` (7/7 flag) đều đạt.

Lý do theo công cụ: mọi tầng ≤ 5 %, không có lỗi critical hay lỗi hệ thống chưa xử lý, review đã xong. Quyết định chỉ áp dụng cho mẫu đã kiểm, không phải tuyên bố về sản phẩm.
Review: đã xem 7/7 flag. Kết quả: 0 confirmed, 0 fixed, 7 false_positive, 0 unresolved.

## 3. Phân xử A (c1) và D (c1-r2)

Bản D (Hưng, `c1-r2`) được gán tay và độc lập với A: xem biểu cảm khuôn mặt từng đoạn để đặt thuộc tính, không xem bài của A. Các ca khó D ghi nhận trên c1:

| Frame | Hiện tượng | Quyết định của D |
|---|---|---|
| 18–33 | Nhắm mắt 16 frame | Vừa đủ ngưỡng ≥ 16, `eyes_closed_event=true` |
| 71–85 | Nhắm mắt 15 frame | Thiếu 1 frame, `eyes_closed_event=false` |
| 126–154 | Ngáp 29 frame | Thiếu 1 frame so với ngưỡng 30, `yawn_event=false` |
| 188–193 | Nhắm một mắt | `eye=unknown` + `review_reason=asymmetric` |
| 466–479 | Nhắm mắt chạm cuối clip | `partial_event`, công cụ ghi `pending` |

Clip c1 có nhiều ca sát ngưỡng (16/15 frame, 29/30 frame). Vì vậy bất đồng giữa A và D, nếu có, dễ nằm ở biên các đoạn này: lệch 1 frame là đổi kết luận event.

Kết quả đồng thuận (`compare --intersect`, `qc/agreement.json`): 0 khác biệt state, event F1 = 1,0, 0 lỗi landmark theo ngưỡng trên 3 ảnh tổng hợp chung. Đây là số liệu **đồng thuận** giữa hai annotator, không phải độ chính xác so với đáp án.

Không có điểm bất đồng nào giữa A và D, nên Bảo Long (reviewer) không phải phân xử điểm nào. Bản A được giữ làm reference cho c1. Cả hai cùng xử lý giống nhau ở các ca sát ngưỡng 16/15 frame và 29/30 frame, cũng như ở ca nhắm một mắt (`asymmetric`). Kết quả phân xử ghi trong `qc/qc_form.csv`.

## 4. Hạn chế

- **Mẫu nhỏ:** mỗi clip dài 16 s (480 frame), cả nhóm có 3 clip. Số event chỉ vài cái nên tỉ lệ lỗi event dao động mạnh khi lệch 1 event.
- **Đồng thuận:** chỉ có một cặp overlap (c1 do A gán và c1-r2 do D gán), không có ảnh thật. Chỉ số đồng thuận không đại diện cho c2, c3 hay ảnh LaPa. Đồng thuận tuyệt đối (F1 = 1,0, 0 khác biệt) trên video tổng hợp chỉ cho thấy hai người đọc guideline giống nhau. Nó không chứng minh nhãn đúng: nếu cả hai cùng hiểu sai một quy tắc thì chỉ số vẫn hoàn hảo.
- **Không có lỗi để sửa:** lượt after giống hệt lượt before. Nhóm chưa kiểm chứng được vòng sửa lỗi trên dữ liệu thật của mình (vòng này chỉ luyện qua bài E6 với lỗi gieo sẵn).
- **Ngưỡng sát biên:** c3 nhắm mắt đúng 15 frame (125–139). Chỉ cần lệch 1 frame ở biên half/closed là kết luận event đổi từ false sang true, nên kết quả này nhạy với cách đọc mí mắt.
- **Event ở biên clip:** sự kiện nhắm mắt ở 472–479 bị cắt ở cuối clip nên không biết thật sự kéo dài bao lâu. Công cụ ghi `pending`, không tính là positive.
- **Che khuất:** khi bị kính râm, khẩu trang hoặc tay che, event để `unknown`. Không thể biết tài xế có nhắm mắt hay ngáp trong các đoạn đó.
- **Ảnh thật LaPa:** mỗi clip chỉ có 1 ảnh. Trên ảnh c3, điểm môi trong lúc há to là phần khó nhất. Điểm được gợi ý bằng MediaPipe chạy local rồi kiểm tra bằng mắt, nên vẫn có thể lệch so với nhãn gốc.
- **Flag review không phải lỗi:** `VISIBILITY_MIN` (ảnh tay che mắt) và `EVENT_DURATION` (event ở biên clip) là các ca guideline yêu cầu đưa ra review. Hai flag này được ghi `false_positive`, không tính vào lỗi đã xác nhận.
