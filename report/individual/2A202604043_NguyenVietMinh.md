# Báo cáo Day 14 — Nguyễn Việt Minh — 2A202604043

> Sao chép file này thành `report/individual/<MSSV>_<HoTen>.md` (không dấu), ví dụ `2A20260000_NguyenVanAn.md`.

- Mã học viên dùng với `--student`: `2A202604043`
- `seed_tag` trong `frames_A.txt`: `82ac3100fd`

## 1. Dự đoán trước sweep (bước 5b)

Ghi **trước** khi chạy `scripts/pp_sweep.py`, rồi commit và push ngay (lịch sử commit là bằng chứng thời điểm viết). Không sửa phần này sau khi có kết quả.

- Tham số tôi nghĩ giảm công sửa nhiều nhất: tăng `score_thr` (cấu hình gốc là 0.1).
- Vì sao (nhìn ảnh BEV tập A: box thừa nhiều hay box sót nhiều?): tập A thừa nhiều box. Với cấu hình gốc, model ra 96 box trên 3 frame và tôi phải xóa 66 box; chỉ phải thêm 5 box và sửa 9 box (chi phí 29.3).

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | 66 | 5 | 9 | 29.3 |
| `best_config.json` | 15 | 10 | 9 | 19.0 |

- Tham số đã đổi trong `best_config.json`: `score_thr` 0.1 → 0.5 (`min_points` giữ 0).
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra):

  ```text
  s02f17: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 6.4 (tốt nhất có thể 6.4)
  s03f31: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 4.7 (tốt nhất có thể 4.7)
  s05f19: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 7.9 (tốt nhất có thể 7.9)
  ```
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: ổn định trên cả 3 lượt leave-one-out (lượt nào cũng chọn `score_thr=0.5` và bằng mức tốt nhất có thể trên frame bỏ ra) nên tôi chọn cấu hình này. Tuy vậy tôi vẫn dè dặt: chỉ có 3 frame để tune; và 0.5 là mức cao nhất trong lưới nên chưa chắc đây là mức tối ưu.

## 3. Trước/sau (bước 8)

![so sánh s03f31](../../d14_2A202604043/compare/s03f31.jpg)

- `scripts/pp_compare.py` báo giảm 35% công sửa trên tập A (chi phí 29.3 → 19.0; theo frame: s02f17 8.6 → 6.4, s03f31 10.6 → 4.7, s05f19 10.1 → 7.9).
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: đúng một phần. Tăng `score_thr` lên 0.5 làm số box phải xóa giảm từ 66 xuống 15 (bớt 51 × 0.3 = 15.3) nên tổng chi phí giảm từ 29.3 xuống 19.0. Nhưng không phải toàn lợi: số box bị sót phải thêm tăng từ 5 lên 10 (thêm 5 × 1.0 = 5.0); số box phải sửa giữ nguyên 9.

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_2A202604043/frames_B.txt --config d14_2A202604043/best_config.json --gt d14_2A202604043/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 27 | 23 | 33 | 47.6 |

GT 134 box trong 50 m; dự đoán 138 box; khớp 111.

- Loại box tốn công sửa nhất ở tập B: vẽ thêm box bị sót (23 box; mỗi box tính 1.0 nên chiếm 23.0 trong tổng chi phí 47.6).

## 5. Giới hạn

- Chỉ có 3 frame để tune nên dễ overfit; 0.5 là mức cao nhất trong lưới nên có thể chưa phải tối ưu.
- Model học trên KITTI: không biết Truck/Bus và hay sót Pedestrian/Cyclist trên LiDAR VF.
- Chi phí là công thức (0.3·xóa + 1.0·thêm + 0.5·sửa), không phải thời gian sửa thật; không quy ra giờ công.
- Nhãn tham chiếu `ref_A.json` và `ref_B.json` do tôi tự sửa một mình nên có thể còn sai hoặc sót.
